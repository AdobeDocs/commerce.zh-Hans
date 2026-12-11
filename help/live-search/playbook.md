---
title: '[!DNL Live Search]疑难解答'
description: 解决常见的[!DNL Live Search]问题，包括排名、重复结果、错误代码、Facet和同步时间。
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# [!DNL Live Search]疑难解答

本主题涵盖商家在[!DNL Live Search]中遇到的最常见问题、发生原因以及如何解决这些问题。 当您调查相关性问题时，可将其与[最佳实践](best-practice.md)一起使用，并与[添加用于促销配置的规则](rules-add.md)一起使用。

每个问题都遵循相同的模式：症状、原因和解决方法。

## 搜索相关性和排名 {#relevance}

当搜索以错误的顺序返回正确的产品，或返回松散相关的产品时，就会出现这些问题。

### 主要产品排名低于其自身的附件 {#primary-below-accessories}

**症状：**&#x200B;购物者搜索特定产品（通常按SKU或型号名称），但相关附件或低值变体的排名高于该产品。

**示例：**&#x200B;商家销售型号为`LH2569`的旗舰LED灯条。 搜索`LH2569`将返回一个灯条护盖，然后返回另一个灯条模型，最后返回到`LH2569`本身。

**原因：**&#x200B;默认情况下，[!DNL Live Search]根据基于关键字的文本相关性排名，而不是购物者意图。 通常是由多种因素共同导致出现这种情况：

- **字段长度标准化：**&#x200B;较短的产品名称（典型附件）得分可以高于或高于较长的描述性名称，即使较长的名称是更好的匹配项。
- **关键词频率：**&#x200B;如果搜索词出现在附件名称和描述中比出现在主要产品中更频繁，则基于频率的评分对附件有利。
- **精简行为数据：**&#x200B;如果智能排名信号（如&#x200B;*购买次数最多*&#x200B;和&#x200B;*查看次数最多*）尚未为主SKU累积，则任何信息都无法抵消文本相关性。
- **没有区分主要产品与附件的属性：**&#x200B;没有提升功能、规则或专用属性，[!DNL Live Search]没有信号表示优先选择一种产品。

文本相关性通常在排名中占主导地位，因为其分数不受限制，而行为影响则受到限制。 查看[智能排名提升](rules-add.md#intelligent-ranking-boost)。

**分辨率：**

1. 在&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格中运行查询，以查看排名最前的结果排名。 请参阅[添加规则](rules-add.md)。

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. 减少关键词重复。 确保附件名称和说明不重复父产品的型号。
1. 创建目标[搜索促销规则](rules-add.md)以固定或提升其自己的查询的主SKU。
1. 确认智能排名和事件配置正确，以便行为信号可以累积。 查看[利用产品元数据](best-practice.md#leverage-product-metadata)和[[!DNL Live Search] 事件](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)。
1. 在&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格中再次测试，并在[性能工作区](performance.md)中监视&#x200B;**[!UICONTROL Avg. click position]**。

### 部分单词和词干匹配返回松散相关的产品 {#partial-word-stemming}

**症状：**&#x200B;搜索返回的产品只与单词的一部分或不同形式的单词匹配。

**示例：**

- **复合词：**&#x200B;搜索“冰淇淋”将返回只包含“冰淇淋”或只包含“冰淇淋”的产品，即使它们不是冰淇淋产品。
- **词干：** [!DNL Live Search]将单词减少到其根形式，以便“walking”和“walks”都匹配“walk”。 有时，单词会指向与不相关产品匹配的短片段。

**原因：** [!DNL Live Search]将复合词分成多个部分，并在其根形式中插入一些词以支持部分匹配。 对于某些术语，这会显示不相关的产品。

**分辨率：**

1. 使用确切的搜索词和受影响的产品确认行为。
1. 如果特定术语始终无法触发，请添加映射拆分和组合表单的[同义词](synonyms-add.md)或调整搜索规则以减少影响。
1. 如果问题影响高价值搜索词，请打开支持服务单，其中包含确切的查询以及当前和预期的结果。 支持人员可以对特定术语应用目标词干异常。

### 模型名称和编号变化返回意外结果 {#model-variations}

**症状：**&#x200B;当购物者输入与目录数据格式不同的模型名称或标识符时，搜索会返回不相关的结果。

**示例：**&#x200B;购物者搜索`1855pro2`，但产品存储为`18-55 Pro II`。

**原因：**&#x200B;如果间距、标点符号和罗马数字存在差异，则查询无法与显示在目录中的标识符匹配。 因此，搜索可能会返回不相关的产品或忽略预期产品。

**分辨率：**

- 添加映射格式的[同义词](synonyms-add.md)，例如`1855pro2`到`18-55 Pro II`。
- 当许多产品需要变体时，请创建包含常用别名的可搜索产品属性，如`1855pro2`、`18-55 Pro II`和`18 55 Pro 2`：

  1. 在属性的&#x200B;**[!UICONTROL Storefront Properties]**&#x200B;下，将&#x200B;**[!UICONTROL Use in Search]**&#x200B;设置为&#x200B;**[!UICONTROL Yes]**。
  1. 在相关产品上，添加要匹配的搜索词。
  1. 等待下一个同步和索引周期。

  此时将显示产品，其中包含其他术语。

## 搜索结果准确性 {#accuracy}

当结果包括重复的产品、省略的产品或店面之间的差异时，就会出现这些问题。

### 同一产品出现多次 {#duplicate-results}

**症状：**&#x200B;同一产品在结果中出现多次。

**原因：**&#x200B;最常见的是，启用产品时，产品的SKU已更改。

**分辨率：**

1. 将SKU设置回其原始值。
1. 禁用产品并保存它。
1. 等到搜索结果中不再显示该产品。
1. 将SKU更新为新值。
1. 再次启用产品并保存它。

要防止出现这种情况，请始终在更改产品的SKU之前禁用该产品，等待同步，然后更新并启用它。

### 搜索、类别或列表页面中缺少产品 {#missing-products}

**症状：**&#x200B;显示的产品少于预期数量。 例如，如果页面大小为12，则仅返回11个产品。

**原因和分辨率：**

- **缺货配置不匹配：**&#x200B;如果&#x200B;**[!UICONTROL Enable Product Listing Widgets]**&#x200B;设置为&#x200B;**[!UICONTROL No]**&#x200B;且&#x200B;**[!UICONTROL Display Out of Stock Products]**&#x200B;设置为&#x200B;**[!UICONTROL No]**，则[!DNL Live Search] API会返回缺货产品，但店面在呈现页面时会删除这些产品。 确认库存状态更改已同步，并刷新Commerce页面缓存。 结果缓存时间最长为15分钟。 **[!UICONTROL Display Out of Stock Products]**&#x200B;在[!DNL Adobe Commerce as a Cloud Service]管理员中不可用。 查看[管理缺货产品](manage-out-of-stock-products.md)。
- **在没有先禁用产品的情况下更改了SKU：**&#x200B;请参阅[同一产品出现多次](#duplicate-results)。

要进行故障排除，请直接针对目录索引运行GraphQL查询，并将结果与店面页面显示的结果进行比较。 请参阅[GraphQL](graphql.md)。

### 弹出窗口和结果页面显示不同的结果 {#popover-mismatch}

**症状：**&#x200B;弹出窗口和搜索结果页面返回同一查询的不同结果。

**原因：**&#x200B;弹出框和结果页面使用不同的配置或缓存。 在混合或自定义部署中，他们可能还会使用不同的搜索技术。 查看[店面小组件](storefront-widgets.md)。

**分辨率：**&#x200B;确认二者以相同方式调用[!DNL Live Search]，且没有旧版或回退搜索实现仍部分处于活动状态。

## 查询时出错 {#errors}

当您查询[!DNL Live Search]时，从店面或直接通过API返回这些错误。

### 错误代码1001：未找到索引 {#error-1001}

**原因：**&#x200B;查询的产品索引尚未创建，或者权利或同步尚未完成。

**分辨率：**

1. 确认您的帐户权利处于活动状态。
1. 确认已成功同步目录数据和属性元数据。
1. 如果在预期的同步时间后问题仍然存在，请联系支持人员，向其提供环境ID和确切的查询。 有关同步时间，请参阅[索引](indexing.md)。

### 错误代码1002：搜索执行错误 {#error-1002}

**原因：**&#x200B;属性元数据与该属性的Facet配置不匹配。 例如，数据类型或过滤器类型不同。

**分辨率：**

1. 在Admin中，转到&#x200B;**[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**。
1. 将Facet配置与相关属性的属性元数据进行比较。
1. 如果发现不匹配，如数字、多选、前端输入或数据类型，请从Facet中删除该属性，再次添加它并发布。
1. 再次查询前，请至少等待15分钟。
1. 如果问题影响特定的存储视图，请对每个存储视图重复这些步骤。

### “客户端ID无效”或API密钥错误 {#api-key-errors}

**原因：** API密钥(`x-api-key`)与您调用的环境不匹配。

**分辨率：**

- 对于生产终结点(`catalog-service.adobe.io/graphql`)，请使用Commerce Services Connector中的&#x200B;**[!UICONTROL Production Public Key]**。
- 对于沙盒终结点(`catalog-service-sandbox.adobe.io/graphql`)，请使用&#x200B;**[!UICONTROL Sandbox Public Key]**。

确认密钥与环境匹配，然后再次测试。

## 彩块化和筛选 {#facets}

这些问题会影响出现的方面以及返回的选项数量。

### 某个属性未出现在方面列表中 {#attribute-missing-from-facets}

**原因：**&#x200B;属性不可过滤，或其元数据尚未同步。

**分辨率：**

- 确认属性具有以下店面属性。 有关说明，
请参阅[添加方面](facets-add.md)。
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- 确认属性元数据已成功同步到[!DNL Catalog Service]。

### 彩块化查询未返回彩块化 {#no-facets}

**原因：**&#x200B;没有为存储视图配置Facet，或者属性元数据尚未同步。

**分辨率：**

- 确认已为商店视图配置了Facet。
- 确认属性元数据已同步到索引服务。

### Facet选项的上限为100 {#facet-cap}

**原因：**&#x200B;默认情况下，Facet最多返回100个选项。

**分辨率：**&#x200B;若要提高限制，请打开一个描述目录大小和用例的支持票证。 Adobe会先评估性能影响，然后再为您的环境提高性能。 请参阅[边界和限制](boundaries-limits.md#facets)。

## 产品类型 {#product-types}

某些产品类型需要数据导出模块的最低版本。

### 无法正确显示捆绑包和分组产品 {#bundle-grouped}

**原因：**&#x200B;支持捆绑包和分组产品，但需要`commerce-data-export`版本101.3.1或更高版本。

**解决方案：**&#x200B;在进一步排除故障之前，请确认您的模块版本并根据需要对其进行更新。

## 配置更改和同步计时 {#sync-timing}

在管理员或目录中进行更改需要一段时间才能获得搜索结果。 当更改未按预期显示时，可使用此部分。

### 更改尚未反映在搜索结果中 {#change-not-reflected}

**原因：**

- 搜索结果缓存时间最长为15分钟。
- 更改产品属性元数据（如可搜索、可排序或可过滤设置）以及更改同义词时，需要重新索引。

有关每种类型的更改所需的时间，请参阅[索引](indexing.md)。

**分辨率：**&#x200B;要在测试时绕过缓存，请执行下列操作之一：

- 在[!DNL Live Search]管理员中，添加规则时请使用&#x200B;**[!UICONTROL Test your rule]**&#x200B;窗格。
- 传递HTTP标头`Magento-Is-Preview: true`。

## 促销和同义词限制 {#limits}

[!DNL Live Search]限制您可以配置的规则、同义词和属性的数量。

### 您已达到促销、同义词或属性限制 {#limit-reached}

**原因：** [!DNL Live Search]强制实施默认限制以保护大规模性能，例如每个存储视图50个搜索促销规则和200个同义词。 其他限制适用于每个规则的手动排名事件、可排序、可过滤和可搜索属性以及方面值。

**分辨率：**&#x200B;如果您的目录大小或用例需要更高的限制，请打开一个描述您的目录和配置的支持票证。 Adobe会逐个评估增加的价值。 请参阅[边界和限制](boundaries-limits.md)。

## 常见问题解答 {#faq}

+++我是否可以将智能排名策略（例如购买次数最多）与手动排序选项结合使用？

不适用。 智能排名策略不能与常规排序选项结合使用。

+++

+++我能否对属性创建手动排序顺序（例如，首先显示顶级品牌，而不是按字母顺序显示）？

不适用。 当前不支持对属性进行手动排序。

+++

+++我能否在类别页面上禁用[!DNL Live Search]并将其仅用于搜索页面？

不适用。 [!DNL Live Search]默认应用类别促销，只要启用了它。 查看[类别推销](category-merch.md)。

+++

+++[!DNL Live Search]是否支持多源清单？

是的。当`commerce-data-export`的版本为102.2.0或更高版本时，[!DNL Live Search] 4.0.0及更高版本支持Inventory management（以前称为多Source清单或MSI）。 请参阅[发行说明](release-notes.md)。

+++

+++PLP小部件和弹出框是否使用相同的数据源？

不适用。 弹出框直接使用搜索服务。 PLP小组件使用目录店面服务，该服务可提供更多数据，如类别名称和变体信息，但延迟稍高。 查看[店面小组件](storefront-widgets.md)。

+++

+++智能排名需要多久才能反映新购物者的行为？

智能排名信号（如&#x200B;*购买次数最多*&#x200B;和&#x200B;*查看次数最多*）取决于购物者活动，该活动通过事件收集并每天处理多次。 在评估影响之前，请留出几天到几周的代表性流量。

+++

## 更多帮助 {#more-help}

有关更多疑难解答，请参阅以下知识库文章：

- [[!DNL Live Search]目录未同步](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [[!DNL Live Search]仪表板和搜索结果排名不正确](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search]个Facet未按字母顺序排序](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

如果您需要更多帮助，请联系[Adobe Commerce支持](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)。
