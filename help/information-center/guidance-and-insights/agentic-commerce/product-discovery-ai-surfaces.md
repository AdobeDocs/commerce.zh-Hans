---
title: AI表面上的产品发现
description: 了解Adobe Commerce产品事实和以购物者为重点的内容如何帮助AI系统发现、理解和推荐与购物者意图匹配的产品。
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3d590bd443912e9986d5df3f89f8a25d969335de
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 0%
---

# AI表面上的产品发现

![产品目录事实和以购物者为中心的叙述将PDP扩充和目录扩充连接到AI辅助发现](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "AI表面上的产品发现"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="亚历克斯·何塞的肖像" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>高级产品经理</em></td>
</tr>
</table>

## 将产品目录数据转换为用于AI发现和客户获取的战略性资产

想象一下，一位购物者正在找一张新沙发。 他们不会访问多个家具网站、浏览类别和比较产品规格，而是问人工智能助理：

>[!BEGINSHADEBOX]

“我需要一张舒适、防污的沙发，供一套能承受两只狗、价格不到1500美元、且有浅灰色的小型公寓使用。”

>[!ENDSHADEBOX]

几秒钟内，购物者就会收到一组精选的产品推荐。

您的目录可能正好包含此购物者需要的内容。 但是，如果AI助手无法访问您的产品特性，或无法了解它们如何满足购物者的需求，则您的产品可能永远不会进入注意事项集。

在购物者甚至访问您的店面之前，可能会失去影响购买决策的机会。

Adobe的[2026年10月研究](https://business.adobe.com/cn/blog/ai-traffic-higher-revenue-per-visit-retail-holiday)显示，2026年9月，美国零售网站的AI引用流量同比增长71%。 这些访问产生的每次访问收入比来自非人工智能来源的流量多83%。

对于商业企业而言，这不仅仅是一种新兴的流量来源。 它引入了一个新的竞争环境，在此环境中，人工智能系统发现、理解和推荐产品的能力对于客户获取变得日益重要。

## 购物者描述问题。 AI发现产品

传统产品发现通常要求购物者将其需求转化为产品术语。 它们标识类别、搜索关键字、应用过滤器并评估单个产品。

对话式人工智能改变了这种动态。 购物者可以描述他们想要的结果、个人情况、偏好和约束，而不一定知道哪些产品或技术规格可以解决这些问题。

![两列对比信息图将传统的基于关键字的产品发现与基于人工智能的防水脚鞋发现进行了对比。 蓝色和橙色面板显示手动产品比较与AI助理筛选，包括防水功能、跟踪适用性、脚踝支持，以及低于150美元的价格，底部横幅显示对产品适用性的责任日益增加。](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*图1。 从关键词搜索到意图驱动的发现。*

想想这在不同行业中的表现吧：

- 每个查询都结合意图的多重维度：功能要求、预期用途、环境条件、个人偏好和商业约束。
- 购物者不再需要了解产品目录即可发现正确的产品。 相反，AI助手需要了解产品目录才能为购物者提供服务。

这把产品评估的大部分工作从购物者转移到人工智能助手。

## 非品牌产品发现：扩展可寻址受众

AI驱动的产品发现中最重要的商业机会之一在于无品牌查询。

当购物者搜索特定品牌或产品时，他们已经建立了某种程度的意识。 当他们描述问题但未指定品牌时，考虑项集保持打开状态。

请考虑以下两个查询：

- 品牌：“品牌A的哪款沙发最适合宠物主人？”
- 无品牌： “对于养了两只大狗的家庭来说，最好的模块化沙发是什么？”

第二个查询为购物者可能从未听说过的品牌创造了一个机会。

![Infographic将品牌发现（蓝色）与无品牌发现（桃色）进行比较，以展示广泛的沙发搜索如何帮助购物者找到熟悉品牌以外的选择。 箭头追踪每条路径：品牌A搜索显示三张沙发，价格在1299美元至1699美元之间，而针对两个大狗家庭提供的模块式沙发查询，则显示了多个品牌宠物友好选项，价格在1399美元至1599美元之间。](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*图2. 标记发现与非标记发现。*

对于新兴品牌而言，这创造了超越成熟品牌认知度的竞争机会。 对于老牌企业而言，它创造了触及新客户细分市场的机会，并将现有产品引入他们传统上可能没有目标的购买方案。

例如，销售耐用商用设备的制造商可能会与了解其运营要求但不熟悉服务于该市场的制造商的小型企业所有者产生关联。

产品特征及其与购物意图的关联性成为重要的竞争优势。

但抓住这一机会需要填补将产品信息传递给AI的两个根本性空白。

## 限制在AI表面上发现产品的两个挑战

### 产品信息对购物者可见，但不一定对人工智能可见

Commerce企业投入巨资打造丰富而互动的店面体验。 产品详细信息页面通常包含分布在不同变量选择器、可扩展部分、大小调整指南、配置工具、弹出窗口和链接资源之间的广泛信息。

这些体验对于人类购物者非常有用。 但是，AI爬虫可能不会与这些组件进行交互，也不会以相同的方式检索动态加载的信息。

考虑一个可配置的商用对流炉。

其产品详细信息页面包含有关电气配置、兼容的板式盘大小、容量、尺寸以及可用附件的信息。 某些信息仅在选择配置后才会显示，而其他规范可通过可展开部分获得。

AI爬虫可能会检索产品名称、描述和价格，而无需访问特定于配置的详细信息。

![比较购物者看到的产品信息与人工智能爬虫可以检索到1,499美元商业对流烤箱的数据的模型。 购物者视图列出208 V和半大小的平铺纸板容量，而抓取数据则将电压和托盘兼容性标记为“未找到”，提示缺少关键详细信息警告。](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*图3. 当购物者看到产品信息而非AI看到产品信息时。*

当咖啡馆老板要求提供与208V电连接兼容的台面烤箱时，助理可能会忽略另外一种合适的产品，因为它无法确定是否存在所需的配置。

商家没有产品分类问题。 它们存在产品信息可访问性问题。

传统的结构化数据仍然很重要，但商家也应考虑所暴露的信息深度是否准确地反映了其产品的复杂性。

对于具有可配置产品、广泛的变体组合或规格密集型目录的企业来说，这种复杂性变得非常重要。

### 产品规范并不总是传达产品价值

即使AI系统可以访问产品信息，第二个挑战依然存在：理解为什么产品与特定购物者相关。

产品目录通常围绕技术特征、操作分类和标准化属性进行组织。 但是，购物者通过问题、经验和期望结果表达需求。

考虑以下家具产品：

原始产品名称：三座模块化沙发

产品属性：

- 宽：82英寸
- 内饰：高性能结构
- 封盖：可拆卸，可机洗
- 配置：模块化
- 颜色：浅灰色

购物者可能会问：

>[!BEGINSHADEBOX]

“我打算搬进一套小公寓，需要一张容易打扫的沙发，而且如果搬进一个更大的房子就可以适应。”

>[!ENDSHADEBOX]

传达此关系的产品描述可能如下所示：

>[!BEGINSHADEBOX]

“小巧的模块化沙发专为较小的居住空间而设计，带有可拆卸的、可机洗的护盖，方便日常清洁。 它的模块化配置提供了灵活性，可以随居住空间的变化重新安排座位。”

>[!ENDSHADEBOX]

![此三列信息图显示了浅灰色模块化沙发的产品属性如何转化为购物者价值，从“产品属性”转移到“这些属性的含义”到“购物者意图”。 蓝色和橙色面板可连接82英寸宽度、高性能织物、可拆卸外壳、可洗机和模块化配置等详细信息，以实现适合小空间并适应不断变化的需求等优势，最终让购物者为小公寓寻找易于清洁的沙发。](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*图4. 从技术属性到购物者值。*

基础产品未发生更改。 变化的是其值的传达方式。

这种区别很重要。 AI系统不必完全依靠推理来确定产品能解决哪些问题。 清晰、以事实为根据的产品描述可以减少歧义，并改进产品如何与相关需求匹配。

目标不是生成更长的描述或添加更多关键词。 它是为了传达产品特征、益处和预期用途之间的有意义的联系。

## 使用Adobe Commerce进行AI驱动的产品发现的两步走方法

有效的产品发现策略需要可访问的产品事实和有意义的产品叙述。

Adobe Commerce通过两种本机功能满足这些补充要求：产品详细信息页面(PDP)扩充和目录扩充。

![三面板信息图说明了蓝色PDP扩充如何提高产品可访问性，橙色目录扩充如何提高产品对AI驱动型产品发现的理解，其中心是Adobe Commerce目录。 蓝色和橙色卡片列出了产品事实、属性、变体、定价、库存、以购物者为中心的描述、优势和审核更新；底部横幅表示可访问的事实和有意义的叙述可改善发现。](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*图5. AI驱动产品发现的两种互补方法。*

### PDP扩充：发现您的产品特征

[产品详细信息页面扩充](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment)可帮助AI爬虫访问商务目录中可用信息的更完整表示形式。

Adobe Commerce生成结构化产品数据有效负荷，其中包含产品属性、规范、变体、选项和类别关系等信息。

通过Edge技术优化，此信息可供AI爬虫访问，而无需更改人类可见的店面体验。

考虑一家鞋类商贩销售一款不同尺寸、颜色和材质配置的跑步鞋。

PDP扩充不依赖人工智能爬虫与单个变量选择器交互，而是提供相关产品特性和配置的结构化表示。

![三面板信息图显示PDP扩充如何使AI能够访问Adobe Commerce产品数据，同时保留人类购物者的店面体验。 蓝色和橙色面板跟踪TrailGuard跑鞋事实 — 从隐藏的产品数据到结构化产品详细信息 — 使用箭头显示未更改的购物者视图和AI爬虫对属性（如价格、材料和库存）的访问权限。](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*图6。 PDP扩充使AI能够访问产品事实。*

对于商家来说，这很有帮助：

- 最大限度地提高产品信息对AI爬虫的可访问性。
- 改进复杂产品及其可用配置的表示方式。
- 使AI系统能够根据更详细的购物者要求来评估产品，而无需重新设计店面。

### 目录扩充：将产品特征与购物者意图关联

[目录扩充](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment)通过将现有产品信息转换为以购物者为中心的名称和描述，帮助商家改善理解产品的方式。

该功能使用目录信息生成传达产品优势、功能和实际应用的内容。

以一个销售商业对流烤箱的商家为例。 其技术属性包括台面外形规格、半尺寸板盘兼容性和208 V电气配置。

丰富的描述可以明确地传达其对于安装空间有限和兼容的电气基础设施的商用厨房的适用性。

这使该产品的潜在应用程序对购物者和AI助理都更加清晰，而不会引入不受支持的产品声明。

与PDP扩充不同，批准的目录扩充更改将直接写入Adobe Commerce目录。 使用这些字段的店面和其他销售渠道传达相同的改进产品内容。

商户在部署之前通过审核、编辑和批准建议的更改来保留对流程的控制权。

![此信息图比较了目录扩充前后的产品清单，显示功率为208 V的半尺寸对流炉、半板盘容量和不锈钢结构。 蓝色和橙色面板将稀疏的规格与空间有限的厨房的详细描述进行对比，突出显示产品详细信息如何使购买者需要产品价值更清晰。](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*图7。 目录扩充改进了理解产品的方式。*

## 使产品发现成为一项持续的销售规范

购物者需求不是静态的。 季节性事件、不断变化的偏好、新出现的用例和新产品不断创造发现的机会。

准备复课季节的家具商户可以优先选择紧凑的办公桌和适合学生住宿的座位。 一种准备冬天的鞋类商家可以关注具有经验证的耐候特性的产品。

[品牌管理](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance)允许商家定义对生成的目录内容的需求，包括语气、术语、大写和促销活动特定的规则。 Adobe Commerce使商家能够通过代理流量信号安排扩充的优先级，或手动为特定业务计划选择产品。

这使得产品扩充成为持续的商家控制的活动，而不是一次性内容优化练习。

![信息图将产品发现生命周期表示为商户控制的持续工作流，用于人工智能驱动的产品发现。 蓝色箭头将六个阶段连接在一起：识别、生成、审查、编辑、部署和验证，而侧面板则强调季节性营销活动和高意图SKU的代理流量信号、扩充、品牌治理和商家优先级。](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*图8. 将产品发现作为正在进行的销售纪律。*

## 开始准备您的店面以进行AI驱动的产品发现

探索Adobe Commerce[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/guide-overview)中的功能以开始：

- [产品详细信息页面扩充](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment)：使结构化产品特征可供AI爬虫访问。
- [目录扩充](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment)：改进产品名称和描述，更好地与购物者意图保持一致。

Commerce企业可以从根据三个基本问题评估其目录开始：

- *AI可见性*：AI爬虫是否可以检索产品事实和配置以区分您的分类？ 要验证多少PDP内容可进行AI爬网，请安装[[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en)。
- *相关性*：产品名称和描述是否清楚地传达了您的产品解决的问题以及它们为购物者提供的服务？
- *运行就绪性*：贵组织能否在保持准确性和品牌一致性的同时，持续大规模地改进产品内容？
