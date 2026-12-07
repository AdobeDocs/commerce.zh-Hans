---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '1388'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.zh-Hans/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# 《促销规则》 Workspace

*促销规则*&#x200B;工作区列出了当前选择的规则及其状态，并提供了对创建和管理规则所需工具的访问权限。 您可以将规则范围设置为所有[目录视图](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/setup/catalog-view) （全局）或单个目录视图。 请参阅[Select目录视图](#select-catalog-view)，了解如何按目录视图进行筛选和为每个目录视图创建规则。 从工作区中，您可以：

- 搜索规则
- 查看规则详细信息
- 激活/停用规则
- 删除规则
- 访问规则编辑器

工作区还包含&#x200B;**[搜索禁止显示规则](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**。 使用相同的规则管理控件编辑、计划、启用或禁用这些规则。 要配置查询条件和发布更改，请参阅[创建和管理搜索禁止显示规则](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules)。 搜索禁止显示规则不显示预览。

![促销规则Workspace](/help/assets/ccdm-shared/rules/rules-workspace.png)

## 管理默认类别规则 {#default-category-rule}

**默认类别规则**&#x200B;是&#x200B;**类别规则**&#x200B;和&#x200B;**默认搜索规则**&#x200B;之外的规则类型。 它可以为没有特定类别规则的所有类别提供排名和促销逻辑。 您可以定义单个默认类别规则，而无需选择类别或Adobe Commerce根类别。

在工作区的&#x200B;**条件**&#x200B;列中查找&#x200B;**默认类别**&#x200B;以标识默认类别规则。 类别特定的规则显示&#x200B;**类别**，而默认搜索规则显示&#x200B;**默认值**。

1. 要创建规则，请单击&#x200B;**[!UICONTROL Create rule]**&#x200B;并选择&#x200B;**[!UICONTROL Rule type & conditions]**&#x200B;下的&#x200B;**默认类别规则**。 遵循[创建和管理默认类别规则](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/merchandising/rules/add#default-category-rule)。
1. 要更新现有默认项，请查找标记为&#x200B;**默认类别**&#x200B;的行并选择&#x200B;**更多** (...) > **编辑**。 查看其排名、促销操作和详细信息，然后单击&#x200B;**保存并发布**。
1. 发布后，检查没有特定规则的类别页面，以验证默认行为。 此外，检查具有自身规则的类别，以确认其现有促销活动保持不变。

特定于类别的规则优先于默认类别规则。 每个类别只适用一个规则；规则不会栈叠。 有关回退行为，请参阅[默认类别规则](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule)。

## 显示/隐藏列

1. 单击右上角的&#x200B;**显示/隐藏** ![列选择器](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png)列。

1. 在菜单中，执行以下任一操作：

   - 要显示隐藏的列，请单击任何不带复选标记的列名称。
   - 要隐藏可见列，请单击带有复选标记的任何列名称。

## 按状态筛选规则

1. 如果存储中有许多规则，您可以按状态筛选规则以缩短列表。 默认情况下，“规则”列表会显示所有规则。

1. 要仅列出具有特定状态设置的规则，请将&#x200B;**状态**&#x200B;设置为以下项之一：

   - 全部
   - 活动
   - 不活动
   - 已计划
   - 草稿

   您还可以按&#x200B;**条件**、**开始日期**、**结束日期**&#x200B;和&#x200B;**上次更新时间**&#x200B;进行筛选。

## 查看详细信息

详细信息面板显示规则名称、状态、条件和事件、开始和结束日期、描述以及上次编辑日期。 可以从详细信息面板中启用、编辑和删除规则。

1. 在&#x200B;*促销规则*&#x200B;工作区上，在网格中找到要查看的规则，然后单击（![更多选择器](/help/assets/ccdm-shared/recommendations/btn-more.png)）图标。

   您可以从菜单执行以下任一操作：

   - 编辑规则
   - 删除规则
   - 启用/禁用规则

## 启用或禁用规则 {#enable-disable-rule}

1. 在&#x200B;*促销规则*&#x200B;工作区中找到该规则。
1. 打开&#x200B;**更多** (...) 菜单并选择&#x200B;**启用规则**&#x200B;或&#x200B;**禁用规则**。 您还可以在详细信息面板中使用&#x200B;**Enabled**&#x200B;控件。
1. 确认已更新的状态。 对于已启用且具有未来开始日期的规则，直到该日期才会终止计划。

对于&#x200B;**搜索禁止显示规则**，禁用该规则会阻止匹配查询而不删除其条件。 其他活动禁止显示规则仍可以阻止这些查询。 要更改规则的条件或日期，请选择&#x200B;**编辑**，查看更改，然后单击&#x200B;**保存并发布**。

## 列描述

| 列 | 描述 |
|--- |--- |
| 名称 | 规则的名称。 |
| 条件 | 标识规则类型： **默认类别**、**类别**、**搜索**、**默认** （默认搜索规则）或&#x200B;**隐藏** （搜索隐藏规则）。 |
| 上次更新时间 | 上次更新规则的日期。 |
| 开始日期 | 计划规则的开始日期。 |
| 结束日期 | 计划规则的结束日期。 |
| 状态 | 颜色编码状态表示规则的当前状态。 使用网格上方的状态控件可按状态筛选规则。 值：<br />所有状态 — 显示所有规则，不论状态如何。<br />活动（蓝色） — 仅显示活动的规则。<br />已计划（橙色） — 仅显示已计划的规则。<br />不活动（灰色） — 仅显示不活动的规则。 |

## 控件

| 控件 | 描述 |
|--- |--- |
| 添加规则 | 打开[规则编辑器](add.md)。 |
| 目录视图 | 将表筛选为适用于所选目录视图的规则。 还可在您[创建规则](add.md)时设置范围。 选项： *所有视图*&#x200B;或特定的[目录视图](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/setup/catalog-view)。 查看[Select目录视图](#select-catalog-view)。 |
| 状态 | 按状态筛选规则列表。 选项：“全部”、“活动”、“不活动”、“已计划” |
| ![列选择器](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | 指定在网格中可见的列。 选项：上次更新时间、开始日期、结束日期、状态 |
| Search | 按全名或部分匹配项搜索规则。 |
| ![更多选择器](/help/assets/ccdm-shared/recommendations/btn-more.png) | 显示一个菜单，其中包含可应用于选定规则的更多操作。 选项：编辑、查看详细信息、删除 |

## 规则详细信息

| 字段 | 描述 |
|--- |--- |
| 状态 | 规则的当前状态。 |
| 条件 | 描述与规则关联的条件的搜索查询。 |
| 开始日期 | 规则生效的日期（如果已计划）。 |
| 结束日期 | 规则的过期日期（如果已计划）。 |
| 描述 | 规则的简要说明。 |
| 上次更新时间 | 上次更新规则的日期和时间。 |
| 已启用 | 更改规则状态的控件。 选项：已启用/已禁用 |

## Select目录视图

“促销规则”页面上的&#x200B;**[!UICONTROL Catalog view]**&#x200B;选择器执行两项操作：

1. **筛选表** — 仅显示应用于所选目录视图的规则（及其详细信息）。
1. **设置新规则的范围** — 当您[创建规则时](add.md)，选定的目录视图将用作规则的范围。 选项为&#x200B;*所有视图*&#x200B;或特定的[目录视图](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/setup/catalog-view)。

   - **所有视图** — 该规则应用于所有目录视图。 在使用目录的每个店面中，搜索和排名行为相同。
   - **目录视图** — 该规则仅适用于选定的目录视图（例如，一个店面、区域、经销商或品牌）。 当不同的目录视图需要不同的促销逻辑时，请使用此选项。

有关创建规则并设置其范围的详细信息，请参阅[创建和管理规则](add.md)。

### 为何为每个目录视图创建规则？

当不同的店面、区域或品牌需要不同的搜索和排名行为时，为每个目录视图创建规则。 示例：

- **经销商或分销商网络** — 每个经销商都有自己的目录视图；您希望每个经销商拥有不同的固定、提升或隐藏的产品。
- **多区域** — 欧盟、美国或具有特定于区域的促销规则的其他区域的单独目录视图。
- **多品牌** — 每个品牌都有自己的目录视图，您需要品牌特定的规则（例如，每个品牌不同的默认排名或促销产品）。

默认情况下，将按目录视图计算支持[智能排名](add.md#intelligent-ranking)的行为数据（例如，查看次数最多、购买次数最多、趋势最高）。 因此，使用智能排名的规则反映该目录视图的购物者行为。 当您的帐户具有大量目录视图时，系统可能会全局聚合行为数据以保持性能；在这种情况下，排名可能会受到高流量目录视图的影响更大，并且可能会降低低流量视图的相关性。 有关当前限制，请参阅[限制和边界](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/boundaries-limits)。

### 如何为每个目录视图设置规则

1. 在&#x200B;*促销规则*&#x200B;工作区中，使用&#x200B;**[!UICONTROL Catalog view]**&#x200B;下拉菜单选择应用规则的目录视图。
1. 单击&#x200B;**[!UICONTROL Create rule]**。

   您创建的规则将作用域限定在选定的目录视图中。
1. 在[规则编辑器](add.md)中生成您的规则。

   在编辑器中，定义适用于规则类型的条件、事件和详细信息。 搜索禁止显示规则使用查询条件仅阻止选定目录视图中的结果。 它们不会通过类别导航、促销页面、推荐或直接产品URL来更改产品可见性。

创建规则后，无法更改规则的目录视图（范围）。 要将类似的逻辑应用于其他目录视图，请先创建新规则并选择该目录视图，然后再创建。
