---
keywords: 概述和参考
description: 了解Adobe Target中包含哪些访客配置文件以及在何处查找有关这些配置文件的更多信息。
title: 访客资料入门
feature: Audiences
role: User
level: Beginner
exl-id: 199085a6-1519-4c73-8189-33b4ea4fff24
TQID: https://experienceleague.adobe.com/oE6rx35AP7WCsWB00kFckBb0rRQ0DGeKHZIXlZmbye0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 0c265c27dbce4051d3973fd5cfc9125523a523e5
workflow-type: tm+mt
source-wordcount: '238'
ht-degree: 9%
---
# 访客资料入门 {#get-started-visitor-profiles}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解访客资料包含哪些内容、[!DNL Target]存储这些资料的位置，以及在何处查找有关这些资料的更多信息。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的访客配置文件包含有关访客如何使用页面和品牌的其他优化内容位置的信息。

如果[!DNL Target]与其他[!DNL Adobe Experience Cloud]解决方案（如[!DNL Adobe Analytics]）一起使用，[!DNL Experience Cloud Audiences]会在各个解决方案之间共享访客信息。

默认情况下，[!DNL Target]配置文件信息存储在单个第一方Cookie中。 但是也可以轻松更改该配置，使其提供第三方 Cookie。

以下页面包含更多信息：

| 页面 | 描述 |
|---|---|
| [访客配置文件生命周期](visitor-profile-lifetime.md) | 访客配置文件的过期时间以及如何延长配置文件生命周期。 |
| [轮廓属性](profile-parameters.md) | 特定于访客的参数，存储在访客配置文件中，并用于使内容个性化的活动。 |
| [类别亲和度](category-affinity.md) | [!DNL Target]如何捕获访客查看的类别并计算访客对每个类别的亲和度，以便对其进行定位和细分。 |
| [客户属性](working-with-customer-attributes.md) | 如何使用客户关系管理(CRM)数据库中的企业客户数据来进行内容定位。 |
| [mbox3rdPartyID的实时配置文件同步](3rd-party-id.md) | 如何使用组织的访客ID `mbox3rdPartyId`，如忠诚度计划的会员ID。 |
| [配置文件和变量词汇表](variables-profiles-parameters-methods.md) | 配置文件脚本中有用的配置文件、变量和参数的列表。 |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-visitor-profile.md}}
