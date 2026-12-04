---
keywords: 概述和参考;活动类型;简介
description: 了解 Adobe Target 的基础知识。 本文向您介绍 Target、其活动类型以及其他功能。
title: Target 关键概念
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Target 关键概念 {#target-key-concepts}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target]的主要概念：活动、位置、体验、选件和受众。

>[!ENDSHADEBOX]

这些概念是[!DNL Adobe Target]中每个测试和个性化的构建块。 了解每个人的描述可以更轻松地规划活动并了解他们如何协同工作。

## 活动和测试 {#activities-and-tests}

活动可决定网站访客可能遇到的体验。

例如，某个活动可以测试两个登陆页面：一个突出显示女士夏季鞋，另一个突出显示更一般的夏季服装。 活动可确定控制每个页面何时显示的条件，以及确定哪个页面更成功的量度。 当满足特定条件（如特定日期）或批准活动并稍后取消激活该活动时，活动就会开始和结束。

在设计活动时仔细规划。 确定活动何时开始以及持续时间，然后列出选件并为每个选件分配目标受众。

### 活动类型 {#activity-types}

[!DNL Target]包含多种活动类型。 下表概述了每种类型，并提供了用于了解更多信息的链接。 为了帮助选择最佳活动类型，[!DNL Target]团队还创建了[Adobe Target活动指南](/help/main/c-activities/target-activities-guide.md)。

| 活动类型 | 描述 |
|---|---|
| [A/B 测试](/help/main/c-activities/t-test-ab/test-ab.md) | 比较两个或更多版本的网站内容，以查看在预先指定的测试期间，哪个版本最有利于提高转化。 |
| [自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 在两个或更多体验中标识一个入选者，并自动为入选者重新分配更多流量以提高转化，同时测试继续运行和学习。 |
| [自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 使用高级机器学习找出从多种由营销人员定义的体验中找出表现好的体验。 自动定位活动根据每位访客的个人客户配置文件和具有相似配置文件的先前访客的行为，为每位访客提供量身定制的体验，以便个性化内容并促进转化。 |
| [使用 Analytics 数据](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | 将活动配置为使用[!DNL Adobe Analytics]作为报表源。 此活动类型要求[!DNL Adobe Experience Cloud]帐户同时与[!DNL Analytics]和[!DNL Target]关联。 |
| [多变量测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT)可通过比较页面上各元素中的选件组合，来确定哪个组合对特定受众的效果最佳，以及哪个元素对活动成功的影响最大。 |
| [体验定位](/help/main/c-activities/t-experience-target/experience-target.md) | 体验定位(XT)根据一组营销人员定义的规则和标准向特定受众提供内容。 |
| [自动个性化](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP)可将各种选件或消息进行组合，并且使用先进的机器学习技术，根据每位访客的个人客户配置文件将不同的变体与其匹配，以便个性化内容并促进转化。 |
| [推荐](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | 确定如何向网站访客建议产品，具体取决于该访客在网站上的活动。<br>例如，为了鼓励购买了背包的人考虑购买登山鞋和登山杖，推荐可以显示通常一起购买的商品，使用“购买了这个的人也购买了那个”算法。 为了鼓励访客在媒体网站上花费更多时间，推荐可以推荐与正在观看的视频类似的视频，使用“查看了这个项目，也查看了那个项目的人”算法。 |

>[!NOTE]
>
>推荐现在可以包含在A/B测试（包括自动分配和自动定位）和体验定位活动中。 请参阅[“推荐”作为产品建议](/help/main/c-recommendations/recommendations-as-an-offer.md)。 此功能需要[Target Premium许可证](/help/main/c-intro/intro.md#premium)。

## 位置 {#locations}

通常，位置是指网站上的页面。 位置也可以是移动应用程序、电子邮件或运行优化的任何其他位置中的位置。

位置对于活动和体验而言是不可或缺的。 每个位置都可以同时进行以下一项或两项操作，或者都不执行：

* 为访客显示和交换内容。
* 记录访客行为。

在[!DNL Target Standard]中，位置可以是页面上的任何元素，但前提是每个要跟踪的页面的`<head>`部分中包含一行用于启用[!DNL Target]的代码。 这一行代码会调用所需的JavaScript库，以便收集信息并将定位体验交付给访客。

将位置与受众相结合，可提供数量几乎无限的定位信息选项。 例如，以前从未访问过网站的访客可以看到新客户的折扣优惠券，而页面可以显示针对以前访问过网站的访客重新访问客户而优化的优惠。

位置还可以跟踪访客在网站中的进度，以及访客是否完成特定的成功量度，例如将项目添加到购物车或完成购买。

## 体验和页面设计 {#experiences}

体验（有时也称为方法）可定义页面上显示的内容以及其他页面元素，例如链接。

当满足特定的定位条件时，体验会确定在特定位置显示哪些选件。 例如，体验可以在页面顶部向回访访客显示为期两天的送货选件，向首次访客显示同一位置的10%折扣。

体验由页面上显示的选件、图像资源或其他HTML元素（例如链接）组成，可推动访客获得所需的结果。 [!DNL Target]将位置、选件和体验整合在一起，用于决定在特定测试期间要在网站上显示的内容。

体验也可以是一种不同的页面设计。 例如，一个体验可以在页面顶部具有一组链接，而另一个体验具有不同的链接，或具有相同链接的顺序不同。 测试还可以确定一个图像是否比另一个图像提供了更大的提升度，或者广告是否更有可能在页面顶部附近或不同位置被点击。

[!DNL Target]跨数字接触点优化每个访客的体验，并测试不同体验以确定哪个体验最成功。 仔细定位体验可确保网站访客在页面上的正确位置看到最相关的选件，从而提高成功访问的可能性。

## 产品建议 {#offers}

选件是指在营销活动或活动期间在网页上显示的内容。 在测试网页时，每个体验的成功程度通过位置中的不同选件进行衡量。

一个选件可以包含不同类型的内容，这些内容包括：

* 图像
* 文本
* HTML
* 链接
* 按钮

例如，根据访客以前是否访问过网站，网页可以显示两个选件中的任意一个。

## 受众 {#audiences}

受众定义了活动的目标，并可在定位可用的任何位置使用。 它们可以为符合特定标准的活动参加者优化目标内容。

[!DNL Target] 受众是一组定义的访客标准。 选件可以定位到特定受众（或区段），并且只有属于该受众的访客才能看到定位到他们的体验。 例如，活动可以定位由使用特定浏览器或操作系统的访客、来自一个地理区域的访客或从特定搜索引擎访问页面的人组成的受众。

可以保存受众以供多个活动重复使用，也可以为特定活动创建受众。

| 受众类型 | 描述 |
|---|---|
| 可重用受众 | 可以为任何活动选择。 对某个可重用受众进行更改时，该受众在使用它的所有活动中也会发生相应的更改。 |
| 自定义区段 | 也称为特定于营销活动的区段。 特定于Target Classic中的活动。 创建为营销活动的一部分，无法在其他营销活动中重复使用。 |
| 共享受众 | 可以在[!DNL Adobe Experience Cloud]解决方案之间共享。 有关示例，请参阅[受众](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-Hans&?lang=zh-Hans)。 |

有关访客配置文件如何跟踪网站访客信息的信息，请参阅[访客配置文件](/help/main/c-target/c-visitor-profile/visitor-profile.md)。

## 培训视频 {#training-videos}

以下视频包含有关本页面上讨论的概念的更多信息。

+++ 活动类型(9:03)

以下视频介绍了 [!DNL Target Standard/Premium] 中可用的活动类型。

* 介绍 [!DNL Adobe Target] 中包含的活动类型
* 选择相应的活动类型以实现目标
* 介绍适用于所有活动类型的三步引导式工作流

>[!VIDEO](https://video.tv.adobe.com/v/30323?captions=chi_hans)

+++

+++ 在Adobe Target中使用受众(6:21)

以下视频介绍了如何在 [!DNL Target Standard/Premium] 中使用受众。

* 解释术语“受众”
* 介绍使用受众进行优化的两种方式
* 在“受众”列表中查找受众
* 将活动定位到受众
* 在活动中使用受众进行被动报告

>[!VIDEO](https://video.tv.adobe.com/v/30336?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
