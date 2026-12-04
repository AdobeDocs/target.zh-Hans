---
keywords: 体验;json;AEM;Adobe Experience Manager;导出到 Adobe Target;内容片段;片段;CF;cf;headless;个性化;试验
description: 了解如何在[!DNL Adobe Target]活动中使用[!DNL Adobe Experience Manager] [!UICONTROL 内容片段]。
title: AEM [!UICONTROL 内容片段]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL 内容片段] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 内容片段]**&#x200B;以及如何在[!DNL Target]活动中使用它们。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中创建的&#x200B;**[!UICONTROL 内容片段]** (CF)可用于[!DNL Target]活动，以帮助Headless个性化和实验。

有关支持&#x200B;**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;的活动类型和编辑器，以及要了解有关这两种片段类型的更多信息，请参阅[AEM体验片段和内容片段概述](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)。

## 要求 {#requirements}

此功能需要[!DNL Adobe Experience Manager as a Cloud Service]客户帐户，因此必须使用[[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=zh-Hans){target=_blank}。 客户代表可以帮助确保满足使用此功能的要求。

联系[Adobe Target客户关怀](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以启用集成并获取身份验证详细信息。

## 在[!DNL AEM]中设置[!UICONTROL 内容片段] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

要导出&#x200B;**[!UICONTROL 内容片段]**&#x200B;以在[!DNL Target]活动中使用，必须在[!DNL AEM]中执行一些初步步骤。 以下文档对这些进行了说明：

| 任务 | 文档 |
|---|---|
| 正在将&#x200B;**[!UICONTROL 内容片段]**&#x200B;导出到[!DNL Target] | [将内容片段导出到Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=zh-Hans){target=_blank} |
| 设计、创建、管理和发布&#x200B;**[!UICONTROL 内容片段]** | [[!UICONTROL 内容片段]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=zh-Hans){target=_blank}和[正在处理内容片段](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=zh-Hans){target=_blank} |

## 在[!DNL Target]活动中使用[!UICONTROL 内容片段] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

执行上述任务后，**[!UICONTROL 内容片段]**&#x200B;显示在[!DNL Target]的&#x200B;**[!UICONTROL 选件]**&#x200B;页面中。

### 导入行为 {#import-behavior}

以下几点描述如何将&#x200B;**[!UICONTROL 内容片段]**&#x200B;导入到[!DNL Target]中：

* [!DNL Target]当前查找&#x200B;**[!UICONTROL 内容片段]**&#x200B;以每10分钟导入一次。 导入的&#x200B;**[!UICONTROL 内容片段]**&#x200B;应在10分钟内[!DNL Target]内可用，但以后，此时间应会缩短。
* **[!UICONTROL 内容片段]**&#x200B;作为JSON选件导入到[!DNL Target]中。 **[!UICONTROL 内容片段]**&#x200B;的“主要”版本保留在[!DNL AEM]中。 无法在[!DNL Target]中编辑&#x200B;**[!UICONTROL 内容片段]**。
* 无法使用[!DNL Adobe I/O]创建&#x200B;**[!UICONTROL 内容片段]**。 使用AEM创建&#x200B;**[!UICONTROL 内容片段]**，如上所述。
* 如果&#x200B;**[!UICONTROL 内容片段]**&#x200B;在AEM中更新，则必须将其发布并再次导出到[!DNL Target]，以便[!DNL Target]可以使用最新更改。

### 在Target中查看内容片段 {#view-fragments}

选件列表可由&#x200B;**[!UICONTROL HTML XF]**、**[!UICONTROL JSON XF]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;过滤和搜索，以区分导出到[!DNL Target]的各种选件类型。

![按内容片段类型筛选：Target UI 中的 HTML 或 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

要查看有关&#x200B;**[!UICONTROL 内容片段]**&#x200B;的其他信息，请将鼠标悬停在列表中的内容片段上，然后单击&#x200B;**[!UICONTROL 查看]**&#x200B;图标![信息图标](/help/main/assets/icons/InfoOutline.svg)。 该信息包括&#x200B;**[!UICONTROL 名称]**、**[!UICONTROL 类型]**、**[!UICONTROL 选件ID]**、**[!UICONTROL 选件路径]**&#x200B;和最后的修改。 单击&#x200B;**[!UICONTROL 查看完整详细信息]**&#x200B;可查看引用此选件的活动。

### 在活动中使用内容片段 {#consume-fragments}

**[!UICONTROL 内容片段]**&#x200B;只能在使用基于表单的体验编辑器[&#128279;](/help/main/c-experiences/form-experience-composer.md)的[!DNL Target]活动中使用。 *无法*&#x200B;在使用&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)的[!DNL Target]活动中使用，因为&#x200B;**[!UICONTROL 内容片段]**&#x200B;在[!DNL Target]中导出为JSON，无法在使用[VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)创建的活动中使用。

>[!TIP]
>
>对&#x200B;**[!UICONTROL 内容片段]**&#x200B;使用人工智能、机器学习和推荐：
>
>* 要充分利用[!DNL Target]人工智能和ML功能，请在创建&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动时选择[自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)或[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。
>
>* **[!UICONTROL 内容片段]**&#x200B;在[!DNL Recommendations]活动中不受支持。 但是，要将&#x200B;**[!UICONTROL 内容片段]**&#x200B;用于推荐，请创建&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动（包括&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**）或&#x200B;**[!UICONTROL 体验定位]** (XT)活动，并[将推荐作为选件](/help/main/c-recommendations/recommendations-as-an-offer.md)。

以下步骤将&#x200B;**[!UICONTROL 内容片段]**&#x200B;插入到&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中的体验。

1. 在[!DNL Target]中，在[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)中创建或编辑体验时，在页面上选择要插入[!DNL AEM]内容的位置，然后选择&#x200B;**[!UICONTROL 更改内容片段]**&#x200B;以显示&#x200B;**[!UICONTROL 更改内容片段]**&#x200B;列表。

   **[!UICONTROL 内容片段]**&#x200B;列表显示在[!DNL AEM]中创建的内容，该内容现在可从[!DNL Target]中以本地方式使用。

1. Select所需的&#x200B;**[!UICONTROL 内容片段]**，然后单击&#x200B;**[!UICONTROL 保存]**。

1. 配置完活动。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
