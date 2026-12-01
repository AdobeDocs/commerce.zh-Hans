---
title: 准备目录数据
description: 规划如何将第三方产品数据映射到[!DNL Adobe Commerce Optimizer]目录，以便[!DNL Adobe Brand Visibility]能够生成高质量的扩充。
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# 准备目录数据

[!DNL Adobe Brand Visibility]只能使用您发送的数据。 [!DNL Adobe Commerce Optimizer]中的完整目录可生成更好的扩充，并帮助AI代理将产品与购物者请求进行匹配。 发送任意数量的产品数据，而不仅仅是发送必填字段。

## 映射三种产品信息 {#map-information}

AI代理查找三种产品信息。 规划您的映射以涵盖每个映射：

| 种类 | 涵盖的内容 | 示例 | [!DNL Adobe Commerce Optimizer]字段 |
| --- | --- | --- | --- |
| 核心 | 基本事实 | 名称、价格、可用性、描述、品牌、类别 | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| 含义和意图 | 产品是什么样子以及它是给谁的 | 受众、材料、颜色、适合、关怀、兼容性、用例 | `attributes` （每个特征一个），`description` |
| 关系 | 产品关系 | 变体、类似产品、附件、捆绑包 | `configurations`, `links`, `bundles` |

从[!DNL Adobe Commerce Optimizer]沙盒中的一个区域设置和一组有限的产品开始，然后展开。

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## [!DNL Adobe Commerce Optimizer]如何组织目录数据 {#how-aco-organizes-data}

- 所有产品和价格数据都存储在一个基本目录中。
- 每个产品按目录源发送一次，由`source.locale`（如`en-US`）标识。 如果您以多种语言销售，请为每个区域设置发送每个产品的一个版本。
- 在发送产品之前，请为每个区域设置定义属性，包括代码、标签、数据类型以及搜索和列表行为。
- 类别、价格手册和价格与产品分开发送。
- 在[!DNL Adobe Commerce Optimizer]用户界面中创建的目录视图和策略控制读取目录时返回数据的目录源、层和子集。
- 摄取是异步的。 API接受您的请求(`{"status": "ACCEPTED", "acceptedCount": n}`)并在后台处理它。 使用[!UICONTROL Data Sync]页面确认数据已到达。

>[!IMPORTANT]
>
>按以下顺序发送实体：属性元数据、类别、产品、价格手册和价格。 产品引用属性和类别。 价格参考价格手册。

有关详细信息，请参阅[[!DNL Adobe Commerce Optimizer] 数据摄取API文档](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api)。

## 下一步 {#next-step}

[步骤1：摄取目录](ingest-catalog.md)
