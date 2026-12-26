---
title: "Agent"
date: "2026-11-01"
draft: false
description: "Agent开发实践笔记，介绍Ralph Loop循环验证机制与Deepseek Harness的Agent Native工程经验。"
weight: 3
tags: ["Agent", "Ralph Loop", "LLM", "Harness"]
categories: ["软件工程", "工程实践"]
---

# Ralph Loop

`Ralph Loop`: 解决的核心痛点是 LLM 的“过早退出”,模型常常在自认为“差不多”时就停下，而不是真正达到客观的完成标准。
- **全新上下文**: 每次迭代都是开新的 `claude` 会话
- **完成条件**: 任务完成标准由外部校验，而非 agent 自己判断

```bash
verify_completion(){
    # verify command
    return 1
}

while true; do
    cat PROMPT.md | claude -p
    if verify_completion ; then
        break
    if
done
```

其中 `PROMPT.md` 的编写案例

```txt
system_prompt: 每轮检查当前状态，只推进一个明确的步骤，然后验证并评估结果。未完成时写文件说明下一步计划，并结束本轮。只有确定正确整个任务完成时 xxxxx 

user_prompt：yyyyy 任务
```

> [!tip]
> 与 `Ralph Loop` 对比， `Agent Loop` 是 `agent` 驱动 `LLM` 完成任务的工作模型，例如 `ReAct` 模型。而 `Ralph Loop` 是驱动 `agent` 完成任务的模型。



# Deepseek Harness

[Deepseek Harness](https://github.com/deepseek-ai/deepseek-harness) 属于比较成熟的 `Agent Native` 项目实践，因此，可以直接抄
- Agent 项目的构建历史
- 去 `AI` 味的文档
- 文档、代码同步机制
- `CI` 规范
