---
keywords: 推荐;推荐标准;推荐算法;推荐活动;标准;推荐定向;推荐
description: 了解Adobe [!DNL Target]中的“推荐”活动，这些活动根据以前的用户活动或其他算法自动显示可能让客户感兴趣的内容。
title: 什么是[!DNL Target]推荐？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Recommendations
role: User
level: Beginner
exl-id: 0d986e17-bc99-4c08-a963-7f9a6619609a
TQID: 'https://experienceleague.adobe.com/gR3x6ABhdZNZ4lKvBHpJ-edRj7ZdCKBklMITXaLUhTA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 66%
---
# 推荐入门 {#recommendations}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target Recommendations]的功能、推荐的工作方式以及本节中使用的术语。

>[!ENDSHADEBOX]

[!DNL Adobe Target Recommendations] 活动根据以前的用户活动、偏好或其他标准，自动显示可能让访客感兴趣的产品、服务或内容。 [!DNL Recommendations]将访客导向到他们可能不知道的相关项目，并在正确的时间和正确的地点提供相关内容。

>[!NOTE]
>
>[!DNL Recommendations] 活动作为 [Target Premium 解决方案](/help/main/c-intro/intro.md#premium)的一部分提供。 如果没有 [!DNL Target Premium] 许可证，它们将无法在 [!DNL Target Standard] 中使用。
>
>如果您目前拥有 [!DNL Recommendations Classic]，则请参阅 [经典版推荐与 Target Premium 中的“推荐”活动](/help/main/c-recommendations/c-recommendations-faq/recommendations-classic-versus-recommendations-activities-target-premium.md)以了解有关这两种解决方案的更多信息。

[!DNL Recommendations]跨渠道、应用程序、页面、电子邮件消息和其他投放选项优化并自定义实时建议，以提高参与度和转化率，同时简化管理工作。 使用[!DNL Recommendations]，您可以：

* 创建完善的标准（规则）以自动提供推荐。
* 通过使用一些JavaScript代码片段自动显示推荐。
* 测试和优化显示推荐的标准和设计。
* 报告推荐活动的结果。

下图显示了某个网页上的推荐：

![velocity_example图像](assets/velocity_example.png)

推荐根据访客在网站上的活动，决定如何将产品推荐给该访客。 例如：

| 所需操作 | 推荐 |
|--- |--- |
| 鼓励购买了背包的人也考虑购买登山鞋和登山杖。 | 使用“购买了这个项目，也购买了那个项目的人”标准，创建一个推荐来显示通常一起购买的项目。 |
| 向访客推荐与其正在观看的媒体内容相似的内容，以增加访客在媒体网站上的停留时间。 | 使用“查看了这个项目，也查看了那个项目的人”标准，创建一个推荐来推荐其他视频。 |
| 建议查看有关银行储蓄计划信息的客户也阅读 IRA 帐户相关信息。 | 使用“查看了这个项目，但购买了那个项目的人”标准，显示人们查看某个产品后购买的其他产品，而不显示推荐中的第一个产品。 |

有关上述标准及其他 [!DNL Recommendations] 标准的更多信息，请参阅[标准](/help/main/c-recommendations/c-algorithms/algorithms.md)。

## 术语

在使用[!DNL Recommendations]之前，请熟悉本节中使用的术语。 在设置[!DNL Recommendations]活动时，这些术语会变得更清晰。

| 术语 | 定义 |
| --- | --- |
| 活动 | 通过 [!DNL Target] 中的活动，可针对特定受众使内容个性化并测试页面设计。 [!DNL Recommendations]是[!DNL Target]中可用的活动类型之一。 有关详细信息，请参阅 [Target 活动类型](/help/main/c-activities/target-activities-guide.md)。 |
| 实体 | 实体是指您想推荐的项目。 实体可为产品、内容（文章、幻灯片、图像、电影和电视节目）、工作清单、餐厅等任何事物。 有关详细信息，请参阅[实体](/help/main/c-recommendations/c-products/products.md)。 |
| 信息源 | 信息源用于获取导入到 [!DNL Recommendations] 中的实体。 可以使用 CSV 文件、Google Product Search 信息源格式和 Adobe Analytics 产品分类来发送实体。 有关更多信息，请参阅[信息源](/help/main/c-recommendations/c-products/feeds.md)。 |
| 目录 | 目录指代您的整个产品集（实体）。 您的目录可包含许多收藏集 - 这是一种在逻辑存储桶中组织产品的方法。 |
| 收藏集 | 收藏集指代一组类似或相关的项目，如单个产品类别。 不过，您可以将任何项目分组到一个对您的业务有意义的类别中，例如可以将属于某个价格范围内或具有某种颜色的产品分组到一个类别中，或将可能在某个特定地区引起客户关注的项目分组到一个类别中。 有关详细信息，请参阅[收藏集](/help/main/c-recommendations/c-products/collections.md)。 |
| 标准 | 标准即规则，可根据预先确定的一组访客行为来确定要推荐的产品。<br>标准的一些示例包括： <ul><li>购买了这个项目，也购买了那个项目的人</li><li>查看了这个项目，也查看了那个项目的人</li><li>具有相似属性的项目</li><li>上次购买的项目</li><li>最喜爱的类别</li></ul>  有关更多信息，请参阅[标准](/help/main/c-recommendations/c-algorithms/algorithms.md)。 |
| 设计 | 设计定义 [!DNL Recommendations] 活动中各个推荐的外观，如行、列、表或网格。 本文顶部的插图展示一个 4 x 1 的设计。 有关详细信息，请参阅[创建设计](/help/main/c-recommendations/c-design-overview/create-design.md)。 |
| 位置 | 位置指代网页、移动应用程序或电子邮件上的某个特定内容区域，您从中运行作个性化和优化用途的活动。 |
| 受众 | 受众是看到定位活动的类似活动参加者组。 受众是具有相同特征的一组人员，例如新访客、回访访客或来自中西部的回访访客。 通过“受众”功能，您可以将不同的内容和体验定位到特定的受众，即在适当的时间向适当的人员展示恰当的信息，从而优化数字营销。 有关更多信息，请参阅[受众](/help/main/c-target/target.md)。 |
| “推荐”作为产品建议 | 这是一项功能，通过该功能，可在 A/B 测试（包括自动分配和自动定位）和体验定位 (XT) 活动中包括推荐。 有关更多信息，请参阅[将推荐作为产品建议](/help/main/c-recommendations/recommendations-as-an-offer.md)。 |

## 培训视频：活动类型![概述徽章](/help/main/assets/overview.png)

以下视频介绍了 [!DNL Target Standard/Premium] 中可用的活动类型。 对[!DNL Recommendations]的讨论开始于7:20。

* 介绍 [!DNL Adobe Target] 中包含的活动类型
* 选择相应的活动类型以实现目标
* 介绍适用于所有活动类型的三步引导式工作流

>[!VIDEO](https://video.tv.adobe.com/v/30323?captions=chi_hans)

<!--
## Adobe Target Basics Webinar: Introduction to Recommendations ![Tutorial badge](/help/main/assets/tutorial.png) {#intro-to-recs}

The *Introduction to Recommendations* webinar includes an in-depth exploration of how to leverage the value of [!DNL Adobe Target Recommendations]. Find out how this [!DNL Target] activity automatically displays products or content that might interest your customers by optimizing real-time suggestions based on previous visits. Further, dive into the [!DNL Target] UI for a step-by-step overview of how to build a [!DNL Recommendations] activity.

[Introduction to Recommendations](https://adobecustomersuccess.adobeconnect.com/p8gt31drhs3e/?OWASP_CSRFTOKEN=4bd6cac5d0806167ee0a5449ba93d6300548d09c922bcb751c38973897a5703a)
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-recommendations.md}}
