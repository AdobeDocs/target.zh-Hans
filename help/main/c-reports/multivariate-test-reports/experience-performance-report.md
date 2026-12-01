---
keywords: 多变量测试;MVT;体验性能报表
description: 了解如何将Experience Performance报表用于Adobe [!DNL Target]体验定位活动，以显示活动中每个体验的执行情况。
title: 如何将体验性能报表用于多变量测试？
feature: Reports
role: User
level: Intermediate
exl-id: 83ca691c-4392-42f5-9251-f374bf28cc4b
TQID: 'https://experienceleague.adobe.com/H9FsCRlv9l2tdooTn2KWjTRP84XR6lthSJZd59KtBbg'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 74%
---
# [!UICONTROL 体验性能]报表(MVT)

[!UICONTROL 体验性能]报表显示活动中每个体验的执行情况。 此报表包含有关参加者数量、转化率、提升度和置信度的信息。

您可以选择一个或多个体验来进行比较。 单击某个体验，然后选择&#x200B;**[!UICONTROL 预览]**&#x200B;以在浏览器选项卡中打开该体验。

报表顶部显示了报表中使用的量度、开始和结束日期以及受众。 您可以对所有这些元素进行更改。

>[!NOTE]
>
>只有使用[!DNL Analytics]作为报表源时，受众和量度选取器才可用。

另外还有一个折线图，其中显示了各个体验在特定时间间隔的比较情况。 通过此图，您可以了解各个体验的执行情况，以及时间对性能的影响。

您可以显示 5 个最佳体验、5 个最差体验，或所有体验。 最佳或最差的 5 个体验由提升度决定，此外，还包括第 6 个体验，以显示用于比较的控制项。 我们建议您查看最佳和最差的 5 个体验，以确定体验的成功度。 如果查看所有体验，则可能很难获得所需的信息，而且并非所有体验都会显示在图形中。 如果您想要查看的特定体验不在最佳或最差的 5 个体验之中，则可以使用“查看所有”。

>[!NOTE]
>
>如果选择“5 个最佳”或“5 个最差”筛选器，则多变量测试报表不会显示任何已排除的体验。

在图形下方有一个表格，其中显示了查看各个体验的参加者人数，以及与您的成功量度有关的其他信息。

## 培训视频：创建MVT测试![教程徽章](/help/main/assets/tutorial.png)

以下视频演示了如何使用 Target 三步引导式工作流创建多变量测试。 对体验性能报表的介绍开始于 8:20。

>[!VIDEO](https://video.tv.adobe.com/v/30337?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-experience-performance-report.md}}
