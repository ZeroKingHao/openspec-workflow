# OpenSpec + Superpowers 结构化开发工作流

将 OpenSpec（需求规格驱动）与 Superpowers（工程纪律）结合的五步开发工作流。所有中间产物持久化为仓库 Markdown 文件，上下文清空也不丢失。

## 安装

### 前置条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI 已安装
- Node.js >= 18

### 第一步：安装 Superpowers 插件

Superpowers 提供 `superpowers:*` 系列 skills，通过 Claude Code 插件市场安装：

1. 在 Claude Code 中输入 `/plugins`
2. 添加 marketplace 源：`obra/superpowers-marketplace`
3. 从该 marketplace 安装 `superpowers` 插件

安装后会提供 `superpowers:brainstorming`、`superpowers:writing-plans`、`superpowers:test-driven-development`、`superpowers:requesting-code-review` 等 skills。

### 第二步：安装 OpenSpec

OpenSpec 提供 `opsx:*` 系列 skills：

```bash
npm install -g @fission-ai/openspec
```

然后在项目目录中初始化（会自动在 `.claude/skills/` 和 `.claude/commands/` 下安装 `opsx:*` skills）：

```bash
cd your-project
openspec init
```

### 第三步：安装本 skill

将本项目整个目录复制到 Claude Code 的 skills 目录下：

```bash
# macOS / Linux
cp -r openspec-workflow ~/.claude/skills/openspec-workflow

# Windows (PowerShell)
Copy-Item -Recurse openspec-workflow "$env:USERPROFILE\.claude\skills\openspec-workflow"
```

目录结构：

```
openspec-workflow/
├── SKILL.md          # Skill 主文件
├── README.md         # 本文件
└── evals/
    └── evals.json    # 评估用例
```

### 安装验证

在 Claude Code 中输入 `/openspec-workflow`，工作流会自动执行前置检查，确认所有依赖 skill 已就绪。如果看到 "依赖检查通过，所有 6 个必需 skill 已就绪" 即表示安装成功。

## 依赖

本 skill 不独立工作，需要以下 skill 配合使用。**安装本 skill 前请先确认依赖已就绪。**

### 必需

| Skill | 用途 | 安装步骤 |
|---|---|---|
| `opsx:propose` | 生成规格提案（proposal、design、specs、tasks） | 第二步：`npm install -g @fission-ai/openspec` → `openspec init` |
| `opsx:archive` | 闭环归档，将功能合入项目规范 | 同上 |
| `superpowers:brainstorming` | Step 1 需求澄清 | 第一步：通过 Claude Code 插件市场安装 `superpowers` |
| `superpowers:writing-plans` | Step 3 计划细化 | 同上 |
| `superpowers:test-driven-development` | Step 4 TDD 实现 | 同上 |
| `superpowers:requesting-code-review` | Step 4 代码审查 | 同上 |

### 可选（推荐）

| Skill | 用途 | 安装步骤 |
|---|---|---|
| `opsx:explore` | 需求探索模式 | 第二步：`openspec init` |
| `opsx:apply` | 实现任务 | 同上 |

## 快速开始

安装完成后，在 Claude Code 中提到以下关键词即可触发：

- "工作流" / "流程" / "openspec" / "superpowers" / "结构化开发" / "需求流程"
- "开始新功能" / "实现需求" / "帮我做个功能"

示例：

```
我要给系统加一个批量操作功能，请帮我开始这个需求。
```

## 注意事项

本 skill 是 **OpenSpec + Superpowers 的组合工作流**，要求运行环境同时安装并支持这两组 skill 插件。如果你的环境只安装了其中一组，或使用的 AI 工具不支持这两个插件体系，本 skill 将无法正常工作，前置检查步骤会报错并停止执行。

## 工作流概览

```
brainstorming → propose → writing-plans → TDD+review → verify+archive
   (需求澄清)    (规格提案)   (计划细化)     (实现与审查)    (闭环归档)
```

根据变更规模可裁剪为简化流程或最小流程，详见 SKILL.md。
