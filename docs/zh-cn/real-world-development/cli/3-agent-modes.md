---
title: "第 3课 - 智能体模式：Plan 与 Autopilot"
description: "使用 Plan确定方案，使用 Autopilot根据议题构建筛选功能，并在 Interactive模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小功能之后，更大的更改需要更稳健的流程。GitHub Copilot CLI与组织现有流程配合，可以确保构建正确的功能并遵循正确的方法。本课将采用典型的智能体驱动开发流程：从议题出发生成新功能，确认代码有效、功能符合预期，并最终成功合并到项目。

> [!NOTE]
> 在继续筛选功能工作流时，将使用同一个对话和分支。通常处理不同文件类型时应使用不同分支或 PR，但这里会采取简化方式，以便专注于核心概念。

本课中，你将：

- 根据 GitHub议题开始新的 Copilot对话。
- 在 Plan模式中确定需求。
- 使用 Autopilot模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续开发筛选功能时，将更新存储库说明、自定义现有 `quality-checks`技能、添加 MCP验证、创建 QA智能体并创建功能 PR。

## 场景

Tailspin Toys的目录不断扩充，访问者需要按类别和发行商筛选游戏。待办事项议题描述了功能，但类别组合方式等细节需要在编写代码前达成一致。将使用 Plan模式解决这些决定，再使用 Autopilot实现有明确边界的方案。

## 后台

在开发流程中引入 AI编码智能体不会改变基本原则，反而会使这些原则更加重要。大多数开发者会遵循以下流程：

1. 从描述待办事项的议题出发。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 在代码审查通过且持续集成成功后合并代码。

> [!NOTE]
> 确切流程会因团队和组织而异，但大多数流程都是上述主题的变体。

坚持这一标准流程，可以确保 AI生成的代码满足要求，并经过与手写代码相同的审查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换：

- **Interactive**：你与智能体协作。智能体提出更改，并在继续前等待输入。
- **Plan**：智能体首先制定计划，并禁止编辑项目文件。
- **Autopilot**：智能体自主工作——编写代码、运行测试并迭代，直至任务完成。

先进入 Plan模式、审查计划，再使用 Autopilot实施。

## 从议题出发

开始筛选工作前，返回 Codespace并确保存储库与终端已准备就绪。

1. 返回 Codespace；如果已停止，请先重启。
2. 确认星级评分 PR已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示全部议题。
8. 使用方向键高亮标题为 **Allow users to filter games by category and publisher**的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session**选项卡。

提示词现在会以 `#7`（或类似编号）开头。`#`用于将 GitHub议题或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划可以让你在交给 Copilot之前确定实现功能或执行任务的方法。对于复杂工作，花一点时间规划始终是好主意。切换到 Plan模式，请 Copilot制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan模式，并确认提示词下方的模式指示器显示 **Plan**。
2. 在已添加的议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot会先探索项目，再确定最佳方法。

3. Copilot可能会询问筛选能力的具体工作方式。请根据偏好回答；此处没有固定答案。
4.计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 请 Copilot修改与决定不符的任何部分。

## 批准 Autopilot

计划已经编写并审查完成，现在可以实施！让 Copilot使用 Autopilot完成工作。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中含义相近的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3.观察 Copilot按照既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实施，因此请先审查计划。如果 Copilot报告缺少依赖项或端口冲突，请先解决环境问题，再认为检查已完成。

## 审查并验证实现

生成代码后，应像审查其他代码一样进行审查，然后再合并。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive模式，并确认指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现与测试。
3. 将结果与议题及规划期间的决定进行比较。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异界面。
5. 审查项目检查的输出，并请 Copilot解决失败项。

## 浏览新功能

代码看起来不错，但能否运行？像之前一样启动应用，并通过 Codespaces转发的端口打开站点。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及计划中确定的组合。
4. 确认重置和空结果行为符合议题和决定。
5. 返回 Codespace，并请 Copilot停止已启动的开发服务器。

## 总结与后续步骤

你已使用不同的对话模式构建并审查功能。本课中，你：

- 根据 GitHub议题开始了新的 Copilot对话。
- 在 Plan模式中确定了需求。
- 使用 Autopilot模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[使用自定义说明][next-lesson]进一步了解代码生成过程及文档化实践。

## 资源

- [GitHub Copilot CLI中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
