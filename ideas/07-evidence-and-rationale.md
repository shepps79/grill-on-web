# Evidence and rationale

## Scope of the evidence

The design conversation examined five local grilling records containing 93 recorded exchange blocks. Representative questions, answers, investigations, and later corrections supplied the patterns below. This was not a complete verification of the underlying systems or a quantitative usability study.

Local source corpus, not included in this repository:

```text
~/git/siriusxm/sports-notifications-meta-repo/grillings/
```

These are interview records. They are not automatically authoritative over current source, contracts, or reviewed decisions. Some earlier statements were explicitly superseded later. The examples below generalize the interaction patterns rather than copy private payloads or application source.

Review this private source locator before publishing externally. The product must not depend on access to this corpus.

## Visual reasoning evidence

### Filtering and consumption

Source: `2026-09-18-content-message-service-filter-spec.md`, Q3 and Q8.

A question distinguished records returned to a caller from records hydrated and records removed. A response-only filter could still remove unrelated records. A before/after set table and pipeline would make this consequence visible.

Product implication: support decision matrices/data-flow views tied to an explicit behavioural rule, not just a decorative architecture diagram.

### Concurrent callers

Source: the same file, Q7.

The interview raised atomic claiming as a possible fix for an existing race. The user chose to preserve current behaviour for the slice. The recorded decision did not prove the race absent or the improvement worthless.

Product implication: distinguish "ruled out", "not needed", and "out of scope". A concurrency view should show the guarantee actually accepted, not silently substitute the model's preferred improvement.

### Rollout and shared ownership

Source: `2026-08-27-auto-adapter-service-lifecycle-endpoints-spec.md`, Q13 and Q14.

Per-device rollout selection interacted with profile-level delivery. A user with devices on different paths could receive duplicate logical delivery across platforms during a migration.

Product implication: a routing view with two devices and one shared profile can express the decision more clearly than several paragraphs alone.

### Polling loops

Source: `2026-09-18-state-sync-service-sports-scope-spec.md`, Q9.

The user chose a faster dependency poll cadence despite a recorded cost-model concern. Two aligned timelines could expose the trade-off and preserve the accepted caveat.

Product implication: a view must help a human understand a trade-off, not make the recommended choice mandatory or invent measured costs.

### Field mappings and compatibility

Source: `2026-09-22-sports-notification-service-spec.md`, transform discussion following Q4.

The interview mapped a newer payload into a legacy contract with constants, derived fields, missing sources, and wire-format quirks. Follow-up source/production-example inspection changed the understanding.

Product implication: mapping tables, payload previews, field-level annotations, and evidence badges can replace bundled wall-of-text approvals with inspectable choices.

### Reopening repeat-read behaviour

Source: the same file, Q6 and revised Q6a/Q6b near its end.

An initially accepted single-use read rule was revisited. Retry scenarios exposed that stopping future advertisement need not prohibit reading a still-cached item. That opened further questions about timestamps and what expiry meant. The final recorded answer revised earlier acceptance criteria.

Product implication: first-class reopening, scenario views, dependent-decision visibility, and retained history are core needs. Do not present an earlier accepted answer as permanently correct.

## Side-quest evidence

### Investigation eliminates behavioural work

Source: `2026-09-18-state-sync-service-sports-scope-spec.md`, Q7.

The user requested source verification before accepting that a downstream component needed only contract regeneration. The recorded check found no scope-specific logic. Behavioural changes were removed from the active plan, while regeneration and verification remained.

### Existing contract reframes the interview

Source: `2026-09-22-sports-notification-service-spec.md`, Q1.

The user requested confirmation that a proposed API already existed. The recorded investigation found the contract and client integration, closing alternative wire-design branches and moving the interview to behaviour behind the fixed interface.

### Investigation replaces an unnecessary open question

Source: `2026-08-27-auto-adapter-service-lifecycle-endpoints-spec.md`, Q15.

The assistant proposed deferring error details. The user directed it to existing implementations. The recorded findings supplied an established pattern, avoiding a new speculative design.

Together these support a bounded side-quest with a parent uncertainty, findings, disposition, and return path. They do not support treating every listed option as a completed investigation.

## Broader demand signal

A separate qualitative web scan found repeated requests for structured grilling interfaces, working experiments, and pushback from people who prefer open questions. It was not a representative survey or market-size estimate.

Relevant sources:

- [Repeated request for structured questions](https://github.com/mattpocock/skills/issues/643).
- [Request for native structured question UI](https://github.com/mattpocock/skills/issues/798).
- [Request for host question tooling](https://github.com/mattpocock/skills/issues/840).
- [Readability, option previews, and notes](https://github.com/mattpocock/skills/issues/834).
- [Counterexample: preference against the question tool](https://github.com/mattpocock/skills/issues/149).
- [Maintainer rationale for keeping native question tools out of shared skills](https://github.com/mattpocock/skills/blob/main/.out-of-scope/native-question-tool.md).
- [grill-me-popup: an adjacent MCP/browser implementation](https://github.com/bookernath/grill-me-popup).
- [Plannotator's annotation-first grilling workflow](https://plannotator.ai/blog/an-interactive-ui-for-the-grill-me-skill/).
- [An independent interactive-skill experiment](https://filiphric.com/how-to-make-your-skill-md-interactive).

The lesson is demand for a better answering surface, not a consensus that buttons or generated layouts always improve the interview. Preserve free-form reasoning and annotation.

## Technical references

These informed the discussion. Revalidate versions and actual integration behaviour before implementation; the pack does not pin releases or guarantee adapter feature parity.

### Harness interfaces

- [ACP specification](https://agentclientprotocol.com/).
- [ACP session setup and workspaces](https://agentclientprotocol.com/protocol/v1/session-setup).
- [ACP Rust SDK](https://github.com/agentclientprotocol/rust-sdk).
- [Claude agent ACP adapter](https://github.com/agentclientprotocol/claude-agent-acp).
- [Pi ACP adapter](https://github.com/svkozak/pi-acp).
- [Codex ACP adapter](https://github.com/agentclientprotocol/codex-acp).
- [OMP ACP documentation](https://omp.sh/docs/acp).
- [MCP specification](https://modelcontextprotocol.io/).
- [Rust MCP SDK](https://github.com/modelcontextprotocol/rust-sdk).

Pi integration must be tested rather than assumed impossible or identical to other harnesses. No claim about a harness's preference for or against MCP is a product constraint.

### Frontend and transport

- [OpenUI](https://www.openui.com/docs).
- [OpenUI custom UI/action handling](https://www.openui.com/docs/build-agents/custom-chat-ui).
- [shadcn Vite setup](https://ui.shadcn.com/docs/installation/vite).
- [shadcn AI Elements](https://ui.shadcn.com/docs/ai-elements).
- [Axum SSE](https://docs.rs/axum/latest/axum/response/sse/).
- [MDN SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).
- [GitHub Pages static-hosting boundary](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

### Storage and optional connectivity

- [Diesel](https://diesel.rs/).
- [Diesel migrations](https://diesel.rs/guides/getting-started.html).
- [diesel-async](https://github.com/diesel-rs/diesel_async).
- [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve), an optional external connectivity/identity-proxy example, not a required product service.
