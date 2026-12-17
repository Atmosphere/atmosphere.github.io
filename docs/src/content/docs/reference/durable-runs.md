---
title: "Durable Agent Runs"
description: "Record what an agent run did in an effect journal and resume it after a crash or a reconnect: @Prompt input, model turns, tool calls, agent calls and human answers replay; only the rest runs live"
---

# Durable Agent Runs

A durable run records what an agent run *did* in an effect journal, so the run
can be driven again after a crash, a takeover or a client reconnect. What the
run committed — its model turns, LLM rounds, tool calls, a coordinator's agent
calls, the answers a person gave — is read back from the journal instead of
being made again; only the part that never committed runs live.

Durable runs are **off by default**. They ship in `atmosphere-ai` (package
`org.atmosphere.ai.resume`); the crash-durable journal is the SQLite store in
`atmosphere-checkpoint`. The full contract — every bound, race and log line —
is in the [`atmosphere-ai` README](https://github.com/Atmosphere/atmosphere/blob/main/modules/ai/README.md#durable-agent-runs-deterministic-replay),
section *Durable Agent Runs*.

:::note[Not in a release yet]
Recording the `@Prompt` input, model turns, memory writes and a coordinator's
agent calls, re-invoking the `@Prompt` body on resume, journal encryption and
the startup log of recordable steps are on `main` (4.0.81-SNAPSHOT), not in
4.0.80. A node on 4.0.80 or earlier sharing a journal with a newer one: see
[Nodes on different versions](#nodes-on-different-versions).
:::

## Turning it on

Spring Boot (both starters):

```properties
# Defaults shown; enabled=false unless you set it
atmosphere.durable-runs.enabled=true
atmosphere.durable-runs.journal=sqlite          # sqlite (crash-durable) | memory
atmosphere.durable-runs.path=${java.io.tmpdir}/atmosphere-runs.db
atmosphere.durable-runs.lease-ttl=5m
atmosphere.durable-runs.retain-on-success=false # keep the history of runs that succeed
atmosphere.durable-runs.max-runs=10000
atmosphere.durable-runs.max-effects-per-run=2000
# Unset by default: payloads stored in clear, with a startup WARN
#atmosphere.durable-runs.encryption-key=${RUNS_JOURNAL_KEY}
```

Quarkus (both lines) takes the same keys under `quarkus.atmosphere.durable-runs.*`.
They are fixed at build time, except `quarkus.atmosphere.durable-runs.encryption-key`,
a run-time key: supply it at launch (an environment variable or a secret source),
not in `application.properties`.

`journal=sqlite` needs `atmosphere-checkpoint` and the `org.xerial:sqlite-jdbc`
driver on the classpath. With either missing the host falls back to the
in-memory journal and logs that the deployment is **not** crash-durable. An
`EffectJournal` bean of your own (Spring bean or CDI bean) replaces the bundled
one. An explicitly enabled [harness](/docs/agents/harness/) also turns durable
runs on unless `atmosphere.durable-runs.enabled=false` is set.

Once the application has started with durable runs on, it logs at INFO the
journal, whether it is crash-durable, and the steps each deployed endpoint
*can* record, for example:

```
Durable runs on (journal sqlite, crash-durable): steps each endpoint can record {/chat=[RUN_INPUT, PROMPT_INPUT, LLM_ROUND, TOOL_CALL, APPROVAL, MODEL_TURN], /fleet=[PROMPT_INPUT, TOOL_CALL, APPROVAL, AGENT_CALL, MODEL_TURN, PLAN_STEP]}
```

A listed step is one the endpoint's runs can record, not one they did. Nothing
is logged while durable runs are off.

## What a run records

Each application has one durable-run spine (`DurableRuns.of(config)`), which
puts a per-run scope — a single-writer lease and the journal — on the live
endpoint path before the `@Prompt` body runs. From there the run records:

| Step | What it is | Recorded on |
|------|------------|-------------|
| `PROMPT_INPUT` | The run's `@Prompt` input: the decoded text, the principal, the endpoint path and the conversation-memory key | Every runtime. Not recorded for a multi-modal prompt or one over 1 MiB of UTF-8 |
| `MODEL_TURN` | One `session.stream(...)` of the `@Prompt` body: every frame the runtime streamed, in order | Every runtime, on the `@AiEndpoint` / `@Agent` / `@Coordinator` WebSocket path |
| `MEMORY_WRITE` | A model turn's user message or answer written to the conversation memory | Endpoints with a conversation memory |
| `TOOL_CALL`, `APPROVAL` | Each tool call (through the cross-runtime tool path) and its approval | Every runtime |
| `RUN_INPUT`, `LLM_ROUND` | The request seed and each LLM round of a turn | The Built-in runtime, when its calls go through the OpenAI-compatible client |
| `AGENT_CALL` | Each call a `@Coordinator`'s fleet delegates to an agent | `@Prompt` methods that receive an `AgentFleet` |
| `PLAN_STEP` | The marker of a step of a [verified plan](/docs/agents/coordinator/#verified-plans-orchestration) run with `AgentFleet.execute` | Coordinators |
| `HUMAN_INPUT` | The answer, decline or expiry of a [`HumanDesk` question](/docs/reference/human-input/) | `@Prompt` methods that receive a `HumanDesk` |

The run's principal is part of each tool step's digest, so a re-drive under
another principal runs the tool live instead of inheriting another principal's
recorded — possibly approved — result.

### Model turns

A model turn is committed only when the runtime returned, the session did not
error and the turn was not cancelled; any other end marks it failed, so a
resume never replays a partial turn. When a resumed `@Prompt` body streams a
turn its run committed — same model, same message (as admission left it, before
retrieved context is added) and same principal — the recorded frames are
written on the turn's session and **the runtime is not called**. The
guardrails, output decorators, memory, metrics and lineage of the turn see the
replayed frames as they saw the live ones.

- **Ordinals.** Each turn that reaches the runtime dispatch takes the next
  ordinal of its run, so the same turns line up on a first drive and on a
  resume. A turn the run recorded for another model, message or principal (a
  body whose turns changed between drives) is not replayed: it runs live,
  unrecorded, logged at WARN.
- **No usage.** Token usage is not recorded, so a replayed turn reports and
  charges none.
- **Tool and agent calls.** A replayed turn runs none of its tool calls,
  approvals or agent calls; the record keeps how far the turn moved the run's
  step cursors, so a later live call of the same tool with the same arguments
  is its next occurrence and runs.
- **Not recorded** (so it runs live again on resume): a turn over 1 MiB encoded
  (`ModelTurnMemo.MAX_TURN_BYTES`), a turn past the run's 16 MiB of model-turn
  records (`MAX_RUN_BYTES`), a turn with binary content, an approval request, a
  handoff or an error event, a frame that does not decode back to the same
  value, a turn the journal rejects at its per-run cap, and a turn whose drive
  no longer holds the run's lease.
- **Which paths.** Model turns are recorded on the `AiStreamingSession` path
  only. The A2A, AG-UI, channel, batch, OpenAI-compatible and
  [in-process](/docs/reference/ai/#in-process-calls-agentdirectory) surfaces
  hand the pipeline no durable session, so their turns are not recorded.
- **Memory writes.** The memory layer writes a turn's user message and answer
  to the conversation memory once per run (`MEMORY_WRITE`): a write the run
  committed already is not written again, whether the turn is replayed or runs
  live again.

:::caution[The raw model output is stored at rest]
A model turn is recorded **before** the guardrails and output filters see it,
so a turn a filter redacted on the wire is in the journal unredacted. The replay
goes back through the guardrails and decorators, so a client never receives
through it what they would have kept from it. Set
`durable-runs.encryption-key` (below), or protect the journal file as you
protect the conversation memory.
:::

### A coordinator's agent calls

The `AgentFleet` a `@Prompt` turn of a durable run receives is wrapped
outermost by a durable layer. Each delegated call is a step keyed by agent,
skill, canonical arguments and its occurrence in the run — two identical calls
are steps 0 and 1. `AgentProxy.call`, `callAsync` and `callWithHandle`, every
branch of `parallel`, `parallelCancellable` and `parallel(Gather, …)`, and the
calls `pipeline`, `route`, `vote` and `refineUntil` make are memoized. When a
resumed body makes a call whose step is committed, the recorded result (text,
metadata, duration) is returned without calling the agent, and an `agent-step`
event named `replayed` is emitted.

- Only a successful result is committed. A failed call, and a branch cancelled
  or superseded before it ended (a gather's loser), run again on resume.
- A replayed step does not pass through the fleet's interceptors again: a
  policy added after the crash applies to the calls that run, not to a step
  already committed. It leaves no `AgentDispatched` / `AgentCompleted` entry in
  the coordination journal.
- Live on every drive: `AgentProxy.stream`, the evaluators, the `FirstWhere`
  condition and the winner of a gather. A `Gather.first()` replayed after a
  crash takes its first committed branch, which may not be the branch that won
  the first drive.
- A call in flight when its drive loses the lease records nothing: the node
  that took the run over makes the call again. The agent is then called twice;
  only the record is single-writer.

A live drive renews its lease every third of `lease-ttl` while it runs, so a
drive blocked in a long tool call, agent call or approval wait is not taken
over by a resume.

## Resume

A run is resumed two ways:

- **Reconnect.** atmosphere.js captures the run id the server sends at run
  start (an `X-Atmosphere-Run-Id` metadata frame) and sends it back on every
  reconnect. A client that reconnects to a run no longer live re-drives it, and
  the re-driven reply goes to that client only.
- **Admin.** The `atmosphere_resume_run` [admin tool](/docs/reference/admin/)
  (authorizer-gated, default deny) re-drives a named run.

What a resume runs:

| Case | What runs |
|------|-----------|
| Reconnect, the run recorded its `@Prompt` input (any runtime) | The `@Prompt` body is invoked again under the run's id, through the same sessions, interceptors, guardrails and decorators as a first drive, in the first drive's conversation. Committed model turns replay; an uncommitted one runs again — on the Built-in runtime its committed LLM rounds replay, on the other runtimes the model is called again live |
| Reconnect or admin, Built-in `RUN_INPUT` seed only | The runtime is re-driven from the recorded request |
| A run by that id is already registered on this node | Nothing runs a second time: a reconnecting client is reattached to that run |
| Admin, run with only a `@Prompt` input | Answers `NOT_FOUND` and leaves the run resumable by its owner's reconnect: an admin re-drive has no connection to run the body for |

:::caution[The body runs again]
A resume runs the `@Prompt` body from its top. What it does outside model
turns, tool calls and fleet calls — a write of its own, a call to another
service — runs again. The journal does not tell a run that crashed from one
that ended and kept its history (a failed run, or any run with
`retain-on-success=true`): once the run registry has forgotten such a run
(after its TTL, or a restart), a reconnect carrying its id resumes it.
:::

A client that mints the run id itself (atmosphere.js with
`clientRunId: true` on the request; the Atmosphere Console always does) can
reattach even when the page reloaded before the server's run-id frame reached
it: the prompt and its resend run once.

A question a `@Prompt` body asks through `HumanDesk` can also **park** a durable
run until it is answered: see [Parked runs](/docs/reference/human-input/#parked-runs).

## Encryption at rest

With `encryption-key` set to the base64 of a 32-byte key, the bundled SQLite
journal encrypts its `result_payload` column with AES-256-GCM
(`AesGcmCheckpointCipher` from `atmosphere-checkpoint`). That column holds
every committed payload: prompt and run seeds, LLM rounds, tool results, raw
model turns, memory-write markers, agent-call results and human answers.

- **Not encrypted:** run ids, sequence numbers, effect kinds, statuses,
  timestamps, idempotency keys and request digests (SHA-256 hashes), the lease
  and run-status tables, and the approval-expiry timer file beside the journal
  (`<path>.timers`). The key does not apply to the resume run journal
  (`atmosphere.ai.resume.durable.*`), the session tape or a checkpoint store.
- **Spring Boot:** a `CheckpointCipher` bean takes precedence over the key.
  The Quarkus extensions configure the cipher from the key only. A malformed
  key fails startup.
- **Wrong or missing key:** a payload that does not decrypt fails the read
  instead of being replayed. A journal file opened once with a key records
  that; opening it again with no key fails startup rather than replay
  ciphertext. Rows written in clear before the key was set still read, and are
  not re-encrypted.
- **Keep the key** durable across restarts: a lost key makes the recorded
  history unreadable. The journal's `encryptsAtRest()` reports the posture.

The cipher itself is described in
[Durable Checkpoints](/docs/reference/checkpoint/#encryption-at-rest-checkpointcipher).

## Nodes on different versions

Atmosphere 4.0.80 and earlier record and read only the `RUN_INPUT`,
`LLM_ROUND`, `TOOL_CALL` and `APPROVAL` steps (the `EffectKind` of the
`atmosphere-4.0.80` tag). Such a node sharing a journal with a newer one
ignores the newer steps (`PROMPT_INPUT`, `AGENT_CALL`, `MODEL_TURN`,
`MEMORY_WRITE`, `HUMAN_INPUT`, `PLAN_STEP`): it resumes a run from its
`RUN_INPUT` seed only (a run with only a `PROMPT_INPUT` seed is not resumable
there) and runs model turns and agent calls again live. `EffectJournal.fold`
over a whole run that holds one of them fails there (the framework itself does
not call it). A node from before the journal's encryption support reads
an encrypted payload as its `enc:v1:` string instead of failing. **Upgrade
every node that shares a journal**, and turn `encryption-key` on only once they
all support it.

## Not a capability flag

Durable execution is a framework feature gated on configuration, not a
per-runtime capability: no `AiCapability` advertises it, because the resolved
journal may be in-memory. The runtime truth is the application's spine,
`DurableRuns.of(config).spine().enabled()`, and the journal's `durable()`.

## See Also

- [Human Input (HumanDesk)](/docs/reference/human-input/) — typed questions and parked runs
- [@Coordinator](/docs/agents/coordinator/) — fleets, gathers and verified plans
- [Harness](/docs/agents/harness/) — the harness preset implies durable runs
- [Durable Checkpoints](/docs/reference/checkpoint/) — the `CheckpointStore` SPI and `CheckpointCipher`
- [Durable HITL Workflows](/docs/tutorial/24-durable-hitl/) — approval pauses persisted as checkpoints
