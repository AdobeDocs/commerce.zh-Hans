---
title: 使用高级安全功能停止不需要的流量
description: 了解Adobe Commerce on Cloud Infrastructure的高级安全性，它保护的内容、不保护的内容以及为什么需要配置才能有效。
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="仅限PaaS" type="Informative" url="https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/product-solutions" tooltip="仅适用于云项目上的Adobe Commerce（Adobe管理的PaaS基础架构）。"
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# 高级安全性：在不需要的流量到达存储区之前阻止该流量

Adobe Commerce Advanced Security是一个可选的加载项，可帮助保护您的Adobe Commerce on Cloud Infrastructure店面免受自动大流量流量的影响。 这种流量可能会中断销售、降低网站运行速度，并使客户及其数据处于风险中。 在流量到达存储区之前，高级安全保护在网络边缘添加了三种保护机制：机器人管理、高级速率限制和第7层（应用层）DDoS保护。 高级安全功能由Fastly提供支持，该内容交付网络(CDN)已在云店面为您的Commerce提供服务。

本页在业务级别说明了高级安全有何作用，它没有做些什么，以及您需要做些什么来充分利用它。 有关技术详细信息，请参阅[Adobe Commerce高级安全性](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/cdn/advanced-security)指南。

>[!BEGINSHADEBOX]

**开始前需了解的三件事**

1. **高级安全性仅适用于云基础架构(PaaS)上的Adobe Commerce。** 它需要在云基础架构上激活的Commerce，并且可额外付费获取。

1. **启用它是第一步，不是最后一步。** “高级安全性”从保护基线开始。 为了对您的店面有效，需要为您的流量和使用案例配置机器人管理和速率限制规则。

1. **它是一个安全层，而不是所有安全层。** 如果根据流量模式配置了速率限制、动态或浏览器挑战，高级安全保护您的店面免受机器人流量影响。 它与您的其他安全保护和做法配合使用，并且无法取代它们。

>[!ENDSHADEBOX]

## 高级安全功能

Advanced Security重点关注到达您店面的流量，以及在到达您店面之前决定如何处理该流量。

- **机器人管理** — 将有用的自动访问者（如搜索引擎爬虫）与有害访问者区分开来，并决定如何处理每一种访问：允许、阻止、质询或限制。 它有助于自动登录尝试、帐户接管和虚假帐户创建、卡片测试、内容擦除、库存囤积和不需要的人工智能爬虫。

- **高级速率限制** — 限制访客对特定页面、API和资源的重复请求的频率。 当不需要的流量散布在多个地址中并且无法通过阻止单个IP来阻止时，此功能非常有用。

- **第7层DDoS保护** — 吸收大量旨在淹没店面的请求，在边缘自动工作。 这建立在云基础架构上的Commerce已包含的第3层和第4层DDoS保护之上。

## 启用高级安全性是第一步 {#enabling-advanced-security-is-the-first-step}

当Adobe在您的项目上启用高级安全时，将激活服务并应用基线策略。 这包括在`sigsci_tags`中阻止分类为可疑不良机器人的流量，您可以在New Relic中查看该流量。 如果需要根据`sigsci_tags`阻止任何其他流量，则需要添加其他规则。

机器人管理和速率限制是不同的，需要对其进行自定义。 每个店面都有自己的流量、页面和风险。 例如，要获得您期望的保护，这些规则需要根据您的需求量身定制：

- 哪些页面和API会吸引最不需要的流量，例如登录、帐户创建、结账、搜索或产品页面。

- 您所看到的活动类型，例如重复登录尝试、内容刮取或虚假帐户注册。

- 您希望如何处理各种流量：受阻、受挑战、受限或允许。

- 您希望如何对待访问您内容的AI爬虫和获取器。

在此配置完成之前，您的存储仅具有基线保护，并且您仍可能会看到不需要的流量。 高级安全性不是您开启和忘记的开关。 请定期检查，因为攻击模式会随着时间的推移而不断变化。

第7层DDoS保护可自动工作，无需配置。

>[!NOTE]
>
>**当前配置的工作方式以及计划的内容。** 目前，您通过[Adobe Commerce支持票证](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)请求配置更改，支持团队将实施这些更改。 2027年初，Adobe计划在Adobe Commerce的Fastly模块中发布自助服务界面，以便您管理自己的机器人规则。

## 使用高级安全性

1. **评估您的需求。** 在New Relic中使用[Adobe Commerce流量分析](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)应用程序来查看您的流量和机器人模式，并与您的Adobe客户团队讨论高级安全性是否合适。

1. **购买。** 请联系您的Adobe客户团队或Adobe销售代表。

1. **请求启用。** 提交支持工单，其中包括您的Commerce on Cloud基础架构项目ID以及用于启用环境（例如生产和暂存）。 启用通常在几个工作日内完成，Adobe将确认哪些保护有效。

1. **为您的用例请求配置。** 提交支持工单，该工单描述您所看到的内容以及要保护的内容：受影响的页面或API、活动类型以及您希望如何进行处理。 支持人员与您一起配置规则。

1. **监视和优化。** 安全事件显示在转发给您的[New Relic帐户](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management)的CDN日志中。 请定期查看这些规则并在需要调整规则时提交票证。 在自助式界面可用后，您可以自行进行这些更改。

>[!TIP]
>
>请求配置时，请包含New Relic日志中的示例以及受影响的日期和页面。 具体详细信息可帮助支持人员设置适合您店面的规则。

## 包括和未包括的内容

高级安全性是更广泛的安全方法中的一层。 下表将功能分组为高级安全性添加的内容、云基础架构上的Commerce中已有的内容以及服务范围之外的内容。 它们是摘要，并非详尽无遗。

### 由高级安全性添加（额外费用，仅限PaaS）

| 功能 | 它对您的商店有何影响 | 需要您执行的操作 |
|---|---|---|
| **机器人管理** | 识别自动流量，将有用的机器人与有害的机器人分隔开，并且可以允许、阻止、挑战或限制每个机器人。 | **是。** 默认情况下，阻止可疑不良机器人的基线规则为ON。 您店面的Adobe支持可配置其他规则。<br><br>默认规则仅阻止与`suspected-bad-bot`关联的流量。 |
| **AI机器人管理** | 检测AI爬虫和提取器，并允许您设置处理每个策略的方式。 | 验证New Relic日志中的`sigsci_tags`以获取AI爬虫映射的请求，并将其添加为用于阻止或速率限制的规则。 |
| **高级速率限制** | 将重复请求限制在特定页面、API和资源中，包括在流量来自多个地址时。 | 是的。 为您要保护的页面和API配置了Adobe支持。<br><br>您需要提供需要限制速率的URL或路径。 如果需要一揽子速率限制，可以基于用户代理、域、路径正则表达式、IP等。 |
| **动态挑战** | 自动为可疑访客选择合适的挑战，而对真正的购物者影响甚微。 | **是，在需要的地方。** 配置了Adobe支持。<br><br>选择浏览器质询或动态质询的用例是当存在跨具有变化查询参数的URL的分布式攻击时，例如`?query=1&size=5`。 |
| **第7层DDoS保护** | 在应用程序层请求到达您的商店之前，吸收这些请求在边缘产生的洪流。 | 不适用。 启用后会自动工作。 |

### 已包括在云基础架构上的Adobe Commerce中

| 功能 | 它对您的商店有何影响 | 需要您执行的操作 |
|---|---|---|
| **第3层和第4层DDoS保护** | 针对网络级别的攻击提供保护。 已使用Fastly CDN自动启用。 | 不适用。 |
| **Web应用程序防火墙(WAF)** | 针对常见的Web应用程序攻击（包括OWASP Top Ten）提供受管保护。 在生产环境中可用。 | 不适用。 由Adobe管理。 |
| **现有Fastly VCL控件** | 自定义规则，如IP、地理位置和用户代理阻止。 高级安全性不会更改这些组件，并且会一直与它们配合使用。 | 可选。 你自己管理规则。 |

### 不是高级安全性的一部分

| 功能 | 它对您的商店有何影响 | 需要您执行的操作 |
|---|---|---|
| **欺诈预防** | 高级安全保护边缘的流量。 它不评估付款或交易是否欺诈。 | 使用专门的防欺诈解决方案。 |
| **客户身份和访问管理** | 管理客户和管理员的登录方式以及他们可访问的内容仍然是您自己的商店设置的一部分。 | 使用您的身份和访问管理实践和工具。 |
| **应用程序安全实践和合规性** | 安全开发、漏洞测试和法规合规性计划不在高级安全保护范围之内。 | 使用专用工具和流程。 |

>[!NOTE]
>
>没有单一的安全产品可以阻止所有威胁。 高级安全性旨在减少自动化和高流量流量对店面的影响。 它不能代替完整的安全计划。 有关Adobe和客户各自负责的完整概述，请参阅[共同责任模型](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/security-and-compliance/shared-responsibility)。

## 机器人流量和调整选项示例

下面是如何根据观察到的流量模式使用调整选项的一些示例。

| 流量模式 | 检查内容 | 可用功能 | 引用 |
|---|---|---|---|
| 单个IP或一组可识别IP，发送大量请求 | 如果是单个IP，请检查是否存在任何扫描。 如果不合法，请使用国家/地区代码块或具有普通VCL的IP块。 | VCL更新<br>国家/地区代码块<br>特定信号块规则 | [定义规则条件](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[使用系统信号](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| 对REST API端点的自动攻击，而无需适当的身份验证 | 验证API端点和特定路径端点。 | 速率限制基于：<br>IP<br>用户代理<br>区域<br>路径 | [使用高级速率限制规则](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| 使用操纵的查询参数的防缓存攻击 | 验证缓存失效是否因筛选的导航或查询参数更改所致，例如`?size=9&color=red`。 | 浏览器挑战或动态挑战 | [挑战类型](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| 访问您内容的不想要的AI爬虫或获取器 | 检查流量是否标记为AI爬虫、已验证的机器人等。 | 基于标记为`sigsci_tags`的信号的块 | [使用系统信号](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Headless店面。** 如果您的店面由单独的店面提供商托管或交付，请与该提供商合作，评估可用于店面页面的机器人管理和安全功能。 高级安全性适用于通过Commerce on Cloud Infrastructure项目提供的流量。

## 常见问题解答

**高级安全性是否适用于所有Adobe Commerce产品？**

不适用。 它仅适用于Adobe Commerce on Cloud Infrastructure (PaaS)项目。

**启用“高级安全性”后，我的存储是否将得到完全保护？**

您可以获得基线保护和自动第7层DDoS保护。 为了使机器人管理和速率限制在您的使用案例中有效，需要为您的店面配置它们。 请参阅[启用高级安全性是第一步](#enabling-advanced-security-is-the-first-step)。

**我可以自己更改设置吗？**

还没有。 目前，Adobe Commerce支持部门通过支持票证对配置进行更改。 Adobe计划于2027年初在Adobe Commerce的Fastly模块中发布自助服务界面。

**高级安全性是否取代Web应用程序防火墙？**

不适用。 它可与WAF以及云基础架构上的Commerce中已包含的第3层和第4层DDoS保护配合使用。

**高级安全性是否防止欺诈？**

不适用。 高级安全保护您的店面不受不需要的自动流量的影响。 它不包括支付或交易防欺诈，因此使用专门的防欺诈解决方案来实现这一点。

**我能否看到什么高级安全功能正在阻止您？**

机器人管理和速率限制规则中的活动会显示在转发给您的New Relic帐户的CDN日志中。 有关第7层DDoS保护所阻止的流量的详细信息，可应请求从Adobe Commerce支持获取。

## 其他资源

有关高级安全和相关安全指导的更多信息，请参阅以下资源。

### 高级安全性

- [Adobe Commerce高级安全性](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [请求高级安全性](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce流量分析](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### 相关安全指南

- [Web应用程序防火墙(WAF)服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [第3层和第4层DDoS保护](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [共享责任模型](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/security-and-compliance/shared-responsibility)

### 支持

- [提交Adobe Commerce支持票证](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
