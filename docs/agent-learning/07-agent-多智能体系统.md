# OpenClaw Agent 多智能体系统详解

## 目录
- [多智能体系统概览](#多智能体系统概览)
- [子智能体生成](#子智能体生成)
- [智能体间通信](#智能体间通信)
- [路由与绑定](#路由与绑定)
- [智能体协调](#智能体协调)
- [最佳实践](#最佳实践)

---

## 多智能体系统概览

OpenClaw Agent 支持创建**多个协作的智能体**,每个智能体可以有自己的配置、工具和工作空间。

```
┌─────────────────────────────────────────────────────────┐
│                  多智能体系统架构                         │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  主智能体 (Main Agent)                                    │
│  ┌─────────────────────────────────────────────────┐    │
│  │  • 用户消息入口                                   │    │
│  │  • 任务协调与分配                                 │    │
│  │  • 结果汇总                                       │    │
│  └─────────────────────────────────────────────────┘    │
│         │                                                 │
│         ├─→ 子智能体 A (Sub-agent A)                      │
│         │   ┌─────────────────────────────────────┐      │
│         │   │  专长: 代码开发                      │      │
│         │   │  工具: read, write, edit, bash      │      │
│         │   │  工作空间: ~/workspace/coding       │      │
│         │   └─────────────────────────────────────┘      │
│         │                                                 │
│         ├─→ 子智能体 B (Sub-agent B)                      │
│         │   ┌─────────────────────────────────────┐      │
│         │   │  专长: 网络搜索                      │      │
│         │   │  工具: web_search, web_fetch        │      │
│         │   │  工作空间: ~/workspace/research     │      │
│         │   └─────────────────────────────────────┘      │
│         │                                                 │
│         └─→ 子智能体 C (Sub-agent C)                      │
│             ┌─────────────────────────────────────┐      │
│             │  专长: 数据分析                      │      │
│             │  工具: python, pandas, matplotlib    │      │
│             │  工作空间: ~/workspace/analysis     │      │
│             └─────────────────────────────────────┘      │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

---

## 子智能体生成

### 子智能体自动创建机制

在 OpenClaw 中，**子智能体是由主智能体通过工具调用自动创建生成的**。这是一个完全自动化的过程：

#### 1️⃣ 触发方式

主智能体在运行过程中，当 LLM 判断需要将任务委托给专门的子智能体时，会自动调用 `sessions_spawn` 工具：

```typescript
// 主智能体的 LLM 决定调用工具
{
  "type": "tool_use",
  "name": "sessions_spawn",
  "input": {
    "task": "分析这组数据并生成可视化图表",
    "agentId": "analysis-agent",     // 指定使用哪个子智能体
    "model": "anthropic/claude-haiku-4-5",  // 可选：覆盖模型
    "thinking": "low",               // 可选：设置思考级别
    "cleanup": "keep"                // 可选：完成后是否删除会话
  }
}
```

**关键点**：
- ✅ **LLM 自主决策**：主智能体的 LLM 根据任务复杂度和性质，自主决定是否需要创建子智能体
- ✅ **参数灵活**：可以指定子智能体 ID、模型、思考级别等参数
- ✅ **即时创建**：不需要预先配置，运行时动态创建

#### 2️⃣ 权限验证

在创建子智能体之前，系统会进行严格的权限检查：

```typescript
// 检查父智能体是否允许创建该子智能体
const allowAgents = resolveAgentConfig(cfg, requesterAgentId)
  ?.subagents?.allowAgents ?? [];

if (!allowAgents.includes("*") && !allowAgents.includes(targetAgentId)) {
  return {
    status: "forbidden",
    error: `agentId is not allowed for sessions_spawn (allowed: ${allowedText})`
  };
}
```

**权限规则**：
- `[]` (空列表) = 不允许任何子智能体
- `["agent1", "agent2"]` = 只允许列表中的智能体
- `["*"]` = 允许所有智能体

#### 3️⃣ 子会话创建

权限验证通过后，系统会自动执行以下步骤：

```typescript
// 步骤 1: 生成唯一的子会话键
const childSessionKey = `agent:${targetAgentId}:subagent:${crypto.randomUUID()}`;

// 步骤 2: 构建子智能体的专用系统提示
const childSystemPrompt = buildSubagentSystemPrompt({
  requesterSessionKey,    // 父会话信息
  childSessionKey,        // 子会话信息
  task,                   // 具体任务描述
  label,                  // 可选的任务标签
});

// 步骤 3: 通过 Gateway 启动子智能体运行
const response = await callGateway({
  method: "agent",
  params: {
    message: task,                // 任务描述
    sessionKey: childSessionKey,  // 子会话键
    extraSystemPrompt: childSystemPrompt,
    lane: AGENT_LANE_SUBAGENT,    // 使用子智能体专用通道
    spawnedBy: parentSessionKey,  // 记录父会话，用于追溯
    deliver: false,               // 不直接发送消息，等待完成
  }
});
```

**关键特性**：
- 🔑 **唯一会话**：每个子智能体都有独立的 sessionKey 和会话历史
- 📝 **上下文传递**：父会话信息会传递给子智能体，保持上下文连贯
- 🚦 **专用通道**：子智能体在独立的 `AGENT_LANE_SUBAGENT` 通道中运行

#### 4️⃣ 异步执行与结果通知

子智能体在**后台异步运行**，不阻塞父智能体：

```typescript
// 注册子智能体运行
registerSubagentRun({
  parentSessionKey,
  childSessionKey,
  childRunId,
});

// 子智能体在后台运行，父智能体继续响应
// ...

// 子智能体完成后，通过 announcement 机制通知父智能体
await announceToParent({
  targetSessionKey: parentSessionKey,
  message: {
    type: "subagent_completed",
    from: childSessionKey,
    result: childResult,
    status: "success"
  },
});
```

**异步流程**：
```
主智能体                    子智能体
   │                          │
   │ 1. 调用 sessions_spawn   │
   ├─────────────────────────>│
   │                          │
   │ 2. 返回 "已创建..."      │
   │<─────────────────────────│
   │                          │
   │ 3. 继续其他工作...       │  4. 执行任务（后台）
   │                          │
   │                          │
   │ 6. 接收完成通知          │  5. 任务完成
   │<─────────────────────────│
   │                          │
   │ 7. 处理子智能体结果       │
```

#### 5️⃣ 完整流程图

```
用户消息
    │
    ▼
┌───────────────────┐
│   主智能体         │
│  (task-master)    │
└─────────┬─────────┘
          │
          │ 1. LLM 分析任务，识别需要专门处理
          │
          ▼
    ┌─────────────────┐
    │ LLM 决策调用     │
    │ sessions_spawn  │
    │ {               │
    │   task: "...",  │
    │   agentId: "xxx"│
    │ }               │
    └────────┬────────┘
             │
             │ 2. 权限验证 (allowAgents 白名单)
             │
             ▼
    ┌─────────────────┐
    │ 创建子会话      │
    │ • 生成 sessionKey│
    │ • 构建系统提示   │
    └────────┬────────┘
             │
             │ 3. 通过 Gateway 启动子智能体
             │
             ▼
    ┌─────────────────┐
    │  子智能体 A      │
    │ (后台异步运行)   │
    └────────┬────────┘
             │
             │ 4. 执行任务 (独立上下文)
             │
             ▼
    ┌─────────────────┐
    │ 任务完成        │
    │ 生成结果        │
    └────────┬────────┘
             │
             │ 5. Announcement 通知父智能体
             │
             ▼
    ┌─────────────────┐
    │ 主智能体接收     │
    │ 处理结果并回复   │
    │ 用户            │
    └─────────────────┘
```

#### 6️⃣ 实际对话示例

假设有一个配置好的主智能体 `task-master`：

```json
{
  "agents": {
    "list": [
      {
        "id": "task-master",
        "name": "任务协调器",
        "systemPrompt": "你是任务协调器，可以创建专门的子智能体来处理不同类型的任务。",
        "subagents": {
          "allowAgents": ["coder", "researcher", "analyst"],
          "model": {
            "primary": "anthropic/claude-haiku-4-5"
          }
        }
      },
      {
        "id": "coder",
        "name": "代码专家",
        "systemPrompt": "你是代码专家，专门处理编程任务。",
        "workspace": "~/workspace/coding",
        "tools": {
          "allow": ["read", "write", "edit", "bash"]
        }
      }
    ]
  }
}
```

**对话流程**：

```
👤 用户: "帮我创建一个 React 计数器组件并写测试"

🤖 主智能体 (task-master):
  💭 思考: 这个任务需要代码开发和测试编写，我应该让专门的 coder 来处理

  🔧 调用 sessions_spawn:
  {
    "task": "创建一个 React 计数器组件，包含增加和减少按钮，并编写单元测试",
    "agentId": "coder",
    "model": "anthropic/claude-sonnet-4-5"
  }

  ✅ 返回: "已创建子智能体 'coder' 的会话 (ID: sub-12345)，任务正在后台执行..."

[子智能体 coder 在后台运行]
  📂 读取项目结构
  ✍️  创建 Counter.tsx
  ✍️  创建 Counter.test.tsx
  🧪  运行测试
  ✅  任务完成

  📢 通知主智能体: "子智能体 coder 已完成任务"

🤖 主智能体:
  💭 收到通知，处理结果
  ✅ 回复用户: "已完成！我创建了一个 React 计数器组件并包含单元测试。

    组件位置: ~/workspace/coding/src/Counter.tsx
    测试文件: ~/workspace/coding/src/Counter.test.tsx

    测试结果: ✅ 所有测试通过"
```

### 配置子智能体权限

```typescript
// 文件: src/config/types.agents.ts
interface AgentConfig {
  // ...
  subagents?: {
    // 允许生成的子智能体 ID (白名单)
    // 使用 "*" 允许所有智能体
    allowAgents?: string[];

    // 子智能体的默认模型
    model?: string | {
      primary?: string;
      fallbacks?: string[];
    };
  };
}
```

### 配置示例

```json
{
  "agents": {
    "list": [
      {
        "id": "orchestrator",
        "name": "任务协调器",
        "default": true,
        "subagents": {
          "allowAgents": ["coding-agent", "research-agent", "analysis-agent"],
          "model": {
            "primary": "anthropic/claude-haiku-4-5",
            "fallbacks": ["google/gemini-2.0-flash"]
          }
        }
      },
      {
        "id": "coding-agent",
        "name": "代码助手",
        "workspace": "~/workspace/coding",
        "tools": {
          "allow": ["read", "write", "edit", "bash"]
        }
      },
      {
        "id": "research-agent",
        "name": "研究助手",
        "workspace": "~/workspace/research",
        "tools": {
          "allow": ["web_search", "web_fetch", "read"]
        }
      },
      {
        "id": "analysis-agent",
        "name": "分析助手",
        "workspace": "~/workspace/analysis",
        "tools": {
          "allow": ["read", "bash", "python"]
        }
      }
    ]
  }
}
```

### Sessions Spawn 工具

**文件**: `src/agents/tools/sessions-spawn-tool.ts`

```typescript
interface SessionsSpawnInput {
  agentId?: string;      // 子智能体 ID
  message?: string;      // 初始消息
  mode?: "a2a" | "user"; // 会话模式
}

const sessionsSpawnTool: AgentTool = {
  name: "sessions_spawn",
  description: "创建子智能体会话",
  inputSchema: {
    type: "object",
    properties: {
      agentId: {
        type: "string",
        description: "要生成的子智能体 ID"
      },
      message: {
        type: "string",
        description: "发送给子智能体的初始消息"
      },
      mode: {
        type: "string",
        enum: ["a2a", "user"],
        description: "a2a = 智能体到智能体, user = 用户模式"
      }
    }
  },
  handler: async (input, context) => {
    const { agentId, message, mode = "a2a" } = input;
    const { parentSessionKey, config } = context;

    // 1. 验证权限
    const parentAgentId = resolveAgentIdFromSessionKey(parentSessionKey);
    const allowed = await isSubagentAllowed({
      parentAgentId,
      childAgentId: agentId,
      config,
    });

    if (!allowed) {
      throw new Error(
        `不允许生成子智能体 "${agentId}"`
      );
    }

    // 2. 创建会话
    const subSessionKey = formatSessionKey({
      channel: "subagent",
      accountId: parentAgentId,
      peer: {
        kind: "dm",
        id: agentId,
      },
    });

    const subSession = await createSession({
      key: subSessionKey,
      agentId,
      config,
    });

    // 3. 发送初始消息 (如有)
    if (message) {
      await appendToSessionHistory({
        sessionFile: subSession.id,
        entry: {
          id: crypto.randomUUID(),
          role: "user",
          content: message,
          timestamp: Date.now(),
        },
      });

      // 异步运行子智能体
      runAgentCommand({
        sessionId: subSession.id,
        sessionKey: subSessionKey,
        message,
        config,
      }).catch(err => {
        console.error(`子智能体 ${agentId} 运行失败:`, err);
      });
    }

    // 4. 通知父智能体
    return {
      output: `已创建子智能体 "${agentId}" 的会话 (ID: ${subSession.id})`
    };
  }
};
```

### 权限验证

```typescript
// 文件: src/agents/agent-scope.ts
export async function isSubagentAllowed(params: {
  parentAgentId: string;
  childAgentId: string;
  config?: OpenClawConfig;
}): Promise<boolean> {
  const { parentAgentId, childAgentId, config } = params;

  // 1. 获取父智能体的子智能体配置
  const parentAgent = config?.agents?.list?.find(
    a => a.id === parentAgentId
  );

  if (!parentAgent?.subagents) {
    return false;  // 未配置子智能体
  }

  // 2. 检查白名单
  const allowList = parentAgent.subagents.allowAgents ?? [];
  if (allowList.length === 0) {
    return false;  // 空白名单 = 不允许任何子智能体
  }

  if (allowList.includes("*")) {
    return true;  // * = 允许所有智能体
  }

  return allowList.includes(childAgentId);
}
```

---

## 智能体间通信

### Sessions Send 工具

**文件**: `src/agents/tools/sessions-send-tool.ts`

```typescript
interface SessionsSendInput {
  sessionId: string;      // 目标会话 ID
  message: string;        // 消息内容
  awaitReply?: boolean;   // 是否等待回复
}

const sessionsSendTool: AgentTool = {
  name: "sessions_send",
  description: "发送消息到另一个会话",
  inputSchema: {
    type: "object",
    properties: {
      sessionId: {
        type: "string",
        description: "目标会话 ID"
      },
      message: {
        type: "string",
        description: "要发送的消息"
      },
      awaitReply: {
        type: "boolean",
        description: "是否等待子智能体的回复"
      }
    },
    required: ["sessionId", "message"]
  },
  handler: async (input, context) => {
    const { sessionId, message, awaitReply = false } = input;
    const { currentSessionId, config } = context;

    // 1. 验证目标会话
    const targetSession = await resolveSession({
      sessionId,
      config,
    });

    if (!targetSession) {
      throw new Error(`会话不存在: ${sessionId}`);
    }

    // 2. 验证权限 (只能发送到自己的子智能体)
    const targetAgentId = targetSession.agentId;
    const currentAgentId = resolveAgentIdFromSessionKey(context.sessionKey);
    const isSubagent = await isSubagentAllowed({
      parentAgentId: currentAgentId,
      childAgentId: targetAgentId,
      config,
    });

    if (!isSubagent) {
      throw new Error(
        `无权限发送消息到智能体 "${targetAgentId}"`
      );
    }

    // 3. 添加消息到目标会话
    await appendToSessionHistory({
      sessionFile: sessionId,
      entry: {
        id: crypto.randomUUID(),
        role: "user",
        content: message,
        timestamp: Date.now(),
      },
    });

    // 4. 运行子智能体
    const runPromise = runAgentCommand({
      sessionId,
      sessionKey: targetSession.key,
      message,
      config,
    });

    // 5. 可选: 等待回复
    if (awaitReply) {
      const result = await runPromise;
      const reply = result.payloads?.[0]?.text ?? "";
      return {
        output: `子智能体回复: ${reply}`
      };
    }

    return {
      output: `消息已发送到会话 ${sessionId}`
    };
  }
};
```

### Sessions History 工具

```typescript
interface SessionsHistoryInput {
  sessionId: string;
  limit?: number;
}

const sessionsHistoryTool: AgentTool = {
  name: "sessions_history",
  description: "获取会话历史",
  inputSchema: {
    type: "object",
    properties: {
      sessionId: { type: "string" },
      limit: { type: "number" }
    },
    required: ["sessionId"]
  },
  handler: async (input, context) => {
    const { sessionId, limit = 50 } = input;
    const { config } = context;

    // 1. 验证权限
    const targetSession = await resolveSession({ sessionId, config });
    if (!targetSession) {
      throw new Error(`会话不存在: ${sessionId}`);
    }

    // 2. 加载历史
    const history = await loadSessionHistory({
      sessionFile: sessionId,
      limit,
    });

    // 3. 格式化输出
    const formatted = history
      .map(entry => `[${entry.role}] ${entry.content}`)
      .join("\n");

    return {
      output: `会话 ${sessionId} 的历史:\n${formatted}`
    };
  }
};
```

---

## 路由与绑定

### Agent Binding

**文件**: `src/config/types.agents.ts`

```typescript
interface AgentBinding {
  agentId: string;           // 目标智能体 ID
  match: {
    channel: string;         // 渠道 (telegram, discord, 等)
    accountId?: string;      // 账户 ID
    peer?: {
      kind: "dm" | "group" | "channel";
      id: string;
    };
    guildId?: string;        // Discord 服务器 ID
    teamId?: string;         // Slack 团队 ID
  };
}
```

### 配置示例

```json
{
  "agents": {
    "bindings": [
      {
        "agentId": "coding-agent",
        "match": {
          "channel": "discord",
          "guildId": "123456789",
          "peer": {
            "kind": "channel",
            "id": "987654321"
          }
        }
      },
      {
        "agentId": "support-agent",
        "match": {
          "channel": "telegram",
          "peer": {
            "kind": "dm",
            "id": "*"
          }
        }
      },
      {
        "agentId": "moderator-agent",
        "match": {
          "channel": "discord",
          "peer": {
            "kind": "group",
            "id": "*"
          }
        }
      }
    ]
  }
}
```

### 路由解析

```typescript
// 文件: src/routing/resolve-route.ts
export function resolveAgentIdForMessage(params: {
  channel: string;
  accountId?: string;
  peer: {
    kind: "dm" | "group" | "channel";
    id: string;
  };
  guildId?: string;
  teamId?: string;
  config?: OpenClawConfig;
}): string | undefined {
  const { channel, accountId, peer, guildId, teamId, config } = params;

  // 1. 查找匹配的绑定
  const bindings = config?.agents?.bindings ?? [];

  for (const binding of bindings) {
    const { agentId, match } = binding;

    // 检查渠道
    if (match.channel !== channel) continue;

    // 检查账户
    if (match.accountId && match.accountId !== accountId) continue;

    // 检查对端
    if (match.peer) {
      if (match.peer.kind !== peer.kind) continue;
      if (match.peer.id !== "*" && match.peer.id !== peer.id) continue;
    }

    // 检查服务器/团队
    if (match.guildId && match.guildId !== guildId) continue;
    if (match.teamId && match.teamId !== teamId) continue;

    return agentId;
  }

  // 2. 未找到匹配, 返回默认智能体
  return config?.agents?.list?.find(a => a.default)?.id;
}
```

---

## 智能体协调

### 任务分配模式

#### 1. 主从模式 (Master-Worker)

```typescript
// 主智能体分配任务给子智能体
const masterAgent = {
  name: "task-master",
  systemPrompt: `
你是任务协调器。当收到复杂任务时:
1. 分解任务为子任务
2. 使用 sessions_spawn 为每个子任务创建专门的子智能体
3. 使用 sessions_send 发送任务描述
4. 等待所有子智能体完成
5. 汇总结果并返回给用户

可用的子智能体:
- coding-agent: 代码开发和调试
- research-agent: 信息收集和分析
- analysis-agent: 数据处理和可视化
`,
  subagents: {
    allowAgents: ["coding-agent", "research-agent", "analysis-agent"],
  },
};
```

#### 2. 协作模式 (Collaborative)

```typescript
// 子智能体之间协作
const collaboratorConfig = {
  subagents: {
    allowAgents: ["*"],  // 允许任意子智能体
  },
};
```

#### 3. 层级模式 (Hierarchical)

```typescript
// 多层智能体结构
const hierarchicalConfig = [
  {
    id: "ceo-agent",
    subagents: {
      allowAgents: ["manager-agent-1", "manager-agent-2"],
    },
  },
  {
    id: "manager-agent-1",
    subagents: {
      allowAgents: ["worker-agent-a", "worker-agent-b"],
    },
  },
  {
    id: "worker-agent-a",
    // 没有 subagents 配置 = 叶子节点
  },
];
```

### 消息传递

```typescript
// 文件: src/agents/subagent-announce-queue.ts
export class SubagentAnnounceQueue {
  private queue = new Map<string, string[]>();

  // 注册通知队列
  register(sessionId: string, targetSessionId: string): void {
    if (!this.queue.has(sessionId)) {
      this.queue.set(sessionId, []);
    }
    this.queue.get(sessionId)!.push(targetSessionId);
  }

  // 发送通知
  async announce(params: {
    fromSessionId: string;
    message: string;
  }): Promise<void> {
    const { fromSessionId, message } = params;
    const targets = this.queue.get(fromSessionId) ?? [];

    for (const targetSessionId of targets) {
      await sessionsSendTool.handler({
        sessionId: targetSessionId,
        message,
      }, {
        currentSessionId: fromSessionId,
      });
    }
  }
}
```

---

## 最佳实践

### 1. 子智能体设计

- **专一职责**: 每个子智能体专注于特定领域
- **清晰接口**: 定义明确的输入输出格式
- **独立工作空间**: 每个子智能体有独立的工作目录

### 2. 权限控制

```json
{
  "subagents": {
    "allowAgents": ["specific-agent-1", "specific-agent-2"],
    "model": {
      "primary": "anthropic/claude-haiku-4-5"
    }
  }
}
```

### 3. 错误处理

```typescript
try {
  const result = await sessionsSendTool.handler({
    sessionId: subSessionId,
    message: task,
    awaitReply: true,
  }, context);
} catch (err) {
  // 子智能体失败, 回退到主智能体处理
  return await handleTaskLocally(task);
}
```

### 4. 资源管理

```typescript
// 定期清理空闲的子会话
setInterval(async () => {
  const idleMs = 30 * 60 * 1000;  // 30 分钟
  await cleanupOldSessions({
    olderThanMs: idleMs,
  });
}, 5 * 60 * 1000);  // 每 5 分钟检查一次
```

---

## 子智能体关键特性总结

基于上述机制，OpenClaw 的子智能体系统具有以下核心特性：

### ✅ 自动创建
- **LLM 自主决策**：主智能体根据任务需求自主决定何时创建子智能体
- **动态生成**：无需预先配置，运行时按需创建
- **即时响应**：创建后立即返回，不阻塞主智能体

### 🔒 权限控制
- **白名单机制**：通过 `subagents.allowAgents` 配置允许的子智能体
- **层级验证**：子智能体本身不能再创建子智能体（防止无限递归）
- **细粒度控制**：可以为每个子智能体指定不同的模型和参数

### ⚡ 异步执行
- **后台运行**：子智能体在独立通道中异步执行，不阻塞父智能体
- **独立上下文**：每个子智能体有独立的会话历史和上下文窗口
- **并发处理**：可以同时创建多个子智能体处理不同的子任务

### 📢 结果通知
- **自动回传**：子智能体完成后自动通过 announcement 机制通知父智能体
- **结果汇总**：父智能体可以等待或立即处理子智能体的结果
- **错误处理**：子智能体失败时，父智能体可以回退到本地处理

### 🎯 实际应用场景

#### 1. 任务分解与并行处理
```
复杂任务
  ├─→ 子智能体 A: 数据收集
  ├─→ 子智能体 B: 数据分析  
  └─→ 子智能体 C: 可视化生成
```

#### 2. 专长协作
```
主智能体 (协调器)
  ├─→ coding-agent: 代码开发
  ├─→ research-agent: 文献调研
  └─→ analyst-agent: 数据分析
```

#### 3. 层级管理
```
CEO Agent
  ├─→ Manager Agent 1
  │   ├─→ Worker Agent A
  │   └─→ Worker Agent B
  └─→ Manager Agent 2
      └─→ Worker Agent C
```

---

## 下一步

继续学习以下文档:
- **[08-agent-安全机制.md](./08-agent-安全机制.md)** - 探索安全和容错机制
- **[09-agent-扩展系统.md](./09-agent-扩展系统.md)** - 学习 Skills 和插件系统
