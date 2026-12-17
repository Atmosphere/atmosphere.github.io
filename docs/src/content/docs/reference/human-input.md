---
title: "Human Input (HumanDesk)"
description: "Ask a person a typed question from a @Prompt body or through the ask_human tool, answer it from atmosphere.js or the Console, and park a durable run while the question waits"
---

# Human Input — `HumanDesk`, `ask_human` and parked runs

A tool approval (`@RequiresApproval`, see [AI / LLM](/docs/reference/ai/#approval-gates))
asks a yes/no question about a tool call the model already chose. Human input
asks a person an open question and hands the answer back **typed**: a
`@Prompt` body asks through `HumanDesk`, or the model asks through the
built-in `ask_human` tool. In a [durable run](/docs/reference/durable-runs/), a question that outlives its turn
**parks** the run: no thread waits, and the answer (or the deadline) wakes it.

Everything on this page ships in `atmosphere-ai` (package
`org.atmosphere.ai.human`). The full rules — every bound, ending and race — are
in the [`atmosphere-ai` README](https://github.com/Atmosphere/atmosphere/blob/main/modules/ai/README.md#typed-human-input-humandesk),
section *Typed human input*.

## Asking from a `@Prompt` body

A `@Prompt` method on `@AiEndpoint`, `@Agent` or `@Coordinator` can take a
`HumanDesk`. On `@AiEndpoint` the method takes `(String, StreamingSession)`,
then optionally an `AtmosphereResource` and a `HumanDesk`, in either order:

```java
record Refund(int amount, String reason) { }

@Prompt
public void onPrompt(String message, StreamingSession session, HumanDesk desk) {
    var answer = desk.ask(HumanQuestion.of("refund", "How much should we refund?", Refund.class)
            .timeout(Duration.ofMinutes(10))
            .context(Map.of("order", "A-1042"))
            .reviewers("support-lead"));
    switch (answer) {
        case HumanAnswer.Given<Refund>(var refund, var by) -> session.send("Refunding " + refund.amount());
        case HumanAnswer.Declined<Refund>(var by, var reason) -> session.send("No refund: " + reason);
        case HumanAnswer.Expired<Refund> expired -> session.send("Nobody answered in time");
        case HumanAnswer.Withdrawn<Refund> withdrawn -> { } // the turn ended; nothing to say
    }
    session.complete();
}
```

**The question** — `HumanQuestion(key, prompt, answerType, timeout, context, reviewerRoles)`:

| Field | Rule |
|-------|------|
| `key` | 1 to 64 characters of `[A-Za-z0-9_.-]` |
| `prompt` | at most 4 KiB |
| `answerType` | any type but `Void`; the answer is JSON read into it |
| `timeout` | positive; 5 minutes by default; anything over 30 days is taken as 30 days |
| `context` | JSON-serializable, at most 16 KiB |
| `reviewerRoles` | at most 32 roles (`ai.userRoles`) that may answer besides the run's principal |

**The answer** is a sealed `HumanAnswer<T>`:

| Ending | When |
|--------|------|
| `Given(answer, answeredBy)` | Someone allowed to answer did |
| `Declined(answeredBy, reason)` | Someone allowed to answer declined |
| `Expired(deadline)` | At the timeout, or two seconds before the turn's own deadline, whichever comes first |
| `Withdrawn(reason)` | The turn was cancelled (disconnect, operator, sweep, timeout), the endpoint was destroyed, the application stopped, or the asking thread was interrupted |

The first accepted answer wins. Each application holds at most 10,000 waiting
questions (`HumanInputs.of(config)`); one more throws
`RejectedExecutionException`.

## Letting the model ask: `ask_human`

`humanInput = true` on `@AiEndpoint`, `@Agent` or `@Coordinator` offers the
model the built-in `ask_human` tool (`org.atmosphere.ai.human.AskHumanTool`):

```java
@AiEndpoint(path = "/ai/publisher", humanInput = true)
public class Publisher { ... }
```

- **Arguments:** `question` (required) and `key` (a short label, optional). The
  answer type is `String`.
- **What the model receives:** the answer as written; a decline reads
  `The person declined: <reason>`; silence reads `No answer before <deadline>`.
- **Same wire, same people:** it is a `HumanDesk` question of the turn that
  called the tool, answered by the same people under the same bounds.
- **It waits live** — bounded by its 5-minute timeout and the turn's deadline —
  and **never parks** the run. The generic tool execution timeout does not apply
  to it.
- **Any runtime that calls tools:** it is an ordinary `ToolDefinition` run by
  `ToolExecutionHelper`, so it goes wherever the endpoint's other tools go —
  every runtime that declares `TOOL_CALLING`.
- **Where nobody can answer:** the OpenAI-compatible, batch and channel surfaces
  answer the tool at once that nobody can be asked; an agent's or coordinator's
  MCP surface leaves it out, and a headless agent does not register it. A tool
  the application already registered as `ask_human` is kept (with a warning).

## The wire

The client receives an `AiEvent.HumanInputRequired` frame,
`human-input-required`, carrying `requestId`, `questionKey`, `prompt`,
`jsonSchema` (the answer type's schema), `context` and `expiresIn` (seconds).
It answers on the approval channel:

```
/__approval/hin_<24 hex>/respond <answer>
/__approval/hin_<24 hex>/deny [reason]
```

The answer is JSON read strictly into the answer type (unknown properties and
trailing tokens are refused); a `String` question also takes the text as it
is. An answer is at most 64 KiB, a reason is cut at 1,024 characters. An answer
to a `hin_` id is resolved on the node whose turn asked — never run as a
prompt, never relayed across the cluster.

**Who may answer:** the run's principal, or a holder of one of the question's
reviewer roles. An anonymous run is answered only from a connection its turn is
registered on. A refused answer is logged at WARN, the question keeps waiting,
and on `@AiEndpoint` the answerer gets an `error` frame with `code`
`REFUSED`, `MALFORMED` or `TOO_LARGE` and `recoverable: true`.

A page that reloads and reattaches to the run gets the card of a question that
is still waiting back.

## Answering from atmosphere.js

`subscribeStreaming` reports the question through `onHumanInput` (`onAiEvent`
still fires) and the handle answers it:

```typescript
const handle = await subscribeStreaming(atmosphere, { url: '/ai/publisher', transport: 'websocket' }, {
  onStreamingText: (text) => process.stdout.write(text),
  onHumanInput: ({ requestId, prompt, jsonSchema, context, expiresIn }) => {
    showCard(prompt, jsonSchema, context, expiresIn, {
      onAnswer: (value) => handle.answer(requestId, value),   // sent as JSON
      onDecline: (why) => handle.decline(requestId, why),
    });
  },
  onHumanInputError: ({ requestId, code, message, retry, ended }) => {
    // BUSY (retry): send the same answer again. ALREADY_ANSWERED (ended): drop the card.
    // REFUSED | MALFORMED | TOO_LARGE: the question still waits for another answer.
  },
  onRunParked: ({ requestId, expiresAt }) => {
    // The run parked on the question: stop the "generating" state, keep the card.
  },
});
```

`answer` and `decline` send the control frames above; they do not start a new
turn. Both throw, and send nothing, for a request id that is not `hin_`
followed by letters or digits. The React, Vue, Svelte and React Native
streaming hooks do not expose these handlers: use `subscribeStreaming` for a
surface that answers questions. atmosphere.js 5.0.54 and earlier do not have
these handlers.

**The Atmosphere Console** shows a card per waiting question — its prompt,
context, time left and a text box with answer and decline — and, while a run is
parked, a *Waiting for your answer* status. A non-`string` answer is parsed as
JSON before it is sent; a parse error or the server's refusal shows on the card,
which keeps waiting. Over gRPC, A2A and AG-UI, which carry no control frame, the
card is read-only.

## Durable runs

With durable runs on, each ending but `Withdrawn` is recorded as a
`HUMAN_INPUT` step of the run's effect journal. A resumed body receives the
recorded ending with nothing shown and nothing waiting; another principal's
drive is asked again. A withdrawn question is asked again on the resume under
the same request id, so a reattached client's card still answers it. An
`ask_human` call is recorded as the run's `TOOL_CALL`, with the answer as a
`HUMAN_INPUT` step inside it.

## Parked runs

A question that outlives its turn can **park** its durable run instead of
holding a thread: the run's state stays in the journal, the turn's thread and
the run's lease are given back, and the question stays answerable.

### Turning it on

The Spring Boot 3 and 4 starters and the Quarkus 3 and 4 extensions park by
default wherever parking can run: durable runs on, over the bundled SQLite
journal (the default `journal=sqlite`, with `atmosphere-checkpoint` on the
classpath). They start durable timers beside the journal (`<path>.timers`) and
install the application's park timers over them.

```properties
# Spring Boot
atmosphere.durable-runs.enabled=true
# 256 when unset; 0 turns parking off for new questions
atmosphere.ai.human.max-parked-runs=256

# Quarkus (max-parked-runs is read at run time)
quarkus.atmosphere.durable-runs.enabled=true
quarkus.atmosphere.ai.human.max-parked-runs=256
```

Both keys set the init parameter `org.atmosphere.ai.human.maxParkedRuns`.
When the bound is reached, a new question waits live (with a WARN at most once
a minute); a run that already parked parks again on its question whatever the
bound. An `EffectJournal` bean of your own, the in-memory journal, a SQLite
journal that failed to open or durable timers that failed to start park
nothing: the question waits live.

A plain or embedded host installs the park timers itself:

```java
var store = new SqliteDurableTimerStore(path);
var timers = new DurableTimerService(store);
var parkTimers = new DurableParkTimers(timers);   // before timers.start()
DurableRuns.of(config).installParkTimers(parkTimers);
timers.start();
// on shutdown
DurableRuns.of(config).uninstallParkTimers(parkTimers);
timers.close();
store.close();
```

Each application needs a `DurableTimerService` of its own.

### When a run parks

A `HumanDesk.ask` from a `@Prompt` body on `@AiEndpoint` parks at once when
its timeout reaches past the turn's deadline less two seconds **and** all of
these hold — otherwise the question waits live:

- park timers are installed and running, with room for one more parked run;
- durable runs are on over a journal that survives a restart and commits
  atomically (the bundled SQLite journal does; the in-memory one does not);
- the run's principal is resolved and not anonymous;
- the run's prompt is recorded, so a later drive can run the body again;
- the desk is the `@Prompt` parameter, used on that body's own thread
  (`ask_human`, another thread and pipeline turns — A2A, AG-UI, in-process —
  never park);
- the turn is a durable drive of its own: not a crash resume, not a handed-off
  run, not a `broadcastReply` room's run.

When it parks, the client receives the `human-input-required` card and an
`ai.run.parked` metadata frame (`{"requestId":...,"expiresAt":"<ISO-8601>"}`);
the turn's stream stops with no terminal frame. A client leaving withdraws
nothing.

### Waking

Once the question ends — answered, declined, or expired by its timer — the run
wakes on the node that holds it: the endpoint drives the `@Prompt` body **again
from its top**, with no client connected, into the run its first drive
registered. Completed model turns, tool calls and the answer are read back from
the journal instead of being made again; what the body sends before it reaches
the answered question again is dropped (its client already has it). Every client
following the run — including one that reattaches with the run id — receives
the rest, ending with the terminal frame.

:::caution
Before turning durable runs on with a question that can outlive its turn, make
sure the `@Prompt` body is safe to run again: what it does outside the journal
(a write of its own, a call that is neither a model turn nor a tool call) runs
again on the wake. A woken drive never sees the caller's roles
(`ai.userRoles`), so a role check there fails closed.
:::

An answer to a parked question is committed on the answering thread before it
is acknowledged. A sender gets `BUSY` (`recoverable: true`) when the run's
journal or lease could not be had right now — nothing was recorded, the same
answer can be sent again — and `ALREADY_ANSWERED` when the journal recorded
another ending first.

### Restart, expiry and giving up

After a restart (and every 5 minutes), the application pages the journal's
pending human-input steps and restores the parked runs an endpoint here can
drive, re-arming each question's timer; a question whose deadline passed is
expired. A run whose wake cannot start (another owner holds its lease, its
endpoint is not deployed here) waits on its timer. A run is given up —
recorded failed, with an `error` frame, logged at ERROR — when its wake failed
to start 3 times, or when its timer kept firing for 24 hours with nothing here
to wake it, once 24 hours past its question's deadline. An outage alone gives
nothing up: on the first fire after it, an answered run is driven on and an
overdue question is expired at its deadline.

A woken run is driven only on the node that holds it; an answer sent to
another node is not delivered there.

## Operating parked runs (admin)

`atmosphere-admin` registers three MCP tools over the parked runs of the
application it serves. They are registered with the admin's MCP write tools
(`atmosphere.admin-mcp-write-tools=true` on the Spring Boot starters; the Quarkus admin extension does not register the admin MCP tools), each
gated by the `ControlAuthorizer` and audit-logged:

| Tool | Authorizer action | What it does |
|------|-------------------|--------------|
| `atmosphere_list_parked_runs` | `list_parked_runs` | Runs this node holds parked: state, endpoint, question request id and deadline, and whether parking is on |
| `atmosphere_run_output` | `run_output` | A run's frames from its replay buffer, up to 64 KiB, and the question it is parked on |
| `atmosphere_cancel_parked_run` | `cancel_parked_run` | Ends a parked run as cancelled (`CANCELLED`, `NOT_PARKED` or `BUSY`); its client receives a `cancelled` frame |

From code, `DurableRuns.of(config).parkWakes().cancel(runId)` does the same as
the cancel tool. See [Admin Control Plane](/docs/reference/admin/#mcp-tools--ai-manages-ai).

## Not covered

- A question that does not park is live: it holds its turn's thread and the
  run's lease, and cannot outlive the turn's deadline.
- Questions on A2A, AG-UI and in-process pipeline turns are not recorded for
  durable runs; A2A and AG-UI answers carry no principal, so they answer
  anonymous pipeline questions only.
- An answer sent on a channel (Slack, Telegram, ...) is dropped.
- An answer that reaches another node than the one whose turn asked is not
  delivered.

## See also

- [AI / LLM reference](/docs/reference/ai/) — approval gates and the streaming wire protocol
- [@AiTool & Human-in-the-Loop](/docs/tutorial/10-ai-tools/) — `@RequiresApproval` tool approvals
- [@Coordinator](/docs/agents/coordinator/) — human gates in verified plans
- [Durable Agent Runs](/docs/reference/durable-runs/) — the effect journal parked runs live in
- [atmosphere.js](/docs/clients/javascript/) — the streaming client
- [`atmosphere-ai` README — Typed human input](https://github.com/Atmosphere/atmosphere/blob/main/modules/ai/README.md#typed-human-input-humandesk)
