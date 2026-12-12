# Conversation panel requirements

English | [中文](conversation-panel.zh.md)

## Summary

**Module PRD draft · [Parent WS-05](design-workspace.md#modules).** A designer can check the current project's purpose and find evidence without leaving a conversation. The [product baseline](design-workspace.md#window) fixes the scope at project summary and knowledge search. The interactions and acceptance criteria below are proposed for review. The [design ownership rule](design-workspace.md) applies throughout.

## Table of contents

- [Open and return](#open)
- [Project summary](#summary-data)
- [Search and cite](#search)
- [Ownership and recovery](#integration)
- [Acceptance and backlog](#acceptance)

<a id="open"></a>
## Open and return

**RP-01.** Open the right panel from the conversation. The tab strip offers Project summary and Knowledge search above a single content area. Show Project summary on first open. Preserve each tab’s state when switching. Keep results and source reading within Knowledge search. Returning to results restores the query, reading position and selection.

**RP-01a.** Place the only splitter between the central conversation and the right panel. Drag left to widen the panel or right to widen the conversation. Resizing preserves the draft, active tab, query and reading position without reloading content. Hide the splitter when the panel is collapsed or covers the conversation on a narrow screen.

**RP-01b.** Show only the active tab’s content. Opening the same tool again selects its existing tab. The panel disallows internal splits, side-by-side views, floating panes and separate windows. Reopening restores the conversation’s selected tab and the panel width as space permits.

**RP-02.** Closing the panel returns focus to its trigger without altering the draft. Remember the query and position only for this conversation in the current app session. On a conversation change, immediately clear visible results, discard late responses and check the new project binding before displaying data. Recheck access before restoring a view after [settings](design-workspace.md#settings).

<a id="summary-data"></a>
## Project summary

**RP-03.** Answer three questions from existing records. Summary content is shared by conversations in the same project, subject to access. Query state stays separate. Do not start a model request or scan the project on open.

| Question | Source and display |
|---|---|
| Which project am I in? | Use the bound project name and its maintained objective. If the objective is missing, indicate that it has not been recorded. |
| What has been agreed? | Show the latest applicable confirmed decision with its date and original reference. Omit drafts and superseded decisions. |
| Where can I verify it? | Link to project-designated sources with version or update time when available. If none are registered, offer the project knowledge management page. |

<a id="search"></a>
## Search and cite

**RP-04.** Search only on explicit submission of a nonempty query. Intersect the bound project, the user's permissions and registered sources. Never widen the scope automatically. Search across the [four collections](design-workspace.md#knowledge) only where a source supports retrieval. Label partial coverage. Tool matches are descriptions, never execution requests.

**RP-04a.** Inside Knowledge search, switch among Plugin docs, Project memory and Obsidian full text following the [knowledge browsing rules](project-knowledge.md#interface). The manual opens directly. Clear prior details on source changes and preserve each query and list position. Offer only supported search modes for the project. Collapse index coverage initially. Results and original text share one content area.

**RP-05.** Each result identifies the collection, title, source and available locator such as a page, line, section or Pixso node. Show permitted excerpts and version information. Recheck the source version and access on open and before citation. A location-only result may open locally but must not supply text to the model.

**RP-06.** “Cite in conversation” adds a removable reference to the current draft. Preserve text and attachments. Searching, viewing and citing do not send a message. At send time enforce the project's data policy and record any model-visible content through the existing conversation mechanism.

<a id="integration"></a>
## Ownership and recovery

**RP-07.** Reuse the [DSH right sidebar](../../../packages/client/ui-sidebar-right/README.md) for opening, closing, sizing, narrow screens and session binding. Use only the tab features of [Dockkit](../../../packages/client/ui-dockkit/README.md). Menus, keyboard shortcuts, drag and drop, programmatic calls and layout restoration must all enforce the single-pane limit. Keep queries and excerpts out of layout records.

The project supplies its identity and scope. The knowledge service supplies records, access and source versions. The composer owns draft changes. [Conversation folders](design-workspace.md#tasks) only group items in the sidebar. Moving the active conversation preserves search scope and panel state. Keep editing, indexing and publishing in project knowledge management.

Candidate integration through [MCP](../../../packages/mcp/README.md) uses AgentKnowledge search and source reads for evidence, and approved project decisions for the summary. Verify project filtering, authorization and version checks before enabling each source. If the service cannot enforce project scope, keep that source unavailable.

| Condition | Expected response |
|---|---|
| No project or library | Explain what is missing and offer project selection or library registration. Do not search personal libraries by default. |
| Loading or no matches | Keep the query editable. Distinguish a running search from a successful search with no matches. |
| Offline, disconnected or timed out | Preserve the query and offer retry. Keep authorized local content available when possible. Label unavailable sources. |
| Changed, withdrawn or inaccessible source | Stop citation. For a changed version offer reopening. Remove restricted excerpts and block stale references from being sent. |

<a id="acceptance"></a>
## Acceptance and backlog

These scenarios define proposed checks for the first implementation.

1. **RP-01–02.** Search in conversation A, switch to B before completion and return through settings. B never shows A’s results. Returning restores the correct draft and authorized context.
2. **RP-03.** Give a project a draft and a confirmed decision. Only the applicable confirmed decision appears. Opening its source locates the supporting text.
3. **RP-04–06.** Search for an alarm rule, open the source, return and cite it. Removing the citation leaves existing text and attachments intact. No message has been sent.
4. **RP-07.** Check a disconnected source, revoked access and a narrow window. The conversation remains reachable, unavailable content cannot be sent and retry stays within the project.
5. **RP-01a–01b.** Open a source, drag the splitter between the conversation and the panel, switch to the summary and switch back. Collapse, reopen and narrow the window. The reading position and conversation draft survive.
6. **RP-01b, RP-07.** Open search repeatedly, drag a tab to the edge or outside the window, try a split shortcut and restore an old split layout. Verify that the panel retains one content area and one tab per tool, with no new windows.
7. **RP-04a.** Open a specific Git revision from Project memory, switch to Obsidian full text, narrow the Vault and inspect a hit. Returning restores filters and position. The conversation and draft stay intact, the panel retains two top-level tabs and browsing never triggers capture.

Deferred features include file browsing, changes, code and context review, terminal, temporary chat, web pages, slides, external app entries, pinning and customization. Keep them out of the initial panel. Preserve existing DSH providers for separate evaluation, including any dependent shortcuts and links.
