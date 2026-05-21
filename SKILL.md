---
name: openspec-workflow
description: |
  Structured feature development workflow combining OpenSpec (spec-driven requirements) with Superpowers (engineering discipline).
  当用户提到"工作流"/"流程"/"openspec"/"superpowers"/"结构化开发"/"需求流程"时使用此 skill。
  Also trigger when the user asks how to approach a new feature, wants to start structured development,
  or mentions following a workflow/process for implementing changes. Even if the user just says "开始新功能" or "实现需求",
  consider whether this workflow applies — it provides the methodology for going from idea to verified code.
---

# OpenSpec + Superpowers 结构化开发工作流

> **🔴 最高优先级铁律：本 skill 是唯一流程控制器**
>
> 任何 sub-skill（包括 `superpowers:brainstorming`、`superpowers:writing-plans`、`superpowers:test-driven-development`）完成后，
> **你绝对不能跟随该 sub-skill 自己给出的"下一步建议"**。你必须立即执行流程状态检查，由本 skill 的决策树决定下一步。
>
> 这意味着：即使 brainstorming skill 建议"直接开始实现"或"写代码"，你也必须忽略，转而执行 `opsx:propose`。
> **没有例外。**

OpenSpec 管"做什么"（需求规格），Superpowers 管"怎么做"（工程质量）。所有中间产物持久化为仓库 Markdown 文件，清空上下文也不丢失。

## ⚠️ 前置检查（必须最先执行）

在执行任何其他操作之前，**必须**先验证所有依赖 skill 是否已安装。

**检查方法**：在当前会话的系统提示中，存在一个以 `The following skills are available` 开头的可用 skills 列表。逐个读取下方列表中的 skill 名称，检查它是否作为列表中的某个条目的**前缀**出现（条目格式为 `- skill-name: 描述` 或 `- skill-name`，忽略冒号后面的描述文本，只看 skill-name 部分）。

**匹配示例**：
- 列表中有 `- opsx:propose: Propose a new change...` → 匹配 `opsx:propose` ✅
- 列表中有 `- superpowers:brainstorming: You MUST use...` → 匹配 `superpowers:brainstorming` ✅
- 列表中有 `- opsx:explore`（无描述） → 匹配 `opsx:explore` ✅

**如果通过名称前缀匹配仍有疑问**：使用 Skill 工具尝试调用该 skill（如 `Skill(skill="opsx:propose")`）。如果能成功加载，说明已安装；如果报错说 skill 不存在，说明未安装。

**必需的 OpenSpec skills**：
- `opsx:propose`
- `opsx:archive`

**可选但推荐的 OpenSpec skills**：
- `opsx:explore`
- `opsx:apply`

**必需的 Superpowers skills**：
- `superpowers:brainstorming`
- `superpowers:writing-plans`
- `superpowers:test-driven-development`
- `superpowers:requesting-code-review`

**检查规则**：
- 如果任何**必需**的 skill 缺失 → 立即停止，向用户列出缺失的 skill，提示安装后再继续。不要尝试执行任何工作流步骤。
- 如果**可选**的 skill 缺失 → 告知用户，但不阻塞流程，跳过该 skill 对应的步骤。
- 检查结果必须向用户展示（如："依赖检查通过，所有 6 个必需 skill 已就绪"或"缺少 opsx:propose，请先安装"）。

## ⚠️ 流程控制（核心纪律）

**本 skill 是工作流的唯一控制器。** 每个 sub-skill 只负责完成它自己的那一步，完成后必须回到本 skill 来决定下一步。

**禁止行为**：
- ❌ 调用 `/superpowers:brainstorming` 后，顺着 brainstorming skill 自己的后续流程走
- ❌ 让任何 sub-skill 决定工作流的下一步是什么
- ❌ 连续调用多个 sub-skill 而不在中间回到本 skill 做流程检查

**正确做法**：
- ✅ 每完成一个步骤后，向用户报告当前步骤完成，明确告知下一步是什么
- ✅ 调用下一个 sub-skill 前，先确认这是本 skill 决策树规定的下一步
- ✅ 在每个步骤之间，执行一次"流程状态检查"：

```
流程状态检查（每步完成后必须执行）：
1. 刚完成的是哪一步？（Step 1-5）
2. 当前流程级别是什么？（完整/简化/最小）
3. 根据流程级别，下一步应该是什么？
4. 向用户确认后，再执行下一步
```

## 场景识别与首次响应

先执行前置检查，再判断用户意图属于哪种场景，最后决定如何响应：

### 场景 A：用户提出新需求或想开始实现

**首次响应模板**：
1. 展示前置检查结果
2. 向用户介绍工作流框架（"我们使用 OpenSpec + Superpowers 五步工作流来推进需求"）
3. 根据下面的决策树选择合适的流程级别，并告知用户选择了哪个级别及原因
4. 建议第一步操作（通常是 `/superpowers:brainstorming` 或直接 `/opsx:propose`）
5. 等用户确认后再继续

**不要**直接开始编码或分析项目代码。

### 场景 B：用户询问流程/工作流是什么

**直接简洁回答**，说明核心分工（OpenSpec 管"做什么"，Superpowers 管"怎么做"）和五步流程概要即可。不需要展开每个步骤的细节，除非用户追问。

### 场景 C：用户想跳过流程直接编码

**不要直接开始写代码**。解释为什么至少需要 spec：
- spec 防止接口设计与已有架构脱节
- spec 让设计决策可追溯
- 即使是最简功能，spec + test 的投入也远小于返工成本

然后建议裁剪后的最小流程。

## 流程决策树

```
用户提出变更需求
  │
  ├─ 变更规模？
  │   │
  │   ├─ 大特性（新模块/多文件/跨团队影响）
  │   │   └─ 完整五步：brainstorming → propose → writing-plans → TDD+review → verify+archive
  │   │
  │   ├─ 中等功能（新接口/功能增强）
  │   │   └─ 简化流程：brainstorming → propose → TDD+review → verify+archive
  │   │
  │   └─ 小修复（bug fix / 单字段修改 / 配置调整）
  │       └─ 最小流程：propose → TDD → verify+archive
  │
  └─ 用户要求"直接做"？
      └─ 建议最小流程（至少 propose + TDD），不要在没有 spec 的情况下直接编码
```

**判断规模的经验法则**：
- 涉及 3 个以上文件 → 大特性
- 涉及 1-3 个文件、边界清晰 → 中等功能
- 只改 1 个文件、逻辑简单 → 小修复

## 五步标准工作流

以下是每步的具体执行指令。**注意：每一步完成后必须回到"流程状态检查"再决定下一步。**

### Step 1：需求澄清（brainstorming）

**执行方式**：调用 `/superpowers:brainstorming`，传入用户需求描述。

**产出**：澄清后的问题定义。

**⚠️ 完成后动作**：brainstorming 完成后，立即执行流程状态检查。下一步必须是 `opsx:propose`（Step 2），不要跟随 brainstorming skill 自身的后续建议。

### Step 2：规格提案（propose）

**执行方式**：调用 `/opsx:propose`，传入经 brainstorming 澄清后的需求。

**产出** — 在 `changes/<change-id>/` 下生成：
- `proposal.md` — 为什么做（动机与背景）
- `design.md` — 技术决策与替代方案
- `specs/` — Delta Specs（ADDED / MODIFIED / REMOVED），含 GIVEN/WHEN/THEN 验收条件
- `tasks.md` — 粗粒度任务清单

规格必须精确到接口签名、数据字段、具体验收条件，禁止模糊用语。

**⚠️ 完成后动作**：propose 完成后，立即执行流程状态检查。根据流程级别决定下一步：
- 完整五步 → `writing-plans`（Step 3）
- 简化/最小流程 → 跳到 TDD（Step 4）

### Step 3：计划细化（writing-plans）

**执行方式**：调用 `/superpowers:writing-plans`，基于 `changes/<change-id>/tasks.md` 制定详细实施计划。

**产出**：2-5 分钟/任务的细粒度计划，含具体文件路径、代码片段、commit message，禁止占位符。

**⚠️ 完成后动作**：writing-plans 完成后，立即执行流程状态检查。下一步必须是 TDD 实现（Step 4）。

### Step 4：TDD 实现与审查

**TDD 铁律**：没有 failing test 前，绝对不写任何生产代码。RED → GREEN → REFACTOR。

大型功能启用 subagent 模式，每个任务用全新 subagent，完成后通过两层审查（spec 符合性 + 代码质量）。

**执行顺序**：
1. 实现：调用 `/superpowers:test-driven-development`，逐项实现 `changes/<change-id>/tasks.md` 中的任务
2. 审查：调用 `/superpowers:requesting-code-review`，审查 `changes/<change-id>/` 的所有代码变更

**⚠️ 完成后动作**：TDD+审查完成后，立即执行流程状态检查。下一步必须是闭环归档（Step 5）。

### Step 5：闭环归档

**执行方式**：依次调用 `/opsx:verify`，通过后调用 `/opsx:archive`。

功能正式合入项目规范，历史记录可追溯。

## 避坑铁律

1. **本 skill 是流程的唯一控制器** — sub-skill 完成后必须回到本 skill 做流程状态检查，绝不能让 sub-skill 决定下一步
2. **绝不能绕过流程直接改代码** — 先更新提案或规格，否则规范与代码脱节
3. **规格必须精确** — 禁止模糊用语，精确到接口签名、字段、验收条件
4. **前置检查不可跳过** — 任何工作流步骤开始前必须先确认依赖 skill 已安装
5. **前期投入，后期加速** — 需求澄清阶段充分碰撞，前期的慢换来实现的快
