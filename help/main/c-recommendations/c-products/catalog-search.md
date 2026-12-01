---
keywords: 目录搜索；目录；搜索；排除项；收藏集；过滤器；推荐
description: 了解如何使用[!DNL Recommendations] [!UICONTROL 目录搜索]来查找产品或内容，从目录中删除项目等。
title: 如何使用[!DNL Recommendations] [!UICONTROL 目录搜索]？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Recommendations
role: User
level: Intermediate
exl-id: 925fea97-e2c5-4883-84e3-fd357a8ee8d9
TQID: 'https://experienceleague.adobe.com/en3hkFsDjEE86Tc-3vPSiZFy0K47SftZMN6RW0INNic'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 7%
---
# [!UICONTROL 目录搜索] {#catalog-search}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在[!DNL Adobe Recommendations]中搜索目录以查找产品或内容，以及如何筛选、查看和删除项目。

>[!ENDSHADEBOX]

[!DNL Adobe Recommendations]中的&#x200B;**[!UICONTROL 目录搜索]**&#x200B;页面用于查找目录中的产品或内容。 本页最基本的任务是搜索项目。 该页面还允许更改环境、筛选Facet、修改表中的列等。

目录是整个产品集（实体）。 它可以包含许多收藏集，这些收藏集按逻辑组来组织产品。

目录索引是在第一个信息源上传时自动创建的，并根据[指定的计划](/help/main/c-recommendations/c-products/feeds.md#steps)刷新。

通过信息源文件、API或mbox更新接收更新时，目录将自动刷新。 更新通常在一小时内完成。 如果更新正在进行，则显示最近的更新开始时间。 如果没有正在进行的更新，则显示最近的更新开始时间和结束时间。

## 搜索目录

使用搜索结果查看目录中的项目，并在需要时从中删除项目。

1. 单击&#x200B;**[!UICONTROL 推荐]** > **[!UICONTROL 目录搜索]**。

1. （可选）要筛选结果，请单击&#x200B;**[!UICONTROL 显示筛选器]**&#x200B;图标（![显示筛选器图标](/help/main/assets/icons/Filter.svg)），然后选择要应用的筛选器。 可用的筛选器为&#x200B;**[!UICONTROL 环境]**、**[!UICONTROL 收藏集]**、**[!UICONTROL 类别]**、**[!UICONTROL 品牌]**、**[!UICONTROL 库存]**&#x200B;和&#x200B;**[!UICONTROL 值]**。

   [环境](/help/main/administrating-target/environments.md)组织站点和生产前环境，用于管理和分隔报表。 要更改环境，请从&#x200B;**[!UICONTROL 环境]**&#x200B;下拉列表中选择所需的环境。

   ![突出显示了筛选器面板的“目录搜索”页面：“收藏集”、“类别”、“品牌”、“库存”、“值”和“高级搜索”](../assets/catalog_search.png)

1. 在&#x200B;**[!UICONTROL 搜索范围]**&#x200B;字段中键入搜索词。

1. （可选）通过从选项菜单中选择搜索选项来优化搜索，该选项将从&#x200B;**[!UICONTROL 搜索范围]**&#x200B;字段中的向下箭头打开。

   搜索选项包括：

   * ID
   * 名称
   * 消息

1. 单击&#x200B;**[!UICONTROL 自定义表]**&#x200B;图标（![自定义表图标](/help/main/assets/icons/ColumnSetting.svg)）以修改&#x200B;**[!UICONTROL 目录搜索]**&#x200B;页面上的活动列。

   ![突出显示了“自定义表”图标的“目录搜索”页面](../assets/catalog_search_4.png)

1. 滚动查看搜索结果中的项目以查看缩略图和其他产品信息。

   >[!NOTE]
   >
   >在对具有数字值的自定义属性进行目录搜索时，结果将该自定义属性视为字符串类型，而非数字值。
   >
   >当前无法更改属性的类型。 若要请求更改，请[打开一个客户问题](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)，其中引用其类型必须从字符串更改为数字的属性。

1. 单击搜索结果中的项目可查看其详细信息，包括其ID、名称、消息、类别等。

   ![目录项的详细信息，显示其ID、类别、边距和其他属性](../assets/catalog_search_2.png)

1. 要从目录中删除该项，请单击&#x200B;**[!UICONTROL 从目录中删除]**。

   然后，会从目录索引中删除有关该项的所有信息。 只有当该项再次添加到数据馈送中时，它才会再次包含在目录中。 还必须从信息源中单独删除已删除的项目。

   ![突出显示了“从目录中删除”按钮的目录项的详细信息](../assets/catalog_search_3.png)

<!--
### Perform an advanced search {#advanced-search}

You can use [!UICONTROL Advanced Search] to further refine your search results or to save your search results as a [collection](/help/main/c-recommendations/c-products/collections.md) or [exclusion](/help/main/c-recommendations/c-products/exclusions.md).

1. Click the **[!UICONTROL Advanced Search]** link.

   ![Advanced Search page](/help/main/c-recommendations/c-products/assets/advances-search.png)

1. Use the drop-down lists to specify the parameter, operator, and values for your search.

1. (Optional) Click **[!UICONTROL Add Rule]** to add an additional search rule.

   Each additional search rule is joined with the AND operator.

1. Click **[!UICONTROL Search]**.

1. (Optional) Click **[!UICONTROL Save As]**, then click **[!UICONTROL Collection]** or **[!UICONTROL Exclusion]**.

   ![Save as options](/help/main/c-recommendations/c-products/assets/save-as.png)

   For more information, see [Create a collection or exclusion based on Advanced Search](#save-as) below.
-->

<!--
## Modify the Catalog Search page (filters and columns)

You can temporarily modify the available filters and columns on the [!UICONTROL Catalog Search] page for the current session.

### Modify filters

You can add additional filter facets to the [!UICONTROL Catalog Search] page.

1. In the **[!UICONTROL Filters]** panel, click **[!UICONTROL Modify]**.

   ![Modify filters link](/help/main/c-recommendations/c-products/assets/modify-filters.png)

1. Select the desired search facets (ID, name, message, etc.), then click **[!UICONTROL Save]**.

   ![Add filters](/help/main/c-recommendations/c-products/assets/add-filters.png)

Keep in mind that the additional filter facets are available in the current session only.
-->



<!--
## Create a collection or exclusion based on Advanced Search {#save-as}

You can create [collections](/help/main/c-recommendations/c-products/collections.md) or [exclusions](/help/main/c-recommendations/c-products/exclusions.md) using [!UICONTROL Advanced Search] on the [!UICONTROL Catalog Search] page ([!UICONTROL Recommendations] > [!UICONTROL Catalog Search] > [!UICONTROL Advanced Search]).

1. Perform an [advanced search](#advanced-search).

1. Click **[!UICONTROL Save As]**, then click **[!UICONTROL Collection]** or **[!UICONTROL Exclusion]**.

   ![Save as options](/help/main/c-recommendations/c-products/assets/save-as.png)

   >[!IMPORTANT]
   >
   >The [!UICONTROL Advanced Search] functionality is case-insensitive; however, products returned at the time of delivery are based on case-sensitive search. This mismatch might lead to confusion. Ensure that you consider case-sensitivity when you create collections or exclusions based on results using the [!UICONTROL Advanced Search] functionality. For example, if you perform a search for "Holiday," that initial search lists results containing "Holiday" and "holiday." If you then create a catalog with the intent to return products containing "holiday," only products containing "holiday" are returned. Products containing "Holiday" are not returned. Exclusions are handled in a similar fashion.
-->

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-catalog-search.md}}
