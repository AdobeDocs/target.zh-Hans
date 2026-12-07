---
keywords: 定位;流量源;定位流量源;定位搜索引擎;搜索引擎;登陆页面;定位登陆页面;引荐登陆页面
description: 了解如何在Adobe Target中创建受众，根据将访客引荐至网站的搜索引擎或登陆页面来定位访客。
title: 流量源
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
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '261'
ht-degree: 12%
---
# 流量源 {#traffic-sources}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建受众，根据将访客引荐至网站的搜索引擎或登陆页面来定位访客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中受众生成器的[!UICONTROL 流量源]类别基于将访客导向网站的搜索引擎或引荐登陆页面来定位访客。 引荐登陆页面是指访客为访问本会话中的当前网站而点击的页面。 例如，如果访客点击了Google上的广告，然后该广告指向`adobe.com`主页，则引荐登陆页面为`google.com`。

可以合并多个流量源来创建复杂的定位规则。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。
1. 命名受众并添加可选描述。
1. 将&#x200B;**[!UICONTROL 流量源]**&#x200B;拖放到受众生成器窗格中。

   受众生成器中的![流量源类别](assets/target_traffic_source.png)

1. 单击&#x200B;**[!UICONTROL Select]**，然后选择以下选项之一：

   * 来自百度&#x200B;****
   * 来自Bing ]**的**[!UICONTROL 
   * 来自Google ]**的**[!UICONTROL 
   * 来自Yahoo ]**的**[!UICONTROL 
   * **[!UICONTROL 引荐登陆页面： URL]**
   * **[!UICONTROL 反向链接登陆页面：域]**
   * **[!UICONTROL 引用登录页面：查询]**

   根据所做的选择，可能需要其他信息（计算器和值）。

   受众生成器中的![流量源类别](assets/target_traffic_source_2.png)

1. （可选）为受众设置其他规则。
1. 单击&#x200B;**[!UICONTROL 完成]**。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
