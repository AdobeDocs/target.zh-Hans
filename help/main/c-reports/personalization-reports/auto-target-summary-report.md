---
keywords: 报表；自动定位；AT；报表
description: 了解如何在Adobe Target中解释自动定位摘要报表。 您可以从此报表切换到自动化区段和重要属性报表。
title: 如何使用自动定位摘要报表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL 自动锁定摘要报表] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何显示和解释&#x200B;**[!UICONTROL 自动定位摘要]**&#x200B;报告，该报告比较个性化体验和随机提供体验的表现。

>[!ENDSHADEBOX]

**[!UICONTROL 自动定位摘要]**&#x200B;报表显示与随机提供的体验相比，**[!UICONTROL 自动定位]**&#x200B;活动的个性化算法的执行情况。 它可以帮助您评估[!DNL Adobe Target]中的活动结果。

>[!NOTE]
>
>**[!UICONTROL 自动定位]**&#x200B;作为[!DNL Target Premium]解决方案的一部分提供。 在没有[Target Premium许可证](/help/main/c-intro/intro.md#premium)的[!DNL Target Standard]中不包括它。

## 显示报表

该报表可从活动的&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡中获取。

1. 从&#x200B;**[!UICONTROL 活动]**&#x200B;页面，单击所需的&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动。 要筛选较长的活动列表，请参阅[显示报表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。
1. 单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡，然后单击要显示的视图的图标：

   | 图标 | 报表 |
   |--- |--- |
   | **[!UICONTROL 表格视图]** （![表格视图图标](/help/main/assets/icons/Table.svg) ） | 报表即表格。 查看[表视图](#table-view)。 |
   | **[!UICONTROL 图形视图]** （![图形视图图标](/help/main/assets/icons/GraphTrend.svg) ） | 以图表形式显示的报表。 查看[图形视图](#graph-view)。 |
   | **[!UICONTROL 自动化区段]** （![自动化区段报表](/help/main/assets/icons/AutomatedSegment.svg) ） | [**[!UICONTROL 自动化区段&#x200B;]**&#x200B;报告](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。 |
   | **[!UICONTROL 重要属性]** （![重要属性图标](/help/main/assets/icons/ViewList.svg) ） | [**[!UICONTROL 重要属性&#x200B;]**&#x200B;报告](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 |

## 表格视图 {#table-view}

以下部分提供了解释&#x200B;**[!UICONTROL 自动定位]**&#x200B;报告的&#x200B;**[!UICONTROL 表视图]**&#x200B;的提示和注意事项。

### 表的行和列

表的行可帮助您了解活动的性能：

* 前两行显示的是分配给控制的访客（即随机提供的体验）与分配给个性化算法的访客之间的A/B测试结果。 此信息衡量个性化算法与随机提供控制相比的执行情况。
* 其余的行显示体验级别的结果。 对于每个体验，他们分别比较随机提供体验作为控制的访客的平均响应和个性化算法向其显示体验的访客的平均响应。

表的列显示访问次数、转化率、平均提升度和置信水平以及置信度。 有关详细信息，请参阅[A/B测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

### 模型图标

体验旁边的绿色复选标记表示已为该体验生成个性化的机器学习模型。 时钟图标表示用于构建模型的流量不足。

该模型是根据体验构建的，因此某些体验可以显示绿色复选标记，而其他体验可以显示时钟图标。 在这种情况下，会将其他流量发送到具有未构建模型的体验，以加快为所有体验构建模型的速度。 至少有两个体验必须已构建模型（绿色检查），个性化才能开始。

### 解释提升

* 将体验A的转化率与体验B的转化率进行比较在&#x200B;**[!UICONTROL 自动定位]**&#x200B;中不是正确的比较。 问题是，以智能方式提供体验A时，其性能是否优于以随机方式（即相对于控制）提供体验A时的性能。 在解释各个体验的提升度时，请务必谨慎，因为个性化算法会尝试在整个活动中（而不是在每个单独的体验中）优化成功量度。
* 可以这样理解：具有最高提升度的体验在人群中具有最大的差异。 也就是说，算法已发现某个区段更喜欢该特定体验最丰富的体验。

## 图形视图 {#graph-view}

使用图的两个下拉列表选择所需的量度、计数方法等。 有关详细信息，请参阅[开始使用报表设置](/help/main/c-reports/c-report-settings/report-settings.md)。

## 个性化洞察报告

**[!UICONTROL 自动化区段]**&#x200B;和&#x200B;**[!UICONTROL 重要属性]**&#x200B;图标将打开两个&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表。 **[!UICONTROL 自动化区段]**&#x200B;报表显示[!DNL Target]个性化模型定义的自动化区段如何响应活动中的选件和体验。 **[!UICONTROL 重要属性]**&#x200B;报表显示影响模型的排名最前的属性及其相对重要性。 有关详细信息，请参阅[Personalization分析报表](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
