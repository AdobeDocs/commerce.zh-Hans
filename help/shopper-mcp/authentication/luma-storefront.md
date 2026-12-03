---
title: 准备Luma Storefront登录页面
description: 允许购物者使用[!DNL Adobe Commerce]登录页面和同意屏幕在Luma店面上登录AI代理。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# 为Luma店面配置登录

仅[!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}

在Luma店面上，购物者登录到[!DNL Adobe Commerce]页面，因此登录使用[!DNL Adobe Commerce]客户会话：

1. 在[店面设置](../authentication.md#storefront-settings)中，保留建议的&#x200B;**[!UICONTROL Sign-in URL]**、本机登录页面(`customer/account/login`)，或输入Luma店面的其他登录页面。 该页面必须让购物者登录到[!DNL Adobe Commerce]客户会话。

1. 登录后，购物者会返回授权请求，并在同意屏幕上批准请求的访问。 对于购物者已为客户端批准的范围，不再显示同意屏幕。

## 下一步 {#next-step}

返回[设置购物者身份验证](../authentication.md#activate)并激活购物者MCP。
