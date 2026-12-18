---
title: 购物者MCP服务器早期访问计划
description: 了解哪些购物者MCP服务器功能处于早期访问状态、在哪里可用，以及如何请求结帐邀请和自定义工具。
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 3b5861fd4ff44655e8ecf53de50bbe61aaa146ec
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---

# 抢先体验计划

产品发现和购物车管理现已推出，无需注册。 此页面上的功能可提前访问，因此您需要先收到加入提前访问计划的邀请，然后才能使用它们。

## 早期访问功能 {#capabilities}

| 功能 | 其中包含的内容 | 支持的部署 |
| --- | --- | --- |
| [结帐和付款](tools-reference.md#checkout) | 访客结账工具，包括送货、帐单和支付方式选择、订单放置和访客订单查找。 查看[!DNL Google Pay]的[设置 [!DNL Google Pay]](payments-integration.md)。 | 云基础结构或内部部署上的[!DNL Adobe Commerce]，[!DNL Adobe Commerce as a Cloud Service] |
| [自定义工具](custom-tools/create-server.md) | 您自己的工具，基于[!DNL Adobe App Builder]构建并在购物者MCP服务器中注册。 使用自定义工具添加特定于业务的功能，或从其他提供商（如第三方搜索服务）引入API。 | 云基础结构或本地[!DNL Adobe Commerce as a Cloud Service]上的[!DNL Adobe Commerce]。 计划支持[!DNL Adobe Commerce Optimizer]的自定义工具。 |

## 地区可用性 {#regions}

结账和支付工具仅在北美(NA)、欧盟(EU)、英国(UK)、新加坡(SG)和澳大利亚(AU)可用于提前接入。 在印度(IN)和日本(JP)尚未提供这些服务，包括用于早期访问。

对于[支持的部署](#capabilities)，在购物者MCP服务器可用的每个区域都可以使用自定义工具提前访问。 查看[区域可用性](overview.md#regions)。

## 请求提前访问 {#request}

若要请求邀请，请向[commerceeap@adobe.com](mailto:commerceeap@adobe.com)发送一封电子邮件，其中包含：

- 要使用的功能：结帐、自定义工具或两者
- 您的部署类型
- 您的目标环境，以及它是生产环境还是非生产环境
- 您的预期用例

Adobe团队提供了后续步骤和资格要求。 注册后，请先在非生产环境中测试早期访问功能，然后再将其用于生产。
