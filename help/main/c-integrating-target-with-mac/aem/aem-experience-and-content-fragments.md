---
keywords: aem；experience manager；adobe experience manager；集成；集成；体验片段；内容片段
description: 了解如何在[!DNL Adobe Target]活动中使用[!DNL Adobe Experience Manager]体验和内容片段。
title: 开始使用AEM [!UICONTROL 体验片段]和[!UICONTROL 内容片段]
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# 开始使用AEM [!UICONTROL 体验片段]和[!UICONTROL 内容片段] {#aem-fragments}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何在[!DNL Target]个活动中使用[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**，以及每个片段类型在何处可用。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中创建的&#x200B;**[!UICONTROL 体验片段]** (XF)和&#x200B;**[!UICONTROL 内容片段]** (CF)可用于[!DNL Target]活动，以协助优化和个性化。

## 概述 {#overview}

在[!DNL Target]活动中使用[!DNL AEM]中创建的&#x200B;**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**，将[!DNL AEM]的易用性和强大功能与[!DNL Target]的人工智能(AI)和机器学习(ML)功能相结合，以大规模测试和个性化体验。

[!DNL AEM]将所有内容和资产集中到一个中心位置，这有助于制定个性化策略。 [!DNL AEM]允许在一个位置创建台式机、平板电脑和移动设备的内容，而无需编写代码。 无需为每个设备创建页面，因为[!DNL AEM]会使用该内容为每个设备自动调整每个体验。

[!DNL Target]基于结合行为、上下文和离线变量的基于规则的机器学习方法和人工智能驱动的机器学习方法的组合，大规模提供个性化体验。

**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;将内容和体验创建者和管理者链接到使用[!DNL Target]推动业务结果的优化和个性化专业人员。

## 可用性和要求 {#availability}

这些功能需要[!DNL Adobe Experience Manager] (AEM)客户帐户。 每个片段类型的要求和编辑器有所不同。

| 片段类型 | 要求 | 可使用该片段的编辑器 |
|---|---|---|
| **[!UICONTROL 体验片段]** | [体验片段要求](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | [可视化体验编辑器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL 内容片段]** | [内容片段要求](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | 仅[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md) |

**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;的可用性取决于活动类型。

| 活动类型 | 可用 |
|---|---|
| [**[!UICONTROL A/B 测试]**](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |
| [**[!UICONTROL 自动分配]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 |
| [**[!UICONTROL Auto-Target（自动定位）]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 是 |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 是 |
| [**[!UICONTROL 体验定位&#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |
| [**[!UICONTROL 多变量测试&#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 否 |
| [**[!UICONTROL 推荐]**](/help/main/c-recommendations/recommendations.md) | 否 |

## 体验片段与内容片段之间的差异 {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;表面上可能相似，但每个片段类型在不同的用例中起着关键的作用。

有关&#x200B;**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;如何相似和不同，以及何时以及如何使用它们的详细信息，请参阅[了解[!UICONTROL 内容片段]和[!UICONTROL 体验片段]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=zh-Hans){target=_blank}。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
