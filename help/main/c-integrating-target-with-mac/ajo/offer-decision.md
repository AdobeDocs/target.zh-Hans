---
keywords: 可视化体验编辑器选项；体验编辑器选项；体验选项；优惠决策；offer decisioning；ajo；journey optimizer
description: 了解如何将在[!DNL Adobe Journey Optimizer]中创建的优惠决策添加到活动中。
title: 使用产品建议决策
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="旧版" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# 使用产品建议决策 {#offer-decision}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将在[!DNL Adobe Journey Optimizer]中创建的优惠决策添加到[!DNL Target]活动，包括要求、示例用例和限制。

>[!ENDSHADEBOX]

包含[!DNL Adobe Journey Optimizer]优惠决策的[!DNL Adobe Target]可确定下一个最佳优惠，并将其发送给Web和移动设备上的访客。

可以使用&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)或&#x200B;**[!UICONTROL 基于表单的编辑器]**，将在[!DNL Adobe Journey Optimizer]中创建的优惠决策添加到[!DNL Target]活动（手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;或&#x200B;**[!UICONTROL 体验定位]**），以便在由[!DNL Target]提供支持的入站渠道上测试并向访客提供个性化优惠。

有关[!DNL Adobe Journey Optimizer]和优惠决策的详细信息，请参阅[Journey Optimizer入门](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=zh-Hans)和[关于决策管理](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=zh-Hans)。

## 要求 {#requirements}

以下要求适用于[!DNL Target]中优惠决策的使用。

| 要求 | 详细信息 |
|---|---|
| 实施 | 使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hans){target=_blank}实现的[!DNL Adobe Target Standard]或[!DNL Adobe Target Premium]。 当使用at.js或其他[!DNL Target] SDK实施[!DNL Target]时，该功能不可用。 |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning)或[!DNL Adobe Experience Platform]和&#x200B;**[!UICONTROL Offer Decisioning]**&#x200B;应用程序服务加载项。 |
| 活动类型 | [!DNL Target]/[!DNL Adobe Journey Optimizer]集成仅支持[手动&#x200B;**[!UICONTROL A/B测试]**](/help/main/c-activities/t-test-ab/test-ab.md#types)和[**[!UICONTROL 体验定位]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活动。 此功能不适用于其他活动类型。 |

## 示例用例 {#sample-use-cases}

以下示例显示如何使用[!DNL Target]/[!DNL Adobe Journey Optimizer]集成在[!DNL Target]活动中提供优惠决策。

### 体育促销

体育联盟营销人员希望个性化主页（桌面和移动网站上）的内容。 基于多维度对内容进行个性化，并呈现对商店相关特许经营商品的优惠。 这些维度包括：

* 访客最喜爱的团队
* 最近的运动员或运动员活动（例如，团队移动、合同更新或受伤）

例如，个性化体验针对以下每个地区提供：多特蒙德、法兰克福和博胡姆，以及这些团队的隐式和显式粉丝用户。 作为量度，营销人员会查看商品网站的访问次数和点击次数。

营销人员设计默认体验和个性化体验（包括优惠决策，其中针对每个地区和团队提供优惠）之间的&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动（50/50拆分）。 此活动确定个性化体验相对于控制的转化和提升。

### 游戏流平台

游戏组织的营销人员希望向来自德国、法国、墨西哥和巴西等不同地区的桌面和移动设备用户提供游戏流平台的个性化优惠。 当访客从其中一个地理位置访问桌面或移动网站时，以本地语言提供游戏流优惠，并以本地货币提供相应的价格。

在[!DNL Adobe Journey Optimizer]中，可以为每个目标地理位置创建个性化的主页主页主页优惠，以及带有默认主页主页主页的备用优惠。 然后，可以创建包含这些优惠及其资格规则的优惠决策。 然后，在[!DNL Target]中，可以创建[!DNL Experience Targeting] (XT)活动，并且可以将优惠决策插入到桌面或移动设备网站中，以便为访客提供个性化体验。

## 创建使用优惠决策的体验 {#create-experience}

要测试和提供个性化优惠，请将优惠决策添加到[!DNL Target]活动的体验。

1. 在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中编辑或创建手动&#x200B;**[!UICONTROL A/B测试]**&#x200B;或&#x200B;**[!UICONTROL 体验定位]** (XT)活动时，单击页面元素以显示[选项菜单](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。

   可视化体验编辑器中的![选项菜单](assets/options-menu1.png)

   >[!NOTE]
   >
   >还可以在基于表单的[**[!UICONTROL 体验编辑器]**](/help/main/c-experiences/form-experience-composer.md)中创建使用&#x200B;**[!UICONTROL 优惠决策]**&#x200B;的体验。

1. 单击&#x200B;**[!UICONTROL 替换内容]**，然后单击&#x200B;**[!UICONTROL 优惠决策]**。

   仅编辑或创建[手动&#x200B;**[!UICONTROL A/B测试]**](/help/main/c-activities/t-test-ab/test-ab.md#types)或[**[!UICONTROL 体验定位]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活动时，**[!UICONTROL &#x200B;优惠决策&#x200B;]**&#x200B;选项可用。 此选项不适用于其他活动类型。 菜单中的可用选项因所选元素而异。

   可视化体验编辑器中的![选项菜单](assets/options-menu.png)

1. 在VEC右侧的&#x200B;**[!UICONTROL 添加优惠决策]**&#x200B;边栏中，选择所需的沙盒，然后单击&#x200B;**[!UICONTROL Select优惠决策]**。

   [!DNL Adobe Experience Platform]中的[沙盒](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=zh-Hans){target=_blank}将实例分区到虚拟环境中。 例如，可以存在生产环境和暂存环境。 [!DNL Adobe Journey Optimizer]中的[版面](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=zh-Hans){target=_blank}有助于确保在正确的位置显示正确的选件内容。

   ![添加优惠决策对话框中的沙盒和投放位置下拉列表](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Select所需的优惠版面和优惠决策，然后单击&#x200B;**[!UICONTROL 添加]**。

   ![Select优惠决策对话框](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. 网站显示在VEC中，其中新创建的优惠决策显示在&#x200B;**[!UICONTROL 修改]**&#x200B;边栏中。 可以单击&#x200B;**[!UICONTROL 优惠决策]**&#x200B;边栏底部的&#x200B;**[!UICONTROL 优惠预览]**&#x200B;下的优惠来检查优惠决策。

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![优惠预览](assets/offer-preview2.png)

1. 通过完成三步引导式工作流的&#x200B;**[!UICONTROL 定位]**&#x200B;和&#x200B;**[!UICONTROL 目标和设置]**&#x200B;步骤来完成创建活动。

   >[!IMPORTANT]
   >
   >要确保[!DNL Target]活动是个性化的，请确保当前活动的开始和结束日期与[!DNL Adobe Journey Optimizer]中优惠决策的开始和结束日期一致。 如果[!DNL Target]开始和结束日期在优惠决策的日期范围之外，则会向访客显示默认[!DNL Target]内容。

## 注释和限制 {#limitations}

处理优惠决策时，请考虑以下信息：

* 在活动中使用优惠决策时，无法使用[[!UICONTROL Analytics作为报表源]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)。 如果在活动中使用优惠决策，则在活动设置期间选择&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上的[!DNL Target]作为报表源。
* 包含文本/html内容类型的选件不支持deliveryURL内容交付。 仅通过[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)支持deliveryURL，客户端负责显式获取和撰写内容。
* [!DNL Target]报告不提供优惠决策级别的报告。
* 将包含优惠决策的[!DNL Target]体验的[QA链接](/help/main/c-activities/c-activity-qa/activity-qa.md)可视化，将影响这些优惠决策在[!DNL Adobe Journey Optimizer]中设置的频率上限。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
