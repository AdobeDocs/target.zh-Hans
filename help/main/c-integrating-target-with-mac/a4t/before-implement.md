---
keywords: 推荐
description: 了解Analytics for [!DNL Target] (A4T)的实施要求以及在实施此集成之前需要考虑的事项。
title: 使用at.js实施A4T之前
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 8%
---
# 使用at.js实施Analytics for Target (A4T)之前 {#before-implement-a4t}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解在使用at.js实施[!DNL Analytics for Target] (A4T)之前要查看的库版本、设置步骤和数据收集更改。

>[!ENDSHADEBOX]

启用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源，会改变数据收集过程的几个方面。 查看以下部分有助于确定是否使用该集成以及评估其对报表流程的影响。

>[!NOTE]
>
>此页面仅适用于at.js实施。 有关使用[!DNL Adobe Experience Platform Web SDK]实施&#x200B;**[!UICONTROL Analytics for Target]** (A4T)的信息，请参阅Experience Platform Web SDK[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=zh-Hans){target=_blank}中的Adobe Analytics for Target (A4T)日志记录。

## 实施要求 {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

A4T集成需要以下库版本或更新版本。 所需的版本取决于重定向选件是否与A4T一起使用，并且各行遵循操作顺序。

| 库 | 没有重定向选件 | 使用重定向选件 |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0+ 和 at.js 2.x+ 不再适用于 2.5.0 之前的访客 API 版本，无法传递 Adobe Audience Manager (AAM) 参数。

>[!NOTE]
>
>列出的版本是实施A4T所需的&#x200B;**最低**&#x200B;个at.js版本。 [!DNL Target]团队仅维护两个版本的[!DNL at.js]：当前版本和当前版本的上一个版本。 根据需要升级[!DNL at.js]以运行支持的版本。 有关每个版本的更多信息，请参阅[at.js版本详细信息](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。

[Analytics for Target实施](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)中提供了库的下载和部署说明。 有关使用[!DNL Platform Web SDK]实现A4T的信息，请参阅[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hans){target=_blank}。

## 设置 {#provisioning}

选择[!DNL Analytics]作为报表源时，会在新活动上启用集成。 完成此页面上所述的实施更改后，现有的活动不受影响。

将[!DNL Analytics]设置为[!DNL Target]的报表源包括几个实施步骤，然后是设置步骤。 建议在实施之前阅读整个过程。 完成这些步骤后，为帐户启用集成后，[!DNL Analytics]即可用作报表源。

>[!IMPORTANT]
>
>必须先为集成配置帐户，然后才能使用A4T。 要请求配置，请使用[Marketing Cloud集成配置表单](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。 配置过程可能最多需要 5 个工作日。

### 共享受众 {#shared-audiences}

设置表单包含“**[!UICONTROL 您请求设置]**？”下的&#x200B;**[!UICONTROL 共享受众]**&#x200B;选项。 在填写表单之前，请注意以下信息。

![申请表单](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

请求&#x200B;**[!UICONTROL 共享受众]**&#x200B;可使&#x200B;**[!UICONTROL Target]**&#x200B;和&#x200B;**[!UICONTROL Adobe Audience Manager]** (AAM)共享信息，在本例中是共享受众。

>[!IMPORTANT]
>
>**[!UICONTROL Target]**&#x200B;与AAM之间的集成需要额外付费。 AAM中的每个&#x200B;**[!UICONTROL Target]**&#x200B;调用均需计费。

## 数据收集更改 {#data-collection-changes}

以下各节将介绍该集成如何影响访客识别、[!DNL Analytics]数据的延迟以及A4T所依赖的补充ID。

### 访客 ID 服务 {#visitor-id-service}

[!DNL Visitor ID service]在整个[!DNL Adobe Experience Cloud]中创建共享[!DNL Visitor ID]。 它不会替换[!DNL Target] mboxPC ID或[!DNL Audience Manager] UUID，但会替换[!DNL Analytics]识别新访客的方式。 正确设置服务后，返回[!DNL Analytics]的访客也由其旧[!DNL Analytics] ID标识。 此外，[!DNL Target] mboxPCid将保持不变，因此在升级到[!DNL Visitor ID service]时不会丢失[!DNL Target]访客配置文件数据。

[!DNL Visitor ID service]必须在[!DNL Analytics]和[!DNL Target]页面代码之前执行。 确保`VisitorAPI.js`出现在所有其他[!DNL Experience Cloud]解决方案的标记上方。

### 延迟 {#section_9489BE6FD21641A4844E591711E3F813}

启用集成后，[!DNL Analytics]延迟会额外增加5-10分钟。 通过增加，可将来自[!DNL Analytics]和[!DNL Target]的数据存储在同一点击中，从而能够按页面和网站区域划分活动。

此增长反映在所有[!DNL Analytics]服务和工具中，包括实时流和实时报表，并适用于以下场景：

* 对于实时流、实时报表和API请求以及流量变量的当前数据，只有具有补充数据ID的点击才会延迟。
* 对于有关转化量度、已完成的数据和数据馈送的当前数据，所有点击将额外延迟5至7分钟。

实施[!DNL Experience Cloud]访客ID服务后，即使未完全实施集成，滞后的时间也会开始增加。

### 补充 ID {#section_2C1F745A2B7D41FE9E30915539226E3A}

为使A4T正常工作，A4T活动用于交付内容或记录目标量度的每个[!DNL Target]调用必须具有共享补充ID的相应[!DNL Analytics]点击。

包含来自[!DNL Analytics]和[!DNL Target]的数据的点击带有补充数据ID。 此ID在[Adobe Experience Cloud调试器](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=zh-Hans)中作为`sdid`参数可见，例如`sdid=2F3C18E511F618CC-45F83E994AEE93A0`。 只要满足以下条件，就会生成ID：

* 已实施访客ID服务。

当[疑难解答](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)时，请确认[!DNL Analytics]点击中存在补充ID。

## 客户端Analytics日志 {#client-side}

当at.js、[!DNL Experience Cloud Visitor ID Service]和appMeasurement.js均位于页面上时，只要页面中包含正确的补充ID，[!DNL Analytics]和[!DNL Target]就会在后端正确地拼合事件，以用于报告和分析目的。 A4T无需执行其他操作即可正常运行。

在某些情况下，可能需要更好地控制将与[!DNL Target]相关的分析数据发送到[!DNL Analytics]的时间和方式。 例如，内部分析工具可用于内部目的，而数据也必须通过该工具发送到[!DNL Analytics]，以便组织的其他成员可以继续使用[!DNL Analytics]作为可视化报表源。 有关详细信息，请参阅在at.js的[实施步骤](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277)的所有网站页面上引用at.js的步骤。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
