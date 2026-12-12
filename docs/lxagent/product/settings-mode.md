# Settings mode requirements

English | [中文](settings-mode.zh.md)

## Summary

**Module PRD draft · [Parent WS-06](design-workspace.md#modules).** Designers can leave a conversation temporarily and return from the upper left. The first review covers navigation and restoration only.

## Table of contents

- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| ST-01 Entry | Open settings from the sidebar footer. Replace the sidebar and main area and hide the conversation panel. | Enter with a draft and search results. Menus and window controls remain without a dialog or new tab. |
| ST-02 Categories | Group the [reserved items](design-workspace.md#settings). Selection updates only the active item and central content. | All 16 entries in four groups are reachable. Empty pages have no ineffective save actions. Connections does not authorize MCP. |
| ST-03 Return | Back to app restores the selected conversation after access checks, even after entry from a tool. Fall back to Home when none is available. | Enter from a conversation, a tool and an empty Home. Restore valid drafts, reading and sidebar state without exposing revoked content. |
| ST-04 Background tasks | Settings never pauses execution, answers a request or acknowledges a result. | Finish a task during settings. The reminder survives return until the result is viewed. |

<a id="ownership"></a>
## Data ownership and open questions

Settings navigation owns only the category. The window owns the return target. The composer and tasks retain drafts and unread state.

Forms, fields, defaults and saving for all 16 entries are deferred. The initial category remains open.
