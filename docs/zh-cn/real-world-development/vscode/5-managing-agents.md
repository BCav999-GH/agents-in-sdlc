---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

Copilot 进入智能体模式后会自主工作——探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在您的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。您可以直接在聊天中查看每个差异、接受或拒绝单项更改，并通过后续提示引导对话来完善或扩展工作，无需离开编辑器。

在本练习中，您将：

- 实时监控无障碍智能体的工作；
- 审查并接受建议的文件编辑；
- 在会话运行期间引导智能体，要求在高对比度模式旁添加浅色模式切换功能。

## 场景

[练习 4][previous-lesson] 中使用的无障碍自定义智能体正在实现高对比度模式。工作期间，设计团队又提出了一项要求：希望为觉得默认主题太暗的用户添加浅色模式切换。您无需从头开始新对话，而是引导当前会话扩展工作范围。

## 监控 Copilot 进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和建议的编辑。每项文件编辑都会以内联方式显示在聊天中，附带差异以及 **Keep** / **Undo** 控件。

1. 返回练习 4 中打开的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容查看每次工具调用。您会看到它读取文件、编辑文件以及请求运行的终端命令。
3. 智能体建议编辑文件时，聊天中会以内联方式显示差异：
    - 选择 **Keep** 接受更改；
    - 选择 **Undo** 还原更改，让智能体重新尝试。
4. 您也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在本会话中修改的完整文件列表。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准您认可的命令。

5. 等待智能体完成高对比度模式。完成后，您会看到总结更改内容的最终消息。

## 引导智能体添加浅色模式

高对比度模式完成后，继续当前对话，要求添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留先前工作的上下文，包括修改的组件、使用的样式方法和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从先前工作继续，检查已有更改并提出浅色模式的新增内容。
3. 新编辑加入时逐项审查，就像刚才审查高对比度模式一样。每个差异都可以选择 **Keep** 或 **Undo**。
4. 如果智能体的方向不符合预期，例如尝试以您不喜欢的方式重构切换 UI，可以选择聊天输入框旁的 **Stop** 按钮停止它，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以使用后续提示要求调整（“简化 CSS——使用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式整合到现有设置面板中”）或扩展范围（“还要为两个开关添加键盘快捷方式”）。

## 审查工作文件

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查所有更改的文件。您应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件并查看差异。确认自定义智能体的无障碍模式已体现在代码中，例如 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

您使用 Copilot Chat 智能体模式监控并引导正在进行的会话：检查逐步生成的文件编辑、接受或拒绝更改，并发送后续提示扩展工作，同时保留上下文。

本课介绍了：

- 实时监控智能体工作；
- 接受或拒绝单个文件编辑；
- 使用后续提示引导正在运行的会话。

在[下一课][next-lesson]中，您将把无障碍更改发布为拉取请求，并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的成果 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
