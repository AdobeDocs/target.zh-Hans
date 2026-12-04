---
keywords: 定位;AP 报告;自动个性化报告;自动定位;自动定位报告;个性化;洞察;FAQ;常见问题解答;重要属性
description: 了解如何使用[!UICONTROL 重要属性]报表，该报表显示影响个性化模型的主要属性及其相对重要性。
title: 重要属性报表是什么？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# [!UICONTROL 重要属性]报告 {#important-attributes-report}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何访问和解释&#x200B;**[!UICONTROL 重要属性]**&#x200B;报表，其中显示对AP或AT活动的个性化模型影响最大的属性。

>[!ENDSHADEBOX]

**[!UICONTROL 重要属性]**&#x200B;报告是可用于&#x200B;**[!UICONTROL Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动的用户的两个&#x200B;**[!UICONTROL Automated Personalization Insights]**&#x200B;报告之一。 在不同的活动中，不同的属性对于模型如何决定进行个性化的重要性也大小不一，此报表显示了影响模型的排名最前的属性及其相对重要性。

有关活动必须满足才能显示报表的要求，请参阅[注意事项](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)。

## 访问报告 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

要访问报告，请按照[访问报告](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)中的步骤操作，然后单击&#x200B;**[!UICONTROL 重要属性]** （![重要属性图标](/help/main/assets/icons/ViewList.svg) ）图标。 此报表只有在激活活动至少15天后才能使用。

![重要属性图标](../assets/attributes_report.png)

可用的日期范围是15天、30天和60天。 以CSV格式下载报表时，下载内容包含前100个属性的完整列表，而UI中的报表仅包含前10个属性。 如果您要查找的属性不在报表中，这并不意味着该属性不会影响活动。 它仅意味着该属性未成为前100个属性的列表。

## 解释报表

下表说明了如何解释报表并描述了其元素：

| 元素 | 详细信息 |
|--- |--- |
| 条形图 | 利用屏幕顶部的多色条形图，可可视化相对重要性分数。 每种颜色都映射到表中相应属性旁边的点。 您还可以将鼠标悬停在条形图中的特定颜色上，以查看它所代表的属性。 排名前100个属性的重要性得分加起来为100%。 有关如何添加[!DNL Target]个性化模型可以使用的属性的更多信息，请参阅[上传Target Personalization算法的数据](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)。 |
| 模型属性排名图 | **模型属性排名**&#x200B;图表包括前10个属性，这些属性对[!DNL Target]个性化模型如何确定要向每位访客显示的内容最重要。 重要性得分显示特定属性对于此活动中个性化模型的重要性（相对于前100个属性）。 |

## 常见问题解答 {#section_740910A52FA646B4AC9452F98C2F5719}

以下问题适用于&#x200B;**[!UICONTROL 重要属性]**&#x200B;报表。 有关同时适用于&#x200B;**[!UICONTROL Personalization分析]**&#x200B;报表的问题，请参阅[常见问题解答](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)。

+++ 重要属性报表中的属性重要性得分是什么？

报表的&#x200B;**属性重要性排名**&#x200B;部分中的重要性得分显示算法在确定如何将所有访客拆分为它标识的区段时认为最重要的变量。 为模型使用的前100个属性中的每一个属性分配一个百分比分数。

+++

+++ 能否删除不希望模型用于训练的属性？

是. **[!UICONTROL 模型API]**（也称为API）允许用户查看和管理机器学习模型中用于&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动的属性（也称为功能）列表。 要排除模型使用的一个或多个属性，请使用模型API将这些属性添加到。

有关详细信息，请参阅[模型API概述](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=zh-Hans){target=_blank}。 要使用API阻止属性，请参阅[模型API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=zh-Hans){target=_blank}。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
