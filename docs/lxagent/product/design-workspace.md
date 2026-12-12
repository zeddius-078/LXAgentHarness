# Design workspace requirements

English | [中文](design-workspace.zh.md)

## Summary

**Product baseline v0.11 · 2026-12-13.** This reference defines the target experience for designers working across Pixso, code and local project knowledge with agents. It covers general tasks as well. These requirements guide design review. For shipped behavior, see the implementation references below.

The project's product designer personally creates the high-fidelity designs. Agents may document information architecture, interaction rules and wireframes. Graphics, colors, dimensions, motion and status symbols in wireframes are placeholders. Implementation follows the designer’s high-fidelity designs and component specifications.

## Table of contents

- [Module requirements](#modules)
- [Architecture review](#architecture-review)
- [Window and navigation](#window)
- [Settings mode and planned modules](#settings)
- [Projects, tasks and conversations](#tasks)
- [Knowledge and tools](#knowledge)
- [Local data and migration](#migration)
- [Implementation options and review](#review)

<a id="modules"></a>
## Module requirements

This is the workspace product requirements document (PRD). Parent IDs link to baseline sections, module names to drafts and scenario prefixes to acceptance criteria. Additional interactions and failure handling are proposals for review. Open questions remain undecided. Coverage describes requirements only and does not imply delivery.

| Parent | Module PRD | Review scope | Acceptance |
|---|---|---|---|
| [WS-01](#window) | [Window, navigation and design system](window-navigation.md) | Single main area, tool registration and view state | [UI](window-navigation.md#acceptance) |
| [WS-02](#window) | [Home and conversation input](home-conversation.md) | Shortcuts, files, citations, submission and recovery | [IN](home-conversation.md#acceptance) |
| [WS-03](#tasks) | [Projects and conversation folders](project-sessions.md) | Project binding, folders, recent activity and pins | [PS](project-sessions.md#acceptance) |
| [WS-04](#tasks) | [Task execution and reminders](task-status.md) | Parallel conversations, confirmation, completion and unread results | [TS](task-status.md#acceptance) |
| [WS-05](#window) | [Conversation panel](conversation-panel.md) | Single tabbed pane, summary and knowledge search | [RP](conversation-panel.md#acceptance) |
| [WS-06](#settings) | [Settings mode](settings-mode.md) | Navigation replacement, return to app and deferred items | [ST](settings-mode.md#acceptance) |
| [WS-07](#knowledge) | [Project knowledge management](project-knowledge.md) | Registration, review, publication and withdrawal across four collections | [KB](project-knowledge.md#acceptance) |
| [WS-08](#knowledge) | [MCP connectors and Pixso collaboration](mcp-connectors.md) | Authorization, tool calls and read/write checks | [MC](mcp-connectors.md#acceptance) |
| [WS-09](#migration) | [Local data and migration across devices](local-migration.md) | Sharing scope, rebinding and offline recovery | [LM](local-migration.md#acceptance) |

<a id="architecture-review"></a>
## Architecture review

**Proposal.** Preserve DSH agent execution while allowing independent replacement of all workspace pages and visual components. Product, design and engineering review the following choices. Track requirements approval, technical validation and delivery separately in [project progress](../project/progress.md).

| ID and user objective | Recommendation and trade-off | Review evidence |
|---|---|---|
| AR-01 Continue work across interfaces | Compose a custom window, navigation, conversations and tools in the DSH client. Retain execution, tools, authorization and history. Adapt existing interaction paths to avoid a second execution loop or reliance on overriding current UI styles. | [UI selection and rollback](window-navigation.md#custom-ui) · [IN-05 to IN-07](home-conversation.md#acceptance) |
| AR-02 Keep a task consistent across pages | Start with three independent services for projects, tasks and knowledge in one local host. Each owns its records and collaborates through explicit operations. Fewer processes simplify installation and maintenance at the cost of shared host failure risk. | [Projects PS-10](project-sessions.md#acceptance) · [Tasks TS-06 to TS-07](task-status.md#acceptance) · [Knowledge KB-15 to KB-16](project-knowledge.md#acceptance) |
| AR-03 Preserve outcomes through visual changes | The design system owns tokens, variants and interaction states. Pages translate business data into display values and route actions to their single owner. Individual controls can be replaced at the cost of maintaining revision mappings. | [Component responsibilities](window-navigation.md#components) · [UI-04 to UI-08](window-navigation.md#acceptance) |

### Joint acceptance

Use a fictional alarm project. Compare history and execution results for the same session in DSH and the custom interface. Verify workspace-specific tasks, folders and knowledge links in the custom interface. Record app and design revisions, session and task IDs, before and after records and failures.

1. Explicitly create a task and submit one request. Switch pages during streaming and visit settings during approval. The request remains actionable and neither replies nor tool execution duplicate.
2. Put two conversations for the task in different folders. Disconnect knowledge access. Both histories remain readable and independent actions remain available. Block submissions with invalid citations.
3. Restore service, select one conversation and specify a relative output path. Switch themes, preview, save and inspect sources. Exclude unselected conversations from input and unregistered drafts from official search.
4. Remove custom UI configuration in isolation. Verify original DSH history, then restore the custom configuration and check project, task and knowledge links. Stop rollout on cross-project disclosure, duplicate writes, missing authorization or unreadable history.

<a id="window"></a>
## Window and navigation

The left sidebar indexes pages, projects and conversations. The center shows one page at a time. The window has no top-level tab strip, bottom workspace or status bar. Tabs in the right conversation panel share a single content area. The panel disallows internal splits and additional windows.

| Region | Required behavior |
|---|---|
| Window menu | Keep File, Edit, View and Help, plus native minimize, maximize or restore, and close controls where applicable. Omit breadcrumbs, project selectors, search boxes and history buttons from this bar. |
| Sidebar header | Show the product logo and brand name. Allow the entire sidebar to collapse and reopen. |
| Tools below the brand | List Project knowledge first and MCP connectors second. Each opens a dedicated main page. Further tools can register entries here without changing project navigation. |
| Project list below tools | Select a local folder or enter a path to add a project. Switch between Projects and Recently active, pin conversations and [manage conversation folders](#tasks). |
| Sidebar footer | Keep the account and settings reachable while the project list scrolls. |
| Home | With no conversation selected, center a background illustration, the prompt “Which design would you like to work on today?”, three shortcuts and a task input with suggestions and an attachment picker. Omit the resume section. |
| Conversation | Show the active conversation and its input. Put the right panel toggle inside the main work area. Keep actions that need a response visible in the conversation even when the panel is closed. |

Ordinary tool pages replace only the main content. Returning to a conversation restores its draft and context. The only splitter sits between the central conversation and the [right panel](conversation-panel.md#open) to adjust their widths. The first release offers two tabs, Project summary and Knowledge search. Both use the current project’s access scope.

<a id="settings"></a>
## Settings mode and planned modules

Selecting Settings in the sidebar footer replaces the entire app sidebar with settings navigation and the central workspace with the selected settings page in the same window. Hide the conversation panel. Keep the window menu and native window controls. Open no dialog or new tab. Switching categories changes only the central content.

Keep Back to app at the upper left of settings navigation. Restore the conversation, draft, reading position and previous sidebar state on return. From a tool page, return to the selected conversation. Fall back to Home if no conversation can be restored. Entering settings must neither interrupt background work nor mark results as read.

The first review covers entry, category changes and return. The 16 modules highlighted in the reference images are deferred. Sections may be empty. Omit forms and save buttons until their actions work.

| Group | Planned modules |
|---|---|
| App | General, appearance, notifications, personalization, keyboard shortcuts |
| Data and privacy | Import, archived chats, device storage, data management |
| Integrations | Plugins, browser |
| Coding | Hooks, connections, code review, Git, worktrees |

Archived chats belong to conversation management and add no task state. The scope of Connections remains open. The dedicated MCP connectors page owns server registration and authorization. Code review in settings reserves a place for preferences. Review actions are in the panel backlog.

<a id="tasks"></a>
## Projects, tasks and conversations

A local binding determines the project root. **Only explicit user confirmation of Create task creates a task.** Opening a conversation, sending a first message and using shortcuts never create tasks. Each task belongs to one project and has a relative working path verified before execution. Its conversations retain separate drafts, citations and execution histories. See [WS-03 task creation and selection](project-sessions.md#creation).

### Conversation folders

The Projects view uses the project directory as its root. A project can list conversations directly alongside folders containing other conversations. Tasks do not require a separate level. Use distinct icons for projects, folders and conversations. Projects and folders expand and collapse independently.

- Project “Device alerts”
  - Conversation folder “List redesign”
    - Conversation “Check filter criteria”
    - Conversation “Verify bulk actions”
  - Conversation “Organize alert levels”

Conversation folders organize the sidebar. The first release proposes one level of folders within each project. Users can create, rename and remove folders. They can start conversations at the project root or inside a folder and move existing conversations between folders or back to the root. Before removing a nonempty folder, show how many conversations will return to the project root. Move them on confirmation and leave everything unchanged on cancellation.

Organizing conversations changes only grouping. It never creates, moves or deletes directories or files on disk. Preserve conversation identity, project, task, working path, draft and history. Exclude folder names from path resolution. The first release excludes moves across projects.

Recently active orders the same conversations by activity and identifies their project. Pinning affects display order only. Unpinning reveals the current grouping. Switching views preserves the selected conversation, pins and expansion state of projects and folders. Moving a conversation leaves its activity time and unread notice intact.

### Task status

| Task state | What the designer sees |
|---|---|
| In progress | Work is underway. Opening the task shows current activity. |
| Awaiting confirmation | An answer, authorization, missing input or renewed confirmation is required. Show the reason and the action that resumes work. |
| Completed | Indicate an unread result until the user views it, then clear the reminder and return the row to normal. The gray dot is a wireframe example only. |

Completion and unread status are independent. Reading a result in either view clears the same reminder. A view switch alone does not acknowledge it. Drafts, pins and visibility do not add task states. Preserve failure details in the execution record. A failed run alone cannot establish successful completion.

<a id="knowledge"></a>
## Knowledge and tools

The dedicated project knowledge page manages four collections per project. Knowledge search in the conversation panel provides source filters, results and original text. See [WS-07 interface](project-knowledge.md#interface). Record project, ID, source, version, owner and access scope for each item. Link tasks as needed.

**Generating knowledge from conversations requires the user to select source conversations, specify the destination and initiate generation.** Never process all conversations automatically. Task completion, handoffs and ordinary searches do not trigger generation. Generated drafts go through separate registration, review and publication steps. See [WS-07 selected conversation capture](project-knowledge.md#capture).

[Skills and Agent Memory](project-knowledge.md#reuse) follow separate paths. Skills capture reusable procedures that users activate per project after review. Agent Memory records evidence-backed decisions for scoped recall after confirmation. Each can be withdrawn independently. Handoffs never become long-term memory automatically. See [runtime reuse](../architecture/README.md#reuse).

| Collection | Examples and ownership |
|---|---|
| Design assets | Pixso files, boards, components, tokens, icon libraries and interactive HTML prototypes. Keep editable source references distinct from versioned review snapshots. |
| Design knowledge | Requirements, design standards, project management methods and validation reports. Cite the original document with the page, section, line or node. Mark outdated or withdrawn sources. |
| Skills and toolsets | Record reusable procedures and tools such as PixsoDesignMCP, grid icons, 2.5D drawing, UIHarness and Qt layout generation. Track required runtime, compatible version, inputs, outputs and permissions. |
| Agent Memory | Keep project decisions with scope, supporting evidence and review status. Agents may propose drafts. Recall confirmed decisions from the approved version and retain the publication reference when shared through Git. |

The MCP connectors page manages connections, authorization and availability. The tool catalog records what a tool does. Reference its connector by ID so several tools can share a connection. Limit Pixso reads to the requested selection or resource. Check the active document, page and authorized target before writing.

<a id="migration"></a>
## Local data and migration

Use stable project and task IDs. Store project paths relative to the registered root, for example `tasks/alarm-review` and `prototypes/filter/index.html`. Bind external libraries and tool installations by ID to a local root on each machine. Keep machine paths, credentials and caches out of shared manifests. Preserve external document and node IDs.

On another computer, bind the project root, reconnect external sources and rebuild local indexes. Flag missing or out-of-scope paths for relinking before execution. Keep original files and personal conversations local by default. Sharing a project or sending excerpts to a remote model requires a separate data scope.

<a id="review"></a>
## Implementation options and review

The following mappings are candidates for technical review. Keep business state with one owner. Views consume that state and send actions back to the owner.

| Responsibility | Existing foundation and design question |
|---|---|
| Navigation | Reuse [sidebar contributions](../../../packages/client/ui-sidebar/README.md) and [main panel selection](../../../packages/client/ui-layout/README.md). Define how new tools register their page and entry together. |
| Conversation grouping | Store local folders with stable IDs per project. Associate each conversation ID with at most one folder ID in its project. Show unassigned conversations at the project root. Projects, Recently active and pins share conversation records. |
| Tasks and reminders | Map [workspace records](../../../packages/workspace/workspace/README.md) and [session status](../../../packages/client/ui-session-status/README.md) to stable tasks. Define how parallel conversations, interruption and restart affect status and unread reminders. |
| Settings | Evaluate reusing [settings section registration](../../../packages/client/ui-settings-general/README.md) while replacing modal presentation with in-window settings mode. |
| Conversation tools | Reuse the DSH panel and session binding. Review the first release against the [draft panel requirements](conversation-panel.md). |
| Local knowledge | Evaluate [MCP clients and management](../../../packages/mcp/README.md) for AgentKnowledge and Pixso. Verify source access, offline behavior and write receipts independently. |

During review, start conversations at the project root and inside a folder. Pin one, move it between folders, switch to Recently active, return and unpin it. Check that it appears only at the new location with the same working path and draft. Cancel and then confirm removal of a nonempty folder. Check that conversation count, history and disk contents remain intact.

Continue with answering a request, reading a completion notice, reviewing sources and reopening the project under another root. Include empty, disconnected and permission-denied cases.

Review a device alert list redesign. Register the project and explicitly create a task in PS. Start a conversation in IN, cite a KB standard through RP, check the Pixso target in MC and follow authorization and completion in TS. Visit ST and return without losing work. Verify that completion added no knowledge entry, then select a conversation and destination in KB to generate a draft. On a second device use LM to verify shared material and local permissions. Personal conversations stay outside the manifest.
