# 安装流程

## 目标

把任意项目初始化或迁移成统一的 `.agents/` 规则中心，作为跨工具 AI Coding Agent 的单一来源，并让项目已使用的 Agent 入口继续可用。

## 先决条件

- macOS/Linux 可直接创建符号链接。
- Windows 需要管理员终端或开发者模式；不满足时停止，并提示用户先处理权限。

## 阶段 1：扫描项目

### 1. 检测已使用的 AI 工具

按根目录信号识别工具：

| 信号 | 工具 |
| --- | --- |
| `.claude/` 或 `CLAUDE.md` | `claude-code` |
| `.opencode/` 或 `opencode.json` | `opencode` |
| `.agents/` 或 `AGENTS.md` | `codex` |
| `.cursor/` 或 `.cursorrules` | `cursor` |
| `GEMINI.md` | `gemini` |
| `.github/copilot-instructions.md` | `copilot` |

把结果记为 `tools`。这个集合决定迁移范围和软链创建范围。

如果一个信号都没有，先问用户要支持哪些平台；不要静默默认。

### 2. 检测技术栈

至少检查：

- `package.json`
- `tsconfig.json`
- `go.mod`
- `Cargo.toml`
- `pom.xml`
- `build.gradle`
- `requirements.txt`
- `pyproject.toml`
- `CMakeLists.txt`
- `Makefile`

根据依赖和目录结构补充识别框架、状态管理、构建工具和 UI 技术。

### 3. 检测常用命令

优先从这些来源提取：

- `package.json` scripts
- `Makefile` / `justfile`
- `pyproject.toml`
- CI 配置

### 4. 分析项目架构

识别：

- 模块划分
- 页面、服务、状态、路由、测试目录
- lint / format / typecheck 配置
- 业务术语和外部依赖

## 阶段 2：输出修改前清单

在执行任何写操作前，必须向用户展示“修改前清单”，并等待确认。

清单至少包含：

- 检测到的 `tools`
- 技术栈结论
- 计划创建的目录和文件
- 计划迁移的规则来源与目标位置
- 计划创建的软链
- 计划保留不动的配置
- 风险项、冲突项、待确认项

如果用户指出偏差，先修正清单再执行。

## 阶段 3：创建 `.agents/` 基础结构

最小结构：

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

注意：

- 规则文件统一使用中文。
- 文件名使用英文 kebab-case。
- 没有 UI 项目时，可省略 `visual/`。

## 阶段 4：生成统一入口与配置

### `MAIN.md`

应包含：

- 项目名称和一句话描述
- 技术栈
- 架构说明
- 常用命令
- 规则分层
- 按任务类型的读取策略
- 技能入口说明

### `config.yaml`

至少描述：

- 版本
- `tools`
- 统一入口 `.agents/MAIN.md`
- 规则根目录和层次结构

### ADR 目录

创建 `docs/adr/`。

- 如果已有明确架构决策，补建 `ADR-NNN-kebab-case-title.md`
- 如果没有，只创建空目录

## 阶段 5：迁移规则

规则分层固定如下：

- `rules/coding/constraints/`
- `rules/coding/visual/`
- `rules/coding/examples/`
- `rules/coding/architecture/`
- `rules/debuggability/`
- `rules/review/`

迁移原则：

- 评估后选择性合并，不做整包搬运
- 已有项目规则和 Skill 尽量原封不动
- 机器已强制的配置只引用，不重复抄写
- 通用教材型内容删除
- 稳定的项目事实和硬约束保留

### 迁移映射

| 来源 | 目标 |
| --- | --- |
| 项目硬约束 | `coding/constraints/` |
| UI / 视觉规范 | `coding/visual/` |
| 实现示范 | `coding/examples/` |
| 架构和分层约束 | `coding/architecture/` |
| 排障流程 | `debuggability/` |
| review / merge 约束 | `review/` |

## 阶段 6：迁移已有 AI 资产

优先迁移跨工具可复用内容：

- 入口文档：提炼到 `.agents/MAIN.md` 和 `architecture/`
- rules：按分层迁入 `.agents/rules/`
- UI 规则：迁入 `coding/visual/`
- 示例规则：迁入 `coding/examples/`
- skills：迁入 `.agents/skills/`

保留原处，不迁移：

- `.claude/settings.json`
- `opencode.json`
- `.gemini/settings.json`
- `.codex/`
- 平台私有 commands / agents 中无法跨工具复用的部分

## 阶段 7：按需创建项目 Skill

只有同时满足下面条件时才值得创建项目专属 Skill：

- 能稳定产出额外上下文、脚本、模板或固定产物
- 强依赖项目目录、命令、注册流程、模块边界或团队协议
- 单靠通用推理很难稳定做对

不要为了“以后可能用得上”创建空 Skill。

## 阶段 8：创建符号链接

根据 `tools` 或用户指定平台创建软链，使各入口统一指向 `.agents/MAIN.md`，相关 rules/skills 目录指向 `.agents/` 对应位置。

平台包括：

- `claude-code`
- `opencode`
- `codex`
- `cursor`
- `gemini`
- `copilot`

Windows 使用 `cmd /c mklink` 创建真正的符号链接。Unix/macOS 使用 `ln -s`。

执行时要保证：

- 相对路径正确
- 目标已存在
- 不覆盖未迁移的原文件

## 阶段 9：验证与清理

至少验证：

- `.agents/MAIN.md` 可读
- 各平台入口软链可读
- 各平台 rules 软链可列出

验证通过后，才删除这些已被软链替代且确认完成迁移的内容：

- 原始 `CLAUDE.md`
- 原始 `AGENTS.md`
- 原始 `GEMINI.md`
- 原始 `.github/copilot-instructions.md`
- 原始 `.claude/rules/`
- 原始 `.opencode/rules/`
- 原始 `.cursor/rules/`
- legacy `.cursorrules`

不要删除：

- settings / config
- 未迁移完成的资料
- 明确保留原处的 commands / agents

## 阶段 10：交付

最终报告至少说明：

- 创建了哪些目录、入口、规则层和 Skill
- 哪些规则或 Skill 是原样迁移
- 哪些平台入口已接通
- 哪些内容刻意保留原位
- 哪些内容没有迁移以及原因

如果用户要求提交，再执行 git add / commit。

## 完成标准

- `.agents/MAIN.md` 是唯一入口文档
- 所有已使用平台入口都接到 `.agents/MAIN.md`
- rules 分层正确
- `debuggability` 和 `review` 独立存在
- skills 和 settings/config 仍能被原工具正常使用
- 用户在执行前看过并确认过修改前 Manifest
