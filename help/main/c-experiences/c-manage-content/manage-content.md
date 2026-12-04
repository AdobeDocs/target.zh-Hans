---
keywords: 内容;资产;管理内容;产品建议;管理资产;进入选择模式;选择模式
description: 了解如何管理[!DNL Adobe Target]的[!UICONTROL 选件]库中的代码和图像选件。
title: 优惠入门
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# 优惠入门 {#manage-offers}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何管理[!DNL Adobe Target]的&#x200B;**[!UICONTROL 选件]**&#x200B;库中的代码和图像选件：浏览、筛选和搜索选件并对其执行快速操作。

>[!ENDSHADEBOX]

要显示&#x200B;**[!UICONTROL 选件]**&#x200B;库，请单击[!DNL Target] UI顶部的&#x200B;**[!UICONTROL 选件]**&#x200B;选项卡。

![“产品建议”页面](assets/offers-page-new.png)

**[!UICONTROL 选件]**&#x200B;库包含通过[!DNL Target Standard/Premium]、[!DNL Target Classic]、[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] (AMS)和API设置的选件。 在 [!DNL Target Classic] 或其他解决方案中创建的产品建议可以在 [!DNL Target Standard/Premium] 中进行编辑。 通过[!DNL Adobe Target] API或[!DNL Adobe Target] MCP服务器创建的选件也可以在[!DNL Target] UI中编辑。

库提供了所有代码和图像选件的概述，以及以下元素，这些元素在屏幕快照中进行编号：

1. **左侧导航边栏**：在&#x200B;**[!UICONTROL 代码选件]**&#x200B;和&#x200B;**[!UICONTROL 图像选件]**&#x200B;的显示之间切换。
1. **[!UICONTROL 显示文件夹] / [!UICONTROL 隐藏文件夹]**&#x200B;图标（ ![显示筛选器/隐藏筛选器图标](/help/main/assets/icons/RailLeft.svg) ）：切换优惠文件夹结构的显示。 有关详细信息，请参阅[创建选件文件夹](/help/main/c-experiences/c-manage-content/create-content-folder.md)。
1. **[!UICONTROL 显示筛选器]**&#x200B;图标（![显示筛选器图标](/help/main/assets/icons/Filter.svg)）：按&#x200B;**[!UICONTROL 类型]**、**[!UICONTROL Source]**&#x200B;和&#x200B;**[!UICONTROL AEM类型]**&#x200B;筛选选件。 有关详细信息，请参阅[筛选选件库](#filters)。
1. **搜索字段**：**[!UICONTROL 搜索]**&#x200B;字段可快速查找选件或减少库中显示的选件数量。 搜索涵盖&#x200B;**[!UICONTROL 选件名称]**、**[!UICONTROL AEM路径]**&#x200B;和&#x200B;**[!UICONTROL AEM标记]**。 搜索选项是会话持久的。
1. **[!UICONTROL 创建文件夹]**：创建文件夹以保存代码选件、图像选件和其他文件夹，从而构建子文件夹结构。 有关详细信息，请参阅[创建选件文件夹](/help/main/c-experiences/c-manage-content/create-content-folder.md)。
1. **[!UICONTROL 创建优惠]**：创建优惠。 有关每种选件类型的详细信息，请参阅：

   * HTML 活动内容
   * [json选件](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [重新定向活动内容](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [远程活动内容](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **批量操作复选框** （![批量操作图标](/help/main/assets/icons/Rectangle.svg) ）： Select所有选件或特定选件以对其执行批量操作。 可用的操作取决于权限和选件状态。 有关详细信息，请参阅[执行快速操作](#quick-actions)。
1. **[!UICONTROL 名称]**：每个选件的名称。 单击表标题可按名称的字母升序或降序对列表进行排序。 每个名称旁边有两个图标：

   * **[!UICONTROL 快速信息]**&#x200B;图标（![快速信息图标](/help/main/assets/icons/InfoOutline.svg) ）在弹出卡片中显示有关选件的更多信息。
   * **[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)）打开快速操作菜单： **[!UICONTROL 编辑]**、**[!UICONTROL 复制]**、**[!UICONTROL 删除]**&#x200B;和&#x200B;**[!UICONTROL 移动]**，具体取决于权限和选件状态。

   有关详细信息，请参阅[执行快速操作](#quick-actions)。

1. **[!UICONTROL 类型]**：选件类型：**[!UICONTROL HTML选件]**、[[!UICONTROL 重定向选件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL 远程选件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)和[[!UICONTROL JSON选件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
1. **[!UICONTROL Source]**：创建选件的位置： [!DNL Adobe Target]、[!DNL Adobe Target Classic]或[!DNL Adobe Experience Manager]。
1. **[!UICONTROL 上次更新时间]**：上次修改优惠的日期和时间，以及进行修改的人员。 单击表标题可按日期对列表进行升序或降序排序。

## 筛选“选件”库 {#filters}

**[!UICONTROL 显示筛选器]**&#x200B;图标（“选件”页面上的![显示筛选器图标](/help/main/assets/icons/Filter.svg)）按以下类别筛选选件：

* **[!UICONTROL 类型]**：**[!UICONTROL HTML选件]**、[[!UICONTROL 重定向选件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL 远程选件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)和[[!UICONTROL JSON选件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
* **[!UICONTROL Source]**： [!DNL Adobe Target]、[!DNL Adobe Target Classic]和[!DNL Adobe Experience Manager]。
* **AEM类型**：[内容片段](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)和[体验片段](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)。 有关片段类型的更多信息，请参阅[AEM体验片段和内容片段概述](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)。

过滤器是会话持久性的。

## 执行快速操作 {#quick-actions}

可通过每个选件旁边的图标执行快速操作。

### 快速信息 {#section_6B059DD121434E6292CAB393507D010E}

选件名称旁边的&#x200B;**[!UICONTROL 快速信息]**&#x200B;图标（![快速信息图标](/help/main/assets/icons/InfoOutline.svg)）会在弹出卡片中显示选件的定义，而不打开选件。 卡片显示以下信息，可用的选项取决于选件类型（**[!UICONTROL HTML选件]**、[[!UICONTROL JSON选件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)、[[!UICONTROL 重定向选件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)或[[!UICONTROL 远程选件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)）：

* **[!UICONTROL 名称]**
* **[!UICONTROL 选件ID]**
* **[!UICONTROL 类型]**
* **[!UICONTROL 上次修改时间]**

卡片的&#x200B;**[!UICONTROL 查看完整详细信息]**&#x200B;链接显示代码选件的属性以及引用该选件的活动，包括&#x200B;**[!UICONTROL 实时活动]**&#x200B;和&#x200B;**[!UICONTROL 非活动活动]**。 此信息有助于避免在编辑选件时对其他活动造成影响。 它不适用于图像选件。

### 更多操作

**[!UICONTROL 代码选件]**&#x200B;和&#x200B;**[!UICONTROL 图像选件]**&#x200B;的可用操作略有不同。

#### [!UICONTROL 代码选件]选项

选件名称旁边的&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)）将打开一个快速操作菜单。 根据权限和选件状态，以下操作可用：

* **[!UICONTROL 编辑]**
* **[!UICONTROL 复制]**
* **[!UICONTROL 删除]**
* **[!UICONTROL 移动]**：若要将一个或多个项目移动到文件夹中，请单击该项目旁边的&#x200B;**[!UICONTROL 移动]**，单击该文件夹，然后单击&#x200B;**[!UICONTROL 移动]**。

权限决定了显示的选项。 例如，具有&#x200B;**[!UICONTROL 观察者]**&#x200B;权限的用户无权使用&#x200B;**[!UICONTROL 复制]**&#x200B;选项。

有关选件和文件夹可用任务的详细信息，请参阅[处理库中的内容](/help/main/c-experiences/c-manage-content/assets-working.md)。

#### [!UICONTROL 图像选件]选项

在&#x200B;**[!UICONTROL 图像选件]**&#x200B;选项卡上，将鼠标悬停在图像选件或文件夹上，然后单击任务的图标。 以下选项可供选择：

* **[!UICONTROL Select]**
* **[!UICONTROL 下载]**
* **[!UICONTROL 查看属性]**
* **[!UICONTROL 更多操作]**
* **[!UICONTROL 编辑]**
* **[!UICONTROL 批注]**
* **[!UICONTROL 复制]**

有关选件和文件夹可用任务的详细信息，请参阅[处理库中的内容](/help/main/c-experiences/c-manage-content/assets-working.md)。

>[!NOTE]
>
>图像选件不是[企业用户权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)模型的一部分。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
