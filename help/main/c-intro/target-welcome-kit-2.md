---
keywords: 欢迎套件;target 欢迎套件;简介;简介;开始使用
description: 纵览 Adobe Target。 了解可用的活动、渠道、实现、集成等。
title: 第 2 章：Target 概览
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# 第 2 章：Target 概览 {#welcome-kit-2}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;获取[!DNL Adobe Target]的高级概述：其功能、渠道、实施选项、活动元素、活动创建工具、治理功能和集成。

>[!ENDSHADEBOX]

本章提供了[!DNL Adobe Target]的高级概述：其主要功能、可使用它的品牌接触点、实施选项、重要的用户界面功能和工作流程、治理功能及其在整个[!DNL Adobe Experience Cloud]中的角色。

>[!NOTE]
>
>除非指出本章中的某项为 [!DNL Adobe Target Premium] 功能，否则 [!DNL Adobe Target Premium] 和 [!DNL Adobe Target Standard] 均提供该功能。 有关详细信息，请参阅 [Target 简介](/help/main/c-intro/intro.md)。

## 功能和活动

测试和个性化是[!DNL Target]在创建“活动”时提供的两大类功能。 术语“测试”有时与“优化”互换使用，而与“定位”互换使用“个性化”。

在测试活动中，数字体验的一个变体与一个或多个其他变体进行比较，以发现导致大多数访客采取所需操作的变体。 [!DNL Target] 提供以下测试功能：A/B 测试、多变量测试 (MVT) 和自动分配。

个性化活动提供为特定访客组或每位访客量身定制的数字体验。 [!DNL Target] 提供这些个性化功能：体验定位、自动定位、自动个性化和推荐。

| 活动类型 | 详细信息 |
|---|---|
| A/B 测试 | 比较网站或其他数字客户接触点上体验或选件的两个或更多变体，以查看哪个变体在预先指定的测试期间最能改善关键业务措施。 A/B测试非常适用于较大的更改，例如新的网页布局、不同的站点导航方法或处理数字体验的各个元素（如文案、图像和call-to-action按钮）的方式发生重大变化。 [了解更多](/help/main/c-activities/t-test-ab/test-ab.md)。 |
| 自动分配 | 在两个或更多体验中标识表现最佳的体验，并在测试继续运行和学习期间，自动为入选者重新分配更多流量以提高转化。 使用由[!DNL Adobe AI]提供的人工智能。 [了解更多](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)。 |
| Auto-Target<br>(Premium) | 在[!DNL Target]中使用[!DNL Adobe AI]根据各个客户配置文件和具有相似配置文件的先前访客的行为，确定若干体验中的最佳体验并提供给每位访客。 自动锁定可实现大规模自定义。 [了解更多](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 |
| 自动个性化<br>(Premium) | 使用由[!DNL Adobe AI]提供支持的高级机器学习算法和自动化功能检查产品中的图像、文案和其他元素的各种组合，并根据哪种组合最能实现业务目标（如提高转化率或每位访客的收入）将最佳组合提供给每位访客。 [了解更多](/help/main/c-activities/t-automated-personalization/automated-personalization.md)。 |
| 体验定位 (XT) | 根据用户定义的一组规则和标准，将内容交付给特定受众。 **[!UICONTROL 当已知受众很重要，并且知道哪些体验与其产生共鸣时，体验定位]**&#x200B;对于将特定体验或内容定位到特定受众非常有用。 [了解更多](/help/main/c-activities/t-experience-target/experience-target.md)。 |
| 多变量测试 (MVT) | 比较页面或数字体验上元素变体所有可能的组合，例如三个不同的背景图像、两个文案变体以及两种不同的按钮颜色。 MVT确定哪个组合对特定受众的表现最好以及哪些元素对结果的影响最大。 [了解更多](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)。 |
| 推荐<br>(Premium) | 使用[!DNL Adobe AI]根据客户先前的活动和其他客户的活动，自动推荐可能让客户感兴趣的产品或内容。 [了解更多](/help/main/c-recommendations/recommendations.md)。 |

要更深入地了解何时及如何使用每种功能，请参阅 [Target 活动类型](/help/main/c-activities/target-activities-guide.md)。

## 渠道

[!DNL Target]可以在传统数字接触点（如网站、移动网站和移动应用程序）以及接触点（如信息亭、电子邮件、物联网设备、游戏主机和Alexa和Cortana等语音助手）上测试和个性化数字体验。 许多公司都从自己的网站开始。 然而，最近的研究表明，越来越多的人通过移动设备访问品牌，因此优化移动渠道现在至关重要。 理想情况下，访客的体验会在所有接触点之间相互连接，以提供无缝、一致的体验。

| 渠道 | 详细信息 |
|---|---|
| 网站 | [!DNL Target]可以在多页面、单页面应用程序(SPA)和移动网站的页面上运行A/B测试、Multivariate Testing、体验定位、自动分配、自动定位、Automated Personalization和“推荐”活动，以提高访客和客户参与度、提高转化率并增加收入。 |
| 移动 Web | [!DNL Target]可以在移动网站页面上运行与网站上相同的所有活动类型，以便类似地提高访客和客户参与度、提高转化率并增加收入。 |
| 移动设备应用程序 | [!DNL Target]可以根据用户行为和移动上下文测试和个性化移动应用程序体验。 它通过迭代测试、体验定位和AI支持的个性化来提供有吸引力并产生转化的交互。 在移动应用程序上使用[!DNL Target]需要Adobe Mobile Services SDK。 |
| 物联网/各处 | [!DNL Target]提供服务器端实施，以便在电子邮件中和缺乏浏览器或不使用JavaScript代码的接触点上使用在传统网站、移动网站和移动应用程序上使用的相同测试和个性化功能，例如，测试和个性化信息亭、机顶盒、游戏机、语音助手和其他非传统接触点。 |

## 实施

[!DNL Target]可以在许多不同的数字接触点上进行测试和个性化，包括传统的Web和移动接触点，以及缺少浏览器或不使用JavaScript代码的接触点。 在某些情况下，内部或外部策略需要额外级别的控制和安全性，并且出于性能原因，一些进程需要在后端服务器上运行。 为了满足这些不同的用途，[!DNL Target]可以通过不同的方式实现：客户端、服务器端或两者的组合。

### 客户端

通过客户端实施，[!DNL Target]将与某个活动关联的体验直接提供给客户端浏览器。 浏览器将决定要显示的体验，然后显示该体验。 可以使用WYSIWYG编辑器、**[!UICONTROL 可视化体验编辑器]** (VEC)或非可视化界面（**[!UICONTROL 基于表单的体验编辑器]**）创建体验。 [了解更多](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=zh-Hans){target=_blank}。

### 服务器端

在服务器端实现中，客户端设备通过服务器提出体验请求，服务器将该请求发送给[!DNL Target]，[!DNL Target]将响应发送回服务器，服务器决定将哪个体验提供给客户端设备以供其呈现。 体验不需要显示在浏览器中。 它可以通过电子邮件或网亭显示，也可以通过语音助手显示，或者通过某些其他非可视化体验或非基于浏览器的设备显示。 由于服务器位于客户端和[!DNL Target]之间，因此当需要更大的控制和安全性或需要在服务器上运行复杂的后端进程时，这种类型的实施也是非常理想的。 [了解更多](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=zh-Hans){target=_blank}。

### 混合实现

在混合实现中，选择最适合给定用例的方法。 例如，客户端实施可以A/B测试主页上的主页横幅中的选件，而服务器端实施确定要在客户端浏览器上显示的内部搜索结果、要在智能汽车仪表板上显示的体验或要从语音助手发出的语音响应。

## 活动元素

在[!DNL Target]中，可以创建个性化活动、优化活动或优化个性化方法的活动。 每个活动都有几个关键元素：正在测试或个性化的体验或选件，向其交付体验的受众或个人，衡量活动影响的量度，以及以可视化形式显示该影响的报告。

| 元素类型 | 详细信息 |
|---|---|
| 体验 | 一个页面、整个网页、可能形成购买funnel的一组页面或一些其他逻辑序列的页面上的一个选件、图像、文本、按钮、视频，以及这些元素的组合。 它还可以是语音助手的回复、客户服务脚本，甚至是饮料机中提供的独特口味。 在[!DNL Target]活动中测试或个性化体验。 [了解更多](/help/main/c-experiences/experiences.md)。 |
| 产品建议 | 一块内容，其中可能包含图像、文本、HTML、链接、视频、行动号召按钮、语音助手响应或任何其他类型的内容。 产品建议可用于打折、免运费等。 选件可以显示在网页上，也可以在任何客户接触点（例如语音助手或游戏主机）上体验。 在测试选件时，会将其成功程度与其他选件或无选件进行比较来衡量。 [了解更多](/help/main/c-experiences/c-manage-content/manage-content.md)。 |
| 受众 | 具有相同特征的人群，例如都是新访客、回访访客或来自中西部的回访访客。 受众功能可将不同的内容和体验定位到特定的受众，即在适当的时间向适当的人员展示恰当的信息，从而优化数字营销。 如果将访客视为目标受众的一部分，则 [!DNL Target] 根据在活动创建期间定义的标准决定要显示何种体验。 [了解更多](/help/main/c-target/target.md)。 |
| 成功量度 | 在[!DNL Target]活动中确定给定体验或选件成功的关键业务度量。 例如，成功量度可显示新选件是增加每位访客带来的收入还是提示访客将商品添加到购物车。 成功量度可用于发现注册、订购或购买漏斗等方面的问题，还可发现访客或客户参与度方面的问题。 [了解更多](/help/main/c-activities/r-success-metrics/success-metrics.md)。 |
| 报表 | 有关支持基于数据的决策的活动进度和结果的信息。 报表数据可以帮助确定何时结束测试，显示哪个体验或选件已入选，并提供确定后续操作所需的分析或学习。 [了解更多](/help/main/c-reports/reports.md)。 |

## 活动创建工具

[!DNL Target]提供三种设置测试和个性化活动的主要方式：**[!UICONTROL 可视化体验编辑器]** (VEC)、**[!UICONTROL 基于表单的体验编辑器]**&#x200B;和&#x200B;**[!UICONTROL 单页应用程序(SPA)可视化体验编辑器]**。 所有这些方法都通过三个步骤指导活动设置过程：定义体验、选择或定义受众以及选择衡量活动结果的主要和次要成功量度。

| 工具 | 详细信息 |
|---|---|
| **[!UICONTROL 可视化体验编辑器]** (VEC) | WYSIWYG用户界面，用于在站点上下文中创建和测试个性化体验和选件。 [!DNL Target]活动的体验和选件是通过拖放、交换和修改网页（或选件）或移动网页的布局和内容创建的。 [了解更多](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)。 |
| **[!UICONTROL 基于表单的体验编辑器]** | 一个非可视化体验和选件创建界面，当可视化体验编辑器不可用或不实用时，它有助于为A/B测试、体验定位、Automated Personalization和“推荐”活动创建体验。 例如，基于表单的编辑器可以创建体验和选件，以在电子邮件、网亭和语音助手中交付。 [了解更多](/help/main/c-experiences/form-experience-composer.md)。 |
| **[!UICONTROL 单页应用程序(SPA)可视化体验编辑器]** | 使用SPA VEC，营销人员能够以DIY（自己动手）方式创建测试并对SPA上的内容进行个性化，而无需持续依赖开发。 它可用于在常用框架（例如React和Angular）上创建A/B测试和体验定位(XT)活动。 [了解更多](/help/main/c-experiences/spa-visual-experience-composer.md)。 |

## 治理和控制

[!DNL Target]具有管理控制台，可以为适当的人员提供适当的角色以及相关的访问和权限级别。 对于&#x200B;**[!UICONTROL Target Premium]**&#x200B;用户，**[!UICONTROL 企业权限]**&#x200B;提供了更详细的治理和控制。

| 工具 | 详细信息 |
|---|---|
| **[!UICONTROL 企业版 Adobe Admin Console]** | 将用户添加到Adobe Target并从Adobe Admin Console分配权限。 [了解更多](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)。 |
| **[!UICONTROL 企业权限]**<br>（高级） | 正式管理整个企业范围内用户对[!DNL Target]的访问权限的一种方法。 用户将添加到[!DNL Target]，权限根据角色进行分配，工作区根据不同的部门、全球位置、渠道和其他逻辑分组为团队创建。 可以为用户分配“观察者”、“编辑者”、“发布者”或“审批者”角色。 [了解更多](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。 |

## 集成

[!DNL Target] 可与第一方、第二方和第三方系统集成。 通过这些集成，可访问这些系统中提供的用于创建受众以供测试和个性化的访客和客户数据。 作为 [!DNL Adobe Experience Cloud] 的一部分，[!DNL Target] 与 [!DNL Experience Cloud] 解决方案及其核心服务紧密集成。

| 集成 | 详细信息 |
|---|---|
| Adobe Experience Cloud | [!DNL Target] 将多种功能嵌入其他 [!DNL Adobe Experience Cloud] 解决方案以大规模地使体验个性化。 [!DNL Target]可以与[Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md)、[Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md)、[Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md)、[Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM)和[Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM)一起使用。 |
| Target API (Premium) | [!DNL Target]提供了40多种API用于将[!DNL Adobe Target]与第一方、第二方和第三方系统集成。 [了解更多](/help/main/api/api-overview.md)。 |

## 请牢记

在继续使用[第3章之前，以下想法值得考虑：形成您的测试和个性化想法](/help/main/c-intro/target-welcome-kit-3.md)。

### 优化的最佳实践

* **良好的策略：**&#x200B;目标和假设已定义并对齐。 例如，要增加贷款申请提交量，假设是减少申请表中的字段数量可以做到这一点。
* **严谨的方法：**&#x200B;测试从适当的地方开始。 例如，位置需要足够的流量，并且必须影响对业务重要的指标。
* **正确的设置：**&#x200B;活动设置为实现目标。 例如，要提高贷款申请提交量，应锁定有意贷款的人，并衡量“提交”按钮的点击量。
* **深入分析：**&#x200B;测试活动运行到结束，结果已理解。 运行该活动，直至其达到95%至99%的统计置信度。 记录入选体验获得成功的原因，并将学识应用于其他地方。
* **迭代测试：**&#x200B;每个活动都基于以前活动的经验教训。 如果找到入选的策略，请尝试改进它或做出适合它的更改以进一步提高成功量度。

### 可能对结果产生负面影响的意见

* 最高薪人士的意见(HIPPO)、态度和偏见等意见可能会对效率产生负面影响。 例如，CEO 想要缩小搜索框以在每个页面上腾出更多空间。 测试会显示它是否减少了搜索次数。
* 根据意见采取行动听起来像这样：“我不喜欢测试的外观。” “客户根本不会喜欢这种体验。” 虽然直觉很有用，但A/B测试一再证明，直觉并不总是正确的。
* 优化思维方式听起来像这样：“我很高兴看到哪种体验入选。” “我们是否有足够的选项可供测试？”

### 也可能对结果产生负面影响的假设

* 从众心理等假设（“我们的竞争对手就是这么做的”）可能会对有效性产生负面影响。 例如，所有竞争对手都使用带有旋转图像的英雄横幅，因此我们也应该这样做。
* 假设某件事正常或不正常的原因，或者假设某件事不需要测试，具有相同的效果。 例如，默认情况下，酒店房间始终按从最高价到最低价的顺序列出。
* 根据假设采取行动听起来像这样：“我们不需要对此进行测试，我们已经检查了分析。” 故事可能比Analytics揭示的更多。
* 优化思维方式听起来像这样：“我们测试所有内容。”

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
