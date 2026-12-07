---
keywords: 时间范围;开始日期;结束日期;开始/结束日期;锁定时间计划;星期分开;日期分开;分开
description: 了解如何使用开始和结束日期及时间来定位在特定时间段内访问您网站的用户。
title: 我能否定位在特定时间访问我的网站的访客？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL 时间范围] {#time-frame}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何定位在特定时间范围内访问网站的访客，以及如何通过“将星期与日期分开”来设置循环模式。

>[!ENDSHADEBOX]

受众生成器的[!UICONTROL 期限]类别在[!DNL Adobe Target]中添加了开始和结束日期及时间，以定位在特定期限内访问网站的用户。 “将星期与日期分开”选项为受众定位创建循环模式。

## 为时间范围创建受众 {#create}

创建受众以仅显示特定时段内的内容，或在一周中的特定日期和一天中的特定时间显示的内容。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 时间范围]**&#x200B;拖放到受众生成器窗格中。

   ![target_timeframe_dialog图像](assets/target_timeframe_dialog.png)

1. 指定受众的&#x200B;**[!UICONTROL 开始]**&#x200B;和&#x200B;**[!UICONTROL 结束]**&#x200B;日期和时间。

   将开始日期留空以根据活动的计划开始定位。 将结束日期保留为空可继续定向，直到活动的结束日期和时间。

   开始日期和结束日期也可以留空。 通过此功能，可以在多个活动中使用相同的受众（不制作受众的副本），同时在活动级别控制开始和结束日期。

   >[!NOTE]
   >
   >请考虑以下事项：
   >
   >* 开始日期和结束日期的时区显示为GMT +/- NN:NN，其中NN:NN是与GMT的时间差，它反映的是帐户级别时区，而不是访客所在时区。 例如，加利福尼亚的时区显示为GMT -08:00。
   >
   >* [!DNL Target]时间受众未考虑夏令时(DST)更改。 必须手动重新保存受众以考虑DST更改。

1. （视情况而定）单击&#x200B;**[!UICONTROL 设置频率]**&#x200B;以设置循环模式，包括一周的日期和时间。

   ![将星期与日期分开](assets/week_and_day_parting.png)

   **[!UICONTROL Frequency]**&#x200B;选项可用于向访客显示“立即聊天”选项，例如，仅在呼叫中心有工作人员的白天和小时向访客显示。

   选择一周中的一天或多天，然后设置开始时间和结束时间。 单击&#x200B;**[!UICONTROL 添加频率]**&#x200B;以指定其他模式。

   >[!NOTE]
   >
   >**[!UICONTROL 将星期与日期分开]**&#x200B;的时区显示为GMT +/- NN:NN，其中NN:NN是与GMT的时间差，它反映的是帐户级别时区，而不是访客所在时区。 例如，加利福尼亚的太平洋夏令时时时区显示为GMT -07:00。

1. （可选）为受众设置其他规则。

   可以为每个规则重复步骤5。

1. 单击&#x200B;**[!UICONTROL 完成]**。

## 示例 {#example}

通过使用[组合即席受众功能](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)，可以在黑色星期五之前的三天内将低消费人群与特定内容以及黑色星期五之后与其他内容进行定位。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
