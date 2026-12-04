---
keywords: a4t;analytics;analytics for target;analytics 报表源;adobe analytics 作为 target 的报表源;atjs;at.js;adobe experience platform web sdk;平台 web sdk;平台 sdk
description: 使用[!DNL Analytics] for [!DNL Target] (A4T)创建基于[!DNL Analytics]转化指标和受众区段的活动，并使用[!DNL Analytics]报表检查结果。
title: A4T入门
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# A4T入门 {#get-started-a4t}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解什么是[!DNL Analytics for Target] (A4T)，它给活动报告带来了什么，哪些活动类型支持它，以及A4T报告如何在[!DNL Target]中显示。

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T)是一种跨解决方案的集成，它允许[!DNL Target]活动依赖[!DNL Analytics]转化指标和受众区段，并允许在[!DNL Analytics]报表中检查结果。 当[!DNL Analytics]是活动的报表源时，该活动的报表和分段完全依赖于[!DNL Analytics]数据收集。

## 概述 {#section_92B66069210C40DBA937790E8CC596CF}

[!DNL Analytics]与[!DNL Target]之间的[!DNL Analytics for Target]集成为优化程序提供了分析和省时的工具。

在[!DNL Target]中使用[!DNL Analytics]数据可提供三个主要好处：

* 营销人员可随时将[!DNL Analytics]成功量度或报表区段应用于[!DNL Target]活动报表，因此并非所有内容都需要在活动运行之前指定。
* 单个数据源可删除在两个不同的系统中收集数据时发生的差异。
* 现有的[!DNL Analytics]实施会收集所有必需的数据，因此，mbox不需要仅在页面上实施才能收集报表的数据。

所有[!DNL Analytics]量度（包括自定义量度和计算量度）在[!DNL Target]中以及[!DNL Analytics]中的&#x200B;**[!UICONTROL 目标活动]**&#x200B;报表中均可用。 唯一例外是&#x200B;**[!UICONTROL 提升度和置信度]**&#x200B;的计算指标，不支持这些指标。 [!DNL Analytics]中可用的任何区段也可以应用于这两个解决方案。 量度或受众可在活动开始后、甚至可在活动完成后应用于[!DNL Target]中的报表。

分类期过后，从网站收集数据大约一小时后，数据就会显示在这些报表中。 报表中的所有量度、区段和值都来自设置活动时选择的报表包。

使用at.js和[!DNL Adobe Experience Platform Web SDK]的A4T的实现在[Analytics for [!DNL Target] 实现](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)中进行了描述。

## 注意事项 {#a4t-considerations}

在使用A4T作为活动的报表源之前，请查看以下几点：

* 将[!DNL Analytics]用作[!DNL Target]的报表源需要用户和公司都有权访问[!DNL Analytics]和[!DNL Target]。 若要获得任一解决方案，请[联系客户代表](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。
* 为每个活动设置报表源。 [!DNL Target]继续收集用于报表的数据，因此，当活动基于[!DNL Target]收集的数据时，[!DNL Target]数据仍然可用。
* 每个活动使用一个报表源。 无法从两个源为同一活动收集数据。
* 使用A4T时，活动可用的所有成功量度都是[!DNL Analytics]量度。 而使用at.js时，目标量度可以基于mbox调用。 例如，[!DNL Target]现成的点击跟踪功能可与A4T一起使用，因此无需实施[!DNL Analytics]点击跟踪代码。
* 在[!DNL Target] UI中，A4T活动的报表显示[!DNL Analytics]数据。 例如，**[!UICONTROL 访客]**&#x200B;指标是[!DNL Analytics] **[!UICONTROL 访客]**&#x200B;指标，而不是[!DNL Target] **[!UICONTROL 访客]**&#x200B;指标，后者现在称为&#x200B;**[!UICONTROL 参加者]**。 此差异对于基本流量量度（**[!UICONTROL 访客数]**、**[!UICONTROL 访问次数]**、**[!UICONTROL 页面查看次数]**）和转化量度最为显着。
* 现有[!DNL Target]活动继续使用[!DNL Target]数据收集，启用A4T不会影响它们。
* 一个活动只能在A4T中使用一个基于mbox的量度。
* 从[!DNL Target]到[!DNL Analytics]的服务器到服务器调用将活动和体验信息发送到[!DNL Analytics]。 该集成没有为[!DNL Target]或[!DNL Analytics]添加服务器调用。

  在某些情况下，从[!DNL Target]到[!DNL Analytics]的分类失败，因此活动不会在[!DNL Analytics]中显示数据。 有关疑难解答，请参阅[Analytics与Target集成(A4T)疑难解答](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)。 如需进一步帮助，[请联系客户关怀团队](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。

## 支持的活动类型 {#section_F487896214BF4803AF78C552EF1669AA}

下表列出了支持带有[!DNL Adobe Experience Platform Web SDK]或at.js的A4T的活动类型：

| 活动类型 | A4T兼容 | 注释 |
|--- |--- |--- |
| [使用手动流量拆分的 A/B 活动](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |  |
| [使用自动分配的 A/B 活动](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 | 请参阅[自动分配和自动锁定活动支持 A4T](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)。 |
| [使用自动锁定的 A/B 活动](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 是 | 自动定位活动支持A4T适用于[!DNL Platform Web SDK]和at.js。 |
| [体验定位 (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |  |
| [多变量测试 (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 是 | **[!UICONTROL 元素贡献]**&#x200B;报表需要一个基于mbox的目标量度。 **[!UICONTROL 元素贡献]**&#x200B;报表当前不支持[!DNL Analytics]量度。 |
| [Automated Personalization (AP) 活动](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 否 |  |
| [推荐活动](/help/main/c-recommendations/recommendations.md) | 是 |  |
| [使用重定向产品建议的任意活动](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | 是 |  |

并非所有活动类型都支持A4T，因此请保留或实施重要的转化mbox，如`orderConfirmPage` mbox。

## A4T 报表示例 {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T报告在[!DNL Target]中可用，它们也可以在[!DNL Analytics]中打开。

要在[!DNL Target]中查看A4T报表，请单击&#x200B;**[!UICONTROL 活动]**，单击使用[!DNL Analytics]作为其报表源的活动，然后单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。

>[!NOTE]
>
>位于&#x200B;**[!UICONTROL 活动]**&#x200B;页面顶部的&#x200B;**[!UICONTROL 报告Source]**&#x200B;下拉列表仅显示使用A4T的活动。

要在报表的&#x200B;**[!UICONTROL 表视图]**&#x200B;和&#x200B;**[!UICONTROL 图形视图]**&#x200B;之间切换，请单击报表右上角的相应图标。

下图显示了A4T报表的&#x200B;**[!UICONTROL 图形视图]**，其中&#x200B;**[!UICONTROL 报表量度]**&#x200B;下拉列表显示了可用的[!DNL Analytics]目标量度：

![A4T报表的图形视图，其报表量度下拉列表在Analytics目标量度列表中打开](assets/a4t_report_graph2.png)

下图显示了 A4T 报表的“**[!UICONTROL 表格视图]**”：

![A4T报表的表视图，其中包含每个体验的独特访客数、转化率、提升度和置信度列](assets/a4t_report_graph1.png)

要在[!DNL Analytics]而不是[!DNL Target]中查看报告，请单击报告顶部的&#x200B;**[!UICONTROL 在Analytics中查看]**。

## 分析最佳实践教程 {#section_3438E6E77A464424B717A4FD333B84B2}

由[!DNL Adobe Experience League]提供的[Analytics和Target：分析最佳实践](https://express.adobe.com/page/Lo3Spm4oBOvwF/)教程涵盖了A4T数据的分析。

## 培训视频

以下视频包含有关本页概念的更多信息。

### Analytics for Adobe Target (A4T) (4:32) ![概述徽章](/help/main/assets/overview.png)

此视频介绍如何使用[!DNL Analytics]作为[!DNL Target]中的报表源，以推动对优化程序的分析。 它涵盖：

* A4T是什么以及为何使用它
* A4T的工作原理
* A4T的先决条件

>[!VIDEO](https://video.tv.adobe.com/v/3421723?captions=chi_hans)

### Analytics/Adobe Target集成(A4T) (40:33) ![教程徽章](/help/main/assets/tutorial.png)

此视频是“[办公时间](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)”的录像，“办公时间”是Adobe客户关怀团队发起的一项计划。 它涵盖：

* 如何设置集成并验证其是否有效
* 集成的工作原理
* 在Analytics中使用的理想报表
* 关于 A4T 的常见问题解答

[Analytics/Target集成(A4T)办公时间](https://helpx.adobe.com/cn/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics for [!DNL Target] 实施](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)：包含适用于 at.js 和平台 Web SDK 的实施信息。
>* [重定向产品建议 - A4T 常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [什么是 Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=zh-Hans)：包含有关 Platform Web SDK 的概述信息。
>* [Target 概述](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=zh-Hans)：包含特定于 [!DNL Target] 和 [!DNL Platform Web SDK] 的信息。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
