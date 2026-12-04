---
keywords: 添加用户;项目;用户组;属性;工作区;管理属性;属性;at_property;角色;权限
description: 了解如何将用户添加到Adobe Target；创建工作区、用户组和属性；更新实施；以及指定角色和权限。
title: 配置企业权限
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# 配置企业权限 {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何添加用户、创建工作区、用户组和属性、使用`at_property`参数更新实现，以及为[!DNL Target Premium]指定角色和权限。

>[!ENDSHADEBOX]

创建属性和分配用户角色和权限涉及[!DNL Adobe Admin Console for Enterprise]和[!DNL Target] UI中的任务。 下表按这些任务的执行顺序列出了这些任务。 后面的部分介绍了每个任务。

>[!NOTE]
>
>“属性和权限”功能作为 [Target Premium](/help/main/c-intro/intro.md#premium) 解决方案的一部分提供。 如果没有 [!DNL Target Premium] 许可证，它们将无法在 [!DNL Target Standard] 中使用。

| 任务 | 执行位置 |
|---|---|
| [步骤1：添加用户（可选）](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [步骤2：创建工作区（产品配置文件）](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [步骤3：创建用户组（可选）](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [步骤4：创建属性](#create-properties) | [!DNL Target] 用户界面 |
| [步骤5：更新实现以包含`at_property`参数](#update-implementation) | [!DNL Adobe Experience Platform]中的[!DNL Target] UI、at.js函数或标记 |
| [步骤6：指定角色和权限](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## 访问 Admin Console {#access-console}

在[!DNL Adobe Admin Console for Enterprise]中执行的任务需要访问控制台：

1. 使用下列方法之一：
   * 在[!DNL Adobe Target]中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 属性]** > **[!UICONTROL 将属性分配给工作区]**。
   * 转到[https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/)，然后使用Adobe ID登录（如果尚未登录）。
1. 如果多个组织存在对[!DNL Admin Console for Enterprise]的访问权限，请单击顶部导航栏右角的用户头像，然后选择所需的组织。

## 步骤1：添加用户（可选） {#add-users}

使用新的&#x200B;**[!UICONTROL 属性]**&#x200B;功能时，必须在[!DNL Adobe Admin Console for Enterprise]中执行所有用户管理。 [!DNL Target]中的所有现有用户都将从[!DNL Target]迁移到[!DNL Admin Console for Enterprise]。

1. [在Admin Console](#access-console)中，单击页面顶部的&#x200B;**[!UICONTROL 用户]**&#x200B;选项卡> **[!UICONTROL 添加用户]**&#x200B;以创建新用户或编辑现有用户。
1. 按照[在Experience Cloud中管理用户和组](https://helpx.adobe.com/cn/enterprise/help/users.html)中的说明操作。

## 步骤2：创建工作区（产品配置文件） {#create-workspace}

工作区（产品配置文件）允许组织为一组特定用户分配一组特定属性。 工作区在许多方面与 [!DNL Analytics] 中的报表包相似。

组织可以通过以下方式开始利用企业权限功能：在[!DNL Admin Console]内创建新工作区，将[!DNL Target]属性分配给这些工作区，并将用户从“默认Workspace”配置移动到这些新的访问受限工作区。 客户可以使用这些工作区按地区、业务部门、网站区域或他们选择的任何其他方法为不同的团队划分访问权限。 用户可以包含在多个工作区中，甚至可以在每个工作区拥有不同的角色。

1. 在[!DNL Admin Console]中，单击&#x200B;**[!UICONTROL 产品]**，然后选择所需产品的名称。

   ![工作区](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 创建所需的工作区（产品配置文件）：

   * **默认访问：**&#x200B;所有现有活动都将合并到一个名为“默认访问”的项目中。 这不会对客户产生任何影响。 所有用户角色和功能都将与此更改之前完全相同。

     通过 [!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] 和 [!DNL Target Classic] 创建的所有活动也将包含在“默认访问”工作区中。 当前无法将项目从“默认访问”移动到其他项目。

   * **新工作区（产品配置文件）：**&#x200B;要开始利用新权限功能，请在[!DNL Admin Console for Enterprise]内创建新工作区，并将[!DNL Target]属性分配给工作区。

1. 按照[创建和管理产品配置](https://helpx.adobe.com/cn/enterprise/help/manage-products-and-configurations.html)中的说明进行操作。

>[!NOTE]
>
>请参阅本文末尾的培训视频，以了解有关配置工作区的更多信息。

### 获取工作区ID {#workspace-id}

必须传递工作区ID才能使用[Target API](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=zh-Hans){target=_blank}中的企业权限。

1. 在[Adobe Admin Console](https://adminconsole.adobe.com)中，单击&#x200B;**[!UICONTROL 产品]**&#x200B;选项卡，然后单击左侧菜单中的产品以显示PLC （工作区）列表。
1. 单击所需的PLC（工作区），然后在URL中找到“配置文件”ID，如下所示。

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## 第3步：创建用户组（可选） {#create-user-groups}

可以创建用户组，例如开发人员、分析人员、营销人员、执行人员等，然后可以在多个Adobe产品和工作区之间分配权限。 为新的团队成员分配跨不同Adobe产品的所有适当权限，就像将团队成员添加到特定用户组一样简单。

1. 在Admin Console中，单击页面顶部的&#x200B;**[!UICONTROL 用户]**&#x200B;选项卡> **[!UICONTROL 用户组]**&#x200B;以创建新用户组或编辑现有用户组。
1. 按照[管理产品配置的用户和组](https://helpx.adobe.com/cn/enterprise/help/manage-products-and-configurations.html)中的说明操作。

## 步骤4：创建属性 {#create-properties}

通过添加特定名称/值对作为参数，并将任何调用（[!DNL Target]调用、API调用等）添加到[!DNL Target]来启用属性。 属性属于特定的渠道（Web、移动设备、电子邮件和 API/其他）。

1. 在[!DNL Target]中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 属性]**&#x200B;以显示&#x200B;**[!UICONTROL 属性]**&#x200B;列表。
1. 单击&#x200B;**创建属性**，然后填写以下字段：

   * **属性名称（必需）：**&#x200B;为属性指定一个描述性名称。
   * **描述：**&#x200B;为属性指定可选描述。
   * **渠道：**&#x200B;为属性选择所需的渠道：Web、移动设备应用程序、电子邮件或其他/API（例如机顶盒或 PlayStation 游戏机）。

1. 单击&#x200B;**[!UICONTROL 复制]**&#x200B;以将代码复制到剪贴板。 此代码用于[步骤5：更新实现以包含at_property参数](#update-implementation)。
1. 完成后单击&#x200B;**[!UICONTROL 保存]**。

>[!NOTE]
>
>请参阅本文末尾的培训视频，以了解有关创建资产的更多信息。

## 步骤5：更新实施以包含at_property参数 {#update-implementation}

要使用[!DNL Target]用户权限功能，必须将`at_property`参数添加到任何点击[!DNL Target]的调用（[!DNL Target]调用、API调用等）中。

要获取`at_property`参数代码，请执行以下操作：

1. 使用在[步骤4：创建属性](#create-properties)中复制到剪贴板的实现代码。 如果该代码不可用，请再次获取它：

   1. 在[!DNL Target]中，单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 属性]**&#x200B;以显示&#x200B;**[!UICONTROL 属性]**&#x200B;列表。
   1. 将鼠标指针悬停在要显示的所需属性的&#x200B;**[!UICONTROL 上次更新时间]**&#x200B;列上，然后单击&#x200B;**[!UICONTROL 代码]**&#x200B;图标（![代码图标](/help/main/assets/icons/Code.svg)）。

      ![属性悬停代码](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. 右键单击高亮显示的实施代码以将其复制到剪贴板。

1. 使用在上一步中获得的实现代码更新[!DNL Target]实现。 有几种方法可更新[!DNL Target]实现。 例如，对于网页，可以使用以下方法：

   * **通过[!DNL Adobe Experience Platform]：**&#x200B;内标记中的“自定义参数”了解更多信息，请参阅[添加Mbox参数](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=zh-Hans#add-mbox-params)。
   * **通过targetPageParamsAll()函数：**&#x200B;将以下代码置于`<head>`标记中的at.js引用上方。

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     有关如何使用at.js完成此操作的更多信息，请参阅[targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}。

## 步骤6：指定角色和权限 {#specify-roles}

1. 在Admin Console中，单击&#x200B;**[!UICONTROL 产品]**，然后选择所需产品的名称。

   ![工作区](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 单击所需配置文件的名称（例如，默认Workspace）。

   ![默认工作区](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. 单击&#x200B;**[!UICONTROL 用户]**。 **[!UICONTROL 用户]**&#x200B;选项卡显示该工作区中的所有用户。

   ![配置用户](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. 使用&#x200B;**[!UICONTROL 产品角色]**&#x200B;列中每个用户的下拉列表，Select所需的权限角色（审批者、编辑者、观察者或发布者）。 有关每个角色的描述，请参阅[术语和定义](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。

有关详细信息，请参阅[在Admin Console中管理产品权限和角色](https://helpx.adobe.com/cn/enterprise/help/manage-permissions-and-roles.html)。

## 培训视频 {#training-videos}

以下视频包含有关本文中所讨论概念的详细信息。

>[!NOTE]
>
>[!DNL Target] **[!UICONTROL 管理]**&#x200B;菜单UI（以前称为&#x200B;**[!UICONTROL 安装程序]**）已重新设计，以提供更好的性能、缩短发布新功能时所需的维护时间并改善整个产品的用户体验。 以下视频中的信息通常正确，但各个选项所处的位置可能略有不同。 更新后的视频很快就会发布。

+++ 如何配置Adobe Target工作区(6:55)

以下视频说明了如何创建工作区：

* 从 Adobe Target 界面访问 Adobe Admin Console（3 种方式）
* 在Adobe Admin Console中配置工作区：
  * 向工作区添加用户
  * 向工作区添加属性
* 了解默认工作区

>[!VIDEO](https://video.tv.adobe.com/v/3421729?captions=chi_hans)

+++

+++ 如何在Adobe Target中创建资产(3:05)

本视频涵盖以下主题：

* 如何在 [!DNL Adobe Target] 界面中创建属性
* 如何生成要包含在资产实施中的资产令牌
* 三种实施方法：
  * Web
  * 移动设备应用程序
  * 电子邮件、机顶盒或API调用

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
