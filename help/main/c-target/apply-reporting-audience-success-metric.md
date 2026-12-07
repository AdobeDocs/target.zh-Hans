---
keywords: 定位;受众;报表;成功量度
description: 了解如何在[!DNL Adobe Target]中选择一个能够让用户符合报表受众条件的成功量度。
title: 能否将报表受众应用到成功量度？
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# 将报表受众应用于成功量度 {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将报表受众应用到成功量度，以便报表显示从活动选定点开始该受众的数据。

>[!ENDSHADEBOX]

对于所有活动，**[!UICONTROL 应用的At]**&#x200B;下拉列表都会将受众应用到成功量度，以便在达到该量度后以及后续操作中可以查看报表数量。 例如，活动可定向从主页进入并到达转化页面的所有访客。 要在转化前对购物车添加超过$50的访客进行深入分析，请将受众应用到此时达到的成功量度。

![success_metric图像](assets/success_metric.png)

## 选择受众适用的位置 {#applied-at}

**[!UICONTROL 应用的At]**&#x200B;下拉列表可能提供三个类别。 每个类别对应于访客必须访问的mbox。

| 类别 | 访客必须已到达 |
| --- | --- |
| 活动的任何访客 | 活动的登录页面上的mbox |
| 仅限在活动中达到特定步骤的访客 | 用于定义活动中间点的mbox |
| 仅限达到转化的访客 | 活动末尾的转化mbox |

>[!NOTE]
>
>[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)只有在为活动配置后才可用。 如果未定义成功量度，下拉列表将仅显示两个选项：**[!UICONTROL 促销活动条目]**&#x200B;和&#x200B;**[!UICONTROL 转化]**。

## 受众如何过滤数据 {#how-it-filters}

指标在活动定义中按其顺序考虑，其中&#x200B;**[!UICONTROL 主要目标]**&#x200B;是最后一个。 只有从应用受众的量度开始的成功量度才会显示按受众分段的报表数据。 位于其前面的成功量度不按受众分段，而是显示所有访客数据。

例如，假定某个活动具有成功量度1、成功量度2、成功量度3和主要目标。 报表Audience1设置为“登入”，报表Audience2设置为“成功量度2”。 受众会按如下方式筛选报表数据：

|  | 访客 | 成功量度1 | 成功量度2 | 成功量度3 | 主要目标 |
|---|---|---|---|---|---|
| Audience1 | 已应用 | 已应用 | 已应用 | 已应用 | 已应用 |
| Audience2 | 未应用 | 未应用 | 已应用 | 已应用 | 已应用 |

## 在报表中查看分段 {#view-segmentation}

要在报表中查看分段，请从活动报表中的&#x200B;**[!UICONTROL 受众]**&#x200B;下拉列表中选择所需的受众。

![reporting_audience_dropdown图像](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
