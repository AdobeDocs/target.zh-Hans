---
keywords: 自动个性化；AP；受众；组合；随机林；多臂老虎机；汤普森采样；ML；机器学习
description: 了解如何在[!DNL Adobe Target]中使用[!UICONTROL Automated Personalization] (AP)活动，这些活动使用高级机器学习将不同的选件变体与每位访客匹配。
title: 什么是[!UICONTROL Automated Personalization] (AP)活动？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Automated Personalization
role: User
level: Beginner, Intermediate
exl-id: 3654dce4-0d6c-42a3-8be7-e081ec478075
TQID: 'https://experienceleague.adobe.com/BBtKgNRTlqNFFoAjr1LQkhHyZeAlXG2h8D7bsndh4kQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '908'
ht-degree: 15%
---
# 开始使用[!UICONTROL Automated Personalization] {#automated-personalization-overview}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动如何匹配每个访客的选件变体，以及在使用它时要考虑什么。

>[!ENDSHADEBOX]

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]**&#x200B;作为[!DNL Target Premium]解决方案的一部分提供。 如果没有 [!DNL Target Premium] 许可证，则此功能在 [!DNL Target Standard] 中不可用。 有关此许可证提供的各项高级功能的更多信息，请参阅 [Target Premium](/help/main/c-intro/intro.md#premium)。

[!DNL Adobe Target]中的&#x200B;**[!UICONTROL Automated Personalization]** (AP)活动将选件或消息组合在一起，并使用高级机器学习根据每位访客的个人客户配置文件将不同的选件变体与其匹配，以便个性化内容并促进提升。

营销人员在他们的网站上实施一个文件，使他们能够指向并单击任何内容，然后使用&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)为该区域直观地创建其他内容选项。 然后，算法会根据系统提供的有关每个访客的所有行为数据自动确定向该访客提供的内容块。

**[!UICONTROL Automated Personalization]**&#x200B;会适应访客行为的变化，因此它可以在没有设定结束日期的情况下运行，以提供持续的提升和个性化。 此模式有时称为“始终运行”。 营销人员不需要先运行测试、分析结果，然后交付入选者，然后再实现提升。 **[!UICONTROL Automated Personalization]**&#x200B;在测试的发现阶段以及面向不同访客时也很有价值。 有关它与&#x200B;**[!UICONTROL 自动定位]**&#x200B;不同之处的详细信息，请参阅[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)。

讨论&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;时，以下术语很有用：

| 术语 | 定义 |
|---|---|
| 多臂老虎机 | 多臂老虎机优化方法可在探索式学习和对该学习的利用之间进行平衡。 |
| 随机森林 | 领先的机器学习方法。 在数据科学术语中，它是一种集成分类或回归方法，通过构建基于访客和访问属性的多个决策树来工作。 |
| 汤普森采样 | 汤普森采样的目标是确定哪个体验是最佳的整体（非个性化）体验，同时最大限度地降低找到该体验的“成本”。 汤普森取样始终挑选入选者，即使两个体验之间没有统计上的差异。 有关更多信息，请参阅[汤普森采样](https://en.wikipedia.org/wiki/Thompson_sampling)。 |

## 个性化模型的工作方式 {#how-ap-works}

**[!UICONTROL Automated Personalization]**&#x200B;使用随机林算法进行个性化。 随机林是一种领先的机器学习方法。 在数据科学术语中，它是一种集成分类或回归方法，通过构建基于访客和访问属性的多个决策树来工作。 在[!DNL Target]内，随机林用于确定哪个体验对于每个特定访客具有最高的转化可能性（或每次访问的最高收入）。

例如，使用Chrome的访客是金会员忠诚会员，并且星期二访问您的网站可能会更倾向于使用体验A转化。来自纽约的访客可能更倾向于使用体验B转化。

有关[!DNL Target]中随机林的详细信息，请参阅[随机林算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)。

| 长宽比 | 工作原理 |
|---|---|
| 每次访问的&#x200B;**优化** | 该算法预测访客进行转化的可能性（或来自转化的估计收入）以提供最佳体验。 访客有资格在现有会话结束时获得新体验，除非该访客位于控制组中。 对照组中的访客看到的体验与第一次访问时相同。 为了保持视觉一致性，体验不会在会话中更改。 |
| **适应访客行为的变化** | 多臂老虎机总是花费一小部分流量在活动期间继续学习，并防止过度利用以前学习到的趋势。 使用最新的访客行为数据每24小时重建一次基础模型。 如果算法无法确定单个访客的入选体验，它将显示使用[汤普森采样](https://en.wikipedia.org/wiki/Thompson_sampling)找到的总体性能最佳的体验，同时继续查找个性化的入选者。 |
| **目标量度** | 模型会不断优化单个目标量度，该量度可以基于转化，也可以基于收入（更具体地说，每次访问产生&#x200B;**[!UICONTROL 收入]**）。 |
| **数据和受众** | [!DNL Target]自动收集关于访客的信息以构建个性化模型。 有关&#x200B;**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;中使用的属性的详细信息，请参阅[Automated Personalization数据收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。 [!DNL Target]还自动使用所有[!DNL Adobe Experience Cloud]共享受众，因此您无需执行任何特定操作即可将受众添加到模型。 有关详细信息，请参阅[Experience Cloud受众](/help/main/c-integrating-target-with-mac/mmp.md)。 |
| **自定义数据** | 营销人员可以上传离线数据（如CRM信息或客户流失倾向分数）或其他自定义数据来构建个性化模型。 可以使用[mbox参数](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}、[配置文件参数](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}或配置文件更新[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}的服务器端API输入数据。 |

## 培训视频：活动类型 {#training-video}

以下视频介绍了 [!DNL Target] 中可用的活动类型。 从5:55开始讨论&#x200B;**[!UICONTROL Automated Personalization]**。

* 介绍 [!DNL Adobe Target] 中包含的活动类型
* 选择相应的活动类型以实现目标
* 介绍适用于所有活动类型的三步引导式工作流

>[!VIDEO](https://video.tv.adobe.com/v/30323?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-automated-personalization.md}}
