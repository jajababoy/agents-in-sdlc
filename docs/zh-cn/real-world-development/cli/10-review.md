---
title: "第 10课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI、了解项目并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题出发，在 Plan模式中确定方法，在 Autopilot模式中构建，并在 Interactive模式中审查。
- 使用自定义说明指导智能体，然后自定义现有的 `quality-checks` 技能，运行单元测试、代码检查和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并为筛选 PR授权 Agent Merge。
- 探索用于上下文、模型、共享和可选云委托的斜杠命令。

## 完成的成果

研讨会包含两个 PR里程碑，分别从更新后的 `main` 创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有评分和明确的未评分状态。
2. **筛选与质量工作流：** 实现筛选、更新说明并应用到功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到创建 PR，你始终使用同一个会话和分支，并合并到一个 PR中，以简化研讨会流程。

## 不同类型的验证

你从多个角度检查代码：自动化测试、自行检查浏览器，以及通过 MCP由 Copilot探索浏览器。`quality-checks` 技能运行单元测试、代码检查和类型检查，并按新格式报告。QA将这些结果与需求审查和测试覆盖率结合起来，然后再审查 PR。

新增测试应弥补真实缺口；无需新增测试且 QA运行正确时也可能成立。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot的上下文和工具会影响工作结果。本研讨会中，你更新了说明、自定义技能、创建了 QA配置并配置了 MCP服务器。可在不同会话中复用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专业角色，MCP服务器用于连接外部工具。审查实际更改和工具结果，而不只看智能体摘要。

根据任务匹配**模式和模型**。使用 **Plan**在构建前思考方法，使用 **Interactive**在专注更改时保持参与，使用 **Autopilot**处理范围明确的任务。日常编辑可选择较快的模型，复杂工作可选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明要构建的内容、原因及方式，会显著改变结果。

## 更多探索

你已完成核心工作流。以下是值得探索的其他 CLI功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立的子任务。
- `/worktree`：为独立任务创建隔离工作树。
- `/delegate`：将任务委托给 Copilot cloud agent。

## 后续步骤

提高任何工具使用水平的最佳方式就是持续使用！可将它用于生产代码、业余项目或长期想做却一直没有开始的小应用。与团队分享你的经验，也向他们学习。并且，一如既往地探索文档。

若想从终端扩展 Tailspin Toys，请继续可选的[Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code研讨会][vscode]、[GitHub Copilot app研讨会][app]或 [Copilot cloud agent研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
