---
keywords: 集成;角色;用户权限;Admin Console
description: 了解如何通过Adobe Target中的所需角色授予现有Adobe I/O集成访问所有工作区的权限。
title: 授予 Adobe I/O 集成访问工作区的权限并分配角色
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# 授予 Adobe I/O 集成访问工作区的权限并分配角色 {#grant-io-access}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何授予现有Adobe I/O集成访问组织工作区的权限，并在[!DNL Target Premium]中为他们分配角色。

>[!ENDSHADEBOX]

**[!UICONTROL 企业权限]**&#x200B;允许[!DNL Target]客户使用单个组织，但会根据其不同的团队或工作流程将其划分为多个工作区。 该功能有助于跨团队高效地扩展优化程序。

>[!NOTE]
>
>“属性和权限”功能作为 [Target Premium](/help/main/c-intro/intro.md#premium) 解决方案的一部分提供。 如果没有 [!DNL Target Premium] 许可证，它们将无法在 [!DNL Target Standard] 中使用。

## 需要操作 {#action-needed}

如果客户当前使用API对所有工作区中的资源（活动、受众、选件和报表）执行CRUD操作，则需要根据用例，授予其现有Adobe I/O集成使用所需的角色访问所有工作区的权限。 为此，请在[!DNL Adobe Admin Console]中选择每个[!DNL Target] **[!UICONTROL 产品配置文件]**，然后在&#x200B;**[!UICONTROL 集成]**&#x200B;选项卡中添加集成。 在9月版之前，无论从&#x200B;**[!UICONTROL 产品角色]**&#x200B;下拉列表中进行任何选择，所有集成操作都具有&#x200B;**[!UICONTROL 审批者]**&#x200B;访问权限。 现在可以选择所需的角色。

>[!NOTE]
>
>如果未执行此操作，则在[!DNL Target] 2019年9月版发布后，访问控制激活和访问将限制为默认工作区（如果这是组织当前设置的方式）。 预先设置集成不会产生不良影响，因此越早进行此更改越好。 根据组织内的工作区数量，此流程只需单击几次，即可使用所需的角色将现有集成添加到工作区中。

## 授予访问权限并分配角色 {#grant-access}

1. 打开&#x200B;**[Adobe Admin Console](https://adminconsole.adobe.com)**。

1. 单击&#x200B;**[!UICONTROL 产品]**&#x200B;选项卡，然后选择所需产品的名称。

   ![在 Adobe Admin Console 中选择产品](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. 选择所需的工作区（产品配置文件）。

   ![选择产品配置文件](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. 单击&#x200B;**[!UICONTROL 集成]**&#x200B;选项卡。

1. （视情况而定）若要添加新集成，请单击“添加集成”**&#x200B;**，选择所需的集成，然后单击“保存”**&#x200B;**。

1. 从&#x200B;**[!UICONTROL 产品角色]**&#x200B;下拉列表中选择该工作区的所需角色。 有关每个角色的描述，请参阅[术语和定义](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
