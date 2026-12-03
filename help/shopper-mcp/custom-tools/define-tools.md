---
title: 定义自定义工具
description: 为Shopper MCP Server自定义工具服务器定义自定义工具，包括工具架构、经过身份验证的标志、示例工具和指南。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# 定义自定义工具

使用架构和处理程序定义`actions/mcp-tool/tools.js`中的每个自定义工具，然后将其添加到`TOOLS`数组。 开始之前，[创建自定义工具服务器](create-server.md)。

## 工具定义字段 {#fields}

| 字段 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `name` | 字符串 | 是 | `tools/call`使用的名称。 |
| `title`, `description` | 字符串 | 否 | 显示给AI模型和客户端。 清晰的描述有助于模型选择工具。 |
| `inputSchema` | Zod原始形状 | 否 | 工具参数。 SDK将验证它们并作为JSON架构发布架构。 |
| `annotations` | 对象 | 否 | 标准MCP提示，如`readOnlyHint`。 |
| `authenticated` | 布尔型 | 否（默认为`false`） | 当`true`时，处理程序将调用方的`{ token, clientId, scopes }`作为`auth`接收。 查看[已验证的标志](#authenticated)。 |
| `handler` | 函数 | 是 | `({ args, auth, logger }) => CallToolResult` |

## 示例：调用自定义后端 {#example}

以下工具查找产品SKU的自定义业务属性。 将后端调用替换为您自己的逻辑。

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

在将工具添加到`TOOLS`后，`tools/list`将以下列格式发布该工具：

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## 已验证的标志 {#authenticated}

`authenticated`字段控制处理程序是否接收调用方的身份验证上下文：

- 当`authenticated`为`true`时，自定义工具服务器将调用方的`{ token, clientId, scopes }`作为`auth`传递给处理程序。
- 当`authenticated`为`false`或省略时，处理程序不接收身份验证上下文。
- 服务器在加载定义时会拒绝任何非布尔值。

自定义工具服务器始终将`tools/list`中的标志发布为`_meta.authenticated`，值为`true`或`false`。 这会告知购物者MCP服务器哪些工具需要转发调用者的授权标头。 MCP SDK为自定义数据保留`_meta`，因此SDK客户端（如`client.listTools()`）保留该字段。

>[!IMPORTANT]
>
>将工具的`authenticated`标志设置为`false`表示其处理程序不接收调用方的身份验证上下文。 它不会使该工具公开：每个MCP POST请求仍需要IMS身份验证。

## 示例工具 {#example-tools}

生成的`tools.js`文件包含两个示例，您可以将其用作模型和烟雾测试目标：

| 工具 | `authenticated` | 描述 |
| --- | --- | --- |
| `currentDate` | `false` | 从运行时时钟返回当前日期和时间，可以选择为IANA时区（如`Europe/Bucharest`）设置格式。 默认时区是UTC。 |
| `whoAmI` | `true` | 返回调用方的IMS客户端ID、用户ID、令牌类型和到期时间。 它不会返回令牌本身。 在启用示例时包含。 |

## 准则 {#guidelines}

- 仅为需要调用者标识的工具设置`authenticated: true`，例如将`auth.token`转发到另一个API的工具。
- 从不记录或返回`auth.token`。
- 要在处理程序中使用运行时端密码，请将其添加为`app.config.yaml`中的操作输入，并从操作参数中读取它。

## 保护另一个操作 {#protect-action}

要将相同的IMS保护应用于项目中的其他操作，请使用中间件链封装其处理程序：

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## 测试和重新部署 {#redeploy}

1. 使用生成的测试作为模型，在`test/`中为您的工具添加单元测试。
1. 运行`npm test`和`npm run lint`。
1. 运行`aio app deploy`。
1. 如果您的服务器已注册，请[刷新注册](register.md#manage)，以便购物者MCP服务器取回更改的工具定义。

## 下一步 {#next-step}

[注册自定义工具](register.md)
