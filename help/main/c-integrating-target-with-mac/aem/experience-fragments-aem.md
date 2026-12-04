---
keywords: 体验;json;AEM;Adobe Experience Manager;导出到 Adobe Target;体验片段;片段;XF
description: 了解如何在[!DNL Adobe Target]活动中使用[!DNL Adobe Experience Manager] [!UICONTROL 体验片段]。
title: AEM [!UICONTROL 体验片段]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# AEM [!UICONTROL 体验片段] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 体验片段]**&#x200B;以及如何在[!DNL Target]活动中使用它们。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中创建的&#x200B;**[!UICONTROL 体验片段]** (XF)可用于[!DNL Target]活动，以协助优化和个性化。

有关支持&#x200B;**[!UICONTROL 体验片段]**&#x200B;和&#x200B;**[!UICONTROL 内容片段]**&#x200B;的活动类型和编辑器，以及要了解有关这两种片段类型的更多信息，请参阅[AEM体验片段和内容片段概述](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)。

## 要求 {#requirements}

此功能需要[!DNL Adobe Experience Manager] (AEM)客户帐户。 必须在[!DNL Target]中设置&#x200B;**[!UICONTROL 体验片段]**&#x200B;功能，并且必须使用[!DNL AEM] as a Cloud Service或[!DNL AEM] 6.5（或更高版本）。 客户代表可帮助确保满足以下要求以使用此功能：

| 产品 | 要求 |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service或[!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard] 或 [!DNL Adobe Target Premium] 帐户 |

联系[Adobe Target客户关怀](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以启用集成并获取身份验证详细信息。

## 在[!DNL AEM]中设置[!UICONTROL 体验片段] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

要在[!DNL Target]中使用[!DNL AEM] **[!UICONTROL 体验片段]**，必须执行以下步骤。

### 第 1 步：将 [!DNL AEM] 与 [!DNL Target] 集成

以下文档介绍了该集成：

| 版本 | 文档 |
|---|---|
| [!DNL AEM] as a Cloud Service | [与Adobe Target集成](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | 使用Adobe I/O与Adobe Target集成[&#128279;](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=zh-Hans){target=_blank} |
| [!DNL AEM] 6.5 | [选择加入Adobe Analytics和Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=zh-Hans){target=_blank} |

### 第 2 步：创建体验片段

**[!UICONTROL 体验片段]**&#x200B;是在[!DNL AEM]中创建的。 有关更多信息，请参阅以下文档：

| 版本 | 文档 |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL 体验片段]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=zh-Hans){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL 体验片段]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=zh-Hans){target=_blank} |

### 步骤3：配置[!DNL AEM]以与[!DNL Target]共享[!UICONTROL 体验片段]

以下步骤假定组织中的某人已创建[!DNL Adobe Target]配置。

1. 从[!DNL AEM]中，选择所需的&#x200B;**[!UICONTROL 体验片段]**&#x200B;或其包含文件夹，然后单击&#x200B;**[!UICONTROL 属性]**。

1. 单击&#x200B;**[!UICONTROL 云服务]**&#x200B;选项卡，然后从&#x200B;**[!UICONTROL Cloud Service配置]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL Adobe Target]**。

1. 单击&#x200B;**[!UICONTROL 保存并关闭]**。

### 步骤4：发布[!UICONTROL 体验片段]并将其导出到[!DNL Target]

分步说明取决于[!DNL AEM]版本：

| 版本 | 文档 |
|---|---|
| [!DNL AEM] as a Cloud Service | [将[!UICONTROL 体验片段]导出到Adobe Target](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [将体验片段导出到Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=zh-Hans){target=_blank} |

## 在[!DNL Target]活动中使用[!UICONTROL 体验片段] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

执行上述任务后，**[!UICONTROL 体验片段]**&#x200B;将显示在[!DNL Target]中的&#x200B;**[!UICONTROL 选件]**&#x200B;页面上。

### 导入行为 {#import-behavior}

以下几点描述如何将&#x200B;**[!UICONTROL 体验片段]**&#x200B;导入到[!DNL Target]中：

* [!DNL Target]当前查找&#x200B;**[!UICONTROL 体验片段]**&#x200B;以每10分钟导入一次。 导入的&#x200B;**[!UICONTROL 体验片段]**&#x200B;应在10分钟内在[!DNL Target]内可用，但以后，此时间应会缩短。
* **[!UICONTROL 体验片段]**&#x200B;作为HTML或JSON选件导入到[!DNL Target]中。 **[!UICONTROL 体验片段]**&#x200B;的“主要”版本保留在[!DNL AEM]中。 无法在[!DNL Target]中编辑&#x200B;**[!UICONTROL 体验片段]**。
* 无法使用[!DNL Adobe Developer]创建&#x200B;**[!UICONTROL 体验片段]**。 使用AEM创建&#x200B;**[!UICONTROL 体验片段]**，如上所述。
* 如果&#x200B;**[!UICONTROL 体验片段]**&#x200B;在AEM中更新，则必须再次发布并导出到[!DNL Target]，以便[!DNL Target]可以使用最新更改。

### 在Target中查看体验片段 {#view-fragments}

选件列表可由&#x200B;**[!UICONTROL HTML XF]**&#x200B;和&#x200B;**[!UICONTROL JSON XF]**&#x200B;过滤和搜索，以区分导出到[!DNL Target]的&#x200B;**[!UICONTROL 体验片段]**&#x200B;类型。

![按体验片段类型筛选：Target UI 中的 HTML 或 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

要查看有关&#x200B;**[!UICONTROL 体验片段]**&#x200B;的其他信息，请将鼠标悬停在列表中的&#x200B;**[!UICONTROL 查看]**&#x200B;图标![信息图标](/help/main/assets/icons/InfoOutline.svg)上。 该信息包括&#x200B;**[!UICONTROL 名称]**、**[!UICONTROL 类型]**、**[!UICONTROL 选件ID]**、**[!UICONTROL 选件路径]**&#x200B;和最后的修改。 单击&#x200B;**[!UICONTROL 查看完整详细信息]**&#x200B;可查看引用此选件的活动。

![体验片段信息弹出窗口](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### 在活动中使用体验片段 {#consume-fragments}

可以使用[可视化体验编辑器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)在[!DNL Target]活动中使用&#x200B;**[!UICONTROL 体验片段]**。

>[!TIP]
>
>对&#x200B;**[!UICONTROL 体验片段]**&#x200B;使用人工智能、机器学习和推荐：
>
>* 要充分利用[!DNL Target] AI和ML功能，请在创建活动时选择[自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)或[自动定位](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。
>
>* **[!UICONTROL 体验片段]**&#x200B;在[!DNL Recommendations]活动中不受支持。 但是，要将&#x200B;**[!UICONTROL 体验片段]**&#x200B;用于推荐，请创建&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动（包括&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**）或&#x200B;**[!UICONTROL 体验定位]** (XT)活动，并[将推荐作为选件](/help/main/c-recommendations/recommendations-as-an-offer.md)。

#### 使用VEC使用体验片段 {#consume-vec}

1. 在[!DNL Target]中，在[可视化体验编辑器](/help/main/c-experiences/experiences.md#experiences-overview)中创建或编辑体验时，单击页面上要插入[!DNL AEM]内容的位置，然后单击&#x200B;**[!UICONTROL 替换内容]** > **[!UICONTROL 体验片段]**&#x200B;以显示&#x200B;**[!UICONTROL 体验片段]**&#x200B;对话框。

   **[!UICONTROL 体验片段]**&#x200B;对话框显示在[!DNL AEM]中创建的内容，该内容现在可从[!DNL Target]中以本地方式使用。

   >[!NOTE]
   >
   >**[!UICONTROL 替换内容]**&#x200B;选项不适用于图像。 要对图像使用此选项，请单击包含所需图像的容器元素。

   ![体验片段列表图像](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Select所需的&#x200B;**[!UICONTROL 体验片段]**，然后单击&#x200B;**[!UICONTROL 添加]**。

1. 配置完活动。 配置取决于活动类型：

   | 活动类型 | 文档 |
   |---|---|
   | **[!UICONTROL A/B 测试]** | [创建 A/B 测试](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL 自动分配]** | [自动分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Auto-Target（自动定位）]** | [Auto-Target（自动定位）](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [创建Automated Personalization活动](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL 体验定位]** (XT) | [创建体验定位活动](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **[!UICONTROL A/B测试]**&#x200B;或&#x200B;**[!UICONTROL XT]**&#x200B;活动中的&#x200B;**推荐** | [选件形式的推荐](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>在[!DNL Target]中导出为JSON的&#x200B;**[!UICONTROL 体验片段]**&#x200B;无法在使用VEC创建的活动中使用。 基于VEC的活动仅支持HTML **[!UICONTROL 体验片段]**。 要使用JSON **[!UICONTROL 体验片段]**，请在使用[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md)创建的活动中使用它们。

#### 使用基于表单的体验编辑器来使用体验片段 {#consume-fbec}

1. 在[!DNL Target]中，在[基于表单的体验编辑器](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)中创建或编辑体验时，在页面上选择要插入[!DNL AEM]内容的位置，单击&#x200B;**[!UICONTROL 更多详细信息]**&#x200B;图标（![更多详细信息图标](/help/main/assets/icons/MoreSmall.svg)），然后选择&#x200B;**[!UICONTROL 更改体验片段]**&#x200B;以显示&#x200B;**[!UICONTROL 更改体验片段]**&#x200B;对话框。

   ![体验片段列表图像](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   **[!UICONTROL 体验片段]**&#x200B;对话框显示在[!DNL AEM]中创建的内容，该内容现在可从[!DNL Target]中以本地方式使用。

1. Select所需的&#x200B;**[!UICONTROL 体验片段]**，然后单击&#x200B;**[!UICONTROL 添加]**。

1. 配置完活动。

## 从导出到[!DNL Target]的[!UICONTROL 体验片段]中删除clientlibs和无关的HTML {#remove-clientlibs}

在AEM交付的页面上将&#x200B;**[!UICONTROL 体验片段]**&#x200B;选件与[!DNL Target]一起使用时，目标页面已包含必要的客户端库。 选件中的无关HTML元素也不是必需的。

有时整个HTML页面会包装&#x200B;**[!UICONTROL 体验片段]**&#x200B;并导致问题。 确保&#x200B;**[!UICONTROL 体验片段]**&#x200B;是HTML的一小部分，而不是包含HTML、HEAD、BODY等的完整HTML页面。

有关详细信息，请参阅[AEM 6.5：从导出到Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}的[!UICONTROL 体验片段]中删除clientlibs。

## 培训视频：将AEM [!UICONTROL 体验片段]用于[!DNL Adobe Target] {#training-video}

以下视频介绍如何设置和使用&#x200B;**[!UICONTROL 体验片段]**：

>[!VIDEO](https://video.tv.adobe.com/v/38075?captions=chi_hans)

>[!NOTE]
>
>已删除在4:54讨论的[!DNL AEM]深层链接功能。

有关更多详细信息，请参阅[在Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=zh-Hans)中使用[!UICONTROL 体验片段]。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
