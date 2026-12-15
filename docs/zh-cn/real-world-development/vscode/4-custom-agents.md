---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]可让你创建专门的 AI 助手，用于开发工作流中的特定任务或领域。通过在仓库的 `.github/agents` 文件夹中使用 Markdown 文件定义代理，你可以为 Copilot 提供有针对性的说明、最佳实践、编码模式和领域知识，帮助它更有效地完成特定类型的工作。团队可以将专业知识整理为可复用的代理，例如确保符合 [WCAG][wcag] 要求的无障碍代理、遵循安全编码实践的安全代理，或保持测试模式一致的测试代理。

自定义代理定义在项目 `.github/agents` 文件夹中的 Markdown 文件里，也可以全局定义在 `~/.copilot/agents` 中。每个文件都包含 YAML frontmatter，其中至少有 `name` 和 `description` 字段，后面是用于定义代理行为、专业知识和说明的 Markdown 提示。

### 自定义代理与代理技能

自定义代理与[代理技能][agent-skills-concept]在某些方面有所重叠。两者主要通过 Markdown 文件定义，用于告诉 AI 如何执行操作。最简单的区分方式是：**自定义代理**是执行任务的工作者，**技能**是工具。

自定义代理拥有独立的上下文窗口，能够在工作过程中协调技能，甚至协调其他代理。在本实验中，无障碍自定义代理会依据无障碍指南审查并更新网站。作为工作的一部分，它可以调用诸如拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一的正确方式。与 AI 的其他用途一样，请不断测试和迭代，找到适合你的环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，不受视觉能力或偏好影响。近期的用户反馈指出，由于文本和背景颜色之间的对比度不足，有些用户难以阅读当前的深色主题。为解决这一无障碍问题，设计团队要求实现可切换的高对比度模式。

无障碍至关重要，因此你希望尽快实现此功能。你将使用自定义代理生成此功能。

在本练习中，你将：

- 查看现有的无障碍自定义代理。
- 在 Copilot Chat 中使用无障碍代理实现高对比度模式。

## 查看无障碍自定义代理

系统已为你创建无障碍自定义代理。让我们查看其内容，了解它将如何指导 Copilot。

返回 codespace，打开终端，并从 `main` 创建一个新分支用于无障碍工作（将此工作与练习 3 的筛选 PR 分开）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须包含带有 `name` 和 `description` 的 frontmatter。

3. 浏览后续章节，其中介绍：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误。

## 在 Copilot Chat 中使用自定义代理

VS Code 会在 Copilot Chat 视图底部的代理选择器中显示 `.github/agents` 里定义的所有自定义代理。你可以选择自定义代理，将聊天会话限定为使用该代理的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始接下来的练习前，请返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始新对话。不同练习所用的模式和模型可能不同；相关步骤会具体说明。

1. 如果尚未选择，请在 Chat 视图的代理选择器中选择 **Agent**。

   ![Chat 视图中的代理选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部的代理选择器（其中显示当前代理，默认值为 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 将开始工作：探索代码库、提出更改建议并编辑项目文件。每项编辑都会在聊天中显示文件路径和可供你审查的差异。
6. 代理修改文件时，**Files changed** 指示器会随之更新。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际修改仓库，例如编辑 Astro 组件、CSS 和相关测试等现有文件。

下一课将审查并指导这项正在进行的工作。

## 总结和后续步骤

本练习介绍了 GitHub Copilot 的[自定义代理][custom-agents]，即针对特定任务和领域设计的专用 AI 助手。使用自定义代理，你可以将团队的专业知识和标准整理成可复用内容，以指导 Copilot 更有效地完成特定类型的工作。

你了解了以下概念：

- 如何定义自定义代理。
- 如何在 Copilot Chat 代理模式中使用自定义代理。

接下来，你将[监视并指导代理的工作][next-lesson]：在更改过程中进行审查，并在同一会话中添加浅色模式开关。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot 中的自定义代理][awesome-copilot-agents]

---

| [← 上一练习：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一练习：监视和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
