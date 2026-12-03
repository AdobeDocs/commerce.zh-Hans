---
title: 安装购物者MCP身份验证启用模块
description: 在云基础架构上的[!DNL Adobe Commerce]或内部部署上安装购物者MCP身份验证启用模块，以添加OAuth 2.0服务器并向购物者MCP服务器注册您的商店。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# 安装购物者MCP身份验证启用模块

仅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}

购物者MCP身份验证启用模块添加了[!DNL Adobe Commerce] OAuth 2.0服务器，该服务器允许购物者从AI代理登录，并允许您向购物者MCP服务器注册您的商店。 这是[设置购物者身份验证](../authentication.md)的第一步。

## 需要此模块时 {#when-needed}

| 您希望代理能够 | 需要模块？ |
| --- | --- |
| 搜索、浏览和比较产品 | 否 |
| 管理访客购物车 | 否 |
| 读取或更新登录购物者的购物车、订单、地址、配置文件或愿望清单 | 是，在云基础架构或内部部署的[!DNL Adobe Commerce]上 |

模块不提供目录数据。 请参阅[先决条件](../prerequisites.md#catalog-data)。

[!DNL Adobe Commerce as a Cloud Service]包含这些功能，因此您无需在该处安装模块。

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## 开始之前 {#before-you-begin}

- 完成[先决条件](../prerequisites.md)。
- 为要连接的生产或沙盒环境配置Commerce服务连接器API密钥。 请参阅[Commerce Services Connector](https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/integration-services/saas)。

## 安装模块 {#install}

1. 添加模块。 它还安装[!DNL Adobe Commerce] OAuth 2.0服务器(`adobe-commerce/module-oauth2-server`)：

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. 在生产模式下，编译代码并部署静态内容。

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

安装模块后，OAuth 2.0服务器即会处于活动状态。

## 下一步 {#next-step}

[设置购物者身份验证](../authentication.md)
