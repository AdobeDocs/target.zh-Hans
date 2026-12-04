---
keywords: Target;报表;报表设置;超常订单;极端值
description: 了解如何在Adobe [!DNL Target]中排除影响报表的极端值，以便少数异常订单不会影响您的活动结果。
title: 如何在报表中排除极端值？
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# 排除极端值 {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在[!DNL Adobe Target]报表中标记极端订单值，以及如何从报表数据中将其排除。

>[!ENDSHADEBOX]

排除极端值可防止一些异常订单影响[!DNL Adobe Target]报表中的活动结果。 一个不寻常订单的例子是，教练为整个团队购买制服，而不是购买个人制服的单个购物者。

>[!NOTE]
>
>**[!UICONTROL 排除极端值]**&#x200B;标志仅适用于具有&#x200B;**[!UICONTROL 收入]**&#x200B;和&#x200B;**[!UICONTROL 参与]**&#x200B;度量类型的活动。

## 如何标记极端值

[!DNL Target]可根据以下规则自动标记极端值。 您可以在显示和排除报表中的标记值之间切换。

* 活动的极端值会在活动运行一小时或收到15份订单（以先出现者为准）后被排除。
* 当值高于或低于平均订单值超过3个标准偏差时，该值属于极端值。 该计算使用最后一个月的数据，直到生成数据的时间为止。
* 已标记订单的订单值将替换为上个月体验的平均订单值，极端值除外。 在&#x200B;**[!UICONTROL 订单详细信息]**&#x200B;报表和CSV下载中（用于每日结果），该订单也被标记为极端。

## 何时使用过滤器

该过滤器对于RPV特别有用。 RPV将转化率和平均订单价值结合在一起，往往暴露出这两个指标的波动性。 如果您使用RPV，但订单似乎不是正态分布的，则应用极端订单过滤器可以生成更正态的结果。

## 从报表中排除极端值

在活动的报表设置中打开&#x200B;**[!UICONTROL 排除极端值]**&#x200B;切换开关。

1. 打开具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 参与]**&#x200B;度量类型的活动，然后单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL 报表设置]** （![报表设置图标](/help/main/assets/icons/Setting.svg) ）图标以打开&#x200B;**[!UICONTROL 设置]**&#x200B;对话框。

   使用“排除极端值”切换的![设置对话框](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. 根据需要将&#x200B;**[!UICONTROL 排除极端值]**&#x200B;切换设置为打开或关闭。
1. 单击&#x200B;**[!UICONTROL 保存]**。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
