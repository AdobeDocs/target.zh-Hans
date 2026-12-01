---
keywords: SPA VEC;React;Angular;react.js;SPA 可视化体验编辑器;SPA 体验编辑器选项;单页应用程序;single-page-app;SPA;移动设备体验选项;Target 视图
description: 了解如何在Adobe [!DNL Target]中使用SPA VEC以DIY（自己动手）方式创建测试并对SPA上的内容进行个性化，而无需持续依赖开发。
title: SPA可视化体验编辑器入门
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# SPA可视化体验编辑器入门 {#spa-vec}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用[!DNL Adobe Target] **[!UICONTROL 可视化体验编辑器]** (VEC)在单页应用程序上创建A/B测试和体验定位活动。

>[!ENDSHADEBOX]

**[!UICONTROL 可视化体验编辑器]** (VEC)通过全局mbox [!DNL Adobe Target]，为营销人员提供了一种在传统多页面应用程序上创建活动并个性化体验的DIY方式。 此方法依赖于在页面加载时或通过后续服务器调用检索选件，这会导致延迟，如下图所示。 对于单页应用程序(SPA)，这种滞后会降低用户体验和应用程序性能。

![传统生命周期与 SPA 生命周期](/help/main/c-experiences/assets/trad-vs-spa.png)

借助适用于SPA的VEC，营销人员能够在SPA上创建测试并对内容进行个性化，而无需持续依赖开发。 它可用于在常用框架（如React和Angular）上创建[A/B测试](/help/main/c-activities/t-test-ab/test-ab.md)和[体验定位](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活动。

## 视图和单页应用程序 {#spa-views}

SPA VEC依赖于称为“视图”的概念：视觉元素的逻辑组合，这些元素共同构成了SPA体验。 SPA被视为根据用户交互通过视图（而不是URL）进行过渡。 “视图”可以表示整个站点或站点内的一组可视化元素。

下表列出了在React中实施的假定电子商务网站的示例视图。 这些链接会在新的浏览器选项卡中打开演示站点。

<table>
<thead><tr><th>页面</th><th>视图包含的内容</th><th>视图名称</th><th>示例</th></tr></thead>
<tbody>
<tr><td>Home站点</td><td>整个主页网站，其中包括展示复活节促销活动和最新产品的主页横幅。</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="主页屏幕截图" width="600"></td></tr>
<tr><td>产品网站</td><td>整个产品页面，或该页面上显示的四个产品（当它们分组为视图时）。</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="产品网站屏幕截图" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="将四个产品分组为视图的产品站点屏幕截图" width="600"></td></tr>
<tr><td>单击<strong>加载更多</strong>后的产品网站</td><td>仅第二行产品。 URL不会更改。</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="包含第二行产品的产品网站屏幕截图" width="600"></td></tr>
<tr><td>结账</td><td>投放选项（普通投放或快递）。</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="结帐屏幕截图" width="600"></td></tr>
<tr><td>已选择<strong>普通投放</strong>结帐</td><td>每个投放偏好设置有一个视图，可根据选择对内容进行个性化。</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="已选择“Normal Delivery”（普通递送）并结帐屏幕截图" width="600"></td></tr>
<tr><td>已选择<strong>快递</strong>结帐</td><td>每个投放偏好设置有一个视图，可根据选择对内容进行个性化。</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="已选择“Express Delivery”（快递）结帐屏幕快照" width="600"></td></tr>
</tbody>
</table>

通过这些视图，营销人员可以运行A/B测试，以了解与将两个交付选项的按钮保持为蓝色相比，在选择&#x200B;**[!UICONTROL Express Delivery]**&#x200B;后将按钮的颜色从蓝色更改为红色是否增加转化率。

## 设置和使用SPA VEC {#spa-vec-workflow}

在SPA上使用VEC涉及一次性开发人员设置，随后是营销人员创建活动。 以下页面介绍了开发人员设置和高级方案，下一部分介绍了如何创建活动：

* [为SPA VEC实施视图](/help/main/c-experiences/spa-implement-views.md)：安装at.js 2.x并为每个视图调用`triggerView()`。
* [SPA VEC的高级主题](/help/main/c-experiences/spa-advanced-topics.md)：使用最新的配置文件数据检索视图，使用Analytics for Target (A4T)并配置页面交付设置。

## 在VEC中创建活动 {#create-spa-activities}

在SPA上实施`adobe.target.triggerView()`并将视图名称作为参数传递时（请参阅[为SPA VEC实施视图](/help/main/c-experiences/spa-implement-views.md)），VEC将检测这些视图，并且用户可以为其A/B或XT活动创建操作和修改。

>[!NOTE]
>
>用于SPA的VEC与在常规网页上使用的VEC相同。 在打开实现`triggerView()`的SPA时，可以使用其他功能。

对[修改](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)面板和操作进行了两项改进，使得VEC可以处理SPA。

* **修改面板：**&#x200B;**[!UICONTROL 修改]**&#x200B;面板捕获为视图创建的操作，并将视图的所有操作分组到该视图下。
* **操作：**&#x200B;单击某个操作将突出显示操作应用于的网站的元素。 在视图下创建的每个操作都有一个菜单，该菜单以&#x200B;**[!UICONTROL 更多]** (**...**)打开 按钮，其选项如下面的屏幕截图所示。

![“修改”面板](/help/main/c-experiences/assets/modifications.png)

| 选项 | 描述 |
| --- | --- |
| 信息 | 显示操作的详细信息。 |
| 编辑 | 直接编辑操作的属性。 |
| 应用于更多视图 | 将操作应用于&#x200B;**[!UICONTROL 修改]**&#x200B;面板中存在的一个或多个视图，或应用于VEC中已浏览和导航到的一个或多个视图。 此操作不需要存在于&#x200B;**[!UICONTROL 修改]**&#x200B;面板中。<br>**注意**：此操作后，使用&#x200B;**[!UICONTROL 浏览]**&#x200B;导航到VEC中的视图，以检查操作是否有效。 当操作无法应用于视图时，会显示错误。 |
| 删除修改 | 删除操作。 |

>[!NOTE]
>
>可以在页面加载到VEC之前或甚至页面加载失败时执行许多操作。 在站点加载之前无法编辑的操作将在界面中禁用。

有关更高级的方案，请参阅[SPA VEC的高级主题](/help/main/c-experiences/spa-advanced-topics.md)。

## 受支持的活动

| 活动类型 | 受支持? |
| --- | --- |
| [A/B 测试](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |
| 在A/B测试和体验定位(XT)活动中，将[推荐作为选件](/help/main/c-recommendations/recommendations-as-an-offer.md)<br> | 是 |
| [自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 |
| [体验定位](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |
| [多变量测试](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 否 |
| [Auto-Target（自动定位）](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 否 |
| [自动个性化](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 否 |
| [推荐](/help/main/c-recommendations/recommendations.md) | 否 |

SPA VEC不支持自动定位，但自动定位A/B活动仍可以在安装了at.js 2.x且实施了`triggerView()`的网站上运行。

## 受支持的集成

| 集成 | 受支持? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | 是 |
| [Experience Cloud 受众](/help/main/c-integrating-target-with-mac/mmp.md) | 是 |
| [客户属性](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=zh-Hans){target=_blank} | 是 |
| [AEM 体验片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | 是 |

## 受支持的功能 {#supported-features}

| 功能 | 受支持? |
| --- | --- |
| [工作区和属性](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | 是 |
| [QA 链接](/help/main/c-activities/c-activity-qa/activity-qa.md) | 是 |
| [基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md) | 否 |
| [自定义代码](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | 是 |
| [VEC 选项](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | 所有 |
| [点击跟踪](/help/main/c-activities/r-success-metrics/click-tracking.md) | 是 |
| [多活动交付](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | 是 |

## 培训视频：在 Adobe Target 中使用 SPA VEC

>[!VIDEO](https://video.tv.adobe.com/v/34758?captions=chi_hans)

有关详细信息，请参阅[在Adobe Target中使用Visual Experience Composer for Single Page Application (SPA VEC)](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html)。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
