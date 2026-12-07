---
keywords: 定位；受众筛选器；受众；筛选器
description: 了解如何在[!DNL Adobe Target]中使用受众筛选器查看共享特征的访客的数据。
title: 适用于报表的受众筛选器
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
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
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# 适用于报表的受众筛选器 {#audience-filters}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用受众筛选器来比较特定访客组的体验性能，以及设置受众筛选器时应遵循的准则。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的受众筛选器（或称受众）是指共享特定特征或一组特征的访客组。 它们指定用于报表的受众，以便可以将受众的表现与整体流量进行比较。 例如，与一般流量相比，这些量度会显示各种流量源的入选者是否不同。 受众过滤器可帮助发现可能使用不同内容定位的受众，因为在许多情况下，一个入选者并不适合所有流量。

例如，从特定搜索引擎访问页面的访客可能是一个受众。 其他受众可能会基于性别、年龄、位置、注册状态、购买历史记录，或几乎可以收集到的有关访客的任何其他详细信息。 受众过滤器划分访客流量并比较每个流量区段的体验性能。

## 准则 {#guidelines}

如果您计划在活动中使用受众筛选器，请考虑以下准则：

* **访客可以位于多个受众中。** 如果设置了两个受众（例如，“新访客”和“来自Google的访客”），并且人员同时符合这两个条件，则两个受众都会计数并跟踪此访客。 因此，受众中的访客总和并不等于活动中的访客数。
* **在启动活动之前设置受众。** 无法以追溯方式检索受众数据。 如果在活动开始之前未配置受众过滤器，然后在活动运行一段时间后使用受众过滤器，则不会收集已过去时间的数据。
* **从两到四个受众开始。** 将重点放在基本信息上，例如流量源。
* **根据需要重命名受众。** 可以在不影响数据的情况下重命名受众，以使受众名称对收集到的结果更有意义，即使活动处于活动状态也可重命名。
* **输入精确值。** 受众筛选器的值区分大小写。 例如，对于按城市进行过滤的受众，使用“OR”条件包括可能的拼写和大小写变体，例如“Vienna”、“vienna”、“wien”和“Wien”。
* 从[!UICONTROL 受众]列表创建的&#x200B;**受众可重复使用。** 作为活动的一部分创建的受众无法重复使用。

## 设置和报告受众 {#set-up-audiences}

下表列出了使用描述受众的页面来设置和报告受众的任务：

| 任务 | 主题 |
|--- |--- |
| 创建适当的活动或测试。 | [活动和测试](/help/main/c-intro/target-key-concepts.md) |
| 创建受众（如有需要）。 | [创建受众](/help/main/c-target/c-audiences/create-audience.md) |
| 合并多个受众（如有需要）。 | [合并多个受众](/help/main/c-target/combining-multiple-audiences.md) |
| 在活动的目标和设置页面上应用受众。 | A/B测试、体验定位和多变量测试： [目标和设置](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization： [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>推荐： [推荐活动设置](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>活动设置： [活动设置](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| 查看包含受众筛选器相关信息的报表。 | [报表设置](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
