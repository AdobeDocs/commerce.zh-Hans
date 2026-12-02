---
title: 限制和边界
description: 了解[!DNL Adobe Brand Visibility]集成为每个目录源自动执行的操作、您的团队仍然负责的位置以及限制覆盖范围的因素。
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# 限制和边界

使用此页面可了解[!DNL Adobe Brand Visibility]集成会自动执行哪些操作，以及您的团队在哪些方面仍然负责。

## Adobe更改和不更改的内容 {#responsibilities}

| 目录源 | Adobe控件 | 您的团队处理 |
| --- | --- | --- |
| 云基础结构或内部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 将批准的目录扩充应用于产品字段。 | 解决与其他摄取过程的冲突。 查看[目录覆盖和摄取](enrich-products/enrich-product-catalog.md#overrides-ingestion)。 |
| [!DNL Adobe Commerce Optimizer] | 将批准的目录扩充存储为图层。 基础目录保持不变。 | 正在配置包含[!DNL Adobe Brand Visibility]层的目录视图。 |
| 第三方商务平台 | 在[!DNL Adobe Commerce Optimizer]中存储批准的目录扩充并发出更新事件。 Adobe从不直接写入您的平台。 | 将目录提取到[!DNL Adobe Commerce Optimizer]中，并生成同步回集成，该集成可决定写入的内容、写入时间以及写入哪些字段。 |

对于每个源，PDP扩充仅在CDN边缘提供给AI代理，而不会更改您的目录、店面代码或商业后端。

## 抓取和机器人可读性 {#crawling}

目录和PDP分析假定与LLM相关的机器人可以访问您关注的URL，并且页面的结构决定了自动分析是可靠的。 这些因素可能会减少覆盖范围：

- 机器人规则阻止AI爬虫
- 身份验证或登录墙
- 地理分块
- 高度个性化

## 缩放 {#scale-limits}

目录过多和URL数量过多会增加抓取、分析和边缘部署压力。

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## 相关主题 {#related-topics}

- [集成概述](overview.md)
- [先决条件](prerequisites.md)
- [扩充概述](enrich-products/overview.md)
