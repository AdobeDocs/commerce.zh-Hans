---
title: 购物者MCP服务器概述
description: 了解购物者MCP服务器如何让AI助手搜索您的[!DNL Adobe Commerce]目录、管理购物车和结帐购物者，以及每个部署支持哪些工具。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# 购物者MCP服务器概述

[!DNL Adobe Commerce]购物者MCP服务器允许兼容的AI助手使用模型上下文协议(MCP)工具进行目录发现、购物车管理和结账。 它将现有Commerce功能公开给任何兼容的代理或客户端，包括[[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md)，因此客户端不需要直接调用基础REST或GraphQL API。

购物者MCP服务器在云基础结构或内部部署、[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]上支持[!DNL Adobe Commerce]。

## 工作原理 {#how-it-works}

MCP客户端通过HTTP向为目标环境配置的购物者MCP服务器端点发送JSON-RPC 2.0请求。 请求标头标识租户和环境，并指定数据范围：云或本地上[!DNL Adobe Commerce]的网站、商店和商店视图，或[!DNL Adobe Commerce as a Cloud Service with CCDM]和[!DNL Adobe Commerce Optimizer]的目录视图。 购物者MCP服务器使用此上下文处理请求，然后：

- 响应来自Commerce服务（如目录、搜索和推荐服务）的产品发现请求。
- 将购物车和结账请求路由到您的Commerce后端。
- 将[自定义工具](custom-tools/create-server.md)的请求转发到您注册的[!DNL Adobe App Builder]服务器。

## 用例 {#use-cases}

兼容的代理可以使用可用的工具来支持以下店面方案：

- **查找产品。** 解释购物者的请求，搜索目录，并通过过滤器或类别上下文优化结果。
- **评估产品。** 检索产品详细信息和可配置变体，总结产品之间的差异，如果配置了推荐，则推荐相关产品。
- **管理购物车。** 将产品添加到访客购物车，显示内容和总计、更改数量以及删除项目。
- **作为来宾签出** （[提前访问](early-access.md)）。 收集访客结账详细信息、提供送货和付款选项，并在购物者确认后下订单。 查看[来宾结帐的呼叫顺序](tools-reference.md#guest-checkout)。 要接受[!DNL Google Pay]，请参阅[设置 [!DNL Google Pay]](payments-integration.md)。
- **作为登录购物者签出** （[提前访问](early-access.md)）。 购物者从代理登录后，使用其购物车、地址和帐户结帐并查找订单。 请参阅[设置购物者身份验证](authentication.md)。

有关每个方案背后的工具和依赖关系，请参阅[工具引用](tools-reference.md)。

以下视频演示了使用购物者MCP服务器将产品发现、购物车管理和结帐功能集中到一个对话中的演示购物助手。

>[!VIDEO](https://video.tv.adobe.com/v/3492322?captions=chi_hans)

## 按部署显示的可用性 {#availability}

| 工具组 | 云基础架构或内部部署中的[!DNL Adobe Commerce] | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [产品发现](tools-reference.md#product-discovery) | 正式发布 | 正式发布 | 正式发布 |
| [购物车管理](tools-reference.md#cart-management) | 正式发布 | 正式发布 | 不可用（[!DNL Adobe Commerce Optimizer]没有Commerce事务后端）。 使用基于第三方商务系统的API构建的[自定义工具](custom-tools/create-server.md)（计划）。 |
| [签出](tools-reference.md#checkout) | [提前访问](early-access.md) | [提前访问](early-access.md) | 不可用（[!DNL Adobe Commerce Optimizer]没有Commerce事务后端）。 使用基于第三方商务系统的API构建的[自定义工具](custom-tools/create-server.md)（计划）。 |
| [自定义工具](custom-tools/create-server.md) | [提前访问](early-access.md) | [提前访问](early-access.md) | 已计划 |

工具可用性还取决于功能启用和租户配置。 您连接的实时`tools/list`响应是权威的。 有关提前访问功能以及如何请求邀请，请参阅[提前访问](early-access.md)。

## 地区可用性 {#regions}

| 部署 | 支持的区域 | 其他区域 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 北美洲(NA)、欧洲联盟(EU)、澳大利亚(AU)、英国(UK)、新加坡(SG)、印度(IN)和日本(JP) | 即将推出 |
| [!DNL Adobe Commerce Optimizer] | 北美洲(NA)、欧洲联盟(EU)、澳大利亚(AU)、英国(UK)、新加坡(SG)、印度(IN)和日本(JP) | 即将推出 |
| 云基础架构或内部部署中的[!DNL Adobe Commerce] | 北美(NA) | 所有区域均通往北美 |

结账和支付工具仅在北美(NA)、欧盟(EU)、英国(UK)、新加坡(SG)和澳大利亚(AU)可用于提前接入。 在印度(IN)和日本(JP)尚未提供这些服务，包括用于早期访问。 请参阅[提前访问](early-access.md#regions)。

## 快速入门 {#get-started}

按照部署路径进行操作。 有关每个步骤的详细信息，请参阅[先决条件](prerequisites.md)。

| 部署 | 路径 |
| --- | --- |
| 云基础架构或内部部署中的[!DNL Adobe Commerce] | &#x200B;1. 完成[先决条件](prerequisites.md).<br>2。 可选，对于经过身份验证的签出： [安装购物者MCP身份验证启用模块](authentication/install-module.md)，然后[设置购物者身份验证](authentication.md)。<br>3。 [连接到购物者MCP服务器](connect.md)。 |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. 完成[先决条件](prerequisites.md).<br>2。 可选，对于经过身份验证的签出： [设置购物者身份验证](authentication.md)。<br>3。 [连接到购物者MCP服务器](connect.md)。 |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. 完成[先决条件](prerequisites.md).<br>2。 [连接到购物者MCP服务器](connect.md)。<br>3。 可选，用于签出：生成调用第三方商务系统的签出API的[自定义工具](custom-tools/create-server.md)，然后[为自定义工具设置购物者身份验证](authentication/aco-merchant.md)和[设置您的AI代理](authentication/aco-agent.md)。 已计划[!DNL Adobe Commerce Optimizer]的自定义工具。 |

在云基础架构上的[!DNL Adobe Commerce]或内部部署和[!DNL Adobe Commerce as a Cloud Service]上，您还可以[为特定于业务的功能](custom-tools/create-server.md)创建自定义工具。

## 相关文档 {#related}

- [将 [!DNL Adobe Brand Concierge] 与Commerce集成](/help/comm-bc-integration/overview.md)
- [设置Commerce服务](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [店面](/help/information-center/storefronts/overview.md)
