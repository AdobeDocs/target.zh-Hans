---
keywords: 主机；主机；主机组；故障排除；最佳实践；ubox；重定向；重定向；白名单；允许列表；黑名单；阻止列表
description: 了解如何在Adobe Target中组织网站和预生产环境，以便轻松管理和分隔报表。
title: 什么是主机以及如何使用它们？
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '1097'
ht-degree: 21%
---
# 主机

在[!DNL Adobe Target]中组织您的站点和生产前环境，以便轻松管理和分隔报表。

主机管理的主要目标是确保网站上不会意外出现任何不活跃的内容。 主机管理还允许您按[环境](/help/main/administrating-target/environments.md)来分隔报表数据。

主机是从中发出[!DNL Target]请求的任何域。 在网站上，它通常是发出[!DNL Target]请求的URL的`location.hostname`属性。

默认情况下，[!DNL Target]不限制可以发出[!DNL Target]请求并接收[!DNL Target]响应的主机。 当新主机发出请求时，它们会自动工作。 此流程还可以在您不知道或无法预测的不同域上进行测试。 如果要覆盖此默认行为，可以设置或以限制哪些主机可以使用[!DNL Target]。

{{permissions-update}}

若要管理主机，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主机]**。

## 识别主机 {#concept_0D4B43E23AA9408F8B28A57ED754BF65}

要识别主机并将其添加到[!UICONTROL 主机]列表，必须满足以下条件：

* 主机上必须至少存在一个[!DNL Target]请求
* 主机上的页面必须具有以下属性：

  * 精确的at.js引用
  * [!DNL Target]请求或自动生成的全局[!DNL Target]请求

* 必须在浏览器中查看具有[!DNL Target]请求的页面

查看页面后，该主机将列在[!UICONTROL 主机]列表中，允许您在环境中管理该主机，并预览和启动活动和测试。

>[!NOTE]
>
>其中包含所有个人开发服务器。

将某个主机添加到“[!UICONTROL 主机]”列表后，请确保该主机已被识别。

1. 单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主机]**。
1. 如果您的主机不在列表中，请刷新浏览器。

   默认情况下，新识别的主机将放在[!UICONTROL 生产]环境中。 [!UICONTROL 生产]环境是最安全的环境，因为它不允许从这些主机查看非活动的活动。

1. （视情况而定）单击&#x200B;**[!UICONTROL 移动]**&#x200B;图标（![移动图标](/help/main/assets/icons/MoveTo.svg)）以将主机移动到[!UICONTROL 开发]、[!UICONTROL 暂存]或其他环境中。

>[!NOTE]
>
>无法删除[!UICONTROL 生产]环境，即使对其重命名也是如此。 我们假定在此环境中可以提供最终的活动和测试。 该环境默认不允许查看不活跃的营销活动。

## 对主机列表进行排序或搜索 {#section_068B23C9D8224EB78BC3B7C8580251B0}

要对[!UICONTROL 主机]列表进行排序，请单击任意列标题（[!UICONTROL 名称]、[!UICONTROL 环境]或[!UICONTROL 上次请求时间]）以对列表进行升序或降序排序。

要搜索[!UICONTROL 主机]列表，请在[!UICONTROL 搜索主机]框中键入搜索词。

## 创建允许列表以指定有权向[!DNL Target]发送[!DNL Target]请求的主机。 {#allowlist}

您可以创建一个允许列表，指定有权向[!DNL Target]发送[!DNL Target]请求的主机（域）。 所有其他生成请求的主机都会收到一个注释掉的授权错误响应。 默认情况下，任何包含[!DNL Target]请求的主机都会在[!UICONTROL 生产]环境中向[!DNL Target]进行注册，它们有权访问所有活跃的已批准活动。 如果不希望使用此方法，您可以改为使用来记录有权发出[!DNL Target]请求并接收[!DNL Target]内容的特定主机。 所有主机继续显示在[!UICONTROL 主机]列表中，并且环境仍可用于对这些主机进行分组并为每个主机分配不同的级别，例如该主机是否可以看到活动和/或非活动的活动。

要创建允许列表，请执行以下操作：

1. 从[!UICONTROL 主机]列表中，单击&#x200B;**[!UICONTROL 授权主机]**。
1. 启用&#x200B;**[!UICONTROL 为内容交付启用授权的主机]**&#x200B;切换开关。
1. 根据需要在&#x200B;**[!UICONTROL 主机包含]**&#x200B;框中添加所需的主机。

   可列出多个主机，每个主机单独占一行。

1. 在&#x200B;**[!UICONTROL Host does not contains]**&#x200B;框中添加所需的主机（如果需要）。

   可列出多个主机，每个主机单独占一行。

1. 单击&#x200B;**[!UICONTROL 保存]**。

如果对未授权的主机发出[!DNL Target]请求，则该调用将做出响应： `/* no display - unauthorized mbox host */`。

>[!IMPORTANT]
>
>**安全最佳实践**：如果您使用[!DNL Target]的ubox功能，此还将控制[重定向器](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=zh-Hans){target=_blank}可以导航到的域列表。 确保在实施中使用ubox时添加要重定向到的任何域。 如果未指定允许列表，[!DNL Adobe]将无法验证重定向URL并防止潜在的恶意重定向。
>
>允许列表的优先级高于环境。 在使用“主机”功能之前清除所有主机，然后只有由“主机”允许列表允许的主机才会显示在主机列表中。 然后，您可以将主机移到所需的环境中。

有时，您的环境中会显示来自其他网站的域。 如果某个域调用at.js，则该域会显示在列表中。 例如，如果某人将您的一个网页复制到其服务器，那么该域便会显示在您的环境中。 您也可以看到来自蜘蛛引擎、语言翻译网站或者本地磁盘驱动器的域名。

如果 `mboxHost` 在 API 调用中进行传递，则会为传入的环境记录转化。 如果未传递任何环境，则调用中的主机默认为[!UICONTROL 生产]。

您还可以通过在[!UICONTROL Host Does Not Contain]框中添加所需的主机来创建一个阻止列表，以指定不能向[!DNL Target]发送[!DNL Target]请求的主机（域）。

>[!NOTE]
>
>[!UICONTROL 授权的主机]列表同时用于[!DNL Target]主机和默认重定向主机。 添加所有已批准使用[!DNL Adobe Target] JavaScript SDK (at.js) *和*&#x200B;所有在ubox默认重定向URL中使用的现有域。 将来，向允许列表中添加任何新的相似域。

## 删除主机 {#section_F56355BA4BC54B078A1A8179BC954632}

如果您不再需要某个主机，您可以删除该主机。

1. 从[!UICONTROL 主机]列表中，单击&#x200B;**[!UICONTROL 删除]**&#x200B;图标（![删除图标](/help/main/assets/icons/DeleteOutline.svg)）。
1. 单击&#x200B;**[!UICONTROL 删除]**&#x200B;以确认删除。

>[!NOTE]
>
>如果有人浏览到主机上包含[!DNL Target]请求的页面，则该主机将再次列出。

## 主机故障诊断 {#concept_B3D7583FA4BB480382CC7453529FE1B7}

如果遇到主机方面的问题，请尝试使用以下故障诊断提示解决问题：

**主机未出现在您帐户的列表中。**

* 在浏览器中刷新“[!UICONTROL 主机]”页面。
* 确认[!DNL Target]请求正确，包括at.js引用。
* 尝试浏览到主机上的[!DNL Target]请求之一。 主机上可能从未在浏览器中呈现任何[!DNL Target]请求。

**“[!UICONTROL 主机]”列表中出现随机或未知的域。**

如果从某个域向[!DNL Target]发出请求，则该域会显示在此列表中。 您常常可以看到来自蜘蛛引擎、语言翻译网站或者本地磁盘驱动器的域。 如果列出的域不是您的团队所使用的域，则可以单击“[!UICONTROL 删除]”将其移除。

**我的[!DNL Target]请求返回/&#42;无显示 — 未授权的mbox主机&#42;/.**

如果对未授权的主机发出[!DNL Target]请求，则该请求将以/&#42; no display - unauthorized mbox host &#42;/进行响应。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
