---
keywords: qa；qa模式；活动qa；qa url；qa url；预览url；预览url
description: 了解如何使用Adobe [!DNL Target] QA URL来执行简单的端到端活动QA，它提供了永不变更的预览链接、可选的受众定位以及从实时活动数据中分段的QA报表。
title: 如何QA活动？
feature: Activities
role: User, Developer
level: Intermediate
exl-id: 5c606d61-6d13-4a9b-9a23-4840f1754d3c
TQID: 'https://experienceleague.adobe.com/glE1Kx2xhqagq9v-SgSkdwr6lYwpioe4DlSkLRFQ0jI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 12%
---
# 活动QA入门 {#activity-qa}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用活动QA链接来端到端测试活动、审查QA报表并从QA模式中自行释放。

>[!ENDSHADEBOX]

通过&#x200B;**[!UICONTROL 活动QA]**，您可以在实时启动[!DNL Adobe Target]活动之前对其进行全面测试，并使用永不变更的预览链接、可选的受众定位以及与实时活动数据保持分离的QA报表。 **[!UICONTROL 活动QA]**&#x200B;功能包括：

* **永久链接：**&#x200B;与团队成员共享从不更改或需要重新生成的链接，无论对体验或活动进行了什么更新。
* **可选受众定位：**&#x200B;测试定位条件，或者忽略这些条件以检查体验的外观，而不必满足受众条件。
* **单独的QA报表：**&#x200B;确认量度按预期递增。 QA报表数据与Production Reporting数据分开（对于非A4T报表）。
* **与其他活动一起预览：**&#x200B;单独预览体验，或使用其他满足交付条件（页面/[!DNL Target]请求/受众）的实时活动预览体验。
* **完整用户历程：**&#x200B;使用QA链接访问您的网站一次，然后在&#x200B;**[!UICONTROL 活动QA]**&#x200B;中浏览整个网站。 在结束会话或使用[QA Target书签](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md)强制自己退出之前，您一直处于&#x200B;**[!UICONTROL 活动QA]**&#x200B;中。 如果您的活动跨多个网页，则此功能非常有用。

  >[!NOTE]
  >
  >此功能适用于版本2.*x*&#x200B;或更高版本的at.js实施。 对于at.js 1.*x*&#x200B;实施，仅当访客的浏览器不阻止第三方Cookie时，此功能才为true。

## 访问和共享QA URL {#section_1C59BAA247B247BDB125D1BE8EAD4547}

通过活动QA链接，您和您的团队可以在活动上线之前查看网站上的各个活动体验。 QA流量与实时流量分开报告，因此测试不会影响实时报表。

1. 在活动的&#x200B;**[!UICONTROL 概述]**&#x200B;页面中，单击&#x200B;**[!UICONTROL 活动QA]**。

   “概述”页面![&#128279;](../assets/activity-qa.png)的“活动位置”部分中的活动QA按钮

1. 设置&#x200B;**[!UICONTROL 匹配受众规则以查看体验]**&#x200B;以选择测试人员是否必须具有受众资格。 打开以确认受众匹配可正常工作，或关闭以检查活动的外观。

   * **在：**&#x200B;测试人员必须满足定位要求才能查看体验。 对于体验定位(XT)活动，会提供单个活动URL，并且您看到的体验取决于您符合条件的定位规则。
   * **关：**&#x200B;无论您是否符合条件，链接都会显示体验。 在QA过程中，您可以随时在这两个设置之间进行切换。

   ![包含两个设置以及每个体验的QA URL的活动QA窗口](../assets/activity-qa-1.png)

1. 设置&#x200B;**[!UICONTROL 显示所有其他活动的默认内容]**&#x200B;以选择页面上是否显示其他实时活动。

   * **在：**&#x200B;上。将为所有其他活动显示默认内容。 预览单独显示，不考虑同一页面/[!DNL Target]请求上的其他实时活动。
   * **关：**&#x200B;如果正在测试的活动与其他实时活动之间存在冲突，则应用[普通优先级规则](/help/main/c-activities/priority.md#priority)，这样您就可能无法看到要QA的活动。 量度会在已查看的活动中递增，但这仅限于 QA 报表环境。

1. 单击&#x200B;**[!UICONTROL 完成]**，以保存所做的更改。

1. 与组织成员共享活动链接URL以进行测试。

   每个链接URL（适用于体验A、体验B等）都从相应的体验开始用户历程。 每个体验只会生成一个 URL，即使体验涉及多个页面（模板测试或多页面测试）也是如此。

   链接永不过期，对活动或体验的更改不需要您重新发送。 但是，如果您应用与&#x200B;**[!UICONTROL 受众库]**&#x200B;不同的受众而不是编辑该活动，则会生成一个您必须再次共享的新链接。

1. 单击体验的URL，然后正常浏览您的网站以查看多个页面上的体验（如果存在多个页面）。

   您可以导航网站以查看其他页面，因为&#x200B;**[!UICONTROL 活动QA]**&#x200B;模式会在各个页面中持续存在。 对于版本2.*x*&#x200B;或更高版本的at.js实施也是如此。 对于at.js 1.*x*&#x200B;实施，仅当访客的浏览器不阻止第三方Cookie时，才会出现这种情况。

1. 要查看从活动链接URL生成的报表，请访问活动的&#x200B;**[!UICONTROL 报表]**&#x200B;页面，单击&#x200B;**[!UICONTROL 设置]**&#x200B;图标（![icon_gear图像](assets/icon_gear.png)），然后从&#x200B;**[!UICONTROL 环境]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL QA模式流量]**。

   报表设置的“环境”列表中的![QA模式流量选项](../assets/activity-qa-2.png)

## 退出活动QA模式

**[!UICONTROL 活动QA]**&#x200B;模式会持续存在，直到您退出为止。 在&#x200B;**[!UICONTROL 活动QA]**&#x200B;中浏览网站后，您将一直处于QA模式，直到[!DNL Target]会话过期或强制自己退出为止。 您必须先退出，然后才能像普通访客一样查看您的网站。

### at.js 2.*x*

如果您的网站部署了at.js 2.*x*，请使用[Target QA书签](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md)强制自己退出&#x200B;**[!UICONTROL 活动QA]**。 在网站上加载具有空值的页面（如下一节所述），在部署at.js 2.*x*&#x200B;时，*不会*&#x200B;从浏览器中删除QA Cookie。

### at.js 1.*x*

如果网站部署了at.js 1.*x*，则除了使用[Target QA书签](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md)之外，您还可以手动强制自己退出，方法是在网站上加载一个页面，并将`at_preview_token`参数设置为空值。 例如：

`https://www.mysite.com/?at_preview_token=`

### [!DNL Adobe Experience Platform Web SDK]

如果您的站点部署了[[!UICONTROL Platform Web SDK]](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hans){target=_blank}，则可以通过在站点上加载将`at_qa_mode`参数设置为空值的页面来手动强制自己退出。 例如：

`https://www.mysite.com/?at_qa_mode=`

## 注意事项 {#section_B256EDD7BFEC4A6DA72A8A6ABD196D78}

### 可用性和限制 {#availability}

+++ Automated Personalization体验预览URL

**[!UICONTROL 活动QA]**&#x200B;现在可用于所有[!DNL Target]活动类型，因此不再需要“使用体验预览URL预览Automated Personalization活动”功能。

+++

+++ 将Analytics作为报表源(A4T)

**[!UICONTROL 活动QA]** URL可用于将[Analytics作为报表源](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活动。 使用&#x200B;**[!UICONTROL 活动QA]**&#x200B;执行QA时生成的点击量，流向与活动数据流动相同的报表包，即使在活动上线之后。

+++

+++ 已存档或已结束的活动

**[!UICONTROL 活动QA]**&#x200B;不显示已存档活动或已超过其结束日期的活动内容。 如果取消激活已结束的活动，则必须再次保存该活动，以便&#x200B;**[!UICONTROL 活动QA]**&#x200B;正常工作。

+++

+++ 导入的活动

导入到[!DNL Target Standard/Premium]（例如，从[!DNL Target Classic]）中的活动不支持QA URL。

+++

+++ 自动分配和推荐模型

在&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 推荐]**&#x200B;活动中，模型不受&#x200B;**[!UICONTROL 活动QA]**&#x200B;中捕获的访问的影响。

+++

### 链接和浏览 {#links-and-browsing}

+++ 具有“URL is”条件的活动

如果在基于表单的编辑器[&#128279;](/help/main/c-experiences/form-experience-composer.md)中的[细化或可视化体验编辑器](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)中的页面交付选项中创建活动时指定了“URL is”，则QA URL不起作用，因为&#x200B;**[!UICONTROL 活动QA]**&#x200B;会附加URL参数。 要解决此问题，请单击 QA URL 以转到您的网站，并从该 URL 中删除附加的参数，然后再加载新的 URL。

+++

+++ 阻止第三方Cookie的浏览器(at.js 1.*x*)

如果您有at.js 1.*x*，则在您使用Safari或其他阻止第三方Cookie的浏览器时，**[!UICONTROL 活动QA]**&#x200B;模式不会在页面之间持续存在。 在这些情况下，您必须将预览参数添加到您导航到的每个URL。 如果您实施了[CNAME](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/implement-cname-support-in-target.html?lang=zh-Hans){target=_blank}，则同样如此。

+++

+++ 具有多个体验受众的活动

如果活动使用多个体验受众（例如，同一活动中同时包含一个美国网站和一个英国网站），则不会为这四种组合（体验A/美国网站、体验A/英国网站、体验B/美国网站、体验B/英国网站）生成QA链接。 仅创建两个QA链接（体验A和体验B），并且用户必须具备查看该页面的相应受众的资格。 英国QA人员看不到美国网站。

+++

+++ 多页面活动

**[!UICONTROL Target QA模式]** UI仅显示多页面活动中体验的第一个URL。 假设您要创建一个历程测试，并从URL1移动到URL2。 但是，如果要单独转到URL2，请复制为URL1提供的所有URL参数，并在放置“？”后将其应用于URL2， 如您在URL1中所见。

+++

### 预览未加载的链接 {#preview-not-loading}

+++ 保存的活动过多

如果帐户中保存的活动过多，则可能无法加载已保存活动的&#x200B;**[!UICONTROL 活动QA]**&#x200B;预览链接。 重试这些预览链接。 为防止此问题重复出现，请存档不再主动使用的已保存活动。

+++

+++ 双重编码的预览参数

所有 `at_preview` 参数和值均已进行 URL 编码。 大多数时候，一切都会按预期运行。 但是，有些客户使用负载平衡器或Web服务器来尝试再次对查询字符串参数进行编码。

使用此双重编码时，[!DNL Target]在尝试对`at_preview_token`进行解码时无法提取正确的令牌值，因此预览不起作用。

[!DNL Adobe]建议您与IT团队联系，以确保所有预览参数均被转换，以便这些值不会发生任何形式的转换。

下表列出了可在域中列入允许列表的参数：

| 参数 | 类型 | 值 | 描述 |
|--- |--- |--- |--- |
| `at_preview_token` | 加密的字符串 | 必填；没有默认值 | 加密实体，其中包含可以在QA模式下执行的营销活动ID列表。 |
| `at_preview_index` | 字符串 | 留空 | 参数格式为`<campaignIndex>`或`<campaignIndex>_< experienceIndex>`<br>两个索引均以1开头。 |
| `at_preview_listed_activities_only` | 布尔 (true/false) | 默认值：false | 如果为“true”，则会处理 `at_preview_index` 参数中指定的所有营销活动。<br>如果为“false”，则会处理页面中的所有营销活动，即使未在预览令牌中指定这些营销活动也是如此。 |
| `at_preview_evaluate_as_true_audience_ids` | 字符串 | 留空 | 应始终（在定位和报告级别）在[!DNL Target]请求的范围内评估为“true”的区段ID的下划线分隔(“_”)列表。 |
| `_AT_Debug` | 字符串 | 窗口或控制台 | 控制台日志记录或新窗口。 |
| `adobe_mc_ref` |  |  | 可将默认页面的引荐 URL 传递到新页面。 如果使用了 `AppMeasurement.js` 版本 2.1（或更高版本），则 [!DNL Adobe Analytics] 会将此参数值用作新页面上的引荐 URL。 |
| `adobe_mc_sdid` |  |  | 将[!DNL Supplemental Data Id] (SDID)和[!DNL Experience Cloud Org Id]从默认页面传递到新页面。 通过传递这些ID，Target **(A4T)的** Analytics可以将默认页面上的[!DNL Target]请求与新页面上的[!DNL Analytics]请求“拼合”在一起。 |

+++

## Target JavaScript库[!UICONTROL QA模式]兼容性 {#compatibility}

[!DNL Target]支持以下JavaScript库：

* [at.js 1.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=zh-Hans)
* [at.js 2.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=zh-Hans)
* [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hans)

下表列出了各种活动类型，并指示每个库是否支持&#x200B;**[!UICONTROL 活动QA]**&#x200B;模式：

| 活动类型 | at.js 1.x | at.js 2.x | Platform Web SDK |
| --- | --- | --- | --- |
| **[!UICONTROL A/B 测试]** | 是 | 是 | 是 |
| **[!UICONTROL 自动分配]** | 是 | 是 | 是 |
| **[!UICONTROL Auto-Target（自动定位）]** | 是 | 是 | 是 |
| **[!UICONTROL Automated Personalization]** (AP) | 是 | 是 | 是 |
| **[!UICONTROL 体验定位]** (XT) | 是 | 是 | 是 |
| **[!UICONTROL 多变量测试]** (MVT) | 是 | 是 | 是 |
| **[!UICONTROL 推荐]** | 是 | 是 | 是 |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-activity-qa-activity-qa.md}}
