---
keywords: 故障诊断；量度不一致；FAQ；报表；新访客；新访客；回访访客；回访访客；新访问
description: 浏览有关Adobe [!DNL Target]报表的常见问题和答案的列表。
title: 可在何处找到有关[!DNL Target]报表的问题的答案？
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# 报表常见问题解答 {#reporting-faq}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;查找有关[!DNL Adobe Target]如何计算访客和访问次数以及报表显示的数据的常见问题解答。

>[!ENDSHADEBOX]

此页面回答了有关[!DNL Adobe Target]中报表的常见问题。 第一部分介绍如何计算“新访客”和“回访访客”量度，以及随后出现的问题涵盖缺失、数量较少或不均衡的报表数据。

## 新访客和回访访客计数方式 {#methodology}

只要新访客在网站上处于活动状态，该访客就会持续进行第一次访问。 如果访客处于不活动状态的时间达到或超过30分钟，则会重置会话。 重置后，该访客将在下次访问时成为回访访客，或者该访客在处于非活动状态30分钟后再次变为活动状态。

如果访客在网站中全天每29分钟移动一次，则该访客将被计为当天的新访客。 会话从不重置，因为访客从不超过30分钟的阈值。

以下部分将更详细地说明如何计算新访客和回访访客，并举例说明为什么这两个区段的总和并不总是等于访客总数。

### 新访客

如果符合以下条件之一，则将访客包括在“新访客”部分中：

* 这是访客首次访问该网站。
* 这是访客自Cookie清除以来首次访问网站。
* 这是自[访客配置文件生命周期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)过期以来该访客第一次访问该网站。

### 旧访客

如果访客以前访问过该网站，停留了至少30分钟，然后带着相同的Cookie返回该网站，则该访客被包括在“回访访客”部分中。 只要访客在配置文件生命周期内返回，该访客就是回访访客。

例如，假设您的配置文件生命周期设置为14天（默认值）。 如果满足以下条件，则访客将包含在“回访访客”部分中：

* 该访客首次访问网站，并记录为“新访客”。
* 访客离开网站，但六天后返回。

由于配置文件生命周期设置为14天，因此该访客将包含在“回访访客”区段中。 如果访客在六天内删除了Cookie，则该访客将包含在“新访客”区段中。

### 量度计数之间的差异示例

**示例1**：如果将这两个区段应用于活动，则“新访客”区段和“回访访客”区段并非总和访客总数。 基于上述新访客和回访访客的条件，请考虑以下示例：

* 访客首次访问网站，将被计为新访客。
* 访客在满足回访访客的条件并计为回访访客后返回网站。

即使该访客同时计入“新访客”和“回访访客”区段，该访客仍会在活动的总体访客计数中计为单个访客。

**示例2**：新访客和回访访客计数之间的差异还取决于您如何配置活动的[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)。 例如：

多个新访客访问您的网站并有资格参与活动。 这些新访客将被计入新访客区段，并且所有新访客都将在该活动中记录一次访问。

某些访客达到转化量度，该量度配置为&#x200B;**[!UICONTROL 递增计数并保持用户处于活动中]**。 如果其中某些访客多次达到转化量度，则转化量度不会增加。 但是，通过此设置，某些访客可能会达到转化量度，然后导航回主页，这会再次使他们有资格参加活动并记录一次新访问。

## 更多问题

+++ 体验定位(XT)报表包含控制体验的量度

XT 活动应始终包含一个控制体验。 如果您使用XT活动的方式与&#x200B;**[!UICONTROL A/B测试]**&#x200B;活动类似（这是一种相当常见的情况），则控制体验数据将会很有用。 如果控制体验数据在报表中毫无用处，则可以将其忽略。

+++

+++ Target中的访问次数低于其他Adobe Experience Cloud解决方案中的访问次数

由于以下原因，[!DNL Target]报告的量度数量（例如访问次数）始终低于其他[!DNL Experience Cloud]解决方案中报告的数量：

* [!DNL Target] 只计入符合活动条件的访客的访问次数。 其他解决方案则会计入所有显示页面的访客的访问次数，而不管是哪个活动将访客引至页面。
* 不同的活动可能会争夺相同的位置（相互排斥）。 鉴于此原因，访客会在一个网页上看到不同的内容，这便会影响 [!DNL Target] 所报告的量度数量。

+++

+++ 没有可用于活动报表的数据

如果某个活动的内容已成功交付给访客，但其报表中没有任何数据，则您可能会看到以下错误消息：“没有可用于所选报表设置的数据。”

活动报表中可能缺少数据，原因如下：

| 原因 | 检查内容 |
|--- |--- |
| 未在报表设置中选择正确的环境 | 确保在报表设置中选择了正确的环境（[主机组](/help/main/administrating-target/hosts.md)）。 如果选择开发环境，则报表数据可能不可用。 有关环境的更多信息，请参阅[主机](/help/main/administrating-target/hosts.md#hosts)。 |
| 没有流量分配给控制体验 | 确保使用具有流量的体验作为控制体验。 有关如何更新&#x200B;**[!UICONTROL Automated Personalization]** (AP)活动并将控制体验更改为接收流量的体验的详细信息，请参阅[Select控制体验](/help/main/c-activities/t-automated-personalization/experience-as-control.md)。 |

要更正报表设置中的任一原因，请执行以下操作：

1. 单击&#x200B;**[!UICONTROL 活动]**，从列表中单击所需活动，然后单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。
1. 单击齿轮图标以配置报表设置。

   ![A/B 设置对话框](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. 更新适用的设置：

   * 从&#x200B;**[!UICONTROL 控制]**&#x200B;下拉列表中选择接收流量的体验。
   * 从&#x200B;**[!UICONTROL 环境]**&#x200B;下拉列表中，选择&#x200B;**[!UICONTROL 生产]**。

1. 单击&#x200B;**[!UICONTROL 保存]**。

+++

+++ 在A/B或MVT活动中，体验之间的流量分摊不均匀

例如，流量分摊设置为50/50或25/25/25/25，但报表中的体验之间的分配却大不相同。 [!DNL Target]报表中的访客计数不均衡有几个可以解释的原因：

* 首次启动[!DNL Target]活动时，由于[!DNL Target]用于优化体验交付的边缘节点架构，流量分配可能不均匀。 最佳实践为活动留出一段时间以收集更多数据，并且分布标准化。 有关[!DNL Adobe Target]架构和边缘节点的更多信息，请参阅[Adobe Target的工作方式](/help/main/c-intro/how-target-works.md)。
* [!DNL Target]是基于访客的系统，A/B或MVT测试的流量分布是在访客级别分配的。 如果您在[!DNL Target]或[!DNL Analytics]中，并且使用&#x200B;**[!UICONTROL 访问次数]**&#x200B;量度，则流量分配可能会因此显示不均匀，因为某些访客可能具有多次访问。 访客是评估活动性能时的标准标准化量度。
* A/B和MVT测试的最佳实践是保持流量拆分均匀。 在测试期间更改体验之间的流量分配（例如，从90/10更改为50/50）可能会导致体验之间的访客数不均衡。 低流量的体验可能永远无法“赶上”。

如果您遵循这些最佳实践，并且流量分摊不会随时间而正常化，请检查以下各项：

* 您是否在使用最新的at.js库？ 有关当前版本和相关发行说明的详细信息，请参阅[at.js版本详细信息](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。
* 是否为重定向测试？ 在页面上触发的标记定时不正确可能会导致不均衡的流量分摊，尤其是当[!DNL Analytics]是[!DNL Target]活动的数据源时。 有关使用Analytics for Target (A4T)纠正重定向活动上流量分配不均衡的详细信息，请参阅[重定向选件 — A4T常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
