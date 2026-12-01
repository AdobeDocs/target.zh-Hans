---
keywords: 优先级;体验创建;优先级;体验;受众;切换体验;可视化体验编辑器
description: 了解访客如何在配置文件发生更改时在[!DNL Adobe Target] [!UICONTROL 体验定位] (XT)活动中的体验之间进行切换。
title: 访客能否在[!UICONTROL 体验定位]活动中切换体验？
feature: Experience Targeting
role: User
level: Intermediate
exl-id: 8d931764-8ba7-4eac-99db-60659086b8be
TQID: 'https://experienceleague.adobe.com/4bBukCristluFUClhewMcSsNMTPjLjXEqM1QyyropKU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '825'
ht-degree: 20%
---
# 在[!UICONTROL 体验定位]中切换体验 {#switching-experiences}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解在&#x200B;**[!UICONTROL 体验定位]**&#x200B;活动中优先级的工作方式，以及访客如何随着其配置文件的变化而在体验之间切换。

>[!ENDSHADEBOX]

通过&#x200B;**[!UICONTROL 体验定位]**，您可以控制访客在其配置文件演变时看到的体验。 访客的配置文件可能会以多种方式更改，您可能希望根据这些更改展示不同的内容。 下表列出了一些示例：

| 场景 | 详细信息 |
|--- |--- |
| 地理位置 | 访客出差或外出旅游时，可能会从不同的地理位置访问您的网站或移动设备应用程序。 |
| 客户状态 | 访客尚未创建帐户或购买产品时，可能会将其视为潜在客户。 |
| 类别亲和力 | [!DNL Target]中的[类别亲和度](/help/main/c-target/c-visitor-profile/category-affinity.md)功能会自动捕获访客查看的类别，然后计算每个类别的访客亲和度，以便进行定位。 例如，查看了您网站上有关特定主题的多篇文章的访客，将会看到与该主题相关的内容。 |
| 每周时间 | 随着周末临近，您可能想要向访客显示与电影、美食或其他类型的娱乐活动有关的内容。 |

若要在[!DNL Target]中使用这些功能，在使用&#x200B;**[!UICONTROL 体验定位]**&#x200B;活动时，请务必了解以下信息。

## 如何为访客提供服务 {#how-visitors-are-served}

[!DNL Target] UI中体验的顺序（从上到下）控制其优先级，因此先定义更具针对性的体验，然后再定义更具针对性的体验。 下表总结了访客在各种情况下看到的内容。

| 情况 | 访客看到的内容 |
|--- |--- |
| 访客符合多个受众的条件。 | 具有较高优先级的体验的内容。 |
| 访客开始符合具有较高优先级的体验的受众的条件。 | 访客将切换到更高优先级的体验。 |
| 访客不再符合当前受众的资格，但开始符合较低优先级的体验的资格。 | 访客切换到优先级较低的体验。 |
| 访客不再符合当前体验的资格条件，也无法符合其他体验的资格条件。 | 默认内容。 |
| 该访客没有资格获得任何其他体验，并且上一个体验被定位到“所有访客”。 | “所有访客”体验。 此体验“捕获”不符合任何其他体验资格的访客。 |
| 定位到“所有访客”的体验不是顺序中的最后一个。 | 仍会评估低于“所有访客”体验的列出的目标体验。 |
| 活动只有一个体验，且访客不再符合其受众的条件。 | 访客将保留在体验中。 |

## 示例 {#examples}

以下示例说明了这些情况。

### 优先级：纽约和美国

如果您有两个体验，一个针对“美国”，一个针对“纽约”，则位于纽约的访客符合这两个受众的资格。 因此，您必须先在[!DNL Target] UI中定义“New York”体验，然后再定义“United States”体验。 这种做法可确保更具针对性的“纽约”体验具有更高的优先级，如以下示例所示：

![优先级：纽约 > 美国](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_priority_ny_us-refresh.png)

### 切换到优先级更高的体验：从美国到德国

在以下活动设置中，一位访客先在美国访问了您的网站，然后又来到了德国并在德国再次访问您的网站。 在首次访问期间，该访客符合体验 A（美国访客）的条件。 在德国访问您的网站后，该访客切换到了体验 B（德国访客）。

![优先级：美国 > 德国](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_priority_us_germany-refresh.png)

### 离开观众：美国到法国

在以下活动设置中，一位访客先在美国访问了您的网站，然后又来到了法国并再次访问您的网站。 在首次访问期间，该访客符合体验 A（美国访客）的条件。 在法国访问您的网站后，该访客将停留在原始体验中。

![优先级：美国>德国，来自法国的访客](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_priority_us_germany-refresh.png)

### 定位到所有访客的体验

在以下活动设置中，一位访客先在美国访问了您的网站，然后又来到了德国并在德国再次访问您的网站。 在首次访问期间，该访客符合体验 A（美国访客）的条件。 在德国访问您的网站后，该访客将停留在体验A（美国访客）中。

![优先级：美国 > 所有访客](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_priority_us_not_us-refresh.png)

如果这不是您所期望的结果，您可以创建一个新受众，并将其明确定义为与目标受众相反的受众，如以下示例所示：

![优先级：美国 > 非美国](/help/main/c-activities/t-experience-target/t-xt-create/assets/not-us.png)

### 单体验活动

对于单个体验&#x200B;**[!UICONTROL 体验定位]**&#x200B;活动，即使访客不再符合体验的受众条件，访客仍会保留在该体验中。 如果这不是您所期望的结果，您可以再创建一个体验，并将其定位到相反的受众（例如，与“美国”相对的“非美国”）。 作为另一个选项，您可以创建一个&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动，并将其定位到分配了100%流量的所需受众，如以下示例所示：

![优先级：一个体验](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_priority_one_experience-refresh.png)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-experience-target-t-xt-create-xt-switching-experiences.md}}
