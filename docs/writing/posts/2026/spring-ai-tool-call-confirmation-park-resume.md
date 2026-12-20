---
original_url: https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume
date:
  created: 2026-11-24
categories:
  - Tool Calling
tags:
  - Spring AI
  - Human in the Loop
slug: spring-ai-tool-call-confirmation-park-resume
---
# Human in the Loop with Spring AI 2.1: Tool Calls That Survive a Restart

**Spring AI:** [Tool Call Confirmation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html) | [Session Extensions](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/) | [Demo](https://github.com/tzolov/voxxeddays2026-demo/tree/main/25-bank-agent-park-resume)

A bank support agent can look up why a mortgage payment failed. That is reading, and the model may do it on its own. Collecting the payment today moves money, and a person must approve it first.

<!-- more -->

Asking "may I?" is the easy part. The hard part is the wait. The approver answers minutes or hours later, maybe on another instance of the application, maybe after a restart. Whatever the agent was doing must still be there when the answer comes.

In Spring AI 2.0, approving a tool call meant [user-controlled tool execution](https://spring.io/blog/2026/06/15/spring-ai-composable-tool-calling#user-controlled-tool-execution): you switch the tool loop off and run every round yourself. That is a lot to take over for one call. Spring AI 2.1 adds [tool call confirmation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html): you mark a tool, and the loop runs the harmless tools as before and pauses only when the model asks for a marked one.

The [2.1.0 GA announcement](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now#building-blocks-for-agents) covered it in one paragraph. This post shows how it works, and how the new community project [Spring AI Session Extensions](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/) keeps the pause in the session log, so that another process can resume it.

## Mark the tool

The mark goes on the tool. This is the mortgage service of the demo, an ordinary Spring `@Service`:

```java
@Tool(description = "Returns the customer's mortgage payments for one month: due date, amount in CHF, status and, "
        + "for a failed payment, the reason.")
public String mortgagePaymentStatus(@ToolParam(description = "The month, as YYYY-MM") String month,
        ToolContext toolContext) { ... }

// This call moves money, so a person approves it first
@Tool(description = "Collects the planned retry of a failed mortgage payment today instead of on its planned "
        + "date. It debits the customer's account.", requiresConfirmation = true)
public String retryMortgagePaymentNow(@ToolParam(description = "The month of the payment, as YYYY-MM") String month,
        ToolContext toolContext) { ... }
```

The first tool runs as before. A call of the second one pauses the loop.

The annotation is the default rule. Two more ways cover the cases it cannot:

- **Tools you do not own**, such as MCP tools, are named with a property: `spring.ai.tools.confirmation.tools=deleteFile,transferMoney`.
- **Rules that depend on the arguments**, such as a transfer above an amount, are a [`ToolCallConfirmationPolicy`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html#confirmation-policy) bean.

Spring Boot combines the annotation, the property and every policy bean: a call needs confirmation when any of them says so.

## A pause is an ordinary response

This section does the steps by hand, with the plain Spring AI API. [Park and resume](#park-and-resume) below shows how `TurnAdvisors` does them for you.

When the model asks for a marked tool, no tool call of that reply runs. The reply goes back to your application, and it names the calls that wait for a decision:

```java
ChatResponse reply = chatClient.prompt()
    .user("I have the money now. Please collect it today.")
    .call()
    .chatResponse();

List<String> awaiting = ToolCallDecisions.awaitingDecision(reply);   // empty when the loop did not pause
```

Read the reply with `chatResponse()`. The text of a paused reply is often empty, so `content()` gives no sign that the loop paused.

Your application shows the calls to a person and collects one decision for each call of the reply:

```java
String key = awaiting.get(0);   // the reply has one call here

ToolCallDecisions decisions = ToolCallDecisions.of(ToolCallDecision.allow(key));
// or: ToolCallDecision.deny(key, "The approver declined the collection.")

// The conversation the model answered, which your application keeps, and the tools
Prompt prompt = new Prompt(conversation, ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(mortgages))
    .build());

// toolCallingManager is the auto-configured ToolCallingManager bean
ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, reply, decisions);

String answer = chatClient.prompt()
    .messages(result.conversationHistory())
    .call()
    .content();
```

An allowed call runs, and a denied call does not.

The important property is that **the loop keeps nothing while it waits**. The pause is an ordinary response, and the resumption is an ordinary request. The prompt and the paused reply hold everything that is needed to continue.

The whole turn, from the user message to the answer:

<img style="display: block; margin: 1px auto; padding: 7px;" src="/assets/blog/tzolov/20261126/tool-call-confirmation-sequence.svg" width="800" alt="One turn that pauses on a tool call: the model asks for the tool, the loop pauses and no tool runs, the paused reply goes back to the application, a person allows or denies each call, the application runs the calls with executeToolCalls and sends the results as its next request, and the model answers"/>

## Who keeps the pause?

That property moves the question to your application: where do the prompt and the paused reply live while the person decides?

In one process the answer is a variable. In production it has to be a store, and the request that carries the decision has to find the pause there, on whatever instance it lands.

Spring AI 2.1 already has such a store. The [Session API](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/index.html) keeps a conversation as an append-only log of events in a database, and session memory runs inside the tool loop, so the log holds every round of a turn, including the reply that paused. What is missing is a record that says: this session is waiting for a person, and this is the question.

## Park and resume

[Spring AI Session Extensions](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/) adds that record. It changes nothing in Spring AI: it builds on the Session API, whose [extension points](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/extending.html#session-extending-event-types) let a library record event types of its own in the same log. It gives each session a **turn status**: whether a turn runs, and why the last one ended. A turn that waits for a person is **parked**, with its question in the log.

**Two halves, two projects.** Everything up to here is Spring AI 2.1: tool call confirmation and the Session API are part of the core project, with its releases and support. Session Extensions is a Spring AI Community project: it is developed outside the core project and released on its own schedule. [0.11.0](https://github.com/spring-ai-community/spring-ai-session-extensions/releases/tag/v0.11.0) is its first release, so its API can still change. [Support and Security](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/community/index.html#community-support) describes what that means.

Add the turn advisor next to the JDBC session starter of Spring AI:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>spring-ai-session-turn-advisor</artifactId>
    <version>0.11.0</version>
</dependency>
```

The session starter needs a datasource. The demo uses a file-based H2 database and sets `spring.ai.session.repository.jdbc.initialize-schema=always`, so that the repository creates its tables.

`TurnAdvisors` builds the advisor chain. It takes the place of `SessionAdvisors.builder(...)`: it contains the Spring AI session advisors and puts its own around them.

```java
ChatClient agent = chatClientBuilder
    .defaultTools(accounts, mortgages)                         // the bank's services
    .defaultAdvisors(TurnAdvisors.builder(sessionService)      // session memory + park and resume
        .toolCallingManager(toolCallingManager)                // the auto-configured bean, as the tool loop uses
        .build())
    .build();
```

The call that pauses looks as before. The difference is in the log: the turn is now parked.

```java
ChatResponse response = agent.prompt()
    .user("I have the money now. Please collect it today.")
    .advisors(SessionAdvisors.session(sessionId))
    .call()
    .chatResponse();

ToolCallDecisions.awaitingDecision(response);   // not empty: the turn is parked
```

Later, another process reads the question from the log. All it knows is the session id:

```java
TurnService turns = new TurnService(sessionService);

if (turns.status(sessionId).isParked()) {

    ToolConfirmationQuestion question = ToolConfirmationQuestion.from(turns.pendingQuestion(sessionId));

    // show call.name() and call.arguments() to the approver; 'approved' is what the approver chose
    List<ToolCallDecision> decisions = question.toolCalls().stream()
        .map(call -> !call.awaitingDecision() || approved
                ? ToolCallDecision.allow(call.key())
                : ToolCallDecision.deny(call.key(), "The approver declined the collection."))
        .toList();

    String answer = agent.prompt()
        .advisors(TurnStatusAdvisor.decisions(sessionId, new ToolCallDecisions(decisions)))
        .call()
        .content();
}
```

The resuming call carries the decisions and no user message. The advisor runs the allowed calls, stores their results right after the paused reply, and the model finishes the turn it started in the other process. There is no `executeToolCalls` in your code and no prompt to rebuild: the advisor makes that call, and the prompt comes from the log.

The following diagram shows the two processes and what each of them reads from and writes to the session log:

<img style="display: block; margin: 1px auto; padding: 7px;" src="/assets/blog/tzolov/20261126/park-resume-session-log.svg" width="800" alt="Park and resume: process A writes the user message, the tool call, the question and the parked status to the session log and exits. Later, process B reads the question from the log, the approver allows the call, the tool runs once, and the model finishes the turn"/>

The messages are stored by Spring AI session memory. The turn events are what Session Extensions adds. They never reach a prompt, and a compaction never covers them.

## The demo: run it twice

The [demo](https://github.com/tzolov/voxxeddays2026-demo/tree/main/25-bank-agent-park-resume) is a command line application with a file-based database. You run it twice. It has parts this post does not cover, such as the advisor that masks the IBAN in the first message.

**Run 1** sends two customer messages. The second one makes the model ask for the marked tool, the turn parks, and the process exits:

```
USER:
 - TEXT: My mortgage payment from [IBAN] did not go out this month, what happened?

ASSISTANT:
 - TOOL-CALL: mortgagePaymentStatus ({"month":"2026-11"})

USER:
 - TOOL-RESPONSE: mortgagePaymentStatus: "2026-11-01: CHF 1450.00, FAILED (Direct debit rejected: balance was
   312.40 on the due date)\n2026-11-28: CHF 1450.00, RETRY_PLANNED (Automatic retry of the November payment)"

ASSISTANT:
 - TEXT: Anna, your November mortgage payment of CHF 1450.00 due 2026-11-01 failed because the direct debit
   was rejected ...

USER:
 - TEXT: I have the money now. Please collect it today.

ASSISTANT:
 - TOOL-CALL: retryMortgagePaymentNow ({"month":"2026-11"})

The turn in the session log:
  TURN.STATUS    RUNNING
  MESSAGE        USER I have the money now. Please collect it today.
  MESSAGE        ASSISTANT calls retryMortgagePaymentNow {"month":"2026-11"}
  TURN.QUESTION  toolConfirmation
  TURN.STATUS    IDLE / REQUIRES_ACTION   <- parked

The pause is in the session log, not in this process. Run the demo again to decide.
```

There is no tool response for `retryMortgagePaymentNow`. Nothing ran. The last block is the turn as the demo reads it back from the database: it ends on the question and the parked status.

**Run 2** is a new JVM. It finds the parked turn, prints the account balance and the pending call with its arguments, and asks:

```
The account balance is CHF 2180.55. The parked turn waits on:
  retryMortgagePaymentNow {"month":"2026-11"}   <- needs a decision

Approve? [y/N, or a reason to decline]: y

USER:
 - TOOL-RESPONSE: retryMortgagePaymentNow: "Collected CHF 1450.00 for 2026-11 on 2026-11-19. The new account
   balance is CHF 730.55."

ASSISTANT:
 - TEXT: Anna, we collected CHF 1450.00 today (2026-11-19) for your November 2026 mortgage; your new account
   balance is CHF 730.55 ...
```

The balance was untouched while the turn was parked, and the tool ran once, in the second process. The date is 2026-11-19 because the demo pins its date, so that "this month" stays November 2026 whenever you run it.

## When the answer is no, or never comes

**The approver declines.** The tool does not run. Its result is the approver's message, and the model tells the customer.

**The customer writes something new instead.** New text always moves a parked session on. The turn advisor closes the question first: it stores a denial for each open tool call, so the log says that the calls were denied and the conversation stays valid for the model provider.

**Nobody answers.** The session stays parked. A parked turn has no timeout, so closing an old question is your application's job: resume it with a denial.

<img style="display: block; margin: 1px auto; padding: 7px;" src="/assets/blog/tzolov/20261126/turn-status-states.svg" width="800" alt="The states of a turn: a call moves a session from idle to running, a tool call that needs confirmation parks it, and a parked turn is resumed when the approver allows the call, denies it, or the customer writes something new"/>

## What stays your job

The framework runs the tool calls of the paused reply as they were stored. Some things it leaves to you, and the [security section](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html#security) of the reference documentation lists them:

- **Take the paused reply from storage the end user cannot change, never from a client request.** A client that can edit the reply can run any tool with any arguments. Reading the question from the session log, as above, follows this rule.
- **Check who approves.** Whether this person may approve this call is a decision of your application.
- **Make the resumption safe to repeat.** With `executeToolCalls`, running the same decisions twice runs the tools twice. The turn advisor records the answer before the tools run, so an allowed call runs at most once, and a second call with the same decisions is refused.
- **Treat a deny message as model input.** The model reads whatever the approver typed.

## What it does not do yet

Two limits of Session Extensions 0.11.0 are worth knowing:

- **There is no lease.** A turn whose process died stays running until someone calls `interrupt`.
- **Decisions name tool calls by key, not the question they answer.** Some models send tool calls without ids. With those, an old decision can be taken for the answer to a newer question of the same turn.

## Conclusion

- **Mark the tool.** `requiresConfirmation = true`, a property and policy beans decide which calls wait for a person.
- **A pause is data.** The loop keeps nothing while it waits, so the pause can outlive the process.
- **Keep it in the session log.** With the turn status of Session Extensions, any instance can find the question and resume the turn.

The pause in this post serves one agent built with `ChatClient`. Flows across several agents that wait for a person are part of what Spring AI Agent is planned to cover; see [What's next](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now#whats-next) in the GA announcement.

## Resources

- [Tool Call Confirmation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html) in the Spring AI reference documentation
- [Session API](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/index.html) in the Spring AI reference documentation
- Spring AI Session Extensions: [Turn Status](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/turn/turn-status/), [Turns in the ChatClient](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/turn/chat-client/) and the [0.11.0 release](https://github.com/spring-ai-community/spring-ai-session-extensions/releases/tag/v0.11.0)
- [The demo](https://github.com/tzolov/voxxeddays2026-demo/tree/main/25-bank-agent-park-resume)
- [Spring AI 2.1.0 GA and 2.0.3 GA Available Now](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)
- [Tool Calling in Spring AI 2.0: A Composable, Agentic Architecture](https://spring.io/blog/2026/06/15/spring-ai-composable-tool-calling)

---

Originally published on [Spring.io](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume) on November 24, 2026.
