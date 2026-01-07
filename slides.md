---
theme: seriph
title: AI Agent / MCP / Skills 深度解析
info: |
  ## AI Agent 技术全景
  深入理解 Agent 架构、MCP 协议与 Skills 工作流
class: text-center
transition: slide-left
mdc: true
drawings:
  persist: false
highlighter: shiki
---

# AI Agent / MCP / Skills

<div class="text-xl text-gray-400 mt-4">
  深度解析：从架构到实践
</div>

<div class="abs-br m-6 flex gap-2 text-sm opacity-50">
  <span>2024</span>
</div>

<style>
h1 {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>

---
layout: center
class: text-center
---

# 📚 目录

<div class="grid grid-cols-2 gap-8 mt-8 text-left max-w-2xl mx-auto">
<div>

### 第一部分：Agent
- 定义与核心特征
- 四大核心模块
- 工作循环与推理模式

</div>
<div>

### 第二部分：MCP
- 背景与动机
- 架构与原语
- 实践应用

</div>
<div>

### 第三部分：Skills
- 定义与目的
- 与 MCP/Tools 的关系

</div>
<div>

### 第四部分：实践
- 典型场景
- 最佳实践

</div>
</div>

---
layout: section
---

# 🤖 Part 1: AI Agent

<div class="text-gray-400 mt-4">
  理解 Agent 的本质与架构
</div>

---

# 什么是 AI Agent？

<div class="grid grid-cols-2 gap-8">
<div>

## 核心定义

<v-clicks>

- **目标驱动**：接收目标，自主规划执行路径
- **环境感知**：理解上下文，获取必要信息
- **自主决策**：独立选择工具和行动策略
- **迭代优化**：根据反馈调整执行计划

</v-clicks>

</div>
<div>

## Agent ≠

<v-clicks>

- ❌ 简单的聊天机器人
- ❌ 单次问答系统
- ❌ 完全自动化替代人类
- ✅ 增强人类能力的智能助手

</v-clicks>

</div>
</div>

<div v-click class="mt-8 p-4 bg-blue-500/10 rounded-lg border border-blue-500/30">
  <div class="text-blue-400 font-bold">💡 核心价值</div>
  <div class="text-gray-300 mt-2">将复杂的多步骤任务自动化，在人机协作中承担繁重的执行工作</div>
</div>

---

# Agent 核心架构

<div class="grid grid-cols-2 gap-4 mt-4">

<div v-click class="p-4 rounded-lg bg-gradient-to-br from-purple-500/20 to-purple-500/5 border border-purple-500/30">
  <div class="text-2xl mb-2">🧠</div>
  <div class="text-purple-400 font-bold text-lg">LLM（大脑）</div>
  <div class="text-gray-400 text-sm mt-2">
    理解、推理、生成<br/>
    决策中心，驱动所有行为
  </div>
</div>

<div v-click class="p-4 rounded-lg bg-gradient-to-br from-green-500/20 to-green-500/5 border border-green-500/30">
  <div class="text-2xl mb-2">🛠️</div>
  <div class="text-green-400 font-bold text-lg">Tools（工具）</div>
  <div class="text-gray-400 text-sm mt-2">
    执行具体动作<br/>
    读写文件、调用 API、运行命令
  </div>
</div>

<div v-click class="p-4 rounded-lg bg-gradient-to-br from-blue-500/20 to-blue-500/5 border border-blue-500/30">
  <div class="text-2xl mb-2">💾</div>
  <div class="text-blue-400 font-bold text-lg">Memory（记忆）</div>
  <div class="text-gray-400 text-sm mt-2">
    短期：当前对话上下文<br/>
    长期：历史知识与经验
  </div>
</div>

<div v-click class="p-4 rounded-lg bg-gradient-to-br from-orange-500/20 to-orange-500/5 border border-orange-500/30">
  <div class="text-2xl mb-2">🎯</div>
  <div class="text-orange-400 font-bold text-lg">Orchestrator（协调器）</div>
  <div class="text-gray-400 text-sm mt-2">
    策略规划、步骤编排<br/>
    权限控制、错误恢复
  </div>
</div>

</div>

---

# Agent 工作循环

<div class="flex justify-center">

```mermaid {scale: 0.65}
flowchart LR
    Goal[📥 目标] --> Analyze[🧠 分析]
    Analyze --> Plan[📋 规划]
    Plan --> Select[🔧 选工具]
    Select --> Execute[⚡ 执行]
    Execute --> Result[📊 结果]
    Result --> Evaluate[🔍 评估]
    Evaluate -->|继续| Analyze
    Evaluate -->|完成| Output[📤 输出]
```

</div>

<div v-click class="mt-4 text-center text-gray-400">
  <span class="text-green-400 font-bold">ReAct 模式</span>：Reasoning（推理）+ Acting（行动）的迭代循环
</div>

---

# ReAct：推理与行动的统一

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="col-span-2">

```markdown
用户: 帮我创建一个 React 组件

Thought: 需要先了解项目结构和现有组件规范
Action: 读取 src/components 目录结构
Observation: 发现使用 TypeScript + CSS Modules

Thought: 需要参考现有组件的代码风格
Action: 读取 Button.tsx 作为参考
Observation: 使用 forwardRef、Props 接口命名规范

Thought: 现在可以按规范创建新组件
Action: 创建 NewComponent.tsx
Observation: 文件创建成功

Final: 已按项目规范创建组件，包含类型定义
```

</div>

<div v-click>

<div class="p-4 bg-yellow-500/10 rounded-lg border border-yellow-500/30">
  <div class="text-yellow-400 font-bold mb-2">🔄 关键特点</div>
  <ul class="text-sm text-gray-300 space-y-2">
    <li>每步都有推理</li>
    <li>行动基于观察</li>
    <li>可追溯可审计</li>
    <li>支持自我修正</li>
  </ul>
</div>

</div>

</div>

---
layout: section
---

# 🔌 Part 2: MCP

<div class="text-gray-400 mt-4">
  Model Context Protocol：AI 的通用连接器
</div>

---

# 为什么需要 MCP？

<div class="grid grid-cols-2 gap-8 items-center">

<div>

## N × M 集成问题

<v-clicks>

- **现状**：每个 AI 应用需要单独集成各种工具
- **痛点**：重复开发、维护成本高、标准不统一
- **规模**：N 个应用 × M 个工具 = N×M 个集成

</v-clicks>

</div>

<div v-click>

```mermaid {scale: 0.55}
flowchart TB
    subgraph Apps["AI 应用"]
        A1[Claude]
        A2[Cursor]
        A3[Gemini]
    end
    
    subgraph Tools["工具/服务"]
        T1[GitHub]
        T2[Notion]
        T3[Database]
        T4[Browser]
    end
    
    A1 ---|定制| T1
    A1 ---|定制| T2
    A2 ---|定制| T1
    A2 ---|定制| T3
    A3 ---|定制| T2
    A3 ---|定制| T4
```

</div>

</div>

<div v-click class="mt-4 p-4 bg-red-500/10 rounded-lg border border-red-500/30 text-center">
  <span class="text-red-400">⚠️ 碎片化</span>：每个连接都需要定制开发和维护
</div>

---

# MCP：统一的解决方案

<div class="grid grid-cols-2 gap-8 items-center">

<div>

## 核心理念

<v-clicks>

- **标准协议**：定义统一的通信规范
- **抽象层**：隔离应用与工具的具体实现
- **类比**：如同 USB-C 统一充电接口

</v-clicks>

<div v-click class="mt-6 p-4 bg-green-500/10 rounded-lg border border-green-500/30">
  <div class="text-green-400 font-bold">✅ MCP 优势</div>
  <div class="text-sm text-gray-300 mt-2">
    N 个应用 + M 个工具 = N + M 个集成
  </div>
</div>

</div>

<div v-click>

```mermaid {scale: 0.65}
flowchart TB
    subgraph Apps["AI 应用"]
        A1[Claude]
        A2[Cursor]
        A3[Gemini]
    end
    
    MCP[🔌 MCP 协议层]
    
    subgraph Servers["MCP Servers"]
        S1[GitHub Server]
        S2[Notion Server]
        S3[DB Server]
    end
    
    A1 --- MCP
    A2 --- MCP
    A3 --- MCP
    MCP --- S1
    MCP --- S2
    MCP --- S3
```

</div>

</div>

---

# MCP 架构详解

<div class="flex justify-center">

```mermaid {scale: 0.75}
flowchart TB
    subgraph Client["🖥️ MCP Client (Agent/IDE)"]
        direction TB
        LLM[大语言模型] <-->|推理/生成| Core[Agent Core]
        Core <-->|请求/响应| Transport[MCP Transport]
    end
    
    Transport <-->|JSON-RPC 2.0| Server1["📁 File Server"]
    Transport <-->|JSON-RPC 2.0| Server2["🗄️ Database Server"]
    Transport <-->|JSON-RPC 2.0| Server3["🌐 API Server"]
```

</div>

---

# MCP 三大原语

<div class="grid grid-cols-3 gap-6 mt-8">

<div v-click class="p-6 rounded-xl bg-gradient-to-b from-emerald-500/20 to-transparent border border-emerald-500/40">
  <div class="text-4xl text-center mb-4">🛠️</div>
  <div class="text-emerald-400 font-bold text-xl text-center mb-4">Tools</div>
  <div class="text-gray-400 text-sm">
    <p class="font-semibold text-gray-300 mb-2">可执行的操作</p>
    <ul class="space-y-1 list-disc list-inside">
      <li>运行脚本</li>
      <li>调用 API</li>
      <li>执行命令</li>
      <li>文件读写</li>
    </ul>
  </div>
</div>

<div v-click class="p-6 rounded-xl bg-gradient-to-b from-sky-500/20 to-transparent border border-sky-500/40">
  <div class="text-4xl text-center mb-4">📦</div>
  <div class="text-sky-400 font-bold text-xl text-center mb-4">Resources</div>
  <div class="text-gray-400 text-sm">
    <p class="font-semibold text-gray-300 mb-2">可读取的数据</p>
    <ul class="space-y-1 list-disc list-inside">
      <li>代码仓库</li>
      <li>设计规范</li>
      <li>API 文档</li>
      <li>数据库表结构</li>
    </ul>
  </div>
</div>

<div v-click class="p-6 rounded-xl bg-gradient-to-b from-violet-500/20 to-transparent border border-violet-500/40">
  <div class="text-4xl text-center mb-4">📝</div>
  <div class="text-violet-400 font-bold text-xl text-center mb-4">Prompts</div>
  <div class="text-gray-400 text-sm">
    <p class="font-semibold text-gray-300 mb-2">预定义的模板</p>
    <ul class="space-y-1 list-disc list-inside">
      <li>任务模板</li>
      <li>团队规范</li>
      <li>代码风格</li>
      <li>最佳实践</li>
    </ul>
  </div>
</div>

</div>

<div v-click class="mt-8 text-center text-gray-500 text-sm">
  通信协议基于 <span class="text-gray-300 font-mono">JSON-RPC 2.0</span>，支持 <span class="text-gray-300 font-mono">stdio</span> 和 <span class="text-gray-300 font-mono">HTTP</span> 传输
</div>

---

# MCP 实际应用示例

<div class="grid grid-cols-2 gap-6">

<div v-click>

### Notion MCP Server

```typescript
// 可用工具
{
  "tools": [
    "API-post-search",      // 搜索页面
    "API-retrieve-a-page",  // 获取页面
    "API-post-page",        // 创建页面
    "API-patch-page",       // 更新页面
    "API-query-data-source" // 查询数据库
  ]
}
```

</div>

<div v-click>

### 使用场景

```markdown
用户: 帮我在 Notion 中创建会议纪要

Agent:
1. 调用 post-search 查找会议纪要模板
2. 调用 retrieve-a-page 获取模板结构
3. 调用 post-page 基于模板创建新页面
4. 调用 patch-page 填充会议内容

输出: 已创建会议纪要，链接: xxx
```

</div>

</div>

<div v-click class="mt-6 p-4 bg-purple-500/10 rounded-lg border border-purple-500/30">
  <div class="flex items-center gap-2">
    <span class="text-2xl">🎯</span>
    <span class="text-purple-400 font-bold">生态系统快速增长</span>
  </div>
  <div class="text-gray-400 text-sm mt-2">
    OpenAI、Google DeepMind 已支持 MCP | 2025年底捐赠给 Linux Foundation
  </div>
</div>

---
layout: section
---

# ⚡ Part 3: Skills

<div class="text-gray-400 mt-4">
  可复用的智能工作流
</div>

---

# Skills：结构化的任务工作流

<div class="grid grid-cols-2 gap-8">

<div>

## 定义

<v-clicks>

**Skill = 触发条件 + 执行步骤 + 约束规则 + 输出格式**

一个完整的 Skill 包含：
- 📋 **What**：要完成什么任务
- 🎯 **When**：何时触发执行
- 📝 **How**：具体执行步骤
- ⚠️ **Guard**：边界与约束
- 📤 **Output**：预期输出格式

</v-clicks>

</div>

<div v-click>

```yaml
# 示例：代码审查 Skill
name: code-review
trigger: PR 提交时

steps:
  - 读取变更文件列表
  - 分析代码变更影响
  - 检查代码规范
  - 生成审查报告

constraints:
  - 不修改代码
  - 关注安全问题
  - 遵循团队规范

output:
  format: markdown
  sections: [summary, issues, suggestions]
```

</div>

</div>

---

# Skills / MCP / Tools 的关系

<div class="flex justify-center">

```mermaid {scale: 0.8}
flowchart TB
    subgraph Skill["🎯 Skill 层"]
        direction LR
        S1[代码审查流程]
        S2[组件开发流程]
        S3[文档生成流程]
    end
    
    subgraph MCP["🔌 MCP 层"]
        direction LR
        M1[Git Server]
        M2[IDE Server]
        M3[Doc Server]
    end
    
    subgraph Tools["🛠️ Tool 层"]
        direction LR
        T1[git diff]
        T2[file read/write]
        T3[lint check]
        T4[markdown gen]
    end
    
    S1 --> M1
    S1 --> M2
    S2 --> M2
    S2 --> M3
    S3 --> M3
    
    M1 --> T1
    M2 --> T2
    M2 --> T3
    M3 --> T4
```

</div>

<div class="grid grid-cols-3 gap-4 mt-6 text-center text-sm">
<div v-click class="text-purple-400">
  <strong>Skill</strong><br/>业务工作流编排
</div>
<div v-click class="text-blue-400">
  <strong>MCP</strong><br/>标准化工具接入
</div>
<div v-click class="text-green-400">
  <strong>Tool</strong><br/>原子操作执行
</div>
</div>

---

# Skills 的核心价值

<div class="grid grid-cols-2 gap-6 mt-4">

<div v-click class="p-5 rounded-lg bg-gradient-to-br from-blue-500/15 to-transparent border border-blue-500/30">
  <div class="text-blue-400 font-bold text-lg flex items-center gap-2">
    <span>🔄</span> 可复用性
  </div>
  <div class="text-gray-400 text-sm mt-3">
    <ul class="space-y-2">
      <li>定义一次，多次使用</li>
      <li>团队共享最佳实践</li>
      <li>减少重复配置</li>
    </ul>
  </div>
</div>

<div v-click class="p-5 rounded-lg bg-gradient-to-br from-green-500/15 to-transparent border border-green-500/30">
  <div class="text-green-400 font-bold text-lg flex items-center gap-2">
    <span>🎛️</span> 可控性
  </div>
  <div class="text-gray-400 text-sm mt-3">
    <ul class="space-y-2">
      <li>明确的执行边界</li>
      <li>权限与安全约束</li>
      <li>行为可预测</li>
    </ul>
  </div>
</div>

<div v-click class="p-5 rounded-lg bg-gradient-to-br from-yellow-500/15 to-transparent border border-yellow-500/30">
  <div class="text-yellow-400 font-bold text-lg flex items-center gap-2">
    <span>📊</span> 可审计性
  </div>
  <div class="text-gray-400 text-sm mt-3">
    <ul class="space-y-2">
      <li>每步操作可追溯</li>
      <li>版本化管理</li>
      <li>执行日志记录</li>
    </ul>
  </div>
</div>

<div v-click class="p-5 rounded-lg bg-gradient-to-br from-pink-500/15 to-transparent border border-pink-500/30">
  <div class="text-pink-400 font-bold text-lg flex items-center gap-2">
    <span>🚀</span> 可进化性
  </div>
  <div class="text-gray-400 text-sm mt-3">
    <ul class="space-y-2">
      <li>持续迭代优化</li>
      <li>基于反馈改进</li>
      <li>适应新场景</li>
    </ul>
  </div>
</div>

</div>

---
layout: section
---

# 🛠️ Part 4: 实践应用

<div class="text-gray-400 mt-4">
  真实场景与最佳实践
</div>

---

# 典型开发场景

<div class="grid grid-cols-2 gap-6">

<div v-click class="space-y-4">

### 🔍 代码理解

<div class="p-3 bg-slate-800/50 rounded-lg text-sm">

- 模块依赖分析
- 调用链追踪
- 影响范围评估
- 重构方案建议

</div>

### 🎨 UI/UX 开发

<div class="p-3 bg-slate-800/50 rounded-lg text-sm">

- 设计稿结构化拆解
- 组件变体生成
- 样式系统对齐
- 无障碍检查

</div>

</div>

<div v-click class="space-y-4">

### ✅ 质量保障

<div class="p-3 bg-slate-800/50 rounded-lg text-sm">

- 测试用例生成
- 边界条件分析
- 回归场景整理
- 代码审查辅助

</div>

### 📄 文档自动化

<div class="p-3 bg-slate-800/50 rounded-lg text-sm">

- 变更说明生成
- API 文档更新
- README 维护
- 规范文档沉淀

</div>

</div>

</div>

---

# 完整示例：组件开发流程

<div class="flex justify-center">

```mermaid {scale: 0.35}
sequenceDiagram
    participant Dev as 👨‍💻 开发者
    participant Agent as 🤖 Agent
    participant MCP as 🔌 MCP
    participant Tools as 🛠️ Tools
    
    Dev->>Agent: 创建可拖拽列表组件
    
    rect rgb(64, 64, 128)
        Note over Agent,Tools: 阶段1：理解上下文
        Agent->>MCP: 请求读取项目规范
        MCP->>Tools: read_file(design-system.md)
        Tools-->>MCP: 规范内容
        MCP-->>Agent: 组件规范、样式变量
    end
    
    rect rgb(64, 128, 64)
        Note over Agent,Tools: 阶段2：生成方案
        Agent->>Agent: 规划组件结构
        Agent->>MCP: 读取参考组件
        MCP->>Tools: read_file(List.tsx)
        Tools-->>MCP: 参考代码
    end
    
    rect rgb(128, 64, 64)
        Note over Agent,Tools: 阶段3：实现与验证
        Agent->>MCP: 创建组件文件
        MCP->>Tools: write_file(DraggableList.tsx)
        Agent->>MCP: 运行测试
        MCP->>Tools: run_command(npm test)
    end
    
    Agent-->>Dev: ✅ 组件已创建，通过测试
```

</div>

---

# 最佳实践

<div class="grid grid-cols-2 gap-8">

<div>

## ✅ 输入质量

<v-clicks>

```markdown
📋 任务模板

【目标】实现/修改 XXX 功能
【输入】
  - 相关代码路径
  - 规范文档
  - 设计稿链接
【约束】
  - API 兼容性要求
  - 性能指标
  - 安全要求
【输出】
  - 方案文档
  - 实现代码
  - 测试用例
  - 变更说明
```

</v-clicks>

</div>

<div>

## ⚠️ 关键原则

<v-clicks>

<div class="space-y-3">

<div class="p-3 bg-blue-500/10 rounded border border-blue-500/30">
  <span class="text-blue-400 font-bold">明确边界</span>
  <div class="text-sm text-gray-400">只给相关上下文，避免信息噪音</div>
</div>

<div class="p-3 bg-green-500/10 rounded border border-green-500/30">
  <span class="text-green-400 font-bold">要求自检</span>
  <div class="text-sm text-gray-400">让 Agent 说明风险点和不确定项</div>
</div>

<div class="p-3 bg-yellow-500/10 rounded border border-yellow-500/30">
  <span class="text-yellow-400 font-bold">渐进授权</span>
  <div class="text-sm text-gray-400">从只读开始，逐步开放写入权限</div>
</div>

<div class="p-3 bg-red-500/10 rounded border border-red-500/30">
  <span class="text-red-400 font-bold">验证结果</span>
  <div class="text-sm text-gray-400">人工审核关键变更，不盲目信任</div>
</div>

</div>

</v-clicks>

</div>

</div>

---

# 风险与边界

<div class="grid grid-cols-2 gap-6 mt-4">

<div v-click class="p-4 rounded-lg border border-red-500/40 bg-red-500/5">
  <div class="text-red-400 font-bold text-lg mb-3">⚠️ 已知风险</div>
  <ul class="space-y-2 text-gray-400 text-sm">
    <li><strong class="text-gray-300">幻觉</strong>：虚构不存在的 API/文件/方法</li>
    <li><strong class="text-gray-300">上下文不足</strong>：信息缺失导致错误判断</li>
    <li><strong class="text-gray-300">权限越界</strong>：未授权的系统访问</li>
    <li><strong class="text-gray-300">成本失控</strong>：长上下文/多轮调用的开销</li>
  </ul>
</div>

<div v-click class="p-4 rounded-lg border border-green-500/40 bg-green-500/5">
  <div class="text-green-400 font-bold text-lg mb-3">✅ 缓解措施</div>
  <ul class="space-y-2 text-gray-400 text-sm">
    <li><strong class="text-gray-300">沙箱执行</strong>：隔离测试环境运行</li>
    <li><strong class="text-gray-300">最小权限</strong>：按需授予必要权限</li>
    <li><strong class="text-gray-300">人工确认</strong>：关键操作需人工批准</li>
    <li><strong class="text-gray-300">日志审计</strong>：完整记录所有操作</li>
  </ul>
</div>

</div>

<div v-click class="mt-6 p-4 bg-slate-800/50 rounded-lg text-center">
  <span class="text-gray-300">🎯 核心原则：</span>
  <span class="text-purple-400 font-bold">Agent 是增强而非替代，人类保持最终决策权</span>
</div>

---

# 团队落地建议

<div class="grid grid-cols-3 gap-6 mt-6">

<div v-click class="text-center">
  <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-gradient-to-br from-purple-500 to-pink-500 flex items-center justify-center text-2xl">
    📚
  </div>
  <div class="font-bold text-gray-200 mb-2">建设技能库</div>
  <div class="text-sm text-gray-400">
    收集沉淀团队最佳实践<br/>
    统一 Prompt 模板和工作流<br/>
    持续迭代优化
  </div>
</div>

<div v-click class="text-center">
  <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-gradient-to-br from-blue-500 to-cyan-500 flex items-center justify-center text-2xl">
    🔧
  </div>
  <div class="font-bold text-gray-200 mb-2">统一 MCP 接入</div>
  <div class="text-sm text-gray-400">
    规范 Server 开发标准<br/>
    集中管理权限配置<br/>
    监控服务健康状态
  </div>
</div>

<div v-click class="text-center">
  <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-gradient-to-br from-green-500 to-emerald-500 flex items-center justify-center text-2xl">
    📊
  </div>
  <div class="font-bold text-gray-200 mb-2">规范输出验收</div>
  <div class="text-sm text-gray-400">
    定义质量检查清单<br/>
    建立审核流程<br/>
    收集使用反馈
  </div>
</div>

</div>

<div v-click class="mt-8 p-4 bg-gradient-to-r from-purple-500/20 via-blue-500/20 to-green-500/20 rounded-lg text-center">
  <span class="text-white font-bold">🚀 从小规模试点开始，验证价值后逐步推广</span>
</div>

---
layout: center
class: text-center
---

# 🎯 总结

<div class="grid grid-cols-3 gap-8 mt-8 max-w-3xl mx-auto text-left">

<div v-click class="p-4 rounded-lg bg-purple-500/10 border border-purple-500/30">
  <div class="text-purple-400 font-bold mb-2">🤖 Agent</div>
  <div class="text-sm text-gray-400">
    目标驱动的智能程序<br/>
    LLM + Tools + Memory
  </div>
</div>

<div v-click class="p-4 rounded-lg bg-blue-500/10 border border-blue-500/30">
  <div class="text-blue-400 font-bold mb-2">🔌 MCP</div>
  <div class="text-sm text-gray-400">
    统一的工具连接协议<br/>
    Tools + Resources + Prompts
  </div>
</div>

<div v-click class="p-4 rounded-lg bg-green-500/10 border border-green-500/30">
  <div class="text-green-400 font-bold mb-2">⚡ Skills</div>
  <div class="text-sm text-gray-400">
    可复用的工作流<br/>
    可控可审计可进化
  </div>
</div>

</div>

<div v-click class="mt-10 text-gray-400">
  从 <span class="text-purple-400">单点工具</span> → <span class="text-blue-400">标准协议</span> → <span class="text-green-400">团队智能</span> 的演进之路
</div>

---
layout: center
class: text-center
---

# Q & A

<div class="mt-8 text-gray-400 space-y-3">
  <p>🤔 Agent 能否串联 CI/CD 流程？</p>
  <p>🔧 MCP 如何与内部工具对接？</p>
  <p>📋 Skills 如何版本管理与审计？</p>
</div>

<div class="mt-12 text-sm text-gray-500">
  按 <kbd class="px-2 py-1 bg-gray-800 rounded">Space</kbd> 或 <kbd class="px-2 py-1 bg-gray-800 rounded">→</kbd> 翻页
</div>

---
layout: end
---

# Thank You

<div class="text-gray-400 mt-4">
  让 AI 成为你的得力助手
</div>
