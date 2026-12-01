---
keywords: 基于表单的体验编辑器;基于表单的编辑器;细化
description: 了解如何使用Adobe [!DNL Target]基于表单的体验编辑器来创建非可视化体验。 当VEC不可用或不实用时，使用此编辑器。
title: 如何使用基于表单的体验编辑器？
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# 基于表单的体验编辑器 {#form-experience-composer}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用[!DNL Adobe Target] **[!UICONTROL 基于表单的体验编辑器]**&#x200B;为活动创建体验和选件。

>[!ENDSHADEBOX]

**[!UICONTROL 基于表单的体验编辑器]**&#x200B;是用于创建活动体验和选件的非可视化界面。 当&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)不可用或不实用时，请将其用于&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]**、**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 推荐]**&#x200B;活动，例如，在电子邮件、网亭和语音助手中投放体验和选件。

**[!UICONTROL 推荐]**&#x200B;活动不包含体验。 相反，请选择标准和设计。 选择多个标准或设计时，[!DNL Target]会自动生成体验。

## 打开编辑器

从活动创建对话框开始，打开&#x200B;**[!UICONTROL 基于表单的体验编辑器]**。

1. 单击&#x200B;**[!UICONTROL 创建活动]**，然后选择活动类型： **[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]**、**[!UICONTROL Automated Personalization]**&#x200B;或&#x200B;**[!UICONTROL 推荐]**。

1. 在&#x200B;**[!UICONTROL 创建活动]**&#x200B;对话框中，选择&#x200B;**[!UICONTROL 表单]**。

   ![](assets/form_1.png)

1. （视情况而定）对于[!DNL Target Premium]客户，请从&#x200B;**[!UICONTROL 选择Workspace]**&#x200B;下拉列表中选择一个[工作区](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。

   **[!UICONTROL 选择Workspace]**&#x200B;选项是[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)功能，可能无法在[!DNL Target Standard]许可证中显示。

1. Select资产。

1. 单击&#x200B;**[!UICONTROL 创建]**。

   编辑器将打开。 **[!UICONTROL 推荐]**&#x200B;活动的屏幕不同，因为该活动类型没有体验。

## 配置活动

每个活动都需要一个名称、至少一个位置以及符合其条件的受众。

1. 单击&#x200B;**[!UICONTROL 重命名]**&#x200B;图标（![重命名图标](/help/main/assets/icons/MoreSmallListVert.svg)），单击&#x200B;**[!UICONTROL 重命名]**，输入活动的名称，然后单击&#x200B;**[!UICONTROL 保存]**。

   {{activity-name-rules}}

1. 从&#x200B;**[!UICONTROL Select位置]**&#x200B;下拉列表中，从可用位置列表中选择一个位置。

   也可以输入未列出的位置，例如尚未在页面上创建或查看mbox时。 请仔细输入位置名称：如果拼写或大写与mbox调用不同，则活动不会交付。 手动输入的位置将保存到该活动的位置列表中，因此可以从&#x200B;**[!UICONTROL Select位置]**&#x200B;下拉列表中再次选择它。

   >[!NOTE]
   >
   >手动输入的位置仅保存在活动的上下文中。 它在进行内容投放调用时创建。 之后，它便可用于其他活动、受众和位置的其他下拉列表中。

   ![](assets/form_2.png)

1. 单击&#x200B;**[!UICONTROL 添加受众细化]**，选择一个或多个[受众](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)，然后单击&#x200B;**[!UICONTROL 完成]**。

   在&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中，完整的受众功能已取代细化。 现有活动的细化已迁移到[仅限活动的受众](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483)。

## 将内容添加到位置 {#add-content}

从&#x200B;**[!UICONTROL 内容]**&#x200B;部分的高级菜单（![高级菜单图标](/help/main/assets/icons/MoreSmallList.svg)）中，选择要在位置中交付的内容类型，然后指定该内容。 可用的选项取决于活动类型。

![](assets/form_3.png)

### Select现有内容

使用这些选项可交付[!DNL Target]中已存在的内容。

* **[!UICONTROL 更改HTML选件]**：选择现有的HTML选件。
* **[!UICONTROL 更改JSON选件]**：选择现有的JSON选件。
* **[!UICONTROL 更改图像选件]**：选择保存在[!DNL Target]内容库中的图像。 要添加指向图像的链接（点进、目标、登陆页面等），请执行以下操作：

  1. 单击&#x200B;**[!UICONTROL 更改图像选件]**。
  1. Select图像，然后单击&#x200B;**[!UICONTROL 编辑链接]**。
  1. 输入URL或选择网站的页面，然后单击&#x200B;**[!UICONTROL 更新]**。

* **[!UICONTROL 更改体验片段]**：选择一个体验片段。 查看[体验片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)。
* **[!UICONTROL 更改内容片段]**：选择一个内容片段。 查看[内容片段](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)。
* **[!UICONTROL 更改重定向选件]**：选择现有的重定向选件。 请参阅[创建重定向选件](/help/main/c-experiences/c-manage-content/offer-redirect.md)。
* **[!UICONTROL 更改远程选件]**：选择现有的远程选件。 请参阅[创建远程选件](/help/main/c-experiences/c-manage-content/about-remote-offers.md)。

### 创建新内容

使用这些选项可为该位置创建新的代码选件。

**创建HTML选件：**

1. 从&#x200B;**[!UICONTROL 内容]**&#x200B;部分的高级菜单（![高级菜单图标](/help/main/assets/icons/MoreSmallList.svg)）中，单击&#x200B;**[!UICONTROL 创建HTML选件]**。
1. 输入选件名称。
1. 在&#x200B;**[!UICONTROL 代码]**&#x200B;框中输入或粘贴HTML代码。
1. 单击&#x200B;**[!UICONTROL 保存]**。

**创建JSON选件：**

1. 从&#x200B;**[!UICONTROL 内容]**&#x200B;部分的高级菜单（![高级菜单图标](/help/main/assets/icons/MoreSmallList.svg)）中，单击&#x200B;**[!UICONTROL 创建JSON选件]**。

1. 输入选件名称。

1. 在&#x200B;**[!UICONTROL 代码]**&#x200B;框中输入或粘贴JSON代码。

1. 单击&#x200B;**[!UICONTROL 保存]**。

### 添加推荐或优惠决策

* **[!UICONTROL 添加推荐]**：可用于&#x200B;**[!UICONTROL 推荐]**&#x200B;活动。 在Select中键入页面类型，然后执行界面的步骤。 所选标准卡片还包括用于编辑这些标准的直接链接。 请参阅[创建推荐活动](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)。
* **[!UICONTROL 添加优惠决策]**：可在三步引导式工作流的&#x200B;**[!UICONTROL 定位]**&#x200B;页面上找到，仅用于手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]** (XT)活动。 将在[!DNL Adobe Journey Optimizer]中创建的选件添加到活动中，以便通过Offer Decisioning提供最佳的动态选件和体验。 请参阅[使用优惠决策](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md)。

## 完成活动

定义内容后，根据需要添加更多位置并继续活动工作流。

1. （可选，适用于&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]**&#x200B;活动）要在其他位置交付内容，请单击&#x200B;**[!UICONTROL 添加位置]**，然后配置位置和内容。

1. 单击&#x200B;**[!UICONTROL 下一步]**，然后完成该活动类型的其余步骤：

   * [创建 A/B 测试](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [创建体验定位活动](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [创建“推荐”活动](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## 培训视频：基于表单的编辑器![教程徽章](/help/main/assets/tutorial.png)

本视频演示了以下主题：

* 使用基于&#x200B;**[!UICONTROL 表单的体验编辑器]**&#x200B;创建活动。
* 了解何时使用&#x200B;**[!UICONTROL 基于表单的体验编辑器]**，而不是&#x200B;**[!UICONTROL 可视化体验编辑器]**。
* 使用细化来定位位置。

>[!VIDEO](https://video.tv.adobe.com/v/3507888?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
