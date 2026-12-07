---
keywords: 概述和参考
description: 了解访客配置文件在Adobe Target中的过期时间以及如何延长配置文件生命周期。
title: 访客配置文件生命周期
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# 访客配置文件生命周期 {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解访客配置文件在[!DNL Adobe Target]后何时过期，以及如何延长配置文件生命周期。

>[!ENDSHADEBOX]

默认情况下，[!DNL Adobe Target]中的访客配置文件会在访客处于不活动状态14天后过期。 配置文件生命周期可延长到90天，而无需支付额外费用。 要扩展此功能，请[联系客户关怀团队或Adobe顾问](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

延长配置文件生命周期不需要下载新的[!DNL Platform Web SDK]文件或at.js文件。

不会重置现有配置文件的到期日期：

* 如果旧访客 15 天没有回访，则配置文件会过期。
* 如果旧访客在原始两周配置文件过期之前回访，则将配置文件重置到延长的生命周期。
* 所有新访客配置文件均被设置为延长的配置文件生命周期。
