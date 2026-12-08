---
title: 测试和验证
description: 测试和验证有助于确保[!DNL Payment Services]功能按预期工作，并为您的客户提供最佳付款选项
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
feature: Payments, Checkout, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# 测试和验证

在您向购物者公开[!DNL Adobe Commerce]和[!DNL Magento Open Source]的[!DNL Payment Services]之前，最好在沙盒环境&#x200B;_和_&#x200B;中在生产环境中进行测试。 测试和验证有助于确保[!DNL Payment Services]功能按预期工作，并为您的商店和客户提供最佳付款选项。

## 在沙盒环境中测试

在沙盒环境中测试[!DNL Payment Services]是一个重要的验证步骤，即使它是一个仅连接到PayPal沙盒而非实际银行和商家的模拟环境。

1. 使用[信用卡字段](payments-options.md#credit-card-fields)或任何[PayPal付款按钮](payments-options.md#paypal-payment-buttons)成功完成从商店结帐。 有关使用假信用卡进行测试的更多信息，请参阅[测试凭据](#testing-credentials)。
1. 捕获（当您的付款操作为[设置为`Authorize and Capture`](production.md#set-payment-services-as-payment-method)时）、[退款](refunds.md)或[void](voids.md)已完成的订单。

如果您的付款操作设置为`Authorize`而不是`Authorize and Capture`，则您还可以[为订单](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"}创建发票。

1. 在24-48小时内，查看[付款报表](payouts.md)中的交易和其他信息。

1. 在[订单付款状态报告](order-payment-status.md)中查看订单的详细信息。

### 在本地开发环境中测试

在本地开发环境中测试PayPal、PayLater和Venmo支付方法时，需要能够从Internet访问您的环境。 这些付款方法使用[服务器端送货回拨](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module)，该回拨需要PayPal与您的Commerce实例通信以检索送货选项并计算总计。

>[!INFO]
>
>为了确保结果准确，请始终使用可访问的URL进行测试。 如果您没有使用可访问Internet的URL，则shipping回调将无法正常运行，从而导致结账流程与生产环境不同。

要公开您的本地环境，请执行以下操作：

1. 使用隧道服务（如[ngrok](https://ngrok.com/)）为您的本地环境创建可公开访问的URL。

1. 要匹配登录URL，请更新您的Commerce基本URL配置：

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. 使用PayPal、PayLater或Venmo支付方式完成测试。

1. 测试完成时恢复原始基本URL配置。

如果端点的响应时间超过5秒，则PayPal在弹出窗口中显示一条错误消息。

#### Apple Pay本地开发

Apple Pay需要额外的配置才能进行本地开发。 Apple Pay使用域注册来验证您的网站是否有权接受Apple Pay支付。 这意味着Apple必须能够访问您的域以验证位于`/.well-known/apple-developer-merchantid-domain-association`的域验证文件。

对于本地开发，您的环境必须满足以下要求：

* **可公开访问**，Apple必须能够从Internet访问您的域。
* **HTTPS协议**，Apple Pay仅在安全连接上工作。

使用隧道服务（如[ngrok](https://ngrok.com/)）同时满足这两个要求。 按上述说明设置ngrok后，使用&#x200B;**ngrok** URL [在PayPal中注册沙盒域](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains)。

### 测试凭据

在测试和验证沙盒时，您必须使用虚假信用卡号，这样您就不会对现有信用卡帐户产生真正的费用。

使用PayPal的信用卡生成器[生成随机信用卡信息](https://developer.paypal.com/credit-card-number-generator)以进行测试。

要在沙盒模式下测试Apple Pay，请执行以下操作：

* 创建一个[Apple沙盒测试者帐户](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account)，其中包含虚假信用卡和帐单信息。
* [注册沙盒域](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains)。

>[!NOTE]
>
>PayPal的沙盒支付处理有时很慢，该服务偶尔可能会停用。 这种情况不能表明实时产品支付处理的速度和效率。

## 在生产环境中测试

强烈建议您在向购物者公开此功能之前，使用真正的信用卡和银行在生产环境中测试[!DNL Payment Services]。 尽管在沙盒中测试[!DNL Payment Services]很重要，但在生产环境中测试是确保[!DNL Payment Services]按预期工作的最可靠方法。

您可以使用以下任一方法在生产中测试[!DNL Payment Services]：

* 选择您知道购物者没有下订单的时间。
* 使用购物者暂时无法访问但可供您访问以进行测试的网络商店。

使用真实的信用卡和PayPal帐户完成您的生产测试，测试付款的整个生命周期，包括捕获和退款。 在测试期间完成整个结帐和付款流程，可让您清楚地了解在现场购物者使用您的[!DNL Payment Services]功能时如何工作。

确保核实您在生产测试中使用的支付方法的银行对帐单上显示的信息正确无误（包括业务描述）。

### 在生产环境中测试Apple Pay

要在生产模式下测试Apple Pay，您必须[注册您的生产域](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal)。
