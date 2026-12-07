---
title: 第三方Commerce集成的工作原理
description: 了解第三方商务目录如何通过[!DNL Adobe Commerce Optimizer]从摄取到同步回连接到[!DNL Adobe Brand Visibility]。
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# 第三方商业集成的工作原理

平台如[!DNL Salesforce B2C Commerce]、[!DNL SAP Commerce]或自主开发的平台上的商家可以使用[!DNL Adobe Brand Visibility]而无需重新平台。 您可以保留商务平台、店面和目录系统，并将产品目录发送到[!DNL Adobe Commerce Optimizer]。 [!DNL Adobe Brand Visibility]使用该目录生成[PDP和目录扩充](../../enrich-products/overview.md)供您查看和批准。

>[!NOTE]
>
>此功能对[!DNL Adobe Commerce Optimizer]和Headless [!DNL Adobe Commerce Optimizer]均可用。 本指南使用[!DNL Adobe Commerce Optimizer]来引用这两者。

## 数据如何流动 {#data-flow}

下图显示了如何通过[!DNL Adobe Commerce Optimizer]将第三方商务目录发送到[!DNL Adobe Brand Visibility]。

![第三方集成概述](../../assets/abv-integration-overview.png)

| 方向 | 移动内容 |
| --- | --- |
| **外部目录到[!DNL Adobe Brand Visibility]** | 您连接的目录提供了[!DNL Adobe Brand Visibility]用于生成机会和建议的产品和URL数据。 |
| **[!DNL Adobe Brand Visibility]到目录和店面** | 已批准的目录扩充是按照[支持的目录源](../../overview.md#supported-catalog-sources)中的说明编写的。 经批准的PDP扩充功能通过Edge中的优化交付到店面的人工智能代理。 |

以下视频演示了使用Adobe Brand Visibility Commerce Cloud店面的Salesforce与Adobe Commerce Optimizer之间的集成。

>[!VIDEO](https://video.tv.adobe.com/v/3509191?captions=chi_hans)

## 优点 {#benefits}

- **没有重新平台。** [!DNL Adobe Commerce Optimizer]可与您现有的平台、店面和目录系统配合使用。
- **两个优化都有一个信息源。** 对[!DNL Adobe Commerce Optimizer]的单个目录馈送支持PDP扩充和目录扩充。
- **扩充一次，随处使用。** 在将目录扩充功能同步回之后，它将到达您的店面、市场、广告馈送和使用您目录的其他渠道。
- **没有用于PDP扩充的店面更改。** 它仅供CDN边缘的AI代理使用，因此您不会更改店面代码或模板。
- **您保持控制。** 在建议正式发布之前对其进行审核和批准，然后随时回滚。 Adobe从不直接写入您的commerce平台。

## 架构 {#architecture}

![第三方商务架构](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **将目录发送到[!DNL Adobe Commerce Optimizer]。** 在[!DNL Adobe App Builder]中运行的集成从您的平台读取产品数据并将其发送给[!DNL Adobe Commerce Optimizer]。
1. **在[!DNL Adobe Brand Visibility]中查看建议。** [!DNL Adobe Brand Visibility]分析您的目录和产品页面并生成PDP和目录扩充建议。 您可以审核、编辑和批准这些活动。
1. **部署已批准的优化。**
   - **PDP扩充(3a)：** [!DNL Adobe Brand Visibility]通过Edge中的优化将已批准的PDP优化部署到CDN边缘。 AI代理接收扩充的页面。 购物者将收到您的原始页面。
   - **目录扩充(3b)：** [!DNL Adobe Brand Visibility]将批准的目录优化作为图层写入[!DNL Adobe Commerce Optimizer]。 [!DNL Adobe Commerce Optimizer]中的基础目录未更改。
1. **拉回优化目录。** 当产品已优化时，[!DNL Adobe Commerce Optimizer]会发送一个事件。 第二个App Builder集成可侦听事件、读取优化的产品并将其写入您的目录真实来源。

### 更改内容和位置 {#what-changes}

| | PDP扩充 | 目录扩充 |
| --- | --- | --- |
| 更改内容 | 具有结构化产品数据的产品页面的面向人工智能的版本 | 产品名称和描述 |
| 变化发生在何处 | 在CDN边缘 | 在[!DNL Adobe Commerce Optimizer]中作为[!DNL Adobe Brand Visibility]层，然后在将其同步回目录后 |
| 谁看到它 | 仅限AI代理 | 每个使用您目录的渠道上的联系人 |
| 对目录或商务后端的更改 | 无 | 仅限同步回溯集成所写的内容 |
| 开发人员工作 | 目录摄取 | 目录摄取和回同步集成 |
| 回滚 | 在[!DNL Adobe Brand Visibility]中回滚。 边缘停止提供优化。 | 在[!DNL Adobe Brand Visibility]中回滚。 [!DNL Adobe Commerce Optimizer]将删除层，您的同步回集成将恢复原始值。 |

## 重要概念 {#key-concepts}

| 术语 | 定义 |
| --- | --- |
| 目录真实来源 | 当前管理产品数据的系统，如商务平台或产品信息管理(PIM)系统。 |
| 基本目录 | 您发送到[!DNL Adobe Commerce Optimizer]的未更改的产品数据。 |
| 目录源 | [!DNL Adobe Commerce Optimizer]中特定于区域设置的产品数据集，如`en-US`。 每个目录源发送每个产品一次。 |
| 目录层 | 存储在基本目录顶部的一组覆盖，不对其进行更改。 [!DNL Adobe Brand Visibility]将目录扩充写入名为[!DNL Adobe Brand Visibility]的图层。 |
| 目录视图 | [!DNL Adobe Commerce Optimizer]目录的已配置视图，用于定义返回的目录源和层。 通过目录视图读取产品将返回包含合并层的基本目录。 |

## Adobe技术 {#adobe-technologies}

| 技术 | 此解决方案中的角色 |
| --- | --- |
| [!DNL Adobe Brand Visibility] | 提供AI可见性洞察。 生成、部署和回退PDP和目录优化。 |
| [!DNL Adobe Commerce Optimizer] | 软件即服务(SaaS)目录和促销服务。 存储您的基本目录和[!DNL Adobe Brand Visibility]层，并提供[!UICONTROL Data Sync]页面、目录视图和目录事件。 |
| [!DNL Commerce Cloud Manager] | 提供您的[!DNL Adobe Commerce Optimizer]租户ID、区域和环境类型。 |
| [!DNL Adobe Commerce Optimizer]数据摄取API和SDK | 用于发送产品、属性元数据、类别、价格手册和价格的REST API和TypeScript/JavaScript以及Java SDK。 |
| [!DNL Adobe Commerce Optimizer]推销GraphQL API | 通过目录视图读取优化产品。 |
| [!DNL Adobe Developer Console] | 为您的集成创建项目、凭据、API服务和事件注册。 |
| [!DNL Adobe App Builder]和[!DNL Adobe I/O Runtime] | 将摄取和同步回集成作为“运行时”操作托管，并包含计划和应用程序状态存储。 |
| [!DNL Adobe I/O Events] | 将[!DNL Adobe Commerce Optimizer]个目录事件发送到您的同步回运行时操作。 |

## 先决条件 {#prerequisites}

除了[常规先决条件](../../prerequisites.md)之外，您还需要：

| 您需要 | 原因 | 从何处获得 |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer]租户（从沙盒开始） | 存储您的目录和优化目录。 | [!DNL Commerce Cloud Manager]. 请注意租户ID、区域（如`na1`）和环境类型。 |
| 同一Adobe组织中的[!DNL Adobe Developer Console]项目，使用[!DNL Adobe App Builder]模板创建 | 托管您的引入和同步回应用程序。 | [!DNL Adobe Developer Console] |
| API服务： [!DNL Adobe Commerce Optimizer Ingestion]、[!DNL I/O Events]和[!DNL I/O Management API] | 让您的应用程序将数据发送到[!DNL Adobe Commerce Optimizer]并订阅其事件。 | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## 实施生命周期 {#implementation-lifecycle}

![实施生命周期](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| 步骤 | 您设置的内容 | 所有者 | 完成时间 |
| --- | --- | --- | --- |
| 开始之前：[准备目录数据](prepare-catalog-data.md) | 您的平台和[!DNL Adobe Commerce Optimizer]之间的字段映射 | 开发人员和销售人员 | 映射涵盖核心、意图和关系数据。 |
| [步骤1：摄取目录](ingest-catalog.md) | 摄取应用程序和目录视图 | 开发人员 | 产品显示在[!UICONTROL Data Sync]页面上，可通过目录视图读取。 |
| [步骤2：将扩充数据同步回](sync-back.md) | 将扩充的名称和描述写入平台的同步回应用程序 | 开发人员 | 应用程序已部署并订阅了[!DNL Adobe Commerce Optimizer]个目录事件。 |
| [步骤3：连接 [!DNL Adobe Commerce Optimizer]](../optimizer.md) | [!DNL Adobe Brand Visibility]与您的租户之间的连接 | [!DNL Adobe Brand Visibility]管理员 | [!DNL Adobe Brand Visibility]显示连接处于活动状态。 |

完成这些步骤后，[!DNL Adobe Brand Visibility]会从[!DNL Adobe Commerce Optimizer]中读取您的目录，并且已批准的目录扩充流程会自动返回到您的目录真实来源。
