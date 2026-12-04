---
keywords: 添加用户;管理用户;用户权限
description: 了解如何使用[!DNL Adobe Admin Console]管理[!DNL Adobe Target Standard]中的用户及其权限和权限。
title: 管理用户
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# 管理用户 {#manage-users}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何辨别哪些用户管理指令适用于组织，以及如何在[!DNL Adobe Admin Console]中为[!DNL Target Standard]添加用户、创建用户组以及分配角色和权限。

>[!ENDSHADEBOX]

在[!DNL Adobe Admin Console]中添加用户并管理其权限。 说明取决于组织的许可证： [!DNL Target Standard]管理用户，而[!DNL Target Premium]管理企业&#x200B;**[!UICONTROL 属性]**&#x200B;和&#x200B;**[!UICONTROL 权限]**。

{{permissions-update}}

>[!NOTE]
>
>**[!UICONTROL 属性]**&#x200B;和&#x200B;**[!UICONTROL 权限]**&#x200B;功能作为[!DNL Target Premium]解决方案的一部分提供。 如果没有 [!DNL Target Premium] 许可证，它们将无法在 [!DNL Target Standard] 中使用。 有关高级[!DNL Target] Premium功能的详细信息，请参阅[Target Premium](/help/main/c-intro/intro.md#premium)。

## 适用哪些说明 {#license}

要确定组织是拥有Standard许可证还是拥有Premium许可证，请单击[!DNL Target] UI顶部的&#x200B;**[!UICONTROL 管理]**&#x200B;链接：

| 许可 | [!DNL Target] UI中的选项卡 | 说明 |
|---|---|---|
| [!DNL Target Standard] | 出现&#x200B;**[!UICONTROL 用户]**&#x200B;选项卡（**[!UICONTROL 管理]** > **[!UICONTROL 用户]**）。 **[!UICONTROL 属性]**&#x200B;选项卡未出现（**[!UICONTROL 管理]** > **[!UICONTROL 属性]**）。 | 按照本页以下部分中的说明在[!DNL Adobe Admin Console]中添加用户和分配权限。 |
| [!DNL Target Premium] | 出现&#x200B;**[!UICONTROL 属性]**&#x200B;选项卡（**[!UICONTROL 管理]** > **[!UICONTROL 属性]**）。 **[!UICONTROL 用户]**&#x200B;选项卡未显示（**[!UICONTROL 管理]** > **[!UICONTROL 用户]**）。 | 按照[企业用户权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)和[配置企业权限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)中的说明在[!DNL Adobe Admin Console]中添加用户和分配权限。 |

下图显示了[!DNL Target Premium]帐户的&#x200B;**[!UICONTROL 管理]**&#x200B;页面：

![“管理”选项卡](/help/main/administrating-target/assets/premium.png)

## [!DNL Target Standard]中的用户 {#standard-users}

[!DNL Target Standard]帐户的用户和权限在[!DNL Adobe Admin Console]中进行管理。 [!DNL Target] UI列出了当前用户，但在Admin Console中添加和管理了用户。

有关管理用户和权限的详细信息，请参阅[管理产品和配置文件](https://helpx.adobe.com/cn/enterprise/using/manage-products-and-profiles.html)。

开始使用[!DNL Adobe Target]时，[!DNL Adobe Experience Cloud]帐户中会预填充ID（以Adobe.com结尾）。 这些ID是[!DNL Adobe]团队的成员，以便他们能够协助处理新帐户和使用[!DNL Adobe Target]。 要获取帮助，请按常规方式联系Adobe团队。

默认情况下，所有[!DNL Target]用户最初都具有&#x200B;**[!UICONTROL 观察者]**&#x200B;权限。

管理员用户在&#x200B;**[!UICONTROL 用户]**&#x200B;列表中标识。 要更改访问级别，请联系其中一个系统管理员用户。

## 在[!DNL Target]中查看用户信息 {#view-users}

[!DNL Target] UI列出了当前用户，包括他们在每个工作区和电子邮件地址中的角色。 要查看&#x200B;**[!UICONTROL 用户]**&#x200B;页面，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 用户]**。

>[!NOTE]
>
>要管理现有用户或添加新用户，请使用&#x200B;**[!UICONTROL Adobe Admin Console]**，如以下部分所述。

## 访问 [!DNL Adobe Admin Console] {#access}

在[!DNL Adobe Admin Console]中执行管理用户的任务。 要访问该控制台，请执行以下操作：

1. 使用下列方法之一：
   * 在[!DNL Target]内，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 用户]** > **[!UICONTROL 用户管理]**。
   * 转到[https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)，然后使用Adobe ID登录（如果尚未登录）。
1. 如果多个组织存在对[!DNL Admin Console for Enterprise]的访问权限，请单击顶部导航栏右角的用户头像，然后选择所需的组织。

## 添加用户 {#add-users}

必须在 [!DNL Adobe Admin Console for Enterprise] 中执行所有用户管理。 [!DNL Target]中的所有现有用户都将从[!DNL Target]迁移到[!DNL Admin Console for Enterprise]。

1. [在Admin Console](#access)中，单击&#x200B;**[!UICONTROL 用户]** > **[!UICONTROL 用户]**&#x200B;以创建新用户或编辑现有用户。
1. 按照[在Experience Cloud中管理用户和组](https://helpx.adobe.com/cn/enterprise/help/users.html)中的说明操作。

## 创建用户组 {#user-groups}

可以创建用户组，例如开发人员、分析人员、营销人员、执行人员等，然后可以在多个[!DNL Adobe]产品和工作区之间分配权限。 为团队成员分配跨不同[!DNL Adobe]产品的所有适当权限与将团队成员添加到特定用户组一样简单。

1. [在Admin Console](#access)中，单击&#x200B;**[!UICONTROL 用户]** > **[!UICONTROL 用户组]**&#x200B;以创建新用户组或编辑现有用户组。
1. 按照[在Experience Cloud中管理用户和组](https://helpx.adobe.com/cn/enterprise/help/users.html)中的说明操作。

## 指定角色和权限 {#roles-permissions}

只有系统管理员才能在 [!DNL Target] 中设置用户角色。 例如，**[!UICONTROL Standard]**&#x200B;审批者用户如果没有[!DNL Experience Cloud]管理权限，无法将观察者更改为审批者。

系统管理员用户必须将用户添加到系统中。 系统不会自动添加用户。 [!DNL Experience Cloud] 向他们发送电子邮件来邀请，并且用户必须先确认其电子邮件地址，然后才能注册帐户。

>[!NOTE]
>
>要在[!DNL Target]中查看活动，必须将用户直接分配到至少具有&#x200B;**[!UICONTROL 观察者]**&#x200B;角色的工作区。 仅通过用户组进行分配是不够的。 通常建议授予用户访问默认工作区的权限。

1. [在Admin Console](#access)中，单击&#x200B;**[!UICONTROL 产品]**，然后选择所需产品的名称。
1. 单击所需工作区（例如，默认工作区）。

   **[!UICONTROL 用户]**&#x200B;选项卡显示该工作区中的所有用户。

1. 使用&#x200B;**[!UICONTROL 产品角色]**&#x200B;列中每个用户的下拉列表，Select所需的权限角色（**[!UICONTROL 审批者]**、**[!UICONTROL 编辑者]**、**[!UICONTROL 观察者]**&#x200B;或&#x200B;**[!UICONTROL 发布者]**）。

   | 角色 | 描述 |
   |---|---|
   | **[!UICONTROL 审批者]** | 可以创建、编辑，以及激活或停止活动。 |
   | **[!UICONTROL 编辑者]** | 可以在活动激活前创建和编辑活动，但不能批准启动活动。 |
   | **[!UICONTROL 观察者]** | 可以查看活动，但不能创建或编辑活动。 |
   | **[!UICONTROL 发布者]** | 与&#x200B;**[!UICONTROL 观察者]**&#x200B;角色类似（可以查看活动，但不能创建或编辑活动）。 但是，**[!UICONTROL 发布者]**&#x200B;角色具有激活活动的附加权限。 |

有关详细信息，请参阅[在Admin Console中管理产品权限和角色](https://helpx.adobe.com/cn/enterprise/help/manage-permissions-and-roles.html)。

## 用户管理疑难解答 {#troubleshoot-user-management}

本节介绍在[!DNL Target]中管理用户时可能发生的问题以及发生的原因。

* **受邀用户未显示在用户列表中。**

  被邀请到[!DNL Target]的用户未显示在&#x200B;**[!UICONTROL 用户]**&#x200B;列表中（**[!UICONTROL 管理]** > **[!UICONTROL 用户]**），除非该用户使用其[!DNL Adobe Experience Cloud]帐户登录，然后登录到[!DNL Target Standard]或[!DNL Target Premium]。

## 培训视频 {#training-video}

+++ 如何配置Adobe Target工作区

涵盖以下主题：

* 从 Adobe Target 界面访问 Adobe Admin Console（三种方式）
* 在Adobe Admin Console中配置工作区：
  * 向工作区添加用户
  * 向工作区添加属性
* 了解默认工作区

[!DNL Target] **[!UICONTROL 管理]**&#x200B;菜单UI（以前称为&#x200B;**[!UICONTROL 安装程序]**）已重新设计，以提供更好的性能、缩短发布新功能时所需的维护时间并改善整个产品的用户体验。 以下视频中的信息通常正确，但各个选项所处的位置可能略有不同。 更新后的视频很快就会发布。

>[!VIDEO](https://video.tv.adobe.com/v/3421729?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
