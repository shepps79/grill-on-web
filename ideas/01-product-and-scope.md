# Product and scope

## Status

The product goals and capabilities below are settled. Specific screen designs, schemas, and command extensions remain design work.

## Problem

Architecture and specification interviews currently mix questions, evidence gathering, alternatives, corrections, and answers into long transcripts. That makes it hard to see what is settled, why it was settled, what remains open, and which earlier decisions a new finding changes.

A plain questionnaire does not fully solve this. Some decisions are best understood through a sequence, a mapping, a routing scenario, or a state matrix. Some answers are not selections at all: they request investigation, challenge a premise, defer a branch, or reopen an earlier decision.

## Product intent

Provide a visual interview workspace while keeping the agent harness as the conduit to the model provider and local tools.

The application should help people:

- Understand a design question in the most useful form, without losing its wording or evidence.
- Submit selections, free-form answers, and qualifications.
- Explore and close side-quests without losing the parent discussion.
- Inspect the decision tree and the answers attached to its nodes.
- Maintain an interactive, revisitable knowledge ledger.
- Reuse historical understanding for new topics and compose context from several interviews.
- Work together as a mob with explicit read or contribution rights.
- Leave and return without making a browser connection the source of truth.

## User journeys

### Start from a harness

1. The user is already working in a supported harness.
2. They invoke `/grill-on-web <topic>`.
3. Thin command/skill instructions direct the harness to the shared interaction interface.
4. The browser opens or attaches to the corresponding interview.
5. Questions and answers travel through the same native conversation.

Do not require ACP to take over an arbitrary running terminal session. The existing harness calls our MCP tools; a CLI adapter remains a fallback route.

### Start from the browser

1. The user selects an approved workspace, a harness, and a new or supported resumable conversation.
2. They invoke `/grill-on-web <topic>` in the application.
3. The Rust backend starts/connects to the harness through ACP.
4. The harness uses the same interaction service as a harness-started interview.

Native commands, skills, authentication, and resource loading vary by harness. Preserve native discovery and validate the actual adapter behaviour rather than promising identical CLI/ACP resource parity.

### Explore, settle, and revisit

The user can navigate the decision tree, inspect evidence, edit a draft, submit an answer, defer a decision, or ask for investigation. Settled ledger items can be challenged or removed from the active understanding without deleting their history.

A completed interview is read-only. Further changes are made in a new fork, potentially from a historical point rather than the latest state.

### Collaborate

The owner shares an invitation link. Each guest requests admission, and the owner approves the displayed rights. Many contributors can edit and submit; many viewers can follow. No mandatory facilitator approval exists for each contributor's answer.

### Reuse context

A user can fork an interview about building a system into an interview about adding telemetry. The new interview receives selected settled context and provenance, not an obligation to continue the old question set. A dashboard also supports composing context from several interviews.

## Full initial product scope

The user explicitly selected the whole discussed capability set. Collaboration, branching, the knowledge ledger, dynamic views, historical forks, and multi-source context composition are not implicitly deferred to a later product.

Implementation can proceed in testable vertical slices. That is execution order, not scope reduction.

## Harness and platform targets

- Implement and validate Claude Code first, Pi second, and Codex third.
- Retain an architecture suitable for other ACP/MCP-compatible harnesses, including OMP.
- A future minimal Rust agent should connect through the same ACP-facing boundary; implementing that agent is separate work.
- Support Windows, macOS, and Linux.

## Boundaries

- Do not move provider credentials or direct model calls into the frontend.
- Do not build a replacement native harness session store.
- Do not implement every harness's skill-discovery system.
- Do not require a VPN, tunnel provider, identity provider, or hosted relay.
- Do not promise that a network-visible service can access repositories on a different machine without an explicit bridge.
- Do not make GitHub Pages responsible for a backend; it is an optional static frontend host.
- Do not implement character-by-character collaborative text editing unless a later requirement justifies it.
- Do not build a generic workflow platform, deployment platform, or universal agent framework as a prerequisite.
- The unrelated selective-test-execution discussion was explicitly withdrawn and contributes no feature scope.
