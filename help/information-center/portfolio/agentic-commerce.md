---
title: 代理Commerce功能
description: 探索[!DNL Adobe Commerce]代理商务功能，以进行AI产品发现、对话式购物、产品数据扩充和品牌可见度。
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# 代理商务功能

Agentic commerce使用人工智能代理来帮助购物者发现和评估产品并转向购买。 购物者可以委托部分任务，并在需要做出决定时进行控制。 [!DNL Adobe Commerce]功能通过代理连接、对话式购物、产品数据扩充和品牌可见度支持此历程的不同部分。 可用操作取决于产品和部署。

## 连接AI代理

[!DNL Adobe Commerce]购物者MCP服务器基于模型上下文协议(MCP)，公开[!DNL Adobe Commerce]目录和店面功能作为兼容AI客户端的工具。 工程师可以使用这些工具来搜索产品、检索产品详细信息，并在支持的地方管理购物车。 这允许客户端使用[!DNL Adobe Commerce]，而无需直接调用其REST或GraphQL API。 可用的工具取决于部署和租户配置。

了解有关[购物者MCP服务器](../../shopper-mcp/overview.md)的详细信息。

## 支持对话式购物

[!DNL Brand Concierge]可以使用购物者MCP服务器工具进行产品发现和比较。 目录摄取使产品信息可供[!DNL Brand Concierge]使用，而购物者MCP服务器提供用于搜索目录和检索产品详细信息的工具。 在当前[!DNL Adobe Commerce]集成中，购物者继续前往店面将产品添加到购物车并完成结账。

详细了解[[!DNL Brand Concierge] 与Commerce](../../comm-bc-integration/overview.md)的集成。

## 改进品牌可见度

[!DNL AI Product Discovery]是本机[!DNL Adobe Commerce]功能，它为AI发现丰富了产品信息。 产品详细信息页面(PDP)扩充功能可为AI爬虫准备结构化产品事实，如属性、变体、选项、类别关系、定价和可用性。 它使用[!DNL Optimize at Edge]而不更改面向购物者的店面。 目录扩充可改进产品名称和描述，以符合购物者的意图。 商家在将建议应用到[!DNL Adobe Commerce]目录之前可以审核和批准建议，品牌治理规则可以指导建议的副本。 了解有关[[!DNL AI Product Discovery]](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/guide-overview)的更多信息。

[!DNL Adobe Brand Visibility]是与[!DNL Adobe Commerce]的集成，可帮助商家审查各种AI发现体验中的品牌和产品可见性机会。 集成因目录架构而异。 商家可以直接连接[!DNL Adobe Commerce]目录，或使用[!DNL Adobe Commerce Optimizer]作为第三方目录的中介。 详细了解[[!DNL Adobe Brand Visibility] 与Commerce](../../comm-abv-integration/overview.md)的集成。

## 功能如何匹配

这些功能支持客户历程的不同阶段。 AI产品发现和[!DNL Adobe Brand Visibility]帮助商家准备产品信息并提高AI发现体验中的产品可见性。 购物者MCP服务器向代理公开受支持的[!DNL Adobe Commerce]功能，[!DNL Brand Concierge]使用产品数据和购物者MCP服务器工具支持对话式产品发现。 它们共同支持发现和参与，以帮助客户在您的店面查找并最终购买产品。

有关更广泛的架构指导，请参阅[为购物者和AI代理设计商务平台](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md)。
