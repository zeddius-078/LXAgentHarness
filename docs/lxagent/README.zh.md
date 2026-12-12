---
description: "查找设计协作工作台需求、Harness 架构、实现参考和协作规范。"
---

# LXAgentHarness 项目文档目录

[English](README.md) | 中文

## 概述

评审目标产品时，先读[设计协作工作台需求基线](product/design-workspace.zh.md)。核对当前软件能力时，查阅 [Harness 架构](../architecture.zh.md)和各包的实现说明。

## 目录

- [查找资料](#references)
- [选择归档位置](#ownership)
- [维护文档](#maintenance)
- [检查交接完整性](#handoff)

<a id="references"></a>
## 查找资料

| 要解决的问题 | 阅读入口 |
|---|---|
| 工作台如何组织导航、任务和知识？ | [产品基线与评审范围](product/design-workspace.zh.md) |
| 各模块的需求、验收条件与待评审项在哪里？ | [模块需求索引](product/design-workspace.zh.md#modules) · [任务创建与选择](product/project-sessions.zh.md#creation) · [指定会话沉淀](product/project-knowledge.zh.md#capture) |
| 团队怎样交接代码和发布软件？ | [GitHub 协作与换机](project/collaboration.zh.md) · [构建与发布](project/release.zh.md) |
| 哪些工作已验证，接下来评审什么？ | [路线图](project/roadmap.zh.md) · [项目进展](project/progress.zh.md) |
| 定制工作台怎样复用 DSH？ | [定制架构草案](architecture/README.zh.md) · [设计系统框架](design-system/README.zh.md) |
| 源码、测试与产物分别放在哪里？换机检出必须带什么？ | [目录管理与构建交接](project/directory-management.zh.md) |
| 应用如何启动并装配插件？ | [架构](../architecture.zh.md) · [Cordis 入门](../cordis-primer.zh.md) · [文档图索引](../graph-atlas.zh.md) |
| 界面如何获取数据并组合？ | [Web 客户端](../subsystems/web-client.zh.md) · [插槽](../subsystems/slots.zh.md) · [对话](../subsystems/conversation.zh.md) |
| 在哪里查组件和视觉规范？ | [客户端包](../../packages/client/README.zh.md) · [样式](../web-styling.zh.md) · [圆角](../ui/ui-radius.zh.md) · [评审案例](../ui/ui-design-review-cases.zh.md) |
| 有哪些工具与配置？ | [子系统](../subsystems/README.zh.md) · [工具目录](../tool-catalog.zh.md) · [配置目录](../config-catalog.zh.md) · [MCP](../../packages/mcp/README.zh.md) |
| 如何开发、检查与打包？ | [开发指南](../development.zh.md) · [测试策略](../testing.zh.md) · [桌面端打包](../../apps/desktop/packaging/README.zh.md) |
| 品牌素材和安全要求在哪里？ | [品牌使用规范](../policies/BRAND_GUIDELINES.zh.md) · [安全说明](../policies/SAFETY.zh.md) |
| 怎样查命令、术语和协议？ | [命令行](../reference/cli-help.zh.md) · [术语](../reference/glossary.zh.md) · [API 网关](../reference/api-gateway.zh.md) · [模型协议扩展](../reference/deepseek-llm-api-wire-extensions.zh.md) |
| 如何准备独立基准任务？ | [基准任务说明](../../benchmarks/BENCHMARK.md) |

<a id="ownership"></a>
## 选择归档位置

下表路径相对仓库根目录。每条规则只指定一个维护位置，其他页面通过相对链接引用。工作台需求与 DSH 现有实现有差异时，在对应模块写明差异和验收条件。

| 内容 | 维护位置 | 更新时机 |
|---|---|---|
| 文档导航 | 本页 | 增加资料类别或变更主要入口时更新。完整模块清单由总纲维护。 |
| 产品范围与共同规则 | [工作台总纲](product/design-workspace.zh.md) | 产品定位、跨模块行为或评审基线变化时更新。 |
| 单个模块的需求 | `docs/lxagent/product/` 下对应的模块 PRD | 在原页维护交互、数据归属、待评审项与验收场景。沿用模块编号和场景编号。 |
| 项目管理、规划与进展 | `docs/lxagent/project/` | 跨模块里程碑按范围、关联模块、当前进展、验证依据与下一步记录。工程目录与交接规则归[目录管理](project/directory-management.zh.md)。 |
| 定制架构和设计系统 | `docs/lxagent/architecture/` 与 `docs/lxagent/design-system/` | 维护业务与 DSH 的职责分工、技术验证、令牌映射及组件交付要求。 |
| DSH 当前能力与开发规范 | [架构](../architecture.zh.md)、[子系统](../subsystems/README.zh.md)、所属包 README 和[开发指南](../development.zh.md) | 实现变化时更新对应说明。保留已发布的页面地址，按[文档分层](../AGENTS.md)选择维护位置。 |
| 自动生成的参考资料 | [文档图索引](../graph-atlas.zh.md)及各目录的生成说明 | 修改输入并运行对应生成器。混合页面只手改人工维护区域。 |

个人会话、私有知识原件和未审核的设计稿留在获准的本地资料库。产品文档只记录可共享的规则、示例与版本引用。测试样例、实测截图、日志和构建产物按[目录归属](project/directory-management.zh.md#ownership)分别存放。

<a id="maintenance"></a>
## 维护文档

1. **定位变更。** 从[模块索引](product/design-workspace.zh.md#modules)查找所属模块。新增模块时分配稳定编号，登记需求页和验收入口，并从模块页回链总纲。
2. **同步影响范围。** 先改规则所在页，再核对引用它的页面和验收场景。例如变更任务创建方式时，检查首页输入、项目会话和任务执行三个模块。将已确认规则、建议交互和待决问题分开写。
3. **保留可追溯记录。** 评审通过只表示需求已确认。标记已交付时关联实现版本与验证结果。沿用原文件名，历史版本通过 Git 查找。废弃页面前先迁移仍然有效的内容并更新引用。

<a id="handoff"></a>
## 检查交接完整性

- **双语配对。** 按[双语规则](../i18n/README.zh.md)同步维护 `name.md` 和 `name.zh.md`，重新生成 `name.i18n.yaml`。三份文件随同一项变更提交。
- **内容校验。** 检查本地链接、索引回链、验收编号及双语一致性。文档站的[页面清单](../../website/docs.ts)独立管理。仓库内新增文档不会自动成为站点页面。
- **Git 交接。** 对照实际提交清单核对新增页面、入口和配对记录。未跟踪文件不会随仓库交付。换机后从目标版本打开本页，沿总纲进入模块验收章节，再核对[构建交接](project/directory-management.zh.md#handoff)。文档检查通过不能替代这一步。
