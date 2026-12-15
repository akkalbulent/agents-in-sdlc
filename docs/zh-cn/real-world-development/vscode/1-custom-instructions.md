---
title: "练习 1 - 自定义说明 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一练习：先决条件][previous-lesson] · [下一练习：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或者 Copilot 需要了解背景信息，请确保它能够获取这些上下文。共享特定上下文的方式有很多，其中一种主要方式是使用[说明文件][instruction-files]来指导代码生成。

在本练习中，你将：

- 了解如何通过仓库自定义说明和按路径限定范围的说明文件，将项目专属上下文、编码指南和文档标准提供给 Copilot。
- 使用当前说明生成筛选功能的首个数据部分（发行商 helper）。
- 向 `.github/copilot-instructions.md` 添加适用于整个仓库的新标准。
- 再次发送相同的提示，观察生成的代码如何遵循新标准。
- 将说明更新和筛选数据部分提交并推送到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不符合你设定的某些标准。Copilot 具有非确定性。本练习的目的是观察更新说明后行为变化的*趋势*，而不是获得逐字符完全相同的输出。

## 说明文件

### 场景

与其他优秀的软件开发团队一样，Tailspin Toys 对开发实践有一套指南和要求：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代风格。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应有注释块，说明该文件的用途。

通过说明文件，你可以确保 Copilot 获得必要信息，按照这些实践完成任务。

### 自定义说明

自定义说明可向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求，从而生成更相关的建议和代码片段。你可以指定编码约定、库以及希望包含的注释类型。你可以为整个仓库创建说明，也可以针对特定文件类型或任务创建。

说明文件分为两类：

- `.github/copilot-instructions.md` 是一个会随仓库中**每个**请求发送给 Copilot 的说明文件。它应包含适用于大多数 Copilot Chat 或 CLI 请求的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md` 文件可针对特定任务或文件类型创建，例如 TypeScript 或 Astro 指南、UI 组件创建说明或单元测试说明。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 都会使用仓库级说明，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 也支持基于其他标准的说明文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

本研讨会不涵盖创建说明文件的全部内容。项目中的示例展示了一种有代表性的方法。总体而言：

- 让 `copilot-instructions.md` 专注于项目级指导，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 文件提供针对语言、文件类型（例如单元测试和 Astro 组件）或特定任务的说明。
- 使用自然语言，并清楚地说明指导内容。提供正确和错误代码示例。

使用 AI 或编写说明文件没有唯一的正确方式。通过尝试找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一套完善的说明文件。浏览本项目时，你会看到针对多种任务的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 还可以帮助生成说明文件。不同界面提供的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应界面的课程会在相关处介绍。
>
> 需要模板或起点吗？浏览 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot

## 浏览项目中的自定义说明文件

花些时间阅读仓库自带的说明文件，其中有一个核心 `copilot-instructions.md`，以及一系列针对不同任务的 `*.instructions.md` 文件。请在编辑器或 GitHub Web 界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。这些说明适用于你与 Copilot 的所有交互。
3. 查看 `.github/instructions` 文件夹，其中包含 Astro 文件、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看文件开头的 `applyTo` 字段。该字段设置一个 glob 模式（相对于仓库根目录），决定说明适用于哪些文件。此处会匹配符合 `**/*.test.ts` 的 TypeScript 测试文件。
5. 阅读有关创建单元测试的具体说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。路径相对于说明文件所在位置，而不是仓库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 章节记录了项目编码标准，但尚未要求代码内文档。接下来，你将添加 TSDoc 注释和文件注释标头的规则。

## 为更改创建分支

按照最佳实践，为更改创建一个分支。

1. 返回上一练习使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始新对话。不同练习所用的模式和模型可能不同；相关步骤会具体说明。

为了查看自定义说明的影响，先在当前说明文件生效时发送提示。稍后更新说明并重新发送同一提示，以观察差异。

1. 关闭上一练习中打开的编辑器标签页，让 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应放在哪个位置。
3. 在 Chat 视图的代理选择器中选择 **Agent**，以便 Copilot 可以修改文件。

   ![Chat 视图中的代理选择器屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用更改，通常包括 helper 文件和对应测试。
6. 注意，建议的 helper 是一个类型化函数：它将 `db` 客户端作为第一个参数，并返回类型化的发行商数组。这来自 `.github/instructions/drizzle.instructions.md` 中的数据层约定，该文件适用于 `src/lib/*.ts`。
7. 注意，建议的代码**缺少** TSDoc 文档注释和文件级注释标头。

> [!CAUTION]
> Copilot 具有概率性，因此即使没有明确要求，也可能添加文档注释。这没有关系；本练习的重点是观察更新说明后的一致性改进。

## 添加适用于整个仓库的新标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。我们将记录仓库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 章节，它应该位于第 27 行附近。此处说明了项目编码标准，但还没有代码内文档规则，因此生成的 helper 没有文档注释。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释标头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在仓库级别（`.github/copilot-instructions.md`）创建全局说明，也可以通过 `*.instructions.md` 为特定语言、文件类型或任务创建说明。对于文档注释规则等整个项目的标准，仓库级文件是合适的位置。

## 再次发送提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清除上下文。
2. 选择 `src/lib/publishers.ts`，让 Copilot 聚焦正确的文件。
3. 再次发送之前的**同一提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意，现在建议的文件开头包含类似以下内容的注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意，建议的函数现在包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用到下一练习将继续使用的实际代码中。

## 提交说明并推送分支

说明文件和其他资源一样，使用相同的源代码管理方式进行维护。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新的终端窗口。
2. 运行以下命令，确认说明更新和 helper 更改均已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新，以及 Copilot 为 helper 基础实现所做的所有文件更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到仓库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求，并关联待办列表中与文档标准相关的议题。你可以手动完成，也可以让 Copilot 使用已连接到项目的 GitHub 工具查找议题、创建 PR 并合并。

> [!NOTE]
> 本练习中 Copilot 将首次代表你执行 GitHub 操作。项目模板已配置 GitHub 工具，因此无需设置。Copilot 首次使用其中一个工具时，VS Code 可能会提示你登录 GitHub。请按照提示授权。后续练习会介绍这种连接（Model Context Protocol）的工作方式。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认已选择 **Agent**。
3. 让 Copilot 查找与更新说明文件有关的议题，并从当前分支创建 PR。要求它在 PR 中说明该 PR 会关闭议题，同时提及为后续筛选工作添加了发行商 helper 基础实现：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 将开始查找议题并创建 PR。
5. 如果 Copilot 请求执行 GitHub 操作的权限，请先检查命令，再酌情选择 **Allow**。
6. PR 创建后，使用以下提示让 Copilot 合并 PR 并将本地分支切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求执行 GitHub 操作或 shell 命令的权限，请先检查命令，再酌情选择 **Allow**。

你已在 GitHub Copilot 的帮助下创建并合并了拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何从项目说明文件中获取上下文，并在 VS Code 中使用 Copilot Chat 完成了以下工作：

- 发送代码生成提示，并观察现有说明下的生成结果。
- 向 `.github/copilot-instructions.md` 添加适用于整个仓库的新标准。
- 再次发送相同提示，观察生成代码如何遵循新标准。
- 将说明更新和发行商 helper 基础实现提交并推送到 `main`，让下一练习可以使用它们。

接下来，在[代理模式][next-lesson]中使用这些说明，让 Copilot 为代码库添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot：说明文件和其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
