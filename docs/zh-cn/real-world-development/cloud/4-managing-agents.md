---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体可以异步、自主地工作，但仍然需要监控这些任务。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心可以查看所有具有未关闭拉取请求 (PR) 的智能体任务、检查已执行的操作，甚至引导正在进行的会话。

本课将学习：

- 使用智能体页面监控云智能体任务。
- 在会话进行期间引导智能体，要求它添加功能。

## 场景

分配高对比度模式任务后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，将此功能一并纳入似乎很合理。现在，你将引导智能体的工作，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成所分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和所采用的方法而变化。

4. 同时查看右侧显示的拉取请求 (PR) 区域。你可以在此查看 PR 和已更改的文件，以便进一步监控工作。

## 引导云智能体

查看当前活动任务后，接下来要求 Copilot 在实现高对比度模式的同时，也添加浅色模式切换。

1. 选择与添加高对比度模式有关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。看到类似下方的消息时，就表示已经开始。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。完成发送消息时正在执行的步骤后，它会将新请求加入工作流程。

同样，这需要几分钟。可以利用这段时间回顾到目前为止学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个控制中心，你可以跟踪所有活动和已完成的任务、审查正在执行的工作，并重定向进行中的任务以调整范围或提供更多指导。

本课介绍了以下概念：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
