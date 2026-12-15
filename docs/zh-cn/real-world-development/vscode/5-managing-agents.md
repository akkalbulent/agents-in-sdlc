---
title: "练习 5 - 监视和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在代理模式下使用 GitHub Copilot 时，它会自主工作：探索代码库、提出更改建议、编辑文件并运行命令。由于这些工作实时发生在你的计算机上，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接查看每项差异、接受或拒绝单项更改，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

在本练习中，你将：

- 实时监视无障碍代理的工作。
- 审查并接受建议的文件编辑。
- 在会话过程中指导代理，在高对比度开关旁添加浅色模式开关。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。工作期间，设计团队又提出一项需求：为觉得默认主题太暗的用户添加浅色模式。你不必从头开始新对话，而是继续引导现有会话来扩展工作。

## 监视 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤：它探索的文件、运行的命令和提出的编辑。每项文件编辑都会直接显示在聊天中，并带有差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 代理工作时，滚动聊天内容，查看每次工具调用。你将看到文件读取、文件编辑以及代理请求运行的终端命令。
3. 代理提出文件编辑时，差异会直接显示在聊天中：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看代理在本会话中修改的完整文件集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。仅批准你认可的命令。

5. 等待代理完成高对比度模式的实现。完成后应会显示总结更改内容的消息。

## 引导代理添加浅色模式

现在高对比度模式已完成，你将继续在同一对话中添加浅色模式开关。由于仍在同一会话中，代理会保留先前工作的上下文，包括修改的组件、样式方法和本地存储模式。

1. 在 Copilot Chat 中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会从之前的进度继续，查看已做的更改并提出浅色模式的新增内容。
3. 新编辑出现时，像处理高对比度模式一样逐项审查，并对每个差异选择 **Keep** 或 **Undo**。
4. 如果代理采用了你不希望的方向（例如以不合适的方式重构开关 UI），请使用聊天输入框旁的 **Stop** 按钮停止它，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。你可以通过后续提示要求调整（“简化 CSS，使用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个开关，将浅色模式集成到现有设置面板中”）或扩展范围（“为两个开关都添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查代理修改的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查所有已更改文件。你应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认其中体现了自定义代理的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认无误后，通过 Source Control 面板暂存并提交更改。你将在[下一课][next-lesson]中发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监视并指导了正在进行的会话：逐项审查编辑、接受或拒绝更改，并发送后续提示，在保留上下文的同时扩展工作。

在本练习中，你了解了如何：

- 实时监视代理工作。
- 接受或拒绝单项文件编辑。
- 在会话过程中指导代理。

在[下一课][next-lesson]中，你将通过拉取请求发布无障碍改进，并审查本实验中本地自定义代理所做的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一练习：自定义代理][previous-lesson] | [下一练习：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
