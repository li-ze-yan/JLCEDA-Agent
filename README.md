# JLCEDA-Agent

为[嘉立创 EDA AI 驱动硬件开发工具生态热身赛](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)准备的个人项目。目标是让硬件工程师把自己的 EDA 工程交给工具，解决一项经常遇到、结果可以复查的设计问题。

**当前处于选题调研阶段。** 拟参加 AI Agent 赛道，正在比较 PCB 布局、板壳协同和设计审查等方向。尚未确定具体功能与技术栈。此阶段的仓库仅提供项目规范和开发工作流。

## 从这里开始

- [项目上下文](proj-spec/PROJECT_CONTEXT.md)记录已确认的目标、候选题和下次讨论要解决的问题。
- [比赛说明](proj-spec/COMPETITION.md)汇总报名、立项、开源、演示及验收要求。
- [项目规则](proj-spec/PROJECT_RULES.md)说明工程验证、Git 分支和 OpenSpec 工作流。
- [Codex 入口](AGENTS.md)和 [Claude Code 入口](CLAUDE.md)共享同一套规范。

## 工作区检查

本次初始化使用 OpenSpec CLI 1.4.1。可在项目根目录检查已登记的变更、规格和格式。

```sh
openspec list
openspec list --specs
openspec validate --all --strict
```

初始目录没有变更和规格。工作流使用的外部技能见项目规则第 2 节。VS Code 设置沿用相对路径指向本地 TypeScript 和 Prettier，当前未安装项目依赖。

#嘉立创EDA AI生态热身赛
