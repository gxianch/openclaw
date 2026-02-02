# OpenClaw Agent 工具系统详解

## 目录
- [工具系统概览](#工具系统概览)
- [Pi Tools](#pi-tools)
- [OpenClaw Tools](#openclaw-tools)
- [工具策略与安全](#工具策略与安全)
- [工具定义与创建](#工具定义与创建)
- [工具执行流程](#工具执行流程)

---

## 工具系统概览

OpenClaw Agent 的工具系统基于 **`@mariozechner/pi-ai`** SDK,并扩展了大量自定义工具。

```
┌─────────────────────────────────────────────────────────┐
│                     工具系统架构                          │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌───────────────────────────────────────────────────┐  │
│  │              Pi Tools (核心工具)                   │  │
│  │  • read - 读取文件                                 │  │
│  │  • write - 写入文件                                │  │
│  │  • edit - 编辑文件                                 │  │
│  │  • bash - 执行命令                                 │  │
│  │  • ask_confirm - 请求确认                          │  │
│  └───────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌───────────────────────────────────────────────────┐  │
│  │          OpenClaw Tools (扩展工具)                 │  │
│  │  • 消息工具 (telegram_send, whatsapp_send, ...)    │  │
│  │  • 会话工具 (sessions_spawn, sessions_send, ...)    │  │
│  │  • 系统工具 (memory_search, gateway_status, ...)    │  │
│  │  • Web 工具 (web_search, web_fetch, ...)           │  │
│  │  • 浏览器工具 (browser_navigate, ...)              │  │
│  └───────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌───────────────────────────────────────────────────┐  │
│  │            工具策略与安全层                         │  │
│  │  • 白名单/黑名单过滤                               │  │
│  │  • 沙箱路径验证                                    │  │
│  │  • 命令执行权限检查                                │  │
│  │  • 工具结果格式化                                  │  │
│  └───────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌───────────────────────────────────────────────────┐  │
│  │               Agent Runner                         │  │
│  │  (将工具注册到 PI SDK 并处理调用)                   │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## Pi Tools

### 核心工具 (来自 `@mariozechner/pi-coding-agent`)

#### 1. Read Tool

```typescript
// 文件: src/agents/pi-tools.read.ts
interface ReadToolInput {
  file_path: string;
  start_line?: number;
  end_line?: number;
}

const readTool = {
  name: "read",
  description: "读取文件内容",
  inputSchema: {
    type: "object",
    properties: {
      file_path: {
        type: "string",
        description: "文件路径"
      },
      start_line: {
        type: "number",
        description: "起始行号 (可选)"
      },
      end_line: {
        type: "number",
        description: "结束行号 (可选)"
      }
    },
    required: ["file_path"]
  }
};
```

**安全机制**:
- 沙箱路径验证 (`assertSandboxPath`)
- 防止路径遍历攻击
- 支持工作空间别名 (`@workspace`)

#### 2. Write Tool

```typescript
interface WriteToolInput {
  file_path: string;
  content: string;
}

const writeTool = {
  name: "write",
  description: "写入文件内容",
  inputSchema: {
    type: "object",
    properties: {
      file_path: { type: "string" },
      content: { type: "string" }
    },
    required: ["file_path", "content"]
  }
};
```

**安全机制**:
- 创建目录 (如需要)
- 原子写入 (临时文件 + 重命名)
- 备份现有文件

#### 3. Edit Tool

```typescript
interface EditToolInput {
  file_path: string;
  old_string: string;
  new_string: string;
  replace_all?: boolean;
}

const editTool = {
  name: "edit",
  description: "编辑文件内容 (查找替换)",
  inputSchema: {
    type: "object",
    properties: {
      file_path: { type: "string" },
      old_string: { type: "string" },
      new_string: { type: "string" },
      replace_all: { type: "boolean" }
    },
    required: ["file_path", "old_string", "new_string"]
  }
};
```

**安全机制**:
- 精确匹配 (防止误替换)
- 备份原始文件
- 支持批量替换

#### 4. Bash Tool

```typescript
interface BashToolInput {
  command: string;
  cwd?: string;
  env?: Record<string, string>;
  timeout?: number;
  background?: boolean;
}

const bashTool = {
  name: "bash",
  description: "执行 Shell 命令",
  inputSchema: {
    type: "object",
    properties: {
      command: {
        type: "string",
        description: "要执行的命令"
      },
      cwd: {
        type: "string",
        description: "工作目录"
      },
      env: {
        type: "object",
        description: "环境变量"
      },
      timeout: {
        type: "number",
        description: "超时时间 (毫秒)"
      },
      background: {
        type: "boolean",
        description: "后台运行"
      }
    },
    required: ["command"]
  }
};
```

**安全机制**:
- 白名单命令 (`safeBins`)
- 提权控制 (`elevated`)
- 超时保护
- PTY 隔离 (交互式命令)
- 后台任务管理

---

## OpenClaw Tools

### 消息工具

#### Telegram Send

```typescript
// 文件: src/agents/tools/telegram-actions.ts
interface TelegramSendInput {
  target: string | string[];
  message?: string;
  media?: string;
  parseMode?: "markdown" | "html";
  silent?: boolean;
}

const telegramSendTool = {
  name: "telegram_send",
  description: "发送 Telegram 消息",
  inputSchema: {
    type: "object",
    properties: {
      target: {
        oneOf: [
          { type: "string" },
          { type: "array", items: { type: "string" } }
        ],
        description: "聊天 ID 或用户名"
      },
      message: { type: "string" },
      media: { type: "string" },
      silent: { type: "boolean" }
    },
    required: ["target"]
  }
};
```

类似工具:
- `whatsapp_send`
- `discord_send`
- `slack_send`
- `signal_send`

### 会话工具

#### Sessions Spawn

```typescript
// 文件: src/agents/tools/sessions-spawn-tool.ts
interface SessionsSpawnInput {
  agentId?: string;
  message?: string;
  mode?: "a2a" | "user";
}

const sessionsSpawnTool = {
  name: "sessions_spawn",
  description: "创建子智能体会话",
  inputSchema: {
    type: "object",
    properties: {
      agentId: {
        type: "string",
        description: "子智能体 ID"
      },
      message: {
        type: "string",
        description: "初始消息"
      },
      mode: {
        type: "string",
        enum: ["a2a", "user"],
        description: "会话模式"
      }
    }
  }
};
```

**安全机制**:
- 子智能体白名单 (`subagents.allowAgents`)
- 跨智能体访问控制
- 会话生命周期管理

其他会话工具:
- `sessions_list` - 列出会话
- `sessions_send` - 发送消息到会话
- `sessions_history` - 获取会话历史

### 系统工具

#### Memory Search

```typescript
// 文件: src/agents/tools/memory-tool.ts
interface MemorySearchInput {
  query: string;
  limit?: number;
}

const memorySearchTool = {
  name: "memory_search",
  description: "搜索内存中的笔记",
  inputSchema: {
    type: "object",
    properties: {
      query: {
        type: "string",
        description: "搜索查询"
      },
      limit: {
        type: "number",
        description: "结果数量限制"
      }
    },
    required: ["query"]
  }
};
```

其他系统工具:
- `gateway_status` - Gateway 状态
- `nodes_tool` - 节点管理
- `session_status_tool` - 会话状态

### Web 工具

#### Web Search

```typescript
// 文件: src/agents/tools/web-search.ts
interface WebSearchInput {
  query: string;
  numResults?: number;
  safeSearch?: boolean;
}

const webSearchTool = {
  name: "web_search",
  description: "执行 Web 搜索",
  inputSchema: {
    type: "object",
    properties: {
      query: {
        type: "string",
        description: "搜索查询"
      },
      numResults: {
        type: "number",
        description: "结果数量 (默认 10)"
      },
      safeSearch: {
        type: "boolean",
        description: "安全搜索"
      }
    },
    required: ["query"]
  }
};
```

**支持提供商**:
- Brave Search API
- Google Search API
- Bing Search API

#### Web Fetch

```typescript
interface WebFetchInput {
  url: string;
  format?: "markdown" | "text" | "html";
  withImages?: boolean;
}

const webFetchTool = {
  name: "web_fetch",
  description: "获取网页内容",
  inputSchema: {
    type: "object",
    properties: {
      url: { type: "string" },
      format: {
        type: "string",
        enum: ["markdown", "text", "html"]
      },
      withImages: { type: "boolean" }
    },
    required: ["url"]
  }
};
```

**安全机制**:
- SSRF 防护 (限制内网访问)
- 域名白名单/黑名单
- 内容大小限制

### 浏览器工具

```typescript
interface BrowserNavigateInput {
  url: string;
  screenshot?: boolean;
}

const browserNavigateTool = {
  name: "browser_navigate",
  description: "使用浏览器导航到 URL",
  inputSchema: {
    type: "object",
    properties: {
      url: { type: "string" },
      screenshot: { type: "boolean" }
    },
    required: ["url"]
  }
};
```

**特点**:
- 运行在独立 Docker 容器
- 无头浏览器 (Puppeteer/Playwright)
- 支持 VNC 远程桌面
- 自动清理

---

## 工具策略与安全

### 策略配置

```typescript
interface ToolPolicy {
  // 允许列表 (白名单)
  allow?: string[];

  // 拒绝列表 (黑名单)
  deny?: string[];

  // Bash 特定策略
  bash?: {
    elevated?: "on" | "off" | "ask" | "full";
    safeBins?: string[];
  };

  // Web 特定策略
  web?: {
    enabled?: boolean;
    allowDomains?: string[];
    blockDomains?: string[];
  };
}
```

### 策略评估

```typescript
// 文件: src/agents/pi-tools.policy.ts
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

  // 1. 白名单模式
  if (policy.allow && policy.allow.length > 0) {
    const isAllowAll = policy.allow.includes("*");
    if (!isAllowAll) {
      return tools.filter(tool =>
        policy.allow!.includes(tool.name)
      );
    }
  }

  // 2. 黑名单过滤
  if (policy.deny && policy.deny.length > 0) {
    tools = tools.filter(tool =>
      !policy.deny!.includes(tool.name)
    );
  }

  // 3. Bash 工具特殊处理
  const bashTool = tools.find(t => t.name === "bash");
  if (bashTool && policy.bash) {
    bashTool.config.elevated = policy.bash.elevated ?? "off";
    bashTool.config.safeBins = policy.bash.safeBins ?? [];
  }

  // 4. Web 工具特殊处理
  const webTools = ["web_search", "web_fetch"];
  if (policy.web?.enabled === false) {
    tools = tools.filter(t => !webTools.includes(t.name));
  }

  return tools;
}
```

### 沙箱路径验证

```typescript
// 文件: src/agents/sandbox-paths.ts
export function assertSandboxPath(params: {
  filePath: string;
  sandboxContext?: SandboxContext;
  agentId: string;
}): void {
  const { filePath, sandboxContext } = params;

  if (!sandboxContext?.enabled) {
    // 沙箱未启用, 不做限制
    return;
  }

  // 解析路径
  const resolved = path.resolve(filePath);

  // 检查是否在允许的范围内
  const allowedPaths = [
    sandboxContext.workspaceDir,
    sandboxContext.agentWorkspaceMount,
    "/tmp",  // 临时目录
  ];

  const isAllowed = allowedPaths.some(allowed =>
    resolved.startsWith(allowed)
  );

  if (!isAllowed) {
    throw new Error(
      `路径 "${filePath}" 不在沙箱允许范围内`
    );
  }
}
```

---

## 工具定义与创建

### 标准工具定义

```typescript
interface AgentTool {
  name: string;
  description: string;
  inputSchema: {
    type: "object";
    properties: Record<string, unknown>;
    required?: string[];
  };
  handler: (input: unknown) => Promise<ToolResult>;
}

type ToolResult =
  | { output: string }
  | { outputs: string[] }
  | { error: string };
```

### 创建自定义工具

```typescript
// 示例: 创建一个天气查询工具
const weatherTool: AgentTool = {
  name: "get_weather",
  description: "获取指定城市的天气信息",
  inputSchema: {
    type: "object",
    properties: {
      city: {
        type: "string",
        description: "城市名称"
      },
      unit: {
        type: "string",
        enum: ["celsius", "fahrenheit"],
        description: "温度单位"
      }
    },
    required: ["city"]
  },
  handler: async (input) => {
    const { city, unit = "celsius" } = input as {
      city: string;
      unit?: string;
    };

    try {
      // 调用天气 API
      const response = await fetch(
        `https://api.weather.com/city/${city}?unit=${unit}`
      );
      const data = await response.json();

      return {
        output: `${city} 的天气: ${data.condition}, ${data.temperature}°${unit[0].toUpperCase()}`
      };
    } catch (err) {
      return {
        error: `获取天气失败: ${err.message}`
      };
    }
  }
};
```

### 注册工具

```typescript
// 文件: src/agents/pi-tools.ts
export async function createPiTools(params: {
  config?: OpenClawConfig;
  agentId: string;
  sessionKey?: string;
  sandboxContext?: SandboxContext;
}): Promise<AnyAgentTool[]> {
  const { config, agentId, sessionKey, sandboxContext } = params;

  // 1. 核心 Pi Tools
  const tools = [
    createReadTool(config, sandboxContext),
    createWriteTool(config, sandboxContext),
    createEditTool(config, sandboxContext),
    createExecTool(config, agentId, sandboxContext),
    createProcessTool(config, agentId, sandboxContext),
  ];

  // 2. OpenClaw 工具
  const openClawTools = await createOpenClawTools({
    config,
    agentId,
    sessionKey,
    sandboxContext,
  });
  tools.push(...openClawTools);

  // 3. 渠道特定工具
  const channelTools = await listChannelAgentTools({
    config,
    agentId,
  });
  tools.push(...channelTools);

  // 4. 应用策略过滤
  const policy = resolveToolPolicy(config, agentId, sessionKey);
  const filtered = filterToolsByPolicy(tools, policy, {
    agentId,
    sessionKey,
    isSandboxed: !!sandboxContext?.enabled,
  });

  return filtered;
}
```

---

## 工具执行流程

```
┌─────────────────────────────────────────────────────────┐
│                   工具调用流程                            │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  1. LLM 返回工具调用                                      │
│     {                                                     │
│       "type": "tool_use",                                │
│       "name": "bash",                                    │
│       "input": { "command": "ls -la" }                   │
│     }                                                     │
│                           │                               │
│  2. 工具参数解析                                          │
│     ├─ 验证 schema                                       │
│     ├─ 规范化参数                                        │
│     └─ 类型转换                                          │
│                           │                               │
│  3. 策略检查                                              │
│     ├─ 白名单检查                                        │
│     ├─ 黑名单检查                                        │
│     ├─ 沙箱路径验证                                      │
│     └─ 权限检查                                          │
│                           │                               │
│  4. 工具执行                                              │
│     ├─ 执行命令 / API 调用                               │
│     ├─ 超时控制                                          │
│     └─ 错误处理                                          │
│                           │                               │
│  5. 结果格式化                                            │
│     ├─ 文本输出                                          │
│     ├─ 结构化数据                                        │
│     └─ 错误信息                                          │
│                           │                               │
│  6. 返回给 LLM                                           │
│     {                                                     │
│       "type": "tool_result",                             │
│       "tool_use_id": "...",                              │
│       "content": "输出内容"                               │
│     }                                                     │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

### 工具结果处理

```typescript
// 文件: src/agents/pi-embedded-subscribe.handlers.tools.ts
export async function handleToolCall(params: {
  toolCall: ToolCall;
  tools: Record<string, AgentTool>;
  sandboxContext?: SandboxContext;
}): Promise<ToolResult> {
  const { toolCall, tools, sandboxContext } = params;

  // 1. 查找工具
  const tool = tools[toolCall.name];
  if (!tool) {
    return {
      error: `未知工具: ${toolCall.name}`
    };
  }

  // 2. 解析输入
  let input: unknown;
  try {
    input = JSON.parse(toolCall.input);
  } catch {
    return {
      error: "无效的 JSON 输入"
    };
  }

  // 3. 策略检查
  if (isToolDenied(tool.name, sandboxContext)) {
    return {
      error: `工具 "${toolCall.name}" 被策略阻止`
    };
  }

  // 4. 执行工具
  try {
    const result = await tool.handler(input);
    return result;
  } catch (err) {
    return {
      error: `工具执行失败: ${err.message}`
    };
  }
}
```

---

## 下一步

继续学习以下文档:
- **[05-agent-沙箱隔离.md](./05-agent-沙箱隔离.md)** - 学习沙箱系统和隔离机制
- **[06-agent-会话管理.md](./06-agent-会话管理.md)** - 探索会话管理和上下文压缩
