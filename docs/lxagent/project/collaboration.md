# Project collaboration, GitHub and device handoff

English | [中文](collaboration.zh.md)

## Summary

Use a team-controlled private repository for custom source and documentation. Install dependencies and bind local resources separately on each device. The project owner confirms the destination, membership and initial publication. Keep work local until a destination is designated.

## Table of contents

- [Specifications and change approval](#specifications)
- [Upstream and team repositories](#remotes)
- [Daily collaboration](#daily)
- [Device transfer and recovery](#transfer)

<a id="specifications"></a>
## Specifications and change approval

Use the [workspace index](../README.md#ownership) to find the owning page, scope, approved rules and acceptance IDs. Prompts clarify the immediate goal, scope and exclusions. Source, tests and run records establish current behavior. Drafts, examples and open questions carry no approval.

| Situation | Action |
|---|---|
| Prompt agrees with the specification | Implement the approved rules and check each acceptance criterion. |
| Possible wording error or conflicting specifications | Identify the conflicting clauses and affected behavior. Pause the disputed work for the owner's decision. Continue independent work. |
| Missing rule or explicit change request | Document the proposal, impact and acceptance criteria. Once the owner confirms the change, update the owning page and references before implementation. Do not seek confirmation twice. |
| Code or tests diverge from the specification | Check the applicable revision, reproduce the difference and align the implementation and regression tests. Document technical constraints and propose changes separately. Current behavior alone cannot amend a rule. |

Record applicable clauses, decisions, implementation commits and actual verification results at handoff. [Maintain the owning page](../README.md#maintenance) and use Git for history. Track approval, implementation and acceptance separately.

<a id="remotes"></a>
## Upstream and team repositories

| Situation | Procedure |
|---|---|
| Public destination or unrelated history | Keep commits local by default. Confirm the destination, branch and sharing scope separately. Review both histories, README files and licenses. On 2026-12-13 the owner authorized publishing the reorganized source and documentation to the independent `codex/workspace-docs-baseline` branch of the public `zeddius-078/LXAgentHarness` repository. Preserve `main`. Do not force push or merge. Approval covers this delivery only and excludes private material and future automated publication. |
| Existing checkout | From the root inspect fetch and push addresses with `git remote -v` and branches with `git status -sb`. Treat an official DSH `origin` as upstream only. Never push workspace changes there. |
| Initial team setup | Confirm an empty private destination, writers and sharing scope. Prefer the team repository as `origin` and the official source as `upstream` for new clones. An existing checkout retaining an official `origin` can use a separate `team` remote. Verify the actual destination before pushing. |
| Shallow clone | Check history with `git rev-parse --is-shallow-repository`. Before delivering to an empty repository, complete history from trusted upstream or transplant and verify custom commits in a full clone. A branch name alone cannot establish base availability. |
| Upstream upgrade | Compare upstream on a dedicated branch. Review session compatibility, plugin assembly, lockfile, test inputs and theme. Submit the verified upgrade for review and retain the last working revision. |

<a id="daily"></a>
## Daily collaboration

1. **Start work.** Verify checkout, commit identity and destination branch. Fetch team updates and fast-forward only a clean integration branch. Create a `codex/<topic>` branch from it and reference a WS ID or project issue. Use separate branches for simultaneous work on different computers.
2. **Prepare the commit.** Select related source, tests, resources, documentation and pairing records by path. Check omissions and unintended files against the [directory inventory](directory-management.md#ownership). Review staged changes and `git diff --cached --check`. Exclude local storage paths, account settings, private sessions and temporary launchers.
3. **Publish the branch.** Pass the [directory checks](directory-management.md#pre-push), then record actual [pre-push checks](../../../.agents/skills/dsh-pre-push-checks/SKILL.md). Specify the team remote and working branch explicitly. Open a draft PR with requirements, impact, verification and rollback. Merge into the protected integration branch after review.
4. **Hand off.** Record repository, branch, commit, outstanding issues and checks. Fetch the same commit from that remote on the next computer. On divergence preserve both histories and resolve conflicts on a working branch. Avoid force pushes and replacing entire working directories.

<a id="transfer"></a>
## Device transfer and recovery

| Step | Completion criteria |
|---|---|
| Obtain a checkout | Clone the authorized team repository into an empty directory and select the handoff branch. Compare `git rev-parse HEAD` with the handoff commit and check required directories and fixtures. |
| Prepare tools | Select Node and pnpm from the revision’s [package.json](../../../package.json). Follow [development](../../development.md) for locked installation. Use local cache settings and leave old dependencies and global credentials behind. |
| Verify | Open the relevant module from the [documentation index](../README.md) and perform [build and delivery checks](release.md#build). Bind private materials separately under [WS-09](../product/local-migration.md) and verify permissions on the destination. |
| Recover | Record the first failure, revision and relative path for missing inputs. Commit the fix on the original branch and retest at a new location. Revert merged mistakes with a new commit that preserves published history. |
