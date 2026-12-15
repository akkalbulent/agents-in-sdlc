---
title: "练习 2 - 使用 Copilot 代理模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。作为开发者，你一般需要找到所有相关文件、进行更改、运行测试、调试、查找遗漏的文件并再次更新，工作往往会不断延续。

Copilot 代理模式正适用于这种情况。

Copilot 代理模式旨在让代理在 IDE 中更自主地工作。它的行为类似开发者：先探索现有项目结构，执行所需更新，运行测试等任务，并自动修复发现的问题。下面了解如何使用代理模式为网站添加功能。

> [!NOTE]
> 代理模式和云代理名称相似，但提供的体验不同。代理模式在 IDE 中执行任务，因此可以快速反馈和交互。云代理则像同事一样异步工作，并通过议题和拉取请求与你互动。

在本练习中，你将了解如何：

- 让 Copilot 代理模式探索项目、识别相关文件并协调更改。
- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能。
- 在将更改合并到代码库之前，审查 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望用户能够按类别和发行商筛选。你已在上一练习中添加了发行商 helper，现在将使用 Copilot 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行更改前，先探索 Tailspin Toys 网站，了解它目前的功能。

该网站是面向开发者的棋盘游戏众筹平台，可列出游戏并显示其详细信息。它是一个 Astro 应用，会在构建时将页面呈现为静态 HTML。页面通过 Drizzle ORM，在 frontmatter 中直接查询本地 SQLite 数据库。项目没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能使用标准 DOM API，通过精简的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动唯一的 Astro 开发服务器。请在 GitHub Codespaces 中执行以下步骤：

1. 返回 codespace。上一练习结束后，你应该位于 `main`。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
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

   Astro 开发服务器就绪后，会显示类似以下内容的横幅和 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示你在浏览器窗口中打开 `http://localhost:4321` 的对话框，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中，从终端选择 localhost URL 会自动将你重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 codespace 的私有隧道，Web 服务器目前正在该环境中运行。

### 探索网站

网站启动后，了解其功能。主要功能包括：

- **主页：** 显示棋盘游戏列表，包括标题、图片和说明。
- **游戏详细信息页：** 选择游戏后，会打开包含更多信息的页面，例如标题、说明、发行商和类别。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始新对话。不同练习所用的模式和模型可能不同；相关步骤会具体说明。

网站的初始实现已可正常运行，但我们还要添加新功能。先查看待办事项列表。使用模板创建项目时，系统已自动创建议题列表。请让 GitHub Copilot 显示这些项目。

1. 在 Chat 视图的代理选择器中选择 **Agent**。**Agent** 代理能够自主规划和实现跨文件更改、运行终端命令并调用工具。

   ![Chat 视图中的代理选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个模型。创建研讨会时，我们使用了 Claude Sonnet 4.5，因此将其列入说明，以便代码建议相对一致，确保体验良好。不过，大语言模型具有概率性，你可能会收到与研讨会示例不同的建议。这完全正常，也是预期情况。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，让它显示议题待办列表：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 以运行列出所有议题的命令。
5. 查看生成的议题列表。

你会看到 Copilot 根据它认为对用户最有用的程度为项目排定优先级。

## 审查说明文件

让代理生成代码前，先检查将用于向 Copilot 提供上下文的说明文件。你将使用[用户界面 (UI) 说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，了解如何为网站添加功能。

1. 在 codespace 中转到 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指南，其中包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 面向不同文件类型的具体说明链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置。这样便于重复使用内容、将大型说明拆分成更易管理的小部分，并链接示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行以下三项独立更新：

- 在数据层 (`src/lib/`) 中添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面，以添加筛选 UI。

此外，合并前必须运行并通过测试。Copilot 代理模式可以完成这些工作。现在开始添加功能。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 依次选择 **Add Context**、**Instructions** 和 **ui**，将其设为说明文件。

   ![选择 UI 说明文件的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图代理选择器中仍选中 **Agent**。

   ![Chat 视图中的代理选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 作为模型。
5. 使用以下提示，让 Copilot 根据待办列表中相关议题的要求实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找与功能相关文件的过程。它应该会找到数据层 helper、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多项任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，此过程可能需要几分钟。过程中，编辑器可能会出现 **Keep** 和 **Undo** 控件。Copilot 完成后，每项更改都会显示相应控件，因此无需在工作过程中选择它们。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 中询问是否运行测试的对话框屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现暂停，也可能有测试失败。这没有关系。Copilot 会在代码生成和测试之间反复迭代，直到完成任务且未检测到错误。

   ![Copilot 代理模式完整聊天会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，探索新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，你学习了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加功能。你了解了如何：

- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现功能。
- 使用 Copilot 代理模式探索项目、识别相关文件并协调更改。
- 在将更改合并到代码库之前，审查 Copilot 代理模式生成的更改和测试。

现在，使用 [Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 附加练习：实现分页

随着游戏列表不断增长，可能需要启用分页。使用本练习中学到的技能，提示 Copilot 为网站实现分页。请考虑以下事项：

- 遵循现有最佳实践，包括使用现有说明文件。
- 考虑分页的实现方式，以及是否允许用户选择每页大小或将其设为固定值。
- 编写提示时，提供 Copilot 所需的指导，帮助它按你的要求实现功能。
- 你可能需要与 GitHub Copilot 迭代交互，要求修改并补充上下文。这是使用 Copilot 的正常工作流程。

## 资源

- [Copilot Ask、Edit 和 Agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
