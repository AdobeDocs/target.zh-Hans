---
keywords: a4t；A4T；Analytics作为Target报表源；Analytics for Target
description: 了解如何在[!DNL Target]中创建使用[!DNL Analytics]作为报表源(A4T)的[!UICONTROL 自动分配]和[!UICONTROL 自动定位]活动。
title: 对[!UICONTROL 自动分配]和[!UICONTROL 自动定位]活动的A4T支持
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# 对[!UICONTROL 自动分配]和[!UICONTROL 自动定位]活动的A4T支持 {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置将[!DNL Analytics]用作报表源(A4T)的&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动、支持哪些目标量度以及适用的限制。

>[!ENDSHADEBOX]

[!DNL Adobe Target]到 — [!DNL Adobe Analytics]的集成，称为[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)，支持&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动。 通过A4T集成，可以执行以下操作：

* [自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)多臂赌博机功能可将流量引导到入选体验。
* [自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)集成机器学习算法为每个访客选择最佳体验。 **[!UICONTROL 自动定位]**&#x200B;根据每个用户的个人资料、行为和上下文选择最佳体验，同时使用[!DNL Adobe Analytics]目标量度和[!DNL Adobe Analytics]的报告和分析功能。

## 开始之前 {#before-you-begin}

A4T必须为[实现才能与A/B测试和体验定位活动](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)一起使用。 当使用`analyticsLogging = client_side`时，`sessionId`值还必须传递给[!DNL Analytics]。 有关详细信息，请参阅[Analytics for Target (A4T)报表](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=zh-Hans){target=_blank}。

## 设置活动 {#set-up-activity}

以下步骤创建使用[!DNL Analytics]作为报表源的&#x200B;**[!UICONTROL 自动分配]**&#x200B;或&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动。

1. 在[创建&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)时，请单击&#x200B;**[!UICONTROL 定位]**&#x200B;页面上的&#x200B;**[!UICONTROL 流量分配]**&#x200B;控件，然后在右窗格中选择&#x200B;**[!UICONTROL 自动分配到最佳体验]**&#x200B;或&#x200B;**[!UICONTROL 自动定位以提供个性化体验]**。

   ![流量分配方法设置](/help/main/c-activities/assets/auto-target.png)

   有关这些方法的更多信息，请参阅[[!UICONTROL 自动分配]概述](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)和[自动定位概述](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 有关分步说明，请参阅[创建自动分配活动](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)和[创建自动定位活动](/help/main/c-activities/auto-target/create-auto-target.md)。

1. 在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上，为&#x200B;**[!UICONTROL 报表Source]**&#x200B;选择&#x200B;**[!UICONTROL Adobe Analytics]**，然后选择与优化目标对应的公司和报表包。

   在“目标和设置”页面上![报告Source部分](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. 指定跟踪服务器和沙盒。

1. 选择一个&#x200B;**[!UICONTROL 主要目标]**&#x200B;指标。 有关度量类型，请参阅[支持的目标度量](#supported)。

   * 要使用[!DNL Adobe Target]指定优化目标，请选择&#x200B;**[!UICONTROL 转化]**。
   * 要使用[!DNL Analytics]量度作为优化目标，请选择&#x200B;**[!UICONTROL 使用Analytics量度]**，然后从[!DNL Analytics]中选择一个量度。 可以使用现成的[!DNL Analytics]转化量度或[!DNL Analytics]自定义事件。

1. 保存并激活活动。

   **[!UICONTROL 自动分配]**&#x200B;使用所选的量度优化活动，促使访客获得最大化目标量度的体验。 **[!UICONTROL 自动定位]**&#x200B;使用所选的量度优化活动，从而推动访客获得个性化的最佳体验。

1. 使用&#x200B;**[!UICONTROL 报告]**&#x200B;选项卡可查看所选的[!DNL Adobe Analytics]度量生成的活动报告。 单击&#x200B;**[!UICONTROL 在Analytics中查看]**&#x200B;以进一步分析数据并对报告数据进行分段。

## 支持的目标量度 {#supported}

**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;的&#x200B;**[!UICONTROL A4T]**&#x200B;允许以下任何量度类型作为优化的主要目标量度：

* [!DNL Adobe Target]转化量度
* [!DNL Adobe Analytics]转化量度
* [!DNL Adobe Analytics]自定义事件

>[!NOTE]
>
>选择&#x200B;**[!UICONTROL 使用Analytics量度]**&#x200B;后，选择&#x200B;**[!UICONTROL 最大化独特访客转化率]**&#x200B;以查看可用的[!DNL Adobe Analytics]转化量度，选择&#x200B;**[!UICONTROL 最大化每位访客的量度值]**&#x200B;以探索[!DNL Adobe Analytics]自定义事件。

当&#x200B;**[!UICONTROL A4T]**&#x200B;用于&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动时，[!DNL Target]允许基于二项式事件或连续事件的量度。

| 量度类型 | 描述 | 示例 |
|---|---|---|
| 基于二项式事件的量度 | 二项式事件不会发生，也不会发生。 这些事件也称为伯努利事件、二元事件或离散事件。 | 点击、转化、订单 |
| 基于连续事件的量度 | 这些量度也称为非二项式或非伯努利量度。 | 收入、订购的产品数、会话持续时间、会话中的页面查看次数 |

### 不支持的指标 {#unsupported-metrics}

>[!IMPORTANT]
>
>自[!DNL Adobe Target Standard/Premium] 22.15.1版本（2023年3月8日和9日）起，[!DNL Target]将继续支持其量度现在不受支持的现有活动（如下表所列）。 2023年9月9日之后，现有活动中不再支持这些量度，并且所有使用不受支持量度的活动都将停止，以强制将现有活动迁移到新行为。

+++ 对[!UICONTROL 自动分配]活动的影响

| 量度名称 | 不再支持： |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | 转化率，最大化量度值 |
| **[!UICONTROL averagetimespentonsite]** | 转化率，最大化量度值 |
| **[!UICONTROL 退回]** | 转化率，最大化量度值 |
| **[!UICONTROL 退回]** | 转化率，最大化量度值 |
| **[!UICONTROL 条目]** | 转化率，最大化量度值 |
| **[!UICONTROL 退出]** | 转化率，最大化量度值 |
| **[!UICONTROL 页面查看次数]** | 最大化量度值 |
| **[!UICONTROL 重新加载]** | 最大化量度值 |
| **[!UICONTROL 个访客]** | 转化率，最大化量度值 |
| **[!UICONTROL 次访问]** | 最大化量度值 |

+++

+++ 对[!UICONTROL 自动定位]活动的影响

| 量度名称 | 不再支持： |
| --- | --- |
| **[!UICONTROL cartremovals]** | 最大化量度值 |
| **[!UICONTROL 页面查看次数]** | 最大化量度值 |
| **[!UICONTROL 个访客]** | 转化率，最大化量度值 |
| **[!UICONTROL 次访问]** | 最大化量度值 |

+++

## 限制和注释 {#limitations}

某些限制和注释同时适用于&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动。 其他限制和注释适用于一种活动类型或另一种活动类型。

### 自动分配和自动定位 {#both}

* 当[!DNL Adobe Analytics]是&#x200B;**[!UICONTROL 自动分配]**&#x200B;或&#x200B;**[!UICONTROL 自动定位]**&#x200B;的报告源时，应始终在[!DNL Analytics]中查看报告。
* 在激活活动后，无法将报表源从[!DNL Analytics]更改为[!DNL Target]，反之亦然。
* 不支持将计算量度作为主要目标量度，但通常可以通过选择自定义事件作为主要目标量度来实现预期结果。 例如，要优化诸如“每位访客的表单完成次数”之类的量度，请选择与“表单完成次数”对应的自定义事件作为主要目标量度。 [!DNL Target]基于每次访问自动标准化转化量度，以解决流量分配不均衡的问题，因此无需计算量度即可执行标准化。

### 自动分配 {#aa}

+++ 训练频率

**[!UICONTROL 自动分配]**&#x200B;模型继续像往常一样每小时训练一次。

+++

+++ 归因模型

[!DNL Target]对使用A4T的&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动使用[!DNL Adobe Analytics]默认归因模型。

+++

+++ 置信度

**[!UICONTROL 自动分配]**&#x200B;活动使用的置信度公式与[!DNL Adobe Analytics] **[!UICONTROL A4T]**&#x200B;面板中默认显示的公式不同。 [如此处](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)所述，**[!UICONTROL 自动分配]**&#x200B;使用比常规&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动更保守的置信区间。 这些保守的置信水平可补偿对数据的重复评估（窥视）。 因此，[!DNL Adobe Analytics]中的默认报表显示的置信区间比&#x200B;**[!UICONTROL 自动分配]**&#x200B;算法使用的区间窄。 算法支持的体验仍然可以从接收更多独特访客的体验中确定。

+++

+++ 入选者状态

当前，[!DNL Analysis Workspace]中的&#x200B;**[!UICONTROL A4T]**&#x200B;面板中不存在[“还没有入选者”和“入选者”徽章](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)。 在[!DNL Target]中查看同一报告时，这些徽章也不可用。 使用A4T的&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动的[!DNL Target]报表中显示的入选者“星级”徽章应当被忽略。 此徽章反映的是常规置信度计算，而不是&#x200B;**[!UICONTROL 自动分配]**&#x200B;使用的计算。

+++

### 自动锁定 {#at}

+++ 训练频率和数据延迟

**[!UICONTROL 自动定位]**&#x200B;模型继续像往常一样每24小时训练一次。 但是，来自[!DNL Analytics]的转化事件数据将额外延迟6到24小时。 因此，[!DNL Target]的流量分配将跟踪[!DNL Analytics]中记录的最新事件。 在活动最初激活后的前48小时内，此延迟具有最大的影响。 经过五天后，该活动的性能会更密切地反映[!DNL Analytics]转化行为。

考虑对大多数流量发生在活动前五天的短期活动使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;而不是&#x200B;**[!UICONTROL 自动定位]**。

+++

+++ 会话时长

当[!DNL Analytics]是&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动的数据源时，会话在六小时后结束。 六小时后发生的转化不计算在内。

有关详细信息，请参阅[归因模型和回顾时间范围](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=zh-Hans)。

+++

## 教程 {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]**&#x200B;提供了广泛的分析功能，但是需要对默认&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;面板进行一些修改才能正确解释&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动。 由于试验活动（手动A/B和&#x200B;**[!UICONTROL 自动分配]**）与个性化活动（**[!UICONTROL 自动定位]**）之间存在差异，因此需要进行修改。 以下每个教程都介绍了用于分析[!DNL Analysis Workspace]中的活动的建议修改。

| 活动类型 | 教程 |
|---|---|
| **[!UICONTROL 自动分配]** | [如何在Analysis Workspace中为自动分配活动设置A4T报表](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=zh-Hans){target=_blank} |
| **[!UICONTROL Auto-Target（自动定位）]** | [如何在Analysis Workspace中为自动定位活动设置A4T报表](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=zh-Hans){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
