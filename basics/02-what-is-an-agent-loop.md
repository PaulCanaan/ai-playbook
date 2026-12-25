---
id: TB-02
entry: 2
title: "What Is an Agent Loop?"
type: basics
category: basics
stage: 2
date: 2026-10-30
status: Living
related: [what-is-an-llm, what-is-mcp]
---

# 02 · What Is an Agent Loop?

An **agent loop** is a cycle. The assistant looks at what it has, chooses an action, takes it and uses the result to decide what to do next.

Consider [the church directory](../pro-tips/04-delegating-to-ai.md). Here are two possible stopping points for the same assignment.

1. Open the registration page. It loads. Mark the link as working.
2. Open the registration page. It loads. Compare it with the current group list. The two disagree about whether the group is accepting people. Flag it for review.

Which one would you want if your friend were trying to join?

It helps to tell an assistant what would count as finished and where you’d like it to stop. In this case I’d want it to bring the discrepancy to me before it changes a public invitation.

[More questions](README.md) · [AI Playbook](../README.md)
