# AGENTS.md 全局规范仓库

跨项目工程约束、工作流程，以及按需读取的工程、语言和框架准则。

## 规范分层

规范按"最窄所有者"原则分层。具体规则优先于通用规则,但冲突时必须显式说明,不得默默绕过:

| 层级 | 位置 | 职责 |
| --- | --- | --- |
| 全局工程纪律 | 本仓库 `AGENTS.md` | 通用约束与按任务读取的入口 |
| 工程准则 | 本仓库 `engineering/` | 设计、实现、验证和文档的通用判断依据 |
| 工程工作流程 | 本仓库 `skills/` | 代码修改、功能契约决策和行为测试 |
| 语言规则 | 本仓库 `languages/` | 特定编程语言的编码规则 |
| 框架规则 | 本仓库 `frameworks/` | 特定框架的跨项目规则 |
| 项目规范 | 使用方项目的 `AGENTS.md` 等 | 项目入口、命令、架构和业务规则 |

## 文件索引

- 全局约束与工作入口覆盖需求解读、安全、模块分层与依赖方向、写作和提交纪律。 [AGENTS.md](./AGENTS.md)
- 设计准则说明如何判断模块、接口、权威状态和执行路径。 [engineering/design.md](./engineering/design.md)
- 实现准则涵盖根因修复、边界校验、重构、兼容性和验证。 [engineering/implementation.md](./engineering/implementation.md)
- 文档准则说明何时记录持久知识，以及 `README.md`、`DESIGN.md`、`TESTING.md` 的职责。 [engineering/documentation.md](./engineering/documentation.md)
- `languages/go.md` — Go 编码规则。任何读写、审查或重构 Go 代码前必读。
- `languages/typescript.md` — TypeScript 编码规则。任何读写、审查或重构 TypeScript 代码前必读。
- `frameworks/react.md` — React 框架规则。React 任务在 TypeScript 规则之上另行加载。
- **代码编写**覆盖每次代码修改，改前确定承载路径，改后收拢受影响区域并重新验证。 [Code implementation](./skills/code-implementation/SKILL.md)
- **功能设计**用于设计请求和仍待确定的功能契约，明确行为、归属和验收场景。 [Feature design](./skills/feature-design/SKILL.md)
- **行为测试**用于设计、编写、审查和调整测试，从真实入口验证契约，并随重构收拢失去用途的测试。 [Behavior testing](./skills/behavior-testing/SKILL.md)

## 使用方式

- **环境加载**　在 agent 环境中引入本仓库的 `AGENTS.md`，按其中的触发条件读取对应 Skill 和准则。保留目录结构以便解析相对链接。
- **项目引用**　项目在自身 `AGENTS.md` 声明采用本规范，并补充项目特有的规则与验证命令。
- **就近优先**　项目特有规则写入项目内就近的 `AGENTS.md`、模块级调用方指南 `README.md` 或维护者指南 `DESIGN.md`。

## 演进规则

- 本仓库只收录**跨项目通用**的纪律。
- 新增语言或框架规则时，在 `languages/` 或 `frameworks/` 中新建以小写名称命名的 Markdown 文件，在 `AGENTS.md` 的 “Language and framework rules” 注册精确触发条件，并同步更新本文件索引。
- 合并重复规则，删除过时表述，以同一处规则为准。
- 提交信息遵循 `docs: <变更摘要>`。
