# Project knowledge management requirements

English | [中文](project-knowledge.zh.md)

## Summary

**Module PRD draft · [Parent WS-07](design-workspace.md#modules).** Designers manage [four collections](design-workspace.md#knowledge) per project on a dedicated page. Conversations consume permitted sources and confirmed decisions.

## Table of contents

- [Management page and conversation panel](#interface)
- [Capture from selected conversations](#capture)
- [Capturing skills and agent memory](#reuse)
- [Entries, versions and citations](#model)
- [AgentKnowledge integration and publication](#sources)
- [Evidence across conversations](#example)
- [Knowledge service](#service)
- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="interface"></a>
## Management page and conversation panel

Open Project knowledge from the sidebar and check the active project. Manage design assets, design knowledge, skills and toolsets, and Agent Memory on this dedicated page. Start Capture from conversations here. Collections classify entries. Browsing modes select where to look without reclassifying entries.

Use the [WS-05 single-pane panel](conversation-panel.md#open) with Project summary and Knowledge search as the only top-level tabs. The following order inside Knowledge search follows the AgentKnowledge Git source, Vault search and desktop plugin views. Use the same filters, results and detail rules when inspecting sources on the management page.

| Area | Content and actions |
|---|---|
| Scope | Show Project knowledge and the project name. The collapsible panel follows the conversation’s project without cross-project search. |
| Browsing mode | Plugin docs opens guidance on Git sources, handoffs, Obsidian searches and design examples. Project memory retrieves decisions and evidence. Obsidian full text searches authorized libraries. Explain unconfigured sources. |
| Filters and query | Project memory shows the release scope. Obsidian full text offers all permitted Vaults or one Vault. Offer supported modes such as keyword search and a Search action after input. |
| Overview | Show result count and search mode. Expand Index coverage for registered locations, searchable text, path-only locations, deduplicated bodies and the share of fragments indexed semantically. Mark unavailable statistics and distinguish partial coverage from zero matches. |
| Results | Show title, source, relative path, line or page and matching excerpt. Open source or View text displays details in the same area. Restore query, filters and position on return. |
| Original and actions | For Git, show path, lines, commit, decision, scope and evidence and link to that revision on GitHub. For Vaults, show library, location and permitted text with an Obsidian action. Allow explicit local path copying with permission. Keep local paths out of shared manifests and automatic model input. |

<a id="capture"></a>
## Capture from selected conversations

**Confirmed.** Users control which conversations to process, where to write results and when to generate them. Start with no selection. Never bulk-read all conversations or automatically extract or index conversations in the background. Project, task and folder filters only narrow the candidate list. Handoffs, source inspection, task completion and app startup never trigger capture.

### Proposed workflow

1. **Select sources.** Choose Capture from conversations on the management page. List accessible titles, tasks and update times for the project. Select conversations individually and show the selection. Block generation with an empty selection. Never add other conversations, attachments or external sources automatically.
2. **Set destination.** Select the collection, target library and relative output path, for example `knowledge/drafts/alarm-review.md` under an approved project root. Display the resulting file name. The task directory, sidebar folder and output path are independent. Never derive the directory from the task name or default to the project root.
3. **Confirm generation.** Show source conversations, last included messages, destination and processing method. Freeze scope on Generate draft. Exclude later messages. Confirm any required transfers according to project policy. Stop and require reselection on access loss or project changes.
4. **Preview and save.** Show content and sources for editing or cancellation. Write nothing to the target before save confirmation. Recheck grants and resolved location before writing. For missing, out-of-scope or read-only destinations and name collisions, retain the preview and request a new location without overwriting or redirecting.
5. **Review and register.** Return the saved relative path. Link the output version to conversations and message ranges locally and retain the originals. A draft in an indexed directory must not automatically enter official search, summaries or long-term memory. Require separate user registration and apply project review rules for publication.

For example, T1 has S1 and S2. If the user selects only S2 and the file above, generation includes only the confirmed range of S2. Sharing the same task cannot pull in S1. New messages in S2 require another user-initiated capture.

<a id="reuse"></a>
## Capturing skills and agent memory

Users extract reusable procedures or project decisions from selected conversations. The same source may produce two drafts with separate paths, reviews and withdrawal. Handoffs record progress only. Both outputs follow the [selection and save rules](#capture).

| Stage | Skill | Agent Memory |
|---|---|---|
| Selection | Capture a repeatable procedure such as checking filtering and return behavior in an alarm list. | Capture an explicit decision such as retaining filters and row selection on return from diagnostics. |
| Draft | Purpose, triggers, inputs, outputs, steps, dependencies, permissions, failure handling, verification samples and source scope. | Decision, project, context, exceptions, evidence revision, reviewer, validity and supersession. Keep unsupported claims pending verification. |
| Review and activation | Verify steps and permissions on isolated samples. Register an approved revision and require explicit activation for the selected project. Prevent new calls after disabling or withdrawal. | Verify originals and obtain human confirmation. For Git publication also check the release commit. Recall only when project, permissions and applicability match. |
| Reuse and updates | Record the revision used and recheck tool authorization. Verify updates without rewriting historical calls. | Show supporting evidence. Suspend affected decisions on evidence changes, withdrawal or access loss until reviewed again. |

**Draft isolation.** The [DSH filesystem provider](../../../packages/skill/skill-filesystem/README.md) discovers Markdown skills under scanned roots. Check the resolved destination before generation and keep unreviewed drafts outside active roots. After activation verify the intended revision in the [session skill catalog](../../../packages/skill/tool-skill/README.md). Loading a skill never authorizes tool execution. Exclude draft memories from current decision indexes and summaries.

<a id="model"></a>
## Entries, versions and citations

**Proposed model.** [WS-03](project-sessions.md#model) identifies projects, tasks and conversations. WS-07 registers all four collections as project knowledge entries. Design assets form one collection. Originals stay in approved sources. Track locations, index fragments, task links and actual citations separately.

| Object | Relationship and minimum data | Effect for designers |
|---|---|---|
| Source | A project may register several sources. Bind a `sourceId` to a Vault, Git repository, Pixso file or local folder. Record allowed scope and operations per project. | Authorize shared sources separately. Identical documents can occupy distinct locations with different permissions. Index deduplication never merges grants. |
| Knowledge entry | Each `itemId` belongs to one `projectId`. Record collection, title, owner, source object and scope. Tasks are optional at registration. | Projects can register the same standard independently and retain its common origin while managing visibility, withdrawal and publication separately. |
| Entry version | An entry can have many versions. Locate one by `itemId` and `versionId`. Record source revision, locator, review and publication evidence. Distinguish current and historical versions. | Names, branches and rankings cannot pin versions. Flag missing revisions or snapshots and avoid claims of reproducibility. |
| Task link | Tasks and entries can each have many links. Record `taskId`, `itemId`, purpose and selected version for inputs, references and deliverables. | Reuse originals within a project. A task reference alone sends no content to a model. |
| Conversation citation | A message may cite multiple versions and a version may appear in multiple messages. Identify actual use by conversation, message, entry version and fragment. | Draft citations are removable. Recheck version and permissions on send and keep model-visible content in the DSH session record. Unlinking a task leaves message history intact. |
| Task handoff | Locally associate `projectId`, `taskId`, originating conversation and `handoffId`. A task may have multiple handoffs with progress, next steps, open issues and evidence. | The next conversation selects by task and checks project and evidence. Handoffs neither promote decisions nor copy full conversations. |
| Decision evidence | Each Agent Memory decision version references one or more verifiable sources and retains scope, review and supersession. | One source can support many decisions. On evidence changes, list affected decisions and tasks and suspend formal recall pending review. |

### Locating the four collections

| Collection | Proposed source details | Use limits |
|---|---|---|
| Design assets | Pixso file, page, node and revision or snapshot. Use relative project paths and revisions for prototypes. | Open editable sources and review snapshots separately. A citation grants no write access. |
| Design knowledge | Vault, document ID, version, fragment ID and page, section, line or worksheet. Term IDs, aliases and annotation cards aid discovery. | Manual annotations must lead back to the original evidence. Path-only entries provide location only. |
| Skills and toolsets | Procedure, release, dependencies, inputs, outputs and connector ID. | Registration and execution are separate. Check [WS-08 authorization](mcp-connectors.md) on invocation. |
| Agent Memory | Decision card, review, evidence and scope. For Git publication record repository, commit, path and line. | Summaries use applicable, valid confirmations only. Exclude drafts, handoffs and superseded versions from current decisions. |

<a id="sources"></a>
## AgentKnowledge integration and publication

The mapping follows the AgentKnowledge project profile and retrieval plan, agent memory and collaboration guide, and library operations guide. It is proposed for integration review. Tool availability depends on the connected service and permissions.

| Information source | Retrieval and verification | Workspace additions |
|---|---|---|
| Vault originals | Find candidates with `vault_search`. Pass the returned document ID, fragment and version to `vault_read`. Distinguish searchable text, path only, pending and blocked. | Restrict sources to the project before search. Recheck on read, citation and submission. Disable unscoped sources without falling back to the entire library. |
| Released decisions | Find candidates with `project_recall` and verify the release commit, path and line via `project_read`. Indexes may lag. | Map project identity to the repository, knowledge project and release branch. Compare released and indexed commits. Show pending verification when unavailable. A missing index cannot establish absence of decisions. |
| Project handoffs | `project_handoffs` and `project_read_handoff` list and read by project. The local implementation uses the Git common directory and compares recorded and current release commits. | Associate handoff IDs with tasks and originating conversations locally. The latest project handoff may concern a different task. Let users pick unlinked records. Never show a successful save without a write tool. |

**Local and published records.** Select approved business folders and formats. Exclude generated outputs, caches and unrelated code. Personal indexes are rebuildable. Projects without Git can register entries, consult originals and keep local reviews. For Git publication, draft, review and authorize publication, verify originals at the actual release commit and refresh the index. Draft approval or a working tree edit alone cannot publish. Preserve the previous valid release on failure. Allow authorized release reads during index lag.

**Access and migration.** Intersect project scope, source grants and operation permissions. Withdrawal prevents new citations and current recall. Apply current permissions to historical locators. Keep private conversations, handoffs, local connections and indexes on the device by default. Worktrees of one repository may share project handoffs. For device changes, verify grants and transfer scope separately under [WS-09](local-migration.md).

<a id="example"></a>
## Evidence across conversations

These fictional records extend the [device alerts example](project-sessions.md#model) for review.

1. T1 and T2 both link to version 2 of standard K1. S1 verifies alert levels on page 8 and records the citation on send. S3 receives none of S1’s messages through this link.
2. S1 creates handoff H1 for T1 to check the Pixso board next. S2 selects H1, rechecks K1 and links authorized board snapshot K2 as a T1 deliverable. S3 in the same folder continues T2 without loading H1 automatically.
3. A reviewer confirms decision K3 based on K1 and K2. In Git projects, formal recall requires publication and verification. When version 3 of K1 appears, list T1, T2 and K3 for review. The S1 citation still addresses page 8 of version 2. Flag that version if unavailable.


<a id="service"></a>
## Knowledge service

[AR-02](design-workspace.md#architecture-review) proposes a Knowledge service for registration, scoped search, revision lookup, previews, saving and review. Projects supplies verified scope, Tasks supplies associations and connectors check available operations. Request only selected conversation content from DSH on demand. Keep no full session mirror. Validate project identity when linking knowledge to tasks. Shared paths or task titles cannot establish a link.

Search returns permitted fragments and revision locators. Preview returns source scope and destination. Report file location and version only after a successful save. If registration then fails, show Saved, not registered and retry registration alone. Independent conversations and tasks remain available on disconnection. Pause dependent submissions, capture and publishing. Never drop citations and submit without confirmation.

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| KB-01 Registration | Choose project and collection. Record source, version, owner, access scope and related tasks. Assign a stable ID and flag missing sources. | Register namesakes in two projects. Searching A returns only versions allowed there. Switching projects clears prior details. |
| KB-02 Design assets | Link Pixso files, nodes, components, variables or local prototypes. Track editable sources and review snapshots separately by version. | After a component changes, locate the reviewed version. Flag a missing snapshot without substituting the latest design. |
| KB-03 Design knowledge | Record standards, requirements and reports with pages, sections or lines. Check locations on revision. | Flag older citations for review after an update. Offer the permitted original or reselection without silently redirecting to new text. |
| KB-04 Skills and toolsets | Describe purpose, dependencies, version, inputs, outputs and permissions. Link a [connector](mcp-connectors.md) by ID and explain unavailability. | After disconnection the description remains readable. Search and preview never execute the tool. |
| KB-05 Agent Memory | Agents propose scoped decisions with evidence. Reviewers confirm decisions for recall. Supersession preserves previous versions. | With a draft, superseded version and current confirmation, the [summary](conversation-panel.md#summary-data) cites only the current confirmation and links its evidence. |
| KB-06 Publication and withdrawal | Check version, visibility and authority before publication. Block new citations on withdrawal and keep permitted historical locators. Clear revoked excerpts. | Withdraw a source after citation. Sending blocks that item. A failed publication preserves the prior valid version without an automatic Git commit. |
| KB-07 Shared references | Unlink T1 from K1 and inspect S1. | T2 retains K1. The S1 locator stays intact and access requires a fresh check. |
| KB-08 Handoff isolation | Alternate handoffs for T1 and T2 in the same project. | S2 never inherits the latest T2 handoff. Flag stale evidence before continuing. Progress stays outside summary decisions. |
| KB-09 Publication lag | Publish while the index lags and then withdraw evidence. | The current commit is verifiable. Stale hits lose authority after withdrawal and history never changes revisions silently. |
| KB-10 Restricted sources | Two sources share content. Revoke one and allow location only for the other. | Reveal no revoked path or text. Never recover excerpts from deduplicated caches or cite them to a model. |
| KB-11 Source isolation | Put distinct samples in S1 and S2 of T1 and in another project. Select S2 only. | Input and draft contain only the chosen range. Later messages, unselected conversations and attachments remain unread. An empty selection or task filter alone cannot generate. |
| KB-12 Destination | Try an empty path, a path outside scope, a name collision, cancelling save and a valid relative destination. | Only the final confirmed save writes the specified file. Originals and collisions remain intact. Failures never redirect output. |
| KB-13 Draft isolation | Complete a task, save a handoff, restart the app, then manually generate a draft and refresh the index. | The first three actions trigger no generation. Unregistered drafts stay out of official search and unconfirmed decisions stay out of summaries. |
| KB-14 Source inspection | Inspect a published Git decision, a Vault result and the plugin manual. | The Git link targets the displayed commit. The Vault result retains library and location. Reading guidance initiates no search or tool execution. |
| KB-15 Service outage | Disconnect a source and try an independent conversation and a draft citing that source. | Independent work continues. Flag unavailable content, retain the draft and prevent silent transfer or broader search. |
| KB-16 Partial save | Simulate registration failure after a successful file write and retry registration on recovery. | Locate the saved file and complete registration once without overwriting content. Keep unregistered material out of formal recall. |
| KB-17 Skill capture | Select S2 only. Choose a scanned folder, then a separate draft location. | Block the first write. The draft stays out of session catalogs. Review and activation enable only the target project. Withdrawal blocks new calls. |
| KB-18 Memory capture | Extract a decision from S2. Test draft recall, approval and publication, cross-project access and evidence withdrawal. | Only the authorized project recalls the valid confirmation with evidence. Withdrawal excludes it from summaries without rewriting history. |

<a id="ownership"></a>
## Data ownership and open questions

The WS-03 project profile owns the project goal. Knowledge management may request edits. WS-07 owns key references, registrations, versions, reviews and task links. DSH sessions own actual citations. Verify project filtering, source locations and disconnection before integration.

Reviewer eligibility, scope of offline confirmation, conflict handling and publication scope remain open. Internal confirmation never grants [external sharing rights](local-migration.md).
