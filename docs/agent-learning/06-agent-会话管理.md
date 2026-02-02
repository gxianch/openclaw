# OpenClaw Agent 会话管理详解

## 目录
- [会话系统概览](#会话系统概览)
- [会话生命周期](#会话生命周期)
- [历史记录管理](#历史记录管理)
- [上下文压缩](#上下文压缩)
- [会话持久化](#会话持久化)
- [会话最佳实践](#会话最佳实践)

---

## 会话系统概览

OpenClaw Agent 的会话系统管理每个对话的完整生命周期,包括历史记录、上下文管理和持久化。

```
┌─────────────────────────────────────────────────────────┐
│                    会话系统架构                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  会话键 (Session Key)                                     │
│  格式: {channel}:{accountId}:{peerId}[:{extra}]           │
│  例如: telegram:123456:987654321                          │
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │              会话存储层                           │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │    内存存储 (运行时)                      │    │    │
│  │  │  • 活跃会话缓存                          │    │    │
│  │  │  • 快速访问                              │    │    │
│  │  └─────────────────────────────────────────┘    │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │    持久化存储 (~/.openclaw/sessions/)    │    │    │
│  │  │  • JSONL 格式                            │    │    │
│  │  │  • 压缩历史                              │    │    │
│  │  │  • 索引文件                              │    │    │
│  │  └─────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────┘    │
│                           │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              会话管理层                           │    │
│  │  • 创建 / 恢复 / 销毁                             │    │
│  │  • 消息追加 / 查询                                │    │
│  │  • 历史压缩 / 清理                                │    │
│  └─────────────────────────────────────────────────┘    │
│                           │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              上下文管理层                         │    │
│  │  • Token 计算                                    │    │
│  │  • 压缩策略                                      │    │
│  │  • 窗口保护                                      │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## 会话生命周期

### 会话键 (Session Key)

```typescript
// 文件: src/routing/session-key.ts
export interface SessionKeyComponents {
  channel: string;      // 渠道 (telegram, discord, 等)
  accountId?: string;   // 账户 ID
  peer: {              // 对端信息
    kind: "dm" | "group" | "channel";
    id: string;
  };
  guildId?: string;     // 服务器 ID (Discord)
  teamId?: string;      // 团队 ID (Slack)
}

export function formatSessionKey(
  components: SessionKeyComponents
): string {
  const { channel, accountId, peer, guildId, teamId } = components;

  const parts = [
    channel,
    accountId ?? "default",
    `${peer.kind}:${peer.id}`,
  ];

  if (guildId) parts.push(guildId);
  if (teamId) parts.push(teamId);

  return parts.join(":");
}

// 示例
// "telegram:123456:dm:987654321"
// "discord:bot123:guild:channel:456789"
```

### 会话创建

```typescript
// 文件: src/config/sessions.ts
export interface SessionEntry {
  id: string;           // 会话 ID (UUID)
  key: string;          // 会话键
  agentId: string;      // 关联的 Agent ID
  created: number;      // 创建时间戳
  updated: number;      // 更新时间戳
  lastActive: number;   // 最后活跃时间
  model: {              // 使用的模型
    provider: string;
    model: string;
  };
  systemPromptReport?: SessionSystemPromptReport;
  metadata?: Record<string, unknown>;
}

export async function createSession(params: {
  key: string;
  agentId: string;
  config?: OpenClawConfig;
}): Promise<SessionEntry> {
  const { key, agentId, config } = params;

  const session: SessionEntry = {
    id: crypto.randomUUID(),
    key,
    agentId,
    created: Date.now(),
    updated: Date.now(),
    lastActive: Date.now(),
    model: {
      provider: "anthropic",  // 从配置读取
      model: "claude-sonnet-4-5",
    },
  };

  // 持久化
  await updateSessionStore(config, async (store) => {
    store[session.id] = session;
  });

  return session;
}
```

### 会话恢复

```typescript
export async function resolveSession(params: {
  sessionKey?: string;
  sessionId?: string;
  config?: OpenClawConfig;
}): Promise<SessionEntry | undefined> {
  const { sessionKey, sessionId, config } = params;

  // 1. 按 ID 查找
  if (sessionId) {
    const store = await loadSessionStore(config);
    return store[sessionId];
  }

  // 2. 按 Key 查找
  if (sessionKey) {
    const store = await loadSessionStore(config);
    return Object.values(store).find(
      s => s.key === sessionKey
    );
  }

  return undefined;
}
```

### 会话更新

```typescript
export async function updateSession(params: {
  sessionId: string;
  updates: Partial<SessionEntry>;
  config?: OpenClawConfig;
}): Promise<void> {
  const { sessionId, updates, config } = params;

  await updateSessionStore(config, async (store) => {
    const session = store[sessionId];
    if (!session) {
      throw new Error(`会话不存在: ${sessionId}`);
    }

    // 合并更新
    Object.assign(session, updates, {
      updated: Date.now(),
      lastActive: Date.now(),
    });
  });
}
```

---

## 历史记录管理

### 历史格式

```typescript
// 文件: src/config/sessions/types.ts
export interface SessionHistory {
  sessionId: string;
  entries: SessionEntry[];
}

export type SessionEntryRole = "user" | "assistant" | "system" | "tool";

export interface SessionEntry {
  id: string;            // 条目 ID
  role: SessionEntryRole;
  content?: string;      // 文本内容
  toolCalls?: ToolCall[]; // 工具调用
  toolResultId?: string;  // 工具结果 ID
  timestamp: number;     // 时间戳
  tokens?: number;       // Token 计数
}
```

### 历史文件

```
~/.openclaw/sessions/
├── {sessionKey}.jsonl          # 主历史文件
├── {sessionKey}.index.json     # 索引文件
└── {sessionKey}.compact.jsonl  # 压缩历史 (如存在)
```

**JSONL 格式**:

```jsonl
{"id":"1","role":"user","content":"Hello","timestamp":1735689600000}
{"id":"2","role":"assistant","content":"Hi there!","timestamp":1735689601000}
{"id":"3","role":"user","content":"How are you?","timestamp":1735689602000}
```

### 历史加载

```typescript
// 文件: src/agents/pi-embedded-runner/history.ts
export async function loadSessionHistory(params: {
  sessionFile: string;
  limit?: number;
}): Promise<SessionEntry[]> {
  const { sessionFile, limit } = params;

  // 1. 读取 JSONL 文件
  const lines = await fs.readFile(sessionFile, "utf-8")
    .then(content => content.trim().split("\n"));

  // 2. 解析每行
  const entries: SessionEntry[] = [];
  for (const line of lines) {
    try {
      const entry = JSON.parse(line);
      entries.push(entry);
    } catch {
      // 跳过无效行
    }
  }

  // 3. 应用限制
  if (limit && limit > 0) {
    return entries.slice(-limit);
  }

  return entries;
}
```

### 历史追加

```typescript
export async function appendToSessionHistory(params: {
  sessionFile: string;
  entry: SessionEntry;
}): Promise<void> {
  const { sessionFile, entry } = params;

  // 1. 序列化条目
  const line = JSON.stringify(entry) + "\n";

  // 2. 追加到文件
  await fs.appendFile(sessionFile, line, "utf-8");
}
```

---

## 上下文压缩

### 压缩触发条件

```typescript
// 文件: src/agents/context-window-guard.ts
export interface ContextWindowInfo {
  provider: string;
  modelId: string;
  contextWindow: number;    // 总上下文窗口
  systemPromptTokens: number;
  historyTokens: number;
  maxTokens: number;        // 最大输出 Token
  usedTokens: number;
  availableTokens: number;
  usagePercent: number;     // 使用百分比
  source: "model" | "config" | "default";
}

export function shouldCompactHistory(
  ctxInfo: ContextWindowInfo
): boolean {
  // 触发压缩的条件:
  // 1. 使用超过 90%
  // 2. 可用 Token 少于 2000
  return (
    ctxInfo.usagePercent > 90 ||
    ctxInfo.availableTokens < 2000
  );
}
```

### 压缩策略

```typescript
// 文件: src/agents/compaction.ts
export interface CompactionStrategy {
  keepRecent?: number;      // 保留最近 N 条
  keepSystem?: boolean;     // 保留系统提示
  summarize?: boolean;       // 是否总结旧消息
  summaryPrompt?: string;    // 总结提示
}

export async function compactEmbeddedPiSessionDirect(params: {
  sessionId: string;
  sessionKey?: string;
  sessionFile: string;
  workspaceDir: string;
  agentDir: string;
  config?: OpenClawConfig;
  provider: string;
  model: string;
  thinkLevel: ThinkLevel;
  reasoningLevel?: ReasoningLevel;
  bashElevated?: string;
  extraSystemPrompt?: string;
  ownerNumbers?: string[];
}): Promise<EmbeddedPiCompactResult> {
  const { sessionFile, model } = params;

  // 1. 加载历史
  const history = await loadSessionHistory({ sessionFile });

  // 2. 确定保留策略
  const strategy: CompactionStrategy = {
    keepRecent: 20,  // 保留最近 20 条
    keepSystem: true,
    summarize: true,
  };

  // 3. 分割历史
  const recentEntries = history.slice(-strategy.keepRecent!);
  const oldEntries = history.slice(0, -strategy.keepRecent!);

  // 4. 总结旧消息
  let summary: string | undefined;
  if (strategy.summarize && oldEntries.length > 0) {
    summary = await summarizeHistory(oldEntries, model);
  }

  // 5. 构建新历史
  const newHistory: SessionEntry[] = [];

  // 添加系统提示
  if (strategy.keepSystem) {
    const systemEntry = history.find(e => e.role === "system");
    if (systemEntry) {
      newHistory.push(systemEntry);
    }
  }

  // 添加总结 (如有)
  if (summary) {
    newHistory.push({
      id: crypto.randomUUID(),
      role: "system",
      content: `之前的对话总结:\n${summary}`,
      timestamp: Date.now(),
    });
  }

  // 添加最近消息
  newHistory.push(...recentEntries);

  // 6. 备份旧历史
  const backupFile = `${sessionFile}.backup`;
  await fs.copyFile(sessionFile, backupFile);

  // 7. 写入新历史
  await writeSessionHistory(sessionFile, newHistory);

  return {
    ok: true,
    compacted: true,
    result: {
      summary: summary ?? "无总结",
      firstKeptEntryId: newHistory[0]?.id,
      tokensBefore: countTokens(history),
      tokensAfter: countTokens(newHistory),
    },
  };
}
```

### 总结提示

```typescript
async function summarizeHistory(
  entries: SessionEntry[],
  model: string
): Promise<string> {
  // 1. 构建总结提示
  const historyText = entries
    .map(e => `${e.role}: ${e.content}`)
    .join("\n");

  const prompt = `
请总结以下对话历史,保留关键信息、决策和上下文。
总结应该简洁但足够详细,以便在需要时恢复上下文。

对话历史:
${historyText}

总结:
`;

  // 2. 调用 LLM 生成总结
  const result = await runEmbeddedPiAgent({
    ...,
    prompt,
    disableTools: true,
  });

  return result.payloads?.[0]?.text ?? "";
}
```

---

## 会话持久化

### 存储结构

```typescript
// 文件: src/config/sessions.ts
export interface SessionStore {
  [sessionId: string]: SessionEntry;
}

export async function loadSessionStore(
  config?: OpenClawConfig
): Promise<SessionStore> {
  const storePath = resolveSessionStorePath(config);

  try {
    const data = await fs.readFile(storePath, "utf-8");
    return JSON.parse(data);
  } catch {
    // 不存在则返回空存储
    return {};
  }
}

export async function saveSessionStore(
  store: SessionStore,
  config?: OpenClawConfig
): Promise<void> {
  const storePath = resolveSessionStorePath(config);

  await fs.writeFile(
    storePath,
    JSON.stringify(store, null, 2),
    "utf-8"
  );
}

export async function updateSessionStore(
  config: OpenClawConfig | undefined,
  updater: (store: SessionStore) => Promise<void>
): Promise<void> {
  // 使用写锁防止并发冲突
  const lock = await acquireSessionLock();

  try {
    const store = await loadSessionStore(config);
    await updater(store);
    await saveSessionStore(store, config);
  } finally {
    await releaseSessionLock(lock);
  }
}
```

### 会话清理

```typescript
export async function cleanupOldSessions(params: {
  config?: OpenClawConfig;
  olderThanMs: number;
}): Promise<number> {
  const { config, olderThanMs } = params;

  let cleaned = 0;

  await updateSessionStore(config, async (store) => {
    const now = Date.now();
    const threshold = now - olderThanMs;

    for (const [sessionId, session] of Object.entries(store)) {
      if (session.lastActive < threshold) {
        // 删除历史文件
        await deleteSessionHistory(sessionId);

        // 删除会话条目
        delete store[sessionId];
        cleaned++;
      }
    }
  });

  return cleaned;
}
```

---

## 会话最佳实践

### 1. 会话隔离

```typescript
// 为不同用户/群组使用不同的会话键
const sessionKey = formatSessionKey({
  channel: "telegram",
  accountId: "bot123",
  peer: {
    kind: "dm",
    id: userId,
  },
});
```

### 2. 历史管理

```json
{
  "agents": {
    "defaults": {
      "history": {
        "limit": 100,              // 最大历史条目数
        "compactThreshold": 90,    // 压缩阈值 (百分比)
        "minTokens": 2000          // 最小可用 Token
      }
    }
  }
}
```

### 3. 定期清理

```typescript
// 清理 30 天未活跃的会话
await cleanupOldSessions({
  config,
  olderThanMs: 30 * 24 * 60 * 60 * 1000,
});
```

### 4. 会话备份

```typescript
// 定期备份会话数据
const backupDir = path.join(
  os.homedir(),
  ".openclaw",
  "sessions",
  "backups",
  new Date().toISOString().split("T")[0]
);

await fs.mkdir(backupDir, { recursive: true });
await fs.copyFile(
  sessionStorePath,
  path.join(backupDir, "sessions.json")
);
```

---

## 下一步

继续学习以下文档:
- **[07-agent-多智能体系统.md](./07-agent-多智能体系统.md)** - 学习多智能体协作
- **[08-agent-安全机制.md](./08-agent-安全机制.md)** - 探索安全和容错机制
