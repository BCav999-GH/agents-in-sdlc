---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也涉及多个文件以及运行测试等操作。开发人员的工作流程一般包括：查找需要修改的文件、进行更改、运行测试、调试、找出遗漏的文件、再次更新……如此反复。

Copilot 智能体模式正是为此而生。

Copilot 智能体模式在 IDE 中更自主地工作。它会像开发人员一样，先探索现有项目结构，再执行必要的更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体名称相似，但面向不同的体验。智能体模式在 IDE 中执行任务，支持快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求协作。

在本练习中，您将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调多文件更改；
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能；
- 如何在将更改合并到代码库之前审查 Copilot 智能体模式生成的更改和测试。

## 场景

游戏列表不断增长，因此您希望允许用户按类别和发布者筛选。上一练习已添加 publishers helper；现在使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始更改前，先查看 Tailspin Toys 网站，了解它目前的功能。

该网站是采用开发者主题的棋盘游戏众筹平台。用户可以浏览游戏列表和详情。网站是单体 Astro 应用，构建时会将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能则通过使用标准 DOM API 的简短、限定范围的 Astro `<script>` 添加。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单体 Astro 开发服务器。按照以下步骤，在 GitHub Codespace 中运行网站：

1. 返回 codespace。上一练习结束后，您应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），在 Codespace 中打开新终端窗口。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器启动后，会显示类似下方的横幅和 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否要打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace 时，选择 Codespace 终端中的 localhost URL 会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 codespace 的私有隧道，Web 服务器会在其中运行！

### 浏览网站

网站启动后，可以浏览其功能。主要功能包括：

- **主页**：显示棋盘游戏列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后会打开详情页，其中包含游戏标题、说明、发布者和类别等信息。

## 使用 Copilot 浏览积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，以便从新的对话开始。不同练习所用模式和模型可能不同；每个步骤会在适用时说明。

网站的初始实现已经可用，但我们希望添加新功能。先查看积压工作。根据模板设置项目时，系统已自动创建一组议题；请让 GitHub Copilot 列出这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent** 智能体可自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非偏好某个模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此按照该模型撰写步骤，以便让您获得相对一致的体验。不过，大型语言模型具有非确定性，您收到的建议可能与工作坊中的示例不同。这完全正常，也在预期之中。

> [!NOTE]
> 由于大型语言模型具有非确定性，Copilot 可能使用不同的 MCP 命令，但仍应该能够完成任务。

3. 向 Copilot 发送以下提示，询问议题积压工作：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 查看生成的议题列表。

请注意，Copilot 还根据它判断对用户最有用的程度，为各项任务安排了优先级。

## 查看说明文件

让智能体生成代码前，先查看将用于向 Copilot 提供工作上下文的说明文件。您将使用 [用户界面 (UI) 说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了为网站添加功能的方法。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中关于添加功能的整体指导，包括：
   - 架构概述；
   - 组件设计、可测试性和无障碍原则；
   - 指向各类文件专用说明的链接，包括：
     - Astro；
     - Tailwind CSS；
     - Drizzle。

> [!TIP]
> 说明文件既可以引用其他说明文件，也可以引用项目中的文件。路径相对于说明文件所在位置。这样便于重复使用内容、将复杂说明拆分成更小的部分，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页面，加入筛选 UI。

此外，合并前还需要运行并通过测试。Copilot 智能体模式可以代为完成这些工作，现在开始添加功能。

1. 您可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui** 说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉菜单中仍然选中 **Agent**。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认仍然选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，让 Copilot 根据积压工作中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并查找相关文件，包括数据层 helper、UI 和测试。然后它会开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中可能会看到代码编辑器中出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会提供 **Keep** 或 **Undo** 选项，因此不必在工作进行中选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中提示用户确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 整个过程中可能会暂停，也可能会看到测试失败。这没有关系！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务且未检测到错误。

   ![包含 Copilot 智能体模式完整会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，务必审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式，为 Tailspin Toys 网站添加新功能。您了解了：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能；
- Copilot 智能体模式如何探索项目、识别相关文件并协调多文件更改；
- 如何在将更改合并到代码库之前审查 Copilot 智能体模式生成的更改和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索练习——实现分页

随着游戏列表不断增长，需要启用分页。使用本练习学到的技能，提示 Copilot 更新网站以实现分页。编写代码时可考虑：

- 遵循现有最佳实践，包括使用已有说明文件；
- 考虑分页方式：允许用户选择每页大小，还是使用固定值；
- 编写提示时，向 Copilot 提供所需指导，以便按预期实现功能；
- 可能需要与 GitHub Copilot 多次迭代，要求它修改并提供上下文。这是使用 Copilot 时的正常流程！

## 资源

- [Copilot ask、edit 和 agent 模式：功能与适用时机][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
