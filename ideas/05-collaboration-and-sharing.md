# Collaboration, invitations, and access

## Settled collaboration model

An interview supports a mob of participants. A/B in earlier examples did not imply a two-person limit.

- The owner controls sharing, admission, revocation, and creation of forks.
- Viewers read permitted content and follow updates.
- Contributors also edit and submit answers.
- Contributors do not need a facilitator's approval for each submission.
- One application service coordinates the native harness conversation; browsers do not independently attach as competing native-session writers.

The full action/role matrix still needs definition, especially closing an interview and modifying settled knowledge. Do not interpret contribution rights as permission to change credentials, workspace scope, or the harness's tool policy.

## Simple optimistic concurrency

The user explicitly prefers a simple version-like container rather than automatic merge or a dedicated conflict-resolution interface.

Proposed mechanism:

1. A write includes the version of the editable container the participant saw.
2. The backend atomically checks the expected version and applies the write only if current.
3. A successful write advances that version.
4. A stale write is not applied. Refresh to the current state and tell the participant that another change landed.
5. The human can reconsider and submit again.

The precise version granularity is open. Prefer a small, understandable solution before introducing per-field version vectors or collaborative text algorithms. Version counters for concurrency and SSE replay cursors serve different purposes even if both are ordered numbers.

Only one answer can be accepted for a given pending question revision. Repeating the same accepted request should return its result rather than create another answer. A different stale submission must not be automatically forwarded to the harness as a second answer.

Preserving unsubmitted local text for copying/resubmission is reasonable; merging it automatically is not required. The interview may already have advanced while someone was drafting, so a draft must not silently turn into a follow-up agent message.

Character-by-character shared editing is not a requirement. Shared drafts with versioned saves can meet the intended collaboration model.

## Minimal trust model

Do not build an account system or mandate an external identity provider. The application can admit an approved guest without claiming to have independently verified their real-world identity. Names entered by guests are display labels, not proof.

Users/deployments arrange connectivity and any stronger identity assurance externally. They may use a corporate network, private network, tunnel, proxy, or hosted service. Tailscale is an illustrative integration, not a required dependency.

The application still has to distinguish an owner capability from guest access, require approval, and enforce rights. Network reachability alone is not authorization to an interview. No viewer should be able to self-promote by calling a hidden endpoint.

Exact owner bootstrap, guest recognition, and browser credential transport/storage are open implementation details. Keep them minimal without exposing approval controls to guests.

## Invitation and admission policy

Settled intent:

1. The owner creates a link scoped to an interview with Read or Read/Write rights.
2. Every URL generation uses a fresh, cryptographically random token, even if the interview has not changed. Randomness, not just a unique sequence, is what resists guessing.
3. An unused invitation expires after approximately two hours without a successful first admission. The exact timer definition is still to be specified.
4. A guest follows the link and requests access. Before approval, expose only the minimum join information, not interview contents or its event stream.
5. The owner sees the guest connection and exact proposed rights, then approves, reduces rights, or rejects.
6. An approved participant association persists independently of the current connection.
7. The owner can revoke access immediately.

Link possession is an admission request, not immediate access. Whether one invitation can admit several guests or is consumed after one admission is open. New URL generation does not have a settled implication for existing links; define that explicitly rather than silently invalidating or retaining them.

The two-hour unused-invitation expiry does not delete an interview or erase an admitted participant's history. It does not mean an established connection has a two-hour maximum lifetime.

## Reconnect policy

The user selected a short reconnect grace period. Its duration remains open.

- Brief interruptions can reconnect without another owner approval.
- After the grace period, a guest must request approval again.
- Revocation takes effect immediately and must not be bypassed through the grace period.
- The grace period must not allow someone with only an invitation link to impersonate a previously approved connection.
- The logical guest connection may involve more than one HTTP request. Do not define each request as a new admission.

How to recognize browser restarts, multiple tabs, explicit departure, and a connection restored on another device is still design work. An SSE cursor is not an authentication/admission credential.

## Closed interviews and retained access

Once admitted, a guest can remain associated with the interview after it ends. Completed interview content is read-only, even for former contributors.

Returning after the reconnect grace period still requires owner approval, including for a closed interview. Consequently, retained association does not guarantee access while the owner is unavailable. This follows the selected reapproval policy; relaxing it would be a new decision.

Closed content and sharing administration are separate: the owner still needs to admit/revoke access without editing the completed discussion. Whether new guests may be invited after closure is not yet settled.

No automatic expiry of already-admitted historical interview content was chosen. Retention/deletion policy remains open.

## Fork isolation

A fork or composed-context interview is a new interview. It receives no source invitations, guest permissions, or approved connections. The owner creates new links and grants new rights. Existing guests do not gain access merely because their contributions appear in imported context.

## Enforcement and disclosure

Authorize reads, writes, snapshots, event replays, live subscriptions, and generated actions on the backend. Apply revocation and role changes to existing streams, not just new requests.

Read-only access prevents intentional answer submission, not disclosure. Source excerpts, internal architecture, raw tool output, and private drafts may be sensitive. Decide explicitly what each participant receives and filter before sending it.

Contribution access can steer the host's agent and indirectly affect local files/tools. Display that consequence during sharing. Existing harness approval policies remain active.

## Deployment examples, not product dependencies

- Same-machine or corporate/private-network access to one backend.
- An externally configured authenticated proxy or tunnel to the owner's service.
- An optional externally operated relay with an owner-side bridge.
- Static frontend hosting with a separately reachable backend.

Tailscale Serve can be an example of private connectivity with proxy identity hints; public exposure is not automatically equivalent. The core application does not implement these external networking services or promise an integration before validation.
