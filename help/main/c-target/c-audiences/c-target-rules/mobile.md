---
keywords: 定位;移动设备;Target 移动设备;DeviceAtlas;iPhone;iPhone 机型;Device Atlas;displaywidth;显示屏宽度;显示屏高度;设备类型;displayheight;手机;平板电脑;设备型号
description: 了解如何在[!DNL Adobe Target]中创建受众以定位移动设备。
title: 我是否可以根据移动设备选项定位访客？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# 移动设备 {#mobile}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何定位受众中的移动设备、移动设备定位的工作原理以及定位特定设备时要考虑的事项。

>[!ENDSHADEBOX]

受众生成器的[!UICONTROL Mobile]类别根据移动设备、设备类型、设备供应商、屏幕尺寸等参数定位移动设备。

例如，要向使用手机访问页面的用户显示与使用计算机访问页面的用户不同的内容，请选择&#x200B;**[!UICONTROL 移动设备]**&#x200B;受众，然后选择&#x200B;**[!UICONTROL 是移动电话]**&#x200B;选项。 然后，可以添加对活动非常重要的特定详细信息，例如手机类型和屏幕大小（以像素为单位）。

## 创建以移动设备为目标的受众 {#create}

创建受众以根据访客使用的设备向其显示不同的内容。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 移动设备]**&#x200B;拖放到受众生成器窗格中。

1. 单击&#x200B;**[!UICONTROL Select]**，然后选择以下选项之一。 可以选择多个移动设备属性，并且多个选择使用OR运算符进行连接。

   * 设备营销名称
   * 设备型号
   * 设备供应商
   * 是移动设备
   * 是移动电话
   * 是平板电脑
   * 操作系统
   * 屏幕高度（像素）
   * 屏幕宽度（像素）

   >[!NOTE]
   >
   >在[地理设置](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo)中提供了按移动设备运营商进行定位的功能。

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

下图展示了一个受众，它定位的是使用Google制造的移动设备的访客。

![锁定移动设备](assets/target_mobile.png)

## 移动设备定位工作原理 {#how-it-works}

移动设备定位是由 [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) 提供的，属于 DotMobi 的一个服务。 DeviceAtlas 是一种综合的移动设备数据库，它基于从众多来源收集的数据构建，其中包括制造商和网络运营商。 然后，对这些数据进行验证、交叉引用和验证，以构建大型且准确的移动设备数据库。

可通过分析用户-代理字符串来实现设备检测。 但是，有些设备制造商（例如 Apple）不会在用户-代理中提供足够的信息，从而无法使用此功能。 例如，Apple设备不会在UA中共享特定于设备型号的令牌。 因此，无法使用简单的基于关键词的方法检测iPhone模型（例如iPhone 12 Pro、iPhone 12和iPhone 11 Pro Max）。

### 为Apple设备收集的参数 {#apple-parameters}

为了准确检测iPhone和其他Apple设备，[!DNL Target]使用以下参数收集其他数据：

| 参数 | 类型 | 描述 |
|--- |--- |--- |
| devicePixelRatio | 字符串 | 浏览器中物理像素和与设备无关的像素 (dip) 之间的比率。 例如，“1.5”或“2” |
| screenOrientation | 字符串 | 设备和浏览器的 JavaScript 引擎支持“设备方向”。 可以是“横向”或“纵向”。 |
| webGLRenderer | 字符串 | 图形驱动程序的浏览器渲染器。 |

>[!NOTE]
>
>使用Mobile SDK的客户无需执行任何操作即可应用此功能。 使用 at.js 的客户必须[升级至 at.js 版本 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}（或更高版本）。

使用自定义集成（不使用 at.js 或 Mobile SDK）的客户可以自己收集这些参数并将其作为 mbox 参数传递。

## 注意事项 {#considerations}

定位移动设备时，请考虑以下信息。

### 定位运行iOS 12.2或更高版本的设备

由于iOS 12.2中引入的新更改，使用由&#x200B;**[!UICONTROL 设备营销名称]**&#x200B;和&#x200B;**[!UICONTROL 设备模型]**&#x200B;定义的规则创建受众以指定iPhone模型的工作受到影响。 [!DNL Target]无法再定位安装了iOS 12.2（或更高版本）的iPhone的用户。 但是，如果这些用户没有iOS 12.2（或更高版本），则iPhone模型定位将继续正常工作。

iOS 12.2（或更高版本）更新不会影响以下模型的识别，因为这些模型不支持升级到iOS 12.2：iPhone、iPhone 3G、iPhone 3GS、iPhone 4、iPhone 4s、iPhone 5、iPhone 5c、iPad、iPad 2、iPad / Retina显示屏、iPad Retina（第4代）、iPod Touch 4和iPod Touch 5。

### 定位运行Safari 14.0.2（或更高版本）的设备

使用移动规则来定位在macOS上运行Safari版本14.0.2（或更高版本）的设备时，由于Apple的用户代理和DeviceAtlas存在已知问题，[!DNL Target]在Mac和iPad设备上错误地识别了Safari。 此问题将在将来得到解决。

### 覆盖用户代理的自定义脚本 {#custom-scripts-overwrite-user-agent}

移动设备定位依赖于User-Agent字符串，因此页面上任何在[!DNL Target]读取之前修改`navigator.userAgent`的自定义脚本都可能导致设备定位失败。

如果网站具有侦听所有事件而不是其所需的特定事件的自定义脚本，则该脚本可能会无意中拦截[!DNL Web SDK]事件并覆盖`navigator.userAgent`。 因此，[!DNL Target]会收到错误的设备信息，而不是访客的实际设备，并且不会提供预期的体验。

如果移动设备定位未按预期运行，请检查页面上的任何自定义脚本或事件侦听器是否修改了`navigator.userAgent`，并尽可能缩小这些侦听器的范围，以便它们不会无意中拦截[!DNL Target]或Web SDK事件。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
