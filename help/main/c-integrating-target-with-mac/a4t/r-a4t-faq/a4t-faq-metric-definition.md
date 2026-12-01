---
keywords: FAQ;常见问题解答;Analytics for Target;A4T;量度;量度定义
description: 查找有关量度定义和使用Analytics for [!DNL Target] (A4T)的问题的答案。 A4T为[!DNL Target]活动启用Analytics报表。
title: 量度定义 - A4T 常见问题解答
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# 量度定义 - A4T 常见问题解答 {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解使用[!DNL Analytics]作为[!DNL Target] (A4T)的报表源时有关量度定义的常见问题解答。

>[!ENDSHADEBOX]

此页面回答了使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源时有关量度定义的常见问题。

+++ 活动成员资格过期

活动的默认过期时间是访客上次与活动交互后的90天。 在此之前，访客的操作将计入活动中，即使访客不再看到该活动。 如果需要，客户关怀团队可以调整此设置。 但是，这是针对所有活动的全局设置，不能仅针对一个案例进行调整。

+++

+++ 目标量度无法访问高级设置

**[!UICONTROL 高级设置]**&#x200B;选项不适用于使用[!DNL Analytics]作为报表源(A4T)的活动。

对于使用A4T的活动，目标量度在每次展示&#x200B;**设置时始终使用**&#x200B;[!UICONTROL &#x200B;递增计数并保持用户处于活动中&#x200B;]&#x200B;**和**。 这些设置是&#x200B;*不可配置的*。

对于非A4T活动，[高级设置选项](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)管理如何衡量成功。 选项包括添加依赖项、选择是将用户保留在活动中还是移除用户，以及是为每个参加者还是每次展示都计算一次量度。 通过单击垂直省略号> **[!UICONTROL 高级设置]**，可在非A4T活动中访问&#x200B;**[!UICONTROL 高级设置]**&#x200B;选项，如下所示：

![高级设置](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ 计算量度和SiteCatalyst:Event mbox

计算量度创建从区段或数学计算派生的自定义量度。 过去，使用`SiteCatalyst:Event` mbox的位置`evar27=shoes`和事件是`purchase`。 现在，创建一个区段，其中`evar27=shoes`，然后创建一个计算量度，其中事件为`purchase`，并应用该区段。 这些量度可以随时创建，即使是在活动开始之后。 然后可以在[!DNL Analytics]中的任何报表上使用它们。

+++

+++ 将转化归因于多个营销活动

可以，当使用“完全分配”设置时，A4T会将转化归因于多个营销活动。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
