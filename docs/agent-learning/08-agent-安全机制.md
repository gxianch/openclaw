# OpenClaw Agent 安全机制详解

## 目录
- [安全系统概览](#安全系统概览)
- [认证配置轮转](#认证配置轮转)
- [失败转移机制](#失败转移机制)
- [工具策略与权限](#工具策略与权限)
- [沙箱隔离](#沙箱隔离)
- [输入验证与清理](#输入验证与清理)
- [安全最佳实践](#安全最佳实践)

---

## 安全系统概览

OpenClaw Agent 实现了**多层安全防护**,确保系统在各种故障和攻击情况下的稳定性和安全性。

```
┌─────────────────────────────────────────────────────────┐
│                    安全防护层次                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  第 1 层: 认证与授权                                       │
│  • API 密钥管理                                          │
│  • 认证配置轮转                                          │
│  • 权限验证                                              │
│                                                           │
│  第 2 层: 容错与弹性                                       │
│  • 失败分类与重试                                        │
│  • 模型回退                                              │
│  • 上下文压缩                                            │
│                                                           │
│  第 3 层: 访问控制                                        │
│  • 工具策略 (白名单/黑名单)                               │
│  • 沙箱路径验证                                          │
│  • 命令执行权限                                          │
│                                                           │
│  第 4 层: 隔离与防护                                      │
│  • Docker 容器隔离                                       │
│  • 工作空间访问控制                                      │
│  • 网络隔离                                              │
│                                                           │
│  第 5 层: 输入验证                                        │
│  • 路径遍历防护                                          │
│  • 命令注入防护                                          │
│  • SSRF 防护                                             │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

---

## 认证配置轮转

### 失败检测

**文件**: `src/agents/pi-embedded-helpers.ts`

```typescript
export function classifyFailoverReason(
  message: string
): FailoverReason | null {
  const lower = message.toLowerCase();

  // 认证失败
  if (/401|unauthorized|invalid api key|authentication/i.test(lower)) {
    return "auth";
  }

  // 速率限制
  if (/429|rate limit|quota exceeded|too many requests/i.test(lower)) {
    return "rate_limit";
  }

  // 超时
  if (/timeout|timed out|deadline exceeded/i.test(lower)) {
    return "timeout";
  }

  // 服务器错误
  if (/502|503|504|service unavailable|gateway error/i.test(lower)) {
    return "server_error";
  }

  // 上下文溢出
  if (/context.*overflow|too many tokens|payload too large/i.test(lower)) {
    return "context_overflow";
  }

  return null;
}

export function isFailoverErrorMessage(message: string): boolean {
  return classifyFailoverReason(message) !== null;
}
```

### 冷却机制

**文件**: `src/agents/auth-profiles/usage.ts`

```typescript
export function calculateAuthProfileCooldownMs(params: {
  reason: AuthProfileFailureReason;
  cfg?: OpenClawConfig;
}): number {
  const { reason, cfg } = params;

  // 从配置读取冷却时间, 或使用默认值
  const defaults = cfg?.agents?.defaults?.authProfileCooldown ?? {};

  switch (reason) {
    case "rate_limit":
      // 速率限制: 较长的冷却时间
      return defaults.rateLimit ?? 60 * 60 * 1000;  // 1 小时

    case "auth":
      // 认证失败: 很长的冷却时间 (密钥可能无效)
      return defaults.auth ?? 24 * 60 * 60 * 1000;  // 24 小时

    case "timeout":
      // 超时: 短暂冷却
      return defaults.timeout ?? 5 * 60 * 1000;  // 5 分钟

    case "server_error":
      // 服务器错误: 中等冷却
      return defaults.serverError ?? 10 * 60 * 1000;  // 10 分钟

    default:
      return 60 * 1000;  // 默认 1 分钟
  }
}

export function isProfileInCooldown(
  store: AuthProfileStore,
  profileId: string
): boolean {
  const profile = store.profiles[profileId];
  if (!profile) return false;

  const cooldownUntil = profile.usage.cooldownUntil ?? 0;
  return Date.now() < cooldownUntil;
}
```

### 轮转逻辑

```typescript
// 在 runEmbeddedPiAgent 中
const profileOrder = resolveAuthProfileOrder({
  cfg: params.config,
  store: authStore,
  provider,
  preferredProfile: params.authProfileId,
});

for (const profileId of profileOrder) {
  // 跳过冷却中的配置
  if (isProfileInCooldown(authStore, profileId)) {
    continue;
  }

  try {
    // 应用 API 密钥
    await applyApiKeyInfo(profileId);

    // 运行 Agent
    const result = await runEmbeddedAttempt({ ... });

    // 成功: 标记为 good
    await markAuthProfileGood({
      store: authStore,
      provider,
      profileId,
      agentDir,
    });

    return result;

  } catch (err) {
    // 失败: 标记并尝试下一个
    const reason = classifyFailoverReason(err.message);
    if (reason) {
      await markAuthProfileFailure({
        store: authStore,
        profileId,
        reason,
        cfg: params.config,
        agentDir,
      });

      // 如果不是最后一个配置, 继续尝试
      if (profileIndex < profileOrder.length - 1) {
        continue;
      }
    }

    // 所有配置都失败, 抛出错误
    throw err;
  }
}
```

---

## 失败转移机制

### FailoverError

**文件**: `src/agents/failover-error.ts`

```typescript
export class FailoverError extends Error {
  readonly reason: FailoverReason;
  readonly provider: string;
  readonly model: string;
  readonly profileId?: string;
  readonly status?: number;
  readonly cause?: unknown;

  constructor(
    message: string,
    params: {
      reason: FailoverReason;
      provider: string;
      model: string;
      profileId?: string;
      status?: number;
      cause?: unknown;
    }
  ) {
    super(message);
    this.name = "FailoverError";
    this.reason = params.reason;
    this.provider = params.provider;
    this.model = params.model;
    this.profileId = params.profileId;
    this.status = params.status;
    this.cause = params.cause;
  }
}

export type FailoverReason =
  | "auth"           // 认证失败
  | "rate_limit"     // 速率限制
  | "timeout"        // 超时
  | "server_error"   // 服务器错误
  | "context_overflow"  // 上下文溢出
  | "unknown";       // 未知错误
```

### 模型回退

**文件**: `src/agents/model-fallback.ts`

```typescript
export async function runWithModelFallback<T>(
  runFn: () => Promise<T>,
  cfg: OpenClawConfig,
  agentId: string
): Promise<T> {
  const primaryModel = resolveAgentModelPrimary(cfg, agentId);
  const fallbacks = resolveAgentModelFallbacksOverride(cfg, agentId);

  // 1. 尝试主模型
  try {
    return await runFn();
  } catch (err) {
    if (!(err instanceof FailoverError)) {
      throw err;  // 非 FailoverError 直接抛出
    }

    // 2. 没有配置备用模型
    if (fallbacks.length === 0) {
      throw err;
    }

    // 3. 尝试每个备用模型
    const lastErr = err;
    for (const fallback of fallbacks) {
      try {
        log.warn(
          `主模型失败 (${primaryModel}), 尝试备用模型: ${fallback}`
        );

        // 更新 runFn 使用的模型 (通过配置覆盖)
        const fallbackRunFn = () => {
          // 这里需要更新配置中的模型设置
          // 实际实现更复杂, 涉及配置克隆和修改
          return runFn();
        };

        return await fallbackRunFn();
      } catch (fallbackErr) {
        log.error(`备用模型 ${fallback} 也失败了`);
        continue;
      }
    }

    // 4. 所有模型都失败
    throw lastErr;
  }
}
```

### 自动压缩

```typescript
// 在 runEmbeddedPiAgent 中
if (isContextOverflowError(errorText)) {
  const isCompactionFailure = isCompactionFailureError(errorText);

  // 首次溢出时尝试压缩
  if (!isCompactionFailure && !overflowCompactionAttempted) {
    log.warn("检测到上下文溢出, 尝试自动压缩");

    overflowCompactionAttempted = true;

    const compactResult = await compactEmbeddedPiSessionDirect({
      sessionId: params.sessionId,
      sessionKey: params.sessionKey,
      // ...
    });

    if (compactResult.compacted) {
      log.info("自动压缩成功, 重试提示");
      continue;  // 重试
    }

    log.warn("自动压缩失败");
  }

  // 压缩失败或已尝试过, 返回错误
  return {
    payloads: [{
      text: "上下文溢出: 提示词过大。请减少输入或使用更大上下文的模型。",
      isError: true,
    }],
    meta: {
      error: {
        kind: isCompactionFailure ? "compaction_failure" : "context_overflow",
        message: errorText,
      },
    },
  };
}
```

---

## 工具策略与权限

### 策略配置

```typescript
interface ToolPolicy {
  // 白名单模式
  allow?: string[];

  // 黑名单模式
  deny?: string[];

  // Bash 工具策略
  bash?: {
    elevated?: "on" | "off" | "ask" | "full";
    safeBins?: string[];
  };

  // Web 工具策略
  web?: {
    enabled?: boolean;
    allowDomains?: string[];
    blockDomains?: string[];
  };

  // 会话工具策略
  sessions?: {
    spawn?: {
      allowAgents?: string[];
    };
    send?: {
      requireSameAgent?: boolean;
    };
  };
}
```

### 策略评估

```typescript
export function filterToolsByPolicy(
  tools: AnyAgentTool[],
  policy: ToolPolicy | undefined,
  context: {
    agentId: string;
    sessionKey?: string;
    isSandboxed: boolean;
  }
): AnyAgentTool[] {
  if (!policy) return tools;

  let filtered = tools;

  // 1. 白名单
  if (policy.allow && policy.allow.length > 0) {
    const isAllowAll = policy.allow.includes("*");
    if (!isAllowAll) {
      filtered = filtered.filter(tool =>
        policy.allow!.includes(tool.name)
      );
    }
  }

  // 2. 黑名单
  if (policy.deny && policy.deny.length > 0) {
    filtered = filtered.filter(tool =>
      !policy.deny!.includes(tool.name)
    );
  }

  // 3. 工具特定策略
  for (const tool of filtered) {
    switch (tool.name) {
      case "bash":
        if (policy.bash) {
          tool.config.elevated = policy.bash.elevated ?? "off";
          tool.config.safeBins = policy.bash.safeBins ?? [];
        }
        break;

      case "web_search":
      case "web_fetch":
        if (policy.web?.enabled === false) {
          // 移除 Web 工具
          filtered = filtered.filter(t => t.name !== tool.name);
        }
        break;
    }
  }

  return filtered;
}
```

### 命令执行权限

```typescript
interface BashExecConfig {
  elevated?: "on" | "off" | "ask" | "full";
  safeBins?: string[];
}

export async function executeBashCommand(
  command: string,
  config: BashExecConfig,
  context: {
    isSandboxed: boolean;
    workspaceDir: string;
  }
): Promise<{
  exitCode: number;
  stdout: string;
  stderr: string;
}> {
  const { elevated = "off", safeBins = [] } = config;

  // 1. 检查提权
  const needsElevated = command.includes("sudo") ||
                       command.startsWith("su ") ||
                       command.startsWith("doas ");

  if (needsElevated && elevated === "off") {
    throw new Error("提权命令被策略阻止");
  }

  if (needsElevated && elevated === "ask") {
    // 请求用户确认
    const approved = await requestUserApproval({
      command,
      reason: "提权命令",
    });
    if (!approved) {
      throw new Error("用户拒绝了提权请求");
    }
  }

  // 2. 检查安全命令
  const commandName = command.split(" ")[0];
  if (safeBins.length > 0 && !safeBins.includes(commandName)) {
    throw new Error(`命令 "${commandName}" 不在安全列表中`);
  }

  // 3. 执行命令
  if (context.isSandboxed) {
    return await execInSandbox({
      containerId: context.sandboxContainerId,
      command: ["/bin/bash", "-c", command],
    });
  } else {
    return await execCommand(command);
  }
}
```

---

## 沙箱隔离

详见 **[05-agent-沙箱隔离.md](./05-agent-沙箱隔离.md)**, 核心安全特性:

### 1. 容器隔离

```bash
docker run \
  --name sandbox-{sessionId} \
  --read-only \
  --security-opt=no-new-privileges \
  --cap-drop=ALL \
  --network=bridge \
  --memory=2g \
  --cpus=2 \
  -v {workspaceDir}:/workspace:rw \
  openclaw/sandbox:latest
```

### 2. 路径验证

```typescript
export function assertSandboxPath(params: {
  filePath: string;
  sandboxContext?: SandboxContext;
}): void {
  const { filePath, sandboxContext } = params;

  if (!sandboxContext?.enabled) return;

  const resolved = path.resolve(filePath);
  const allowedPaths = [
    sandboxContext.workspaceDir,
    "/tmp",
  ];

  const isAllowed = allowedPaths.some(allowed =>
    resolved.startsWith(allowed)
  );

  if (!isAllowed) {
    throw new Error(`路径 "${filePath}" 不在沙箱允许范围内`);
  }
}
```

---

## 输入验证与清理

### 路径遍历防护

```typescript
export function sanitizePath(inputPath: string): string {
  // 1. 解析路径
  const normalized = path.normalize(inputPath);

  // 2. 检查是否包含 ..
  if (normalized.includes("..")) {
    throw new Error("路径不能包含 ..");
  }

  // 3. 检查是否为绝对路径
  if (path.isAbsolute(normalized)) {
    throw new Error("只允许相对路径");
  }

  return normalized;
}
```

### 命令注入防护

```typescript
export function sanitizeCommand(command: string): string {
  // 1. 移除危险的元字符
  const dangerous = /[;&|`$()]/g;
  if (dangerous.test(command)) {
    throw new Error("命令包含危险字符");
  }

  // 2. 限制命令长度
  if (command.length > 1000) {
    throw new Error("命令过长");
  }

  return command;
}
```

### SSRF 防护

```typescript
export function isUrlAllowed(
  url: string,
  policy: {
    allowDomains?: string[];
    blockDomains?: string[];
  }
): boolean {
  const { hostname } = new URL(url);

  // 1. 黑名单
  if (policy.blockDomains?.includes(hostname)) {
    return false;
  }

  // 2. 内网地址检测
  const isPrivate = /^10\.|^172\.(1[6-9]|2\d|3[01])\.|^192\.168\./.test(hostname);
  if (isPrivate && !policy.allowDomains?.includes(hostname)) {
    return false;  // 阻止内网访问
  }

  // 3. 白名单
  if (policy.allowDomains && policy.allowDomains.length > 0) {
    return policy.allowDomains.includes(hostname);
  }

  return true;
}
```

---

## 安全最佳实践

### 1. 最小权限原则

```json
{
  "agents": {
    "list": [
      {
        "id": "readonly-agent",
        "tools": {
          "allow": ["read", "web_search"]
        },
        "sandbox": {
          "workspaceAccess": "ro"
        }
      }
    ]
  }
}
```

### 2. 深度防御

- 使用沙箱隔离
- 限制工具权限
- 启用路径验证
- 配置网络隔离

### 3. 定期审计

```typescript
// 审计日志
export async function auditAgentAction(params: {
  agentId: string;
  action: string;
  details: unknown;
}): Promise<void> {
  const logEntry = {
    timestamp: Date.now(),
    agentId: params.agentId,
    action: params.action,
    details: params.details,
  };

  await fs.appendFile(
    path.join(os.homedir(), ".openclaw", "audit.log"),
    JSON.stringify(logEntry) + "\n",
    "utf-8"
  );
}
```

### 4. 密钥轮换

```bash
# 定期轮换 API 密钥
openclaw auth add anthropic-new --api-key sk-ant-new
openclaw auth order anthropic-new anthropic-old
openclaw auth remove anthropic-old
```

---

## 下一步

继续学习以下文档:
- **[09-agent-扩展系统.md](./09-agent-扩展系统.md)** - 学习 Skills 和插件系统
