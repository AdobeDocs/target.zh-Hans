---
keywords: Target Standard;推荐;Target Premium;自动个性化;自动定位;自动定位;权限;adobe target 是什么;
description: 了解 Adobe [!DNL Target] Standard 和 Adobe [!DNL Target] Premium 的基础知识。[!DNL Target] Premium 包含标准产品中不提供的高级功能。
landing-page-description: 使您的客户体验个性化以尽可能提高您的网站和移动网站、应用程序、社交媒体和其他数字渠道的收入。
short-description: 个性化客户体验以最大限度地提升网站和移动站点、应用程序、社交媒体和其他数字渠道的收入。
title: 什么是 Target？
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# [!DNL Target]简介 {#intro-target}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target]是什么，[!DNL Target Standard]和[!DNL Target Premium]有何不同，以及在何处查找欢迎套件和培训资源。

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="每日流量"
>abstract="每天参与试验的用户数量。 如果您不清楚每日流量，请在上方选择“流量”，计算器将根据您输入的其他值自动计算每日流量。"

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="设置测试"
>abstract="这些字段用于定义 A/B 测试、预期结果以及所需的结果置信度。 系统将自动计算与您在上方所选项目对应的字段值。 请在其余字段中填写预期值。"

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="体验数量"
>abstract="试验中的变体数量，包括对照组。 A/B 测试包含 2 个试验组。 5 个变体加上 1 个对照组，共计 6 个试验组。 试验组越多，所需流量也越大，且需按比例增加，以维持统计功效。"

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="A/B 测试持续时间"
>abstract="试验将运行的天数。 持续时间越长，试验收集数据的时间就越充足，从而能够可靠地检测出更小的效应。 持续时间较短时，需要更大的效应或更多的每日流量，才能得出可靠的结果。"

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="最小可检测效应"
>abstract="值得检测的最小提升幅度，即足以促使您采取行动的最小量度变化幅度。 此处指以百分点表示的提升幅度，而非相对于基准值的百分比变化。 例如，如果基准值为 5%，且提升 1 个百分点就有实际意义，请输入 1。"

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="预期提升幅度"
>abstract="您预期试验带来的提升幅度。"

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="变量"
>abstract="量度值的离散程度，而非其平均值。 点进率这类量度（取值主要为 0 和 1）的变量较小，而每用户收入这类量度（少数用户消费金额高，多数用户消费金额低）的变量则可能大得多。 如果不确定，请保留默认值 1。"

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="置信度"
>abstract="在认定结果反映真实效应之前，您需要多大程度的把握来确认该结果并非偶然产生，即统计显著性的判定阈值。 95% 的置信度意味着出现假阳性结果的概率不超过 5%。 置信度越高，出现假阳性结果的概率就越低，但所需的数据也越多。"

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="统计功效"
>abstract="当效应确实存在时检测出该效应的概率，即试验的灵敏度。 80% 的统计功效意味着有 80% 的概率检测出真实存在的效应。 统计功效越高，出现假阴性结果的概率就越低，但需要更多流量或更长的运行时间。"

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="流量模式"
>abstract="用户参与试验的方式。 持续：在试验运行期间，每天都有用户参与试验。 随着试验结果不断产生，流量会自动向表现更好的变体倾斜。"

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="量度类型"
>abstract="您要衡量的量度类型。 百分比：适用于点击或转化等二元结果，即每位用户只有执行或未执行某项操作两种情况。 数值：适用于收入或页面浏览量等量度，这类量度的值可能因用户而异，差异较大。"

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="每日流量"
>abstract="每天参与试验的用户数量。 适用于持续运行多天的试验。在此类试验中，随着试验结果不断产生，流量会自动向表现更好的变体倾斜。"

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="基准量度值"
>abstract="试验开始前的当前表现，即对照组的平均值。 此字段始终为必填项。 对于百分比量度，请输入百分数：例如，如果目前有 5% 的访客点击“立即购买”，请输入 5。 对于计数量度，请直接输入原始数值（可含小数）。"


[!DNL Adobe Target]是[!DNL Adobe Experience Cloud]的一部分，它提供了一些工具来个性化跨Web、移动站点、应用程序、社交媒体和其他数字渠道的客户体验。 [!DNL Target]有助于最大限度地增加收入，并且可以许可为[!DNL Target Standard]或[!DNL Target Premium]。

下图总结了两个许可证的功能：

![Adobe Target概述： Target Standard和Target Premium的功能](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard]是[!DNL Adobe Target]的前端。 它支持对A/B测试和基于规则的定位活动进行可视化创建和管理。 [!DNL Target]支持在[**[!UICONTROL 可视化体验编辑器]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)工作流内外的自定义代码插入。 [!DNL Target Standard]为您的数字财产提供简化的实施策略，每个页面上有一行代码管理您的网站与[!DNL Target]之间的所有通信。

行业最佳实践已集成到[!DNL Target Standard]中，因此它既适合新用户，也适用于经验丰富的用户。 您可以使用[!DNL Adobe Experience Cloud]共享数据和结果并与团队成员协作。

## [!DNL Target Premium] {#premium}

[!BADGE 高级]{type=Positive}

[!DNL Target Premium]是高级产品，需要许可证才能向[!DNL Target Standard]添加高级功能。 [!DNL Target]指南中的所有[!DNL Target Premium]文章都在每个页面的顶部或受影响文本附近的内联包含&#x200B;**[!UICONTROL Premium]**&#x200B;徽章。 **[!UICONTROL Premium]**&#x200B;徽章可点击，且链接至此部分。

[!DNL Target Premium]包括以下功能：

| 功能 | 详细信息 |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | 使用高级机器学习算法提供个性化体验并提高数字交互的转化率。 AP记录访客活动并构建配置文件以将内容定位到类似的访客。 它跟踪个人和群体对内容的响应，并使用建模功能根据关于访客的所有已知信息自动定位每个访客。 AP是完全自动化的，并以最少的人工分析持续学习。 它构建各种模型，以确定访客可能对哪些产品感兴趣，并收集和存储访客配置文件中的信息。 多个算法可确保为系统提供最佳模型。 |
| [**[!UICONTROL Auto-Target（自动定位）]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 使用高级机器学习找出高性能、由营销人员定义的体验。 然后，根据每位访客的个人客户配置文件和具有相似配置文件的先前访客的行为，为每位访客提供量身定制的体验。 **[!UICONTROL 自动定位]**&#x200B;有助于使内容个性化并促进转化。 |
| [**[!UICONTROL 推荐]**](/help/main/c-recommendations/recommendations.md) | 根据以前的用户活动自动显示客户可能感兴趣的产品或内容的活动。 **[!UICONTROL 推荐]**&#x200B;有助于将客户导向到他们可能不知道的相关项目。 查看[推荐示例](#recommendations-examples)。 |
| [**[!UICONTROL 选件形式的推荐]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | 允许您在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 自动分配]**、**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]** (XT)活动中包含推荐。 请参阅[“推荐”作为产品建议](#recommendations-as-an-offer)。 |
| [**[!UICONTROL 企业用户权限]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | 允许您创建不同的项目，并为每个项目分配不同的权限给单个用户。 请参阅[企业用户权限](#enterprise-user-permissions)。 |

### Recommendations示例 {#recommendations-examples}

推荐根据客户在网站上的活动，确定向客户推荐产品的方式。 下表显示了一些示例：

| 目标 | 推荐 |
|--- |--- |
| 鼓励购买了背包的人也考虑购买登山鞋和登山杖。 | 使用“购买了这个项目，也购买了那个项目的人”标准，创建一个推荐来显示通常一起购买的项目。 |
| 通过推荐与当前观看内容类似的视频内容，增加访客在您的媒体网站上花费的时间。 | 使用“查看了这个项目，也查看了那个项目的人”标准，创建一个推荐来推荐其他视频。 |
| 建议查看有关银行储蓄计划信息的客户也阅读 IRA 帐户相关信息。 | 使用“查看了这个项目的用户也购买了”标准，创建一个推荐来显示用户查看了一个产品后购买的其他产品，而不显示推荐中的第一个产品。 |

### 产品建议形式的推荐 {#recommendations-as-an-offer}

[**[!UICONTROL 推荐作为选件]**](/help/main/c-recommendations/recommendations-as-an-offer.md)允许您在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 自动分配]**、**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]** (XT)活动中包含推荐。 它提供以下功能：

* 可在同一活动中测试和锁定推荐和非推荐内容。
* 尝试在页面上放置推荐，包括多个推荐的顺序。
* 使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;自动将流量推送到性能最佳的推荐体验。
* 通过使用&#x200B;**[!UICONTROL 自动定位]**，根据个人资料动态地将访客分配给量身定制的推荐体验。

### 企业用户权限 {#enterprise-user-permissions}

[**[!UICONTROL 企业用户权限]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions)允许您创建不同的项目（在[!DNL Adobe Admin Console for Enterprise]中称为“产品配置文件”）。 您可以将不同的权限分配给单个用户，以定义该用户对每个项目的访问权限。

这些项目可与报表包在[!DNL Adobe Analytics]中的工作方式进行比较。 每个项目都可以拥有其特定用户，而这些用户可以具有适用于一组属性的特定角色。 因此，您可以限制用户的查看、编辑、审批和发布访问权限。 可根据区域、环境（开发/暂存/生产）、渠道或其他自定义标准限制用户。

## Beta功能 {#beta}

[!BADGE Beta]{type=Informative}

[!DNL Adobe Target]团队经常为选定的客户启用新功能以进行测试和提供反馈。 在测试期结束后，将在未来[!DNL Target Standard/Premium]版本中为所有客户启用这些功能，并在发行说明中宣布。

[!DNL Target]指南中描述Beta功能的文章包括在每个页面顶部或受影响文本附近的内联的Beta徽章。 Beta徽章可单击，并包含指向此部分的链接。

## 经典版推荐 {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] 是一个旧版产品，不再许可给新客户。 为了获得最佳的[!DNL Recommendations]体验，请升级到[!DNL Adobe Target Premium]中提供的[!DNL Recommendations]活动，如[Target Premium](#premium)部分所述。

[!DNL Recommendations Classic]可根据网站上以往的用户活动自动显示客户可能感兴趣的产品或内容。 “推荐”有助于将客户导向到在其他情况下他们可能不知道的项目，从而提高网站产生的销售额。

有关更多信息，请参阅 [Recommendations Classic 文档](/help/main/assets/adobe-recommendations-classic.pdf)。

## Experience League： Adobe [!DNL Target]欢迎套件 {#kit}

使用欢迎套件在[!DNL Adobe Target]上构建您的优化和个性化项目。 该欢迎套件包括关键信息、工具和资源，以帮助您准备和启动您的第一个[!DNL Target]活动，以及短期快速入选和长期优化策略的想法。

[Adobe Target欢迎套件](/help/main/c-intro/target-welcome-kit.md)

## 培训视频：活动类型(9:03) ![概述徽章](/help/main/assets/overview.png)

以下视频介绍 [!DNL Target Standard/Premium] 中提供的活动类型以及 [!DNL Target] 三步引导式工作流程可怎样帮助您实现网站目标。 观看视频后，您可以：

* 描述[!DNL Adobe Target]中包含的活动类型。
* Select适合的活动类型以实现您的目标。
* 描述适用于所有活动类型的三步引导式工作流。

>[!VIDEO](https://video.tv.adobe.com/v/30323?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
