# Decisions and next dive

## Settled decision ledger

These are concise capture records, not individually approved implementation ADRs.

| ID | Decision |
|---|---|
| D01 | Build a local-first visual workspace for architecture, system-design, and specification interviews. |
| D02 | The selected harness owns model calls, credentials, native conversation state, and tools. |
| D03 | Support multiple harnesses through shared boundaries and thin integrations, not separate interview applications. |
| D04 | Use `/grill-on-web <topic>` from both an existing harness and the web application. |
| D05 | Use ACP for web-started harness control; do not assume live takeover of arbitrary terminal sessions. |
| D06 | Use MCP first for harness question/answer interactions. Preserve a CLI adapter path without duplicating core logic. |
| D07 | Use React, TypeScript, Vite, shadcn/ui, and OpenUI. The frontend needs no separate application server at runtime. |
| D08 | Use Rust, Tokio, and Axum for the backend. |
| D09 | Use SQLite, Diesel, and diesel-async, with typed queries, normalized relational data, retained revisions, and SQL migrations. |
| D10 | Use HTTP for browser commands and SSE for updates, with snapshots, cursors, replay, duplicate handling, and recovery. |
| D11 | A browser disconnect does not cancel an interview or imply consent. Agent/transport recovery is a separate responsibility. |
| D12 | Make the decision tree navigable and actionable, including answers, evidence, side-quests, and reopening. |
| D13 | Maintain an interactive knowledge ledger; claims, evidence, assumptions, and decisions are not interchangeable. |
| D14 | Preserve branch findings/history when a side-quest is closed or a settled item is revised/removed from active understanding. |
| D15 | Use the interview lifecycle Created -> In progress -> Closed. Closed interview content is read-only. |
| D16 | Support forks at recorded historical checkpoints, with a new opening statement/scope and selected prior understanding. |
| D17 | Support combining context from multiple interviews, retaining provenance and surfacing conflicting inherited statements. |
| D18 | Expose dashboard/fork/context-composition access from harness-started mode through a slash-command route. Exact extension syntax is open. |
| D19 | Support a mob of participants; there is no two-user product limit. |
| D20 | Both contributors can edit and submit. No mandatory facilitator approval per answer. |
| D21 | Use simple optimistic concurrency: stale writes are rejected/refreshed; humans resubmit. No automatic merge/conflict-resolution engine. |
| D22 | Owner-issued links request admission with Read or Read/Write rights. Owner approval shows the guest connection and rights. |
| D23 | Every generated invitation gets a fresh unguessable token. Unused invitations expire after approximately two hours. |
| D24 | Retain admitted participant associations; allow brief reconnects within a grace period; reapprove after the grace period. Duration is open. |
| D25 | Reapproval also applies when returning to a closed interview after the grace period; prior membership alone does not guarantee access while the owner is unavailable. |
| D26 | Enforce permissions server-side and allow owner revocation. Contribution access does not imply administration or tool-policy control. |
| D27 | Forks inherit no invitations, guest permissions, or approved connections. New interview, new links, new permissions. |
| D28 | Do not build a mandatory external identity, VPN, tunnel, or relay solution. Approved guests and externally arranged connectivity are sufficient for scope. |
| D29 | Implement/validate Claude Code first, Pi second, Codex third; retain architectural compatibility with additional harnesses. |
| D30 | Support Windows, macOS, and Linux. |
| D31 | All agreed capabilities are initial product scope; implementation slices are not implicit feature deferrals. |
| D32 | Use GitHub, conventional commits, and semantic versions. Flesh out packaging/delivery pragmatically rather than starting a deployment project. |

## Superseded or explicitly not selected

- SeaORM was replaced by Diesel, then supplemented with diesel-async.
- The temporary CLI-first recommendation was replaced by MCP-first with a CLI escape route.
- OpenUI is no longer merely a candidate; it was adopted after examining prior grilling evidence.
- A single facilitator who alone submits answers was not selected; contributors can submit.
- Reapproval on every transient SSE interruption was not selected; a short grace period was selected.
- A mandatory external identity provider or Tailscale dependency was not selected.
- A/B examples are not a participant-count limit.
- A minimal release that defers discussed capabilities was explicitly rejected as the scope assumption.
- The selective-test-execution discussion belonged to another window and is excluded from this project.

## Proposed implementation structure, not frozen detail

Use one repository, one Rust application package initially, and one React application. Separate the domain/service from HTTP, MCP, and eventual CLI adapters. Retain the latest discussed module layout with a Diesel SQL migrations area under `apps/backend/migrations/`.

Directory/module names, executable subcommands beyond the settled slash command, database relation names, API paths, and event names remain proposals. The file tree is a guide, not a requirement to generate empty modules.

## Open questions for the deeper dive

### Domain and workflow

- What exactly can be reopened by a contributor, and which lifecycle/knowledge operations require the owner?
- What constitutes a historical checkpoint, and how does the user choose before/after a decision?
- How are question dependencies, side-quest parentage, and repeated use of one finding represented without forcing a strict tree?
- What becomes agent-visible when an item is challenged, removed, superseded, or inherited from a different scope?
- How does a changed fact identify dependent decisions for review without automatically invalidating all of them?
- What is the human workflow for selecting/deduplicating conflicting context from several interviews?
- Can a fork change workspace or harness, and how are source-specific assumptions made explicit?
- Does a fork seed a fresh harness conversation or use native session forking when supported?

### Interaction contract and presentation

- Define versioned question, draft, answer, statement, presentation, and event contracts.
- Select the needed OpenUI components/packages and design app-specific views, especially the tree and ledger.
- Define safe action correlation and presentation validation/fallback.
- Define the initial shared prompt/workflow and how native harness resource discovery is verified.
- Finalize the dashboard slash-command extension without colliding with a normal interview topic.
- In a browser-started (ACP) interview, how is the interview prompt delivered: as `session/prompt` text, as a session system prompt where supported, or both? ACP's available-command list is advisory, so `/grill-on-web` must not be relied on to expand (see A19 in document 09).
- When an ACP-started turn has ended and a submitted answer is queued, the backend sends one `session/prompt` to resume. What does that prompt say, and how does it avoid duplicate or concurrent turns? There is no heartbeat (A12).
- When a harness-started turn has ended, the backend cannot prompt the harness. How is the user told that queued answers need them to resume the harness?
- How does the harness-started command fetch the customised prompt (an MCP prompt or a tool call), and does each harness support that route?

### Collaboration and sharing

- Choose the smallest useful version container and stale-refresh behaviour. Preserve unsent text only as needed for human resubmission, not auto-merge.
- Specify role permissions for closing, cancelling work, challenging knowledge, and viewing raw evidence/drafts.
- Define local owner bootstrap and minimum guest-session credentials without adding accounts or a mandatory identity provider.
- Set the reconnect grace duration and what counts as explicit departure, another tab, browser restart, or another device.
- Specify the two-hour unused-link timer, invitation reuse across guests, revocation, and the effect of generating a new link on old links.
- Decide whether entirely new guests can be invited after interview closure.
- Review token leakage protection, request limits, and stream revocation with the deliberately minimal trust model.

### Persistence, harnesses, and lifecycle

- Turn the conceptual relational areas into a 3NF schema with keys, foreign keys, indexes, and a reconstructable revision strategy.
- Define bounded transaction boundaries, idempotency, and external-effect reconciliation.
- Pin compatible Diesel/diesel-async and ACP/MCP SDK versions after validation.
- Exercise real Claude Code behaviour first: command registration, source/skill context, MCP waits/timeouts/backgrounding, and ACP start/resume.
- Define interaction-result retrieval and native-harness recovery without duplicate prompts or questions.
- Specify service startup/discovery, multiple processes, ports, browser launching, shutdown, and workspace selection.
- Define snapshot/replay sequencing, slow-client handling, event retention, and OpenUI presentation reconstruction.
- Set backup, retention, deletion, and export policies.

### Delivery

- Select the frontend package manager and basic supported toolchain versions.
- Establish ordinary CI and cross-platform validation with fake peers and no default provider credentials.
- Add release/install mechanics as needed. No cloud platform or networking provider needs to be chosen first.

## Useful deeper-dive scenarios

The complete scope stays intact. These are scenario probes, not a reduced product commitment:

1. Start from a harness, submit one visual question, and return a qualified answer to that same conversation.
2. Start from the browser with an explicit workspace and attach the same question flow through ACP.
3. Reopen the browser after an investigation finishes; restore the saved view and pending question without duplication.
4. Two contributors submit against the same version; one wins and the other refreshes without an auto-merge.
5. Admit several viewers/contributors; verify rights, revocation, grace reconnect, and approval after a longer absence.
6. Challenge an inherited settled claim, expose affected decisions, and keep the source interview unchanged.
7. Fork a past checkpoint into a new topic, and compose context from two conflicting source interviews.
8. Close an interview; verify content becomes read-only and no guest permission crosses into a new fork.

## Capture boundary

This ideas pack records shared understanding. It does not authorize credential setup, publishing private research, cloud deployment, destructive schema work, or a repository push. No application scaffold or commit is part of the capture.
