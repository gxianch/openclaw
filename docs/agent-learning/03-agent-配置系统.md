# OpenClaw Agent 配置系统详解

## 目录
- [配置系统概览](#配置系统概览)
- [Agent 配置](#agent-配置)
- [认证配置管理](#认证配置管理)
- [模型配置](#模型配置)
- [工具策略配置](#工具策略配置)
- [配置文件位置](#配置文件位置)
- [配置最佳实践](#配置最佳实践)

---

## 配置系统概览

OpenClaw Agent 的配置系统采用**层次化配置**设计，支持全局默认、智能体特定配置和运行时覆盖。

```
┌─────────────────────────────────────────────────────────┐
│                    配置层次结构                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  1. 全局默认配置 (agents.defaults)                        │
│     ├─ 默认模型                                           │
│     ├─ 默认工具策略                                       │
│     ├─ 默认沙箱设置                                       │
│     └─ 默认认证配置                                       │
│                           │                               │
│  2. 智能体特定配置 (agents.list[])                        │
│     ├─ 覆盖模型                                           │
│     ├─ 覆盖工具策略                                       │
│     ├─ 覆盖沙箱设置                                       │
│     ├─ 自定义工作空间                                     │
│     └─ 子智能体配置                                       │
│                           │                               │
│  3. 运行时覆盖 (CLI 参数 / 环境变量)                       │
│     ├─ --model                                           │
│     ├─ --thinking                                        │
│     ├-- --agent-id                                        │
│     └─ 环境变量覆盖                                       │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

---

## Agent 配置

### 基本结构

**文件**: `src/config/types.agents.ts`

```typescript
interface AgentConfig {
  // 基本信息
  id: string;                // 智能体唯一 ID
  default?: boolean;         // 是否为默认智能体
  name?: string;             // 显示名称
  workspace?: string;        // 工作空间路径 (支持 ~ 和变量展开)

  // 模型配置
  model?: AgentModelConfig;  // 主模型 + 备用模型

  // 工具配置
  tools?: AgentToolsConfig;  // 工具策略

  // 沙箱配置
  sandbox?: {
    mode?: "off" | "non-main" | "all";
    workspaceAccess?: "none" | "ro" | "rw";
    scope?: "session" | "agent" | "shared";
    workspaceRoot?: string;
    docker?: SandboxDockerSettings;
    browser?: SandboxBrowserSettings;
  };

  // 子智能体配置
  subagents?: {
    allowAgents?: string[];  // 允许生成的子智能体 ID
    model?: string | { primary?: string; fallbacks?: string[] };
  };

  // 身份配置
  identity?: IdentityConfig;

  // 心跳配置
  heartbeat?: {
    enabled?: boolean;
    prompt?: string;
    interval?: number;
  };
}
```

### 模型配置

```typescript
type AgentModelConfig =
  | string  // 简写形式: "anthropic/claude-sonnet-4-5"
  | {
      primary?: string;      // 主模型
      fallbacks?: string[];  // 备用模型列表
    };
```

#### 配置示例

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-5",
        "fallbacks": [
          "anthropic/claude-haiku-4-5",
          "google/gemini-2.0-flash"
        ]
      }
    },
    "list": [
      {
        "id": "coding-agent",
        "name": "代码助手",
        "default": true,
        "workspace": "~/workspace/coding",
        "model": "anthropic/claude-sonnet-4-5",
        "tools": {
          "allow": ["read", "write", "edit", "bash"],
          "bash": {
            "elevated": "ask"
          }
        }
      },
      {
        "id": "research-agent",
        "name": "研究助手",
        "workspace": "~/workspace/research",
        "model": {
          "primary": "google/gemini-2.5-flash",
          "fallbacks": ["anthropic/claude-sonnet-4-5"]
        },
        "tools": {
          "allow": ["read", "web_search", "web_fetch"]
        }
      }
    ]
  }
}
```

---

## 认证配置管理

### 概述

认证配置（Auth Profiles）系统允许为每个 LLM 提供商配置**多个 API 密钥**，并自动管理密钥的使用和失败转移。

```
┌─────────────────────────────────────────────────────────┐
│                  认证配置系统                             │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  Provider: anthropic                                      │
│  ├─ Profile 1 (sk-ant-xxx1)                              │
│  │  ├─ order: 1                                          │
│  │  ├─ failures: []                                      │
│  │  └─ cooldownUntil: 0                                  │
│  ├─ Profile 2 (sk-ant-xxx2)                              │
│  │  ├─ order: 2                                          │
│  │  ├─ failures: [{ reason: "rate_limit", timestamp }]   │
│  │  └─ cooldownUntil: 1234567890                         │
│  └─ Profile 3 (sk-ant-xxx3)                              │
│     ├─ order: 3                                          │
│     ├─ failures: []                                      │
│     └─ cooldownUntil: 0                                  │
│                                                           │
│  使用策略:                                                │
│  1. 按 order 顺序尝试                                    │
│  2. 跳过冷却中的配置                                     │
│  3. 失败后标记冷却时间                                   │
│  4. 自动轮转到下一个配置                                 │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

### 数据结构

**文件**: `src/agents/auth-profiles/types.ts`

```typescript
interface AuthProfile {
  id: string;                 // 配置唯一 ID
  provider: string;           // 提供商 ID
  displayName?: string;       // 显示名称

  // 凭据 (三种类型)
  apiKey?: string;            // API 密钥
  oauth?: OAuthCredential;    // OAuth 凭据
  token?: TokenCredential;    // Bearer Token

  // 使用顺序
  order?: number;             // 数字越小优先级越高

  // 失败跟踪
  failures: AuthProfileFailure[];  // 失败记录
  lastUsed?: number;          // 最后使用时间戳
  lastGood?: number;          // 最后成功时间戳

  // 使用统计
  usageCount: number;         // 总使用次数
  successCount: number;       // 成功次数
  failureCount: number;       // 失败次数
}

interface AuthProfileFailure {
  reason: AuthProfileFailureReason;
  timestamp: number;
}

type AuthProfileFailureReason =
  | "auth"           // 认证失败 (401)
  | "rate_limit"     // 速率限制 (429)
  | "timeout"        // 超时
  | "server_error"   // 服务器错误 (5xx)
  | "invalid_request"; // 无效请求 (400)

interface AuthProfileStore {
  profiles: Record<string, AuthProfile>;
  version: number;
}
```

### 核心功能

#### 1. 配置加载

```typescript
// 文件: src/agents/auth-profiles/store.ts
export function ensureAuthProfileStore(
  agentDir: string,
  options?: { allowKeychainPrompt?: boolean }
): AuthProfileStore {
  const storePath = path.join(agentDir, "auth-profiles.json");

  let store: AuthProfileStore;
  try {
    const data = fs.readFileSync(storePath, "utf-8");
    store = JSON.parse(data);
  } catch {
    // 首次使用, 创建空存储
    store = { profiles: {}, version: 1 };
  }

  // 从环境变量加载 API 密钥
  loadEnvKeysToStore(store);

  return store;
}
```

#### 2. 配置排序

```typescript
// 文件: src/agents/auth-profiles/order.ts
export function resolveAuthProfileOrder(params: {
  cfg?: OpenClawConfig;
  store: AuthProfileStore;
  provider: string;
  preferredProfile?: string;
}): string[] {
  const { store, provider, preferredProfile } = params;
  const profiles = listProfilesForProvider(store, provider);

  // 过滤掉冷却中的配置
  const activeProfiles = profiles.filter(p =>
    !isProfileInCooldown(store, p.id)
  );

  // 按 order 排序
  const sorted = activeProfiles.sort((a, b) =>
    (a.order ?? Infinity) - (b.order ?? Infinity)
  );

  // 如果指定了首选配置, 将其置前
  if (preferredProfile && sorted.some(p => p.id === preferredProfile)) {
    const preferred = sorted.find(p => p.id === preferredProfile)!;
    return [preferred.id, ...sorted.filter(p => p.id !== preferredProfile).map(p => p.id)];
  }

  return sorted.map(p => p.id);
}
```

#### 3. 失败标记

```typescript
// 文件: src/agents/auth-profiles/usage.ts
export async function markAuthProfileFailure(params: {
  store: AuthProfileStore;
  profileId: string;
  reason: AuthProfileFailureReason;
  cfg?: OpenClawConfig;
  agentDir: string;
}): Promise<void> {
  const { store, profileId, reason } = params;
  const profile = store.profiles[profileId];
  if (!profile) return;

  // 记录失败
  profile.failures.push({
    reason,
    timestamp: Date.now(),
  });

  // 计算冷却时间
  const cooldownMs = calculateAuthProfileCooldownMs({
    reason,
    cfg: params.cfg,
  });

  // 设置冷却截止时间
  profile.usage.cooldownUntil = Date.now() + cooldownMs;

  // 更新统计
  profile.usage.failureCount += 1;

  // 持久化
  await saveAuthProfileStore(store, params.agentDir);
}

export function calculateAuthProfileCooldownMs(params: {
  reason: AuthProfileFailureReason;
  cfg?: OpenClawConfig;
}): number {
  const { reason, cfg } = params;

  // 从配置读取冷却时间, 或使用默认值
  const defaults = cfg?.agents?.defaults?.authProfileCooldown ?? {};

  switch (reason) {
    case "rate_limit":
      return defaults.rateLimit ?? 60 * 60 * 1000;  // 1 小时
    case "auth":
      return defaults.auth ?? 24 * 60 * 60 * 1000;  // 24 小时
    case "timeout":
      return defaults.timeout ?? 5 * 60 * 1000;     // 5 分钟
    case "server_error":
      return defaults.serverError ?? 10 * 60 * 1000; // 10 分钟
    default:
      return 60 * 1000;  // 1 分钟
  }
}
```

#### 4. 运行时轮转

```typescript
// 在 runEmbeddedPiAgent 中
const profileOrder = resolveAuthProfileOrder({
  cfg: params.config,
  store: authStore,
  provider,
  preferredProfile: params.authProfileId,
});

for (const profileId of profileOrder) {
  try {
    // 应用 API 密钥
    await applyApiKeyInfo(profileId);

    // 运行 Agent
    const result = await runEmbeddedAttempt({ ... });

    // 成功, 标记为 good
    await markAuthProfileGood({
      store: authStore,
      provider,
      profileId,
      agentDir,
    });

    return result;
  } catch (err) {
    // 失败, 标记并继续下一个
    if (isFailoverError(err)) {
      await markAuthProfileFailure({
        store: authStore,
        profileId,
        reason: err.reason,
        cfg: params.config,
        agentDir,
      });
    }
  }
}
```

### 配置示例

```json
{
  "profiles": {
    "anthropic-1": {
      "id": "anthropic-1",
      "provider": "anthropic",
      "displayName": "Anthropic Key 1",
      "apiKey": "sk-ant-xxx1",
      "order": 1,
      "failures": [],
      "usage": {
        "count": 150,
        "successCount": 148,
        "failureCount": 2,
        "cooldownUntil": 0
      }
    },
    "anthropic-2": {
      "id": "anthropic-2",
      "provider": "anthropic",
      "displayName": "Anthropic Key 2",
      "apiKey": "sk-ant-xxx2",
      "order": 2,
      "failures": [
        {
          "reason": "rate_limit",
          "timestamp": 1735689600000
        }
      ],
      "usage": {
        "count": 50,
        "successCount": 45,
        "failureCount": 5,
        "cooldownUntil": 1735693200000
      }
    }
  }
}
```

### CLI 命令

```bash
# 列出所有认证配置
openclaw auth profiles

# 添加新的 API 密钥
openclaw auth add anthropic --api-key sk-ant-xxx

# 设置使用顺序
openclaw auth order anthropic-1 anthropic-2 anthropic-3

# 查看配置状态
openclaw auth status

# 清除冷却状态
openclaw auth cooldown clear anthropic-2
```

---

## 模型配置

### 模型别名

**文件**: `src/agents/model-selection.ts`

```typescript
// 支持的模型别名
const MODEL_ALIASES: Record<string, ModelRef> = {
  // Anthropic
  "claude": { provider: "anthropic", model: "claude-sonnet-4-5" },
  "sonnet": { provider: "anthropic", model: "claude-sonnet-4-5" },
  "opus": { provider: "anthropic", model: "claude-opus-4-5" },
  "haiku": { provider: "anthropic", model: "claude-haiku-4-5" },

  // OpenAI
  "gpt-4": { provider: "openai", model: "gpt-4-turbo" },
  "gpt-3.5": { provider: "openai", model: "gpt-3.5-turbo" },

  // Google
  "gemini": { provider: "google", model: "gemini-2.5-flash" },
  "gemini-pro": { provider: "google", model: "gemini-2.5-pro" },
};
```

### 模型目录

**文件**: `src/agents/model-catalog.ts`

```typescript
interface ModelCatalogEntry {
  id: string;                // 模型 ID
  provider: string;          // 提供商
  contextWindow: number;     // 上下文窗口大小
  supportsImages: boolean;   // 是否支持图像
  supportsStreaming: boolean; // 是否支持流式输出
  supportsTools: boolean;    // 是否支持工具调用
  supportsThinking: boolean; // 是否支持思考模式
  pricing?: {                // 定价信息
    input: number;           // 输入价格 (per 1M tokens)
    output: number;          // 输出价格 (per 1M tokens)
    cacheRead?: number;      // 缓存读取价格
    cacheWrite?: number;     // 缓存写入价格
  };
}

// 内置模型目录
const MODEL_CATALOG: ModelCatalogEntry[] = [
  {
    id: "claude-sonnet-4-5",
    provider: "anthropic",
    contextWindow: 200000,
    supportsImages: true,
    supportsStreaming: true,
    supportsTools: true,
    supportsThinking: true,
    pricing: { input: 3.0, output: 15.0, cacheRead: 0.30, cacheWrite: 3.75 },
  },
  // ... 更多模型
];
```

---

## 工具策略配置

### 策略类型

```typescript
interface AgentToolsConfig {
  // 允许列表 (白名单模式)
  allow?: string[];

  // 拒绝列表 (黑名单模式)
  deny?: string[];

  // 工具特定配置
  bash?: {
    elevated?: "on" | "off" | "ask" | "full";  // 提权模式
    safeBins?: string[];                        // 安全命令列表
  };

  web?: {
    enabled?: boolean;
    allowDomains?: string[];   // 允许的域名
    blockDomains?: string[];   // 拒绝的域名
  };
}
```

### 配置示例

```json
{
  "agents": {
    "list": [
      {
        "id": "safe-agent",
        "tools": {
          "allow": ["read", "web_search", "memory_search"],
          "bash": {
            "elevated": "off",
            "safeBins": ["/usr/bin/ls", "/usr/bin/cat"]
          }
        }
      },
      {
        "id": "full-access-agent",
        "tools": {
          "allow": ["*"],
          "bash": {
            "elevated": "ask"
          }
        }
      }
    ]
  }
}
```

---

## 配置文件位置

### 目录结构

```
~/.openclaw/
├── config.json              # 主配置文件
├── agents.json              # Agent 列表 (可选)
├── auth-profiles.json       # 认证配置存储
├── sessions/                # 会话历史
│   ├── {sessionKey}.jsonl
│   └── ...
└── agents/                  # Agent 特定数据
    ├── {agentId}/
    │   ├── skills/          # Agent Skills
    │   └── workspace/       # Agent 工作空间
```

### 配置优先级

```
1. CLI 参数 (--model, --agent-id, --thinking)
   │
2. 环境变量 (OPENCLAW_MODEL, OPENCLAW_AGENT_ID)
   │
3. Agent 特定配置 (agents.list[])
   │
4. 全局默认配置 (agents.defaults)
   │
5. 代码内置默认值
```

---

## 配置最佳实践

### 1. 模型回退配置

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-5",
        "fallbacks": [
          "anthropic/claude-haiku-4-5",
          "google/gemini-2.0-flash"
        ]
      }
    }
  }
}
```

### 2. 认证配置分散

```bash
# 为每个提供商配置多个 API 密钥
openclaw auth add anthropic-1 --api-key sk-ant-xxx1 --order 1
openclaw auth add anthropic-2 --api-key sk-ant-xxx2 --order 2
openclaw auth add anthropic-3 --api-key sk-ant-xxx3 --order 3
```

### 3. 工具策略分级

```json
{
  "agents": {
    "list": [
      {
        "id": "readonly-agent",
        "tools": {
          "allow": ["read", "web_search", "memory_search"]
        }
      },
      {
        "id": "workspace-agent",
        "tools": {
          "allow": ["read", "write", "edit"],
          "bash": { "elevated": "off" }
        }
      },
      {
        "id": "admin-agent",
        "tools": {
          "allow": ["*"],
          "bash": { "elevated": "ask" }
        }
      }
    ]
  }
}
```

### 4. 沙箱隔离

```json
{
  "agents": {
    "list": [
      {
        "id": "sandboxed-agent",
        "sandbox": {
          "mode": "all",
          "workspaceAccess": "rw",
          "scope": "session",
          "docker": {
            "image": "openclaw/sandbox:latest",
            "memory": "2g",
            "cpus": "2"
          }
        }
      }
    ]
  }
}
```

---

## 下一步

继续学习以下文档：
- **[04-agent-工具系统.md](./04-agent-工具系统.md)** - 探索工具系统和安全机制
- **[05-agent-沙箱隔离.md](./05-agent-沙箱隔离.md)** - 学习沙箱系统和隔离机制
