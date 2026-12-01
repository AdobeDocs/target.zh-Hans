---
keywords: 点击跟踪;跟踪点击次数;点击次数;AppMeasurement
description: 了解[!DNL Adobe Target]如何让您跟踪任何作为成功量度的元素上的点击次数。
title: 点击跟踪是什么？
feature: Success Metrics
role: User
level: Intermediate
exl-id: 9181424b-179e-49fc-b760-b764a0c3458a
TQID: 'https://experienceleague.adobe.com/Nk1MANDrtYMHmUQfcJi-gT-HoW1j--sikurxSloM2LU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1004'
ht-degree: 40%
---
# 点击跟踪 {#click-tracking}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将页面元素的点击作为成功量度进行跟踪、如何管理选定的元素以及选择元素时要考虑的事项。

>[!ENDSHADEBOX]

[!DNL Adobe Target]允许您跟踪任何元素上的点击作为成功量度。 点击跟踪是指监视和记录用户对某个网页或体验中的元素进行的交互（尤其是点击）的过程。 这是在A/B测试、多变量测试和个性化活动中衡量参与度和绩效的关键部分。

>[!NOTE]
>
>全局[!DNL Target]请求在用作基于表单的活动中的位置时不支持跟踪点击。

## 设置点击跟踪 {#section_5540C5A533114E57BAE022A600B02E72}

点击跟踪是一种转化成功量度。 它计算活动参加者在您选择的页面元素上进行的点击次数，以便您衡量访客与这些元素的互动情况。 可以跟踪页面的任何元素，例如链接、按钮或图像。

1. 在活动的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上设置目标时，选择&#x200B;**[!UICONTROL 转化]**&#x200B;成功量度。

1. 对于操作，选择&#x200B;**[!UICONTROL 已单击元素]**，然后单击&#x200B;**[!UICONTROL 选择元素]**。

   已选择![个元素](../assets/click-tracking-1.png)

   随即会在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC) 中打开您的页面。

1. 选择要跟踪的任何元素。

   有关选择元素的提示，请参阅[注意事项](#considerations)。

1. 单击屏幕顶部的&#x200B;**[!UICONTROL 完成]**&#x200B;以保存您的选择。

   然后，**[!UICONTROL 目标和设置]**&#x200B;页面上的目标量度会显示所选元素的数量。 将鼠标悬停在上面可查看元素。

   已选择![个元素](../assets/click-tracking-2.png)

当活动参加者点击某个选定元素时，该点击即会被计为一次转化。

## “选定的元素”面板 {#selected-elements}

对于&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]** (XT)、**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 多变量测试]** (MVT)活动，**[!UICONTROL 选定元素]**&#x200B;面板会在左侧列出为点击跟踪选定的元素。

![“选定的元素”面板](../assets/click-tracking-3.png)

单击&#x200B;**[!UICONTROL 选定的元素]**&#x200B;面板中的某个元素时，可以应用一些操作。 下表介绍了可对元素执行的各项操作：

| 操作 | 描述 |
| --- | --- |
| **[!UICONTROL 跟踪的操作]** | 显示元素操作。 |
| **[!UICONTROL CSS选择器]** | 允许您编辑 CSS 选择器。 |
| [!DNL Delete] | 删除元素。 |

### 添加元素

如果您已经知道选择器的DOM路径，则可以通过单击面板顶部的&#x200B;**[!UICONTROL 添加组件]**&#x200B;图标来手动添加该路径。

![添加组件图标](../assets/click-tracking-4.png)

## 注意事项 {#considerations}

### 选择元素

* 单击某个元素时，将显示VEC选项菜单，并且该元素的DOM路径将显示在页面底部。 使用DOM路径可查看有关元素（类型、ID和类）的信息，并向上或向下移动路径以选择所需的元素。

  您在DOM路径中选择的元素在VEC中显示为&#x200B;**[!UICONTROL Selected]**。 要取消选择它，请在DOM路径中再次单击它，或在VEC中单击&#x200B;**[!UICONTROL 已选定]**&#x200B;框。

  ![DOM路径选择器](../assets/click-tracking-5.png)

  有关更多信息，请参阅&#x200B;*可视化体验编辑器选项*&#x200B;中的[使用 DOM 路径浏览元素](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md#dom-path)。

* 您可以浏览到其他页面，以跟踪您可能不会更改内容的页面上的点击次数。 此不同的页面必须包含在使用[多页面功能](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)的活动中，并且必须在其上实现[!DNL at.js]。
* 务必选择要跟踪的元素的级别。 例如，指定按钮时，请务必选择链接，而不要选择按钮文本。
* 如果您选择了多个元素，则当参加者点击任一选定元素时，即会被计为一次点击。 要单独对每个项目进行计数，需为每个元素分别设置成功量度。 要通过单击页面上的多个元素而计算一项，请编辑CSS元素选择器以匹配多个元素。
* 对于单页应用程序(SPA)上的&#x200B;**[!UICONTROL Automated Personalization]** (AP)和自动定位活动，您可以选择属于特定[!DNL Target]视图的点击跟踪元素。 有关视图的详细信息，请参阅[Adobe Target视图和单页应用程序](/help/main/c-experiences/spa-visual-experience-composer.md)。

### 点击量的计数方式

* 点击事件会在发生点击的同一页面上发送到 [!DNL Target]。
* 点击跟踪量度未关联活动中的任何特定体验。
* 如果有必要限制点击跟踪量度的范围，则使用受众。
* 多个活动可以为同一个选择器定义一个点击跟踪量度。 如果是这样，当访客符合这些活动中的某个活动的资格并单击该选择器时，访客符合资格的所有相关活动的点击跟踪量度都会增加。

### Analytics和at.js

* 如果点击跟踪量度是&#x200B;**[!UICONTROL Analytics for Target]** (A4T)活动的目标量度，则访客必须在页面加载后60秒内单击此元素，才能跟踪该量度。
* 如果您使用[!DNL at.js]点击跟踪，并且还使用[!DNL Analytics] AppMeasurement，[!DNL at.js]点击跟踪将取消所有其他点击事件处理程序。 因此，AppMeasurement 点击处理程序将从不会执行。

  当基础元素为 [!DNL at.js]（链接）标记或 `A` 标记时，`FORM` 具有特殊的点击跟踪处理方式。 将点击跟踪事件附加到 [!DNL at.js]（链接）标记或 `A` 标记后，`FORM` 会执行以下步骤：

  1. 调用 `event.preventDefault()`。

  1. 触发[!DNL Target]请求。

  1. 在[!DNL Target]请求成功或错误回调时，执行默认行为：

     * `A`（链接）标记：默认行为是导航到由 HREF 属性定义的 URL。
     * `FORM` 标记：默认行为是提交表单。

  此默认行为可能干扰[!DNL Analytics]点击跟踪。 如果您使用[!DNL Analytics]，则点击跟踪应依赖[!DNL Analytics]而不是[!DNL Target]。

### 限制

* 如果元素的选择器中包含转义字符（包括以下字符），则无法对这些元素执行点击跟踪：

  | 字符 | 描述 |
  |---|---|
  | # | 数字符号或话题标签 |
  | : | 冒号 |
  | . | 句点 |
  | $ | 美元符号 |
  | `[ ]` | 方括号 |

* 如果页面和活动 URL 属于不同的属性，则不会在该页面上记录点击跟踪。 企业用户权限是[!DNL Target Premium]功能。 有关更多信息，请参阅[企业用户权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。

## 培训视频 {#section_36607204DAE146E3B8E2C609D244EDB1}

以下视频包含有关创建点击跟踪成功量度的信息。

* 了解“目标”量度
* 了解并生成&#x200B;**[!UICONTROL 转化]**、**[!UICONTROL 收入]**&#x200B;和&#x200B;**[!UICONTROL 参与度]**&#x200B;量度
* 构建点击跟踪量度

>[!VIDEO](https://video.tv.adobe.com/v/3507823?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-click-tracking.md}}
