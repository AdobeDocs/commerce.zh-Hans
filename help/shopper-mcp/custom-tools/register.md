---
title: 注册自定义工具
description: 使用onboard-custom-tools脚本将已部署的自定义工具服务器注册到Shopper MCP服务器，然后刷新或删除注册。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# 注册自定义工具

在您[部署自定义工具服务器](create-server.md#deploy)后，向购物者MCP服务器注册其MCP终结点。 注册会将您的端点添加到[!DNL Adobe Commerce]实例的Commerce购物者MCP服务器注册表。 然后，购物者MCP服务器将您的工具与其默认工具一起列出，并在代理使用自定义工具时调用您的端点。

使用Adobe提供的`bin/onboard-custom-tools`脚本注册端点，该脚本可从Commerce实例中运行。

## 开始之前 {#before-you-begin}

- 部署自定义工具服务器并记下其MCP端点URL。 终结点必须在`<namespace>.adobeioruntime.net`或`runtime.adobe.io`上使用HTTPS。 该脚本拒绝其他主机。
- 将`onboard-custom-tools`脚本上载到[!DNL Adobe Commerce]根文件夹中的`bin`文件夹。
- 确认Commerce服务连接器使用[!DNL Adobe Commerce] JWT凭据（`Magento_JWT`模式）。 脚本将使用这些凭据对请求进行签名。 如果连接器使用IMS技术帐户凭据，脚本将警告注册表可能拒绝请求。

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## 注册您的端点 {#register}

从[!DNL Adobe Commerce]根文件夹运行这些命令。 将URL替换为您自己的部署中的端点。 注册表使用您提供的确切URL，但未附加`/mcp`。

1. 预览注册请求而不发送它：

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. 注册端点：

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   要将自定义工具服务器添加到沙盒注册表，请使用`--env=sandbox`。

1. 确认注册和发现的工具：

   ```bash
   php bin/onboard-custom-tools get
   ```

1. 在MCP客户端中，调用`tools/list`并确认显示自定义工具。

## 管理注册 {#manage}

| 任务 | 命令 |
| --- | --- |
| 部署工具更改后刷新工具定义 | `php bin/onboard-custom-tools refresh` |
| 显示当前注册和存储工具 | `php bin/onboard-custom-tools get` |
| 替换注册的端点 | 使用新的`--runtime-url`再次运行`onboard` |
| 删除注册 | `php bin/onboard-custom-tools delete` |

## 命令引用 {#reference}

### 命令 {#commands}

| 命令 | 描述 |
| --- | --- |
| `onboard` | 注册或替换运行时URL并获取其工具。 需要`--runtime-url`。 |
| `refresh` | 从注册的运行时获取更新的工具定义。 |
| `get` | 显示当前注册和存储工具。 |
| `delete` | 删除注册。 |

### 选项 {#options}

| 选项 | 描述 |
| --- | --- |
| `--env=production\|sandbox` | 选择Services Connector项和注册表。 默认为`magento_saas/environment`，然后选择`production`。 |
| `--runtime-url=<url>` | `onboard`使用的完整MCP终结点URL。 脚本未附加`/mcp`。 |
| `--created-by=<text>` | 随注册一起存储的可选作者名称。 |
| `--tenant-id=<id>` | 覆盖租户ID。 默认为Services Connector环境ID。 |
| `--registry-url=<url>` | 覆盖注册表GraphQL端点。 |
| `--dry-run` | 显示端点、有效负载和掩码标头，而不发送请求。 |
| `-h`, `--help` | 显示用法。 |

### 注册表端点 {#registry-endpoints}

| 环境 | GraphQL端点 |
| --- | --- |
| 生产 | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| 沙盒 | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## 相关主题 {#related}

- [故障排除](../troubleshooting.md#custom-tools)
