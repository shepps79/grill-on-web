# Architecture and repository layout

## Settled architecture

The frontend presents an interview. The Rust application owns interview state, interactions, and coordination. The selected harness owns its native conversation, model-provider access, and tools.

There are three independent boundaries:

| Boundary | Initial choice |
|---|---|
| Browser to application | HTTP requests for writes; SSE for updates |
| Application to a web-started harness | ACP |
| Harness to the visual interaction service | MCP |

A CLI can later replace or supplement the last boundary without replacing the interview service.

## Runtime paths

### Existing harness

```text
Existing harness conversation
  -> MCP bridge
  -> shared Rust interaction service
  <-> browser workspace
  -> answer returned to the original harness conversation
```

### Browser-started interview

```text
Browser command
  -> Rust coordinator
  -> ACP-connected harness
  -> MCP interaction bridge
  -> same Rust interaction service
  <-> same browser workspace
```

### Future CLI adapter

```text
Harness command-execution tool
  -> CLI interaction client
  -> same Rust service
  <-> same browser workspace
  -> JSON answer returned through command output
```

The CLI need not use a file mailbox. Stdin/stdout at its agent boundary and local HTTP to the service are possible. Do not implement that adapter now merely because the boundary exists.

## Stack

React, TypeScript, Vite, shadcn/ui, and OpenUI form the frontend. Rust, Tokio, and Axum form the backend. SQLite is accessed through Diesel and diesel-async, with SQL migrations and a generated Diesel schema.

For SQLite, diesel-async supplies an async-facing wrapper around Diesel's synchronous SQLite connection. Use the crate's supported wrapper rather than writing a second ad hoc execution boundary. Pin compatible stable crate versions during implementation; none are frozen here.

## One application service

The service, not an individual MCP process or browser, owns pending interactions and SQLite state. Each harness can launch its own small stdio MCP bridge that connects to this service. Otherwise each harness process could accidentally create a disconnected question store.

Proposed executable roles are `serve`, `mcp`, and diagnostic commands. A future `ask` role can call the same service. Names and startup behaviour are not finalized interfaces.

Do not put MCP, ACP, Axum, or OpenUI-specific types into the core interview model. Translate them at boundaries. This is a module-level separation, not a requirement for separate services or a crate per concern.

## Proposed repository layout

This carries forward the latest discussed layout, updated for Diesel, diesel-async, and SQL migrations. Only this ideas pack is being created now.

```text
grill-on-web/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── Cargo.toml                         # Rust workspace
├── Cargo.lock
├── ideas/                             # This pack
├── apps/
│   ├── backend/
│   │   ├── Cargo.toml                  # Initially one Rust application package
│   │   ├── diesel.toml                 # Diesel CLI/schema-generation configuration
│   │   ├── migrations/
│   │   │   └── <timestamp>_<change>/
│   │   │       ├── up.sql
│   │   │       └── down.sql
│   │   ├── src/
│   │   │   ├── main.rs                 # Executable command dispatch
│   │   │   ├── lib.rs
│   │   │   ├── config.rs
│   │   │   ├── core/
│   │   │   │   ├── mod.rs
│   │   │   │   ├── interviews.rs
│   │   │   │   ├── questions.rs
│   │   │   │   ├── interactions.rs
│   │   │   │   ├── knowledge.rs
│   │   │   │   ├── exploration.rs       # Tree/branch/dependency concepts
│   │   │   │   ├── participants.rs
│   │   │   │   └── workspaces.rs
│   │   │   ├── service/
│   │   │   │   ├── mod.rs
│   │   │   │   ├── interviews.rs
│   │   │   │   ├── interactions.rs
│   │   │   │   ├── knowledge.rs
│   │   │   │   ├── forks.rs            # Historical forks/context composition
│   │   │   │   ├── sharing.rs
│   │   │   │   └── events.rs
│   │   │   ├── interfaces/
│   │   │   │   ├── mod.rs
│   │   │   │   ├── http/               # Browser API, SSE, static assets
│   │   │   │   ├── mcp/                # Agent-facing adapter
│   │   │   │   └── cli/                # Lifecycle/diagnostics; interaction adapter later
│   │   │   ├── infrastructure/
│   │   │   │   ├── mod.rs
│   │   │   │   ├── storage/
│   │   │   │   │   ├── mod.rs
│   │   │   │   │   ├── schema.rs       # Generated Diesel table declarations
│   │   │   │   │   ├── models.rs
│   │   │   │   │   └── repositories/
│   │   │   │   ├── harnesses/          # ACP/process supervision and launch profiles
│   │   │   │   └── browser.rs          # Platform-specific launch behaviour
│   │   │   ├── contracts/              # Browser/MCP/CLI-neutral wire DTOs
│   │   │   └── service_client.rs       # Bridge-to-service connection
│   │   └── tests/
│   │       ├── interactions.rs
│   │       ├── mcp.rs
│   │       ├── acp.rs
│   │       ├── persistence.rs
│   │       └── collaboration.rs
│   └── web/
│       ├── package.json
│       ├── index.html
│       ├── vite.config.ts
│       └── src/
│           ├── app/
│           ├── components/ui/         # shadcn component source
│           ├── features/
│           │   ├── dashboard/
│           │   ├── interviews/
│           │   ├── questions/
│           │   ├── decision-tree/
│           │   ├── knowledge/
│           │   ├── presentations/     # OpenUI library, renderer, action handling
│           │   ├── collaboration/
│           │   └── workspaces/
│           ├── lib/api/
│           └── generated/             # Generated wire-contract types
├── workflows/
│   └── grill-on-web.md                 # Canonical interview method
├── integrations/
│   ├── README.md
│   ├── mcp/                           # Tool-use instructions/configuration examples
│   └── harnesses/                     # Thin command registrations/launch profiles
├── schemas/                           # Versioned wire-schema snapshots
├── tests/
│   ├── fixtures/
│   └── e2e/
├── docs/
│   ├── architecture.md
│   ├── interaction-protocol.md
│   ├── harness-support.md
│   └── development.md
└── .github/workflows/ci.yml
```

Create modules as their responsibilities become real; do not populate an empty framework just to match the tree. No separate SeaORM migration crate is required for the chosen Diesel SQL migration layout.

## Browser hosting

During development, Vite can serve the frontend and proxy to Rust. In a packaged installation, Rust can serve the built static assets and API together. A static host such as GitHub Pages is an alternative frontend origin, not a substitute for the Rust backend.

Shared remote use requires a reachable backend or an externally supplied relay/private-network arrangement. Such infrastructure is not mandated or implemented by the core application. Cross-origin hosting needs explicit browser/API configuration and does not replace application access checks.

## Workspace and harness discovery

Web-started interviews need an explicit workspace and harness launch profile. Pass the workspace as the ACP session working directory and preserve the intended user configuration environment. The harness reads source and discovers skills according to its native rules.

Do not assume a background service inherits a login shell's environment. Do not assume ACP exposes every skill or exactly mirrors the interactive CLI. A working directory is context, not a security sandbox.

## Testing direction

Use fake harness peers and deterministic interaction fixtures for ordinary tests. Validate real harness behaviour separately, starting with Claude Code. Important end-to-end paths include reopen/replay, stale submissions, approval/revocation, historical forks, and both start modes. Tests must not require real provider credentials by default.
