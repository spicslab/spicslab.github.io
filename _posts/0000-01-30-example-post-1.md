---
title: AI Agent Security
image: images/research/icon_harness.png
keywords:
  - Agent Guardrails
  - MAS/MCP Security
  - Prompt Injection
  - Runtime Policy Enforcement
  - AIDC Security & Cyber Resilience
---

[![An orchestrator delegates to specialized agents. Prompt injection can enter through a document or tool response, and delegated permissions can widen. The harness checks MCP tool calls against the user’s scope, allowing reads and blocking writes on a read-only task. In the AI data center, documents feed the search index, a snapshot can restore it, and the search service depends on it.][research-figure]][research-figure]

[research-figure]: {{ '/images/research/ai_harness.png' | relative_url }}?v=92b215095933

An AI agent asked to inspect a service may also have access to a tool that can restart it. What determines which action it can take? We study how systems carry a user’s intent and permissions through tool calls, collaboration between agents, and changes to shared infrastructure.

## Agent Guardrails & Runtime Policy Enforcement

A *guardrail* is a safeguard that constrains what an agent can do. One challenge is **prompt injection**. An agent may interpret text in a retrieved document or tool response as an instruction. We study how the software that runs the agent checks a proposed action against the user’s permissions before a tool executes it. The tool, its arguments, and the resource it would affect all matter. We evaluate both the unauthorized actions that get through and the legitimate tasks that users can still complete.

## Multi-Agent Systems & MCP Security

In a **multi-agent system (MAS)**, one agent can delegate work to another that has different tools or broader privileges. If a user authorizes the first agent to read a file, what prevents a second agent from modifying it on the user’s behalf? We study how permissions carry across delegation and how to trace a tool call back to the request that authorized it.

The **Model Context Protocol (MCP)** gives AI applications a common way to connect to tools and data sources. We study which tools an application exposes to each agent, which resources those tools may access, and when an action requires explicit approval. Our lab develops an agent system for software development, [HephAgent](https://github.com/spicslab-kr/HephAgent).

## AI Data Center Security & Cyber Resilience

In an **AI data center (AIDC)**, a model checkpoint, a search index, or a deployment configuration can be as important to a running service as the server itself. We study how operators can keep track of these assets as agents and services create, copy, modify, or delete them. If an agent-generated document is removed, can the operator still locate its copies and the index entries derived from it?

That same knowledge matters during recovery. If a shared asset becomes unavailable, operators need to identify the services that depend on it, contain the disruption, and decide what to restore first. Prof. Nam is a member of the [AIDC Security Working Group](https://www.boannews.com/news/articleView.html?idxno=147760).

## Where This Research Leads

Students interested in AI platform security, cloud infrastructure, or data center operations learn to check permissions before an action, trace what changed afterward, and identify the dependencies needed to restore a service.
