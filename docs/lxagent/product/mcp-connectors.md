# MCP connectors and Pixso collaboration requirements

English | [中文](mcp-connectors.zh.md)

## Summary

**Module PRD draft · [Parent WS-08](design-workspace.md#modules).** Designers manage Model Context Protocol (MCP) services on a dedicated page and authorize Pixso reads and writes. [Tool registration](project-knowledge.md) and connection authorization have distinct owners.

## Table of contents

- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| MC-01 Registration | Configure a local service and record purpose, projects and authorization requirements. Connection checks report reachability and capabilities only. | Several tools can reference one service. A reachable service without authorization reports the missing grant and blocks restricted actions. |
| MC-02 Authorization | Check project, tool, action and target before invocation. Denial or revocation blocks new calls and offers reauthorization or another source. | A grant for A cannot authorize B. Disconnecting a service disables dependent tools while unrelated connections remain usable. |
| MC-03 Pixso reads | Identify the file, page, nodes or selection. Request only that scope and ask for reselection when needed. | Request two nodes and receive only their content. An invalid selection cannot trigger a full-page read or a write. |
| MC-04 Pixso writes | Show the action and targets before submission. Recheck active file, page and authorization before writing. Stop for renewed approval if targets changed. | Switch pages after approval and observe no write. With matching targets compare the receipt with changed objects. Use an isolated test design. |
| MC-05 Reconciliation | Distinguish success, refusal, partial completion and unknown outcomes. Record targets, known changes and evidence. Inspect the target when a receipt is missing. | Disconnect after writing. Avoid automatic replay. Identify changed objects when possible and keep uncertainty visible otherwise. |

<a id="ownership"></a>
## Data ownership and open questions

Connectors own service identity, grants and availability. Credentials stay local. Tools reference IDs only. Conversations retain calls and results. [Tasks](task-status.md) presents requests for confirmation.

Verify available actions, target checks and receipt detail separately for [DSH MCP](../../../packages/mcp/README.md), Pixso plugins and knowledge services. Disable writes whose target cannot be verified.
