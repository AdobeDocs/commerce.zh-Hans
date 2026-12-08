---
title: 为Hyva签出安装[!DNL Payment Services]
description: 为Hyva签出安装并配置支付服务兼容性模块。
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="仅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# 为Hyva签出安装[!DNL Payment Services]

安装[!DNL Payment Services]兼容性模块，以便在云或内部部署或[!DNL Magento Open Source]上将[!DNL Payment Services]与[!DNL Adobe Commerce]上的Hyva签出一起使用。

## 要求

| 组件 | 所需版本 |
| --- | --- |
| [!DNL Adobe Commerce]或[!DNL Magento Open Source] | 2.4.6或更高版本 |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0或更高版本 |
| Hyva签出 | 1.3.6或更高版本 |
| PHP | 已安装的Commerce版本支持的版本 |

在安装兼容性模块之前：

* [安装 [!DNL Payment Services]](install.md)，完成[入门](onboard.md)，然后[配置扩展](configure-admin.md)。
* 验证Hyva签出是否处于活动状态。
* 验证您是否具有对Magento和Hyva存储库的“编辑器”访问权限。

## 安装模块

从Commerce项目根目录中运行以下命令。

对于云基础架构上的[!DNL Adobe Commerce]，将这些更改合并到项目的生成和部署工作流中。 有关云和本地安装约定，请参阅[安装 [!DNL Payment Services] 扩展](install.md)。

1. 安装包：

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. 启用模块并更新数据库：

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. 仅在生产模式下，编译依赖项注入和部署静态内容：

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   将`en_GB`替换为部署使用的区域设置或区域设置。

1. 清除缓存：

   ```bash
   bin/magento cache:clean
   ```

## 配置支付方式

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;**[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**，然后展开&#x200B;**[!UICONTROL Payment Services]**。
1. 配置要在产品页面、迷你购物车和购物车页面上提供的支付方法和投放位置。 查看[Apple Pay](configure-admin.md#apple-pay)、[Google Pay](configure-admin.md#google-pay)和[PayPal付款按钮](configure-admin.md#paypal-payment-buttons)，包括“稍后付款”和Venmo。
1. 单击&#x200B;**[!UICONTROL Save Config]**&#x200B;保存更改。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

如果需要，您还可以调整&#x200B;**[!UICONTROL Hyvä Checkout Messages]**。 默认情况下，将启用所有消息，消息持续时间为5秒。

## 可用性和限制

* Hyva兼容性模块不支持Fastlane，因此在Hyva签出中会自动隐藏Fastlane。
* 只有当购物者的设备、浏览器、国家/地区和Wallet符合条件时，才会显示Wallet按钮。
* Apple Pay要求验证使用其按钮的每个域。 请参阅[Apple支付配置](configure-admin.md#apple-pay)。

要验证您的付款设置，请参阅[测试和验证](test-validate.md)。
