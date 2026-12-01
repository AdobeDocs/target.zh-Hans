---
keywords: 活动指南;活动;活动类型;活动操作
description: 下载一个交互式 PDF，其中说明 [!DNL Adobe Target] 中的各种活动类型。
title: '[!DNL Target]中提供了哪些活动类型？'
feature: Activities
role: User
level: Beginner
exl-id: fa62592d-230a-4388-94bb-d9bc3bdfe973
TQID: 'https://experienceleague.adobe.com/-q-l6teGnZIZWbS7MR9-yCoBKnEbc156-YybqoYZ0a0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1573'
ht-degree: 61%
---
# [!DNL Target] 活动类型 {#activity-types-guide}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;比较[!DNL Target]活动类型：每种活动类型的用途、使用原因和时间、适合的营销人员、统计方法及其优点和注意事项。

>[!ENDSHADEBOX]

下载一个交互式 PDF，其中说明 [!DNL Adobe Target] 中的各种活动类型。

>[!NOTE]
>
>为了获得最佳体验并与他人共享，请下载交互式 [Adobe Target 活动指南 PDF](/help/main/assets/activities_guide_82817.pdf)。
>
>本文不包含有关[**[!UICONTROL Recommendations &#x200B;]**&#x200B;活动](/help/main/c-recommendations/recommendations.md)的信息。 但是，您可以在&#x200B;**[!UICONTROL &#x200B; A/B测试&#x200B;]**、**[!UICONTROL &#x200B;自动分配&#x200B;]**、**[!UICONTROL &#x200B;自动定位&#x200B;]**&#x200B;和&#x200B;**[!UICONTROL &#x200B;体验定位&#x200B;]**(XT)活动中包含推荐。 有关更多信息，请参阅[将推荐作为产品建议](/help/main/c-recommendations/recommendations-as-an-offer.md)。 要使用此功能，您需要拥有 [Target Premium 许可证](/help/main/c-intro/intro.md#premium)。

## 该活动有什么作用？ {#section_4ECAACC68723402EB3649033190E1BBC}

| 活动类型 | 详细信息 |
|--- |--- |
| 手动&#x200B;**[!UICONTROL A/B测试]**<P>![图标](/help/main/c-activities/assets/icon_ab.png) | 比较两个或更多体验，以查看在预先指定的一段测试时间内，哪个体验最有利于提高转化。<P>有关更多信息，请参阅 [A/B 测试](/help/main/c-activities/t-test-ab/test-ab.md)。 |
| **[!UICONTROL 自动分配]**<P>![自动分配图标](/help/main/c-activities/assets/icon_auto_allocate.png) | 从两个或更多体验中确定入选者，然后将流量重定向到入选体验，随着测试的运行和学习而提高转化。<P>有关更多信息，请参阅[自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)。 |
| **[!UICONTROL Auto-Target（自动定位）]**<P>![AT 图标](/help/main/c-activities/assets/icon_auto_target.png) | 采用先进的机器学习技术，确定多个高性能、由营销人员定义的体验，然后根据访客各自的客户轮廓和过去类似访客的行为，为其提供量身定制的体验，从而实现内容的个性化并推动转化。<P>有关更多信息，请参阅[自动定位以提供个性化体验](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 |
| **[!UICONTROL Automated Personalization]** (AP)<P>![AP 图标](/help/main/c-activities/assets/icon_ap.png) | 采用先进的机器学习技术，结合特定产品建议或消息，然后根据访客各自的客户轮廓将不同的产品建议变体与其进行匹配，从而实现内容的个性化并推动转化。<P>有关更多信息，请参阅 [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)。 |
| **[!UICONTROL 多变量测试]** (MVT)<P>![MVT 图标](/help/main/c-activities/assets/icon_mvt.png) | 比较页面上元素之间的产品建议组合，看哪个产品建议组合对于特定受众表现最佳。 此外，在预先指定的整个测试期间，确定该页面的哪个元素最有利于提高转化。<P>有关更多信息，请参阅[多变量测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)。 |
| **[!UICONTROL 体验定位]** (XT)<P>![XT 图标](/help/main/c-activities/assets/icon_xt.png) | 根据营销人员定义的一套规则和标准向特定受众投放内容。<P>有关更多信息，请参阅[体验定位](/help/main/c-activities/t-experience-target/experience-target.md)。 |

## 您为什么使用此类活动？ {#section_46A70DD7CE3448749E635DDF5EAFC131}

| 活动类型 | 原因 |
|--- |--- |
| 手动&#x200B;**[!UICONTROL A/B测试]** | 高度可控的流量测量实验，按百分比而不是按规则进行拆分，让您能够分析测试数据、收集有关受众的洞察，并确定性能最佳的体验。 |
| **[!UICONTROL 自动分配]** | 确定入选体验并调整流量分配以尽可能快地将入选体验传递给访客，支持更快、更高可能性地进行转化。 |
| **[!UICONTROL Auto-Target（自动定位）]** | 在多个体验中确定入选者，然后向特定访客提供最适合的体验。 随着访客兴趣的不断变化，定位会随着时间的推移而进行调整，因为该算法可以预测访客在特定时间对某种体验的转化倾向。 |
| **[!UICONTROL Automated Personalization]** (AP) | 该方法可个性化一组产品建议（创建或预定义，在单个页面上或多个页面上的元素中），并交付最能吸引特定访客的产品建议组合。 |
| **[!UICONTROL Multivariate Testing]** (MVT) | 该方法可在多个元素中显示多个产品建议，然后针对特定目标同时对所获得的独特体验进行测试，这有助于确定哪个元素变体最为成功。 MVT 活动还可以揭示哪些元素对访客的交互可产生最大的正面或负面影响。 |
| **[!UICONTROL 体验定位]** (XT) | 一种根据一组定义的分配规则将特定内容锁定到特定受众的方法。 |

## 哪些营销人员应该使用每种类型的活动？ {#section_A843D663D3E543FFB1A594266B560395}

| 活动类型 | 营销人员 |
|--- |--- |
| 手动&#x200B;**[!UICONTROL A/B测试]** | 熟知相关统计数据知识。<P>具有足够的时间等待测试期结束来分析结果。 |
| **[!UICONTROL 自动分配]** | 时间范围较短。<P>必须确定最佳体验并快速投放。<P>希望能够在测试运行时“偷看”结果。 |
| **[!UICONTROL Auto-Target（自动定位）]** | 拥有几个符合条件的体验。<P>想要根据其动态和不断变化的轮廓，在最佳时间将体验与特定访客匹配。 |
| **[!UICONTROL Automated Personalization]** (AP) | 具有一个或多个产品建议。<P>想要创建选件组合，以便通过各种唯一的配置文件和行为来为特定访客提供最佳的个性化体验。 |
| **[!UICONTROL Multivariate Testing]** (MVT) | 熟知相关统计数据知识。<P>具有一个或多个产品建议。<P>想要分析与页面元素交互相关的转化趋势。 |
| **[!UICONTROL 体验定位]** (XT) | 必须向特定受众投放特定体验或内容。 |

## 统计详细信息 {#section_22CF2D07DB054505AB5EC702B99A5BB0}

| 活动类型 | 详细信息 |
|--- |--- |
| 手动&#x200B;**[!UICONTROL A/B测试]** | 该测试将每个挑战者的体验与控制体验进行比较，然后对所有体验的性能进行排名，从而确定与控制体验相比的入选体验和落选体验。 |
| **[!UICONTROL 自动分配]** | 该测试能够立即产生真正的入选者并在统计上予以保证，然后将更多流量引导至可能会在该入选体验具有更高转化可能性的受众。 |
| **[!UICONTROL Auto-Target（自动定位）]** | 该优化机制通过显示提升度在一段时间内的增加和降低情况来确定每个体验的相关受众，并在之前确定向哪个访客提供哪个体验。 该优化机制参考转化、区段、参数和轮廓脚本。 此时，该机制会自动选择使用哪种算法，以便产生更高的提升率和转化率。 |
| **[!UICONTROL Automated Personalization]** (AP) | 根据新访客和过去类似访客的行为，该优化机制会不断调整向哪些访客传递哪些体验，并根据并发的控制组来测量产品建议的性能。 |
| **[!UICONTROL Multivariate Testing]** (MVT) | 该测试有助于揭示特定元素对转化的相对影响。 |
| **[!UICONTROL 体验定位]** (XT) | 该方法定义了将特定体验或特定内容锁定到特定受众的规则。 客户可以在体验级别进行更新。 |

## 优点和注意事项 {#section_56C46ABEF7B945DDA0C1E6D714377123}

| 活动类型 | 优点 | 注意事项 |
|--- |--- |--- |
| 手动&#x200B;**[!UICONTROL A/B测试]** | A/B测试可帮助您全面了解每个体验的表现，而不只是了解哪个体验的表现最佳。 | 在&#x200B;**[!UICONTROL A/B测试]**&#x200B;中，如果在达到样本量之前查看测试结果，则可能会依赖不准确的结果（不能先前“偷看”！）。<P>与&#x200B;**[!UICONTROL 自动分配]**&#x200B;不同，在A/B测试中，即使在您了解到某些体验优于其他体验之后，流量分配仍保持不变。<P>有关&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动的最佳实践的信息，请参阅[A/B测试应该持续多长时间](/help/main/c-activities/t-test-ab/sample-size-determination.md)和[A/B测试常见的十个隐患以及如何避免它们](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)。 |
| **[!UICONTROL 自动分配]** | **[!UICONTROL 自动分配]**&#x200B;降低了典型A/B测试的成本，因为其总体转化率高于手动A/B测试。 转化率更高，因为&#x200B;**[!UICONTROL 自动分配]**&#x200B;会将更多流量推送到具有最高性能的体验，这意味着您可以在测试期结束之前实现该入选体验的益处（您可以偷看！）。 | **[!UICONTROL 自动分配]**&#x200B;标识入选者，但不区分失败者。 如果您必须了解每个体验的性能，那么 A/B 测试更适合。<P>**[!UICONTROL 自动分配]**&#x200B;功能只能与一项高级量度设置配合使用，即“递增计数并保持用户处于活动中”。 如果您不想计算重复的转化次数，则应改用 A/B 测试。 |
| **[!UICONTROL Auto-Target（自动定位）]** | 使用&#x200B;**[!UICONTROL 自动定位]**，机器学习应用于任何类型的体验，包括多页面体验。 **[!UICONTROL 自动定位]**&#x200B;活动还允许您在使用熟悉的A/B测试工作流时获得&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;的值。 | 通过&#x200B;**[!UICONTROL 自动定位]**，如果您希望经常或频繁地更改选件内容，则算法需要在每次更改后有足够的时间来利用它学习到的内容并将内容交付给合适的访客。 |
| **[!UICONTROL Automated Personalization]** (AP) | 通过使用&#x200B;**[!UICONTROL Automated Personalization]**，您可以将所有选件收集到一个位置，并且算法会确定最佳选件组合。 您无需指定或构建每一个体验。 **[!UICONTROL Automated Personalization]**&#x200B;使用与&#x200B;**[!UICONTROL 自动定位]**&#x200B;相同的机器学习算法。 | 当您合并多个产品建议时，会发生组合爆炸，导致需要大量的流量。 **[!UICONTROL Automated Personalization]**&#x200B;算法考虑许多因素；因此，需要最多的流量。<P>**[!UICONTROL Automated Personalization]**&#x200B;不能在[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)中使用报表。 |
| **[!UICONTROL Multivariate Testing]** (MVT) | 使用&#x200B;**[!UICONTROL Multivariate Testing]**，您可以同时测试多个元素。 | **[!UICONTROL 多变量测试]**&#x200B;非常耗时，并且由于存在多个变量，因此它不一定能够令人放心地产生入选的体验。<P>达到完成这种测试所需的流量通常是一项困难的挑战。 所有&#x200B;**[!UICONTROL 多变量测试]**&#x200B;实验都是全因子实验，因此一次太多更改元素可能会快速增加必须测试的多个可能组合。<P>即使是流量相当高的网站也可能无法在可行的时间内完成超过 25 种组合的测试。 |
| **[!UICONTROL 体验定位]** (XT) | 通过&#x200B;**[!UICONTROL 体验定位]**，您可以根据从任何活动结果推导出的见解快速执行操作。<P>例如，如果您进行了A/B测试，测试结果表明，挑战体验的表现并未超出控制体验，但与控制体验相比，访客的特定区段在挑战体验上的转化率高出了四倍，那么您可以使用&#x200B;**[!UICONTROL 体验定位]**&#x200B;将挑战体验引导至该特定区段。 | **[!UICONTROL 体验定位]**&#x200B;不允许您控制跨多个受众的体验拆分百分比。 |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-target-activities-guide.md}}
