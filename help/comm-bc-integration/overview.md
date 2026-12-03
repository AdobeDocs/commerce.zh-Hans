---
title: '[!DNL Adobe Brand Concierge]集成概述'
description: 了解[!DNL Adobe Brand Concierge]如何使用Shopper MCP服务器将您的[!DNL Adobe Commerce]目录引入对话式产品发现和比较。
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# [!DNL Adobe Brand Concierge]集成概述

[!DNL Adobe Brand Concierge]是一个Adobe应用程序，用于在您的网站上构建品牌内对话体验。 购物者会用自然语言提问，并且[!DNL Adobe Brand Concierge]会用您品牌的内容和产品来回答。 有关详细信息，请参阅[[!DNL Adobe Brand Concierge] 文档](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/home)。

[!DNL Adobe Commerce]与[!DNL Adobe Brand Concierge]集成以：

- 使大型复杂产品目录可用于个性化的发现和参与。
- 实时提供准确的定价和库存数据，以便购物者能够做出明智的购买决策。
- 使用上下文内签出（[即将推出](#upcoming)）推动无摩擦转换。
- 通过购买后支持和未来建议（[即将推出](#upcoming)）建立长期品牌忠诚度。

通过这种集成，购物者可以在您的目录中找到产品，并使用您的实时产品数据在对话中比较它们。

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge]编辑器UI只能在云基础结构或本地为[!DNL Adobe Commerce]配置连接。 如果您使用[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]，请不要自己配置连接。 请联系您的[!DNL Adobe Commerce]客户经理，Adobe实施团队将为您配置连接。

## 集成的工作方式 {#how-it-works}

[!DNL Adobe Brand Concierge]通过[购物者MCP服务器](/help/shopper-mcp/overview.md)连接到[!DNL Adobe Commerce]。 Brand Concierge使用服务器的模型上下文协议(MCP)工具检索目录数据。 它不会直接调用底层REST或GraphQL API。

[!DNL Adobe Brand Concierge]将代理可执行的操作组织为&#x200B;*技能*。 每个Commerce技能都使用一个或多个购物者MCP服务器工具。

![[!DNL Adobe Commerce]通过购物者MCP服务器](assets/comm-smcp-bc.png){width="500" zoomable="yes"}连接到[!DNL Adobe Brand Concierge]

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## 可用技能 {#skills}

| 技能 | 对购物者有什么作用 | 购物者MCP服务器工具 |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | 按关键字或属性查找产品，查找变体并返回产品的完整详细信息。 | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | 并排比较两个或多个产品。 | `product_data` |

目录发现使用搜索工具，因此必须配置[!DNL Live Search]。 请参阅[购物者MCP服务器先决条件](/help/shopper-mcp/prerequisites.md#live-search)。

“目录发现”技能使用搜索工具在Commerce目录中查找产品。 这些工具依赖于[!DNL Live Search]，在使用技能之前必须先配置它。 请参阅[购物者MCP服务器先决条件](/help/shopper-mcp/prerequisites.md#live-search)。

## 即将推出的功能 {#upcoming}

Adobe计划将这些功能添加到[!DNL Adobe Brand Concierge]的Commerce集成：

- 对话中的购物车和结帐
- 购买后支持
- 产品推荐

目前，购物者在您的店面完成购买。 当他们准备好购买时，[!DNL Adobe Brand Concierge]会将他们链接到产品页面，他们可以在其中将商品添加到购物车并结账。

## 下一步 {#next-step}

[连接 [!DNL Adobe Brand Concierge] 到Commerce](connect.md)
