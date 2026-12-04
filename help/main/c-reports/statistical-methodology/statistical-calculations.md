---
keywords: 报表；统计方法；统计计算；统计数据；平均值；转化率；每位访客带来的收入；rpv；置信区间；提升度；welch t-test；离线计算
description: 了解[!DNL Adobe Target]中手动[!UICONTROL A/B测试]活动中使用的统计计算。
title: 如何了解[!UICONTROL A/B测试]活动中使用的统计计算？
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# A/Bn测试中的统计计算 {#statistical-calculations}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解[!DNL Adobe Target]如何使用Welch的t检验和贝叶斯方法计算手动A/Bn测试的转化率、提升度和置信度。

>[!ENDSHADEBOX]

本文记录了[!DNL Adobe Target]中手动A/Bn测试中使用的详细统计计算。 它提供了&#x200B;**[!UICONTROL 转化率]**、**[!UICONTROL 转化率的置信区间]**、**[!UICONTROL 提升度]**、**[!UICONTROL 提升度的置信区间]**、**[!UICONTROL 置信度]**&#x200B;以及&#x200B;**[!UICONTROL 贝叶斯]**&#x200B;决策度量的定义。

## 统计方法

**[!UICONTROL A/B测试]**（手动）活动支持两种统计方法，您可以在[目标和设置](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)中为每个活动选择这两种统计方法：

| 方法 | 详细信息 | 可用性 |
|--- |--- |--- |
| [韦尔奇的t检验](#welchs-t-test) | 一种频率方法，它基于固定样本大小的假设检验报告&#x200B;**[!UICONTROL 置信度]**&#x200B;百分比和置信区间。 | 用于具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 参与]**&#x200B;主要目标的活动。 |
| [贝叶斯](#bayesian-statistics) | 一种将结果报告为概率的方法，例如&#x200B;**[!UICONTROL 打败控制的机会]**&#x200B;和根据每个体验的目标量度的完整后验分布计算的可信间隔。 | 仅适用于主要目标量度为&#x200B;**[!UICONTROL 转化]**&#x200B;的活动。 |

## 韦尔奇t检验 {#welchs-t-test}

以下各节将说明报表各列后面的计算，如下图所示。

显示A/B测试活动的[!UICONTROL 转化率]、[!UICONTROL 平均提升度和置信区间]以及[!UICONTROL 置信度]的目标报告。![&#128279;](/help/main/c-reports/statistical-methodology/img/target_report.png)

### 转化率和每位访客带来的收入(RPV)

下图显示了[!DNL Target]报表中的&#x200B;**[!UICONTROL 转化率]**、**[!UICONTROL 转化率的置信区间]**&#x200B;和&#x200B;**[!UICONTROL 转化数]**。 例如，第一行显示，对于体验A，**[!UICONTROL 转化率]**&#x200B;为25.81%，**[!UICONTROL 置信区间]**&#x200B;为±7.7%，记录了32次转化。 考虑到有124位访客查看了体验，这相当于32/124 = 25.81%。

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

实验中每个体验&#x200B;*ν*&#x200B;的转化率，即&#x200B;**平均值**，*μ<sub>ν</sub>*，定义为量度总和与分配给该量度的单位数的比率&#x200B;*N<sub>ν</sub>*：

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

在此公式中：

* *Y<sub>iν</sub>*&#x200B;是分配给给定体验&#x200B;*ν*&#x200B;的每个单位&#x200B;*i*&#x200B;的度量值。

* 单位&#x200B;*i*&#x200B;的总和取决于计数方法的选择：

  * 如果将&#x200B;**[!UICONTROL 访客]**&#x200B;用作计数方法，则每个单位都是独特访客，定义为活动生命周期内的独特参与者。
  * 如果将&#x200B;**[!UICONTROL 访问次数]**&#x200B;用作计数方法，则每个单位都是唯一的访问，其定义为[!DNL Target]会话期间某个体验中的唯一参与者（具有唯一的`sessionId`）。 当`sessionId`发生更改或访客完成转化步骤时，即会计为新访问。
  * 如果将&#x200B;**[!UICONTROL 活动展示次数]**&#x200B;用作计数方法，则每个单位都是一个唯一的展示次数，定义为每次访客加载活动的任何页面时。

### 平均值的置信区间（转化率）

转化率的置信区间是与基础数据一致的可能转化率的范围。

运行试验时，体验的转化率是“真”转化率的&#x200B;*估计*。 为了量化此估计中的不确定性，[!DNL Target]使用置信区间。 [!DNL Target]始终报告95%的置信区间，这意味着最终，95%的置信区间计算中包含体验的真实转化率。

转化率&#x200B;*μ<sub>ν</sub>*&#x200B;的95%置信区间定义为值的范围：

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

均值的标准误差定义为：

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

使用样本标准差的无偏估计：

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

如果促销活动是转化率促销活动（即，转化量度为二进制时），标准错误将减少为：

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### 提升度

下图显示了[!DNL Target]报表中的&#x200B;**[!UICONTROL 提升]**&#x200B;和提升&#x200B;**的**&#x200B;置信区间。 数字表示提升度范围的平均值，箭头则反映提升度是正还是负。 箭头以灰色显示，直到置信度超过95%。 置信度超过此阈值后，箭头将变为绿色或红色，具体取决于提升度为正或负。

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

体验&#x200B;*ν*&#x200B;和控制体验&#x200B;*ν<sub>0</sub>*&#x200B;之间的提升是转化率的相对“增量”，定义为：

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

个别兑换率定义见上文。 更简单地说：

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

如果控制体验&#x200B;*ν<sub>0</sub>*&#x200B;的转化率为0，则没有提升。

### [!DNL Confidence Interval of Lift]

**[!UICONTROL 平均提升度和置信区间]**&#x200B;列中的箱形图表示提升度的平均值和95% **[!UICONTROL 置信区间]**。 当非控制体验的置信区间与控制体验的置信区间重叠时，箱形图呈灰色。 当体验的置信区间高于或低于控制体验的置信区间时，箱形图呈绿色或红色。

体验&#x200B;*ν*&#x200B;和控制体验&#x200B;*ν<sub>0</sub>*&#x200B;之间提升度的标准误差定义为：

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="metric-mean"></p>

提升的95%置信区间为：

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

此计算使用“Delta”方法，本文档[&#128279;](/help/main/assets/confidence_interval_lift.pdf)中对此方法的描述更详细。

### [!UICONTROL 置信度]

[!DNL Target]报告的最后一列显示置信度。 当前领先或入选的体验旁边报告了&#x200B;**[!UICONTROL 置信度]**&#x200B;数字。 此数字仅报告到领先体验的&#x200B;**[!UICONTROL 置信度]**&#x200B;达到至少60%为止。 如果活动中存在两个体验，则该数字表示该体验表现优于其他体验的置信水平。 如果存在两个以上的体验，则该数字表示体验表现优于定义的“控制”体验的置信水平。 如果“控制”体验获胜，则不会报告&#x200B;**[!UICONTROL 置信度]**&#x200B;图。

体验的置信度是一种概率（用百分比表示），可以获得与观察到的结果一样极端的结果，因为零假设为真。 就p值而言，显示的置信度为&#x200B;*1 - p值*。 直觉上，较高的置信度意味着控制体验和非控制体验具有相等转化率的可能性较小。

[!DNL Target]在测试体验和控制体验之间执行双尾&#x200B;**Welch的t检验**，以测试两个体验的方法是否相同。 在试验运行之前，通常不知道两组样本的大小和差异是相同的，并且[!DNL Target]还允许您向每个体验发送不均等的流量百分比。 基于这些原因，每个体验的方差并非假设相等，而是选择韦尔奇的t检验，而不是Student的t检验。

计算分为四个步骤：

1. 计算&#x200B;*t*&#x200B;统计值。 它定义为任意两个独立随机变量&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的均值的差除以差值的标准误差：

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   这里&#x200B;*μ<sub>v</sub>*&#x200B;和&#x200B;*μ<sub>v0</sub>*&#x200B;分别是&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的均值，并给出&#x200B;*μ<sub>v</sub>*&#x200B;和&#x200B;*μ<sub>v0</sub>*&#x200B;之间差值的标准误差：

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   其中，*σ<sup>2</sup><sub>v</sub>*&#x200B;和&#x200B;*σ<sup>2</sup><sub>v<sub>0</sub></sub>*&#x200B;分别为两个体验&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的变异，*N<sub>v</sub>*&#x200B;和&#x200B;*N<sub>v<sub>0</sub></sub>*&#x200B;分别为样本量&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*。

1. 计算自由度。 对于Welch的t检验，自由度计算如下：

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   *ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的自由度定义为：

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. 从&#x200B;*t* — 分布尾部的区域计算p值：

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. 计算[!DNL Target]中报告的置信度：

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## 贝叶斯统计 {#bayesian-statistics}

**[!UICONTROL Bayesian]**&#x200B;活动的报表将结果表示为概率，而不是通过近似分布计算p值，该概率是从每个体验的目标量度的完整后验分布计算的。 因此，您可以连续监视&#x200B;**[!UICONTROL Bayesian]**&#x200B;报告，因为在达到固定样本大小之前检查结果时没有统计惩罚，并且它收敛于比&#x200B;**[!UICONTROL Welch的t检验]**&#x200B;更小的样本的速度更快。

**[!UICONTROL Bayesian]**&#x200B;方法还允许营销人员根据过去试验和控制变体的结果引入假设。

**[!UICONTROL Bayesian]**&#x200B;方法仅适用于主要目标指标为&#x200B;**[!UICONTROL 转化]**&#x200B;的活动。 具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 参与]**&#x200B;主要目标的活动始终使用&#x200B;**[!UICONTROL Welch的t检验]**。 有关选择方法的详细信息，请参阅[目标和设置](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)。

### 平均提升度和可信区间

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

在&#x200B;**[!UICONTROL Bayesian]**&#x200B;活动中，平均提升度和可信区间一起衡量性能改进及其不确定性。 平均提升度是处理方法和控制之间的平均百分比变化，而可信区间定义了真实提升度以指定概率下降的范围。

### [!UICONTROL 击败控制项的机会]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL 击败控制体验的机会]**&#x200B;是体验的目标量度优于&#x200B;**[!UICONTROL 控制体验]**&#x200B;的概率，例如，“92%的机会B击败了A”。 这是&#x200B;**[!UICONTROL Bayesian]**&#x200B;活动的主要决策量度：当挑战者体验的&#x200B;**[!UICONTROL 击败控制项的机率]**&#x200B;达到该活动的决策阈值时，该体验是替换&#x200B;**[!UICONTROL 控制项]**&#x200B;的候选体验。

## 脱机执行计算

[下载的CSV报表](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)只包含原始数据。 它不包括计算量度，例如每位访客带来的收入、提升度或用于A/B测试的置信度。

要计算这些统计量，请下载[!DNL Target] [完整置信度计算器](/help/main/assets/complete_confidence_calculator.xlsx) Excel文件并输入活动的值。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
