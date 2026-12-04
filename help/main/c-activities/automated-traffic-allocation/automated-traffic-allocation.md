---
keywords: 自动流量分配；定位；递增计数并保持用户处于活动中；流量分配；自动分配
description: 了解如何在[!DNL Adobe Target]中使用[!UICONTROL 自动分配]活动，该活动在两个或更多体验中标识入选者，并自动为入选者重新分配更多流量。
title: 什么是[!UICONTROL 自动分配]活动？
feature: Auto-Allocate
role: User
level: Intermediate, Experienced
exl-id: 2d1ddd71-2ca6-4f00-9d0c-eb25ede8fdb8
TQID: 'https://experienceleague.adobe.com/V5ZS2vBGVilH0-4bacB4x7iQi8M6qroLe3R9LNMoVEc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '3662'
ht-degree: 15%
---
# 开始使用[!UICONTROL 自动分配] {#auto-allocate-overview}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动如何识别入选体验并将流量重新分配给该体验、何时使用它、算法的工作方式以及在使用它之前需要考虑的事项。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动在两个或更多体验中标识一个入选者，并在测试继续运行和学习期间，自动为入选者重新分配更多流量以提高转化。

使用A/B活动的三步引导式工作流创建&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动：在&#x200B;**[!UICONTROL 定位]**&#x200B;页面上选择&#x200B;**[!UICONTROL 自动分配到最佳体验]**&#x200B;选项（步骤2）。 有关步骤，请参阅[创建自动分配活动](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)。

## 为何使用[!UICONTROL 自动分配] {#why-auto-allocate}

标准 A/B 测试具有一定的固有成本。 您必须使用流量来衡量每个体验的表现，并且在某些体验表现优于其他体验之后，流量分配仍保持固定。 样本大小难以确定，必须先运行其整个课程，然后才能对入选者执行操作，并且仍有可能确定的入选者不是真正的入选者。

**[!UICONTROL 自动分配]**&#x200B;活动可降低此成本和开销：

* 它监控所有体验的目标量度性能，并按比例将更多新参加者发送到高性能体验。 同时，也会保留足够的流量来探索其他体验。
* 优化与学习同时进行，这样您可以在活动仍在运行时在结果中查看好处。
* 访客逐渐走向入选体验，因此无需等到活动结束。 您可以更快地从提升中获益，因为会将原本会发送到不太成功的体验的活动参加者显示潜在的入选体验。

主要优点：

* 保持A/B测试的严格性。
* 比手动A/B测试更快地找到具有统计意义的入选者。
* 提供比手动A/B测试更高的平均促销活动提升。

### [!UICONTROL 自动分配]如何识别入选者 {#true-winner}

[!DNL Target]中的常规A/B测试仅将每个挑战者与控件进行比较。 例如，如果某个活动具有体验A、B、C和D，其中A是对照组，则测试会比较A与B、A与C以及A与D。大多数产品（包括[!DNL Target]）对这些比较使用[Welch的t检验](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}来生成基于p值的置信度。 但是，[!DNL Target]不会自动执行查找“最佳”体验所需的隐式比较（B与C、B与D、C与D），因此您必须手动分析结果。

**[!UICONTROL 自动分配]**&#x200B;将删除此手动步骤：

* 它执行所有体验之间的隐式比较，并生成“真正的”入选者。 测试中没有“控制”体验的概念。
* 它会向体验分配新访客，直到最佳体验的置信区间与任何其他体验的置信区间不重叠。
* 它使用基于[Bernstein不等式](https://en.wikipedia.org/wiki/Bernstein_inequalities_%28probability_theory%29){target=_blank}的置信区间，该区间用于补偿通常会产生误报的重复评估。
* 当它停止时，如果访问页面的访客不存在实质性时间依赖关系，则至少有95%的可能性会返回一个其真实响应不比入选体验的真实响应差1%（相对）的体验。

## 何时使用[!UICONTROL 自动分配] {#when-to-use}

根据您的目标，在&#x200B;**[!UICONTROL 自动分配]**、**[!UICONTROL A/B测试]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动之间选择：

| 活动 | 使用时机 | 不同之处 |
|---|---|---|
| **[!UICONTROL 自动分配]** | 您希望从一开始就优化活动，并尽快确定入选的体验。 | 通过更频繁地提供高性能体验，可以提高整体活动性能。 |
| [**[!UICONTROL A/B 测试]**](/help/main/c-activities/t-test-ab/test-ab.md#test-ab) | 您希望在优化网站之前表征所有体验的性能。 | A/B测试有助于您对所有体验进行排名，而&#x200B;**[!UICONTROL 自动分配]**&#x200B;会查找表现最好的体验，但无法保证区分表现较差的体验。 |
| [**[!UICONTROL 自动个性化]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) | 您希望优化算法具有最高复杂性，例如根据个人用户档案属性构建预测的机器学习模型。 | **[!UICONTROL 自动分配]**&#x200B;查看体验的汇总行为（与标准A/B测试类似）并且不区分访客。 |

## 算法的工作原理 {#how-it-works}

**[!UICONTROL 自动分配]**&#x200B;的算法是[多臂老虎机](https://en.wikipedia.org/wiki/Multi-armed_bandit){target=_blank}的优化方法，它平衡了探索性学习与对该学习的利用。 它包含测量到的性能（如转化率）和累积数据的置信区间。 与标准A/B测试（流量在体验之间平均分配）不同，**[!UICONTROL 自动分配]**&#x200B;会更改跨体验的流量分配：

* 使用本节中描述的逻辑分配80%的访客。
* 20%的访客被随机分配到所有体验，以适应不断变化的访客行为。

多臂老虎机方法可保持一些流量自由探索，同时利用表现良好的体验。 会有更多新访客被安排到性能更好的体验中，同时保留对不断变化的条件做出反应的能力。 模型至少每小时更新一次，以确保对最新数据做出反应。

随着更多访客进入该活动，一些体验会变得更加成功，并接收更多流量。 系统会继续随机提供 20% 的流量以探索所有体验。 如果某个性能较差的体验性能开始提升，则会增加为该体验分配的流量。 如果高性能体验的成功率降低，则分配给该体验的流量会减少。 例如，当事件导致访客在您的媒体网站上查找不同信息时，或者当零售网站上的周末销售提供不同结果时，可能会发生这种情况。

下图显示了算法在具有四种体验（单击展开图）的测试过程中可能表现出的性能：

![自动分配图像](assets/auto-allocate.png){width="600" zoomable="yes"}

该图显示了在确定明确的入选者之前，分配给每个体验的流量在活动生命周期的几个轮次中是如何变化的。

| 轮次 | 描述 |
|--- |--- |
| ![预热轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-0.png){width="200" zoomable="yes"} | **热身回合(0)**：每个体验会获得相等的流量，直到活动中的每个体验都至少具有1,000位访客和50次转化为止。<ul><li>体验 A=25%</li><li>体验 B=25%</li><li>体验 C=25%</li><li>体验 D=25%</li></ul>每个体验达到1,000位访客和50次转化后，[!DNL Target]将开始自动流量分配。 所有分配都以轮次进行，并且每个轮次选择两个体验。 只有两个体验会进入下一轮：D 和 C。<ul><li>前进意味着这两种体验平均分配了80%的流量。</li><li>另外两个体验会继续参与，但只有在新访客进入活动时，才会提供这两个体验，以用于随机分配20%的流量。</li><li>所有分配每小时更新一次（如上面x轴的轮次所示）。 每轮结束后，会比较累计数据。</li></ul> |
| ![第 1 轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-1.png){width="200" zoomable="yes"} | **第1**&#x200B;轮：80%的流量分配给体验C和D（各40%）。 20% 的流量会随机分配给体验 A、B、C 和 D（各 5%）。 在本轮中，体验 A 展现良好性能。<ul><li>算法挑选出体验D进入下一轮，因为它具有最高的转化率（由每个活动的垂直比例尺表示）。</li><li>算法还挑选出体验 A 进入下一轮，因为在其余三个体验中，它具有最高的 Bernstein 95% 置信区间上限。</li></ul>体验 D 和 A 进入下一轮。 |
| ![第 2 轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-2.png){width="200" zoomable="yes"} | **第2**&#x200B;轮：80%的流量分配给体验A和D（各40%）。 20%的流量是随机分配的，因此体验A、B、C和D各自将获得5%的流量。 在本轮中，体验 B 展现良好性能。<ul><li>算法挑选出体验D进入下一轮，因为它具有最高的转化率（由每个活动的垂直比例尺表示）。</li><li>算法还挑选出体验 B 进入下一轮，因为在其余三个体验中，它具有最高的 Bernstein 95% 置信区间上限。</li></ul>体验 D 和 B 进入下一轮。 |
| ![第 3 轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-3.png){width="200" zoomable="yes"} | **第3**&#x200B;轮：80%的流量分配给体验B和D（各40%）。 20%的流量是随机分配的，因此体验A、B、C和D各自将获得5%的流量。 在本轮中，体验 D 继续展现良好性能，体验 C 的性能也不错。<ul><li>算法挑选出体验D进入下一轮，因为它具有最高的转化率（由每个活动的垂直比例尺表示）。</li><li>算法还挑选出体验 C 进入下一轮，因为在其余三个体验中，它具有最高的 Bernstein 95% 置信区间上限。</li></ul>体验 D 和 C 进入下一轮。 |
| ![第 4 轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-4.png){width="200" zoomable="yes"} | **第4**&#x200B;轮：80%的流量分配给体验C和D（各40%）。 20%的流量是随机分配的，因此体验A、B、C和D各自将获得5%的流量。 在本轮中，体验 C 展现良好性能。<ul><li>算法挑选出体验C进入下一轮，因为它具有最高的转化率（由每个活动的垂直比例尺表示）。</li><li>算法还挑选出体验 D 进入下一轮，因为在其余三个体验中，它具有最高的 Bernstein 95% 置信区间上限。</li></ul>体验 C 和 D 进入下一轮。 |
| ![第 n 轮](/help/main/c-activities/automated-traffic-allocation/assets/aa-phase-n.png){width="200" zoomable="yes"} | **第&#x200B;*n***轮：随着活动继续运行，高性能体验开始显现，并且此过程会一直持续到确定入选体验为止。 如果转换率最高的体验的置信区间与任何其他体验的置信区间不重叠，则会将其标记为入选者。 [徽章显示在入选活动的页面](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)和&#x200B;**&#x200B;**&#x200B;[!UICONTROL 活动]&#x200B;**&#x200B;**&#x200B;列表中。<ul><li>算法挑选出体验 C 作为明确的入选者。</li></ul>此时，算法会将80%的流量提供给体验C，并将20%的流量继续随机提供给所有体验（A、B、C和D）。 体验 C 总共获得 85% 的流量。 如果获胜者的置信区间再次开始重叠（这种情况不太可能发生），则算法将还原为第4轮的行为。<br>**重要信息**：如果您在此过程中提早手动选择获胜者，则很容易选择错误的体验。 因此，最好的做法是一直等到算法确定入选体验为止。 |

>[!NOTE]
>
>如果某个活动只有两个体验，则两个体验会获得相等的流量，直到[!DNL Target]找到具有75%置信度的入选体验。 到那时，三分之二的流量会分配给入选者，三分之一分配给失败者。 之后，当体验达到95%的置信度时，90%的流量会分配给入选者，10%的流量会分配给失败者。 [!DNL Target]始终向“丢失”体验发送一些流量，以避免最终误报（即保持一些探索）。

激活&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动后，[!DNL Target] UI中不允许执行以下操作：

* 正在将&#x200B;**[!UICONTROL 流量分配]**&#x200B;模式切换为&#x200B;**[!UICONTROL 手动]**。
* 更改目标量度类型。
* 正在更改&#x200B;**[!UICONTROL 高级设置]**&#x200B;面板中的选项。

有关详细信息，请参阅[自动分配如何优于手动测试](/help/main/c-activities/automated-traffic-allocation/faster-results-higher-revenue.md)。

## 注意事项 {#caveats}

在使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;时，请考虑以下信息。

### 仅支持一个高级量度设置

**[!UICONTROL 自动分配]**&#x200B;功能只对一个高级量度设置起作用： **[!UICONTROL 递增计数并保持用户处于活动中]**。 不支持以下高级量度设置：**[!UICONTROL 增量计数]**、**[!UICONTROL 释放用户]**、**[!UICONTROL 允许再次进入和增量计数]**&#x200B;以及&#x200B;**[!UICONTROL 释放用户和禁止再次进入]**。

### 频繁回访的旧访客可能会夸大转化率 {#return-visitors}

如果看到体验A的访客频繁返回并多次转化，则体验A的转化率(CR)会被人为提高。 将此结果与体验B进行比较，体验B中的访客发生转化，但不常回访。 因此，体验A的CR看起来比体验B的CR更好，因此新访客更有可能分配到A而不是B。如果选择对每个参加者计数一次，则A的CR与B的CR可能相同。

逻辑有利于快速转化或访问更频繁的访客，因为此类访客会暂时夸大其所属体验的整体转化率。 算法会不断自行调整，因此每次生成快照时转化率的提高程度都会被放大。

如果旧访客是随机分配的，他们对转化率的影响更可能趋于均匀化。 要减轻这种影响，可考虑将目标量度的计数方法更改为每位参加者仅计数一次。

### 区别在于表现卓著者，而不是表现低者

**[!UICONTROL 自动分配]**&#x200B;擅长区分高性能体验（和查找入选者）。 有时候，您可能无法充分区分表现不佳的体验。

如果要在所有体验之间产生统计上的显着差异，请考虑使用手动流量分配模式。

### 时间相关的转换率可能会使分配存在偏差

在标准A/B测试中由于同等影响所有体验而可以忽略的某些因素在&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动中无法忽略。 算法易受观察到的转化率的影响。 以下因素可能会对体验性能产生不平等的影响：

* 具有不同情境（时间、位置、性别等）相关性的体验。

  例如：

  * “感谢上帝，今天是周五”导致周五的转化率升高。
  * “Jump-start your Monday”周一的转化率更高。
  * “Gear up for a East-coast winter”（为东海岸的冬季做好准备）在东海岸或受冬季影响的地点提供了更高的转化率。

  使用具有不同上下文相关性的体验可能会使&#x200B;**[!UICONTROL 自动分配]**&#x200B;测试中的结果产生比在A/B测试中更严重的偏差，因为A/B测试对结果的分析会持续较长时间。

* 可能由于信息的紧迫性而导致转化发生不同延迟的体验。

  例如，“30%促销活动于今天结束”表示访客今天将转化，但“首次购买优惠50%”不会产生同样的紧迫感。

## 常见问题解答 {#faq}

在使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动时，请咨询以下问题和答案。

+++ [!UICONTROL Analytics for Target] (A4T)是否支持[!UICONTROL 自动分配]活动？

是. 有关详细信息，请参阅自动分配和自动定位活动支持[A4T](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)。

+++

+++ 是否会自动将旧访客重新分配给高性能体验？

否. 只会自动分配新访客。 为了保护A/B测试的有效性，旧访客将继续看到其原始体验。

+++

+++ 算法如何处理误报？

如果您一直等到入选标记显示，则算法可保证95%的置信度或5%的误报率。

+++

+++ [!UICONTROL 自动分配]何时开始分配流量？

活动中的所有体验都至少具有 1,000 位访客和 50 次转化后，算法才开始工作。

+++

+++ 算法的利用程度如何？

使用&#x200B;**[!UICONTROL 自动分配]**&#x200B;提供80%的流量，随机提供20%的流量。 确定入选者后，80%的流量会流向该入选者，而所有体验仍会在该20%的流量中获取一些流量，包括入选体验。

+++

+++ 是否会显示落选体验？

是. 多臂老虎机方法可确保至少保留 20% 的流量用于在所有体验中探索不断变化的模式或转化率。

+++

+++ 如果活动的转化延迟时间较长，会出现什么情况？

只要所有要优化的体验都面临类似的延迟，其行为就与转化周期较快的活动相同。 但是，在流量分配过程开始之前，达到50转化阈值需要更长的时间。

+++

+++ [!UICONTROL 自动分配]与[!UICONTROL Automated Personalization]有何不同？

**[!UICONTROL Automated Personalization]**&#x200B;使用每位访客的配置文件属性来确定最佳体验。 这样一来，不仅可以优化该访客的活动，还可以对其进行个性化设置。

另一方面，**[!UICONTROL 自动分配]**&#x200B;是一个A/B测试，它将生成一个聚合入选者（最受欢迎的体验，但不一定是每个访客最有效的体验）。

+++

+++ 旧访客是否会夸大我的成功量度的转化率？

是的，他们可以。 请参阅[经常回访的访客可能会夸大转化率](#return-visitors)，以了解原因以及减轻这种影响的方法。

+++

+++ 我能否使用具有[!UICONTROL 自动分配]的样本量计算器来估算活动确定入选者所需的时间？

您可以使用现有的[!DNL Adobe Target] [样本量计算器](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)来估计测试运行的时长。 与传统A/B测试一样，如果您测试多个选件或多个转化量度或假设，请应用Bonferroni校正。 该计算器专为传统的定界A/B测试而设计，仅提供估计值。 为&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动使用计算器是可选的，因为&#x200B;**[!UICONTROL 自动分配]**&#x200B;为您声明了一个入选者。 您不需要挑选固定的时间点来查看测试结果。 提供的值在统计上始终有效。

内部[!DNL Adobe]试验发现以下内容：

* 当仅测试两个体验时，当体验之间的性能差异较大时，**[!UICONTROL 自动分配]**&#x200B;比固定水平面测试（即样本量计算器建议的时间范围）更快地找到入选者。 但是，当体验之间的性能差异较小时，**[!UICONTROL 自动分配]**&#x200B;可能需要额外的时间来识别入选者。 在这些情况下，固定时程测试通常会在没有统计上显着结果的情况下结束。
* 当测试两个以上的体验时，当单个体验远远优于所有其他体验时，**[!UICONTROL 自动分配]**&#x200B;比固定水平线测试（即样本量计算器建议的时间范围）更快地找到入选者。 当两个或更多体验都“入选”其他体验，但彼此紧密匹配时，**[!UICONTROL 自动分配]**&#x200B;可能需要额外的时间来确定哪个体验更优秀。 在这些情况下，固定范围测试通常会得出结论认为“入选”体验优于表现较差的体验，但不会识别出哪个体验更优秀。

+++

+++ 我是否应该从[!UICONTROL 自动分配]活动中删除性能不佳的体验，以加快确定入选者的过程？

没有删除性能不佳体验的真正原因。 **[!UICONTROL 自动分配]**&#x200B;会自动更频繁地提供高性能的体验，而较少地提供性能不佳的体验。 在活动中保留性能不佳的体验不会显着影响确定入选者的速度。

20% 的访客将被随机分配给所有体验。 提供给性能不佳体验的流量很少（20%除以体验数量）。

+++

+++ 能否在[!UICONTROL 自动分配]活动中途更改目标指标？

[!DNL Adobe]不建议您在活动中途更改目标指标。 虽然可以在[!DNL Target] UI中的活动期间更改目标量度，但始终应开始一个新活动。 [!DNL Adobe]无法保证您在活动运行后更改其中的目标量度会发生什么情况。

此推荐适用于使用[!DNL Target]或[!DNL Analytics] (A4T)作为报表源的&#x200B;**[!UICONTROL 自动分配]**、**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动。

+++

+++ 能否在[!UICONTROL 自动分配]活动中途更改报表源？

[!DNL Adobe]不建议您在活动中途更改报表源。 虽然在[!DNL Target] UI中的活动期间可能会将报表源（从[!DNL Target]更改为A4T或反之）更改，但您应始终启动新活动。 [!DNL Adobe]无法保证在运行活动后更改活动中的报表源时会发生什么情况。

此推荐适用于使用[!DNL Target]或[!DNL Analytics] (A4T)作为报表源的&#x200B;**[!UICONTROL 自动分配]**、**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动。

+++

+++ 运行[!UICONTROL 自动分配]活动时能否使用[!UICONTROL 重置报表数据]选项？

建议不要对&#x200B;**[!UICONTROL 自动分配]**&#x200B;活动使用&#x200B;**[!UICONTROL 重置报表数据]**&#x200B;选项。 虽然它删除可见的报表数据，但此选项不会从&#x200B;**[!UICONTROL 自动分配]**&#x200B;模型中删除所有训练记录。 不要使用&#x200B;**[!UICONTROL 重置报表数据]**&#x200B;选项，而要创建新活动并停用原始活动。 本指导还适用于&#x200B;**[!UICONTROL 自动定位]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活动。

+++

+++ [!UICONTROL 自动分配]如何针对环境构建模型？

**[!UICONTROL 自动分配]**&#x200B;仅基于默认环境中记录的流量和转化行为构建模型。 默认情况下，**[!UICONTROL 生产]**&#x200B;是默认环境，但可以在[!DNL Target]中更改默认环境（[管理>环境](/help/main/administrating-target/environments.md)）。

如果点击发生在其他（非默认）环境中，则根据默认环境中观察到的转化行为来分配流量。 该点击的结果（转换或未转换）已记录用于报告目的，但在&#x200B;**[!UICONTROL 自动分配]**&#x200B;模型中未考虑。

当您选择其他环境时，报表会显示该环境的流量和转化率。 报表的默认选定环境为帐户范围的默认环境。 无法为每个活动设置默认环境。

+++

+++ [!UICONTROL 自动分配]活动能否在测试过程中调整回看窗口以考虑随时间变化趋势？

例如，活动是否可以考虑12月份来决定如何分配流量，而不是查看9月份的访客数据（测试开始的时间）？

否. **[!UICONTROL 自动分配]**&#x200B;考虑整个活动的性能。

+++

+++ 如果获胜体验与访客在获得活动资格时看到的不同，则[!UICONTROL 自动分配]是否向回访访客显示获胜体验？

**[!UICONTROL 自动分配]**&#x200B;使用粘性决策的原因与&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动具有粘性相同。 流量分配仅适用于新访客。

+++

## 培训视频 {#section_893E5B36DC4A415C9B1D287F51FCCB83}

以下视频包含有关本文中所讨论概念的详细信息。

### 活动工作流 — 定位(2:14) ![教程徽章](/help/main/assets/tutorial.png)

以下视频包含有关设置流量分配的信息。

* 为活动分配受众
* 增加或减少流量
* 选择流量分配方法
* 在不同的体验之间分配流量

>[!VIDEO](https://video.tv.adobe.com/v/3507597?captions=chi_hans)

### 创建A/B测试(8:36) ![教程徽章](/help/main/assets/tutorial.png)

以下视频演示了如何使用 Target 三步引导式工作流创建 A/B 测试。 从4:45开始讨论&#x200B;**[!UICONTROL 自动分配]**。

* 在[!DNL Adobe Target]中创建A/B活动
* 使用手动拆分或自动流量分配来分配流量

>[!VIDEO](https://video.tv.adobe.com/v/30338?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-automated-traffic-allocation-automated-traffic-allocation.md}}
