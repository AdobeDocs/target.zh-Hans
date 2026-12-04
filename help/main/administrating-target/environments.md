---
keywords: 环境；故障诊断；最佳实践；ubox；重定向；重定向；白名单；黑名单；；阻止列表
description: 了解如何使用Adobe [!DNL Target]中的环境来整理站点和预生产环境，以便轻松管理和分隔报表。
title: 环境
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# 环境 {#environments}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何添加、重命名和删除环境、设置默认报表环境以及按环境筛选“推荐”收藏集和排除项。

>[!ENDSHADEBOX]

组织站点和预生产环境，以便轻松管理和分隔报表。

为方便管理，可将多个主机捆绑在一起并将其放置到环境中。 例如，可以将数十台主机分组到两个或三个环境中。 预设环境为&#x200B;**[!UICONTROL 生产]**、**[!UICONTROL 暂存]**&#x200B;和&#x200B;**[!UICONTROL 开发]**。 可以添加新环境，也可以重命名现有环境。

一个环境（默认环境）已预命名为&#x200B;**[!UICONTROL 生产]**。 无法删除此默认环境，即使已重命名它也是如此。 [!DNL Target]假定这是提供批准的最终活动和测试的地方。

从新网站或域收到[!DNL Target]请求时，该域始终显示在&#x200B;**[!UICONTROL 生产]**&#x200B;环境中。 无法更改&#x200B;**[!UICONTROL 生产]**&#x200B;环境的设置，因此可以保证未知站点或新站点只看到处于活动状态且准备就绪的内容。 在激活活动之前，主机管理还可以确保测试、暂存和开发环境中新活动和内容的质量。

{{permissions-update}}

要管理环境，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 环境]**。

## 管理环境 {#manage-environments}

>[!NOTE]
>
>无法删除&#x200B;**[!UICONTROL 生产]**&#x200B;环境，但可以重命名该环境。

新环境组主机超出预设&#x200B;**[!UICONTROL 生产]**、**[!UICONTROL 暂存]**&#x200B;和&#x200B;**[!UICONTROL 开发]**&#x200B;环境，以便于管理和分隔报表。 当不再需要环境时，也可以重命名或删除环境。

要添加环境，请执行以下操作：

1. 从&#x200B;**[!UICONTROL 环境]**&#x200B;列表中，单击&#x200B;**[!UICONTROL 添加环境]**。

   ![](assets/env_create_1.png)

1. 为环境指定一个描述性名称。

1. 为环境指定所需的活跃模式：“**[!UICONTROL 活跃活动]**”或“**[!UICONTROL 活跃和不活跃的活动]**”。

   当指定&#x200B;**[!UICONTROL 活动和不活动的活动]**&#x200B;时，此环境中的主机还会显示不活动的活动。

   ![](assets/env_create_2.png)

1. 单击&#x200B;**[!UICONTROL 保存]**。

1. 要管理您创建的&#x200B;**[!UICONTROL 环境]**，请单击&#x200B;**[!UICONTROL 编辑]**&#x200B;图标。

   ![](assets/env_create_3.png)

1. 要在不再需要某个环境时将其删除，请单击&#x200B;**[!UICONTROL 删除]**&#x200B;图标。

1. 单击&#x200B;**[!UICONTROL 删除]**&#x200B;以确认删除。

## 设置默认报表环境 {#default-environment}

一个环境可以选作所有活动报表的默认环境。 当&#x200B;**[!UICONTROL 生产]**&#x200B;为默认值时，所有未知主机都会自动添加到该处，并且来自这些主机的报表数据包含在默认报表视图中。 相反，创建“干净”环境可确保仅包含核心站点和域。

要设置默认报表环境，请从&#x200B;**[!UICONTROL 环境]**&#x200B;列表中，单击星形图标。

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations]如果主机变换主机组，则 用户必须重建自己的行为数据库和产品数据库。
>
>在 [!DNL Adobe Experience Platform] 数据流[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=zh-Hans#target){target=_blank}中指定默认环境时，此设置将覆盖[!DNL Target]中的设置。

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="查看Target Premium中包含的内容。"}推荐：按环境（主机组）筛选收藏集和排除项 {#recs-environment}

{{premium-note}}

可以为选定环境（主机组）预览“推荐”收藏集和排除项的内容。 环境可用于为不同用途而分隔目录中的可用项，例如&#x200B;**[!UICONTROL 开发]**&#x200B;和&#x200B;**[!UICONTROL 生产]**&#x200B;环境、不同品牌或不同地理位置。

默认情况下，“目录搜索”、“收藏集”和“排除项”中的预览结果基于默认主机组。 通过使用&#x200B;**[!UICONTROL 环境]**&#x200B;筛选器，可以选择其他主机组来预览结果。 更改选定的环境后，单击&#x200B;**[!UICONTROL 搜索]**&#x200B;以更新返回的结果。

默认情况下，新添加的项目在所有主机组中都可用，除非在创建或更新项目时指定了环境ID。

>[!NOTE]
>
>交付的推荐取决于请求中指定的主机组或环境ID。

当产品不可见时，请确保使用正确的主机组。 例如，当建议案设置为使用暂存环境并且主机组设置为暂存时，可能需要在暂存环境中重新创建收藏集才能显示产品。 要查看每个环境中提供了哪些产品，请在每个环境中使用“目录搜索”。

**[!UICONTROL 环境]**&#x200B;筛选器可从[!DNL Target] UI中的以下位置访问：

* 目录搜索（**[!UICONTROL 推荐]** > **[!UICONTROL 目录搜索]**）
* 创建收藏集对话框（**[!UICONTROL 推荐]** > **[!UICONTROL 收藏集]** > **[!UICONTROL 新建]**）
* “更新收藏集”对话框（**[!UICONTROL 推荐]** > **[!UICONTROL 收藏集]** > **[!UICONTROL 编辑]**）
* “创建排除项”对话框（**[!UICONTROL 推荐]** > **[!UICONTROL 排除项]** > **[!UICONTROL 新建]**）
* “更新排除项”对话框（**[!UICONTROL 推荐]** > **[!UICONTROL 排除项]** > **[!UICONTROL 编辑]**）

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
