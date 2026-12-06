---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接通过模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道都能开箱即用。它专为同时指挥多个智能体的工作流而设计——每个智能体都在独立隔离的工作区中运行——这样您无需亲自完成所有工作，也能自动执行重复任务。Node.js 已安装、项目副本也已准备就绪，现在可以安装应用并连接该存储库。

本课将：

- 安装 GitHub Copilot app 并登录；
- 从 GitHub 存储库将项目添加到应用；
- 熟悉工作区，包括模板自动创建的积压工作；
- 通过快速聊天了解应用本身。

## 场景

团队正采用 AI 智能体处理不断增长的积压工作。Copilot app 为这些工作提供了统一的操作中心：领取议题、运行智能体、审查更改并合并拉取请求。本课会指导您完成安装和连接，并熟悉如何针对项目发起对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须启用 **GitHub Copilot app** 策略。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步自然是安装它。应用支持 Windows、macOS 和 Linux。现在安装应用、完成身份验证，并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot app 产品页面][download-app]。
2. 下载适用于当前平台的应用，并按照产品页面上的说明安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用支持数据驻留的 GitHub Enterprise Cloud，选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，先使用云帐户完成初始设置。然后打开 **Settings**，依次选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照 [Enterprise Server 登录指南][ghes-sign-in]中的说明，在浏览器中授权应用。

5. 如果初始设置流程提供了存储库选择，请选择从模板创建的 Tailspin Toys 存储库。您也可以跳过存储库选择，在初始设置完成后再添加项目。
6. 按提示选择主题，然后完成初始设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已列出，则无需再次添加。
8. 如果尚未连接存储库，选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认侧边栏中显示了存储库。按照本课程所示的布局，`tailspin-toys` 等存储库文件夹会归类到 **Sessions** 下，每个存储库下面还会列出单独的会话。

## 熟悉工作区

连接项目后，花些时间熟悉工作区。应用在侧边栏中将功能组织到以下几个区域：

- **New**：在这里启动与 Copilot 的新聊天会话。
- **Pull requests**：通过应用与 GitHub 的原生集成显示拉取请求。在这里，无需离开应用即可浏览和筛选拉取请求、检查 CI 状态以及审查拉取请求。
- **Issues**：以同样的方式显示议题。在这里可以浏览和筛选议题，并从议题启动会话。
- **Automations**：按计划或按需运行的已保存智能体任务。适合管理待办列表、定期项目维护或其他希望委派的重复性工作。总结课程会将其作为后续步骤提供链接，不会再增加一个工作坊练习。
- **Customize**：通过 MCP 服务器、插件、技能和其他组件为 Copilot app 添加功能。您会使用它配置 Playwright MCP。
- **Chats**：适合提问和集思广益的轻量对话，无需单独创建分支或工作区。开始第一次聊天后，此部分才会显示。如果还没有看到它，选择 **Sessions** 旁的 **+** 开始第一次聊天。
- **Sessions**：此处归类存储库文件夹和智能体会话。选择 `tailspin-toys` 等存储库名称以打开其存储库视图，或选择其下的会话返回对话。每个会话都在独立隔离的工作区运行，因此可以同时运行多个会话而不会发生更改冲突。您会在添加星级评分时启动第一个会话。

完成工作坊课程时，您会逐步探索工作区。

> [!TIP]
> 有疑问就问 Copilot！如果不确定如何操作或某件事是否可行，可以向 Copilot 提问，让它提供指导。

### 查找模板自动创建的积压工作

几乎每个项目都有积压工作，Tailspin Toys 也不例外。现在查看创建项目模板时自动生成的积压工作。

1. 在侧边栏的 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，而不是其下的单独会话。然后在存储库顶部导航中选择 **Issues**。
2. 按标题查找以下议题，不要假设议题编号：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择议题阅读详情。每个议题也都可以作为智能体会话的启动点。完成一项快速更改后，您会从筛选议题开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，仅显示已添加到 Copilot app 的存储库中的项目。若要查看其他存储库中的工作项，请将相应存储库添加到应用。

## 尝试快速聊天

熟悉应用的一种好方法是用它来了解*应用本身*；**快速聊天**正适合这种场景。快速聊天无需创建分支或工作树即可提问或集思广益，非常适合不需要会话的一次性问题。

1. 在侧边栏中，选择 **Chats** 旁的 **+** 打开新聊天。如果尚未显示 **Chats**，选择 **Sessions** 旁的 **+** 开始第一次聊天；之后便会显示 **Chats** 部分。
2. 询问应用自身的会话工作方式：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。您会了解到每个会话都运行在独立隔离的 git 工作树中，因此可以并行运行多个智能体而不发生更改冲突。您可以随时继续对话或开始新聊天。

## 总结和后续步骤

恭喜！您已安装 GitHub Copilot app、连接项目并探索工作区。您了解了如何：

- 安装应用并登录 GitHub；
- 从 GitHub 存储库添加项目；
- 熟悉工作区，并在 **Issues** 中查找模板创建的积压工作；
- 使用快速聊天提出一次性问题。

接下来[启动第一个智能体会话][next-lesson]，让它在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
