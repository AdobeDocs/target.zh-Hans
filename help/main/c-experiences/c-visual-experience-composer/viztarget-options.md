---
keywords: 可视化体验编辑器选项；体验编辑器选项；体验选项；编辑文本；编辑html；编辑文本/html；编辑背景颜色；背景颜色；插入元素；编辑链接；链接；可视化体验编辑器链接；编辑css类；css类；交换选件；选件交换；交换图像；图像交换；移除项；项移除；隐藏项；项隐藏；重新排列；移动元素；元素移动；调整元素大小；元素大小；扩展选择；导航到此链接；链接导航；链接；链接；撤消；重做；撤消/重做；自定义事件；Web组件；选件决策；选件决策
description: 浏览[!DNL Adobe Target] [!UICONTROL 可视化体验编辑器] (VEC)中可用的选项。
title: 可视化体验编辑器选项
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL 可视化体验编辑器]选项 {#vec-options}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解更新的[!DNL Adobe Target]可视化体验编辑器&#x200B;**(VEC)的选项：边栏、**&#x200B;[!UICONTROL &#x200B;设计&#x200B;]&#x200B;**画布、图像、文本和HTML的编辑选项以及DOM路径。**

>[!ENDSHADEBOX]

更新的&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)已在[!DNL Adobe Target Standard/Premium] 25.2.1版本中引入。 本页介绍其界面及其提供的选项。

>[!TIP]
>
>要了解更新的VEC与旧版VEC有何不同，请参阅[可视化体验编辑器更改](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)。

>[!IMPORTANT]
>
>更新的&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;需要[!DNL Adobe Experience Cloud] [[!UICONTROL 可视化编辑帮助程序]扩展](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)，该扩展可在[!DNL Chrome Web Store]上使用。

创建或编辑活动后，VEC将打开。

![可视化体验编辑器 (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## VEC UI概述

以下部分介绍了&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动的更新VEC的选项。 可用选项因活动类型而异。

### [!UICONTROL 体验]边栏

VEC左侧的&#x200B;**[!UICONTROL 体验]**&#x200B;边栏管理该活动的体验：它查看、创建、重命名和删除这些体验。

![体验边栏](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

**[!UICONTROL 体验]**&#x200B;边栏中提供了以下选项：

* **查看体验**：单击该体验以将其显示在&#x200B;**[!UICONTROL 设计]**&#x200B;画布中。
* **添加体验**：单击&#x200B;**[!UICONTROL 添加]**&#x200B;图标（![添加图标](/help/main/assets/icons/Add.svg)）以创建体验，然后根据需要对其进行配置。
* **重命名体验**：单击&#x200B;**[!UICONTROL 重命名]**&#x200B;图标（![重命名图标](/help/main/assets/icons/Rename.svg)）以显示&#x200B;**[!UICONTROL 重命名体验]**&#x200B;对话框。 指定新名称，然后单击&#x200B;**[!UICONTROL 保存]**。
* **复制、删除或重定向体验**：单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmall.svg)），然后选择&#x200B;**[!UICONTROL 复制]**、**[!UICONTROL 删除]**&#x200B;或&#x200B;**[!UICONTROL 重定向到URL]**。

### 活动设置/配置 {#settings}

单击&#x200B;**[!UICONTROL 设计]**&#x200B;画布顶部的&#x200B;**[!UICONTROL 配置]**&#x200B;图标（![配置图标](/help/main/assets/icons/Setting.svg)）以显示活动属性菜单。

![活动配置选项](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

以下选项可供选择：

* **[!UICONTROL 属性]**：将属性分配给活动或从活动中移除属性。 **[!UICONTROL 属性]**&#x200B;是[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)功能。 有关更多信息，请参阅[企业用户权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。
* **[!UICONTROL 页面交付]**：在网站的类似页面上交付相同的体验。 此选项适用于共享模板或类似元素的页面，用于测试类似结构化页面元素中或整个域中的变体。 有关详细信息，请参阅[在相似页面上包含相同体验](/help/main/c-experiences/c-visual-experience-composer/temtest.md)。
* **[!UICONTROL 站点首选项]**：配置站点首选项以指定[!DNL Target]生成CSS选择器的方式。 有关详细信息，请参阅[配置[!UICONTROL 可视化体验编辑器]](/help/main/administrating-target/visual-experience-composer-set-up.md)中的&#x200B;_CSS选择器_。
* **添加其他页面**：将页面添加到活动以创建多页面活动，该活动包含多个页面的故事，每个页面都具有特定的设计。 有关详细信息，请参阅[多页面活动](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)。
* **单个受众**：对该活动使用单个受众。
* **多个受众**：为活动分配多个受众。 单击“添加受众”图标（![添加图标](/help/main/assets/icons/Add.svg)），然后从列表中选择一个或多个受众。 受众也可以是从&#x200B;**[!UICONTROL 添加受众]**&#x200B;对话框中[组合的](/help/main/c-target/combining-multiple-audiences.md)或[创建的](/help/main/c-target/c-audiences/create-audience.md)。

### [!UICONTROL 设计]/[!UICONTROL 浏览]模式

使用&#x200B;**[!UICONTROL 设计]**&#x200B;画布顶部的&#x200B;**[!UICONTROL 设计]**/**[!UICONTROL 浏览]**&#x200B;切换可在设计模式和浏览模式之间切换。

![设计和浏览切换](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

**[!UICONTROL 浏览]**&#x200B;模式浏览网站，以选取要更新的视图或页面。 **[!UICONTROL 设计]**&#x200B;模式添加或编辑更改。

### [!UICONTROL 撤消]/[!UICONTROL 重做]

单击&#x200B;**[!UICONTROL 撤消]**&#x200B;图标（![撤消图标](/help/main/assets/icons/Undo.svg)）以撤消更改。

VEC中的![撤消图标](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

要重做操作，请展开&#x200B;**[!UICONTROL 撤消]**/**[!UICONTROL 重做]**&#x200B;按钮组，然后选择&#x200B;**[!UICONTROL 重做]**。

### [!UICONTROL 组件]边栏 {#components}

**[!UICONTROL 组件]**&#x200B;边栏将组件插入到网页中。 可以根据需要编辑插入的组件。

![组件边栏](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>在此区域中显示&#x200B;**[!UICONTROL 修改]**&#x200B;边栏而非&#x200B;**[!UICONTROL 组件]**&#x200B;边栏时，请单击&#x200B;**[!UICONTROL 显示组件]**&#x200B;图标（![显示组件图标](/help/main/assets/icons/Add.svg)）。 **[!UICONTROL 显示组件]**&#x200B;图标和&#x200B;**[!UICONTROL 显示修改]**&#x200B;图标（![显示修改边栏](/help/main/assets/icons/History.svg)）用作切换来显示相应的选项。
>
>要折叠&#x200B;**[!UICONTROL 组件]**&#x200B;边栏并放大&#x200B;**[!UICONTROL 设计]**&#x200B;画布，请在边栏打开时单击&#x200B;**[!UICONTROL 显示组件]**&#x200B;图标（![显示组件图标](/help/main/assets/icons/Add.svg)）。

要向体验添加新组件，请执行以下操作：

1. 单击要添加的组件以将其加亮。

   可用的组件将分组为逻辑容器：

   * **[!UICONTROL 基本]**
     * **[!UICONTROL 分隔线]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL 图像]**
   * **[!UICONTROL 文本]**
     * **[!UICONTROL 标题]**
     * **[!UICONTROL 段落]**
     * **[!UICONTROL 链接]**
   * **[!UICONTROL 动态]**
     * [[!UICONTROL 推荐]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL 体验片段]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL HTML选件]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. 将组件拖动到&#x200B;**[!UICONTROL 设计]**&#x200B;画布中的现有页面元素上。
1. 选择替换所选元素，或者将组件插入其之前或之后。

### [!UICONTROL 修改]边栏

要打开&#x200B;**[!UICONTROL 修改]**&#x200B;边栏，请单击&#x200B;**[!UICONTROL 组件]**&#x200B;边栏中的&#x200B;**[!UICONTROL 显示修改]**&#x200B;图标（![显示修改边栏](/help/main/assets/icons/History.svg)）。

![修改边栏](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>**[!UICONTROL 显示组件]**&#x200B;图标（![显示组件图标](/help/main/assets/icons/Add.svg)）和&#x200B;**[!UICONTROL 显示修改]**&#x200B;图标（![显示修改边栏](/help/main/assets/icons/History.svg)）用作切换以显示相应的选项。
>
>若要折叠&#x200B;**[!UICONTROL 修改]**&#x200B;边栏并放大&#x200B;**[!UICONTROL 设计]**&#x200B;画布，请在边栏打开时单击&#x200B;**[!UICONTROL 显示修改]**&#x200B;图标。

**[!UICONTROL 修改]**&#x200B;边栏显示&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中对页面所做的所有更改，并允许进行其他更改，例如CSS选择器、Mbox和自定义代码。

单击边栏标题中的&#x200B;**[!UICONTROL 更多选项]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmall.svg)）以添加修改、删除所有修改或删除所有无效修改。 单击&#x200B;**[!UICONTROL Select]**&#x200B;以执行批量操作： **[!UICONTROL 应用到所有页面]**&#x200B;或&#x200B;**[!UICONTROL 删除]**。

单击修改旁边的&#x200B;**[!UICONTROL 更多选项]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmall.svg)）以查看其信息，将其删除或应用于更多视图。

### [!UICONTROL 设计]画布

**[!UICONTROL 设计]**&#x200B;画布允许选择视区，包括适合屏幕大小、**[!UICONTROL 桌面]**、**[!UICONTROL 平板电脑]**、**[!UICONTROL 移动设备横向]**&#x200B;和&#x200B;**[!UICONTROL 移动设备纵向]**。 默认情况下，画布使页面适合屏幕，以及在[管理](/help/main/administrating-target/visual-experience-composer-set-up.md)部分中定义的视区。

![视区选项](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

单击缩放图标可放大（![放大图标](/help/main/assets/icons/ZoomIn.svg) ）或缩小（![缩小图标](/help/main/assets/icons/ZoomOut.svg) ）。

单击&#x200B;**[!UICONTROL 设计]**&#x200B;画布中的某个页面元素将打开一个菜单，其中包含可用于该元素类型的选项，并在页面底部显示用于导航页面结构的DOM路径。

VEC将其操作分组到菜单选项中，以加快工作：

![VEC 选项菜单](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>可用选项取决于活动类型以及创建或编辑的元素。 有关在&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动中编辑图像和选件的更多信息，请参阅[使用[!UICONTROL 设计]画布](#design)编辑元素。

### [!UICONTROL 属性]边栏

**[!UICONTROL 属性]**&#x200B;边栏编辑所选元素的属性，无论该元素是HTML元素还是特定于[!DNL Target]的对象，例如推荐或选件。

![属性边栏](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

边栏顶部的图标可编辑HTML代码，或者删除、复制或隐藏元素。 生成的更改显示在&#x200B;**[!UICONTROL 修改]**&#x200B;边栏中。

要放大&#x200B;**[!UICONTROL 设计]**&#x200B;画布，请折叠边栏右侧带有&#x200B;**[!UICONTROL 显示/隐藏属性]**&#x200B;图标（![属性图标](/help/main/assets/icons/Propertie.svg)）的&#x200B;**[!UICONTROL 属性]**&#x200B;边栏。 再次单击该图标以显示边栏。

## 使用[!UICONTROL 设计]画布编辑元素 {#design}

**[!UICONTROL 设计]**&#x200B;画布与&#x200B;**[!UICONTROL 组件]**、**[!UICONTROL 修改]**&#x200B;和&#x200B;**[!UICONTROL 属性]**&#x200B;边栏一起提供了创建活动体验的工具。 以下部分介绍了如何编辑图像和文本。

图像和文本在&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动中共享VEC的以下部分：

* **[!UICONTROL 组件]框架**：通过选择左侧框架中的组件，插入[[!UICONTROL 组件]边栏](#components)部分中列出的元素。
* **框架顶部的图标**：编辑HTML （![插入HTML图标](/help/main/assets/icons/Code.svg)）、复制元素（![复制图标](/help/main/assets/icons/Duplicate.svg)）、删除元素（![删除图标](/help/main/assets/icons/Delete.svg)）或隐藏元素（![隐藏图标](/help/main/assets/icons/VisibilityOff.svg)）。 有关编辑HTML的更多信息，请参阅[编辑HTML](#html)。
* **[!UICONTROL 属性]窗格**：右侧的窗格可配置元素的更多属性。

### 图像选项

在&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动中选择图像时，VEC外观与下图类似：

已选择图像的![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

图像顶部的菜单将执行以下操作：

* 插入链接（![插入链接图标](/help/main/assets/icons/Link.svg) ）。
* 更改图像（![选择图像图标](/help/main/assets/icons/Images.svg) ）。
* 添加个性化（ ![添加Personalization图标](/help/main/assets/icons/PersonalizationField.svg) ）。
* 删除图像（ ![删除图标](/help/main/assets/icons/Delete.svg) ）。

右框架中的选项将执行以下操作：

* 编辑CSS类。
* 配置图像的属性（源、标题、替换文本）。
* 编辑链接URL。
* 配置图像的大小（高度和宽度）。 单击&#x200B;**[!UICONTROL 显示高级选项]**&#x200B;可配置最小和最大大小、宽度、高度、溢出和对象大小。
* 配置图像在页面上的位置（绝对、固定、相对、静态或粘性）。
* 配置元素的间距，包括边距和边距。
* 配置元素的效果（不透明度）。 单击&#x200B;**[!UICONTROL 显示高级选项]**&#x200B;可配置图像的棕褐色、灰度、对比度、亮度和模糊值。 也可以反转或旋转图像。
* 配置图像的内联样式。

### 文本选项

在&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动中选择文本时，VEC外观与下图类似：

已选择文本的![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

单击&#x200B;**[!UICONTROL 显示修改]**&#x200B;图标（![显示修改图标](/help/main/assets/icons/History.svg)）以显示对体验的修改。

文本元素顶部的菜单执行以下操作：

* 配置文本的属性（标题级别、段落、块引号或等宽）。
* Select文本的颜色（![文本颜色图标](/help/main/assets/icons/TextColor.svg)）。
* 配置文本的属性（粗体、斜体、下划线或删除线）（ ![选择文本属性图标](/help/main/assets/icons/Text.svg) ）。
* 配置文本的对齐方式（左对齐、居中对齐、右对齐或两端对齐）（ ![文本对齐方式图标](/help/main/assets/icons/TextAlignCenter.svg) ）。
* 插入链接（![插入链接图标](/help/main/assets/icons/Link.svg) ）。
* 将内容替换为HTML选件[体验片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)或[推荐](/help/main/c-recommendations/recommendations-as-an-offer.md)。
* 编辑HTML （![插入HTML图标](/help/main/assets/icons/Code.svg) ）。
* 添加个性化（ ![添加Personalization图标](/help/main/assets/icons/PersonalizationField.svg) ）。
* 删除文本（ ![删除图标](/help/main/assets/icons/Delete.svg) ）。

右框架中的选项将执行以下操作：

* 编辑CSS类。
* 配置文本的背景颜色和图像。
* 配置文本的排版规则（标题样式、字体大小、字体粗细、行高、对齐方式、文本颜色和文本样式：粗体、斜体、下划线或删除线）。
* 配置列表，包括项目符号、编号或A、B、C。
* 选择边框颜色。
* 配置文本框的大小（高度和宽度）。 单击&#x200B;**[!UICONTROL 显示高级选项]**&#x200B;可配置最小和最大大小、宽度、高度、溢出和对象大小。
* 配置文本框在页面上的位置（绝对、固定、相对、静态或粘性），并设置从上、右、下和左的像素数。
* 配置元素的间距，包括边距和边距。
* 配置元素的效果（不透明度）。 单击&#x200B;**[!UICONTROL 显示高级选项]**&#x200B;可配置棕褐色、灰度、对比度、亮度和模糊值。 也可以反转或旋转文本。
* 配置内联样式。

## 编辑HTML {#html}

HTML编辑器会处理HTML代码和自定义JavaScript，这两个代码可以编辑和插入。

**[!UICONTROL A/B]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]**&#x200B;活动为文本和HTML提供RTF格式，如字体、字体样式、文本对齐方式和其他标准选项。 修改HTML后，代码视图和富编辑视图均可用。

可以嵌套以下 HTML5 标记：

| 标记 | 允许的嵌套标记 |
| --- | --- |
| `<a>` | `<h1-h6>`、`<p>`、`<ul>`、`<ol>`、`<menu>`、`<div>`、`<figure>`、`<figcaption>` |
| `<ins>` | `<h1-h6>`、`<p>`、`<ul>`、`<ol>`、`<menu>` |
| `<del>` | `<ul>`、`<ol>`、`<menu>`、`<h1-h6>`、`<p>` |
| `<label>` | `<p>` |

## 使用DOM路径浏览元素 {#dom-path}

单击页面上的某个元素会打开VEC选项菜单，并在页面底部显示相应的DOM路径。

![DOM 路径](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

如果未显示DOM路径，请单击&#x200B;**[!UICONTROL 显示DOM]**&#x200B;图标（![显示DOM图标](/help/main/assets/icons/LayersBringToFront.svg)）。

DOM路径显示选定元素的类型、ID和类。 在路径中向上或向下移动会选择所需的父元素、同级元素或子元素。

设置[点击跟踪](/help/main/c-activities/r-success-metrics/click-tracking.md)时，还可使用 DOM 路径功能。

## 有关更新的UI的更多信息

* [[!DNL Target Standard/Premium] 25.2.1（2025年2月17日）发行说明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2)：**[!UICONTROL 活动]**、**[!UICONTROL 推荐]**&#x200B;和&#x200B;**[!UICONTROL 可视化体验撰写器]** (VEC)在[!DNL Target]中的主要UI更改摘要。
* [[!DNL Target Standard/Premium] 25.1.1（2025年1月9日）发行说明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1)： **[!UICONTROL 选件库]**&#x200B;在[!DNL Target]中关键UI更改的摘要。
* [了解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)：简要概述以熟悉[!DNL Target]，其中包含更深入的信息和分步说明的链接。
* [[!UICONTROL 可视化体验编辑器]更改](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)： VEC旧版本和更新版本之间的差异。
* [[!DNL Target] UI更新常见问题解答](/help/main/c-intro/updated-ui-faq.md)：有关新[!DNL Target] UI和&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)的常见问题解答，包括导航更改、功能位置以及弃用临时UI版本切换。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
