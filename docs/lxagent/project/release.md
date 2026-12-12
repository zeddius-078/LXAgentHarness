# Workspace build and release strategy

English | [中文](release.zh.md)

## Summary

Developers build from source. Internal reviewers use clearly marked test builds. Release packages require installation acceptance. The owner confirms version, audience and channel. This page specifies handoff evidence. The [desktop packaging guide](../../../apps/desktop/packaging/README.md) owns platform procedures.

## Table of contents

- [Development and device builds](#build)
- [Delivery and recovery](#delivery)

<a id="build"></a>
## Development and device builds

| Stage | Action and pass condition |
|---|---|
| Baseline | Verify revision, platform and toolchain using the [handoff procedure](collaboration.md#transfer). Keep private data separate. Check manifests for storage paths from other machines before installing. |
| Installation | Run `pnpm install --frozen-lockfile` at the checkout root. Verify successful installation and an unchanged lockfile. For offline installs record the cache source and mark empty-cache installation unverified. |
| Build | Run `pnpm run build`. Check artifact production and aggregate compilation. Record the first failed step and missing input. See [build handoff](directory-management.md#dependencies) for test inputs. |
| Local startup | Use supported Web or Desktop entry points in [development](../../development.md). Check Home and a sample project. Personal launchers may simplify startup without becoming a build prerequisite on another machine. |

<a id="delivery"></a>
## Delivery and recovery

1. **Choose a version.** Use [version rules](../../../apps/desktop/packaging/README.md#release-versions) to confirm the full version, test or production environment, OS, architecture and signing mode. Confirm the version before packaging and follow [Windows signing operations](../../../apps/desktop/windows-signing/README.md).
2. **Produce a candidate.** Directory builds support debugging. For Windows internal testing check the environment using the [unsigned installer procedure](../../../apps/desktop/packaging/README.md#unsigned-windows-test-installer). Keep test packages separate and exclude unsigned builds from production distribution.
3. **Test independently.** Run [installation acceptance](../../../apps/desktop/packaging/README.md#verification) without source or development dependencies. Check installation, first launch, a sample project, restart and removal. Test data retention and session compatibility separately on upgrade. Record revision, filename, checksum, signature result, environment, findings and unverified items.
4. **Publish and recover.** Obtain separate owner authorization for [publication](../../../apps/desktop/publishing/README.md) after acceptance. Stop distribution on installation, signing or compatibility failures. Keep the last working package and an independent pre-upgrade backup. Check [session format support](../../session-format-status.md) before recovery. Never open incompatible new data in an older build.
