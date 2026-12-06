---
title: "练习 5：迭代 GitHub Copilot 的成果"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，您与 GitHub Copilot 一起完成了多项任务，以改善用户体验并添加功能。您要求 Copilot 为代码添加文档、实现供设计团队迭代的相关游戏功能，以及实现包含高对比度和浅色模式切换的无障碍功能。现在来检查代码更改；如有需要，也可以向 Copilot 提供反馈，改进其成果。

### 场景

如前面多次强调的，采用生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。接下来先审查 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能提出的更改，然后再为团队其他成员启用审查。

## 安全与 GitHub Copilot 云智能体

Copilot 云智能体会异步且无人监督地执行任务，因此设有一些安全限制：

- Copilot 对存储库只有读取权限，对用于编写代码的分支才有写入权限。
- 云智能体在 GitHub Actions 中运行，并创建单独的临时环境来完成工作。
- GitHub Actions 工作流必须经人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括对 MCP 服务器的访问。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求（PR）：为代码添加文档。此处会使用 GitHub.com 上的标准 PR 界面。

> [!NOTE]
> 查看 PR 时，您可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求，也可能是更具体的标题。

> [!NOTE]
> 如果 Copilot 还在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成工作。这可能需要几分钟，您可以休息一会儿或回顾目前学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增的 TSDoc 文档注释和其他文档。具体更改可能有所不同。浏览时，留意 TSDoc 文档注释、TypeScript 约定和注释头；它们来自练习 2 开始时查看的自定义说明文件。
6. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应该会在拉取请求的检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。您可以像在团队成员评论中那样，在拉取请求或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动另一个会话来处理请求。由于结果具有非确定性，我们无法提供固定的请求文本。您可以考虑要求 Copilot：

- 在每个代码文件开头添加简短说明注释；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建 README，介绍 Astro 应用的结构。

1. 添加一条评论，请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的任一建议，也可以提出其他希望在代码库文档中看到的内容。
2. 选择 **View Session**，查看 Copilot 执行修改的过程。注意 Copilot 会启动新会话来完成更新。
3. 选择 **Back to pull request** 可返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应该会出现新的提交。
5. 选择 **Files changed** 选项卡，审查更改。

您可以继续迭代，直到满意为止。确认满意后，可以将 PR 从草稿状态改为准备审查，然后合并到 main 分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在回到 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR，也可能是更具体的标题。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的指示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应该会在拉取请求的检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：** 您还可以在 Codespace 中切换到此分支，手动测试相关游戏功能。转到 Codespace，打开终端，然后运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经实现了相关游戏功能！和之前一样，您可以与 Copilot 云智能体迭代并要求更新。例如，可以调整显示的相关游戏数量，或要求添加注释头和 TSDoc 文档注释（请记住，分配此任务时，您**还没有**更新自定义说明）。和之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查通过无障碍自定义智能体实现的功能。这个 PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 中在 mission control 提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR，也可能是更具体的标题。

> [!NOTE]
> 如果 Copilot 还在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的 UI 组件；
   - 用于保存用户偏好的本地存储；
   - 高对比度和浅色模式相关的 CSS 或样式更改；
   - 无障碍属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应该会在拉取请求的检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：** 您可以在 Codespace 中切换到此分支，手动测试无障碍功能。转到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认功能正常并且页面重新加载后仍会保留设置。

请注意，无障碍自定义智能体如何帮助 Copilot 遵循无障碍最佳实践来实现这些功能。如果发现无障碍方面的问题或改进点，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习——继续委派任务

当您可以把实际积压工作交给云智能体并转而处理其他工作时，它最能发挥作用。要养成这种习惯，可以针对存储库再创建几个议题并分配给 Copilot。例如：

- 在游戏详情页创建支持者兴趣表单；
- 为游戏列表页实现分页；
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

您已完成云智能体实践路径。在这些课程中，您：

- **检查了此存储库自带的自定义说明文件**，以便之后观察云智能体如何遵循说明；
- **将议题分配给 Copilot 云智能体**，查看它设置环境、制定计划并异步执行任务；
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换；
- **使用 Copilot 智能体页面作为 mission control**，监控并引导无障碍会话；
- **审查并迭代云智能体创建的拉取请求**，提及 `@copilot` 请求修改并批准工作流。

## 复习和后续步骤

您已完成云智能体实践路径。如需继续探索，其他实践路径可以补充本次学到的内容：

- 🖥️ **[VS Code 实践路径](../../vscode/)**——在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 实践路径](../../cli/)**——在终端中使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接，交付两个经过审查的更改。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体；
- 为其他领域创建自定义智能体；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
