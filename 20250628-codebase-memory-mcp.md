# 这个 GitHub 项目让 AI 读懂你的代码库，Linux 内核 2800 万行只需 3 分钟

> 一周狂揽 7600+ Star，纯 C 编写、零依赖、158 种语言，AI 编码助手的「记忆体」来了

---

如果你用过 Claude Code、Codex 这类 AI 编码助手，一定遇到过这个痛点：

**AI 看不懂你的项目结构。**

你问它「这个函数在哪里定义的」，它去翻文件；你问它「这段代码会影响哪些模块」，它又去翻文件。翻来翻去，Token 烧了不少，答案还不一定对。

今天要聊的这个项目，就是来解决这个问题的。

## 一句话介绍

**codebase-memory-mcp** 是一个高性能代码智能 MCP 服务器。它把你的整个代码库索引成一个知识图谱，然后通过 MCP 协议让 AI 编码助手直接「看图说话」。

作者用纯 C 写的，单静态二进制文件，零依赖。下载、运行 `install`、重启 AI 助手，搞定。

GitHub：[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)

## 有多快？

直接上数据：

- **普通仓库**：毫秒级全量索引
- **Linux 内核（2800 万行代码，7.5 万个文件）**：3 分钟
- **查询响应**：亚毫秒级（< 1ms）
- **Token 消耗**：传统文件搜索需要约 41.2 万 Token，图查询只需约 3400 Token——**节省 120 倍**

这速度怎么做到的？RAM-first 流水线：LZ4 压缩、内存 SQLite、Aho-Corasick 模式匹配，索引完释放内存。

## 能做什么？

项目内置了 **14 个 MCP 工具**，覆盖日常开发的高频场景：

### 🧠 架构理解
- `get_architecture` — 一句话返回语言、包、入口点、路由、热点、边界、分层、聚类
- 内置 **Louvain 社区检测**，自动发现功能模块

### 🔍 智能搜索
- **语义搜索**：内置 Nomic 嵌入模型（4 万 Token，768 维），无需 API Key、无需 Ollama、无需 Docker
- **BM25 全文搜索**：支持驼峰/蛇形命名分词
- **结构搜索**：按名称、标签、文件范围搜索

### 🔗 跨服务调用链
- HTTP 路由 ↔ 调用点匹配，带置信度评分
- 支持 gRPC、GraphQL、tRPC
- 事件通道检测（Socket.IO、EventEmitter）

### 🧹 代码质量
- **死代码检测**：找到零调用者的函数
- **Git diff 影响分析**：未提交变更映射到受影响符号，带风险分级
- **ADR 管理**：架构决策记录跨会话持久化

## 支持哪些语言？

**158 种语言**——所有 tree-sitter 语法编译进二进制，无需额外安装。

其中 **9 种语言**还有 Hybrid LSP 语义类型解析增强：Python、TypeScript/JavaScript/JSX/TSX、PHP、C#、Go、C、C++、Java、Kotlin、Rust。

这层增强不是调外部 LSP 服务，而是用纯 C 实现了轻量级类型解析算法——参数绑定、返回类型推断、泛型替换、JSX 组件分发……对标 tsserver、pyright、gopls、rust-analyzer 等主流 LSP 的能力。

## 怎么用？

**一行命令安装（macOS / Linux）：**

```bash
curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash
```

**Windows（PowerShell）：**

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.ps1 -OutFile install.ps1
.\install.ps1
```

装完重启你的 AI 编码助手，说一句 **「Index this project」**，搞定。

`install` 命令会自动检测你装了哪些 AI 编码助手（Claude Code、Codex CLI、Gemini CLI、Zed、OpenCode、Aider 等 **11 种**），自动配置 MCP 入口、指令文件和钩子。

## 几个让我眼前一亮的设计

### 1. 团队共享图产物

索引完成后，可以提交一个 `.codebase-memory/graph.db.zst` 压缩文件到仓库。队友克隆后直接解压 + 增量索引，**不用每个人都重跑一遍全量索引**。

`.gitattributes` 自动配好 `merge=ours`，不会产生二进制冲突。不想用？加 `.gitignore` 就行。

### 2. 基础设施即代码索引

Dockerfile、Kubernetes 清单、Kustomize 覆盖层——这些也作为图节点索引。K8s 资源有 `Resource` 节点，Kustomize 覆盖层有 `Module` 节点，依赖关系用 `IMPORTS` 边连接。

### 3. 跨仓库智能

多个仓库可以索引到同一个存储下，`CROSS_*` 边连接跨仓库节点。3D UI 支持多仓库架构可视化。

### 4. 安全第一

纯本地处理，代码不离机。每个发布版二进制都签名、校验、被 70+ 杀毒引擎扫描。SLSA 3 级、OpenSSF Scorecard 认证。

## 适合谁用？

- **用 AI 编码助手的开发者** — 让 AI 真正理解你的项目结构
- **维护大型代码库的团队** — 新人上手、代码审查、架构梳理
- **微服务架构的项目** — 跨服务调用链追踪
- **任何想提升编码效率的人**

## 写在最后

这个项目给我的感觉是：**它把「AI 理解代码」这件事从玄学变成了工程。**

以前 AI 编码助手像个失忆症患者，每次对话都要重新翻文件。现在有了这个知识图谱，AI 终于有了「长期记忆」。

项目完全开源（MIT 协议），有 arXiv 论文（2603.27277），有 5600+ 测试用例。不是那种刷 Star 的玩具项目，是真正能提升日常开发效率的工具。

---

**🔗 项目地址**：https://github.com/DeusData/codebase-memory-mcp

**⭐ 如果觉得有用，去 GitHub 点个 Star，让更多人看到这个项目。**

---

*我是源代码哥，专注分享 GitHub 上有趣、实用的开源项目。关注我，不错过下一个改变开发方式的好工具。*
