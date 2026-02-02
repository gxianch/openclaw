# OpenClaw Agent 智能体架构概览

## 目录
- [核心概念](#核心概念)
- [整体架构](#整体架构)
- [关键组件](#关键组件)
- [设计理念](#设计理念)
- [学习路径](#学习路径)

---

## 核心概念

### Agent (智能体)
在 OpenClaw 中，**Agent** 是一个自主的 AI 实体，能够：
- 接收用户消息（来自各种通信渠道）
- 使用工具执行操作
- 管理会话历史和上下文
- 与其他 Agent 协作
- 通过认证配置访问不同的 LLM 提供商

### 核心特性
```
┌─────────────────────────────────────────────────────────┐
│                    OpenClaw Agent                        │
├─────────────────────────────────────────────────────────┤
│  多模型支持     │ Anthropic, OpenAI, Google, 等          │
│  多渠道接入     │ WhatsApp, Telegram, Discord, Slack 等  │
│  工具系统       │ 文件操作, 命令执行, 网络请求, 等         │
│  沙箱隔离       │ Docker 容器, 工作空间隔离               │
│  会话管理       │ 历史压缩, 上下文窗口管理                │
│  多智能体协作   │ 子智能体生成, 智能体间通信              │
│  安全机制       │ 认证轮转, 失败转移, 工具策略            │
└─────────────────────────────────────────────────────────┘
```

---

## 整体架构

### 架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                          消息渠道层                                   │
│  WhatsApp │ Telegram │ Discord │ Slack │ Signal │ iMessage │ Web   │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          路由与绑定层                                 │
│  (基于 channel, accountId, peer, guildId 等路由到特定 Agent)         │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Agent 运行时层                                   │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              会话管理 (Session Management)                    │    │
│  │  - 历史记录 - 上下文压缩 - 持久化                             │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              工具系统 (Tool System)                           │    │
│  │  - 文件操作 - 命令执行 - 网络请求 - 会话工具                  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              沙箱隔离 (Sandbox)                               │    │
│  │  - Docker 容器 - 浏览器隔离 - 工作空间隔离                    │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              系统提示 (System Prompt)                         │    │
│  │  - 身份配置 - Skills 集成 - 安全规则 - 工具说明              │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Agent 执行层                                     │
│  ┌─────────────────────┐    ┌─────────────────────────────────┐    │
│  │   CLI Runner         │    │   Embedded Runner               │    │
│  │   (claude-cli,       │    │   (直接调用 LLM API)             │    │
│  │    codex-cli)        │    │   - @anthropic-ai/sdk           │    │
│  │                      │    │   - @google/generative-ai       │    │
│  │  外部 CLI 工具       │    │   - openai                      │    │
│  └─────────────────────┘    └─────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       LLM 提供商层                                     │
│  Anthropic │ OpenAI │ Google │ Bedrock │ Azure │ Gemini │ 其他      │
└─────────────────────────────────────────────────────────────────────┘
```

### 数据流

```
用户消息 → 渠道接收 → 路由匹配 → Agent 选择 → 会话加载
    │
    ├─→ 工具调用 (Tool Calls)
    │   ├─ 文件操作 (Read/Write/Edit)
    │   ├─ 命令执行 (Bash/Process)
    │   ├─ 网络请求 (Web Search/Fetch)
    │   ├─ 消息发送 (跨渠道消息)
    │   └─ 会话管理 (子智能体生成)
    │
    ├─→ LLM 推理 (通过 CLI Runner 或 Embedded Runner)
    │   ├─ 模型选择与轮转
    │   ├─ 认证配置切换
    │   └─ 失败重试与降级
    │
    └─→ 响应处理
        ├─ 块回复流式输出
        ├─ 工具结果处理
        └─ 消息路由到渠道
```

---

## 关键组件

### 1. **Agent Runner (执行器)**

#### CLI Runner (`src/agents/cli-runner.ts`)
- **用途**: 通过外部 CLI 工具与 LLM 交互
- **支持工具**: `claude-cli`, `codex-cli`, 自定义后端
- **特点**:
  - 通过命令行参数传递提示词和系统提示
  - 支持会话恢复 (resume session)
  - 处理 JSON/JSONL/Text 输出格式
  - 图像输入支持

#### Embedded Runner (`src/agents/pi-embedded-runner/`)
- **用途**: 直接调用 LLM SDK
- **特点**:
  - 流式响应处理
  - 实时工具调用反馈
  - 更细粒度的错误处理
  - 支持思考模式 (thinking mode)
  - 认证配置动态轮转

### 2. **配置系统** (`src/config/types.agents.ts`)

```typescript
interface AgentConfig {
  id: string;              // 智能体唯一标识
  default?: boolean;       // 是否为默认智能体
  name?: string;           // 显示名称
  workspace?: string;      // 工作空间路径
  model?: AgentModelConfig; // 模型配置 (primary + fallbacks)
  tools?: AgentToolsConfig; // 工具策略
  sandbox?: SandboxConfig;  // 沙箱配置
  subagents?: {            // 子智能体配置
    allowAgents?: string[];
    model?: string | { primary?: string; fallbacks?: string[] };
  };
}
```

### 3. **工具系统** (`src/agents/`)

#### Pi Tools (来自 `@mariozechner/pi-ai`)
- `read`: 读取文件
- `write`: 写入文件
- `edit`: 编辑文件
- `bash`: 执行命令
- `ask_confirm`: 请求确认

#### OpenClaw Tools (`src/agents/tools/`)
- **消息工具**: `telegram_send`, `whatsapp_send`, `discord_send`, 等
- **会话工具**: `sessions_list`, `sessions_spawn`, `sessions_send`, `sessions_history`
- **系统工具**: `memory_search`, `gateway_status`, `nodes_tool`
- **浏览器工具**: `browser_navigate`, `browser_screenshot`
- **Web 工具**: `web_search`, `web_fetch`

### 4. **认证与模型管理** (`src/agents/auth-profiles/`)

- **Auth Profiles**: 为每个提供商管理多个 API 密钥
- **失败跟踪**: 记录失败原因并计算冷却时间
- **自动轮转**: 失败时自动切换到下一个配置
- **使用统计**: 跟踪每个配置的使用情况

```typescript
interface AuthProfile {
  id: string;
  provider: string;
  apiKey?: string;          // API 密钥
  oauth?: OAuthCredential;   // OAuth 凭据
  order?: number;           // 使用顺序
  failures: {               // 失败记录
    reason: AuthProfileFailureReason;
    timestamp: number;
  }[];
}
```

### 5. **沙箱系统** (`src/agents/sandbox/`)

- **Docker 容器**: 隔离执行环境
- **浏览器隔离**: 无头浏览器运行在独立容器
- **工作空间访问**: `none` | `ro` (只读) | `rw` (读写)
- **作用域**: `session` (会话级) | `agent` (智能体级) | `shared` (共享)

### 6. **会话管理** (`src/config/sessions.ts`)

- **历史记录**: 每个会话的完整消息历史
- **上下文压缩**: 当接近上下文窗口限制时自动压缩
- **持久化**: 保存到 `~/.openclaw/sessions/`
- **系统提示报告**: 跟踪系统提示的使用情况

### 7. **多智能体系统** (`src/agents/`)

- **子智能体生成**: 使用 `sessions_spawn` 工具创建新的会话
- **智能体间通信**: 通过 `sessions_send` 工具发送消息
- **路由绑定**: 基于规则将消息路由到特定智能体

---

## 设计理念

### 1. **多提供商支持**
不绑定到特定的 LLM 提供商，支持通过配置轻松切换和组合不同的模型。

### 2. **渠道无关**
Agent 逻辑与通信渠道解耦，通过统一的消息接口与各种渠道交互。

### 3. **安全优先**
- 沙箱隔离防止未经授权的系统访问
- 工具策略控制允许的操作
- 认证配置轮转避免单点故障
- 上下文窗口保护防止 token 溢出

### 4. **可扩展性**
- **Skills 系统**: 添加领域特定的知识和工具
- **插件工具**: 通过插件系统扩展功能
- **自定义后端**: 支持自定义 CLI 工具集成

### 5. **容错性**
- **模型回退**: 主模型失败时自动切换到备用模型
- **认证轮转**: API 密钥失败时自动切换
- **自动压缩**: 上下文溢出时自动压缩历史
- **重试机制**: 指数退避重试策略

---

## 核心代码路径

### 主要入口点
- `src/commands/agent.ts`: CLI `openclaw agent` 命令入口
- `src/auto-reply/reply/agent-runner-execution.ts`: Gateway 中的 agent 运行器

### 核心模块
```
src/agents/
├── pi-embedded-runner.ts       # 嵌入式运行器入口
├── cli-runner.ts               # CLI 运行器
├── pi-tools.ts                 # 工具创建与配置
├── system-prompt.ts            # 系统提示构建
├── auth-profiles/              # 认证配置管理
├── sandbox/                    # 沙箱系统
├── tools/                      # 内置工具实现
└── skills/                     # Skills 系统
```

### 配置文件
- `src/config/types.agents.ts`: Agent 配置类型定义
- `~/.openclaw/config.json`: 用户配置文件
- `~/.openclaw/agents.json`: Agent 列表配置

---

## 学习路径

### 初学者路径
1. **先理解整体**: 阅读本文档，了解 Agent 的基本概念和架构
2. **从简单开始**: 查看 `src/agents/pi-embedded-runner.ts` 的基本流程
3. **配置系统**: 学习 `src/config/types.agents.ts` 中的配置选项
4. **工具系统**: 了解 `src/agents/tools/` 中的工具实现

### 进阶学习路径
1. **运行模式**: 对比 CLI Runner 和 Embedded Runner 的实现差异
2. **安全机制**: 深入学习认证配置轮转和失败转移逻辑
3. **沙箱系统**: 理解 Docker 隔离和工作空间访问控制
4. **会话管理**: 学习上下文压缩和历史管理策略

### 高级主题
1. **多智能体协作**: 子智能体生成和智能体间通信
2. **Skills 系统**: 创建自定义 Skills 和工具
3. **插件开发**: 扩展 OpenClaw 的渠道和工具
4. **性能优化**: 理解并发控制和资源管理

---

## 关键文件索引

| 模块 | 主要文件 | 说明 |
|------|---------|------|
| **Agent Runner** | `pi-embedded-runner.ts` | 嵌入式运行器核心 |
| | `cli-runner.ts` | CLI 运行器 |
| **配置** | `config/types.agents.ts` | 配置类型定义 |
| | `agent-scope.ts` | Agent 作用域解析 |
| **工具** | `pi-tools.ts` | 工具创建与配置 |
| | `tools/` | 内置工具实现 |
| **认证** | `auth-profiles/` | 认证配置管理 |
| **沙箱** | `sandbox/` | 沙箱系统 |
| **会话** | `config/sessions.ts` | 会话存储 |
| | `compaction.ts` | 上下文压缩 |

---

## 下一步

继续学习以下文档：
- **[02-agent-运行模式.md](./02-agent-运行模式.md)** - 深入理解 CLI Runner 和 Embedded Runner
- **[03-agent-配置系统.md](./03-agent-配置系统.md)** - 学习 Agent 配置和认证管理
- **[04-agent-工具系统.md](./04-agent-工具系统.md)** - 探索工具系统和安全机制
