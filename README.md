# Project Genesis

[![License: PolyForm NC 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-yellow.svg)](LICENSE)

> **个人 AI Agent 编排系统** - 协调多个 AI Agent 执行复杂开发任务的监控仪表盘。

## ✨ 功能特性

- 🎯 **多 Agent 监控** - 实时监控 Minion、Scout、Quill、Observer、Academy、Crystallizer 的运行状态
- 📊 **Panopticon 监控系统** - 集中式日志、追踪、成本控制、SOP 注册表
- 💾 **记忆系统** - Redis 缓存 + Weaviate 向量存储
- 🎨 **J.A.R.V.I.S. 界面** - 未来科技感的管理仪表盘
- 📈 **数据可视化** - Agent 进度、任务追踪、成本分析图表
- 🎬 **美丽 UI 可视化系统** - 渐变色、ANSI 颜色、框线等美化元素
- ⚡ **任务执行引擎** - 并行/串行任务执行，智能依赖管理
- 🔍 **研究任务规划器** - 自动检测研究需求，规划网络搜索查询
- 🧠 **自我分析迭代** - 执行后自动分析，总结系统问题，持续优化

## 🚀 快速开始

### 环境要求

- Node.js 18+
- Docker (可选，用于 Redis 和 Weaviate)

### 方式一：OpenCode + MCP Server（推荐）

这是使用 Genesis Agent 系统的标准方式。

```bash
# 1. 克隆仓库
git clone https://github.com/lh123aa/Genesis.git
cd Genesis

# 2. 安装依赖
npm install

# 3. 构建 MCP Server（必须）
npm run build -w packages/mcp-server

# 4. 启动 OpenCode
start opencode
```

**首次使用：**
1. 第一次启动 OpenCode 后，**完全关闭** OpenCode 窗口
2. **重新打开** OpenCode，让 MCP Server 配置生效
3. 在 OpenCode 中输入测试命令：
```
@genesis 列出所有工具
```

**Genesis 可用工具：**

| 工具 | 命令示例 | 描述 |
|------|----------|------|
| `genesis_think` | `@genesis 分析这个目标：...` | 分析目标，创建执行计划 |
| `agent_orchestrate` | `@genesis 编排任务...` | 编排多个 Agent 执行任务 |
| `agent_monitor` | `@genesis 查看状态` | 监控 Agent 状态 |
| `workflow_create` | `@genesis 创建工作流` | 创建可复用工作流 |
| `genesis_tool_manage` | `@genesis 管理工具` | 管理 MCP 工具 |
| `genesis_learn` | `@genesis 学习优化` | 自我学习和优化 |

**使用示例：**
```
@genesis 分析这个目标：帮我研究如何在React中实现状态管理
```

**使用 Genesis Agent：**
```
@genesis 分析这个目标：帮我研究如何在React中实现状态管理
```

### 方式二：独立运行（可选）

```bash
# 克隆仓库
git clone https://github.com/lh123aa/Genesis.git
cd Genesis

# 安装依赖
npm install

# 启动基础设施（Redis + Weaviate）- 可选
docker-compose -f archive/v1/docker-compose.yml up -d

# 构建共享包（必须）
npm run build -w packages/shared

# 启动后端 (端口 3002)
npm run dev -w apps/backend

# 启动前端 (端口 3000)
npm run dev -w apps/frontend
```

### 访问

- 🎨 OpenCode：使用 `@genesis` 命令调用 Agent
- 🎨 前端仪表盘：http://localhost:3000
- 🔌 后端 API：http://localhost:3002

## 📱 前端页面

| 路径 | 描述 |
|------|------|
| `/` | 系统总览首页 |
| `/agents` | Agent 状态监控 |
| `/panopticon` | Panopticon 监控面板 |
| `/traces` | 任务追踪列表 |
| `/trace/:id` | 追踪详情 |
| `/settings` | 系统设置 |

## 🔌 后端 API

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/status` | GET | 系统健康状态 + 所有 Agent 状态 |
| `/api/panopticon/logs` | GET | 最近系统日志 |
| `/api/panopticon/sop-health` | GET | SOP 注册表统计 |
| `/api/panopticon/costs` | GET | Token 成本追踪 |
| `/api/trace/:traceId` | GET | 任务追踪详情 |

## 🤖 Agent 架构

```
┌─────────────────────────────────────────┐
│           Project Genesis               │
│            (Fastify API)                │
└─────────────┬───────────────────────────┘
              │
    ┌─────────┼─────────┬────────────┐
    ▼         ▼         ▼            ▼
┌────────┐┌──────┐┌──────┐┌────────────┐
│ Minion ││Scout ││ Quill││ Observer   │
│ 任务执行││探索发现││文档编写││   监控      │
└────────┘└──────┘└──────┘└────────────┘
    │         │         │            │
    └─────────┴────┬────┴────────────┘
                   ▼
         ┌────────────────┐
         │   Academy      │
         │ (Learning)     │
         └───────┬────────┘
                 ▼
         ┌────────────────┐
         │  Crystallizer  │
         │  (优化)        │
         └────────────────┘
```

### Agent 类型

| Agent | 功能 |
|-------|------|
| **Minion** | 任务执行者 - 分解并执行具体任务 |
| **Scout** | 探索者 - 发现代码库结构和模式 |
| **Quill** | 文档写手 - 生成和维护文档 |
| **Observer** | 监控系统 - 监控指标和健康状态 |
| **Academy** | 学习系统 - 从历史中学习改进 |
| **Crystallizer** | 优化器 - 分析并优化系统性能 |

## 🏗️ 项目架构

```
apps/
  ├── frontend/    # Next.js 14 管理界面 (端口 3000)
  └── backend/     # Fastify v5 API 服务 (端口 3002)
packages/
  └── shared/      # 共享工具库
```

### 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Next.js 14, React 19, Tailwind CSS v4, SWR, Recharts |
| 后端 | Fastify v5, TypeScript |
| 存储 | Redis (缓存), Weaviate (向量), SQLite (MCP) |
| 监控 | Panopticon (Logger, Tracer, CircuitBreaker, LoopDetector, CostController, SOPRegistry) |

## 📦 工作区包

| 包 | 描述 |
|---|------|
| [`@project-genesis/frontend`](./apps/frontend) | Next.js 管理界面 |
| [`@project-genesis/backend`](./apps/backend) | Fastify API 服务 |
| [`@project-genesis/shared`](./packages/shared) | 共享工具库 |

## 📚 文档

- [Agent 操作指南](./AGENTS.md) - 开发规范和命令
- [Skill 文档](./.claude/skills/genesis/SKILL.md) - Genesis Skill 使用方法

## 🤝 贡献指南

欢迎贡献！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解更多。

## 📝 许可证

本项目基于 PolyForm Noncommercial 1.0.0 许可证（仅限非商业使用；任何商业用途需另行取得作者书面授权） - 查看 [LICENSE](./LICENSE) 了解更多。

---

<p align="center">用 ❤️ 构建</p>
