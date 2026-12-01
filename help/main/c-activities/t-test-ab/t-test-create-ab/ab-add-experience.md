---
keywords: 定位;体验;添加体验;体验添加
description: 使用[!UICONTROL 可视化体验编辑器] (VEC)向活动添加体验。
title: 如何在A/B活动中添加体验？
feature: A/B Tests
role: User
level: Beginner, Intermediate
exl-id: c0f1b5a7-07b0-46c2-97f3-95dcc0fcbe3d
TQID: 'https://experienceleague.adobe.com/7qEiUXkfMbPmtB2eMio0LztOYM3naHxG-WRQZOyMmlU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '472'
ht-degree: 25%
---
# 添加体验 {#ab-add-experience}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在A/B活动中添加和设计体验，以及如何重命名、重定向、复制或删除该体验。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL 可视化体验编辑器]** (VEC)提供了一个可视化界面，用于添加和编辑您页面上的体验。 有关体验的更多详细信息，请参阅[体验](/help/main/c-experiences/experiences.md)。

## 添加和设计体验 {#add-experience}

要添加体验并更改该体验的页面，请执行以下操作：

1. 在VEC的&#x200B;**[!UICONTROL 体验]**&#x200B;页面中，单击&#x200B;**[!UICONTROL 体验]**&#x200B;窗格顶部的&#x200B;**[!UICONTROL 添加]**&#x200B;图标（![添加图标](/help/main/assets/icons/Add.svg)）。

   创建新活动后，VEC在左侧显示两个选项卡：体验A和体验B。体验A是控制体验。 您可以在测试中添加多个体验。

1. Select要更改的元素并进行所需的更改。

   将鼠标悬停在页面上的元素上时，这些元素会高亮显示。 任何高亮显示的元素都可以使用 VEC 进行更改。 如果您使用[!DNL Target Classic]（以前为[!DNL Test&Target]）在页面上创建了[!DNL Target]请求，则[!DNL Target]请求将显示为一个元素，该元素显示请求名称，并且可以像任何其他元素一样进行修改。

   有关可对显示页面上的元素执行以更改体验的操作列表，请参阅[可视化体验编辑器选项](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。

1. 完成体验设计后，单击&#x200B;**[!UICONTROL 下一步]**。

>[!NOTE]
>
>如果您交付的图像来自主页以外的其他来源（例如将一个在 `akamai.net` 上托管的图像交付到 `example.com`），则该图像不会出现在流程图中显示的页面缩览图中。

## 重命名体验 {#rename-experience}

要为体验提供一个新名称，请执行以下操作：

1. 单击体验旁边的&#x200B;**[!UICONTROL 重命名体验]**&#x200B;图标（![重命名图标](/help/main/assets/icons/Rename.svg)）。

1. 指定新名称，然后单击&#x200B;**[!UICONTROL 保存]**。

在命名或重命名体验时，不允许使用以下字符：

| 字符 | 描述 |
|--- |--- |
| `/` | 正斜线 |
| `?` | 问号 |
| `#` | 数字符号 |
| `:` | 冒号 |
| `=` | 等号 |
| `+` | 加号 |
| `-` | 减号 |
| `@` | @ 符号 |

## 将体验重定向到URL {#redirect-to-url}

要将体验的访客发送到另一个URL，另请参阅[重定向到URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)：

1. 在&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中，单击体验旁边的&#x200B;**[!UICONTROL 更多]**&#x200B;图标（![更多图标](/help/main/assets/icons/MoreSmall.svg)），然后单击&#x200B;**[!UICONTROL 重定向到URL]**。

1. 指定要将体验重定向到的URL。

1. （视情况而定）Select **[!UICONTROL 包含当前查询参数]**&#x200B;复选框。

1. 单击&#x200B;**[!UICONTROL 保存]**。

## 复制体验 {#duplicate-experience}

您可以复制A/B测试中的体验，以便可以对其进行细微更改，而无需重新创建体验。 在&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中，单击体验旁边的&#x200B;**[!UICONTROL 更多]**&#x200B;图标（![更多图标](/help/main/assets/icons/MoreSmall.svg)），然后单击&#x200B;**[!UICONTROL 复制]**。

## 删除体验 {#delete-experience}

在&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中，单击体验旁边的&#x200B;**[!UICONTROL 更多]**&#x200B;图标（![更多图标](/help/main/assets/icons/MoreSmall.svg)），单击&#x200B;**[!UICONTROL 删除]**，然后单击&#x200B;**[!UICONTROL 删除]**&#x200B;以确认操作。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-ab-add-experience.md}}
