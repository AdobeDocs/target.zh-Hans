---
keywords: FAQ;常见问题解答;Analytics for Target;A4T;配置;Adobe Experience Cloud
description: 查找有关为[!DNL Target] (A4T)配置Analytics的常见问题解答，该功能可为[!DNL Target]活动启用Analytics报告。
title: 初始配置 - A4T 常见问题解答
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# 初始配置 - A4T 常见问题解答 {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置多页面A4T活动，如何检查A4T是否已启用，以及如何解决设置问题。

>[!ENDSHADEBOX]

此页面回答了有关将[!DNL Adobe Analytics]配置为[!DNL Adobe Target] (A4T)的报表源的常见问题。

+++ 设置多页面A4T活动

基本的多页面A4T用例的实现如下所示：

* 在活动登陆URL或页面上为[!DNL Target]和[!DNL Analytics]实施JavaScript库。 实施这两个解决方案会将每个访客的[!DNL Target]数据与[!DNL Analytics]数据拼合在一起。 此数据将保留在[!DNL Analytics]中，直到过期，默认过期时间设置为90天。

* 对于仅跟踪[!DNL Analytics]量度的网站其余页面，请实施[!DNL Analytics]。 无需在这些页面上实施[!DNL Target]。 根据从登陆页面附加到该访客的[!DNL Target]信息，在这些页面中捕获的[!DNL Analytics]量度会自动拼合到访客最初有资格参加的[!DNL Target]活动。

+++

+++ 检查目标帐户{#section_4437D284448F4313BF953D4B6EDBACA6}上是否已启用A4T

定义[!DNL Analytics]活动时，在选择报表包之前，需要[!DNL Analytics]用户帐户和[!DNL Target]用户帐户。 必须按照A4T[&#128279;](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions)的权限中的说明配置用户帐户。

如果用户是具有访问权限[!DNL Analytics]和[!DNL Target]的一个或多个[!DNL Experience Cloud]组的成员，并且有权访问所有报表包，则创建使用[!DNL Analytics]的A/B测试的选项应显示在&#x200B;**[!UICONTROL 创建活动]**&#x200B;下。

如果出现配置问题，请检查是否对 A4T 进行了正确配置。

+++

+++ 报表包不加载、Analytics选项或A4T报表缺失或Target报表为空

以下问题的根本原因相同：

* 报表包未加载。
* [!DNL Analytics]选项未出现在[!DNL Target]中。
* A4T报告未出现在[!DNL Analytics]中。
* [!DNL Target]中的报告为空。

出现以下任何问题时，请检查：

* 确保[!DNL Experience Cloud]中的[!DNL Analytics]和[!DNL Target]帐户已链接。
* 某些客户在同一[!DNL Experience Cloud]公司中使用多个[!DNL Analytics]公司登录。 对于多个登录，请确保最后登录到的[!DNL Analytics]公司是与[!DNL Target]帐户绑定的公司，以实现集成。
* 登录[!DNL Experience Cloud]数小时后，[!DNL Analytics]会话有时会过期。 为此，请注销并重新登录，以再次尝试操作。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
