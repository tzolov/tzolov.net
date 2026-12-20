---
description: Explore open-source projects for integrating models, discovering tools, delegating tasks and preserving agent session history.
---

# Projects

These are the open-source projects I work on. For each one I describe the problem it solves, and link to an article with the code where there is one.

## MCP Java SDK

The Model Context Protocol gives applications a common way to discover tools and exchange context. I help maintain the Java SDK for building MCP clients and servers.

A server can add or remove tools while clients are connected. The example starts with weather forecast tools, adds math tools at runtime, and shows how the client learns about them without a restart.

[Source code](https://github.com/modelcontextprotocol/java-sdk) · [Dynamic tool discovery](../writing/posts/2025/spring-ai-dynamic-tool-updates-with-mcp.md)

## Spring AI

I lead this open-source project for integrating models, tools and data into Java applications. One area I work on is the tool loop, which runs the tools a model asks for and returns the results until the model has an answer. In 1.x each chat model had its own private loop, and there was no way to hook into it. In 2.0 we moved the loop into the advisor chain, so you can observe each step and combine it with memory, validation or your own advisors.

[Source code](https://github.com/spring-projects/spring-ai) · [How the tool calling loop works](../writing/posts/2026/spring-ai-composable-tool-calling.md)

## Spring AI Agent Utils

One agent that does everything fills its context with details it no longer needs. This library provides tools for planning tasks, asking users questions and delegating work. In the example, each subagent works in its own context window and returns only its essential findings to the main agent.

[Source code](https://github.com/spring-ai-community/spring-ai-agent-utils) · [Delegating work to subagents](../writing/posts/2026/spring-ai-agentic-patterns-4-task-subagents.md)

## Spring AI Session Extensions

Spring AI 2.1 can pause a tool call until a person approves it, and it keeps an agent's history as a log of events. What is missing is a record that says: this session is waiting for a person, and this is the question. This library adds that record to the log, so another process can resume the work after a restart. It also has a Kafka repository for sessions. The library is experimental, and its API can still change.

[Source code](https://github.com/spring-ai-community/spring-ai-session-extensions) · [Tool calls that survive a restart](../writing/posts/2026/spring-ai-tool-call-confirmation-park-resume.md)

## Spring AI Decision Extensions

A weather answer of -255°C can be fluent and relevant, and still be impossible. One overall score can hide that. This library builds judges and guardrails from small typed questions, each with its own threshold. An application can use the results to retry an answer, block a request or mark it for review. It is an early release, so its API can still change.

[Source code](https://github.com/spring-ai-community/spring-ai-decision-extensions) · [Decision models, guardrails and judges](../writing/posts/2026/spring-ai-decision-models-guardrails-judges.md)

## Spring AI A2A

The Agent2Agent protocol (A2A) lets agents built with different frameworks call each other. I contribute to this library, which exposes a Spring AI application as an agent server.

[Source code](https://github.com/spring-ai-community/spring-ai-a2a)

## From community project to Spring AI

These four ideas started as community projects I worked on. They are now part of Spring AI, and the original repositories are archived.

- **Tool search**, since 2.0. The model looks up tools when it needs them instead of receiving every definition upfront. In our preliminary measurements with 28 tools, this used 34-64% fewer tokens, at the price of more requests. [How it works](../writing/posts/2025/spring-ai-tool-search-tools-tzolov.md)
- **MCP annotations**, since 2.0. Annotated Java methods become MCP tools, resources and prompts. [Building MCP servers and clients](../writing/posts/2025/spring-ai-mcp-intro-blog.md)
- **Session API**, since 2.1. An append-only event log replaces the list of chat messages, so the context can be compacted without losing the history. [Migrating from chat memory](../writing/posts/2026/spring-ai-chat-memory-to-session-api.md)
- **Decision models**, since 2.1. A model answers a typed question with a probability for each option. [Structured judgment](../writing/posts/2026/spring-ai-typesafe-structured-judgment.md)
