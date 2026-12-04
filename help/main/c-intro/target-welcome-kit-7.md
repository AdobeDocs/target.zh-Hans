---
keywords: 欢迎套件;target 欢迎套件;简介;简介;快速入门
description: 开始在Adobe [!DNL Target]中进行第一个活动以获取投资的ROI。
title: 第 7 章：创建并运行您的第一个 [!DNL Target] 活动
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1596'
ht-degree: 13%
---

# 第 7 章：创建并运行您的第一个 [!DNL Target] 活动 {#welcome-kit-7}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在生成和启动路由之前，使用Activity Planner选择路由、生成想法并规划第一个[!DNL Target]活动。

>[!ENDSHADEBOX]

网站、移动网站或移动应用程序的前[!DNL Target]活动不必过于复杂，但它可以快速提供ROI并显示使用[!DNL Target]进行测试和个性化的潜力。 根据组织及其侧重点的不同，这第一个活动有三种途径。

第一个活动的关键是要建立要改进的业务量度的基准，如收入、点进次数、表单提交或完成的注册。 在A/B测试中，当前体验或选件通常可以用作“对照”，并可根据该体验或选件的变体来衡量其影响。 对于大多数个性化活动，当前体验的性能最好在个性化版本启动之前确定。 这使得衡量个性化产生的影响成为可能。

## 为第一个活动选择路由

### 途径 1：对所有访客流量进行 A/B 测试

基本[A/B测试活动](/help/main/c-activities/t-test-ab/test-ab.md)将选件或体验的一个变体与一个或多个其他变体进行比较，以查看访客更喜欢哪些。 当只需要入选变量时，通过在A/B测试设置工作流程的第二步中选择[自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)，AI可以更快地提供结果。

示例：一家传媒公司在其网站或移动网站的主页上测试其礼品订阅产品建议的当前文案，以了解哪个变体吸引更多访客购买礼品订阅。 使用自动分配，活动会在测试运行时将更多流量转移到入选变体。 否则，将在测试结束后手动实时推送入选体验。

### 途径 2：对特定受众实现个性化

[体验定位](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活动面向特定受众，已知该受众对于与之引起共鸣的选件或体验非常有价值。

示例：一家航空公司面向其白金级会员提供一项特别产品建议，这些会员在下次购买机票时可获得双倍积分以奖励这些会员并强化客户忠诚度。

### 方法3：应用AI和自动化对个人访客进行大规模个性化

通过在A/B测试设置工作流程的第二步中选择[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)，AI驱动的活动可以为每位访客提供最佳体验（若有若干个）。 当不知道哪种体验将与不同访客产生共鸣时，对第一个活动使用自动定位很有用。 借助自动定位，机器学习可实时评估预测属性并打分，确定访客的哪些属性在决定要提供何种体验时最重要。

示例：一家销售多种手机品牌和型号的电信公司开启自动锁定，以使用自动化和机器学习确定其主页或打开移动应用程序的屏幕上四种不同的体验或产品建议中的哪一种将最能与众多访客引起共鸣。

## 产生活动想法

可以使用基本按钮颜色或副本更改测试，但显示[!DNL Target]如何移动重要的业务量度的测试更有价值。 理想情况下，这项活动还会引起高层管理人员和业务部门领导们的注意。

以下是一些提出活动想法的方法，这些方法易于实施，但可以产生巨大的业务影响：

* **使用已知的。** 客户可能已经是众所周知的，他们很清楚什么将与他们引起共鸣。 利用这一优势形成个性化的体验。
* **使用分析解决方案。** 寻找客户在网站上退出购买流程或跳离页面的地方。 查看页面并假设可能导致它们退出的原因，然后再采取所需的操作。
* **使用观察。** 查看网站上的几个关键页面，利用直觉找出需要改进的内容。 产品详细信息页面可能过于拥挤和冗长，请简化它。 可能很难找到购买按钮，因此请将其移至更显眼的位置。
* **查看竞争对手。** 只需快速地审视竞争对手网站，就可能会发现看起来非常有效地促成业务成果的设计、选件、文案和其他元素。 考虑用适当的方式在网站上尝试这些方法。
* **使用客户反馈。** 客户可能通过在线调查或客户服务致电建议改善其体验。 找出许多人都提到的痛点，然后提出一种可能会消除该痛点的体验。

所提议的测试想法应该可以解释，最好是包含数据，解释为什么它可以改善客户体验和对业务重要的指标。

## 使用Activity Planner计划活动

[Adobe Target Activity Planner](/help/main/assets/activity-planner.pdf)作为独立的PDF包含在内，可反复保存和使用。 单击链接以查看PDF文件，然后单击右键进行下载。 需要完成计划员的每个区域才能运行有效活动。 当与其他人一起集思广益地讨论测试和个性化活动时，请使用Planner。

![Adobe Target Activity Planner](/help/main/c-intro/assets/activity-planner.png)

以下列表描述了计划员每个区域的思维类型：

* **可以改进什么？**

  Select要改进的渠道或接触点。 添加该项的 URL 或描述它。 在这种情况下，请添加计划了测试变体或个性化体验的网页的URL。

* **您的假设是什么？**

  清楚地解释当前网页体验存在的问题，包括用于识别该问题的任何数据或来源。 解释计划更改的内容以及认为更改会改善客户体验的原因。 最后，解释预期结果，并根据业务成功指标描述新体验据信将带来的业务价值。

* **需要哪种类型的活动？**

  Select选中要运行的活动类型的复选框。 [Target活动类型](/help/main/c-activities/target-activities-guide.md)和[第2章：Target概览](/help/main/c-intro/target-welcome-kit-2.md)介绍了可用的不同活动类型。

* **目标受众是谁？**

  例如，在具有对照体验和变体的A/B测试中，可以包括整个访客群体。 默认情况下，[!DNL Target] 将 50% 的访客交给对照，将另外 50% 的访客交给变体。 进行个性化时，请描述要个性化的目标受众。 在使用AI时，请注意AI会针对个人进行个性化。 假设应说明为什么为活动选择了特定受众（如果已选择特定受众）。

* **衡量活动影响的主要和次要指标是什么？**

  描述指示活动成功的业务量度，例如每位访客增加的收入(RPV)、转化率或平均订单值(AOV)。 影响与业务盈亏的联系越紧密，效果就越好，因此将影响与收入联系起来是理想的。

  辅助量度遵循相同的方法。 Select可帮助衡量活动对业务产生的影响的指标。

* **需要涉及哪些资源和团队？**

  如果活动需要设计人员、Web开发人员或数据分析人员的协助，请记载到此处，并解释作为活动的一部分每个人员需要做什么。

* **如果运行测试，则此测试需要运行多久才能产生意义？**

  需要测试群体中的一定数量的访客才能从测试得出具有统计学意义的结论。 例如，如果只有两个参与者，对结果就没有多少信心。

  [!DNL Target]依靠统计学原理确定测试结果在统计学上是否有效。 [!DNL Adobe Target] [样本大小计算器](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)帮助根据结果中所需的置信度确定运行测试的时长。 单击规划者此框中的&#x200B;**[!UICONTROL 了解更多]**&#x200B;链接以打开并使用计算器。

* **此活动有多重要？**

  没有组织可提供无限多的资源以运行它想要的所有测试和个性化活动。 使用此区域可分配一个例如从1到5的数字，或分配一个标签（例如低、中或高），以反映活动对业务的相对重要性。 在许多情况下，通过根据活动可能产生的收益水平来考虑设置活动的难易程度、时间和成本，从而确定活动的优先级。

* **结果是什么？**

  活动完成后，记录结果，将其与原始假设验证、活动中使用的任何重要受众以及上面所述的主要和次要成功指标相关联。 [第8章：传达您的活动结果](/help/main/c-intro/target-welcome-kit-8.md)介绍了如何传达这些结果。

* **活动中需要优化哪些内容？ 后续步骤是什么？**

  活动结果通常会为后续操作提供见解。 如果某个体验变体非常成功，那么可能值得在网站上对其进行硬编码。 也有可能在其他类似页面上应用该成功。 结果还可能会表明，需要做更多工作来改善页面上的客户体验。 使用此区域记载从活动中汲取的关键经验教训以及基于这些经验教训要做什么。

## 打开Target，然后创建并启动活动

Activity Planner完成后，在[!DNL Target]中构建活动。 在[!DNL Target]中，可以在[可视化体验编辑器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md#vec-overview)中修改网页。 有关分步说明，请参阅[创建A/B测试活动](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md#create-ab-activity)。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
