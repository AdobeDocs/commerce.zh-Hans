---
title: 将[!DNL Adobe Commerce]目录连接到[!DNL Adobe Brand Visibility]
description: 在查看机会之前，将云基础架构、内部部署或Adobe Commerce as a Cloud Service上的Adobe Commerce目录连接到[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# 将[!DNL Adobe Commerce]目录连接到[!DNL Adobe Brand Visibility]

配置商店视图连接，以便[!DNL Adobe Brand Visibility]能够访问您的[!DNL Adobe Commerce]目录。 批准的目录扩充应用于此目录中的产品字段。

这些步骤对于云基础架构或内部部署中的[!DNL Adobe Commerce]和[!DNL Adobe Commerce as a Cloud Service]是相同的。

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## 开始之前 {#before-you-begin}

完成[先决条件](../prerequisites.md)，并从Commerce管理员处获取以下信息：

- 商店视图URL
- 环境ID
- 网站代码、商店代码和商店视图代码
- API密钥
- 主机名和[!DNL Adobe Commerce]端点（如果您的环境需要它们）

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## 添加商店视图 {#add-store-view}

1. 在[!DNL Adobe Brand Visibility]中，在左边栏上，转到&#x200B;**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**。
1. 查找要配置的品牌，然后单击其铅笔图标。

   ![品牌管理中的品牌卡，铅笔编辑图标突出显示](../assets/brand-management-edit-icon.png)

1. 单击&#x200B;**[!UICONTROL Manage connections]**。
1. Select **[!UICONTROL Commerce]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL Add Store View]**。

   ![Commerce配置表单，带有所需的“商店视图URL”、“环境ID”、“网站代码”、“商店代码”和“商店视图代码”字段](../assets/abv-commerce-paas-config.png)

1. 填写字段。 查看[字段描述](#commerce-connection-fields)。
1. 单击&#x200B;**[!UICONTROL Save]**。

要删除商店视图配置，请打开其条目并单击&#x200B;**[!UICONTROL Delete]**。

## 字段描述 {#commerce-connection-fields}

| 字段 | 必填 | 描述 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | 是 | 商店视图的店面URL，包括任何区域设置或路径前缀，如`https://brand.example.com/fr/`。 |
| [!UICONTROL Environment ID] | 是 | 标识[!DNL Adobe Brand Visibility]连接到的[!DNL Adobe Commerce]环境。 |
| [!UICONTROL Website Code] | 是 | [!DNL Adobe Commerce]网站的代码。 |
| [!UICONTROL Store Code] | 是 | [!DNL Adobe Commerce]存储区的代码。 |
| [!UICONTROL Store View Code] | 是 | [!DNL Adobe Commerce]商店视图的代码。 |
| [!UICONTROL Host Name] | 否 | [!DNL Adobe Commerce]实例的主机名。 |
| [!UICONTROL Adobe Commerce Endpoint] | 否 | [!DNL Adobe Commerce]实例的URL。 |
| [!UICONTROL API Key] | 是 | 验证对[!DNL Adobe Commerce] API的请求。 单击&#x200B;**[!UICONTROL Copy]**&#x200B;以复制保存的密钥。 |

## 下一步 {#next-steps}

[审阅扩充机会](../enrich-products/overview.md)。
