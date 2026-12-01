---
keywords: a/b；a/a；aa；
description: 了解A/A测试是什么、为何要执行A/A测试、应运行测试多久以及如何解释结果。
title: 什么是A/A测试？
feature: A/B Tests
role: User
level: Intermediate
exl-id: 7489f4f5-3655-45f9-a743-651ba1c23c53
TQID: 'https://experienceleague.adobe.com/-kLz0mG8LaFqEbB-9M89vJWTFjfypupbcOQ3MjQz-jQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '915'
ht-degree: 1%
---
# A/A 测试 {#aa-testing}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解A/A测试是什么、为何要运行它、为何会在相同的体验之间看到提升，以及在[!DNL Target]中运行A/A测试的最佳实践。

>[!ENDSHADEBOX]

A/A测试会在两个相同的体验之间拆分流量，因此该测试是一种检查活动、实施和报告是否按预期工作的方法。 即使这样，相同的体验有时也会显示提升度差异。 了解原因有助于您正确运行测试并解释测试结果。

## 什么是A/A测试？ {#what-is-aa}

A/A测试与标准A/B测试在流量分配方式和学习内容上有所不同：

* **A/B测试：**&#x200B;流量分配给两个或更多不同的体验。 一种体验通常是“控制”，针对控制体验的各种变体进行测试，以查看哪个体验在给定量度中创建了最大的提升。 您通常希望发现转化中的提升。
* **A/A测试：**&#x200B;流量分配给两个相同的体验，通常按50/50进行流量分配。 您的目标通常是确定相同体验之间的提升度是否存在&#x200B;*无*&#x200B;差异。

## 为何要运行A/A测试？ {#why-aa}

某些组织在实施新的测试工具（如[!DNL Target]）时执行A/A测试，以确定：

* 活动已正确设置
* 代码已正确实施
* 报告准确

虽然只有少数组织会运行A/A测试，但最好在实施工具之后或执行可能影响转化率和收入的A/B测试之前，将这些测试作为健全性检查实验来运行，以建立信任。

## 为何相同的体验可以显示提升 {#why-lift}

您可能看到一个体验比另一个（相同）体验提升的主要原因有两个：

### A/A测试被持续监控 {#data-peeking}

运行任何类型的测试（包括A/A测试）时的一个常见问题是：不断查看结果，当您看到统计意义时过早地停止测试，并声明入选体验。 分析人员通常会执行所谓的“数据窥视”。 数据窥探涉及尽早频繁地查看测试数据，同时尝试确定哪种体验表现更好。 风险是过早停止测试，这可能会使结果失效。

在A/A测试中，数据窥视通常会导致分析师看到一个体验中的提升，但实际上应该没有区别，因为两个体验是相同的。 事实上，通过连续窥视，A/A测试在测试期间的某个时间点将&#x200B;*保证*&#x200B;显示“统计意义”（即置信度超过特定阈值，如95%）。

### 统计意义影响测试结果 {#statistical-significance}

测试的显着性水平决定了测试报告的转化率在两个不同体验之间出现显着差异的可能性，实际上，这种可能性并不存在实际差异。 这称为误报或类型I错误。 显着性水平是由用户指定的阈值，对于误报，容差与选择适当显着性水平时必须在测试中包含的访客数量之间作出权衡。

A/A和A/B测试中常用的显着性水平为5%，对应于置信度为95%（置信度= 100% — 显着性水平）。 置信水平为95%意味着每次执行测试时，即使体验之间没有差异，也有5%的机会检测到具有统计意义的提升。

假设您希望通过A/A测试获得95%的置信度。 在95%的置信水平下，20 A/A测试中的1可显示转化率的显着统计学提升。 在90%的置信水平下，10分之一的测试在测试相同体验时会显示转化提升。

## 最佳实践 {#best-practice}

如果您认为您的组织需要进行A/A测试，请注意，相同的体验可能会暂时与控制体验存在差异。 根据允许运行测试的时间，这可能是正常的。 在给予更多时间和访客的情况下，这种差异应该会缩小。 根据测试的重要性级别，还可能会有一个体验在提升度方面显示差异，甚至被宣布为入选体验。

使用常规A/B测试方法：

1. 根据最小影响大小（低于此影响对您的业务不重要的最小提升度）、功率和重要性级别，提前确定要使用的样本大小。 **[!UICONTROL Adobe Target样本量计算器]**&#x200B;是一个重要的工具，可帮助您确定应瞄准哪个样本量以及应运行测试的时间。 查看[Adobe Target样本量计算器](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)。

1. 在得出任何结论之前，请留出充足的时间和访客。 在A/A测试中，目标是在您的测试达到所需的样本大小后&#x200B;*不*&#x200B;看到具有统计意义的结果。

有关活动运行时间以及其他有用提示和技巧的信息，请参阅以下文章：

* [A/B 测试应该持续多长时间？](/help/main/c-activities/t-test-ab/sample-size-determination.md)
* [A/B常见的十个隐患以及如何避免它们](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-aa-testing.md}}
