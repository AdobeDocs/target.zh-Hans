---
keywords: FAQ;常见问题解答, Analytics for Target, A4T;提升度;Ad Hoc;Report Builder;置信度
description: 查找有关在使用Analytics for [!DNL Target] (A4T)时的提升度和置信度的问题答案。 A4T为[!DNL Target]活动启用Analytics报表。
title: 提升度和置信度 - A4T 常见问题解答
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# 提升度和置信度 - A4T 常见问题解答 {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解使用[!DNL Analytics]作为[!DNL Target] (A4T)的报表源时有关提升度和置信度的常见问题解答。

>[!ENDSHADEBOX]

此页面回答了使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源时有关提升度和置信度的常见问题。

+++ A4T的离线计算

可以为A4T执行离线计算，但它们需要在[!DNL Analytics]中完成数据导出步骤。 有关详细信息，请参阅[A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

+++ 提升和置信度的计算方式

**提升**&#x200B;是控制页结果与成功测试变量之间的百分比差异。

**置信度**&#x200B;是等于`1 - p-value`的概率（以百分比表示），其中`p-value`是通过t检验计算的。 有关详细信息，请参阅[A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

+++ 提升和置信度在计算量度上不可用

提升和置信度函数当前不支持计算量度。 [!DNL Analytics]在聚合级别而不是访客级别计算指标。 置信度是一种访客级别的计算。

提升度和置信度支持非计算（标准）事件。 它们成为提升函数中的分子。 分子不能是计算本身。 分母是标准化量度（展示次数、访问次数或访客）。 标准事件的某些示例包括订单数、收入、活动转化、自定义事件1-1000等。 提升度和置信度支持常用优化量度，例如转化率（订单/访客）和RPV（收入/访客）。

不支持的量度或用例示例包括：

* 平均订单值（收入/订单，每位访客）。 不支持AOV，因为分子是计算量度。 相反，建议考虑AOV的两个影响指标：每位访客带来的收入和转化率。
* 计算指标，即标准事件的总和。 例如，可以在10个不同的事件中跟踪十个不同的潜在客户表单，然后将其相加以获得潜在客户提交总数。 跟踪这些事件的推荐方法是在[!DNL Analytics]中实施单个潜在客户提交事件，然后使用eVar收集潜在客户表单的类型。 此方法需要较少的变量，并确保在提升度和置信度函数中使用单个商机提交量度。

+++

+++ A4T中的置信度计算

[!DNL Adobe Analytics]将所有量度都视为非二进制，因此计算置信度和p值的方式与在常规t测试中使用二进制量度有所不同。 具体而言，A4T使用的计算允许每个用户具有连续的量度结果（不仅仅对于每个用户为1或0），因此必须正确计算每个体验的方差（或相关的标准偏差）。 不考虑极端订单。 此外，置信度计算不适用于多个优惠的Bonferroni校正。

+++

+++ Ad Hoc Analysis和Report Builder中的提升度和置信度

提升度和置信度在Ad Hoc Analysis或Report Builder中不起作用，并且无法为连续变量手动计算它们。 可以为二进制量度手动计算它们。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
