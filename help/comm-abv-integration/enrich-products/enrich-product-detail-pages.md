---
title: 产品详细信息页面扩充
description: 了解[!DNL Adobe Brand Visibility]如何使用您连接的目录来查找对AI代理隐藏的产品详细信息，并在CDN边缘提供扩充的产品页面。
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# 产品详细信息页面扩充

产品详细信息页面(PDP)扩充机会查找AI代理无法访问所连接目录中所有可用产品详细信息的产品页面。 它将AI代理可读取的店面内容与您的目录数据进行比较，并显示缺少的属性、变体和产品特征。

部署PDP优化时，它将通过CDN边缘的Edge[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/resources/optimize-at-edge/overview)上的优化进行交付，并且仅提供给AI代理。 购物者会看到您的页面未更改，并且您的目录、店面代码和商务后端未修改。

每个[目录源](../overview.md#supported-sources)的PDP扩充工作方式相同。

要查看和部署建议，请参阅[!DNL Adobe Brand Visibility]文档中的[丰富产品详细信息页面](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages)。

## 验证已部署的优化 {#verify}

1. 在[!DNL Adobe Brand Visibility]中，打开机会并转到&#x200B;**[!UICONTROL Fixed Suggestions]**。
1. 找到状态为&#x200B;**[!UICONTROL Optimized]**&#x200B;的页面，然后单击&#x200B;**[!UICONTROL View Live]**。
1. 点选面向购物者的产品页面以确认它未更改。

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## 回滚优化 {#rollback}

在[!DNL Adobe Brand Visibility]中回滚优化。 边缘将停止提供扩充版本，并且AI代理将接收您的原始页面。
