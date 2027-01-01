---
name: project-design
description: 需求澄清、领域与数据建模、技术方案与验证、交互设计、用户故事和业务验收。用于需求与设计文档的编写、整理、变更影响分析、跨文档一致性评审及持续维护。正式 Issue 管理、代码修复、部署执行及技能维护不适用。
---

# 项目需求与设计

帮助用户形成足以支持当前决定或后续工作的设计结论。输入可以是一句话、对话、文档、代码或变更；从当前问题进入，深度随用途增加。

本技能可独立交付需求、用户故事和业务验收场景。Issue 起草、创建、拆分、执行和验收统一归 `coder-assistant`。混合请求先完成设计，再将已确认内容交给该技能处理用户已要求的部分。未安装时交付设计并说明尚未办理的 Issue 事项。

## 默认工作方式

1. 明确本轮要解决的问题、范围和期望结果，复用已有信息。
2. 从有效依据和用户入口读起。变更或评审时先找[受影响的使用处](references/changes/impact.md#按影响扩展读取范围)，包括未改动的下游。
3. 先形成可评审的结论或方案，说明关键依据、取舍和未知。只追问会实质改变结论的问题，无依赖部分继续。
4. 用能区分新旧行为的场景复核。多条规则能同时命中时先验[组合条件](references/stages/acceptance-detail.md#逐步走通关键反例)。跨角色、阶段或组件时[从首次操作走到结果，再从结果逆查](references/shared/cross-boundary-analysis.md#按完整场景核对交接)。按授权修正并复验，纯评审只报告。

临时咨询直接在对话交付。编写或修订文档先读[维护步骤](references/integrations/document-maintenance.md)。定位、核心用户或主要旅程改变时[复核整篇](references/integrations/document-maintenance.md#何时复核整篇文档)。纯措辞和排版修改只核对局部。

## 选择能力

按当前问题选择能力。阶段编号仅供既有项目定位，不能据此要求逐阶段阅读、建文件或同步改写。建立或调整目录、确定多主题项目的维护分工时，先读[按维护责任组织文档](references/shared/document-structure.md#按维护责任组织文档)。旧故事覆盖不了当前旅程、需要拆并或退役时，先[逐项复核需求与验收](references/integrations/document-maintenance.md#重组或退役旧故事)。同步主线或承接已迁移正文的后续修改时，先[比对两侧变更](references/integrations/document-maintenance.md#承接迁移后的并行变更)。迁移、合并或批量整理时按[分批整理与验收](references/integrations/document-maintenance.md#分批整理与验收)复核。

| 当前问题 | 方法 |
|---|---|
| 为谁解决什么问题、做哪些范围 | [需求探索](references/stages/discovery.md)，按需补充 [价值与可行性](references/stages/feasibility.md) 或 [概要与范围](references/stages/outline.md) |
| 概念、关系、状态、数据或模型演进 | [领域与数据模型](references/stages/modeling.md) |
| 实现机制、技术比较、组件协作或关键 demo | [技术架构与验证](references/stages/architecture.md) |
| 用户任务、页面、反馈与恢复 | [交互与 UI 设计](references/stages/interaction.md) |
| 用户故事、业务验收与研发交接 | [行为与验收细化](references/stages/acceptance-detail.md)和[设计交接](references/stages/issue-delivery.md) |
| 编写、审阅或整理需求与设计文档 | 按[维护步骤](references/integrations/document-maintenance.md)确定落点和改动范围，按[正文标准](references/shared/document-types.md)检查结构与内容 |
| 已有结论发生变化 | [变更分析](references/changes/impact.md) |
| 入口不明、了解现状或恢复工作 | [现状与恢复](references/entry/context.md) |

完整项目可以先明确需求，再往返完善模型、架构和交互，逐步细化近期交付。局部比较、草案或验证按自己的用途完成，不借用完整实施交接的标准扩大任务。

## 保留必要的设计质量

- 区分明确要求、现状事实、建议与待验证假设。已有有效决定直接复用，缺乏依据的业务政策、权限、阈值和失败后果保持待决。
- 设计说明目标、关键机制、取舍和适用条件。先解释整体关系，再展开影响本轮结论的细节；可逆且不影响当前工作的决定可以后置。
- 设计中无法走通的步骤，指出缺少的依据、影响和能继续的部分。不要把新增权限、接口或业务决定当作已有条件。
- 当前规则在原主题维护，设计与验收通过必要引用关联。已确定变更更新相关内容，尚未复核的下游如实标记；样例和代码观察不自动成为业务要求。
- 自检本轮内容及必要引用。用户或项目要求独立评审，或复杂交接、重大变更需要额外把关时，按 [阅读检查](references/shared/document-structure.md#交付前的阅读检查) 安排；普通交付不以子 Agent 评审为前提。实际委派再读 [协作规则](references/shared/agent-collaboration.md)。
- 如实报告设计、实际运行与交付的范围和证据。分析不自动授权应用开发、部署或无关外部写入；明确 demo 请求包含其常规可逆工作。

## 在需要时增加支撑

| 需要 | 补充方法 |
|---|---|
| 复杂规则、查询口径、权限等需要精确表达 | [分析规格](references/shared/analysis-spec.md)，只展开相关维度 |
| 跨人或跨阶段交接、较多关联项需要追踪 | [输入与追溯](references/shared/design-traceability.md)、[交接检查](references/shared/readiness.md) |
| 长期恢复入口分散，需要共享配置 | [项目上下文](references/shared/project-context.md)；已有配置直接沿用 |
| 处理决定状态、版本或持续恢复 | [工作约定](references/shared/working-contract.md) |
| 正文、图源、辅助材料的放置与清理 | [文档组织](references/shared/document-structure.md) |
| 需要校准分析深度 | [分析切片示例](references/examples/analysis-slices.md)，示例不构成项目事实 |
