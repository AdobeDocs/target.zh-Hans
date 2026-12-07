---
keywords: mbox;mbox3rdPartyId;轮廓同步;PCID
description: 了解如何使用mbox3rdPartyId，它是您组织的访客ID，如会员ID或您组织的忠诚度计划。
title: 如何对mbox3rdPartyId使用实时配置文件同步？
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 14%
---
# mbox3rdPartyId 的实时轮廓同步 {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target]如何合并使用`mbox3rdPartyId`登录的访客的配置文件，以及如何将客户ID发送到[!DNL Target]。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的`mbox3rdPartyId`是公司的访客ID，例如公司的忠诚度计划的会员ID。

当访客登录到某个公司的网站时，该公司通常会创建一个ID，并将其绑定到访客的帐户、会员卡、会员号或其他适用的标识符。

如果访客访问的页面启用了 [!DNL Target]，则会为该访客分配一个 [!DNL Target] PCID。 如果该访客随后登录，并且实施将`mbox3rdPartyId`传递到[!DNL Target]，则[!DNL Target]将该访客的`mbox3rdPartyId`与[!DNL Target] PCID相关联。

## 配置文件合并方式 {#how-merged}

当访客的PCID和`mbox3rdPartyId`连接时，以下规则适用：

* 更新每5-10分钟与配置文件存储同步一次。
* 当访客的会话结束时，合并的数据将替换与`mbox3rdPartyId`关联的先前数据，从而创建该访客操作的完整记录。
* 如果两个ID中存在相同的属性，则存储在`mbox3rdPartyId`中的属性将覆盖PCID中的属性。 例如，PCID具有category=hats，而`mbox3rdPartyId`具有category=skis，或者，访客在登录之前看到体验A，但体验B存储在`mbox3rdPartyId`中。
* 如果访客在登录之前位于某个活动或体验中，但`mbox3rdPartyId`中存储了另一个活动和体验，则在登录后，该访客将被放入`mbox3rdPartyId`活动和体验中。

| PCID（未登录） | mbox3rdPartyId（已登录） | 合并且保存至 mbox3rdPartyId 的内容 |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| 活动 1，体验 A | 活动 1，体验 B | 活动 1，体验 B |
| 活动 1 |  | 活动 1 |

访客注销时，将会保留合并后的配置文件。

## 其他标识符的限制 {#limitations}

要区分经过身份验证（登录）的用户和未经过身份验证的用户，请使用[!DNL Adobe Experience Cloud Identity Service] (ECID)而不是mbox3rdPartyID。 当用户与mbox3rdPartyID关联后，即使注销后它仍与该用户关联。

在[!DNL Adobe Experience Cloud] ID (ECID)发生更改（例如访客更改设备）时，即使[!DNL Target]配置文件可能会根据mbox3rdPartyId进行合并，并且仍然具有活动信息，仍将不会跟踪[!DNL Adobe Analytics]目标。 对于使用相同ECID进行标识的访客（使用同一设备访问页面的访客），[!DNL Analytics for Target] (A4T)应按预期工作。

## 注意事项 {#considerations}

### 具有多个mbox的页面 {#several-mboxes}

如果页面包含多个mbox且只有一些使用`3rdPartyID`，则[!DNL Target]没有适用于每个访客请求的单独访客配置文件/上下文。 `3rdPartyID`上下文优先于PCID上下文。 一个mbox足以传递`3rdPartyId`，因为其上下文优先于PCID。

例如，访客在登录之前访问页面并会看到一个体验。 全局mbox不使用`3rdPartyID`。 登录后，访客看到三个具有子mbox的体验之一，其中一些使用`3rdPartyID`。 访客访问网站上的各种页面，然后使用“返回”按钮返回到登录前访问的主页，并将看到一个不同的体验。 在此方案中，全局mbox未传递`3rdPartyID`，但有一个或多个子mbox传递。 `3rdPartyID`优先于PCID。

### 将客户ID发送到[!DNL Target] {#send-customer-ids}

可使用两种方法将访客的客户ID发送到[!DNL Target]：

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **参数名称** | 使用`targetPageParams`或`targetPageParamsAll`时，`mbox3rdPartyId`是参数名称。 `thirdPartyId`是直接在投放API有效负载中设置的参数名称。 | `setCustomerId`是一个函数，当页面上有VisitorAPI.js可用时，该函数可用于客户端（浏览器）实施。 `customerIds`是直接在投放API有效载荷中设置它时使用的参数名称，通常在服务器端或IOT（物联网）实施中。 |
| **ID数** | 此参数中只能发送一个值。 | 多个ID可以作为列表发送。 [!DNL Target]仅支持每个TnT ID有一个客户ID，因此它使用具有已知别名（在客户属性UI中配置的别名）的列表中的第一个ID。 |
| **何时使用** | 如果[!DNL Target]是唯一的[!DNL Adobe Experience Cloud]解决方案，并且未使用客户属性。 | 对于所有其他情况，请使用`setCustomerId`/`customerIds`发送客户ID。 |

>[!IMPORTANT]
>
>对单个访客交替使用这两种方法可能会导致未经身份验证和经过身份验证的[!DNL Target]配置文件不正确的配置文件合并。
>
>Adobe不建议同时使用`mbox3rdPartyId`/`thirdPartyId`和`setCustomerID`/`customerIds`。
>
>如果这两种方法必须互换使用，请确保`setCustomerID`/`customerIds`使用的列表中的第一个ID是`thirdPartyId`/`mbox3rdPartyId`使用的ID，反之亦然。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
