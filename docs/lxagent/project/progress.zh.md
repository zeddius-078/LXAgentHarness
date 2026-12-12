# 工作台项目进展

[English](progress.md) | 中文

## 概述

2026-12-13 评审基线为[工作台总纲](../product/design-workspace.zh.md) v0.11。当前评审[三个架构议题与联合验收](../product/design-workspace.zh.md#architecture-review)及 [Skill 和 Agent Memory 的沉淀](../product/project-knowledge.zh.md#reuse)。各阶段按[路线图](roadmap.zh.md)核对，需求确认、功能实现、验证通过和正式发布分别记录。

## 目录

- [交付状态](#status)
- [下一次评审](#next)

<a id="status"></a>
## 交付状态

| 阶段 | 已有依据 | 仍需验证或确认 |
|---|---|---|
| M1 协作与交接 | [协作规则](collaboration.zh.md)、[目录清单](directory-management.zh.md)和[发布策略](release.zh.md)已整理。 | 交接验收须核对团队远端、成员、合并记录及独立检出的目标提交。本地提交和远端分支均不能代替合并验收。 |
| M2 需求与规划 | [九个模块](../product/design-workspace.zh.md#modules)均有需求草案与验收入口。显式创建任务、指定会话与输出路径已确认。 | 评审创建入口、保存前预览和草稿隔离。验收场景尚未以定制客户端执行。 |
| M3 架构 | [定制架构](../architecture/README.zh.md)列出现有能力、需要补充的状态与验证路径。 | 验证会话首轮执行前的目录切换，以及知识检索能否在查询前限定项目。 |
| M4 设计系统 | [设计系统框架](../design-system/README.zh.md)列出组件状态与交付要求。 | 高保真、令牌值及组件定稿由设计师提供。 |
| M5 业务流程 | [项目与会话](../product/project-sessions.zh.md#acceptance)、[项目知识](../product/project-knowledge.zh.md#acceptance)已有样例验收条件。 | 定制实现、真实接入及隔离样例验证未完成。 |
| M6 换机与交付 | [迁移要求](../product/local-migration.zh.md#acceptance)已有场景。 | 团队远端检出、异机构建、安装包及安装验收均待验证。 |

**本机独立检出记录。** 2026-12-12，Windows x64，DSH 0.2.3-alpha.4，Node 24.22.3，pnpm 11.28.5。另行克隆本地基线，在空工作目录用已有依赖缓存离线锁定安装，执行 `pnpm run build`，10 项构建检查全部通过。两处锁文件摘要相同，构建后独立检出无 Git 改动。检出不含未提交的工作台文档，未验证空缓存、团队远端、第二台电脑或安装包。

<a id="next"></a>
## 下一次评审

评审 AR-01 的会话与授权连续性、AR-02 的服务职责和异常隔离、AR-03 的组件替换条件。三项均为方案草案，尚未实机验收。保留交接清单与仓库归属核对事项。每次更新记录日期、影响模块、版本、验证依据与未决项。
