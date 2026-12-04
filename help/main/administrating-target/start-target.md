---
keywords: 管理;审批者角色;审批者
description: 在收到Adobe Experience Cloud的电子邮件邀请后，执行Adobe Target管理员应该执行的首要任务。
title: 管理员首要步骤
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# 管理员首要步骤 {#start-target}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Target]管理员在收到[!DNL Adobe Experience Cloud]的邀请后完成的第一个任务。

>[!ENDSHADEBOX]

第一项任务是受邀、接受邀请并链接[!DNL Target]帐户，然后分配&#x200B;**[!UICONTROL 审批者]**&#x200B;角色。 完成这些任务后，按照[管理用户](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)中的说明为[!DNL Target Standard]或[!DNL Target Premium]设置用户。

准备好配置帐户默认设置时，请参阅[开始管理Target](/help/main/administrating-target/administrating-target.md)。 有关在UI中查找&#x200B;**[!UICONTROL 管理]**&#x200B;的帮助，请参阅[了解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)。

## 受邀加入[!DNL Target] {#get-invited}

[!DNL Adobe Admin Console]中的系统管理员必须通过邀请管理员加入来将管理员添加为[!DNL Target]中的用户。 系统管理员还应将它们添加到一个或多个特定于角色的产品配置文件（用户组）。 这两项任务均在[Adobe Admin Console](https://adminconsole.adobe.com)中完成。

有关分步指南，请参阅Adobe企业文档中的[了解如何管理用户和产品配置文件](https://helpx.adobe.com/cn/enterprise/using/users.html)。

系统管理员完成这些步骤后，将发送邀请电子邮件。

## 接受邀请 {#accept-invitation}

收到加入[!DNL Adobe Experience Cloud]的邀请后，接受邀请、登录并接受&#x200B;**[!UICONTROL 最终用户许可协议]** (EULA)。

使用以下步骤接受邀请并将[!DNL Target]链接到[!DNL Experience Cloud]帐户：

1. 接受加入 [!DNL Adobe Experience Cloud] 的邀请。
1. 出现提示时，创建Adobe ID（如果尚不存在），或使用现有Adobe ID登录。
1. 接受&#x200B;**[!UICONTROL 使用条款]**。
1. 查看到目前为止已完成的步骤摘要，然后单击&#x200B;**[!UICONTROL 继续访问Experience Cloud]**。
1. 登录到[!DNL Adobe Experience Cloud]，然后单击&#x200B;**[!UICONTROL 关联帐户]**。

   >[!NOTE]
   >
   >如果未链接帐户，则无法访问[!DNL Target]。

   所有&#x200B;**[!UICONTROL Experience Cloud]**&#x200B;产品都会显示在链接页面上。 单击&#x200B;**[!UICONTROL 链接目标]**，然后输入[!DNL Target]用户名和密码。
1. 单击&#x200B;**[!UICONTROL 继续访问Experience Cloud]**。

   此时，可能还没有有权链接的产品配置文件。 系统管理员可以在[!DNL Adobe Admin Console]中分配这些权限。
1. 或者，观看介绍[!DNL Adobe Experience Cloud]的视频。
1. 要刷新权限并打开产品，请注销[!DNL Adobe Experience Cloud]，然后重新登录。

下一个任务是[分配审批者角色](#assign-approver)。

## 分配审批者角色 {#assign-approver}

接受邀请并登录后，确认[!DNL Target]出现在[!DNL Experience Cloud]帐户中，然后为[!DNL Target]分配&#x200B;**[!UICONTROL 审批者]**&#x200B;角色。

指导意见取决于组织的许可证：

* 有关[Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905)许可证，请参阅[了解如何指定角色和权限](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)。
* 有关[Target Premium](/help/main/c-intro/intro.md#premium)许可证，请参阅[步骤6：指定角色和权限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles)。



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
