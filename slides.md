---
theme: seriph
title: Agent / MCP / Skills 入门
info: |
  面向前端同事的技术速览
class: text-center
transition: slide-left
mdc: true
duration: 35min
---

# Agent / MCP / Skills 入门

面向前端同事的技术速览

---

# 目录

<Toc minDepth="1" maxDepth="1" />

---

# Agent 定义与边界

- Agent：以目标驱动、能规划、能调用工具的 AI 程序
- 不等于“自动替代开发者”，也不是“只有聊天”
- 核心价值：多步任务自动化与上下文协作

---

# Agent 核心构成

- LLM：理解/推理/生成
- Tools：执行动作（读写、运行、调用服务）
- Memory：短期上下文 + 长期知识
- Orchestrator：策略、步骤、权限与回退

---

# Agent 工作循环

```mermaid
flowchart LR
  A[目标] --> B[规划]
  B --> C[工具调用]
  C --> D[结果]
  D --> E[自检/调整]
  E --> B
```

---

# MCP 是什么

- Model Context Protocol：统一“模型接工具”的协议层
- 目标：标准化工具接入、上下文访问、权限控制
- 类比：USB-C/HTTP，解决“每个工具都要单独集成”问题

---

# MCP 架构

```mermaid
flowchart TB
  subgraph Client[Agent / IDE]
    Core[Agent Core]
    LLM[LLM]
  end
  LLM <--> Core
  Core <--> MCP[MCP Client]
  MCP <--> S1[MCP Server: Tools]
  MCP <--> S2[MCP Server: Resources]
  MCP <--> S3[MCP Server: Prompts]
```

---

# MCP 能力分层

- Tools：执行（脚本、API、命令）
- Resources：读取（仓库、设计规范、接口文档）
- Prompts：模板化任务与团队规范

---

# Skills 定义

- Skills：可复用的任务工作流（触发条件 + 步骤 + 约束 + 输出）
- 目的：让 Agent 的行为可控、可复用、可审计

---

# Skills / MCP / Tools 关系

```mermaid
flowchart LR
  Skill[Skill: 工作流] --> MCP[MCP: 接入层]
  MCP --> Tool[Tools: 执行动作]
  MCP --> Resource[Resources: 上下文]
```

---

# 典型前端任务：Agent 视角

任务：新增“可拖拽列表”组件

```mermaid
sequenceDiagram
  participant U as 开发者
  participant A as Agent
  participant T as Tools
  U->>A: 目标+约束
  A->>T: 读规范/组件库
  T-->>A: 文档/上下文
  A->>T: 生成方案+代码+单测
  T-->>A: 产物
  A-->>U: 变更说明+风险点
```

---

# 使用场景：代码理解

- 代码导航：模块依赖/状态流/调用链
- 影响分析：改动影响范围与回归风险
- 重构辅助：抽 hooks / 解耦组件

---

# 使用场景：UI 与体验

- 设计稿到组件实现的结构化拆解
- 组件变体与样式系统对齐
- a11y 规则检查与修复建议

---

# 使用场景：质量与测试

- 关键路径单测/用例生成
- 回归场景清单整理
- 变更影响的测试建议

---

# 使用场景：文档与知识

- 变更说明自动化
- 组件 API 文档生成
- 规范与最佳实践沉淀

---

# 使用技巧：高质量输入

- 明确目标、输入、约束、输出
- 只给相关上下文（避免噪音）
- 要求自检：风险点、边界与不可覆盖项

---

# 通用任务模板

```md
目标：实现/修改 XXX
输入：相关代码/规范/设计稿摘要
约束：API 兼容、a11y、性能、边界
输出：方案 + 代码 + 测试 + 变更说明
```

---

# 风险与边界

- 幻觉：虚构 API/文件
- 上下文不足：错误判断
- 权限控制：写入与执行需最小授权
- 成本：长上下文与多轮调用

---

# 团队落地建议

- 维护前端技能库（公共提示与流程）
- 统一 MCP Server 接入与权限
- 规范输出格式与验收口径

---

# Q & A

- agent 能否串起 CI/CD？
- MCP 与内部工具如何对接？
- skills 如何做版本管理与审计？
