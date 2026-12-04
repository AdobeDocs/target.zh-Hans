---
keywords: Adobe Experience Platform Web SDK;aep web sdk;aep sdk;搜索引擎优化;搜索引擎优化;seo;边缘群集、中心群集;at.js;mbox.js;
description: 了解[!DNL Adobe Target]的工作原理，包括有关JavaScript库（AEP Web SDK和at.js）、活动类型、Adobe数据中心、SEO测试和机器人的信息。
title: '[!DNL Target] 的工作原理'
feature: Overview
role: User, Developer
level: Intermediate
exl-id: 8a93e061-0be7-4ecc-b511-2210094547f2
TQID: 'https://experienceleague.adobe.com/KZR3HivCPj0FVhB7fmt-WEjsniUsupTK1-52UqwtbKE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a09a5a04-e30b-4d55-b031-38e6f5ec86db
    internal-label: Experience design
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2140'
ht-degree: 13%
---
# [!DNL Adobe Target] 的工作原理 {#how-target-works}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用JavaScript库实现[!DNL Target]，每个活动类型如何交付内容，以及[!DNL Target] Edge Network、SEO准则和机器人检测如何影响体验。

>[!ENDSHADEBOX]

了解[!DNL Adobe Target]的工作方式有助于实现它、选择正确的活动类型以及保护访客体验。 本文介绍JavaScript库（[!DNL Adobe Experience Platform Web SDK]和at.js）、活动类型、[!DNL Target] Edge Network、用户体验保护、SEO准则和机器人检测。

## [!DNL Adobe Target] JavaScript 库 {#libraries}

[!DNL Target]通过[!DNL Experience Platform Web SDK]或at.js与网站集成：

* **[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}：**&#x200B;此客户端JavaScript库允许[!DNL Adobe Experience Cloud]客户通过[!DNL Experience Platform Edge Network]与各种服务进行交互。 [!DNL Adobe]建议新[!DNL Target]客户实施[!DNL Experience Platform Web SDK]。
* **[at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/how-to-deployatjs){target=_blank}：**&#x200B;此适用于[!DNL Target]的实施库可缩短Web实施的页面加载时间，并为单页应用程序提供更好的选项。 经常使用新功能更新库，因此[!DNL Adobe]建议所有at.js用户[更新到最新版本](https://experienceleague-review.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。

>[!NOTE]
>
>mbox.js库是[!DNL Target]的旧版实施，在2021年3月31日之后不再受支持。 升级到&#x200B;**[!UICONTROL Experience Platform Web SDK]**（首选）或最新版本的at.js。

在网站的每个页面上引用&#x200B;**[!UICONTROL Experience Platform Web SDK]**&#x200B;或at.js，例如在全局标头中。 或者，使用Adobe Experience Platform[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/tags/home){target=_blank}中的标记实现[!DNL Target]。

以下资源包含有关实施[!DNL Experience Platform Web SDK]或at.js的详细信息：

* [[!DNL Adobe Experience Platform Web SDK]扩展](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html?lang=zh-Hans){target=_blank}
* [使用 [!DNL Adobe Experience Platform]实施 [!DNL Target] &#x200B;](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch){target=_blank}

每次访客请求访问针对[!DNL Target]进行优化的页面时，系统都会向定位系统发送实时请求，以确定要提供的内容。 每次加载页面时都会提出并完成此请求，受营销人员控制的活动和体验的约束。 内容针对个别网站访客，可最大限度地提高响应率、客户获取率和收入。 个性化内容有助于确保访客做出响应、与之互动或进行购买。

## 活动类型 {#activity-types}

在[!DNL Target]中，页面上的每个元素都属于单个体验，该体验可以包含多个元素。 显示的内容取决于活动类型。

| 活动 | 如何选择内容 | 有关更多信息 |
|---|---|---|
| **[!UICONTROL A/B 测试]** | 根据为每个体验设置的流量分配百分比，从分配的体验中随机选择内容。 | [创建 A/B 测试](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
| **[!UICONTROL 自动分配]** | 从两个或多个选项中标识入选体验，然后自动为入选者重新分配更多流量，从而随着测试继续运行和学习而提高转化率。 | [[!UICONTROL 自动分配]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
| **[!UICONTROL 自动定位]** (AT) | 使用高级机器学习从营销人员定义的多个高性能体验中进行选择，并根据个别客户配置文件和具有相似配置文件的先前访客的行为，向每位访客提供量身定制的体验。 | [Auto-Target（自动定位）](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| **[!UICONTROL Automated Personalization]** (AP) | 可组合选件或消息，并使用高级机器学习将不同的变体与每位访客相配。 AP根据个别客户个人资料对内容进行个性化以提高提升度。 | [自动个性化](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) |
| **[!UICONTROL 体验定位]** (XT) | 根据营销人员定义的规则和标准将内容交付给特定受众。 XT评估访客以确定他们是否符合标准。 符合条件的访客进入活动并查看为其设计的体验。 单个活动可以包含适用于多个受众的体验，并具有多个规则。 | [体验定位](/help/main/c-activities/t-experience-target/experience-target.md#get-started-xt) |
| **[!UICONTROL 多变量测试]** (MVT) | 比较页面元素中的选件组合，以确定哪个组合对特定受众的效果最佳，并标识哪个元素对活动成功的影响最大。 | [多变量测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt) |
| **[!UICONTROL 推荐]** | 可根据客户先前的活动或其他算法自动显示客户可能感兴趣的产品或内容，将客户引导至他们可能无法通过其他方式发现的相关项目。 | [推荐](/help/main/c-recommendations/recommendations.md) |

在基本的A/B测试中，流量最初可能由于随机拆分而分布不均匀，但随着流量增加，其分布会均衡。 例如，对于两种体验，开始体验是随机选择的，低流量可能会将访客百分比扭曲为一个体验。 系统会根据为每个体验指定的百分比目标，生成一个随机数以选择要显示的体验。 所得的百分比可能与目标不完全匹配，但较高的流量会导致更近的分割。

A/B测试按如下方式提供内容：

1. 客户向服务器请求页面，该页面显示在浏览器中。
1. 在客户的浏览器中设置第一方Cookie以存储客户的行为。
1. 页面调用定位系统。
1. 将根据活动规则显示内容。

<!--
## How [!DNL Target] counts server-call usage {#usage}

[!DNL Target] counts only server calls that provide value to customers. The following table shows how [!DNL Target] counts endpoints, single mbox, batch mbox calls, execute, prefetch, and notification calls.

The following information helps you understand the counting strategy used for [!DNL Target] server calls, as shown in the table below:

* **Count Once**: Counts once per API call.
* **Count the Number of mboxes**: Counts the number of mboxes under the array in the payload of a single API call.
* **Ignore**: Is not counted at all.
* **Count the Number of Views (Once)**: Counts the number of views under the array in the payload. In a typical implementation, a view notification has only one view under the notifications array, making this equivalent to counting once in most implementations.

|Endpoint|Fetch type|Options|Counting strategy|
|--- |--- |--- |-- |
|`rest//v1/mbox`|Single|[!UICONTROL execute]|Count once|
|`rest/v2/batchmbox`|Batch|[!UICONTROL execute]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch]|Ignore|
||Batch|[!UICONTROL notifications]|Count the number of mboxes|
|`/ubox/[raw\|image\|page]`|Single|[!UICONTROL execute]|Count once|
|`rest/v1/delivery`<p>`/rest/v1/target-upstream`|Single|[!UICONTROL execute] > [!UICONTROL pageLoad]|Count once|
||Single|[!UICONTROL prefetch] > [!UICONTROL pageLoad]|Ignore|
||Single|[!UICONTROL prefetch] > [!UICONTROL views]|Ignore|
||Batch|[!UICONTROL execute] > [!UICONTROL mboxes]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch] > [!UICONTROL mboxes]|Ignore|
||Batch|[!UICONTROL notifications] > [!UICONTROL views]|Count the number of views (once)|
||Batch|[!UICONTROL notifications] > [!UICONTROL pageLoad]|Count once|
||Batch|[!UICONTROL notifications] > type ([!UICONTROL conversions])|Count once|
||Batch|[!UICONTROL notifications] > [!UICONTROL mboxes]|Count the number of mboxes|

-->

## 边缘网络 {#edge-network}

*edge*&#x200B;是一种地理上分散的服务架构，它确保请求内容的访客无论身在何处，均可获得最佳的响应时间。

为了改善响应时间，[!DNL Target] 边缘仅存放活动逻辑、缓存的轮廓和产品建议信息。 活动和内容数据库、[!DNL Analytics]数据、API和营销人团用户界面存放在[!DNL Adobe]中心群集中。 更新将发送到[!DNL Target]边缘，这些边缘会自动与中心群集同步，以不断更新缓存的活动数据。 所有1:1建模也都存储在每个边缘上，从而允许本地处理复杂的请求。

每个Edge集群都包含响应访客内容请求和跟踪分析数据所需的所有信息。 Edge集群不是处理来自单个位置的所有定位请求，而是处理距离访客最近的请求，这可以减轻网络和Internet旅行时间的影响。

有关更多信息，请参阅[《Adobe Target 安全概述》](https://www.adobe.com/content/dam/cc/en/security/pdfs/AdobeTargetSecurityOverview.pdf)白皮书。

[!DNL Target]托管在Adobe拥有和Adobe租用的全球数据中心上。 中心群集位置同时包含数据收集中心和数据处理中心，而Edge群集位置仅包含数据收集中心。 每个报表包均分配给一个特定的数据处理中心。

客户网站活动数据由七个最接近的Edge群集收集。 然后，将此数据定向到预先确定的中心群集目标（俄勒冈、都柏林或新加坡）以供处理。 访客轮廓数据存储在距离网站访客最近的边缘群集。

![显示不同类型的 Target 服务器的地图](/help/main/c-intro/assets/target-servers.png)

下表列出了托管在Amazon Web Services (AWS)上的[!DNL Target]群集的位置。

| 位置 | 中心群集 | Edge群集 |
|---|---|---|
| 美国俄勒冈 | 是 | 是 |
| 爱尔兰都柏林 | 是 | 是 |
| 新加坡共和国 | 是 | 是 |
| 印度孟买 | 否 | 是 |
| 日本东京 | 否 | 是 |
| 美国弗吉尼亚 | 否 | 是 |
| 澳大利亚悉尼 | 否 | 是 |

[!DNL Target Recommendations] 服务托管在俄勒冈的一个 [!DNL Adobe] 数据中心内。

>[!IMPORTANT]
>
>[!DNL Target]当前在中国缺少Edge群集，这会限制该区域[!DNL Target]客户的访客性能。 防火墙和Edge集群的缺失可能会影响站点体验，导致呈现和页面加载时间变慢。 营销人员在使用[!DNL Target]创作UI时也会遇到延迟问题。

如果需要，可以Edge[!DNL Target]个列入允许列表群集。 有关更多信息，请参阅[将 Target 边缘节点列入允许列表](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/implementation/privacy/allowlist-edges){target=_blank}。

## 受保护的用户体验 {#protected-user-experience}

[!DNL Adobe]努力使其定位基础结构保持可用并尽可能高性能。 但是，访客的浏览器与[!DNL Adobe]服务器之间的通信中断可能会中断内容交付。

为了避免出现服务中断和连接问题，所有位置都设置为包含由客户端定义的默认内容。 如果访客的浏览器无法连接到[!DNL Target]，则显示此默认内容。 如果浏览器无法在定义的超时时间段（默认值： 15秒）内连接，并且显示默认位置内容，则不会对页面进行任何更改。

[!DNL Adobe]通过优化和保障性能来保护用户体验：

* [!DNL Adobe]确保Adobe服务级别协议保证的基于行业标准的性能基准。
* 边缘网络确保及时的数据交付。
* [!DNL Adobe]采用多层方法来保护其应用程序，从而为客户提供最高级别的可用性和可靠性。
* [!DNL Target] 咨询团队可提供实施帮助以及持续的产品支持。

## SEO友好测试 {#seo}

[!DNL Adobe Target] 将遵循搜索引擎准则来进行测试。 [!DNL Google]鼓励用户测试，并声明A/B和&#x200B;**[!UICONTROL Multivariate Testing]**&#x200B;如果遵循某些准则，则不会损害自然搜索引擎排名。 有关详细信息，请参阅[Google文档](https://developers.google.com/search/docs/crawling-indexing/website-testing)。

* **无遮蔽：**&#x200B;遮蔽涉及向用户显示一组内容，并通过专门识别搜索引擎机器人并向其提供不同的内容而向其显示另一组内容。

  [!DNL Target]配置为将搜索引擎机器人视为与任何用户相同。 因此，如果随机选择机器人并“看到”测试变体，则可以将机器人包含在活动中。

* **使用rel=&quot;canonical&quot;：**&#x200B;有时A/B测试需要不同的URL才能进行变体。 在这些情况下，所有变体都应当包含引用原始（控制）URL的rel=&quot;canonical&quot;标记。 例如，如果[!DNL Adobe]使用每个变体的不同URL测试其主页，则主页的以下canonical标记应放置在每个变体的`<head>`标记中：

  `<link rel="canonical" href="https://www.adobe.com/cn" />`

* **使用302（临时）重定向：**&#x200B;当测试中的变体页面使用单独的URL时，[!DNL Google]建议使用302重定向将流量定向到测试变体。 302重定向会通知搜索引擎，该重定向是临时的，仅在测试运行时有效。

  302重定向是服务器端重定向，而[!DNL Target]和大多数优化提供程序使用客户端功能。 因此，[!DNL Target]与[!DNL Google]的重定向建议不完全兼容。 但是，这仅影响一小部分测试。 通过[!DNL Target]运行测试的标准方法涉及更改单个URL中的内容，从而无需重定向。 当测试变体需要多个URL时，[!DNL Target]使用JavaScript `window.location`命令，该命令未指定重定向是301还是302。

  [!DNL Adobe]正在积极寻找解决方案，以完全遵守搜索引擎准则。 对于需要单独的URL进行测试的客户端，[!DNL Adobe]认为正确实施canonical标记可减轻相关风险。

* **仅运行试验必要时长：** [!DNL Adobe]将“必要时长”定义为达到统计显着性所需的时间。 [!DNL Target]提供最佳实践和[!DNL Adobe Target] [样本量计算器](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)来确定测试何时达到此点。 [!DNL Adobe]建议将入选测试的硬编码实现并入测试工作流并分配适当的资源。

  不建议使用[!DNL Target]来“发布”入选测试作为永久解决方案。 如果始终为100%的用户发布入选测试，则可以临时使用此方法硬编码入选测试。

  考虑一下测试发生了什么变化。 次要更新（如按钮颜色）不会影响自然排名，但文本更改应进行硬编码。

  还要考虑已测试页面的辅助功能。 如果搜索引擎无法访问页面，并且页面从未打算在自然搜索中排名，则这些注意事项不适用。 一个示例是电子邮件营销活动的专用登陆页面。

Google声明，测试中的变体通常对搜索结果片段或页面排名几乎没有或完全没有影响。 [!DNL Adobe]认为难以无意中改变测试变体中原始内容的含义。 但是，[!DNL Adobe]建议了解页面上的关键字主题并保持这些主题。 对页面内容所做的更改，尤其是添加或删除相关关键词，可能会更改URL在自然搜索中的排名。 [!DNL Adobe]还建议与SEO合作伙伴合作作为测试协议的一部分。

## 机器人 {#bots}

[!DNL Target]使用[DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester/)量度“isRobot”根据在请求标头中传递的用户代理字符串检测已知机器人。

>[!NOTE]
>
>对于 [!DNL Server-Side] 请求，在[请求的“Context”节点](https://developers.adobetarget.com/api/delivery-api/#tag/Delivery-API)中传递的值比用户代理字符串优先检测机器人。

标识为机器人生成的流量仍会提供内容。 机器人被视为常规用户，以确保[!DNL Target]符合SEO准则。 但是，如果机器人流量被视为正常用户流量，则它可能会扭曲A/B测试或个性化算法，因此[!DNL Target]活动中的已知机器人流量处理方式不同。 删除机器人流量可更准确地衡量用户活动。

对于已知的机器人流量，[!DNL Target]不会：

* 创建或检索访客轮廓
* 记录配置文件属性或执行配置文件脚本
* 查找 [!DNL Adobe Audience Manager] (AAM) 区段（如果适用）
* 使用机器人流量为&#x200B;**[!UICONTROL 推荐]**、**[!UICONTROL 自动定位]**、**[!UICONTROL Automated Personalization]**&#x200B;或&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动建模或提供个性化内容
* 记录活动访问情况以进行报告
* 记录要发送到 [!DNL Adobe Experience Cloud] 平台的数据

对于已知的机器人流量，在使用&#x200B;**[!UICONTROL Analytics for Target]** (A4T)时，[!DNL Target]不会：

* 发送事件到 [!DNL Analytics]

对于使用`client_side`日志记录时的已知机器人流量，[!DNL Target]不会返回：

* `tnta payload`

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-how-target-works.md}}
