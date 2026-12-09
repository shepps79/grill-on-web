# Interface and OpenUI

## Settled direction

Use React/shadcn for the application and OpenUI for dynamically composed views. Adopt existing modules that meet the need; do not invent a framework or undertake a large component-selection exercise first.

The interface is a design-interview workspace, not merely a transcript with buttons. Its job is to make decisions and their consequences inspectable while retaining room for unexpected answers.

## Stable application surfaces

- Dashboard with interviews, history, forks, and context-composition entry points.
- Current question, wording, context, and relevant evidence.
- Dynamic decision presentation.
- Answer editing and explicit submission.
- Decision-tree navigation.
- Knowledge ledger.
- Side-quest progress/findings and return to the parent question.
- Participant presence/rights and owner admission controls.
- Connection/recovery state that does not imply interview cancellation.

The exact page layout is not settled. Avoid committing prematurely to a particular arrangement of panels, tabs, or modals.

## User actions

Users need to select an offered option, supply a free-form answer, qualify a selection, defer, challenge a premise, request investigation, reopen an earlier decision, and revise active knowledge. Tree/ledger actions should lead directly to the appropriate operation, not require manually locating and quoting an old chat message.

Editing is not submission. Show that distinction clearly. Contributions from multiple people should be attributable.

## Dynamic decision presentations

These generalized examples come from the prior grilling evidence, not an exhaustive widget specification.

| Question shape | Useful view | What it exposes |
|---|---|---|
| Which records may a filtered read consume? | Before/after table and data-flow view | Returned, hydrated, removed, and retained sets. |
| What happens when two callers race? | Sequence/scenario view | Overlapping operations and the guarantee actually chosen. |
| What should a retry return? | State/behaviour matrix | First read, repeated read, advertisement state, cache presence, and expiry. |
| How does one payload map into another? | Mapping table with output preview | Source fields, constants, derived rules, gaps, and compatibility differences. |
| What does a rollout do to a multi-device user? | Routing/topology view | Different paths, shared ownership boundaries, and duplicate-delivery risks. |
| Should one poll loop follow another? | Aligned timelines | Cadence, caching, latency, and dependency-call implications. |
| Is this branch necessary? | Evidence/findings panel | What was investigated and why work was retained or eliminated. |

Use a text question when a specialized view adds no value. A decorative chart does not make a decision clearer.

## OpenUI boundary

OpenUI composes from an application-supplied library and reports actions back to the application. It does not implement interview correctness, evidence authority, or harness routing.

- Reuse existing components where possible; add application-specific components where necessary.
- Supply the model with the supported component/action contract.
- Route actions through validated application operations.
- Do not treat a generic "continue conversation" callback as an automatic answer to an arbitrary pending harness call; correlate it with the actual interaction.
- Do not force all agent prose and tool output into OpenUI Lang.
- Do not introduce a second independent model conversation just to follow a provider-oriented UI quickstart.
- A hosted OpenUI model gateway is not required by our selected architecture.

The exact OpenUI packages, supported library, action vocabulary, and generation/repair strategy remain open.

## Canonical understanding versus presentation

The question, answer, and decision data must remain meaningful independently of an OpenUI rendering. Store sufficient presentation description/checkpoints to rebuild the view after a refresh, but do not make browser component state the only record of a decision.

A presentation should reference stable question, option, statement, and evidence identities. Interactions must not silently change meaning as a partial generation is replaced.

The concrete representation and text fallback behaviour require deeper design. The requirement is that a failed or unsupported view must not destroy the question or its saved answer.

## Evidence and safety

- Distinguish observations, source-derived claims, assumptions, recommendations, and decisions.
- Preserve citations/provenance and show when a view relies on unverified information.
- Label model-generated scenarios as illustrative unless validated by a real executable check.
- Do not let generated presentation content execute arbitrary local commands or bypass the service's permission checks.
- Treat generated markup, links, and actions as untrusted inputs and validate them at the relevant boundary.
- Filter viewer-visible data before delivery, not just by hiding UI elements.

## Streaming

SSE can carry agent progress, question updates, presentation updates, branch findings, and shared-state changes. Rendering a complete interaction payload is the portable baseline; progressively streaming tool arguments depends on the harness/adapter. Do not promise identical incremental-generation support across harnesses.
