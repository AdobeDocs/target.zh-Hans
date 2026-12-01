---
keywords: analytics跟踪服务器；A4T；Adobe Experience Cloud Debugger；Adobe Experience Platform Debugger；报表源；开发人员工具
description: 了解如何为将Analytics for [!DNL Target] (A4T)与旧版本的at.js结合使用的活动指定Analytics跟踪服务器。
title: 使用 Analytics 跟踪服务器
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# 使用[!DNL Analytics]跟踪服务器 {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解何时必须为A4T活动指定[!DNL Analytics]跟踪服务器、如何识别该服务器以及在何处输入该服务器。

>[!ENDSHADEBOX]

将[!DNL Adobe Analytics]用于[!DNL Adobe Target] (A4T)并包含较旧版本的at.js的活动需要[!DNL Analytics]跟踪服务器。 为了确保来自[!DNL Target]的数据进入[!DNL Analytics]中的正确位置，A4T要求在所有从[!DNL Target]调用Modstats时发送[!DNL Analytics]跟踪服务器。 对于使用多个跟踪服务器的实施，请使用浏览器的[!DNL Adobe Experience Platform Debugger]或开发人员工具来确定活动的正确跟踪服务器。

>[!NOTE]
>
>在使用at.js版本0.9.1（或更高版本）创建活动期间，无需指定跟踪服务器。 at.js库自动将跟踪服务器值发送到[!DNL Target]，因此&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面上的&#x200B;**[!UICONTROL 跟踪服务器]**&#x200B;字段在创建活动期间可以留空。

[!DNL Target]团队同时支持at.js 1.*x*&#x200B;和at.js 2.*x*。 请升级到at.js任一主要版本的最新更新，以确保支持的版本正在运行。 有关更多信息，请参阅 [at.js 版本详细信息](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。

## 跟踪服务器类型 {#tracking-server-types}

请求的主机名可标识跟踪服务器。 下表介绍了跟踪服务器的类型。

| 类型 | 如何识别它 | 示例 |
|---|---|---|
| 第一方跟踪服务器 | 请求的主机名与页面的域匹配。 | 在`adobe.com`上，`adobe.com`是第一方跟踪服务器。 |
| 第三方跟踪服务器 | 主机名通常为`[company].sc.omtrdc.net`，其中公司是公司的名称，始终以`sc.omtrdc.net`结尾。 | `[company].sc.omtrdc.net` |
| CNAME实施 | CNAME第一方跟踪服务器。 | https （安全）请求的`sstats.adobe.com`。 http（非安全）页面的`stats.adobe.com`。 |

## 查找跟踪服务器 {#find-tracking-server}

在交付活动的页面上查看跟踪服务器，以确保选择正确的跟踪服务器。 还可以为每个帐户指定默认跟踪服务器。 要指定或修改默认的跟踪服务器，请联系客户关怀团队。

### 使用调试器 {#use-debugger}

1. 从创建活动的页面中，打开[!DNL Adobe Experience Platform Debugger]。

   如果未安装调试器，请参阅[Adobe Experience Platform Debugger概述](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=zh-Hans)。

1. 在左侧导航菜单中单击&#x200B;**[!UICONTROL Analytics]**。 在调试器的&#x200B;**[!UICONTROL 主机名]**&#x200B;部分找到[!DNL Analytics]跟踪服务器。

   ![Screen_DebuggerTrackServ图像](assets/Screen_DebuggerTrackServ.png)

### 使用浏览器开发人员工具 {#use-developer-tools}

1. 从创建活动的页面，打开浏览器的开发人员工具。 在Google Chrome中，单击右上角的三个垂直省略号> **更多工具** > **开发人员工具**。

   ![Chrome开发人员工具](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. 单击&#x200B;**[!UICONTROL 网络]**&#x200B;选项卡。

1. 筛选`/ss,`以显示[!DNL Analytics]请求。 跟踪服务器是请求的主机名。

   使用/ss search的![Chrome开发人员工具](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## 输入跟踪服务器 {#enter-tracking-server}

标识跟踪服务器后，在活动的设置中输入该服务器。

1. 复制该字段的全部内容。

1. 在活动的&#x200B;**[!UICONTROL 目标和设置]**&#x200B;页面的&#x200B;**[!UICONTROL 报表设置]**&#x200B;部分中，将跟踪服务器信息粘贴到&#x200B;**[!UICONTROL 跟踪服务器]**&#x200B;字段中。

   >[!NOTE]
   >
   >Select **[!UICONTROL Analytics]**&#x200B;作为活动的&#x200B;**[!UICONTROL 报告Source]**，以便&#x200B;**[!UICONTROL 跟踪服务器]**&#x200B;字段可用。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
