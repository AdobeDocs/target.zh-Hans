---
keywords: A4T；Adobe Analytics；基于Analytics的活动；Analytics报表包；报表包；Analytics Target集成；配置报表包；at.js；atjs；adobe experience platform web sdk；aep web sdk；平台web sdk
description: 了解在Adobe [!DNL Target]和Adobe Analytics中为[!DNL Target] (A4T)实施Analytics所需的步骤。
title: Analytics for [!DNL Target]实施
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Analytics for [!DNL Target]实施 {#a4t-implementation}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解使用[!DNL Adobe Experience Platform Web SDK]或at.js实施[!DNL Analytics for Target] (A4T)的步骤。

>[!ENDSHADEBOX]

将[!DNL Adobe Analytics]实施为[!DNL Adobe Target] (A4T)的报表源需要多个步骤。 这些步骤取决于是使用[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=zh-Hans)还是使用at.js实施A4T。

## ![Adobe Experience Platform Web SDK徽章](/help/main/assets/platform.png)适用于Adobe Experience Platform Web SDK的实施步骤 {#platform}

以下步骤可将集成部署到使用Platform Web SDK的站点。

1. 请求配置[!DNL Analytics]和[!DNL Target]。 必须在实施A4T之前配置帐户。 [使用此表单请求设置](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. 设置用户权限。 必须先满足用户帐户要求，然后才能在[!DNL Target]中创建基于[!DNL Analytics]的活动。 请参阅[用户权限要求](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

1. 使用边缘配置工具在[!DNL Adobe Experience Platform]中创建Edge配置。 有关配置，请参阅[创建和配置数据流](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=zh-Hans#)。

1. 在网站页面上[安装](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=zh-Hans)和[配置](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=zh-Hans)平台Web SDK。 SDK提供了[!DNL Target]个体验，并将[!DNL Analytics]应用于跟踪和分析。

1. 启用报表选项。 在[!DNL Target] UI中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 报表]**，然后选择每个活动的&#x200B;**[!UICONTROL Select]**&#x200B;或&#x200B;**[!UICONTROL Adobe Analytics]**。

   * 每个活动&#x200B;**[!UICONTROL Select]**&#x200B;允许在每个活动创建后在[!DNL Target]和[!DNL Analytics]之间进行选择。
   * **[!UICONTROL Adobe Analytics]**&#x200B;将[!DNL Analytics]设置为已创建的所有活动的报表源。

## ![at.js徽章](/help/main/assets/atjs.png)适用于at.js的实施步骤 {#section_73961BAD5BB4430A95E073DE5C026277}

以下步骤可将集成部署到使用at.js的网站。 所需的库版本列在[实施要求](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A)中。

1. 请求配置[!DNL Analytics]和[!DNL Target]。 在将[!DNL Analytics]实施为[!DNL Target]的报表源之后，必须配置该帐户。 [使用此表单请求设置](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. 设置用户权限。 必须先满足用户帐户要求，然后才能在[!DNL Target]中创建基于[!DNL Analytics]的活动。 请参阅[用户权限要求](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

1. 实施Experience Cloud访客ID服务，该服务在[!DNL Adobe Experience Cloud]解决方案中标识用户。 实施或迁移到所需版本的Experience Cloud访客ID。

   有关设置说明，请参阅&#x200B;*Experience Cloud访客ID服务*&#x200B;文档中的[为Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=zh-Hans)实施Experience Cloud ID服务。

1. 更新 AppMeasurement for JavaScript 或 s_code。 实施或迁移到所需版本的appMeasurement.js。

   有关新的实施，请参阅&#x200B;*JavaScript实施指南*&#x200B;中的[Analytics实施概述](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=zh-Hans)。 有关迁移，请参阅同一指南中的[迁移到AppMeasurement for JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=zh-Hans)。

1. 下载并更新at.js。 使用生产帐户实施或迁移到所需版本的at.js。 无需在代码中进行修改。

1. 托管at.js。 如果以前部署了at.js，请将现有文件替换为更新版本。 否则，需将该文件与访客ID服务以及JavaScript文件的AppMeasurement一起托管。 这些文件必须托管在网站所有页面都可以访问的Web服务器上。 下一步需要这些文件的路径。

1. 在所有网站页面上引用at.js。 通过将下面一行代码添加至每个页面的标记中，将at.js包含在VisitorAPI.js下：

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   必须先加载VisitorAPI.js，然后再加载at.js。 更新现有at.js文件后，验证加载顺序。

   默认情况下，从页面传递的SDID会在后端自动将[!DNL Target]和[!DNL Analytics]请求拼合在一起。 还可以控制如何以及何时将与[!DNL Target]相关的分析数据发送到[!DNL Analytics]进行报告。 要选择禁用默认拼接，请使用以下方法之一。 低于2.1的at.js版本不支持它们。

   +++ 为每个请求发送有效负载（全局设置）

   通过&#x200B;**window.targetGlobalSettings**&#x200B;设置&#x200B;**analyticsLogging = client_side**。

   例如：

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   此设置具有全局效果：at.js进行的每次调用都会在[!DNL Target]请求中发送&#x200B;**analyticsLogging： &quot;client_side&quot;**，并且为每个请求返回分析有效负载。 返回的有效负载具有以下格式：

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   然后，可以通过[数据插入API](https://helpx.adobe.com/cn/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)将该有效负载转发到[!DNL Analytics]。 对于自动分配和自动定位活动，还必须转发sessionId。 有关详细信息，请参阅&#x200B;*Adobe Target SDK*&#x200B;指南中的[Analytics for Target (A4T)报表](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=zh-Hans){target=_blank}。

   +++

   +++ 为单次调用发送有效负载（按需）

   如果不希望进行全局设置并且想要使用按需方法，请使用at.js函数[getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank}并传递&#x200B;**analyticsLogging： &quot;client_side&quot;**。 仅为此调用返回分析有效负载，[!DNL Target]后端不会将有效负载转发到[!DNL Analytics]。 使用此方法时，仅在指定了有效负载时返回该有效负载，默认情况下不会为每个at.js [!DNL Target]请求返回该有效负载。

   例如：

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   此调用会调用一个响应，可从其中提取分析有效负载。 响应如下所示：

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   然后，可以通过[数据插入API](https://helpx.adobe.com/cn/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)将该有效负载转发到[!DNL Analytics]。

   +++

1. 验证实施。 更新JavaScript库后，加载页面以确认[!DNL Target]调用中的`mboxMCSDID`参数值与[!DNL Analytics]页面查看调用中的`sdid`参数值匹配。 在单页应用程序(SPA)中，确认匹配尤为重要，因为此类应用程序的调用顺序并不总是可预见的。

   >[!NOTE]
   >
   >A4T需要匹配这些值才能正常工作。

1. （可选）删除之前的集成代码。 Adobe建议删除以前的集成，以简化实施并消除解决系统之间差异的需要。 可以删除为以前的SC与T&amp;T集成部署的任何代码，包括`mboxLoadSCPlugin`。

1. 启用报表选项。 在[!DNL Target] UI中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 报表]**，然后选择每个活动的&#x200B;**[!UICONTROL Select]**&#x200B;或&#x200B;**[!UICONTROL Adobe Analytics]**。

   * 每个活动&#x200B;**[!UICONTROL Select]**&#x200B;允许在每个活动创建后在[!DNL Target]和[!DNL Analytics]之间进行选择。
   * **[!UICONTROL Adobe Analytics]**&#x200B;将[!DNL Analytics]设置为已创建的所有活动的报表源。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
