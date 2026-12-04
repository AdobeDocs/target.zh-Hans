---
keywords: FAQ;常见问题解答;Analytics for Target;A4T;活动设置
description: 查找有关在使用Analytics for [!DNL Target] (A4T)时的活动设置问题的答案。 A4T为[!DNL Target]活动启用Analytics报表。
title: 活动设置 - A4T 常见问题解答
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# 活动设置 - A4T 常见问题解答 {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解有关活动设置、报表源和目标量度的常见问题解答(当[!DNL Analytics]用作[!DNL Target] (A4T)的报表源时)。

>[!ENDSHADEBOX]

此页面回答了有关活动设置以及有关使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源的常见问题。

## 活动类型、名称和目标

+++ 支持将Analytics作为报表源(A4T)的活动类型

有关完整列表，请参阅[将 Adobe Analytics 作为 Adobe Target 报表源 (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t) 中的“支持的活动类型”。

+++

+++ 来自不同工作区的两个活动的相同活动名称

对于来自使用A4T报表的独立[工作区](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)的两个活动，请勿使用相同的活动名称。

尽管当[!DNL Target]为报表源时支持此功能，但是当&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;为报表源时，不支持对两个活动使用相同的活动名称。

+++

+++ 目标量度无法访问高级设置

对于使用[!DNL Analytics]作为报表源(A4T)的活动，目标量度在每次展示&#x200B;**设置时使用**&#x200B;[!UICONTROL &#x200B;递增计数并保持用户处于活动中&#x200B;]&#x200B;**和**。 这些设置是&#x200B;*不可配置的*。

有关详细信息，请参阅[指标定义 — A4T常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)中的“目标指标无法访问高级设置”。

+++

## 报表源和数据

+++ 创建活动后，无法选择Analytics作为报表源

可以在&#x200B;**[!UICONTROL 管理]**&#x200B;中更改&#x200B;**[!UICONTROL 报表设置]**&#x200B;选项。

1. 在[!DNL Target]中，单击&#x200B;**[!UICONTROL 管理]**。

1. 在&#x200B;**[!UICONTROL 用于报表的 Experience Cloud 解决方案]**&#x200B;下拉列表中，单击&#x200B;**[!UICONTROL 为每个活动选择]**。

   ![为每个活动选择图像](assets/select-per-activity.png)

随后将在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;屏幕中启用&#x200B;**[!UICONTROL 报告Source]**&#x200B;下拉列表，以用于创建和编辑活动。

要始终使用[!DNL Analytics]作为报表源，请从&#x200B;**[!UICONTROL 管理]**&#x200B;的下拉列表中选择&#x200B;**[!UICONTROL Adobe Analytics]**。

+++

+++ 刚刚创建的活动没有数据进入

创建活动时，[!DNL Target]向[!DNL Analytics]发送分类文件。 虽然[!DNL Analytics]正在捕获和处理数据，但在更新分类文件之前不会显示在报表中。 完成此过程可能需要24到72小时。 如果数据在72小时后仍未显示，请[联系客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

在已知活动启动日期的情况下，可提前几天创建活动，并在保存活动时发送分类。 这样一来，数据在活动启动时就会显示在报表中。 请注意，在[!DNL Analytics]中处理数据需要45到90分钟。

+++

## 自动定位和自动分配

+++ 在使用A4T的自动定位活动中，访客在定位体验和控制体验之间切换

假设访客的visitorId在两次访问之间不会发生更改，则情况如下所示。

如果在活动期间调整了流量分配百分比，则访客可能会在目标体验和控制体验之间切换。

如果在活动期间未调整百分比，则最初看到控制的访客始终会发送给控制。 被发送到定向体验的访客始终会被发送到定向体验。

* 进入流量的“存储桶”后，如果机器学习模型确定不同的体验与新访问相关，则访客可能会从访问被发送到不同的体验。
* 在分配到流量的控制“存储桶”后，访客将始终看到相同的体验，因为体验分配基于访客的visitorId的确定性伪随机哈希。

+++

+++ 在自动分配活动中以区段作为优化目标的二项式Analytics量度

应用了区段的[!DNL Analytics]量度无法用作&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动中的优化目标。 作为解决方法，请定义一个实现相同目标的自定义事件，并将其用作优化目标量度。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
