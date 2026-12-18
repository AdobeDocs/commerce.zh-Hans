---
title: 在Adobe Commerce Optimizer上设置购物者身份验证的AI代理
description: 通过MCP注册表载入您的AI代理，将代理凭据和购物者会话发送到购物者MCP服务器，处理登录请求，接收webhook通知，并为[!DNL Adobe Commerce Optimizer]商家重试工具调用。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# 为购物者身份验证设置AI代理

使用本指南将购物者登录添加到为[!DNL Adobe Commerce Optimizer]商家调用购物者MCP服务器的AI代理。 您将了解如何载入代理，并在请求中包含其凭据和购物者会话ID。 该指南还介绍了如何处理登录请求、接收通知和重试呼叫

有关流程的工作方式以及商家设置的内容，请参阅[工作方式](aco-merchant.md#how-it-works)。

## 开始之前 {#before-you-begin}

- 您具有Adobe提供的OAuth服务器到服务器凭据，可获取MCP注册API的IMS服务令牌。 请参阅[获取IMS服务令牌](aco-merchant.md#ims-token)。
- 您有一个可接收webhook通知的公共HTTPS端点。
- 您可以在一个位置存储密钥（代理API密钥），如密钥管理器。
- 从商家，您拥有租户ID (`X-Environment-Id`)和视图ID (`X-View-Id`)。

有关购物者MCP服务器和MCP注册表URL，请参阅[按区域和环境获取端点](../connect.md#get-endpoint)和[端点](../connect.md#endpoints)。

## 步骤1：注册代理 {#register-agent}

使用您的webhook URL在MCP注册表中调用`onboardAgent`：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl`是公共主机上的绝对`https://` URL，最多2048个字符。 请参阅[步骤4](#webhook)。
- 响应包含您的`agentId`和`apiKey`（64个小写十六进制字符）。 始终按返回的内容发送密钥。
- 代理注册不绑定到某个商家。 对每个[!DNL Adobe Commerce Optimizer]租户使用相同的凭据。

>[!WARNING]
>
>API密钥仅显示一次。 将其存储在密钥管理器中。 切勿将其放在源代码管理、URL或日志中。

## 步骤2：发送代理凭据和购物者会话 {#headers}

在每次调用购物者MCP服务器时发送这些标头：

| 页眉 | 必填 | 值 |
| --- | --- | --- |
| `X-Agent-ID` | 始终 | 您的`agentId`。 |
| `X-Agent-Key` | 始终 | 您的`apiKey`，与注册时返回完全相同。 |
| `X-Environment-Id` | 始终 | 商人的租户ID。 |
| `X-View-Id` | 始终 | 商家的[!DNL Adobe Commerce Optimizer]视图ID。 需要将呼叫路由为[!DNL Adobe Commerce Optimizer]。 |
| `X-Session-Id` | 当工具需要购物者时 | 购物者对话的ID：至少32个字符，来自`A-Z`、`a-z`、`0-9`、`.`、`_`和`-`。 每次通话时发送此邮件。 |
| `X-Mcp-Registry` | 始终 | `true`. 然后，购物者MCP服务器从MCP注册表中读取商家的注册。 如果没有此标头，则不会加载商家的自定义工具，并且购物者登录不可用。 |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- 使用安全随机生成器生成会话ID，例如`python3 -c "import secrets; print(secrets.token_urlsafe(32))"`（43个字符）。
- 将会话ID视为会话Cookie：不可猜测，绝不会在URL或日志中显示，也绝不会在购物者之间共享。
- 会话ID属于您的代理。 如果其他代理发送相同的会话ID，它将获得单独的会话及其自身的登录。
- 重用相同的会话ID以重用购物者的登录。 当访问令牌在5分钟内过期时，下次调用会刷新它，或者在没有可用的刷新令牌时要求购物者再次登录。 使用新会话ID从头开始，例如，当购物者注销或其他购物者使用代理时。
- 缺少或错误的代理凭据返回带有`{"error": "unauthorized", "message": "Invalid agent credentials."}`的HTTP `401`。

## 步骤3：处理登录请求 {#sign-in-requests}

当工具在没有登录购物者的情况下无法运行时，工具结果具有`isError: true`，并且其文本内容是JSON对象：

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | 时间 | 要做什么 |
| --- | --- | --- |
| `auth_required` | 购物者尚未登录，或必须重新登录。 | 向购物者显示`authorizationUrl`。 它在10分钟后的`expiresAt`过期。 记住`state`此对话并等待webhook （[步骤4](#webhook)）。 |
| `session_id_required` | `X-Session-Id`缺失或格式不正确。 | 发送有效的`X-Session-Id`并重试。 |
| `auth_unavailable` | 登录暂时不可用，或商家的运行时拒绝购物者的令牌。 | 请稍后重试。 如果错误仍然存在，请联系商家。 |

>[!NOTE]
>
>切勿自行传递购物者令牌。 工具不接受`auth_token`参数，并且您发送的`Authorization`标头永远不会转发到[!DNL Adobe Commerce]或自定义工具。

## 步骤4：接收webhook通知 {#webhook}

登录完成后，MCP身份验证服务器发送：

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | 时间 | `error` |
| --- | --- | --- |
| `AUTHORIZED` | 购物者登录并存储令牌。 | 不存在 |
| `DENIED` | 购物者或商家的授权服务器拒绝了该请求。 | Oauth 2.0错误代码，例如`access_denied`或`invalid_scope`。 授权服务器返回非标准代码时不存在。 |
| `FAILED` | 无法完成登录。 | `invalid_grant`、`temporarily_unavailable`或`server_error` |

- 在5秒内通过任意`2xx`回答。 将重试`5xx`个响应、超时和连接错误，从0.5秒开始总共3次尝试和指数回退。 `3xx`和`4xx`响应未重试，并且未遵循重定向。
- 交付是尽最大努力。 如果未收到通知，则让购物者告知您已完成这些操作，然后仍重试。
- 使用`tenantId`和`state`查找对话。

>[!IMPORTANT]
>
>通知未经签名，且从不包含令牌或会话ID。 将它们视为重试的信号，而不是登录的证据。

## 步骤5：重试工具调用 {#retry}

| 通知 | 下一步 |
| --- | --- |
| `AUTHORIZED` | 使用相同的`X-Session-Id`和标头重试相同的工具调用。 购物者MCP服务器现在将购物者的令牌传递到自定义工具。 |
| `DENIED` | 检查`error`。 对于`access_denied`或没有错误，告知购物者已取消登录。 再次调用该工具将开始新的登录。 对于`temporarily_unavailable`，请稍后重试。 对于任何其他代码，例如`invalid_scope`、`unauthorized_client`或`server_error`，商家必须首先修复其配置。 请勿循环重试。 |
| `FAILED` | 对于`invalid_grant`或`temporarily_unavailable`，请再次调用该工具以开始新的登录。 对于`server_error`，商家必须首先修复其配置。 |

## 管理代理凭据 {#manage}

旋转API密钥：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

新键仅显示一次。 上一个键会一直工作，直到缓存的验证过期，最长可达2分钟（120秒）。

删除代理：

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## 故障排除 {#troubleshooting}

| 问题 | 解决方案 |
| --- | --- |
| 代理获取HTTP `401` `Invalid agent credentials.` | 检查`X-Agent-ID`和`X-Agent-Key`，并检查密钥是否未轮换以及代理是否未被删除。 |
| `onboardAgent`或`rotateAgentApiKey`因`Agent key generation is temporarily unavailable`而失败。 | 未创建或更改代理或密钥。 请稍后重试调用。 |
| `tools/list`中缺少商家的自定义工具。 | 发送`X-Mcp-Registry: true`。 自定义工具仅从MCP注册表加载。 |
| 代理获取`auth_unavailable`而不是登录链接。 | 检查您是否发送了`X-Mcp-Registry: true`。 如果这样做，则商家的注册或运行时配置不正确。 请参阅[商家疑难解答](aco-merchant.md#troubleshooting)。 |
| webhook从未到达。 | 检查webhook URL是否为公共`https://` URL，在5秒内应答`2xx`，并且不重定向。 交付已尽最大努力，因此仍需重试工具调用。 |

## 限制 {#limits}

| 项目 | 值 |
| --- | --- |
| 登录链接(`state`) | 有效期为10分钟。 只能使用一次。 |
| `X-Session-Id` | 至少为`A-Z`、`a-z`、`0-9`、`.`、`_`和`-`中的32个字符。 |
| Webhook | 3次尝试，每次5秒，从0.5秒开始呈指数回退。 |
| Webhook URL | `https://`，公共主机，最多2048个字符。 |

## 下一步 {#next-step}

[连接到购物者MCP服务器](../connect.md)，并验证商家的自定义工具是否出现在`tools/list`中。
