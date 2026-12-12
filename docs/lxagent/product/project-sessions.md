# Projects and conversation folders requirements

English | [中文](project-sessions.zh.md)

## Summary

**Module PRD draft · [Parent WS-03](design-workspace.md#modules).** Designers organize conversations under a local project directory and return to the same record through [Projects or Recently active](design-workspace.md#tasks).

## Table of contents

- [Projects, tasks and conversations](#model)
- [Task creation and selection](#creation)
- [DSH capabilities and directory constraints](#dsh)
- [Project service](#service)
- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="model"></a>
## Projects, tasks and conversations

**Proposed model.** A project defines scope, a task states an objective and a conversation holds dialogue and execution history. Folders control sidebar placement. Tasks can share [knowledge assets](project-knowledge.md#model). These identifiers describe product relationships without prescribing database tables or changing the DSH session format.

| Object | Ownership and count | Minimum data and constraints |
|---|---|---|
| Project | One project can have many tasks, folders and local bindings. | Stable `projectId`, name, goal and owner. Check the source repository and project ID before linking AgentKnowledge. Never merge matching names across repositories automatically. |
| Local binding | One project can have bindings on multiple devices or Git worktrees. Each binding belongs to one project. | Map `bindingId`, `projectId`, DSH `workspaceId` and root locally. Resolve paths on the device. Select one binding per execution. |
| Task | One project per task, zero or more conversations per task. | `taskId`, `projectId`, objective and relative working path. Use `.` for the root. Tasks may share a path. [WS-04](task-status.md) owns execution state. |
| Conversation | Each new work conversation belongs to one task. Conversations for one task may occupy different folders. | Locate by DSH instance and `sessionId` locally. Link `taskId` and `bindingId` from the same project. Derive the project from the task. DSH keeps messages and history. |
| Conversation folder | One project per folder. A folder may mix conversations from multiple tasks. Each conversation has at most one folder. | Store `folderId`, `projectId`, name and membership locally. Unassigned conversations appear at the project root. Folders confer no working path or knowledge access. |
| Knowledge link | Tasks and project knowledge entries have a many-to-many relationship. | [WS-07](project-knowledge.md#model) owns purpose and version references. Record each actual citation separately. Moving, pinning or removing a group leaves evidence intact. |

<a id="creation"></a>
## Task creation and selection

**Confirmed.** Users must explicitly initiate and confirm task creation. New conversations, first messages, shortcuts and agent suggestions cannot create tasks on their behalf. Creation and execution are separate actions.

| Entry | Proposed interaction | Data changes |
|---|---|---|
| New task | Choose New task from the project or composer, supply a goal, verify project and relative working path and select Create task. | Create and select one task after validation. Cancellation or validation failure preserves the draft and creates nothing. Creation sends no message and starts no execution. |
| New conversation | The root or folder supplies only project and grouping. Allow drafting first. Before sending, select an existing task or complete explicit creation. | With no selection, retain the draft and prompt for a task. Never create one automatically. Reuse the existing ID and path when adding a conversation to an existing task. |
| Resume | Keep the linked task. Allow users to read unlinked history before selecting or creating a task to continue. | Never infer ownership from titles, paths, folders or time. Keep the sidebar free of a task level. |

Selecting a task sets the execution context only. Even when conversations share a task, users must separately select the sources for [WS-07 capture](project-knowledge.md#capture).

In Device alerts, task T1 “Redesign the alert list” uses `tasks/alarm-review`. File S1 “Check standards” under Research and S2 “Review board” under Review. S3 for T2 “Check alert icons” can also sit under Review. Moving S1 leaves T1 with S1 and S2 only. S3 does not inherit T1’s citations or handoffs. See the [evidence example](project-knowledge.md#example).

<a id="dsh"></a>
## DSH capabilities and directory constraints

| DSH behavior from source and documentation | Workspace proposal |
|---|---|
| [Workspace](../../../packages/workspace/workspace/README.md) registers conversations by directory. Re-adding a removed directory creates a new ID. [Workspace views](../../../packages/client/ui-workspace/README.md) provide pins, grouped and flat lists and trees based on directory ancestry. | Reuse lists and pins. Keep project identity separate from Workspace. Store conversation folders separately to avoid registering logical groups as subdirectories. |
| [Session creation](../../../packages/api/session-controller/src/commands.ts) accepts either `workspaceId` or `cwd`. [Attachment](../../../packages/workspace/workspace/src/entity.ts) requires the resolved initial header directory to equal the Workspace directory. | Create through the project root Workspace and then set the authorized task directory. A session created directly in a subdirectory cannot join the root Workspace on that basis. |
| [Working directory](../../../packages/session/working-directory/README.md) records changes and may recover to the original directory when the current one disappears. Existing processes keep their own directories. | Check the actual directory before first execution and resumption. Pause dependent operations on missing, out-of-scope or mismatched paths. Switching directories cannot relocate existing processes. |
| [Todos](../../../packages/todo/tool-todo/README.md) belong to a session, [jobs](../../../packages/jobs/jobs/README.md) have an owning agent and [team boards](../../../packages/team/agent-team/README.md) coordinate subagents. | Give business tasks their own identity across conversations and link relevant execution records. Checking off a todo or finishing one job cannot establish task completion. |

**Recovery.** If attachment or directory selection fails after creation, keep the returned session ID for reconciliation and repair the association before sending. When roots move, create or match a local binding and retain the original binding and history on old conversations. If resumption is unsafe, start a new conversation for the same task and select a handoff. Never rewrite headers or inherit permissions by directory name.


<a id="service"></a>
## Project service

[AR-02](design-workspace.md#architecture-review) proposes one service for registration, device binding selection, relative path resolution, folder creation and conversation moves. Inputs include project ID, local binding, user selection and relative target. Return verified project scope and updated grouping for task selection, conversation lists and knowledge management.

Projects owns display grouping and device bindings. Tasks owns business associations between tasks and conversations. Check project membership and destination before moving. Reject cross-project moves. Switching worktrees preserves prior bindings without silently adopting a namesake directory. When a project is unavailable, allow permitted local history and block new operations that depend on the invalid path.

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| PS-01 Add a project | Choose or enter a directory and check access before binding. Reusing a bound directory should focus its existing project. | Use both methods for the same directory and find one project. Distinguish namesakes at different locations. Access denial preserves the prior selection. |
| PS-02 Create and collapse | Start conversations at the root or inside a folder. Creating, renaming or collapsing a folder keeps the conversation open. | Create one conversation at the root and one in each of two folders. Collapse one folder and then the project. Reopen the project with that folder still collapsed. |
| PS-03 Move and pin | Change only the folder reference. Reject removed or foreign destinations and refresh available choices. | Pin, move, switch to recent activity, return and unpin. Find one entry at the destination with draft, path, unread state and activity time intact. |
| PS-04 Remove a folder | Propose showing the affected count before returning conversations to the root on confirmation. Preserve grouping and offer retry on save failure. | Cancel, simulate a failed save and then confirm successfully. The first two preserve the tree. The last leaves every affected conversation accessible at the root with project files unchanged. |
| PS-05 Missing root | Keep the project and conversation index, pause dependent operations and offer [rebinding](local-migration.md#acceptance). | After rebinding a moved root, the project ID, conversation associations and relative task paths match the originals. |
| PS-06 Tasks and groups | Continue one task across folders and mix tasks in one folder. | Move and remove groups in the T1 and T2 example. Conversations, evidence and unread state per task stay intact. |
| PS-07 Directory check | Start a subdirectory task and simulate attachment failure, loss of the subdirectory and rebinding. | No task operation runs at the root before verification. Retry avoids duplicate sessions and preserves original headers. |
| PS-08 Legacy conversations | Open two unlinked conversations with matching names and paths. | Viewing never merges them. An explicit choice links only the selected conversation. |
| PS-09 Explicit creation | Draft a first message from Home, a project and a folder. Try sending, cancel creation, then explicitly create a task. | Before confirmation, the task count and draft remain intact. Confirmation adds exactly one task without execution. Reusing it for another conversation adds no task. |
| PS-10 Project isolation | Use namesake directories and conversations. Switch projects before a move completes and disconnect the original root. | The result updates its original project only. Current selection, task and knowledge scope stay intact. A missing root never triggers cross-project fallback. |

<a id="ownership"></a>
## Data ownership and open questions

Project management owns IDs and local root bindings. Grouping relates project, folder and conversation IDs. Views own expansion, pins and selection. [Tasks](task-status.md) supplies execution results.

The proposal limits folders to one level and moves to one project. Review entry points for task creation and legacy linking, duplicate names and manual ordering. Verify directory selection and checks before first execution.
