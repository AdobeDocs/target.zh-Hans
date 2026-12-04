---
keywords: 工作区；管理属性；权限；产品配置；产品配置文件；角色；项目；观察者；编辑者；审批者；发布者
description: 了解如何创建单独的工作区（产品配置文件），然后为各个页面、属性或网站为用户分配不同的角色和权限。
title: 企业用户权限
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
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
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# 企业用户权限 {#enterprise-permissions}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Target Premium]中企业用户权限的工作方式：术语、权限模型、示例方案、警告和常见问题的解答。

>[!ENDSHADEBOX]

>[!NOTE]
>
>**[!UICONTROL 属性和权限]**&#x200B;功能作为[!DNL Target] Premium解决方案的一部分提供。 如果没有 [!DNL Target] Premium 许可证，它们将无法在 [!DNL Target] Standard 中使用。
>
>[!DNL Target]实现可以使用任何版本的at.js或[!DNL Adobe Experience Platform Web SDK]。

企业用户权限是一种正式管理企业范围用户对[!DNL Adobe Target]访问权限的方法。 将用户添加到[!DNL Target]，根据其角色分配权限，并根据不同的部门、全局位置、渠道和其他逻辑分组为团队创建工作区。 可以为用户分配&#x200B;**[!UICONTROL 观察者]**、**[!UICONTROL 编辑者]**、**[!UICONTROL 审批者]**&#x200B;或&#x200B;**[!UICONTROL 发布者]**&#x200B;的角色。

{{permissions-update}}

[!DNL Target Premium]客户按照本文和[配置企业权限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)中的说明进行操作。 若要知道哪个许可证适用于组织，请参阅[管理用户](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)。

>[!IMPORTANT]
>
>在继续使用企业权限之前，请阅读[注意事项](#caveats)部分。

## 术语和定义 {#terms}

本文使用了以下术语，想要在[!DNL Target] Premium中使用“属性和权限”功能的用户可能对这些术语比较陌生。

| 术语 | 定义 |
|---|---|
| 属性 | 属性的性质与[!DNL Adobe Experience Platform]中的属性类似，因为它们使用唯一的代码片段来区分它们。 Web资产是一个规则库和一个嵌入代码，它可以是一个或多个域和子域的任意组合。<br><br>通过添加特定名称/值对作为参数，并将任何调用（Target调用、API调用等）添加到[!DNL Target]来启用属性。 属性属于特定渠道（Web、移动设备、电子邮件或 API/其他）。 |
| 工作区（产品配置文件） | 工作区允许组织为一组特定用户分配一组特定属性。 工作区在许多方面与 [!DNL Adobe Analytics] 中的报表包相似。 工作区在[!DNL Adobe Admin Console for Enterprise]中称为&#x200B;**[!UICONTROL 产品配置文件]**。<br><br>用户可以属于多个工作区，甚至可以在每个工作区中具有不同的角色。 通过在工作区之间移动，用户可以拥有[!DNL Adobe Target]的不同视图，这与[!DNL Analytics]用户在报表包之间移动时拥有[!DNL Analytics]的不同视图类似。 工作区可以包含完全不同的受众、代码选件和活动。<br><br>在迁移到新的企业权限模型之前创建的所有受众和活动都将分组到“默认Workspace”中。 通过[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services]和[!DNL Adobe Target Classic]创建的所有活动也是“默认Workspace”的一部分。 |
| 默认工作区 | 在将组织迁移到新的企业权限模型期间，[!DNL Admin Console]中的所有现有工作区（产品配置文件）将合并到名为“默认Workspace”的单个工作区中。 所有用户角色和对所有[!DNL Target]功能的访问权限与迁移前相同。 |
| 用户组 | 可以创建用户组，例如开发人员、分析人员、营销人员和管理人员，然后可以在多个Adobe产品和工作区之间分配权限。 为新的团队成员分配跨不同Adobe产品的所有适当权限，就像将团队成员添加到特定用户组一样简单。 |
| 角色和权限 | 角色和权限决定了用户在[!DNL Target]实施中创建和管理活动所需的访问级别。 下表描述了这些角色。 |
| 渠道 | 渠道是指传递[!DNL Target]活动的内容类型：网页、移动设备应用程序、电子邮件等。 在当前选定工作区中创建活动，且第一个对话框提供渠道选择选项，用于为活动选择所需的渠道：Web、移动设备应用程序、电子邮件或其他/API。 |

>[!IMPORTANT]
>
>请勿删除默认工作区。

在[!DNL Target]中，角色包括：

| 角色 | 描述 |
|---|---|
| **[!UICONTROL 审批者]** | 可以创建、编辑，以及激活或停止活动。 |
| **[!UICONTROL 编辑者]** | 可以在活动激活前创建和编辑活动，但不能批准启动活动。 |
| **[!UICONTROL 观察者]** | 可以查看活动，但不能创建或编辑活动。 |
| **[!UICONTROL 发布者]** | 与&#x200B;**[!UICONTROL 观察者]**&#x200B;角色类似（可以查看活动，但不能创建或编辑活动）。 但是，**[!UICONTROL 发布者]**&#x200B;角色具有激活活动的附加权限。 |

## 权限概述 {#permissions-overview}

以下信息说明了先前在[!DNL Target]中强制执行权限的方式，以及如何通过&#x200B;**[!UICONTROL 属性]**&#x200B;和&#x200B;**[!UICONTROL 权限]**&#x200B;功能强制执行这些权限。

[!DNL Target] **[!UICONTROL 权限]**&#x200B;模型具有以下权限角色：观察者、编辑者和审批者。 本文中的插图中未显示观察者角色。

![permissions_1图像](assets/permissions_1.png)

每个角色的权限级别不同，如[术语和定义](#terms)中所述。

### 以前 {#permissions-previous}

每个用户的角色应用于帐户中包含[!DNL Target]标记的每个页面、属性或网站，如下所示：

![permissions_2图像](assets/permissions_2.png)

### 现在 {#permissions-now}

新的&#x200B;**[!UICONTROL 权限]**&#x200B;功能允许创建不同的项目（在[!DNL Adobe Admin Console for Enterprise]中称为“产品配置文件”）。 项目允许将不同的权限分配给单个用户，这些权限规定该用户对每个项目的访问权限。 这些不同的项目好比 [!DNL Adobe Analytics] 中各个报表包的工作方式。 每个项目都可以拥有其特定用户，而这些用户可以具有适用于一组属性的特定角色。 结果是客户可以根据区域、环境（开发/暂存/生产）、渠道或其他自定义标准限制其用户的查看、编辑和批准访问权限，如下所示：

![权限图像](assets/permissions.png)

例如，某一位特定用户可能在美国网站上具有“批准”访问权限，但在欧洲移动设备应用程序上仅具有“查看”访问权限。 该用户可能无法访问甚至无法查看亚太地区的 Web 和移动设备属性上提供的活动。

新[!DNL Target] **[!UICONTROL 权限]**&#x200B;模型具有相同的三个权限角色（观察者、编辑者和审批者）。 但是，可以为各个页面、属性或网站单独分配用户的权限角色，如下所示：

![permissions_3图像](assets/permissions_3.png)

在此示例中，Jan 拥有美国主页和美国网站的审批者权限，拥有法国网站的观察者权限。

此外，Jan在[!DNL Target]中看不到她无权查看的页面、属性或网站，如下所示：

![permissions_4图像](assets/permissions_4.png)

在此示例中，Jan 无法查看产品页面、俄罗斯网站和职业网站。

## 用例方案 {#use-cases}

以下用例可能有助于了解属性、项目、角色和权限如何通过[!DNL Target]帮助实现营销目标：

### 跨国组织

一个跨国组织可能有一个工作区用于其欧洲网页、属性或网站，而另一个工作区用于其美国网页、属性或网站。 重组后，使用上图中的角色，可以设置类似于以下的工作区和权限：

* **Jan：** Jan是该组织美国网页、属性和网站的卓越中心优化负责人。 她很可能在[!DNL Adobe Experience Cloud]中拥有系统管理员权限。

  在她的角色中，她拥有美国主页和美国网站的审批者权限。 拥有“审批者”权限，她可以创建、编辑、激活或停止活动。

  Jan还会咨询法国的优化团队，因此拥有法国网站的观察者权限，因此她对活动具有只读访问权限。 Jan 可以查看活动，但不能创建或编辑这些活动。

  由于 Jan 不具有允许她查看产品页面、俄罗斯网站或职业网站的角色，因此她无法查看这些网站的活动。

* **Ernie：** Ernie 是该组织的营销经理，负责美国市场的营销工作。

  因为Ernie是组织的新人，并且对[!DNL Target]没什么经验，他具有美国主页、美国网站和产品页面的编辑者权限。 拥有编辑器权限的Ernie可以在活动上线之前创建和编辑活动。 他无法批准启动活动。 具有批准权限的用户（例如Jan）必须先批准该活动，然后才能将其投入生产。

  由于 Ernie 不具有允许他查看俄罗斯网站、法国网站或职业网站的角色，因此他无法查看这些网站的活动。

* **Diana：** Diana现在是组织的分析师，并且已获得美国主页、美国网站、产品页面、俄罗斯网站和法国网站的观察者权限，因此她能够以只读方式访问活动。 Diana 可以查看活动，但不能创建或编辑这些活动。

  因为戴安娜没有工作需要看职业网站，她无法看到该网站的活动。

### 多品牌组织

多品牌组织可能为每个品牌的网页、属性或网站拥有单独的工作区。 重组后，使用上图中的角色，可以设置类似于以下内容的项目和权限：

* **Jan：** Jan是一家医疗保健组织卓越中心的优化负责人，该组织在医院产品和消费品领域开展业务。 她很可能在[!DNL Adobe Experience Cloud]中拥有系统管理员权限。

  在她的角色中，她拥有医院网站的审批者权限。 拥有“审批者”权限，她可以创建、编辑、激活或停止活动。

  Jan还会咨询消费者产品领域的优化团队，因此拥有该站点的观察者权限，因此她能够以只读方式访问活动。 Jan 可以查看活动，但不能创建或编辑这些活动。

* **Ernie：** Ernie 是组织的营销经理，负责客户产品领域的市场营销。

  因为Ernie是组织的新人，并且对[!DNL Target]没什么经验，所以他具有消费者网站的编辑者权限。 拥有编辑器权限的Ernie可以在活动上线之前创建和编辑活动。 他无法批准启动活动。 拥有消费者网站审批权限（在此场景中不是Jan）的用户，必须先审批该活动，然后才能将其投入生产。

  因为 Ernie 不具有允许他查看医院网站的角色，所以他无法查看该网站的活动。

* **Diana：** Diana现在是组织的分析师，并且已被授予医院网站和消费者网站的观察者权限，因此她能够以只读方式访问活动。 Diana 可以查看活动，但不能创建或编辑这些活动。

## 属性和权限的[!DNL Target]个UI接触点 {#touch-points}

您可以在[!DNL Target] UI中的各个位置看到新的权限功能：

* **“工作区”（“产品配置文件”）下拉列表：**“工作区”下拉列表显示在“**[!UICONTROL 活动]**”、“**[!UICONTROL 受众]**”和“**[!UICONTROL 选件]**”页面的顶部。 Select所需的工作区，用于筛选列表以仅显示该工作区中的项目。
* **活动创建：**&#x200B;在当前选定的工作区中创建活动。 第一个对话框提供了渠道选择选项，用于为活动选择所需的渠道：Web、移动设备应用程序、电子邮件或其他/API。
* **受众创建：**&#x200B;在当前选定的工作区中创建受众。
* **受众列表：**&#x200B;通过使用&#x200B;**[!UICONTROL 受众]**&#x200B;页面上的&#x200B;**[!UICONTROL 更多操作]** > [!DNL Move]选项，可以在工作区之间移动受众。
* **选件创建：**&#x200B;在当前选定的工作区中创建了一个选件。
* **属性页面（管理>属性）：**&#x200B;使用&#x200B;**[!UICONTROL 搜索]**&#x200B;框搜索&#x200B;**[!UICONTROL 属性]**&#x200B;列表。

## 注意事项 {#caveats}

在[!DNL Target] Premium中使用或配置属性和权限时，请考虑以下事项。

**工作区**

* **重要信息：**&#x200B;请勿删除包含活动的工作区。 如果删除了包含活动的工作区，请与客户关怀团队合作以恢复这些活动。
* 用户无法将资源从一个工作区（产品配置文件）移动到另一个工作区。 但是，可以将资源从一个工作区（产品配置文件）复制到另一个工作区。
* 在使用“我的所有工作区”视图时：

  * 用户具有适当角色和访问权限的所有工作区均可看到活动、受众和选件。
  * 选择&#x200B;**[!UICONTROL 我的所有工作区]**&#x200B;视图会在“活动”、“受众”和“选件”页面中添加一列。 此列列出项目的工作区以及与该项目关联的用户权限（观察者、编辑者或审批者）。
  * 在“我的所有工作区”视图中创建活动、受众或选件时，必须选择要创建项目的工作区。 只能选择用户具有“编辑者”或“审批者”权限的工作区。
  * 在“我的所有工作区”视图中复制活动、受众或选件时，必须选择要复制项目的工作区。 只能选择用户具有“编辑者”或“审批者”权限的工作区。

**管理设置**

* 以下&#x200B;**[!UICONTROL 管理]**&#x200B;页面上的任何设置可由任何工作区中的任何&#x200B;**[!UICONTROL 审批者]**&#x200B;控制： **[!UICONTROL 可视化体验编辑器]**、**[!UICONTROL 报表]**、**[!UICONTROL Scene7配置]**、**[!UICONTROL 实现]**、**[!UICONTROL 属性]**、**[!UICONTROL 主机]**、**[!UICONTROL 环境]**、**[!UICONTROL 响应令牌]**&#x200B;和&#x200B;**[!UICONTROL 用户]**。

企业权限模型中的&#x200B;**资源**

* 在[!DNL Target Standard]或[!DNL Target Premium]中创建的活动、受众和代码选件可在客户启用权限后使用。 客户必须有权使用[!DNL Target Premium]。
* 可以将资产添加到默认Workspace中的现有活动。 但是，这种方法可能会发生变化。
* 只有启用企业权限后在[!DNL Target Premium]内创建的新资源（如活动、代码选件和受众）才能受权限限制。
* 外部资源仅供默认工作区中的用户使用。 用户在默认Workspace中的角色适用于全局（所有[!DNL Target]请求和所有[!DNL Target]资源）。

**企业权限模型之外的资源**

* 图像选件。 存储在`https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library`下的Assets当前无法受企业权限模型控制。
* 所有“推荐”资源，包括标准库、设计库、目录和“推荐设置”。
* 在启用企业权限之前在[!DNL Target Premium]内创建的现有资源（例如活动、代码选件和受众）可以复制，但不能移动到其他工作区。
* 使用以下解决方案或方法创建的活动、受众、代码选件、图像选件或任何其他资源不受企业权限模型控制，但属于默认Workspace的一部分： [!DNL Target Classic]、[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services]以及通过API创建的资源。 通过API创建的资源包括活动、受众、代码选件和图像选件。
* Adobe Developer API调用不支持企业用户权限功能。

**点击跟踪和重定向**

* 当目标链接或目标页面是包含在活动中的属性的一部分时，`clickTracking`和重定向将起作用。 此外，使用`targetPageParams()`函数时，`clickTracking`可能不起作用。 建议使用`targetPageParamsAll()`函数。
* [!DNL Target]当前要求执行跟踪的任何页面上均具有`at_property`令牌。 如果令牌为(1)不存在，(2)在活动设置（VEC内）时未检测到，或者(3)未通过`targetPageParamsAll()`函数传递给`clickTracking` [!DNL Target]调用，则量度不会递增，并显示为“0”。
* 这同样适用于使用重定向的活动。 目标页面必须具有 `at_property` 令牌，并可在 VEC 内进行设置时被识别。
* 在将来的版本中，[!DNL Target]将处理不存在`at_property`令牌的页面或存在不同`at_property`令牌的页面。

**已知问题**

* 从&#x200B;**[!UICONTROL 受众]**&#x200B;页面查看受众时，页面加载速度低于预期。 与搜索栏交互可加快受众显示速度。 此问题已知，并将在即将到来的更新中修复。 它不会影响在活动创建工作流中选择受众。

## 常见问题解答 {#faqs}

+++ 如果用户拥有多个角色和权限，会发生什么情况？{#multiple-roles}

如果用户拥有多个角色和权限，则应用具有更高权限的角色。 例如，如果用户具有&#x200B;**[!UICONTROL 观察者]**&#x200B;和&#x200B;**[!UICONTROL 审批者]**&#x200B;角色，则应用&#x200B;**[!UICONTROL 审批者]**&#x200B;角色。

+++

+++ 我是否可以将活动从一个工作区移动到另一个工作区？

无法将活动从一个工作区移动到另一个工作区。 但是，可以将活动复制到任何工作区，但报表数据不会延续。 有关详细信息，请参阅[使用工作区时复制/编辑活动](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6)。

迁移之前创建的活动将继续在默认工作区中以相同的方式运行，除非已对它们进行编辑，已为它们分配属性。 特定工作区下的活动会遵循分配给该工作区的属性，因此，行为可能与迁移之前有所不同。

+++

+++ 我能否将受众从一个工作区移动到另一个工作区？{#move-audience}

可以，可以使用&#x200B;**[!UICONTROL 受众]**&#x200B;页面上的&#x200B;**[!UICONTROL 更多操作]**&#x200B;选项在工作区之间移动受众。

1. 单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;按钮（三个省略号），然后单击&#x200B;**[!UICONTROL 移动]**。

   ![更多操作>移动](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. 从&#x200B;**[!UICONTROL Workspace]**&#x200B;下拉列表中Select所需的工作区，然后单击&#x200B;**[!UICONTROL 移动]**。

   ![要移至新工作区的Select所需受众](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>用户必须具有相应的权限才能编辑受众。 此外，受众不得用于其他活动。 如果受众已用于其他活动，但仍需要移动到其他工作区，请从使用该受众的其他活动中删除该受众。

+++

+++ 为什么我会收到一则错误消息，指示没有与此活动相关联的属性，即使分配了属性也是如此？

如果[!DNL Target]是使用[!DNL Adobe Experience Platform]中的标记实现的，并且出现一条错误消息，指示没有与活动关联的属性，请使用`targetPageParams`函数传递`at_property`参数。

+++

+++ 如果重定向页面和活动URL属于不同的属性，那么是否会记录点击跟踪转化？

如果页面和活动URL属于不同的属性，则不会在该页面上记录点击跟踪。

请考虑下列情景︰

* 页面 1 属于属性 1。
* 页面 2 属于属性 2。
* 在活动中，页面 1 重定向到包含点击跟踪的页面 2。

当访客在浏览器中打开页面1时，访客将被重定向到页面2。 由于Page2没有交付活动的资格，因此其[!DNL Target]调用在其响应中不包含点击跟踪。

如果重定向页面和活动 URL 属于同一属性，则点击跟踪可按预期工作。 有关更多信息，请参阅[点击跟踪](/help/main/c-activities/r-success-metrics/click-tracking.md)。

+++

## 培训视频 {#training-videos}

以下视频包含有关本文中所讨论概念的详细信息。

+++ 企业权限培训视频

学习目标：

* [!DNL Adobe Target]用户可以拥有的三个角色级别
* 属性和工作区的概念，以及这些边界和分组如何工作以允许控制用户的访问级别
* 组织可以考虑的不同属性示例

>[!VIDEO](https://video.tv.adobe.com/v/3421735?captions=chi_hans)

+++

+++ 办公时间：Target Premium工作区

此视频是“办公时间”的录像，“办公时间”是 Adobe 客户关怀团队发起的一项计划。 其中涵盖了以下主题：

* 创建工作区（产品配置文件）
* 创建属性
* 添加用户
* 更新实现

[!DNL Target] **[!UICONTROL 管理]**&#x200B;菜单UI（以前称为&#x200B;**[!UICONTROL 安装程序]**）已重新设计，以提供更好的性能、缩短发布新功能时所需的维护时间并改善整个产品的用户体验。 以下视频中的信息正确，但各个选项可能位于不同的位置。

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
