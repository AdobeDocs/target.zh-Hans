---
keywords: 概述和参考
description: 了解有关访客配置文件何时在[!DNL Adobe Target]过期的更多信息。
title: 访客个人资料生命周期是什么？我可以延长它吗？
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
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '147'
ht-degree: 62%
---
# 访客轮廓生命周期

默认情况下，[!DNL Adobe Target]中的访客配置文件会在访客处于不活动状态14天后过期。 轮廓生命周期可延长。

[请联系客户关怀团队或您的 Adobe 顾问](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)，以免费延长轮廓生命周期。 生命周期可设置为长达 90 天。

如果您的配置文件扩展时间超出默认值，则无需下载新的[!DNL Platform Web SDK]文件或at.js文件。

没有为现有的配置文件重置到期日期。 如果旧访客 15 天没有回访，则配置文件会过期。 如果旧访客在原始两周配置文件过期之前回访，则将配置文件重置到延长的生命周期。 所有新访客配置文件均被设置为延长的配置文件生命周期。
