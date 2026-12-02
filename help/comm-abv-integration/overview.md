---
title: 将Commerce目录与[!DNL Adobe Brand Visibility]集成
description: 了解将Adobe Commerce、Adobe Commerce Optimizer或第三方商务目录连接到[!DNL Adobe Brand Visibility]如何帮助AI助理查找、理解和推荐您的产品。
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# 将商业目录与[!DNL Adobe Brand Visibility]集成

[!DNL Adobe Brand Visibility]是一个企业解决方案，可帮助品牌监控、分析和优化其内容在大型语言模型(LLM)和AI助理的答案中的显示方式。 随着购物者越来越多地使用AI工具来研究和发现产品，[!DNL Adobe Brand Visibility]有助于确保您的品牌和目录被准确引用并在上下文中显示。

连接商务目录可让[!DNL Adobe Brand Visibility]从广泛的内容分析移动到&#x200B;**可识别目录的**&#x200B;推荐。 您可以：

- **确定目录数据（如标题、描述和结构化属性）中的**&#x200B;间隔和不一致，这些会影响LLM解释产品的方式。
- **评论**&#x200B;建议改进支持上下文，包括理由和前后比较。
- **将**&#x200B;批准的优化部署到您的目录和店面，并在需要时回滚。

您的目录仍然是事实来源。 在建议正式发布之前，您需要先审核并批准每个建议。

>[!NOTE]
>
>本指南介绍了集成的Commerce方面。 有关[!DNL Adobe Brand Visibility]的一般信息，请参阅[[!DNL Adobe Brand Visibility] 文档](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/home)。

## 本指南的适用对象 {#who-this-is-for}

- **数字营销人员和推销员**，他们希望产品数据在AI生成的答案中准确且一致，并且需要一种有控制的方式以大规模改进目录复制。
- **Commerce管理员**，他们拥有目录完整性、管理流程以及提供产品属性的集成(API、CSV、PIM)。
- **开发人员**，他们构建第三方商务平台所需的引入和同步回集成。

## 扩充类型 {#enrichment-types}

该集成提供了两种类型的优化。 有关详细信息，请参阅[扩充概述](enrich-products/overview.md)。

| | 产品目录扩充 | 产品详细信息页面(PDP)扩充 |
| --- | --- | --- |
| 更改内容 | 产品名称和描述 | 具有结构化产品数据的产品页面的面向人工智能的版本 |
| 谁看到它 | 每个使用您目录的渠道上的联系人 | 仅限AI代理。 购物者看不到您页面的变化。 |
| 如何投放 | 写入您的目录（见下表） | 在Edge[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/resources/optimize-at-edge/overview)的CDN边缘位置进行优化 |

## 支持的目录源 {#supported-sources}

**目录**&#x200B;扩充到达您的目录时的批准方式取决于您的目录管理位置。 PDP扩充对每个源的工作方式都相同。

| 目录源 | 批准的目录扩充的位置 | 连接指南 |
| --- | --- | --- |
| 云基础结构或内部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 应用于[!DNL Adobe Commerce]目录中的产品字段。 管理员用户可以覆盖扩充的值。 | [连接 [!DNL Adobe Commerce] 目录](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] （包括Headless） | 作为名为[!DNL Adobe Brand Visibility]的目录层存储在[!DNL Adobe Commerce Optimizer]中。 基础目录保持不变。 | [连接 [!DNL Adobe Commerce Optimizer] 目录](connect-to-abv/optimizer.md) |
| 第三方商务平台，如[!DNL Salesforce B2C Commerce]或[!DNL SAP Commerce] | 作为图层存储在[!DNL Adobe Commerce Optimizer]中。 您的同步备份集成可检索这些值，并将其写入您的平台。 | [第三方集成的工作方式](connect-to-abv/third-party/overview.md) |

## 数据如何流动 {#data-flow}

![集成概述](./assets/abv-integration-overview.png)

| 方向 | 移动内容 |
| --- | --- |
| **外部目录到[!DNL Adobe Brand Visibility]** | 您连接的目录提供了[!DNL Adobe Brand Visibility]用于生成机会和建议的产品和URL数据。 |
| **[!DNL Adobe Brand Visibility]到目录和店面** | 已批准的目录扩充是按照[支持的目录源](#supported-sources)中的说明编写的。 经批准的PDP扩充功能通过Edge中的优化交付到店面的人工智能代理。 |

## 快速入门 {#get-started}

1. 查看[先决条件](prerequisites.md)。
1. [选择连接路径](connect-to-abv/overview.md)并连接您的目录。
1. [审阅并部署扩充机会](enrich-products/overview.md)。

## 相关主题 {#related-topics}

- [限制和边界](boundaries-limits.md)
- [发行说明](release-notes.md)
