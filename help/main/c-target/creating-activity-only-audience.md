---
keywords: 受众;受众规则;创建受众;仅限该活动;临时
description: 了解如何在Adobe Target中创建仅用于一个活动的受众。
title: 创建仅限该活动的受众
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# 创建仅限该活动的受众 {#activity-only-audience}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建仅在一个活动中使用的受众，以及在使用仅用于活动的受众时需要考虑什么。

>[!ENDSHADEBOX]

创建活动时，会在[!DNL Adobe Target]三步引导式工作流中创建仅限该活动的受众。 这些临时受众可在同一活动中重复使用，但它们未存储在&#x200B;**[!UICONTROL 受众库]**&#x200B;中，因此其他活动不能使用这些受众。

仅限该活动的受众可提供以下好处：

* 在只需要受众一次时，这些量度非常有用。 它们可防止&#x200B;**[!UICONTROL 受众库]**&#x200B;中栈满永远不再使用的受众。
* 它们在&#x200B;**[!UICONTROL 受众库]**&#x200B;中不可见，因此可以避免组织中的其他人对其进行不必要的更改。

## 创建仅限活动的受众 {#create}

当一个活动中只需要受众时，请创建仅限该活动的受众，这样该受众就不会存储在&#x200B;**[!UICONTROL 受众库]**&#x200B;中，组织内的其他人无法对其进行更改。

1. 创建[活动](/help/main/c-activities/activities.md)时，在&#x200B;**[!UICONTROL 定位]**&#x200B;页面上，选择您的受众，然后单击右窗格菜单中的&#x200B;**[!UICONTROL 替换受众]**。

   ![“替换受众”选项](assets/edit_audience.png)

1. 单击&#x200B;**[!UICONTROL 创建受众]**。

1. 单击&#x200B;**[!UICONTROL 仅此活动]**。

   ![仅此活动选项](assets/activity-only-aud.png)

1. 键入描述性受众名称。

1. 将所需的属性拖放到受众生成器中。

   利用规则，可以将受众限制为网站访客的子集。 每种规则类型都有其自身的参数。 有关详细信息，请参阅[受众类别](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)。

1. 单击&#x200B;**[!UICONTROL 完成]**。

## 注意事项 {#considerations}

使用仅限该活动的受众时，请牢记以下信息。

### 创建仅限该活动的受众的位置 {#where-created}

* 只能在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)或&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中创建活动受众。 此功能取代了以前版本的[!DNL Target]中的细化规则。
* 现有活动的细化规则已迁移到仅限该活动的受众。
* 保存受众后，无法更改受众类型（库或仅限该活动）。

### 状态和可见性 {#status}

* 仅限该活动的受众的状态为&#x200B;**[!UICONTROL 已使用]**&#x200B;或&#x200B;**[!UICONTROL 未使用]**。 未使用的仅限该活动的受众在保存活动后将不会显示。 如果保存活动时某个受众仍未使用，则会显示一条警告消息，指出将删除未使用的仅限该活动的受众。
* 可以在弹出卡片（可从受众选取器访问）上查看受众定义详细信息，而无需打开受众。

### 合并受众并排除规则 {#combine-exclude}

* 多个受众可以[组合](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)以创建仅限该活动的受众。
* 仅限该活动的受众不支持排除规则。 以下替代项允许使用排除规则：

  * [创建和使用库受众](/help/main/c-target/c-audiences/create-audience.md)，而不是仅用于活动的受众。
  * [将多个](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)（最多20个）库受众合并为仅限该活动的受众。 在组合受众时，即使组合受众另存为仅限该活动的受众，也可以在各个库受众中使用包含和排除规则。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
