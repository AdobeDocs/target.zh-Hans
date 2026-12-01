---
keywords: 定位;流量源;定位流量源;定位搜索引擎;搜索引擎;登陆页面;定位登陆页面;引荐登陆页面
description: 了解如何在Adobe [!DNL Target]中创建受众，以根据将访客引荐至您网站的搜索引擎或登陆页面来定位访客。
title: 我可以根据搜索引擎或反向链接网站定位访客吗？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '268'
ht-degree: 51%
---
# 流量源

在[!DNL Adobe Target]中创建受众以根据将访客引荐至您网站的搜索引擎或登陆页来定位访客。

例如，您可以根据访客的浏览器、搜索引擎或引荐登陆页面来确定目标。 引荐登陆页面是指一个会话中的某个网页，访客通过在该网页中点击而来到当前网站。 （例如，如果访客点击了 Google 上的一则广告后，它将访客引荐至 `adobe.com` 主页，则 `google.com` 即为引荐登陆页面。）

您可以组合多个流量源来创建一个复杂的目标规则。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。
1. 
   1. 命名受众并添加可选描述。
1. 将&#x200B;**[!UICONTROL 流量源]**&#x200B;拖放到受众生成器窗格中。

   ![target_traffic_source图像](assets/target_traffic_source.png)

1. 单击&#x200B;**[!UICONTROL 选择]**，然后选择以下选项之一：

   * 来自百度&#x200B;****
   * 来自Bing ]**的**[!UICONTROL 
   * 来自Google ]**的**[!UICONTROL 
   * 来自Yahoo ]**的**[!UICONTROL 
   * **[!UICONTROL 引荐登陆页面： URL]**
   * **[!UICONTROL 反向链接登陆页面：域]**
   * **[!UICONTROL 引用登录页面：查询]**

   根据您的选择，您可能需要提供其他信息（计算器和/或值）。

1. （可选）为受众设置其他规则。
1. 单击&#x200B;**[!UICONTROL 完成]**。

您可以锁定由特定搜索引擎或从特定登陆页面引荐至您网站的用户。

## 培训视频：创建受众![概述徽章](/help/main/assets/overview.png)

以下视频包含有关使用受众类别的信息。

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/17392)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
