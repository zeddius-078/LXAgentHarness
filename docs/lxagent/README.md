---
description: "Find the design workspace requirements, Harness architecture, implementation references and contributor guidance."
---

# LXAgentHarness project documentation

English | [中文](README.zh.md)

## Summary

Start with the [design workspace requirements](product/design-workspace.md) to review the intended product. Use the [Harness architecture](../architecture.md) and package references to check what the current application provides.

## Table of contents

- [Find a reference](#references)
- [Choose a location](#ownership)
- [Maintain the documentation](#maintenance)
- [Check the handoff](#handoff)

<a id="references"></a>
## Find a reference

| Question | Start here |
|---|---|
| Which navigation, task and knowledge rules apply to the design workspace? | [Product baseline and review scope](product/design-workspace.md) |
| Where are module requirements, acceptance criteria and open questions? | [Module index](product/design-workspace.md#modules) · [Task creation and selection](product/project-sessions.md#creation) · [Capture from selected conversations](product/project-knowledge.md#capture) |
| How does the team transfer code and release software? | [GitHub collaboration and handoff](project/collaboration.md) · [Build and release](project/release.md) |
| What has been verified and what needs review? | [Roadmap](project/roadmap.md) · [Project progress](project/progress.md) |
| How does the custom workspace reuse DSH? | [Architecture proposal](architecture/README.md) · [Design system framework](design-system/README.md) |
| Where do source, tests and outputs belong? What must a fresh checkout contain? | [Directory management and build handoff](project/directory-management.md) |
| How does the application start and load plugins? | [Architecture](../architecture.md) · [Cordis primer](../cordis-primer.md) · [Graph atlas](../graph-atlas.md) |
| Where do views get their data? | [Web client](../subsystems/web-client.md) · [Slots](../subsystems/slots.md) · [Conversation](../subsystems/conversation.md) |
| Where do designers check controls and styling? | [Client packages](../../packages/client/README.md) · [Styling](../web-styling.md) · [Radii](../ui/ui-radius.md) · [Review cases](../ui/ui-design-review-cases.md) |
| Which tools and settings are available? | [Subsystems](../subsystems/README.md) · [Tools](../tool-catalog.md) · [Configuration](../config-catalog.md) · [MCP](../../packages/mcp/README.md) |
| How do I develop, check and package the application? | [Development](../development.md) · [Testing](../testing.md) · [Desktop packaging](../../apps/desktop/packaging/README.md) |
| Where are the branding and safety rules? | [Brand guidelines](../policies/BRAND_GUIDELINES.md) · [Safety](../policies/SAFETY.md) |
| Where can I look up commands, terms and protocols? | [CLI help](../reference/cli-help.md) · [Glossary](../reference/glossary.md) · [API gateway](../reference/api-gateway.md) · [Model protocol extensions](../reference/deepseek-llm-api-wire-extensions.md) |
| How do I prepare independent benchmark tasks? | [Benchmark instructions](../../benchmarks/BENCHMARK.md) |

<a id="ownership"></a>
## Choose a location

Paths below are relative to the repository root. Maintain each rule in one place and use relative links elsewhere. When workspace requirements differ from current DSH behavior, describe the gap and acceptance criteria in the relevant module.

| Content | Owner | When to update |
|---|---|---|
| Documentation navigation | This page | Update when adding a category or changing an entry point. Keep the complete module list in the baseline. |
| Product scope and shared rules | [Workspace baseline](product/design-workspace.md) | Update when positioning, cross-module behavior or the review baseline changes. |
| Individual module requirements | The relevant PRD under `docs/lxagent/product/` | Maintain interactions, data ownership, open questions and acceptance scenarios in place. Preserve module and scenario IDs. |
| Project management, planning and progress | `docs/lxagent/project/` | Record scope, related modules, progress, evidence and next steps for cross-module milestones. Keep engineering layout and handoff rules in [directory management](project/directory-management.md). |
| Custom architecture and design system | `docs/lxagent/architecture/` and `docs/lxagent/design-system/` | Maintain workspace and DSH responsibilities, technical checks, token mappings and component handoff requirements. |
| Current DSH behavior and development rules | [Architecture](../architecture.md), [subsystems](../subsystems/README.md), package READMEs and [development](../development.md) | Update the relevant reference with implementation changes. Keep published URLs stable and follow the [documentation tiers](../AGENTS.md). |
| Generated references | [Graph atlas](../graph-atlas.md) and generator instructions in each catalog | Update inputs and run the relevant generator. Edit only manually maintained sections of hybrid pages. |

Keep personal conversations, private originals and unreviewed designs in authorized local libraries. Include only shareable rules, examples and revision references in product documentation. Separate fixtures, captured screenshots, logs and build outputs according to [directory ownership](project/directory-management.md#ownership).

<a id="maintenance"></a>
## Maintain the documentation

1. **Locate the change.** Find the owner in the [module index](product/design-workspace.md#modules). For a new module, assign a stable ID, register the requirements and acceptance links and link back to the baseline.
2. **Check related pages.** Edit the owning page first, then check references and acceptance scenarios. For example, a change to task creation affects Home input, project conversations and task execution. Separate confirmed rules, proposed interactions and open questions.
3. **Preserve traceability.** Review approval confirms requirements only. Link the implementation version and verification results when recording delivery. Keep filenames stable and use Git for history. Before retiring a page, move valid guidance and update references.

<a id="handoff"></a>
## Check the handoff

- **Bilingual pairs.** Follow the [pairing rules](../i18n/README.md) to update `name.md` and `name.zh.md` together and regenerate `name.i18n.yaml`. Commit all three files in the same change.
- **Content checks.** Check local links, module backlinks, acceptance IDs and bilingual alignment. The [site page list](../../website/docs.ts) is maintained separately. Adding a repository page does not automatically publish it on the site.
- **Git handoff.** Check new pages, entry points and pairing records against the actual commit. Untracked files do not travel with the repository. On the destination computer, open this page at the target revision, follow the baseline into a module’s acceptance section and check the [build handoff](project/directory-management.md#handoff). Passing documentation checks alone cannot establish checkout completeness.
