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

## Spring AI Session

This project explored how to preserve an agent's history as a sequence of events while keeping the model's working context small. The Session API moved into Spring AI in version 2.1.

[Original repository](https://github.com/spring-ai-community/spring-ai-session) · [Migrating from chat memory to sessions](../writing/posts/2026/spring-ai-chat-memory-to-session-api.md)
