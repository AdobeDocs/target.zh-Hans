---
keywords: 允许列表；远程选件；管理；URL模式；验证；活动；选件；通配符；正则表达式
description: 了解如何在Adobe Target管理部分查看、搜索、添加和删除远程选件的列入允许列表URL，包括验证行为和整个帐户范围。
title: 列入允许列表的URL
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# 列入允许列表的URL {#allowlisted-urls}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何查看、搜索、添加和删除远程选件的URL模式。

>[!ENDSHADEBOX]

受信任的URL定义了受信任的URL模式，组织可以在其中创建和运行[!DNL Adobe Target]体验，包括在使用远程或重定向选件时。 该列表与[主机管理](/help/main/administrating-target/hosts.md)和[环境](/help/main/administrating-target/environments.md)配合使用，但特别适用于允许的远程选件URL模式和相关验证。

若要管理列入允许列表的URL，请单击&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 管理的URL]**。

显示URL列表、搜索字段和添加URL控件的![已列入允许列表URL页](../administrating-target/assets/allowlist-1.png)

## 管理列入允许列表的URL {#add-url}

主表在单个列中列出了每个阵列。 支持的条目可以包括精确的URL、通配符路径或组织为远程体验接受的其他模式格式。

添加URL：

1. 单击&#x200B;**[!UICONTROL 添加URL]**。

   ![](../administrating-target/assets/allowlist-2.png)

1. 在对话框中，输入组织必须允许的URL或模式。

   ![](../administrating-target/assets/allowlist-3.png)

1. 保存更改。

   在模式列入允许列表后，用户可以根据其他[!DNL Target]规则创建或运行依赖该URL的活动和选件。

要搜索列表，请使用&#x200B;**[!UICONTROL 搜索URL]**&#x200B;字段筛选表。

要删除URL，请找到不再需要该模式的行，然后单击![删除](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg)图标。

![](../administrating-target/assets/allowlist-4.png)
