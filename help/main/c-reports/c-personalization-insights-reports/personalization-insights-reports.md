---
keywords: 定位;AP 报告;自动个性化报告;自动定位;自动定位报告;个性化;洞察;自动化区段;常见问题解答;常见问题解答;重要属性
description: 了解如何为Automated Personalization (AP)和自动定位(AT)活动使用专用报表 — 自动化区段和重要属性。
title: 如何使用Personalization分析报表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# 开始使用[!UICONTROL Personalization Insights]报表 {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表显示哪些内容、何时可用、如何访问这些报表以及如何解释它们显示的属性。

>[!ENDSHADEBOX]

**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动的用户可以使用两个专用报表： [**[!UICONTROL 自动化区段&#x200B;]**&#x200B;报表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)和[**[!UICONTROL 重要属性]**&#x200B;报表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 它们共同提供了有关您的AP和AT活动背后的[!DNL Target]个性化模型如何个性化访客流量的更多信息。 [随机林算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)是这些模型的基础。

有两个&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报告可用：

| 报表 | 详细信息 |
|--- |--- |
| **[!UICONTROL 自动化区段]** | 不同的访客对您的AP或AT活动中的选件和体验做出的响应会有所不同。 此报表显示[!DNL Target]个性化模型定义的不同自动化区段如何响应活动中的选件和体验。 |
| **[!UICONTROL 重要属性]** | 在不同的活动中，不同的属性对模型如何决定进行个性化的重要性也大小不一。 此报表可显示影响模型的排名靠前的属性及其相对重要性。 |

报表说明[!DNL Target]个性化模型如何决定向哪个访客发送什么内容。 因此，它们仅反映AP或AT活动提供的所有流量的子区段：使用个性化模型的流量。 这些报表不会考虑控制流量或整个入选者模型提供的流量。

## 注意事项

使用&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表时，请考虑以下事项：

* AP和AT活动作为[[!DNL Target Premium] 解决方案](/help/main/c-intro/intro.md#premium)的一部分提供。 在没有 [!DNL Target Premium] 许可证的情况下，它们将不会包含在 [!DNL Target Standard] 中。

* **[!UICONTROL Personalization Insights]**&#x200B;报表仅适用于如下配置的AP和AT活动：

  * [!DNL Target]报告> **[!UICONTROL 转化]**

    例如：

    ![目标报表>转化](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics]报告> [!DNL Conversion]

    例如：

    ![Analytic Reporting >转换](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics]报表> **[!UICONTROL 使用Analytics量度]** > **[!UICONTROL 最大化访问转化率]**

    例如：

    ![使用Analytics量度>最大化访问转化率](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* 活动上线后将优化目标从收入更改为转化的活动也不受支持。

* 仅当从&#x200B;**[!UICONTROL 报表量度]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL 主要目标]**&#x200B;时，**[!UICONTROL Personalization Insights]**&#x200B;报表才可用。

* 仅[默认环境](/help/main/administrating-target/hosts.md)支持&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表。

* **[!UICONTROL Personalization Insights]**&#x200B;报告仅针对&#x200B;**[!UICONTROL 实时]**&#x200B;状态且已激活且接收流量至少15天的活动生成。

## 访问报告 {#access-the-reports}

在激活活动15天后，可以从活动的&#x200B;**[!UICONTROL 报告]**&#x200B;选项卡获得这两个报告。

1. 单击&#x200B;**[!UICONTROL 活动]**，然后从列表中单击所需的[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)或[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)活动。

   要筛选较长的活动列表，请参阅[显示报表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。

1. 单击&#x200B;**[!UICONTROL 报表]**。

   ![目标报表>转化](/help/main/c-reports/assets/personalize_report.png)

1. 将显示[Automated Personalization摘要](/help/main/c-reports/personalization-reports/reports-ap.md)或[自动定位摘要](/help/main/c-reports/personalization-reports/auto-target-summary-report.md)报告，其中提供了有关活动性能的信息，这些信息由第一个屏幕图标表示。 另外两个图标表示两个&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表： **[!UICONTROL 自动化区段]** （![自动化区段报表](/help/main/assets/icons/AutomatedSegment.svg)）和&#x200B;**[!UICONTROL 重要属性]** （![重要属性图标](/help/main/assets/icons/ViewList.svg)）。 **[!UICONTROL 自动定位]**&#x200B;具有用于&#x200B;**[!UICONTROL 摘要]**&#x200B;报告的图形视图的附加图形图标。

   >[!IMPORTANT]
   >
   >**[!UICONTROL Personalization Insights]**&#x200B;报表只有在您激活活动至少15天后才能使用。 在此初始期间，您无法访问报表或单击其图标。 15天过后，如果您的活动中有足够的个性化流量，即可使用这些报表。

   ![目标报表>转化](/help/main/c-reports/assets/personalize_report_2.png)

1. 激活活动15天后，单击要查看的报表图标。

1. 选择所需的日期范围。

   与&#x200B;**[!UICONTROL 摘要]**&#x200B;报表（性能报表）不同，**[!UICONTROL Personalization Insights]**&#x200B;仅适用于固定日期范围，您可以从&#x200B;**[!UICONTROL 预设日期范围]**&#x200B;下拉列表中访问固定日期范围。 通过这些固定日期范围，“**[!UICONTROL 个性化分析]**”可以使用足够多的数据来降低您从活动中的短生存期模式获取分析的可能性。

   您可以为日期范围选择两个设置：**结束日期**&#x200B;和&#x200B;**持续时间**。 **开始**&#x200B;日期呈灰显状态，因为它会根据您对结束日期和持续时间的选择自动更改。

1. 查看报表数据。

1. （可选）单击&#x200B;**[!UICONTROL 下载]** （![下载图标](/help/main/assets/icons/Download.svg) ）图标以[以CSV格式下载报表](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar)，以便在Excel和其他工具中进行分析。

   UI中的报表包含选择信息，而CSV下载包含其他详细信息。 每份报告的详情在其各自页面上说明。

## 解释[!UICONTROL Personalization Insights]中的属性 {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

您的AP或AT模型中使用了&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表中显示的两种类型的属性：

* Target自动收集的&#x200B;**属性：** [!DNL Target]使用基础数据集在&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;中反映的AP和AT活动中构建其个性化算法。 有关数据类型、示例属性及其&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;命名约定，请参阅[TargetPersonalization算法的数据收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。 虽然考虑了这些属性，但单个活动的模型可能不会在最终模型中使用所有这些属性。
* **传递到Target的属性：**&#x200B;请参阅[上传Target Personalization算法的数据](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)。

[!DNL Target]为您提供了多种方法来传递其他数据，以扩充在AP和AT活动中用于构建其个性化算法的基本数据集：

| 数据类型 | 描述 | 数据类型命名约定 |
|--- |--- |--- |
| 配置文件属性，包括配置文件脚本、配置文件更新 API 和页面内配置文件属性 | 您决定包括在[!DNL Target]用户配置文件中的任何信息。<br>这些信息可能来自配置文件脚本、使用配置文件更新 API 上传的信息，或 mbox 内前缀为“profile”的配置文件参数。 | `Custom - Profile - [parameter name]` |
| 页面参数（也称为“mbox参数”） | 直接通过页面代码传入的名称/值对，它们未存储在访客的配置文件中供将来使用。 | `Custom - Mbox Parameter - [parameter name]` |
| 客户属性 | 客户属性可让您通过 FTP 将访客配置文件数据上传到 Experience Cloud。 上传后，您可以在[!DNL Adobe Analytics]和[!DNL Adobe Target]中使用数据。 | `Custom - Customer Attributes - [parameter name]` |
| 共享受众（[!DNL Adobe Audience Manager]或[!DNL Adobe Analytics]） | 通过[!DNL Adobe Audience Manager]或[!DNL Adobe Analytics]创建并与[!DNL Target]共享的受众。 | `Custom - Experience Cloud Segment - [segment name]` |
| 共享受众([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | 通过[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]创建并通过目标与[!DNL Target]共享的受众。 | `Custom - Adobe Experience Platform Segment - [segment name]` |
| 共享属性([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | 通过[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]创建并通过目标与[!DNL Target]共享的属性。 此功能当前位于Beta中。 | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| 活动中的报表受众/区段 | 在“目标和量度”中进行设置期间，在AP或AT活动中定义的受众。 | `Custom - Reporting Segment - [segment name]` |

## 常见问题解答

以下问题适用于这两个&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表。

+++ 为什么我的活动还不能使用Personalization分析报表？

您的活动可能还不能使用&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表的原因包括以下几点：

* 自您激活该活动以来已经过了不到15天。
* 您的活动在指定的时间范围内没有足够的流量。 15天过后，如果您的活动中有[足够的个性化流量](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)来构建个性化模型，则可以使用报表。
* 您的活动包含收入优化目标。 目前，“**[!UICONTROL 个性化分析]**”仅适用于转化优化目标活动。 Adobe将在未来版本中添加对收入优化目标活动的支持。

+++

+++ 什么是属性？

属性是有关访客或其特定访问的信息，个性化算法使用这些信息了解如何个性化流量。 例如，属性可能是浏览器类型、位置或访问时间。

有关 [!DNL Target] 在其个性化模型中使用的属性的更多信息，请参阅[为 Target 个性化算法收集数据](/help/main/c-activities/t-automated-personalization/ap-data.md)。 有关如何将新属性上载到[!DNL Target]以在其个性化模型中使用的详细信息，请参阅[将数据导入Target的方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}。

+++

+++ 报表中的信息与CSV下载中的信息相同吗？

不相同，UI 报表包含选择的信息， 而以 CSV 格式下载的报表则包含其他详细信息。 **[!UICONTROL 自动化区段]**&#x200B;报表下载包括在UI中包含的热门区段之外的其他自动化区段，以及这些区段对您的选件或体验的执行情况。 **[!UICONTROL 重要属性]**&#x200B;报表下载包含前100个访客属性及其相对重要性，而UI仅包含前10个访客属性。

+++

+++ 我能否在自定义日期范围内查看Personalization Insights？

否. **[!UICONTROL Personalization Insights]**&#x200B;报表（**[!UICONTROL 自动化区段]**&#x200B;和&#x200B;**[!UICONTROL 重要属性]**）仅适用于固定日期范围。 通过这些固定日期范围，“**[!UICONTROL 个性化分析]**”可以使用足够多的数据来降低您从活动中的短生存期模式获取分析的可能性。 您可以选择任何结束日期的持续时间，其中活动中有足够的数据来满足持续时间。

+++

+++ Personalization Insights是如何创建的？

**[!UICONTROL 个性化分析是采用名为 MAGIX（与模型无关的全局可理解解释）的 Adobe 技术创建的，该技术正在申请专利。]** 您可以在Adobe研究团队在[arXiv.org网站](https://arxiv.org/abs/1706.07160)上发表的论文中了解有关MAGIX的更多信息。

+++

+++ 为什么转化率较低的选件或体验在特定自动化区段中接收更多流量？

在自动化区段中，您可能会看到转化率较低的选件或体验获得的访问次数更多，其潜在原因有多个：

* 对特定自动化区段的部分或全部选件或体验的查看次数较少。
* 存在容量较低的活动，在这些活动中某些产品建议或体验没有构建模型。
* 存在容量较低的活动，在这些活动中某些选件或体验的模型构建速度快于其他选件或体验。 例如，假设附加模型是在第22天构建的，而您查看的是第10天至第24天的数据。
* 针对特定选件的定位规则限制了哪些访客可以查看哪些选件或体验。
* 洞察报告中没有置信区间。 但是，如果转化率足够接近，则模型可能会提供流量，以便提高点数，但这些数字在统计上并不不同。

根据每个人的总体配置文件为其提供服务。 但是，**[!UICONTROL Personalization Insights]**&#x200B;报表对此行为进行了归纳，以便于用户理解。 因此，区段不会相互排斥，这可能会导致单个区段显示此类行为，因为同一个人可以出现在多个区段中。

+++

+++ 如何在Personalization Insights中使用这些信息？

* 发现要定位的新受众：如果您看到特定自动化区段表现良好，则可以考虑创建受众，以便将该区段重复用于其他报表。
* 测试您对哪种类型的访客对哪种体验做出响应的假设。
* 了解insight中哪些内容适用于哪些类型的访客：哪些选件对哪些访客的提升有贡献。
* 确定性能不佳的内容。
* 了解哪些属性对模型的学习方式最为关键。
* 查看个性化模型中使用的属性，并了解它们的重要性。
* 识别可以传递到[!DNL Target]的其他数据点的机会，以进一步通知您的个性化。

+++

+++ Automated Personalization (AP)和自动定位模型的数据会保留多长时间？

**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]**&#x200B;模型已针对该活动过去45天的用户行为（用户个人资料、展示事件和转化事件）进行了培训。

AP和AT模型将用户行为、培训记录和模型决策数据保留90天，以生成&#x200B;**[!UICONTROL 分析]**&#x200B;报告。 90天后，将丢弃培训记录和模型决策。 AP和AT模型还会在两年内保留汇总的体验和选件级别的展示和转化数据，以用于报表目的。 此数据仅是聚合级别的数据，不包含任何个人级别的用户档案数据。

+++

## 培训视频：使用Personalization Insights报表![教程徽章](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328064?captions=chi_hans)

有关详细信息，请参阅[在Adobe Target中使用Personalization分析报表](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html)。

## Adobe博客

* 第1部分：[揭开人工智能驱动的Personalization的神秘面纱](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* 第2部分：[在Adobe Target的Personalization人工智能幕后窥视](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* 第3部分：[MAGIX — 解决AI驱动的Personalization的黑盒问题](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
