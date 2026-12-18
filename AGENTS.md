# Codex 项目入口

开始工作时先读 [项目规则](proj-spec/PROJECT_RULES.md) 和 [项目上下文](proj-spec/PROJECT_CONTEXT.md)，了解当前阶段、已确认事项及开放问题。选题、立项和交付前查阅 [比赛说明](proj-spec/COMPETITION.md)。

按项目规则执行 Git 和 OpenSpec 工作流。项目规则约束本目录内 OpenSpec 技能的默认步骤。普通调研、选题讨论和配置维护不自动触发提案。

## OpenSpec 指令映射

> Codex 不原生执行 Claude Code 的 `/` 指令；在本项目中，当用户输入下列指令文本时，按对应 skill 执行。

| 用户输入                             | 执行方式                                |
| ------------------------------------ | --------------------------------------- |
| `/openspec-explore`、`/opsx:explore` | 按 `openspec-explore` skill 执行        |
| `/openspec-propose`、`/opsx:propose` | 按 `openspec-propose` skill 执行        |
| `/openspec-apply`、`/opsx:apply`     | 按 `openspec-apply-change` skill 执行   |
| `/openspec-archive`、`/opsx:archive` | 按 `openspec-archive-change` skill 执行 |
| `/openspec-sync`、`/opsx:sync`       | 按 `openspec-sync-specs` skill 执行     |

- 指令后的参数原样作为对应 skill 的用户输入，例如 `/opsx:apply add-learning-roadmap` 等价于“使用 `openspec-apply-change` 处理 `add-learning-roadmap`”。
- 若当前会话没有自动暴露对应 skill，则读取 `.codex/skills/<skill-name>/SKILL.md` 并严格遵循其流程。
- 上述映射只影响用户明确输入这些 OpenSpec 指令文本的情况；普通功能开发请求不自动触发 OpenSpec。
