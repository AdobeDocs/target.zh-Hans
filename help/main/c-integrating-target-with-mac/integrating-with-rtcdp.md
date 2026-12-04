---
keywords: Real-Time Customer Data Platform；rtcdp；个性化；aep 受众；Adobe Experience Platform 受众；轮廓属性
description: 了解如何使用[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP)集成提供更丰富的客户数据和更有效的个性化。
title: 与Real-Time Customer Data Platform集成
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# 与 [!DNL Real-Time Customer Data Platform] 集成 {#rtcdp-integration}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP)集成如何提供更丰富的客户数据和更有效的个性化，包括实施方案、区段评估时间、配置文件属性和视频。

>[!ENDSHADEBOX]

## 概述 {#overview}

基于 [!DNL Adobe Experience Platform]，[!DNL Real-Time Customer Data Platform] (RTCDP) 可帮助公司汇集来自多个企业来源的已知和匿名数据。 RTCDP使您可以创建客户配置文件，用于实时提供跨所有渠道和设备的个性化客户体验。

有关RTCDP的更多信息，请参阅[Real-Time Customer Data Platform概述](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=zh-Hans){target=_blank}。

>[!NOTE]
>
>本页重点介绍[!DNL Target]/RTCDP集成。 自2026年8月起，Experience Platform目标目录中的基础&#x200B;**[!UICONTROL Adobe Target]**&#x200B;目标也可供具有[!DNL Adobe Journey Optimizer]且没有Real-Time CDP的组织使用。 有关每种权利类型可用的功能的详细信息，请参阅[权利](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hans#entitlement){target=_blank}。

主要功能包括：

* 直接与 Edge 上的[!DNL Target] Real-Time CDP/集成[!DNL Adobe Experience Platform]（消除对 [!DNL Audience Core services] 的依赖 - AAM）
* **[!UICONTROL Target Edge目标信息卡]**，具有治理和策略实施功能
* Real-time CDP 片段和共享轮廓属性

## 实施场景 {#implementation-scenarios}

下表显示哪种类型的个性化用例（下一会话或同一页面）适用于解决方案和实施方法的每个组合。

| 实施 | 解决方案 | 用例已启用 |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager] (AAM) 和[!DNL Target] | 下一个会话个性化 |
| **[!UICONTROL at.js]** | [!DNL RTCDP]（Premium 或 Ultimate）和[!DNL Target] | 下一个会话个性化 |
| **[!UICONTROL at.js]** | [!DNL RTCDP]（任何 SKU），[!DNL AAM]，和[!DNL Target] | 下一个会话个性化 |
| [!DNL Adobe Experience Platform Web SDK] 或 [!DNL Experience Platform Server-Side API] | [!DNL RTCDP]（任何 SKU）和 [!DNL Target] | <ul><li>下一个会话个性化</li><li>通过 Edge 实现同一页面个性化</li><li>共享片段时强制执行治理</li></ul> |
| [!DNL Adobe Experience Platform Web SDK] 或 [!DNL Experience Platform Server-Side API] | [!DNL RTCDP]（任何 SKU），[!DNL AAM]，和[!DNL Target] | <ul><li>下一个会话个性化<ul><li>[!DNL AAM] 区段</li><li>通过 [!DNL AAM] 的第三方片段</li></ul></li><li>通过 Edge 实现同一页面个性化<ul><li>[!DNL RTCDP] 区段</li><li>共享片段时强制执行治理</li></ul></li></ul> |
| **[!UICONTROL at.js]**&#x200B;和[!DNL Platform Web SDK]的组合 | [!DNL RTCDP]（任何 SKU）和 [!DNL Target] | <ul><li>下一个会话个性化<ul><li>对于使用&#x200B;**[!UICONTROL at.js]**&#x200B;的所有页面</li></ul></li><li>同一页面个性化<ul><li>对于带有 [!DNL Platform Web SDK] 的所有页面</li></ul></li></ul> |
| **[!UICONTROL at.js]**&#x200B;和[!DNL Platform Web SDK]的组合 | [!DNL RTCDP]（任何 SKU），[!DNL AAM]，和[!DNL Target] | <ul><li>下一个会话个性化<ul><li>对于使用&#x200B;**[!UICONTROL at.js]**&#x200B;的所有页面</li><li>[!DNL AAM] 区段</li><li>通过 [!DNL AAM] 的第三方片段</li></ul></li></ul> |

## 片段评估时间 {#segment-evaluation-time}

下表显示了来自不同实施场景的事件的片段评估时间：

| 场景 | Edge 片段（毫秒评估） | 流式处理片段（分钟评估） | 批次片段评估 |
| --- | --- | --- | --- |
| 来自 [!DNL Adobe Experience Platform] SDK 的事件/数据 | 是 | 是 | 不适用 |
| 来自&#x200B;**[!UICONTROL at.js]**&#x200B;的事件 | 否 | 是 | 不适用 |
| 来自 [!DNL Target Mobile] SDK 的事件 | 否 | 是 | 不适用 |
| 批次上传事件 | 否 | 否 | 是 |
| 来自离线数据的事件（流） | 否 | 是 | 是 |

## 使用来自 [!DNL Adobe Experience Platform] 的受众 {#aep}

使用在[!DNL Adobe Experience Platform]中创建的[受众](/help/main/c-target/c-audiences/audiences.md)可提供更丰富的客户数据，从而带来更强大的个性化功能。

通过连接 [!DNL Target] 到 [!DNL Real-Time Customer Data Platform]，客户可以丰富他们的网络个性化。 此集成解锁以前可能无法由[!DNL Target]访问的新区段，以便在客户Web访问的第一个页面上在毫秒内实现实时个性化。 使用[!DNL Adobe Experience Platform]中创建的受众和配置文件属性扩展了可用的数据点，以实现更丰富的个性化。

这种集成解锁了 Real-Time CDP 的关键用例：

* “同一页面”/“下一个点击”个性化
* 首次/未知用户个性化

## 与 [!DNL Target] 共享 Real-Time CDP 轮廓属性 {#rtcdp-profile-attributes}

Real-Time CDP 轮廓属性可以共享给 [!DNL Target]，用于 HTML 产品建议和 [JSON 产品建议](/help/main/c-experiences/c-manage-content/create-json-offer.md)。

### 功能限制和注意事项 {#limitations}

请考虑以下事项：

* 给定选件中的属性必须来自同一&#x200B;**[!UICONTROL Experience Platform]**&#x200B;沙盒。 换句话说，选件不能包含来自其他&#x200B;**[!UICONTROL Experience Platform]**&#x200B;沙盒的属性。
* 给定选件中的属性可能来自不同的源；即[!DNL Target]配置文件和&#x200B;**[!UICONTROL Experience Platform]**&#x200B;配置文件。 换言之，可以组合来自[!DNL Target]或&#x200B;**[!UICONTROL Experience Platform]**&#x200B;配置文件的属性。
* 定义选件后，可以为&#x200B;**[!UICONTROL Real-Time CDP配置文件属性]**&#x200B;分配默认值，以防该属性没有显式值。 例如，如果同意或治理策略阻止个性化服务中使用的属性，则可以使用默认值。
* [!DNL Target]仅支持要在选件中使用的[!DNL Adobe Experience Platform]配置文件属性的“string”数据类型。 尚不支持“Map”和“Array”类型属性。

### JSON 示例用例 {#json-sample}

在线营销人员希望AEP/Unified Profile与[!DNL Target]共享属性值以提供实时个性化。 通过使用&#x200B;**[!UICONTROL Real-Time CDP配置文件属性]**，可以使用令牌替换在[!DNL Target]选件中显示&#x200B;**[!UICONTROL Experience Platform]**&#x200B;属性的值。 例如，根据客户喜爱的颜色进行个性化使用`${aep.profile.favoriteColor}`，忠诚度级别和忠诚度点值使用令牌`${aep.loyalty.tier}`和`${aep.loyalty.points}`。

创建了一个与[!DNL Target]共享AEP/Unified Profile属性的JSON选件，如下所示：

1. 在[创建JSON选件](/help/main/c-experiences/c-manage-content/create-json-offer.md)时，从&#x200B;**[!UICONTROL Select配置文件沙盒名称]**&#x200B;列表中选择所需的沙盒。

1. 从&#x200B;**[!UICONTROL Select配置文件属性]**&#x200B;列表中，选择所需的属性。

1. （可选）从&#x200B;**[!UICONTROL 插入默认值]**&#x200B;列表中，选择所需的值。

1. 单击&#x200B;**[!UICONTROL 添加]**。

## 更多信息 {#more-information}

有关更多信息，请参阅以下主题：

* [目标发行说明](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=zh-Hans#destinations){target=_blank}
* [为同一页面和下一页面个性化配置个性化目标](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=zh-Hans){target=_blank}
* [Adobe Target 连接](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hans){target=_blank}
* [映射属性](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=zh-Hans#map-attributes){target=_blank}
* [激活受众以边缘个性化目标](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=zh-Hans){target=_blank}
* [通过 [!DNL Adobe Target] 和自定义Personalization目标实现相同页面和下一页面个性化](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=zh-Hans#same-next-page-personalization){target=_blank}

## 视频和博客帖子 {#videos-blogs}

以下视频和博客帖子提供了有关[!DNL Target]和RTCDP的增强型个性化的更多信息。

+++ 视频：使用 Real-Time CDP 和 [!DNL Adobe Target] 实现下一个点击个性化

本视频说明如何使用[!DNL Real-Time Customer Data Platform]和[!DNL Adobe Target]在下一次点击时个性化。 [!DNL Real-Time CDP]中的[!DNL Adobe Target]目标允许将[!DNL Adobe Target]中的[!DNL Experience Platform]区段用于具有治理和隐私支持的同页个性化和下一页个性化。

有关详细信息，请参阅[使用Real-Time CDP和Adobe Target进行下一次点击个性化](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=zh-Hans){target=_blank}。

>[!VIDEO](https://video.tv.adobe.com/v/342975?captions=chi_hans&quality=12&learn=on)

+++

+++ 视频：配置 [!DNL Real-Time Customer Data Platform] 中的 [!DNL Adobe Target] 目标

本视频说明如何在[!DNL Real-Time Customer Data Platform]中配置[!DNL Adobe Target]目标以开始从[!DNL Real-Time CDP]向[!DNL Target]发送区段和配置文件属性。

>[!VIDEO](https://video.tv.adobe.com/v/3449803/?captions=chi_hans&learn=on)

+++

+++ 视频：激活区段和轮廓属性

本视频说明如何激活从[!DNL Adobe Real-Time Customer Data Platform]到[!DNL Adobe Target]的区段和配置文件属性，以在网站、移动应用程序和其他数字属性中显示实时个性化内容。

>[!VIDEO](https://video.tv.adobe.com/v/3447365/?captions=chi_hans&learn=on)

+++

+++ 视频：在 [!DNL Target] 中使用 [!DNL Real-Time CDP] 区段

本视频说明如何在[!DNL Adobe Target]中使用[!DNL Real-Time Customer Data Platform]区段在网站和移动应用程序上提供个性化体验。

>[!VIDEO](https://video.tv.adobe.com/v/3446837/?captions=chi_hans&learn=on)

+++

+++ 视频：在 [!DNL Adobe Target] 中使用 [!DNL Real-Time CDP] 轮廓属性

本视频说明如何使用[!DNL Adobe Target]中的[!DNL Adobe Real-Time Customer Data Platform]配置文件属性在网站和移动应用程序上提供个性化体验。

>[!VIDEO](https://video.tv.adobe.com/v/3451903/?captions=chi_hans&learn=on)

+++

+++ [!DNL Adobe Target]博文和视频：同一页面增强的个性化

[[!DNL Adobe]通过 [!DNL Adobe Target] 和 [!DNL Real-time Customer Data Platform]宣布推出同页增强型Personalization](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
