---
keywords: 远程选件；缓存的内容；动态内容；URL类型
description: 了解如何创建在[!DNL Target]外部托管内容的远程选件，以及如何选择缓存的远程选件和动态远程选件。
title: 创建远程选件
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# 创建远程选件 {#create-remote-offers}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建远程选件，这些选件交付托管在[!DNL Target]外部的内容，以及如何选择缓存的远程选件和动态远程选件。

>[!ENDSHADEBOX]

远程选件包含在[!DNL Adobe Target]外部托管的内容。 [!DNL Target]引用此内容并将其交付给网站。 出于易用性或安全原因，内容可以驻留在内容管理系统(CMS)或其他系统中。

远程选件的示例包括：

* 不同版本的交叉销售
* 动态购物车消息
* 表单
* 计算器
* 利率更新
* 电子邮件
* 信息亭
* 语音助理

>[!NOTE]
>
>可以在&#x200B;**[!UICONTROL 选件]** > **[!UICONTROL 代码选件]**&#x200B;页面或[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)中创建远程选件。 无法在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中创建或应用这些内容，因为内容被插入到[!DNL Target]请求位置，这些位置很可能不适用于全局[!DNL Target]请求。

## 使用远程选件的最佳实践 {#section_7718512D08E14121B6F6B8C38134F4BC}

以下最佳实践适用于活动中的远程选件。

* 支持远程选件：

  * A/B活动
  * 体验定位 (XT) 活动
  * 基于表单的工作流

* 不支持远程选件：

  * [高级功能](/help/main/c-intro/intro.md#premium)： Automated Personalization (AP)、自动定位和推荐
  * Multivariate Testing (MVT)依赖于VEC，并且VEC不支持远程选件

* 当选件与[!DNL Target]请求位于同一域中时，**[!UICONTROL Onsite Cached]**&#x200B;选项允许使用选件位置的相对URL。 当活动从暂存服务器移至生产服务器时，无需手动更改URL，即可访问内容。

* 对于涉及服务器动态生成的数据的测试，**[!UICONTROL 现场动态]**&#x200B;选项可能是正确的选择。
* 要仅测试现有远程选件内容的外观，请使用&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;更改从内容管理系统返回的内容的外观。
* [远程选件选择矩阵](#reference_B23BEDD29DDD47709A7651AFD27E776B)有助于选择最适合特定案例的选件类型。 如有疑问，请咨询客户代表。

## [!UICONTROL 现场缓存]和[!UICONTROL 现场动态] URL {#url-type}

远程选件的URL类型确定是从[!DNL Target]提供内容，还是从承载该内容的系统提供内容。

### [!UICONTROL 现场缓存] URL {#onsite-cached}

缓存的远程选件的内容是从[!DNL Target]提供的。

每两小时，[!DNL Target]从远程URL中提取内容并将其存储在[!DNL Target]中。 当访客加载的网站具有包含远程选件的体验时，[!DNL Target]会提供该选件。

缓存的远程选件提供了增强的安全性：登录到[!DNL Target]的用户无法更改内容。 更改内容需要登录到内容管理系统或其他系统并在那里更改它。

缓存的远程选件接受绝对URL或相对URL。

### [!UICONTROL 现场动态] URL {#onsite-dynamic}

动态远程选件由内容管理系统或其他系统提供，而不是从[!DNL Target]提供。

当访客加载网站时，动态远程选件不会定期缓存并由[!DNL Target]交付内容，而是调用托管内容的系统。 特定信息可以在调用中传递，因此返回选件对于每个用户可以是动态的或不同的。 例如，当用户登录到一个信用卡网站，且该网站中具有包含动态远程选件的体验时，可将包含用户帐户信息的参数传递到URL中。 然后，网站可以提供特定于用户的信息，如帐户余额。

要添加一个或多个[!DNL Target]请求或请求参数，请单击&#x200B;**[!UICONTROL 添加参数]**。

### 动态远程选件的工作原理 {#concept_CC2A969420B34364A9FA78C1CE251818}

动态远程选件使用站点的动态页面技术将值传递给选件。

选件在页面呈现之后运行。 不可见的iFrame会收集数据，将其从框架中复制出来，然后使用传递的值将其插入页面上。

![访客浏览器、网站和Target之间动态远程选件的五个步骤的图表](assets/remote_offer_howitworks_2.png)

1. 访客的浏览器向服务器请求页面。
1. 浏览器渲染页面，包括mbox。
1. `mboxCreate`调用包含呈现动态内容所需的参数。
1. [!DNL Target]返回包含动态内容位置及其参数的URL，并在mbox区域中设置iFrame。
1. 浏览器请求URL并呈现页面中的内容。

### 远程选件选择表 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

远程选件选择矩阵可帮助决定要选择的远程选件类型： **[!UICONTROL 现场缓存]**&#x200B;或&#x200B;**[!UICONTROL 现场动态]**。

| 功能 | 现场缓存 | 现场动态 |
|--- |--- |--- |
| 每次访客发出请求时更新 | 否 | 是 |
| 内容更新 | 每两小时缓存一次 | 每次请求时立即更新 |
| 加载时间 | 更快 | 由于请求处理原因加载时间较慢 |
| 可以查看页面上的 JavaScript | 是 | 否，但可以通过 URL 传递 |
| 选件可以包含 JavaScript | 是 | 是 |
| 选件 URL | 绝对或相对 | 相对 |
| 请求计算机 | Adobe 服务器 | 访客的计算机，其中包含访客的Cookie |

## 从[!UICONTROL 代码选件]页面创建远程选件 {#create-from-code-offers}

在&#x200B;**[!UICONTROL 代码选件]**&#x200B;页面上创建的远程选件引用了CMS或其他系统中托管的内容，因此[!DNL Target]可以在活动中提供此内容。

1. 单击&#x200B;**[!UICONTROL 选件]**，然后选择&#x200B;**[!UICONTROL 代码选件]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 远程选件]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_2.png)

1. 在&#x200B;**[!UICONTROL 创建远程选件]**&#x200B;对话框中，输入选件的描述性名称。

   描述性名称可帮助用户在&#x200B;**[!UICONTROL 选件]**&#x200B;库中快速找到该选件。

1. （视情况而定）对于[[!DNL Target Premium] 帐户](/help/main/c-intro/intro.md#premium)，请选择[工作区](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. SelectURL类型&#x200B;**[!UICONTROL 现场缓存]**&#x200B;或&#x200B;**[!UICONTROL 现场动态]**。 请参阅[现场缓存和现场动态URL](#url-type)。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_1.png)

1. 输入选件的远程URL。

1. 单击&#x200B;**[!UICONTROL 创建]**。

## 在[!UICONTROL 基于表单的体验编辑器]中创建远程选件 {#create-from-form-composer}

在[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)中内置活动时，也可以创建远程选件，以直接在该活动的位置使用托管的内容。

1. 创建活动时，选择要显示&#x200B;**[!UICONTROL Content]**&#x200B;部分的位置。

1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改远程选件]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_3.png)

1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL 远程选件]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_4.png)

1. 输入优惠的描述性名称。

   描述性名称可帮助用户在&#x200B;**[!UICONTROL Assets]**&#x200B;库中快速找到选件。

1. （视情况而定）对于[[!DNL Target Premium] 帐户](/help/main/c-intro/intro.md#premium)，请选择[工作区](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. SelectURL类型&#x200B;**[!UICONTROL 现场缓存]**&#x200B;或&#x200B;**[!UICONTROL 现场动态]**。 请参阅[现场缓存和现场动态URL](#url-type)。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_1.png)

1. 输入选件的远程URL。

1. 单击&#x200B;**[!UICONTROL 创建]**。

## 在活动中使用远程选件 {#use-remote-offers}

远程选件通过[[!UICONTROL 基于表单的体验编辑器]](/help/main/c-experiences/form-experience-composer.md)来应用，该编辑器是一个用于创建体验和选件的非可视化界面。 当&#x200B;**[!UICONTROL 可视化体验编辑器]**&#x200B;不可用或不实用时，该编辑器在&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL 体验定位]** (XT)、**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 推荐]**&#x200B;活动中非常有用，例如创建使用远程选件的体验。 当前无法在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中应用远程选件。

1. 在&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中创建或编辑活动。

   有关详细的分步说明，请参阅[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定位置并添加任何必要的受众细化。

1. 单击&#x200B;**[!UICONTROL 内容]**&#x200B;下拉列表，单击&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)），然后单击&#x200B;**[!UICONTROL 更改远程选件]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/remote_offer_3.png)

1. 在&#x200B;**[!UICONTROL 更改远程选件]**&#x200B;对话框中Select远程选件，然后单击&#x200B;**[!UICONTROL 添加]**。

1. 配置完活动。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
