---
title: 安装购物者MCP目录启用模块
description: 在云基础架构上的[!DNL Adobe Commerce]上安装购物者MCP目录启用模块，或内部部署以导出购物者MCP服务器的目录数据。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# 安装购物者MCP目录启用模块

购物者MCP目录启用模块是云基础结构或内部部署上的[!DNL Adobe Commerce]的一种可选方式，可使目录数据可供购物者MCP服务器使用。 它将目录数据从您的Commerce实例导出到[!DNL Adobe Commerce] SaaS服务。 如果您已经使用[!DNL Catalog Service]，则不需要此模块。

模块仅提供目录数据。 它未配置[!DNL Live Search]或[!DNL Product Recommendations]。 请参阅[配置您需要的服务](prerequisites.md#services)。

## 开始之前 {#before-you-begin}

- 确认贵组织批准与Adobe SaaS服务共享目录信息，包括产品、属性、价格和类别。
- 确认cron作业和索引器正在运行。

## 安装模块 {#install}

1. 添加并安装模块：

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. 配置Commerce服务连接器API密钥。

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. 启动初始目录同步：

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

初始同步可能需要大约30分钟到几个小时，具体取决于目录大小和复杂性。

有关模块如何处理自定义产品类型的详细信息，请参阅[SaaS目录数据导出中对自定义产品类型的支持](/help/data-export/custom-product-types.md)。

## 下一步 {#next-step}

[连接到购物者MCP服务器](connect.md)
