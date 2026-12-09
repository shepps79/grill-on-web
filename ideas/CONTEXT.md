# grill-on-web context

A shared vocabulary for visual, collaborative interviews that help people examine and settle a design. This glossary describes the domain, not its implementation.

## Language

### Interviews and exploration

**Interview**:
A bounded exploration of an opening topic, idea, or question, together with its questions, answers, evidence, and decisions.
_Avoid_: Using session interchangeably with interview.

**Opening statement**:
The topic, question, or idea that establishes an interview's purpose and scope.

**Question**:
An explicit request for a human decision, explanation, or direction during an interview.

**Answer**:
A participant's submitted response to a question, including any selections and qualifications.

**Draft answer**:
An unsubmitted response that participants can edit but that has not advanced the agent conversation.

**Decision tree**:
The navigable view of an interview's questions, answers, and exploratory branches. Shared dependencies and combined contexts can make the underlying relationships richer than a strict tree.

**Side-quest**:
A bounded subsidiary investigation opened to resolve uncertainty relevant to a parent question or decision.
_Avoid_: Treating every unselected option as an investigated side-quest.

**Checkpoint**:
A recorded historical state of an interview from which its understanding can be inspected or reused.

**Fork**:
A new interview that starts with selected context from a checkpoint in another interview and may have a different opening statement.

**Context composition**:
The creation of a new interview using selected context from multiple source interviews at identified checkpoints.
_Avoid_: Assuming this means an automatic conflict-free merge.

### Knowledge

**Knowledge ledger**:
The visible collection of claims, decisions, assumptions, and unresolved questions accumulated during an interview.
_Avoid_: Treating a fact cache as an unquestionable source of truth.

**Claim**:
A statement about the system or its environment whose support and scope can be inspected.

**Evidence**:
An identifiable source used to support or challenge a claim or decision.

**Assumption**:
A statement provisionally used for reasoning without sufficient confirmation.

**Decision**:
An explicit choice adopted for a stated scope, with its answer, rationale, and relevant evidence.
_Avoid_: Calling every agreed choice a verified fact.

**Settled**:
The current accepted standing of an item within an interview, not a promise that it is permanently correct.

**Provenance**:
The origin and supporting history of an item, including source interviews and checkpoints when context is reused.

### People and access

**Participant**:
A person taking part in an interview, including its owner and admitted guests. An interview can have many participants.

**Owner**:
The participant who controls admission, sharing rights, revocation, and creation of forks from the interview.

**Viewer**:
A participant allowed to read the interview content made available to them and follow updates, but not change or submit it.

**Contributor**:
A participant allowed to edit and submit answers as well as view the interview.
_Avoid_: Assuming contribution rights include administration or tool-policy changes.

**Invitation**:
An owner-issued link that permits a guest to request admission with specified rights.
_Avoid_: Treating possession of the link as immediate approval.

**Approved connection**:
An admitted guest's current access to an interview, including continuity across brief interruptions within a reconnect grace period.

### Harness context

**Harness conversation**:
The native agent conversation that owns model context, tool execution, and the harness's transcript.
_Avoid_: Treating it as identical to the application interview.

**Workspace**:
The approved project location and associated context in which the harness examines the system.
