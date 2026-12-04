---
keywords: 定位;AP 报告;自动个性化报告;自动定位;自动定位报告;个性化;洞察;自动化区段;常见问题解答
description: 通过查看自动化区段报表，了解Adobe [!DNL Target]个性化模型定义的不同区段如何响应活动中的选件/体验。
title: 什么是自动化区段报表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
source-wordcount: '1223'
ht-degree: 30%
---

# [!UICONTROL 自动化区段]报告 {#automated-segments-report}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何访问和解释&#x200B;**[!UICONTROL 自动化区段]**&#x200B;报表，该报表可显示不同访客对AP或AT活动的选件和体验的响应方式。

>[!ENDSHADEBOX]

**[!UICONTROL 自动化区段]**&#x200B;报告是可用于&#x200B;**[!UICONTROL Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动的用户的两个&#x200B;**[!UICONTROL Automated Personalization Insights]**&#x200B;报告之一。 不同的访客对您的AP或AT活动中的选件和体验做出的响应有所不同，此报表显示了[!DNL Target]个性化模型定义的不同自动化区段如何响应这些选件和体验。

有关活动必须满足才能显示报表的要求，请参阅[注意事项](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)。

## 访问报告 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

要访问报告，请按照[访问报告](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)中的步骤操作，然后单击&#x200B;**[!UICONTROL 自动化区段]** （![自动化区段报告](/help/main/assets/icons/AutomatedSegment.svg) ）图标。 此报表只有在激活活动至少15天后才能使用。

可用的日期范围是15天、30天和60天。 当您以CSV格式下载报表时，除了包含在UI中的热门区段之外，该下载还包括其他自动化区段，以及这些区段对您的选件或体验的执行情况。

## 解释报表

下表说明了如何解释报表并描述了其元素：

| 元素 | 详细信息 |
|--- |--- |
| 左侧面板 | 左侧面板列出了此活动的[!DNL Target]个性化模型所标识的最大自动化区段中的最多100个。 自动化区段类似于受众，但由[!DNL Target]个性化模型而不是营销人员定义。 每个自动化区段由特定属性的特定值（或值范围）组成。<br>自动化区段可以重叠。 自动化区段可以由一个、两个、三个或四个属性来定义。 有关更多详细信息，请参阅下面的示例。<br>要了解有关[!DNL Target]个性化模型的更多信息，请参阅[随机林算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)。 要了解有关模型用于创建自动化区段的属性的更多信息，请参阅[为Target Personalization算法收集数据](/help/main/c-activities/t-automated-personalization/ap-data.md)。 |
| 中心图 | 中心图显示活动内容在突出显示的自动化区段中的执行情况。 当您单击左侧面板上的不同区段时，中心图将会相应更新。 |
| 圆形分析图 | 中心面板顶部的饼图显示自动化区段的大小，以及活动中的个性化访问总数。 个性化访问仅包括[!DNL Target]个性化模型为其选择选件或体验的流量。 它们不包括控制流量、整个入选者模型提供的流量以及用于继续训练模型的随机流量。 区段的大小仅基于个性化访问。<br>![饼图](/help/main/c-reports/assets/pie.png) |
| 双轴条形图 | 双轴条形图包含按该特定自动化区段的选件或体验划分的访问和转化信息。 |
| 粉色条 | 粉色条表示转化率，使用图形的底轴。 您可以将鼠标悬停在该条上以获取更多信息。 |
| 蓝色条 | 蓝色条表示访问次数，使用图形的顶轴。 您可以将鼠标悬停在该条上以获取更多信息。 |
| 灰色虚线 | 灰色虚线表示活动中所有选件或体验以及自动化区段中所有个性化访问的转化率。 |

### 自动化区段示例1

此自动化区段仅基于一个属性来定义。 此自动化区段中包含的访客在平日正常工作时间之外或周末查看此 AP 活动。

![自动化区段报告示例1](/help/main/c-reports/assets/automated_segment_example_1.png)

### 自动化区段示例2

此自动化区段基于两个属性来定义。 此自动化区段中包含的查看此 AP 活动的访客在其当前访问中的页面查看次数少于三次，并且其地理位置位于纬度 42.57 和 47.29 之间（大约位于新罕布什尔州/俄勒冈州和华盛顿州/缅因州之间的一家美国公司）。

![自动化区段报告示例2](/help/main/c-reports/assets/automated_segment_example_2.png)

## 常见问题解答

以下问题适用于&#x200B;**[!UICONTROL 自动化区段]**&#x200B;报表。 有关同时适用于&#x200B;**[!UICONTROL Personalization分析]**&#x200B;报表的问题，请参阅[常见问题解答](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)。

+++ 什么是自动化区段？

自动化区段类似于受众，但由[!DNL Target]个性化模型而不是营销人员定义。

一个自动化区段由特定属性的特定值（或值范围）组成。 查看[解释报表](#interpret-the-report)中的示例。 自动化区段并不相互排斥：它们之间存在重叠。

要了解有关随机林个性化算法（这是[!DNL Target]个性化模型的基础）的更多信息，请参阅[随机林算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)。

+++

+++ 决定自动化区段顺序的因素是什么？

根据每个区段的大小以及它对您的活动内容的不同性能表现，会计算每个区段的得分。 这些输入的组合决定了自动化区段的顺序，因此对于在响应不同内容方面差异较大的较大区段，它们看起来更接近于区段列表的顶部。

区段卡片中属性的顺序不基于任何逻辑。 卡片的顺序仅基于上述排名。

+++

+++ 使用“已单击任何卡”时，为何多卡AP体验中的所有卡都会显示相同的转化率？

在&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;中，优化和报表在体验级别进行评估，而不是在单个卡或组件级别进行评估。 当访客点击体验中的至少一个信息卡时，**[!UICONTROL 单击的任何信息卡]**&#x200B;成功量度会记录一次转化。

由于点击被归属于整个体验，因此该体验中的所有卡片都可以在报表中显示相同的转化计数和转化率，包括&#x200B;**[!UICONTROL 自动化区段]**。 此行为是预期行为，反映了&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;如何优化内容组合而不是单个信息卡。

+++

+++ 为什么我的某些选件或体验仅显示在自动化区段报表中？

AP 和 AT 活动会为每个选件构建一个模型（对于 AP），以及为每个体验构建一个模型（对于 AT）。 这些活动会开始提供个性化流量，并且只需构建两个模型即可创建您的“**[!UICONTROL 个性化分析]**”。 如果您未在&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;中看到您的所有选件或体验，则可能未针对这些特定选件或体验构建模型。 要进行检查，请查看活动的&#x200B;**[!UICONTROL 摘要]**&#x200B;报告。 选件或体验旁边的时钟图标表示尚未构建其模型。

+++

+++ 为什么自动化区段报表中的访客流量总数与我的AP或AT摘要报表不匹配？

**[!UICONTROL Personalization Insights]**&#x200B;报表仅包含查看了[!DNL Target]个性化模型选择的一段内容的访客。 它们不考虑控制流量或整个入选者模型提供的流量。 此流量类型称为个性化流量。

AP和AT中的概要性能报表包括控制流量与目标流量。 目标流量包括个性化流量、使用整个入选者模型提供的流量以及随机提供的用于继续学习的一些流量。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
