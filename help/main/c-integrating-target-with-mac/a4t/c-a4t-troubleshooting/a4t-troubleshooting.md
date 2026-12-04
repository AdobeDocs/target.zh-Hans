---
keywords: Analytics 跟踪服务器;A4T;Analytics 区段;报表包;数据不正确;孤立;SDID;VisitorAPI.js;mboxMCSDID;虚拟;未指定
description: 探索客户在使用Analytics for [!DNL Target] (A4T)时遇到的常见问题。
title: 为 Analytics 与 [!DNL Target] Target 集成 (A4T) 排除故障
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: c04999d0bbdbac0ce3d84af43bf39c591aa757e4
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 23%
---
# 为 Analytics 与 [!DNL Target] Target 集成 (A4T) 排除故障 {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何解决将[!DNL Adobe Analytics]用作[!DNL Adobe Target] (A4T)的报表源时出现的常见问题。

>[!ENDSHADEBOX]

本页介绍A4T遇到的常见问题，以及针对每个问题执行的原因或检查。 以下每个问题都以简短答案开头。 展开问题以了解详细信息。


+++ 活动在Analytics中列为“未指定”

**分类未完成、报表包尚未有点击或分类调用失败。**

多种原因可能会导致数据显示为“未指定”：

* [!DNL Target]中的分类尚未完全处理。 分类通常在首次保存后的24到72小时内完成。
* 报表包不包含任何数据，但[!DNL Target]已尝试对点击进行分类。 在发生首次点击之前，[!DNL Target] 将一直无法对数据进行分类。 请确保报表包中至少有一次点击。
* 从 [!DNL Target] 向 [!DNL Analytics] 的分类调用失败。 [请联系客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)，以获取帮助。

如果“未指定”行按&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;维度划分并且它未列出任何活动ID，则所有内容均已正确分类。 如果列出了活动ID，则会显示分类问题。

>[!NOTE]
>
>数据有时在报表中正确显示，然后转换为“未指定”，因为添加的新活动尚未完成分类。 分类通常在首次保存后的24到72小时内完成。
>
>列为“未指定”时，不会丢失任何数据。 运行分类后，数据会正确分配到相应的活动或体验。

+++

+++ A4T活动报表中包含许多事件的“未指定”行

**对于不特定于[!DNL Target]的量度应发生这种情况。**

可以在报表中显示&#x200B;**[!UICONTROL 未指定]**&#x200B;事件行，具体取决于用于显示数据的指标。

通常，在报表中选择了不特定于[!DNL Target]的常见量度（例如，**[!UICONTROL 页面查看次数]**、**[!UICONTROL 访问次数]**&#x200B;或&#x200B;**[!UICONTROL 独特访客]**）时，将显示此行。 在这种情况下，**[!UICONTROL 未指定]**&#x200B;行包括与[!DNL Target]活动无关联的所有页面查看次数、访问次数和独特访客。

该行没有与[!DNL Target]关联的信息（例如，没有访客、访问次数或展示次数）。 有关详细信息，请参阅报表[&#128279;](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=zh-Hans)中的“未指定”、“无”、“其他”和“未知”。

在报表中选择特定于[!DNL Target]的量度时，不显示&#x200B;**[!UICONTROL 未指定]**&#x200B;行。 完全避免报表中的行的唯一方法是在从该页面发送的每个请求上设置[!DNL Target]调用，这既不常见，也非必要。

+++

+++ 预计收入提升量度显示的数据不正确

**提升度和置信度仅在[!DNL Target]报表中可用。**

提升度和置信度详细信息在[!DNL Analytics]中不可用。 但是，它们在[!DNL Target]报表中可用。

+++

+++ 活动未显示在Analytics报表中

**必须指定[!DNL Analytics]跟踪服务器。**

A4T活动需要指定[!DNL Analytics]跟踪服务器。 请参阅[使用Analytics跟踪服务器](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)，以确保跟踪服务器设置正确。

>[!NOTE]
>
>在使用at.js版本0.9.1（或更高版本）创建活动期间，无需指定跟踪服务器。 at.js库自动将跟踪服务器值发送到[!DNL Target]，因此&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上的&#x200B;**[!UICONTROL 跟踪服务器]**&#x200B;字段在创建活动期间可以留空。

+++

+++ Analytics区段未显示在Target中

**检查对[!DNL Analytics]和[!DNL Target]的权限和访问权限。**

确保在创建A4T活动之前已设置以下权限：

* [!DNL Adobe Analytics]中Web服务访问组的成员资格，以便能够使用[!DNL Analytics]作为[!DNL Target]的报表源。
* 一个或多个有权访问[!DNL Analytics]和[!DNL Target]的[!DNL Experience Cloud]组的成员资格。
* [!DNL Analytics]和[!DNL Target]显示在左侧导航的“营销应用程序”部分中。

有关详细信息，请参阅[A4T的权限](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

+++

+++ 跳出率、跳出数和退出量度在报表中显示为正

**这是一个已知问题。 提升显示为指标为正数。**

这些指标在报表中显示为正值是已知问题。

尽管这些指标为负数，但提升度在[!DNL Target]报表中显示为正数。 例如，即使目标是跳出率较低，但跳出率较高会显示为提升度最高的入选者。 在根据报告做出决策时，请注意这些指标以及类似的指标，并了解是增加还是减少是更可取。

+++

+++ 必需的报表包未显示

**仅列出为A4T配置的报表包。**

[!DNL Target Standard/Premium] 中显示的报表套件列表是已经为 [!DNL Analytics] 配置作为 [!DNL Target] 报表源 (A4T) 的报表套件列表。 并非每个可用报表包都一定会列出。

当使用多个报表源时，报表包还必须存在于[!DNL Target]中设置的默认报表源中。 如果报表包不在默认报表源中，则不会显示报表包。

如果报表包仍未列出，请联系[客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以启用它。

+++

+++ 报表中的数据比预期少

**在[!DNL Target]和[!DNL Analytics]调用中，补充数据ID必须匹配。**

查看实施，尤其是在访客有资格体验的页面上，并确保[!DNL Target]和[!DNL Analytics]调用中的补充数据ID匹配。

* **at.js 1.x**：在 [!DNL Target] 调用中，补充数据 ID 包含在 `mboxMCSDID` 参数中。 在 [!DNL Analytics] 调用中，补充数据 ID 包含在 `sdid` 参数中。
* **at.js 2.x**：在 [!DNL Target] 调用中，补充数据 ID 在 HTTP 标头中作为 `experienceCloud.analytics.supplementalDataId` 的值返回。 在 [!DNL Analytics] 调用中，补充数据 ID 包含在 `sdid` 参数中。

使用[!DNL Adobe Experience Platform Debugger]最轻松地检查补充ID。 如果未安装调试程序，请参阅[Adobe Experience Platform Debugger简介](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=zh-Hans)。

![调试程序](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

如果 [!DNL Target] 调用中没有补充数据 ID，请确认 [!DNL VisitorAPI.js] 文件已在 [!DNL at.js] 之前加载。 如果 [!DNL Analytics] 调用中没有补充数据 ID，请确认 [!DNL Target] 调用是否在 [!DNL Analytics] 调用之前触发。

有关更多信息，请参阅 [Analytics for Target 实施](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation)或联系[客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
