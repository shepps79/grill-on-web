# Interviews, exploration, and knowledge

## Interview lifecycle

The settled lifecycle is:

```text
Created -> In progress -> Closed
```

A closed interview is read-only, including for participants who previously had contribution rights. Explore a closed interview by forking rather than silently returning it to an editable state.

Browser presence, harness activity, and pending questions are separate operational states. A disconnected viewer or an idle harness does not create a new interview lifecycle state or close the interview.

The exact permissions for starting/closing an interview and handling in-flight work at closure remain open.

## Decision-tree view

The user must be able to see the decision tree, inspect answers, navigate evidence, and act from the view rather than search a transcript.

Answers belong to their questions, including internal nodes that later acquire children. The phrase "answers on the leaves" describes a useful presentation but must not restrict the data model to leaf-only answers.

The view needs to distinguish active, answered, deferred, reopened, and closed-off exploration. Exact stored status values remain open. The underlying relationships may form a dependency graph: two branches can use the same finding, and composed context has multiple sources. Present a navigable tree-like experience without duplicating or corrupting those relationships.

## Side-quests

A side-quest is a bounded investigation tied to a parent uncertainty. Examples include checking an existing contract, investigating whether a component needs a change, or examining a retry scenario before settling a rule.

Retain:

- The parent question/decision and the uncertainty that triggered the investigation.
- Findings and supporting evidence.
- The disposition and its rationale.
- Effects on the parent and dependent decisions.

Possible outcomes include adopting a direction, ruling it out, reusing an existing mechanism, excluding an improvement from scope, or deferring unresolved work. These are semantic distinctions, not a finalized enum.

Eliminating work is a useful result. An unselected option is not automatically an investigated side-quest. Culling removes a branch from active consideration, not from history.

## Knowledge ledger

The user's "fact list/cache" is an authoritative application record of current understanding, not an infallible cache of truth. It contains distinct kinds of statement:

- Evidence-supported claims about a system.
- Decisions for a stated scope.
- Assumptions used provisionally.
- Unresolved questions and challenges.

Show support, rationale, provenance, current standing, and affected questions. "Settled" means accepted in this interview at present. It does not promote an assumption to observed fact.

Users can remove an item from active context, challenge it, revisit it, or replace it. Preserve prior revisions and who made the change. Do not hard-delete the evidence of an earlier mistake just because the active understanding changes.

The exact agent-visible context policy for challenged or superseded items needs design. The essential requirement is not to silently keep presenting them as settled truth.

## Reopening decisions

Within an in-progress interview, a user can reopen from either the decision-tree view or the ledger. Reopening should preserve the earlier answer and rationale, state the new concern, and identify dependent decisions that may now need review.

Do not automatically erase every dependent decision. Humans resolve the implications. Do not silently regenerate a final specification from revised understanding without an explicit workflow.

Within a closed interview, the corresponding action creates a new fork at the selected checkpoint. The source remains read-only.

## Historical forks

An owner can fork at any recorded historical checkpoint, including while an interview is in progress. The new interview has:

- Its own identity, opening statement, lifecycle, and participation rules.
- Source interview and exact source-checkpoint provenance.
- Selected settled context as of that checkpoint, not the source's later state.
- Its own editable understanding and subsequent questions.

A context fork is not automatically a native harness-session fork. Native harness forking differs by integration; a new conversation seeded with selected context may be the portable path. The deeper design must decide the actual strategy without claiming universal native session portability.

## New scope, same foundation

A general interview about building a system can seed a separate interview about adding telemetry. Carry useful prior understanding; do not force the new interview to continue the old question set.

Inherited items must be independently challengeable in the new interview. Changing them must not rewrite their source. Preserve provenance and scope so a source-specific decision is not mistaken for a universal fact.

## Context composition from multiple interviews

The dashboard must let an owner select several interviews/checkpoints and bring their useful context into a new interview. This is required product scope, not an optional future merge feature.

Composition should expose conflicting statements and let humans settle them. Do not automatically choose the latest timestamp or overwrite one source with another. Exact import selection, deduplication, and conflict presentation are open.

The source interviews remain unchanged. Permissions and invitations never travel across a fork or composed context. The new interview needs new links and permissions.

## Dashboard and harness entry

The dashboard needs discovery of interviews, lifecycle/state visibility, historical navigation, and fork/context-composition actions. A slash-command route must make this available in harness-started mode as well.

`/grill-on-web` is settled. A dashboard action such as `/grill-on-web dashboard` is only a proposed syntax until checked against harness command conventions.
