---
keywords: 报表;下载报表;CSV;成功量度;订单详细信息
description: 了解如何以CVS格式从Adobe [!DNL Target]活动下载数据，以便快速导入到Excel、Access或其他数据分析程序中。
title: 如何以CSV文件下载报表数据？
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# 以CSV文件格式下载数据 {#download-csv}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何以CSV格式下载报表数据、每个导出的报表包含的内容以及适用的限制。

>[!ENDSHADEBOX]

通过.csv格式下载报表数据，可将其快速导入到[!DNL Excel]、[!DNL Access]或其他数据分析程序中。

## 最佳实践

* 传递`orderTotal`参数以记录订单。
* 通过`ProductPurchasedId` mbox参数传递的值在&#x200B;**[!UICONTROL 订单详细信息]**&#x200B;报表中列出。
* 包括`orderID`和`orderTotal`，以便自动忽略重复订单。

## 注意事项 {#section_49B9590904A645B18E694B4EFFFC1DEF}

以下警告适用于&#x200B;**[!UICONTROL 下载]**&#x200B;选项：

| 注意事项 | 详细信息 |
|--- |--- |
| 报告可供下载 | 您可以下载&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL Automated Personalization]**、**[!UICONTROL 体验定位]**&#x200B;和&#x200B;**[!UICONTROL 多变量]**&#x200B;活动的两个报表。 您无法下载&#x200B;**[!UICONTROL 推荐]**&#x200B;活动的&#x200B;**[!UICONTROL 成功量度]**&#x200B;报告。 |
| 无数据的体验 | 下载的报表中不会记录没有关联数据的体验。 |
| 受众 | 在[!DNL Target]报表UI中应用的受众不会传递到下载的报表中。 |
| 多个量度 | 如果活动使用多个指标，则为以 .csv 文件形式下载而生成的报表不一致。 仅根据报告设置生成可下载的报告，并且该报告对于任何其他使用的指标都考虑相同的值。 事实来源始终为[!DNL Target] UI中显示的报表。 |

## 下载报表

有两个报告可供下载。 Select ，即匹配您要执行的分析的。

1. 单击“**[!UICONTROL 活动]**”，然后在列表中单击所需的活动。 要筛选较长的活动列表，请参阅[显示报表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。
1. 单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL 下载]** （![下载图标](/help/main/assets/icons/Download.svg) ）图标，然后选择要下载以供在[!DNL Excel]和其他工具中分析的报表类型：

   * [**[!UICONTROL 将报表导出到 CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL 将订单详细信息导出到 CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![下载菜单](assets/download.png)

## [!UICONTROL 将报表导出到 CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

**[!UICONTROL 成功量度]**&#x200B;报表提供有关您的成功量度的信息，以及以下在[!DNL Target] UI中不可用的量度：

* 以小时为单位的平均转化时间，它显示平均访客达到转化点所需的时间。
* 用于离线统计置信度计算的收入总和（以平方表示）。

数据会保存至活动结束。

>[!NOTE]
>
>CSV报表仅包含原始数据。 它不包括计算量度，例如每位访客带来的收入、提升度或用于A/B测试的置信度。 要计算这些量度，请下载[!DNL Target] [完整置信度计算器](/help/main/assets/complete_confidence_calculator.xlsx) Excel文件并输入活动的值，或在A/Bn测试中查看[统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

## [!UICONTROL 将订单详细信息导出到 CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

**[!UICONTROL 订单详细信息]**&#x200B;报表提供了有关您的订单的信息。 只有接到命令后才能使用。 下表介绍了它包含的信息：

| 信息 | 详细信息 |
|--- |--- |
| 订单日期和时间 | 下订单的日期和时间。 |
| 订单金额 | 在插入下单mbox时可用。 |
| 订单标志 | 指示重复或极端订单。 有关确定何时将订单标记为极端的规则，请参阅[排除极端值](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)。 |
| 产品 ID | 用逗号连接的产品ID的总长度不得超过255个字符。 否则，ID将不会在报表中正确显示。 例如，如果您的订单具有ID为“aa， bb”的产品，则总长度为“aa，bb” = 5。 |
| 体验 | 在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]** (XT)和&#x200B;**[!UICONTROL 多变量测试]** (MVT)活动的&#x200B;**[!UICONTROL 订单详细信息]**&#x200B;报表中，**[!UICONTROL 体验]**&#x200B;列包含体验`localId`。 这是产品建议令牌中 `$campaign.recipe.id` 的值输出。<br>**[!UICONTROL Automated Personalization &#x200B;]**(AP)活动没有&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**&#x200B;列。**[!UICONTROL &#x200B;算法名称&#x200B;]**&#x200B;列已替换为“控制”与“目标”术语，如[!DNL Target].<br>**[!UICONTROL 推荐]**&#x200B;活动中的其他位置所示。 |

>[!NOTE]
>
>* 对于默认环境（主机组），订单报表会包含四周的数据，而对于所有非默认环境，订单报表会包含两周的数据。
>* 设置为&#x200B;**[!UICONTROL 递增计数并将用户保留在活动中的收入量度]**&#x200B;仅记录同一访客首次订购的订单详细信息。 所有后续订单都会增加转化计数，但不会将收入添加到RPV、AOV或销售中，并且不会包含在&#x200B;**[!UICONTROL 订单详细信息]**&#x200B;报表中。


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
