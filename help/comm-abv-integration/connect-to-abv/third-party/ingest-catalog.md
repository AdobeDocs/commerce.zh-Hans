---
title: 步骤1：摄取目录
description: 生成或部署将第三方商务目录发送到[!DNL Adobe Commerce Optimizer]的引入应用程序，然后创建目录视图。
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 步骤1：摄取目录

在[!DNL Adobe App Builder]中生成或部署一个从您的平台读取产品数据并将其发送给[!DNL Adobe Commerce Optimizer]的引入应用程序。 然后，创建[!DNL Adobe Brand Visibility]和您的同步回溯应用程序用来读取目录的目录视图。

开始之前，[准备您的目录数据](prepare-catalog-data.md)。

![目录摄取应用程序模式](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## 选择您的方法 {#choose-approach}

| 您的平台 | 方针 |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | 使用GitHub上提供的[!DNL Adobe Commerce Optimizer] SFCC Starter Kit ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit))和[!DNL Adobe Commerce Optimizer] SFCC Cartridge ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges))。 |
| [!DNL SAP Commerce] | 预建连接器计划于2026年12月初推出。 |
| 任何其他平台 | 使用[!DNL Adobe Commerce Optimizer] SDK在App Builder中构建您自己的摄取应用程序。 使用SFCC Starter Kit作为参考。 |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## 构建引入应用程序 {#build-ingestion-app}

1. **配置SDK。** 使用TypeScript SDK (`@adobe-commerce/aco-ts-sdk`)或Java SDK。 使用凭据、租户ID、区域和环境配置客户端。 SDK提供了产品、产品元数据、类别、价格手册和价格的创建、更新和删除方法。
1. **映射您的数据。** 将平台数据映射到[!DNL Adobe Commerce Optimizer]架构，包括字段、自定义属性、图像角色、变量和`variantReferenceId`、类别路由和区域设置。 将映射保留在代码中的一个位置，以便轻松更新。
1. **按以下顺序发送实体：**&#x200B;属性元数据、类别、产品、价格手册和价格。
1. **实施同步模式。** 大多数引入应用程序提供以下三项：

   | 模式 | 使用它可以 |
   | --- | --- |
   | 完全同步 | 首次加载整个目录或重建该目录。 |
   | 增量同步 | 仅发送自上次运行以来发生更改的内容。 使用App Builder警报触发器进行计划，并与目录更改的频率匹配。 Salesforce引用每小时运行一次，时间是每小时的15分钟。 |
   | 按需同步 | 发送特定的SKU列表，以进行测试和修复。 |

1. **检测增量同步的更改。** 使用上次修改的时间戳、更改跟踪作业、导出文件或Webhook。 Salesforce引用使用墨盒来跟踪已更改的对象，并通过自定义API公开这些对象。

## 验证引入 {#verify-ingestion}

1. 在[!DNL Adobe Commerce Optimizer]中，转到&#x200B;**[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**。
1. Select您发送的目录源（区域设置）。
1. 检查最近接收的产品和产品的总数。
1. 搜索SKU并打开其JSON数据，以确认字段和属性已按预期到达。

## 创建目录视图 {#create-catalog-view}

在[!DNL Adobe Commerce Optimizer]用户界面中，为您发送的目录源创建目录视图。 包括[!DNL Adobe Brand Visibility]层，以便通过视图读取产品时返回扩充的名称和描述。

记下目录视图ID。 在步骤2和步骤3中需要它。

## 下一步 {#next-step}

[步骤2：同步回扩充的数据](sync-back.md)
