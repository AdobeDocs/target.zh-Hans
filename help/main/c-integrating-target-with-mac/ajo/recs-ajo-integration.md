---
keywords: ajo；adobe journey optimizer；adobe journey optimizer target集成；推荐；target推荐；集成
description: 将[!DNL Adobe Target Recommendations]与[!DNL Adobe Journey Optimizer]集成。
title: 集成Target“推荐”和Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#beta newtab=true" tooltip="[!DNL Adobe Target]中有哪些Beta功能。"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# 集成[!DNL Adobe Target Recommendations]和[!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target Recommendations]如何与[!DNL Adobe Journey Optimizer]集成，包括要求和示例用例。

>[!ENDSHADEBOX]

本页提供了将[!DNL Adobe Target Recommendations]与[!DNL Adobe Journey Optimizer]集成以交付互联、情境式和个性化的客户体验的用例和指南。

该集成有助于提高转化率，并显示包含个性化推荐的电子邮件的影响。

## 要求 {#requirements}

以下要求适用于[!DNL Target Recommendations]和[!DNL Adobe Journey Optimizer]集成。

| 要求 | 详细信息 |
|---|---|
| [!DNL Adobe Target] | 使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}实现的[[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium)。 此功能在[!DNL Target Standard]许可证中或在at.js或其他[!DNL Target] SDK中实施[!DNL Target]时不可用。 |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target=_blank} 更改报表包。 |

## 示例用例 {#sample-use-cases}

以下用例是将[!DNL Target Recommendations]与[!DNL Adobe Journey Optimizer]集成的一些可能用例。

### 放弃购物车后发送个性化电子邮件

[!DNL Adobe Journey Optimizer]在放弃购物车后发送个性化电子邮件。 此使用案例基于以下客户：访问网站，将商品放入购物车，然后离开网站而未完成购买过程。

在指定的时间段（可能是几个小时或一天）之后，[!DNL Journey Optimizer]中的自定义操作会调用[!DNL Target Recommendations]，以使用基于[购物车的推荐](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)算法确定放弃的购物车的内容。 [!DNL Journey Optimizer]随后向此访客发送一封个性化电子邮件，提醒其购买流程未完成，同时还会发送指向放弃项目的图像和链接。

例如，访客访问了一家服装公司的网站，并在购物车中置入了两件冬季外套和一件运动衫。 然后，访客会分心并离开网站，或者不确定购买行为并关闭浏览器或应用程序。

### 网站访问后发送批量电子邮件，提醒访客查看了哪些项目

[!DNL Adobe Journey Optimizer]在网站访问后发送批量电子邮件，提醒访客查看了哪些项目。 此使用案例基于以下访客：访问网站，查看各种项目，然后离开网站或应用程序，而不将项目放入购物车。

在指定的时间段后，[!DNL Journey Optimizer]中的自定义操作会调用[!DNL Target Recommendations]，以确定每个访客使用每个访客的[!DNL Adobe Experience Cloud Identifier] (ECID)、访客的[!DNL Target]配置文件以及基于[用户的](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)算法查看了哪些项目。 [!DNL Adobe Journey Optimizer]随后向符合条件的受众的每个成员发送一封个性化电子邮件，其中包含访客查看过的项目的图像和链接，以便让访客返回并购买。

在此方案中，使用&#x200B;**[!UICONTROL Experience Cloud访客ID]** (ECID)和每个访客的[!DNL Target]个人资料的内容来根据最近查看的算法生成推荐。

例如，访客访问了零售网站并查看了多个手表。 此访客的[!DNL Target]配置文件已更新为已查看监视项目的列表。 [!DNL Target]使用访客的ECID和[!DNL Target]配置文件将推荐发送给[!DNL Journey Optimizer]。 [!DNL Journey Optimizer]然后发送一封电子邮件，其中包含该访客使用最近查看的算法查看的监视项目的图像和链接。 另一个访客会收到一封个性化电子邮件，其中包含该访客查看过的项目的图像和链接。 对于每个访客，每个电子邮件都会进行个性化设置。

### 在网站访问后向符合条件的访客批量发送电子邮件以建议热门项目

在网站访问后，[!DNL Adobe Journey Optimizer]会向符合条件的访客发送批量电子邮件以建议常用项目。 此用例基于访客访问网站但不查看任何特定项目。 电子邮件会批量发送给符合特定受众条件的所有访客。

例如，访客不会查看任何特定的手表。 或许访客只是简单地点击了网站，并查看了类别页面或博客条目。 因此，[!DNL Target]配置文件没有有关最近查看的项目的具体信息。 在这种情况下，[!DNL Target Recommendations]使用[备用推荐](/help/main/c-recommendations/c-algorithms/backup-recs.md)，以便[!DNL Journey Optimizer]可以发送一封电子邮件，其中包含网站上的热门项目的图像和链接，以便让访客返回并可能进行购买。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
