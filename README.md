# agent-standards

跨项目工程规则与自包含工作流技能包，面向 Antigravity、Codex、Claude Code 等现代 Agent 工具。

## 分层设计

规范按“最窄所有者”分层，具体项目规则优先于通用规则；冲突时显式说明，按实际约束收敛：

| 层级           | 目录             | 加载机制               | 职责                                               |
| -------------- | ---------------- | ---------------------- | -------------------------------------------------- |
| 全局核心纪律   | `rules/AGENTS.md` | Always-on 常驻         | 需求判断、安全推理、模块分层、语言约定、写作与提交 |
| 语言与框架规则 | `rules/*.md`      | 按文件 `glob` 自动触发 | Go / TypeScript / React 硬性编码规则               |
| 工程工作流技能 | `skills/*/`       | 按任务意图渐进式披露   | 自包含工作流及内部 `references/`，无跨目录耦合     |
| 项目规范       | 目标仓库 `AGENTS.md` | 工作区逐级自动发现  | 项目入口、命令、架构与业务规则                     |

## 文件索引

### Rules (`rules/`)

- [rules/AGENTS.md](./rules/AGENTS.md) — 常驻全局工程纪律（需求判断、安全推理、模块分层与依赖方向、代码/文档语言、提交与写作风格）。
- [rules/go.md](./rules/go.md) — Go 核心编码规则（触及 `**/*.go` / `**/go.mod` 自动触发）。
- [rules/typescript.md](./rules/typescript.md) — TypeScript 编码规则（触及 `**/*.ts` / `**/*.tsx` / `**/*.mts` / `**/*.cts` 自动触发）。
- [rules/react.md](./rules/react.md) — React 编码规则（触及 `**/*.tsx` / `**/*.jsx` 自动触发）。

### Skills (`skills/`)

每个 Skill 为独立自包含单元，可整包挂载或单独安装：

- [feature-design](./skills/feature-design/SKILL.md) — 功能契约设计、模块归属、架构评估与验收场景（含 [references/design.md](./skills/feature-design/references/design.md)）。
- [code-implementation](./skills/code-implementation/SKILL.md) — 代码修改、重构收口、命名联动与边界校验（含 [references/implementation.md](./skills/code-implementation/references/implementation.md)）。
- [behavior-testing](./skills/behavior-testing/SKILL.md) — 行为测试、回归复现与可执行约束（避免 echo test）。
- [concurrency-control](./skills/concurrency-control/SKILL.md) — L0–L3 一致性分级、确定性外部唯一键防重、业务条件写、状态分区、版本令牌归属与跨模块水平触发收敛。
- [documentation](./skills/documentation/SKILL.md) — 代码作为权威设计记录、调用方 `README.md` 与 `TESTING.md` 边界。
- [go-engineering](./skills/go-engineering/SKILL.md) — Go 变长选项模式、完成检查（`modernize` / `staticcheck` / `b.Loop`）、版本迁移与 Common Store 持久模型（含 [references/options-and-style.md](./skills/go-engineering/references/options-and-style.md)、[references/checks-and-migrations.md](./skills/go-engineering/references/checks-and-migrations.md)）。

## 安装方式

### Antigravity（推荐：原生 Plugin 挂载）

将本仓库软链到 Antigravity 全局插件目录即可直接生效（热更新，且可被 `agy plugin list` / `enable` / `disable` 管理）：

```bash
ln -s /path/to/agent-standards ~/.gemini/config/plugins/agent-standards
```

一条软链同时加载 `rules/`（常驻 + `glob` 条件规则）与全部 `skills/`，并通过以下两条命令验证：

```bash
agy plugin validate /path/to/agent-standards --strict
agy plugin list
```

### Codex

1. 将本仓库 `skills/` 注册或软链至 Codex 的 skills 目录；
2. 在 `~/.codex/AGENTS.md` 中引导读取 `<repo>/rules/AGENTS.md`，并对 Go / TypeScript / React 任务按需读取对应的 `<repo>/rules/{go,typescript,react}.md`。

### Claude Code

将 `rules/` 与 `skills/` 挂载或软链到 `~/.claude/rules/` 与 `~/.claude/skills/` 即可复用同一套文件。

## 演进规则

- 本仓库只收录**跨项目通用**的工程纪律与技能；项目特有约束写入目标仓库的 `AGENTS.md` 或模块 `README.md`。
- 新增语言或框架规则时，在 `rules/` 中新建小写 Markdown 文件并声明精确 `trigger: glob` frontmatter；体量较大时将展开细则拆入配套 Skill 的 `references/`。
- 每个 Skill 保持目录内自包含，仅通过相对路径引用自身 `references/`，引用其他 Skill 时使用技能名称。
- 合并重复规则，删除过时表述，以同一处规则为准；提交信息遵循 `docs: <变更摘要>`。
