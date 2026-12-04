---
keywords: 重定向选件；创建重定向选件；添加html选件；在重定向中传递所有URL参数
description: 了解如何创建将访客发送到其他页面的重定向选件，以及如何在活动中应用这些选件。
title: 创建重定向选件
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# 创建重定向选件 {#create-redirect-offers}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建将访客发送到其他页面的重定向选件，以及如何在活动中应用它们。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>在启动使用重定向选件的测试之前，请咨询实施顾问。

重定向选件会将访客发送到其他页面，而不是更改页面中的内容片段。 它适合两个完全不同的页面的比较，其中A/B测试将页面A与页面B进行比较。**[!UICONTROL A/B测试]**&#x200B;活动有两个体验：一个指向默认页面A，另一个使用重定向选件将访客发送到页面B。

重定向选件运行可重定向浏览器的JavaScript代码。 该代码使用`window.location.replace();`方法，因此从中对访客进行重定向的页面不会存储在浏览器历史记录中。 因此，访客仍然可以使用浏览器的返回按钮。 要传递登陆页面的反向链接值，请使用HTML选件，而不是重定向选件。

>[!NOTE]
>
>* 可在&#x200B;**[!UICONTROL 选件]** > **[!UICONTROL 代码选件]**&#x200B;页面上或[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)中创建重定向选件。 无法在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中创建或应用这些内容，因为内容被插入到[!DNL Target]请求位置，这些位置很可能不适用于全局[!DNL Target]请求。
>
>* 重定向选件不能在AJAX mbox (`mboxUpdate`)中使用。
>
>* 使用[**[!UICONTROL Analytics作为报表源]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活动中的重定向选件需要满足最低要求的实施，并且需要其他重要信息。 请参阅[重定向选件 — A4T常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)。
>
>* 要设置可重定向的体验，请参阅[重定向到URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)。


## 重定向URL和选项 {#redirect-url-and-options}

重定向选件的URL和选项定义访客的发送位置以及传递到目标页面的信息。 本页上的两个创建过程都使用它们。

重定向URL必须是绝对URL。

>[!NOTE]
>
>如果重定向URL也使访客符合同一活动的条件，则重定向选件会导致无限循环。 要防止出现循环，请将查询参数添加到重定向URL（例如，`?redirect=true`），然后签入活动受众或模板规则中此参数不存在。 在重定向后，访客不会重新获得活动的资格。

以下选项可自定义重定向选件：

* **[!UICONTROL 包含所有URL参数]：**&#x200B;将上一页存在的所有URL参数传播到重定向页面。

  例如，从男士页面重定向到男士衬衫类别页面可保留URL的动态参数，此参数可跟踪访客是通过电子邮件、横幅广告、搜索广告还是自然访问网站。 启用此选项后，当在URL框中只输入`https://www.mycompany.com/mensShirts.html`时，页面`https://www.mycompany.com/mens.html?emailId=123`上的重定向选件会自动变为`https://www.mycompany.com/mensShirts.html?emailId=123`。

* **[!UICONTROL 传递mbox会话ID]：**&#x200B;在重定向中自动包含`sessionId`。 要重定向到其他域，必须使用此选项，但前提是测试来自电子邮件的点击或从一个域到另一个域的点击。 `sessionId`与访客的Cookie匹配，因此将继续跟踪该访客并显示相应的内容。

  通过第一方和第三方Cookie设置，跨域时无需传递mbox会话ID。 ID会在第三方Cookie中持续存在，因此在URL中不是必需的。

## 从[!UICONTROL 代码选件]页面创建重定向选件 {#create-from-code-offers}

在&#x200B;**[!UICONTROL 代码选件]**&#x200B;页面上创建的重定向选件会将访客发送到不同的页面，例如在A/B测试中比较两个完全不同的页面。

1. 单击&#x200B;**[!UICONTROL 选件]**，然后选择&#x200B;**[!UICONTROL 代码选件]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 重定向选件]**。

   在“创建选件”菜单打开且重定向选件高亮显示的情况下，![选件页面的代码选件选项卡](assets/offer_redirect_1.png)

1. 输入优惠的描述性名称。

   描述性名称可帮助用户在&#x200B;**[!UICONTROL Assets]**&#x200B;库中快速找到选件。

1. （视情况而定）对于[[!DNL Target Premium] 帐户](/help/main/c-intro/intro.md#premium)，请选择[工作区](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. 输入要重定向到的内容或目标的绝对URL。

1. Select用于自定义重定向选件的选项。 请参阅[重定向URL和选项](#redirect-url-and-options)。

   ![使用“名称”、“Workspace”和“重定向URL”字段创建“重定向选件”对话框，并突出显示“包含所有URL参数”和“传递mbox会话ID”切换](assets/offer_redirect_2.png)

1. 单击&#x200B;**[!UICONTROL 创建]**。

## 在[!UICONTROL 基于表单的体验编辑器]中创建重定向选件 {#create-from-form-composer}

在[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)中内置活动时，也可以创建重定向选件，以将该活动中某个位置的访客发送到其他页面。

1. 创建活动时，选择要显示&#x200B;**[!UICONTROL Content]**&#x200B;部分的位置。

1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改重定向选件]**。

   在基于表单的体验编辑器中某个位置的![内容菜单，其中突出显示更改重定向选件](assets/offer_redirect_3.png)

1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 重定向选件]**。

   ![在“创建选件”菜单打开并突出显示重定向选件时，更改重定向选件对话框](assets/offer_redirect_4.png)

1. 输入优惠的描述性名称。

   描述性名称可帮助用户在&#x200B;**[!UICONTROL Assets]**&#x200B;库中快速找到选件。

1. 输入要重定向到的内容或目标的绝对URL。

1. Select用于自定义重定向选件的选项。 请参阅[重定向URL和选项](#redirect-url-and-options)。

   ![使用“名称”、“Workspace”和“重定向URL”字段创建“重定向选件”对话框，并突出显示“包含所有URL参数”和“传递mbox会话ID”切换](assets/offer_redirect_2.png)

1. 单击&#x200B;**[!UICONTROL 创建]**。

## 在活动中使用重定向选件 {#use-redirect-offers}

重定向选件与[[!UICONTROL 基于表单的体验编辑器]](/help/main/c-experiences/form-experience-composer.md)一起应用，该编辑器是一个用于创建体验和选件的非可视化界面。 当&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;不可用或不实用时，该编辑器在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]** (XT)、**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 推荐]**&#x200B;活动中非常有用，例如创建使用重定向选件的体验。 当前无法在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中应用重定向选件。

1. 在&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中创建或编辑活动。

   有关详细的分步说明，请参阅[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定位置并添加任何必要的受众细化。

1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改重定向选件]**。

   在基于表单的体验编辑器中某个位置的![内容菜单，其中突出显示更改重定向选件](assets/offer_redirect_3.png)

1. 在&#x200B;**[!UICONTROL 更改重定向选件]**&#x200B;对话框中Select重定向选件，然后单击&#x200B;**[!UICONTROL 添加]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/offer_redirect_5.png)

1. 配置完活动。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
