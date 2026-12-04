---
keywords: 收入提升;收入;预计收入提升;计算提升;预计值
description: 如果每个访客都看到入选体验，并且测试期间的趋势保持不变，则预计可能实现的提升。
title: 预计收入提升
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# 预计收入提升 {#estimating-lift}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Target]如何在所有访客都看到入选体验或未显示估计值的情况下估计收入提升。

>[!ENDSHADEBOX]

>[!NOTE]
>
>目前，**[!UICONTROL 体验定位]** (XT)活动的预计提升不可用。

[!DNL Adobe Target]可以估计在所有访客都看到入选体验并且趋势像在测试期间那样持续的情况下将获得的收入提升。 预计值基于入选体验带来的提升以及活动生命周期内的访客总数。

>[!IMPORTANT]
>
>预计提升只是一个估计值。 其准确性取决于众多因素，包括在保持当前趋势的前提下估计出来的值。 这些值基于过去的绩效，不应用作财务指导。 将来的结果可能会有所不同。

默认情况下，预计提升功能处于关闭状态。 只有[!DNL Experience Cloud]管理员用户在帐户首选项中可以启用或禁用它。 有关详细信息，请参阅[配置报表](/help/main/administrating-target/reporting.md)。 禁用该功能后，相应的字段不会显示在界面中。 禁用它不会导致数据丢失，包括用于估计的数据，因为无论是否启用该功能都会收集这些数据。

## 如何计算估算

预计收入提升基于&#x200B;**[!UICONTROL 主要目标]**&#x200B;量度的每次访问收入(RPV)，计算公式如下：

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

当压缩格式在小数前只有一位数时，结果会压缩并四舍五入到最多一位小数。 例如：$1.6M、$60K、$900、$8.5K、$205K。

请仔细研究下面的示例：

* 入选体验显示提升0.59美元，而控制体验显示提升0.15美元，每个访客差异0.44 USD。 具有75,000位访客的情况下，如果所有访客都看到入选体验并且当前趋势持续下去，则收入提升为33,000美元。
* 入选体验比控制体验提升0.17 USD，测试已有192,000位访客。 如果当前趋势持续下去，预计收入提升为32,640美元。

如果100%的访客查看入选体验，则预计收入显示在[!DNL Target]报表顶部。

## 目标的预计值

设置活动的目标时，**[!UICONTROL 预计值]**&#x200B;字段会提供目标的货币值。 此值允许[!DNL Target]计算预计收入提升。 字段是可选的，但如果没有该字段，则无法计算任何非收入量度的增量收入。 数据类型是货币，并且字段在用户指示为实现目标而采取的操作后逐步显示。

在以下情况下，预计收入提升字段将显示“ — ”：

* 没有足够的访客来计算合理的估计值。
* 在量度设置页面上，没有为量度提供预计值。
* 最佳性能体验是控制。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
