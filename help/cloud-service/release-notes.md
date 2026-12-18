---
title: '[!DNL Adobe Commerce as a Cloud Service]发行说明'
description: 了解[!DNL Adobe Commerce as a Cloud Service]中的所有最新功能和改进。
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="仅限SaaS" type="Positive" url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于Adobe Commerce as a Cloud Service和Adobe Commerce Optimizer项目（Adobe管理的SaaS基础架构）。"
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# 发行说明

以下发行说明包含[!DNL Adobe Commerce as a Cloud Service]的更新。

>[!NOTE]
>
>如果您正在本地使用Adobe Commerce或在云基础架构上使用Adobe Commerce，请参阅[Adobe Commerce发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/notes/overview)。

## 管理员UI更改

[!DNL Adobe Commerce as a Cloud Service]管理员的工作方式现在与您已使用的其他Adobe产品一样，具有相同的顶部导航、产品切换器和组织切换器。 只需登录一次，即可在产品和Commerce实例之间无缝切换，而无需分别登录Commerce Cloud Manager和每个实例。 实例切换器和可搜索的Commerce导航可帮助您到达需要加快进展的位置。

每个管理员体验都有自己的URL。 默认情况下，Commerce Cloud Manager中的实例链接使用&#x200B;**[!UICONTROL Admin URL (Unified Shell UI)]**&#x200B;打开新的Commerce Admin体验。 经典UI仍受支持，因此您可以在适应新体验的同时继续使用熟悉的工作流。 要使用经典UI，请打开实例详细信息面板并选择&#x200B;**[!UICONTROL Admin URL (Classic UI)]**。 现有的管理员URL和书签将继续打开经典UI。

在Adobe Unified Experience的[Commerce Admin](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/admin/admin-unified-experience)中了解详情。

## 2027年1月 — 发行说#1 {#latest}

[!BADGE 沙盒]{type=Caution tooltip="列出的项目当前仅在沙盒环境中可用。 Adobe首先在沙盒环境中提供新版本，以便在该版本在生产环境中可用之前提供时间来测试即将进行的更改。"}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

以下项目已于2027年1月5日发布到沙盒环境。

>[!BEGINSHADEBOX]


### 为专用目录视图添加您自己的公钥

新的&#x200B;**[!UICONTROL Public Access Keys]**&#x200B;页面允许您添加自己的公钥并将其分配给目录视图，以便您可以使用在Commerce外部生成和管理的RSA密钥对访问[私有目录视图](https://experienceleague.adobe.com/zh-hans/docs/commerce/optimizer/setup/restricted-access-keys)。<!-- COMOPT-2946 -->

### 允许愿望清单中有缺货的产品

新的&#x200B;**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;设置允许购物者将缺货的产品保存到他们的愿望清单中，而无需在店面的其他位置显示缺货的产品。<!-- ACCS-2409 -->

要启用此设置，请导航到[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options]，并将&#x200B;**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;设置为&#x200B;**是**。

### 从店面取消所选订单项目

新的`cancelOrderItems` GraphQL突变允许登录客户取消他们自己的订单上的选定项目： <!-- ACCS-2447 -->

此变动要求您为商店启用[订单取消](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow)。

### 创建未付发票并记录外部付款

您现在可以创建处于&#x200B;**待定**&#x200B;状态的发票而不捕获付款，然后在从Commerce外部收取付款后记录该付款。<!-- ACCS-2227 -->

* 要创建未付发票，请在`POST /V1/order/:orderId/invoice`请求中将`deferred_payment`设置为`true`。 此设置将覆盖`capture: true`。

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* 收取付款后，发送不带金额的`POST /V1/invoices/:invoiceId/capture`请求。 Commerce记录全额发票金额的付款，并更新发票、订单和付款合计，而无需联系付款提供商。

### 按顺序识别管理员用户

事件订阅现在可以包括进行更改的管理员用户的用户名和电子邮件。 使用`context_admin_user.get_username`和`context_admin_user.get_email`作为[上下文字段](https://developer.adobe.com/commerce/extensibility/events/context-fields)源，例如`observer.sales_order_save_after`和`observer.sales_order_status_history_save_after`订阅中的源。<!-- ACCS-1889 -->

### 通过GraphQL检索订单编辑链

`customer.order_chains` GraphQL查询返回客户的订单编辑链。 链是原始订单，每个订单都从中进行编辑。<!-- ACCS-2226 -->

`OrderChain`包含以下内容：

* `anchor_number`、`order_count`和`order_numbers`标识原始订单并列出链中的订单。
* `items`合并链中每个订单上的行项目，其中包含订购数量、开票数量、发运数量和退款数量。<!-- ACCS-2248 -->
* `current_order_number`和`current_order`返回链中的最新订单，`original_order`返回原始订单，`orders`返回链中的每个订单，最早的先返回。<!-- ACCS-2318 -->
* `totals`返回链中每个订单的总销售额。<!-- ACCS-2226 -->

对于B2B公司用户，`order_chains`和`chain_totals`遵循与`customer.orders`查询相同的公司订单可见性规则。<!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 通过REST保存其他退货原因

`POST /V1/returns`和`PUT /V1/returns/:id` REST端点现在接受并返回返回项`reason_other`。 此字段存储当项的原因为&#x200B;**Other**&#x200B;时用于说明返回的文本。<!-- ACCS-2348 -->

### 将购物者发送到AI代理的正确登录页面

[!DNL Commerce Shopper MCP Server]现在会收到每个商店视图的登录URL，因此AI代理会将购物者发送到其帐户所在的网站的登录页面。 请参阅[配置店面设置](/help/shopper-mcp/authentication.md#storefront-settings)。<!-- AGENTCOM-2780 -->

### 设置复选框和多选束选项的用户定义量

在[!DNL Commerce Admin]中，您现在可以选择在&#x200B;**[!UICONTROL Checkbox]**&#x200B;和&#x200B;**[!UICONTROL Multiple Select]**&#x200B;包选项中选择&#x200B;**[!UICONTROL User Defined]**。 然后，当购物者将捆绑销售添加到购物车并进行`addProductsToCart`GraphQL突变时，可以设置每个选定产品的数量。<!-- ACCS-2500 -->

>[!IMPORTANT]
>
>默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 在管理网格中显示贷项通知单自定义属性

[!DNL Admin UI SDK]应用现在可以使用[贷项通知单自定义属性网格列](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns)在贷项通知单网格中显示贷项通知单自定义属性。<!-- ACCS-2157 -->

筛选这些列需要贷项通知单自定义属性筛选，默认情况下将禁用该功能。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 订阅新闻稿订阅事件

您现在可以订阅`observer.newsletter_subscriber_save_after`事件以接收新闻稿订阅者更改。 事件有效负载包括`subscriber_id`、`store_id`、`customer_id`、`subscriber_email`、`subscriber_status`和`change_status_at`。<!-- ACCS-2186 -->

事件有效负载中的敏感值（如密码和令牌）与云基础架构和内部部署中的[!DNL Adobe Commerce]上的敏感值[掩盖](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads)。

### 切换管理员订单的购物车货币

新的`PUT /V1/carts/:cartId/currency`管理员REST端点将购物车切换为商店允许的其他货币，如管理员&#x200B;**[!UICONTROL Create New Order]**&#x200B;页面上的货币选择器。<!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### 更新订单物料自定义属性

新`POST /V1/orders/items/:itemId/customAttributes` REST端点添加、更新或删除现有订单项的自定义属性。<!-- ACCS-2304 -->

* 在`customAttributes`数组中发送属性。 属性由`attribute_code`匹配，并保留不在请求中的属性。
* 发送空值以删除属性。

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* `ProductReview` GraphQL类型现在包括`product_sku`、`product_name`和`product_url_key`。<!-- ACCS-2291 -->

* 当为商店禁用股票回购或价格警报时，`subscribeProductAlertStock`和`subscribeProductAlertPrice`GraphQL突变现在会返回错误。<!-- ACCS-2450 -->

* 提高了返回许多订单或项目的GraphQL订单查询（如`customer.orders`和`guestOrder`）的性能。<!-- ACCS-2531 -->

* 修复了保存包含特殊字符的网站、商店和商店视图名称时出现的问题。<!-- ACCS-2558 -->

* 现在，当产品未分配给任何网站时，通过REST API将产品添加到购物车会失败。

* 修复了更改商店的根类别时返回错误的问题。<!-- PR #2196 (no ticket) -->

* 修复了保存包含多个选项和选择的捆绑产品失败的问题。<!-- ACCS-2553 -->

* 修复了以下问题：删除可配置产品可能会导致购物车包含隐藏项目以及数量和总数不正确，从而阻止结账。<!-- ACCS-2585, AC-20513 -->

* 改进了删除可转让报价中的产品的功能。<!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 — 发行说#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年12月8日发布到生产环境。

>[!BEGINSHADEBOX]

### 将PDF文件附加到自定义电子邮件

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) REST终结点现在接受可选的`attachments`数组，该数组允许您通过电子邮件发送文件，如返回标签。<!-- ACCS-2224 -->

1. 上载带有[预签名上载端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads)的文件，将`mediaResourceType`设置为`CUSTOM_EMAIL_ATTACHMENT`。
1. 在`attachments`数组中发送上载返回的`key`，并向收件人显示可选的`filename`。

### 取消所选的订单项目

新的[`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) REST终结点取消选定的订单项，而不影响订单的其余部分。<!-- ACCS-2379, ACCS-2380 -->

取消选定项目不会撤消付款或触发整个订单取消Web挂接。

### 识别Webhook中未保存的购物车项目

进程外[总计收集器](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items)和[税务收集](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) webhook现在使用在[Adobe Commerce Webhooks 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes)中添加的购物车行键，因此应用可以在保存购物车项目之前对其进行处理：

* 收集器webhook有效负载的总数（折扣、自定义费用和项目价格）包括每个购物车项目的`line_key`和`parent_line_key`。
* 收税Webhook有效负荷的`oopQuote.items`中的产品线包括匹配购物车项目的`line_key`。<!-- CEXT-7102, ACCS-2275 -->
* 在项目价格和折扣响应中，通过其`line_key`引用未保存的项目。 在`price_updates`条目中使用`line_key`而不是`item_id`，或者在`discount_item_id_array`中使用列表行键。
* 进程外总计收集器webhook有效负载中的购物车项目现在包含`is_virtual`，其中包含未保存的项目。<!-- ACCS-2383 -->

### 将运费标记为不可用

`plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook响应现在可以包含速率的`error_message`。 店面显示带有消息和`available: false`的运营商。 该航空公司的其他费率仍然可用。 若要隐藏费率而不显示消息，请继续使用`remove: true`。<!-- ACCS-2359 -->

### 在线退款处理外付款

当您从发票创建贷项通知单时，进程外付款方法现在可以显示&#x200B;**[!UICONTROL Refund Online]**&#x200B;按钮。 若要为付款方式显示它，请将`{"key": "allow_online_refunds", "value": "true"}`添加到付款方式的`custom_config`。<!-- ACCS-2200 -->

新的同步`plugin.magento.out_of_process_payment_methods.api.refund_request.execute` webhook会在Commerce保存贷项通知单之前，将退款详细信息发送到您的付款应用程序，包括退款是在线还是离线。 您的应用可以拒绝退款，或返回Commerce作为内部注释添加到贷项通知单的`comment`。 请参阅[处理不当的付款退款](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds)。

### 检索比较的产品以创建管理员订单

新[管理员REST端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists)返回客户的比较产品，因此使用[!DNL Admin UI SDK]生成的自定义“创建订单”页面可以将其添加到购物车。

* `GET /V1/customers/:customerId/compare-list/items`返回客户比较列表中的产品。<!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items`返回客户最近比较的产品。<!-- ACCS-2332 -->

现在，`createCompareList`、`addProductsToCompareList`和`assignCompareListToCustomer`GraphQL突变记录的是最近比较过的登录客户的产品，因此这些产品也会出现在管理员创建顺序中。<!-- ACCS-2333 -->

此功能要求您[启用报表](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/general/reports)。 导航到[!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options]并检查以下设置：

* 将&#x200B;**[!UICONTROL Enable Reports]**&#x200B;设置为&#x200B;**[!UICONTROL Yes]**
* 将&#x200B;**[!UICONTROL Enable "Add Product To Compare List" Report]**&#x200B;设置为&#x200B;**[!UICONTROL Yes]**

### 设置单个优惠券的过期日期

使用特定优惠券的购物车价格规则现在可以为每个优惠券代码[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates)设置到期日期。<!-- CCSAAS-5883 -->

要使用优惠券过期日期，请打开购物车价格规则中的&#x200B;**[!UICONTROL Use individual coupon expiration dates]**。 此选项适用于不自动生成优惠券代码的[!UICONTROL Specific Coupon]规则。

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 公司地址REST API现在在`GET`响应中返回`is_default`，并在您创建或更新地址时接受它。<!-- USF-4552 -->

* 现在，`addProductsToRequisitionList`GraphQL突变会在添加产品之前确认申请列表属于客户。<!-- CCSAAS-5854 -->

* 修复了B2B公司REST API在返回成功响应时截断公司名称和街道地址的问题。 公司名称现在最多可支持255个字符。<!-- CCSAAS-5581 -->

* 修复了通过REST API移动类别返回成功，但未将该类别置于正确位置的问题。<!-- ACCS-2203 -->

* 修复了以下问题：地址验证错误（包括地址验证Webhook返回的错误）被替换为通用的“地址无法保存”消息。<!-- CEXT-7068 -->

* 修复了`company.addresses.items.custom_attributes`在GraphQL响应中返回空数组的问题。<!-- USF-4541 -->

* 修复了新创建公司的“默认用户”角色不包含查看公司地址的权限的问题。<!-- USF-4556 -->

* 修复了管理员用户结束卖方辅助购买会话后客户无法登录的问题。<!-- USF-4160 -->

* 修复了后备库存和价格警报电子邮件中的产品链接可能使用错误URL的问题。<!-- ACCS-2347 -->

* 修复了在[!DNL Commerce Admin]中编辑或删除webhook可能失败的问题。<!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 — 发行说#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年12月2日发布到生产环境。

>[!BEGINSHADEBOX]

### 发送自定义电子邮件的副本

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) REST终结点现在接受可选的`ccEmails`和`bccEmails`阵列，以将电子邮件的副本发送给其他收件人。<!-- ACCS-2225 -->

### 通过REST指定库存来源

以下新的管理员REST端点提供[源提名](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination)和可用性功能： <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources`和`PUT /V1/carts/:cartId/nominated-sources`读取并设置为每个购物车项目指定的库存来源。
* `GET /V1/inventory/source-availability`返回存储的每个源的可用性。
* `GET /V1/inventory/stock-availability`返回商店的库存级别可销售数量。

### 重置自定义购物车项目价格

您现在可以从购物车项目中删除[自定义价格](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)，而无需删除并重新添加该项目。 在`PUT /V1/carts/:cartId/items/:itemId`请求中将`reset_custom_price`扩展属性设置为`true`。<!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### 从折扣中排除购物车项目

现在，通过在`POST /V1/carts/:quoteId/items`和`PUT /V1/carts/:cartId/items/:itemId`请求中将`apply_discounts`扩展属性设置为`false`，您可以从购物车价格规则折扣中排除单个购物车项目。<!-- ACCS-2190 -->

### 检索客户愿望清单

以下新的REST端点允许您检索[客户愿望清单](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists)： <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists`返回客户的愿望清单。
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items`返回希望列表中的项目及其保存的产品选项。

### 税自定义费用

出于税收目的，`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` webhook返回的自定义费用现已作为代码为`oope_custom_fee_<fee code>`的项目发送到`plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` webhook。<!-- ACCS-2274 -->

### 在“管理员”中搜索事件和Webhook

[!DNL Commerce Admin]中的&#x200B;**[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List])和&#x200B;**[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List])页面具有重新设计的、可搜索的布局。 您可以按模块、事件或webhook名称搜索，选择项目以在列表旁边的窗格中查看其有效负载架构（字段名称和类型），并将架构复制为JSON。<!-- CEXT-6999 -->

### 在店面注册期间应用公司通讯簿设置

[`createCompany` GraphQL突变](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings)现在接受可选`config`输入，在创建公司时应用公司通讯簿设置（`address_book_enabled`和`custom_shipping_address_enabled`）。<!-- USF-4527 -->

默认禁用此选项。 要启用该功能，请导航到[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General]，并将&#x200B;**[!UICONTROL Allow Company Configuration on Storefront Registration]**&#x200B;设置为&#x200B;**是**。 仅当&#x200B;**[!UICONTROL Allow Company Registration from the Storefront]**&#x200B;设置为&#x200B;**是**&#x200B;时才会显示此字段。

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 可选设置可减少对`collect_taxes` webhook的重复调用。 请联系您的Adobe Commerce客户成功经理以启用它。

* `collect_taxes` webhook有效负载现在包括每个项目的`is_virtual`和动态价格捆绑包的子项目的`parent_code`。<!-- CEXT-7035, CEXT-7049 -->

* 修复了`addProductsToCart` GraphQL突变可能返回新项目的原始价格，而不是webhook返回的项目价格的问题。<!-- CEXT-7019 -->

* 修复了`plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook未删除进程外装运承运人提供的费率的问题。<!-- ACCS-2251 -->

* 修复了在使用自定义属性时，对`observer.rma_save_before` webhook所做的更改无法通过REST保存的问题。<!-- CCSAAS-5728 -->

* 修复了管理员在创建可转让报价后返回404错误的问题。<!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 — 发行说#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年11月18日发布到生产环境。

>[!BEGINSHADEBOX]

### 产品评价

[产品评论](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews)现在可用于[!DNL Adobe Commerce as a Cloud Service]。<!-- ACCS-2277, ACCS-432 -->

默认情况下，产品审阅处于禁用状态。 要启用审阅，请导航到[!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews]，清除[!UICONTROL Use System Value]复选框并将[!UICONTROL Enabled]设置为&#x200B;**是**。

使用[`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) GraphQL查询检索审核，使用[`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review)变异创建审核。

### 自定义属性

此发行版本引入了几个用于处理自定义属性的新REST和GraphQL功能：

* **贷项通知单**
  * `GET /V1/creditmemos` REST终结点现在可以按自定义属性值筛选贷项通知单。 在搜索条件中使用`custom_attributes.<code>`字段名称，如`searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`。<!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

* **订单**
  * 新的`POST /V1/orders/:orderId/customAttributes` REST端点添加或更新现有订单上的自定义属性。<!-- ACCS-2137 -->
* **返回**
  * 除了退货之外，退货授权(RMA)现在还支持退货本身的自定义属性。<!-- CEXT-6925 -->
    * `/V1/returns` REST端点保存并在返回时返回`custom_attributes`。
    * GraphQL `Return`类型包含`custom_attributes`字段。
  * 当返回具有`return_address`自定义属性时，Commerce使用该地址而不是配置的返回地址。 您可以通过`/V1/returns` REST端点或`observer.rma_save_before` webhook设置此属性。<!-- ACCS-2184 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了通过`PUT /V1/system/config` REST端点保存[!DNL AEM Assets]集成设置时未同步产品图像的问题。<!-- ACCS-2282 -->

* 修复了在启用多个库存来源后，免费礼品车价格规则中的礼品SKU选择器未打开的问题。<!-- ACCS-2208 -->

* 修复了从公司的共享目录中删除产品时，B2B购买者无法返回店面中已发运项目的问题。<!-- ACCS-2283, AC-19727 -->

* 修复了客户另外收到一封电子邮件“您已链接到公司”的问题。<!-- ACCS-2292, ACCS-856 -->

* 可协商报价和报价模板现在包括`created_by`个GraphQL字段，其中包括卖方的姓名和买方的姓名。<!-- USF-4511 -->

* 修复了`POST /V1/customers` REST端点返回400错误的问题。<!-- CCSAAS-5786 -->

* 保存客户时，不再重新保存未更改的地址。<!-- CCSAAS-5599 -->

* 修复了关闭[!UICONTROL Manage Stock]的同一产品的同时订单可能会失败的问题。<!-- CCSAAS-5778, ACP2E-5457 -->

* 修复了在您退还全部剩余开票数量时`POST /V1/invoice/:invoiceId/refund` REST端点返回错误的问题。<!-- CCSAAS-5794, AC-16056 -->

* 改进了`GET /V1/products` REST端点的性能。<!-- CCSAAS-4664 -->

* 产品CSV导入现在支持不以文件扩展名结尾的图像URL。<!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 — 发行说#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年11月10日发布到生产环境。

>[!BEGINSHADEBOX]

### 将产品添加到购物车时应用自定义属性

通过在`CartItemInput.custom_attributes`字段中指定键/值对数组，您现在可以将自定义属性应用于具有[`addProductsToCart`突变](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products)的购物车项目。<!-- ACCS-1980 -->

### 更改退货物料属性

新`observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)允许您在保存返回之前读取返回及其项，然后修改属性值。<!-- ACCS-2062 -->

* 有效负载包括保存创建或编辑项时的返回项，例如，在[!DNL Commerce Admin]中通过REST或通过`requestReturn` GraphQL突变创建返回项时。
* webhook在保存返回时运行。 如果所需的webhook失败，则不会保存返回。

### 从装运中排除物料

新`plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)允许您从新装运中排除订单项目，如第三方履行的项目。<!-- ACCS-2088 -->

### 包括配送地址

通过`POST /V1/orders`和`PUT /V1/orders/create` REST端点创建的新非虚拟订单现在需要[送货地址](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders)。 没有配送地址的请求会返回HTTP 400错误。 此更改可防止没有发运信息的订单导致订单电子邮件失败。<!-- CCSAAS-5351 -->

要创建没有发运地址的订单，请执行以下操作：

* 当订单仅包含数字产品时，将`is_virtual`设置为`1`。
* 使用`PUT /V1/carts/:cartId/order`端点从购物车下订单。

### 检索[!DNL AEM Assets]类别图像

`CategoryInterface`和`CategoryTree` GraphQL类型现在包含一个[`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images)字段，该字段返回从[!DNL AEM Assets]分配的类别图像。<!-- ACCS-2180 -->

### 检索客户商店贷方余额

新的[`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) REST终结点返回客户的商店贷方余额。 此端点需要[!UICONTROL Manage Store Credit Balances]权限。<!-- CCSAAS-5274 -->

### 检索发票项目行总计

[`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) GraphQL类型现在包含一个`row_total`字段，该字段返回了发票项的已存储行小计。<!-- USF-4460 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了在GraphQL产品查询中返回[!DNL AEM Assets]产品图像时没有图像角色的问题。 若要还原在此修复之前导出的产品的图像角色，请[重新同步产品数据馈送](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)。<!-- ACCS-2180 -->

* 修复了当订单项还具有自定义选项时，GraphQL订单响应中的`selected_options`缺少可配置产品选项（如颜色或大小）的问题。<!-- CCSAAS-5722 -->

* 修复了在禁用公司的网站上，公司通讯簿规则应用于公司用户的问题。<!-- ACCS-2138 -->

* 修复了在使用修改的配送地址编辑订单时，`POST /V1/orders/:orderId/edit/start` REST端点返回404错误的问题。<!-- ACCS-2220 -->

* 修复了在发送带有空值的可选返回项自定义特性时`requestReturn` GraphQL突变失败的问题。<!-- CCSAAS-5628 -->

* 修复了在执行[!UICONTROL Update attributes]批量操作后删除产品时库存处理可能停止的问题。<!-- CCSAAS-5713 -->

* 修复了放弃的购物车提醒电子邮件可以发送其他提醒电子邮件的问题。<!-- CCSAAS-5707 -->

* 修复了未发送价格和补货通知电子邮件的问题。<!-- ACCS-2268 -->

* 修复了`plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` webhook可能忽略`custom_attributes`的问题。<!-- CEXT-6870, CEXT-6959 -->

* 修复了在使用进程外总计收集器时，`addProductsToCart` GraphQL突变可能返回错误的问题。<!-- ACCS-2263, CEXT-6986 -->

* 修复了在从购物车中删除可配置产品后，GraphQL购物车查询和变动可能返回错误的问题。<!-- CCSAAS-5721 -->

* 修复了保存或检索具有许多已保存地址的客户时可能会超时的问题。<!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 发行说#3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年10月28日发布到生产环境。

>[!BEGINSHADEBOX]

### 添加自定义变量以订购评论电子邮件

`observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)现已可用。 在呈现电子邮件之前，使用它在订单评论电子邮件中添加或更改模板变量。<!-- ACCS-2087 -->

### 商店贷方退款

[`POST /V1/creditmemo/refund` REST终结点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit)现在接受一个可选的`extension_attributes.refund_to_store_credit_amount`字段，该字段将全部或部分贷项通知单退款给客户的商店贷项。<!-- ACCS-2068 -->

两个[新管理员角色权限](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources)控制存储点数的访问权限： <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### 发送事务性电子邮件

您现在可以在[!DNL Adobe I/O Events]中订阅以下事件，并使用[!DNL App Builder]从第三方电子邮件平台发送事务性电子邮件： <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` — 向客户发送了公司工作分配电子邮件。 有效负载包括公司和客户详细信息。
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` — 订单已标记为准备好进行店内提货。
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` — 采购订单被拒绝。

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了新订单、发票和装运在[!DNL Commerce Admin]销售网格中可能需要更长的时间才能显示的问题。<!-- ACCS-2122 -->

* 修复了保存产品时可能会将其相关产品的可销售数量设置为0的问题。<!-- ACCS-2139 -->

* 修复了以下问题：在没有相应的类别权限的情况下，可以通过GraphQL将没有类别分配的产品添加到购物车。<!-- CCSAAS-5560 -->

* 修复了移动类别可能会创建重复类别的问题。<!-- MDEE-1473 -->

* 修复了`/V1/products/external-media` REST端点失败的问题。<!-- ACCS-1776 -->

* 修复了`credit_comment`字段不为空时，`PUT /V1/companyCredits/:id` REST端点返回400错误的问题。 现已保存注释。<!-- ACCS-2141 -->

* PHP弃用、通知和警告不再导致请求失败。 将记录这些消息，并完成请求。<!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 发行说#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年10月20日发布到生产环境。

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### 管理自定义国家/地区区域

新的[REST API端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions)允许集成管理默认区域数据未涵盖的国家/地区的自定义区域，例如州或省。

无法更改或删除默认（系统）区域。 这些端点需要[!UICONTROL Manage Country Regions]权限。<!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` — 列出并搜索国家/地区的区域。
* `POST /V1/directory/countries/:countryId/regions` — 在单个请求中创建最多500个自定义区域。 如果有任何区域验证失败，则不会创建任何区域。
* `PUT /V1/directory/countries/:countryId/regions/:regionId` — 更新自定义区域。
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` — 删除自定义区域。

### 订阅客户地址事件

集成现在可以通过[!DNL Adobe I/O Events]订阅以下事件，以同步对已注册客户通讯簿所做的更改。 来宾签出地址不会触发这些事件。<!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` — 已删除客户地址。
* `observer.customer_address_save_commit_after` — 已创建或更新客户地址。

### 验证已上载和导入的文件

现在，您可以在请求预签名上传URL时提供可选的SHA-256校验和。 上传文件时，在`x-amz-checksum-sha256`标头中发送相同的值。<!-- ACCS-1464 -->

* GraphQL — 指定`checksum_sha256`字段作为[`initiateUpload`突变](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation)的输入。
* REST — 将新的[`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum)终结点与`checksumSha256`字段一起使用。

### 查看订单编辑链中的订单合计

`Customer` GraphQL类型现在包含一个`chain_totals(filter: CustomerChainTotalsFilterInput)`字段，该字段在订单编辑链中跨每个订单返回汇总合计。 在带有`original_number`的链中按任意订单编号进行筛选。 仅支持`eq`条件。 此字段使用与`original_number`订单过滤器相同的功能标志，默认情况下该过滤器处于禁用状态。<!-- ACCS-1443 -->

[!DNL Commerce Admin]还可以在[!UICONTROL Order Chains]网格([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains])的订单编辑链中以及在订单链详细信息视图的[!UICONTROL Order Chain Totals]摘要中显示合并的总计。

要启用这些字段，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 检查库存级别的可用性

新的[`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) GraphQL查询返回最多100个SKU的库存级别可用性。<!-- ACCS-2079 -->

>[!IMPORTANT]
>
>此版本包括对[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability) GraphQL查询的更改。
>
>* `is_saleable`和`backorder_message`字段已从`sourceAvailability`中删除。 改为从`stockAvailability`查询中请求它们。

### 产品信息源库存和数量

产品馈送现在通过`ac_inventory`自定义产品属性以及通过`ac_tax_class`和`ac_attribute_set`自定义产品属性设置的税类和属性导出库存和购物车数量设置。<!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

由于这些外部端点已更改，因此您需要[手动](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)重新同步数据馈送。


### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了当[!DNL AEM Assets]是可视化图表所有者时，GraphQL中未返回类别图像的问题。<!-- ACCS-1943 -->

* 修复了在使用[!DNL AEM Assets]时创建类别可能返回错误的问题。<!-- CCSAAS-5562 -->

* 修复了礼品注册共享电子邮件无法发送的问题。<!-- CCSAAS-5312 -->

* 修复了在请求运输税标题时，`placeOrder` GraphQL突变可能返回错误的问题。<!-- CCSAAS-5569 -->

* 修复了当属性选项具有已删除商店的标签或没有标签时，产品馈送同步可能会停止的问题。<!-- ACCS-2097 -->

* 修复了在付款授权后，从通过`PUT /V1/carts/:cartId/order`创建的购物车下订单可能失败的问题。<!-- ACCS-2091, PAY-6857 -->

* 修复了在[!DNL Commerce Admin]中从客户的购物车创建订单可能会更改付款授权总数并从客户的店面购物车中删除地址的问题。<!-- ACCS-2100 -->

* 现在，从同一购物车中下订单时通过REST API应用或删除送货折扣会返回可重试错误。<!-- ACCS-2077 -->

* 在添加、更新或删除产品链接时，产品保存事件（`observer.catalog_product_save_commit_after`和`observer.catalog_product_save_after`）现在包括当前相关的产品、追加销售和交叉销售产品。<!-- ACCS-2049 -->

* `/V1/returns` REST端点现在保存并返回自定义属性。<!-- CCSAAS-5588 -->

* 修复了在`CartAddressInput` GraphQL输入中需要`telephone`字段的问题，该问题可能会阻止在结账时显示配送方式。<!-- ACCS-1944 -->

* 修复了使用默认时区而不是网站时区导出具有日期范围的特殊价格的问题。<!-- ACCS-2101 -->

* 修复了通过GraphQL下单的订单的运输成本和税费无法正确交互的问题。<!-- ACCS-1995 -->

* 修复了在网站范围内启用[!UICONTROL Company]和[!UICONTROL Shared Catalog]失败的问题。<!-- ACCS-1999 -->

* 修复了当子产品的可配置属性具有空值时，某些可配置产品停止同步到目录的问题。<!-- ACCS-2107 -->

* 修复了在未设置项目的条件、解决方法或原因时，可能会发送[!UICONTROL New Return]封电子邮件，但不列出返回项目的问题。<!-- CCSAAS-5585 -->

* 修复了无法为具有无输入类型的类别属性的存储加载[!DNL Commerce Admin]中的[!UICONTROL Catalog] > [!UICONTROL Categories]页面的问题。<!-- CCSAAS-5582 -->

* 修复了无法在[!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]中打开[!UICONTROL Global]范围的问题。<!-- CCSAAS-5583 -->

* 修复了无权编辑产品价格或状态的管理员用户无法打开[!UICONTROL Add Product]页面的问题。<!-- CCSAAS-5584 -->

* 修复了在多商店模式下打开税率表单失败的问题。<!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 — 发行说#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年10月7日发布到生产环境。

>[!BEGINSHADEBOX]

### 在运费webhook中访问公司详细信息

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook有效负载现在包括购物车的`company_id`和公司自定义属性，因此[!DNL App Builder]配送集成可以确定资格，例如免费配送，而无需调用[!DNL Commerce]。 映射webhook的[!UICONTROL Hook Fields]配置中的`rateRequest.company`字段。<!-- CCSAAS-5485 -->

### 在REST中管理目录价格规则

新的[REST API端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules)允许集成以编程方式管理和搜索[目录价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)。<!-- ACCS-1621 -->

以下端点受`Magento_CatalogRule::promo_catalog`权限保护，该权限还保护“管理目录价格规则”屏幕。 使用此端点需要管理员或集成级别的访问权限。

* `GET /V1/catalogPriceRules/metadata` — 发现允许的折扣操作和条件属性及其运算符和值源。
* `GET /V1/catalogPriceRules/search` — 使用标准searchCriteria（筛选器、排序、分页）列出和搜索规则。
* `GET /V1/catalogPriceRules/:ruleId` — 获取一个规则，包括其完整条件树。
* `POST /V1/catalogPriceRules` — 创建规则。
* `PUT /V1/catalogPriceRules/:ruleId` — 更新规则。 仅发送要更改的字段。
* `DELETE /V1/catalogPriceRules/:ruleId` — 删除规则。

### 使用reCAPTCHA保护预签名上传

您现在可以要求对[`initiateUpload` GraphQL突变](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload)进行[!DNL Google reCAPTCHA]验证以保护预签名文件上载。 要在[!DNL Admin]中启用此设置，请导航到&#x200B;[!UICONTROL **存储区**] > [!UICONTROL **配置**] > [!UICONTROL **安全性**] > [!UICONTROL **Google reCAPTCHA存储区**]&#x200B;中的&#x200B;[!UICONTROL **启用预签名上传**]。<!-- CCSAAS-5490 -->

### 使用REST创建退货的自定义属性

`/V1/returns` REST API端点接受返回项(RMA)的自定义属性，因此后端集成（如订单管理系统）可以同步返回字段，而无需使用店面GraphQL API。

使用`/V1/media/initiate-upload`和`finish-upload`流中的键设置文件和图像属性值。<!-- CCSAAS-5502 -->

### 限制来宾公司注册

通过新的配置选项，您可以防止未经身份验证的来宾客户通过`createCompany` GraphQL突变从店面注册公司。

此选项在[!DNL Commerce Admin]中不可用。 要启用它，请使用[`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API终结点将`btob/company/restrict_guest_company_registration`配置标志设置为`1`：

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

启用后，[!DNL Commerce]将同时阻止`createCompany`突变和`isCompanyEmailAvailable`查询中的来宾调用方。<!-- ACCS-1823 -->

### 通过GraphQL审核订单

`CustomerOrdersFilterInput` GraphQL输入对象现在支持`original_number`字段，该字段允许您过滤订单编辑链中的任何订单编号。 响应将原始订单以及从后续编辑创建的所有订单作为单个链返回，与REST中的`order_original_id`过滤器匹配。<!-- ACCS-1442 -->

要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 按日期和时间计划目录价格规则

您现在可以将[目录价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)的开始时间或结束时间设置为[!DNL Commerce Admin]。<!-- ACCS-1762 -->

### 通过管理员REST API应用自定义配送折扣

对于不符合购物车价格规则的情况，您现在可以通过管理员REST API将任意[配送折扣](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts)应用于购物车。

使用`POST /V1/carts/:cartId/shipping-discount`设置折扣。 使用此端点需要管理员或集成级别的访问权限。<!-- ACCS-1156 -->

### 按自定义价格添加购物车项目

您现在可以通过将`custom_price`扩展属性添加到标准添加或更新购物车项目REST端点（`POST /V1/carts/:cartId/items`和`PUT /V1/carts/:cartId/items/:itemId`）来设置购物车项目[&#128279;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)的自定义价格。 您必须提供管理员或集成令牌以设置自定义价格。 以负价格或不受支持的产品类型（例如具有动态定价的捆绑产品）发送的请求会被拒绝。<!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

`GET /V1/carts/:cartId`和`GET /V1/carts/:cartId/items`端点也返回`custom_price`值。

### 将管理员创建的购物车与店面购物车隔离

默认禁用的选择加入功能将管理员和集成可以通过REST API创建的购物车与客户的活动店面购物车隔离。 启用后，`POST /V1/customers/:customerId/carts`将始终创建新的非活动购物车，管理员和集成呼叫者可以通过购物车REST端点管理该购物车，而无需更改购物者的店面购物车。<!-- ACCS-1153 -->

要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

### 通过第三方平台发送事务性电子邮件

新事件允许您通过[!DNL App Builder]从第三方电子邮件平台（如[!DNL Salesforce Marketing Cloud]）发送事务性电子邮件。 通过[!DNL Adobe I/O Events]订阅以下事件： <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` — 已保存商店贷方余额。 添加`notify_by_email`等于`1`的订阅规则，以接收每个商店信用通知电子邮件中的一个事件。
* `observer.giftcard_item_email_send_after` — 为订单项目发送了礼品卡电子邮件。 有效负荷包含物料的所有礼品卡代码。
* `plugin.customer.api.account_management.activate` — 客户确认其帐户。
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` — 可协商的报价被拒绝。

### 批量API限制

[批量API](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints)现在强制实施每个请求的最大实体数。 超出限制的请求将返回错误。 [配置引用](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/general/bulk-api)中的不可配置[!UICONTROL Maximum Entities Per Bulk Request]字段显示限制。 有关详细信息，请参阅[API安全性](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints)。<!-- ACCS-703 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 创建或编辑webhook时，[!DNL Commerce Admin]现在显示警告，其中包含Adobe I/O Runtime `X-OW-EXTRA-LOGGING`标头设置为`on`。 标头用于调试，不建议在生产环境中使用。<!-- CCSAAS-5486 -->

* 现在，通过预签名的S3上传URL上传的文件会进行额外的恶意软件扫描。<!-- ACCS-1463 -->

* 修复了产品的可销售数量可能报告不足，从而错误地阻止添加到购物车、REST和GraphQL库存检查的问题。<!-- ACCS-1908 -->

* 修复了[!DNL Commerce Admin]客户网格为属于公司的B2B客户显示重复行的问题。<!-- ACCS-1143 -->

* 修复了保存[!DNL AEM Assets]集成配置时未注册租户的问题。<!-- ACAP-1317 -->

* 修复了特殊价格可能超过其过期日期的问题。<!-- CCSAAS-5499 -->

* 修复了无法为挂起的返回加载[!UICONTROL Return Items]网格的问题。<!-- CCSAAS-5514 -->

* 修复了在购物车包含缺货商品时，请求购物车价格或总数可能返回错误的问题。<!-- CEXT-6776 -->

* 解决了在尝试查找缺失的SKU时，清单使用者可能压倒消息队列的问题。<!-- ACCS-1976 -->

* `customerDownloadableProducts` GraphQL查询现在返回使用外部URL配置的可下载产品的文件元数据，因此店面可以确定文件类型以及打开还是下载资源。<!-- ACCS-1735 -->

* `sourceAvailability` GraphQL查询现在应用B2B共享目录和类别权限，因此购物者仅会收到他们有权查看的产品的每个源库存。<!-- ACCS-1888 -->

* 修复了以下问题：客户无法从欢迎电子邮件链接设置密码，并且新创建的客户未显示在[!DNL Commerce Admin]客户网格中。<!-- ACCS-1979 -->

* 修复了通过订单编辑REST API编辑的订单可能会保存价格不正确的项目的问题。<!-- ACCS-1982 -->

* 修复了从公司共享目录中删除的产品在店面中仍然可见并从购物车中静默删除的问题。<!-- CCSAAS-5544 -->

* 修复了类别中被客户组拒绝的共享目录产品显示在店面上，但无法添加到购物车的问题。 类别拒绝权限现在优先于共享目录成员资格。<!-- CCSAAS-5549 -->

* 修复了通过GraphQL下订单时，当运输税项目没有标题时可能返回错误的问题。<!-- CCSAAS-5552 -->

* 修复了`GET /V1/customers/:customerId/companyRoles` REST端点返回公司管理员空权限的问题。<!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 — 发行说#2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年9月22日添加到生产环境。

>[!BEGINSHADEBOX]

### 附加文件和图像以返回请求

通过店面[`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) GraphQL突变提交退货请求时，客户现在可以上传文件和图像。 使用[`initiateUpload`突变](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation)上载文件，然后将返回的键分配给返回项自定义属性。<!-- CCSAAS-5410 -->

### 控制库存来源外观

现在，每个库存源都包含一个&#x200B;[!UICONTROL **在店面中可见**]&#x200B;切换开关，该切换开关位于[!DNL Commerce Admin] （[!UICONTROL **商店**] > [!UICONTROL **库存**] > [!UICONTROL **源**]）中的[源编辑页面](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/inventory/sources/sources-add)。 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查询仅返回您标记为可见的源的库存信息。 默认情况下，源处于隐藏状态。<!-- ACCS-1645 -->

### 指导多源发运

当订单包含指派给不同库存来源的项目时，[!DNL Commerce Admin] [!UICONTROL **Source选择**]&#x200B;页面现在会自动引导您为每个项目选择合适的来源。<!-- ACCS-1832 -->

### 查询店面的源可用性详细信息

[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查询现在返回店面的其他信息：

* 每个源都包含其`name`和`is_pickup_location_active`标志，因此店面可以显示源名称并识别有效的店内提货位置。<!-- ACCS-1614 -->

* `SourceAvailability`类型现在包含`is_saleable`和`backorder_message`字段，因此店面可以基于真实的可销售性而不是物理库存启动[!UICONTROL Add to Cart]。<!-- ACCS-1858 -->

### 检索客户权限

新的[!DNL Commerce] REST端点(`GET /V1/customers/:customerId/companyRoles`)返回分配给客户的所有公司角色和权限。 GraphQL `CompanyBasicInfo`类型现在还包括`role_id`、`role_name`和权限数据，因此，集成可以在单个请求中检索跨所有关联帐户的用户公司角色分配。<!-- ACCS-1617 -->

### 订阅发票保存webhook

`observer.sales_order_invoice_save_after` webhook允许您在保存发票后运行逻辑。<!-- CEXT-6706 -->

### 查看指定的源信息

当订单包含具有指定库存来源的项目时，[!DNL Commerce Admin]现在会在订单视图页面和装运来源选择屏幕中标记这些项目，以便商家可以履行来自正确来源的订单。<!-- ACCS-941 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 优化了购物车和结账层的价格加载，以防止大量共享目录出现问题。<!-- ACCS-1150 -->

* 修复了未遵循文件属性更改的问题。<!-- CCSAAS-5395 -->

* 修复了产品覆盖数据可能不一致的问题。<!-- ACCS-1844 -->

* 修复了并发的REST API请求可能会间歇性地导致401错误的问题。<!-- CCSAAS-5417 -->

* 修复了在未设置明确时间时，购物车价格规则的开始或结束日期可能会意外运行的问题。<!-- ACCS-1856 -->

* 修复了购物车价格规则接受不存在的开始日期或结束日期的问题。<!-- ACCS-1902 -->

* 修复了阻止保存[!UICONTROL Catalog]配置的问题。<!-- CCSAAS-5436 -->

* 修复了对导入API (`POST /V1/import/json`)发出并发请求时可能发生的问题。<!-- ACCS-1053 -->

* 修复了可销售数量可能会过度报告具有指定库存来源的产品可用性的问题。<!-- ACCS-1103 -->

* 修复了订单评论API (`POST /V1/orders/{id}/comments`)不区分大小写的问题。<!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 — 发行说#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年9月8日发布到生产环境。

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service已更新至2.4.9

[!DNL Adobe Commerce as a Cloud Service]现在包含来自[!DNL Adobe Commerce]版本2.4.9的所有更改。

有关详细信息，请参阅[Adobe Commerce 2.4.9发行说明](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/release/notes/adobe-commerce/2-4-9)。

### 通过REST API同步沙盒和生产配置

新的[`GET`和`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API端点允许集成读取和更新Commerce系统配置值，包括：

* 存储信息
* 运费和税费设置
* 付款方式设置
* B2B和公司设置

这些端点允许管理员以编程方式跨环境同步配置，而不是手动重新配置[!DNL Commerce Admin]。 在沙盒环境中运行`GET /V1/system/config`，然后使用以前检索到的沙盒配置运行`PUT /V1/system/config`，允许您将配置更改从沙盒同步到生产。<!-- ACCS-607, CCSAAS-5346 -->

### 通过GraphQL查询库存可用性

新的[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL查询返回一个或多个SKU的每个源库存可用性，因此产品和类别页面等店面可以显示每个库存源的准确库存信息。

[启用&#x200B;**每个Source的可用性**](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/inventory/configuration/global-options)。<!-- ACCS-933 -->

### 通过GraphQL读取永久愿望清单和帐户共享设置

[`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) GraphQL查询现在返回`persistent_enabled`、`persistent_shopping_cart`、`persistent_options_wishlist`和`share_customer_accounts_scope`配置值，因此店面无需联系支持人员即可访问商户永久购物车和愿望清单设置。<!-- USF-4051 -->

### 按产品、SKU或订单ID搜索客户订单

[`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) GraphQL输入现在支持与订单编号、项目SKU或项目名称匹配的可选`search`字段，以及您提供的任何其他过滤器。<!-- USF-4290 -->

### 通过API更新和删除自定义电子邮件模板

新的`PUT`和`DELETE` [自定义电子邮件](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)模板端点允许集成更新和删除自定义电子邮件模板。<!-- CCSAAS-5091 -->

### 通过REST API查看产品选项组和标识符

`GET /V1/products/:sku/options` REST调用现在为每个选项返回`group`和`option_uids`字段，这些字段与GraphQL中已有的标识符匹配。<!-- ACCS-1370 -->

### 新建共享目录事件

以下共享目录事件现在可以使用[!DNL Adobe I/O Events]订阅：<!-- ACCS-1532 -->

* 类别分配(`observer.shared_catalog_assign_categories`)
* 类别取消分配(`observer.shared_catalog_unassign_categories`)
* 公司分配(`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* 公司取消分配(`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* 公司取消分配 — 全部(`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* 共享目录保存(`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* 共享目录删除(`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### 跨采购订单、报价和退货使用公司地址

公司通讯簿现在与其他B2B工作流集成。 使用共享通讯簿的公司可以在以下各项中查看一致的公司范围地址：

* 采购订单
* 即时购买
* 礼品注册表
* 重新排序
* 退货和RMA
* 发票
* 装运
* 贷项通知单
* 可协商的引号
* 报价模板

有关详细信息，包括GraphQL突变和REST端点，请参阅[店面兼容性B2B包更改日志](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20)。

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### 在[!DNL AEM Assets]中隐藏商店视图中的图像

[!DNL AEM Assets]集成现在支持`hiddenStoreViews`参数，因此导入的图像可在特定存储视图上将作用域设置为隐藏。 这使您能够向不同的区域或人口统计店面显示不同的产品图像。<!-- ACAP-1308 -->

### 在网站范围载入PayPal帐户

商家现在可以直接从[!DNL Commerce Admin]自助服务在网站范围载入其他PayPal帐户。 Payment Services主页现在包括&#x200B;**为网站连接其他PayPal帐户**&#x200B;按钮，该按钮将重定向到付款方法的管理员配置页面。 有关详细信息，请参阅[为网站连接其他PayPal帐户](https://experienceleague.adobe.com/zh-hans/docs/commerce/payment-services/configure/connect-website-account)。<!-- PAY-6961 -->

### 免费礼品车价格规则

[**免费赠品**&#x200B;购物车价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift)现在可在[!DNL Commerce Admin]中用于店面。
<!-- AC-17678 -->

此规则允许您在满足规则条件时将免费礼品添加到购物车。 当规则需要选择时，购物者可以使用新的[`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift) GraphQL突变选择礼品SKU，该突变支持可配置和捆绑礼品产品。

### 按日期和时间计划购物车价格规则

您现在可以设置希望[购物车价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information)在[!DNL Commerce Admin]中开始或结束的时间。 购物车价格规则网格显示计划时间，并且REST API遵循在`from_date`和`to_date`上提交的时间，而不是将规则设置为午夜。<!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### 在订单历史记录中记录订单编辑

>[!IMPORTANT]
>
>默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

编辑订单后，Commerce现在可以向新订单的历史记录添加易于用户识别的注释，该注释概述了相对于所替换订单的更改情况。<!-- ACCS-1157 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了使用注册客户的电子邮件下访客订单时可能发生的问题。<!-- CCSAAS-5313 -->

* 修复了重复的数据导出运行可能会导致资源问题的问题。<!-- CCSAAS-5275 -->

* 修复了[!DNL AEM Assets]集成中GraphQL媒体集标签的回退问题。<!-- ACAP-1308 -->

* 修复了[!DNL PayPal]个SDK参数可能影响签出渲染的问题。<!-- PAY-6961 -->

* 修复了在结账时可能出现不支持的[!DNL Payment Services]付款方法的问题。<!-- PAY-6976 -->

* 修复了以下问题：具有数组值字段的事件负载（例如共享目录类别和公司分配事件）可能包含空对象，而不是预期数据。<!-- CEXT-6554 -->

* 修复了配置多个可搜索的客户或客户地址属性可能会导致显示错误的问题。 现在，当您达到限制时，客户网格会通知您。<!-- CCSAAS-5303 -->

* 修复了类别数据导出信息源中的类别图像URL损坏的问题。<!-- ACCS-1571 -->

* 修复了同时在不同共享目录间分配或取消分配产品时可能间歇性失败的问题。<!-- CCSAAS-5287 -->

* 将&#x200B;**Use in Search Options**&#x200B;设置为“否”，可保持该属性作为网格列可见，但不会计入16列限制。<!-- CCSAAS-5370 -->

* 解决了可能影响管理员导航的问题。<!-- CCSAAS-5232 -->

* 修复了空购物车可能报告非零总数的问题。<!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## 2026年8月 — 发行说#1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年8月12日发布到生产环境。

>[!BEGINSHADEBOX]

### 订阅发票付款事件

在记录发票付款时发出新的`observer.sales_order_invoice_pay`事件，因此集成可以订阅该事件，而不是轮询发票状态更改。<!-- CEXT-5983 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了通过GraphQL获取客户分配的公司的速度可能较慢的问题。<!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## 2026年7月

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下项目自2026年7月28日起可在生产环境中使用。

>[!BEGINSHADEBOX]

### 使用REST编辑订单

>[!IMPORTANT]
>
>默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

新[REST API端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)复制了[!DNL Commerce Admin] [!UICONTROL **编辑顺序**]&#x200B;功能，该功能允许集成以编程方式编辑顺序：

| 方法 | 端点 | 描述 |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | 将订单复制到新的可编辑购物车中并返回购物车ID。 |
| `POST` | `/V1/orders/{orderId}/edit/submit` | 将修改后的购物车作为新订单提交并取消原始订单。 |

调用`edit/start`后，使用标准购物车REST端点修改返回的购物车，然后调用`edit/submit`。 新订单会继承原始订单的付款方式，除非您通过购物车改写原始订单，并且新订单会创建为已取消原始订单的链接替代订单。 两个端点都需要`Magento_Sales::actions_edit` ACL资源。<!-- ACCS-1284 -->

### 按公司筛选订单和发票

`GET /V1/orders`和`GET /V1/invoices` REST API端点现在支持按`company_id`和`company_name`进行筛选，从而使B2B集成能够在单个请求中检索特定公司的订单或发票。<!-- ACCS-1111, CCSAAS-5076 -->

### 每个文件导入更多优惠券代码

通过联系您的Adobe Commerce客户成功经理或创建支持票证，可以调整每文件批量优惠券导入上限。<!-- CCSAAS-5176 -->

### 通过API管理自定义电子邮件模板

以下新的REST API端点允许集成列出、检索和创建[自定义电子邮件模板](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)：

| 方法 | 端点 | 描述 |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | 列出您的自定义电子邮件模板，并返回每个模板的ID、代码、主题和类型。 |
| `GET` | `/V1/custom-email/templates/{id}` | 检索单个模板，包括其正文和样式。 |
| `POST` | `/V1/custom-email/templates` | 创建自定义电子邮件模板并返回其服务器分配的ID。 |

将返回的模板ID与`POST /V1/custom-email/send`端点一起使用，而不是手动查找该ID。

所有`custom-email`端点都需要访问`Marketing > Communications > Email template` [角色资源](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources)。<!-- CCSAAS-5089, CCSAAS-5090 -->

### 通过REST API管理整个订单序列

>[!IMPORTANT]
>
>此功能属于实验性质，必须通过联系您的Adobe Commerce客户成功经理或创建支持票证来启用。

新的[`orderChain` REST API端点](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)允许集成使用其ID修改订单，并自动解析已编辑订单的完整链：

| 方法 | 端点 | 描述 |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | 为订单创建发票，并在订单链中解析要开票的项目。 |
| `POST` | `/V1/orderChain/{id}/cancel` | 取消链中的当前订单。 |
| `POST` | `/V1/orderChain/{id}/hold` | 暂停订单。 |
| `POST` | `/V1/orderChain/{id}/unhold` | 删除订单中的暂挂。 |
| `POST` | `/V1/orderChain/{id}/emails` | 发送订单电子邮件通知。 |
| `POST` | `/V1/orderChain/{id}/comments` | 向订单添加注释。 |
| `GET` | `/V1/orderChain/{id}/comments` | 检索订单注释。 |
| `GET` | `/V1/orderChain/{id}/statuses` | 检索当前订单状态。 |

支持对发票、装运、贷项通知单和退货进行筛选的`GET`端点现在支持`order_original_id`的筛选。 按`order_original_id`过滤可返回有关整个订单链的详细信息，而不仅仅是单个订单的详细信息。 支持此功能的端点示例为`GET /V1/invoices`。<!-- ACCS-1004, ACCS-1005 -->

### 按自定义属性值搜索顺序网格

>[!IMPORTANT]
>
>默认情况下，此功能处于禁用状态。 要启用此功能，请联系您的Adobe Commerce客户成功经理或创建支持工单。

商家现在可以通过按顺序自定义属性存储的值筛选[!DNL Commerce Admin]顺序网格。 订单网格筛选器行中提供了&#x200B;[!UICONTROL **自定义属性**]&#x200B;筛选器。<!-- ACCS-923 -->

### 在购物车项目上设置指派的库存来源

新的`setNominatedSourceOnCartItems` GraphQL突变将特定库存来源分配给购物车项目，支持店内提货(BOPIS)和发货商店等方案。 该变异接受`cart_id`和项列表，每个项均具有`cart_item_uid`和`source_code`，并返回具有结构化错误代码的`rejected_items`： `UNKNOWN_SOURCE`、`SOURCE_DISABLED`、`NOT_ENOUGH_QTY`或`SKU_SOURCE_CONFLICT`。 购物车中的每个SKU解析为单个指派源，传递null或空`source_code`可清除指派。<!-- ACCS-932 -->

### 订阅与提醒规则匹配的购物车事件

电子邮件提醒规则运行其匹配逻辑后，会发出新的`observer.reminder_matched_carts`事件，其中携带有关匹配购物车的信息。 集成可以订阅此事件并将数据转发到外部系统，例如营销平台，而不是依赖本机提醒电子邮件。<!-- CCSAAS-5173 -->

### 按区域或模板禁止事务性电子邮件

新的[电子邮件抑制](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/config/services/email-suppression)配置（[!UICONTROL **商店**] > [!UICONTROL **配置**] > [!UICONTROL **Adobe服务**] > [!UICONTROL **电子邮件抑制**]）允许管理员选择性地停止[!DNL Commerce]发送事务性电子邮件。 您可以按功能区域（客户帐户、Order Management、退货、结帐、营销或B2B）或模板标识符的精确列表来禁止发送电子邮件。<!-- ACCS-1025 -->

### 在管理员中查看订单修改历史记录

现在，[!DNL Commerce Admin]订单详细信息页面会显示订单的完整修改序列，其中包括原始订单以及通过后续编辑创建的所有子订单。 商家可以在订单之间导航，切换已取消订单的可见性，并从序列视图中访问所有关联的发票、发运、贷项通知单和订单备注。<!-- ACCS-968 -->

>[!NOTE]
>
>要启用此功能，请联系您的Adobe Commerce客户成功经理。

### 在[!DNL AEM Assets]中查看已同步的资源

[!DNL AEM Assets]集成现在包括一个&#x200B;[!UICONTROL **同步状态**]&#x200B;页面（[!UICONTROL **存储**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **同步状态**]），该页面具有所有已同步资产的以资产为中心的列表视图，包括筛选、可排序的列（如上次同步日期）以及失败同步的错误详细信息。<!-- ACAP-1246 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 现在，管理员更容易管理大型共享目录，从而缩短了加载时间并降低了超时可能性。<!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* 修复了在为包含可配置产品的订单创建发运时发生的发运创建失败。<!-- ACCS-1095 -->

* 修复了[!DNL Commerce Admin]中左侧导航菜单可能消失的问题。<!-- ACCS-1035 -->

* 提高了在共享目录中分配和取消分配的性能。<!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* 改进了[!DNL AEM Assets]集成性能。<!-- ACAP-1242 -->

* 修复了将简单产品SKU添加到[!DNL Commerce Admin]中的可配置产品时可能发生的错误。<!-- ACCS-1132 -->

* 修复了消息队列在积累过多过期记录时可能停止处理新消息的问题。<!-- ACCS-1292 -->

* 修复了管理员订单创建失败并出现“SKU在共享目录中不可用”错误的问题。<!-- ACCS-1318 -->

* 解决了创建或编辑捆绑产品时发生的崩溃。<!-- CCSAAS-5211 -->

* 修复了以下问题：订单下达未在指定来源为使用店内装货或发货商店的物料预留库存。<!-- ACCS-1374 -->

* 过时的自定义费用现在可从购物车查询响应中清除。<!-- ACCS-1400 -->

* 解决了[!DNL AEM Assets]集成中产品资产角色属性在目录导出期间丢失区域设置数据的问题。<!-- ACCS-1401 -->

* 改进了保存集成时收到的警告，该警告指示未启用[!DNL Dynamic Media]。<!-- ACAP-1298 -->

* 现在，当您订阅事件时，事件名称和别名字段会验证为小写。<!-- CEXT-6164 -->

* 现在，在保存条件webhook时，将验证Webhook正则表达式规则模式。<!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## 2026年6月 — 发行说#1

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下项目已于2026年6月4日发布到生产环境。

>[!BEGINSHADEBOX]

### 在管理员中添加和编辑自定义优惠券代码

商家现在可以直接从[!DNL Commerce Admin]手动购物车价格规则上[创建和编辑自定义优惠券代码](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes)。 编辑购物车价格规则时，[!UICONTROL **管理优惠券代码**]&#x200B;部分中有新的&#x200B;[!UICONTROL **添加自定义优惠券**]&#x200B;按钮可用。<!-- CCSAAS-4508 -->

### 使用默认承运人和自定义承运人跟踪发运

现在，订单跟踪对于[!DNL Commerce Admin]中的默认和自定义装运承运人是可靠的，可帮助商家提供一致的购买后跟踪体验。 以前，选择UPS或FedEx等运营商并应用跟踪ID可能会阻止显示跟踪链接 — 无需商家采取行动来恢复此行为。 使用[!DNL App Builder Integration Starter Kit]创建的[自定义运营商](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference)也支持跟踪链接。<!-- ACCS-891 -->

### 在“产品属性”网格中查看属性输入类型

现在，在（[!UICONTROL **商店**] > _[!UICONTROL Attributes]_>[!UICONTROL **产品**]）的“产品属性”网格中会显示新的&#x200B;[!UICONTROL **属性类型**]列，该列显示每个产品属性的输入类型（如文本字段、下拉列表或yes/no），其中包括扩展所贡献的类型。 这样在使用大型属性集时，可以更轻松地识别和管理属性。<!-- ACCS-925 -->

### 自定义电子邮件的回复标头

商家现在可以配置由[POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)端点使用的&#x200B;[!UICONTROL **回复**]&#x200B;标头，因此可以将客户的回复路由到与发件人不同的地址。<!-- ACCS-1037 -->

### 在大型共享目录环境中的产品编辑页面上查看层价格

拥有大量共享目录的商户现在可以访问[!DNL Commerce Admin]中产品编辑页面上的只读&#x200B;[!UICONTROL **层价格**]&#x200B;选项卡。<!-- CCSAAS-4922 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了POST `V1/async/custom-email/send` REST终结点返回`UnstructuredArray`验证错误的问题。 异步终结点现在与同步POST `V1/custom-email/send`终结点一致工作。<!-- ACCS-921 -->

* 修复了在通过REST更新实体（未在有效负载中包含自定义属性）时，无意中清除诸如公司之类的实体上的自定义可序列化属性的问题。 现在，如果未提供，将保留自定义属性。<!-- ACCS-946 -->

* 解决了当请求中存在`X-Adobe-Company`标头时，可能会阻止来宾GraphQL登录的“消费者未授权”错误。<!-- ACCS-949 -->

* 修复了在通过PUT `V1/customers/companies` REST端点将客户分配给公司后，在[!DNL Commerce Admin]中编辑或删除公司可能失败并出现“没有此类实体”错误的问题。<!-- ACCS-856 -->

* 解决了销售订单网格状态过期的问题。<!-- CCSAAS-4915 -->

* 修复了[!DNL Commerce Admin]中的一个问题：当从产品编辑页面访问时，作为可下载产品上的示例和链接附加的文件会返回`404`错误。<!-- CCSAAS-4394 -->

* 修复了在为包含可配置产品的订单创建发运时可能发生的“未定义数组键‘simple_sku’”错误。<!-- CCSAAS-4877 -->

* 现在，使用格式错误的令牌调用`guestOrderByToken` GraphQL查询时，会返回一条信息更丰富的错误消息，而不是内部服务器错误。<!-- CCSAAS-4921 -->

* 现在，当无法加载客户订单时，`customer` GraphQL查询会返回一条信息更丰富的错误消息。<!-- ACCS-867 -->

* GET `V1/customers/{customerId}` REST终结点现在返回`assistance_allowed`配置字段。<!-- USF-4132 -->

>[!ENDSHADEBOX]

## 2026年5月发行说#1

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年5月7日发布到生产环境。

>[!BEGINSHADEBOX]

### 跳过reCAPTCHA进行程序化OTP身份验证

新的配置选项允许您跳过[`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) GraphQL突变的reCAPTCHA验证。 这将启用B2B打卡工作流。 一次性密码(OTP)交换是通过编程方式启动的，无需输入表单，因此无需进行reCAPTCHA验证。 此功能以2026年3月版本中引入的[一次性代码登录](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"}功能为基础。 为客户登录启用reCAPTCHA时，默认情况下，`exchangeOtpForCustomerToken`突变仍需要reCAPTCHA。 请联系您的Adobe Commerce客户成功经理以启用此选项。<!-- ACCS-850 -->

### 编辑已部分开票的订单

[!UICONTROL **编辑**]&#x200B;按钮现在可在&#x200B;[!UICONTROL **订单视图**]&#x200B;屏幕上用于已部分开票的订单，使商家能够更灵活地修改仍在处理的订单。 以前，即使未开票项目仍然存在，也无法编辑带有任何发票的订单。 只要订单中的任何项目仍然可以开票，就可以编辑订单。 具有自定义集成（依赖以前的编辑限制）的商家应审查其工作流。<!-- ACCS-849 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了`GET /V1/products` REST API列表终结点上未返回`stock_item`扩展属性的问题。 响应现在与记录的API合同匹配。<!-- ACCS-819 -->

* 修复了电子邮件中密码重置链接返回404错误的问题。<!-- ACCS-797 -->

* 改进了使用日期范围过滤器的公司的订单历史记录查询性能。<!-- ACCS-859 -->

* 修复了B2B公司用户在用户加入公司之前看到的对等订单的问题。<!-- ACCS-859 -->

* 解决了在加载启用了`trigger_recollect`的引号时可能影响REST API性能的签出超时问题。<!-- CCSAAS-4904 -->

* 修复了在[!DNL Commerce Admin]中提交订单后可能发生的页面加载问题。<!-- CCSAAS-4413 -->

* 修复了具有相同时间戳的订单可能会在销售订单网格中显示过时的订单状态信息的问题。<!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## 2026年4月 — 发行说#3

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年4月27日发布到生产环境。

>[!BEGINSHADEBOX]

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 添加了`GET /V1/order-statuses` REST API终结点，用于检索所有配置的订单状态及其状态分配。<!-- CEXT-6100 -->

* 解决了导致Order、Cart、Invoice、Credit Memo和Company等实体的`custom_attributes`无法在REST架构中显示的问题。<!-- CCSAAS-4818 -->

* 解决了异步批量API使用者中的重复消息处理错误(`MessageLockException`)。<!-- CCSAAS-4805 -->

* 现在，为筛选器选项启用产品属性的情况下，[!DNL Commerce Admin]产品网格中的数字产品属性将呈现为“从/到”范围筛选器。<!-- ACCS-761 -->

* 修复了使用[!DNL AEM Assets]时购物车放弃提醒电子邮件不显示产品图像的问题。<!-- ACCS-798 -->

* 修复了在向可下载产品添加文件、示例或链接时可能显示错误的“最大上传大小”错误的问题。<!-- ACCS-813 -->

* 修复了保存分配给多个共享目录的产品可能会导致错误的问题。<!-- ACCS-788 -->

* 修复了订单历史记录查询速度可能较慢，并导致具有多个订单的公司出现数据库内存不足错误的问题。<!-- ACCS-808 -->

* 修复了导入文件验证可能失败的问题。<!-- CCSAAS-4364 -->

* 已从&#x200B;**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;中的&#x200B;**[!UICONTROL Catalog]**&#x200B;部分删除&#x200B;**[!UICONTROL Recently Viewed/Compared Products]**&#x200B;配置，因为它在[!DNL Adobe Commerce as a Cloud Service]管理员中不受支持。<!-- ACCS-793 -->

>[!ENDSHADEBOX]

## 2026年4月 — 发行说#2

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

以下项目已于2026年4月16日发布到生产环境。

>[!BEGINSHADEBOX]

### 使用Webhook实施自定义报价总计

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)现在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 使用它通过超出流程的可扩展性实施自定义报价总额修改。<!-- CEXT-5896 -->

### 可重用电子邮件提醒规则（实验性）

>[!IMPORTANT]
>
>此功能属于实验性质，必须通过联系您的Adobe Commerce客户成功经理或创建支持票证来启用。

[电子邮件提醒规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability)现在支持可选的规则重用性设置，该设置允许在原始触发条件不再应用后，将同一规则重新应用于客户。

例如，如果客户放弃购物车，完成购买，然后放弃新购物车，则规则可能会再次触发。 如果不进行此设置，则清除原始触发器的客户将被永久从将来匹配同一规则的操作中排除。

### 查看“付款服务交易记录”报表

如果您启用了[[!DNL Payment Services]](https://experienceleague.adobe.com/zh-hans/docs/commerce/payment-services/get-started/production)，则[仪表板UI](../payment-services/payments-home.md)现在可在[!DNL Commerce Admin]中使用，从而提供对[交易报表](../payment-services/reporting.md#transactions-report-view)的访问权限，以便查看和管理付款交易。<!-- PAY-6510 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了“共享目录分配公司”页面上的500错误，该错误会在将大型共享目录与管理UI SDK结合使用时出现。<!-- CCSAAS-4783 -->

* 修复了以下问题：如果在将客户分配给公司之前下达了公司客户自己的订单，则公司客户将无法看到这些订单。<!-- ACCS-746 -->

>[!ENDSHADEBOX]

## 2026年4月

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年4月1日发布到生产环境。

>[!BEGINSHADEBOX]

### 将文件添加到产品

[!DNL Adobe Commerce as a Cloud Service]现在支持使用文件类型产品属性[将文件添加到产品](./product-files.md)。 您可以在产品编辑页面上手动上传文件，或者通过REST API以编程方式上传，也可以通过CSV提供外部URL批量上传。<!-- ACCS-535, ACCS-565 -->

### 通过GraphQL检查价格和股票提醒订阅状态

新的GraphQL查询[`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"}和[`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}让店面确定购物者是否已订阅产品的库存或价格警报。<!-- ACCS-334 -->

### 创建支持负值的数字产品属性

新的`numeric` [产品属性输入类型](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/product-attributes/attributes-input-types)允许商家创建支持负值的十进制属性。<!-- ACCS-600 -->

### 在一个GraphQL请求中查询多个表单的reCAPTCHA配置

[`recaptchaFormConfigs`查询](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs)可以在单个请求中返回多个表单类型的配置详细信息。<!-- ACCS-628 -->

### 查看具有新B2B权限的所有公司订单

新的`view_all_company_orders` [公司角色](https://developer.adobe.com/commerce/webapi/rest/b2b/roles)允许B2B公司客户查看其公司内的所有订单，包括管理员用户创建的历史订单。<!-- ACCS-675 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 您现在可以使用适用的自定义属性来筛选订单和公司REST API结果，支持公司范围的订单搜索等方案。<!-- ACCS-633 -->

* 解决了可能显示在浏览器开发人员控制台中的错误。<!-- CCSAAS-4650 -->

* 修复了在取消带有订单注释的访客订单时可能发生的错误。<!-- ACCS-674 -->

* 修复了在将具有多个关联项的分组产品添加到申请列表时可能发生的错误。<!-- ACCS-627 -->

>[!ENDSHADEBOX]

## 2026年3月 — 发行说#2

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年3月24日发布到生产环境。

>[!BEGINSHADEBOX]

### 使用一次性代码以客户身份登录

管理员现在可以通过[!DNL Commerce Admin]和REST API生成客户模拟的[一次性代码](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer)。 可以通过`generateCustomerToken`或`exchangeOtpForCustomerToken`GraphQL突变为客户访问令牌交换一次性代码，从而支持无密码的“以客户身份登录”流程用于卖方辅助购物方案。<!-- ACCS-404 -->

有关使用API实施此功能的指导，请参阅[REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/)和[GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token)文档。

### 通过REST API管理礼品卡帐户

现在可以通过REST API创建、更新、删除和查询[礼品卡帐户](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/)。 此外，通过`/V1/import/json`端点提供JSON批量导入支持，从而支持第三方集成以编程方式同步礼品卡。<!-- ACCS-476 -->

### 通过REST API触发事务性电子邮件

新的REST API端点(`POST /V1/custom-email/send`)允许您通过指定电子邮件模板ID、收件人电子邮件和模板变量，按需[触发事务性电子邮件](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)。 该API支持将嵌套数组作为复杂电子邮件内容的模板变量。<!-- ACCS-325, ACCS-481 -->

### 订阅进程外送货获取费率webhook

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` webhook现在可在[!DNL Adobe Commerce as a Cloud Service]的Admin Webhook列表中使用。 使用它实施[自定义送货方法](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods)。<!-- ACCS-478 -->

### 通过产品属性上传PDF和其他文件

新的“文件”[属性输入类型](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/product-attributes/attributes-input-types)允许您创建属性集，您可以在其中将文件（如PDF）上传到各个产品。 您可以通过导航到&#x200B;[!UICONTROL **商店**] > [!UICONTROL **配置**] > [!UICONTROL _目录_] > [!UICONTROL **产品文件属性**]，配置允许的文件扩展名和最大文件大小。<!-- ACCS-535, ACCS-565 -->

### 配置公司自定义属性

管理员现在可以在[!DNL Commerce Admin]的公司编辑页面上管理公司自定义属性。 可以从[!DNL Adobe Commerce as a Cloud Service]的管理界面配置、保存和验证自定义属性。

要配置公司自定义属性，请导航到&#x200B;[!UICONTROL **客户**] > [!UICONTROL **公司**]，然后选择一个公司以打开编辑页面。 然后选择&#x200B;[!UICONTROL **自定义属性**]&#x200B;选项卡以添加新属性。
<!-- ACCS-294 -->

### 通过GraphQL订阅价格和股票警报

EDS店面现在使用[价格和库存警报](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup)。<!-- ACCS-334 -->

此外，还有几个新的GraphQL突变可用来订阅和取消订阅价格和股票警报：

+++新的GraphQL突变

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* [!UICONTROL Sales] > [!UICONTROL View Orders]公司角色现在按预期运行。<!-- ACCS-604 -->

* `last_login_at`客户扩展属性现在可通过REST API使用，从而支持集成检索每位客户的最新登录日期。<!-- ACCS-555 -->

* 修复了[!DNL AEM Assets]集成表单建议的问题。<!-- ACCS-209 -->

* 修复了共享目录网格上的批量公司分配和取消分配操作可能会导致错误的问题。<!-- CCSAAS-4614 -->

* 修复了在将同一产品再次以不同的数量或自定义价格添加到购物车时覆盖自定义购物车定价的问题。<!-- ACCS-529 -->

* 申请列表物料UID现在与购物车和愿望清单物料UID一致。<!-- ACCS-349 -->

* 修复了在大型共享目录下可能发生的产品编辑页面超时问题。<!-- CCSAAS-4657 -->

* 为管理员集成重新启用GET `/V1/directory/countries`和GET `/V1/directory/countries/:countryId` REST API端点，允许客户端查找有效的国家/地区数据。<!-- ACCS-518 -->

* 修复了当用户拥有大型共享目录时，REST API中可能发生的超时问题。<!-- ACCS-4657 -->

* 修复了被阻止的B2B公司仍可以向购物车添加产品的问题。<!-- ACCS-552 -->

* 如果“客户”或“公司”网格中有大量数据，则无法再使用导出按钮来防止出现错误。<!-- ACCS-320 -->

* 修复了附加文件大小显示不正确的问题。<!-- ACCS-566 -->

* 修复了在[!DNL Commerce Admin]中创建和删除“File”属性类型时出现的问题。<!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## 2026年3月 — 发行说#1

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年3月9日发布到[!DNL Adobe Commerce as a Cloud Service]的生产环境。

>[!BEGINSHADEBOX]

### App Builder AI编码工具和教程

您现在可以使用[AI编码开发人员工具](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"}创建新的[!DNL App Builder]应用程序并将现有[!DNL Adobe Commerce] PHP扩展转换为[!DNL App Builder]应用程序。 以下教程将演示这些工具的使用方法：

* [教程先决条件](./tutorials/tutorial-prerequisites.md)
* [评级扩展教程](./tutorials/ratings-extension.md)
* [配送方法扩展教程](./tutorials/shipping-method-extension.md)

### 通过管理员访问App Builder应用程序管理

[!DNL Commerce Admin]现在包含一个链接到[应用程序管理](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}的菜单项，这是一个统一的Shell，用于管理与Commerce实例关联的[!DNL App Builder]个应用程序。 此添加由最新的Admin UI SDK更新提供支持。<!-- CEXT-5755 -->

### 请求实体创建限制更改

网站、商店和商店查看次数的限制以前限制为50。 如有必要，您现在可以提交[支持请求](https://experienceleague.adobe.com/home?lang=zh-Hans&support-tab=home#support)以修改这些限制。<!-- ACCS-398 -->

### 使用结构化错误代码自定义店面身份验证消息

[`generateCustomerToken` GraphQL突变](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"}现在会随错误消息一起返回键入的错误代码，使店面能够按失败原因显示特定的UI消息。 可用的错误代码包括： `CUSTOMER_MISSING_EMAIL`、`CUSTOMER_MISSING_PASSWORD`、`CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`、`CUSTOMER_ACCOUNT_NOT_CONFIRMED`和`CUSTOMER_GENERIC_ERROR`。<!-- ACCS-301 -->

### 发送有关购物车和愿望清单不活动的自动电子邮件提醒

[电子邮件提醒模块](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`)现在在[!DNL Adobe Commerce as a Cloud Service]中处于活动状态。 它允许商家创建自动提醒规则，根据购物车和愿望清单非活动状态触发发送给客户的电子邮件。<!-- CCSAAS-4597 -->

### 订阅类别删除事件webhook

`observer.catalog_category_delete_before` webhook现在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 使用它可在删除类别之前运行逻辑。<!-- CEXT-5862 -->

### 跟踪在注册电子邮件中下单的访客订单

新的可选商店级别配置允许客户[跟踪他们发出的访客订单](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails)。 如果订单使用的电子邮件地址与注册的客户帐户匹配，则适用这种情况。<!-- ACCS-289 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了以下问题：某些组织管理员在没有每个租户权利的情况下可能错误地访问租户实例。<!-- ACCS-335 -->

* 修复了在更改共享目录时可能导致用户从[!DNL Commerce Admin]中注销的问题。<!-- ACCS-318 -->

* 修复了导致某些Webhook字段在[!DNL Commerce Admin] UI中显示不正确的问题。<!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## 2026年2月 — 发行说#2

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年2月24日发布到[!DNL Adobe Commerce as a Cloud Service]的生产环境。

>[!BEGINSHADEBOX]

### 使用商务事件发送上下文字段

[!DNL Adobe Commerce as a Cloud Service]现在在事件负载中支持[上下文字段](https://developer.adobe.com/commerce/extensibility/events/context-fields)，从而允许您包含默认情况下不属于事件的数据。<!-- CEXT-5713 -->

### 使用新的webhook订阅报价项保存事件

`observer.sales_quote_item_save_before` webhook现在可在[!DNL Adobe Commerce as a Cloud Service]中使用。 在保存报价项之前，使用它来运行逻辑。<!-- ACCS-346 -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了可能导致[!DNL Commerce Admin]产品列表中的显示问题的错误。 现在，产品列表限制了为提高性能而显示的共享目录的数量。<!-- CCSAAS-1242 -->

* 修复了可能阻止将可自定义的礼品卡添加到购物车的GraphQL错误。<!-- ACCS-313 -->

>[!ENDSHADEBOX]

## 2026年2月 — 发行说#1

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年2月10日发布到[!DNL Adobe Commerce as a Cloud Service]的生产环境。

>[!BEGINSHADEBOX]

### 自定义配送方式并查看管理员报表

对[!DNL Commerce Admin]进行了以下增强：

* 增强了进程外[送货webhook负载](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload)以包含送货地址自定义属性。 这项更改使商家能够实施自定义配送方式。<!-- ACCS-235 -->

* 已添加对管理员报告的访问权限，这些报告包括[客户](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/reporting/customer-reports)、[营销](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/reporting/marketing-reports)、[产品](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/reporting/product-reports)和[销售](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/reporting/sales-reports)的报告。<!-- CCSAAS-3085 -->

>[!NOTE]
>
>[!DNL Adobe Commerce as a Cloud Service]中不可用的报告仅标记为PaaS （[!BADGE 仅PaaS &#x200B;]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目（Adobe管理的PaaS基础架构）和内部部署项目上的Adobe Commerce 。"}）。

### 通过REST API捕获自定义发票金额

发票API现在支持使用扩展属性的[自定义捕获金额](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts)。<!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>由于法律限制，自定义捕获金额仅在北美(NA)地区和允许付款超额捕获的其他地区可用。

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 修复了优惠券网格筛选条件，以显示通过API或通过导入创建的所有自定义优惠券。<!-- CCSAAS-4509 -->

* 修复了[!DNL Storefront Compatibility B2B Package]中的一个问题，即使`save_in_address_book`设置为`true`，`setNegotiableQuoteShippingAddress`突变也不会将手动输入的地址保存到客户的通讯簿中。<!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* 解决了由于与资产角色相关的自定义属性中的`no_selection`值损坏而导致产品图像无法在[!DNL Edge Delivery Services]中正确显示的问题。<!-- ACAP-1206 -->

* 解决了阻止名字或姓氏值为空的联合用户帐户访问Commerce管理员的问题。<!-- ACCS-200 -->

* 通过自动提供特定于区域的IMS客户端ID，简化了资产选择器配置。 商家无需再提交支持票证即可配置资产选择器，以将产品类别图像与资产进行映射。 系统现在会根据Commerce地区自动使用专用的IMS客户端ID。<!-- ACCS-175 -->

* 各种性能和优化改进。<!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## 2026年1月

[!BADGE 生产]{type=Neutral tooltip="列出的项目当前在生产环境中可用。"}

以下项目已于2026年1月20日发布到[!DNL Adobe Commerce as a Cloud Service]的生产环境。

>[!BEGINSHADEBOX]

### B2B外接程序

对B2B放置组件进行了以下更改：

* [!DNL Commerce Storefront on Edge Delivery Services]现在包含[B2B放置组件](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/)。 以下B2B下拉列表现已可用：

  * **[公司管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** — 启用Adobe Commerce店面的公司配置文件管理和基于角色的权限。
  * **[公司切换器](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** — 为用户提供UI组件，以便在其关联的多个公司之间进行切换。
  * **[采购订单](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** — 管理B2B交易的采购订单工作流、审批规则和采购订单历史记录。
  * **[报价管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** — 为具有报价请求、洽谈和批准工作流的B2B客户启用可协商报价。
  * **[申购单列表](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** — 提供用于创建和管理重复购买和批量订购的申购单列表的工具。

* 发布了B2B店面兼容包。 此包增强了[!DNL Adobe Commerce] B2B GraphQL架构，以帮助改进B2B系统上的开发。

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### 指向外部配送跟踪器的可点击链接

通过[启用自定义跟踪URL](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls)，将购物者电子邮件中包含的装运跟踪编号从纯文本转换为可点击链接。 USPS、UPS、FedEx和DHL支持此功能。<!-- See PR #716 in commerce-admin -->

### Google reCAPTCHA企业支持

[!DNL Adobe Commerce as a Cloud Service]店面现在支持[reCAPTCHA Enterprise](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise)。 此功能通过使用自适应风险分析和机器学习准确地区分人类用户和自动化机器人，提供高级机器人保护。 它增强了网站安全性，防止了欺诈性活动，并减少了垃圾邮件和滥用，以保持可信的购物体验。<!-- CCSAAS-4242 -->

### 特定于实例的管理员访问权限

您现在可以[将用户访问权限](./user-management.md#add-users)分配给Admin Console中的各个[!DNL Adobe Commerce as a Cloud Service]实例。<!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### 可观测性

通过使用[!DNL App Builder]，您可以使用[OpenTelemetry可观察性](https://developer.adobe.com/commerce/extensibility/observability/)更深入地了解[!DNL Adobe Commerce as a Cloud Service]实例，该可观察性现在自动可用。 OpenTelemetry提供量度、日志和跟踪，帮助您监控性能、更快地排除问题以及优化店面。 此功能支持对系统运行状况进行主动分析，并提高了客户的可靠性。

>[!NOTE]
>
>OpenTelemetry可观察性要求使用[!DNL App Builder]或其他进程外可扩展性(OOPE)产品。

### 目录价格规则的分层定价

您现在可以使用[目录价格规则](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules)将分层定价折扣与目录规则折扣相结合。 此增强功能允许您创建更动态、更有竞争力的定价策略，在奖励批量购买的同时应用促销折扣。 这样可以更灵活地吸引客户、增加订单价值并促进转化。<!-- See PR #708 in commerce-admin -->

### 增强功能和错误修复

此版本中包含以下选定的增强功能、优化和错误修复：

* 解决了将文件上传到S3时可能发生的错误。<!-- CCSAAS-4189 -->

* 解决了登录Commerce管理员或访问REST API时可能出现的`User is not entitled to access this instance`错误。<!-- CCSAAS-4324 -->

* 更正了在新闻稿模板网格中预览新闻稿或将新闻稿排队时发生的错误。<!-- CCSAAS-4398 -->

* 修复了单击管理员仪表板上的&#x200B;[!UICONTROL **重新加载数据**]&#x200B;按钮时发生的`404`错误。<!-- CCSAAS-4468 -->

* 解决了启用[!DNL AEM Assets integration]且产品具有图像时，未通过REST API更新产品自定义属性的问题。<!-- ACAP-1178 -->

* 各种性能和优化改进。
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## 2025年11

>[!BEGINSHADEBOX]

### 增强功能

* [用户管理](./user-management.md) — 更改了Admin Console中的&#x200B;**产品管理员**&#x200B;角色以自动更新用户对Commerce管理员的访问权限。<!-- CCSAAS-3012 -->

* 添加了使用[GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/)和[REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/)中的预签名URL将可协商的报价附件以及与客户和客户地址关联的文件和图像上传和检索到Amazon S3的功能。 使用REST，您还可以上传类别图像。<!-- CCSAAS-3250 -->

* 已将`POST /V1/customers`和`PUT /V1/customers/{customerId}`端点添加到[REST API](https://developer.adobe.com/commerce/webapi/rest/reference/)以创建和更新客户。 这些端点需要IMS授权。<!-- CCSAAS-3112 -->

* 添加了需要购物者的电子邮件地址和一次性密码(OTP)的[`exchangeOtpForCustomerToken`突变](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token)，并接收客户令牌以交换。 此突变通常用于客户需要使用发送到其电子邮件或电话的OTP进行身份验证的情况。

* 如果在Admin的&#x200B;[!UICONTROL **存储电子邮件地址**]&#x200B;配置屏幕中定义的某个地址包含以`example.com`结尾的值，则Commerce不会向此地址发送电子邮件。 相反，系统会记录未发送电子邮件。 <!-- CCSAAS-3533 -->

#### 自定义订单属性

* 管理员用户现在可以直接从“管理员”面板的“订单查看”、“编辑”和“创建”屏幕查看和编辑[自定义订单属性](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes)。 此增强功能改进了通过GraphQL创建的自定义订单数据的管理。<!-- CEXT-5044 -->

>[!ENDSHADEBOX]
