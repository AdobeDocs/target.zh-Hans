---
keywords: SPA VEC；getOffers；applyOffers；A4T；页面交付；视图
description: 了解如何使用最新的配置文件数据检索视图，使用A4T并配置Adobe [!DNL Target] SPA VEC的“页面交付”设置。
title: SPA VEC的高级主题
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# SPA VEC的高级主题 {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用最新的配置文件数据检索视图、使用Analytics for Target (A4T)并为SPA VEC配置页面交付设置。

>[!ENDSHADEBOX]

## 使用最新的配置文件数据检索视图 {#getoffers-applyoffers}

使用at.js 2.x时，网站加载时将缓存所有视图和操作，以便后续用户操作不会触发检索选件的服务器调用。 要检索依赖于最新配置文件数据（后续用户操作可能已更改）的视图，请使用最新受众或配置文件数据调用`getOffers()`和`applyOffers()`。

+++ 示例：电信SPA

例如，一家电信公司拥有使用at.js 2.x的SPA，并具有以下目标：

* 对于已注销的用户或匿名用户，显示公司最新的促销活动，例如`http://www.telecom.com/home`上的“First month free”（首月免费）主页选件。
* 对于已登录的用户，向合同即将到期的用户显示升级促销优惠，例如“您有资格享受免费电话！” 在 `http://www.telecom.com/loggedIn/home` 上面显示“You are eligible for a free phone!”（您有资格享受免费通话！）。

开发人员命名视图并调用`triggerView()`，如下所示：

* 对于`http://www.telecom.com/home`，视图名称为“Logged Out Home”（注销主页），并且调用了`triggerView("Logged Out Home")`。
* 对于`http://www.telecom.com/loggedIn/home`，视图名称为“Logged In Home”，在路由更改时调用`triggerView("Logged In Home")`。

营销人员在VEC中运行以下A/B活动：

* 在`http://www.telecom.com/home`上显示的参数为“`loggedIn= false`”的受众且包含“First Month Free”（首月免费）选件的A/B活动，此时视图名称为“Logged Out Home”（注销主页）。
* 带有“您有资格免费使用电话！”的A/B活动 选件，针对参数为“`loggedIn=true`”的受众，显示在`http://www.telecom.com/loggedIn/home`上，其中视图名称为“登录主页”。

请考虑以下用户流程：

1. 匿名注销用户登陆页面。
1. 使用at.js 2.x时，在页面加载时传递参数“`loggedIn = false`”，以检索符合该参数条件的活动的所有视图。
1. at.js 2.x检索“Logged Out Home”（注销主页）视图和显示“First Month Free”（首月免费）选件的操作，并将其存储在缓存中。
1. 调用`triggerView("Logged Out Home")`时，将从缓存中检索“First Month Free”（首月免费）选件，并且无需服务器调用即可显示选件。
1. 用户单击&#x200B;**登录**&#x200B;并提供凭据。
1. 该网站是SPA，因此不会发生全页加载。 用户被路由到`http://www.telecom.com/loggedIn/home`。

此时出现问题。 将调用`triggerView("Logged In Home")`的代码置于路由更改中。 它告知at.js 2.x从缓存中检索视图和操作，但缓存中的唯一视图是“Logged Out Home”（注销主页）。 必须检索“Logged In Home”（登录主页）视图，以显示“您有资格享受免费电话！”(You are eligible for a free phone！) 选件。 此外，所有后续操作都是从已登录的角度执行的，因此它们还必须为已登录的用户产生个性化优惠。

at.js 2.x的`getOffers()`和`applyOffers()`函数解决了此问题：

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

将`getOffers()`的响应传递给`applyOffers()`。 与“loggedIn = true”关联的所有视图和操作，然后更新at.js缓存。 换言之，at.js 2.x会根据需要检索具有最新受众数据的视图、操作和选件。

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x通过`triggerView()`函数支持用于SPA的A4T，前提是已实施Adobe Analytics和Experience Cloud访客ID服务。 下图显示了流程，表格描述了每个步骤。

![Target流程](/help/main/c-experiences/assets/atjs-spa-flow.png)

| 步骤 | 描述 |
| --- | --- |
| 1 | 在SPA中调用`triggerView()`以呈现视图并应用操作来修改与视图关联的可视化元素。 |
| 2 | 从缓存中读取视图的目标内容。 |
| 3 | 目标内容会尽快显示，不会有忽隐忽现的默认内容。 |
| 4 | 通知请求将发送到Target配置文件存储区，以计算活动中的访客和递增量度。 |
| 5 | Analytics数据会发送到数据收集服务器。 |
| 6 | Target数据会通过SDID匹配到Analytics数据，并且会进行相应处理以保存到Analytics报表存储中。 之后，便可以在Analytics和Target中通过A4T报表查看Analytics数据。 |

>[!NOTE]
>
>要避免在每次触发视图时向Adobe Analytics发送展示次数计数通知，请将`{page: false}`传递到`triggerView()`函数。 对于不断重新呈现的组件，多次触发视图时，此选项可防止展示次数计数夸大。 例如：
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## SPA VEC的“页面交付”设置 {#page-delivery-settings}

**[!UICONTROL 页面交付]**&#x200B;设置配置用于确定何时为受众资格和执行[!DNL Target]活动的规则。 要从VEC的三步引导式活动创建工作流中打开它们，请转到&#x200B;**[!UICONTROL 体验]**&#x200B;步骤，然后单击&#x200B;**[!UICONTROL 配置]**（齿轮图标）>**[!UICONTROL 页面交付]**。

![“页面交付”选项对话框](/help/main/c-experiences/assets/page-delivery.png)

使用上面显示的&#x200B;**[!UICONTROL 页面交付]**&#x200B;设置，当访客在包含`https://www.adobe.com/cn/products`的任意URL上直接登陆`https://www.adobe.com/cn` *或*&#x200B;时，[!DNL Target]活动符合条件并执行。 此配置适用于任何多页面应用程序，在该应用程序中，与页面的每次交互都会调用页面重新加载，因为at.js随后会检索符合用户导航到的URL条件的活动。

SPA的工作方式不同，因此必须配置&#x200B;**[!UICONTROL 页面交付]**&#x200B;设置，以便允许将所有操作应用到SPA VEC活动中定义的视图。

### 示例用例

在此示例中，进行了以下更改：

![SPA VEC“修改”面板](/help/main/c-experiences/assets/page-delivery-example.png)

* 在URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`下的“主页”视图中更改了背景颜色。
* 在URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`下的“产品视图”中更改了按钮颜色。

考虑具有at.js 2.*x*&#x200B;的SPA中的&#x200B;**[!UICONTROL 页面交付]**&#x200B;设置仅包含`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`的情况。

![“页面交付”对话框](/help/main/c-experiences/assets/spa-page-delivery.png)

下图显示了at.js 2.*x*&#x200B;中页面加载请求的Target流程。

![Target 流程 - at.js 2.0 页面加载请求](/help/main/c-experiences/assets/page-load-request.png)

+++ 用户历程1

* 用户直接导航到`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`。
* at.js 2.*x*&#x200B;查询Edge以确定是否必须为该URL执行任何活动。
* 在步骤6中，[!DNL Target] Edge会返回“主页”和“产品”视图的操作，以便在浏览器中缓存它们。

**结果**：用户看到“主页”视图中的背景颜色为绿色。 当用户随后导航到`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`时，按钮的背景颜色显示为蓝色，因为该操作已缓存在浏览器中的产品视图下。

导航到产品页面不会触发页面加载。

+++

+++ 用户历程2

* 用户直接导航到`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`。
* at.js 2.*x*&#x200B;查询Edge以确定是否必须为该URL执行任何活动。
* 没有符合该URL条件的活动。
* 没有符合条件的活动，因此没有缓存任何操作和视图以便at.js 2.*x*&#x200B;触发。

**结果**：即使为“产品”视图定义了`triggerView()`，并对SPA VEC中的“产品”视图执行了操作，也不会显示预期的操作。 **[!UICONTROL 页面交付]**&#x200B;设置中没有任何规则包含`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`。

+++

### 最佳实践

用户可以登陆SPA的任何URL并导航到任何其他页面，这会使用户历程难以管理。 指定包含基本URL的&#x200B;**[!UICONTROL 页面交付]**&#x200B;规则，以便该规则涵盖整个SPA。 然后，无需考虑用户为到达运行A/B测试或体验定位(XT)活动的页面而可能采取的所有历程和路径。

例如，要解决上一个示例的问题，请在&#x200B;**[!UICONTROL 页面交付]**&#x200B;设置中指定基本URL。

![“页面交付”对话框](/help/main/c-experiences/assets/conclusion.png)

使用此规则，只要访客登陆SPA，然后导航到“主页”或“产品”视图，就会应用操作。

每当向SPA VEC中的视图添加操作时，都会出现一条弹出消息，提醒用户考虑&#x200B;**[!UICONTROL 页面交付]**&#x200B;规则。 在将每个新活动的第一个操作添加到视图时，将显示该消息，并帮助确保组织中的每个人都了解如何正确应用这些规则。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
