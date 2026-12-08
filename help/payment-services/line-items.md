---
title: '[!DNL Payment Services]的行项目'
description: 了解[!DNL Payment Services]的行项目以及如何查看商家仪表板中的行项目。
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 0%
---
# [!DNL Payment Services]的行项目

[!DNL Payment Services]的行项目是订单中包含的项目。 这些行项目提供如下信息：

* 产品详细信息
* 数量
* 价格（包括税项、折扣及其他相关信息）

此信息对于客户服务、订单管理和正确计费非常有用。

## 配置行项目

默认情况下，[!DNL Payment Services]启用行项目。 按照以下步骤配置其设置：

1. 在&#x200B;_管理员_&#x200B;侧边栏中，导航到&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**。

1. 转到&#x200B;**[!UICONTROL Sales]**&#x200B;并选择&#x200B;**[!UICONTROL Payment Methods]**。

1. 展开&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;部分。

1. 在&#x200B;_[!UICONTROL Payment Services]_&#x200B;部分中，展开&#x200B;_[!UICONTROL Line Items]_&#x200B;部分。

1. 对于&#x200B;**[!UICONTROL Line Items Enabled]**，选择要启用（默认）的`Yes`或要禁用行项目的`No`。

1. 单击&#x200B;**[!UICONTROL Save Config]**&#x200B;保存更改。

>[!IMPORTANT]
>
> 如果您有第三方扩展，这些扩展会将自定义费用（如手续费）添加到订单中，则可能需要禁用行项目。 [!DNL Payment Services]根据标准Commerce订单组件（项目、税、运费和折扣）计算行项目。 [!DNL Payment Services]无法识别的第三方费用可能会导致行项目总数与订单总数不匹配，这可能会阻止完成签出。

## 查看行项目

要查看行项目，请执行以下操作：

1. 导航到您的[PayPal商家信息板](https://www.paypal.com/merchant/){target=_blank}。

1. 单击&#x200B;**活动** > **所有事务**。

1. Select所需的订单并查看其行项目：

   > 购物者仪表板视图中的行项目示例

   ![行项目视图](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## 行项目属性

通过Adobe Commerce下订单时将生成行项目，并且信息会发送到PayPal，具有以下属性：

| 属性 | 数据类型 | 描述 |
| --- | --- | --- |
| `name` | 字符串！ | 项目名称。 如果由于多个数量或税收舍入发放而项目具有多个行，则所有行的项目名称保持不变，但显示的价格可能会因舍入而略有变化。 |
| `unit_amount` | 对象！ | 每单位的物料价格或费率。 包括以下属性： `currency_code`和`value`。 |
| `tax` | 对象 | 每个单位的物料税。 包括以下属性： `currency_code`和`value`。 |
| `quantity` | 字符串！ | 物料数量。 将是一个整数。 |
| `description` | 字符串 | 详细的物料说明。 |
| `sku` | 字符串 | 物料的库存单位（或SKU）。 |
| `url` | 字符串 | 要购买的项目的`URL`。 对买方可见并在买方体验中使用。 |
| `upc` | 对象 | 物料的通用产品代码（或UPC）。 |
| `category` | 字符串 | 物料类别类型。 |

### `unit_amount`属性

`unit_amount`对象包含以下属性：

| 属性 | 数据类型 | 描述 |
| --- | --- | --- |
| `currency_code` | 字符串！ | 用于标识货币的[三字符ISO-4217货币代码](https://developer.paypal.com/api/codes/currency)。 |
| `value` | 字符串！ | 指示项目的值。 `currency_code`确定所需的小数位数（如果有）。 |

### `tax`属性

`tax`对象包含以下属性：

| 属性 | 数据类型 | 描述 |
| --- | --- | --- |
| `currency_code` | 字符串！ | 用于标识货币的[三字符ISO-4217货币代码](https://developer.paypal.com/api/codes/currency)。 |
| `value` | 字符串！ | 指示项目的值。 取决于每个`currency_code`是否具有所需的小数位数。 |

### `upc`属性

`upc`对象包含以下属性：

| 属性 | 数据类型 | 描述 |
| --- | --- | --- |
| `type` | 字符串！ | upc类型。 |
| `code` | 字符串！ | 物料的UPC产品代码。 |

+++行项目示例

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

有关这些字段及其限制的详细信息，请参阅有关行项目[&#128279;](https://developer.paypal.com/api/orders/v2/definitions/line_item){target=_blank}的PayPal开发人员文档。

## 管理行项目

Adobe Commerce [根据每行](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}的总额计算税额，如果订购了同一物料的多个数量或者在目录中显示含税价格，则可能会导致舍入问题。 在这种情况下，总数量可以拆分为两行，但数量将等于订购的物料总数。

> 贸易商仪表板视图中具有舍入问题的行项目示例

![行项目视图](assets/line-items-example.png){width="600" zoomable="yes"}

+++Adobe Commerce如何计算行项目中的舍入问题

[!DNL Payment Services]的行项目解决了此舍入问题，因此`unit_amount`或`unit_tax`值对应于订单的总金额。 可以将物料拆分为两行以解决此舍入问题：

* 当舍入问题出现在`unit_amount`上时，商家看到此附加行上的价格差异。
* 当舍入问题出现在`unit_tax`上时，单个行项目上不会出现任何差异，因为`tax`未显示在网格中，而是在底部以总计显示。

+++
