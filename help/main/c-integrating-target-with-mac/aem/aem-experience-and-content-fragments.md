---
keywords: aem；experience manager；adobe experience manager；集成；集成；体验片段；内容片段
description: 了解如何在[!DNL Adobe Target]活动中使用[!DNL Adobe Experience Manager]体验和内容片段。
title: 如何使用[!DNL Adobe Experience Manager] (AEM) [!UICONTROL 体验片段]和[!UICONTROL 内容片段]？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 35%
---
# 开始使用AEM [!UICONTROL 体验片段]和[!UICONTROL 内容片段]

在[!DNL Target]活动中使用在[!DNL Adobe Experience Manager] (AEM)中创建的[!UICONTROL 体验片段] (XF)和[!UICONTROL 内容片段] (CF)以帮助优化和个性化。

通过在[!DNL Target]活动中使用[!DNL AEM]中创建的[!UICONTROL 体验片段]和[!UICONTROL 内容片段]，您可以将[!DNL AEM]的简单易用和强大与[!DNL Target]中强大的人工智能(AI)和机器学习(ML)功能相结合，以测试和大规模个性化体验。

[!DNL AEM] 将您的所有内容和资产集于一处以强化您的个性化策略。 通过 [!DNL AEM]，可在一处轻松地为桌面、平板电脑和移动设备创建内容，并且无需编写代码。 无需为每个设备创建页面。 [!DNL AEM] 使用您的内容自动为每个设备调整每个体验。

通过 [!DNL Target]，可根据含有行为、上下文和离线变量的多种基于规则且由 AI 驱动的机器学习方法的组合，大规模地投放个性化体验。

[!UICONTROL 体验片段]和[!UICONTROL 内容片段]代表了在将内容/体验创建者和管理者与使用[!DNL Target]推动业务成果的最佳化和个性化专业人员联系起来方面迈出了巨大的一步。

## 注意事项

在使用[!DNL Target]中的AEM [!UICONTROL 体验片段]和[!UICONTROL 内容片段]时，请考虑以下事项：
* 这些功能要求您是 [!DNL Adobe Experience Manager] (AEM) 客户。 确保您满足[体验片段](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements)或[内容片段](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements)每种片段类型的要求。
* [!UICONTROL 体验片段]和[!UICONTROL 内容片段]可用于以下活动类型：

  * [[!UICONTROL A/B 测试]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL 自动分配]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL Auto-Target（自动定位）]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL 体验定位] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* [!UICONTROL 体验片段]和[!UICONTROL 内容片段]不适用于以下活动类型：

  * [[!UICONTROL 多变量测试] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL 推荐]](/help/main/c-recommendations/recommendations.md)

* 您可以使用[可视化体验编辑器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)在[!DNL Target]活动中使用[!UICONTROL 体验片段]。
* 您只能使用基于[表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)在[!DNL Target]活动中使用[!UICONTROL 内容片段]。

## [!UICONTROL 体验片段]与[!UICONTROL 内容片段]之间有何区别？

[!DNL Adobe Experience Manager] [!UICONTROL 体验片段]和[!UICONTROL 内容片段]表面上可能相似，但每个片段类型在不同的用例中起着关键的作用。

有关[!UICONTROL 体验片段]和[!UICONTROL 内容片段]如何相似、不同以及何时以及如何使用的详细信息，请参阅[AEM Sites视频和教程指南](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/overview.html?lang=zh-Hans){target=_blank}中的[了解[!UICONTROL 内容片段]和[!UICONTROL 体验片段]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=zh-Hans){target=_blank}。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
