---
title: 扩充概述
description: 了解如何在[!DNL Adobe Brand Visibility]中查找Commerce机会、读取其量度和建议状态以及比较产品目录和产品详细信息页面扩充。
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# 扩充概述

在您[连接商务目录](../connect-to-abv/overview.md)后，[!DNL Adobe Brand Visibility]提供两个Commerce机会：

| 机会 | 作用 | 批准的更改的目标位置 |
| --- | --- | --- |
| [产品目录扩充](enrich-product-catalog.md) | 建议在副本较薄、模糊或不一致时提供更清晰的产品名称和描述。 | 您的目录。 目标依赖于您的[目录源](../overview.md#supported-sources)。 |
| [产品详细信息页面扩充](enrich-product-detail-pages.md) | 标识AI代理无法在店面中访问的产品详细信息。 | 通过[在Edge](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/resources/optimize-at-edge/overview)中优化，在CDN边缘提供给AI代理。 面向购物者的店面保持不变。 |

## 打开Commerce机会 {#open-opportunities}

1. 在[!DNL Adobe Brand Visibility]的左边栏中，单击&#x200B;**[!UICONTROL Opportunities]**。
1. 单击&#x200B;**[!UICONTROL Commerce Opportunity]**。
1. Select **[!UICONTROL Product Catalog Enrichment]**&#x200B;或&#x200B;**[!UICONTROL Product Detail Page Enrichment]**。

![Commerce机会筛选器和优化类型](../assets/abv-opportunities.png)

## 机会量度 {#metrics}

| 机会 | 列出内容 |
| --- | --- |
| 产品目录扩充 | 评估了扩充质量的URL |
| 产品详细信息页面扩充 | 存在目录数据可见性差距的产品页面 |

两个视图都包含&#x200B;**代理流量**，该流量报告了AI代理发起的访问和交互。

## 建议状态 {#suggestion-states}

这两个机会都会将建议整理到以下视图中：

| 视图 | 包含 |
| --- | --- |
| [!UICONTROL Current Suggestions] | 要审阅的新项目或活动项目。 |
| [!UICONTROL Fixed Suggestions] | 已部署或已解析的项目。 产品目录扩充显示&#x200B;**[!UICONTROL Applied]**&#x200B;状态。 产品详细信息页面扩充显示&#x200B;**[!UICONTROL Optimized]**&#x200B;状态和&#x200B;**[!UICONTROL View Live]**&#x200B;操作。 |
| [!UICONTROL Ignored Suggestions] | 您选择不寻址的项。 |

当实时目录值不再与建议匹配时（例如，在管理员中导入或手动编辑后），部署的目录建议将标记为&#x200B;**[!UICONTROL Stale]**。 查看[目录覆盖和摄取](enrich-product-catalog.md#overrides-ingestion)。

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

有关[!DNL Adobe Brand Visibility]界面中的审查、部署和回滚步骤，请参阅[[!DNL Adobe Brand Visibility] 机会文档](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)。
