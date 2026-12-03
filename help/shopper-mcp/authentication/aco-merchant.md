---
title: 为Adobe Commerce Optimizer设置购物者身份验证
description: 向MCP注册表注册您的OAuth 2.0授权服务器和客户端，将登录结果转发到MCP身份验证服务器，并让您的自定义工具要求购物者在[!DNL Adobe Commerce Optimizer]上登录。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# 为[!DNL Adobe Commerce Optimizer]设置购物者身份验证

购物者身份验证允许AI代理代表已登录的购物者调用您的自定义工具。 在[!DNL Adobe Commerce Optimizer]上，购物者登录&#x200B;**您自己的** OAuth 2.0授权服务器：

- Adobe从未看到购物者的密码。
- Adobe可获取、加密、存储并刷新购物者的令牌。 代理从不会收到购物者令牌。 他们只会收到登录链接。
- 您的自定义工具在`X-Tool-Authorization`标头中接收购物者的访问令牌，并像对API的任何其他请求一样对其进行验证。

本页面向商人。 代理生成器遵循[为购物者身份验证设置AI代理](aco-agent.md)。

## 组件 {#components}

| 组件 | 拥有者 | 角色 |
| --- | --- | --- |
| 购物者MCP服务器 | Adobe | 代理调用的`/mcp`终结点。 验证代理、调用自定义工具并向MCP验证服务器询问购物者令牌。 |
| MCP注册表 | Adobe | 存储OAuth 2.0服务器和客户端注册、自定义工具运行时以及代理注册。 您可以调用其GraphQL API。 |
| MCP身份验证服务器 | Adobe | 使用PKCE对授权服务器运行OAuth 2.0授权代码流，存储、加密和刷新购物者令牌，并通知代理。 |
| 您的OAuth 2.0授权服务器 | 商家 | 将购物者签入并向MCP身份验证服务器颁发令牌。 |
| 您的重定向页面(`redirect_uri`) | 商家 | 接收登录后的授权代码和状态，将它们转发到MCP身份验证服务器，并告知购物者结果。 |
| AI代理 | 代理生成器 | 调用购物者MCP服务器，发送购物者以登录，接收通知，然后重试。 |

## 工作原理 {#how-it-works}

1. 代理在`/mcp`上使用代理凭据和购物者的会话ID (`X-Session-Id`)调用您的某个自定义工具。
1. 购物者MCP服务器调用您的自定义工具运行时。 调用不带有购物者令牌，因此您的运行时应答HTTP `401`。
1. 购物者MCP服务器向MCP身份验证服务器请求此租户、代理和会话的令牌。 尚不存在，因此该工具返回带有登录链接(`authorizationUrl`)的`auth_required`。
1. 代理显示指向购物者的链接，购物者在您的授权服务器上登录并同意。
1. 您的授权服务器将购物者重定向到您的`redirect_uri`。 您的后端将查询字符串（未更改）转发给MCP身份验证服务器回调。
1. MCP身份验证服务器在您的令牌端点交换代码，存储令牌，并通知代理的webhook (`AUTHORIZED`)。
1. 代理使用相同的`X-Session-Id`重试相同的工具调用。 购物者MCP服务器使用`X-Tool-Authorization: Bearer <shopper-access-token>`再次调用您的运行时。 运行时将验证令牌并返回结果。

以后使用同一会话ID的调用会重用该令牌。 当您的服务器发出刷新令牌时，MCP身份验证服务器会自动刷新访问令牌，因此购物者无需再次登录。

>[!NOTE]
>
>购物者令牌绑定到一个租户、一个代理和一个购物者会话。

## 开始之前 {#before-you-begin}

- 您的[!DNL Adobe Commerce Optimizer]实例已载入购物者MCP服务器。 请参阅[提前访问](../early-access.md)。
- 您拥有用于购物者的OAuth 2.0授权服务器，该服务器支持通过PKCE (`S256`)和机密客户端（HTTP基本客户端身份验证）授予授权代码。
- 您有一个公共HTTPS网站，可以在其中托管重定向页面。
- 您已部署自定义工具运行时。 请参阅[创建自定义工具服务器](../custom-tools/create-server.md)。
- 您具有Adobe为获取IMS服务令牌而提供的OAuth服务器到服务器凭据。 将此令牌发送到MCP注册表和MCP身份验证服务器回调。

### 所需信息 {#required-information}

| 信息 | 描述 | 示例 |
| --- | --- | --- |
| 租户ID | 代理在`X-Environment-Id`中发送的[!DNL Adobe Commerce Optimizer]实例的实例ID。 在每次注册中使用相同的值。 | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| 视图ID | 您的[!DNL Adobe Commerce Optimizer]视图标识符(`X-View-Id`)。 | `<your-view-id>` |
| 店面URL | 店面(`websiteUrl`)的公共HTTPS URL。 | `https://www.example.com` |
| 授权端点 | 购物者登录的HTTPS URL。 | `https://login.example.com/oauth2/authorize` |
| 令牌端点 | 可从Internet访问发出令牌的HTTPS URL。 | `https://login.example.com/oauth2/token` |
| 客户端ID和客户端密码 | 在授权服务器上为Shopper MCP服务器创建的机密客户端。 | `smcp-client` |
| 重定向URI | 登录后接收购物者的网站页面。 请参阅[步骤6](#redirect-page)。 | `https://www.example.com/oauth/smcp-callback` |
| 范围（可选） | 您的自定义工具所需的OAuth 2.0范围。 | `openid orders:read` |
| 运行时URL | [!DNL Adobe I/O Runtime]上自定义工具运行时的MCP终结点。 请参阅[步骤2](#custom-tools)。 | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| IMS服务凭据 | 用于调用MCP注册表和MCP身份验证服务器回调的OAuth服务器到服务器凭据。 | Adobe/提供 |

### 按环境显示的端点 {#endpoints}

| 服务 | 生产 | 沙盒 |
| --- | --- | --- |
| 购物者MCP服务器（代理） | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| MCP注册表GraphQL API | 欧盟： `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA： `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP身份验证服务器回调 | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>在沙盒环境中启动。 注册是按环境进行的。 当您准备好上线时，请在生产环境中重复这些步骤。

## 步骤1：获取IMS服务令牌 {#ims-token}

使用Adobe在[!DNL Adobe Developer Console]中提供的OAuth服务器到服务器凭据请求令牌：

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

将每个MCP注册表请求作为GraphQL `POST`发送到环境的注册表，令牌位于`Authorization: Bearer`标头中。 要检查您的访问权限，请运行：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

响应返回`null`，直到您在[步骤3](#register-server)中注册授权服务器。 将密钥作为GraphQL变量而不是内联变量传递。

## 第2步：注册自定义工具 {#custom-tools}

只有自定义工具才能要求购物者登录[!DNL Adobe Commerce Optimizer]。 首先注册自定义工具运行时的MCP端点：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

注册表使用您提供的确切URL，但未附加`/mcp`。 部署工具更改后，调用`refreshCustomTools(tenantId: "<tenant-id>")`。

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## 步骤3：准备OAuth 2.0授权服务器 {#prepare-server}

在授权服务器上为购物者MCP服务器创建&#x200B;**机密客户端**，并检查以下要求：

| 要求 | 详细信息 |
| --- | --- |
| 授权端点 | 支持带有PKCE `S256`的`response_type=code`的绝对`https://` URL。 它不能已经包含MCP身份验证服务器添加的任何参数(`response_type`、`client_id`、`redirect_uri`、`state`、`code_challenge`、`code_challenge_method`、`scope`)，并且不能包含片段(`#`)。 |
| 重定向URI | 您的重定向页面（[步骤6](#redirect-page)），与在[步骤5](#register-client)中注册该页面完全相同。 |
| 令牌端点 | 公共主机上的绝对`https://` URL。 解析为私有、环回、链路本地或其他保留地址的主机将被拒绝。 接受HTTP Basic客户端身份验证(`client_secret_basic`)，其表单正文为`grant_type=authorization_code` （包含`code`、`redirect_uri`和`code_verifier`）以及`grant_type=refresh_token`。 在5秒内回答。 |
| 令牌响应 | 包含非空的`access_token`和`token_type` `Bearer`。 `expires_in`必须超过5分钟，因为令牌会在过期前5分钟刷新。 如果没有`expires_in`，则假定为30分钟。 `refresh_token`是可选的，但建议使用：如果没有它，当访问令牌过期时，购物者将再次登录。 `scope`是可选的，如果存在，则必须是以空格分隔的字符串。 已授予的作用域将从其中读取，否则从访问令牌(JWT)的`scope`声明读取。 如果您的服务器授予的作用域少于请求的范围，则仅使用授予的作用域登录仍会成功。 |
| 范围（可选） | 使用`scopes_supported`在`https://<storefront-host>/.well-known/oauth-authorization-server`处发布授权服务器元数据(RFC 8414)。 注册作用域时，注册表会读取它（[步骤5](#register-client)）。 如果授权服务器在店面以外的域上运行，请将`/.well-known/oauth-authorization-server`从店面CDN路由到授权服务器。 |

## 步骤4：注册您的OAuth 2.0授权服务器 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| 字段 | 必填 | 注释 |
| --- | --- | --- |
| `tenantId` | 是 | 您的租户ID (`X-Environment-Id`)。 |
| `authorizationEndpoint` | 是 | 绝对`https://` URL。 请参阅[步骤3](#prepare-server)。 |
| `tokenEndpoint` | 是 | 公共主机上的绝对`https://` URL。 请参阅[步骤3](#prepare-server)。 |
| `type` | 与`storefronts` | `ACO` |
| `storefronts` | 如果您使用范围 | 每个[!DNL Adobe Commerce Optimizer]视图一个条目。 每个条目需要`viewId`。 所有URL都是绝对`https://` URL。 第一个带`websiteUrl`的店面用于读取您的范围元数据。 |
| `customerAccountType` | 否 | `GLOBAL`或`WEBSITE`：客户帐户的共享方式。 |

>[!CAUTION]
>
>再次为同一租户注册将替换除`createdAt`之外的每个字段。 系统会清除您未填写的字段，因此请始终发送完整的注册信息。

## 步骤5：注册您的OAuth 2.0客户端 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri`是&#x200B;**您的**&#x200B;重定向页面（[步骤6](#redirect-page)），而不是Adobe URL。 它必须与在授权服务器上为客户端配置的重定向URI匹配。
- 客户端密钥在存储之前进行加密，并且永远不会返回或记录。
- `scopes`是可选的。 每个作用域为1-256个可打印的ASCII字符，空格、`"`和`\`除外。 最多可以注册50个不同的范围。 将删除重复项，并且范围区分大小写。 首先使用店面`websiteUrl`注册服务器（[步骤4](#register-server)）：每个作用域都必须列在`https://<websiteUrl-host>/.well-known/oauth-authorization-server`的`scopes_supported`中，该作用域读取时为5秒超时，并且没有以下重定向。
- 按客户端ID修复了范围。 要更改它们，请在授权服务器上创建一个新客户端，并注册其客户端ID和密码。

### 注册表错误 {#registry-errors}

| 代码 | 含义 | 要做什么 |
| --- | --- | --- |
| `BAD_REQUEST` | 字段缺失或无效，例如`https` URL、无效范围或不受支持的范围。 消息会为字段命名，而不是密码。 | 修复该字段并再次发送请求。 未存储任何内容。 |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later`或其他服务器错误。 | 请稍后重试。 可以安全重试。 |

## 步骤6：托管重定向页面 {#redirect-page}

登录后，授权服务器将购物者的浏览器重定向到您具有`code`和`state`或具有`error`和`state`的`redirect_uri`。 在&#x200B;**您的服务器**&#x200B;上，该页面必须：

1. 将查询字符串&#x200B;**unchanged**&#x200B;转发到MCP身份验证服务器回调`GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`，并带有`Authorization: Bearer <ims-service-token>`。
1. 将浏览器(`302`)重定向到URL为&#x200B;**no** `code`或`state`的结果页面，并根据该结果显示消息。 查看购物者[&#128279;](#shopper-messages)的消息。 如果购物者刷新结果页面，则不会再次发送回调。

重定向处理程序示例（Node.js和Express）：

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### 回调响应 {#callback-responses}

| 状况 | HTTP | 响应 | 它的含义 |
| --- | --- | --- | --- |
| 已登录 | `200` | `{"status":"AUTHORIZED"}` | 存储令牌并通知代理。 |
| 购物者或您的授权服务器拒绝了该请求 | `200` | `{"status":"DENIED","error":"access_denied"}` （示例） | 将不存储任何内容，并且会通知代理。 `error`是您的服务器返回的OAuth 2.0错误代码。 当代码不是标准OAuth 2.0错误时，将忽略该代码。 |
| 您的服务器授予的作用域比请求的少 | `200` | `{"status":"AUTHORIZED"}` | 令牌仅与授予的作用域一起存储，并且会通知代理。 您的自定义工具处理需要缺少范围的调用（[步骤7](#custom-tool-responses)）。 检查您的服务器授予此客户端的作用域。 |
| 缺失、重复或额外的`code`或`error` | `400` | `invalid_request` | 转发原始查询字符串不变。 |
| 未知、已过期或已使用状态 | `400` | `invalid_state` | 登录链接的有效时间为10分钟，并且只能使用一次。 开始新的登录。 |
| 您的令牌端点拒绝了代码 | `400` | `invalid_grant` | 开始新的登录。 |
| 客户端配置错误 | `502` | `server_error` | 请修复注册或授权服务器，然后启动新的登录。 请参阅[疑难解答](#troubleshooting)。 |
| 依赖项不可用 | `503` | `temporarily_unavailable` | 开始新的登录。 如果重试返回`invalid_state`，则表示该尝试已被使用。 |

错误响应（`4xx`和`5xx`）是JSON， `{"error": "<code>", "error_description": "..."}`。 该表显示了`error`代码。

### 购物者的消息 {#shopper-messages}

向购物者显示每个结果的消息：

| 结果 | 回调响应 | 建议的消息 |
| --- | --- | --- |
| 已登录 | `"status": "AUTHORIZED"` | 您已登录。 您可以返回对话。 |
| 已拒绝 | `"status": "DENIED"` | 访问被拒绝。 您可以从对话中重试。 |
| 链接已过期或已使用 | `"error": "invalid_state"` | 此链接已过期或已被使用。 从对话中请求一个新对话。 |
| 任何其他错误或未响应 | 任何其他错误或超时 | 无法完成登录。 从对话重试。 |

## 步骤7：让您的自定义工具要求购物者登录 {#custom-tool-responses}

按如下方式应答来自Shopper MCP Server的每个请求：

| 请求 | 响应方式 |
| --- | --- |
| `initialize`, `tools/list` | 正常反应。 从不在此为缺少的购物者回答`401`： `initialize`上的`401`意味着购物者MCP服务器的服务凭据被拒绝。 |
| `tools/call`适用于需要购物者、不带`X-Tool-Authorization`或令牌无效或已过期的工具 | http状态`401`。 然后，购物者MCP服务器启动购物者登录。 |
| `tools/call`与`X-Tool-Authorization: Bearer <shopper-access-token>` | 针对授权服务器（签名或内省、过期、受众和范围）验证令牌，识别其中的购物者，并返回结果。 |
| `tools/call`具有缺少工具所需范围的有效令牌 | 说明缺少权限的常规工具结果。 不回答`401`，因为再次登录将授予相同的作用域。 |
| `tools/call`适用于不需要购物者的工具 | 一个正常的结果。 |

>[!IMPORTANT]
>
>仅从验证的令牌中标识购物者，而不是从工具参数中标识购物者。 如果运行时仍在使用令牌重试时响应`401`，则代理将接收`auth_unavailable`，而不是新的登录链接。

## 步骤8：验证设置 {#verify}

1. 查询您的服务器注册并检查端点和店面：

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. 如果使用范围，请检查`https://<storefront-host>/.well-known/oauth-authorization-server`是否列出了它们。

1. 使用代理生成器，在沙盒中运行端到端测试：

   1. 调用需要购物者的自定义工具，并使用新`X-Session-Id`。 预期`auth_required`。
   1. 在浏览器中打开`authorizationUrl`，然后使用测试购物者登录。
   1. 确认您的重定向页面显示成功消息并且回调返回了`AUTHORIZED`。
   1. 确认代理的webhook接收具有相同`state`的`{"status": "AUTHORIZED"}`。
   1. 使用相同的`X-Session-Id`重试工具调用。 期待购物者的数据。
   1. 稍后使用相同的`X-Session-Id`再次调用该工具。 无需新登录。

   您的运行时仅在重试时接收`X-Tool-Authorization`，代理从不会看到购物者令牌。

## 维护您的注册 {#maintain}

| 任务 | 如何 |
| --- | --- |
| 轮换客户端密码（建议每年一次） | &#x200B;1. 向授权服务器上的客户端添加新密码，并保留旧密码。<br>2. 调用`rotateOAuth2ClientSecret`，如此表之后所示。 上一个密钥仍被用作后备7天。<br>3。 在这7天内从授权服务器中删除旧密码。 |
| 更改范围 | 在授权服务器上创建新客户端，并注册其客户端ID和密码（[步骤5](#register-client)）。 颁发给旧客户端的令牌将一直有效，直到过期。 |
| 更新端点或店面 | 再次注册完整的输入（[步骤4](#register-server)）。 |
| 删除购物者身份验证 | 调用删除突变，如此表之后所示。 |

旋转客户端密码：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

删除购物者身份验证和自定义工具注册：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## 限制和超时 {#limits}

| 项目 | 值 |
| --- | --- |
| 登录链接(`state`) | 有效期为10分钟。 只能使用一次。 |
| 访问令牌刷新 | 过期前5分钟。 假定没有`expires_in`，则为30分钟。 |
| 刷新令牌保留 | 365天后储存的 |
| 令牌端点 | 每个请求5秒。 必须位于公共主机上。 |
| 轮换后的客户端密码 | 以前的秘密作为后备措施保留7天。 |
| 范围 | 最多50个不同的范围，每个范围1-256个字符。 |
| 自定义工具发现 | 15秒，每个响应4 MB，总共8 MB，1000个工具。 |

## 故障排除 {#troubleshooting}

| 问题 | 解决方案 |
| --- | --- |
| 向`BAD_REQUEST`注册范围失败。 | 首先在具有`websiteUrl`的店面注册服务器。 `https://<websiteUrl-host>/.well-known/oauth-authorization-server`必须在5秒内应答（没有重定向），并在`scopes_supported`中列出每个作用域。 将同一客户端ID注册到不同作用域被拒绝。 使用新客户端。 |
| 回调返回`502` `server_error`。 | 客户端注册或授权服务器配置错误。 检查客户端ID和密码是否与您的授权服务器匹配，以及令牌终结点是否为公共端点，是否通过`access_token`、`token_type` `Bearer`和5分钟以上的`expires_in`进行应答。 |
| 代理获取`auth_unavailable`而不是登录链接。 | 检查授权服务器([Step 4](#register-server))和客户端([Step 5](#register-client))是否都已为此租户注册，以及授权终结点是否没有片段(`#`)并且尚未包含OAuth 2.0参数，如`client_id`或`scope`。 此外，还要检查您的运行时是否在重试时接受购物者令牌。 |
| 回调返回`invalid_state`。 | 链接已过期（10分钟），已使用，或请求已转发两次。 让代理再次调用工具以获取新链接。 |

### 常见问题解答 {#faq}

**代理是否曾看到购物者的密码或令牌？**

不适用。 购物者登录您的授权服务器。 Adobe会存储加密的令牌，并仅将其发送到您的自定义工具。

**哪些工具要求购物者登录？**

仅响应`tools/call`上的HTTP `401`的自定义工具。 请参阅[步骤7](#custom-tool-responses)。

**是否需要刷新令牌？**

不需要，但是如果没有它们，购物者在每次访问令牌过期时都会再次登录。

**我的令牌端点是否可以在专用网络上？**

不适用。 它必须仅解析为公共地址，使用`https://`，并且可从Internet访问。

## 下一步 {#next-step}

与代理生成器共享您的租户ID、视图ID和购物者MCP服务器端点，这些生成器将遵循[为购物者身份验证](aco-agent.md)设置AI代理。
