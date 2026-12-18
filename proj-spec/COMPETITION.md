# 嘉立创 EDA AI 驱动硬件开发工具生态热身赛

核对日期为 2026 年 12 月 18 日。报名、规则调整及提交以[赛事主页](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)和[官方 FAQ](https://oshwhub.com/article/article_lmhssouw)为准。以下整理主赛，配套的作品分享和领券活动另计。

## 赛程与报名

| 事项 | 官方安排 |
| --- | --- |
| 报名立项、作品提交 | 2026 年 12 月 3 日至 2027 年 2 月 12 日。[嘉立创社区公告](https://activity.jlc-bbs.com/activity-detail/26120400562)标明截止当日 23:59 |
| 立项审核 | 通常在提交后两天内完成，可能需要电话确认。审核期间可测试 CLI，正式开发从立项通过后开始 |
| 结果公示 | 2027 年 3 月 1 日至 3 月 8 日 |

1. 使用最新版嘉立创 EDA 专业版桌面客户端完成 CLI 练习。可以先用 `lceda-pro doctor` 检查连接。官网给出 555 呼吸灯板练习，FAQ 允许直接按 CLI 教程操作，无需等待专用 Agent。
2. 本人使用自己的嘉立创账号，按[报名说明](https://www.jlc.com/portal/q7i65544.html)填写参赛信息、赛道、项目名称和目标。个人报名和评奖，每人限一个项目、一个赛道。赛道提交后不可修改。嘉立创集团员工不可参赛。
3. 通过后在赛期内独立开发。多模型或多个样例归入同一项目。通过赛事页面正式交件，保留提交版本，评审期间确保材料可访问。

## 赛道与选题

| 赛道 | 核心能力与作品形式 |
| --- | --- |
| AI Agent | 核心功能依赖大模型。可做独立 Agent、Agent Skill 或工作流。模型可通过宿主、云端 API 或本地接入 |
| 工具生态 | 未接入大模型时仍可独立使用。包括 EDA 插件、CLI、SDK、MCP、转换器及自动化脚本 |

[官方灵感库](https://oshwhub.com/article/article_lmecuseu)允许自选题。围绕一个具体工程环节也可以参赛。需要真实接入嘉立创 EDA CLI 或 `.eprj3` 工程，展示可复现的实际效果。仅更换界面、缺少使用场景、无明显改进的复刻、伪造运行结果、将旧成品更名参赛、核心功能及实现高度雷同，均有立项风险。

## 交付核对表

以下是对[赛事提交要求](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)的整理。勾选时保留可复查的工程版本和材料链接。

- [ ] 赛期内新建 GitHub 仓库，从启动起持续保留真实的提交或 PR。开发期可私有，交件时公开完整源码并保持评审可访问。其他托管站点无法代替 GitHub。
- [ ] 中文 README 说明安装、运行、预期结果和复现方法。附目标验收表，逐项列出完成情况及证据。
- [ ] 提供至少 3 个可运行的测试案例，核对运行命令、输入和预期结果。
- [ ] AI Agent 至少实测一家模型厂商。记录模型名称、版本、命令、样例、预期结果和实际运行记录。比较多厂商时使用相同作品版本和样例，每家只计一次。
- [ ] 演示视频说明目标用户和场景。展示真实操作、可核验输出、条件变化或异常处理，说明已实现功能、限制和复现方法。
- [ ] README 及视频话题或简介均保留完整话题 `#嘉立创EDA AI生态热身赛`。
- [ ] 在赛事页面提交作品并复核仓库和视频可访问性。

## 评审、奖项与材料使用

[赛事主页](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)列出 AI 评审、社区影响力、大众评审及专家评审。具体权重、难度分段与专项加分等待官方公布。GitHub Star 属于社区影响力的参考指标。多厂商兼容性以实测通过为准。

特等奖、金奖、银奖、铜奖和优胜奖的税前金额分别为 10 万、2.5 万、1.5 万、5000 和 2500 元。前三档另有 Offer 权益并要求本人到场领奖。合格完赛且排名前 60% 可在 150 元京东 E 卡和 300 元 SMT 券中选一项。达标完赛的 100 元彩色 PCB 券可叠加。

作品知识产权归创作者。参赛者需授权主办方免费使用相关材料进行赛事宣传、展示和推广。获奖作品下架后，主办方可署名重新上架、存档和展示参赛版本。发布前核对样例、图片、视频和依赖的许可。

## 技术资料

- [专业版命令行客户端](https://prodocs.lceda.cn/cn/api/guide/cli.html) · [面向 AI 的 CLI 文档](https://prodocs.lceda.cn/docs/cli-for-ai.md) · [PCB 网表读取接口](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getnetlist.html)
- [官方 AI 画板教程](https://oshwhub.com/article/article_lbarnkya) · [键盘全流程案例](https://oshwhub.com/article/article_vbeivixd)
- [嘉立创赛事公告及示例](https://www.jlc.com/portal/q7i65544.html) · [副屏案例](https://bitbrow.github.io/pix-esp32-p4/) · [FOC 驱动板设计输入](https://github.com/BitBrow/foc-840-eda-input)
