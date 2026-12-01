---
title: 产品目录扩充
description: 了解[!DNL Adobe Brand Visibility]如何丰富产品名称和描述，如何验证目录中的更新，以及其他摄取过程如何与它们交互。
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# 产品目录扩充

产品目录扩充机会查找其名称和描述过于宽泛、过于技术性或者对于大型语言模型(LLM)过于模糊而无法解释的产品。 [!DNL Adobe Brand Visibility]使用您连接的目录数据生成更清晰、意图丰富的建议。

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

要查看和部署建议，请参阅[!DNL Adobe Brand Visibility]文档中的[扩充产品目录](https://experienceleague.adobe.com/zh-hans/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)。 本页介绍部署后目录中发生的情况。

## 部署扩充的位置 {#where-enrichment-goes}

| 目录源 | 结果 |
| --- | --- |
| 云基础结构或内部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 扩充的名称和描述已应用于[!DNL Adobe Commerce]目录中的产品。 |
| [!DNL Adobe Commerce Optimizer] | 扩充的值存储在[!DNL Adobe Brand Visibility]层中。 基础目录保持不变。 |
| 第三方商务平台 | 扩充的值存储在[!DNL Adobe Commerce Optimizer]的[!DNL Adobe Brand Visibility]层中。 您的[同步回集成](../connect-to-abv/third-party/sync-back.md)将它们写入您的平台。 |

## 验证目录更新 {#verify-catalog-updates}

在[!DNL Adobe Brand Visibility]中部署扩充后，请在目录中验证该产品。

### [!DNL Adobe Commerce]目录 {#verify-commerce}

这些步骤适用于云基础架构或内部部署中的[!DNL Adobe Commerce]以及[!DNL Adobe Commerce as a Cloud Service]。

1. 登录到[!DNL Adobe Commerce]管理员。
1. 转到&#x200B;**[!UICONTROL Catalog]** > **[!UICONTROL Products]**。
1. 搜索SKU，根据需要使用筛选器和商店视图选择器。
1. 在编辑模式下打开产品。

   产品表单显示扩充的产品名称。

   [!DNL Adobe Brand Visibility]扩充后的![产品名称栏位](../assets/abv-admin-name.png)

1. 展开&#x200B;**[!UICONTROL Content]**&#x200B;并找到描述字段。

   如果部署了说明更改，则会显示扩充说明。

   [!DNL Adobe Brand Visibility]扩充后的![描述栏位](../assets/abv-admin-description.png)

要保留手动输入的值而不是扩充，请选择&#x200B;**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]**&#x200B;或&#x200B;**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**。

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

通过包含[!DNL Adobe Brand Visibility]层的目录视图读取产品。 响应将返回合并了扩充名称和描述的基本目录。 有关示例查询，请参阅[阅读扩充的产品](../connect-to-abv/third-party/sync-back.md#build-sync-back-app)。

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### 第三方商务平台 {#verify-third-party}

1. 验证[!DNL Adobe Commerce Optimizer]中扩充的值，如上一节所述。
1. 确认您的同步回集成收到了目录事件，并将扩充的值写入您在平台上选择的字段。

### 店面 {#verify-storefront}

在您的店面中搜索SKU并打开其产品详细信息页面。 确认名称和描述与批准的扩充相匹配。 此外，检查使用相同目录字段的下游渠道。

## 回退扩充 {#rollback}

在[!DNL Adobe Brand Visibility]中回滚扩充。

- **[!DNL Adobe Commerce Optimizer]和第三方** [!DNL Adobe Commerce Optimizer]删除层值，因此目录视图返回原始基值。 对于第三方平台，您的回同步集成会将原始值写回。 请参阅[处理回滚](../connect-to-abv/third-party/sync-back.md#handle-rollback)。
- 云基础结构或内部部署上的&#x200B;**[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service]：** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## 目录覆盖和引入 {#overrides-ingestion}

对于[!DNL Adobe Commerce]目录，其他进程（如REST API调用、CSV导入、PIM馈送和管理员中的手动编辑）可以更新与[!DNL Adobe Brand Visibility]相同的产品字段。

| 发生什么情况 | 结果 |
| --- | --- |
| 外部进程发送在&#x200B;**部署之前存在**&#x200B;的值 | 通过[!DNL Adobe Brand Visibility]部署的值将保持有效。 机会不会自动恢复。 |
| 外部进程发送&#x200B;**新**&#x200B;值 | [!DNL Adobe Commerce]接受新值。 [!DNL Adobe Brand Visibility]通常将机会标记为&#x200B;**[!UICONTROL Stale]**。 |
| 有人在“管理员”中手动编辑值 | Admin值优先。 [!DNL Adobe Brand Visibility]将机会标记为&#x200B;**[!UICONTROL Stale]**。 再次运行分析时，您可以重新确定机会的基准或接受新的建议。 |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## 最佳实践 {#best-practices}

- 记录哪个系统拥有产品名称和描述，以防止与PIM或馈送作业冲突。
- 与SEO和品牌团队协调批量部署。
- 在主要目录导入后重新同步或重新分析，以便机会反映当前目录。

## 在演示中尝试 {#demo}

在[Frescopa演示环境](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)中查看产品目录扩充机会。

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
