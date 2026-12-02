---
title: 步骤2：重新同步扩充数据
description: 构建一个回同步应用程序，用于侦听[!DNL Adobe Commerce Optimizer]目录事件并将扩充的产品名称和描述写入您的第三方平台。
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# 步骤2：同步回扩充的数据

当您在[!DNL Adobe Brand Visibility]中审批目录扩充时，它将被写入名为[!DNL Adobe Brand Visibility]的层中的[!DNL Adobe Commerce Optimizer]。 您的基础目录保持不变。 同步回溯应用程序（[!DNL Adobe App Builder]中的[!DNL Adobe I/O Runtime]操作）侦听目录事件，读取扩充的产品，并将更改的字段写入平台。

![目录同步回送应用程序模式](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## 确定丰富数据的去向 {#decide-destination}

请在构建之前回答以下问题：

| 问题 | 为什么它很重要 |
| --- | --- |
| 哪个字段收到扩充描述？ | 许多平台都有简短、长和元描述。 选择您的店面在产品页面上显示的字段。 |
| 如何存储区域设置，以及更新是否会替换或合并这些区域设置？ | 确定是否必须在每次写入时发送回所有区域设置。 |

## 构建回同步应用程序 {#build-sync-back-app}

1. **订阅目录事件。** 在[!DNL Adobe Developer Console]项目与运行时操作所在的工作区中，添加事件注册：

   - 事件提供程序： `Commerce SaaS Catalog Events`
   - 事件： `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - 交付方法：指向同步回操作的运行时操作

   该事件仅为通知。 它标识SKU、目录来源和更改类型，但不包含产品内容。

1. **筛选事件。** 信息源涵盖租户上的每个产品变更，而不仅仅是扩充。 仅当`instanceId`与您的租户ID匹配并且层为[!DNL Adobe Brand Visibility]时才处理事件。 忽略所有其他。

1. **阅读扩充的产品。** 通过目录视图查询[!DNL Adobe Commerce Optimizer]推销GraphQL API。 `AC-View-ID`标题选择视图，该视图确定返回的区域设置和层：

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **映射、比较和写入。**

   - 将[!DNL Adobe Commerce Optimizer]区域设置和字段映射到您选择的平台区域设置和字段。
   - 从平台中读取当前值。 仅写入不同的字段。 如果没有任何变化，则什么也不做。
   - 仅编写受影响的区域设置。 如果您的平台API在更新时替换了整个本地化字段，请发送回所有未更改的其他区域设置值，以便它们不会被删除。
   - 按照平台的要求对文本进行转义或设置格式，如在描述字段中输入HTML 。

## 处理回滚 {#handle-rollback}

当您在[!DNL Adobe Brand Visibility]中回滚扩充时，[!DNL Adobe Commerce Optimizer]将删除层并发送删除事件。 将其视为更新：再次通过目录视图读取产品，这会返回您的原始基值，然后写回这些值。

## 下一步 {#next-step}

[步骤3：连接 [!DNL Adobe Commerce Optimizer] 到 [!DNL Adobe Brand Visibility]](../optimizer.md)
