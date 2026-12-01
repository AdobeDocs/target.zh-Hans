---
keywords: 内容库;资产;注释;复制;删除资产;下载资产;编辑内容;共享卡片;查看内容属性
description: 了解如何在Adobe [!DNL Target]选件库中管理代码和图像选件。 了解如何查看优惠的详细信息，以及如何编辑、复制、移动或删除优惠。
title: 如何处理选件库中的内容？
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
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
source-wordcount: '773'
ht-degree: 31%
---
# 处理资产库中的内容

有关您对[!DNL Adobe Target]中内容库中的资产所能执行的任务的信息，包括注释、复制、删除、下载、编辑、共享和查看属性。

1. 单击&#x200B;**[!UICONTROL 选件]** > **[!UICONTROL 代码选件]**&#x200B;或&#x200B;**[!UICONTROL 图像选件]**。

   ![代码选件和图像选件选项卡](/help/main/c-experiences/c-manage-content/assets/offers-both.png)

   有关搜索产品建议库和创建智能收藏集的更多信息，请参阅[过滤和搜索内容](/help/main/c-experiences/c-manage-content/filter-and-search-content.md#concept_3B59B8F025BF4CEA82ECC5199D365276)。

1. （可选）在[!UICONTROL 卡片视图]和[!UICONTROL 列表视图]之间进行切换，单击内容库右上角的[!UICONTROL 卡片视图]图标或[!UICONTROL 列表视图]图标。 您还可以在查看[!UICONTROL 列表视图]时使用[!UICONTROL 视图设置]进一步配置列。

   下图显示了查看[!UICONTROL 列表视图]时可用的选项：

   ![列表视图选项](/help/main/c-experiences/c-manage-content/assets/view-settings-options.png)

1. 按照以下部分所述，执行所需的操作：

## 代码产品建议选项

查看[!UICONTROL 代码选件]页面时，您可以对项目执行以下操作（方法是将鼠标悬停在选件或文件夹上，然后选择相应的操作图标）。

![代码选件选项卡上的悬停图标](/help/main/c-experiences/c-manage-content/assets/code-offers-hover-icons.png)

* **信息**：查看选件信息。
* **编辑**：编辑文件夹或选件。
* **复制**：复制选件。 通过复制并编辑选件，您可以轻松创建类似的新选件。
* **移动**：单击“移动”图标，导航到要将选件或文件夹移动到的位置，然后单击&#x200B;**[!UICONTROL 放置]**&#x200B;图标。 例如，您可以将一个或多个文件夹移动到另一个文件夹以创建子文件夹。 单击[!UICONTROL 清除选定内容]可取消选择您选择的选件或文件夹。
* **删除**：删除选件或文件夹。 请参阅[删除项](#delete)时的注意事项。

## 图像产品建议选项

查看[!UICONTROL 图像选件]页面时，您可以对项目执行以下操作（方法是将鼠标悬停在选件或文件夹上，然后选择相应的操作图标）。

下图显示了查看[!UICONTROL 卡片视图]时悬停的图标。

在卡片视图中，![将图标悬停在“图像选件”选项卡上](/help/main/c-experiences/c-manage-content/assets/image-offers-hover-icons.png)

下图显示了查看[!UICONTROL 列表视图]时悬停的图标。 要显示图标，请单击列表中的项目。

处于列表视图时，![将图标悬停在“图像选件”选项卡上](/help/main/c-experiences/c-manage-content/assets/list-view-hover.png)

* **Select**： Select一个或多个要对其执行以下操作：

  * 下载
  * 复制
  * 移动
  * 删除（请参阅删除项[&#128279;](#delete)时的注意事项。）

  要对其执行以下操作，Select会提供一个或多个图像选件：

  * 共享
  * 下载
  * 查看属性
  * 编辑
  * 注释
  * 移动

* **下载**：下载图像选件或文件夹及其内容。
* **查看属性**：查看项目的属性。 确保单击[!UICONTROL 基本]选项卡和[!UICONTROL 高级]选项卡以查看所有可用信息。 单击属性页面上的铅笔图标，可编辑属性并添加更多信息。 您可以添加元数据信息、发布状态和许可证数据。
* **更多操作**：在[!UICONTROL 卡片视图]中显示其他选项。
* **编辑**：编辑文件夹或选件。
* **批注**：为资源添加注释。 单击资产，选择要添加注释的区域，然后键入注释。
* **复制**：复制选件。 通过复制并编辑选件，您可以轻松创建类似的新选件。

## 删除项目时的注意事项 {#delete}

* 您可以删除包含任意数量的资产和子文件夹的整个文件夹。 此功能在 Target UI 以及 Adobe Experience Cloud Assets UI 中均可用。
* 如果删除含有大量图像的文件夹，则在UI刷新以显示最终状态之前，后台运行的进程可能需要花费一些时间（几分钟）。 所需的时间与图像数量成正比，而与图像大小无关。 删除 2,000 张图像预计需要 10 分钟。 您可以继续执行其他工作，并在几分钟后检查最终状态以验证是否已完成删除。
* 可以删除“图像产品建议”库中的非空文件夹。 如果该文件夹中的所有图像均未在任何活动中引用，则将删除整个文件夹及其内容。 如果在任何活动中引用了该文件夹中的某些图像，则将删除所有未引用的图像，但会保留已引用的图像和包含这些图像的文件夹。

## 培训视频：内容存储库![概述徽章](/help/main/assets/overview.png)

以下视频包含有关管理内容的信息。 (4:56)

* [Experience Cloud 资产库](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html)与 Target 内容库之间的关联
* 自定义 HTML 选件
* 可视化体验编辑器中的自定义 HTML 选件

>[!VIDEO](https://video.tv.adobe.com/v/3507960?captions=chi_hans)
