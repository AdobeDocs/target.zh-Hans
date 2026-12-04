---
keywords: Target；报表；报表设置；多个量度；量度；显示的量度；隐藏的量度
description: 了解如何使用Adobe Target选择要在报表中查看的多个指标。
title: 如何在报表中查看多个量度？
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# 在报表中查看多个量度 {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何选择要在报表中显示的多个量度，以及如何在表和图形视图中查看它们。

>[!ENDSHADEBOX]

您可以选择在[!DNL Adobe Target]报表中查看的多个量度。 选定的量度同时显示在报表的&#x200B;**[!UICONTROL 表视图]**&#x200B;和&#x200B;**[!UICONTROL 图形视图]**&#x200B;中。

## 注意事项

在报表中使用多个量度时，请注意以下信息：

* 仅适用于[A/B测试](/help/main/c-activities/t-test-ab/test-ab.md)、[自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)、[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)和[体验定位](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活动。
* 对于使用[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活动，您无法向报表中添加超过20个量度。 对于&#x200B;*不*&#x200B;使用A4T的活动，您可以向报表中添加与活动中现有量度相同数量的量度。
* 如果您选择了多个量度，则无法使用[下载选项](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)将报表下载为CSV。 必须选择一个量度以启用&#x200B;**[!UICONTROL 下载]**&#x200B;选项。
* 您无法查看在2015年7月[!DNL Target]版本（2015年7月30日）之前创建的活动的多个量度。

## Select量度 {#select-multiple-metrics}

从报表的&#x200B;**[!UICONTROL 报表量度]**&#x200B;下拉列表中选择要显示的量度。

1. 要显示报表，请单击&#x200B;**[!UICONTROL 活动]**，从列表中单击所需的活动，然后单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL 报表量度]**&#x200B;下拉列表，以显示“**[!UICONTROL 显示的量度]**”和“**[!UICONTROL 隐藏的量度]**”列表。

   您可以使用&#x200B;**[!UICONTROL 搜索]**&#x200B;框快速查找可添加到&#x200B;**[!UICONTROL 显示的量度]**&#x200B;列表中的可用量度。 您可以在报表的&#x200B;**[!UICONTROL 表视图]**&#x200B;和&#x200B;**[!UICONTROL 图形视图]**&#x200B;中选择多个量度。

   ![包含“显示量度”和“隐藏量度”列表的“报表量度”下拉列表](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. 将所需量度从&#x200B;**[!UICONTROL 隐藏的量度]**&#x200B;列表移动到&#x200B;**[!UICONTROL 显示的量度]**。

1. （可选）将&#x200B;**[!UICONTROL 显示的量度]**&#x200B;列表中的量度拖放到所需顺序中。 选定的顺序反映在&#x200B;**[!UICONTROL 表视图]**&#x200B;和&#x200B;**[!UICONTROL 图形视图]**&#x200B;中。 要从“**[!UICONTROL 显示的量度]**”列表中删除某个量度，请将鼠标指针悬停在该量度上，然后单击 **X** 图标。

1. 完成后单击&#x200B;**[!UICONTROL 保存]**。

## 查看量度 {#view-the-metrics}

保存选定内容后，报表会显示选定的量度。 你跟他们打交道的方式取决于你的看法。

### 表格视图

在&#x200B;**[!UICONTROL 表视图]**&#x200B;中查看报告时，将鼠标指针悬停在任何量度的列标题上可显示一个蓝色箭头。 单击箭头展开该表以显示该量度的&#x200B;**[!UICONTROL 提升]**&#x200B;和&#x200B;**[!UICONTROL 置信度]**。 一次只能展开一个量度（列）。

### 图形视图

在&#x200B;**[!UICONTROL 图形视图]**&#x200B;中查看报告时，您可以从下拉列表中选择要显示的各个量度。

![带有量度下拉列表的图形视图](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
