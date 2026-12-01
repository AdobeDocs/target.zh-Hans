---
keywords: a4t;A4T;Analytics 作为 Target 报表源
description: 了解如何在Adobe [!DNL Target]中配置使用Adobe Analytics作为报表源(A4T)的活动。
title: 创建使用 Analytics 作为报表源的活动
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 11%
---
# 创建使用 Analytics 作为报表源的活动 {#create-a4t-activity}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在[!DNL Adobe Target]中创建使用[!DNL Adobe Analytics]作为报表源(A4T)的活动。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的活动可以使用[!DNL Adobe Analytics]作为报表源(A4T)。 创建此类活动与设置常规[!DNL Target]活动类似，但存在一些重要差异。 例如，在创建活动时无法选择报表的区段，因为查看报表时可以应用[!DNL Analytics]中所有可用的区段。

## 开始之前 {#before-you-begin}

在设置使用[!DNL Analytics]作为报表源的活动之前，请建立活动的目标，如提高每位访客带来的收入(RPV)或增加购物车的点击次数。 需为活动选择最终成功量度。 在[!DNL Analytics]中可以随时选择更多量度，但仍必须指定测试预计将影响的特定量度。

## 注意事项 {#a4t-activity-considerations}

以下几点描述了A4T活动与常规活动有何不同。

### 活动名称

* 如果使用[!DNL Analytics]作为报表源，则活动名称不能包含“%”字符。
* 对于来自使用A4T报表的独立[工作区](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)的两个活动，不得使用相同的活动名称。

### 活动目标 {#activity-goal}

每个活动都需要成功量度作为目标。 目标是表示活动成功的转化活动。 作为最佳实践，切勿在没有以特定方式改进的目标的情况下运行测试。 设置目标不会阻止在评估测试结果时使用其他量度。 不过，我们的目标是提醒人们，使用活动需要改进的一件事。

可将基于[!DNL Target]的自定义量度发送到[!DNL Analytics]，而不是仅依赖于[!DNL Analytics]数据。 例如，单击[!DNL Analytics]通常不跟踪的页面可以监控。 此自定义指标自动从[!DNL Target]服务器发送到[!DNL Analytics]，并在[!DNL Analytics]的指标选择器中显示为“[!DNL Target]转化”指标。 使用[!DNL Analytics]指标时，[!DNL Target]转化指标为空。

### 目标后的访客

访客在达到目标后仍保留在活动中。 访客可继续查看活动内容，但不会计为新的活动条目。

### 报表的受众

当将[!DNL Analytics]设置为报表源后设置活动时，没有用于设置报表受众的选项。 [!DNL Analytics]区段在[!DNL Target]活动报表中可用。

## 创建活动 {#create-activity}

以下步骤创建一个活动，该活动的报表基于[!DNL Analytics]数据。 有关A4T命名规则，请参阅[注意事项](#a4t-activity-considerations)。

1. 单击&#x200B;**[!UICONTROL 创建活动]**。

1. 选择活动类型并开始设置活动。

   要创建&#x200B;**[!UICONTROL 自动分配]**&#x200B;或&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动，请参阅自动分配和自动定位活动支持[A4T](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)。

1. 在活动创建流程的&#x200B;**[!UICONTROL 设置]**&#x200B;步骤中，选择&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;并指定公司。
   ![](assets/campaign_creation_1.png)

1. 选择一个报表包。

   可以选择[!DNL Analytics]中可用的任何报表包。 报表包定义收集的数据在何处可用。 报表包列表中不包含虚拟报表包。

   +++ 报表包选择疑难解答

   **尽管帐户设置正确，但是没有可用的报表包。** 检查[!DNL Analytics]公司。 如果[!DNL Adobe Experience Cloud]帐户与多个[!DNL Analytics]公司关联，请注销[!DNL Target]，然后在正确的公司下登录到[!DNL Analytics]。 然后返回到[!DNL Target]，并加载报表包。

   **未列出所需的报表包。** 只有配置为连接到[!DNL Target]的报表包才可供选择。 请先注销并重新登录到[!DNL Adobe Experience Cloud]，然后重试。 如果列表中仍缺少一个或多个报表包，请[联系客户关怀团队](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

   +++

1. 指定跟踪服务器。 请参阅[使用Analytics跟踪服务器](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)。

1. 定义体验。

1. 指定活动目标。 可以选择[!DNL Analytics]指标选择器中可用的任何[!DNL Analytics]指标。 有关详细信息，请参阅[活动目标](#activity-goal)。

1. 单击&#x200B;**[!UICONTROL 保存]**。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
