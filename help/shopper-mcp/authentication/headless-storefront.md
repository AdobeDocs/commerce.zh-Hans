---
title: 准备Headless Storefront登录页面
description: 使用[!DNL Adobe Commerce] GraphQL API在自定义Headless店面的登录和创建帐户页面上实施适用于AI代理的OAuth 2.0切换。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# 准备Headless店面登录页面

如果您的店面不是在由[!DNL Edge Delivery Services]提供支持的Commerce Storefront上构建的，请在登录和创建帐户页面上实施此合同。 这些页面使用[!DNL Adobe Commerce] GraphQL API完成OAuth 2.0请求。

1. 从登录页的查询字符串中读取请求参数：

   | 参数 | 必填 | 描述 |
   | --- | --- | --- |
   | `response_type` | 是 | 必须为`code`。 |
   | `client_id` | 是 | 在Commerce管理员中注册的OAuth 2.0客户端的ID。 |
   | `redirect_uri` | 是 | 必须完全匹配为客户端注册的重定向URI。 |
   | `code_challenge` | 是 | PKCE代码质询。 |
   | `code_challenge_method` | 是 | 必须为`S256`。 |
   | `scope` | 否 | 以空格分隔的范围。 如果没有它，则应用客户端允许的作用域。 |
   | `state` | 否 | 未更改地返回到客户端。 |

1. 在购物者登录或创建帐户时保留参数，例如，在当前浏览器选项卡的`sessionStorage`中。 它们没有秘密。

1. 与往常一样，将购物者签入，例如，使用`generateCustomerToken`突变。

1. 在`Authorization: Bearer`标头中使用客户令牌调用HTTPS上的`issueOauthAuthorizationCode`突变：

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. 将浏览器发送到`redirect_url`，例如`window.location.assign()`。 URL包含`code`、`state`和`iss`或代理处理的OAuth 2.0 `error`。 该代码可以使用一次，并在5分钟后过期。

如果突变返回GraphQL错误，请勿重定向。 向购物者显示错误。 当客户端或重定向URI无效、请求不使用HTTPS或令牌不是客户令牌时，会发生这种情况。

若要让购物者查看并移除他们关联的代理，例如在帐户页面上，请使用`customerOauthAuthorizations`查询和`revokeOauthAuthorization(client_id)`突变。

## 下一步 {#next-step}

返回[设置购物者身份验证](../authentication.md#activate)并激活购物者MCP。
