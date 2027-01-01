---
title: "第 9课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委托的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀的 CLI工具一样，GitHub Copilot CLI包含许多用于交互的斜杠命令。这些命令会公开高级功能、后台信息和其他配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。下面继续探索几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot如何管理对话上下文。
- 使用 `/model`查看可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树和委托给 cloud agent的可选命令。

## 场景

核心 CLI工作流已经完成。现在来看一些其他功能：管理上下文、切换模型、共享会话，以及可选地委托工作给 [Copilot cloud agent][about-cloud-agent]。

## 浏览 Copilot CLI上下文

处理较大或较复杂的任务时，可能会触及模型的最大上下文窗口。Copilot CLI会在需要时自动压缩对话，也可通过斜杠命令自行检查或压缩。

1. 返回 Codespace；若尚未打开，请在存储库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌使用量，以及上下文如何分配给系统说明、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本身较小，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI会自动压缩上下文。需要自行选择压缩时机时，可使用 `/compact`。切换到无关任务并希望重新开始时，可使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发者偏好也各不相同。Copilot CLI可列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人更好地使用 AI工具。`/share`可以将会话导出为 Markdown或 HTML文件、创建可共享链接或发布 GitHub gist。

1. 输入 `/help`并查看已安装版本中的 `/share`选项。
2. 若要共享此会话，请根据需求选择目标，例如使用 `/share file`导出本地 Markdown文件。
3. 在发送给他人或发布前审查导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist为可选操作。不要发布团队无意共享的存储库或对话内容。

## 可选：横向扩展或委托

核心研讨会已经完成。Copilot CLI还提供用于处理较大任务的命令：

- `/fleet`可将独立子任务分配给多个子智能体并行运行。
- `/worktree`可为独立任务创建隔离的 Git工作树。
- `/delegate`可将任务发送给异步工作的 Copilot cloud agent；该智能体可能会创建拉取请求。

这些命令为可选项，因为它们可能创建额外的工作树或远程工作。尝试前，请先开始范围明确的新任务，并通过常规工作流审查结果。如果想深入了解异步智能体工作，请继续学习[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

在 Copilot CLI中使用斜杠命令，可以配置工具、共享会话并查看后台运行情况。在本课中，你：

- 使用 `/context`和 `/compact`探索 Copilot如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了用于并行工作、工作树和委托给 cloud agent的可选命令。

Copilot CLI提供了更多斜杠命令等待探索！通过[回顾所学内容][next-lesson]结束本次旅程，并了解后续学习方向。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
