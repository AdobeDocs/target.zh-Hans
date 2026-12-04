---
keywords: scene7;dynamic media classic;数字资产管理;资源;dam;内容库;交换图像
description: 将Adobe Target连接到Adobe Dynamic Media Classic (Scene7)，以便创作者可以在活动中使用来自Experience Cloud资源的图像选件和交换图像。
landing-page-description: 在“管理”中配置Scene7配置以在VEC和基于表单的体验编辑器中启用图像选件、内容库DAM工作流和交换图像操作。
short-description: 在“管理”中配置Scene7配置以在VEC和基于表单的体验编辑器中启用图像选件、内容库DAM工作流和交换图像操作。
title: 配置Dynamic Media Classic (Scene7)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 315670ca-a4d1-4808-b3ec-f2ac195c281a
TQID: 'https://experienceleague.adobe.com/LKbjwlGIxrgaU-2i6Ddn1wi-VjsSmpQPAxYkFHRNOYQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '530'
ht-degree: 3%
---
# 配置Dynamic Media Classic (Scene7) {#scene7-settings}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解Dynamic Media Classic (Scene7)集成支持哪些帐户和资源，以及如何将其连接到[!DNL Target]。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 管理]**&#x200B;下的&#x200B;**[!UICONTROL Scene7配置]**&#x200B;选项卡将[!DNL Adobe Target]连接到[!DNL Adobe Dynamic Media Classic]（以前为[!DNL Scene7]）。 该集成将数字资产管理(DAM)引入&#x200B;**[!UICONTROL 内容库]**&#x200B;并在活动中启用图像交换工作流。

有关该选项卡如何与其他管理任务配合使用的信息，请参阅[开始管理Target](/help/main/administrating-target/administrating-target.md)。 要在界面中找到&#x200B;**[!UICONTROL 管理]**，请参阅[了解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)。

{{permissions-update}}

## 集成支持的功能 {#what-it-enables}

设置&#x200B;**[!UICONTROL Scene7配置]**&#x200B;后，作者可以使用上载到[!DNL Target]活动中[!DNL Adobe Experience Cloud]资源文件夹的图像。 **[!UICONTROL 交换图像选件]**&#x200B;选项出现在活动工作流中，包括在[可视化体验编辑器和基于表单的体验编辑器](/help/main/c-experiences/experiences.md#experiences-overview)中。 有关VEC中的交换行为，请参阅[可视化体验编辑器选项](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。 如果未配置此设置，则在活动创建期间无法使用&#x200B;**[!UICONTROL 交换图像选件]**。

集成提供的资产属于Experience Cloud资产文件夹中的活动。 它&#x200B;**不**&#x200B;公开[!DNL Dynamic Media Classic]中的每个资产以用于[!DNL Target]活动。

配置后，在&#x200B;**[!UICONTROL 选件]**&#x200B;库中管理图像选件。 有关详细信息，请参阅[管理内容](/help/main/c-experiences/c-manage-content/manage-content.md)。

## 帐户和凭据 {#account-and-credentials}

已在&#x200B;**[!UICONTROL Scene7配置]**&#x200B;页面上输入了现有的[!DNL Dynamic Media]帐户及其凭据。

Adobe不再为新[!DNL Target]客户或新用户设置使用受限、免费的[!DNL Dynamic Media Classic]帐户。 此集成的现有登录凭据将继续工作。 有关帐户问题，请联系[!DNL Adobe]代表。

## 使用指南 {#usage-guidelines}

将图像与此集成一起使用时，请牢记以下限制：

* **图像选件，而不是存储URL：** [!DNL Dynamic Media]存储URL和发布的投放URL不同。 由于交付失败，因此不要从存储链接构建选件。 请改用[图像选件](/help/main/c-experiences/c-manage-content/manage-content.md)和交换图像工作流。
* **自定义代码中的公共URL：**&#x200B;要直接在选件或自定义代码中引用公共图像URL，请将图像托管在组织自己的Web服务器上，并使用该URL。 对于上传到Experience Cloud以供在[!DNL Target]定位工作流之外使用的图像，无法获取已发布的URL，因为合同不允许使用该使用。
* **符合条件的资源：**&#x200B;只有上传到Experience Cloud资源文件夹的资源（以及此集成支持的工作流）在作用域中，而不是完整的[!DNL Dynamic Media Classic]目录。

## 在Target中配置Scene7 {#configure-scene7}

使用以下步骤连接[!DNL Dynamic Media Classic] ([!DNL Scene7])：

1. 单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL Scene7配置]**。
1. 输入[!DNL Dynamic Media Classic]帐户信息：

   | 字段 | 描述 |
   |---|---|
   | **地区** | [!DNL Dynamic Media]帐户的区域：北美洲、欧洲或亚洲。 |
   | **临时文件夹** | Target文件夹之外手动上传到[!DNL Dynamic Media]的内容位置。 |
   | **电子邮件地址** | 用于登录到[!DNL Dynamic Media Classic] ([!DNL Scene7])的电子邮件地址。 |
   | **密码** | 用于登录到[!DNL Dynamic Media Classic] ([!DNL Scene7])的密码。 |

   ![Scene7配置字段](/help/main/administrating-target/assets/scene7-1.png)

1. 单击“提交”**&#x200B;**。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-scene7-settings.md}}
