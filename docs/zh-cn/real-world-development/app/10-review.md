---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 App 工作流、两个 PR 里程碑、画布练习和可复用质量实践，再探索更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

您在 Tailspin Toys 的连续工作流中使用了 GitHub Copilot app。您：

- 连接了存储库，探索了应用工作区和模板创建的积压工作，并尝试了快速聊天；
- 启动范围明确的星级评分会话，在浏览器画布中审查结果，并手动合并第一个拉取请求 (PR)；
- 从筛选功能议题出发，在 **Plan** 模式中确定方案，在 **Autopilot** 模式中构建，再在 **Interactive** 模式中审查；
- 使用自定义说明引导智能体，再自定义现有的 `quality-checks` 技能，用它运行单元测试、lint 和类型检查；
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并用它在真实浏览器中体验筛选功能；
- 创建并选择质量保证 (QA) 自定义智能体，评估需求、覆盖率、技能结果和浏览器证据；
- 审查完整的筛选功能更改，并为第二个 PR 授权 **Agent Merge**；
- 使用现有的 Database Explorer 画布，再创建并测试由存储库支持的分诊画布。

## 您交付的内容

本工作坊有两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有 `starRating`，并明确显示尚未评分的状态。
2. **筛选和质量工作流**：实现筛选功能、更新说明并将其应用于功能代码、自定义 `quality-checks` 报告、创建 QA 配置，并加入相关测试。

从规划筛选功能到创建其 PR，您始终使用同一会话、工作树和分支。为了简化工作坊，我们将这些更改合并到一个 PR 中。随后，您使用现有 Database Explorer 并创建了由存储库支持的分诊画布，没有重复 PR 工作流。

## 不同类型的验证

您通过多种方式检查代码：自动化测试、亲自检查浏览器，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。创建 PR 前，QA 将这些结果与需求和测试覆盖率审查结合起来。

新增测试应解决实际缺口；如果 QA 无需添加测试，也可能是正确结果。缺少工具、跳过检查和失败都是需要明确报告的阻塞项，而不是通过。授权合并前请审查代码和证据，并在更改后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，您更新了说明、自定义技能、创建 QA 配置、配置 MCP 服务器并创建画布。请在多个会话中复用这些自定义项，并根据团队需求调整。说明设定标准，技能描述可重复任务，自定义智能体定义专用角色，MCP 服务器连接外部工具，画布提供共享的交互式界面。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择**模式和模型**。使用 **Plan** 在构建前确定方案，使用 **Interactive** 实时参与范围明确的更改，只对范围清晰且彼此隔离的任务使用 **Autopilot**。常规编辑可选择响应更快的模型；复杂工作则选择推理能力更强的模型并提高推理强度。

上下文与基础设施同样重要。明确描述希望构建的内容、原因和方式，会显著影响生成结果。决定是否开始完整会话前，可以先使用快速聊天明确想法的范围。

## 更多可探索内容

您已了解核心工作流。还可以探索以下功能：

- [**Automations**][using-automations]：用于重复性或按需任务，例如总结近期工作。采用前请审查计划、权限和范围；创建自动化任务属于后续步骤，不是本工作坊的一部分。
- **Rubber duck**：在构建前讨论问题并获得高信噪比反馈。
- [`/chronicle`][chronicle]：生成会话过程的叙述。
- [自带密钥 (BYOK)][byok]：使用自己提供商的模型，包括通过 Ollama、Foundry Local 或 LM Studio 使用本地模型。
- [Deep links][deep-links]：直接在应用中打开存储库、会话或提示。

## 后续步骤

熟练使用任何工具的最佳方式都是持续使用。可以将它用于生产代码、兴趣项目，或那个构思多年却始终没有动手构建的小应用。与团队分享经验，也向团队学习。和往常一样，继续探索文档。

如果想继续探索 GitHub Copilot 生态系统，请查看 [VS Code 实践路径][vscode-harness]、[Copilot CLI 实践路径][cli-harness]或 [Cloud agent 实践路径][cloud-harness]。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [自定义 GitHub Copilot app][customize]
- [使用自动化][using-automations]
- [使用画布扩展][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
