---
keywords: 闪烁，预隐藏，预隐藏，个性化，实施，防闪烁， VEC，可视化体验编辑器
description: 了解内容预隐藏如何通过使用帐户级别设置、轻量级页面库和按活动控件，通过仅隐藏活动Adobe Target个性化将更改的区域来减少闪烁。
title: 用于个性化体验的内容预隐藏
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# 用于个性化体验的内容预隐藏 {#content-pre-hiding}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解内容预隐藏如何减少闪烁，以及如何为帐户和各个活动启用它。

>[!ENDSHADEBOX]

当访客加载页面时，默认内容可能会短暂出现，然后由[!DNL Adobe Target]中的个性化内容替换。 此可见开关通常称为&#x200B;**闪烁**，这是个性化项目常见的体验问题。

内容预隐藏通过仅隐藏活动在页面加载期间个性化的页面部分来管理闪烁，这样客户看到的闪烁和空屏幕时间就会减少。

## 内容预隐藏的工作方式

内容预隐藏在帐户默认设置下通过页面实施和每个活动选项运行：

1. 为帐户启用了内容预隐藏以设置全局默认值。 默认情况下处于关闭状态。 有关详细信息，请参阅[为帐户](#content-pre-hiding-enable-account)启用内容预隐藏。
1. 内容预隐藏库已添加到运行个性化活动的所有页面的`<head>`中。
1. [!DNL Target]通过实时&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;和&#x200B;**[!UICONTROL 增强型体验编辑器]**&#x200B;活动构建规则集。 规则集列出了投放可能更改的选择器和区域。 不支持&#x200B;**[!UICONTROL 基于表单的编辑器]**&#x200B;活动、自定义代码和重定向体验。
1. 库将从Adobe CDN中提取该规则集，并仅在个性化内容仍在加载时预隐藏匹配元素。
1. 在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;中，可以为各个活动禁用&#x200B;**[!UICONTROL 内容预隐藏]**，但前提是在帐户级别启用它。 有关详细信息，请参阅[为活动启用内容预隐藏](#content-pre-hiding-activity)。

## 为帐户启用内容预隐藏 {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>只有&#x200B;**管理员**&#x200B;才能为实例启用内容预隐藏。

在启用该实例之前，会关闭该实例的内容预隐藏。 使用&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 实施]**&#x200B;打开该功能，设置默认值，并访问实施团队的下载。

1. 在[!DNL Target]中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 实现]**。
1. 从&#x200B;**[!UICONTROL 内容预隐藏]**&#x200B;菜单中，启用内容预隐藏选项。

   ![](assets/content-pre-hiding-1.png)

1. 如果需要，请更新&#x200B;**[!UICONTROL 预隐藏超时]**（以秒为单位）。
1. 单击&#x200B;**[!UICONTROL 保存]**&#x200B;以将闪烁管理设置应用于实例。
1. 单击&#x200B;**[!UICONTROL 下载]**，然后将文件添加到页面`<head>`，以便它在[!DNL at.js]或[!DNL Web SDK]之前加载。 有关完整的实施说明，请参阅[内容预隐藏SDK](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/client-side/prehide-sdk)。

   ![](assets/content-pre-hiding-2.png)

现在，该实例使用保存的内容预隐藏和超时设置作为选择加入的活动的默认设置。

## 为活动启用内容预隐藏 {#content-pre-hiding-activity}

为实例启用预隐藏后，每个活动都可以在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;中选择加入或退出。 启用了预隐藏的活动在活动时包含在目标行为中。 然后，[!DNL Target]根据在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中创作的实时活动构建轻量级规则集，其中描述了选择器和投放可更改的区域。

创建或编辑活动时：

1. 打开活动以启用的预隐藏选项。
1. 单击&#x200B;**[!UICONTROL 编辑活动]**&#x200B;下拉列表并选择&#x200B;**[!UICONTROL 编辑目标和设置]**。

   ![](assets/content-pre-hiding-3.png)

1. 从&#x200B;**[!UICONTROL 内容预隐藏]**&#x200B;菜单中，打开&#x200B;**[!UICONTROL 启用内容预隐藏]**&#x200B;选项以选择加入或退出预隐藏。

   ![](assets/content-pre-hiding-4.png)

1. 单击&#x200B;**[!UICONTROL 保存并关闭]**。

在保存活动并激活或上线活动后，将更新规则集，以便预隐藏与实际交付的内容保持一致，而无需编辑每个启动项的页面代码。 在访客端，库会在每次页面加载时从Adobe CDN中检索规则集，并仅在需要时预隐藏匹配元素，直到个性化内容准备就绪为止。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
