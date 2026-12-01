---
keywords: analytics for target；a4t；Analytics作为报表源；Analytics
description: 了解如何使用Analytics for [!DNL Target] (A4T)。 通过A4T，可访问使用Analytics量度和受众区段的[!DNL Target]活动的Analytics报表。
title: A4T 报表
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# A4T 报表 {#a4t-reporting}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Analytics for Target] (A4T)报表如何在[!DNL Analytics]和[!DNL Target]中工作，以及如何离线计算A4T活动的置信度。

>[!ENDSHADEBOX]

使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源，可以访问[!DNL Target]活动的[!DNL Analytics]报表。 可在[!DNL Analytics]和[!DNL Target]中同时查看活动的报表。 有关[!DNL Target]与[!DNL Analytics]有关的报表最佳实践，请参阅[此Adobe Express页面](https://express.adobe.com/page/Lo3Spm4oBOvwF/)。

## 概述 {#section_035A62D65608423285D8A5A54731E2C5}

[!DNL Analytics]和[!DNL Target]均报告度量值参加者（进入测试的人员），而不是网站的访客。

每次访客在页面上看到活动内容时，[!DNL Target]都会直接对[!DNL Analytics]进行服务器到服务器调用，包括访客看到的活动和体验。 每次进行转换时，[!DNL Target]还会调用[!DNL Analytics]。 [!DNL Analytics]将转化添加为名为“活动转化”的特定新[!DNL Analytics]事件，将与[!DNL Analytics]收集的其他数据一起进行跟踪。

如果使用&#x200B;**[!UICONTROL Select]**&#x200B;操作并且报表按&#x200B;*参加者*&#x200B;进行排序，则报表中只会显示选定时间段内接收参加者的体验。

>[!NOTE]
>
>由[!DNL Target]提供支持的报表有四分钟的延迟。 对于由A4T提供支持的活动，在[!DNL Target]和[!DNL Analytics]报表中，可能需要长达24小时才能在最初保存活动之后将报表数据按体验细分。 在前24小时内收集的数据仍然准确，并且会分配到正确的体验。

## Analytics 中的报表 {#analytics}

启用A4T集成后，[!DNL Analytics]会为A4T报表提供多个维度和量度。

### 维度

| 维度 | 描述 |
|---|---|
| **[!UICONTROL 目标分析]** | 通过集成传入的父ID。 此维度的格式为`Activity ID:Experience ID:3rd ID`。 其他维度是此维度的分类。 |
| **[!UICONTROL 目标活动]** | **[!UICONTROL Analytics for Target]**&#x200B;维度的分类。 |
| **[!UICONTROL 目标体验]** | **[!UICONTROL Analytics for Target]**&#x200B;维度的分类。 |
| **[!UICONTROL Target活动]** > **[!UICONTROL 体验]** | **[!UICONTROL Analytics for Target]**&#x200B;维度的分类。 |
| **[!UICONTROL 第3个ID]** | 可以忽略。 |

### 量度

| 量度 | 描述 |
|---|---|
| **[!UICONTROL 活动展示次数]** | 匹配[!DNL Target]报表中的&#x200B;**[!UICONTROL 参加者]**&#x200B;编号。 |
| **[!UICONTROL 活动转换]** | 匹配[!DNL Target]报表中的&#x200B;**[!UICONTROL 自定义转化]**&#x200B;数字。 |

在[!DNL Analysis Workspace]中，使用&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;面板以提升度和置信度分析[!DNL Target]活动和体验。 有关详细信息，请参阅[Analytics for Target (A4T)面板](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=zh-Hans)。

>[!IMPORTANT]
>
>如果[!DNL Analytics]中的&#x200B;**[!UICONTROL 目标活动]**&#x200B;报告列出“未指定”而不是列出活动，则需要更新已设置的帐户。 请联系客户关怀以解决此问题。

有关详细信息和示例，请打开由Adobe Experience League提供的[Analytics &amp; Target：Analysis最佳实践](https://express.adobe.com/page/Lo3Spm4oBOvwF/)教程。

## [!DNL Target]中的报告 {#section_C0D1F17F88374B6690BF904D7B83B42E}

使用[!DNL Analytics]作为报表源时，[!DNL Target]中的报表显示从[!DNL Analytics]收集的数据。 此报表与其他[!DNL Target]报表略有不同：

* **[!UICONTROL 受众]**&#x200B;列表显示可用于[!DNL Analytics]报表包的受众。
* **[!UICONTROL 量度]**&#x200B;列表显示通过[!DNL Analytics]可用的每个量度，包括[!DNL Analytics]中生成的任何自定义或计算量度。
* 任何增加的数字都会在报表中显示为正数，即使不希望增加。 例如，即使目标是跳出率较低，但跳出率较高会显示为提升度最高的入选者。 在根据报告做出决策时，请注意这些指标以及类似的指标，并了解是增加还是减少是更可取。

量度或受众可在活动开始后、甚至测试完成后在[!DNL Target]中应用于报表。 没有必要事先确切知道要测量什么。 可以直接从活动报表页面查看完整的[!DNL Analytics]报表。

## 活动创建 {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

在活动创建期间，必须在&#x200B;**[!UICONTROL 设置]**&#x200B;页面上为活动指定目标。 此目标将作为报表的默认量度并且在量度选择器中始终列为第一个选项。 无法在一般[!DNL Target]活动中选择报表的区段，因为具有[!DNL Analytics]的测试使用[!DNL Adobe Analytics]区段，而不是[!DNL Target]受众。 有关完整过程，请参阅[创建使用Analytics作为报表源的活动](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md)。

## 离线置信度计算 {#section_B34BD016C8274C97AC9564F426B9607E}

可以使用[!DNL Target] [完整置信度计算器](/help/main/assets/complete_confidence_calculator.xlsx) Excel文件离线计算A4T的置信度和置信区间。 该计算需要从[!DNL Analytics]导出数据。

### 置信度的计算方式 {#offline-concept}

对于A4T，[Welch的t检验](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}计算用于连续变量（而不是二进制量度）。 在[!DNL Analytics]中，始终跟踪访客，并计算执行的每项操作。 因此，如果访客多次购买或多次达到成功量度，则会计入额外的点击。 这会使量度变为连续变量。

要执行韦尔奇的t检验计算，需要“平方和”来计算方差，方差用作t统计量的分母。 [A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)说明了使用的数学公式的详细信息。 可从[!DNL Analytics]检索平方和。 要获取平方和数据，需要访客级别的导出来获取正在优化的量度（对于样本时段）。

例如，当针对每位访客的页面查看次数进行优化时，可以在指定的时间范围内（也许几天）导出每位访客的页面查看总数示例。 然后将每个值求平并求和（此处操作顺序至关重要）。 此“平方和”值随后可用在完整置信度计算器中。 应在该电子表格的“收入”部分中使用这些值。

### 导出访客级别的数据 {#export-visitor-data}

以下步骤使用[!DNL Analytics]数据导出功能请求访客级别的数据。

1. 登录到 [!DNL Adobe Analytics]。

1. 单击&#x200B;**[!UICONTROL 工具]** > **[!UICONTROL Data Warehouse]**。

1. 在 **[!UICONTROL Data Warehouse 请求]**&#x200B;选项卡中，填写相应的字段。 有关各个字段的更多信息，请参阅 [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=zh-Hans) 中的“Data Warehouse 请求描述”。

   +++ Data Warehouse请求字段

   | 字段 | 说明 |
   |---|---|
   | **[!UICONTROL 请求名称]** | 指定请求的名称。 |
   | **[!UICONTROL 报告日期]** | 指定时间段和时间粒度。 |
   | **[!UICONTROL 可用区段]** | 根据需要应用区段。 |
   | **[!UICONTROL 划分]** | Select所需的维度。 “标准”维度是开箱即用(OOTB)维度，而“自定义”维度包含eVar和prop。 |
   | **[!UICONTROL 量度]** | Select所需的指标。 “标准”量度为开箱即用量度，而“自定义”量度包含自定义事件。 |
   | **[!UICONTROL 报告预览]** | 在计划报表之前，请查看设置。 |
   | **[!UICONTROL 计划提交]** | 输入要将文件提交到的电子邮件地址，为文件命名，然后选择&#x200B;**[!UICONTROL 立即发送]**。 |

   **[!UICONTROL 报告日期]**：最佳做法是为第一个请求选择不超过1小时或1天的数据。 Data Warehouse文件处理所请求的时段所需的时间越长，因此最佳做法始终是先请求一小段数据以确保文件返回预期结果。 然后，转到请求管理器，复制请求，并再次请求更多数据。 此外，如果将粒度切换为“无”之外的任何其他粒度，则文件大小会急剧增加。

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL 划分]**：如果需要访客ID级别信息，建议使用“访客ID”，而不是“Experience Cloud访客ID”。

   * 访客ID是[!DNL Analytics]使用的最终ID。 它是AID（如果客户是旧客户）或MID（如果客户是新客户或自启动MC访客ID服务以来清除了Cookie）。
   * Experience Cloud访客ID仅针对新访客或自MC访客ID服务启动以来清除Cookie的客户设置。

   **[!UICONTROL 报告预览]**：

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL 计划提交]**：可在&#x200B;**[!UICONTROL 高级提交选项]**&#x200B;下通过FTP提交文件。

   ![计划提交](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. 单击&#x200B;**[!UICONTROL 请求此报表]**。

   根据请求的数据数量，文件提交最多可能需要 72 小时。 通过单击&#x200B;**[!UICONTROL 工具]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL 请求管理器]**，可以随时检查请求的进度。 要重新请求过去请求的数据，请复制&#x200B;**[!UICONTROL 请求管理器]**&#x200B;中的旧请求。

有关 [!DNL Data Warehouse] 的更多信息，请访问 [!DNL Analytics] 帮助文档中的以下链接：

* [创建 Data Warehouse 请求](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=zh-Hans)
* [Data Warehouse最佳实践](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=zh-Hans)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
