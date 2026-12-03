---
title: 将[!DNL Adobe Brand Concierge]连接到Commerce
description: 在编辑器UI中将[!DNL Adobe Brand Concierge]连接到您的[!DNL Adobe Commerce]存储，查看预配置的Commerce技能，并在预览中测试结果。
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# 将[!DNL Adobe Brand Concierge]连接到Commerce

在[!DNL Adobe Brand Concierge]编辑器UI中将[!DNL Adobe Brand Concierge]连接到[!DNL Adobe Commerce]购物者MCP服务器。 然后，查看Commerce技能并在预览中进行测试。

>[!IMPORTANT]
>
>从[!DNL Adobe Brand Concierge]编辑器UI中，您只能在云基础结构或内部部署上为[!DNL Adobe Commerce]配置连接。 对于使用[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]的Commerce项目，请联系您的[!DNL Adobe Commerce]客户经理和Adobe实施团队以请求配置。

## 先决条件 {#prerequisites}

- 您的组织已配置[!DNL Adobe Brand Concierge]。 要获取访问权限，请联系您的Adobe客户团队。 请参阅[[!DNL Adobe Brand Concierge] 文档](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/home){target="_blank"}。
- 您的Commerce部署已配置[!DNL Catalog Service]和[!DNL Live Search]，并且满足剩余的[购物者MCP服务器先决条件](/help/shopper-mcp/prerequisites.md)。
- 您拥有要连接的Commerce环境的环境ID和公共Commerce服务连接器API密钥。 Commerce管理员可以同时提供这两个功能。 请参阅[识别您的环境](/help/shopper-mcp/connect.md#identify-environment)。

## 选择您的配置路径 {#deployment}

配置路径取决于部署Adobe Commerce项目的位置：

- 云基础结构或本地&#x200B;**上的**&#x200B;[!DNL Adobe Commerce]&#x200B;继续[连接到购物者MCP服务器](#connect)。
- **[!DNL Adobe Commerce as a Cloud Service]或[!DNL Adobe Commerce Optimizer]：**&#x200B;请联系您的[!DNL Adobe Commerce]帐户管理员以请求连接配置。  配置连接后，继续[查看Commerce技能](#review-skills)。

## 连接到购物者MCP服务器 {#connect}

1. 在[!DNL Adobe Brand Concierge]编辑器UI中，打开&#x200B;**[!UICONTROL Browse integrations]**。

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. 单击&#x200B;**[!UICONTROL Commerce MCP]**&#x200B;卡。

   将打开&#x200B;**[!UICONTROL Commerce MCP]**&#x200B;配置面板。

   编辑器UI的“浏览集成”页中的![Commerce MCP配置面板](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. 填写字段，然后单击&#x200B;**[!UICONTROL Done]**。 查看[连接字段](#fields)。

### 连接字段 {#fields}

| 字段 | 必填 | 描述 |
| --- | --- | --- |
| [!UICONTROL Instance name] | 是 | 在[!DNL Adobe Brand Concierge]中标识此Commerce连接的名称，如`Commerce MCP`。 |
| [!UICONTROL Environment ID] | 是 | Commerce环境ID 输入后，单击&#x200B;**[!UICONTROL Fetch details]**&#x200B;以加载网站、商店和商店视图选项。 |
| [!UICONTROL Website code] | 是 | 要连接的网站。 从列表中Select。 |
| [!UICONTROL Store code] | 是 | 要连接的存储。 从列表中Select。 |
| [!UICONTROL Store view code] | 是 | 要连接的存储视图。 它可确定购物者看到的区域设置和相关数据。 从列表中Select。 |
| [!UICONTROL API key] | 是 | 同一环境的公共Commerce服务连接器API密钥。 请勿输入私钥。 |
| [!UICONTROL Magento endpoint] | 否 | Commerce GraphQL URL，通常为商店基本URL加上`/graphql`。 |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## 查看Commerce技能 {#review-skills}

连接后，[!DNL Adobe Brand Concierge]将添加两种Commerce技能。 两者均是从模板中预配置的，因此在大多数情况下，您只需查看和接受每种技能即可。

![Adobe Commerce目录发现和Adobe Commerce产品比较技能卡，位于Browse技能页](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### 查看“目录发现”技能 {#catalog-discovery}

1. 在&#x200B;**[!UICONTROL Browse skills]**&#x200B;页面上，单击&#x200B;**[!UICONTROL Adobe Commerce Catalog Discovery]**。
1. 查看技能描述和说明，如果体验需要不同的行为，请编辑它们。
1. 接受配置。

### 查看产品比较技能 {#product-comparison}

1. 在&#x200B;**[!UICONTROL Browse skills]**&#x200B;页面上，单击&#x200B;**[!UICONTROL Adobe Commerce Product Comparison]**。
1. 查看技能描述和说明，如果体验需要不同的行为，请编辑它们。
1. 接受配置。

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## 测试集成 {#test}

使用预览以确认[!DNL Adobe Brand Concierge]从您的目录中返回正确的产品。

1. 打开预览。
1. 输入产品问题，如`Show me running shoes under $100`。
1. 确认返回的产品存在于连接的商店视图中，并且其名称和价格正确无误。

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

如果搜索未返回任何结果，请确认[!DNL Live Search]已启用，并且目录数据可用。 如果结果显示错误的产品或商店数据，请验证环境ID以及网站、商店和商店视图代码。 有关更多检查，请参阅[连接和工具](/help/shopper-mcp/troubleshooting.md#connection)。

## 相关主题 {#related}

- [[!DNL Adobe Brand Concierge]集成概述](overview.md)
- [购物者MCP服务器概述](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge]文档](https://experienceleague.adobe.com/zh-hans/docs/brand-concierge/content/home)
