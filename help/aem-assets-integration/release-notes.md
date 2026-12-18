---
title: AEM Assets集成发行说明
description: 有关所有AEM Assets集成版本的信息，请参阅发行说明。
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# AEM Assets集成发行说明

以下发行说明介绍了AEM Assets集成的所有版本，其中包括：

![新](../assets/new.svg)新功能
![已修复问题](../assets/fix.svg)修复和改进
![已知问题](../assets/bug.svg)已知问题

有关在常规功能发布版本之外发布的功能更改和修复，请查看&#x200B;_托管服务更新_&#x200B;部分。

有关即将发行的版本、产品支持以及哪些Adobe Commerce版本支持AEM Assets集成扩展的详细信息，请参阅Adobe Commerce [发行计划](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/planning/schedule)和[产品可用性](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/product-availability)主题。

## 托管服务更新

这些发行说明描述了所发生以及发行的功能更改和修复，这些更改和修复超出了托管服务的常规功能发行版本。

+++托管服务更新

_2025年9月11日_

![新问题](../assets/new.svg)已更新具有新`asset_matches`属性的[自定义自动匹配](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}端点。

_2025年2月11日_

![新问题](../assets/new.svg)现在，商家可以同步产品和类别的图像。

+++

## v1.4.13

_2026年12月14日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.6及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1368 -->修复了以下问题：如果图像未分配图像角色，则从[!DNL AEM Assets]中删除图像时，未将其从[!DNL Catalog Service]中删除。 这些删除现已同步到[!DNL Catalog Service]，因此该图像不再显示在店面上。

## v1.4.12

_2026年10月28日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.6及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1335 -->修复了在Adobe Commerce和AEM Assets之间切换可视化所有权时的类别图像处理问题。 AEM资源选择现在存储在专用的`asset_role_image`属性中，当所有权更改时会保留这些选择。 当AEM Assets拥有可视化图表（包括在导出期间特定于商店视图的值）时，类别图像读取和导出使用AEM asset-role值。 类别`image`属性中的现有HTTP/HTTPS AEM资源投放URL已迁移到新属性，并且不会覆盖现有的资源角色值。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-2180 -->在GraphQL拥有可视化图表的情况下，将类别Adobe Commerce `asset_role_image`字段更正为返回`null`；在AEM Assets拥有可视化图表的情况下，将类别资源角色值更正为返回。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-2180 -->修复了产品信息源中未正确导出AEM资源角色的问题。 现在，可正确导出AEM资源角色。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1338 -->更新了包依赖关系，包括恢复Adobe IMS、Commerce事件和服务ID包的显式要求以及删除显式`magento/framework`要求。

## v1.4.9

_2026年10月7日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue CCSAAS-5562 -->修复了在管理员中创建类别时显示`Deprecated Functionality`错误（因为`null`已用作数组偏移）的间歇性问题。 现在，在没有弃用通知的情况下加载&#x200B;**新类别**&#x200B;表单，并且类别可以成功创建。

## v1.4.8

_2026年10月5日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1339 -->修复了当AEM Assets是可视化图表所有者时，GraphQL中的类别图像未导出到目录或在AEM Assets响应中返回的问题。 要导出图像，请在应用修复程序后将AEM资源重新分配给类别。

## v1.4.7

_2026年9月18日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1317 -->修复了在启用`Commerce Async Config Save`（在Adobe Commerce 2.4.7中引入）的情况下保存&#x200B;**[!UICONTROL AEM Assets Integration]**&#x200B;配置（包括其`workspace.json`上传）时无法通过ARES注册或更新租户的问题。 配置似乎已成功保存，但App Builder OAuth值保持不变。 现在，异步使用者可以正确处理上传的凭据。

>[!IMPORTANT]
>
>如果您使用启用了异步配置保存的自定义匹配器，请在升级后重新上传`workspace.json`文件。 有关说明，请参阅[异步配置保存](synchronize/custom-match.md#async-config-save)。

## v1.4.6

_2026年9月8日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1272 -->自定义AEM图像角色现在在同步期间保留。 除了四个标准角色（`image`、`small_image`、`thumbnail`和`swatch_image`）之外，AEM `commerce:roles`元数据字段中的自定义值还被摄取并映射到Commerce产品媒体集数据。 有关详细信息，请参阅[自定义自动匹配](synchronize/custom-match.md)。

![新问题](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce现在可以异步检查AEM Assets集成扩展更新，并在有新版本可用时通知管理员。 管理员还可以使用`bin/magento aem:assets:check-update`运行手动检查。 有关详细信息，请参阅[检查扩展更新](get-started/check-for-updates.md)。

## v1.4.5

_2026年8月3日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1321 -->修复了商店视图资源可见性的向后兼容问题。 未指定隐藏存储视图的现有资源同步请求将继续工作，而不会进行更改。

## v1.4.4

_2026年7月30日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)现在，商家可以隐藏AEM资源的特定商店视图。 当AEM Assets将某个图像标记为一个或多个商店视图的隐藏时，Commerce会从这些商店视图的店面中排除该图像。 管理员产品媒体集现在包含一个&#x200B;**[!UICONTROL Store View Visibility]**&#x200B;字段，该字段显示隐藏图像的商店视图。<!-- Issue ACAP-1308 -->

![修复了问题](../assets/fix.svg)修复了Page Builder集成包错误地要求`magento/module-page-builder`包的问题，从而阻止单独安装包。

## v1.4.2

_2026年7月10日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)修复了资产角色属性（图像、小图像、缩略图和样本图像）可能会累计空的存储视图级别值，从而导致非默认存储视图上缺少图像的问题。 现在，这些属性在范围中为全局属性，并且删除了现有的空存储视图行，以便图像从默认存储视图正确继承。<!-- Issue ACCS-1401 -->

## v1.4.1

_2026年6月15日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)修复了在启用AEM Assets集成时，Admin **[!UICONTROL System]**&#x200B;菜单中缺少&#x200B;**[!UICONTROL OBSERVABILITY]**&#x200B;节标头，导致&#x200B;**[!UICONTROL Subscription List]**&#x200B;链接显示无标题的问题。<!-- Issue ACAP-1302 -->

![修复了问题](../assets/fix.svg)修复了在未启用Dynamic Media Open API的实例上，保存AEM Assets集成配置时显示原始PHP警告而不是清除消息的问题。 此时会显示一条清晰的常规错误消息。<!-- ACAP-1298 -->

## v1.4.0

_2026年6月12日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1101 -->通过批量资产更新调用提高了整体稳定性和事件处理性能。

## v1.3.7

_2026年6月2日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1246 --> Commerce管理员包括一个以资产为中心的[!UICONTROL Sync Status]列表，用于按资产属性而不是产品关联来搜索、筛选、排序和查看同步的AEM Assets。 查看[查看AEM Assets同步状态](get-started/sync-status.md){target=_blank}。

## v1.3.6

_2026年5月14日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1268 -->在将图像或资源从AEM导入到Commerce产品媒体集时，替代文本现在将作为同步的一部分传递。 可以在AEM Assets中为每个商店视图设置替换文本。 查看AEM Assets元数据中的[本地化的替换文本](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}。

## v1.3.5

_2026年4月1日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1223 -->修复了可配置产品的管理员中显示重复的产品图像角色集的问题。

![修复了问题](../assets/fix.svg)<!-- Issue CCSAAS-4769 -->修复了`UpdateAssetImageRolesDataPatch`中在升级或数据修补期间导致完整性约束冲突的问题。

## v1.3.4

_2026年3月11日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue PAY-1041 -->添加了对Adobe Commerce 2.4.9-beta1和PHP 8.5的支持。

![新问题](../assets/new.svg)<!-- Issue ACCS-169 --> **[!UICONTROL Program ID]**、**[!UICONTROL Environment ID]**&#x200B;和&#x200B;[**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank}字段现在会根据[用户的IMS会话](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}自动填充为下拉列表。

## v1.2.14

_2026年2月13日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACCS-171 -->修复了[自定义匹配器](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/synchronize/custom-match)的问题，该问题导致运行时操作下拉菜单在页面重新加载后显示未保存的工作区数据。

## v1.2.13

_2026年2月10日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACCS-171 -->添加了&#x200B;**[!UICONTROL Adobe I/O Workspace Configuration]**&#x200B;字段，该字段简化了[自定义匹配](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}设置。 商家现在可以上传其App Builder `workspace.json`文件以自动填充OAuth凭据和运行时操作端点。

## v1.2.12

_2026年1月29日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1206 -->修复了在资产同步期间未删除资产角色的自定义属性中的过时`no_selection`值，从而导致某些图像无法在Edge Delivery Services中正确显示的问题。

## v1.2.11

_2026年1月15日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1180 -->通过隐藏AEM资源的文件大小和维度（因为它们已由CDN动态优化）改进了产品编辑页面。 现在，启用AEM Assets集成后，页面可正确预呈现。

## v1.2.10

_2026年1月12日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1178 -->修复了以下问题：当产品具有图像并且启用了AEM Assets集成时，无法通过REST API更新产品自定义属性。 现在，产品自定义属性可通过REST API正确更新。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1172 -->修复了隐藏的产品图像在产品编辑页面的管理UI中未显示为隐藏的问题。 现在，图像可见性状态可正确显示。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1170 -->修复了由于反序列化错误而导致AEM Assets中的产品图像未同步到Adobe Commerce的问题。 现在，所有图像属性（`image`、`small_image`和`swatch_image`）都正确同步。

## v1.2.7

_2025年11月6日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1169 -->修复了在&#x200B;**迷你购物车**、**购物车**&#x200B;和&#x200B;**结帐**&#x200B;页面上启用AEM Assets集成后，产品缩略图图像显示不一致的问题。 现在，即使刷新页面后，产品图像也会在所有页面中一致呈现。

## v1.2.6

_2025年10月24日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1163 -->解决了连续批量产品更新请求可能会导致状态跟踪标志卡住，从而阻止正确处理后续更新的问题。 现在，即使发生错误，状态也会重置。

## v1.2.5

_2025年10月22日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1161 -->修复了在Adobe Commerce管理中更新现有图像映射位置会导致PHP类型错误的问题。

## v1.2.4

_2025年10月17日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1155 -->改进了自定义属性的整体稳定性。 使用异步API时，自定义属性现在可以正确更新。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1074 -->现在，定义基本链接URL时，[product-asset同步](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank}不会失败。

## v1.2.3

_2025年10月2日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-1135 -->修复了更新产品属性时出现的问题。 现在，产品属性会按预期更新，并在更新失败时返回相应的错误而不是200响应。

## v1.2.2

_2025年9月18日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![已修复问题](../assets/fix.svg)<!-- Issue ACAP-1110 -->已改进迷你购物车、购物车和结帐页面上的整体图像稳定性。 这些页面上的图像现在可以正确加载。

## v1.2.0

_2025年8月7日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1018 -->现在，商家可以通过在管理员中配置Assets集成时选择[可视化所有者](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank}来选择图像和媒体资源的源。

![新问题](../assets/new.svg)<!-- Issue ACAP-1078 -->已更新具有新`asset_matches`属性的[自定义自动匹配](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}端点。 此更改允许您实施自己的匹配逻辑以返回与特定`productSku`关联的所有资产。

## v1.1.2

_2025年6月11日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-1041 -->添加了对Adobe Commerce 2.4.8和PHP 8.4的支持。

## v1.1.0

_2025年4月23日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-955 -->现在，可以使用[自定义域URL](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url)而不是AEM投放URL。 如果商家在其AEM功能板中设置了&#x200B;**自定义域名**，则需要在Commerce中添加此&#x200B;**自定义域URL**。

![修复了问题](../assets/fix.svg)<!-- Issue ACAP-987 -->改进了AEM Assets同步过程的整体日志。

## v1.0.22

_2025年3月12日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新问题](../assets/new.svg)<!-- Issue ACAP-xx -->现在，Assets选择器需要[Assets选择器IMS客户端ID](https://experienceleague.adobe.com/zh-hans/docs/commerce/aem-assets-integration/get-started/setup-synchronization)，才能将AEM Assets图像映射到产品类别和页面生成器生成的内容。

## v1.0.20

_2025年2月11日_

[!BADGE 支持]{type=Informative tooltip="支持"} Adobe Commerce版本2.4.5及更高版本。

![新](../assets/new.svg)<!-- Issue ACAP-xx -->一般可用性版本。
