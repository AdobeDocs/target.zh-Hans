---
keywords: 定位；成功；转化量度；页面得分量度；页面查看次数量度；收入量度；网站逗留时间量度；预计值；高级设置；成功量度；高级设置；依赖项；依赖项；递增计数并保持用户处于活动中；递增计数、释放用户和允许再次进入；递增计数、释放用户和禁止再次进入
description: 了解帮助您确定活动是否成功的成功量度。 成功量度包括转化率、收入、页面查看次数、自定义评分和网站逗留时间。
title: 什么是成功量度？
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL 成功量度] {#success-metrics}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target]中可用的成功量度（转化、收入和参与度）、如何创建自定义量度，以及高级设置如何更改量度的计数方式。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的成功量度是帮助衡量活动性能的关键指标。 这些量度可捕获重要的业务结果，例如转化率、每位访客带来的收入和客户参与度，从而让您能够评估特定体验或选件的影响。

例如，您可以跟踪新的促销活动是增加每位访客带来的收入，还是导致更多项目添加到购物车。 成功量度还有助于识别用户流（如注册、结账或购买流程）中的问题，同时提供有关访客整体行为的洞察。

* [可用的成功量度](#overview)：转化、收入和参与度
* [自定义成功量度](#custom-metrics)
* [高级设置](#section_7CE95A2FA8F5438E936C365A6D43BC5B)：依赖项、目标后发生的情况以及计数递增方式

## 可用的成功量度 {#overview}

在[!DNL Target]中，为成功量度预配置了建议的设置，以确保准确的报告和有效跟踪。

默认情况下，转化事件使用&#x200B;**[!UICONTROL 递增计数并保持用户处于活动中].**&#x200B;设置 此设置意味着每个访客仅被计为一次转化。 不计算重复转化。 这些访客在整个会话期间将继续查看活动内容。

对于使用相同设置的收入量度，只有访客的第一笔订单会记录订单详细信息。 虽然后续订单提高了转化计数，但它们不会参与基于收入的量度，例如&#x200B;**[!UICONTROL 每位访客带来的收入(RPV)]**、**[!UICONTROL 平均订单值(AOV)]**&#x200B;或[!DNL Total Sales]。 这些附加订单也从&#x200B;**[!UICONTROL 订单详细信息]**&#x200B;报表中排除。

>[!NOTE]
>
>对于使用[Analytics作为报表源](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活动，目标量度始终使用“**[!UICONTROL 递增计数并保持用户处于活动中]**”和“**[!UICONTROL 每次展示]**”设置。 这些设置是&#x200B;*不可配置的*。

可以在&#x200B;**[!UICONTROL 活动设置]**&#x200B;页面的&#x200B;**[!UICONTROL 报表设置]**&#x200B;部分中的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;步骤下配置以下成功量度。

| 成功量度 | 测量方法 | 定义 |
|--- |--- |--- |
| **[!UICONTROL 转化]** | 基于转化 | 转化是指访客在您定义的网站上执行某项操作时，例如 <ul><li>已查看页面</li><li>已查看 mbox</li><li>已单击元素</li></ul>每个访客或每次访客完成转化时，转化可以计为一次。 |
| **[!UICONTROL 收入]** | 基于转化 | 由访问带来的收入。 您只能基于已查看的mbox选择一个收入量度。 在&#x200B;**[!UICONTROL 报表]**&#x200B;部分而不是在活动设置期间选择收入视图（RPV、AOV、总销售额或订单）。 请参阅[在收入报表视图之间切换](#revenue-views)。 |
| **[!UICONTROL 参与]** | 基于参与度 | 访问生成的参与度。 您可以从以下参与量度中进行选择：<ul><li>**[!UICONTROL 页面查看次数]**：每次唯一访问都会计为一次转化。</li><li>**[!UICONTROL 自定义得分]**：从访客第一次看到活动的第一个显示区[!DNL Target]请求开始，根据网站上已访问页面的分配值得出汇总得分。 查看[捕捉分数](/help/main/c-activities/r-success-metrics/capture-score.md)。</li><li>**[!DNL Time on Site]**：从访客看到活动的第一个显示[!DNL Target]请求到加载会话中具有请求的最后一页所花费的时间（以秒为单位）。</li></ul> |

对于基于参与度的量度（与基于转化和基于收入的量度不同），访客必须重新获得每次访问时活动的资格，才能递增该会话的计数。 关联的量度将在重新获得资格后开始递增，并在每个访客的会话结束时停止。 会话若处于不活动状态超过 30 分钟便会结束。 因此，在测试期间不会立即看到结果；但是，从该会话获得的所有结果在会话结束后的几分钟内均可用。

## 自定义成功量度 {#custom-metrics}

您也可以创建自定义成功量度。 选择成功量度后，请选择访客为实现目标所需执行的操作。 例如，选择一个&#x200B;**[!UICONTROL 转化]**&#x200B;量度，将其设置为每个访客计数一次，然后设置当访客查看特定页面（或页面集）、查看特定[!DNL Target]请求或单击特定链接时是否成功。 有关步骤，请参阅[设置量度](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md)。

如果启用，则&#x200B;**[!UICONTROL 转化预计值]**&#x200B;字段会为您的目标提供一个值，但此值不适用于其他量度：

* 该值允许[!DNL Target]计算预计收入提升。
* 字段是可选的；但是，如果没有该字段，则无法计算任何非收入量度的增量收入。
* 该字段不适用于&#x200B;**[!UICONTROL 页面得分]**&#x200B;量度。
* 对于所有收入量度（**[!UICONTROL 每位访客带来的收入]**、**[!UICONTROL 平均订单值]**、**[!UICONTROL 总销售额]**&#x200B;和&#x200B;**[!UICONTROL 订单数]**），估计将使用&#x200B;**[!UICONTROL 每位访客带来的收入]**。 数据类型为货币。

请参阅[预计收入提升](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)以了解更多信息。

当您查看活动的报表时，您为活动选择的成功量度会显示在报表设置中。 某些量度，如&#x200B;**[!UICONTROL 自定义得分]**&#x200B;和&#x200B;**[!UICONTROL 每位访客带来的收入]**，需要自定义实施来传递信息，如订单总数和订单ID。

### 在收入报表视图之间切换 {#revenue-views}

默认情况下，收入报表会在&#x200B;**[!UICONTROL 每次访问收入(RPV)]**&#x200B;视图中打开，因此在活动设置期间无需进行选择。 您可以在查看结果时随时切换到其他视图。

要在收入报表视图之间切换，请执行以下操作：

1. 打开您的&#x200B;**[!UICONTROL 活动]**&#x200B;并导航到&#x200B;**[!UICONTROL 报表]**&#x200B;部分。

1. 单击![](assets/Smock_Gears_18_N.png)并选择所需的量度视图：

   * **[!UICONTROL 每位访客带来的收入(RPV)]**
   * **[!UICONTROL 平均订单值(AOV)]**
   * 总销售额&#x200B;**&#x200B;**
   * **[!UICONTROL 订单率]**

   ![](assets/change-view.png)

**[!UICONTROL 每次访问带来的收入(RPV)]**&#x200B;将保留显示的视图，除非选择其他选项。 此选择仅影响报表中显示的指标，不影响投放指标。

## 高级设置 {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

可使用高级设置来管理成功的衡量方式。 选项包括添加依赖项、选择是将用户保留在活动中还是将其删除，以及是为每个参加者还是每次展示都计算一次量度。

要访问&#x200B;**[!UICONTROL 高级设置]**&#x200B;选项，请单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallListVert.svg)），然后单击&#x200B;**[!UICONTROL 高级设置]**。

![“高级设置”菜单](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>如果您将 [!DNL Adobe Analytics] 用作报表源，则设置会由 [!DNL Analytics] 服务器来管理。 **[!UICONTROL 高级设置]**&#x200B;选项不可用。 有关详细信息，请参阅将[Adobe Analytics作为Adobe Target (A4T)的报表源](/help/main/c-integrating-target-with-mac/a4t/a4t.md)。

有关选项“**[!UICONTROL 用户遇到此目标]**”后会出现什么以及“**[!UICONTROL 计数将如何递增]**”的更多信息，请参阅[用户遇到此目标量度后会出现什么情况？](#what-happens)。

### 添加依赖项 {#add-dependency}

您可以使用高级设置创建依赖的成功量度，仅当访客先实现某个量度时才递增另一个量度。 例如，仅当访客在转化之前先点击了选件或访问了某个特定页面时，测试转化才可能有效。

依赖项功能&#x200B;*不支持以下*：

* **[!UICONTROL 推荐]**&#x200B;活动。 其他所有活动类型均支持此功能。
* 如果您使用[Analytics作为报表源](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)。
* “查看了某个页面”量度类型。
* 可视化体验编辑器(VEC)活动的“已单击元素”量度类型。
* 成功量度的高级选项&#x200B;**[!UICONTROL 计数将如何递增]**&#x200B;被设置为“每次展示”或“每次展示（不包括刷新）”，而其他量度依赖于它。

  将成功量度设置为每次展示递增时，[!DNL Target]会在每次访客访问此成功量度时再次计入访客。 然后，[!DNL Target]将成功量度“成员资格”重置为0，以便在下次展示时再次对其计数。 因此，如果另一个量度要求首先看到此量度，[!DNL Target]从不识别用户已看到第一个量度。

在以下情况下，依赖的成功量度不会转化：

* 如果您创建了循坏依赖关系，例如量度 1 依赖于量度 2，而量度 2 又依赖于量度 1，则任何量度都无法转化。
* **[!UICONTROL Automated Personalization]**&#x200B;活动将释放用户，并在达到转化量度时重新启动该活动，因此依赖该转化量度的所有量度都不会转化。

### 用户遇到此目标量度后会出现什么情况？ {#what-happens}

可使用高级设置来决定用户实现目标量度后将发生的情况。 下表显示了可用的选项：

| 用户遇到此目标量度后 | 选项 |
|--- |--- |
| **[!UICONTROL 递增计数并保持用户处于活动中]** | 指定计数的递增方式：<ul><li>每个参加者一次（默认）</li><li>每次展示时（页面刷新除外）</li><li>每次展示时</li></ul> |
| **[!UICONTROL 递增计数、释放用户并允许再次进入]** | Select是访客重新进入活动后看到的体验：<ul><li>相同体验（默认）</li><li>随机体验</li><li>无形体验</li></ul> |
| **[!UICONTROL 递增计数、释放用户并阻止再次进入]** | 确定用户将看到什么内容来替代活动内容：<ul><li>相同体验（不含“跟踪”功能）（默认）</li><li>默认内容，或其他活动内容</li></ul> |

>[!NOTE]
>
>如果将某个量度配置为&#x200B;**[!UICONTROL 递增计数]**&#x200B;选项（如上所述）之一，则该量度计数仅在访客级别按每个参加者正确递增一次。 指标计数在访问级别针对每个新会话每次访问递增一次。

### 计数如何递增？ {#count-increment}

选择所需的行为：

* 每个参加者一次
* 每次展示时（页面刷新除外）
* 每次展示时

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
