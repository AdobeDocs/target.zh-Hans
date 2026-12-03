---
keywords: 发行说明；新功能；版本；更新；更新；版本；增强；增强；修复；错误修复；更新；当前更新
description: 了解 [!DNL Adobe Target] 当前版本中包括的新功能、增强和修复，包括 SDK、API 和 JavaScript 库。
landing-page-description: 了解 [!DNL Adobe Target] 当前版本中包括的新功能、增强和修复。
short-description: 了解 [!DNL Target] 当前版本中包括的新功能、增强和修复。
title: 当前版本中包括什么功能？
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: af21c863c43314dab2c3c7f03e72b5c28d2f017d
workflow-type: tm+mt
source-wordcount: '835'
ht-degree: 20%
---
# [!DNL Target]发行说明（当前版本）

浏览[!DNL Adobe Target]中的最新功能、增强功能和修复。 这些发行说明还涵盖了[!DNL Target] API、SDK、[!DNL Adobe Experience Platform Web SDK]、at.js和其他平台组件（如果适用）的更新。

问题编号（如TGT-12345）供[!DNL Adobe]内部使用。

## [!DNL Target Standard/Premium] 26.12.1（2026年12月10日）

<table>
<thead>
<tr>
<th><strong>已将同事菜单添加到受众和选件库</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>如果您的组织有权访问[!DNL Coworker]，则<strong>受众</strong>库中的每个受众以及<strong>选件</strong>库中的每个代码选件现在都有一个<strong>咨询同事</strong>菜单。 选择一个问题以打开带有所选受众或选件相关提示的[!DNL Coworker]，或选择最后一个项目以开始与受众或选件聊天作为上下文。</p>
<ul>
<li>对于在[!DNL Target]中创建的受众，菜单可帮助您解释受众的规则，创建改进的副本，查找重复或重叠的受众，以及检查受众的使用位置。 有关详细信息，请参阅<a href="../c-target/c-audiences/audiences.md#coworker">使用受众列表中的同事</a>。</li>
<li>对于代码选件，菜单可帮助您检查选件是否有错误，编写A/B测试变体，为受众个性化选件，将选件复制到另一个工作区，以及检查选件的使用位置。 有关详细信息，请参阅<a href="../c-experiences/c-manage-content/assets-working.md#coworker">使用代码选件库中的辅助进程</a>。</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>问题参考：TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1（2026年11月12日）

<table>
<thead>
<tr>
<th><strong>已添加到活动列表的同事入口点</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>如果您的组织有权访问[!DNL Coworker]，则<strong>活动</strong>列表现在包含每个活动的<strong>查看我的实时测试</strong>按钮和<strong>咨询同事</strong>菜单。 使用这些按钮可让[!DNL Coworker]查看您的实时活动或回答有关特定活动的问题。</p>
<p>有关详细信息，请参阅<a href="../c-activities/activities.md#coworker">活动列表</a>。</p>
<p>问题参考：TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2（2026年10月15日）

<table>
<thead>
<tr>
<th><strong>Adobe Target中增加了Safari支持</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] [!DNL Safari]浏览器现在支持。 请注意，[!DNL Safari]不支持可视化体验编辑器和[!DNL Enhanced Experience Composer]。 因此，[!DNL VEC]中现在会显示一个叠加，以通知用户必须切换到[!DNL Chrome]才能使用编辑器。</p>
<p>有关详细信息，请参阅<a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">浏览器要求</a>。</p>
<p>问题参考：TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| 面积 | 更改 | 问题 |
|---|---|---|
| [!UICONTROL 活动] | **活动概述中显示的目标设置不正确**<br>&#x200B;修复了活动的&#x200B;**[!UICONTROL 概述]**&#x200B;页面中显示的目标设置不正确的问题。 例如，`https://`已添加到页面URL，并且未显示&#x200B;**[!UICONTROL URL包含]**&#x200B;条件，即使实际目标配置正确也是如此。 | TGT-56326 |
| [!UICONTROL 推荐] | **在实时活动中更新促销后显示的备用推荐**<br>&#x200B;修复了在实时[!DNL Recommendations]活动中编辑促销导致[!DNL Target]创建新促销和推荐单位的问题，即使其定义未发生任何更改也是如此。 | TGT-56369 |
| [!UICONTROL 报表] | **两周后删除报表预设**<br>&#x200B;修复了用户为活动保存的报表预设在大约两周后自动删除的问题。 | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1（2026年10月13日）

| 面积 | 更改 | 问题 |
|---|---|---|
| [!UICONTROL 目标分析] | **A4T报告失败并出现“出现错误”错误**<br>&#x200B;修复了使用新添加的报告包的[!DNL A4T]活动在[!DNL Target]报告中显示“出现错误”而不是结果的问题。 单击Analytics中的&#x200B;**[!UICONTROL 查看]**&#x200B;也会显示“不兼容的报表包”消息，其中缺少[!DNL Analytics for Target]分类信息。 | TGT-56389 |
| [!UICONTROL 可视化体验编辑器] (VEC) | **显示原始HTML而不是通过mbox交付的[!DNL Experience Fragments]的选件名称**<br>&#x200B;修复了通过mbox交付[!DNL Experience Fragment]时，**[!UICONTROL 修改]**&#x200B;面板显示原始HTML/代码而不是选件名称的问题。 | TGT-56241 |

## 您需要了解的时间性更新 {#time-sensitive}

>[!IMPORTANT]
>
>对于与[!DNL Adobe Target]和您的实施相关的时效性更新，[!DNL Adobe]通过[!UICONTROL Experience League]提供详细的发行说明和文档。 查看与您的实施相关的以下主要亮点。

### [!DNL Target] UI版本切换弃用

有关详细信息，请参阅[[!DNL Target] UI更新常见问题解答](/help/main/c-intro/updated-ui-faq.md)。

## 其他资源

| 资源 | 详细信息 |
|---|---|
| [发行说明：Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=zh-Hans) | 有关 Platform Web SDK 各个版本中的更改的详细信息。 |
| [at.js 版本详细信息](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} | 有关 [!DNL Adobe Target] at.js JavaScript 库每个版本中的更改的详细信息。 |
| [文档更改](/help/main/r-release-notes/doc-change.md) | 这些发行说明中未包含有关本指南更新的详细信息。 |
| [以前版本的发行说明](/help/main/r-release-notes/release-notes-for-previous-releases.md) | 有关Target Standard和Target Premium早期版本中的新增功能和增强功能的信息。 |
| [Adobe Experience Cloud发行说明](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=zh-Hans){target=_blank} | Adobe Experience Cloud解决方案的最新发行说明。 |

## 预发行信息 {#section_5D588F0415A2435B851A4D0113ACA3A0}

您可以通过以下资源了解下一个[!DNL Target]版本即将包含的功能。

| 资源 | 详细信息 |
|---|---|
| [Adobe 优先产品更新](https://www.adobe.com/cn/subscription/priority-product-update.html){target=_blank} | 提前收到有关 [!DNL Target] 和其他 [!DNL Adobe Experience Cloud] 解决方案的即将发行产品增强功能的通知。 |
| [Target 发行说明 - 预发行版本](/help/main/r-release-notes/target-release-notes.md){target=_blank} | 有关当月[!DNL Target]版本的信息，包括预发行信息。 |
