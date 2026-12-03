---
title: 购物者MCP服务器先决条件
description: 查看将[!DNL Adobe Commerce]部署连接到Shopper MCP Server的Commerce服务、目录数据和访问要求。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# 先决条件

购物者MCP服务器通过Commerce服务（如目录、搜索和推荐服务）应答请求。 您设置的服务以及设置方式取决于您的部署。 对于每个部署，必须配置用例所需的服务并且正在使用中。 仅安装或包含服务是不够的。

按顺序完成以下步骤。

## 步骤1：确定部署类型 {#deployment}

| 部署 | Commerce服务 | 您设置的内容 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 已包含 | 跳过[步骤2](#catalog-data)。 [配置用例所需的服务](#services)。 |
| [!DNL Adobe Commerce Optimizer] | 已包含 | 跳过[步骤2](#catalog-data)。 [配置用例所需的服务](#services)。 |
| 云基础架构或内部部署中的[!DNL Adobe Commerce] | 单独安装 | [使目录数据可用](#catalog-data)，然后[配置用例所需的服务](#services)。 |

## 步骤2：使目录数据可用 {#catalog-data}

此步骤仅适用于云基础结构或内部部署上的[!DNL Adobe Commerce]。 选择一个选项：

| 选项 | 何时使用 |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | 您已经使用[!DNL Catalog Service]或打算使用。 |
| [购物者MCP目录启用模块](install-enablement-module.md) | 您想在不设置[!DNL Catalog Service]的情况下将目录数据导出到[!DNL Adobe Commerce] SaaS服务。 |

>[!IMPORTANT]
>
>购物者MCP目录启用模块与Adobe SaaS服务共享目录信息，包括产品、属性、价格和类别。 在安装之前，请确认您的组织批准此数据共享。

## 步骤3：配置所需的服务 {#services}

要求您的Commerce管理员配置用例所需的每项服务：

| 服务 | 它支持什么 | 使用者 |
| --- | --- | --- |
| 目录数据： [[!DNL Catalog Service]](/help/catalog-service/overview.md)或[购物者MCP目录启用模块](#catalog-data) （云基础结构或内部部署上的[!DNL Adobe Commerce]）。 包含在[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]中。 | 产品、类别和变量数据 | 所有产品发现工具 |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce])或[产品发现](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | 产品搜索、搜索Facet和类别搜索 | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. 请参阅[步骤4](#live-search)。 |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce])或[推荐](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | 产品推荐 | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) （[!DNL Adobe Commerce]在云基础结构或本地，[!DNL Adobe Commerce as a Cloud Service]） | 钱包付款，如[!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. 请参阅[设置 [!DNL Google Pay]](payments-integration.md)。 |

## 第4步：设置搜索 {#live-search}

搜索工具的行为取决于您的搜索设置：

| 您的搜索设置 | 结果 |
| --- | --- |
| 已配置[!DNL Live Search]或产品发现 | 购物者MCP服务器使用您的搜索配置，包括Facet、排名和促销规则。 AI代理会返回与购物者在您店面上看到的相同的结果。 |
| 未配置搜索服务 | 购物者MCP服务器回退到基本搜索。 结果可能与您的店面不同。 |
| 您使用的是其他搜索提供程序，如[!DNL Algolia] | 您无需设置[!DNL Live Search]。 使用[自定义工具](custom-tools/create-server.md)将提供商的API引入购物者MCP服务器，这些工具处于[早期访问](early-access.md)中。 |

为了获得一致的结果，即使您的店面没有使用[!DNL Live Search]，也需在Commerce管理员中对其进行配置。

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## 步骤5（可选）：安装购物者MCP身份验证启用模块 {#authentication}

仅当代理需要为已登录的购物者（例如经过身份验证的结帐）执行操作时，并且仅在云基础架构或内部部署的[!DNL Adobe Commerce]上安装此模块。 模块不提供目录数据。 请参阅[当您需要此模块时](authentication/install-module.md#when-needed)。

- [!DNL Adobe Commerce as a Cloud Service]包含该模块的功能。 转到[设置购物者身份验证](authentication.md)。
- [!DNL Adobe Commerce Optimizer]不使用模块。 请参阅[为Adobe Commerce Optimizer设置购物者身份验证](authentication/aco-merchant.md)。

## 获取访问权限 {#request-access}

产品发现和购物车管理功能现已正式推出。 参与提前访问计划的客户可以使用结帐和自定义工具。 若要加入，请参阅[提前访问](early-access.md)。

Adobe为您的租户和环境分配端点和连接详细信息。 要获取这些信息，请联系您的[!DNL Adobe Commerce]代表。 在使用生产环境之前，请先在非生产环境中测试。

## 后续步骤 {#next-step}

| 部署 | 下一步 |
| --- | --- |
| 云基础架构或内部部署中的[!DNL Adobe Commerce] | 如果在步骤2中选择了模块，请[安装购物者MCP目录启用模块](install-enablement-module.md)。 对于已登录的购物者，[安装购物者MCP身份验证启用模块](authentication/install-module.md)。 然后[连接到购物者MCP服务器](connect.md)。 |
| [!DNL Adobe Commerce as a Cloud Service] | 对于已登录的购物者，[设置购物者身份验证](authentication.md)。 然后[连接到购物者MCP服务器](connect.md)。 |
| [!DNL Adobe Commerce Optimizer] | [连接到购物者MCP服务器](connect.md)。 |
