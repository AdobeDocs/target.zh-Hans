---
keywords: 受众;受众规则;创建受众
description: 了解如何创建自定义受众并将它们保存到[!DNL Adobe Target] [!UICONTROL 受众]库以供在活动中使用。
title: 如何构建受众？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
source-wordcount: '544'
ht-degree: 18%
---
# 在[!DNL Target]中生成受众 {#create-audience}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解受众规则的工作方式，以及如何创建受众、复制现有受众并将其保存到&#x200B;**[!UICONTROL 受众]**&#x200B;库。

>[!ENDSHADEBOX]

保存到[!DNL Adobe Target] **[!UICONTROL 受众]**&#x200B;库的自定义受众可在任何活动中重复使用。 还可以复制和编辑现有受众以创建类似的受众，并且多个受众可以是[组合](/help/main/c-target/combining-multiple-audiences.md)。

## 受众规则的工作方式 {#audience-rules}

受众由确定在 [!DNL Target] 活动中包含或排除哪些访客的规则来定义。 一个受众定义可以包含多个规则，而每个规则可以包含多个参数。 复杂的受众定义使用布尔运算符AND和OR来组合规则和参数，从而详细控制将哪些网站访客计为活动参加者。

| 运算符 | 在符合以下条件时，潜在受众成员将作为参加者包括在内： | 示例 |
| --- | --- | --- |
| AND | 该访客符合&#x200B;*所有*&#x200B;定义的条件。 | 如果同时使用操作系统规则和浏览器规则，则只有同时使用定义的操作系统&#x200B;*和*&#x200B;以及定义的浏览器的访客才会包含在活动中。 |
| 或 | 该访客符合&#x200B;*任意*&#x200B;的单一定义条件。 | 如果通过OR连接多个移动规则，则活动中会包含符合&#x200B;*any*&#x200B;的已定义标准的访客。 |

两个布尔运算符都可以混合使用来创建复杂的规则，但同一规则级别的运算符必须匹配。 用户界面会自动应用正确的运算符。

例如，以下规则可定位在[!DNL Windows]计算机上使用[!DNL Chrome] *或* [!DNL Firefox]的访客：

![创建受众](assets/audience_create.png)

>[!NOTE]
>
>务必要避免创建会将所有潜在受众成员都排除在外的规则。 例如，某个人不可能同时使用[!DNL Chrome] *和* [!DNL Firefox]来访问页面。

## 创建受众 {#create}

创建受众以定义应该看到体验的受众一次，并在&#x200B;**[!UICONTROL 受众]**&#x200B;库的其他活动中重复使用该定义。

1. 单击顶部菜单栏中的&#x200B;**[!UICONTROL 受众]**。

   ![audiences_list图像](assets/audiences_list.png)

1. 从&#x200B;**[!UICONTROL 受众]**&#x200B;列表中，选择以下选项之一：

   * **创建新受众：**&#x200B;单击&#x200B;**[!UICONTROL 创建受众]**。
   * **复制现有受众：**&#x200B;单击要复制受众的&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallListVert.svg)），然后单击&#x200B;**[!UICONTROL 复制]**。 然后，可以编辑副本以创建类似受众。

1. 键入唯一的描述性受众名称和可选描述。 受众名称必须遵循以下规则：

   | 规则 | 字符 |
   | --- | --- |
   | 名称不能以开头 | `=  +  -  !  @` |
   | 名称不能包含以下任何字符序列 | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. 将所需属性从左侧的&#x200B;**[!UICONTROL 属性]**&#x200B;列表拖放到受众生成器窗格。

   ![拖放属性](assets/drag-attribute.png)

   每种规则类型都有其自身的参数。 有关详细信息，请参阅[受众类别](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)。

1. 定义规则参数。

   例如，以下受众使用[!DNL Macintosh]操作系统定位来自犹他州的访客。

   ![犹他州/Macintosh受众](assets/adience-builder.png)

1. （可选）继续添加和定义所需的属性。

   要创建另一个容器，请单击&#x200B;**[!UICONTROL 添加容器]**&#x200B;或将另一个属性拖到受众生成器窗格中。 然后，调整下拉列表中的运算符（AND或OR）。

1. 单击&#x200B;**[!UICONTROL 完成]**。

   新创建的受众需经过几秒钟的处理后才会显示在列表中。 如果受众未立即显示，请搜索或刷新列表。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关创建受众的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
