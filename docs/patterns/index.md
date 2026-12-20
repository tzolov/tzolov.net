---
description: Practical design notes on agent memory, tool approval, MCP, schema validation, evaluation, model integration and distributed systems.
---

# Knowledge Base

Each note starts with a concrete problem. The linked articles show the code and the trade-offs.

## Agent Architecture

**What should an agent remember between requests?** A customer gives an order number in the first message and asks for it again in the fifth. If the agent keeps only the most recent messages, the number is gone by then.

The session is not the model's context. We keep every event in an append-only log, including the tool calls and their results, and give the model a smaller view of that log. In our demo the view held only the last two turns, so the model searched the log and found the order number in the first message. A summary in the view can also carry such facts forward, but it is lossy and adds a model call to each compaction.

[Session history and compaction](../writing/posts/2026/spring-ai-chat-memory-to-session-api.md) · [Long-term memory](../writing/posts/2026/spring-ai-agentic-patterns-6-memory-tools.md) · [All articles](/writing/category/agent-architecture/)

## Tool Calling

**How can a tool call wait for approval?** A bank support agent can look up why a mortgage payment failed without asking anyone. Collecting the payment moves money, so a person must approve it first. Asking is the easy part. The answer may come hours later, after a restart, so the pause has to be stored where another process can find it.

In Spring AI 2.1 the tool loop keeps nothing while it waits: the pause is an ordinary response, and the resumption is an ordinary request. Two things remain your job. Check that this person may approve this call, and read the paused call from storage the end user cannot change. A client that can edit it can run any tool with any arguments.

[Pausing and resuming a tool call](../writing/posts/2026/spring-ai-tool-call-confirmation-park-resume.md) · [Asking a clarifying question](../writing/posts/2026/spring-ai-ask-user-question-tool.md) · [All articles](/writing/category/tool-calling/)

## Model Context Protocol

**What happens when the available tools change?** An MCP server can start with weather forecast tools and add math tools while clients are connected. Nothing restarts, but a client that still works from its first tool list will never offer the new tools to the model.

The protocol covers this with a notification: the server announces that its list has changed. The client can then read the list again, or drop the copy it has cached, so that the next model request includes the new tools.

[Dynamic tool updates](../writing/posts/2025/spring-ai-dynamic-tool-updates-with-mcp.md) · [All articles](/writing/category/model-context-protocol/)

## Structured Output

**What can a schema guarantee?** Less than it seems, when the schema is only part of the prompt. The model is asked to follow it, not forced to. Most of the time it complies. Sometimes it omits a required field or wraps the JSON in prose, and the parser throws.

There are two ways to fix this, and they work together. Many providers can enforce the schema when they generate the response, but their support for JSON Schema is often partial. Validation on your side catches the rest: it returns the specific error, such as a missing required field, so that the model knows what to correct. Spring AI makes up to three attempts by default.

[Schema validation and retries](../writing/posts/2026/spring-ai-self-correcting-structured-output.md) · [All articles](/writing/category/structured-output/)

## Evaluation

**How do you check an answer that already passes schema validation?** A weather agent reports that it is sunny in Paris, with a temperature of -255°C. A schema that asks for a number accepts it, and the answer is fluent and relevant. It is also physically impossible.

A single quality score can hide such an error, so we ask separate questions, each with its own threshold: is the answer helpful, and is it plausible? A threshold belongs to a model. For a correct answer of 15°C, a small local model gave a 0.68 probability of being plausible and a hosted one gave 0.98, so a threshold of 0.7 would reject a good answer on the local model.

[Judging answers with a decision model](../writing/posts/2026/spring-ai-decision-models-guardrails-judges.md) · [Evaluating answers with a judge model](../writing/posts/2025/spring-ai-llm-as-judge-blog-post.md) · [Filtering retrieved evidence](../writing/posts/2026/spring-ai-modular-rag-typesafe-jev.md) · [All articles](/writing/category/evaluation/)

## AI Infrastructure

**Can you switch inference providers safely?** Several providers offer an OpenAI-compatible API, so switching can look like a change of URL and model name. Compatible does not mean equal. When I wrote about them in 2024, Groq did not accept multimodal messages and the NVIDIA LLM API had no embeddings.

A text prompt that works says little about the rest. Before you switch, test each capability your application uses, such as tool calls, audio or embeddings.

[Using Groq](../writing/posts/2024/spring-ai-with-groq-a-blazingly-fast-ai-inference-engine.md) · [Using the NVIDIA API](../writing/posts/2024/spring-ai-with-nvidia-llm-api.md) · [Running models locally](../writing/posts/2024/leverage-the-power-of-45k-free-hugging-face-models-with-spring-ai-and-ollama.md) · [Audio inputs and outputs](../writing/posts/2024/spring-ai-audio-modality.md) · [All articles](/writing/category/ai-infrastructure/)

## Distributed Systems

**How can analytics follow database updates?** Change data capture reads the changes committed to a database and publishes each one as an event, in the order they were committed.

In our case study, one pipeline streams the changes from MySQL and a second one taps into it. The second counts the events by database, table and operation, and publishes the counts to Prometheus, where Grafana displays them. The source embeds the Debezium engine, so it does not need Kafka, but the embedded engine has limitations to consider.

[Change data capture with Debezium](../writing/posts/2020/case-study-change-data-capture-cdc-analysis-with-cdc-debezium-source-and-analytics-sink-in-real-time.md) · [All articles](/writing/category/distributed-systems/)
