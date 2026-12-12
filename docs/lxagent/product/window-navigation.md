# Window, navigation and design system requirements

English | [中文](window-navigation.zh.md)

## Summary

**Module PRD draft · [Parent WS-01](design-workspace.md#modules).** Designers switch between project work and tools in one window and resume the conversation on return. Follow the [window baseline](design-workspace.md#window).

## Table of contents

- [Custom UI and runtime capabilities](#custom-ui)
- [Presentation and business ownership](#components)
- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="custom-ui"></a>
## Custom UI and runtime capabilities

See [AR-01 and AR-03](design-workspace.md#architecture-review). Existing conversations remain accessible and switching pages keeps ongoing work running. The window, navigation, messages, composer, tool results, approvals, settings and right panel can all be redesigned.

| Review area | Recommended approach | Experience to preserve |
|---|---|---|
| Window and pages | Assemble a custom client. Prefer existing extension points and replace the owning page where the layout requires it. | One main area and one panel pane without a bottom workspace. Entering and leaving settings preserves execution. |
| Conversation content | Reuse DSH data and commands. Select message and tool result views by type. | Distinguish activity, results, failures and pending approval. For unsupported events, identify the type and offer safe detail access. Never drop events silently or expose raw internal data. |
| Authorization | Keep the DSH pending request and response path while replacing presentation. | Show action, target and scope. Accept a single decision for a live request. Block approval if required details cannot be presented. |
| Transition and rollback | Verify each page under isolated configuration before changing the default entry. | Bind one interactive composer per conversation. Reconcile execution and pending requests before rollback. Never replay messages automatically. |

<a id="components"></a>
## Presentation and business ownership

Shared controls receive display data, available actions and localized copy. They may maintain focus, hover and keyboard navigation. Pages route clicks and shortcuts to the same operation. Visual components cannot read session storage, invoke MCP directly, determine grants or declare task success.

| Design object | Page supplies | Control returns | Final authority |
|---|---|---|---|
| Conversation row | Title, selection, pin, activity and reminder state | Open, pin or move intent | Projects handles grouping. Tasks verifies reading of results. Selection alone acknowledges nothing. |
| Approval card | Live request ID, target, scope and allowed choices | Explicit choice for the request | DSH validates and handles the request. Tasks reflects progress only. |
| Knowledge card and save confirmation | Permitted excerpt, version, destination and reason for unavailability | Inspect, cite or confirm save | Knowledge checks sources and write conditions. The composer receives citations. |

Use the [design system handoff](../design-system/README.md#handoff). Review each shared control with fixed samples before repeating checks in the workflow. The same data must yield identical operations and results across themes.

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| UI-01 Window | Home, conversations and tools share the center. The conversation panel is available only in a conversation. | Visit all three pages. Only menus and window controls occupy the top bar. No application tabs, bottom workspace or status bar appear. |
| UI-02 Sidebar | Scroll projects independently and keep a way to reopen the collapsed sidebar. | With a long list, the brand, tools, account and settings stay reachable. Reopening restores selection, expanded groups and scroll position. |
| UI-03 Tool extensions | Keep knowledge and MCP connectors first. Register each additional tool and its page under a stable ID. Offer retry and return on load failure. | Registering the same ID twice yields one entry. A broken tool still allows return with the draft intact. |
| UI-04 Component state | Views receive business state and apply semantic styles to selection, focus, unavailable actions and pending requests. They send user actions to the owner. | Render one pending request with two placeholder themes. Changing themes preserves the task record and keyboard access to confirmation. |
| UI-05 Page changes | Visit tools and settings during streaming, then return. | The same conversation resumes without duplicate content, composers or approval actions. |
| UI-06 Unsupported content | Supply a tool result without a dedicated view and an incomplete request. | Users can identify the result source and limitations. Approval is unavailable without a target. |
| UI-07 Standalone rendering | Show selected, unread, revoked and failed-save combinations with the host disconnected. | Rendering requires no project, credentials or network. Switching themes issues no business request. |
| UI-08 Component replacement | Exercise pointer and keyboard actions on both old and new row designs. | Each action emits one intent. A rejection restores the same record and explains the cause in both views. |

<a id="ownership"></a>
## Data ownership and open questions

The window owns the current page and return location. Projects, drafts and results retain separate owners. [Settings](settings-mode.md) has its own navigation rules.

The proposed design system maps base values through semantic tokens to component states and themes. The designer specifies components, icons, dimensions and motion. Account management beyond its entry point remains open.
