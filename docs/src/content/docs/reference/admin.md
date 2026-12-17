---
title: Admin Control Plane
description: Real-time dashboard, REST API, WebSocket event stream, and MCP tools for managing Atmosphere applications at runtime
---

The `atmosphere-admin` module adds a management and control plane to any Atmosphere application. Drop it on the classpath and you get a real-time dashboard, 54 REST endpoints (under `/api/admin/*` via `AtmosphereAdminEndpoint`'s `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` declarations), a WebSocket event stream, and MCP tools — all auto-configured.

## Quick Start

**Spring Boot** — add alongside your starter:

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-admin</artifactId>
</dependency>
```

Dashboard at `http://localhost:8080/atmosphere/admin/`.

**Quarkus** — use the dedicated extension:

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-quarkus-admin-extension</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-jackson</artifactId>
</dependency>
```

Dashboard at `http://localhost:8080/admin/` (outside the Atmosphere servlet path).

## Dashboard

The admin dashboard is a self-contained UI served directly from the framework — no build step, no external dependencies. It connects to Atmosphere's own WebSocket transport for live event streaming.

### Dashboard Tab
Live counters for status, connections, broadcasters, agents, active sessions, tasks, and AI runtime. A real-time event feed shows `ResourceConnected`, `MessageBroadcast`, `AgentDispatched`, and other events as they happen. Broadcaster and connected resource tables update automatically.

### Agents Tab
Lists all registered `@Agent` and `@Coordinator` endpoints with name, version, path, headless flag, and protocol badges (a2a, mcp, agui). Shows available AI runtimes with capabilities and the MCP tool registry.

### Journal Tab
Queries the coordination journal with filters for coordination ID and agent name. Shows the execution graph of multi-agent coordinations — dispatches, completions, failures, handoffs, and evaluations.

### Control Tab
Operational actions behind the dashboard:
- **Broadcast** a message to any broadcaster
- **Disconnect** a specific client by UUID
- **Cancel** an in-flight A2A task
- All write operations appear in the **Audit Log** with timestamp, action, target, principal, and success/failure status.

### Workflow Tab — `/atmosphere/admin/workflow.html`
Visual JSON editor for `WorkflowManifest` records: list / create / edit / delete
workflows the runtime executes through `@Coordinator` + `AgentFleet`. The form
saves to `/api/admin/workflow` via `WorkflowController`, which routes through
`ControlAuthorizer` and writes an entry to the control audit log on every save
or delete. The default `InMemoryWorkflowStore` persists for the lifetime of the
JVM; production deployments supply a JDBC- or Redis-backed `WorkflowStore` bean
that the auto-config picks up automatically.

### Evals Tab — `/atmosphere/admin/evals.html`
Eval dashboard: aggregates pass-rate per `GoldenEvalBaseline` and tabulates
recent runs submitted by CI. A pipeline `POST`s an `EvalRun` JSON after each
LLM-as-judge run; the dashboard surfaces verdict, judge model, agent version,
and the raw judge response without leaving the control plane. Same
`ControlAuthorizer` + audit-log integration as the workflow surface;
`InMemoryEvalRunStore` is a bounded ring buffer (500 runs per baseline, oldest
evicted) and the SPI is `EvalRunStore`.

## REST API

All endpoints are under `/api/admin/`.

### System Overview

```bash
curl http://localhost:8080/api/admin/overview
```

Returns an aggregated snapshot:
```json
{
  "status": "UP",
  "version": "4.0.80",
  "connections": 3,
  "broadcasters": 12,
  "handlers": 12,
  "interceptors": 10,
  "agentCount": 5,
  "activeSessions": 2,
  "coordinatorCount": 1,
  "taskCount": 0,
  "aiRuntime": "spring-ai"
}
```

### Agents

```bash
# List all agents
curl http://localhost:8080/api/admin/agents

# Active sessions for an agent
curl http://localhost:8080/api/admin/agents/ceo/sessions
```

When the [harness](/docs/agents/harness/) planning / filesystem primitives are attached, the Spring Boot starter adds read-only workspace endpoints under the same `/api/admin` space — `workspace/owners`, `agents/{name}/plan`, `agents/{name}/files`, and `agents/{name}/files/content`. See [Planning & Workspace Files](/docs/agents/harness/#planning--workspace-files).

### Framework Inspection

```bash
# Broadcasters, resources, handlers, interceptors
curl http://localhost:8080/api/admin/broadcasters
curl http://localhost:8080/api/admin/resources
curl http://localhost:8080/api/admin/handlers
curl http://localhost:8080/api/admin/interceptors
```

### Coordination Journal

```bash
# Query all events
curl http://localhost:8080/api/admin/journal

# Filter by agent
curl "http://localhost:8080/api/admin/journal?agent=research&limit=50"

# Formatted log for a coordination
curl http://localhost:8080/api/admin/journal/{coordinationId}/log
```

### Write Operations

```bash
# Broadcast to a broadcaster
curl -X POST http://localhost:8080/api/admin/broadcasters/broadcast \
  -H 'Content-Type: application/json' \
  -d '{"broadcasterId":"/atmosphere/agent/ceo","message":"Hello"}'

# Disconnect a client
curl -X DELETE http://localhost:8080/api/admin/resources/{uuid}

# Cancel an A2A task
curl -X POST http://localhost:8080/api/admin/tasks/{taskId}/cancel
```

### Workflow Authoring

```bash
# List workflows
curl http://localhost:8080/api/admin/workflow

# Fetch one
curl http://localhost:8080/api/admin/workflow/{id}

# Create / update (requires atmosphere.admin.http-write-enabled=true + workflow.write grant)
curl -X POST http://localhost:8080/api/admin/workflow \
  -H 'Content-Type: application/json' \
  -d '{"id":"support","name":"Support Bot","version":1,"createdAt":"…","updatedAt":"…","nodes":[…],"edges":[…]}'

# Delete (requires workflow.delete grant)
curl -X DELETE http://localhost:8080/api/admin/workflow/{id}
```

Saves use optimistic concurrency — the caller's `version` must equal
`existing.version + 1` or the server returns `409 Conflict` with the stored
version in the response.

### Eval Dashboard

```bash
# Recent runs (most recent first)
curl http://localhost:8080/api/admin/evals/runs

# Filter to a baseline
curl 'http://localhost:8080/api/admin/evals/runs?baseline=intent-support'

# Pass-rate summary across all baselines
curl http://localhost:8080/api/admin/evals/baselines

# Record a CI run (requires evals.write grant)
curl -X POST http://localhost:8080/api/admin/evals/runs \
  -H 'Content-Type: application/json' \
  -d '{"id":"ci-2026-05-15-1734","baseline":"intent-support","timestamp":"…","agentVersion":"4.0.46","prompt":"…","judgeResponse":"…","verdict":true,"passed":true,"judgeModel":"gpt-4o-mini","scores":{"relevance":0.9}}'
```

## WebSocket Event Stream

Connect to `/atmosphere/admin/events` to receive real-time events via WebSocket. The dashboard uses this endpoint internally — it eats its own dog food.

Events are JSON objects with a `type` field:

| Event Type | Description |
|-----------|-------------|
| `ResourceConnected` | Client connected (uuid, transport, broadcaster) |
| `ResourceDisconnected` | Client disconnected (uuid, reason) |
| `BroadcasterCreated` / `Destroyed` | Broadcaster lifecycle |
| `MessageBroadcast` | Message sent to a broadcaster (id, resource count) |
| `AgentSessionStarted` / `Ended` | Agent session lifecycle (agent name, duration, message count) |
| `TaskStateChanged` | A2A task state transition (old state, new state) |
| `AgentDispatched` / `Completed` | Coordinator agent calls (coordination ID, agent, skill, duration) |
| `ControlActionExecuted` | Admin write operation (action, target, success) |

## MCP Tools — AI Manages AI

When `atmosphere-mcp` is on the classpath, admin operations are registered as MCP tools. An AI operator agent can inspect and control the fleet:

```
User: How many agents are running?
Agent: [calls atmosphere_list_agents] There are 5 agents registered:
  - ceo (coordinator, v1.0.0, a2a + mcp)
  - research-agent (headless, a2a + mcp)
  - strategy-agent (headless, a2a + mcp)
  - finance-agent (headless, a2a + mcp)
  - writer-agent (headless, a2a + mcp)
```

Write tools (`atmosphere_broadcast`, `atmosphere_disconnect_resource`, etc.) are opt-in:

```properties
atmosphere.admin-mcp-write-tools=true
```

### Parked-run tools

With `atmosphere-ai` on the classpath, three more tools are registered with the
write tools, over the durable runs of the application the admin serves that are
parked on a human's question (see [Human Input](/docs/reference/human-input/#parked-runs)).
Each is gated by the `ControlAuthorizer` and audit-logged, a denied call included:

| Tool | Authorizer action | What it does |
|------|-------------------|--------------|
| `atmosphere_list_parked_runs` | `list_parked_runs` (target `*`) | The runs this node holds parked, with their state, endpoint, question request id and deadline, and whether parking is on |
| `atmosphere_run_output` | `run_output` (target the run id) | A run's frames from its replay buffer, whole events up to 64 KiB (`truncated` when more were left out), and the question it is parked on |
| `atmosphere_cancel_parked_run` | `cancel_parked_run` (target the run id) | Ends a parked run as cancelled: its question and the run are recorded failed and its client receives a `cancelled` frame. Returns `CANCELLED`, `NOT_PARKED` or `BUSY` (being answered, woken or driven, or its journal refused: nothing changed) |

`atmosphere_cancel_parked_run` also ends a run its journal records parked that
no node here holds (one whose node restarted, say). On a journal shared by
several nodes, cancelling a run another node holds records it ended in the
journal but does not end that node's parked question or replay buffer.

## Security

The `ControlAuthorizer` SPI gates write operations. The core admin default is fail-closed (`DENY_ALL`), and Spring Boot / Quarkus auto-configuration use `REQUIRE_PRINCIPAL` as the default baseline when no custom authorizer is supplied. In production, bind a concrete authorizer for role- or scope-aware checks:

```java
@Bean
public ControlAuthorizer controlAuthorizer() {
    return (action, target, principal) -> {
        // Check roles, tokens, or other credentials
        return principal != null && hasRole(principal, "admin");
    };
}
```

## Configuration

| Property | Default | Description |
|----------|---------|-------------|
| `atmosphere.admin.enabled` | `true` | Master kill switch |
| `atmosphere.admin.mcp-tools` | `true` | Register read MCP tools |
| `atmosphere.admin-mcp-write-tools` | `false` | Register write MCP tools (dangerous); a top-level `atmosphere.*` property, so note the hyphen after `admin` |
| `atmosphere.admin.http-write-enabled` | `false` | Gate for mutating REST endpoints (workflow, evals, governance kill switch, broadcast, disconnect, cancel) |

## Single-dep Enterprise Console Bundle

Prefer adding `atmosphere-admin-bundle` instead of cherry-picking
modules — one Maven dependency pulls in `spring-boot-starter` + `admin` +
`ai` + `coordinator` + `agent` + `rag` + `checkpoint` +
`durable-sessions` so an operator gets the dashboard, journal flow viewer,
workflow authoring, eval dashboard, and governance decision viewer with
no further wiring.

```xml
<dependency>
    <groupId>org.atmosphere</groupId>
    <artifactId>atmosphere-admin-bundle</artifactId>
    <version>${atmosphere.version}</version>
</dependency>
```

The bundle deliberately does not pin an `AgentRuntime` adapter or a
vector-store driver — operators pick those independently. See
[Runtime Selection](/docs/reference/runtime-selection/) for the
decision tree.

## Source

- Module README: [`modules/admin/README.md`](https://github.com/Atmosphere/atmosphere/blob/main/modules/admin/README.md)
