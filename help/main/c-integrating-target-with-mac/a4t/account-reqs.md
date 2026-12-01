---
keywords: Analytics作为报表源；a4t；A4T；要求
description: 了解如何使用Analytics for [!DNL Target] (A4T)配置在Adobe [!DNL Target]中创建基于Adobe Analytics的活动所需的用户帐户要求。
title: 用户权限要求
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# 用户权限要求 {#a4t-permissions}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解在[!DNL Adobe Target] (A4T)中创建基于[!DNL Adobe Analytics]的活动时的用户帐户要求。

>[!ENDSHADEBOX]

在[!DNL Target]中创建基于[!DNL Analytics]的活动需要[!DNL Analytics]用户帐户和[!DNL Target]用户帐户。 定义[!DNL Analytics]活动时，必须先配置这两个帐户，然后才能选择报表包。 下表汇总了各项要求，及其后的各节介绍了如何满足这些要求。

| 产品 | 要求 |
|---|---|
| [!DNL Adobe Experience Cloud] | [!DNL Analytics]和[!DNL Target]用户帐户已链接到Adobe ID，并且该用户是一个或多个[!DNL Experience Cloud]组的成员，这些组有权访问[!DNL Analytics]和[!DNL Target]。 |
| [!DNL Adobe Analytics] | 用户有权访问报表包，并且已授予[!DNL Web Services Access]组的访问权限。 |
| [!DNL Adobe Target] | 无需其他权限。 |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

以下任务链接用户帐户并设置其组成员资格。 在[!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com)中完成它们。

### 将解决方案帐户关联到Adobe ID

[!DNL Analytics]和[!DNL Target]用户帐户必须链接到Adobe ID。

有关详细信息，请参阅[组织和帐户关联](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hans)。

### 配置 Experience Cloud 组成员资格

用户必须是一个或多个有权访问[!DNL Analytics]和[!DNL Target]的[!DNL Experience Cloud]组的成员。

有关详细信息，请参阅[管理Experience Cloud用户和产品](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=zh-Hans)。

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

要在给定的报表包上使用A4T，用户必须有权访问该报表包，并且必须向[!DNL Web Services Access]组授予访问权限。 以下步骤检查报表包访问权限并配置群组访问权限。

1. 在&#x200B;**[!UICONTROL Admin Console]**&#x200B;中，单击&#x200B;**[!DNL Analytics]**&#x200B;产品配置文件，然后单击&#x200B;**[!UICONTROL 权限]**&#x200B;选项卡。 选项卡列出了配置文件有权访问的报表包。

1. 确保[!DNL Target]中使用的报表包是用户产品配置文件中列出的报表包之一。

   下图显示了一个有权访问所有报表包的产品配置文件：

   ![Admin Console权限选项卡](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. 配置对&#x200B;**[!UICONTROL Web服务访问]**&#x200B;组的访问权限。 需要此访问权限才能使用[!DNL Analytics]作为[!DNL Target]的报表源。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
