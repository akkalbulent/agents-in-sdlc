---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、查看了项目，并找到了预先创建的筛选议题。
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中制定方法，在 Autopilot 模式中实现，并在 Interactive 模式中审查。
- 使用自定义说明指导代理，定制现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并用它在真实浏览器中测试筛选功能。
- 创建并选择质量保证 (QA) 自定义代理，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选更改，并授权 Agent Merge 处理筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云委派的斜杠命令。

## 交付内容

本研讨会有两个 PR 里程碑，分别在从更新后的 `main` 创建的独立分支上完成：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选、更新说明并将其应用于功能、定制 `quality-checks` 报告、创建 QA 配置，并包含相关测试。

从规划筛选功能到创建其 PR，你一直使用同一个会话和分支。为了简化研讨会，我们将这些工作合并到一个 PR 中。

## 不同的验证方式

你通过多种方式检查代码：自动化测试、自己在浏览器中检查，以及 Copilot 通过 MCP 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。创建 PR 前，QA 将这些结果与需求和测试覆盖率审查结合起来。

新增测试应解决实际缺口；QA 运行后无需添加测试也可能是正确结果。授权合并前，请审查代码和证据，并在更改后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在不同会话中重复使用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复的任务，自定义代理用于定义专门角色，MCP 服务器用于连接外部工具。请检查实际更改和工具结果，而不只是代理的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 跟进范围明确的更改，使用 **Autopilot** 处理定义清晰的任务。常规编辑可选择速度较快的模型，复杂任务则选择能力更强的模型。

上下文与基础设施同样重要。清晰说明要构建*什么*、*为什么*以及*如何*实现，会显著影响输出。

## 更多探索

你已掌握核心工作流。还可以了解以下 CLI 功能：

- 使用 `/review` 请求代码审查代理分析更改。
- 使用 `/rubber-duck` 讨论问题并获得另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独的任务。
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升任何工具使用能力的最佳方法就是持续使用它。将它用于生产代码、个人项目，或你多年来一直想构建的小应用。与团队分享经验，也从团队成员的经验中学习。并且一如既往，继续探索文档。

如果要从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请查看 [VS Code 研讨会][vscode]、[GitHub Copilot 应用研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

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
