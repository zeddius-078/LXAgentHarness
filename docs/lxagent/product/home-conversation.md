# Home and conversation input requirements

English | [中文](home-conversation.zh.md)

## Summary

**Module PRD draft · [Parent WS-02](design-workspace.md#modules).** Designers prepare a task on [Home](design-workspace.md#window), start it under a project and working path, or continue an existing conversation.

## Table of contents

- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| IN-01 Home draft | Show the background, prompt, three shortcuts and input. Proposed shortcuts and suggestions insert editable content while preserving input. | Select a shortcut with text present. The text remains, execution has not started and no resume section appears. |
| IN-02 Task selection | Allow drafting first. Show the project, task and working path before sending. If missing, offer [task selection or explicit creation](project-sessions.md#creation). | Attempting to send a first message or using shortcuts never creates a task. Cancellation retains the draft. Invalid paths block sending without switching projects. |
| IN-03 Files and citations | List selected files and [panel citations](conversation-panel.md#search) individually. Check readability, source versions and sharing scope before sending. | Removing one item preserves the others. Identify missing files or revoked citations and allow removal or reselection without silent transmission. |
| IN-04 Submission and recovery | Lock the submission while pending. Open the destination conversation on receipt. Keep an editable draft on definite failure and check history if delivery is uncertain. | Repeated clicks yield one submission. A disconnect prompts reconciliation. An existing message prevents resending on recovery. |
| IN-05 Execution continuity | The [custom conversation](window-navigation.md#custom-ui) retains DSH submission, streaming, attachments, tool results and history. | Compare message order, attachments, tool results and termination reasons for the same session. Reconnection preserves logged content without rerunning completed tools. |
| IN-06 Cancellation | Show a pending stop request until actual execution results arrive. | Requesting cancellation cannot establish rollback. Existing writes remain traceable. Prompt for reconciliation on uncertainty. |
| IN-07 Approval takeover | Keep the draft during approval. Bind decisions to conversation and request. | Another conversation cannot respond. Restore input on approval, refusal or expiry. Reject expired actions. |

<a id="ownership"></a>
## Data ownership and open questions

The composer keeps text, files and citations separately for Home and each conversation. Submission fixes the project, task path and destination so receipts follow the original target across view changes. [Tasks](task-status.md) owns results.

The three shortcut scenarios, insertion behavior and draft retention across restarts remain open.
