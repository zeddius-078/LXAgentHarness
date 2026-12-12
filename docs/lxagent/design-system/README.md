---
description: "Design tokens, component responsibilities, handoff and acceptance for the design workspace."
---

# Workspace design system framework

English | [中文](README.zh.md)

## Summary

Use this framework for design review and engineering handoff. The product designer owns high-fidelity work, final components, token values, icons and motion. The names below support mapping discussions. Check [WS-01](../product/window-navigation.md) and [DSH styling](../../web-styling.md) before implementation.

## Table of contents

- [Tokens and themes](#tokens)
- [First components](#components)
- [Design handoff and acceptance](#handoff)

<a id="tokens"></a>
## Tokens and themes

| Layer | Design ownership | Engineering mapping |
|---|---|---|
| Base | Raw palettes, sizes, spacing, radii and motion parameters | Review [ui-theme sources](../../../packages/client/ui-theme/src/styles/). Reuse equivalent values and flag gaps for review. |
| Semantic | Text, surfaces, dividers, focus, selection and notifications | Prefer existing `--dsw-alias-*` variables. Preserve distinct purposes when colors coincide. |
| Component | Parts, states, variants and permitted overrides | [Shared primitives](../../../packages/client/ui-primitives/README.md) consume semantic variables. Component styles own local geometry. |
| Theme / Profile | Light and dark modes and approved density differences | [Layout](../../../packages/client/ui-layout/README.md) applies themes. Switching affects presentation only and preserves tasks, permissions and unread records. |

For example, evaluate `--dsw-alias-appearance-selected-border` for a selected project tree row. Record the design variable ID, purpose, part, mode, code variable, mapping approach and design revision. Classify mappings as direct reuse, adaptation or pending design. Automatic Pixso synchronization remains unverified.

<a id="components"></a>
## First components

| Component and requirements | Distinct states | Interaction checks |
|---|---|---|
| Project tree and conversation rows · WS-03, 04 | Expanded, collapsed, selected, pinned, pending, completed unread and unavailable directory | Selection and unread can coexist. Keyboard users can expand and locate conversations and inspect full titles. |
| Task selection and composer · WS-02 | No task, draft, sending, failure and unknown receipt | Keep input and offer explicit creation when no task is selected. Reconcile before retrying. |
| Panel tabs and splitter · WS-05 | Open, closed, selected tab, narrow window and keyboard focus | Resize only between the conversation and panel. Keep one panel pane and preserve position across switches. |
| Knowledge search and sources · WS-07 | Searching, zero hits, partial coverage, location only, revoked and changed version | Give readable status. Block copying revoked excerpts and restore filters on return. |
| Conversation capture and confirmation · WS-07 | Missing sources, invalid path, preview, collision and save failure | Show scope and final path. Cancellation writes nothing and collisions never overwrite. |
| Settings and connectors · WS-06, 08 | Placeholder, connected, unauthorized and changed target | Empty settings have no ineffective save actions. Distinguish reachability from write permission. |

### Component replacement review

Apply [WS-01 component responsibilities](../product/window-navigation.md#components) individually. Reuse controls that satisfy semantics and keyboard behavior. Adapt appearance through themes or local variants. Replace or add components for structural or interaction changes and verify focus, disabled states, errors and localized copy. Replacing a control should require no host service changes or history migration.

For a conversation row, selection comes from navigation, pending confirmation from a live request and unread status from a result record. Designers can style these independently. Pages supply each state separately. Controls never infer business status from words, colors or icons. Compare action counts, target IDs and rejection recovery under identical inputs.

<a id="handoff"></a>
## Design handoff and acceptance

1. **Design delivery.** Record requirement ID, design file, node, version, variants, state combinations, responsive rules and focus order. Leave unspecified values open and keep wireframe placeholders out of defaults.
2. **Engineering mapping.** Check existing controls and tokens first. Record visual properties, layout and business events separately. Components receive state and report actions. [Business owners](../architecture/README.md#ownership) decide transitions.
3. **Acceptance.** Compare one sample against the design in light and dark modes, wide and narrow windows and with pointer and keyboard. Check long text, focus visibility, recovery and permission changes. Store screenshots and differences under [isolation rules](../project/directory-management.md#local). Record design revision, app revision and acceptance IDs.
