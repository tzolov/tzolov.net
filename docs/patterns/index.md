---
description: Practical design notes on agent memory, tool approval, MCP, schema validation, evaluation, model integration and distributed systems.
---

# Knowledge Base

Each note starts with a design decision. The linked articles show how to implement it.

## Agent Architecture

**What should an agent remember between requests?** Keep the sequence of events in a session log. Build a smaller working context from that log for each model call. When compacting the context, preserve unresolved tasks and decisions that affect the next step.

For example, a travel agent can summarize a long discussion about destinations while keeping the agreed budget and a pending booking request explicit.

[Session history and compaction](../writing/posts/2026/spring-ai-session-management.md) · [Long-term memory](../writing/posts/2026/spring-ai-agentic-patterns-6-memory-tools.md) · [All articles](/writing/category/agent-architecture/)

## Tool Calling

**How can a tool call wait for approval?** Pause before executing the action. Store the proposed arguments with a request ID and show the user exactly what would happen. On approval, resume that request once. If the destination or amount of a transfer changes, ask again.

[Pausing and resuming a tool call](../writing/posts/2026/spring-ai-tool-call-confirmation-park-resume.md) · [Asking a clarifying question](../writing/posts/2026/spring-ai-ask-user-question-tool.md) · [All articles](/writing/category/tool-calling/)

## Model Context Protocol

**What happens when the available tools change?** A client can cache a server's tool list. When the server announces a change, refresh the list before building the next model request. Handle a missing tool at execution time too, since the list can change after selection.

[Dynamic tool updates](../writing/posts/2025/spring-ai-dynamic-tool-updates-with-mcp.md) · [All articles](/writing/category/model-context-protocol/)

## Structured Output

**What can a schema guarantee?** A schema can require a numeric total and a currency code. Validate the response before passing it downstream. If the response fails validation, return specific errors to the model and limit retries.

[Schema validation and retries](../writing/posts/2026/spring-ai-self-correcting-structured-output.md) · [All articles](/writing/category/structured-output/)

## Evaluation

**How do you check an answer that already passes schema validation?** An invoice total can be a valid number and still be wrong. Recompute it from line items when possible. For judgments such as whether a summary is supported by a document, give the evaluator the source text and a precise criterion.

[Evaluating answers with a judge model](../writing/posts/2025/spring-ai-llm-as-judge-blog-post.md) · [Filtering retrieved evidence](../writing/posts/2026/spring-ai-modular-rag-typesafe-jev.md) · [All articles](/writing/category/evaluation/)

## AI Infrastructure

**Can you switch inference providers safely?** Test the capabilities the application uses. A text-only smoke test can pass while audio inputs or tool calls fail. Keep a representative request for each capability and compare results across deployments.

[Running models locally](../writing/posts/2024/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama.md) · [Audio inputs and outputs](../writing/posts/2024/spring-ai-audio-modality.md) · [All articles](/writing/category/ai-infrastructure/)

## Distributed Systems

**How can analytics follow database updates?** Change data capture turns committed changes into events. Decide how downstream consumers will handle a replay. For example, counting the same purchase twice inflates revenue, so track processed event IDs or update a projection keyed by purchase.

[Change data capture with Debezium](../writing/posts/2020/case-study-change-data-capture-cdc-analysis-with-cdc-debezium-source-and-analytics-sink-in-real-time.md) · [All articles](/writing/category/distributed-systems/)
