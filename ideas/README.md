# grill-on-web — ideas pack

This pack captures the shared understanding reached during the initial design conversation. It is the starting point for a deeper system design, not a finished specification or an application scaffold.

Captured: 2026-12-09.

## The idea

Run an agent-led interview about architecture, system design, or specifications through a visual, collaborative browser workspace. Keep the agent harness responsible for model access, native conversation history, and local tools. Make questions, evidence, decisions, and exploratory branches visible and revisitable.

The user-facing command is `/grill-on-web <topic>`. It can start from an existing harness or from the browser. Support a mob of participants, not just an owner and one guest.

## Read this pack

| Document | Contents |
|---|---|
| [CONTEXT.md](CONTEXT.md) | Shared domain vocabulary. |
| [01-product-and-scope.md](01-product-and-scope.md) | Goals, journeys, scope, and boundaries. |
| [02-architecture-and-layout.md](02-architecture-and-layout.md) | Components, integration paths, selected stack, and proposed repository layout. |
| [03-interviews-and-knowledge.md](03-interviews-and-knowledge.md) | Lifecycle, decision tree, side-quests, knowledge ledger, historical forks, and context composition. |
| [04-interface-and-openui.md](04-interface-and-openui.md) | Interactive views, OpenUI's role, actions, and presentation safeguards. |
| [05-collaboration-and-sharing.md](05-collaboration-and-sharing.md) | Mob participation, simple concurrency, invitations, approval, rights, and reconnect policy. |
| [06-persistence-and-recovery.md](06-persistence-and-recovery.md) | SQLite/Diesel direction, relational model candidates, SQL migrations, SSE recovery, and harness recovery. |
| [07-evidence-and-rationale.md](07-evidence-and-rationale.md) | Why these choices were made; generalized evidence from prior grillings and documentation references. |
| [08-decisions-and-next-dive.md](08-decisions-and-next-dive.md) | Settled decision ledger, superseded proposals, and remaining design questions. |

## Status conventions

- **Settled:** explicitly chosen, or included in the shared understanding confirmed by the user.
- **Required capability:** part of the intended product scope; detailed implementation remains open.
- **Proposed:** a concrete implementation direction to examine during the deeper dive.
- **Open:** unresolved; do not silently treat a suggestion as a requirement.
- **External:** supplied by the deployment environment, not a service this application must build.

Directory names, candidate tables, event names, and unconfirmed subcommand syntax are proposals. Exact dependency versions have not been selected. No executable CLI interface or HTTP API exists yet.

## Settled technical baseline

| Area | Choice |
|---|---|
| Frontend | React, TypeScript, Vite |
| Components | shadcn/ui |
| Dynamic views | OpenUI |
| Backend | Rust, Tokio, Axum |
| Database | SQLite |
| ORM/query layer | Diesel + diesel-async |
| Schema evolution | Diesel SQL migrations; generated Diesel schema |
| Browser writes | HTTP requests |
| Browser updates | SSE |
| Web-started harness control | ACP |
| Agent-facing interactions | MCP first; retain a CLI adapter path |
| Harness implementation order | Claude Code, then Pi, then Codex |
| Platforms | Windows, macOS, Linux |

The built frontend is static. Rust can serve it; no separate Node.js application server is required at runtime. External harnesses/adapters can still have their own runtime requirements.

## Scope and delivery

All agreed capabilities are in the initial product scope, including collaboration, visual decision navigation, the knowledge ledger, and historical/multi-source forks. Build them incrementally without quietly reclassifying them as optional future work.

Use GitHub, conventional commits, and semantic versions. Do not turn deployment, identity infrastructure, or networking into separate platform projects.

## Evidence handling

The prior grilling corpus is private local research and is not copied into this pack. The evidence document records generalized patterns and source locators. Review any private locators before publishing this pack outside the intended audience.

No application code, database schema, infrastructure, or repository commits were created as part of this capture.
