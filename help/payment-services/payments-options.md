---
title: 付款选项
description: 设置付款选项以自定义商店客户可用的方法。
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# 付款选项

通过[!DNL Adobe Commerce]和[!DNL Magento Open Source] [!DNL Payment Services]，您有多个可用的付款选项。

您可以在[主页设置](payments-home.md)或[商店配置](configure-admin.md)（建议用于旧版付款选项或多商店设置）中配置这些付款选项。

根据结账过程中的位置，每种支付方式都有不同的行为：

* 产品页 — 项目的产品页
* 迷你购物车 — 将产品添加到购物车后，单击购物车图标即可使用
* 购物车 — 在单击迷你购物车中的&#x200B;_查看并编辑购物车_&#x200B;时可用
* 签出视图 — 单击&#x200B;_后可用。从迷你购物车或购物车继续到签出_

>[!IMPORTANT]
>
>必须先完成[!DNL Payment Services]载入，然后才能处理付款。

## 标准支付与高级支付经验

[!DNL Payment Services]提供&#x200B;**高级**（完全支持）和&#x200B;**标准**（快速结帐）付款选项和登录流程，具体取决于您运营的国家/地区。

* **高级** — 所有可用的[付款选项](../payment-services/payments-options.md)都适用于当前[完全支持的国家/地区](compatibility.md#standard-vs-advanced-payment-services-experience)。 在新用户引导以启用实时支付时，选择[高级用户引导选项](../payment-services/production.md#advanced-onboarding)。

* **Standard** — 付款选项（快速结帐）（PayPal信用卡和借记卡）的子集适用于其他受支持的国家/地区。 [信用卡字段](#credit-card-fields)和[Apple Pay](#apple-pay-button)不适用于此入门培训选项。 在新用户引导以启用实时支付时，选择[标准新用户引导选项](../payment-services/production.md#standard-onboarding)。

有关完成Advanced和Standard入门的信息，请参阅[为生产启用 [!DNL Payment Services] &#x200B;](../payment-services/production.md#complete-merchant-onboarding)。

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields]为信用卡或借记卡支付方式提供简单安全的结帐。 当购物者使用信用卡字段结账时，他们输入姓名、帐单地址以及信用卡或借记卡信息以下订单。 他们的客户信息在购买会话期间被安全地使用，以引导他们无缝地完成结账流程。

![结账中的信用卡字段](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### [!DNL Fastlane]按钮

[!DNL Fastlane]提供快速、安全且轻松的在线付款方式。 在&#x200B;**来宾结帐**&#x200B;期间，您可以安全地存储您的卡和运送详细信息，以便将来更快地进行购买。

>[!NOTE]
>
> [Hyva主题](hyva-themes.md#availability-and-limitations)或[Hyva签出](hyva-checkout.md#availability-and-limitations)兼容性模块不支持Fastlane。

* **即时访问经过验证的购物者**：识别数百万回头的客户，并在几秒钟内实现无缝支付。
* **提高收入**：通过更多已完成的购买来提高转化率和授权率。
* **加速签出**：使用安全、无密码的登录体验简化签出过程。

启用[!DNL Fastlane]后，系统默认禁用[!UICONTROL Credit Card Fields]选项。

>[!NOTE]
>
> 在沙盒实例中，Fastlane事务处理不会在“事务处理活动”视图中显示发运地址。

有关详细信息，请参阅[Fastlane by PayPal](https://www.paypal.com/us/fastlane){target=_blank}主题。

### [!DNL Apple Pay]按钮

通过[!DNL Apple Pay]，商家可以提供安全、简化的结账体验（每个商家帐户最多99个域），从而提高转化率。

* **Safari（macOS和iOS）** — “[!DNL Apple Pay]”按钮在结帐(express)开始和最终结帐页面时，直接从客户的Apple设备自动填写存储的付款、联系人和送货详细信息。
* **Chrome、Firefox和Microsoft Edge** — 购物者可以在&#x200B;**快速结帐**&#x200B;期间和&#x200B;**最终结帐步骤**&#x200B;使用[!DNL Apple Pay]。 在桌面上显示&#x200B;**QR码**，以便购物者使用Camera应用程序在&#x200B;**iPhone**（iOS 18或更高版本）上的Apple支付表中完成付款以打开Wallet流程。

请参阅[Wallet的新增功能和 [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} （Apple开发人员，WWDC24），了解Apple对此流程的概述。

迷你卡中的![Apple付款按钮](assets/applepay-button.png){width="500" zoomable="yes"}

启用后，[!DNL Apple Pay]按钮在产品页面、迷你购物车、购物车和结帐视图中可见。 您可以在存储配置或扩展的主目录中配置[!DNL Apple Pay]。

客户可以在[!DNL Apple Pay]快速结帐期间&#x200B;**应用或删除单个购物车价格规则（优惠券）代码**。

>[!NOTE]
>
> Apple支付域验证证书已包含在[!DNL Payment Services]代码中。 验证路径`/.well-known/apple-developer-merchantid-domain-association`是否返回200响应代码。 请参阅[PayPal开发人员文档，了解如何与Apple Pay集成](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file)。

有关&#x200B;**Apple支付域验证**&#x200B;证书的详细信息。

有关详细信息，请参阅[设置](configure-admin.md#apple-pay)。

#### [!DNL Apple Pay] Express的限制

[!DNL Apple Pay]工资单中的&#x200B;**促销代码**

* 在[!DNL Apple Pay]工资单中输入的促销代码仅适用于快速流。 在标准结帐页面上选择[!DNL Apple Pay]时，不会应用这些变量。
* 每个[!DNL Apple Pay]工资单只能应用&#x200B;**一个**&#x200B;促销代码。
* 没有[!DNL Apple Pay]审核页面；购物者直接从工资单完成购买。
* 如果购物者关闭并重新打开[!DNL Apple Pay]工资单，则不会记住之前输入的促销代码 — 只有折扣金额会保留在合计中。

**非Safari浏览器**

* [!DNL Apple Pay]按钮无法在Android设备上的快速或标准签出流中呈现。
* 对于&#x200B;**虚拟产品**，[!DNL Apple Pay]工资单仍会提示输入送货地址。 该地址用作帐单地址的最佳估计值来计算总计，因为Apple在购物者授权付款之前不提供帐单地址。

### [!DNL Google Pay]按钮

通过将[!DNL Google Pay]集成到您的结帐体验中，商家可以从购物者的Google帐户中收集保存的付款、联系和运送信息，从而跨受支持的浏览器和应用程序提供方便而简化的结帐。

[!DNL Google Pay]仅在某些国家或地区以及在某些设备上可用。 有关详细信息，请参阅[[!DNL Google Pay] 文档](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration)。

结帐中的![Google付款按钮](assets/google-pay-button.png){width="500" zoomable="yes"}

启用后，[!DNL Google Pay]按钮在产品页面、迷你购物车、购物车和结帐视图中可见。 有关详细信息，请参阅[设置](configure-admin.md)。

[!DNL Google Pay] **快速**&#x200B;签出可在Google工资单中显示&#x200B;**送货方法**，支持可选的&#x200B;**审核**&#x200B;步骤（配置&#x200B;**[跳过审核](configure-admin.md#google-pay)**），并在签出期间包含&#x200B;**促销代码**&#x200B;字段。

>[!NOTE]
>
> [!DNL Google Pay] API只能在安全上下文的网站上使用。 有关详细信息，请参阅[疑难解答](https://developers.google.com/pay/api/web/support/troubleshooting)文档。

#### [!DNL Google Pay] Express的限制

**在工资单中发货**

* 仅当[Google付款配置](configure-admin.md#google-pay)中的&#x200B;**[!UICONTROL Skip Review]**&#x200B;设置为`Yes`时，**工作表内送货**&#x200B;行为（客户端送货回调）才可用。

[!DNL Google Pay]工资单中的&#x200B;**促销代码**

* 在[!DNL Google Pay]工资单中输入的促销代码仅适用于快速流。 在标准结帐页面上选择[!DNL Google Pay]时，不会应用这些变量。
* 每个[!DNL Google Pay]工资单只能应用&#x200B;**一个**&#x200B;促销代码，即使您的商店允许每张订单使用多张优惠券也是如此。 （标准购物车和结帐中仍支持多个优惠券。）
* 促销代码不能应用于礼品卡产品。
* Android设备&#x200B;**不支持促销代码字段**。
* 在[!DNL Google Pay]工资表中添加的代码只能从工资表中删除，不能从Commerce购物车页面中删除。
* 在Adobe Commerce 2.4.4-2.4.6上，由于平台限制，[!DNL Google Pay]工资单中的折扣行可能没有显示任何值。
* 在Adobe Commerce 2.4.7上，由于GraphQL响应中的平台限制，某些产品（主要是可下载的产品）的折扣值可能不会显示在[!DNL Google Pay]工资单中。
* 如果应用了自动[购物车价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart)（例如，“在支出超过$200时优惠$50”），则它将与购物者在工资表中应用的任何代码相结合。 因此，[!DNL Google Pay]工资单中显示的总数可能与订单汇总不同。

### [!DNL PayPal Payment Buttons]

通过[!DNL PayPal payment buttons]，购物者可以使用保存的付款方式或其他选项PayPal优惠签出。 PayPal可以保存其送货地址和账单地址以及付款详细信息，以便将来购买。

![PayPal按钮](assets/paypal-button.png){width="350" zoomable="yes"}

您可以在存储配置或[!DNL Payment Services]主页中配置[!UICONTROL PayPal payment buttons]。

在PayPal的[付款方法文档](https://developer.paypal.com/payment-methods)中了解按国家/地区划分的付款方法可用性。

#### [!DNL PayPal]按钮

客户可以使用PayPal按钮轻松自信地结帐

[!DNL PayPal]按钮在产品页面、迷你购物车、购物车和结帐视图中可见。

#### PayPal Express审核页面

在[!DNL Payment Services] 2.17.0或更高版本中，商家可以为PayPal Express结帐配置可选的商家审核页面。 此页面独立于PayPal支付模式，允许购物者在下订单之前查看最终订单总额以及适用的条款和条件。

若要控制此步骤，请在[PayPal付款按钮配置](configure-admin.md#paypal-payment-buttons)中使用&#x200B;**[!UICONTROL Skip Review]**：

* `No` — 购物者在完成PayPal付款模式后返回到商家审核页面，并在下订单之前确认该订单。
* `Yes` — 已跳过商家审核页面。

审阅页面的设定不会取代商家满足适用监管要求的责任。 现有的[Google支付审核页面设置](configure-admin.md#google-pay)是单独配置的。

#### [!DNL Venmo]按钮

客户可以使用[Venmo](https://venmo.com/)按钮结帐，该按钮可从产品页面、迷你购物车、购物车和结帐视图中查看。

#### PayPal借记或信用卡按钮

客户可以使用“PayPal借记”或“信用卡”按钮结帐。

从结账页面可见PayPal借记卡或信用卡按钮。

此选项可用于通过PayPal托管的按钮向购物者提供借记或信用卡支付选项，作为信用卡集成的替代方法。

#### [!DNL Pay Later]按钮

为客户提供短期、免息付款和其他融资选项，以便他们现在购买并使用[!DNL Pay Later]按钮稍后付款。

[!DNL Pay Later]按钮在产品页面、迷你购物车、购物车和结帐视图中可见。

请参阅PayPal开发人员文档中有关[稍后付款优惠](https://developer.paypal.com/pay-later/overview#us)的信息。 使用&#x200B;**国家或地区**&#x200B;下拉菜单选择感兴趣的地区。

了解如何通过更新[设置](configure-admin.md#paypal-payment-buttons)配置来禁用或启用[!DNL Pay Later]消息传送。

##### 可选。 配置稍后付费消息

**为[稍后付款](configure-admin.md#paypal-payment-buttons)配置消息传送**&#x200B;允许商家修改此付款选项的默认样式。 如果您在[设置](configure-admin.md#paypal-payment-buttons)配置中将&#x200B;**[!UICONTROL Display Pay Later Message]**&#x200B;设置为`Yes`，则会显示&#x200B;**[!UICONTROL Configure Messaging]**&#x200B;模式按钮，以便您为&#x200B;**[!UICONTROL PayPal Pay Later messaging]**&#x200B;设置样式。

![稍后付费消息](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### PayPal付款按钮的服务器端送货回调

PayPal、Pay Later和Venmo付款方法使用[服务器端送货回拨](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module)，使PayPal能够直接与您的Commerce实例通信，以检索送货选项并实时计算总计。

由于配送成本和税额是通过回调动态计算的，因此购物者可以在PayPal或Venmo付款模式中直接看到更新的配送选项和总额。 对于PayPal Express结帐，可选的[商家审核页面](#paypal-express-review-page)是PayPal付款模式之后的单独步骤，由&#x200B;**[!UICONTROL Skip Review]**&#x200B;控制。

>[!NOTE]
>
>回调端点必须公开可用，并且必须在5秒内响应。 如果响应时间超过此限制，PayPal将在弹出窗口中显示错误消息。 有关在本地测试这些付款方法的信息，请参阅[在本地开发环境中测试](test-validate.md#test-on-local-development-environments)。

### 仅使用PayPal付款按钮

若要使您的商店快速进入生产模式，您可以仅配置&#x200B;_个_ PayPal付款按钮（Venmo、PayPal等），而不使用PayPal信用卡付款选项。

这允许您：

* 提供各种支付选项，包括Venmo和PayPal按钮，以及禁用PayPal托管卡字段和使用现有信用卡提供商的选项。
* 使用您现有的信用卡提供商进行信用卡支付，同时使用PayPal的其他支付选项。
* 在PayPal不支持将信用卡作为付款选项的地区，使用PayPal的付款按钮。

要&#x200B;**仅使用&#x200B;_捕获付款_ PayPal付款按钮（_不是_ PayPal信用卡付款选项）**：

1. 请确保您的存储在生产模式[&#128279;](configure-admin.md#general-configuration)中为。
1. 在“设置”中[配置所需的PayPal付款按钮](configure-admin.md#paypal-payment-buttons)。
1. 关闭&#x200B;_[!UICONTROL Payment buttons]_&#x200B;部分中的&#x200B;**[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;选项_&#x200B;关闭&#x200B;_。

要&#x200B;**使用现有信用卡提供商&#x200B;_和_ PayPal付款按钮**&#x200B;捕获付款：

1. 请确保您的存储在生产模式[&#128279;](configure-admin.md#general-configuration)中为。
1. [配置所需的PayPal付款按钮](configure-admin.md#paypal-payment-buttons)。
1. 关闭&#x200B;_[!UICONTROL Payment buttons]_&#x200B;部分中的&#x200B;**[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;选项_&#x200B;关闭&#x200B;_。
1. 关闭&#x200B;_[!UICONTROL Credit card fields]_&#x200B;部分中的_&#x200B;关闭&#x200B;_&#x200B;**[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;选项，并使用您的[现有信用卡提供商帐户](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/payments/payments#payments)。

## 本地支付方式

本地支付方法(LPM)在现有基于卡选项的基础上，支持特定于地区和本地的支付方法，如银行转账和本地化支付解决方案。 商家可以直接在Commerce配置中启用或禁用可用的LPM。 LPM可扩展Adobe的支付功能，支持欧洲市场的需求，改善结账本地化，并帮助提高转化率、商家采用率和买方满意度。

可用的LPM包括：

| 付款方式 | 国家/地区 | 货币 |
|----------------|-----------|----------|
| Bancontact | 比利时 | EUR |
| 闪烁 | 波兰 | 计划 |
| eps | 奥地利 | EUR |
| iDEAL | 荷兰 | EUR |
| 我的银行 | 意大利 | EUR |
| 普热莱维24 | 波兰 | 欧元，计划 |

LPM会根据客户的账单地址和网站的基本货币向客户显示。 仅当两个条件都符合付款方法的要求时，才会显示付款方法。

有关详细信息，请参阅[本地付款方法配置](configure-admin.md#local-payment-methods)。

## 快速签出按钮

为了提供更快速的结账体验，在结账流程开始时可以使用快速付款选项。 客户可以使用PayPal、PayPal Pay Later、Venmo、Apple Pay或Google Pay完成购买。

启用后，在结账流程开始时会显示快速结账按钮，为喜欢数字钱包支付方法的客户提供更快的购买途径。

要启用快速结帐按钮，请分别配置每种付款方式：

* **PayPal和稍后付款**：在[PayPal付款按钮](configure-admin.md#paypal-payment-buttons)设置中启用&#x200B;**[!UICONTROL Show buttons at start of checkout]**。

* **Apple支付**：在[Apple支付](configure-admin.md#apple-pay)设置中启用&#x200B;**[!UICONTROL Show Apple Pay at start of checkout]**。

* **Google支付**：在[Google支付](configure-admin.md#google-pay)设置中启用&#x200B;**[!UICONTROL Show Google Pay at start of checkout]**。

>[!NOTE]
>
>付款方式的可用性取决于买方的地点。 要模拟不同地区进行沙盒测试，请使用[购买者的国家/地区](sandbox.md#buyers-country)配置。 例如，Venmo仅在美国可用。 Pay Later在美国和英国有售。

## 签出选项

要匹配购物者偏好的付款方式，请使用[!DNL Payment Services]配置Adobe Commerce结账体验。 信用卡[保险存储](vaulting.md)和订单自动失效等功能可为您的客户确保无缝、轻松的交易。

使用Adobe Commerce和Magento Open Source [!DNL Payment Services]，您可以获得多个结账体验。 根据结账过程中的位置，每种支付方式都有不同的行为：

* 产品页 — 项目的产品页

* 迷你购物车 — 将产品添加到购物车后，单击购物车图标即可使用

* 购物车 — 在单击查看并从迷你购物车编辑购物车时可用

* 签出视图 — 单击“从迷你购物车或购物车中继续结帐”时可用

### 订单重新计算

当客户从迷你购物车、购物车或产品页面进入PayPal结账流程时，他们可以在PayPal付款模式中查看选定的送货地址。 客户选择发运方法后，订单金额会重新计算，并且客户可以查看发运成本和税额。 对于PayPal Express结帐，可选的[商家审核页面](#paypal-express-review-page)允许客户在下订单之前审核最终总计以及适用的条款和条件。

当客户从结帐页面进入结帐流程时，系统已知道送货地址和最终计算金额，并且总计已正确显示。

免税期、运费和销售税可能因地点而异。 在[!DNL Payment Services]收到送货地址和运费后，它会快速重新计算所有适用的成本，并在结账的最后阶段适当地显示这些成本。

在[PayPal的付款方式](https://developer.paypal.com/payment-methods){target=_blank}文档中了解按国家/地区划分的付款方式可用性。
