---
title: Commerce产品解决方案
description: 了解如何使用徽章识别适用于不同Adobe Commerce解决方案（SaaS、PaaS、内部部署）的文档。
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0361b1e5a37dc34cedd49d78c3efe196d6b0d3ca
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 0%
---
# Adobe Commerce产品解决方案

Adobe提供了多个解决方案来满足您电子商务业务的需求。 有关[Experience League](https://experienceleague.adobe.com/zh-hans/docs/commerce)和[Adobe Developer](https://developer.adobe.com/commerce/docs/)网站的Adobe Commerce文档为客户提供了支持所有解决方案的自助服务资源。 但是，如果没有指南，浏览如此大量的内容可能具有挑战性。

>[!NOTE]
>
>有关[!DNL Adobe Commerce as a Cloud Service] (SaaS)中可用功能以及这些功能如何与其他版本的Adobe Commerce(如[!DNL Adobe Commerce on Cloud]和[!DNL Adobe Commerce on Premises] (PaaS))对齐的更多信息，请参阅[功能比较](../cloud-service/feature-comparison.md)。

## 徽章

徽章可帮助您快速识别Commerce文档与您的特定产品解决方案的相关性。 当内容仅应用于一个解决方案时，此徽章系统特别有用。

如果显示徽章，则表示内容仅适用于指定的解决方案。 如果未显示徽章，则意味着该内容适用于所有Adobe Commerce解决方案。

例如，如果您使用的是Adobe Commerce as a Cloud Service，则应该忽略有关[安装](../product-recommendations/install-configure.md#install-product-recommendations)产品推荐扩展和[配置](../product-recommendations/install-configure.md#configure-product-recommendations) Commerce Services Connector的内容。 在创建实例时，Adobe会自动完成这些步骤。

### 定义

下表定义了在Adobe Commerce文档间显示的徽章：

>[!BEGINSHADEBOX]

![信息](../cloud-service/assets/Smock_InfoOutline_18_N.svg)此处描述的徽章专门适用于Adobe Commerce文档。 它们不代表在文档中其他Adobe Experience Cloud产品如何使用徽章。

>[!ENDSHADEBOX]

#### 仅[!BADGE SaaS]{type=Positive tooltip="仅适用于Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer项目（Adobe管理的SaaS基础架构）。"}

此徽章仅标识[Adobe Commerce as a Cloud Service](../cloud-service/overview.md)和[Adobe Commerce Optimizer](../optimizer/overview.md)项目的文档。 这些项目在完全托管的SaaS平台上运行，Adobe处理更新、安全和可扩展性，以使客户能够专注于其业务。

#### 仅[!BADGE PaaS]{type=Informative tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}

此徽章仅标识与Cloud[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/overview)上的Adobe Commerce和内部部署项目相关的文档。 云上的Adobe Commerce项目在预配置的环境中托管在云原生、完全托管的平台即服务(PaaS)解决方案上，该解决方案具有Adobe Commerce的所有核心功能。 本地项目托管在客户管理的基础设施上。

>[!NOTE]
>
>除非另有说明，否则此定义还包括基于Magento Open Source代码库的自托管项目。

#### [!BADGE 路线图]{type=Neutral tooltip="即将推出"}

此徽章标识有关计划在未来版本中发布的功能的文档。 这些功能目前处于开发或规划阶段，尚无法用于一般用途。 路线图徽章可帮助客户了解即将推出的功能，并对未来实施进行相应的规划。

### 规则

使用这些规则可了解哪些内容适用于每个Adobe Commerce解决方案：

- **页面级徽章**：这些徽章显示在页面顶部（页面标题上方）。 它们指示页面上的&#x200B;_所有_&#x200B;内容仅适用于指定的解决方案。

- **节级徽章**：这些徽章会立即显示在页面上所有其他标题的下方（页面标题除外）。 它们指示该部分中的内容仅适用于指定的解决方案。

- **内联徽章**：这些徽章将显示在所有非标题页面元素中，例如表格、段落和列表。 它们指示该元素中的内容仅适用于指定的解决方案。

>[!NOTE]
>
>徽章旨在相互排斥。 这意味着您在同一页面或区域上不会看到多个页面级或区域级徽章。 但是，可以在同一页面或同一部分中使用多个内联徽章。
