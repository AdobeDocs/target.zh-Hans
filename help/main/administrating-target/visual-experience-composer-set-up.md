---
keywords: 可视化体验编辑器；vec；默认url；增强型体验编辑器；eec；混合内容；体验快照；移动设备视区；css；css选择器
description: 了解如何通过指定其常规设置、移动设备视区配置和CSS选择器来配置Adobe [!DNL Target]可视化体验编辑器(VEC)。
title: 配置可视化体验编辑器(VEC)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '751'
ht-degree: 9%
---
# 配置可视化体验编辑器(VEC) {#vec-set-up}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;的全帐户默认值：常规设置、移动设备视区和CSS选择器。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 管理]**&#x200B;下的&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;选项卡设置[!DNL Adobe Target] **[!UICONTROL 可视化体验编辑器]** (VEC)的全帐户默认值。 每当作者在VEC中构建或预览体验时，这些设置都会应用。

要打开配置页面，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 可视化体验编辑器]**。

>[!NOTE]
>
>此页面上的设置适用于整个[!DNL Target]帐户。

## 一般设置 {#general-settings}

在&#x200B;**[!UICONTROL 常规设置]**&#x200B;部分中，配置打开VEC时使用的默认值。

![常规设置部分](/help/main/administrating-target/assets/general-settings.png)

以下设置可供使用：

* **默认URL：**&#x200B;每当为新活动设置体验时，**[!UICONTROL 可视化体验编辑器]**&#x200B;将打开默认页面，如主页。 如果未设置默认URL，则在创建每个活动时必须为其输入一个URL。
* **启用增强型体验编辑器：**&#x200B;允许在禁止iFrame嵌套的网站和具有混合内容的网站上进行编辑。 某些网站可能与增强型版本不兼容。 取消选择此选项以还原到原始&#x200B;**[!UICONTROL 可视化体验编辑器]**。 所做的这一选择不会对网站上的活动交付造成任何影响。 [!DNL Safari]不支持&#x200B;**[!UICONTROL 增强型体验编辑器]**。 有关更多信息，请参阅[可视化体验编辑器故障诊断](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)。 还可以在活动级别启用&#x200B;**[!UICONTROL 增强型体验编辑器]**。 请参阅[了解如何在活动级别](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)启用增强型体验编辑器。
* 使用&#x200B;**[!UICONTROL 增强型体验编辑器]** (EEC)打开网站时，**加载混合内容：**&#x200B;启用混合内容。 启用此选项可避免通过[!DNL Target]代理服务器加载静态资源所产生的额外开销。 例如，在以下情况下，此选项非常有用：
  * 启用EEC后，站点的内容安全策略(CSP)标头允许加载混合内容而不使用代理服务器。
  * 由于JavaScript、图像等通过代理加载的时间较长，因此HTTP网站在EEC中的加载时间增加。
* **在活动流程图中生成体验快照：**&#x200B;在活动工作流图中生成体验的缩略图。 但对于某些用户而言，禁用体验快照可能会提高性能。

## 移动视区配置 {#mobile-viewport-configuration}

>[!NOTE]
>
>**[!UICONTROL 移动设备视区配置]**&#x200B;设置是[Target Premium](/help/main/c-intro/intro.md#premium)功能。

添加要在预览体验时使用的设备。 每个设备都有一个关联的受众。

![移动设备视区配置部分](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

使用以下步骤可添加移动设备视区：

1. 单击&#x200B;**[!UICONTROL 添加]**。
1. 为移动设备视区指定描述性名称，指定宽度和高度，然后选择所需的操作系统。
1. 单击&#x200B;**[!UICONTROL 保存]**。

有关预览和受众的详细信息，请参阅[了解如何将移动视区用于响应式体验](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md)。

## CSS选择器 {#css}

指定 [!DNL Target] 生成 CSS 选择器的方式。

![CSS选择器部分](/help/main/administrating-target/assets/css-selectors.png)

这些选项有助于[!DNL Target]了解站点的结构，以便为内容交付生成更好的CSS选择器。 默认情况下，[!DNL Target] 会根据页面上的元素 ID 生成选择器。 如果网站使用的ID很少，或在同一页面上重复的ID，则使用类可能是一个更好的选择。

可以选择以下一个或两个选项：

* **使用元素ID：**&#x200B;如果同一ID用于多个元素，或者元素ID在页面加载时可能发生更改，请取消选择此选项。
* **使用元素类：**&#x200B;默认情况下，[!DNL Target]仅使用元素ID。 但是，如果该页面设计为使用类来标识元素（如使用[!DNL Adobe Experience Manager]构建的页面），则还应选择&#x200B;**[!UICONTROL 使用元素类]**。 通常，使用ID时选择器的准确性最高，使用类时最低，两种选项均未选择时最低。 在VEC中测试页面以确认选择器正确无误。

  可以通过单击&#x200B;**[!UICONTROL 设置]**&#x200B;齿轮图标并选择&#x200B;**[!UICONTROL CSS选择器]**&#x200B;为每个活动覆盖设置，当同一帐户中的网站配置不同时，此设置很有用。 每个活动的覆盖在&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;或&#x200B;**[!UICONTROL Multivariate Testing]**&#x200B;活动中不可用。 有关选择器的行为和疑难解答，请参阅可视化体验编辑器中使用的[元素选择器](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md)。

## 培训视频 {#training-video}

+++ 帐户首选项(7:33)

[!DNL Target] **[!UICONTROL 管理]**&#x200B;菜单UI（以前称为&#x200B;**[!UICONTROL 安装程序]**）已重新设计，以提供更好的性能、缩短发布新功能时所需的维护时间并改善整个产品的用户体验。 以下视频中的信息通常正确，但各个选项所处的位置可能略有不同。 更新后的视频很快就会发布。

此视频介绍[!DNL Target Standard]中可用的帐户设置。

>[!VIDEO](https://video.tv.adobe.com/v/3507633?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}
