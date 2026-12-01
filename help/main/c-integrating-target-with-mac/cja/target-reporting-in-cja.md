---
keywords: customer journey analytics；customer journey analytics for target；customer journey analytics报告源；customer journey analytics作为target的报告源；cja中的目标报告；Customer Journey Analytics中的目标报告
description: 在[!DNL Adobe Customer Journey Analytics]中使用[!DNL Target]报告创建基于[!DNL Customer Journey Analytics]转化指标和受众区段的活动，并使用[!DNL Customer Journey Analytics]报告检查结果。
title: 什么是[!DNL Adobe Customer Journey Analytics]中的[!DNL Target]报告？
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1935'
ht-degree: 20%
---
# [!DNL Target]在[!DNL Adobe Customer Journey Analytics]中报告

[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/zh-hans/docs/customer-journey-analytics){target=_blank}与[!DNL Target]之间的集成为您的优化程序提供了强大的分析和省时的工具。

将 [!DNL Customer Journey Analytics] 用作 [!DNL Target] 的报告源主要有以下好处：

* 营销人员可以随时将 [!DNL Customer Journey Analytics] 成功量度动态应用到 [!DNL Target] 活动报表。 在运行活动之前什么都不需要指定。
* 营销人员可以利用[!DNL Customer Journey Analytics]功能（如[试验面板](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}）来进一步分析其网站个性化。
* 营销人员可以拥有[!DNL Adobe Journey Optimizer]和[!DNL Target]的单个报表源。 可将这两种个性化产品都连接到 [!DNL Customer Journey Analytics] 以更全面地了解您的 Web 个性化情况。

## 注意事项

在使用[!DNL Customer Journey Analytics]和[!DNL Target]集成之前，请考虑以下信息：

>[!IMPORTANT]
>
>此集成与Target[&#128279;](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的Adobe Analytics不同。 实施与支持的活动类型不同。 在将此集成用于[!DNL Target]活动之前，请确保仔细阅读本文。

* 要使用 [!DNL Customer Journey Analytics] 作为 [!DNL Target] 的报表源，您和您的公司必须均可以访问 [!DNL Customer Journey Analytics] 和 [!DNL Target]。 如果您需要任一解决方案的访问权限，请联系组织的管理员或客户代表。
* 若要创建具有[!DNL Customer Journey Analytics]报告的[!DNL Target]活动，您必须在[!DNL Target]中具有“[!UICONTROL 审批者]”或“[!UICONTROL 编辑者]”角色。
  * 如果您有一个 [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) 帐户，请参阅&#x200B;*用户*&#x200B;中的[指定角色和权限](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)。
  * 如果您有一个 [Target Premium](/help/main/c-intro/intro.md#premium) 帐户，请参阅&#x200B;*企业用户权限*&#x200B;中的[角色和权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions)。

* 成为[!DNL Adobe Experience Platform]中的角色的一部分以设置[!DNL Target]活动，并将[!DNL Customer Journey Analytics]作为报表源。 有关详细信息，请参阅&#x200B;*数据架构师和工程师教程中的*&#x200B;配置权限&#x200B;*中的[在 [!DNL Adobe Experience Platform]中添加角色](https://experienceleague.adobe.com/zh-hans/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank}。*
* 根据您的设置，可以根据活动或组织级别更改报表。 请参阅&#x200B;*在 Target 中配置报表*&#x200B;中的[报表云解决方案](/help/main/administrating-target/reporting.md#solution)。
* 使用一个报表源或另一个。 您无法将单个活动的数据收集到多个报表源中。
* 在设置 [!DNL Customer Journey Analytics] 作为您的报表源时，系统会提示您指定用于报表的沙盒。 对于具有手动流量拆分或[!UICONTROL 自动分配]的A/B活动，您还可以在[!DNL Target]中选择数据视图和[!DNL Customer Journey Analytics]量度。 这些选择选项不适用于[!UICONTROL 体验定位]、[!UICONTROL 多变量测试]或[!UICONTROL 推荐]活动。 在配置过程中，您只会看到您有权访问的沙盒和数据视图。
* 任何现有[!DNL Target]活动继续使用[!DNL Target]数据收集，不受启用此集成的影响。
* 若要使用此集成，首选实现方法通过[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}实现[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/zh-hans/docs/experience-platform){target=_blank}和[!DNL Target]。

  如果您当前未实施[!DNL Adobe Experience Platform Web SDK]，则还可以创建[[!DNL Adobe Analytics] 源连接](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics)将数据导入[!DNL Adobe Experience Platform]。 如果计划使用此方法，则必须选择与[!DNL Customer Journey Analytics]一起使用的[!DNL Adobe Experience Platform]沙盒旁边的[!DNL Analytics]报告包。

  “报告设置”对话框中的![沙盒选项](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

  >[!NOTE]
  >
  >如果您使用[!DNL Adobe Analytics]源连接，则在[!DNL Adobe Analytics]和[!DNL Customer Journey Analytics]中都有报告。 但是，由于这两种解决方案之间的算法不同，因此结果不太可能匹配。

* 有关时间的任何问题，请参阅&#x200B;*[!DNL Adobe Customer Analytics]指南*&#x200B;的&#x200B;*常见问题*&#x200B;中的[延迟注意事项](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}。

## 支持的活动类型 {#supported-activities}

使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}或[at.js](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript库时，支持以下活动类型：

| 活动类型 | 受支持? | 是否支持数据视图？ |
|--- |--- |--- |
| [使用手动流量拆分的 A/B 活动](/help/main/c-activities/t-test-ab/test-ab.md) | 是 | 是 |
| [使用自动分配的 A/B 活动](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 | 是 |
| [使用自动锁定的 A/B 活动](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 否 | 否 |
| [体验定位 (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 | 否 |
| [多变量测试 (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 是 | 否 |
| [Automated Personalization (AP) 活动](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 否 | 否 |
| [推荐活动](/help/main/c-recommendations/recommendations.md) | 是 | 否 |

[!UICONTROL 自动定位]和[!UICONTROL Automated Personalization]活动尚不支持[!DNL Customer Journey Analytics]作为报表源。

## 创建使用 [!DNL Customer Journey Analytics] 作为报表源的活动 {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

创建将 [!DNL Customer Journey Analytics] 用作报表源的 [!DNL Target] 活动的过程与设置常规 [!DNL Target] 活动大体类似。 此工作流适用于上表中所有支持的活动类型，包括[!UICONTROL 自动分配] A/B测试。

>[!TIP]
>
>您还可以指定[!DNL Target]在[!DNL Customer Journey Analytics]中对帐户中创建的所有活动使用报告（**[!UICONTROL 管理]** > **[!UICONTROL 报告]** > **[!UICONTROL 报告Experience Cloud解决方案]**）。 有关详细信息，请参阅[在 [!DNL Target]](/help/main/administrating-target/reporting.md#solution)中配置报表中的&#x200B;*报表云解决方案*。

1. 从&#x200B;**[!UICONTROL 活动]**&#x200B;列表中，单击&#x200B;**[!UICONTROL 创建活动]**，然后选择活动类型（根据上述[支持的活动图表](#supported-activities)）并开始设置活动。

1. 在三步活动创建工作流的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上，选择&#x200B;**[!DNL Customer Journey Analytics]**&#x200B;作为报表源。

   ![“Customer Journey Analytics 作为报表源”选项](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >[!DNL Target] 活动开始后，将无法更改报表源。

1. Select与用于[!DNL Customer Journey Analytics]报表的数据匹配的[!DNL Adobe Experience Platform]沙盒。 在此下拉列表中，您只会看到您有权访问的沙盒。 如果列表中缺少您有权访问的一个或多个沙盒，请验证您是否有权访问该沙盒。 如果问题继续出现，请联系[客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

   ![选择沙盒选项](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. 对于具有手动流量拆分或[!UICONTROL 自动分配]的A/B活动，请选择&#x200B;**[!UICONTROL 数据视图]**。 数据视图的功能类似于[!DNL Customer Journey Analytics]报表的[!DNL Analytics]报表包。 仅显示选定沙盒中您有权访问的数据视图。

   [!UICONTROL 自动分配]活动需要数据视图。 对于使用手动流量拆分的A/B活动，它是可选的。

   ➡️ [在Adobe Customer Journey Analytics文档中了解有关数据视图的更多信息](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dataviews/data-views)

1. 指定目标量度。 选择下列选项之一：

   * **[!UICONTROL 转化]**：选择受众必须采取的操作以指示已达到目标。 [了解有关成功量度的更多信息](/help/main/c-activities/r-success-metrics/success-metrics.md)。

   * **[!UICONTROL 使用Customer Journey Analytics指标]**：仅适用于具有手动流量拆分或[!UICONTROL 自动分配]的A/B活动。 从所选数据视图中选择[!DNL Customer Journey Analytics]个量度或计算量度。 此量度用作优化标准。 模型在[!DNL Customer Journey Analytics]数据上运行，并以用于[!DNL Customer Journey Analytics]报表的相同节奏刷新性能数据。

     [!UICONTROL 自动分配]活动需要该量度。 对于使用手动流量拆分的A/B活动，它是可选的。 如果选择量度，则还必须选择数据视图。

   ![使用“目标量度”下的 Customer Journey Analytics 量度选项](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. 单击&#x200B;**[!UICONTROL 保存并关闭]**。

## 设置 [!DNL Customer Journey Analytics] 连接

创建[!DNL Target]活动后，将[!DNL Customer Journey Analytics]配置为提取数据以便进行报告。 安装程序遵循标准[!DNL Customer Journey Analytics]连接工作流。 如果已设置连接，则可以使用现有连接并跳到[设置数据视图](#set-up-data-views)。

1. 在[!DNL Customer Journey Analytics]中，转到&#x200B;**[!UICONTROL 数据管理]** > **[!UICONTROL 连接]**，然后单击&#x200B;**[!UICONTROL 创建新连接]**。

   ![在[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)中创建新连接链接

1. 使用正确的信息配置您的[连接和数据设置](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-connections/overview){target=_blank}，包括您为活动选择的相同[!DNL Adobe Experience Platform]沙盒。
1. 添加您在配置数据流时使用的事件数据集。
1. 添加&#x200B;**[!UICONTROL Adobe Target分类事件]**&#x200B;查找数据集，然后单击&#x200B;**[!UICONTROL 下一步]**。

   ![Customer Journey Analytics 中的“添加数据集”对话框](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. 配置事件数据集。

   有关详细信息，请参阅&#x200B;*[!DNL Adobe Customer Journey Analytics]指南*&#x200B;中的&#x200B;*创建连接*&#x200B;中的[添加和配置数据集](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}。

1. 使用[!UICONTROL Key]字段作为“key”配置查找数据集，并使用[!UICONTROL 匹配]键字段的以下路径进行配置：

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Customer Journey Analytics 中的“Adobe Target 分类事件”对话框](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. 单击&#x200B;**[!UICONTROL 添加数据集]**，然后在下一个屏幕上单击&#x200B;**[!UICONTROL 保存]**&#x200B;以完成连接。

## 设置数据视图 {#set-up-data-views}

在[!DNL Customer Journey Analytics]中设置指向您创建的连接的数据视图。 数据视图可确保连接中的数据能够正确用于分析和[!UICONTROL 试验]面板。

1. 设置数据视图并确保视图指向您在上文中创建的连接。

   有关详细信息，请参阅&#x200B;*[!DNL Adobe Customer Journey Analytics]指南*&#x200B;中的[创建或编辑数据视图](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}。

1. 要在[!DNL Customer Journey Analytics]中正确查看[!DNL Target]数据，请将查找数据集中的以下字段添加为维度（包括[!UICONTROL 体验ID]和[!UICONTROL 活动ID]）：

   * [!UICONTROL 体验名称]
   * [!UICONTROL 体验ID]
   * [!UICONTROL 活动名称]
   * [!UICONTROL 活动ID]

   ![Customer Journey Analytics 中的名称和 ID 选项](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. 要确保[!DNL Customer Journey Analytics]在访客历程中将量度归因于正确的[!DNL Target]体验，请为[!UICONTROL 活动名称]和[!UICONTROL 活动ID]维度配置持久性。

   如果未配置持久性，[!DNL Customer Journey Analytics]仅链接与[!DNL Target]体验在同一事件中发生的量度。 例如，如果访客在主页上看到Target体验，则该访客在以后页面购买所产生的收入量度不会归因于Target活动。

   有关持久性的详细信息，请参阅[Adobe Customer Journey Analytics文档](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}。

1. 要在[!UICONTROL 试验]面板中使用[!DNL Target]维度，请设置以下上下文标签：

   * 对于[!UICONTROL 活动名称]，请使用“试验性试验”。
   * [!UICONTROL 体验名称]，使用“试验变体”。

   ![“试验”面板中的上下文标签](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. 完成设置任何其他字段，然后在完成时单击&#x200B;**[!UICONTROL 保存并继续]**。

## 在[!DNL Customer Journey Analytics]中创建和查看活动报告

>[!BEGINSHADEBOX]

此集成与Target (A4T)的Adobe Analytics不同。

* [!DNL Target]/[!DNL Customer Journey Analytics]集成不包括预建报表，如A4T。 必须在[!DNL Customer Journey Analytics]中生成活动报告。

* 如果选择[!UICONTROL 使用CJA指标]作为活动的目标指标，则此选项可以灵活地定义特定成功指标。 在配置[!UICONTROL 试验]面板时选择成功量度。 提升度和置信度通过所选的CJA指标进行计算。

>[!ENDSHADEBOX]

在活动上线并完成连接和数据视图设置后，报告数据将在[!DNL Customer Journey Analytics]中可用。 在[!DNL Target]中该活动的&#x200B;**[!UICONTROL 报告]**&#x200B;选项卡中，使用Customer Journey Analytics中的&#x200B;**[!UICONTROL 查看]**&#x200B;打开[!DNL Customer Journey Analytics]进行分析。 目前，此链接会将您重定向到[!DNL Customer Journey Analytics]主页登陆页面。

![CJA报表链接](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

1. 在[!DNL Customer Journey Analytics]中，创建一个试验面板，然后从&#x200B;**[!UICONTROL 试验]**&#x200B;下拉菜单中选择该活动。

   有关详细信息，请参阅[试验面板](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}文档。

   Customer Journey Analytics中的![试验性面板](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >如果该活动未出现在[!UICONTROL 试验]下拉列表中，请验证是否选择了正确的数据视图，以及[!DNL Target]维度是否包含所需的上下文标签（请参阅[设置数据视图](https://experienceleague.adobe.com/zh-hans/docs/target/using/integrate/cja/target-reporting-in-cja#set-up-data-views){target=_blank}中的步骤3）。

1. 单击&#x200B;**[!UICONTROL 生成]**。

   [!UICONTROL 试验]面板返回丰富的数据和可视化图表，帮助您更好地了解试验的执行情况。 有关详细信息，请参阅&#x200B;*[!DNL Customer Journey Analytics]*&#x200B;指南中&#x200B;*试验面板*&#x200B;下的[[!UICONTROL 面板输出]](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}。

   ![正在试验](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

如果[!UICONTROL 试验]面板对成功量度显示0、[!UICONTROL 转化]、[!UICONTROL 提升]和[!UICONTROL 置信度]列，则成功量度可能不会在与[!DNL Target]活动相同的事件中发生。 查看是否为您的[!DNL Target]维度启用了[持久性](#set-up-data-views)，以及它是否适合您的用例。 有关详细信息，请参阅[持久性](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
