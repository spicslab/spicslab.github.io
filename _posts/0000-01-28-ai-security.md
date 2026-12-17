---
title: AI for Security
image: images/research/icon_aisecurity.png
keywords:
  - LLM-Assisted Vulnerability Analysis
  - Jailbreak Detection
  - Agent Workflow Monitoring
  - AI Red/Blue Teaming
---

[![A code patch adds a scope check (A). A control run completes, while a test run records a denied tool call (B). The lab mascot rests its hands on the GPU server as an LLM links both pieces of evidence for analyst review.][research-figure]][research-figure]

[research-figure]: {{ '/images/research/ai_security.png' | relative_url }}?v=6b91bf654af1

When an AI tool flags a security issue, what evidence should a reviewer check first? We study how a large language model (LLM) can help analysts trace a finding to the code that changed and the events recorded during execution.

## LLM-Assisted Vulnerability Analysis

In the figure, the LLM links two pieces of evidence. The patch **(A)** shows where a developer added the permission check `check_scope()`. The execution record **(B)** shows that the control run completed and the test run ended with `call.denied`. A reviewer can follow those references to verify what happened in that run.

During vulnerability review, we ask whether a model can identify which code paths a patch protects and whether another path still needs a check. We measure the issues it misses, the false alarms it raises, and how long an analyst takes to verify each finding.

## Jailbreak Detection & Agent Workflow Monitoring

A *jailbreak* is an attempt to get a model to bypass its safeguards. An agent might propose a tool call that the system later denies. To reconstruct what happened, we compare the prompt and model response with the tool’s execution log. In controlled red-team and blue-team exercises, students compare test runs with ordinary workflows. Can the monitor tell a proposed action from an executed one, catch a prohibited response, and let routine work proceed without unnecessary alerts?
