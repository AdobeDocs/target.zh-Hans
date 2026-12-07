---
keywords: 定位;定位类别;定位条件;Audience Manager;自定义轮廓参数;访客轮廓;自定义用户参数;定位规则
description: 了解如何使用类别（如浏览器、地域、网络、操作系统、访客配置文件）来定位内容。
title: 受众类别入门
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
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
source-wordcount: '431'
ht-degree: 11%
---
# 受众类别入门 {#get-started-categories}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用受众生成器的类别来定位访客、如何组合规则以及如何搜索和排序受众列表。

>[!ENDSHADEBOX]

[!DNL Adobe Target]可以定位多个类别属性中的任意一个。 要为每个属性创建定位规则（或组），请将所需属性拖放到受众生成器窗格中。

![受众的属性](/help/main/c-target/c-audiences/assets/attributes.png)

当选择特定类别时，可以应用一个或多个定位条件。 例如，在&#x200B;**[!UICONTROL 地域]**&#x200B;类别中，定义City=San Francisco之类的规则。 创建规则后，单击&#x200B;**[!UICONTROL 完成]**。 规则的摘要显示在定向链接的旁边，显示定向的级别。

## 合并条件和规则 {#combine-rules}

可以通过添加更多条件或在其他类别中创建其他规则来优化规则：

* **一个类别中有多个值：**&#x200B;添加多个值会创建OR条件。 访客只需匹配其中一个值，即可满足定位条件。 对于同一参数中的“与”条件，请创建自定义的定位表达式。
* **跨类别的规则：**&#x200B;跨类别创建的规则将与AND运算符相结合。 例如，要仅定位从Google访问网站的旧金山的Firefox用户，请将&#x200B;**[!UICONTROL 地域]**&#x200B;类别设置为定位旧金山的用户，将&#x200B;**[!UICONTROL 浏览器]**&#x200B;类别设置为定位使用Firefox的用户，将&#x200B;**[!UICONTROL 流量源]**&#x200B;类别设置为定位来自&#x200B;**[!UICONTROL Google]**&#x200B;的用户。 要创建包含跨类别的OR操作的复杂定位规则，请创建表达式目标。

## Target配置文件参数 {#profile-parameters}

也可以定位自定义配置文件参数和`user.`参数。 添加受众时，拖放&#x200B;**[!UICONTROL 访客配置文件]**，然后选择要用于定位该活动的参数。 如果未显示所需的参数，则该参数未由mbox触发。

## 搜索受众列表并对其进行排序 {#search-sort}

使用搜索框搜索&#x200B;**[!UICONTROL 受众]**&#x200B;列表。 搜索可以使用受众名称的任何部分，或使用用引号括起来的特定字符串。

**[!UICONTROL 受众]**&#x200B;列表可以按受众名称或上次修改日期排序。 要按名称或日期排序，请单击列标题，然后选择以升序或降序显示受众。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
