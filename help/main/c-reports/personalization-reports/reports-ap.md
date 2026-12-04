---
keywords: 定位；AP报表；自动个性化报表；活动级别报表；选件级别报表；选件详细信息报表；常见问题解答
description: 了解如何在Adobe Target中解释Automated Personalization摘要报表。 您可以从此报表切换到自动化区段和重要属性报表。
title: 如何使用Automated Personalization摘要报表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 5%
---
# Automated Personalization 摘要报表 {#ap-summary-reports}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何显示和解释&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动的&#x200B;**[!UICONTROL 活动级别]**&#x200B;和&#x200B;**[!UICONTROL 选件级别]**&#x200B;摘要报告。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动的用户可以使用专门的摘要报告。 他们在活动级别和每个选件级别将个性化算法的性能与随机提供的内容进行比较。

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]**&#x200B;作为[!DNL Target Premium]解决方案的一部分提供。 在没有[Target Premium许可证](/help/main/c-intro/intro.md#premium)的[!DNL Target Standard]中不包括它。

## 显示报告

可以从活动的&#x200B;**[!UICONTROL 报告]**&#x200B;选项卡中获得报告。

1. 访问&#x200B;**[!UICONTROL 活动]**&#x200B;菜单并从列表中选择所需的&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动。

1. 访问&#x200B;**[!UICONTROL 报表]**&#x200B;菜单。

1. （可选）单击&#x200B;**[!UICONTROL 下载]** （![下载图标](/help/main/assets/icons/Download.svg) ）图标可下载按所有可用成功量度划分的摘要视图（例如，控制和目标流量的比较）。

**[!UICONTROL 自动个性化]**&#x200B;提供了以下报表：

| 报表 | 详细信息 |
|--- |--- |
| **[!UICONTROL 活动级别]** | 请参阅[活动级别报表](#section_6F72FC5C790B4492B3DCECBFFA971337)。 |
| **[!UICONTROL 选件级别]** | 请参阅[选件级别报表](#section_CAA6409879E349C6906E2BE8156D87A1)。 |
| **[!UICONTROL 自动化区段]** | 查看[Personalization分析报表](#personalization-insights-reports)。 |
| **[!UICONTROL 重要属性]** | 查看[Personalization分析报表](#personalization-insights-reports)。 |

下图突出显示打开报表的图标：

![高亮显示视图图标的Automated Personalization活动的报表工具栏](/help/main/c-reports/assets/summary-report-ap.png)

## 活动级别报表 {#section_6F72FC5C790B4492B3DCECBFFA971337}

**[!UICONTROL 活动级别]**&#x200B;报告将&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;算法的聚合性能与随机提供的内容（控制）的聚合性能进行比较。

用于解释 A/B 测试结果的标准规则仍然适用，包括提升度、置信度、趋势、持续时间等。 有关解释结果的更多信息，请参阅[A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

## 选件级别报表 {#section_CAA6409879E349C6906E2BE8156D87A1}

随机林体验的&#x200B;**[!UICONTROL 选件级别]**&#x200B;报告将比较每个算法应用的选件与同一随机提供的选件（控制）的性能。 因此，请勿在此视图中相互比较选件。

单击体验算法（随机林或控制）以查看&#x200B;**[!UICONTROL 选件级别]**&#x200B;报表。 以下图标指示算法模型的状态：

| 图标 | 含义 |
|--- |--- |
| 时钟 | 算法模型仍在构建中。 |
| 复选标记 | 建立了基本算法。 |

选件可以显示在[报表组](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)中，并且这些报表组可以折叠和展开。 单击表中的&#x200B;**[!UICONTROL 控件]**&#x200B;或&#x200B;**[!UICONTROL 目标]**&#x200B;以查看按报表组而不是按选件汇总的信息。

## 个性化洞察报告 {#personalization-insights-reports}

**[!UICONTROL 自动化区段]**&#x200B;和&#x200B;**[!UICONTROL 重要属性]**&#x200B;图标将打开两个&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;报表。 **[!UICONTROL 自动化区段]**&#x200B;报表显示[!DNL Target]个性化模型定义的自动化区段如何响应活动中的选件和体验。 **[!UICONTROL 重要属性]**&#x200B;报表显示影响模型的排名最前的属性及其相对重要性。 有关详细信息，请参阅[自动化区段报表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)和[重要属性报表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。

## 活动级别和选件级别数据之间的差异

由于两个报表计数的元素不同，因此其数据也不同。

### 活动级别报表

**[!UICONTROL 活动级别]**&#x200B;报表中记录的访问次数是控制体验（或体验）的访问次数与“目标”流量的对比。 目标流量包括探索流量和个性化流量的组合。

### 选件级别报表

**[!UICONTROL 选件级别]**&#x200B;报表中记录的展示次数是每个选件的展示次数。 因此，在具有多个位置的活动中，所有报表组在&#x200B;**[!UICONTROL 选件级别]**&#x200B;报表中记录的访问总数等于&#x200B;**[!UICONTROL 活动级别]**&#x200B;报表中为“控制”或“目标”流量记录的访问次数，乘以活动中的位置总数。

在默认内容为可用选项的位置发生的默认内容展示记录在“默认内容”选件组中。 未分配给报表组的选件展示次数记录在“未分组”选件组中。

>[!NOTE]
>
>**[!UICONTROL 选件级别]**&#x200B;报表中记录的展示次数可能不是&#x200B;**[!UICONTROL 活动级别]**&#x200B;报表中记录的访问次数的精确整数倍。 这是由于通过Internet捕获报表数据流量时发生的细微差异（典型差异率低于5%）。 当活动中的可用位置数量在激活活动后发生更改时，展示次数也不是精确的倍数。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
