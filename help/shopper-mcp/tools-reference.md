---
title: 购物者MCP服务器工具参考
description: 查看Shopper MCP Server提供的产品发现、购物车管理和结账工具，以及每个工具的依赖项和调用顺序。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# 工具引用

购物者MCP服务器提供了用于产品发现、购物车管理、结帐和付款的工具。 哪些工具可用取决于您的部署。 查看[部署可用性](overview.md#availability)。 您连接的实时`tools/list`响应是权威的。

## 产品发现 {#product-discovery}

| 工具 | 用途 | 依赖项或注释 |
| --- | --- | --- |
| `product_search` | 使用短语、过滤器、排序和分页来搜索产品。 | 在云基础架构或内部部署上需要[!DNL Adobe Commerce]上的[!DNL Live Search]。 |
| `searchable_attributes` | 可用于筛选和排序的列表属性代码。 | 在云基础架构或内部部署上需要[!DNL Adobe Commerce]上的[!DNL Live Search]。 在搜索筛选器中使用这些属性代码。 |
| `product_facets` | 返回搜索上下文的可用筛选器值和计数。 | 在云基础架构或内部部署上需要[!DNL Adobe Commerce]上的[!DNL Live Search]。 |
| `search_categories` | 查找短语的候选类别。 | 在云基础架构或内部部署上需要[!DNL Adobe Commerce]上的[!DNL Live Search]。 |
| `product_data` | 按精确的SKU检索产品详细信息。 | 目录数据必须可用。 如果您需要查找SKU，请先搜索。 |
| `product_variants` | 检索可配置产品的变体和选项组合。 | 目录数据必须可用。 |
| `categories_data` | 按类别ID检索一个类别和最多三个级别的子项。 | 使用Commerce类别数据。 |
| `product_recommendations` | 检索产品和页面上下文的推荐单位。 | 在云基础架构或内部部署上需要[!DNL Adobe Commerce]上的[!DNL Product Recommendations]。 |

## 购物车管理 {#cart-management}

作用于已登录购物者的购物车的购物车工具需要购物者身份验证。 来宾购物车流不需要身份验证。

对于MCP注册表中具有OAuth 2.0客户端的租户，请改为发送`X-Agent-ID`、`X-Agent-Key`和`X-Session-Id`，然后MCP获取令牌。 查看所需标头的[完整列表](./authentication/aco-agent.md#headers)。 MCP可能返回：

- `auth_required`：打开`authorizationUrl`，并在webhook确认登录后重试
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| 工具 | 用途 | 依赖项或注释 |
| --- | --- | --- |
| `add_to_cart` | 根据需要创建访客购物车并添加产品。 | 保存返回的购物车ID以供将来操作使用。 |
| `get_cart` | 检索购物车内容、项目详细信息和总计。 | 需要购物车ID。 |
| `remove_from_cart` | 按购物车项目UID删除购物车项目。 | 需要购物车ID和项目UID。 |
| `update_cart_items` | 更改现有购物车项目的数量。 数量`0`将删除该项。 | 需要购物者令牌。 |
| `merge_guest_cart` | 在购物者登录后将访客购物车移入购物者的购物车。 如果购物者的活动购物车为空，则会将访客购物车分配给购物者，并保留其签出状态(merge_strategy： &quot;assigned&quot;)；否则，访客项目将合并到购物者的购物车中并停用访客购物车(merge_strategy： &quot;merged&quot;)。 | 需要购物者令牌。 |

## 结账和付款 {#checkout}

只有北美洲(NA)、欧盟(EU)、英国(UK)、新加坡(SG)和澳大利亚(AU)才有可供[提前访问的结账和支付工具](early-access.md)。 它们在印度(IN)和日本(JP)尚未提供。 查看[区域可用性](early-access.md#regions)。

| 工具 | 用途 | 依赖项或注释 |
| --- | --- | --- |
| `set_guest_email` | 设置访客购物车上的电子邮件地址。 | 用于访客签出。 |
| `set_shipping_address` | 设置购物车的送货地址。 | 在检索配送方式之前必需。 |
| `get_available_shipping_methods` | 检索购物车的配送方式。 | 先设置送货地址。 |
| `set_shipping_method` | Select是一种配送方式。 | 使用`get_available_shipping_methods`返回的方法。 |
| `set_billing_address` | 设置帐单地址，或指示帐单地址与送货地址匹配。 | 在检索支付方式和下达订单之前必需。 |
| `get_available_payment_methods` | 检索可用于购物车的支付方式。 | 首先设置帐单地址。 |
| `get_payment_configuration` | 列出为店面位置启用的[[!DNL Payment Services]](/help/payment-services/guide-overview.md)付款方法，如结帐或购物车。 只读。 不需要购物车。 | 需要[!DNL Payment Services]。 在`create_payment_order`之前调用它以确认已启用Wallet方法。 如果响应包含`capability`值，则不会为该位置启用该方法。 |
| `create_payment_order` | 为购物车创建[!DNL Payment Services] ([!DNL PayPal])订单。 | 需要[!DNL Payment Services]。 对于任何Wallet方法（[!DNL Google Pay]、[!DNL Apple Pay]或[!DNL PayPal]智能按钮），在`set_payment_method`之前调用它。 非幂等：每次调用都会创建新的[!DNL PayPal]顺序，因此在超时或错误后请勿重试，直到您确认之前的调用失败为止。 |
| `set_payment_method` | Select一种支付方式。 | 使用为Commerce store配置的方法。 对于[!DNL Payment Services]钱夹方法，传递`create_payment_order`返回的`mp_order_id`和`id`。 |
| `get_payment_order` | 检索[!DNL Payment Services] ([!DNL PayPal])订单的状态。 只读。 | 需要[!DNL Payment Services]。 在调用`place_order`之前，请确认状态为`APPROVED`。 如果状态仍为`CREATED`，则购物者尚未确认付款，并且`place_order`失败。 |
| `place_order` | 将购物车作为订单提交。 | 不可逆的。 需要购物车项目、帐单地址和支付方式。 除非购物车是虚拟购物车，否则还需要提供配送地址和配送方式。 |
| `guest_order` | 按订单编号、电子邮件和帐单姓氏检索来宾订单详细信息。 | 详细信息必须与订单匹配。 |
| `guest_order_by_token` | 按`place_order`返回的订单令牌检索来宾订单详细信息。 | 当您有令牌时，请使用该令牌而不是`guest_order`。 它适用于每个Commerce版本，而`guest_order`所需的查找字段在各版本之间有所不同。 |
| `customer_orders` | 按订单编号检索登录客户的订单、最新订单或一个订单的完整详细信息。 | 需要购物者令牌。 对于已注册的客户，请使用它而不是`guest_order`，因为访客订单查找不会返回他们的订单。 仅从连接的商店视图中返回订单。 |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

付款工具选择已为Commerce应用商店配置的付款方法。 [!DNL Payment Services]个Wallet方法使用其他工具。 查看[设置 [!DNL Google Pay]](payments-integration.md)和[付款服务电子钱包付款的呼叫订单](#wallet-payments)。 有关其他支付处理集成，请与您的[!DNL Adobe Commerce]代表联系。

### 来宾结帐的呼叫顺序 {#guest-checkout}

1. 使用`set_guest_email`设置来宾电子邮件。
1. 使用`set_shipping_address`设置送货地址。
1. 使用`get_available_shipping_methods`检索配送方式，然后使用`set_shipping_method`选择一个配送方式。
1. 使用`set_billing_address`设置帐单地址。
1. 使用`get_available_payment_methods`检索付款方法，然后选择包含`set_payment_method`的付款方法。
1. 与购物者一起查看购物车并获取其确认。
1. 使用`place_order`提交订单。

>[!CAUTION]
>
>`place_order`不可逆。 在调用购物者之前始终获取购物者的确认信息。

### [!DNL Payment Services]钱包付款的呼叫订单 {#wallet-payments}

对于[!DNL Google Pay]、[!DNL Apple Pay]和[!DNL PayPal]智能按钮，请将[来宾签出调用顺序](#guest-checkout)的步骤5替换为以下步骤：

1. 确认通过`get_payment_configuration`启用了Wallet方法。
1. 使用`create_payment_order`创建[!DNL Payment Services]订单，并保存返回的`id`和`mp_order_id`。
1. 让购物者确认钱包中的付款。
1. 使用`set_payment_method`设置付款方式。 将`mp_order_id`作为`payments_order_id`传递，将`id`作为`paypal_order_id`传递。
1. 确认订单状态为`APPROVED`，状态为`get_payment_order`。

然后与购物者一起查看购物车并与`place_order`一起提交订单。

有关完整的[!DNL Google Pay]流程（包括您的应用程序发起的[!DNL PayPal]调用和示例代码），请参阅[设置 [!DNL Google Pay]](payments-integration.md)。

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## 自定义工具 {#custom-tools}

您注册的自定义工具与默认工具一起显示在`tools/list`中。 请参阅[创建自定义工具服务器](custom-tools/create-server.md)。
