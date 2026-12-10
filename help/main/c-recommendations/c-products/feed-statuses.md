---
keywords: 推荐信息源；信息源状态；上传错误；测试连接；故障排除
description: 了解如何在[!DNL Adobe Target] [!DNL Recommendations]中读取馈送的状态、了解上传错误并修复常见馈送失败。
title: '[!DNL Target Recommendations]中的信息源状态和上载错误'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# 馈送状态和上传错误 {#feed-statuses}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何读取馈送的状态、了解上传错误并修复常见馈送故障。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 信息源]**&#x200B;列表中的信息源状态和指示器来跟踪信息源的进度。 有关创建馈送的信息，请参阅[馈送](/help/main/c-recommendations/c-products/feeds.md)。

## 信息源状态 {#status}

以下是信息源可能具有的几种状态：

| 状态 | 描述 |
|--- |--- |
| **[!UICONTROL 正在同步]** | 正在将信息源设置详细信息保存到[!DNL Target]。 |
| **[!UICONTROL 同步失败]** | 无法将信息源设置详细信息保存到[!DNL Target]。 请重试。 |
| **[!UICONTROL 没有运行的信息源]** | 您已创建信息源，但尚未安排该信息源（频率设置为“从不”）。 |
| 已计划在 &lt;日期和时间>** 运行 | 信息源尚未运行，但已计划在指定的日期和时间运行。 |
| **[!UICONTROL 正在等待下载]** | [!DNL Target]正在准备下载信息源文件。 |
| **[!UICONTROL 正在下载信息源文件]** | [!DNL Target]正在下载信息源文件。 |
| **[!UICONTROL 正在导入项目]** | [!DNL Target]正在从信息源文件导入项目。 |
| 已在&#x200B;*指定时间*&#x200B;成功导入信息源 | [!DNL Target]已将信息源文件导入其内容交付系统。 已在内容交付系统中对项目属性进行了更改，这些更改将很快地反映在交付的推荐中。 如果没有看到预期的更改，请重试并刷新包含推荐的页面。<br>注意：<ul><li>如果对项目属性所做的更改导致项目被排除在推荐之外，则会立即反映该排除项。 如果项目是新添加的，或者对属性的更改导致该项目不再&#x200B;*从推荐中*，则在下一次算法更新之前不会反映此项目，此过程将在24小时内发生。</li><li>显示此状态时，更新可能尚未反映在&#x200B;**[!UICONTROL 目录搜索]** UI中。 **[!UICONTROL 目录搜索]**&#x200B;中列出了单独的状态，指示上次更新可搜索目录的时间。</li></ul> |
| **[!UICONTROL 已部分导入]** | 未上载信息源文件的所有行。 查看[了解馈送失败的原因](#upload-errors)。 |
| **[!UICONTROL 未能编入索引]** | 索引操作失败。 请重试。 |
| 找不到&#x200B;**[!UICONTROL 服务器]** | FTP、SFTP或URL位置无效或无法访问。 |

## 了解馈送失败的原因 {#upload-errors}

当馈送无法上载或仅导入其某些项目时，**[!UICONTROL 馈送]**&#x200B;列表的&#x200B;**[!UICONTROL 状态]**&#x200B;列显示&#x200B;**[!UICONTROL 上载失败]**、**[!UICONTROL 文件分析失败]**&#x200B;或&#x200B;**[!UICONTROL 已部分导入]**。 要找出错误所在，请使用以下选项之一。

**选项1：打开馈送详细信息**

1. 在&#x200B;**[!UICONTROL 馈送]**&#x200B;列表中，选择&#x200B;**[!UICONTROL 上载失败]**、**[!UICONTROL 文件分析失败]**&#x200B;或&#x200B;**[!UICONTROL 部分导入]**&#x200B;状态的馈送。

   详细信息对话框显示上次尝试的日期和时间、源类型、馈送文件的位置以及导入的项目数与文件中的项目数的对比。

1. 对于部分导入的馈送，单击&#x200B;**[!UICONTROL 查看失败的项目]**&#x200B;以显示无法导入的项目以及每次失败的原因，以及行和实体ID。

   ![创建信息源页面](../assets/feeds_7.png)

1. 单击&#x200B;**[!UICONTROL 查看上载历史记录]**&#x200B;以显示馈送的上载。

1. 如果您的组织有权访问同事，您还可以单击&#x200B;**[!UICONTROL 向同事寻求帮助]**&#x200B;以获取帮助以修复错误。

   ![创建信息源页面](../assets/feeds_8.png)

**选项2：打开上载历史记录**

1. 在&#x200B;**[!UICONTROL 馈送]**&#x200B;列表中，单击馈送的&#x200B;**[!UICONTROL 更多操作]**&#x200B;图标（![更多操作图标](/help/main/assets/icons/MoreSmallList.svg)），然后选择&#x200B;**[!UICONTROL 查看上传历史记录]**。

   ![创建信息源页面](../assets/feeds_5.png)

1. 运行中的Select **[!UICONTROL 查看错误]**&#x200B;未能查看原因。

   ![创建信息源页面](../assets/feeds_6.png)

1. 如果您的组织有权访问同事，您还可以单击&#x200B;**[!UICONTROL 向同事寻求帮助]**&#x200B;以获取帮助以修复错误。

找到原因后，单击&#x200B;**[!UICONTROL 编辑信息源]**，更改信息源配置或信息源文件，然后单击&#x200B;**[!UICONTROL 保存]**。

有关常见错误的原因，请参阅[馈送上传错误疑难解答](#troubleshoot-upload-errors)。


## 馈送上传错误疑难解答 {#troubleshoot-upload-errors}

下表列出了当馈送无法仅上载或导入其某些项目时可能发生的错误，以及如何修复这些错误。

| 错误 | 解决方案 |
|---|---|
| **找不到文件(404)** | 在馈送URL处未找到文件。 检查文件路径是否正确，以及文件是否仍然存在。 |
| **访问被拒绝(403)** | 承载文件的服务器拒绝访问。 请确保该文件可公开访问或允许[!DNL Target]下载它。 |
| **身份验证失败（401或凭据）** | [!DNL Target]无法登录到承载该文件的服务器。 更新信息源的用户名和密码。 |
| **未找到服务器(DNS)** | 找不到服务器地址。 检查信息源URL中的主机名。 |
| **连接被拒绝或超时** | [!DNL Target]无法连接到承载该文件的服务器。 确保服务器联机并接受连接。 |
| **客户服务器错误** | 承载文件的服务器返回了一个错误。 检查服务器是否正常工作。 |
| **FTP或FTPS下载失败** | [!DNL Target]无法从您的FTP服务器下载文件。 检查FTP主机、文件路径和凭据。 |
| 无法检索&#x200B;**文件** | [!DNL Target]无法检索文件。 检查信息源URL是否正确且可访问。 |
| **不支持的文件格式** | 文件格式不受支持。 信息源必须是CSV或[!DNL Google Product Feed]文件。 |
| **标头缺失或无效** | 标题行缺失或不完整。 确保第一行包含所有必需的列名称。 查看[CSV格式](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)。 |
| 找不到&#x200B;**FTP文件夹** | 在馈送设置中找不到FTP文件夹。 检查文件夹路径。 |
| **找不到Analytics分类** | [!DNL Target]无法找到信息源使用的[!DNL Analytics]分类。 检查信息源设置中的分类。 |
| **已部分导入** | 已跳过某些行，因为它们无效，因此[!DNL Recommendations]可能缺少某些项。 查看失败的项目，然后更正源文件。 查看[CSV格式](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)。 |
| **刷新失败** | 保存馈送时，[!DNL Adobe]端出现错误。 创建客户关怀票证。 |
| **任何其他错误** | 如果您的组织有权访问同事，请单击&#x200B;**[!UICONTROL 向同事寻求帮助]**&#x200B;以解决该错误。 |

修复问题后，编辑馈送并使用&#x200B;**[!UICONTROL 测试连接]**&#x200B;确认[!DNL Target]可以访问馈送，然后保存馈送。
