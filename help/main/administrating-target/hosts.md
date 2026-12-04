---
keywords: 主机；主机；主机组；故障排除；最佳实践；ubox；重定向；重定向；白名单；允许列表；黑名单；阻止列表
description: 了解如何在Adobe [!DNL Target]中组织网站和预生产环境，以便轻松管理和分隔报表。
title: 主机
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# 主机 {#hosts}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解[!DNL Target]如何识别主机，如何通过排序、搜索、允许列表和删除来管理主机，以及如何解决常见的主机问题。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]中组织站点和生产前环境，以便轻松管理和分隔报表。 主机管理的主要目标是确保网站上不会意外出现任何不活跃的内容。 主机管理还按[环境](/help/main/administrating-target/environments.md)分离报表数据。

主机是从中发出[!DNL Target]请求的任何域。 在网站上，它通常是发出[!DNL Target]请求的URL的`location.hostname`属性。

默认情况下，[!DNL Target]不限制可以发出[!DNL Target]请求并接收[!DNL Target]响应的主机。 当新主机发出请求时，它们会自动工作。 此过程还支持在未知或无法预期的不同域上进行测试。 要覆盖此默认行为，请设置或以限制哪些主机可以使用[!DNL Target]。

{{permissions-update}}

若要管理主机，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主机]**。

## 识别主机 {#recognizing-hosts}

>[!NOTE]
>
>无法删除&#x200B;**[!UICONTROL 生产]**&#x200B;环境，即使已重命名它也是如此。 假定此环境提供最终的活动和测试。 该环境默认不允许查看不活跃的营销活动。

要识别主机并将其添加到&#x200B;**[!UICONTROL 主机]**&#x200B;列表，必须满足以下条件：

* 主机上必须至少存在一个[!DNL Target]请求。
* 主机上的页面必须具有准确的at.js引用和[!DNL Target]请求或自动生成的全局[!DNL Target]请求。
* 必须在浏览器中查看具有[!DNL Target]请求的页面。

查看页面后，该主机将列在&#x200B;**[!UICONTROL 主机]**&#x200B;列表中。 这样，便可以在环境中管理主机，并预览和启动活动和测试。 其中包含所有个人开发服务器。

要确保将主机添加到&#x200B;**[!UICONTROL 主机]**&#x200B;列表后可以识别该主机，请执行以下操作：

1. 单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主机]**。

   ![主机菜单](assets/hosts.png)

1. 如果未列出该主机，请刷新浏览器。

   默认情况下，新识别的主机将放在&#x200B;**[!UICONTROL 生产]**&#x200B;环境中。 **[!UICONTROL 生产]**&#x200B;环境是最安全的环境，因为它不允许从这些主机查看非活动的活动。

1. 如果需要，请单击&#x200B;**[!UICONTROL 移动]**&#x200B;图标（![移动图标](/help/main/assets/icons/MoveTo.svg)）以将主机移动到&#x200B;**[!UICONTROL 开发]**、**[!UICONTROL 暂存]**&#x200B;或其他环境中。

1. 要对&#x200B;**[!UICONTROL 主机]**&#x200B;列表进行排序，请单击任意列标题（**[!UICONTROL 名称]**、**[!UICONTROL 环境]**&#x200B;或&#x200B;**[!UICONTROL 上次请求时间]**）以对列表进行升序或降序排序。

1. 要搜索&#x200B;**[!UICONTROL 主机]**&#x200B;列表，请在&#x200B;**[!UICONTROL 搜索主机]**&#x200B;框中键入搜索词。

1. 从&#x200B;**[!UICONTROL 主机]**&#x200B;列表中，单击&#x200B;**[!UICONTROL 删除]**&#x200B;图标（![删除图标](/help/main/assets/icons/DeleteOutline.svg)）。

1. 单击&#x200B;**[!UICONTROL 删除]**&#x200B;以确认删除。

   >[!NOTE]
   >
   >如果有人浏览到主机上包含[!DNL Target]请求的页面，则该主机将再次列出。

## 创建允许列表 {#allowlist}

允许列表指定有权向[!DNL Target]发送[!DNL Target]请求的主机（域）。 所有其他生成请求的主机都会收到一个注释掉的授权错误响应。

默认情况下，任何包含[!DNL Target]请求的主机都会在&#x200B;**[!UICONTROL 生产]**&#x200B;环境中向[!DNL Target]进行注册，它们有权访问所有活跃的已批准活动。 如果不希望使用此方法，请使用记录有权发出[!DNL Target]请求并接收[!DNL Target]内容的特定主机。 所有主机继续显示在&#x200B;**[!UICONTROL 主机]**&#x200B;列表中，环境仍可以对这些主机进行分组，并为每个主机分配不同的级别，例如该主机是否可以看到活动和不活动的活动。

>[!IMPORTANT]
>
>**安全最佳实践：**&#x200B;当使用[!DNL Target]的ubox功能时，此还控制[重定向器](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=zh-Hans){target=_blank}可以导航到的域的列表。 当ubox是实施的一部分时，添加任何需要重定向的域。 如果未指定允许列表，[!DNL Adobe]将无法验证重定向URL并防止潜在的恶意重定向。
>
>允许列表的优先级高于环境。 在使用“主机”功能之前，请清除所有主机，以便主机列表中只显示该允许列表允许的主机。 然后，可以将主机移到所需的环境中。

要创建允许列表，请执行以下操作：

1. 从&#x200B;**[!UICONTROL 主机]**&#x200B;列表中，单击&#x200B;**[!UICONTROL 授权主机]**。

   ![主机菜单](assets/host_create.png)

1. 启用&#x200B;**[!UICONTROL 为内容交付启用授权的主机]**&#x200B;切换开关。

1. 在&#x200B;**[!UICONTROL 主机包含]**&#x200B;框中添加所需的主机。

   可列出多个主机，每个主机单独占一行。

   ![主机菜单](assets/host_create_2.png)

1. 若要创建无法向[!DNL Target]发送[!DNL Target]请求的主机（域）的阻止列表，请在&#x200B;**[!UICONTROL Host does not contain]**&#x200B;框中添加所需的主机。

   可列出多个主机，每个主机单独占一行。

1. 单击&#x200B;**[!UICONTROL 保存]**。

如果对未授权的主机发出[!DNL Target]请求，则该调用将做出响应： `/* no display - unauthorized mbox host */`。

在API调用中传递`mboxHost`时，将为传入的环境记录转换。 如果未传递任何环境，则调用中的主机默认为&#x200B;**[!UICONTROL 生产]**。

>[!NOTE]
>
>**[!UICONTROL 授权的主机]**&#x200B;列表同时用于[!DNL Target]主机和默认重定向主机。 添加所有已批准使用[!DNL Adobe Target] JavaScript SDK (at.js) *和*&#x200B;所有在ubox默认重定向URL中使用的现有域。 将来，向允许列表中添加任何新的相似域。


## 主机故障诊断 {#troubleshooting-hosts}

当主机出现问题时，请尝试以下故障诊断提示：

* **该主机未出现在帐户的列表中。**

  * 刷新浏览器中的&#x200B;**[!UICONTROL 主机]**&#x200B;页面。
  * 确认[!DNL Target]请求正确，包括at.js引用。
  * 尝试浏览到主机上的[!DNL Target]请求之一。 主机上可能从未在浏览器中呈现任何[!DNL Target]请求。

* **主机列表中出现随机域或未知域。**

  当从某个域中向[!DNL Target]发出请求时（即该域调用at.js时），该域会显示在列表中。 例如，当有人将网页复制到另一台服务器时，该域会显示在列表中。 可能还会显示来自爬虫引擎、语言翻译器站点或本地磁盘驱动器的域。 当列出的域不是团队使用的域时，单击&#x200B;**[!UICONTROL 删除]**&#x200B;将其删除。

* **A [!DNL Target]请求返回`/* no display - unauthorized mbox host */`。**

  此响应意味着请求是在未授权的主机上发出的。 请参阅[创建允许列表](#allowlist)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
