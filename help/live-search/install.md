---
title: 安装或更新[!DNL Live Search]
description: 了解从Adobe Commerce安装或更新[!DNL Live Search]的系统要求和步骤。
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="仅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-12-08
source-git-commit: 388b13c7da6777f2ab3e240e68db4129a88b9e14
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# 安装或更新[!DNL Live Search]

Adobe Commerce [!DNL Live Search]和[[!DNL Catalog Service]](../catalog-service/guide-overview.md)共同工作以提供高性能、相关且直观的搜索解决方案。 此解决方案使您的客户能够快速准确地找到所需的内容。 具体来说，[!DNL Catalog Service]显示您的SaaS服务的目录数据，如要使用的[!DNL Live Search]。

本文提供了使用[!DNL Catalog Service]实现[!DNL Live Search]的分步说明。 要更新现有安装，请参阅[更新Live Search](#updating-live-search)。

## 受众

本文面向负责安装和配置Adobe Commerce实例的开发人员或团队中的系统集成商。

## 要求

- [Adobe Commerce](https://business.adobe.com/cn/products/magento/magento-commerce.html) 2.4.4+。 有关详细信息，请参阅[系统要求](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}。
- 运行cron作业和索引器

>[!IMPORTANT]
>
>在实施[!DNL Live Search]之前，请参阅[边界和限制](boundaries-limits.md)部分以确保[!DNL Live Search]符合您的业务需求。

## 重要更新

- 截至[!DNL Live Search] 3.0.2，[!DNL Catalog Service]扩展已捆绑到安装中。

- 截至[!DNL Live Search] 4.0.0，搜索适配器已[弃用](release-notes.md#live-search-400)。

## 支持的平台

- Adobe Commerce on Cloud (ECE) ：2.4.4+
- Adobe Commerce内部部署(EE) ：2.4.4+

>[!IMPORTANT]
>
> **HIPAA准备就绪**
>
>如果您正在将Adobe Commerce与HIPAA-Ready扩展和Healthcare加载项一起使用，请不要通过实时搜索处理任何受保护的健康信息(PHI)。 实时搜索不是HIPAA就绪的服务。
>
>有关详细信息，请参阅Adobe Commerce[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/compliance/hipaa-ready-service/overview)上的[HIPAA准备就绪](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/compliance/hipaa-ready-service/operations)指南和操作指南，其中列出了未准备好HIPAA的Commerce服务中的实时搜索。

## 工作流概述

载入[!DNL Live Search]要求您：

1. [安装](#install) [!DNL Live Search]扩展
1. [配置](#configure) API密钥
1. [同步](#sync)您的目录数据
1. [验证](#verify)是否已导出目录数据
1. [配置](#configuredata)数据
1. [测试](#test)连接
1. [验证](#capture)事件正在捕获数据
1. [自定义](#customize)您的店面

## &#x200B;1. 安装[!DNL Live Search]扩展 {#install}

[!DNL Live Search]是通过[Composer](https://getcomposer.org/)从[Adobe Marketplace](https://commercemarketplace.adobe.com/magento-live-search.html)安装为扩展的。 安装和配置[!DNL Live Search]后，Adobe [!DNL Commerce]开始与SaaS服务共享搜索和目录数据。 此时，*管理员*&#x200B;用户可以设置、自定义和管理搜索Facet、同义词和促销规则。

>[!BEGINTABS]

>[!TAB 新Commerce实例]

如果您在新的Commerce实例上安装[!DNL Live Search]，请按照以下说明操作。

1. 确认[cron作业](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)和[索引器](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/index-management)正在运行。

1. 使用Composer将Live Search模块添加到您的项目中：

   ```bash
   composer require magento/live-search --no-update
   ```

1. 更新依赖项并安装扩展：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. 禁用[!DNL OpenSearch]和相关模块，并安装[!DNL Live Search]。 不能在同一Commerce实例上同时启用[!DNL OpenSearch]和[!DNL Live Search]。

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   [!DNL Elasticsearch]继续管理店面的搜索请求，而[!DNL Live Search]服务在后台同步目录数据和索引产品。

1. 安装更新。

   ```bash
   bin/magento setup:upgrade
   ```

1. 验证以下[索引器](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/index-management)是否设置为“按计划更新”：

   - 产品信息源
   - 产品变型馈送
   - 目录属性信息源
   - 产品价格信息源
   - 范围网站数据馈送
   - 范围客户组数据馈送
   - 类别信息源
   - 类别权限信息源

验证索引器后，下一步是[配置API密钥](#configure)。

>[!TAB 现有Commerce实例]

如果您在现有Commerce实例上安装[!DNL Live Search]，请按照以下说明操作。

>[!NOTE]
>
>*管理员* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]**&#x200B;设置仅控制产品列表小组件。 没有&#x200B;*管理员*&#x200B;设置可禁用完整的[!DNL Live Search]店面体验（如搜索弹出框）。 使用此过程中的CLI模块命令，在配置[!DNL Live Search]时保持现有店面搜索处于活动状态。

1. 确认[cron作业](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)和[索引器](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/index-management)正在运行。

1. 使用Composer将Live Search模块添加到您的项目中：

   ```bash
   composer require magento/live-search --no-update
   ```

1. 更新依赖项并安装扩展：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. 禁用[!DNL Live Search]店面模块，同时启用`Magento_LiveSearchAdapter`。

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   [!DNL Elasticsearch]继续管理店面的搜索请求，而[!DNL Live Search]服务在后台同步目录数据和索引产品。 保持`Magento_LiveSearchAdapter`启用状态不会将店面搜索切换到[!DNL Live Search]；该模块只需保持启用状态，以便Commerce的搜索引擎依赖关系可以继续正确解析。

   >[!IMPORTANT]
   >
   >在此阶段启用`Magento_LiveSearchAdapter`，即使它在[!DNL Live Search] 4.0.0之前已[弃用](release-notes.md#live-search-400)。 `Magento\Search\Model\EngineResolver`依赖于正在启用的此模块，因此禁用此模块会因`500`错误而中断现有的店面搜索。 启用`Magento_LiveSearchMetrics`时也无法禁用`Magento_LiveSearchAdapter`，因为`Magento_LiveSearchMetrics`模块的`composer.json`声明了对`Magento_LiveSearchAdapter`的依赖关系。 您无需为此工作流禁用`Magento_LiveSearchMetrics`。

1. 安装更新。

   ```bash
   bin/magento setup:upgrade
   ```

1. 验证以下[索引器](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/index-management)是否设置为“按计划更新”：

   - 产品信息源
   - 产品变型馈送
   - 目录属性信息源
   - 产品价格信息源
   - 范围网站数据馈送
   - 范围客户组数据馈送
   - 类别信息源
   - 类别权限信息源

1. 启用[!DNL Live Search]扩展并禁用[!DNL OpenSearch]（Magento Elasticsearch和OpenSearch模块）。

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >不能在同一Commerce实例上同时启用[!DNL OpenSearch]和[!DNL Live Search]。 disable命令包含支持OpenSearch的Commerce模块的列表。 如果您的Commerce实例未安装模块，您将看到`module does not exist`错误。

1. 安装更新。

   ```bash
   bin/magento setup:upgrade
   ```

验证索引器后，下一步是[配置API密钥](#configure)。

>[!ENDTABS]

## &#x200B;2. 配置API密钥 {#configure}

需要Adobe Commerce API密钥及其关联的私钥才能将[!DNL Live Search]连接到Adobe Commerce的安装。 API密钥在[!DNL Commerce]许可证持有者的帐户中生成和维护，该持有人可以与开发人员或系统集成商共享它。 然后，开发人员可以代表许可证持有人创建和管理SaaS数据空间。 如果您已经有一组API密钥，则无需重新生成它们。

请参阅[Commerce Services Connector](../landing/saas.md)文章以了解如何配置API密钥。

## &#x200B;3. 同步您的目录数据 {#sync}

[!DNL Live Search]将目录数据移动到Adobe的SaaS基础架构。 数据被编入索引，搜索结果从此索引直接传送到店面。 根据大小和复杂性，索引可能需要30分钟到几个小时。

要开始将目录数据初始同步到SaaS服务，请按照以下顺序运行以下命令：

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

运行这些命令时，将开始将目录数据与SaaS服务进行初始同步。

>[!WARNING]
>
>在同步过程中，搜索和类别浏览操作不可用。 该过程可能需要1小时以上的时间，具体取决于目录大小。

### 监视器同步进度

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### 将来的产品更新

初始同步后，增量产品更新最多可能需要15分钟才能用于店面搜索。 若要了解详细信息，请参阅“索引”文档中的[流式产品更新](indexing.md)。

## &#x200B;4. 验证是否已导出数据 {#verify}

您可以验证从数据库中的Adobe Commerce导出的目录数据，并使用[!DNL Live Search] GraphQL工作区确认数据已成功同步到[!DNL Live Search]。

- 在数据库中，使用SQL查询查找以下表中的条目：

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >如果您收到`table does not exist`错误，请在`catalog_data_exporter_products`和`catalog_data_exporter_product_attributes`表中查找条目。 这些表名称在4.2.1之前的[!DNL Live Search]版本中使用。

- 使用带有默认查询的[GraphQL游乐场](https://experienceleague.adobe.com/zh-hans/docs/commerce/live-search/live-search-admin/graphql)（有关更多详细信息，请参阅[GraphQL引用](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/)）来验证以下内容：

  - 返回的产品计数接近您对商店视图的预期。
  - 将返回Facet。

有关其他帮助，请参阅支持知识库中的[[!DNL Live Search] 目录未同步](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)。

## &#x200B;5. 配置数据 {#configuredata}

正确配置产品数据可确保为您的客户获得良好的搜索结果。 在此部分中，您可以启用产品列表构件并分配类别。

### 启用产品列表小组件

安装[!DNL Live Search] 4.0.0+时，系统默认启用产品列表小组件。 启用小组件后，会为搜索结果和类别浏览产品列表页面使用不同的UI组件。 此UI组件直接调用[目录服务API](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search)，这将缩短响应时间。

如果您的[!DNL Live Search]版本低于4.0.0+，则必须手动启用产品列表小组件。

1. 从&#x200B;*管理员*，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在&#x200B;**[!UICONTROL Live Search]**&#x200B;下，选择&#x200B;**[!UICONTROL Storefront Features]**。
1. 将&#x200B;**[!UICONTROL Enable Product Listing Widgets]**&#x200B;设置为`Yes`。

   ![启用产品列表小组件](assets/ls-admin-enable-widget.png)

更改此配置时，将显示消息`Page cache is invalidated`。 您需要刷新Magento缓存以保存更改。

1. 通过执行以下操作之一访问[缓存管理](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/cache-management)页：

   - 单击工作区上方消息中的&#x200B;**[!UICONTROL Cache Management]**&#x200B;链接。
   - 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**。

1. Select **配置** [!UICONTROL Cache Type]并单击&#x200B;**[!UICONTROL Flush Magento Cache]**。

   刷新缓存后，立即对店面进行更改。

### 分配类别

[!DNL Live Search]中返回的产品必须分配给[类别](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/categories/categories)。 例如，在Luma中，产品被划分为“男性”、“女性”和“齿轮”等类别。 此外，还为“Top”、“Bottoms”和“Watches”设置了子类别。 这些类别分配可改进筛选时的粒度。

## &#x200B;6. 测试连接 {#test}

现在，在SaaS中使用目录数据，测试以确保在以下情况下返回产品数据：

- [!UICONTROL Search]框正确返回结果
- 类别浏览正确返回结果
- Facet在搜索结果页面上可用作过滤器

如果一切工作正常，[!DNL Live Search]已安装、连接并可以使用。

如果在店面中遇到问题，请检查`var/log/system.log`文件中是否有服务端的API通信失败或错误。

要允许[!DNL Live Search]通过防火墙，请将`commerce.adobe.io`添加到允许列表。

## &#x200B;7. 验证事件是否正在捕获数据 {#capture}

确保部署到您站点的店面事件正常工作。 此检查对于Headless实施尤其重要。

- 查看[!DNL Live Search]所需的[事件](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)。
- 确保[实时搜索仪表板](performance.md)显示的是来自非生产环境的数据。
- [验证事件集合](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify)。

## &#x200B;8. 针对您的店面进行自定义 {#customize}

您已安装[!DNL Live Search]扩展、同步、验证和配置您的数据。 下一步是确保[!DNL Live Search]构件符合商店的外观。

您可以根据需要通过定义自定义CSS规则来设置弹出框和PLP小组件的样式。 查看[样式弹出框元素](storefront-popover.md#styling-popover-example)和[产品列表页小组件](plp-styling.md#styling-example)。

如果您希望扩展小组件的功能，则每个小组件的源代码在公共存储库中可用。
在此方案中，您可以根据自己的需求自定义JavaScript，然后将自定义代码托管在您的CDN上。 此自定义脚本与[!DNL Live Search]服务通信并返回正常结果，从而允许您控制小组件的功能。

- [PLP构件存储库](https://github.com/adobe/storefront-product-listing-page)
- [搜索栏存储库](https://github.com/adobe/storefront-search-as-you-type)

## 正在更新[!DNL Live Search] {#updating-live-search}

在更新[!DNL Live Search]之前，请检查使用编辑器安装的[!DNL Live Search]版本。

```bash
composer show magento/module-live-search | grep version
```

要更新[!DNL Live Search]，请从命令行运行以下命令：

```bash
composer update magento/live-search --with-dependencies
```

要更新到主要版本，例如从3.1.1到4.0.0，请按如下方式编辑项目的根[!DNL Composer] `.json`文件：

1. 如果当前安装的`magento/live-search`版本为`3.1.1`或更低版本，并且要升级到版本`4.0.0`或更高版本，请在升级之前运行以下命令：

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   有关当前安装的`magento/live-search`版本的信息，请运行以下命令：

   ```bash
   composer show magento/live-search
   ```

1. 打开根`composer.json`文件并搜索`magento/live-search`。

1. 在`require`部分中，更新版本号，如下所示：

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. 保存`composer.json`。 然后，从命令行运行以下命令：

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## 正在卸载[!DNL Live Search]

要卸载[!DNL Live Search]，请参阅[卸载模块](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/installation-guide/tutorials/uninstall-modules)。

## [!DNL Live Search]包

[!DNL Live Search]扩展包含以下包：

| 包 | 描述 |
| --- | --- |
| `module-live-search` | 允许商家配置其针对分面、同义词、查询规则等的搜索设置，并提供对只读GraphQL游乐场的访问权限，以测试来自&#x200B;*管理员*&#x200B;的查询。 |
| `module-live-search-storefront-popover` | “键入时搜索”弹出框取代了标准快速搜索，并返回排名最前的搜索结果的数据和缩略图。 |
| `module-live-search-product-listing` | 为搜索和浏览(PLP)结果提供覆盖范围，并包括页面上的分面、排序和产品卡区域。 |
| `module-live-search-adapter` | **（截至[!DNL Live Search] 4.0.0，搜索适配器已[弃用](release-notes.md#live-search-400)。）** 将搜索请求从店面路由到[!DNL Live Search]服务，并在店面中呈现结果。 <br /> — 类别浏览 — 将请求从店面[顶部导航](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/catalog/navigation/navigation-top)路由到搜索服务。<br /> — 全局搜索 — 将请求从[快速搜索](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/catalog/search/search)字段路由到[!DNL Live Search]服务。 快速搜索字段位于店面页面的右上角。 |

## [!DNL Live Search]依赖项

用于安装[!DNL Live Search]扩展的[!DNL Composer]中继包包括以下模块依赖项。

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## 高级概念

以下部分提供了使用[!DNL Live Search]和[!DNL Catalog Service]时更高级的主题。

### 端点

[!DNL Live Search]通过`https://catalog-service.adobe.io/graphql`处的端点进行通信。

由于[!DNL Live Search]没有访问完整产品数据库的权限，[!DNL Live Search] GraphQL和Commerce核心GraphQL API没有完全奇偶校验。

Adobe建议直接调用SaaS API，尤其是目录服务端点。

- 通过绕过Commerce数据库/Graphql进程来提高性能并降低处理器负载
- 要获得性能并减少处理器负载，请使用[!DNL Catalog Service]联合从单个终结点调用[!DNL Live Search]、[!DNL Catalog Service]和[!DNL Product Recommendations]。

对于某些用例，调用[!DNL Catalog Service]以获取产品详细信息和类似方案可能更好。 有关详细信息，请参阅[refineProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product) GraphQL查询。

如果您有自定义Headless实施，请查看[!DNL Live Search]引用实施：

- [PLP小组件](https://github.com/adobe/storefront-product-listing-page)
- [[!DNL Live Search]字段](https://github.com/adobe/storefront-search-as-you-type)

默认情况下，如果您未使用搜索适配器、Luma构件或AEM CIF构件等标准组件，则自动收集用户交互数据将不起作用。 Adobe AI将使用此收集的数据进行智能推销和性能跟踪。 要解决此问题，您需要开发自定义解决方案，以采用Headless方式实施此数据收集。

[!DNL Live Search]的最新版本已使用[!DNL Catalog Service]。

### 语言支持

[!DNL Live Search]小组件支持以下语言：

|  |  |  |  |
|---|---|---|---|
| 语言 | 区域 | 语言代码 | Magento区域设置 |
| 保加利亚语 | 保加利亚 | bg_BG | bg_BG |
| 加泰罗尼亚语 | 西班牙 | ca_ES | ca_ES |
| 捷克语 | 捷克共和国 | cs_CZ | cs_CZ |
| 丹麦语 | 丹麦 | da_DK | da_DK |
| 德语 | 德国 | de_DE | de_DE |
| 希腊语 | 希腊 | el_GR | el_GR |
| 英语 | 英国 | en_GB | en_GB |
| 英语 | 美国 | en_US | en_US |
| 西班牙语 | 西班牙 | es_ES | es_ES |
| 爱沙尼亚语 | 爱沙尼亚 | et_EE | et_EE |
| 巴斯克语 | 西班牙 | eu_ES | eu_ES |
| 波斯语 | 伊朗 | fa_IR | fa_IR |
| 芬兰语 | 芬兰 | fi_FI | fi_FI |
| 法语 | 法国 | fr_FR | fr_FR |
| 加利西亚语 | 西班牙 | gl_ES | gl_ES |
| 印地语 | 印度 | hi_IN | hi_IN |
| 匈牙利语 | 匈牙利 | hu_HU | hu_HU |
| 印尼语 | 印度尼西亚 | id_ID | id_ID |
| 意大利语 | 意大利 | it_IT | it_IT |
| 日语 | 日本 | ja_JP | ja_JP |
| 朝鲜语 | 韩国 | ko_KR | ko_KR |
| 立陶宛语 | 立陶宛 | lt_LT | lt_LT |
| 拉脱维亚语 | 拉脱维亚 | lv_LV | lv_LV |
| 挪威语 | 挪威博克马尔语 | nb_NO | nb_NO |
| 荷兰语 | 荷兰 | nl_NL | nl_NL |
| 波兰语 | 波兰 | pl_PL | pl_PL |
| 葡萄牙语 | 巴西 | pt_BR | pt_BR |
| 葡萄牙语 | 葡萄牙 | pt_PT | pt_PT |
| 罗马尼亚语 | 罗马尼亚 | ro_RO | ro_RO |
| 俄语 | 俄罗斯 | ru_RU | ru_RU |
| 瑞典语 | 瑞典 | sv_SE | sv_SE |
| 泰语 | 泰国 | th_TH | th_TH |
| 土耳其语 | 土耳其 | tr_TR | tr_TR |
| 中文 | 中国 | zh_CN | zh_Hans_CN |
| 中文 | 台湾 | zh_TW | zh_Hant_TW |

如果构件检测到Commerce管理语言设置与支持的语言匹配，则它会默认为该语言。 否则，小组件将默认使用英语。 在Admin中，通过导航到&#x200B;_[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options]来配置语言设置。

管理员还可以设置[搜索索引](settings.md#language)的语言，以帮助确保获得更好的搜索结果。

### 构件代码存储库

产品列表页面构件和[!DNL Live Search]字段构件的代码可从GitHub下载。

有权访问代码的开发人员可以自定义代码的工作方式和外观。 他们在自己的服务器上托管代码，但仍使用[!DNL Live Search]服务。

- [PLP小组件](https://github.com/adobe/storefront-product-listing-page)
- [搜索栏](https://github.com/adobe/storefront-search-as-you-type)

### Data Export扩展

启用[!DNL Live Search]后，Data Export扩展将在Commerce应用程序和[!DNL Live Search]之间同步Commerce数据。 此过程确保店面上有最新的Commerce数据。 在Admin中，您可以使用数据管理功能板检查同步状态。 您可以使用Commerce CLI和日志管理数据导出过程并排除其故障。 有关详细信息，请参阅[数据导出指南](../data-export/overview.md)。

### Inventory management

[!DNL Live Search]支持Commerce中的[Inventory management](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/inventory/introduction)功能。 要启用完全支持，您必须[将](install.md#updating-live-search)依赖项模块`commerce-data-export`更新为版本102.2.0+。

[!DNL Live Search]返回一个布尔值，表明产品在Inventory management中是否可用，但不包含有关哪个来源具有库存的信息。

### 价格索引器

[!DNL Live Search]客户可以使用[SaaS价格索引器](../price-index/price-indexing.md)，它提供了更快的价格更改更新和同步时间。

### 价格支持

[!DNL Live Search]小组件支持Adobe Commerce支持的大多数（但不是所有）价格类型。

目前支持基本价格。 不受支持的高级价格包括：

- 成本
- 最低广告价格

查看[API Mesh](../catalog-service/mesh.md)以了解更复杂的价格计算。

价格格式支持Commerce实例中的区域设置配置设置： *存储* >设置> *配置* >常规> *常规* >本地选项>区域设置。

### Headless店面支持

（可选）安装扩展应用程序的现有GraphQL覆盖范围的`module-data-services-graphql`模块，以包含店面行为数据收集所需的字段。

```bash
composer require magento/module-data-services-graphql
```

此模块可向GraphQL查询添加其他上下文：

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### B2B支持

[!DNL Live Search]支持[B2B功能](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/b2b/guide-overview)及其他[限制](boundaries-limits.md#b2b-and-category-permissions)。

### PWA支持

[!DNL Live Search]可与PWA Studio配合使用，但storefront开发人员发现与其他Commerce实施存在差异，尤其是在某些GraphQL驱动的方案和响应特征中。

- 与使用本机PWA店面的[!DNL Live Search]相比，当前[!DNL Live Search]的Commerce实现需要更多的处理时间来返回搜索结果。
- PWA中的[!DNL Live Search]不支持[事件处理](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/)。 因此，搜索报表和智能促销在PWA商店中不起作用。
- 使用[PWA Studio](https://developer.adobe.com/commerce/pwa-studio/)时，GraphQL不支持直接筛选`description`、`name`、`short_description`，但是这些字段可以通过更一般的筛选器返回。

要将[!DNL Live Search]与PWA Studio结合使用，集成商还必须：

1. 安装[livesearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils)。
1. 在`storeDetails`对象中设置`environmentId`。

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### Cookies

为了改进搜索功能，[!DNL Live Search]收集用户交互数据并将此信息存储在浏览器Cookie中。 启用Cookie限制时，此数据收集需要用户同意。 [!DNL Live Search]和[!DNL Product Recommendations]共享相同的数据收集机制和Cookie处理。 有关Cookie限制和隐私合规性的详细信息，请参阅[处理Cookie限制](../product-recommendations/setting-cookie.md)。
