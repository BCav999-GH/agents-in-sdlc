---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，您让 Copilot 云智能体分别处理了三项任务，以改善用户体验并添加功能。云智能体虽然设计为异步自主运行，但监控这些任务仍然很重要。

您可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，您可以查看所有创建了未关闭拉取请求（PR）的智能体任务，检查执行的操作，甚至引导正在运行的会话。

本课将：

- 使用智能体页面监控云智能体任务；
- 在会话运行期间引导智能体添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加模式切换功能，将其一并实现就很合适。您希望引导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。您应该能看到分配给 Copilot 的任务，包括：
    - 更新代码库文档；
    - 生成用于修改游戏的 API；
    - 为网站添加高对比度模式。
3. 选择其中一个正在运行的任务，检查 Copilot 已执行的操作，例如：
    - 从存储库检出代码；
    - 为 Copilot 创建工作环境；
    - 设置 MCP 服务器；
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 具体显示的步骤取决于 Copilot 的工作状态和采用的方法。

4. 同时留意右侧显示的拉取请求（PR）窗格。您可以在此查看 PR 和更改的文件，以便进一步监控任务。

## 引导云智能体

现在您已了解正在运行的任务，可以让 Copilot 在实现高对比度模式的同时，也添加浅色模式切换功能。

1. 选择与添加高对比度模式相关的会话。会话标题取决于 Copilot 使用的名称和当前工作状态。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成准备工作并开始处理任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的云智能体任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它会先完成当前步骤，然后将新要求纳入工作流程。

和之前一样，这需要几分钟。您可以利用这段时间回顾到目前为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，也就是监控和引导 GitHub Copilot 云智能体任务的中心位置。您可以在此跟踪所有正在进行和已完成的任务、审查工作进展，甚至重定向正在运行的任务以调整范围或补充指导。

您了解了以下内容：

- 使用 mission control 和智能体页面监控云智能体任务；
- 重定向正在运行的会话，要求添加其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
