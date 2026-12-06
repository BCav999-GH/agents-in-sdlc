---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定方案，使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式下审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一项小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流程，帮助您以正确的方式构建正确的功能。本课是系列课程的第一课，您将遵循典型的智能体驱动开发流程：从议题出发生成新功能，确认代码有效、行为符合预期，最后成功合并到项目中。

> [!NOTE]
> 继续完成此功能时，将使用同一对话和分支。通常，您会为不同类型的文件创建不同分支或 PR；此处为了聚焦核心概念而简化流程。

本课将：

- 从 GitHub 议题启动新的 Copilot 对话；
- 在 Plan 模式下定义要求；
- 使用 Autopilot 模式实现新功能；
- 审查代码；
- 在转发浏览器中手动验证功能。

继续开发此功能时，您还将更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩充，访客需要按类别和发布者筛选游戏。积压工作议题描述了该功能，但例如是否允许组合筛选类别等细节需要在编码前确定。您将使用 Plan 模式确定这些细节，然后授权 Autopilot 在限定范围内实现功能。

## 背景

在开发流程中引入 AI 编码智能体并不会改变基本原则。事实上，这些原则变得更加重要！大多数开发人员都会遵循类似以下的流程：

1. 从描述待办事项的已创建议题开始。
2. 规划需要构建的内容。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码审查完成且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述步骤类似。

遵循这种标准方法，可以确保 AI 生成的代码满足既定要求，并像手写代码一样经过审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在模式之间切换：

- **Interactive**：您与智能体协作。智能体提出更改建议并等待您的输入，然后继续。
- **Plan**：智能体先创建计划，并且无法编辑项目文件。
- **Autopilot**：智能体自主工作——编写代码、运行测试并不断迭代，直至任务完成。

先在 Plan 模式下审查计划，然后使用 Autopilot 实现计划。

## 从议题开始

开始筛选工作前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，然后返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。`#` 可将 GitHub 议题或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

规划让您可以在交给 Copilot 实施前，决定功能如何实现或任务如何执行。对于复杂工作，花些时间规划总是有益的。现在切换到 Plan 模式并要求 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划！它会先探索项目，再决定最佳方案。

3. Copilot 可能会询问筛选功能应如何工作。根据自己的偏好回答，没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 向上和向下滚动，审查计划内容。
6. 如果计划中的任何部分不符合您的决定，请要求 Copilot 修改。

## 批准 Autopilot

计划编写并审查完成后，就可以开始实现！使用 Autopilot 让 Copilot 执行工作。

Autopilot 会让 Copilot 持续迭代，直到它认为任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中含义相同的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 如何按照已确定的计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，不要将检查视为已完成。

## 审查并验证实现

生成代码后，和其他代码一样，合并前需要审查。现在检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 将结果与议题以及规划时的决定进行比较。
4. 代码审查完成后，按 <kbd>Esc</kbd> 退出差异视图。
5. 审查项目检查结果，并要求 Copilot 解决任何失败项。

## 体验新功能

代码看起来不错——但实际能运行吗？像之前一样启动应用，然后通过 Codespaces 转发端口打开网站。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发布者筛选，以及计划中确定的组合筛选。
4. 确认重置和无结果时的行为符合议题和您的决定。
5. 返回 Codespace，要求 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

您使用了不同对话模式来构建并审查功能。本课中您：

- 从 GitHub 议题启动新的 Copilot 对话；
- 在 Plan 模式下定义要求；
- 使用 Autopilot 模式实现新功能；
- 审查代码；
- 在转发浏览器中手动验证功能。

接下来通过[自定义说明][next-lesson]进一步了解如何生成代码，确保代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
