---
title: 将[!DNL Adobe Commerce Optimizer]目录连接到[!DNL Adobe Brand Visibility]
description: 将Adobe Commerce Optimizer目录（包括包含第三方商务目录的目录）连接到[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# 将[!DNL Adobe Commerce Optimizer]目录连接到[!DNL Adobe Brand Visibility]

在[!DNL Adobe Brand Visibility]中添加商店视图，然后与您的技术帐户管理员合作以连接您的[!DNL Adobe Commerce Optimizer]租户。 批准的目录扩充作为名为[!DNL Adobe Brand Visibility]的层存储在[!DNL Adobe Commerce Optimizer]中。 您的基础目录保持不变。

>[!IMPORTANT]
>
>如果您的目录来自第三方商务平台，则这是[第三方设置](third-party/overview.md#implementation-lifecycle)的最后一步。 完成[步骤1：摄取目录](third-party/ingest-catalog.md)和[步骤2：先将扩充数据同步回](third-party/sync-back.md)。

## 开始之前 {#before-you-begin}

- 完成[先决条件](../prerequisites.md)。
- 确认该目录可用并在[!DNL Adobe Commerce Optimizer]中同步。
- 拥有来自[!DNL Commerce Cloud Manager]的[!DNL Adobe Commerce Optimizer]租户ID、区域和环境类型（沙盒或生产）。

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## 添加商店视图 {#add-store-view}

1. 在[!DNL Adobe Brand Visibility]中，在左边栏上，转到&#x200B;**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**。
1. 查找要配置的品牌，然后单击其铅笔图标。

   ![品牌管理中的品牌卡，铅笔编辑图标突出显示](../assets/brand-management-edit-icon.png)

1. 单击&#x200B;**[!UICONTROL Manage connections]**。
1. Select **[!UICONTROL Commerce]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL Add Store View]**。

   ![Commerce配置表单](../assets/abv-commerce-config.png)

1. 填写字段。 查看[字段描述](#field-descriptions)。
1. 单击&#x200B;**[!UICONTROL Save]**。

要删除商店视图配置，请打开其条目并单击&#x200B;**[!UICONTROL Delete]**。

## 连接您的租户 {#connect-tenant}

1. 与技术帐户管理员合作，将[!DNL Adobe Commerce Optimizer]目录连接到您的[!DNL Adobe Brand Visibility]租户。
1. 请等待初始同步或验证作业完成，然后再依赖存储视图的目录或审核结果。
1. 验证目录和店面数据在[!DNL Adobe Brand Visibility]中是否可用。

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## 字段描述 {#field-descriptions}

| 字段 | 必填 | 描述 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 是 | 商店视图的店面URL，包括任何区域设置或路径前缀，如`https://brand.example.com/`或`https://brand.example.com/fr/`。 [!DNL Adobe Brand Visibility]将此URL视为在目录和审核工作流的作用域中。 |
| [!UICONTROL Environment ID] | 是 | 标识[!DNL Adobe Brand Visibility]连接到的[!DNL Adobe Commerce Optimizer]环境。 |
| [!UICONTROL Limit maximum characters for product name] | 否 | 生成的产品名称建议的最大字符数。 |
| [!UICONTROL Limit maximum characters for product description] | 否 | 生成的产品描述建议的最大字符数。 |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## 下一步 {#next-steps}

[审阅扩充机会](../enrich-products/overview.md)。
