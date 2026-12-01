---
keywords: target用户界面；用户界面；ui；公告；事件；通知
description: 熟悉用户界面并查找更深入的信息的链接，以帮助您充分利用[!DNL Target]。
title: 如何使用[!DNL Target] UI？
feature: Overview
role: User
level: Beginner
exl-id: ce4c72b2-b635-406b-9830-650816445a64
TQID: 'https://experienceleague.adobe.com/oO4N94r8-ZP3Et-P0b-31zl3apkEhqlJLJUUOQmFGAg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 23%
---
# 了解 [!DNL Target] UI

该用户界面按符合逻辑并且便于用户使用的形式进行排列，以帮助您充分利用 [!DNL Adobe Target]。 以下简要概述可帮助您熟悉[!DNL Target]，并提供更深入的信息和分步说明的链接。

{{updated-ui}}

## [!DNL Target]用户界面标题

[!DNL Target] UI顶部的标题包含选项卡和选项，可帮助您导航解决方案的不同功能。 您还可以切换组织和[!DNL Adobe Experience Cloud]解决方案，如果您是Beta计划的成员，则可以提供反馈，访问AI助手，获取帮助和通知，管理您的[!DNL Adobe]配置文件，以及注销[!DNL Target]。

![Target 标题](/help/main/c-intro/assets/target-header.png)

左侧的选项卡允许您访问[!DNL Target]的各种功能，稍后将对此进行讨论。 在讨论这些选项卡之前，我们先来讨论右侧的选项。

### [!UICONTROL 组织]

*组织*&#x200B;是一个实体，管理员从中可配置组和用户，并控制 [!DNL Adobe Experience Cloud] 中的单点登录。 组织的作用类似于一个衔接所有 [!DNL Experience Cloud] 产品和解决方案的登录公司。 大多数情况下，组织即是您的公司名称。 但是，公司可以具有多个组织。

如果您的公司有多个组织，请从[!UICONTROL 组织]下拉列表中Select所需的组织：

![“组织”下拉列表](/help/main/c-intro/assets/organizations.png)

### [!UICONTROL Beta反馈]

（视情况而定）如果您是官方[!DNL Target] Beta计划的成员，则可能会看到[!UICONTROL Beta反馈]图标。

![Beta反馈图标](/help/main/c-intro/assets/beta-feedback.png)

提供反馈的说明，包括适用的文件或屏幕截图，以及任何其他详细信息（如有必要），然后单击&#x200B;**[!UICONTROL 提交]**。

### [!DNL Coworker]

（视情况而定）如果您的组织已授予您使用[!DNL Coworker]的权限，请单击[!DNL Coworker]图标。

有关详细信息，请参阅[Adobe Target的同事技能](/help/main/c-intro/coworker-skills.md)。

### 帮助

通过单击[!UICONTROL 帮助]图标（![帮助图标](/help/main/assets/icons/HelpOutline.svg)），您可以访问信息、视频、博客等以帮助您更有效地使用[!DNL Target]。 您可以创建支持工单、查找支持电话号码、通过Twitter提问或提供有关[!DNL Target]的反馈以使我们了解[!DNL Target]团队的情况。

![帮助](/help/main/c-intro/assets/help.png)

### 请求、通知和公告 {#notifications-announcements}

[!UICONTROL 请求]、[!UICONTROL 通知]和[!UICONTROL 公告]面板帮助您及时了解[!DNL Adobe Target]的所有最新信息。 主动通知帮助您及时了解[!DNL Adobe Experience Cloud]解决方案和[!DNL Target]事件的状态。 主动公告提醒您发生断电事件和维护事件。

单击标题中的[!UICONTROL 通知]图标（![通知图标](/help/main/assets/icons/Bell.svg)）以查看通知：

该面板包含[!UICONTROL 请求]、[!UICONTROL 通知]和[!UICONTROL 公告]的选项卡。

![通知](assets/notifications.png)

以下部分包含有关每个选项卡以及如何配置通知和公告的信息：

#### [!UICONTROL 个请求]

在[!UICONTROL 请求]面板中接收有关[!DNL Adobe]产品和解决方案、您与其他用户的协作以及其他相关更新的重要信息。

当有人向您发送批准对象或授予对象访问权限的请求时，该请求显示在[!UICONTROL 请求]面板中。

#### 通知 {#notifications}

[!DNL Target]事件通知包括以下内容：

* **活动**:批准或停用活动时（手动或达到活动开始或结束日期时），所有活动类型的通知。 通知包含带有活动概述页面链接的活动的名称。

  通知是可配置的，默认情况下由[!DNL Target Premium]帐户的活动工作区中的产品管理员、发布者和批准者接收。 对于[!DNL Target Standard]帐户，所有发布者和批准者都会收到通知。

  通知的格式与以下示例类似：

  * `Activity {target.activity.name} has been activated`

  * `Activity {target.activity.name} has been deactivated`

* **配置文件脚本**：手动或由[!DNL Target]激活或停用配置文件脚本时的通知。

  通知是可配置的，默认情况下由[!DNL Target Premium]和[!DNL Target Standard]帐户的产品管理员和批准者接收。

  通知的格式与以下示例类似：

  * `Profile Script {target.profileScript.name} has been activated`
  * `Profile Script {target.profileScript.name} has been deactivated`

* **Recommendations馈送**：手动或由[!DNL Target]激活或停用[!DNL Recommendations]馈送时的通知。 当[!DNL Recommendations]馈送失败时，也会发送通知。

  通知是可配置的，默认情况下由[!DNL Target Premium]帐户的产品管理员和批准者接收。 [!DNL Recommendations]是[!DNL Target Premium]功能，在[!DNL Target Standard]中不可用。

  通知的格式与以下示例类似：

  * `Feed  {target.feed.name} has been activated`
  * `Feed {target.feed.name} has been deactivated`
  * `Feed {target.feed.name} has failed`
  * `Feed {target.feed.name} has failed to import from source`

您可以将单个通知标记为已读，方法是将鼠标悬停在所需通知上，然后单击[!UICONTROL 标记为已读] （ ![标记为已读图标](/help/main/assets/icons/CheckmarkCircle.svg) ）图标。 单击面板底部的[!UICONTROL 标记为已读]或[!UICONTROL 查看全部]，可将所有通知标记为已读或查看所有通知。

您也可以将鼠标悬停在通知上，单击[!UICONTROL 暂停] （![暂停图标](/help/main/assets/icons/Clock.svg) ）图标，以再次设置要接收通知的提醒。 然后，您可以选择您希望收到通知的时间：5分钟、15分钟、1小时或明天。

#### 公告

主动公告提醒您发生断电事件和维护事件。

在[Adobe Status](https://status.adobe.com/)页面上可找到更深入的信息。

### 配置通知和公告

要编辑通知首选项，请执行以下操作：

1. 单击[!UICONTROL 编辑首选项] （![编辑首选项图标](/help/main/assets/icons/Setting.svg) ）图标，然后单击左边栏中的&#x200B;**[!UICONTROL 通知]**。
1. 在&#x200B;**[!UICONTROL Target]**&#x200B;下，选择通知方式：

   * [!UICONTROL 应用程序内]
   * [!UICONTROL 电子邮件]
   * [!DNL Slack]

1. Select中您想要视为高优先级的类别。

   >[!NOTE]
   >
   >[!UICONTROL 新版本]和内容]的[!UICONTROL 更新是唯一适用于[!DNL Target]的通知类别。 其他类别适用于其他[!DNL Adobe]解决方案。

1. Select您希望在浏览器中显示警报的通知。

   这些警报会出现在浏览器的右上角几秒钟。 您可以选择查看高优先级类别、所有类别或隐藏所有通知弹出窗口。 您还可以配置是否希望通知保持可见状态，直到关闭它们，或者可以配置通知持续时间。

1. Select您希望接收通知电子邮件的频率：

   * [!UICONTROL 不发送电子邮件]
   * [!UICONTROL 即时通知]
   * [!UICONTROL 每日摘要]
   * [!UICONTROL 每周摘要]

1. 为工作区配置Slack通知。

### 应用程序切换器

通过应用程序切换器，可快速访问您有权访问的 [!DNL Adobe Experience Cloud] 解决方案。

![应用程序切换器](/help/main/c-intro/assets/apps.png)

### Profile

单击您的个人档案头像以编辑您的 [!DNL Adobe Experience Cloud] 首选项或退出 [!DNL Target]。 还可访问或编辑您的 [!DNL Adobe] 个人档案。

![个人档案头像](/help/main/c-intro/assets/change-language.png)

现在，让我们讨论[!DNL Target]标题左侧的选项卡。

## 活动

打开[!DNL Target]时，**[!UICONTROL 活动]**&#x200B;列表是默认视图。 您可以从此页面创建活动并管理现有活动。

有关[!DNL Target]中可用的活动类型的深入信息以及要详细了解[!UICONTROL 活动]列表的用户界面，请参阅[活动](/help/main/c-activities/activities.md)。

## 受众

单击&#x200B;**[!UICONTROL 受众]**&#x200B;选项卡以显示[!UICONTROL 受众]列表，您可以在其中创建受众和管理现有受众。

受众是指一组看到定位活动的相似活动参加者。 受众是具有相同特征的一组人员，例如新访客、回访访客或来自中西部的回访访客。 通过[!UICONTROL 受众]功能，您可以将不同的内容和体验定位到特定的受众，即在适当的时间向适当的人员展示恰当的信息，从而优化您的数字营销。 如果将访客视为目标受众的一部分，则 [!DNL Target] 根据在活动创建期间定义的标准决定要显示何种体验。

有关[!DNL Target]中受众类型的深入信息以及要详细了解[!UICONTROL 受众]列表的用户界面，请参阅[创建受众](/help/main/c-target/c-audiences/create-audience.md)。

## 产品建议

单击&#x200B;**[!UICONTROL 选件]**&#x200B;选项卡以显示[!UICONTROL 选件]列表，从中可创建体验和选件以及管理现有体验和选件。

体验可以是一个页面、整个网页、可能形成购买漏斗的一组页面或一些其他逻辑序列的页面上的一个产品建议、图像、文本、按钮、视频，以及这些不同元素的组合。 它还可以是语音助手的回复、客户服务脚本，甚至是饮料机中提供的独特口味。 您可以在 [!DNL Target] 活动中测试或个性化体验。

有关[!DNL Target]中选件类型的深入信息以及要详细了解[!UICONTROL 选件]列表的用户界面，请参阅[选件](/help/main/c-experiences/c-manage-content/manage-content.md)。

## 推荐

单击&#x200B;**[!UICONTROL 推荐]**&#x200B;选项卡以访问[!DNL Target Recommendations]。

>[!NOTE]
>
>[!UICONTROL 推荐]活动作为[!DNL Target Premium]解决方案的一部分提供。 在没有[!DNL Target Premium]许可证的[!DNL Target Standard]中，[!UICONTROL 推荐]活动不可用。 有关详细信息，请参阅“Target 简介”**&#x200B;中的 [Target Premium](/help/main/c-intro/intro.md#premium)。

“[!UICONTROL 推荐]”活动可根据以往用户活动或其他算法自动显示客户可能感兴趣的产品或内容。 “推荐”有助于引导客户查看在其他情况下他们可能不知道的相关项目。

有关[!DNL Target]中[!UICONTROL 推荐]的深入信息以及有关[!UICONTROL 推荐]用户界面的详细信息，请参阅[推荐](/help/main/c-recommendations/recommendations.md)。

## 管理

单击&#x200B;**[!UICONTROL 管理]**&#x200B;选项卡以访问[!UICONTROL 管理]页面。

通过[!UICONTROL 管理]页面可管理[!DNL Target]，包括[!UICONTROL 可视化体验编辑器] (VEC)、报表、[!DNL Scene7]配置、实现、主机、环境、响应令牌、用户和推荐的配置设置。

有关更深入的信息以及要详细了解用户界面的，请参阅[管理 Target 概述](/help/main/administrating-target/administrating-target.md)。

## 可视化体验编辑器 (VEC)

除了[!DNL Target] UI之外，您还应熟悉VEC UI。 有关详细信息，请参阅[[!DNL Visual Experience Composer] 选项](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-understand-the-target-ui.md}}
