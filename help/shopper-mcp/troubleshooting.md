---
title: 购物者MCP服务器疑难解答
description: 解决常见的Shopper MCP Server连接、工具和自定义工具服务器问题，并了解在需要帮助时发送Adobe的内容。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# 故障排除

使用这些检查可解决Shopper MCP服务器连接和自定义工具服务器的常见问题。

## 连接和工具 {#connection}

| 症状 | 支票 |
| --- | --- |
| 身份验证或租户验证错误 | 验证端点、环境或租户ID以及特定于部署的标头。 对于云基础架构或内部部署上的[!DNL Adobe Commerce]，确认API密钥与所选环境匹配。 |
| 连接测试失败 | 检查网络访问、防火墙规则、TLS支持、端点路径、请求格式和所需标头。 |
| 搜索工具缺失或失败 | 确认已启用[!DNL Live Search]并且目录数据可用。 |
| 推荐工具缺失 | 确认已为租户启用[!DNL Product Recommendations]。 |
| 产品或商店数据错误 | 检查环境ID以及网站、商店和商店视图代码。 |
| 购物车或结帐调用失败 | 确认您的部署支持该工具，存在所需的购物车或地址值，并在适用的情况下设置`X-Magento-Admin-Endpoint`。 |
| “管理员”菜单中缺少&#x200B;**[!UICONTROL OAuth 2.0 Clients]**&#x200B;或&#x200B;**[!UICONTROL Shopper MCP]** | 将&#x200B;**[!UICONTROL Agentic Commerce]**&#x200B;资源授予用户的角色。 自定义角色不会自动接收它们。 请参阅[管理员权限](authentication.md#admin-permissions)。 |
| `tools/list`中缺少自定义工具 | 运行`php bin/onboard-custom-tools get`以确认注册，并在部署工具更改后`refresh`。 请参阅[注册自定义工具](custom-tools/register.md)。 |

有关标头的完整列表，请参阅[连接到购物者MCP服务器](connect.md#headers)。

## 自定义工具服务器 {#custom-tools}

| 状态 | 含义 | 检查内容 |
| --- | --- | --- |
| `401` | 缺少持有者令牌或持有者令牌格式不正确，或者令牌无效或过期 | 令牌新鲜度 |
| `503` | 无法访问IMS | 重试，并检查网络或IMS状态。 |
| `500` | 意外的服务器错误 | 操作日志 |

要查看操作日志，请列出最近的激活并打开所需的激活。 服务器将在`info`级别记录IMS拒绝原因。

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

如果您更改`.env`或工具代码，请再次运行`aio app deploy`。

## 联系Adobe {#contact}

如果问题仍然存在，请与您的[!DNL Adobe Commerce]代表联系：

- 环境标识符
- 端点
- 错误响应
- 经过清理的请求示例

在发送机密和客户数据之前对其进行加密。
