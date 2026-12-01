---
keywords: SPA VEC；triggerView；视图；at.js 2.x；react；单页应用程序
description: 了解如何在单页应用程序的视图上安装at.js 2.x并调用triggerView()，以便营销人员可以在Adobe [!DNL Target] VEC中使用它们。
title: 实施适用于SPA VEC的视图
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# 实施适用于SPA VEC的视图 {#implement-views}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在单页应用程序的视图上安装at.js 2.x并调用`triggerView()`，以便营销人员可以在[!DNL Adobe Target] **[!UICONTROL 可视化体验编辑器]** (VEC)中使用它们。

>[!ENDSHADEBOX]

VEC仅检测SPA代码中定义的视图。 这种一次性开发人员设置使营销人员可以使用视图，然后营销人员使用这些视图在VEC中运行A/B和XT测试。

## 安装at.js 2.x

at.js 2.x在开发时考虑了SPA。 at.js早期版本不支持视图和适用于SPA的VEC。

从[!DNL Target]界面的&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 实现]**&#x200B;中下载at.js 2.x。

![“实施详细信息”对话框](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x也可以通过[Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html){target=_blank}中的标记进行部署。 但是，标记的[!DNL Adobe Target]扩展当前不是最新的，或者不受支持。

## 在每个视图上调用triggerView() {#trigger-view}

定义运行A/B或XT测试的SPA视图后，为每个视图调用at.js 2.x的[triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank}函数，并将视图名称作为参数传递。 此调用允许营销人员在VEC中为这些视图设计和运行测试。

当未为视图调用`triggerView()`时，VEC不会检测到该视图，因此营销人员无法在A/B或XT测试中使用它。

**`adobe.target.triggerView(viewName, options)`**

此函数采用两个参数：

* `viewName` （字符串，必需）：表示视图的任何字符串。 此名称显示在VEC的&#x200B;**[!UICONTROL 修改]**&#x200B;面板中，营销人员可在其中创建操作并运行其A/B和XT活动。 名称必须符合以下规则：

  * 它没有尾随空格，并且不为空。
  * 对于所有页面而言，它是唯一的。
  * 它不是以`/`开头或结尾（请参阅下面的警告）。
  * 使用`{page: true}`选项不会连续多次触发同一视图。

* `options` （对象，可选）：包含以下选项：

  * `page` （布尔，可选）：控制调用是否计为展示。 下表列出了这些值。

>[!WARNING]
>
>视图名称通常从URL路径中提取，“home”和“`/home`”是不同的视图名称。

| `page`值 | 效果 |
|---|---|
| **TRUE** （默认） | 通知将发送到Edge服务器以增加展示计数。 |
| **FALSE** | 不会发送增加展示次数计数的通知。 使用此值可仅重新渲染带有选件的页面的组件。 |

以下示例在React中为假定的电子商务SPA调用`triggerView()`。

+++ Home站点

要在整个主页网站上运行A/B测试，可将视图命名为“home”（从URL提取）。

![React中的Home站点](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ 产品网站

要对产品网站的第二行进行个性化，例如，在访客单击“**[!UICONTROL 加载更多]**”后，将价格标签颜色更改为红色，则会在单击该按钮时触发视图。

在React中![产品站点](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ 结账

根据所选的投放偏好设置个性化内容，将为每个偏好设置创建一个视图：选择&#x200B;**[!UICONTROL 普通投放]**&#x200B;时为“普通投放”，选择&#x200B;**[!UICONTROL 快递]**&#x200B;时为“快递”。

![在React中签出](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

实施视图后，营销人员可以为他们创建活动。 有关详细信息，请参阅[在VEC中创建活动](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities)。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
