# Task execution and reminders requirements

English | [中文](task-status.zh.md)

## Summary

**Module PRD draft · [Parent WS-04](design-workspace.md#modules).** Designers identify requests, inspect results and return to the relevant conversation from either view. Keep the [three task states](design-workspace.md#tasks) separate from unread reminders.

## Table of contents

- [Task service](#service)
- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="service"></a>
## Task service

[AR-02](design-workspace.md#architecture-review) proposes that Tasks receives the explicitly confirmed objective, project ID and relative working path. It checks the binding with Projects before returning a stable task ID. Validate project consistency on conversation attachment. Creation and attachment never send messages automatically.

Tasks derives one view for Projects, Recently active and the current conversation using DSH execution records, outstanding requests and result IDs. Acknowledge specific results. DSH executes approvals and cancellations. Late progress cannot overwrite newer results. On disconnection preserve verifiable history, mark status pending synchronization and pause dependent creation or attachment. Reconcile before retrying.

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| TS-01 Start | A task becomes selectable after [explicit creation](project-sessions.md#creation). Show In progress only on execution start. Omit the running indicator before execution without adding a task state. | Creation never starts execution. Once started, locate the conversation and working path. Completion generates no knowledge from conversations automatically. |
| TS-02 Confirmation | Show the reason, origin, scope and available actions. Act only on live requests. Treat renewed confirmation as a new request. | Respond with the panel closed. Resolving elsewhere disables the old action. A new request cannot inherit the prior approval. |
| TS-03 Parallel conversations | Proposed aggregation prioritizes outstanding requests, then running work. Show Completed only when the entire task succeeds. | With A awaiting approval and B running, locate A. B finishing leaves the request intact. Resuming A after approval shows In progress. |
| TS-04 Completion | Track reading by result ID. Viewing a result clears its reminder. New results create new reminders. | Reading in recent activity clears the same notice in Projects. A late receipt for an earlier result cannot clear a newer one. |
| TS-05 Recovery | Retain interrupted, failed or uncertain outcomes and offer reconciliation or retry. Read execution records before resuming after a disconnect. | Reconnect after a disconnect. A success record yields one reminder. Missing evidence never produces a success notice and failure details remain available. |
| TS-06 Lost creation receipt | Disconnect after confirming creation. Retry the same action on recovery. | Return the original task when identifiable. Otherwise keep input, request manual reconciliation and never send the first message automatically. |
| TS-07 Consistency across views | Two conversations on one task produce results. Older progress and read receipts arrive later. | Projects, recent activity and conversation show the same latest result. Stale receipts never clear newer reminders or reopen resolved requests. |

<a id="ownership"></a>
## Data ownership and open questions

Tasks aggregate runs, interaction requests and result IDs across conversations. Lists consume one task state. Conversations retain execution details.

Parallel priority, presentation when every run fails or is cancelled, and unread restoration after host restart remain open. Check [session status retention](../../../packages/client/ui-session-status/README.md) before specifying persistence. Cross-device read sync is outside this draft.
