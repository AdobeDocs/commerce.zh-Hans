---
title: '[!DNL Adobe Brand Visibility]集成的先决条件'
description: 查看将商务目录连接到[!DNL Adobe Brand Visibility]的访问、环境和店面要求。
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility]集成的先决条件

在连接目录之前确认这些要求。 要访问商务目录集成，请联系您的技术客户经理。

## 所有目录源 {#all-sources}

- **配置：**&#x200B;您的组织已配置[!DNL Adobe Brand Visibility]，并且您具有管理品牌连接的权限。
- **范围：**&#x200B;您知道要连接的品牌和商店视图，包括店面URL和任何区域设置或路径前缀。
- **环境：**&#x200B;您知道您是在配置沙盒还是生产环境。 请勿将沙盒项目连接到生产Commerce数据，除非是有意为之。
- **角色：**&#x200B;在[!DNL Adobe Experience Cloud]和Commerce中，用户角色为批准部署的用户提供了在这两个系统中所需的权限。
- **可抓取性：**&#x200B;面向LLM和代理的机器人可以抓取您要分析的店面URL。 机器人规则、身份验证、地理阻挡和高度个性化可能会减少覆盖范围。 查看[限制和边界](boundaries-limits.md#crawling)。

## Source特定的要求 {#source-specific}

| 目录源 | 其他要求 |
| --- | --- |
| 云基础结构或内部部署上的[!DNL Adobe Commerce]，或[!DNL Adobe Commerce as a Cloud Service] | 所需的Commerce服务和目录连接已启用且运行正常。 Commerce管理员可以提供环境ID、网站、商店和商店视图代码以及API密钥。 |
| [!DNL Adobe Commerce Optimizer] | 该目录可用并在[!DNL Adobe Commerce Optimizer]中同步。 您的技术帐户管理员可用于完成租户连接。 |
| 第三方商务平台 | [!DNL Adobe Commerce Optimizer]租户、[!DNL Adobe Developer Console]项目和所需的API服务。 请参阅[第三方先决条件](connect-to-abv/third-party/overview.md#prerequisites)。 |

## 下一步 {#next-step}

[选择连接路径](connect-to-abv/overview.md)。
