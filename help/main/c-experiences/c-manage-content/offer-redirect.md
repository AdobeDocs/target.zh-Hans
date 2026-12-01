---
keywords: 重定向选件；创建重定向选件；添加html选件；在重定向中传递所有URL参数
description: 了解如何创建重定向选件以无缝地引导浏览器浏览新页面。
title: 如何创建重定向选件？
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1191'
ht-degree: 24%
---
# 创建重定向产品建议

了解如何创建重定向选件以无缝地引导浏览器浏览新页面。

您可能有两个完全不同的页面来进行测试，而非只更改页面中的部分内容。 在这种情况下，您的A/B测试将比较页面A与页面B。设置一个包含两个体验的[!UICONTROL A/B测试]活动：一个体验指向默认页面A，另一个体验重定向到页面B。该选件会配置为将访客重定向到其他页面。

>[!NOTE]
>
> * 可在[!UICONTROL 选件] > [!UICONTROL 代码选件]页面上或[基于Forms的体验编辑器](/help/main/c-experiences/form-experience-composer.md)中创建重定向选件。 无法在[!UICONTROL 可视化体验编辑器] (VEC)中创建或应用重定向选件。 内容被插入到[!DNL Target]请求位置，因此这些位置可能不适合全局[!DNL Target]请求。
>
>* 您不能在AJAX mbox (`mboxUpdate`)中使用重定向选件。
>
>* 对于使用[[!UICONTROL Analytics作为报表源]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活动中的重定向选件，您的实施必须满足某些最低要求。 除此之外，还有一些重要信息需要您知悉。 请参阅[重定向选件 — A4T常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md#concept_21BF213F10E1414A9DCD4A98AF207905)。
>
>* 有关如何设置可重定向的体验的信息，请参阅[重定向到 URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)。

重定向产品建议执行 JavaScript 代码以重定向浏览器。 由于该产品建议使用了 `window.location.replace();` 方法，因此从中对访客进行重定向的页面不会存储到浏览器历史记录中。 此流程允许访客在其浏览器中使用返回按钮。

>[!NOTE]
>
>如果要传递登陆页面的反向链接值，请使用HTML选件，而不是重定向选件。

## 从[!UICONTROL 代码选件]页面创建重定向选件

1. 单击&#x200B;**[!UICONTROL 选件]**，然后选择&#x200B;**[!UICONTROL 代码选件]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 重定向选件]**。
1. 为选件提供一个描述性名称。

   描述性名称可帮助您和他人在[!UICONTROL 资产]库中快速找到所需的选件。

1. （视情况而定）如果您拥有[Target Premium帐户](/help/main/c-intro/intro.md#premium)，请选择所需的[工作区](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC)。

1. 为要重定向到的唯一内容或目标指定URL。 此URL必须是绝对URL。

   >[!NOTE]
   >
   >如果重定向 URL 也使用户符合同一活动的参加条件，则重定向产品建议会引发无限循环。 要防止出现这种情况，请将查询参数添加到重定向URL（例如，`?redirect=true`）。 然后，在活动受众或模板规则中，检查此查询参数是否不存在。 这可确保用户在重定向之后不会被重新授予该活动的资格。

1. 选择以下所需选项以自定义您的重定向产品建议：

   * **[!UICONTROL 包含所有URL参数]：**&#x200B;如果您希望将上一页中存在的所有URL参数都传播到重定向页面，请启用此选项。

     例如，您希望将顾客直接从男士服装页面重定向到男士衬衫类别页面。 您还希望传递URL中的动态参数，因为此方法可跟踪用户是通过电子邮件、横幅广告、搜索广告还是自然方式访问您的网站。 启用此选项后，当您在URL框中输入的是`https://www.mycompany.com/mensShirts.html`时，页面`https://www.mycompany.com/mens.html?emailId=123`上的重定向选件将自动变为`https://www.mycompany.com/mensShirts.html?emailId=123`。

   * **[!UICONTROL 传递mbox会话ID]：**&#x200B;需要重定向到其他域。 如果要自动将`sessionId`包含在重定向中，请滑动切换开关以启用此选项。 只有在测试来自电子邮件的点击或从一个域到另一个域的点击时才需要此选项。 `sessionId` 与访客的 Cookie 相匹配，以便能够继续跟踪访客并显示相应的内容。

     如果您使用第一方和第三方Cookie设置，则跨域时无需传递mbox会话ID。 第三方 Cookie 中会一直保留此 ID，因此不必在 URL 中传递此 ID。

1. 单击&#x200B;**[!UICONTROL 创建]**。

>[!IMPORTANT]
>
>请在启动这些测试之前咨询您的实施顾问。

## 使用[!UICONTROL 基于表单的体验编辑器]创建重定向选件

1. 使用基于[表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)创建活动时，请选择要显示&#x200B;**[!UICONTROL 内容]**&#x200B;部分的位置。
1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 列表]**&#x200B;图标（![列表](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改重定向选件]**。
1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 重定向选件]**。
1. 为选件提供一个描述性名称。

   描述性名称可帮助您和他人在[!UICONTROL 资产]库中快速找到所需的选件。

1. 为要重定向到的唯一内容或目标指定URL。 此URL必须是绝对URL。

   >[!NOTE]
   >
   >如果重定向 URL 也使用户符合同一活动的参加条件，则重定向产品建议会引发无限循环。 要防止出现这种情况，请将查询参数添加到重定向URL（例如，`?redirect=true`）。 然后，在活动受众或模板规则中，检查此查询参数是否不存在。 这可确保用户在重定向之后不会被重新授予该活动的资格。

1. 选择以下所需选项以自定义您的重定向产品建议：

   * **[!UICONTROL 包含所有URL参数]：**&#x200B;如果要将上一页中存在的所有URL参数都传播到重定向页面，请滑动切换开关以启用此选项。

     例如，您希望将顾客直接从男士服装页面重定向到男士衬衫类别页面。 您还希望传递URL中的动态参数，因为此方法可跟踪用户是通过电子邮件、横幅广告、搜索广告还是自然方式访问您的网站。 启用此选项后，当您在URL框中输入的是`https://www.mycompany.com/mensShirts.html`时，页面`https://www.mycompany.com/mens.html?emailId=123`上的重定向选件将自动变为`https://www.mycompany.com/mensShirts.html?emailId=123`。

   * **[!UICONTROL 传递mbox会话ID]：**&#x200B;需要重定向到其他域。 如果要自动将`sessionId`包含在重定向中，请滑动切换开关以启用此选项。 只有在测试来自电子邮件的点击或从一个域到另一个域的点击时才需要此选项。 `sessionId` 与访客的 Cookie 相匹配，以便能够继续跟踪访客并显示相应的内容。

     如果您使用第一方和第三方Cookie设置，则跨域时无需传递mbox会话ID。 第三方 Cookie 中会一直保留此 ID，因此不必在 URL 中传递此 ID。

1. 单击&#x200B;**[!UICONTROL 创建]**。

>[!IMPORTANT]
>
>请在启动这些测试之前咨询您的实施顾问。

## 在活动中使用重定向选件

使用基于[[!UICONTROL 表单的体验编辑器]](/help/main/c-experiences/form-experience-composer.md)应用重定向选件。 您当前无法使用[!UICONTROL 可视化体验编辑器] (VEC)应用重定向选件。

[!DNL Adobe Target] [!UICONTROL 基于表单的体验编辑器]是非可视化体验和选件创建界面，当[!UICONTROL 可视化体验编辑器]不可用或不实用时，它有助于创建在[!UICONTROL A/B测试]、[!UICONTROL 体验定位] (XT)、[!UICONTROL Automated Personalization] (AP)和[!UICONTROL 推荐]活动中使用的体验。 例如，您可以使用基于表单的[!UICONTROL 体验编辑器]创建使用重定向选件的体验。

1. 在[!UICONTROL 基于表单的体验编辑器]中创建或编辑活动。

   有关详细的分步说明，请参阅[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定所需位置并根据需要添加任何受众细化。

1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 列表]**&#x200B;图标（![列表](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改重定向选件]**。
1. 从[!UICONTROL Select重定向选件]对话框中Select所需的重定向选件，然后单击&#x200B;**[!UICONTROL 添加]**。
1. 配置完活动。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
