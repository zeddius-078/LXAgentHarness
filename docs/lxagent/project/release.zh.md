# 工作台构建与发布策略

[English](release.md) | 中文

## 概述

开发者从源码构建，内部验收使用明确标识的测试包，正式交付使用通过安装验收的发布包。项目负责人确认目标版本、使用范围和发布渠道。此页规定交付所需的记录，具体平台步骤由[桌面打包指南](../../../apps/desktop/packaging/README.zh.md)维护。

## 目录

- [开发与换机构建](#build)
- [交付与回退](#delivery)

<a id="build"></a>
## 开发与换机构建

| 阶段 | 操作与通过条件 |
|---|---|
| 基线 | 按[协作流程](collaboration.zh.md#transfer)核对提交、平台和工具链。工作目录与用户私有资料分离。安装前检查工作区清单未携带其他电脑的存储位置。 |
| 安装 | 在检出根目录运行 `pnpm install --frozen-lockfile`。确认安装成功且未重写锁文件。离线使用已有依赖缓存时记录缓存来源，单独标明尚未验证空缓存安装。 |
| 构建 | 运行 `pnpm run build`，同时检查产物生成与聚合编译是否成功。失败时保留首个失败步骤与缺失输入。测试文件归属查[构建交接](directory-management.zh.md#dependencies)。 |
| 本地启动 | 按[开发指南](../../development.zh.md)通过官方 Web 或 Desktop 入口启动。确认能打开首页和样例项目。个人快捷启动器可简化操作，不能成为其他电脑缺失的构建前提。 |

<a id="delivery"></a>
## 交付与回退

1. **选定版本。** 对照[版本规则](../../../apps/desktop/packaging/README.zh.md#release-versions)确认完整版本、测试或生产环境、操作系统、架构及签名模式。打包前确认版本号，签名按[Windows 运维规范](../../../apps/desktop/windows-signing/README.zh.md)执行。
2. **生成候选包。** 开发调试可用目录构建。Windows 内部测试可按[未签名测试包流程](../../../apps/desktop/packaging/README.zh.md#unsigned-windows-test-installer)先做环境检查。测试安装包与正式发布包分开放置，禁止将未签名包作为正式版本分发。
3. **独立验收。** 在没有源码和开发依赖的隔离环境执行[安装验收](../../../apps/desktop/packaging/README.zh.md#verification)。检查安装、首次启动、打开样例项目、重启和卸载。升级另测用户数据保留及会话兼容性。记录提交、包名、校验值、签名结果、环境、测试结论及未验证项。
4. **发布与恢复。** 验收后由负责人单独授权[发布](../../../apps/desktop/publishing/README.zh.md)。若安装、签名或数据兼容检查失败，停止分发。保留上个可用包和升级前的独立备份。先核对[会话格式支持](../../session-format-status.zh.md)，不得用旧版直接打开不兼容的新数据。
