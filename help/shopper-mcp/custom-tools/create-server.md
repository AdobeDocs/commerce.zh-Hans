---
title: 创建自定义工具服务器
description: 使用[!DNL Adobe App Builder]模板为购物者MCP服务器自定义工具生成、配置、测试和部署经IMS身份验证的MCP服务器。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# 创建自定义工具服务器

当您的需求超出[默认工具](../tools-reference.md)时，自定义工具会向Shopper MCP服务器添加特定于业务的功能。 您在[!DNL Adobe App Builder]上在您自己的MCP服务器中生成这些工具，将其部署到[!DNL Adobe I/O Runtime]，然后[注册它](register.md)，这样购物者MCP服务器就会将您的工具与自己的工具一起列出。

此页面将指导您完成从[!DNL Adobe App Builder]模板生成服务器、配置身份验证以及使用示例工具部署该服务器的过程。 要添加您自己的工具，请参阅[定义自定义工具](define-tools.md)。

对云基础架构和内部部署以及[!DNL Adobe Commerce as a Cloud Service]上的[!DNL Adobe Commerce]的自定义工具支持[提前访问](../early-access.md)。 计划支持[!DNL Adobe Commerce Optimizer]。

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## 模板提供的内容 {#template}

该模板在[!DNL Adobe App Builder]模板目录中可用为`@adobe/generator-app-commerce-merchandising-mcp-custom-tools`。 它提供：

- 具有一个Runtime操作`mcp-tool`的[!DNL Adobe App Builder]应用程序，它对MCP使用无状态可流HTTP。 它会返回JSON响应，而不使用会话。
- 每次请求时都进行[!DNL Adobe Identity Management Services] (IMS)令牌验证。
- 用于声明工具的`defineTool()`帮助程序具有Zod输入架构和处理程序，以及两个示例工具。
- 已部署端点的单元测试、lint配置和端到端冒烟测试。

## 先决条件 {#prerequisites}

- 您的组织已连接到Shopper MCP服务器，可以提前访问自定义工具。 自定义工具可扩展现有连接。 它们不提供对购物者MCP服务器的访问权限。 请参阅[提前访问](../early-access.md#request)。
- 目录数据可通过[!DNL Catalog Service]或[购物者MCP目录启用模块](../install-enablement-module.md)使用。
- 已安装[!DNL Node.js] 22或更高版本。
- 您具有[!DNL Adobe I/O CLI] (`aio`)、具有[!DNL Adobe App Builder]访问权限的[!DNL Adobe Developer Console]项目以及运行时工作区（暂存或生产）。
- 可选：用于测试且支持MCP的客户端，如cURL、[!DNL MCP Inspector]、[!DNL Cursor]或[!DNL Claude Desktop]。

有关一般信息，请参阅[[!DNL Adobe App Builder] 概述](https://developer.adobe.com/app-builder/docs/intro_and_overview/)和[入门指南](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro)。

## 创建项目 {#create-project}

1. 登录并创建项目文件夹：

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. 从模板初始化应用程序：

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. 回答生成器的提示。

   项目名称（`--project-name`，默认`commerce-merchandising-mcp`）必须包含1-64个小写字母、数字或连字符，且必须以字母或数字开头。

1. 安装依赖项；创建本地环境文件，并将项目链接到运行时工作区：

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### 生成独立项目 {#standalone}

要生成不带`aio app init`的项目，请安装包和[Yeoman](https://yeoman.io/learning/){target="_blank"}，然后运行生成器：

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

`--skip-prompt`选项使用您提供的值而不是提示。

### 将模板添加到现有项目 {#existing-project}

您还可以将该模板添加到现有[!DNL Adobe App Builder]项目中。 模板添加`mcp-tool`运行时操作，该操作处理MCP请求并用作服务器端点。 它将所需的依赖项合并到项目中，并保留现有操作和配置。 如果名为`mcp-tool`的操作已存在，则生成器将停止而不是替换它。 生成器还支持[!DNL Adobe App Builder]操作文件夹、配置路径和全键到清单选项。


## 查看生成的文件 {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

`actions/mcp-tool/`目录包含：

| 文件 | 责任 |
| --- | --- |
| `index.js` | HTTP路由、I/O运行时到Web请求/响应的转换，以及中间件链 |
| `server.js` | `createMcpServer()`，注册工具 |
| `tools.js` | 工具定义(`defineTool()`)和`registerTools()` |

### 服务器如何处理请求 {#server-behavior}

服务器使用官方的MCP TypeScript SDK （`McpServer`和`WebStandardStreamableHTTPServerTransport`）。 它是无状态的：每个请求都会创建新的服务器和传输，响应始终为JSON，并且服务器不使用SSE流或会话。 该操作是与`raw-http: true`一起部署的，因此请求正文到达传输时不会发生任何变化。

| 方法 | 行为 | 身份验证 |
| --- | --- | --- |
| `POST` | 通过SDK处理MCP JSON-RPC消息或批处理。 | 需要IMS令牌 |
| `GET` | 返回运行状况检查，如`{ "status": "healthy", ... }`。 具有`Accept: text/event-stream`的请求返回`405`。 | 无 |
| `OPTIONS` | 处理CORS预检请求并返回`204`。 | 无 |
| `DELETE` | 返回`200`。 没有要结束的会话。 | 需要IMS令牌 |

由于服务器是无状态的，因此调用之间不依赖内存中的状态。

## 配置身份验证 {#authentication}

每个MCP `POST`请求都必须包含一个带有IMS访问令牌的`Authorization`标头。 只有`GET`运行状况检查和`OPTIONS`预检请求是公开的。

在`.env`中设置IMS环境：

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

服务器将令牌验证结果缓存长达5分钟。 在缓存其验证结果时，它仍可能接受吊销令牌。 服务器始终拒绝过期的令牌。

## 本地测试 {#test}

运行单元测试和字符串：

```bash
npm test
npm run lint
```

`npm test`运行操作和中间件单元测试，并以文本摘要和LCOV格式将`actions/`的覆盖率写入`coverage/`。 `npm run lint`运行ESLint。

（可选）在本地运行操作：

```bash
aio app dev
```

使用`aio app dev`，操作默认在`localhost:9080`上本地运行。 使用`aio app run`，在UI本地运行时，将从[!DNL Adobe I/O Runtime]部署并提供操作。 有关详细信息，请参阅[aio应用程序开发与aio应用程序运行](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run)和[在 [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging)中进行调试。

## 部署 {#deploy}

构建和部署应用程序：

```bash
aio app build
aio app deploy
```

`aio app deploy`将所有操作部署到[!DNL Adobe I/O Runtime]，并将任何静态文件部署到CDN。 输出将列出Web操作URL，它是您的MCP端点：

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

保存此URL。 您需要它[注册您的服务器](register.md)。

要稍后删除部署，请运行`aio app undeploy`。

## 下一步 {#next-step}

[定义自定义工具](define-tools.md)

## 引用 {#references}

- [模板源](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [模型上下文协议TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
