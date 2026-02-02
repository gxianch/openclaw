# OpenClaw Agent 沙箱隔离详解

## 目录
- [沙箱系统概览](#沙箱系统概览)
- [Docker 容器沙箱](#docker-容器沙箱)
- [浏览器隔离](#浏览器隔离)
- [工作空间访问控制](#工作空间访问控制)
- [沙箱配置](#沙箱配置)
- [沙箱最佳实践](#沙箱最佳实践)

---

## 沙箱系统概览

OpenClaw Agent 的沙箱系统使用 **Docker 容器** 提供隔离的执行环境,保护宿主机免受恶意代码影响。

```
┌─────────────────────────────────────────────────────────┐
│                    沙箱系统架构                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  宿主机                                                   │
│  ┌─────────────────────────────────────────────────┐    │
│  │              OpenClaw Agent                      │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │         会话 A (Session A)               │    │    │
│  │  │  ┌─────────────────────────────────┐    │    │    │
│  │  │  │    Docker 容器 A1               │    │    │    │
│  │  │  │  • 工作空间挂载 (rw)            │    │    │    │
│  │  │  │  • 独立网络                     │    │    │    │
│  │  │  │  • 资源限制                     │    │    │    │
│  │  │  └─────────────────────────────────┘    │    │    │
│  │  └─────────────────────────────────────────┘    │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │         会话 B (Session B)               │    │    │
│  │  │  ┌─────────────────────────────────┐    │    │    │
│  │  │  │    Docker 容器 B1               │    │    │    │
│  │  │  │  • 工作空间挂载 (ro)            │    │    │    │    │
│  │  │  └─────────────────────────────────┘    │    │    │    │
│  │  │  ┌─────────────────────────────────┐    │    │    │    │
│  │  │  │    浏览器容器 B2                │    │    │    │    │
│  │  │  │  • Puppeteer + VNC             │    │    │    │    │
│  │  │  └─────────────────────────────────┘    │    │    │    │
│  │  └─────────────────────────────────────────┘    │    │    │
│  │                                                      │    │
│  │  共享沙箱 (Shared Sandbox)                           │    │
│  │  ┌─────────────────────────────────────────┐    │    │    │
│  │  │    Docker 容器 S1 (Agent 级)            │    │    │    │
│  │  │  • 被多个会话共享                        │    │    │    │
│  │  │  • 生命期与 Agent 相同                   │    │    │    │
│  │  └─────────────────────────────────────────┘    │    │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## Docker 容器沙箱

### 核心特性

#### 1. 隔离级别

```typescript
// 文件: src/agents/sandbox/types.ts
export type SandboxScope =
  | "session"   // 每个会话独立容器
  | "agent"     // 每个 Agent 一个容器
  | "shared";   // 所有 Agent 共享容器
```

**对比**:

| 作用域 | 容器数量 | 隔离性 | 资源开销 | 适用场景 |
|--------|---------|--------|---------|---------|
| `session` | 每会话一个 | 最高 | 最高 | 高安全需求 |
| `agent` | 每 Agent 一个 | 中等 | 中等 | 多用户环境 |
| `shared` | 全局一个 | 最低 | 最低 | 受信任环境 |

#### 2. 工作空间访问

```typescript
export type SandboxWorkspaceAccess =
  | "none"  // 不挂载工作空间
  | "ro"    // 只读挂载
  | "rw";   // 读写挂载
```

**挂载配置**:

```typescript
// 文件: src/agents/sandbox/docker.ts
interface DockerMountConfig {
  source: string;    // 宿主机路径
  target: string;    // 容器内路径
  type: "bind" | "volume";
  readonly: boolean; // 是否只读
}

function buildMounts(params: {
  workspaceDir: string;
  access: SandboxWorkspaceAccess;
}): DockerMountConfig[] {
  const { workspaceDir, access } = params;

  if (access === "none") {
    return [];
  }

  return [{
    source: workspaceDir,
    target: "/workspace",
    type: "bind",
    readonly: access === "ro",
  }];
}
```

#### 3. 资源限制

```typescript
interface SandboxDockerSettings {
  image?: string;          // 容器镜像
  memory?: string;         // 内存限制 (如 "2g")
  cpus?: string;           // CPU 限制 (如 "2")
  timeoutSec?: number;     // 超时时间 (秒)
  network?: "none" | "bridge"; // 网络模式
  customArgs?: string[];   // 额外的 docker run 参数
}
```

**示例配置**:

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
            "cpus": "2",
            "timeoutSec": 300,
            "network": "bridge"
          }
        }
      }
    ]
  }
}
```

### 容器生命周期

#### 创建容器

```typescript
// 文件: src/agents/sandbox/docker.ts
export async function buildSandboxCreateArgs(params: {
  workspaceDir: string;
  agentId: string;
  sessionId: string;
  config: SandboxDockerSettings;
  workspaceAccess: SandboxWorkspaceAccess;
}): Promise<string[]> {
  const { workspaceDir, sessionId, config, workspaceAccess } = params;

  const args = [
    "run",
    "--rm",                     // 自动清理
    "--detach",                 // 后台运行
    `--name=sandbox-${sessionId}`, // 容器名称
    "--interactive",            // 保持 STDIN 打开
    "--tty",                    // 分配伪终端
  ];

  // 资源限制
  if (config.memory) {
    args.push(`--memory=${config.memory}`);
  }
  if (config.cpus) {
    args.push(`--cpus=${config.cpus}`);
  }

  // 网络配置
  if (config.network) {
    args.push(`--network=${config.network}`);
  }

  // 工作空间挂载
  const mounts = buildMounts({ workspaceDir, access: workspaceAccess });
  for (const mount of mounts) {
    args.push("--mount", JSON.stringify(mount));
  }

  // 镜像
  const image = config.image || DEFAULT_SANDBOX_IMAGE;
  args.push(image);

  // 启动命令 (保持容器运行)
  args.push("sleep", "infinity");

  return args;
}

export async function createSandboxContainer(
  sessionId: string,
  createArgs: string[]
): Promise<string> {
  const args = await buildSandboxCreateArgs({
    ...,
    sessionId,
  });

  // 执行 docker run
  const result = await execCommand("docker", args);

  // 返回容器 ID
  return result.stdout.trim();
}
```

#### 执行命令

```typescript
export async function execInSandbox(params: {
  containerId: string;
  command: string[];
  timeout?: number;
}): Promise<{
  exitCode: number;
  stdout: string;
  stderr: string;
}> {
  const { containerId, command, timeout } = params;

  const args = [
    "exec",
    containerId,
    ...command,
  ];

  const result = await runCommandWithTimeout(
    ["docker", ...args],
    { timeoutMs: timeout ?? 120000 }
  );

  return {
    exitCode: result.code,
    stdout: result.stdout,
    stderr: result.stderr,
  };
}
```

#### 清理容器

```typescript
export async function removeSandboxContainer(
  containerId: string
): Promise<void> {
  await execCommand("docker", ["stop", containerId]);
  // --rm 标志会自动删除容器
}
```

### 容器池管理

```typescript
// 文件: src/agents/sandbox/registry.ts
class SandboxRegistry {
  private containers = new Map<string, SandboxContainerInfo>();

  async getContainer(params: {
    agentId: string;
    sessionId: string;
    scope: SandboxScope;
  }): Promise<string> {
    const { agentId, sessionId, scope } = params;

    // 1. 会话级别: 每个会话独立容器
    if (scope === "session") {
      let containerId = this.containers.get(sessionId);
      if (!containerId) {
        containerId = await this.createContainer({ sessionId });
        this.containers.set(sessionId, containerId);
      }
      return containerId;
    }

    // 2. Agent 级别: 同一 Agent 的会话共享容器
    if (scope === "agent") {
      let containerId = this.containers.get(agentId);
      if (!containerId) {
        containerId = await this.createContainer({ agentId });
        this.containers.set(agentId, containerId);
      }
      return containerId;
    }

    // 3. 共享级别: 所有会话使用同一容器
    if (scope === "shared") {
      let containerId = this.containers.get("shared");
      if (!containerId) {
        containerId = await this.createContainer({ scope: "shared" });
        this.containers.set("shared", containerId);
      }
      return containerId;
    }
  }

  async removeContainer(containerId: string): Promise<void> {
    await removeSandboxContainer(containerId);
    this.containers.delete(containerId);
  }
}
```

---

## 浏览器隔离

### 架构

```
┌─────────────────────────────────────────────────────────┐
│                浏览器沙箱架构                             │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  宿主机                                                   │
│  ┌─────────────────────────────────────────────────┐    │
│  │              OpenClaw Agent                      │    │
│  │                      │                            │    │
│  │                      ▼                            │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │      浏览器桥接服务                       │    │    │
│  │  │  (browser-bridge.ts)                     │    │    │
│  │  └─────────────────────────────────────────┘    │    │
│  │                      │                            │    │
│  │                      ▼                            │    │
│  │  ┌─────────────────────────────────────────┐    │    │
│  │  │    浏览器容器 (Docker)                   │    │    │
│  │  │  ┌─────────────────────────────────┐    │    │    │
│  │  │  │  无头浏览器 (Puppeteer/Playwright)│  │    │    │
│  │  │  │  • VNC 服务器 (5900)              │  │    │    │
│  │  │  │  • noVNC (6080)                   │  │    │    │    │
│  │  │  │  • CDP 协议 (9222)                │  │    │    │    │
│  │  │  └─────────────────────────────────┘    │    │    │
│  │  └─────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

### 配置

```typescript
interface SandboxBrowserConfig {
  enabled?: boolean;
  image?: string;             // 浏览器镜像
  vncEnabled?: boolean;       // 是否启用 VNC
  novncPort?: number;         // noVNC 端口
  cdpPort?: number;           // Chrome DevTools Protocol 端口
}

interface SandboxBrowserContext {
  enabled: boolean;
  browserBridgeUrl?: string;  // ws://localhost:3000
  browserNoVncUrl?: string;   // http://localhost:6080
  hostBrowserAllowed?: boolean;
}
```

### 浏览器工具

```typescript
// 文件: src/agents/tools/browser-tool.ts
const browserNavigateTool: AgentTool = {
  name: "browser_navigate",
  description: "使用浏览器导航到 URL",
  inputSchema: {
    type: "object",
    properties: {
      url: { type: "string" },
      screenshot: { type: "boolean" },
      wait: { type: "number" }  // 等待毫秒数
    },
    required: ["url"]
  },
  handler: async (input, context) => {
    const { url, screenshot = false, wait = 0 } = input;

    // 通过浏览器桥接服务执行
    const bridge = context.sandboxContext?.browserBridge;
    if (!bridge) {
      throw new Error("浏览器服务未启用");
    }

    const result = await bridge.navigate({ url, wait });

    if (screenshot) {
      const screenshotData = await bridge.screenshot();
      return {
        output: `已导航到 ${url}\n\n![截图](data:image/png;base64,${screenshotData})`
      };
    }

    return {
      output: `已导航到 ${url}`
    };
  }
};
```

---

## 工作空间访问控制

### 路径验证

```typescript
// 文件: src/agents/sandbox-paths.ts
export function assertSandboxPath(params: {
  filePath: string;
  sandboxContext?: SandboxContext;
  agentId: string;
}): void {
  const { filePath, sandboxContext } = params;

  // 1. 沙箱未启用
  if (!sandboxContext?.enabled) {
    return;  // 不做限制
  }

  // 2. 解析路径
  const resolved = path.resolve(filePath);

  // 3. 允许的路径
  const allowedPaths = [
    sandboxContext.workspaceDir,      // 工作空间
    sandboxContext.agentWorkspaceMount, // Agent 挂载点
    "/tmp",                            // 临时目录
    "/home/sandbox",                   // 沙箱用户目录
  ].filter(Boolean);

  // 4. 检查是否在允许范围内
  const isAllowed = allowedPaths.some(allowed =>
    resolved.startsWith(allowed)
  );

  if (!isAllowed) {
    throw new Error(
      `访问被拒绝: "${filePath}" 不在沙箱允许范围内`
    );
  }
}
```

### 工具集成

```typescript
// Read Tool 示例
const readTool = {
  name: "read",
  handler: async (input, context) => {
    const { filePath } = input;

    // 路径验证
    assertSandboxPath({
      filePath,
      sandboxContext: context.sandboxContext,
      agentId: context.agentId,
    });

    // 读取文件
    const content = await fs.readFile(filePath, "utf-8");
    return { output: content };
  }
};
```

---

## 沙箱配置

### Agent 级配置

```json
{
  "agents": {
    "list": [
      {
        "id": "production-agent",
        "sandbox": {
          "mode": "all",
          "workspaceAccess": "rw",
          "scope": "session",
          "workspaceRoot": "~/workspace/production",
          "docker": {
            "image": "openclaw/sandbox:latest",
            "memory": "4g",
            "cpus": "4",
            "timeoutSec": 600,
            "network": "bridge",
            "customArgs": [
              "--security-opt=no-new-privileges",
              "--cap-drop=ALL"
            ]
          },
          "browser": {
            "enabled": true,
            "vncEnabled": true,
            "novncPort": 6080
          },
          "prune": {
            enabled: true,
            idleMin: 30,
            ageMin: 120
          }
        }
      }
    ]
  }
}
```

### 全局默认配置

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
        "workspaceAccess": "rw",
        "scope": "agent",
        "docker": {
          "image": "openclaw/sandbox:node-20",
          "memory": "2g",
          "cpus": "2"
        }
      }
    }
  }
}
```

---

## 沙箱最佳实践

### 1. 安全配置

```json
{
  "docker": {
    "customArgs": [
      "--security-opt=no-new-privileges",  // 禁止提权
      "--cap-drop=ALL",                    // 移除所有能力
      "--cap-add=NET_BIND_SERVICE",        // 仅添加必要的
      "--read-only",                       // 只读根文件系统
      "--tmpfs=/tmp:rw,noexec,nosuid,size=100m"  // 临时文件系统
    ]
  }
}
```

### 2. 资源限制

```json
{
  "docker": {
    "memory": "2g",
    "cpus": "2",
    "pids-limit": 1024,      // 限制进程数
    "storage-opt": "size=10G" // 限制磁盘使用
  }
}
```

### 3. 网络隔离

```json
{
  "docker": {
    "network": "none"  // 完全隔离网络
  }
}
```

或使用自定义网络:

```json
{
  "docker": {
    "network": "bridge",
    "customArgs": [
      "--dns=8.8.8.8",
      "--dns=8.8.4.4"
    ]
  }
}
```

### 4. 自动清理

```json
{
  "prune": {
    "enabled": true,
    "idleMin": 30,    // 30 分钟空闲后清理
    "ageMin": 120,    // 2 小时后强制清理
    "keep": "latest"  // 保留最新容器
  }
}
```

---

## 下一步

继续学习以下文档:
- **[06-agent-会话管理.md](./06-agent-会话管理.md)** - 探索会话管理和上下文压缩
- **[07-agent-多智能体系统.md](./07-agent-多智能体系统.md)** - 学习多智能体协作
