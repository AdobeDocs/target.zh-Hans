---
keywords: 内容;资产;管理内容;产品建议;管理资产;进入选择模式;选择模式
description: 了解如何使用Adobe Target中的选件库来管理代码和图像选件。
title: 如何管理代码和图像选件？
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# 产品建议

使用[!DNL Adobe Target]中的[!UICONTROL 选件]库管理代码选件和图像选件内容。

1. 单击&#x200B;**[!UICONTROL 选件]**&#x200B;可打开选件库。

   产品建议库中包含通过 [!DNL Target Standard/Premium]、[!DNL Target Classic]、[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] (AMS) 及 API 设置的产品建议。 在 [!DNL Target Classic] 或其他解决方案中创建的产品建议可以在 [!DNL Target Standard/Premium] 中进行编辑。

   [!UICONTROL 选件]页面右侧有两个选项卡：[!UICONTROL 代码选件]和[!UICONTROL 图像选件]，可让您按类型查看选件。

   ![选件页面显示“代码选件”和“图像选件”选项卡](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. （可选）单击&#x200B;**[!UICONTROL 类型]**&#x200B;下拉列表以按类型筛选选件（HTML选件、[体验片段](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md)、[重定向选件](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[远程选件](/help/main/c-experiences/c-manage-content/about-remote-offers.md)、[JSON选件](/help/main/c-experiences/c-manage-content/create-json-offer.md)和[文件夹](/help/main/c-experiences/c-manage-content/create-content-folder.md)）。

   ![offers_filter图像](assets/offers_filter.png)

1. （可选）单击&#x200B;**[!UICONTROL Source]**&#x200B;下拉列表以按源（Adobe Target、Adobe Target Classic和Adobe Experience Manager）过滤选件。

1. （可选）将鼠标悬停在[!UICONTROL 代码选件]选项卡上所需的选件或文件夹上，然后单击所需的图标，以执行其他任务。

   ![代码选件选项](assets/offer-picker-large.png)

   选项包括：

   * 视图（有关详细信息，请参阅下面的[查看选件定义](#section_6B059DD121434E6292CAB393507D010E)。）
   * 编辑
   * 复制
   * 移动（例如，要将一个或多个项目移动到文件夹中，请单击所需项目的&#x200B;**[!UICONTROL 移动]**&#x200B;图标，单击所需文件夹，然后单击&#x200B;**[!UICONTROL 放置]**。）
   * 删除

   根据您的权限，您可能不会看到所有选项的图标。 例如，具有[!UICONTROL 观察者]权限的用户无权使用[!UICONTROL 复制]选项。

   有关可对选件和文件夹执行的任务的详细信息，请参阅[处理资源库中的内容](/help/main/c-experiences/c-manage-content/assets-working.md)。

1. （可选）将鼠标悬停在[!UICONTROL 图像选件]选项卡上所需的图像选件或文件夹上，然后单击所需的图标，以执行其他任务。

   ![图像选件选项](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   选项包括：

   * 选择
   * 下载
   * 查看属性
   * 编辑
   * 注释
   * 复制

   有关可对选件和文件夹执行的任务的详细信息，请参阅[处理资源库中的内容](/help/main/c-experiences/c-manage-content/assets-working.md)。

   >[!NOTE]
   >
   >图像选件不是[企业用户权限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)模型的一部分。


## 查看选件定义 {#section_6B059DD121434E6292CAB393507D010E}

您可以在[!UICONTROL 选件]库中的弹出卡片中查看选件定义详细信息，而无需打开选件。

例如，通过单击信息图标，可访问HTML选件的以下选件定义卡片：

![优惠卡 — html图像](assets/offer-card-html-new.png)

其中提供了以下信息：

* 名称
* 选件 ID
* 类型
* 上次修改时间

单击[!UICONTROL 查看完整详细信息]链接可查看选件内容和引用代码选件的活动。 利用此功能，您可以避免在编辑选件时对其他活动造成影响。 信息包括[!UICONTROL 实时活动]和[!UICONTROL 非活动活动]。

每个卡上的可用信息因选件类型而异： HTML选件、[体验片段](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md)、[重定向选件](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[远程选件](/help/main/c-experiences/c-manage-content/about-remote-offers.md)或[JSON选件](/help/main/c-experiences/c-manage-content/create-json-offer.md)。

优惠详细信息功能不适用于图像优惠。

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507960?captions=chi_hans)

-->
