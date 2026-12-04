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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '407'
ht-degree: 13%
---
# [!UICONTROL 体验性能]报表(MVT) {#experience-performance-report}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何阅读多变量测试的&#x200B;**[!UICONTROL 体验性能]**&#x200B;报告，包括其图形、表和体验过滤器。

>[!ENDSHADEBOX]

**[!UICONTROL 体验性能]**&#x200B;报表显示多变量测试(MVT)活动中每个体验的执行情况。 其中包括有关参加者数量、转化率、提升度和置信度的信息。

要显示报表，请单击活动&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡上的&#x200B;**[!UICONTROL 体验性能]** （![体验性能图标](/help/main/assets/icons/Experience.svg)）图标。 有关其他视图和报告，请参阅[显示报告](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。

## 报表元素

下表按从上到下的顺序介绍了报表的各个元素：

| 元素 | 详细信息 |
|--- |--- |
| 报告顶部 | 显示报表中使用的量度、开始和结束日期以及受众。 您可以对所有这些元素进行更改。<br>只有使用[!DNL Analytics]作为报表源时，受众和量度选取器才可用。 |
| 折线图 | 提供每个体验在特定时间间隔内的可视化比较。 通过此图，您可以了解各个体验的执行情况，以及时间对性能的影响。 |
| 表 | 显示查看了每个体验的参加者数量，以及与您的成功量度相关的其他信息。 |
| 体验 | Select提供一个或多个体验以进行比较。 单击某个体验，然后选择&#x200B;**[!UICONTROL 预览]**&#x200B;以在浏览器选项卡中打开该体验。 |

## 最佳五项、最差五项或所有体验

您可以在图形中显示最佳的5个体验、最差的5个体验或所有体验。 最佳和最差的5个体验由提升度确定，并包含第六个体验，其中显示对照以进行比较。

查看最佳和最差的5个以确定您的体验是否成功。 查看所有体验会使得提取所需信息变得困难，并且并非所有体验都可以显示在图形中。 如果您想要查看的特定体验不在最佳或最差的 5 个体验之中，则可以使用“查看所有”。

>[!NOTE]
>
>如果选择“5个最佳”或“5个最差”筛选器，则多变量测试报表不会显示任何已排除的体验。

## 培训视频：创建MVT测试![教程徽章](/help/main/assets/tutorial.png)

本视频演示了如何使用[!DNL Target]三步引导式工作流创建多变量测试。 从8:20开始描述&#x200B;**[!UICONTROL 体验性能]**&#x200B;报表。

>[!VIDEO](https://video.tv.adobe.com/v/30337?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-experience-performance-report.md}}
