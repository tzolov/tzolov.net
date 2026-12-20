---
description: Explore open-source projects for integrating models, discovering tools, delegating tasks and preserving agent session history.
---

# Projects

These are open-source projects I work on. Each example shows a design decision you can apply in your own system.

## MCP Java SDK

The Model Context Protocol gives applications a common way to discover tools and exchange context. I help maintain the Java SDK for building MCP clients and servers.

A client can discover a tool when it connects, but what happens if the server adds another one during the session? The example shows how the client refreshes its tool list.

[Source code](https://github.com/modelcontextprotocol/java-sdk) · [Dynamic tool discovery](../writing/posts/2025/spring-ai-dynamic-tool-updates-with-mcp.md)

## Spring AI

I lead this open-source project for integrating models, tools and data into Java applications. One area I work on is the loop that takes a model's tool request, runs the tool and returns the result to the model.

[Source code](https://github.com/spring-projects/spring-ai) · [How the tool calling loop works](../writing/posts/2026/spring-ai-composable-tool-calling.md)

## Spring AI Agent Utils

This library provides tools for planning tasks, asking users questions and delegating work. The subagent example shows how to give a worker its own context and return a focused result to the coordinating agent.

[Source code](https://github.com/spring-ai-community/spring-ai-agent-utils) · [Delegating work to subagents](../writing/posts/2026/spring-ai-agentic-patterns-4-task-subagents.md)

## Spring AI Session Extensions

Spring AI 2.1 keeps an agent's history as a log of events. This experimental library builds on that log. When a tool call needs approval, it records the pause so that another process can resume the work after a restart. It can also keep sessions in Kafka.

[Source code](https://github.com/spring-ai-community/spring-ai-session-extensions) · [Tool calls that survive a restart](../writing/posts/2026/spring-ai-tool-call-confirmation-park-resume.md)

## Spring AI Decision Extensions

Is this answer supported by its source? Is this request safe to act on? This library breaks such judgments into small questions, each with its own threshold. An application can use the results to retry an answer, block a request or ask a person.

[Source code](https://github.com/spring-ai-community/spring-ai-decision-extensions) · [Decision models, guardrails and judges](../writing/posts/2026/spring-ai-decision-models-guardrails-judges.md)

## Spring AI A2A

The Agent2Agent protocol (A2A) lets agents built with different frameworks call each other. I contribute to this library, which exposes a Spring AI application as an agent server.

[Source code](https://github.com/spring-ai-community/spring-ai-a2a)

## From community project to Spring AI

These four ideas started as community projects I worked on. They are now part of Spring AI, and the original repositories are archived.

- **Tool search**, since 2.0. The model looks up tools when it needs them instead of receiving every definition upfront. [How it works](../writing/posts/2025/spring-ai-tool-search-tools-tzolov.md)
- **MCP annotations**, since 2.0. Annotated Java methods become MCP tools, resources and prompts. [Building MCP servers and clients](../writing/posts/2025/spring-ai-mcp-intro-blog.md)
- **Session API**, since 2.1. An event log replaces the list of chat messages. [Migrating from chat memory](../writing/posts/2026/spring-ai-chat-memory-to-session-api.md)
- **Decision models**, since 2.1. A model answers a typed question with a probability for each option. [Structured judgment](../writing/posts/2026/spring-ai-typesafe-structured-judgment.md)
