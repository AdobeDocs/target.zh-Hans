---
keywords: 受众;倾向;轮廓属性;比较;对比;创建受众
description: 了解如何定义受众以比较两个配置文件属性。
title: 我能否比较两个配置文件属性，以便用于受众？
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# 创建轮廓属性比较受众 {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何定义动态比较两个配置文件属性的值的受众。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]中定义受众以比较[受众库](/help/main/c-target/c-audiences/audiences.md)的两个配置文件属性，或将其定义为仅限[活动的受众](/help/main/c-target/creating-activity-only-audience.md)。 运算符（如大于、小于或等于）会动态比较两个不同配置文件属性的值。

>[!NOTE]
>
>此功能仅适用于[**[!UICONTROL 访客配置文件]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile)类别。

## 何时使用配置文件属性比较 {#when-to-use}

如果受众的其中一个规则使用&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;类别，则该规则可以基于访客配置文件属性的特定值，也可以将该属性的值与另一个访客配置文件属性进行比较。

例如，一家家具公司已将两个客户倾向得分上传到[!DNL Target]：

* 在接下来的 90 天内购买餐厅家具的可能性
* 在接下来的 90 天内购买客厅家具的可能性

受众的定义是，购买餐厅家具的倾向大于购买客厅家具的倾向。 [!DNL Target]然后动态比较特定访客的餐厅和起居室的倾向分数，以确定该访客是否符合该受众的条件。

有关详细信息，请参阅将数据导入Target的[方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}。

## 创建轮廓属性比较受众 {#create}

创建受众以动态比较访客配置文件的两个属性，以便访客根据自己的值彼此之间的关系符合条件。

1. 单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。
1. 命名受众并添加可选描述。
1. 将&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;拖放到受众生成器窗格中。
1. 从&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;下拉列表中选择一个属性。

   ![倾向得分 1](assets/propensity_score_1.png)

1. 选择计算器。

   ![倾向得分 2](assets/propensity_score_2.png)

1. 从&#x200B;**[!UICONTROL 选择比较类型]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL 属性]**。

   “静态值”比较类型可将访客配置文件属性与特定值进行比较。

   ![倾向得分 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >默认访客配置文件类别（例如“新访客”或“回访访客”）仅支持静态值选项。 动态比较选项不适用于默认类别。 不能使用动态比较选项的其他示例包括“会话首页”、“不在其他测试中”、“不是会话首页”和“类别亲和度”。

1. 选择要与初始属性进行比较的附加属性。

   ![propensity_score_4图像](assets/propensity_score_4.png)

1. 单击&#x200B;**[!UICONTROL 完成]**。

## 培训视频 {#training-video}

+++ 比较配置文件属性

观看以下视频，了解更多信息以及可使用此功能的情景：

>[!VIDEO](https://video.tv.adobe.com/v/328065?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
