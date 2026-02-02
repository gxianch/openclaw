# OpenClaw Agent 扩展系统详解

## 目录
- [扩展系统概览](#扩展系统概览)
- [Skills 系统](#skills-系统)
- [插件工具](#插件工具)
- [自定义渠道](#自定义渠道)
- [扩展最佳实践](#扩展最佳实践)

---

## 扩展系统概览

OpenClaw Agent 提供了**强大的扩展能力**,允许通过 Skills、插件和自定义渠道扩展功能。

```
┌─────────────────────────────────────────────────────────┐
│                    扩展系统架构                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Skills 系统                        │    │
│  │  • SKILL.md 文件                                │    │
│  │  • 领域特定知识                                  │    │
│  │  • 工作区集成                                    │    │
│  └─────────────────────────────────────────────────┘    │
│                           │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              插件工具 (Plugin Tools)            │    │
│  │  • NPM 包                                       │    │
│  │  • 工具定义                                     │    │
│  │  • 依赖管理                                     │    │
│  └─────────────────────────────────────────────────┘    │
│                           │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              自定义渠道 (Custom Channels)        │    │
│  │  • 消息协议适配                                  │    │
│  │  • 事件处理                                     │    │
│  │  • 工具集成                                     │    │
│  └─────────────────────────────────────────────────┘    │
│                           │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Agent Runner                       │    │
│  │  (统一集成层)                                    │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## Skills 系统

### Skill 定义

**Skill** 是包含领域特定知识和指令的 Markdown 文件,位于工作区的特定目录。

```
{workspace}/
├── SKILLS/
│   ├── project-setup.md
│   ├── code-style.md
│   ├── deployment.md
│   └── .skills/
│       ├── frontend/
│       │   └── react-best-practices.md
│       └── backend/
│           └── api-design.md
└── .openclaw/
    └── skills/  # 全局 Skills
        ├── debugging.md
        └── testing.md
```

### Skill 文件格式

```markdown
<!-- SKILL.md -->
---
name: React Best Practices
description: React 开发最佳实践指南
tags: [frontend, react, javascript]
version: 1.0.0
---

# React Best Practices

## 概述
本 Skill 提供 React 开发的最佳实践,包括组件设计、状态管理、性能优化等。

## 适用场景
当 Agent 需要开发或修改 React 组件时。

## 核心原则

### 1. 组件设计
- 使用函数组件和 Hooks
- 保持组件单一职责
- 使用 TypeScript 定义类型

### 2. 状态管理
- 优先使用本地状态 (useState)
- 跨组件状态使用 Context API
- 复杂状态考虑 Redux/Zustand

### 3. 性能优化
- 使用 React.memo 避免不必要的重渲染
- 使用 useMemo 和 useCallback 缓存值和函数
- 代码分割和懒加载

## 工具使用

### 代码检查
```bash
npm run lint
npm run type-check
```

### 测试
```bash
npm test
npm run test:coverage
```

## 示例代码

\`\`\`typescript
import React, { useState, useCallback } from 'react';

interface Props {
  title: string;
  onSave: (data: string) => void;
}

export const MyComponent: React.FC<Props> = ({ title, onSave }) => {
  const [data, setData] = useState('');

  const handleSave = useCallback(() => {
    onSave(data);
  }, [data, onSave]);

  return (
    <div>
      <h1>{title}</h1>
      <input value={data} onChange={(e) => setData(e.target.value)} />
      <button onClick={handleSave}>Save</button>
    </div>
  );
};
\`\`\`
```

### Skill 加载

**文件**: `src/agents/skills/workspace.ts`

```typescript
export interface SkillEntry {
  id: string;           // Skill ID (路径)
  name: string;         // Skill 名称
  description: string;  // 描述
  location: string;     // 文件路径
  tags?: string[];      // 标签
  version?: string;     // 版本
  content: string;      // 完整内容
}

export async function loadWorkspaceSkillEntries(params: {
  workspaceDir: string;
  config?: OpenClawConfig;
}): Promise<SkillEntry[]> {
  const { workspaceDir, config } = params;

  // 1. 扫描 SKILLS/ 目录
  const skillsDir = path.join(workspaceDir, "SKILLS");
  const skills: SkillEntry[] = [];

  try {
    const entries = await fs.readdir(skillsDir, { recursive: true });

    for (const entry of entries) {
      if (!entry.endsWith(".md")) continue;

      const skillPath = path.join(skillsDir, entry);

      // 2. 解析 Frontmatter
      const content = await fs.readFile(skillPath, "utf-8");
      const frontmatter = parseFrontmatter(content);

      skills.push({
        id: entry.replace(".md", ""),
        name: frontmatter.name ?? entry,
        description: frontmatter.description ?? "",
        location: skillPath,
        tags: frontmatter.tags ?? [],
        version: frontmatter.version ?? "1.0.0",
        content,
      });
    }
  } catch {
    // SKILLS/ 目录不存在
  }

  // 3. 加载全局 Skills
  const globalSkills = await loadGlobalSkills(config);
  skills.push(...globalSkills);

  return skills;
}

function parseFrontmatter(content: string): Record<string, unknown> {
  const match = content.match(/^---\n(.*?)\n---/s);
  if (!match) return {};

  try {
    return yaml.parse(match[1]);
  } catch {
    return {};
  }
}
```

### Skill 选择与执行

**文件**: `src/agents/skills/workspace.ts`

```typescript
export function resolveSkillsPromptForRun(params: {
  skills: SkillEntry[];
  userQuery: string;
  availableTools: Set<string>;
}): string {
  const { skills, userQuery, availableTools } = params;

  // 1. 检查是否有 read 工具
  if (!availableTools.has("read")) {
    return "";  // 没有 read 工具, 无法使用 Skills
  }

  // 2. 评估每个 Skill 的相关性
  const scoredSkills = skills.map(skill => ({
    skill,
    score: calculateSkillRelevance(skill, userQuery),
  }));

  // 3. 排序并选择最相关的
  scoredSkills.sort((a, b) => b.score - a.score);

  const topSkills = scoredSkills
    .filter(s => s.score > 0.3)  // 相关性阈值
    .slice(0, 3);  // 最多 3 个

  if (topSkills.length === 0) {
    return "";
  }

  // 4. 生成提示
  const prompt = [
    "## Skills (可选)",
    "根据当前任务,你可能需要参考以下 Skills:",
    "",
    ...topSkills.map(({ skill, score }) => {
      const percent = Math.round(score * 100);
      return `- **${skill.name}** (${percent}% 相关): ${skill.description}`;
    }),
    "",
    "在使用 Skill 前, 使用 `read` 工具读取对应的 SKILL.md 文件。",
    "",
  ];

  return prompt.join("\n");
}

function calculateSkillRelevance(
  skill: SkillEntry,
  query: string
): number {
  const queryLower = query.toLowerCase();
  const contentLower = skill.content.toLowerCase();

  let score = 0;

  // 1. 标签匹配
  if (skill.tags) {
    for (const tag of skill.tags) {
      if (queryLower.includes(tag.toLowerCase())) {
        score += 0.3;
      }
    }
  }

  // 2. 名称匹配
  if (queryLower.includes(skill.name.toLowerCase())) {
    score += 0.5;
  }

  // 3. 描述匹配
  const descLower = skill.description.toLowerCase();
  const descWords = descLower.split(/\s+/);
  const queryWords = queryLower.split(/\s+/);
  const commonWords = descWords.filter(w => queryWords.includes(w));
  score += Math.min(commonWords.length * 0.1, 0.3);

  // 4. 内容关键词匹配
  const keywordMatches = (queryWords.filter(w =>
    contentLower.includes(w) && w.length > 3
  ).length / queryWords.length) * 0.2;

  score += Math.min(keywordMatches, 0.2);

  return Math.min(score, 1.0);
}
```

### Skill 最佳实践

#### 1. 清晰的 Frontmatter

```yaml
---
name: CI/CD Pipeline Setup
description: GitHub Actions CI/CD 配置指南
tags: [devops, ci-cd, github-actions]
category: operations
difficulty: intermediate
estimatedTime: 15 min
---
```

#### 2. 结构化内容

```markdown
## 概述
简短描述 Skill 的用途。

## 适用场景
明确说明何时应该使用这个 Skill。

## 前置条件
列出使用 Skill 前的准备步骤。

## 步骤
分步骤说明操作流程。

## 故障排除
常见问题和解决方案。

## 相关资源
相关文档和工具链接。
```

#### 3. 代码示例

使用真实、可运行的代码示例,并添加注释。

---

## 插件工具

### 插件包结构

```
openclaw-plugin-example/
├── package.json
├── dist/
│   └── index.js
└── src/
    └── index.ts
```

### package.json

```json
{
  "name": "openclaw-plugin-example",
  "version": "1.0.0",
  "description": "示例 OpenClaw 插件",
  "main": "dist/index.js",
  "openclaw": {
    "type": "plugin",
    "tools": [
      {
        "name": "custom_tool",
        "description": "自定义工具",
        "handler": "./dist/custom-tool.js"
      }
    ]
  },
  "peerDependencies": {
    "openclaw": ">=0.50.0"
  }
}
```

### 工具定义

**文件**: `src/custom-tool.ts`

```typescript
import type { AgentTool } from "openclaw/agents";

export const customTool: AgentTool = {
  name: "custom_tool",
  description: "执行自定义操作",
  inputSchema: {
    type: "object",
    properties: {
      param1: {
        type: "string",
        description: "参数 1"
      },
      param2: {
        type: "number",
        description: "参数 2"
      }
    },
    required: ["param1"]
  },
  handler: async (input, context) => {
    const { param1, param2 = 0 } = input as {
      param1: string;
      param2?: number;
    };

    // 访问上下文
    const { workspaceDir, sessionId, agentId } = context;

    // 执行操作
    const result = await performOperation({
      param1,
      param2,
      workspaceDir,
    });

    return {
      output: `操作成功: ${result}`
    };
  }
};

async function performOperation(params: {
  param1: string;
  param2: number;
  workspaceDir: string;
}): Promise<string> {
  // 实现你的逻辑
  return `处理 ${params.param1} + ${params.param2}`;
}
```

### 插件注册

**文件**: `src/plugins/tools.ts`

```typescript
export async function loadPluginTools(params: {
  workspaceDir: string;
  config?: OpenClawConfig;
}): Promise<AgentTool[]> {
  const { workspaceDir, config } = params;

  // 1. 读取 package.json
  const pkgPath = path.join(workspaceDir, "package.json");
  const pkg = JSON.parse(await fs.readFile(pkgPath, "utf-8"));

  // 2. 检查是否为 OpenClaw 插件
  const openclawConfig = pkg.openclaw;
  if (!openclawConfig || openclawConfig.type !== "plugin") {
    return [];
  }

  // 3. 加载工具
  const tools: AgentTool[] = [];

  for (const toolConfig of openclawConfig.tools ?? []) {
    const toolPath = path.join(workspaceDir, toolConfig.handler);

    try {
      // 动态导入工具模块
      const module = await import(toolPath);
      const tool = module[Object.keys(module)[0]];

      if (tool && tool.name && tool.handler) {
        tools.push(tool);
      }
    } catch (err) {
      console.error(`加载工具失败: ${toolConfig.name}`, err);
    }
  }

  return tools;
}
```

---

## 自定义渠道

### 渠道接口

**文件**: `src/channels/types.ts`

```typescript
export interface MessageChannel {
  id: string;
  name: string;

  // 发送消息
  send(params: {
    target: string | string[];
    message: string;
    options?: MessageOptions;
  }): Promise<MessageResult>;

  // 接收消息
  onMessage(handler: (message: IncomingMessage) => void): void;

  // 列出可用的工具
  listTools(): AgentTool[];

  // 渠道特定配置
  config?: Record<string, unknown>;
}
```

### 渠道实现示例

```typescript
// 自定义渠道: Email Channel
import type { MessageChannel } from "openclaw/channels";

export const EmailChannel: MessageChannel = {
  id: "email",
  name: "Email Channel",

  async send(params) {
    const { target, message, options } = params;

    // 发送邮件
    const transporter = nodemailer.createTransporter({
      host: "smtp.example.com",
      port: 587,
      auth: {
        user: process.env.EMAIL_USER,
        pass: process.env.EMAIL_PASS,
      },
    });

    await transporter.sendMail({
      from: "agent@example.com",
      to: Array.isArray(target) ? target.join(",") : target,
      subject: options?.subject ?? "OpenClaw Agent Message",
      text: message,
    });

    return {
      success: true,
      messageId: crypto.randomUUID(),
    };
  },

  onMessage(handler) {
    // 轮询 IMAP 或使用 webhook
    setInterval(async () => {
      const messages = await fetchNewEmails();
      for (const msg of messages) {
        handler({
          id: msg.id,
          from: msg.from,
          text: msg.text,
          timestamp: msg.date,
        });
      }
    }, 60000);  // 每分钟检查
  },

  listTools() {
    return [
      {
        name: "email_send",
        description: "发送邮件",
        inputSchema: {
          type: "object",
          properties: {
            to: { type: "string" },
            subject: { type: "string" },
            body: { type: "string" },
          },
          required: ["to", "subject", "body"],
        },
        handler: async (input) => {
          await this.send({
            target: input.to,
            message: input.body,
            options: { subject: input.subject },
          });
          return { output: "邮件已发送" };
        },
      },
    ];
  },
};
```

### 渠道注册

```typescript
// 在 Gateway 配置中注册
{
  "channels": {
    "email": {
      "enabled": true,
      "config": {
        "smtp": {
          "host": "smtp.example.com",
          "port": 587
        },
        "imap": {
          "host": "imap.example.com",
          "port": 993
        }
      }
    }
  }
}
```

---

## 扩展最佳实践

### 1. Skill 组织

```
workspace/
├── SKILLS/
│   ├── .index.md          # Skills 索引
│   ├── frontend/          # 前端相关
│   │   ├── react.md
│   │   └── vue.md
│   ├── backend/           # 后端相关
│   │   ├── node.md
│   │   └── python.md
│   └── devops/            # 运维相关
│       ├── docker.md
│       └── kubernetes.md
```

### 2. 插件版本管理

```json
{
  "name": "openclaw-plugin-example",
  "version": "1.0.0",
  "openclaw": {
    "engineVersion": ">=0.50.0"
  }
}
```

### 3. 错误处理

```typescript
export const robustTool: AgentTool = {
  name: "robust_tool",
  handler: async (input, context) => {
    try {
      const result = await performOperation(input);
      return { output: result };
    } catch (err) {
      // 返回用户友好的错误信息
      return {
        error: `操作失败: ${err.message}`
      };
    }
  }
};
```

### 4. 文档与测试

```markdown
# Tool Documentation

## 功能
描述工具的功能和用途。

## 参数
- `param1`: 参数说明
- `param2`: 参数说明

## 示例
\`\`\`typescript
const result = await myTool({ param1: "value" });
\`\`\`

## 错误处理
可能遇到的错误及解决方案。
```

```typescript
// 测试
import { describe, it, expect } from "vitest";

describe("myTool", () => {
  it("should handle valid input", async () => {
    const result = await myTool.handler({
      param1: "test",
    });
    expect(result.output).toBeDefined();
  });

  it("should handle errors gracefully", async () => {
    const result = await myTool.handler({
      param1: "",  // 无效输入
    });
    expect(result.error).toBeDefined();
  });
});
```

---

## 学习总结

通过本系列文档,你已经学习了:

1. ✅ **Agent 架构概览** - 整体设计和核心概念
2. ✅ **运行模式** - CLI Runner 和 Embedded Runner
3. ✅ **配置系统** - Agent 配置和认证管理
4. ✅ **工具系统** - Pi Tools 和 OpenClaw Tools
5. ✅ **沙箱隔离** - Docker 容器和安全隔离
6. ✅ **会话管理** - 历史记录和上下文压缩
7. ✅ **多智能体系统** - 子智能体和智能体通信
8. ✅ **安全机制** - 认证轮转和失败转移
9. ✅ **扩展系统** - Skills 和插件开发

### 继续学习

- 查看 `docs/` 目录下的官方文档
- 阅读 `src/` 目录下的源代码
- 加入社区讨论

### 实践建议

1. 从简单的 Agent 配置开始
2. 逐步添加 Skills 和工具
3. 实验多智能体协作
4. 开发自定义插件和渠道
5. 贡献回社区

祝学习愉快! 🎉
