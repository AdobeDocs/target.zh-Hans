---
keywords: 受众;受众规则;合并受众;排除项;添加排除项;排除;临时受众
description: 了解如何动态合并多个受众（包括Adobe Experience Cloud受众和[!DNL Target]受众）以创建临时受众。
title: 我可以合并多个受众以创建新受众吗？
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# 合并多个受众 {#combine-audiences}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何即时合并多个受众以创建临时受众，以及在活动中从何处开始合并。

>[!ENDSHADEBOX]

动态合并多个受众（包括[!DNL Adobe Experience Cloud]、[!DNL Adobe Experience Platform]和[!DNL Target]受众）以创建临时受众。 还可以创建排除规则，并从规则中排除受众。

>[!NOTE]
>
>使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hans){target=_blank}的所有[!DNL Target]客户都可以使用[!DNL Adobe Experience Platform]源。 [!DNL Adobe Experience Platform]中可用的受众可以按原样使用，也可以与现有受众结合使用，如本页所述。
>
>有关详细信息，请参阅[使用来自Adobe Experience Platform的受众](/help/main/c-target/c-audiences/audiences.md#aep)。

例如，可以为特定活动组合“新访客”受众和“Chrome用户”受众，以使用Chrome浏览器定位新访客。 在活动创建期间或编辑现有活动时，可以组合这两个受众，而不是创建第三个受众并将其存储在&#x200B;**[!UICONTROL 受众]**&#x200B;库中。

再比如，为定位所有忠诚客户，可包含状态为忠诚的特定[!DNL Audience Manager]受众，并将其与由在当前会话中注册了忠诚度计划的用户组成的[!DNL Target]受众合并。 将这两个受众结合起来比创建第三个永久受众更容易。

使用AND和OR运算符可组合最多20个受众。 可以在[!DNL Target] UI中的各个位置创建并使用组合受众。

## 合并受众 {#combine}

合并&#x200B;**[!UICONTROL 添加受众]**&#x200B;页面上的受众以创建未存储在&#x200B;**[!UICONTROL 受众]**&#x200B;库中的临时受众。 有关打开此页面的位置，请参阅[打开添加受众页面](#open-add-audience)。

1. 在&#x200B;**[!UICONTROL 添加受众]**&#x200B;页面上，单击右上角的&#x200B;**[!UICONTROL 合并多个受众]**。

   ![步骤结果](assets/combine_multiple_audiences2.png)

1. 拖放要合并的&#x200B;**[!UICONTROL 受众]**。

   ![步骤结果](assets/combine_multiple_audiences1.png)

1. 为组合受众提供一个描述性名称，然后单击&#x200B;**[!UICONTROL 完成]**。

### 向部分添加受众 {#add-to-section}

使用拖放功能将现有部分中的受众添加为第2级构建基块。

例如，要在上一示例的组合受众中包含Safari用户，请搜索“Safari浏览器”受众，并将其拖到右侧的“Firefox浏览器”框中，如以下示例所示：

![combine_multiple_audiences3图像](assets/combine_multiple_audiences3.png)

两个浏览器类型的受众之间的运算符为“AND”。 Select **[!UICONTROL 和]**&#x200B;下拉列表并将其更改为“或”，以便为使用Firefox或Safari的新访客创建新的组合受众。 务必要避免创建会将所有潜在受众成员都排除在外的规则。 例如，某个人不可能同时使用 Firefox 和 Safari 访问页面。

>[!NOTE]
>
>合并受众时，运算符（AND或OR）必须保持相同。 运算符不能混合使用。

### 在规则中添加排除项 {#add-exclusion}

要将排除项添加到规则，请单击&#x200B;**[!UICONTROL 排除]**。

![combine_multiple_audiences3a图像](assets/combine_multiple_audiences3a.png)

拖放受众。 例如，要从新访客中排除美国访客，请将“市场：美国”受众拖动到框中。

此组合受众包括使用Safari或Firefox访问网站的所有新访客（旧金山访客除外）。

### 从规则中排除受众 {#exclude-audience}

要从规则中排除受众，请单击&#x200B;**[!UICONTROL 排除项]** > **[!UICONTROL 排除此受众]**。

例如，合并的受众可以包含网站的所有新访客，但使用Firefox的访客除外。 与创建明确包含多个浏览器（Safari、Chrome和Internet Explorer）但不包含Firefox的组合受众相比，使用Firefox排除访客更轻松、更快。

## 打开[!UICONTROL 添加受众]页面 {#open-add-audience}

将从活动中的多个位置打开&#x200B;**[!UICONTROL 添加受众]**&#x200B;页面。 打开后，继续[合并受众](#combine)。

### 创建活动时 {#open-creating}

在三步引导式工作流中，可以在活动的&#x200B;**[!UICONTROL 定位]**&#x200B;页面上创建临时组合受众。

1. 创建[活动](/help/main/c-activities/activities.md)时，在&#x200B;**[!UICONTROL 定位]**&#x200B;页面上单击三个垂直省略号，然后单击&#x200B;**[!UICONTROL 替换受众]**。

   ![步骤结果](assets/edit_audience.png)

### 用于量度定位 {#open-metric}

可以在活动的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上创建临时组合受众以用于量度定位。 以下步骤使用组合受众基于转化创建定位。

1. 编辑或创建[活动](/help/main/c-activities/activities.md)时，在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上，为成功量度选择&#x200B;**[!UICONTROL 转化]**，然后选择&#x200B;**[!UICONTROL 已查看Mbox]**&#x200B;作为操作。

1. 在&#x200B;**[!UICONTROL 搜索 mbox]** 字段中选择所需的 mbox。

   ![combine_multiple_audiences4图像](assets/combine_multiple_audiences4.png)

1. 单击齿轮图标，然后单击&#x200B;**[!UICONTROL 添加受众定位]**。

1. 单击&#x200B;**[!UICONTROL 添加受众/定位条件]**&#x200B;链接以显示&#x200B;**[!UICONTROL 添加受众]**&#x200B;对话框。

   ![combine_multiple_audiences5图像](assets/combine_multiple_audiences5.png)

### 在报告中使用 {#open-reporting}

可以在活动的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上创建临时组合受众以用于报告。

1. 编辑或创建[活动](/help/main/c-activities/activities.md)时，在&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上单击&#x200B;**[!UICONTROL 添加受众]**&#x200B;图标以显示&#x200B;**[!UICONTROL 添加受众]**&#x200B;页面。

   ![combine_multiple_audiences6图像](assets/combine_multiple_audiences6.png)

### 编辑活动时 {#open-editing}

编辑现有活动时，可以创建临时组合受众。

1. 打开活动以按以下方式之一进行编辑：

   * 在“**[!UICONTROL 活动]**”页面上，将鼠标悬停在所需活动上，然后单击&#x200B;**[!UICONTROL 编辑]**&#x200B;图标。
   * 单击所需活动以将其打开，然后单击&#x200B;**[!UICONTROL 编辑活动]**。

1. 单击&#x200B;**[!UICONTROL 配置]** > **[!UICONTROL 受众]** > **[!UICONTROL 多个受众]**。

   ![“配置”>“受众”>“多个受众”](assets/combine_multiple_audiences7.png)

1. 单击活动的当前受众旁边的更多选项图标（三个垂直省略号），然后单击&#x200B;**[!UICONTROL 更改受众]**。

   ![更改受众](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
