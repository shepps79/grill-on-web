# Considered features: inclusions and exclusions

## Purpose

This document records a comparative feature review conducted against the existing
grill-on-web concept (documents 01–08). The goal was to surface capabilities that
our concept does not yet name, decide which ones strengthen the product enough to
pull into scope, and record which were deliberately rejected so the decision is not
silently revisited.

Every entry below is a *candidate capability*, described on its own terms. None of
the entries name or depend on any external product. Each records a description, a
recommendation, and the reasoning that produced the decision. Correlation with the
current concept is stated explicitly so an included item is not mistaken for a
duplicate and an excluded item is not mistaken for an oversight.

## How to read this

- **Include (new):** not currently in the concept; recommended for initial scope.
- **Include (sharpening):** an existing capability that should be extended or made
  explicit, not a wholly new feature.
- **Exclude (out of scope):** rejected for the initial product; reasoning recorded.
- **Exclude (deferred):** plausibly valuable later, but not now; a future decision,
  not an implicit commitment.

The existing settled decisions (D01–D32 in `08-decisions-and-next-dive.md`) and the
boundaries in `01-product-and-scope.md` are the baseline these recommendations
respect.

---

## Part A — Candidate inclusions

### A1. Per-question attention level — Include (new)

**Description.** Each question carries a short signal of how much scrutiny it
deserves (for example: skim, check, decide carefully, or a pure-taste "your call"),
with a one-line reason. The question list can order and label the ones that most
need human judgement.

**Recommendation.** Include in initial scope as an attribute of a question.

**Why.** The concept already commits to presenting a design question "in the most
useful form" and to making what is settled, open, and consequential visible
(`01-product-and-scope.md`). An attention level is the cheapest possible expression
of that intent: it tells a busy participant where to spend effort before they even
read the body. It also pairs naturally with the existing durable-decision idea
(A3) and with attention-ordered navigation of the decision tree (D12). It adds one
enum-like field and a sort order, not a subsystem.

### A2. Per-option ratings across named trade-off axes — Include (new)

**Description.** When a question offers options, each option can be scored against a
small set of named axes (for example correctness, risk, cost, user experience), with
the axes chosen once per interview. A recommended option is highlighted with a short
"why" that names the trade-off being accepted and the axis on which the
recommendation is weakest.

**Recommendation.** Include as a first-class, but optional, shape of a question.
The axes set is fixed per interview once ratings exist, to keep comparisons honest.

**Why.** Document 04 already calls for decision presentations that expose trade-offs
rather than decorate them, and document 07 grounds the need in real cases where the
accepted choice was weaker on a recorded axis than the model's preferred one. A
structured per-option rating is the general form of that evidence: it makes the
trade-off inspectable, preserves the recommendation without making it mandatory, and
records the weakest axis so a later reopen (D12) has something concrete to revisit.
This is additive to OpenUI presentations, not a replacement for them: text remains
the fallback when scoring adds nothing.

### A3. Durable vs routine decision classification — Include (sharpening)

**Description.** A decision is marked durable when it is hard to reverse,
surprising, and carries a real trade-off; otherwise it is routine. The distinction
shapes how prominently it is recorded and how a final summary groups "locked"
decisions apart from ordinary choices.

**Recommendation.** Include as an attribute on the existing decision concept in the
knowledge ledger.

**Why.** The ledger already distinguishes claims, decisions, assumptions, and open
questions (D13), and "settled" is explicitly a current standing, not a permanent
truth (`CONTEXT.md`). Durability is an orthogonal axis the ledger does not yet
capture: it answers "how much does getting this wrong cost?" rather than "is this
accepted right now?". It directly improves any terminal artifact (A8) and helps a
reopen or a context composition prioritise what to re-examine. It is a classifying
attribute, not new machinery.

### A4. Frontier-paced questioning — Include (sharpening)

**Description.** Rather than presenting the whole question set at once, the interview
advances by asking only the currently answerable questions — those whose
prerequisites are settled — a small number at a time, then recomputing what becomes
answerable next.

**Recommendation.** Include as the default interaction cadence over the existing
dependency graph; keep it a presentation and pacing rule, not a new data model.

**Why.** The concept already models questions with dependencies and a tree/graph of
relationships (D12, `03-interviews-and-knowledge.md`). What it does not yet state is
the *cadence*: a frontier rule turns that graph into a manageable sequence and
prevents the workspace from dumping an overwhelming or not-yet-relevant backlog on a
participant. It also bounds how much the agent asks per turn, which keeps the mob's
attention focused. This is a traversal policy over data we already keep.

### A5. Answer-quality grading and weakness probing — Include (new)

**Description.** The agent can assess a submitted answer or claim and mark it along a
small scale — for example settled/ok, weak, has a gap, or rests on an unverified
assumption — with a short verdict. A weak, gap, or unverified result can spawn a
focused follow-up question instead of silently accepting the answer.

**Recommendation.** Include as an enrichment of the knowledge ledger and of the
existing "challenge" action, reconciled with the collaborative model: grading
informs and provokes follow-ups; it never overrides a human decision or blocks a
contributor from submitting.

**Why.** The product's own name is a grilling. Documents 01 and 03 already allow a
participant to challenge a premise and keep the challenge in the ledger, and they
insist assumptions must not be promoted to observed fact. Grading makes that stance
first-class and symmetric: the agent can flag that an *answer* is thin or untested,
not only that a *question* is open. It strengthens the "assumptions used
provisionally" and "unresolved questions" ledger kinds (D13) and feeds naturally
into side-quests (D14). The essential guardrail — grading provokes, humans
decide — is already the concept's position on reopening (D12) and on contributors not
needing per-answer approval (D20).

### A6. Coverage signal and whole-interview reread — Include (new)

**Description.** A coverage indicator expresses how much of the identified question
space has been addressed versus still outstanding. A "reread" pass reviews the whole
interview for completeness and consistency: closing questions already answered
elsewhere, surfacing contradictions between answers, pruning questions that became
irrelevant, and proposing a few genuinely new questions.

**Recommendation.** Include coverage as a derived read-only indicator. Include
reread as an explicit, user-invoked pass that produces a single reviewable
transaction, never a silent rewrite.

**Why.** The concept commits to surfacing conflicting statements during context
composition and to not silently choosing a winner (D17). A reread pass is the same
capability turned inward on one interview: it is where contradictions between
branches get caught and where "answered elsewhere" gets recognised across a graph
that is explicitly not a strict tree (`03-interviews-and-knowledge.md`). A coverage
signal gives the mob a shared sense of "are we nearly done?" without inventing a
false percentage for unexamined candidates. Both respect the existing rule that the
human resolves implications and nothing regenerates a specification automatically.

### A7. Claim verification against the real workspace — Include (sharpening)

**Description.** A claim or decision can be checked against the actual source in the
approved workspace, and the ledger records the verification outcome and its
provenance — distinguishing an asserted claim from one confirmed against code or an
existing contract.

**Recommendation.** Include as a verification status and provenance on ledger items,
realised through the existing side-quest mechanism rather than a new subsystem.

**Why.** Document 07 is built almost entirely on cases where checking a claim against
real source changed the understanding — an existing contract that reframed the
interview, a component that needed only regeneration, an established error pattern
reused instead of designed. The concept already has side-quests and evidence (D14),
and the workspace is already the approved location where the harness examines the
system (`CONTEXT.md`). What is missing is making "verified against source" an
explicit, visible standing of a ledger item rather than an implicit property of some
evidence. This sharpens evidence authority, which document 04 flags as a safety
concern (label unverified information as such).

### A8. Consolidated design artifact on close — Include (new)

**Description.** When an interview closes, it can emit a single self-contained
document assembled from the settled understanding: the opening statement, glossary,
locked decisions with their rationale and any trade-off ratings, routine choices,
verified facts, open threads, deferred work, and risks.

**Recommendation.** Include as a terminal, regenerable artifact derived from the
ledger and decision tree; it is a projection, never the authoritative store.

**Shape: user-selected templates with preview.** The document is Markdown, rendered
from a template the user selects:

- **Templates.** A bundled default template ships with the product. Users can add or
  edit their own templates in a known location (per workspace, with a user-level
  fallback).
- **Selection and preview.** When generating the document, the browser lists the
  available templates and shows a preview of each one rendered with this interview's
  content. The user can switch templates and compare before committing to one.
- **Deterministic rendering.** The backend service renders the template, since the
  browser has no application server (D07). Rendering needs no model call, so the same
  interview and template always produce the same document, and the preview matches
  the final output.
- **Writing the file.** The harness writes the chosen rendering into the workspace,
  since the harness owns workspace tools (D02).
- **Agent prose.** Free-form narrative sections can be asked of the agent explicitly.
  They must be labelled as generated prose and never replace the recorded facts.

A structured data export (for example JSON) is not part of this; it can be added
later if a need appears.

**Why.** The concept ends an interview at Closed/read-only (D15) but does not yet say
what durable, portable thing the interview *produces*. The decision tree and ledger
are the authoritative record, but a human audience usually needs one assembled
narrative. Making it a derived projection keeps it consistent with document 06's
insistence that browser or presentation state is never the only record, and it reuses
A3's durable/routine split and A2's ratings. It also gives forks and context
composition (D16, D17) a human-readable baseline to carry forward.

### A9. Per-question discussion thread, separate from the answer — Include (new)

**Description.** Each question (and ledger item) can carry its own side discussion
where a participant asks the agent to clarify, and the agent replies, without that
exchange counting as the answer. The thread persists with the question across
navigation.

**Recommendation.** Include as a lightweight conversation attached to a question,
distinct from the submitted answer.

**Why.** Editing is explicitly not submission in the concept (`04-interface-and-openui.md`),
and the whole product exists because mixing clarification into one transcript is what
makes transcripts unreadable (`01-product-and-scope.md`). A scoped thread is the
place clarification goes so it neither pollutes the decision record nor gets lost. It
also gives contributors a visible, attributable place to disagree before a decision
is taken, supporting the mob model (D19–D20).

### A10. On-demand "explore deeper" expansion — Include (new)

**Description.** From any question, a participant can ask the agent to expand the
current options into a fuller pros/cons breakdown on demand, rendered alongside the
question without advancing or answering it.

**Recommendation.** Include as a bounded agent action tied to a single question,
reusing the side-quest and evidence plumbing.

**Why.** This is the small, cheap sibling of a full side-quest (D14): it does not open
a tracked investigation with a disposition, it just asks for more depth before a
human commits. It fits the stated need to act from the view rather than search a
transcript (D12) and costs little because it reuses evidence rendering the concept
already requires.

### A11. Richer answer-status vocabulary — Include (sharpening)

**Description.** An answer resolves into one of several explicit standings — for
example accepted-as-recommended, chosen, answered-with-free-text, deferred, or
unanswered — and non-answer outcomes (a timeout, an abandoned view, a superseded
request) are reported distinctly and are never treated as consent or as acceptance of
a recommendation.

**Recommendation.** Include as a sharpening of the interaction contract and the
decision-tree status set.

**Why.** The concept already holds that a browser disconnect is not consent (D11) and
that only one answer is accepted per pending revision (D21). What it leaves open is
the *vocabulary* of outcomes. Making deferral, free-text, and the several non-answer
terminations explicit prevents the ambiguous middle where "the user didn't pick the
recommendation" is quietly read as "the user accepted it." Document 04 and document 06
both already warn against exactly this; naming the statuses is how the warning becomes
enforceable.

**Readable questions and options.** The question itself is the primary carrier of
meaning. Every question carries prose context: what is being decided, why it matters,
and what it depends on. Every option is easy to read, with a short label and a
plain-language description of what choosing it means. OpenUI presentations are an
explanatory aid, used when a sequence, matrix, or diagram explains the question better
than text. They are never the only place a question or option is stated, so a
question stays fully answerable with the presentation absent or failed (consistent
with `04-interface-and-openui.md`: do not force all agent prose into OpenUI).

### A12. Delivery status with queued submissions — Include (sharpening)

**Description.** Each submitted answer shows whether it has been delivered to the agent
or is queued. When no agent is currently waiting on that interaction, the submission
is accepted and queued rather than lost. The participant is told it will be delivered
when the agent next asks for it.

**Recommendation.** Include as operational transparency layered on the existing
persisted-interaction and recovery model. Status is derived only from events that
already happen; nothing monitors the harness:

- No heartbeat, keep-alive, or polling from the service to the harness, and no
  background presence check.
- "Delivered" means the harness collected the answer: an outstanding wait returned
  it, or a later retrieval by stable interaction ID fetched it.
- "Queued" means it is persisted and awaiting collection. When the harness is busy,
  it is the harness that asks (re-waits or retrieves); that pull is acceptable.
- A failed send, rejected write, or expired interaction is shown to the participant
  as an error with the reason. It is never retried silently.

This is distinct from the browser↔service SSE stream in document 06, whose heartbeats
keep the browser's connection alive through proxies and never touch the harness.

**Why.** Document 06 already requires that interactions are persisted, that a
timed-out request can be re-waited by stable ID, and that a browser being absent does
not cancel anything. The missing piece is the *human-facing* half: telling the
participant, honestly, whether their answer is going somewhere right now. Without it,
the mob cannot tell "settled and delivered" from "queued and waiting," which the
concept's own recovery guarantees make possible but do not surface.

### A13. Evolving whole-design visualization — Include (new)

**Description.** Separate from per-question views, the workspace can render one
holistic picture of the design so far — an interface prototype for UI topics, or an
architecture/flow diagram otherwise — that updates as decisions change, is versioned
with change notes, and is marked out-of-date when later decisions invalidate it so it
can be regenerated on request rather than silently.

**Recommendation.** Include as a distinct, sandboxed, versioned view. Reuse the
existing presentation-safety rules; do not give it its own version-control system
(see B9).

**Why.** Document 04's dynamic presentations are per-question; a participant still
lacks a single synthesis of "what are we building?" An evolving visualization answers
that, and the staleness rule keeps it honest — it must not drift ahead of or behind
the decisions. The concept's existing safeguards already fit: generated markup is
untrusted and sandboxed, scenarios are illustrative until validated, and a failed view
must not destroy the underlying decisions (`04-interface-and-openui.md`). The
versioning here is a lightweight note-per-redraw, deliberately not the heavier machinery
rejected in B9.

### A14. Bounded annotation of generated artifacts — Include (new)

**Description.** A participant can comment on a specific part of a generated artifact —
a region of the whole-design visualization (A13) or a passage of the consolidated
document (A8) — and that comment is routed back to the agent as structured feedback
tied to the exact location, which can in turn reopen the relevant question.

**Recommendation.** Include a *bounded* form: in-place commentary on the artifacts the
product itself generates. Exclude the general document/plan/diff annotation platform
(see B1).

**Why.** The concept already has a feedback-to-redraw loop for visualizations and the
rule that feedback contradicting an answered question reopens it rather than silently
changing it (implied by D12 and `04-interface-and-openui.md`). Generalising that into
"point at a spot and comment" is a natural, high-value input mode that keeps evidence
anchored to a location. Scoping it to *our own* generated artifacts keeps it inside
existing boundaries; extending it to arbitrary external documents and code diffs would
make it a different product (B1).

### A15. Surfaced source-settled decisions — Include (new)

**Description.** When the agent can answer a would-be question from the workspace
source (an existing contract, an established pattern, configuration already in place),
it does not ask the question. Instead, it records the outcome as a decision with the
standing *settled by source*. The provenance (file, location, and the revision it was
read at) and a one-line statement of what the source settles are recorded alongside.
These decisions appear in the decision tree and ledger, visibly distinct from
human-made decisions, and the coverage signal (A6) counts them.

**Recommendation.** Include as a decision standing plus provenance. Surfacing is
informational: it is not presented as a question, needs no acknowledgement, and does
not litigate the choice with the participant. A participant can still challenge or
reopen it through the ordinary reopen action (D12), as with any settled item.

**Why.** Skipping questions the source already answers is the right behaviour, but
done silently it hides part of the design: a reader of the tree or the consolidated
artifact (A8) cannot tell "we never considered X" from "X was fixed by existing code."
Document 07's evidence includes exactly this, where an existing contract reframed the
interview. This item reuses A7's verified-against-source provenance and extends A11's
vocabulary with one more standing; it adds no new machinery.

### A16. Deferred branches awaiting input — Include (sharpening)

**Description.** A question, and the branch below it, can be deferred, optionally
naming who or what it awaits (for example "needs the payments SME", as free text; no
accounts are implied). A deferred question keeps that standing until one of three
things happens: a participant resumes the branch, someone answers the question, or
the branch is culled.

**Recommendation.** Include as a defined semantics for the existing "defer" action:

- Frontier pacing (A4) skips deferred questions and their dependants, so the rest of
  the interview continues around them.
- Coverage (A6) counts deferred questions separately from open and answered ones,
  and the consolidated artifact (A8) lists them under open threads, along with what
  each awaits.
- Culling removes the branch from active understanding while keeping its history
  (D14). It is not a deletion.
- The awaited person can be brought in through an ordinary invitation (D22) to answer
  directly.
- Closing an interview (D15) with deferred questions is allowed and shows them
  plainly. A later fork (D16) can carry them forward.

**Why.** "Defer" is already a named user action (`01-product-and-scope.md`,
`04-interface-and-openui.md`) and a view state (`03-interviews-and-knowledge.md`), but
nothing says what a deferred item blocks, how long it lasts, or how it ends. Without
that, deferral either stalls the frontier or quietly disappears. A named awaiting
reason turns "skip for now" into a tracked hand-off to the right expert.

### A17. Interview metrics, with harness-reported usage where available — Include (new)

**Description.** The workspace shows metrics for an interview. Two tiers keep them
honest:

- **Interview metrics (portable).** These derive from the product's own records, so
  they mean the same thing for every harness. Examples: questions asked, answered,
  deferred, and settled by source; decisions made, reopened, and durable versus
  routine; side-quests opened and their outcomes; time from asking to deciding;
  participant contributions.
- **Harness usage (best effort).** Token usage and cost appear only when the attached
  harness reports them. Each figure is labelled with its source harness, an absent
  figure is shown as "not reported", and figures are never compared or summed across
  harnesses.

**Why included.** The portable tier is a cheap read over data the ledger and decision
tree already hold, and it gives the mob and the owner a factual picture of how the
interview went. The original concern still holds for usage: it is harness- and
provider-specific (D29, document 07's caution on adapter parity). The two-tier split
addresses that concern without dropping the whole capability.

### A18. Light, dark, and system theme switch — Include (sharpening)

**Description.** A standard theme switch offering light, dark, and system (follow the
OS preference).

**Recommendation.** Include, using the standard shadcn/ui theme (D07). Decorative skins
beyond this remain excluded (B11).

**Why.** It is cheap, expected, and improves readability for long sessions, without
adding any design surface beyond the standard theme.

### A19. User-customisable interview prompt — Include (new)

**Description.** The instructions that start and steer an interview are owned by the
product, not by the harness. A bundled default prompt ships with the product. In the
UI, the owner can view and edit it per workspace, with a user-level fallback, and use
placeholders such as the topic and the opening statement. The owner sees the fully
expanded prompt before starting an interview.

**Recommendation.** Include. Specifically:

- **Browser-started (ACP).** The backend sends the expanded prompt itself in
  `session/prompt`, or as the session system prompt where the agent supports it. It
  does not rely on the harness recognising `/grill-on-web` as a command.
- **Harness-started (MCP).** The thin command/skill fetches the current prompt from the
  service through the MCP bridge (for example an MCP prompt or a tool call), so both
  start modes use the same customised text. Whether each harness can surface an MCP
  prompt as a command must be validated (D29 order).
- **Provenance.** The interview records the exact prompt text it started with, so a
  reopen, fork (D16), or later reader can see what the agent was told.
- **Scope of control.** The prompt changes instructions only. It does not grant tools
  or change tool policy (D26), and editing it is an owner action, not a contributor
  one.

**Why.** ACP's command list is advisory, so a harness may not expand `/grill-on-web`,
and command/skill discovery differs between harnesses (`01-product-and-scope.md`,
`02-architecture-and-layout.md`). Owning the prompt removes that dependency, gives
every harness the same instructions, and lets users tune the grilling style without
editing harness configuration. It mirrors A8's bundled-default-plus-user-template
pattern.

---

## Part B — Candidate exclusions

### B1. General document, diff, and pull-request review — Exclude (out of scope)

**Description.** A full surface for reviewing arbitrary files, folders, running local
apps, and version-control diffs/pull requests across multiple VCS backends, with line
comments, staging, and code suggestions.

**Why excluded.** The product is a design, architecture, and specification interview,
not a code-review tool (`01-product-and-scope.md` boundaries: "do not build a generic
workflow platform"). The valuable sliver — commenting on an artifact in place — is
captured in a bounded form by A14, restricted to the artifacts the product itself
generates. A multi-VCS review platform would dominate the roadmap and duplicate tools
that already exist.

### B2. Harness plan/output hook interception — Exclude (out of scope)

**Description.** Automatically intercepting an arbitrary agent event (such as entering
plan mode or finishing a turn) to inject the review surface without an explicit user
command.

**Why excluded.** The concept deliberately starts from an explicit `/grill-on-web`
command and refuses to take over an arbitrary running session (D04, D05, and the
"do not require ACP to take over an arbitrary running terminal session" rule in
`01-product-and-scope.md`). Hook interception is also intensely harness-specific and
would multiply per-harness integrations, contradicting D03's "shared boundaries, thin
integrations" principle.

### B3. Mobile apps, phone pairing, and push relay — Exclude (out of scope)

**Description.** Companion phone applications, device pairing, and a hosted push/relay
service so interviews can be answered from a phone away from the host machine.

**Why excluded.** This directly collides with the boundary against requiring a VPN,
tunnel provider, identity provider, or hosted relay (D28, `01-product-and-scope.md`).
It would turn connectivity and identity into platform projects the concept explicitly
refuses to own. Remote access remains possible through externally arranged
connectivity, which is already the stated position (`05-collaboration-and-sharing.md`).

### B4. Cross-project desktop hub, browser extension, and native host — Exclude (out of scope)

**Description.** A machine-wide registry of all interviews across projects, surfaced
through a browser extension talking to a native messaging host, with background-session
lifecycle control.

**Why excluded.** The concept already has a dashboard that discovers interviews and
offers lifecycle visibility, forks, and context composition within one application
service (D18, `03-interviews-and-knowledge.md`). A desktop registry plus a browser
extension plus a native host is a separate platform with its own install, trust, and
packaging surface — precisely the "generic workflow platform / deployment platform"
the boundaries reject. The in-app dashboard meets the discovery need without it.

### B5. Note-application and third-party export integrations — Exclude (deferred)

**Description.** Built-in export into third-party note or knowledge applications.

**Why excluded (deferred).** Export, retention, and deletion policy are explicitly
open (`06-persistence-and-recovery.md`), and the consolidated artifact (A8) already
gives a portable output. Specific third-party integrations are scope creep until there
is a concrete demand and a chosen export format. Revisit after A8 ships.

### B6. Dedicated IDE / editor extension — Exclude (deferred)

**Description.** A separate editor-embedded surface for conducting or reviewing
interviews inside an IDE.

**Why excluded (deferred).** The product is browser-first by decision (D07). A second
first-class surface multiplies UI maintenance before the browser workspace itself is
proven. It is a plausible later channel, not initial scope.

### B7. Scheduled routines and autonomous task running — Exclude (out of scope)

**Description.** Saved prompts an agent runs on a schedule, or handing an agent a task
to drive autonomously to completion.

**Why excluded.** This is autonomous agent orchestration, not an interview. It falls
outside the stated purpose and under the "do not build a generic workflow platform"
boundary. The harness remains responsible for its own runs (D02); the product
coordinates an interview, not a scheduler.

### B8. Multi-agent swarms and one-session-serves-many multiplexing — Exclude (deferred)

**Description.** Running several agents as a coordinated team on one interview, or
multiplexing a single harness conversation across several interviews concurrently.

**Why excluded (deferred).** The settled model is one application service coordinating
one native harness conversation per interview (`02-architecture-and-layout.md`,
D02). Swarms and cross-interview multiplexing are concurrency optimisations that add
substantial coordination complexity and new failure modes, with no demonstrated need in
the evidence. The single-conversation model should be proven first.

### B9. Per-artifact version control and branch splitting for previews — Exclude (out of scope)

**Description.** Giving each generated preview its own full version-control repository
with commit history, state snapshots per commit, and the ability to split a preview
into independent branches.

**Why excluded.** The concept already has historical checkpoints, revisions, and forks
at the *interview* level (D16, `06-persistence-and-recovery.md`); a parallel,
preview-local VCS is redundant machinery at the wrong granularity. The lightweight
versioning in A13 (a note per redraw, reload on version bump) meets the real need —
knowing a view changed and being able to regenerate it — without a second history
model to keep consistent with the interview's own revisions.

### B10. Per-interview localization with agent-supplied dictionaries — Exclude (deferred)

**Description.** Rendering the entire workspace, questions, verdicts, and outputs in a
chosen language per interview, including validated agent-supplied translation
dictionaries.

**Why excluded (deferred).** Valuable for some audiences but a significant cross-cutting
concern (every surface string, every generated artifact) with no stated requirement in
scope. It can be added later without reshaping the domain model. Not initial scope.

### B11. Elaborate decorative theming / skins — Exclude (out of scope)

**Description.** Multiple heavily styled visual "skins" beyond a standard light/dark
theme.

**Why excluded.** The stack is shadcn/ui with a standard theme (D07); the
light/dark/system switch is cheap and included. Multiple decorative skins are polish
that does not make a decision clearer — document 04's own test ("a decorative chart does
not make a decision clearer") applies equally to chrome. Not worth the surface.

### B12. Blocking-only synchronous agent calls — Exclude (out of scope)

**Description.** A model where the agent's question call simply blocks in memory until a
human answers, with that in-flight call as the only record.

**Why excluded.** This contradicts settled persistence decisions: an interaction must be
persisted with a stable ID, a timed-out or cancelled call cannot later be answered as if
still open, and an in-memory callback must never be the only record (D10, D11,
`06-persistence-and-recovery.md`). The concept's persisted-interaction-plus-recovery
model (supported by A12's presence indicator) is strictly stronger and is already
chosen.

### B13. Vim navigation, rich-text clipboard, and undo/redo stacks — Exclude (deferred)

**Description.** A Vim-style navigation profile, HTML-rich copy to office tools, and a
bounded local undo/redo history for edits.

**Why excluded (deferred).** These are UX refinements, not product capabilities. Draft
autosave and stale-write refresh are already settled (D21,
`06-persistence-and-recovery.md`), which covers the data-safety concern; keyboard and
clipboard niceties can follow once the core surfaces exist. Vim mode in particular is a
niche preference. None change the domain model.

### B14. Release-engineering assurance (SBOM, provenance, attestation) — Exclude (deferred)

**Description.** Software bill-of-materials generation, build provenance, signed
attestations, and install-time verification.

**Why excluded (deferred).** The concept commits to GitHub, conventional commits, and
semantic versions and explicitly declines to start a deployment/packaging project up
front (D32). Supply-chain hardening is a maturity concern to add when distribution
matters, not an initial-scope feature.

### B15. Formal lifecycle specification / model checking — Exclude (deferred)

**Description.** Writing a formal (TLA-style) model of the interview or sharing
lifecycle and simulating it.

**Why excluded (deferred).** The concept's lifecycle is deliberately simple
(Created → In progress → Closed, D15) and the sharing/concurrency model is
intentionally minimal (D21). Formal modelling is an assurance investment that may pay
off if the concurrency model grows, but it is engineering overhead rather than a
user-facing capability, and the current model is small enough to reason about directly.

---

## Part C — Decision summary

| ID | Candidate | Decision | Relation to existing scope |
|---|---|---|---|
| A1 | Per-question attention level | Include (new) | Extends decision-tree navigation (D12) |
| A2 | Per-option ratings on named axes | Include (new) | Realises trade-off presentations (doc 04, 07) |
| A3 | Durable vs routine decisions | Include (sharpening) | Attribute on ledger decisions (D13) |
| A4 | Frontier-paced questioning | Include (sharpening) | Cadence over existing dependency graph (D12) |
| A5 | Answer-quality grading / weakness probing | Include (new) | Enriches challenge + ledger (D13, D14) |
| A6 | Coverage signal + whole-interview reread | Include (new) | Conflict surfacing inward (D17) |
| A7 | Claim verification against workspace | Include (sharpening) | Verification standing on evidence (D14) |
| A8 | Consolidated design artifact on close | Include (new) | Terminal projection from ledger (D15) |
| A9 | Per-question discussion thread | Include (new) | Separates clarification from answer (doc 04) |
| A10 | On-demand "explore deeper" | Include (new) | Lightweight sibling of side-quest (D14) |
| A11 | Richer answer-status vocabulary | Include (sharpening) | Names outcomes for interaction contract (D11, D21) |
| A12 | Delivery status + queued submissions (no harness heartbeat) | Include (sharpening) | Human-facing half of recovery (D10, D11) |
| A13 | Evolving whole-design visualization | Include (new) | Synthesis view beyond per-question (doc 04) |
| A14 | Bounded annotation of generated artifacts | Include (new) | Anchored feedback on own artifacts (D12) |
| A15 | Surfaced source-settled decisions | Include (new) | Standing + provenance; reuses A7, A11 |
| A16 | Deferred branches awaiting input | Include (sharpening) | Defines existing "defer" action (doc 01, 03, 04) |
| A17 | Interview metrics + harness-reported usage | Include (new) | Portable tier from ledger; usage labelled per harness (D29) |
| A18 | Light/dark/system theme switch | Include (sharpening) | Standard theme (D07) |
| A19 | User-customisable interview prompt | Include (new) | Product owns the prompt for ACP and MCP starts (D04–D06) |
| B1 | General document/diff/PR review | Exclude (out of scope) | Beyond interview purpose (boundaries) |
| B2 | Harness hook interception | Exclude (out of scope) | Conflicts with explicit-command start (D04, D05) |
| B3 | Mobile apps / push relay | Exclude (out of scope) | Conflicts with no-relay boundary (D28) |
| B4 | Cross-project hub + browser extension | Exclude (out of scope) | Dashboard already covers discovery (D18) |
| B5 | Note-app export integrations | Exclude (deferred) | Export policy still open (doc 06) |
| B6 | IDE / editor extension | Exclude (deferred) | Browser-first by decision (D07) |
| B7 | Scheduled routines / autonomous runs | Exclude (out of scope) | Not an interview; platform boundary |
| B8 | Swarms / cross-interview multiplexing | Exclude (deferred) | One conversation per interview (D02) |
| B9 | Per-preview version control / branch split | Exclude (out of scope) | Redundant with interview checkpoints (D16) |
| B10 | Per-interview localization | Exclude (deferred) | Cross-cutting, no stated need |
| B11 | Elaborate theming / skins | Exclude (out of scope) | Standard theme suffices (D07) |
| B12 | Blocking-only synchronous calls | Exclude (out of scope) | Contradicts persisted interactions (D10, D11) |
| B13 | Vim / rich copy / undo stacks | Exclude (deferred) | UX polish, not domain |
| B14 | SBOM / provenance / attestation | Exclude (deferred) | Packaging maturity concern (D32) |
| B15 | Formal lifecycle model checking | Exclude (deferred) | Lifecycle is deliberately simple (D15) |

## Status of this document

These are capture-stage recommendations, consistent with the pack's status
conventions (`README.md`). "Include (new)" and "Include (sharpening)" items are
proposed additions to product scope to confirm during the deeper dive; they are not
yet settled decisions on the order of D01–D32. "Exclude" items record a deliberate
rejection so the question is not silently reopened; "deferred" exclusions are future
decisions, not commitments. No application code, schema, or scope change is enacted by
this document.
