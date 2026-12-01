---
keywords: 数据差异;Analytics;区别;差异;A4T;Analytics for Target;Analytics 作为报表源;差别
description: 了解Adobe [!DNL Target]与Analytics之间不使用可完全消除数据差异的Analytics for [!DNL Target] (A4T)时的预期数据差异。
title: Target和Analytics之间的预期数据差异
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# [!DNL Target]和[!DNL Analytics]之间的预期数据差异 {#expected-data-variances}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解使用[!DNL Analytics]且未用作报表源(A4T)时，在[!DNL Adobe Target]和[!DNL Adobe Analytics]之间预期的数据差异。

>[!ENDSHADEBOX]

当Analytics是&#x200B;*而非*&#x200B;用作报表源时，应该出现[!DNL Target]和[!DNL Analytics]之间的数据差异。 A4T 可显著减小数据差异.

## 使用A4T时的预期数据差异 {#expected-using-a4t}

使用A4T时，活动报表的[!DNL Analytics]和[!DNL Target]都只使用[!DNL Analytics]数据，因此[!DNL Target]活动报表中的解决方案之间几乎没有差异。 但是，在某些情况下，客户会将[!DNL Target]数据与A4T集成范围以外的[!DNL Analytics]数据进行比较，因此，会遇到本节中描述的差异问题。

A4T可能发生[!DNL Target]点击（页面顶部），但未发生[!DNL Analytics]点击（页面底部）。 例如，访客加载页面，但在触发[!DNL Analytics]调用之前关闭浏览器。 在这些情况下，A4T会从数据中排除[!DNL Target]点击。 在没有实际[!DNL Analytics]调用时，如果允许[!DNL Target]次点击（同样位于页面顶部）计为[!DNL Analytics]次点击，则会导致与[!DNL Analytics]中的数据集不一致（访客计数夸大等）。

如果在[!DNL Target]中设置重定向测试以拆分流量50/50（或25/25/25/25/25等），则可能无法均匀拆分用户行为。 不均匀的拆分意味着一组用户在登陆页面上未能执行[!DNL Analytics]调用的频率高于其他组。 由于未能对某组执行[!DNL Analytics]调用，导致该用户的[!DNL Target]点击被排除，从而造成不均匀性。

Adobe希望将来解决此问题，因为Adobe团队将努力在Adobe Experience Platform上实现A4T。 Adobe团队正在确定如何处理在页面上不同时间发生的这些不同事件。

## 不使用A4T时的预期数据差异 {#expected-not-using-a4t}

未使用[!DNL Analytics]作为报表源时，预期差异取决于两个系统的计数方式。

| 变量 | 含义 |
|---|---|
| 15-20% | 普通，即使使用相似的数据集也是如此。 |
| 35-50% | 在计数方式不同的系统中可能发生。 |
| 较高 | 有时候，差异可能更大。 |

虽然实际的数据可以有很大的不同，但其趋势通常是一致的。 只要数据的差异和趋势能够保持一致，那么这些数据依然是有价值和有用的。 如果数据的差异和趋势不一致，这可能说明某些配置不正确。 在这种情况下，请联系客户代表寻求帮助。

[!DNL Analytics] 使用基于访问和交易的系统，而 使用基于访客的量度。[!DNL Target] 每当访客打开页面时，它都会计为[!DNL Analytics]中的一次访问，但在满足活动中设置的条件之前，[!DNL Target]不会计为一次访问。

[!DNL Target]中的报表根据定义活动时选择的转化mbox显示性能。 但是，此转化mbox数据不会发送给[!DNL Analytics]，它有自己的转化变量，这些变量由[!DNL Analytics]标记实现定义。 在需要相同数据的地方（例如，如果retailer的订单确认页面同时包含转化mbox和[!DNL Analytics]购买事件），数据可能会因这些标记的位置而有所不同。 总体而言，这两种产品报表中的趋势相似。

技术和业务的差异均有可能造成预期数据的差异。

### 技术差异示例 {#section_C3B50ED2E2F9416FAC91437CF1A87369}

以下可能造成技术方面的数据差异：

* [!DNL Target]访客必须允许Cookie和JavaScript。
* 第一方和第三方Cookie的处理方式不同。 因此，这些Cookie类型中的数据不匹配。
* 标签在页面上的相对位置以及在页面完全加载之前退出页面的访客所导致的“泄漏”。
* 时区注意事项。
* 可以计算设备的差异。

### 业务差异示例 {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

以下可能造成业务方面的数据差异：

* 访客和访问量度之间的差异。
* 对活动进行定位不包括某些访客。
* 在多个页面上使用单个mbox，对每个页面上的访客进行计数。
* 活动优先级可以包括页面上的某些访客并排除其他访客。
* 再次进入活动后，转化一次的访客可能会被再次计数。
* [!DNL Analytics]计算所有访问和访客的所有转化次数，而[!DNL Target]只计算活动中包含的访问和访客的转化次数。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
