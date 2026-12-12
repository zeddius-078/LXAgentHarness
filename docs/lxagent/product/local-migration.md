# Local data and migration across devices requirements

English | [中文](local-migration.zh.md)

## Summary

**Module PRD draft · [Parent WS-09](design-workspace.md#modules).** Designers keep personal data local, choose what to share and [rebind the project](design-workspace.md#migration) on another computer. See [directory management](../project/directory-management.md) for source, tests and installers.

## Table of contents

- [Interaction and acceptance](#acceptance)
- [Data ownership and open questions](#ownership)

<a id="acceptance"></a>
## Interaction and acceptance

| Scenario | Expected behavior | Acceptance criteria |
|---|---|---|
| LM-01 Local binding | Bind project identity to a local root. Resolve project resources and task paths relative to it. Bind external libraries and tool installations separately. | Resolve identically named files in different projects correctly. Block resolved paths outside authorized roots and offer relinking. |
| LM-02 Sharing manifest | Preview project ID, relative paths, sources and selected versions. Exclude private conversations, groups, originals, credentials, caches and machine paths by default. | Cancelling publishes nothing. Inspect the manifest for local paths and private data. Remote model excerpts require a separate scope decision. |
| LM-03 Device transfer | Read the chosen revision. Confirm root and project identity, reconnect external sources, check permissions and rebuild the local index. | Locate the same task and knowledge version under a differently named root on another machine. Flag missing originals without trying old machine paths. |
| LM-04 Offline and failure | Show only local content with valid access. Identify unavailable remote sources. On failed validation keep the previous binding and allow reselection. | Offline access respects permissions and unavailable sources never appear as a successful empty search. An interrupted rebuild preserves originals and the last usable index. |

<a id="ownership"></a>
## Data ownership and open questions

Migration owns manifests and local mappings. Projects verify identity, knowledge management verifies sources and versions, and connectors require authorization on the new device. Personal conversations do not travel with the manifest.

Transfer medium, conflict resolution, private backup restoration and offline grant lifetime remain open. Use an isolated sample project and library for transfer checks.
