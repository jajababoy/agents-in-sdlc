---
title: "第 6课 - 使用 Playwright MCP验证功能"
description: "在 CLI中配置 Playwright MCP，并在真实浏览器中检查筛选行为。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Model Context Protocol（MCP）服务器可让 Copilot连接外部工具。本课配置 Playwright，并使用浏览器证据验证筛选功能。

## 配置 MCP服务器

按照 Copilot CLI说明添加 Playwright MCP服务器，并确认工具可供智能体使用。

## 浏览器验证

要求智能体打开应用、选择筛选条件、观察显示结果并记录异常。审查控制台、页面状态和截图或可见证据。

## 记录结果

将验证结果用于修正筛选实现，并在拉取请求中说明已检查的场景及自动化测试之外的浏览器证据。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
