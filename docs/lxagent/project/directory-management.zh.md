# 目录管理与构建交接

[English](directory-management.md) | 中文

## 概述

产品源码、测试输入、测试输出和发行文件分目录存放。源码交接必须保留构建检查所需的测试与固定输入。发行包只收录打包规则选定的运行文件。禁止把开发工作目录直接压缩为发行包。

## 目录

- [目录归属](#ownership)
- [依赖方向](#dependencies)
- [本地隔离与换机](#local)
- [推送前目录检查](#pre-push)
- [交接验收与问题定位](#handoff)

<a id="ownership"></a>
## 目录归属

根目录保留入口、许可、协作规则和工具按固定位置读取的配置。默认测试入口和共享工具保留在根目录，专项测试配置归入 `config/vitest/`，性能基准说明归入 `benchmarks/`。优先使用 [package.json](../../../package.json) 中的测试命令。直接调用 Vitest 时，从仓库根指定新路径，例如 `pnpm exec vitest list --config config/vitest/vitest.web.config.ts --filesOnly`。

工作台文档归入 [`docs/lxagent/`](../README.zh.md)。DSH 的品牌与安全说明归入 `docs/policies/`，命令、术语和协议参考归入 `docs/reference/`，界面几何与评审案例归入 `docs/ui/`。保留冻结记录引用的路径和生成器要求的入口。迁移前检查引用、工作区匹配、站点清单和生成脚本，迁移后更新双语配对并核对公开页面地址。

个人启动器、环境检查脚本和学习笔记放在根目录的 `.local/`，仅供本机使用。共享开发步骤写入版本库内的开发说明。禁止让构建、测试或发布依赖 `.local/`，也不要将其用作测试输出或私有知识库。

下列路径相对仓库根目录。包和应用内的 `src/` 与 `tests/` 必须平级。脚本、原生代码和 Python 测试沿用各自工程的既有位置。临时实验不得在[工作区匹配范围](../../../pnpm-workspace.yaml)内新建会被自动发现的包。

| 内容 | 存放位置 | 源码交接 | 发行包 |
|---|---|---|---|
| 产品代码与资源 | `packages/<group>/<package>/src/`、`apps/<app>/src/` 及声明的资源目录 | 提交源码与必要资源 | 按清单收录运行文件 |
| 测试、固定样例与已审基准 | 所属模块的 `tests/`、`tests/fixtures/`、`tests/expected/` | 提交可复现输入和已审基准 | 不随应用分发 |
| 录制会话与公共测试工具 | [snapshots/](../../../snapshots/AGENTS.md)、`packages/test-support/` | 提交场景与辅助工具 | 不随应用分发 |
| 构建输入 | 根与各包清单、锁文件、工作区配置、TypeScript 配置、`patches/`、`vendor/`、构建脚本与生成器 | 提交所有依赖的输入 | 仅收录必要运行依赖和许可文件 |
| 测试运行输出 | 每次运行独占的临时目录、`coverage/`、`.ui-review/` 或 `.artifacts/test-runs/<run-id>/` | 仅本地 | 排除 |
| 构建输出 | 包内 `lib/`、`apps/web/dist/`、`apps/desktop/.desktop-build/` | 在目标机器重新生成 | 仅分发指定成品 |
| 本机状态 | `node_modules/`、`.pnpm-store/`、缓存、凭证和个人项目数据 | 分别重装、重新绑定或恢复 | 排除 |

截图经评审后才能成为基准。实测截图和差异图保留在当次运行目录。普通测试不得覆盖固定输入和预期结果。录制会话的适用范围见[测试策略](../../testing.zh.md)。

<a id="dependencies"></a>
## 依赖方向

测试可引用产品代码。生产入口、样式、资源与插件配置不得依赖测试辅助代码、样例、模拟服务或上次运行产生的文件。两边都需要的正式逻辑由产品源码维护，测试引用它。测试专用配置不得进入发行配置。

移动目录或排除文件之前，先核对以下三类用途。

- [聚合编译](../../development.zh.md)会用构建后的声明检查测试与脚本。[客户端编译配置](../../../tsconfig.client.json)明确纳入测试，源码检出必须保留。
- [桌面运行时检查](../../../apps/desktop/scripts/smoke-prepared-runtime.ts)在打包时调用[固定测试脚本](../../../apps/desktop/tests/fixtures/runtime-payload-smoke.mjs)。构建机必须取得它，最终用户无需执行它。
- [实验性 WebWorker 预览打包器](../../../packages/experimental/webworker-packer/src/repository.ts)使用 `tests/fixtures/vfs-example` 下的固定样例。该输入仅供预览。生产包遵循各自的文件清单，例如 [ui-layout](../../../packages/client/ui-layout/package.json)。

<a id="local"></a>
## 本地隔离与换机

手工实验、试导入和安装验证使用源码检出目录之外的独立副本。每次运行单独分配工作目录、用户数据、测试项目和日志。Pixso 写入使用专用测试稿或画板，知识索引使用独立样例库。清理仅针对本次运行创建的目录，禁止清理项目根、个人资料库或共享输出目录。

仓库内使用相对路径，外部资产遵循[项目绑定规则](../product/design-workspace.zh.md#migration)。pnpm 存储目录、本机 SDK 路径和签名凭证由机器配置管理。必要构建步骤不能只存在于个人启动器中。分别核对 Git 跟踪状态和打包文件清单，[忽略规则](../../../.gitignore)不能单独决定发行内容。

<a id="pre-push"></a>
## 推送前目录检查

每次推送前记录基线和待推送提交。以下任一项未通过或无法核实，先停止推送，按归属整理后复查。编辑器隐藏文件和 Git 忽略规则不能代替检查。

| 范围 | 检查方法与通过条件 |
|---|---|
| 本机工作目录 | 用 `git status --short --untracked-files=all` 检查未提交内容，另列出根目录和 `docs/` 的实际条目，包括隐藏项。个人工具归入 `.local/`，试验副本和散落的测试输出移出源码目录。工具按约定生成的缓存可保留原位。 |
| 待推送版本 | 用 `git ls-tree --name-only HEAD` 和 `git ls-tree --name-only HEAD:docs` 核对两层目录。用 `git diff --name-status <base>...HEAD` 核对共同基线以来的增删改名。首次交付另查 `git ls-tree -r --name-only HEAD`。缺少共同历史时先按[仓库接入规则](collaboration.zh.md#remotes)处理。 |
| 根目录和文档 | 新增根文件须说明工具或项目入口为何要求该位置。工作台资料统一归入 `docs/lxagent/` 并可从[文档索引](../README.zh.md)找到。不得在两处顶层散放笔记、草稿副本、截图或安装包。更新双语配对后运行 `pnpm run doc-sync`。 |
| 构建与测试 | 按[目录归属](#ownership)核对固定输入、源码和测试输出，检查变更内容中的本机路径与凭证。首次交付或变更构建依赖路径时，推送前从本地目标提交独立检出，锁定安装并执行 `pnpm run build`。确认不依赖未提交文件。 |

以上命令假定待推送版本为 `HEAD`，将 `<base>` 替换为已核对的基线。记录未提交项的去向、检查结果和待推送提交号。提交变化后须针对新版本复核。

<a id="handoff"></a>
## 交接验收与问题定位

每次交接记录版本、平台、工具版本、失败阶段和验证证据。未执行的检查标为待验证。

1. **上传前**检查暂存清单。纳入必要配置模板、依赖补丁、固定测试文件和构建资源。排除本机路径、真实凭证、运行输出和无关改动。
2. **上传后**在新路径从远端检出目标版本。按 [package.json](../../../package.json) 指定版本准备环境，锁定依赖安装并执行[完整构建](../../development.zh.md)，不复制旧依赖或产物。原工作目录构建成功不能证明上传完整。
3. **分发前**核对实际包内文件，在没有源码目录的独立环境安装并启动。平台前置条件见[桌面端打包](../../../apps/desktop/packaging/README.zh.md)。分别记录构建、打包与安装结果。

若仅全新检出失败，先找到首个缺失输入及其调用方，依次核对提交内容、忽略规则、文件名大小写、相对路径、生成顺序与本机配置。补齐必要输入或生成步骤。不得靠复制旧产物、删除测试或扩大打包范围掩盖失败。
