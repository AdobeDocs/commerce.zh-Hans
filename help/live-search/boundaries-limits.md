---
title: 边界和限制
description: 了解[!DNL Live Search]的界限和限制，以确保其满足您的业务需求。
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# 边界和限制

在网站搜索方面，Adobe Commerce会为您提供各种选项。 为了确保[!DNL Live Search]和[!DNL Catalog Service]满足您的业务需求，请查看以下边界和限制。 如果您需要高级搜索功能，例如内容搜索、自带算法(BYOA)或基于属性的促销，请考虑使用第三方搜索解决方案。

## 常规

- 从[!DNL Live Search] 4.0.0开始，搜索适配器已[弃用](release-notes.md#live-search-400)。 产品列表页面(PLP)小组件是所有[!DNL Live Search]实施都支持的解决方案。 搜索适配器将仅接收安全相关更新。 有关迁移到PLP小组件的信息，请参阅[迁移指南](migrate-to-plp.md)。
- 安装[!DNL Live Search]后，[高级搜索](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/catalog/search/search)模块被禁用，店面页脚中的高级搜索链接被删除。
- [层定价](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/products/pricing/product-price-tier)在[!DNL Live Search]字段和产品列表页小部件中不受支持。
- 产品价格包含增值税(VAT)，但[!DNL Live Search]不能将增值税显示为单独的值。
- 不支持内容搜索（CMS页面和块）。
- 可分页的结果数量上限为10,000。 为了确保购物者在类别或搜索结果中包含大量产品时不必使用深度分页，请提供有意义的方法来过滤产品。
- 每个属性（包括描述和自定义属性）硬限制为1MB。
- 搜索适配器不支持使用自定义源模型创建并用作彩块化的产品属性。 若要支持此功能，您必须使用[产品列表页小组件](plp-styling.md)。
- 不支持自定义产品类型。
- 不支持使用`"is_user_defined": false`以编程方式创建的自定义属性。
- 您可以使用“开头为”或“包含”条件筛选结果，但存在一些限制，如[开发人员文档](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations)中所述。
- 您只能跟踪去年内的绩效指标。
- 如果搜索查询包含多个单词，则单词之间的空格会导致将它们视为单独的搜索词。 如果要考虑多词搜索查询，请使用[同义词](./synonyms.md)。
- [!DNL Live Search]不支持本地的[搜索词重定向](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/catalog/search/search-terms)。 通过使用Fastly或其他自定义配置实施重定向。

## 索引

- [!DNL Live Search] [索引](indexing.md)每个商店视图最多包含450个产品属性。 这些属性的分布如下所示：
  - 50个可排序的属性
  - 200个可过滤属性
  - 200个可搜索属性
- [!DNL Live Search]仅对Adobe Commerce数据库中的产品编制索引。
- CMS页面未编制索引。
- 默认情况下，SKU、名称和类别属性可搜索，并且无法从搜索中排除。 如果类别中没有预期的产品，请确保从这些类别中取消分配这些产品。

## Facet

- 默认情况下，您最多可以将100个可筛选属性配置为Facet。 符合条件的商家可以通过[Adobe支持](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}请求将彩块增加到最多500个；批准取决于资格和绩效评估。
- 在一个Facet中，最多可返回100个分段。 如果您需要返回100个以上的分段，请[创建一个支持票证](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)，以便Adobe分析性能影响并确定为您的环境提高此限制是否可行。
- 动态Facet会导致大型索引和高序度索引的性能问题。 如果您已创建动态Facet，并且发现任何性能下降或页面未加载但存在超时错误，请尝试将您的Facet更改为Pinded以确定这是否解决了您的性能问题。
- Stock状态(`quantity_and_stock_status`)不支持作为Facet。 在云基础架构和内部部署的[!DNL Adobe Commerce]上，您可以在管理员中设置[!UICONTROL Display Out of Stock Products] = [!UICONTROL No]以筛选缺货产品。 [PLP小组件](plp-styling.md)模块本机支持此功能。 该设置在[!DNL Adobe Commerce as a Cloud Service]管理员中不可用，因此请改用`inStock` API筛选器。 有关详细信息，请参阅[管理缺货的产品](manage-out-of-stock-products.md)。
- 不支持将日期类型属性作为Facet。
- 将属性添加为Facet后，对该属性元数据所做的任何更改都不会反映在Facet中。
- 您最多可以有50个可排序属性和200个可搜索属性。

## 查询

- [!DNL Live Search]对查询使用唯一的[GraphQL端点](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/)以支持动态彩块化和按类型搜索等功能。 尽管与[GraphQL API](https://developer.adobe.com/commerce/webapi/graphql/)类似，但存在一些差异，并且某些字段不完全兼容。
- 搜索查询中可返回的最大结果数为10,000。
- 每页结果的最大数量为100。
- 无法使用日期类型属性筛选结果。

>[!NOTE]
>
>按位置排序需要有效的`categoryPath`或`categoryIds`筛选器处于活动状态。 [了解详情](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids)。

## 搜索促销

- 每个存储视图的最大搜索推销[规则](rules.md)数为50。
- 每个规则的最大条件数为10。
- 每个规则的最大事件数为25。
- 当选择默认排序顺序“排序依据：最相关”时，规则和手动排名产品将应用于搜索结果。 如果购物者更改排序顺序，则规则和手动排名不再有效。
- 为了避免分页响应产生不可预测的结果，固定产品的数量不应超过请求的页面大小。

## 同义词

- [!DNL Live Search]在每个存储视图中最多可管理200个[同义词](synonyms.md)。

## 类别促销

- 您可以为每个商店视图为每个类别创建一个规则。
- 每个规则的最大条件数为10。
- 每个规则的最大事件数为25。
- 当在店面中打开特定类别并且存在该类别的规则时，将应用规则。 对于类别促销规则，默认排序顺序为“排序依据：职位”。 如果购物者更改排序顺序，则所有隐藏、固定和隐藏的产品将不再排序。

## B2B和类别权限

- 如果产品未添加到默认共享目录，则不会显示产品。
- 使用[类别权限](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/categories/category-permissions)限制客户组：
  - 必须将产品分配给根类别。 (**注意：**&#x200B;您可以通过将SaaS Data Export扩展更新到103.4.0+版来移除此限制。 请参阅[管理数据导出扩展](../data-export/manage-extension.md)。
  - 必须向“未登录”客户组提供“允许”浏览权限。
  - 要将产品限制为“未登录”客户组，请转到每个类别并为每个[客户组](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage)设置权限。
- 目前不支持在PWA Studio中使用PLP小组件对B2B提供开箱即用支持。 但是，您可以[使用API](install.md#pwa-support)来实施此功能。
- [!DNL Live Search]中的类别Facet可能显示无法显示给特定[客户组](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage)的类别。
- [!DNL Live Search]最多可支持1,000个客户组。

## [!DNL Storefront popover]

- [[!DNL popover]](storefront-popover.md)仅适用于使用&#x200B;*Luma*&#x200B;主题或基于&#x200B;*Luma*&#x200B;的自定义主题的商店。 搜索结果页面上的痕迹导航缺少&#x200B;*Luma*&#x200B;样式。
- [!DNL popover]不支持&#x200B;*Blank*&#x200B;主题。
- 快速订购单不支持[!DNL popover]。
- 不支持愿望清单和产品比较。
- 不支持秘鲁索尔(PEN)的货币符号。

## 故障排除

有关对[!DNL Live Search]中常见问题进行故障排除的帮助，请参阅以下知识库文章：

- [[!DNL Live Search] 目录未同步](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) — 为产品目录数据未在Adobe Commerce存储和Live Search服务之间正确同步提供解决方案。 本文介绍如何验证同步状态、识别同步错误以及解决数据同步问题。
- [[!DNL Live Search] 功能板和搜索结果排名不正确](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect) — 解决实时搜索功能板中显示的搜索结果或性能量度未按预期显示的问题。 本文介绍如何解决排名差异和数据仪表板数据不一致的问题。
- [[!DNL Live Search] Facet未按字母顺序排序](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted) — 解决了Facet值按意外顺序而非按字母顺序显示的问题。 本文提供了配置和更正店面彩块化排序行为的步骤。

如果您需要其他帮助，请联系[支持](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)。
