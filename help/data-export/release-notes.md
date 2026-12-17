---
title: '[!DNL SaaS Data Export Extension]发行说明'
description: Adobe Commerce的[!DNL Data Export Extension]的最新发行信息。
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: f87a3d1cd1e8c0923fcf2dc5a763a5c1da4f1251
workflow-type: tm+mt
source-wordcount: '3867'
ht-degree: 0%
---
# [!DNL SaaS Data Export Extension]发行说明

以下发行说明介绍了[!DNL SaaS data export]扩展的最新版本。 为当前的主要发行版本提供支持。 提供了旧版本的发行说明以供参考。

更新包括：

![新](../assets/new.svg)新功能
![修复](../assets/fix.svg)修复和改进
![错误](../assets/bug.svg)已知问题

>[!NOTE]
>
>[!DNL SaaS data export]扩展是随[!DNL Live Search]、[!DNL Product Recommendations]和[!DNL Catalog Service]一起自动安装的模块集合。 您可以使用[!DNL Composer]检查系统上安装的版本。 在某些情况下，您可能希望升级系统上的数据导出扩展以获取修复或新功能，而不更新Commerce服务版本。

## 2026版 {#release-notes-2026}

### 103.6.4发行版

_2026年12月16日_

![修复](../assets/fix.svg)更正了导致依赖项注入编译失败的条件。<!--MDEE-1501-->

### 103.6.3发行版

_2026年12月9日_

![修复](../assets/fix.svg)添加了从管理员定义和管理自定义类别属性的功能。 <!--MDEE-1463-->
![修复](../assets/fix.svg)应用不同折扣类型时更正了层价格处理。 <!--MDEE-1494-->
![修复](../assets/fix.svg)切换库存时修复的产品可用性更新。<!--MDEE-729-->

### 103.6.2发行版

_2026年12月4日_

![修复](../assets/fix.svg)**已改进API请求的URL验证。** 此修复降低了凭据向意外目标公开的风险。<!--MDEE-1495-->

### 103.6.1发行版

_2026年11月16日_

![修复](../assets/fix.svg)已删除`InventoryDataExporter`和`SaaSInventory`模块。 因此，不再导出某些与清单相关的数据。 <!--MDEE-1482-->
![修复](../assets/fix.svg)删除过时的中继。<!--MDEE-1197-->

### 103.6.0发行版

_2026年10月21日_

![新增](../assets/new.svg) **产品审核摘要属性** — 添加了系统管理的产品属性，这些属性具有批准的审核计数(`ac_review_count`)和平均评分(`ac_rating_summary`)。 启用审核摘要同步后，这些值将导出到目录服务，以便存储端可以显示审核计数和星级评定。<!--MDEE-1414-->

### 103.5.2发行版

_2026年10月19日_

![修复](../assets/fix.svg) **一致的类别标识** — 已使用在Adobe Commerce as a Cloud Service、Adobe Commerce云和本地支持的[目录服务GraphQL API for Storefront Services](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"}中的类别ID和商店视图代码还原类别馈送标识。 此更新可防止类别移动错误地将类别标记为已删除。<!--MDEE-1473-->

![修复](../assets/fix.svg) **PHP 8.5**&#x200B;上的可靠属性选项处理 — 修复了属性选项值处理，以防止在选项标签引用缺少的存储时出现产品馈送导出错误。<!--MDEE-1472-->

![修复](../assets/fix.svg) **PHP 8.5**&#x200B;上可靠的可配置产品同步 — 修复了null子属性值阻止可配置产品正确同步的问题。<!--MDEE-1474-->

### 103.5.1发行版

_2026年10月14日_

![修复](../assets/fix.svg) **现在，在管理UI中创建产品属性时，Number属性类型可用**。 此属性在Live Search中启用数字排序和范围过滤。<!--MDEE-1416 -->

### 103.5.0发行版

_2026年10月13日_

![修复](../assets/fix.svg) **导出的元数据中的属性可见性准确** — 修复了属性可见性字段导出管理员可见性设置而非店面可见性设置的问题。 现在，连接的Commerce服务将获得每个属性的正确可见性。<!--MDEE-932-->

![新](../assets/new.svg) **数字产品属性的范围筛选器** — 已更新产品属性以支持&#x200B;**数字**&#x200B;输入类型。 此输入类型应用于存储小数值（包括负数）的属性，而不显示货币符号。 它们与元数据一起导出，元数据允许[!DNL Live Search]生成范围Facet，因此购物者可以按操作温度等度量进行过滤。<!--MDEE-1416-->

![修复](../assets/fix.svg) **一致的自定义价格属性值** — 自定义价格属性值现在导出时带有两位小数（以商店的默认货币表示），因此店面的价格格式与价格数据格式匹配。<!--MDEE-1459-->

### 103.4.35发行版

_2026年9月17日_

![修复](../assets/fix.svg)更新以支持Adobe Commerce Optimizer与Adobe Commerce的集成。<!--MDEE-1464-->

### 103.4.34发行版

_2026年9月2日_

![修复](../assets/fix.svg)更新以支持Adobe Commerce Optimizer与Adobe Commerce的集成。<!--MDEE-1417-->

### 103.4.33发行版

_2026年9月1日_

![修复](../assets/fix.svg) **加快多商店视图目录的重新同步** — 产品和类别馈送现在在提取数据之前按商店视图进行过滤，而不是提取每个商店视图并在以后放弃不相关结果。 此更新显着提高了具有许多存储视图的目录的重新同步性能，尤其是在使用Adobe Commerce Optimizer时。<!--MDEE-1441-->

### 103.4.32发行版

_2026年8月25日_

![新](../assets/new.svg) **产品信息源中包含的可自定义选项** — 产品可自定义选项（如颜色色板、大小选择或个性化字段）现在导出为`customizable_options`产品属性。 属性包括每个选项的标题、是否需要它及其可用值，因此，连接的Commerce服务可以在店面上显示准确的可自定义选项数据。<!--MDEE-1029-->

![修复](../assets/fix.svg) **可靠的类别权限同步** — 修复了类别权限馈送无法完全重新同步缺少网站ID的配置，从而导致同步错误的问题。<!--MDEE-1411-->

### 103.4.31发行版

_2026年8月7日_

![修复](../assets/fix.svg) **减少不必要的处理** — 如果未配置Commerce Services Connector，SaaS Data Export扩展现在将跳过索引以减少不必要的处理。 <!--MDEE-1413-->
![修复](../assets/fix.svg)不使用row_id。<!--MDEE-830-->

### 103.4.30发行版

_2026年7月10日_

![修复](../assets/fix.svg)在Commerce Admin的“数据馈送同步状态”页面上，修复了按ID筛选馈送状态网格功能，以便在按馈送ID筛选时正确显示匹配的馈送记录。 <!--MDEE-1396-->
![新](../assets/new.svg)在`bin/magento saas:resync`命令中添加了`--force`选项，以便重新同步所有选定的数据馈送（即使它们已显示为已同步），从而使完全重新同步和恢复方案更容易。<!--MDEE-1334-->

### 103.4.29发行版

_2026年7月6日_

![修复](../assets/fix.svg)修复了以下问题：产品信息源中的相关、追加销售和交叉销售产品链接的顺序在两次运行之间可能有所不同，从而导致未更改的产品在每`bin/magento saas:resync --feed products`次运行时重新提交。 现在，这些链接会按照一致的顺序导出，因此只有当产品发生实际更改时，才会重新同步这些产品。 <!--MDEE-1391-->
![修复](../assets/fix.svg)修复了以下问题：在UTC的凌晨时段，价格馈送发送位于UTC之后时区的网站的完整基本价格而不是目录规则价格（例如，美国和加拿大）。 现在，无论网站的时区如何，目录规则定价均可正确交付。<!--MDEE-1401-->

### 103.4.28发行版

_2026年6月11日_

![修复](../assets/fix.svg) **在计划的更新后准确类别URL** — 修复了计划的类别URL更改可能会在连接的Commerce服务中留下重复或陈旧的Slug的问题。 应用更改后，类别导航和产品类别链接现在会显示更新的URL。

### 103.4.27发行版

_2026年6月4日_

![修复](../assets/fix.svg) **并行目录更新后捆绑产品保持可见** — 修复了在同时更新可配置和捆绑产品时捆绑产品未出现在店面的问题。 将`magento/module-data-exporter`升级到版本103.4.27后，将自动计划重新同步产品馈送，以更正[!DNL Catalog Service]、[!DNL Live Search]和其他连接的Commerce服务中现有的捆绑包数据不一致。
<!--MDEE-1379-->

### 103.4.26发行版

_2026年6月2日_

![修复](../assets/fix.svg) **货币更改后产品信息源更新** — 当您更改商店货币设置时，受影响的产品现在会再次排队等待导出，因此Live Search、目录服务、产品推荐和其他连接的Commerce服务会显示更新的价格。<!--MDEE-1376-->

![修复](../assets/fix.svg) **子类别反映禁用的父状态** — 禁用顶级类别时，子类别现在将导出为非活动状态，以便连接的Commerce服务不会将这些类别中的产品视为可搜索的产品。<!--MDEE-1369-->

### 103.4.25发行版

_2026年5月19日_

![修复](../assets/fix.svg) **已优化过时馈送数据的清理** — 已删除实体留下的馈送记录现已更有效地删除，从而减少了数据库存储使用。<!--MDEE-1355-->

### 103.4.24发行版

_2026年5月5日_

![修复](../assets/fix.svg) **导出日志的疑难解答更简单** — 许多与导出相关的错误和警告现在包含一致的日志代码。 这些代码可帮助您在使用支持或文档时更快地跟踪问题。 有关详细信息，请参阅[日志代码引用](troubleshooting/log-codes-reference.md)。
<!--MDEE-1276-->

![修复](../assets/fix.svg) **当属性选项标签更改时自动重新同步** — 商店视图（包括多选属性）的产品属性选项标签更改后，现在会将受影响的产品重新排入队列以供导出，以便Live Search、产品推荐、目录服务和其他连接的Commerce服务在购物者视图中显示更新的Facet和筛选标签。 以前，仅标签编辑可能会导致SaaS目录显示过时措辞，直到更广泛的产品更改触发同步为止。
<!--MDEE-1337-->

![修复](../assets/fix.svg) **缺少默认范围数据时的可靠状态和可见性** — 产品导出处理默认管理范围上的间隙，以便连接的服务能够正确启用、禁用和可见性行为。 您设置的特定于存储的值仍优先。

<!--MDEE-1341-->

![修复](../assets/fix.svg) **跨多个商店组遵循的目录权限** — 在复杂的商店设置中，允许的产品在Live Search和相关体验中仍可发现，而不是在权限规则冲突时隐藏。

<!--MDEE-1334-->

![修复](../assets/fix.svg) **重置完整馈送之前的更清晰的警告** — 将`saas:resync`与`--cleanup-feed`选项一起使用现在可说明本地导出状态已重置，并且SaaS可能会与您的目录不同步。 此选项仅用于完整环境重建，而不用于例行故障排除。


### 103.4.23发行版

_2026年4月20日_

![修复](../assets/fix.svg) **解决了删除静态EAV属性时的SQL错误**-ProductAttributeDelete插件在删除静态EAV属性时不再生成SQL错误，从而确保更平稳的属性管理并提高系统可靠性。 <!--MDEE-1336-->
![修复](../assets/fix.svg) **类别移动后的固定类别路径导出** — 确保当类别移动到其他父类别时，类别信息源正确更新`url_path`，防止连接的Commerce服务中缺少或过时的类别路径。<!--MDEE-1331-->
![修复](../assets/fix.svg) **已改进相关产品的计划类别更新** — 类别URL的计划更新现在仅影响目标类别，从而保留数据完整性并防止对相关产品进行意外更改。 现在，计划的类别URL更改正确反映在导出的数据中，使店面导航和链接的服务与当前目录保持一致。
<!--MDEE-1321-->

### 103.4.22发行版

_2026年4月13日_

![修复](../assets/fix.svg)**已改进数据同步**

- 修复了在删除期间导出服务不可用时，无法从连接的Commerce服务中正确删除已删除产品的问题。 现在，重试和重新同步操作可确保SaaS中正确反映已删除的产品。<!--MDEE-1319-->
- 目录实体（产品和类别）现在可以导出到连接的Commerce服务，即使管理员商店视图缺少属性值也是如此。 这提高了与第三方扩展的兼容性，并减少了因缺少默认值导致的导出错误。<!--MDEE-1333-->

![修复](../assets/fix.svg)解决了“数据馈送同步状态”页面上的错误，该错误可能会在馈送记录包含意外数据或缺少数据时发生。 系统现在可以顺利处理此类情况，从而提高稳定性并防止崩溃。 如果您使用Adobe Commerce Optimizer Connector将数据从Adobe Commerce同步到Adobe Commerce Optimizer，请更新到[Adobe Commerce Optimizer Connector版本1.0.11](https://experienceleague.adobe.com/zh-hans/docs/commerce/aco-optimizer-connector/release-notes)或更高版本，以便进行修复。<!--MDEE-1327-->

### 103.4.21发行版

_2026年4月2日_

![修复](../assets/fix.svg) **提高了类别权限索引器手动重新同步的可靠性** — 修复了按特定顺序运行索引器可能导致某些产品暂时不可见的问题。 现在，系统强制实施正确的顺序，并在需要时自动触发完全重新同步，以确保手动重新索引操作后所有产品都可见。<!--MDEE-1332-->

### 103.4.20发行版

_2026年3月5日_

![修复](../assets/fix.svg)通过更新产品信息源索引进程来确保与未来PHP版本的兼容性，以避免不推荐使用null作为数组偏移。 这改进了索引期间的稳定性。<!--MDEE-1306-->

![修复](../assets/fix.svg)已改进类别数据的产品馈送同步 — 现在，当您在Commerce管理UI中更新类别URL时，产品馈送会自动刷新以反映新的类别路径。 无需手动操作，产品搜索结果在类别URL更改后始终保持最新。<!--MDEE-1294-->

### 103.4.19发行版

_2026年2月6日_

![修复](../assets/fix.svg)解决了在PHP 8.5上`di:compile`命令失败的问题。 编译过程现在已成功完成，确保与最新PHP版本的兼容性。<!--MDEE-1299-->

### 103.4.18发行版

_2026年2月2日_

![修复](../assets/fix.svg)修复了在更新期间项批次可能超过允许的限制，从而导致将数据同步到[Commerce服务](https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/home)或[Adobe Commerce Optimizer](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/setup/data-sync)时出现`items_limit_exceeded`错误的问题。<!--MDEE-1264-->

![修复](../assets/fix.svg)通过在捆绑产品选项收集期间添加逻辑以注册失败的项目，提高了产品数据导出的可靠性。<!--CCSAAS-4458-->

### 103.4.17发行版

_2026年1月5日_

![修复](../assets/fix.svg)更新了数据导出扩展(`magento/module-data-exporter`)以删除不再必需的`magento/module-analytics`依赖项。<!--MDEE-1260-->

![修复](../assets/fix.svg)修复了更新产品的层价格时没有删除旧值，从而导致层价格条目重复或过期的问题。 现在，更新后仅显示当前层价格。<!--MDEE-1157-->

![修复](../assets/fix.svg)修复了店面未免费显示价格为$0或100%折扣的产品的问题。 店面和购物车定价现在是一致的。<!--MDEE-1159-->

已将![Fix](../assets/fix.svg) Symfony 7.4 LTS兼容性添加到数据导出扩展以支持将来的升级和集成。<!--MDEE-1272-->

## 旧版本

### 103.4.16发行版

_2025年11月24日_

![修复](../assets/fix.svg)解决了由于多个索引器中缺少ActionInterface实现，导致某些索引器在安装或升级期间无法切换到`Update On Schedule`模式的问题。 此修复程序可确保成功安装和升级扩展，而不会遇到索引器相关的错误。<!--MDEE-1235-->

### 103.4.15发行版

_2025年10月22日_

![新](../assets/new.svg)添加了对数据馈送同步状态扩展的支持，以便监视和排除从[!DNL Adobe Commerce]到连接的服务（[!DNL Catalog Service]、[!DNL Live Search]和[!DNL Product Recommendations]）的数据传输。 有关安装和使用此扩展的详细信息，请参阅&#x200B;*Commerce管理指南*&#x200B;中的[数据馈送同步状态监控](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status)。<!--MDEE-954-->

### 103.4.14发行版

_2025年10月10日_

![修复](../assets/fix.svg)解决了缺少`cde_product_overrides_feed_cl`表时[mview索引器](https://developer.adobe.com/commerce/php/development/components/indexing/#mview)作业可能失败的问题。 此修复确保稳定的重新索引，并防止多租户环境中与此表相关的作业失败。<!--MDEE-1175-->

### 103.4.13发行版

_2025年9月24日_

![修复](../assets/fix.svg)修复了编辑Web配置设置导致产品信息源索引重置的问题。<!--MDEE-1154-->

![修复](../assets/fix.svg)解决了捆绑产品选项和变体可能会在目录服务响应中出现多次的问题，特别是对于分配给多个商店或网站的产品。 通过此修复，每个捆绑包选项/变体现在仅返回一次，从而确保为商家和客户提供了准确且一致的店面显示。<!--MDEE-1167-->

### 103.4.12发行版

_2025年9月18日_

![修复](../assets/fix.svg)修复了在存在客户组定价时产品详细信息页面(PDP)不显示目录价格规则折扣的问题。 PDP现在正确显示最低价格。<!--MDEE-1158-->

### 103.4.11发行版

_2025年8月29日_

仅![新](../assets/new.svg) [!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}
为其他产品属性（包括产品信息源中Commerce产品配置的税类、属性集和库存数据）添加支持。 如果客户希望在产品导出信息源中包含这些属性，则必须将额外产品属性模块添加到其Adobe Commerce项目。 请参阅[添加税类、属性集和库存属性](add-tax-attribute-set-inventory-attributes.md)。<!--MDEE-1135-->

![修复](../assets/fix.svg)解决了在完整产品索引期间发生错误时，导致已删除产品更新的同步不正确的问题。 现在，即使索引过程中发生错误，所有产品删除仍会正确同步。<!--MDEE-1144-->

### 103.4.10发行版

_2025年8月18日_

![修复](../assets/fix.svg)修复了某些动态创建的属性返回了错误类型（`text`而不是`OBJECT`）的问题。 现在，始终返回正确的类型信息，无需手动重新同步或采取解决方法。<!--MDEE-1131-->

![修复](../assets/fix.svg)修复了由于LowStock库存提供程序中的错误而导致在部分同步期间产品数据收集失败的问题。 此修复确保可靠地导出产品数据，并且不会由于LowStock相关错误而跳过任何产品ID。<!--MDEE-1132-->

### 103.4.9发行版

_2025年8月13日_

![修复](../assets/fix.svg)修复了在删除产品或更改产品SKU时，未重新生成产品价格馈送的问题。<!--MDEE-1125-->

![修复](../assets/fix.svg)改进了产品更新处理，以确保在更新新创建的产品时，所做的更改与以前删除的产品具有相同的SKU，从而能够准确地反映出来。 产品同步现在可正确使用更新的产品ID，从而确保准确可靠的数据导出。<!--MDEE-1126-->

![修复](../assets/fix.svg)修复了目录服务通过确保在属性删除后发布产品更新事件而返回可配置产品的过期变体数据的问题。<!--MDEE-1127-->

### 103.4.8发行版

_2025年8月6日_

![新](../assets/new.svg)已添加层价格信息到价格馈送。<!--MDEE-1070-->

![修复](../assets/fix.svg)数据导出器扩展现在可以正确导出网站范围的捆绑包选择价格，从而确保店面定价根据“目录价格范围”配置反映准确的值。<!--MDEE-1115-->

![修复](../assets/fix.svg)之前，在阈值配置下使用Inventory management （多源Inventory management）时，产品同步的`lowStock=true`状态不正确。 此问题已修复，以确保准确的低库存报告。<!--MDEE-1113-->

### 103.4.7发行版

_2025年7月22日_

![修复](../assets/fix.svg)删除存储产品类别权限的过时表。<!--MDEE-1065-->

### 103.4.6发行版

_2025年6月20日_

![修复](../assets/fix.svg)使用`ac_downloadable`属性导出Adobe Commerce可下载的产品数据以用于Adobe Commerce Optimizer。<!--MDEE-1043-->

![修复](../assets/fix.svg) Adobe Commerce版本2.4.4的严重安装错误修复。<!--MDEE-1074-->

### 103.4.5发行版

_2025年5月27日_

![新](../assets/new.svg) SaaS数据导出现在支持Adobe Commerce `giftcard`产品类型。 在数据馈送中，礼品卡产品将导出为产品属性类型为`ac_giftcard`的简单产品。<!--MDEE-1042-->

![修复](../assets/fix.svg)已改进数据导出错误报告。 日志现在包含更详细的错误消息，包括原始技术详细信息，以便更轻松地调试和跟踪错误。<!--MDEE-1064-->

### 103.4.4发行版

_2025年5月15日_

![New](../assets/new.svg)添加了一条警告消息，该消息在将`cleanup-feed`参数添加到`saas:resync` CLI命令时显示。 `--cleanup-feed`选项应谨慎使用，并且仅在特定情况下使用，例如在环境清理后或与`--dry-run`选项一起使用。 在其他情况下使用此插件可能会导致数据丢失和同步问题。<!--MDEE-1047-->

![Fix](../assets/fix.svg)已添加服务器响应中的`x-request-id`以提高可跟踪性。<!--MDEE-1041-->

![修复](../assets/fix.svg)修复了未为整个馈送批次保存同步状态的问题，该问题会导致不必要的重新同步。<!--MDEE-1049-->

![修复](../assets/fix.svg)修复了在同步期间如果一个馈送包含错误，则跳过馈送批次中的所有馈送的问题。<!--MDEE-976-->

![修复](../assets/fix.svg)添加了对类别权限索引器中维度的支持。<!--MDEE-654-->

### 103.4.3发行版

_2025年4月22日_

![修复](../assets/fix.svg)解决了数据导出过程中由于缺少EAV属性而跳过产品的问题。<!--MDEE-970-->

### 103.4.2发行版

_2025年4月16日_

![Fix](../assets/fix.svg)添加了在使用`saas:resync --dry-run`命令和`EXPORTER_EXTENDED_LOG=1`环境变量运行测试重新同步时在`saas-export.log`中收集实体负载的功能。<!--MDEE-1023-->

### 103.4.1发行版

_2025年4月10日_

![Fix](../assets/fix.svg)为QueryXml缓存键添加了前缀，以防止与其他模块的命名冲突。<!--MDEE-1019-->

### 103.4.0发行版

_2025年3月31日_

![修复](../assets/fix.svg)如果产品未分配给类别，产品覆盖馈送将不再发送权限。<!--MDEE-449-->

### 103.3.21发行版

_2025年3月11日_

![新](../assets/new.svg)添加了基于指定的产品SKU列表部分同步`products`、`productOverrides`和`productAttributes`馈送的功能。 通过将`--by-ids`选项添加到resync CLI命令来使用新功能： <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![修复](../assets/fix.svg)通过解决已弃用的功能，减少了与PHP 8.4的潜在兼容性问题。<!--MDEE-1002-->

### 103.3.20发行版

_2025年2月28日_

![修复](../assets/fix.svg)通过改进与目录数据导出cron作业失败相关的错误消息传送功能，修复了`cron.log`中无法跟踪的`BulkException`错误。<!--MDEE-966-->

![修复](../assets/fix.svg)提高了产品重新同步过程在拥有大量存储视图的实例上的性能。<!--MDEE-974-->

### 103.3.19发行版

_2025年2月13日_

![修复](../assets/fix.svg)更新了数据导出扩展以提高馈送可扩展性。<!--MDEE-936-->

![修复](../assets/fix.svg)数据导出处理器现在会在完全重新同步之前验证索引器状态，以避免馈送表中意外的数据丢失。

### 103.3.18发行版

_2025年1月28日_

![修复](../assets/fix.svg)产品和类别实体的暂存更新现在在数据导出数据更新中正确触发。<!--MDEE-963-->

### 103.3.17发行版

_2025年1月20日_

![修复](../assets/fix.svg)添加了与PHP 8.4的兼容性。<!--MDEE-941-->

### 103.3.16发行版

_2025年1月6日_

![Fix](../assets/fix.svg)对于多个商店视图的可配置产品，选项值可以为空。<!--MDEE-926-->

### 103.3.15发行版

_2024年12月12日_

![修复](../assets/fix.svg)已确保在旧配置上稳定运行集成测试。<!--MDEE-869-->

![修复](../assets/fix.svg)停止传播不必要的属性选项。<!--MDEE-882-->

![修复](../assets/fix.svg)修复了数据序列化失败时发送到数据导出日志的错误消息。<!--MDEE-913-->

![修复](../assets/fix.svg)通过额外的测试覆盖率提高了简单产品更新的可靠性。<!--MDEE-886-->

### 103.3.14发行版

_2024年10月8日_

![修复](../assets/fix.svg)导出程序索引器现在为依赖的索引器维护正确的状态。 以前，这些索引错误地失效，需要进行额外的检查和验证，从而减慢索引性能。<!--MDEE-866-->

### 103.3.13发行版

_2024年10月1日_

![修复](../assets/fix.svg)通过为属性选项数据添加本地缓存，提高了数据同步过程的性能。<!--MDEE-864-->

### 103.3.12发行版

_2024年9月25日_

![修复](../assets/fix.svg)解决了增加简单和虚拟产品同步时间的问题。<!--MDEE-861-->

### 103.3.11发行版

_2024年9月9日_

![修复](../assets/fix.svg)数据导出服务现在以百分比形式发送捆绑产品的特殊价格数据，从而更正了以前发送捆绑产品的特殊价格数据作为最终价格的问题。<!--MDEE-854-->

![Fix](../assets/fix.svg)已更新单色实现，以便与Monolog 3兼容。<!--MDEE-858-->

### 103.3.10发行版

_2024年8月26日_

![Fix](../assets/fix.svg)修复了产品自定义选项馈送的多个storeview过滤。<!--MDEE-842-->

![修复](../assets/fix.svg)在馈送的哈希值发生更改之前，不会重新提交无效的馈送。<!--MDEE-848-->

### 103.3.9发行版

_2024年7月22日_

![修复](../assets/fix.svg)当删除实体时，将为网站(`scopesWebsite`)和客户组(`scopesCustomerGroup`)的范围界定服务源传播`deleted`标志。<!--MDEE-839-->

### 103.3.8发行版

_2024年7月17日_

![修复](../assets/fix.svg)已禁用的配置选项不再导出为活动选项。<!--MDEE-812-->

![Fix](../assets/fix.svg)在对子产品进行更改时，可配置产品的选项和值现在会更新。<!--MDEE-835-->

![新](../assets/new.svg)添加了在产品属性馈送中包含其他系统属性数据的功能。

### 103.3.7发行版

_2024年6月25日_

![修复](../assets/fix.svg)从InventoryDataExporter模块中删除了不必要的依赖项。

![修复](../assets/fix.svg)更改了CatalogInventoryDataExporter模块中包含的清单模块的必需版本，以支持Adobe Commerce版本2.4.4。

### 103.3.6发行版

_2024年6月20日_

![修复](../assets/fix.svg)修复了在多线程模式下重新索引馈送期间发生的死锁。 现在，查询分为插入和更新操作。

![Fix](../assets/fix.svg)已针对包含许多网站的大型目录优化价格查询。

![New](../assets/new.svg)添加了重试逻辑，以便在发生死锁时重新运行失败的事务。

### 103.3.5发行版

_2024年6月5日_

![修复](../assets/fix.svg)设置SaaS公共模块的最新兼容数据导出版本的依赖关系。

![修复](../assets/fix.svg)已将`ScopeConfig`实例替换为`ServiceConfigInterface`以支持不同的服务配置。

### 103.3.4发行版

_2024年5月31日_

![修复](../assets/fix.svg)通过添加每次将数据从Commerce实例传输到Commerce服务时发送`data_sent_outside`事件的机制，增加了对数据传输审核日志记录的支持。<!--MDEE-785-->

### 103.3.3发行版

_2024年5月21日_

![新](../assets/new.svg) SaaS数据导出现在为属性元数据查询缓存Entity-Attribute-Value (EAV)属性。

![修复](../assets/fix.svg)修复了在删除产品时，重试时未保存`InventoryStockStatus`馈送的问题。

### 103.3.2发行版

_2024年5月14日_

![修复](../assets/fix.svg)修复了已删除的实体源中缺少`modifiedAt`字段的问题。

### 103.3.1发行版

_2024年5月8日_

![修复](../assets/fix.svg)修复了在安装页面生成器时导致在产品馈送重新索引期间显示`Invalid Template File`消息的问题。

### 103.3.0发行版

_2024年4月30日_

![新](../assets/new.svg)已将立即导出信息源表迁移到统一结构：
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![新](../assets/new.svg)已将目录和清单源迁移到立即导出解决方案。

![新](../assets/new.svg)已将立即导出源cron-job重命名为`*_feed_resend_failed_items`。

![新](../assets/new.svg)重命名了立即导出信息源、索引器视图ID和更改日志表。

- 信息源表（和索引器视图ID）：

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- 更改日志表名称 — 遵循与信息源表相同的命名模式，但更改日志表名称会添加`_cl`后缀。 例如`catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

如果您的自定义代码引用了其中的任何实体，请使用新名称更新引用，以确保代码继续正常运行。

![修复](../assets/fix.svg)仅为需要它的馈送设置馈送数据中的`modified_at`字段。

![修复](../assets/fix.svg)修改`productAttributes`查询以仅检索产品属性。

### 103.2.6发行版

_2024年4月23日_

![修复](../assets/fix.svg)修复了在表具有前缀时阻止重新索引馈送的问题。

### 103.2.5发行版

_2024年4月19日_

![修复](../assets/fix.svg)已优化价格查询。

### 103.2.4发行版

_2024年4月12日_

![修复](../assets/fix.svg)修复了在启用Commerce Inventory management时为产品显示的错误库存状态。

### 103.2.3发行版

_2024年4月3日_

![Fix](../assets/fix.svg)修复了网站级别的特别定价。

![Fix](../assets/fix.svg)为所有已处理的馈送添加了Mutex。

### 103.2.2发行版

_2024年3月14日_

![修复](../assets/fix.svg)已改进大型目录的馈送批量处理策略。 现在，批处理表中填入了有限数量的ID，以减少内存使用。

![修复](../assets/fix.svg)消除了CommerceInventoryDataExporter对MSI模块的硬依赖关系。

![修复](../assets/fix.svg)改进了`commerce-data-exporter`日志，以收集更多信息并按不同的导出阶段进行组织。

### 103.2.1发行版

_2024年3月5日_

- 已发布更新版本。

### 103.2.0发行版

_2024年2月21日_

- 为产品和价格添加了多线程数据同步。



