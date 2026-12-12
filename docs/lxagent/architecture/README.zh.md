---
description: "定制工作台怎样复用 DSH、管理业务数据、隔离会话与知识，并验证关键技术选择。"
---

# 设计协作工作台架构草案

[English](README.md) | 中文

## 概述

在 [DSH 插件架构](../../architecture.zh.md)上组合工作台，保留原有会话、执行和存储机制。[产品总纲](../product/design-workspace.zh.md)定义体验约束。本页给出待评审的技术分工，不引入新的会话格式或承诺未验证的接口。

## 目录

- [客户端与宿主的分工](#client-host)
- [能力与数据归属](#ownership)
- [关键操作顺序](#flows)
- [方法与记忆的写入和复用](#reuse)
- [验证与回退](#verification)

<a id="client-host"></a>
## 客户端与宿主的分工

对应[总纲架构评审](../product/design-workspace.zh.md#architecture-review)。建议保留同一套 DSH 宿主与客户端通信方式，先在独立配置中组合定制客户端插件。原有入口作为回退路径，首轮使用同一版本的隔离样例核对会话兼容性。

| 层次 | 复用依据与建议调整 |
|---|---|
| DSH 宿主 | [会话命令](../../../packages/api/session-controller/src/commands.ts)提供创建、发送、附件和取消等操作。保留智能体循环、模型与工具执行、会话日志和授权校验。不得用第二套前端历史替代日志。 |
| 本机业务服务 | 在宿主内按 Cordis 插件组织[项目](../product/project-sessions.zh.md#service)、[任务](../product/task-status.zh.md#service)和[知识](../product/project-knowledge.zh.md#service)服务。每项能力明确服务定义、提供者及调用方。服务只通过公开操作协作，不直接修改对方存储。独立进程部署留待性能、隔离或共享需求有实测依据后评估。 |
| 客户端数据与操作 | 沿用 [Web 客户端分层](../../subsystems/web-client.zh.md)。宿主经类型化 API 提供查询、变更和事件，客户端模型维护可刷新副本。操作携带目标标识，重试沿用原操作标识。重连时先核对当前快照与操作结果，再恢复更新。 |
| 页面与组件 | 评估通过[界面插槽](../../subsystems/slots.zh.md)和[渲染器](../../../packages/client/ui-renderer/README.zh.md)替换页面。保留[对话装配](../../../packages/client/ui-conversation/README.zh.md)与[授权接管](../../../packages/client/ui-approval/README.zh.md)所需的绑定。页面适配器把模型转成展示数据，视觉组件回传操作，不接触运行上下文。 |

验证顺序为只读历史、发送与取消、工具和授权、三个业务服务、完整窗口。每次切换只启用一套交互入口。若原组件把数据订阅与视图绑定在一起，先验证可单独保留的绑定，缺口记录到所属 PRD。无法证明等价时保留原入口。

<a id="ownership"></a>
## 能力与数据归属

| 领域 | 现有基础 | 定制职责与数据归属 |
|---|---|---|
| 窗口与设置 · WS-01、06 | [布局](../../../packages/client/ui-layout/README.zh.md)、[侧栏](../../../packages/client/ui-sidebar/README.zh.md)和[设置分区](../../../packages/client/ui-settings-general/README.zh.md) | 窗口拥有当前页面、返回目标和侧栏尺寸。进入设置替换导航与主区。组件只提交意图，按[设计系统](../design-system/README.zh.md)呈现状态。 |
| 项目与会话 · WS-02、03 | [工作区](../../../packages/workspace/workspace/README.zh.md)、[会话创建](../../../packages/api/session-controller/src/commands.ts)、[工作目录](../../../packages/session/working-directory/README.zh.md) | 项目服务维护稳定项目标识、设备绑定与分组。会话记录归 DSH，草稿归输入区。置顶和最近视图读取同一记录。 |
| 任务与提醒 · WS-04 | [会话状态](../../../packages/client/ui-session-status/README.zh.md) | 任务服务维护显式创建的任务、相对路径、会话关联及结果阅读记录。会话提供执行事实，任务按[状态规则](../product/task-status.zh.md)汇总。不以单次作业结束代替任务完成。 |
| 资料与连接 · WS-05、07、08 | [右栏](../../../packages/client/ui-sidebar-right/README.zh.md)与 [MCP](../../../packages/mcp/README.zh.md) | 连接器控制可用能力和授权，知识服务维护条目、版本、任务关联及审核。实际引用以 DSH 消息为准。右栏只查询与引用，管理页负责生成、登记和发布。 |
| 本机与换机 · WS-09 | [存储包](../../../packages/storage/README.zh.md)与项目本地绑定 | 按[迁移规范](../product/local-migration.zh.md)拆分共享清单、个人分组和可重建索引。设备路径和凭证留在本机。 |

<a id="flows"></a>
## 关键操作顺序

1. **开始工作。** 用户确认创建或选择已有任务后，解析项目绑定与相对工作路径。按 [WS-03 目录约束](../product/project-sessions.zh.md#dsh)创建或恢复会话，核对实际工作目录后才发送。失败保留草稿和已取得的会话标识，先核对再重试。
2. **检索与引用。** 请求携带项目、会话与请求标识。先限制可查来源，再查询和核对版本。切换会话后丢弃旧响应。引用只加入草稿，发送时重新核对许可。模型可见材料须能从会话记录还原。
3. **指定会话沉淀。** 按 [WS-07](../product/project-knowledge.zh.md#capture)只列候选元数据。用户确认会话、截止消息和相对输出路径后才读取指定范围。预览、保存、登记、审核与发布分别记录结果。普通会话日志和未登记草稿排除在知识索引之外。

<a id="reuse"></a>
## 方法与记忆的写入和复用

[WS-07](../product/project-knowledge.zh.md#reuse) 定义两条沉淀流程。知识服务维护来源、版本与审核。DSH 运行时消费已生效的结果。设计系统只呈现选择、预览、审批和使用状态。

| 用户选择 | 知识服务 | 生效后由谁使用 |
|---|---|---|
| 指定会话与路径 → Skill | 隔离草稿 → 样例验证 → 审核登记 → 按项目启用 | DSH Skill 提供方与加载工具发现批准版本。执行仍经工具授权。 |
| 指定会话与路径 → Agent Memory | 决策草稿 → 原文核对 → 人工确认 → 按项目规则发布 | 项目摘要与会话按项目、版本和权限检索，模型可见的依据记录到会话。 |

两条流程独立于普通会话保存。先验证项目间 Skill 发现隔离和记忆撤回后的索引失效。无法隔离时保留草稿并禁用对应的启用或召回入口。

<a id="verification"></a>
## 验证与回退

| 待验证事项 | 隔离场景与预期结果 | 未满足时 |
|---|---|---|
| 根目录与任务子目录 | 用一个样例项目、两个任务目录和同名文件验证首次执行与恢复。移除一个目录后，相关操作停止且没有误写根目录。 | 暂停对应任务，要求重新选择目录。保留原会话头。 |
| 检索隔离 | 两个样例库各放一条独有内容。限制到其中一个项目，模拟迟到响应和撤权。另一库标题、摘录、路径均不可见。 | 禁用无法在请求前限定范围的来源。保留其他已授权来源。 |
| 指定范围生成 | 同一任务两条会话只选其一，再制造目标重名。生成输入无未选会话，已有文件不变。 | 保留可授权预览，要求重选目标，不覆盖文件。 |

首轮验证使用独立样例与配置，测试输入和输出遵循[隔离规则](../project/directory-management.zh.md#local)。建议通过可撤销的插件配置接入。回退时撤销定制配置，验证原 DSH 入口与旧会话仍可读，保留定制数据供核查。
