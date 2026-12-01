---
keywords: AB；A/B；AB...n；比较体验；定位；比较内容；自动定位；自动分配
description: 在[!DNL Target] - [!UICONTROL 手动]、[!UICONTROL 自动分配]和[!UICONTROL 自动定位]中浏览A/B测试活动。
title: 发现[!DNL Target]中可用的A/B测试活动。
feature: A/B Tests
role: User
level: Beginner
exl-id: e8ff8994-a0a9-4fc7-8fcb-e3a1b7697604
TQID: 'https://experienceleague.adobe.com/wcflYDj0VB7dJODNO6XjFHB0PPIhN4aUrBJxbKPoNdg'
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '668'
ht-degree: 19%
---
# A/B测试入门 {#test-ab}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解什么是手动A/B测试，何时使用它而不是多变量测试，以及它与“自动分配”和“自动定位”活动类型的关系。

>[!ENDSHADEBOX]

手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动（有时称为A/B...N测试）比较两个或更多版本的网站内容，以查看哪个版本最有利于提高您识别的转化、销售额或其他指标。 使用 A/B 测试还可以比较更改后的页面和默认页面设计，以确定哪个体验可以产生最佳效果。

## 何时使用手动A/B测试 {#when-to-use}

在以下情况下使用手动A/B测试：

* 您基于成功量度或替代内容交付，对于提高页面性能的方法有一个明确的假设。
* 要测试较大的更改，如新布局或元素的处理方式截然不同。 如果无法将测试设计细分为单独的页面元素，则应在运行[多变量测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)之前运行A/B测试。
* 您希望确定查看每个体验的访客所占的百分比。 例如，您可以在控制体验和第二次体验之间平均拆分流量，或者通过向仅5%的受众显示来测试风险更大的新体验。

有关确定 A/B 测试最佳样本大小的详细信息，请参阅[规划 A/B 测试](/help/main/c-activities/t-test-ab/sample-size-determination.md)。

### 将多变量测试与A/B测试相结合

当不同体验的数量超过5个并跨越两个或更多位置时，最好在运行A/B测试之前先运行[MVT测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)：

1. **运行多变量测试**&#x200B;以查看页面上的哪些区域最有可能提高转化。 这些区域是营销人员应重点关注的位置。 例如，多变量测试可能会显示促使用户采取行动的位置对达成目标最为重要。

1. **在这些位置上运行一个或多个A/B测试**&#x200B;以进一步优化结果。 例如，对两个特定图像进行相互测试，或者比较call to action的文字或颜色。

通过在 MVT 测试后使用一个或多个 A/B 测试，您可以确定达成所需结果的最佳内容。

## A/B测试活动的类型 {#types}

除了手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动之外，[!DNL Target]还提供另外两种类型的&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动：**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**。

| 活动类型 | 描述 |
| --- | --- |
| **[!UICONTROL 手动A/B测试]** | 比较两个或更多体验，以查看在预先指定的一段测试时间内，哪个体验最有利于提高转化。<P>本节介绍如何设置手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动，但其他类型的&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动的步骤类似。 |
| **[!UICONTROL 自动分配]** | 从两个或更多体验中标识一个入选者，然后将流量重定向到该入选者，随着测试的运行和学习而提高转化。<P>若要了解使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动的好处，请参阅&#x200B;*中的[自动分配](/help/main/c-activities/t-test-ab/sample-size-determination.md#auto-allocate)。A/B测试应该运行多久*&#x200B;和[自动分配概述](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)。 |
| ![高级徽章](/help/main/assets/premium.png) **[!UICONTROL 自动定位]** | 使用先进的机器学习技术，通过识别多个高性能、营销人员定义的体验来个性化内容并促进转化。 然后，根据访客的各个客户配置文件和过去类似访客的行为，向访客提供量身定制的体验。<P>有关详细信息，请参阅[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 |

有关哪些&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动适合您的详细信息，请参阅交互式[Adobe Target活动指南PDF](/help/main/c-activities/target-activities-guide.md)。

>[!NOTE]
>
>您可以在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动(和&#x200B;**[!UICONTROL 体验定位]** (XT)活动)中包含推荐。 有关更多信息，请参阅[将推荐作为产品建议](/help/main/c-recommendations/recommendations-as-an-offer.md)。 要使用此功能，您需要拥有 [Target Premium 许可证](/help/main/c-intro/intro.md#premium)。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-test-ab.md}}
