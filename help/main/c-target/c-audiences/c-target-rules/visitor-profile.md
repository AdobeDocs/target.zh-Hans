---
keywords: 访客轮廓;Target 访客轮廓
description: 了解如何在[!DNL Adobe Target]中创建受众，以定位满足特定配置文件参数（如new或returning visitor、category affinity等）的访客。
title: 访客资料
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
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
source-wordcount: '285'
ht-degree: 16%
---
# 访客资料 {#visitor-profile}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建受众，以定位满足特定配置文件参数的访客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中受众生成器的[!UICONTROL 访客配置文件]类别面向满足特定配置文件参数（如新访客或回访访客、类别亲和度等）的访客。 访客配置文件参数通过 mbox（配置文件）进行传递。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;拖放到受众生成器窗格中。

   受众生成器中的![访客配置文件类别](assets/target_visitor_profile.png)

1. 单击&#x200B;**[!UICONTROL Select]**，然后选择以下选项之一。 可以定位新访客或回访访客，也可以包括所有用户。

   * **[!UICONTROL 新访客]**
   * **[!UICONTROL 回访访客]**
   * **[!UICONTROL 在其他测试中]**
   * **[!UICONTROL 不在其他测试中]**
   * **[!UICONTROL 会话第一页]**
   * **[!UICONTROL 不是会话的第一页]**
   * **[!UICONTROL 类别亲和度]**

   使用新的 `mboxPC` 为每个 mbox 调用在本地 Edge 内存中创建访客轮廓。 30分钟不活动后，配置文件将保存到[!DNL Target]数据库，可从其他Edge访问。

   当网站访客在会话期间登录并获得`3rdpartyId`时，之前加载的所有与`3rdPartyId`关联的配置文件属性立即可用。

   也可以定位自定义配置文件参数和`user.`参数。 选择用于定位活动的参数。 如果未显示所需的参数，则该参数未由mbox触发。

   受众生成器中的![访客配置文件类别](assets/target_visitor_profile_2.png)

1. （可选）为受众设置其他规则。
1. 单击&#x200B;**[!UICONTROL 完成]**。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
