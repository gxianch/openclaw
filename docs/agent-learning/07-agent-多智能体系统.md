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

## 下一步

继续学习以下文档:
- **[08-agent-安全机制.md](./08-agent-安全机制.md)** - 探索安全和容错机制
- **[09-agent-扩展系统.md](./09-agent-扩展系统.md)** - 学习 Skills 和插件系统
