---
keywords: FAQ;常见问题解答;Analytics for Target;A4T;量度;量度定义
description: 查找有关量度定义和使用Analytics for [!DNL Target] (A4T)的问题的答案。 A4T允许您将Analytics报表与Adobe [!DNL Target]活动结合使用。
title: 可在何处找到有关A4T的量度定义的信息？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '369'
ht-degree: 34%
---
# 量度定义 - A4T 常见问题解答

本主题包含有关量度定义和使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)报表源的常见问题解答。

## 活动成员资格何时到期？ 访客进入活动后，如果不再看到该活动，则其操作将在活动中计入多长时间？ {#section_41B4958F33534E4B96DEE0C981227A79}

+++回答
默认情况下，活动会在访客与活动进行最后一次交互后的第 90 天到期。 如果需要，ClientCare可以调整此设置。 但是，这是针对所有活动的全局设置，不能仅针对一个案例进行调整。

+++

## 配置目标量度时，为何无法访问高级设置选项？ {#adv-settings}

+++回答
[!UICONTROL 高级设置]选项不适用于使用[!DNL Analytics]作为报表源(A4T)的活动。

对于使用A4T的活动，目标量度始终使用“[!UICONTROL 递增计数并保持用户处于活动中]”和“[!UICONTROL 在每次展示]”设置。 这些设置是&#x200B;*不可配置的*。

对于非A4T活动，您可以使用[高级设置选项](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)来管理衡量成功的方式。 选项包括添加依赖项、选择是将用户保留在活动中还是将其删除，以及是为每个参加者还是每次展示都计算一次量度。 通过单击垂直省略号> [!UICONTROL 高级设置]，可在非A4T活动中访问[!UICONTROL 高级设置]选项，如下所示：

![高级设置](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

## 什么是计算量度？它们如何替换我以前使用的SiteCatalyst:Event mbox？ {#section_D59F4719E6B94758A2187427C17F8EF3}

+++回答
通过计算量度，您可以创建从区段或数学计算派生的自定义量度。 过去，您可能使用过 `SiteCatlayst:Event` mbox，例如其中 `evar27=shoes`，事件为 `purchase`；现在，您可以创建一个区段，其中 `evar27=shoes`，然后再创建一个计算量度，其中事件为 `purchase`，并且应用创建的区段。 这些量度可以随时创建，即使是在活动开始之后。 创建之后，便可以在 Analytics 的任何报表中使用此类量度。

+++

## A4T 是否可将转化归因于多个营销活动？ {#section_7F15C727206440CD86B3A8CE77087DF9}

+++回答
是，使用“完全分配”设置。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
