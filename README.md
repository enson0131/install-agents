# install-agents

一个用于统一 AI Coding Agent 规则入口的 Skill。它的目标是把项目中分散在 Claude Code、Codex、Cursor、Gemini、Copilot、OpenCode 等工具里的规则、说明和可复用技能收敛到 `.agents/`，并通过符号链接保留各平台原有入口。

这个仓库本身不是可执行程序，而是一份面向 Coding Agent 的操作规范。`SKILL.md` 定义何时触发和如何执行，`references/install-workflow.md` 提供完整安装与迁移流程。

## 解决的问题

当一个项目同时使用多个 AI Coding Agent 时，常见问题是：

- 规则分散在多个入口，维护成本高
- 多个平台内容逐渐漂移，难以保持一致
- 新项目初始化时缺少统一约束
- 旧项目迁移时容易误删原规则或遗漏平台入口

这个 Skill 将 `.agents/` 作为单一事实来源，统一维护以下内容：

- 项目主入口文档
- 分层规则目录
- 可跨工具复用的项目级 Skills
- 平台兼容入口

## 适用场景

- 新项目初始化 `.agents/`
- 将 `CLAUDE.md`、`AGENTS.md`、`.cursorrules`、`GEMINI.md` 等入口统一管理
- 将多平台 rules/skills 收敛为单一数据源
- 整理项目 AI 规范，并为多个工具保留兼容入口

如果只是单一工具下的局部规则修改，而不涉及统一管理或迁移，这个 Skill 不是首选。

## 核心能力

- 扫描仓库，识别已使用的 AI 工具、技术栈、命令和架构信号
- 在写入前输出“修改前清单”，要求用户确认
- 创建 `.agents/` 基础结构与统一入口
- 将已有规则按固定层级迁入 `.agents/rules/`
- 仅迁移可跨工具复用的 Skill 与规范，不迁移平台私有运行时配置
- 为已使用平台创建符号链接，保持原入口继续可用
- 在验证通过后再清理旧入口

## 支持的平台

Skill 通过根目录信号识别工具：

| 信号 | 工具 |
| --- | --- |
| `.claude/` 或 `CLAUDE.md` | `claude-code` |
| `.opencode/` 或 `opencode.json` | `opencode` |
| `.agents/` 或 `AGENTS.md` | `codex` |
| `.cursor/` 或 `.cursorrules` | `cursor` |
| `GEMINI.md` | `gemini` |
| `.github/copilot-instructions.md` | `copilot` |

如果没有检测到任何平台信号，执行者不应默认猜测，必须先询问用户要支持哪些平台。

## 仓库结构

```text
.
├── README.md
├── SKILL.md
└── references/
    └── install-workflow.md
```

各文件职责如下：

- `SKILL.md`：Skill 元数据、触发条件、典型场景、执行原则、产出要求
- `references/install-workflow.md`：10 个阶段的标准工作流，是执行安装或迁移时的详细操作手册
- `README.md`：面向维护者和使用者的仓库说明

## 标准工作流

这个 Skill 的执行流程固定为 10 个阶段：

1. 扫描项目，识别工具、技术栈、命令和架构
2. 输出修改前清单并等待用户确认
3. 创建 `.agents/` 基础结构
4. 生成统一入口 `MAIN.md` 与 `config.yaml`
5. 将规则迁移到统一分层目录
6. 迁移已有 AI 资产
7. 仅在必要时创建项目专属 Skill
8. 为各平台创建符号链接
9. 验证迁移结果并清理旧入口
10. 输出最终交付报告

其中第 2 步是硬约束：任何写操作前都必须先展示修改前清单。

## 目标产物

标准化后的项目至少应包含以下结构：

```text
.agents/
├── MAIN.md
├── config.yaml
├── rules/
│   ├── coding/
│   │   ├── constraints/
│   │   ├── visual/
│   │   ├── examples/
│   │   └── architecture/
│   ├── debuggability/
│   └── review/
└── skills/
```

补充约定：

- 规则文件默认使用中文
- 文件名使用英文 `kebab-case`
- 非 UI 项目可省略 `visual/`
- 额外创建 `docs/adr/` 用于承接架构决策记录

## 规则迁移模型

统一后的规则分层是这个 Skill 的核心设计：

| 内容类型 | 目标目录 |
| --- | --- |
| 项目硬约束 | `rules/coding/constraints/` |
| UI / 视觉规范 | `rules/coding/visual/` |
| 实现示范 | `rules/coding/examples/` |
| 架构和分层约束 | `rules/coding/architecture/` |
| 排障流程 | `rules/debuggability/` |
| Review / Merge 约束 | `rules/review/` |

迁移原则不是“整包搬运”，而是“按复用价值和稳定性筛选后分层落位”。

## 执行原则

- 先读参考文档，再开始执行
- 先展示清单，再做写操作
- 迁移已有规则时尽量保持原意和原文
- 验证完成前不删除旧文件
- 不迁移平台私有运行时配置和缓存

这些原则的目的是降低迁移风险，避免出现规则丢失、入口失效或平台行为变化。

## 明确保留不迁移的内容

以下内容默认保留原位，不作为跨工具统一资产迁入 `.agents/`：

- `.claude/settings.json`
- `opencode.json`
- `.gemini/settings.json`
- `.codex/`
- 平台私有 commands / agents
- 缓存、状态和其他运行时配置

这个边界很重要：本 Skill 统一的是“规则和入口”，不是“所有平台配置”。

## 符号链接策略

安装完成后，各平台入口应通过符号链接统一指向 `.agents/` 对应内容，以达到“一个地方维护，多工具同步生效”的效果。

- Unix/macOS：使用 `ln -s`
- Windows：使用 `cmd /c mklink`

执行时必须满足：

- 目标文件已存在
- 相对路径正确
- 不覆盖未迁移完成的原文件

## 完成标准

一次合格的安装或迁移应满足：

- `.agents/MAIN.md` 成为唯一统一入口
- 所有已使用平台入口都已接入 `.agents/`
- `rules` 分层清晰且 `debuggability`、`review` 独立存在
- 原工具仍可继续读取其入口、rules 或 skills
- 最终报告清楚说明新建项、迁移项、保留项和未迁移原因

## 使用建议

如果你要维护这个 Skill，建议遵循以下顺序：

1. 先修改 `references/install-workflow.md` 中的流程性约束
2. 再同步更新 `SKILL.md` 中的触发条件、原则和摘要描述
3. 最后更新 `README.md`，确保仓库说明与 Skill 行为一致

当 `SKILL.md` 和 `references/install-workflow.md` 冲突时，应以更细化的流程文档为准，并及时回补到 Skill 主文档。
