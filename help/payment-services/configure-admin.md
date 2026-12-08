---
title: 配置[!DNL Payment Services]
description: 安装后，您可以在商店配置的管理员中配置[!DNL Payment Services]。
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration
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
source-wordcount: '3885'
ht-degree: 0%
---
# 配置[!DNL Payment Services]

您可以使用“管理员”中有用的配置选项根据您的需求自定义[!DNL Payment Services]。

当您在管理员中为[!DNL Adobe Commerce]和[!DNL Magento Open Source]配置[!DNL Payment Services]时，这些配置将应用于&#x200B;_[!UICONTROL General Configuration]_&#x200B;的_[!UICONTROL Method]_&#x200B;字段中的环境集。 您在配置字段中所做的任何更改与切换&#x200B;_[!UICONTROL Method]_&#x200B;选项无关 — 如果切换方法，您的选择不会重置。

如果您运行单个Commerce实例，该实例具有多个网站（以及商店视图），则对于某些网站，您可能需要其他PayPal商家帐户。 在设置实例并将其载入全局（默认）范围后，[!DNL Payment Services]支持在管理员中载入网站范围内的PayPal。 请参阅[为网站连接其他PayPal帐户](connect-website-account.md)以了解先决条件和载入网站范围内的PayPal帐户的完整步骤。

对于使用Hyva的商店，请参阅[Hyva主题](hyva-themes.md#configure-payment-methods)和[Hyva签出](hyva-checkout.md#configure-payment-methods)配置说明和限制。

## 常规配置

在&#x200B;_[!UICONTROL General Configuration]_&#x200B;部分中，配置商家所在国家/地区，启用Payment Services，然后选择沙盒测试或生产付款。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。

1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。

1. 在&#x200B;_[!UICONTROL Merchant Location]_&#x200B;中设置&#x200B;_[!UICONTROL Merchant Country]_&#x200B;字段。 如果未指定&#x200B;_[!UICONTROL Merchant Country]_，则使用常规配置中的&#x200B;_[!UICONTROL Default Country]_。

1. 要访问&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分，请展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。

1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL General Configuration]_&#x200B;部分。

1. 要为您的存储启用[!DNL Payment Services]，请将&#x200B;**启用**&#x200B;设置为`Yes`。

1. 对于&#x200B;**方法**，如果您仍在为存储测试[!DNL Payment Services]，请将其设置为`Sandbox`；或者，如果您准备好启用实时付款，请将其设置为`Production`。

1. 验证[!UICONTROL Payment Services Sandbox ID]和[!UICONTROL Payment Services Production ID]字段是否包含值。

   在您设置[Commerce Services Connector](../landing/saas.md){target=_blank}并首次打开[!DNL Payment Services]仪表板后，[!DNL Payment Services]会自动填充这些字段。 这些ID将您的Commerce服务数据空间链接到[!DNL Payment Services]。

   >[!WARNING]
   >
   > 如果您需要在Commerce Services Connector中更改数据空间ID，则需要重置[!DNL Payment Services] ID。 单击&#x200B;**重置付款服务ID**&#x200B;以重置沙盒ID。 如果重置[!DNL Payment Services]沙盒ID，则必须重新载入。

1. 验证[!UICONTROL PayPal Merchant ID]和[!UICONTROL PayPal Merchant Status]字段是否包含值。

   当您首次打开[!DNL Payment Services]仪表板时，PayPal会自动提供这些值。

1. 在&#x200B;**[!UICONTROL Soft Descriptor]**&#x200B;中，输入自定义文本（最多22个字符），替换`Soft descriptor`或现有值。

   此文本显示在客户银行对帐单上，以帮助将交易与不同的商店、品牌或目录区分开来。

1. 如果您是使用[!DNL Payment Services] 2.17.0或更高版本的合格商家，请将&#x200B;**[!UICONTROL Over Capture Enabled]**&#x200B;设置为`Yes`以启用[过度捕获](over-capture.md)。

   此选项需要付款方式的PayPal过度捕获协议和[!UICONTROL Payment Action]值`Authorize`。

1. 单击&#x200B;**[!UICONTROL Save Config]**。
1. 转到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;并单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
| --- | --- | --- |
| [!UICONTROL Enable] | 网站 | 为您的网站启用或禁用[!DNL Payment Services]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | 网站 | 为具有PayPal过度捕获协议的合格商家启用或禁用[过度捕获](over-capture.md)。 需要[!DNL Payment Services] 2.17.0或更高版本以及`Authorize`的付款操作。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]`。 默认值： `[!UICONTROL No]`。 |
| [!UICONTROL Method] | 商店视图 | 为存储设置方法或环境。 选项： [!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | 商店视图 | 您的沙盒商家ID，在沙盒载入期间自动生成。 |
| [!UICONTROL Payment Services Production ID] | 商店视图 | 您的生产商家ID，在生产（实时）载入期间自动生成。 |
| [!UICONTROL PayPal Merchant ID] | 商店视图 | 您在创建PayPal帐户时生成的唯一PayPal商家帐户ID。 |
| [!UICONTROL PayPal Merchant Status] | 商店视图 | 您的PayPal商家ID的状态。 |
| [!UICONTROL Soft Descriptor] | 网站或商店视图 | 向您的网站和商店视图添加软描述符，以将信息添加到描述品牌、商店或产品线的客户交易。 |

## 为网站连接其他PayPal帐户

如果您运行具有&#x200B;**多个网站** （和商店视图）的单个Commerce实例，则对于某些网站，您可能需要&#x200B;**其他PayPal商家帐户**。 [!DNL Payment Services]允许您在实例设置并加入&#x200B;**全局**（默认）范围后，在管理员中完成&#x200B;**网站范围**&#x200B;的PayPal加入。

在早期版本中，网站级别的PayPal帐户映射通常要求您[联系支持人员](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)或您的Adobe代表。 满足以下先决条件时，请使用&#x200B;**[!UICONTROL Connect different account]**&#x200B;操作。

### 先决条件（全局范围）

**[!UICONTROL Connect different account]**&#x200B;控件仅在&#x200B;**网站**&#x200B;作用域上可用并启用，但配置为&#x200B;**默认/全局**&#x200B;的实例的&#x200B;**所有**&#x200B;均为真：

1. [Commerce Services Connector](../landing/saas.md)安装已完成。

1. [沙盒和生产](connect.md#configure-commerce-services) API密钥（公用和专用）保存在管理员中。

1. 已在[常规配置](#general-configuration)中填充&#x200B;**[!UICONTROL Payment Services Sandbox ID]**&#x200B;和&#x200B;**[!UICONTROL Payment Services Production ID]**。

1. 已连接全局PayPal商家帐户，并且您已完成该默认范围的PayPal载入（已为[常规配置](#general-configuration)中所述的全局范围填充&#x200B;**[!UICONTROL PayPal Merchant ID]**&#x200B;和相关字段）。

   如果全局载入不完整，则在[!UICONTROL Website]范围的[!UICONTROL Payment Methods] > [!UICONTROL Payment Services]中禁用了[!UICONTROL Connect different account]按钮。 在连接其他帐户之前，完成全球（默认）范围内的Commerce服务连接器设置和PayPal载入。

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields]付款选项为信用卡或借记卡付款方式提供简单安全的结帐。

有关详细信息，请参阅[付款选项](payments-options.md#credit-card-fields)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Credit Card Fields]_&#x200B;部分。
1. 对于&#x200B;**[!UICONTROL Title]**，输入文本（如果需要）以更改结帐期间显示的付款方式名称。
1. 要[设置付款操作](production.md#set-payment-services-as-payment-method)，请选择&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**授权并捕获**。
1. 要在结账页面上区分付款方法的优先级，请在&#x200B;**[!UICONTROL Sort order]**&#x200B;字段中提供`Numeric Only`值。
1. 对于&#x200B;**[!UICONTROL Show on checkout page]**，选择`Yes`以启用签出页面上的信用卡字段。
1. 对于&#x200B;**[!UICONTROL Vault Enabled]**，选择`Yes`以启用信用卡保险存储以进行签出。
1. 对于&#x200B;**[!UICONTROL Vault Enabled in Admin]**，选择`Yes`以允许商家使用其保险存储信用卡为客户创建订单。
1. 要启用&#x200B;**[!UICONTROL 3D Secure authentication]** （`Off`默认为），请选择`Always`或`When required`。
1. 对于&#x200B;**[!UICONTROL Debug Mode]**，选择`Yes`启用调试模式，或选择`No`禁用调试模式。
1. 单击&#x200B;**[!UICONTROL Save Config]**&#x200B;保存更改。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Title] | 商店视图 | 在结帐期间，添加要作为此付款选项的标题显示在“付款方式”视图中的文本。 选项： [!UICONTROL text field] |
| [!UICONTROL Payment Action] | 网站 | 指定付款方式的[付款操作](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 选项： [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | 商店视图 | 结账页面上指定支付方式的排序顺序。 `Numeric Only`值 |
| [!UICONTROL Show on checkout page] | 网站 | 启用或禁用结账页面上的信用卡字段。 选项： [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | 商店视图 | 启用或禁用[信用卡保险存储](vaulting.md)。 选项： [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | 商店视图 | 启用或禁用[商家在Admin](vaulting.md)中使用保管式付款方式完成客户订单的功能。 选项： [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | 网站 | 启用或禁用[3DS安全身份验证](security.md#3ds)。 选项： [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | 网站 | 启用或禁用调试模式。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

[[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096)允许客户在访客结帐期间保存其卡和送货详细信息，以便将来更快购买。

有关详细信息，请参阅[付款选项](payments-options.md#fastlane-button)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Fastlane]_&#x200B;部分。
1. 要启用它，请为&#x200B;**[!UICONTROL Enable Fastlane]**&#x200B;选择`Yes` （`No`禁用它）。

   >[!NOTE]
   >
   > 如果已启用[!UICONTROL Fastlane]，则将禁用[!UICONTROL Credit Card Fields]付款选项。

1. 对于&#x200B;**[!UICONTROL Title]**，输入文本（如果需要）以更改结帐期间显示的付款方式名称。 默认标题为`Credit Card (via Fastlane)`
1. 要[设置付款操作](production.md#set-payment-services-as-payment-method)，请选择&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**授权并捕获**。
1. 要启用&#x200B;**[!UICONTROL 3D Secure Authentication for Fastlane]** （默认情况下为`Off`），请选择`When required`以遵守欧盟法规，或选择`Always`以添加额外的欺诈保护层。

   >[!NOTE]
   >
   > 如果发卡机构需要3D安全身份验证，则无论[!UICONTROL Payment Services]配置如何，都无法绕过此步骤。

1. 要在结账页面上区分付款方法的优先级，请在&#x200B;**[!UICONTROL Sort order]**&#x200B;字段中提供`Numeric Only`值。
1. 通过将&#x200B;**[!UICONTROL Enable messaging]**&#x200B;字段设置为`Yes`，指定在Adobe Commerce中签出期间是否启用[!UICONTROL Fastlane]品牌。
1. 单击&#x200B;**[!UICONTROL Save Config]**&#x200B;保存更改。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Enable Fastlane] | 商店视图 | 在签出页面上启用或禁用[!DNL Fastlane]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | 商店视图 | 在结帐期间，添加要作为此付款选项的标题显示在“付款方式”视图中的文本。 默认值为`Credit Card (via Fastlane)`。 选项： [!UICONTROL text field] |
| [!UICONTROL Payment Action] | 网站 | 指定付款方式的[付款操作](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 选项： [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | 商店视图 | 启用或禁用Fastlane[&#128279;](security.md#3ds)的3D安全身份验证。 选项： [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | 商店视图 | 结账页面上指定付款方式的排序顺序。 `Numeric Only`值 |
| [!UICONTROL Enable messaging] | 商店视图 | 指定在Adobe Commerce中签出期间是否启用[!UICONTROL Fastlane]品牌。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

### 可选。 高级样式设置

这些可选设置可以自定义[!UICONTROL Fastlane]在您网站上的显示方式。

>[!TIP]
>
>不符合辅助功能准则的样式将还原为默认设置。

1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，导航到&#x200B;_[!UICONTROL Fastlane]_&#x200B;部分。
1. 展开&#x200B;_[!UICONTROL Advanced Style Settings (optional)]_&#x200B;部分。
1. 根据需要修改设置。
1. 单击&#x200B;**[!UICONTROL Save Config]**&#x200B;保存更改。

有关自定义的更多信息，请参阅[PayPal开发人员文档](https://developer.paypal.com/limited-release/accelerated-checkout-bt/)。

#### 根设置

这些可选设置修改了整个[!UICONTROL Fastlane]签出组件。

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Background Color] | 商店视图 | 定义组件的背景颜色。 仅`RGB`个值 |
| [!UICONTROL Border Color] | 商店视图 | 定义组件的边框颜色。 仅`RGB`个值 |
| [!UICONTROL Font Family] | 商店视图 | 设置组件的字体。 仅显示主题中可用的字体 |
| [!UICONTROL Font Size Base] | 商店视图 | 定义字体大小。 仅`px` （像素）值 |
| [!UICONTROL Padding] | 商店视图 | 设置组件中的内边距。 仅`px` （像素）值 |
| [!UICONTROL Primary Color] | 商店视图 | 定义组件的主颜色。 仅`RGB`个值 |
| [!UICONTROL Text Color] | 商店视图 | 定义组件中文本的主颜色。 仅`RGB`个值 |

#### 输入设置

这些可选设置适用于[!UICONTROL Fastlane]组件的客户输入字段。

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Background Color] | 商店视图 | 定义组件的背景颜色。 仅`RGB`个值 |
| [!UICONTROL Border Color] | 商店视图 | 定义组件的边框颜色。 仅`RGB`个值 |
| [!UICONTROL Border Radius] | 商店视图 | 定义边框的半径。 仅`px` （像素）值 |
| [!UICONTROL Border Width] | 商店视图 | 定义边框的宽度。 仅`px` （像素）值 |
| [!UICONTROL Focus Border Color] | 商店视图 | 定义组件的焦点边框颜色。 仅`RGB`个值 |
| [!UICONTROL Text Color Base] | 商店视图 | 定义组件中文本的主颜色。 仅`RGB`个值 |

## [!UICONTROL Apple Pay]

借助[!DNL Apple Pay]，商家可以提供安全、快速且无缝的结账体验 — 每个商家帐户最多可支持99个域。 在&#x200B;**Safari**（macOS和iOS）中，“[!DNL Apple Pay]”按钮会在结帐（快速）开始和最终结帐页面上自动填充客户设备中的付款、联系人和送货信息。 在&#x200B;**Chrome、Firefox或Microsoft Edge**&#x200B;中，[!DNL Apple Pay]在&#x200B;**快速签出**&#x200B;和&#x200B;**最终签出步骤**&#x200B;期间可用。 在桌面上，二维码和&#x200B;**iPhone**（iOS 18或更高版本）允许购物者在Apple支付表中完成支付。 确保在要快速签出的位置启用&#x200B;**[!UICONTROL Show Apple Pay on product detail page]**&#x200B;或其他投放位置。

>[!IMPORTANT]
>
> Apple拒绝来自未验证域的付款。 商家必须验证使用Apple Pay按钮的任何域。 国家限制适用。 有关域验证要求的更多信息，请参阅[Apple Pay文档](https://developer.apple.com/documentation/applepayontheweb/)。

有关详细信息，请参阅[付款选项](payments-options.md#apple-pay-button)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Apple Pay]_&#x200B;部分。
1. 对于&#x200B;**[!UICONTROL Title]**，输入文本（如果需要）以更改结帐期间显示的付款方式名称。
1. 要[设置付款操作](production.md#set-payment-services-as-payment-method)，请选择&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**[!UICONTROL Authorize and Capture]**。
1. 根据需要选择以下选项中的`Yes`，指定在Adobe Commerce中启用[!DNL Apple Pay]选项的位置：
   * **[!UICONTROL Show Apple Pay on checkout page]**
   * **[!UICONTROL Show Apple Pay at start of checkout]**
   * **[!UICONTROL Show Apple Pay on product detail page]**
   * **[!UICONTROL Show Apple Pay in mini cart preview]**
   * **[!UICONTROL Show Apple Pay on cart page]**
1. 要启用调试模式，请为&#x200B;**[!UICONTROL Debug Mode]**&#x200B;选择`Yes` （`No`禁用它）。
1. 要保存更改，请单击&#x200B;**[!UICONTROL Save Config]** 。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Title] | 商店视图 | 在结帐期间，添加要作为此付款选项的标题显示在“付款方式”视图中的文本。 选项： [!UICONTROL text field] |
| [!UICONTROL Payment Action] | 网站 | 指定付款方式的[付款操作](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 选项： [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | 网站 | 在签出页面上启用或禁用[!DNL Apple Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | 商店视图 | 在结帐流程开始时启用或禁用[!DNL Apple Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | 商店视图 | 结账页面上指定付款方式的排序顺序。 `Numeric Only`值 |
| [!UICONTROL Show Apple Pay on product detail page] | 商店视图 | 在产品详细信息页面上启用或禁用[!DNL Apple Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | 商店视图 | 在迷你购物车预览中启用或禁用[!DNL Apple Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | 商店视图 | 在购物车页面上启用或禁用[!DNL Apple Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | 网站 | 启用或禁用调试模式。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

[!UICONTROL Google Pay]付款选项允许商家向其购物者提供Google Pay，购物者可以在自己的设备上使用Google Wallet进行购买。

有关详细信息，请参阅[付款选项](payments-options.md#google-pay-button)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Google Pay]_&#x200B;部分。
1. （可选）通过在&#x200B;**[!UICONTROL Title]**&#x200B;字段中输入新名称来更改结账期间显示的付款方法的名称。
1. [通过选择&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**[!UICONTROL Authorize and Capture]**&#x200B;设置付款操作](production.md#set-payment-services-as-payment-method)。
1. 根据需要选择以下选项中的`Yes`，指定在Adobe Commerce中启用[!DNL Google Pay]选项的位置：
   * **[!UICONTROL Show Google Pay on checkout page]**
   * **[!UICONTROL Show Google Pay at start of checkout]**
   * **[!UICONTROL Show Google Pay on product detail page]**
   * **[!UICONTROL Show Google Pay in mini cart preview]**
   * **[!UICONTROL Show Google Pay on cart page]**
1. 若要选择购物者在Google支付表之后是否看到单独的&#x200B;**Google支付审核**&#x200B;页面，请将&#x200B;**[!UICONTROL Skip Review]**&#x200B;设置为`Yes`或`No`。 当设置为`Yes`时，受支持的快速流程会在Google工资单&#x200B;**（客户端送货回调）中显示**&#x200B;送货方法，并且无需额外的审核步骤即可完成。 当设置为`No`时，购物者可以在付款前在审核页面上确认运费和总计。
1. 要启用&#x200B;**[!UICONTROL 3D Secure authentication]** （`Off`默认为），请选择`Always`或`When required`。
1. 要启用调试模式，请为&#x200B;**[!UICONTROL Debug Mode]**&#x200B;选择`Yes` （`No`禁用它）。
1. 根据需要选择&#x200B;**[!UICONTROL Button Color]**、**[!UICONTROL Button Type]**&#x200B;和&#x200B;**[!UICONTROL Button Style]**，配置&#x200B;_[!UICONTROL Google Pay]_&#x200B;按钮的外观。
1. 要设置高度，请使用&#x200B;**[!UICONTROL Button Style]**&#x200B;中定义的高度默认值。
1. 要保存更改，请单击&#x200B;**[!UICONTROL Save Config]** 。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Title] | 商店视图 | 指定在结帐期间在“付款方式”视图中为此付款选项显示的文本标签。 选项： `[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | 网站 | 指定付款方式的[付款操作](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 选项： `[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | 网站 | 在签出页面上启用或禁用[!DNL Google Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | 商店视图 | 在结帐流程开始时启用或禁用[!DNL Google Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | 商店视图 | 结账页面上指定付款方式的排序顺序。 `Numeric Only`值 |
| [!UICONTROL Show Google Pay on product detail page] | 商店视图 | 在产品详细信息页面上启用或禁用[!DNL Google Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | 商店视图 | 在迷你购物车预览中启用或禁用[!DNL Google Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | 商店视图 | 在购物车页面上启用或禁用[!DNL Google Pay]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | 商店视图 | 当设置为`[!UICONTROL Yes]`时，符合条件的[!DNL Google Pay]快速流程可以在工资单后面省略单独的审核页；配送方式显示在Google工资单中。 当设置为`[!UICONTROL No]`时，购物者将转到审核页面以确认配送和总计。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | 商店视图 | 启用或禁用[3D安全身份验证](security.md#3ds)。 选项： [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | 网站 | 启用或禁用调试模式。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | 商店视图 | 定义[!DNL Google Pay]按钮的颜色。 选项： `[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | 商店视图 | 定义[!DNL Google Pay]按钮的类型。 选项： `[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

有关详细信息，请参阅[Google Pay API请求对象选项](https://developers.google.com/pay/api/web/reference/request-objects)文档。

## [!DNL PayPal Payment Buttons]

[!DNL PayPal payment buttons]付款选项可为您的客户提供简单、快速和安全的结账过程。

有关详细信息，请参阅[付款选项](payments-options.md#paypal-payment-buttons)。

配置[!DNL PayPal payment buttons]

您可以在管理员中启用和配置PayPal付款按钮付款选项：

在[!DNL Payment Services] 2.17.0或更高版本中，**[!UICONTROL Skip Review]**&#x200B;控制PayPal Express结帐在购物者离开PayPal付款模式后是否包含商家审核页面。 此审核页面独立于PayPal支付模式。 有关详细信息，请参阅[PayPal Express审核页面](payments-options.md#paypal-express-review-page)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL PayPal payment buttons]_&#x200B;部分。
1. 若要更改结账期间显示的付款方式名称，请编辑&#x200B;_[!UICONTROL Title]_&#x200B;字段。
1. 要[设置付款操作](production.md#set-payment-services-as-payment-method)，请选择&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**[!UICONTROL Authorize and Capture]**。
1. 对于PayPal Express结帐，将&#x200B;**[!UICONTROL Skip Review]**&#x200B;设置为`No`以在购物者下订单之前显示商家审核页面，或设置`Yes`跳过该页面。
1. 要在结账页面上区分付款方法的优先级，请在&#x200B;**[!UICONTROL Sort order]**&#x200B;字段中提供`Numeric Only`值。
1. 要启用/禁用[稍后付费消息](payments-options.md#pay-later-button)，请为&#x200B;**[!UICONTROL Display Pay Later Message]**&#x200B;选择`Yes`/`No`。

   * 如果启用[稍后付费消息](payments-options.md#pay-later-button)，则会显示&#x200B;**[!UICONTROL Configure Messaging]**&#x200B;模式按钮，以便您可以设置&#x200B;**[!UICONTROL PayPal Pay Later messaging]**&#x200B;的样式。

1. 根据需要选择以下选项中的`Yes`，指定在Adobe Commerce中启用PayPal付款按钮的位置：
   * **[!UICONTROL Show buttons on checkout page]**
   * **[!UICONTROL Show buttons at start of checkout]**
   * **[!UICONTROL Show buttons on product detail page]**
   * **[!UICONTROL Show buttons in mini cart preview]**
   * **[!UICONTROL Show buttons on cart page]**
1. 要启用Venmo作为付款选项，请为&#x200B;**[!UICONTROL Venmo Enabled]**&#x200B;选择`Yes`。
1. 要启用信用卡和借记卡作为付款选项（PayPal智能按钮），请为&#x200B;**[!UICONTROL Credit and Debit Card Enabled]**&#x200B;选择`Yes`。
1. 若要启用/禁用[PayPal稍后支付](payments-options.md#pay-later-button)付款选项，请为&#x200B;**[!UICONTROL PayPal Pay Later Enabled]**&#x200B;选择`Yes`/`No`。
1. 要启用调试模式，请为&#x200B;**[!UICONTROL Debug Mode]**&#x200B;选择`Yes` （`No`禁用它）。
1. 要保存更改，请单击&#x200B;**[!UICONTROL Save Config]** 。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Title] | 商店视图 | 在结帐期间，在“付款方式”视图中添加要作为此付款选项的标题显示的文本。 选项：文本字段 |
| [!UICONTROL Payment Action] | 网站 | 指定付款方式的[付款操作](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"}。 选项： [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | 商店视图 | 在[!DNL Payment Services] 2.17.0或更高版本中，控制PayPal Express签出的商家审核页面。 设置为`[!UICONTROL No]`以在PayPal付款模式之后显示页面，或设置为`[!UICONTROL Yes]`以跳过该页面。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]`。 默认值： `[!UICONTROL Yes]`。 |
| [!UICONTROL Display Pay Later Message] | 网站 | 在购物车、产品页面、迷你购物车和结帐流程中启用或禁用PayPal Pay Later消息。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | 商店视图 | 修改PayPal Pay Later消息传递样式。 选项： `[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | 商店视图 | 在签出页面上启用或禁用[!DNL PayPal payment buttons]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | 商店视图 | 在结帐流程开始时启用或禁用[!DNL PayPal payment buttons]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | 商店视图 | 结账页面上指定付款方式的排序顺序。 `Numeric Only`值 |
| [!UICONTROL Show buttons on product detail page] | 商店视图 | 在产品详细信息页面上启用或禁用[!DNL PayPal payment buttons]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | 商店视图 | 在迷你购物车预览中启用或禁用[!DNL PayPal payment buttons]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | 商店视图 | 在购物车页面上启用或禁用[!DNL PayPal payment buttons]。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | 商店视图 | 此选项仅适用于&#x200B;**US**&#x200B;商家和购买者。 启用后，所有Express PayPal付款将尝试在可用时通过PayPal移动应用程序。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | 商店视图 | 此选项仅适用于&#x200B;**US**&#x200B;商家和购买者。 如果设置为&#x200B;**是**，买家电子邮件和电话号码将显示在PayPal付款模式中。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | 商店视图 | 启用或禁用显示付款按钮的Venmo付款选项。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | 商店视图 | 启用或禁用显示付款按钮的信用卡和借记卡选项。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | 商店视图 | 启用或禁用显示付款按钮的PayPal Pay Later付款选项外观。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | 网站 | 启用或禁用调试模式。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## 本地支付方式

本地支付方法(LPM)在现有基于卡选项的基础上，支持特定于地区和本地的支付方法，如银行转账和本地化支付解决方案。 商家可以直接在Commerce配置中启用或禁用可用的LPM。 有关可用方法的详细信息，请参阅[付款选项](payments-options.md#local-payment-methods)。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Local Payment Methods]_&#x200B;部分。
1. 对于&#x200B;**[!UICONTROL Active]**，选择`Yes`以启用LPM，或选择`No`以禁用它们。
1. 对于&#x200B;**[!UICONTROL Title]**，输入在结帐期间显示为付款方式名称的文本。 此标题也会显示在销售订单网格中。
1. 对于&#x200B;**[!UICONTROL Allowed Payment Methods]**，请选择要提供的付款方式。 可用方法取决于买方的账单地址和网站的基本货币。
1. 对于&#x200B;**[!UICONTROL Sort Order]**，请输入数值以确定LPM在可用付款方式列表中的显示位置。
1. 要保存更改，请单击&#x200B;**[!UICONTROL Save Config]**。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Active] | 网站 | 启用或禁用本地付款方法。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | 商店视图 | 在结帐期间和销售订单网格中显示的付款方式名称。 选项： [!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | 网站 | Select要提供的LPM。 方法仅对帐单地址和网站货币与方法要求匹配的客户可见。 选项： `Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | 商店视图 | LPM组在可用支付方式列表中的显示位置。 此设置适用于作为组的所有LPM；单个LPM不能单独排序。 `Numeric Only`值 |

>[!NOTE]
>
>每种本地支付方式(LPM)都有特定的国家/地区和货币要求。 仅当客户的帐单地址国家/地区和网站的基本货币符合这些要求时，才会显示付款方法。 例如，当基础货币为EUR时，Bancontact仅会对具有比利时帐单地址的客户显示。

## 行项目

行项目将详细的订单信息发送到PayPal，包括产品详细信息、数量和价格。 系统默认启用此功能。 有关详细信息，请参阅[行项](line-items.md)。

### 配置选项

| 字段 | 范围 | 描述 |
|---|---|---|
| [!UICONTROL Line Items Enabled] | 网站 | 启用或禁用向PayPal发送行项目和金额细分。 如果您使用第三方扩展添加了[!DNL Payment Services]不支持的自定义费用，请禁用此设置。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## 按钮样式

您还可以配置付款按钮的&#x200B;_[!UICONTROL Button style]_&#x200B;选项：

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。
1. 在左侧面板中，展开&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。
1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。
1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL PayPal Smart Button Styling]_&#x200B;部分。
1. 要设置布局，请选择&#x200B;**[!UICONTROL Layout]**&#x200B;的`Vertical`或`Horizontal`
1. 要设置颜色，请从&#x200B;**[!UICONTROL Color]**&#x200B;中的可用颜色中选择。
1. 要设置形状，请选择&#x200B;**[!UICONTROL Shape]**&#x200B;的`Rectangular`或`Pill`。
1. 若要使用默认高度，请为&#x200B;**[!UICONTROL Use Default Height]**&#x200B;选择`Yes`或`No`。
1. 要设置自定义高度，请为&#x200B;**[!UICONTROL Height]**&#x200B;添加所需的像素高度。
1. 要设置标语，请为&#x200B;**[!UICONTROL Tagline]**&#x200B;选择`Yes`或`No`。
1. 要保存更改，请单击&#x200B;**[!UICONTROL Save Config]** 。
1. 导航到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**，然后单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

### 配置选项

| 字段 | 范围 | 描述 |
|--- |--- |--- |
| [!UICONTROL Layout] | 商店视图 | 定义Paypal付款按钮的布局样式。 选项： `[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]` |
| [!UICONTROL Color] | 商店视图 | 定义Paypal付款按钮的颜色。 选项： [!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]` |
| [!UICONTROL Shape] | 商店视图 | 定义Paypal付款按钮的形状。 选项： `[!UICONTROL Rectangular]` / `[!UICONTROL Pill]` |
| [!UICONTROL Use Default Height] | 商店视图 | 定义PayPal付款按钮是否使用默认高度。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Height] | 商店视图 | 定义PayPal付款按钮的高度。 默认值：无 |
| [!UICONTROL Label] | 商店视图 | 定义显示在PayPal付款按钮中的标签。 选项： `[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]` |
| [!UICONTROL Tagline] | 商店视图 | 启用标语。 选项： `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## 刷新缓存

如果您在&#x200B;_设置_&#x200B;中更改配置，请手动刷新缓存，以便您的存储显示最新的配置。

1. 在&#x200B;_管理员_&#x200B;侧边栏上，转到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Cache Management]**。
1. 单击&#x200B;**[!UICONTROL Flush Cache]**&#x200B;以刷新所有无效缓存。

如果缓存管理表中的任何缓存类型具有`INVALIDATED`状态，则存储区可能不会显示该项目的最新配置。 刷新缓存以更新存储以显示最新配置。

为确保您的存储显示正确的配置，请定期[刷新缓存](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/tools/cache-management)。

## 配置角色

为确保管理员用户可以在Commerce管理员中创建和管理订单，请为用户角色启用[!DNL Payment Services]特定资源。

要了解如何管理角色，请参阅[用户角色](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/user-accounts/permissions-user-roles)。

将资源分配给角色时，必须选择：

* **使用[!DNL Payment Services]**&#x200B;付款 — 此资源可确保当您在Admin中创建订单时，[!DNL Payment Services]信用卡可用作付款方式。 如果选择&#x200B;**操作**&#x200B;父资源，则也会选择此资源。

* **[!DNL Payment Services]** — 此资源包括&#x200B;**仪表板**&#x200B;和&#x200B;**SaaS服务代理**&#x200B;资源，也必须选择这些资源。 他们确保[!DNL Payment Services]出现在&#x200B;_Sales_&#x200B;菜单中。

  ![付款服务资源](assets/roles-payments.png){width="400" zoomable="yes"}


## 卡保险存储

您可以启用一些功能，使您的客户能够将其信用卡信息保存在“我的帐户”中，以便将来购买。

您也可以在“管理员”中使用卡保险存储来完成现有客户的后续订单。

在[信用卡字段设置](#credit-card-fields)中启用或禁用卡保险存储。

有关详细信息，请参阅[信用卡保险存储](vaulting.md)。

## 3DS

3DS可保护客户和商户免受其商店中的欺诈行为之害，并实现对欧盟(EU)标准的遵守。

在[信用卡字段设置](#credit-card-fields)中启用或禁用3DS。

有关详细信息，请参阅安全性[&#128279;](security.md#3ds)中的3DS。

## 使用多个PayPal帐户

在[!UICONTROL Payment Services]中，您可以在网站级别的&#x200B;**one**&#x200B;商家帐户中使用多个PayPal帐户。 例如，如果您在多个国家/地区经营商店（使用不同的[货币](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/site-store/currency/currency)），或者希望将Adobe Commerce用于业务的某些部分而非&#x200B;_所有_，您可以将商家帐户设置为使用多个PayPal帐户。

有关网站、商店和商店视图层次结构的详细信息，请参阅[网站、商店和视图范围](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/setup/websites-stores-views)。

要在&#x200B;**全局** Commerce服务和PayPal登录完成后将&#x200B;**其他PayPal帐户连接到单个网站**，请在&#x200B;**[!UICONTROL Website]**&#x200B;范围中使用&#x200B;**[!UICONTROL Connect different account]**。 查看[为网站连接其他PayPal帐户](#connect-a-different-paypal-account-for-a-website)。

有关通过CLI为多个PayPal帐户配置作用域的详细信息，请参阅[命令行配置](configure-cli.md#configure-scope-via-cli)。
