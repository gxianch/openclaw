# OpenClaw Agent 运行模式详解

## 目录
- [概述](#概述)
- [CLI Runner 模式](#cli-runner-模式)
- [Embedded Runner 模式](#embedded-runner-模式)
- [模式对比](#模式对比)
- [运行流程](#运行流程)
- [最佳实践](#最佳实践)

---

## 概述

OpenClaw Agent 支持两种运行模式，用于与不同的 LLM 提供商交互：

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenClaw Agent 运行模式                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────┐      ┌──────────────────────────┐      │
│  │   CLI Runner     │      │   Embedded Runner        │      │
│  │   (外部进程)      │      │   (内嵌 SDK)             │      │
│  ├──────────────────┤      ├──────────────────────────┤      │
│  │ claude-cli       │      │ @anthropic-ai/sdk       │      │
│  │ codex-cli        │      │ openai                  │      │
│  │ 自定义后端        │      │ @google/generative-ai   │      │
│  └──────────────────┘      └──────────────────────────┘      │
│         │                            │                        │
│         └────────────┬───────────────┘                        │
│                      ▼                                        │
│            Agent 统一接口层                                    │
│                      │                                        │
│                      ▼                                        │
│              工具系统 + 会话管理                               │
└─────────────────────────────────────────────────────────────┘
```

---

## CLI Runner 模式

### 设计理念

CLI Runner 通过**外部命令行工具**与 LLM 交互，将 OpenClaw 作为这些工具的包装器。

### 支持的后端

```typescript
// src/agents/cli-backends.ts
interface CliBackendConfig {
  command: string;          // CLI 命令路径
  args: string[];           // 基础参数
  modelArg?: string;        // 模型参数 (如 --model)
  systemPromptArg?: string; // 系统提示参数 (如 --system-prompt)
  promptArg?: string;       // 提示词参数
  imageArg?: string;        // 图像参数
  sessionArg?: string;      // 会话 ID 参数
  resumeArgs?: string[];    // 恢复会话参数
  env?: Record<string, string>; // 环境变量
  output?: "text" | "json" | "jsonl"; // 输出格式
  serialize?: boolean;      // 是否串行执行
}
```

### 核心实现

**文件**: `src/agents/cli-runner.ts`

```typescript
export async function runCliAgent(params: {
  sessionId: string;
  sessionKey?: string;
  sessionFile: string;
  workspaceDir: string;
  config?: OpenClawConfig;
  prompt: string;
  provider: string;          // "claude-cli" | "codex-cli" | 自定义
  model?: string;
  thinkLevel?: ThinkLevel;
  timeoutMs: number;
  runId: string;
  extraSystemPrompt?: string;
  ownerNumbers?: string[];
  cliSessionId?: string;     // CLI 工具的会话 ID
  images?: ImageContent[];
}): Promise<EmbeddedPiRunResult>
```

### 执行流程

```
1. 参数解析
   ├─ 解析 provider (claude-cli, codex-cli, 等)
   ├─ 加载后端配置
   └─ 规范化模型 ID

2. 系统提示构建
   ├─ 加载基础系统提示
   ├─ 添加身份配置
   ├─ 集成 Skills
   ├─ 添加上下文文件
   └─ 合并额外提示

3. CLI 参数构建
   ├─ 基础参数 (args)
   ├─ 模型参数 (modelArg)
   ├─ 系统提示参数 (systemPromptArg)
   ├─ 会话 ID 参数 (sessionArg)
   ├─ 图像参数 (imageArg)
   └─ 提示词参数 (promptArg)

4. 命令执行
   ├─ 构建完整命令: command + args
   ├─ 设置工作目录 (workspaceDir)
   ├─ 设置环境变量
   └─ 执行命令 (带超时)

5. 输出解析
   ├─ 解析 JSON/JSONL/Text
   ├─ 提取响应文本
   ├─ 提取使用统计
   └─ 提取会话 ID

6. 错误处理
   ├─ 分类失败原因
   ├─ 构造 FailoverError
   └─ 触发模型回退
```

### 配置示例

```json
{
  "agents": {
    "defaults": {
      "cliBackends": {
        "claude-cli": {
          "command": "/opt/homebrew/bin/claude",
          "args": ["--no-tty", "--no-pretty"],
          "modelArg": "--model",
          "systemPromptArg": "--system-prompt",
          "promptArg": "--prompt",
          "imageArg": "--image",
          "sessionArg": "--session",
          "resumeArgs": ["--resume"],
          "output": "json",
          "serialize": true,
          "env": {
            "CLAUDE_TIMEOUT": "120"
          }
        },
        "codex-cli": {
          "command": "codex",
          "args": ["chat", "--format", "json"],
          "modelArg": "--model",
          "systemPromptArg": "--system",
          "output": "json",
          "serialize": false
        }
      }
    }
  }
}
```

### 优点与限制

#### 优点
- **工具集成**: 可以使用现有的 CLI 工具，无需重新实现
- **隔离性**: 运行在独立进程，崩溃不影响主进程
- **灵活性**: 可以轻松集成任何 CLI 工具
- **会话管理**: 支持会话恢复和持久化

#### 限制
- **性能**: 进程启动和 IPC 开销
- **实时反馈**: 无法提供流式输出和实时工具调用反馈
- **错误处理**: 依赖工具的退出码和输出格式
- **调试**: 外部工具的调试相对困难

---

## Embedded Runner 模式

### 设计理念

Embedded Runner **直接调用 LLM SDK**，在 Node.js 进程内与提供商 API 交互。

### 支持的提供商

```typescript
const PROVIDER_SDKS = {
  anthropic: "@anthropic-ai/sdk",
  openai: "openai",
  google: "@google/generative-ai",
  bedrock: "@aws-sdk/client-bedrock-runtime",
  azure: "@azure/openai",
  // ... 更多提供商
};
```

### 核心实现

**文件**: `src/agents/pi-embedded-runner/run.ts`

```typescript
export async function runEmbeddedPiAgent(
  params: RunEmbeddedPiAgentParams,
): Promise<EmbeddedPiRunResult> {
  // 1. 初始化阶段
  const { model, authStorage, modelRegistry } = resolveModel(
    provider, modelId, agentDir, config
  );

  // 2. 认证配置轮转
  const authStore = ensureAuthProfileStore(agentDir);
  const profileOrder = resolveAuthProfileOrder({
    cfg: params.config,
    store: authStore,
    provider,
    preferredProfile: params.authProfileId,
  });

  // 3. 尝试运行
  while (true) {
    // 3.1 应用 API 密钥
    await applyApiKeyInfo(profileCandidates[profileIndex]);

    // 3.2 构建运行参数
    const attempt = await runEmbeddedAttempt({
      sessionId, sessionKey,
      workspaceDir, agentDir,
      prompt, images,
      provider, modelId, model,
      authStorage, modelRegistry,
      thinkLevel, reasoningLevel,
      timeoutMs, runId,
      // ... 回调函数
      onPartialReply,
      onBlockReply,
      onToolResult,
      onReasoningStream,
    });

    // 3.3 处理结果
    if (attempt.promptError) {
      // 处理上下文溢出、认证失败等
      // 尝试压缩或切换认证配置
    }

    if (attempt.lastAssistant?.errorMessage) {
      // 处理 API 错误、超时等
      // 尝试切换认证配置或模型
    }

    // 3.4 成功则返回
    return {
      payloads: buildEmbeddedRunPayloads(...),
      meta: { durationMs, agentMeta, ... },
    };
  }
}
```

### 执行流程

```
1. 模型解析
   ├─ 解析 provider 和 modelId
   ├─ 加载模型目录 (model catalog)
   ├─ 验证模型可用性
   └─ 检查上下文窗口

2. 认证准备
   ├─ 加载认证配置存储
   ├─ 解析配置优先级
   ├─ 过滤冷却中的配置
   └─ 按使用顺序排序

3. 主运行循环
   │
   ├─→ [尝试配置 1]
   │   ├─ 应用 API 密钥
   │   ├─ 构建系统提示
   │   ├─ 加载工具定义
   │   ├─ 调用 SDK
   │   │   ├─ 流式响应处理
   │   │   ├─ 实时工具调用
   │   │   └─ 思考模式处理
   │   ├─ 处理响应
   │   │   ├─ 块回复流式输出
   │   │   ├─ 工具结果反馈
   │   │   └─ 错误处理
   │   │
   │   ├─ 成功?
   │   │   └─ 是 → 返回结果
   │   │
   │   └─ 失败?
   │       ├─ 上下文溢出 → 尝试压缩
   │       ├─ 认证失败 → 标记失败, 尝试下一个配置
   │       ├─ 超时 → 标记失败, 尝试下一个配置
   │       ├─ 速率限制 → 标记失败, 尝试下一个配置
   │       └─ 其他错误 → 抛出异常
   │
   ├─→ [尝试配置 2]
   │   └─ (重复上述流程)
   │
   └─→ [尝试配置 N]
       └─ (重复上述流程)

4. 所有配置失败?
   └─ 如果配置了模型回退 → 触发模型回退
       否则 → 抛出 FailoverError
```

### 流式响应处理

**文件**: `src/agents/pi-embedded-subscribe.ts`

```typescript
export async function subscribeEmbeddedPiSession(
  params: RunEmbeddedPiAgentParams,
  onEvent: (event: StreamEvent) => void,
): Promise<void> {
  // 订阅 PI SDK 的流式事件
  const session = await pi.embedded.run({
    prompt: params.prompt,
    systemPrompt: systemPrompt,
    tools: toolDefinitions,
    onEvent: (rawEvent) => {
      // 1. 分类事件类型
      const eventType = classifyEvent(rawEvent);

      // 2. 转换为统一格式
      const event = normalizeEvent(eventType, rawEvent);

      // 3. 处理特定事件
      switch (event.type) {
        case "text":
          // 文本内容
          onPartialReply(event.text);
          break;

        case "tool_call":
          // 工具调用
          const result = await executeTool(event.toolCall);
          session.sendToolResult(result);
          onToolResult(event.toolCall, result);
          break;

        case "thinking":
          // 思考模式
          onReasoningStream(event.thinking);
          break;

        case "error":
          // 错误
          onError(event.error);
          break;
      }
    },
  });

  return session;
}
```

### 优点与限制

#### 优点
- **性能**: 无进程开销，直接 API 调用
- **实时反馈**: 流式输出和实时工具调用
- **细粒度控制**: 完全控制请求和响应处理
- **调试便利**: 可以直接调试和日志记录
- **认证轮转**: 支持运行时动态切换 API 密钥
- **思考模式**: 支持扩展思考 (extended thinking)

#### 限制
- **SDK 依赖**: 需要安装和维护 SDK
- **版本兼容**: SDK 版本可能与提供商 API 不同步
- **内存占用**: 在主进程内运行，占用更多内存
- **崩溃风险**: SDK 错误可能影响主进程

---

## 模式对比

| 特性 | CLI Runner | Embedded Runner |
|------|-----------|-----------------|
| **执行方式** | 外部进程 | 内嵌 SDK |
| **性能** | 较慢 (进程开销) | 较快 (直接调用) |
| **流式输出** | 不支持 | 支持 |
| **实时工具反馈** | 不支持 | 支持 |
| **认证轮转** | 有限 (需要重启进程) | 完全支持 |
| **思考模式** | 依赖工具 | 原生支持 |
| **调试难度** | 较难 | 较易 |
| **集成复杂度** | 简单 | 中等 |
| **适用场景** | 遗留工具集成 | 新功能开发 |

### 选择建议

```
┌─────────────────────────────────────────────────────────┐
│                   何时使用 CLI Runner                     │
├─────────────────────────────────────────────────────────┤
│ • 需要集成现有的 CLI 工具                                │
│ • 工具提供了良好的会话管理                               │
│ • 不需要实时反馈                                         │
│ • 想要将 LLM 调用隔离到独立进程                           │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                何时使用 Embedded Runner                   │
├─────────────────────────────────────────────────────────┤
│ • 需要流式输出和实时反馈                                 │
│ • 需要细粒度的错误处理和重试                             │
│ • 需要认证配置动态轮转                                   │
│ • 需要支持思考模式                                       │
│ • 开发新功能                                             │
└─────────────────────────────────────────────────────────┘
```

---

## 运行流程

### 统一入口

**文件**: `src/commands/agent.ts`

```typescript
export async function agentCommand(opts: AgentCommandOpts) {
  // 1. 加载配置
  const cfg = loadConfig();
  const agentId = resolveAgentId(opts);
  const workspaceDir = resolveAgentWorkspaceDir(cfg, agentId);

  // 2. 解析模型
  const modelRef = resolveConfiguredModelRef(cfg, agentId);
  const provider = modelRef.provider;
  const modelId = modelRef.model;

  // 3. 准备会话
  const session = await resolveSession(opts);

  // 4. 构建运行参数
  const runParams = {
    sessionId: session.id,
    sessionKey: session.key,
    workspaceDir,
    config: cfg,
    prompt: opts.message,
    provider,
    modelId,
    thinkLevel: opts.thinking,
    timeoutMs: resolveAgentTimeoutMs(cfg),
    runId: crypto.randomUUID(),
    images: opts.images,
    // ... 其他参数
  };

  // 5. 选择运行器
  const result = isCliProvider(provider, cfg)
    ? await runWithModelFallback(
        () => runCliAgent(runParams),
        cfg,
        agentId,
      )
    : await runWithModelFallback(
        () => runEmbeddedPiAgent(runParams),
        cfg,
        agentId,
      );

  // 6. 传递结果
  await deliverAgentCommandResult(result, session);
}
```

### 模型回退

**文件**: `src/agents/model-fallback.ts`

```typescript
export async function runWithModelFallback<T>(
  runFn: () => Promise<T>,
  cfg: OpenClawConfig,
  agentId: string,
): Promise<T> {
  const primaryModel = resolveAgentModelPrimary(cfg, agentId);
  const fallbacks = resolveAgentModelFallbacksOverride(cfg, agentId);

  try {
    // 尝试主模型
    return await runFn();
  } catch (err) {
    if (err instanceof FailoverError && fallbacks.length > 0) {
      // 尝试备用模型
      for (const fallback of fallbacks) {
        try {
          log.warn(`Primary model failed, trying fallback: ${fallback}`);
          // 切换到备用模型
          // (需要更新 runFn 使用的 provider 和 modelId)
          return await runFn();
        } catch (fallbackErr) {
          log.error(`Fallback model ${fallback} also failed`);
          continue;
        }
      }
    }
    throw err;
  }
}
```

---

## 最佳实践

### 1. 错误处理

```typescript
try {
  const result = await runEmbeddedPiAgent(params);
} catch (err) {
  if (err instanceof FailoverError) {
    // 处理可恢复的错误
    switch (err.reason) {
      case "auth":
        // 认证失败, 尝试下一个配置
        break;
      case "rate_limit":
        // 速率限制, 等待后重试
        break;
      case "timeout":
        // 超时, 增加超时时间或重试
        break;
    }
  } else {
    // 处理不可恢复的错误
    throw err;
  }
}
```

### 2. 认证配置管理

```typescript
// 使用多个 API 密钥以提高可用性
const authStore = ensureAuthProfileStore(agentDir);
upsertAuthProfile(authStore, {
  id: "anthropic-1",
  provider: "anthropic",
  apiKey: process.env.ANTHROPIC_KEY_1,
  order: 1,
});

upsertAuthProfile(authStore, {
  id: "anthropic-2",
  provider: "anthropic",
  apiKey: process.env.ANTHROPIC_KEY_2,
  order: 2,
});
```

### 3. 上下文压缩

```typescript
// 当接近上下文窗口限制时自动压缩
const ctxInfo = resolveContextWindowInfo({
  cfg: config,
  provider,
  modelId,
  modelContextWindow: model.contextWindow,
  defaultTokens: DEFAULT_CONTEXT_TOKENS,
});

if (ctxInfo.usagePercent > 90) {
  // 自动压缩历史
  await compactEmbeddedPiSessionDirect({
    sessionId,
    sessionKey,
    workspaceDir,
    agentDir,
    config,
  });
}
```

### 4. 流式输出处理

```typescript
const result = await runEmbeddedPiAgent({
  ...params,
  onPartialReply: (text) => {
    // 实时显示部分回复
    process.stdout.write(text);
  },
  onBlockReply: (block) => {
    // 处理块回复 (如代码块)
    console.log("收到代码块:", block);
  },
  onToolResult: (toolCall, result) => {
    // 显示工具执行结果
    console.log(`工具 ${toolCall.name} 返回:`, result);
  },
});
```

---

## 下一步

继续学习以下文档：
- **[03-agent-配置系统.md](./03-agent-配置系统.md)** - 学习 Agent 配置和认证管理
- **[04-agent-工具系统.md](./04-agent-工具系统.md)** - 探索工具系统和安全机制
