---
keywords: 报表；报表；报表；Experience Cloud解决方案；时区；时区；货币；排除IP；预计收入提升；收入；收入提升；细粒度优先级；细粒度
description: 使用[!DNL Target]、[!DNL Adobe Analytics]或[!DNL Adobe Customer Journey Analytics]作为报表源，指定默认时区和货币格式，添加要从报表中排除的IP地址等。
title: 在[!DNL Target]中配置报表
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# 在[!DNL Target]中配置报表 {#reporting}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何配置帐户范围的报表设置：报表解决方案、时区和货币、要排除的IP地址、预计收入提升以及细粒度优先级。

>[!ENDSHADEBOX]

配置[!DNL Adobe Target]报表中使用的常规设置。 这些设置适用于整个[!DNL Target]帐户。

{{permissions-update}}

要访问&#x200B;**[!UICONTROL 报告]**&#x200B;配置页面，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 报告]。**

>[!NOTE]
>
>要排除设置的时区、货币和IP地址适用于使用[!DNL Target]报表的活动。 这些设置不适用于使用[Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)或[!DNL Customer Journey Analytics]作为报表源的活动。

![报告页面](/help/main/administrating-target/assets/reporting.png)

除了[报告解决方案](#solution)之外，此页面上还提供以下设置：

* **报告的时区：**&#x200B;指定用于报告的时区。
* **报表的货币：**&#x200B;指定用于报表的货币。
* 要从[!DNL Target]报告数据中排除的&#x200B;**IP：**&#x200B;指定要从报告数据中排除的任何IP地址，在新行中输入每个IP地址。 例如，排除内部公司地址可帮助确保报表数据反映客户在网站上的交互。
* **显示预计收入提升：**&#x200B;当为目标输入货币值时，将显示预计收入提升。 [!DNL Target]可以估计在所有用户都查看入选体验时将获得的收入提升。 默认情况下，预计提升功能处于禁用状态。

  只有[!DNL Experience Cloud]管理员用户可以启用或禁用此功能。 如果禁用预计提升，则界面中不会显示相应的字段。 禁用此功能不会导致数据丢失，包括用于估算的数据，因为估算所基于的数据是无论是否启用此功能而收集的。 有关详细信息，请参阅[预计收入提升](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)。

* **启用细粒度优先级：**&#x200B;允许从0到999的数字优先级条目。 根据设置，**[!UICONTROL 优先级]**&#x200B;的UI和选项会有所不同：可以使用“低”、“Medium”或“高”的传统设置，也可以启用0到999的细粒度优先级。

  如果将具有相同受众的多个活动分配到同一个位置，则需使用优先级。 如果将两个或更多活动分配到同一个位置，则会显示具有最高优先级的活动。

## 报表解决方案 {#solution}

设置用于确定哪些数据用于结果和报表的选项。

Select活动的报表源： [!DNL Target]、[!DNL Adobe Analytics]或[!DNL Adobe Customer Journey Analytics]。 创建活动时，还可以在三步引导式工作流中为每个活动选择报表源。

帐户级别设置确定可以创建和激活的活动：

| 帐户级别设置 | 可创建和激活的活动 |
|---|---|
| **[!DNL Adobe Target]** | 使用[!DNL Target]报表的活动 |
| **[!DNL Adobe Analytics]** | 使用[!DNL Analytics] (A4T)报表的活动 |
| **[!DNL Adobe Customer Journey Analytics]** | 使用[!DNL Customer Journey Analytics]报表的活动 |
| 每个活动&#x200B;**[!UICONTROL Select]** | 为其选择的报表源支持的任何活动 |

若要使用报表源不同于帐户级别设置的活动，请为每个活动&#x200B;]**将该设置更改为**[!UICONTROL  Select。

某些活动类型具有例外：

* **[!UICONTROL Automated Personalization]** (AP)：无论选择什么报表源，都允许创建和激活。 为活动选择[!DNL Analytics] ([Adobe Analytics作为Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)的报表源)或[!DNL Customer Journey Analytics] （[Adobe Customer Journey Analytics作为报表源](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)）时，不支持AP活动。 即使将其中任何一个指定为报表源，[!DNL Target]也用作AP活动的报表源。
* **[!UICONTROL 自动定位]**：无论在帐户级别选择什么报表源，都允许创建和激活。 选择[!DNL Customer Journey Analytics]作为活动的报表源时，不支持自动定位活动。 将[!DNL Customer Journey Analytics]指定为自动定位活动的报表源时，[!DNL Target]或[!DNL Analytics]可用作报表源。
* **[!UICONTROL 自动分配]**：这些活动可以使用[!DNL Customer Journey Analytics]作为报表源。 请参阅[创建使用 [!DNL Customer Journey Analytics] 作为报表源的活动](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source)。

有关支持的活动的矩阵，请参阅[!DNL Analytics] (A4T)的[支持的活动类型](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA)和[!DNL Customer Journey Analytics]的[支持的活动类型](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
