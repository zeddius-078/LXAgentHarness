---
description: "How the proposed workspace reuses DSH, owns business data, isolates conversations and knowledge, and verifies design choices."
---

# Design workspace architecture proposal

English | [中文](README.zh.md)

## Summary

Compose the workspace on the [DSH plugin architecture](../../architecture.md) while retaining session, execution and storage mechanisms. The [product baseline](../product/design-workspace.md) defines the experience. This proposal assigns responsibilities without introducing a session format or promising unverified APIs.

## Table of contents

- [Client and host responsibilities](#client-host)
- [Capabilities and data ownership](#ownership)
- [Operation order](#flows)
- [Skill and memory capture and reuse](#reuse)
- [Verification and rollback](#verification)

<a id="client-host"></a>
## Client and host responsibilities

See the [baseline architecture review](../product/design-workspace.md#architecture-review). Keep DSH host and client communication and compose custom client plugins under separate configuration. Retain the original entry for rollback and compare session compatibility using isolated samples at the same revision.

| Layer | Existing foundation and proposed adaptation |
|---|---|
| DSH host | [Session commands](../../../packages/api/session-controller/src/commands.ts) cover creation, submission, attachments and cancellation. Keep the agent loop, model and tool execution, session log and authorization. Never replace the log with a second client history. |
| Local business services | Organize [Projects](../product/project-sessions.md#service), [Tasks](../product/task-status.md#service) and [Knowledge](../product/project-knowledge.md#service) as Cordis plugins in the host. Identify the definition, provider and consumers of each service. Collaborate through public operations without writing another service’s storage. Consider separate processes only with evidence of performance, isolation or sharing needs. |
| Client data and actions | Follow the [Web client layers](../../subsystems/web-client.md). The host provides typed queries, mutations and events. Client models maintain refreshable copies. Address operations by target and reuse the operation ID on retry. Reconcile snapshots and outcomes before resuming updates after reconnection. |
| Pages and components | Evaluate replacing pages through [slots](../../subsystems/slots.md) and the [renderer](../../../packages/client/ui-renderer/README.md). Preserve bindings for [conversation assembly](../../../packages/client/ui-conversation/README.md) and [approval takeover](../../../packages/client/ui-approval/README.md). Page adapters supply display data. Visual components emit actions without access to runtime context. |

Verify history first, followed by submission and cancellation, tools and approval, the three business services and the complete window. Enable one interaction path at each switch. When a view owns subscriptions, determine which bindings can be preserved separately and record gaps in the owning PRD. Retain the original entry until equivalence is demonstrated.

<a id="ownership"></a>
## Capabilities and data ownership

| Area | Existing foundation | Custom responsibilities |
|---|---|---|
| Window and settings · WS-01, 06 | [Layout](../../../packages/client/ui-layout/README.md), [sidebar](../../../packages/client/ui-sidebar/README.md) and [settings sections](../../../packages/client/ui-settings-general/README.md) | The window owns current page, return target and sidebar sizing. Settings replaces navigation and main content. Components emit actions and present state through the [design system](../design-system/README.md). |
| Projects and sessions · WS-02, 03 | [Workspace](../../../packages/workspace/workspace/README.md), [session creation](../../../packages/api/session-controller/src/commands.ts) and [working directory](../../../packages/session/working-directory/README.md) | Project management owns stable IDs, device bindings and grouping. DSH owns session records and the composer owns drafts. Pins and recent views read the same records. |
| Tasks and reminders · WS-04 | [Session status](../../../packages/client/ui-session-status/README.md) | Tasks own explicit creation, relative paths, conversation links and result acknowledgements. Aggregate execution facts under [status rules](../product/task-status.md). One finished job cannot establish task completion. |
| Knowledge and connections · WS-05, 07, 08 | [Right sidebar](../../../packages/client/ui-sidebar-right/README.md) and [MCP](../../../packages/mcp/README.md) | Connectors own availability and authorization. Knowledge owns entries, versions, task links and reviews. DSH messages own actual citations. The panel queries and cites. Management owns generation, registration and publication. |
| Local data and transfer · WS-09 | [Storage packages](../../../packages/storage/README.md) and local bindings | Separate shared manifests, personal grouping and rebuildable indexes under [migration rules](../product/local-migration.md). Keep device paths and credentials local. |

<a id="flows"></a>
## Operation order

1. **Start work.** Resolve the project binding and relative working path after explicit creation or task selection. Create or resume under [WS-03 directory constraints](../product/project-sessions.md#dsh) and verify the actual directory before sending. Retain drafts and known session IDs on failure. Reconcile before retrying.
2. **Search and cite.** Identify project, conversation and request. Restrict sources before searching and checking versions. Discard stale responses after switching conversations. Add citations to drafts only and recheck permission on send. Session records must reconstruct model-visible material.
3. **Capture selected conversations.** List candidate metadata only under [WS-07](../product/project-knowledge.md#capture). Read within the selected scope after confirmation of conversations, message cutoffs and relative output path. Record preview, save, registration, review and publication separately. Keep ordinary session logs and unregistered drafts outside knowledge indexes.

<a id="reuse"></a>
## Skill and memory capture and reuse

[WS-07](../product/project-knowledge.md#reuse) defines two paths. Knowledge owns sources, versions and review. DSH consumes activated results. The design system presents selection, preview, approval and availability.

| Selection | Knowledge service | Consumer after activation |
|---|---|---|
| Selected conversations and path → Skill | Isolated draft → sample verification → review and registration → project activation | DSH skill providers and loaders discover the approved revision. Tool execution still requires authorization. |
| Selected conversations and path → Agent Memory | Decision draft → source check → human confirmation → project publication rules | Summaries and conversations query by project, revision and access. Log model-visible evidence in the session. |

Both paths remain independent of normal session persistence. Verify isolation of skill discovery across projects and index invalidation after memory withdrawal. If isolation fails, retain drafts and disable affected activation or recall actions.

<a id="verification"></a>
## Verification and rollback

| Open question | Isolated scenario and expected outcome | Failure response |
|---|---|---|
| Root and task directories | Test initial execution and resumption with one project, two task directories and matching filenames. Remove one directory. Dependent actions stop without writing to the root. | Pause the task and request directory selection. Preserve session headers. |
| Search isolation | Put distinct text in two libraries, restrict to one project and simulate late results and revoked access. No title, excerpt or path from the other library appears. | Disable sources that cannot restrict scope before querying. Retain other authorized sources. |
| Selected generation | Select one of two conversations on a task and introduce an output collision. Generation excludes the other conversation and leaves existing files intact. | Retain authorized previews and request a new target without overwriting. |

Use separate samples and configuration under the [isolation rules](../project/directory-management.md#local). Prefer reversible plugin configuration. On rollback remove custom configuration, verify the original DSH entry and historical conversations and retain custom data for inspection.
