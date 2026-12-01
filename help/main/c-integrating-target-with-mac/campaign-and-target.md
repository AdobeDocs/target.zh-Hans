---
keywords: 概述和参考
description: 了解如何将Adobe [!DNL Target]与Adobe Campaign结合使用来优化电子邮件内容。
title: 将 Target 与 Adobe Campaign 集成
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# 将[!DNL Target]与Adobe Campaign集成 {#campaign-target-integration}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Target]和[!DNL Adobe Campaign]如何协作以优化电子邮件内容，包括限制和在电子邮件中包含[!DNL Target]选件的步骤。

>[!ENDSHADEBOX]

带[!DNL Adobe Campaign]的[!DNL Target]优化电子邮件内容。 已在[!DNL Target]中创建重定向选件，[!DNL Adobe Campaign]管理电子邮件选件。 例如，可以为男性收件人和女性收件人显示不同的选件。

## 集成的工作原理 {#how-it-works}

打开电子邮件时，即会开始进行集成。 当客户打开电子邮件时，会向[!DNL Target]发出呼叫，并显示内容的动态版本。 该内容包含一个所有浏览器均支持的静态图像。 [!DNL Target]跟踪受众或会话级别对选件的反应，该数据可在[!DNL Target]报表中找到。

[!DNL Target]可以跟踪以下数据：

* 用户代理
* IP 地址
* 地理位置
* 与[!DNL Target]中的访客ID关联的区段（须经法律批准）
* 来自[!DNL Campaign]数据集市的数据

这两个解决方案都用于设置集成的不同部分：

| 解决方案 | 集成的一部分 |
|---|---|
| [!DNL Target] | 原始框和体验 |
| [!DNL Campaign] | 投放 |

>[!NOTE]
>
>在使用 rawbox 和 [!DNL Target] 时，请参阅[创建允许列表，其中指定有权将 mbox 调用发送到 Target 的主机](/help/main/administrating-target/hosts.md#allowlist)下的重要安全声明。

## 限制 {#limitations}

该集成具有以下限制：

* 无法个性化内容，因为只能使用图像。
* 未在[!DNL Adobe Campaign]中合并跟踪。
* 没有统一的用户体验。

## 开始之前 {#section_FF19BF1BCA064260930BF6C141313B0E}

在使用[!DNL Adobe Campaign]设置目标电子邮件优惠之前，请在[!DNL Target]中设置以下内容：

* 两个或更多[!DNL Target]重定向选件

  请参阅[创建重定向选件](/help/main/c-experiences/c-manage-content/offer-redirect.md)。

* [!DNL Target]活动，具有适用于每个选件和所需[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)的体验。

  请参阅[重定向到 URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)。

在设置集成的[!DNL Campaign]部分之前，在[!DNL Target]中启动活动。

## 在[!DNL Adobe Campaign]电子邮件中包含[!DNL Target]选件 {#section_B201BBE27A704E18AF0D553F35695837}

[!DNL Target]选件作为[!DNL Adobe Target]提供的动态图像包含在[!DNL Adobe Campaign]的电子邮件中。

1. 在[!DNL Adobe Campaign]中创建电子邮件。

1. 在电子邮件属性中，单击&#x200B;**[!UICONTROL 包含]** > **[!UICONTROL 由 Adobe Target 提供的动态图像]**。

1. 从共享的资产中选择默认图像。

1. 指定位置 (rawbox)。

1. 添加任何其他决策参数，例如收件人的性别。

1. 预览电子邮件，并为每个选件至少选择一个收件人（在此示例中，选择的是一位男性和一位女性）。

1. 在[!DNL Campaign]中，定义用于控制租户活动和名称的[!DNL Target] Edge服务器。

1. 指定用于[!DNL Adobe Experience Cloud]的外部帐户，以便可以访问[!DNL Experience Cloud]中的资源。

有关详细信息，请参阅[!DNL Adobe Campaign]文档。

## 视频：将[!DNL Target]与[!DNL Campaign]集成 {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508014?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
