---
title: 设置购物者身份验证
description: 允许购物者从AI代理登录到其[!DNL Adobe Commerce]帐户，以便购物者MCP服务器可以代表他们管理购物车、订单和配置文件。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# 设置购物者身份验证

购物者身份验证允许购物者从AI代理登录到其[!DNL Adobe Commerce]帐户，以便该代理能够以登录购物者的身份向购物者MCP服务器发送请求。

[!DNL Adobe Commerce]用作OAuth 2.0授权服务器。 购物者始终在您的店面登录，因此代理不会看到购物者的密码：

1. 代理将购物者发送到您的店面登录页面。
1. 购物者登录或创建帐户。
1. [!DNL Adobe Commerce]向代理返回一次性授权码。
1. 代理交换访问令牌和刷新令牌的代码。
1. 购物者MCP服务器使用访问令牌调用[!DNL Adobe Commerce] GraphQL API。 令牌只能调用其作用域涵盖的GraphQL操作。

该流使用通过PKCE（代码交换的验证密钥）授予的OAuth 2.0授权代码。 产品发现不需要购物者身份验证。

>[!NOTE]
>
>在[!DNL Adobe Commerce Optimizer]上，购物者登录您自己的OAuth 2.0授权服务器，只有您的自定义工具会收到购物者的令牌。 请参阅[为Adobe Commerce Optimizer设置购物者身份验证](authentication/aco-merchant.md)，对于代理生成器[为购物者身份验证设置AI代理](authentication/aco-agent.md)。

## 开始之前 {#before-you-begin}

- 验证您的部署是否满足[先决条件](prerequisites.md)。
- 确保通过HTTPS提供您的店面和[!DNL Adobe Commerce]实例。
- 仅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"} [安装购物者MCP身份验证启用模块](authentication/install-module.md)。
- 确保您的管理员角色可以访问购物者MCP页。 有权访问所有资源（如&#x200B;**[!UICONTROL Administrators]**）的角色已具有访问权限。 自定义角色不会自动接收新资源。 请参阅[管理员权限](#admin-permissions)。

## 管理员权限 {#admin-permissions}

购物者MCP在角色资源树的顶级添加&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;资源。 要将其授予自定义角色，请转到&#x200B;**[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**，打开该角色，然后在&#x200B;**[!UICONTROL Role Resources]**&#x200B;选项卡上选择资源。 查看[用户角色](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/user-accounts/permissions-user-roles)。

>[!NOTE]
>
>[!BADGE 仅限SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于Adobe Commerce as a Cloud Service项目（Adobe管理的SaaS基础架构）。"}每个实例都包含默认角色。 **[!UICONTROL Administrators (Default)]**&#x200B;和&#x200B;**[!UICONTROL Integrations (Default)]**&#x200B;有权访问所有资源，包括&#x200B;**[!UICONTROL Agentic Commerce]**。 **[!UICONTROL Developers (Default)]**&#x200B;和&#x200B;**[!UICONTROL Users (Default)]**&#x200B;不包含&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;资源。 不能重命名或删除默认角色，但可以按相同方式编辑其资源。 在单击&#x200B;**[!UICONTROL Save Role]**&#x200B;之前，打开&#x200B;**[!UICONTROL Role Info]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL Verify Identity with Adobe IMS]**&#x200B;旁边的&#x200B;**[!UICONTROL Confirm Identity]**。 在验证Adobe身份之前，不会保存角色。

| 资源 | 授予对的访问权限 | 资源ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL OAuth 2.0 Clients]**&#x200B;页面 | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | **[!UICONTROL Shopper MCP]**&#x200B;页面和&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]**&#x200B;和&#x200B;**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]**&#x200B;资源在Commerce配置页面上显示“购物者MCP”和“OAuth2”部分，但它们不授予对页面本身的访问权限。 要打开配置页面(**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**)，角色还需要同名的核心资源。 角色资源树中的Select。

角色更改将在用户下次登录时生效。 更改角色后，请具有该角色的用户注销并重新登录。

这些页面位于不同的菜单中，具体取决于管理员UI：

| 管理员UI | OAuth 2.0客户端 | 购物者MCP |
| --- | --- | --- |
| Unified Shell UI [!BADGE 仅限SaaS]{type=Positive tooltip="仅适用于Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer项目（Adobe管理的SaaS基础架构）。"} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| 经典UI | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## 步骤1：注册OAuth 2.0客户端 {#register-client}

OAuth 2.0客户端标识请求购物者访问权限的应用程序。

1. 在Commerce管理员中，打开&#x200B;**[!UICONTROL OAuth 2.0 Clients]**&#x200B;页面。 有关菜单路径，请参阅[管理员权限](#admin-permissions)。

1. 单击&#x200B;**[!UICONTROL New Client]**。

1. 输入&#x200B;**[!UICONTROL Name]**。 新客户端处于活动状态。

1. 在&#x200B;**[!UICONTROL Redirect URIs]**&#x200B;中，每行输入一个URI。 每个请求的重定向URI必须完全匹配其中一个值。

   每个URI必须是绝对的，并且没有片段(`#`)。 将`localhost`、`127.0.0.1`或`[::1]`上的`https`、`http`用于本地测试，或者将专用方案（如`com.example.app:`）用于本机应用程序。

1. 在&#x200B;**[!UICONTROL Allowed Scopes]**&#x200B;中，选择客户端可以请求的作用域。 查看[范围](#scopes)。

1. 单击&#x200B;**[!UICONTROL Save Client]**。

   ![OAuth 2.0客户端表单](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. 从确认消息中复制&#x200B;**[!UICONTROL Client ID]**&#x200B;和客户端密钥。

>[!WARNING]
>
>客户端密钥只显示一次。 将其存储在密钥管理器中。 切勿将其放在店面代码、MCP请求标头或源代码控制中。

>[!IMPORTANT]
>
>当顾客通过Headless店面登录时，不会要求顾客在同意屏幕上进行批准。 注册客户即会批准每个登录购物者的购物请求。 仅注册您信任的客户端，并仅授予所需的作用域。

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### 范围 {#scopes}

| 范围 | 允许代理 |
| --- | --- |
| `cart_read` | 阅读购物者的购物车 |
| `cart_write` | 添加、更新和删除购物车项目并签出 |
| `customer_orders_read` | 阅读购物者的订单 |
| `customer_profile_read` | 阅读购物者的帐户信息 |
| `customer_profile_write` | 更新购物者的帐户信息 |
| `customer_addresses_read` | 读取购物者的地址 |
| `customer_addresses_write` | 添加、更新和删除购物者的地址 |
| `wishlist_read` | 阅读购物者的愿望清单 |

访问令牌只能调用绑定到其作用域的GraphQL操作。 由于`graphql-authorization`错误，所有其他操作均被拒绝。 目录、存储和CMS查询不需要范围。

## 步骤2：配置店面设置 {#storefront-settings}

购物者MCP服务器接收每个商店视图的店面URL和策略URL。 Commerce使用登录URL将购物者发送到正确的登录页面。

1. 在Commerce管理员中，转到&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**。

1. 在&#x200B;**[!UICONTROL Scope]**&#x200B;选择器中Select商店视图。

1. 展开&#x200B;**[!UICONTROL Storefront]**&#x200B;部分并查看值。 空字段显示建议值。

   | 字段 | 描述 |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | 购物者继续购物车的店面主页。 |
   | **[!UICONTROL Sign-in URL]** | 店面页面，购物者可在其中登录将其帐户与人工智能代理关联。 请参阅[步骤3](#sign-in-page)。 [!BADGE 仅限PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}建议值是本机登录页面(`customer/account/login`)，或是[!DNL Fastly] CDN模块配置了服务ID和API令牌并且[!DNL Fastly]服务路由到[!DNL Edge Delivery Services]时的`customer/login`。 |
   | **[!UICONTROL Privacy Policy URL]** | 店面的隐私政策页面。 |
   | **[!UICONTROL Terms of Service URL]** | 店面服务条款页。 |

   所有值都必须是绝对`https` URL。

   ![购物者MCP店面设置](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL Save Config]**。

   在保存之前，店面URL和登录URL会使用建议值。 仅在保存后发布隐私政策和服务条款URL。

## 步骤3：准备登录页面 {#sign-in-page}

登录页面是代理发送购物者的位置。 页面在其查询字符串中接收OAuth 2.0请求参数(`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`)。

遵循店面指南：

| 店面 | 指南 |
| --- | --- |
| 由[!DNL Edge Delivery Services]提供支持的Commerce店面 | [准备Commerce Storefront登录页面](authentication/eds-storefront.md) |
| 其他Headless店面 | [准备Headless店面登录页面](authentication/headless-storefront.md) |
| 仅限Luma店面[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"} | [准备Luma店面登录页面](authentication/luma-storefront.md) |

### 在[!DNL Fastly]中路由OAuth 2.0路径 {#fastly}

仅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}

您可以在&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**&#x200B;中设置授权服务器的颁发者。 如果将该字段留空，服务器将使用商店视图的安全基本URL。

如果[!DNL Fastly]在同一域中同时为您的[!DNL Edge Delivery Services]店面和[!DNL Adobe Commerce]提供服务，请配置Fastly将以下路径的请求路由到[!DNL Adobe Commerce]：

- `/oauth2ac/*`：授权终结点
- `/rest/V1/oauth2ac/*`：令牌、吊销和自省端点
- `/.well-known/oauth-authorization-server`：授权服务器元数据
- `/.well-known/oauth2ac/jwks`：签名密钥

如果[!DNL Adobe Commerce]在店面以外的域上运行，请将&#x200B;**[!UICONTROL Issuer]**&#x200B;设置为店面域，并将相同的路径从店面CDN路由到[!DNL Adobe Commerce]。 元数据从颁发者构建每个端点。

保留[!DNL Adobe Commerce]发送的缓存标头：令牌响应不可缓存，元数据和签名密钥可在短时间内缓存。

## 步骤4：激活购物者MCP {#activate}

激活会将您的商店注册到购物者MCP服务器，以便AI代理能够找到您的店面并登录您的购物者。

1. 在Commerce管理员中，打开&#x200B;**[!UICONTROL Shopper MCP]**&#x200B;页面。 有关菜单路径，请参阅[管理员权限](#admin-permissions)。

1. 单击&#x200B;**[!UICONTROL Activate]**。

   **[!UICONTROL Status]**&#x200B;对&#x200B;**[!UICONTROL Active]**&#x200B;进行了更改，**[!UICONTROL Last published]**&#x200B;显示激活日期和时间。 **[!UICONTROL Registry entry]**&#x200B;列出了已发布的端点和存储视图。

   ![购物者MCP页](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

要在添加或更改商店视图或更改店面设置后应用更新，请单击&#x200B;**[!UICONTROL Republish]**。

要取消激活购物者MCP，请单击&#x200B;**[!UICONTROL Deactivate]**。  停用不会从注册表中删除您的存储。

Commerce Services Connector环境确定注册表：发布到生产环境的生产密钥，以及发布到沙盒的沙盒密钥。 有关注册表端点，请参阅[按区域和环境划分的端点](connect.md#endpoints)。

## 步骤5：验证设置 {#verify}

1. 打开授权服务器元数据并确认它返回了颁发者、端点和作用域的`200`：

   | 部署 | 元数据URL |
   | --- | --- |
   | 云基础架构上的[!DNL Adobe Commerce]或本地[!BADGE 仅限于PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service]仅[!BADGE SaaS]{type=Positive url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于Adobe Commerce as a Cloud Service项目（Adobe管理的SaaS基础架构）。"} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. 确认“购物者MCP”页显示&#x200B;**[!UICONTROL Active]**。

1. 在非生产环境中，连接AI代理，要求它显示您的购物车，并在将您发送到店面时登录。 确认工程师随后返回购物车。

元数据列出了令牌、吊销和自省端点、签名密钥(JWKS)以及受支持的客户端身份验证方法(`client_secret_basic`、`client_secret_post`)。

## 下一步 {#next-step}

[连接到购物者MCP服务器](connect.md)
