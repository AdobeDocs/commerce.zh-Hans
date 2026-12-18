---
title: 连接到购物者MCP服务器
description: 通过标识环境、设置所需标头、初始化会话和验证工具，将MCP客户端连接到购物者MCP服务器。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# 连接到购物者MCP服务器

将您的MCP客户端连接到分配给您的环境的购物者MCP服务器端点，发送所需的标头，并验证是否返回了预期的工具和目录数据。

## 开始之前 {#before-you-begin}

- 验证您的部署是否满足[先决条件](prerequisites.md)。
- 对于购物车、订单和帐户工具，[设置购物者身份验证](authentication.md)。 在[!DNL Adobe Commerce Optimizer]上，[为自定义工具](authentication/aco-merchant.md)设置购物者身份验证。
- 使用支持HTTP POST和JSON-RPC 2.0的MCP客户端。
- 在非生产环境中启动。

## 步骤1：识别环境 {#identify-environment}

查找要连接的Commerce实例和环境的标识符。 数据空间和租户是隔离的，因此请勿跨环境重用标识符。

| 部署 | 标识符 | 在何处查找它 |
| --- | --- | --- |
| 云基础架构或内部部署中的[!DNL Adobe Commerce] | 环境ID或SaaS数据空间ID (UUID) | 在Commerce Admin中，转到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**，然后选择生产或非生产数据空间。 |
| [!DNL Adobe Commerce as a Cloud Service] | 租户ID或实例ID（短、非UUID值）和单元格ID | 在[!DNL Commerce Cloud Manager]中，或者在Storefront GraphQL终结点或`config.json`的租户区段中。 单元格ID是您的区域。 例如，在北美为`na1`，欧洲为`eu1`。 |
| [!DNL Adobe Commerce Optimizer] | 分配的租户或实例标识符，以及视图标识符(`X-View-Id`) | 与您的[!DNL Adobe Commerce]代表确认这两个值。 |

## 步骤2：获取端点 {#get-endpoint}

使用分配给您的租户和环境的端点。 下列阵列仅供参考。 您分配的端点具有权威性。

| 部署 | 端点模式 |
| --- | --- |
| 云基础结构或本地（生产）上的[!DNL Adobe Commerce] | `https://commerce-storefront.adobe.io/mcp` |
| 云基础结构或本地（沙盒）上的[!DNL Adobe Commerce] | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] （`<cell-id>`是您的地区，如`na1`） | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] （生产） | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] （沙盒） | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### 按区域和环境列出的端点 {#endpoints}

[!DNL Adobe Commerce as a Cloud Service]和[!DNL Adobe Commerce Optimizer]使用以下MCP注册表和MCP身份验证服务器端点进行购物者身份验证。 有关购物者MCP服务器端点，请参阅此步骤中的表。

| 服务 | 生产 | 沙盒 |
| --- | --- | --- |
| MCP注册表GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`，其中`<region>`是您所在地区的双字母代码。 查看[按区域](#registry-endpoints)列出的MCP注册表端点。 | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP身份验证服务器回调 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

沙盒环境仅在北美(NA)可用，因此每个区域都使用北美沙盒端点。

#### 按区域列出的MCP注册表端点 {#registry-endpoints}

对租户的区域使用生产端点：

| 区域 | 生产MCP注册GraphQL API |
| --- | --- |
| 北美(NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 欧洲联盟（欧盟） | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 英国（英国） | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 新加坡（新加坡） | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 澳大利亚（澳大利亚） | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 印度（英寸） | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 日本(JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## 步骤3：收集标头值 {#headers}

在Commerce管理员的&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL All Stores]**&#x200B;下查找网站、商店和商店视图代码。 完全按照配置复制每个值。

如果您使用带有[!DNL Adobe Brand Concierge]的Shopper MCP Server，则会自动检索网站、商店和商店视图代码。

| 页眉 | 描述 | 应用于 |
| --- | --- | --- |
| `X-Environment-Id` | 来自[步骤1](#identify-environment)的标识符。 | 所有部署均需要 |
| `X-Website-Code` | 目标网站。 常见默认值为`base`。 | 所有部署均需要 |
| `X-Store-Code` | 要定位的存储组。 | 所有部署均需要 |
| `X-Store-View-Code` | 确定返回的区域设置和相关存储视图数据的存储视图。 | 所有部署均需要 |
| `X-View-Id` | 用于租户路由的视图标识符。 | 仅[!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | 用于生产或沙盒环境的公共Commerce服务连接器API密钥。 | [!DNL Adobe Commerce]仅在云基础架构或内部部署 |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL，通常为商店基本URL加上`/graphql`。 将购物车和结账请求路由到Commerce后端。 | [!DNL Adobe Commerce]仅在云基础架构或内部部署 |
| `X-Customer-Group` | 客户组ID。 如果忽略，则默认为`0`。 | 可选 |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | 代理凭据、购物者会话和注册表查找。 需要`X-Mcp-Registry: true`才能加载商人的自定义工具。 请参阅[为购物者身份验证设置AI代理](authentication/aco-agent.md#headers)。 | 仅[!DNL Adobe Commerce Optimizer]购物者身份验证 |

>[!WARNING]
>
>`X-Api-Key`是公钥，而不是Commerce Services Connector密钥对的私钥。 请勿在MCP请求标头中放入私钥或其他密钥。

## 步骤4：初始化连接 {#initialize}

发送带有所需标头的`initialize`请求。 将占位符替换为环境的值，并在部署需要时添加`X-Api-Key`、`X-Magento-Admin-Endpoint`或`X-View-Id`。

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

存储返回的`Mcp-Session-Id`，并将其包含在MCP客户端所需的以后请求中。

## 步骤5：验证连接 {#verify}

1. 调用`tools/list`并确认出现预期的工具。

   工具集因部署、功能启用和租户配置而异。 查看[部署可用性](overview.md#availability)。

1. 发送基本`product_search`请求。
1. 确认响应包含[!DNL Adobe Commerce Optimizer]的预期存储视图或目录视图中的产品。

此外，请确认以下各项：

- 环境或租户ID以及网站、商店和商店视图代码与预期商店匹配。
- 目录同步已完成。
- 如果启用了[!DNL Product Recommendations]，则`product_recommendations`返回结果。
- 购物车和结账工具仅在非生产环境中进行测试。

如果检查失败，请参阅[疑难解答](troubleshooting.md)。

## 可选：通过自定义域路由 {#custom-domain}

您可以使用CDN反向代理公开您控制的域（如`https://yourdomain.com/mcp`）上的MCP端点。 配置代理以将`/mcp`路径路由到Adobe分配的端点，并传递或设置所需的标头。

与您的CDN提供商和[!DNL Adobe Commerce]代表协调设置，然后验证端点、标头和TLS配置。

## 后续步骤 {#next-steps}

- 查看[工具引用](tools-reference.md)。
- [为特定于业务的功能创建自定义工具](custom-tools/create-server.md)。
