---
title: 设置[!DNL Google Pay]
description: 通过带[!DNL Payment Services]的购物者MCP服务器接受[!DNL Google Pay]，包括付款流、您实施的组件和示例代码。
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# 设置[!DNL Google Pay]

购物者可以在Web或聊天界面中使用[!DNL Google Pay]付款，也可以通过代理为其执行操作。 购物者MCP服务器处理支付的Commerce端。 您的应用程序收集[!DNL Google Pay]令牌，使用[!DNL PayPal]批准该令牌，然后下订单。

>[!NOTE]
>
>结帐和付款工具处于[提前访问](early-access.md)状态。 通过Shopper MCP Server的[!DNL Google Pay]在云基础架构或内部部署上可用于[!DNL Adobe Commerce]，且仅可用于[!DNL Adobe Commerce as a Cloud Service]，在北美(NA)、欧盟(EU)、英国(UK)、新加坡(SG)和澳大利亚(AU)才可用。 该功能在印度(IN)和日本(JP)尚不可用。

## 先决条件 {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md)已载入，并启用了[[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button)。
- [!DNL Google Pay]付款操作设置为&#x200B;**[!UICONTROL Authorize]**&#x200B;或&#x200B;**[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_)。 请参阅[配置 [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay)。
- 您有责任遵守[!DNL Google Pay] API服务条款、可接受使用策略和品牌准则。
- 结帐页面通过HTTPS提供。

## 购物者MCP服务器/提供 {#provided}

| 工具 | 使用 |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal]客户端ID、商家ID和环境 |
| `get_cart` | 购物车合计；确认已设置地址和送货 |
| `create_payment_order` | 创建付款单。 返回[!DNL PayPal]订单ID和付款订单ID |
| `set_payment_method` | 将[!DNL Google Pay]设置为购物车的付款方式 |
| `place_order` | 下订单。 Commerce授权或捕获付款 |

有关每个工具的详细信息，请参阅[工具引用](tools-reference.md#checkout)。

## 实施内容 {#implement}

| 组件 | 用途 |
| --- | --- |
| [!DNL Google Pay]配置 | 致电[!DNL PayPal] `GetGooglePayConfig`以获取[!DNL Google Pay]请求的网关设置 |
| 令牌集合 | Web： [!DNL Google Pay]按钮和付款表。 代理：代理平台返回`paymentMethodData` |
| 付款审批 | 调用[!DNL PayPal] `ApproveGooglePayPayment`以将令牌附加到[!DNL PayPal]订单 |
| 结算 | 按顺序在应用程序代码中运行付款步骤 |

## 付款流程 {#payment-flow}

1. 设置购物车上的送货地址、帐单地址和送货方法。 查看[来宾结帐的呼叫顺序](tools-reference.md#guest-checkout)。
1. 生成[!DNL Google Pay]请求：调用`get_payment_configuration`，然后调用[!DNL PayPal] `GetGooglePayConfig`，购物车总计从`get_cart`开始作为最终价格(`totalPriceStatus: FINAL`)。
1. 收集购物者的[!DNL Google Pay]令牌(`paymentMethodData`)。 在Web上，仅在`isReadyToPay`成功时显示[!DNL Google Pay]按钮。
1. 调用`create_payment_order`。
1. 使用令牌和[!DNL PayPal]订单ID调用[!DNL PayPal] `ApproveGooglePayPayment`。
1. 使用两个订单ID调用`set_payment_method`。
1. 致电`place_order`并返回订单号。

>[!IMPORTANT]
>
>第一次出错时停止。 请勿自动重试步骤4-7，因为每个步骤都会创建或更改付款。

## 安全和支付处理 {#security}

- 仅将[!DNL Google Pay]令牌发送到[!DNL PayPal]。 请勿将其记录或传递到语言模型。
- 在应用程序代码中运行结算，而不是作为语言模型选择的工具调用。
- 处理[!DNL PayPal]返回`PAYER_ACTION_REQUIRED`时的3-D Secure。 示例未涵盖此内容。

## 测试 {#testing}

- 使用[!DNL PayPal]沙盒。 [!DNL Google Pay]在`TEST`模式下运行。 请参阅[沙盒测试](/help/payment-services/sandbox.md)。
- 使用[!DNL PayPal]的[!DNL Google Pay]测试卡，例如Visa `4566 2015 6284 9481`。
- 浏览器允许`http://localhost`进行本地测试。

## 示例代码 {#example-code}

`call_tool(name, args)`是您的MCP客户端调用，它返回已解析的JSON结果。 代理跳过浏览器示例并将`paymentMethodData`从代理平台传递给`settle_google_pay`。

### 服务器(Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### 浏览器 {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
