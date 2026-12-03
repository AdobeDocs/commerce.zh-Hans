---
title: 准备Commerce Storefront登录页面
description: 将适用于AI代理的OAuth 2.0切换添加到由[!DNL Edge Delivery Services]提供支持的Commerce Storefront的登录和创建帐户块。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# 准备Commerce Storefront登录页面

登录页面是代理发送购物者的位置。 页面在其查询字符串中接收OAuth 2.0请求参数(`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`)。

在由[!DNL Edge Delivery Services]提供支持的Commerce Storefront上，OAuth 2.0切换在`commerce-login`和`commerce-create-account`块中运行。 如果您的店面基于[Commerce样板](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491)构建，请遵循[登录或使用OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/)为AI代理创建帐户以更新这些块。

## 下一步 {#next-step}

返回[设置购物者身份验证](../authentication.md#activate)并激活购物者MCP。
