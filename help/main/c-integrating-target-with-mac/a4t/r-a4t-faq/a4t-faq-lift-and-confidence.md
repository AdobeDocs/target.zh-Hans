---
keywords: FAQ;常见问题解答, Analytics for Target, A4T;提升度;Ad Hoc;Report Builder;置信度
description: 查找有关在使用Analytics for [!DNL Target] (A4T)时的提升度和置信度的问题答案。 A4T允许您对[!DNL Target]活动使用Analytics报表。
title: 可在何处找到有关A4T的提升度和置信度的信息？
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 21%
---
# 提升度和置信度 - A4T 常见问题解答

本主题包含有关在使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源时的提升度和置信度的常见问题解答。

## 我能否为 A4T 执行离线计算？ {#section_55B5B750E17D414CAECBEECE27B15D81}

+++回答
您可以为 A4T 执行离线计算，但需要在 [!DNL Analytics] 中完成数据导出步骤。 有关详细信息，请参阅[A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

## 如何计算提升度？ {#section_8CAE788EED5646C4B1D64A0D22070734}

+++回答
提升度是指控制页面结果和成功测试变量之间的百分比差值。

+++

## 如何计算置信度？ {#section_97DB24D833E742988318CA65DA65DAD9}

+++回答
置信度级别是等于`1 - p-value`的概率（以百分比表示），其中`p-value`是通过t检验计算的。 查看A/Bn测试中的[统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

## 为什么在计算指标上看不到提升和置信度？ {#lift-confidence}

+++回答
提升和置信度函数当前不支持计算量度。 Analytics在聚合级别（而非访客级别）计算指标。 置信度是一种访客级别的计算。

提升度和置信度支持非计算（标准）事件。 它们成为提升函数中的分子；分子不能是计算本身。 分母是标准化量度（展示次数、访问次数或访客）。 标准事件的某些示例包括订单数、收入、活动转化、自定义事件1-1000等。 提升度和置信度支持常见的优化量度，例如会话率（订单/访客）和RPV（收入/访客）。

不支持的量度或用例示例包括：

* 平均订单值（收入/订单，每位访客）。 不支持AOV，因为分子是计算量度。 建议改为考虑两个影响AOV的量度 — 每位访客带来的收入和转化率。
* 计算指标，即标准事件的总和。 例如，您可以将10个不同的潜在客户表单跟踪到10个不同的事件中，然后将它们相加得到总潜在客户提交量。 跟踪这些事件的推荐方法是：在Analytics中实施单个潜在客户提交事件，然后使用eVar收集潜在客户表单的类型。 使用此方法所需的变量较少，并确保您可以在提升度和置信度函数中使用单个商机提交量度。

+++

## A4T 如何处理置信度计算？ {#section_66115EAF1BA34F7A8FCED7B08DA4F99C}

+++回答
[!DNL Adobe Analytics]将所有量度都视为非二进制，因此，计算置信度/p值的方式与在常规t测试中使用二进制量度不同。 具体而言，A4T使用的计算允许每个用户具有连续的量度结果（不仅仅对于每个用户为1或0），因此必须正确计算每个体验的方差（或相关的标准偏差）。 不考虑极端订单。 此外，置信度计算不适用于多个优惠的Bonferroni校正。

+++

## Ad Hoc 和 Report Builder 中是否会计算提升度和置信度？ 如果不是原生的，我可以在那里自己做吗？ {#section_D8BB69AE700B4C5CB5FD28DB51F9A4E9}

+++回答
Ad Hoc 或 Report Builder 中不会计算提升度和置信度，而且您也无法为连续变量自行计算。 但是，可以手动为二进制量度计算提升度和置信度。
+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
