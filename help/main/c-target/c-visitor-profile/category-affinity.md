---
keywords: 亲和度;类别亲和度
description: 了解[!DNL Adobe Target]中的类别亲和度，该功能可自动捕获用户访问的类别，然后计算用户对该类别的喜爱程度，从而可以对用户进行定位和细分。
title: 什么是类别亲和度？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '961'
ht-degree: 16%
---
# 类别亲和力 {#category-affinity}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解类别亲和度如何捕获访客查看的类别、如何计算亲和度得分，以及如何基于它定位访客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的类别亲和度功能会自动捕获用户访问的网站类别，然后计算每个类别的用户亲和度，从而可以对用户进行定位和细分。 类别亲和度有助于确保内容被定位到最有可能对该信息做出回应的访客。

## 何时使用类别亲和度 {#when-to-use}

访客在一个会话中的活动（例如查看次数最多的类别）可用于在后续访问中进行定位。 捕获访客在会话期间查看的每个类别页面，并根据回访间隔和频率模型计算访客的“最喜爱”类别。 然后，每当访客返回主页时，主页图像区域都可以定位为显示与该用户最喜爱的类别相关的内容。

例如，一家在线乐器销售商希望将低音吉他销售促销活动面向过去曾对吉他感兴趣的访客。 使用类别亲和度，可创建仅向具有此类别亲和度的访客显示的选件。

## 将类别亲和度信息传递给[!DNL Target] {#pass-category-information}

无论用户何时访问网站，都会将特定于访客的配置文件参数记录到[!DNL Target]数据库中。 此数据将绑定到用户的Cookie。 一个有用的参数是`user.categoryId`，它是在产品页面上分配的mbox参数。 访客持续浏览时，或离开后返回进行另一个会话时，都可以记录特定用户查看的产品类别。 类别信息也可以通过下列方式之一传递来进行记录：

* 作为任何mbox（包括嵌套mbox）中的mbox参数`user.categoryId`。
* 作为URL参数`user.categoryId`
* 在带有全局mbox的[!DNL Target]页面参数中。

有关更多详细信息，请参阅客户代表。

要将一个项目包含在多个类别中，请使用逗号分隔类别。 例如：

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

根据对产品类别的访问频率和回访间隔，将记录用户的类别亲和度（如果有）。 类别亲和度可用于定位活动的群体。

在配置文件脚本中使用`user.categoryAffinities[]`可返回访客填充的一组喜好。 有关详细信息，请参阅配置文件属性[&#128279;](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects)中的对象和方法下的user.categoryAffinities。

>[!IMPORTANT]
>
>用于类别亲和度算法的`user.categoryId`属性不同于用于[!DNL Adobe Target Recommendations]”产品和内容推荐的`entity.categoryId`属性。 需要`user.categoryId`才能跟踪用户最喜爱的类别。 需要`entity.categoryId`才能使推荐基于当前页面或当前项目的类别。 将这两个值传递给[!DNL Target]以同时使用这两个功能。

## 类别亲和度算法 {#algorithm}

类别亲和度算法采用如下计算方式：

* 查看的第一个类别获得10分
* 在第一次查看后单击的每个类别将各获得5分
* 点击新类别后，之前点击的所有类别都将减去 1 分
* 如果已点击（已查看）某个类别，则再次单击该类别时，所有其他类别都将不会减去1分
* 如果点击了第六个新类别，则将从计算中删除前五个类别中得分最低的类别
* 会话结束时，所有值均除以2

>[!NOTE]
>
>在一个mbox调用中传递多个类别时，`categoryAffinities`中的类别顺序无法得到保证。 首先记录任意类别，并获得10分。

### 示例：类别亲和度算法 {#algorithm-example}

在第一个会话中，用户依次查看`mens-clothing`类别、`accessories`、`jewelry`和`accessories`。 当会话结束且用户稍后返回到站点时，分数将会减半：

| 类别 | 会话结束时的得分 | 计算 | 减半后得分 |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

在下一个会话中，用户随后按顺序查看`jewelry`、`accessories`、`beauty`、`shoes`和`womens-clothing`。 当会话结束，用户稍后返回到站点时，分数再次减半：

| 类别 | 会话结束时的得分 | 计算 | 减半后得分 |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4.5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2.5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

最后一次点击`womens-clothing`后，将作为得分最低的类别删除`mens-clothing`类别，其得分为1 (4 - 1 - 1 - 1)。

## 使用类别亲和度进行定位 {#targeting}

使用类别亲和度受众在活动中进行定位。

### 创建要使用类别亲和度的受众 {#create-audience}

创建受众以根据访客最常查看的类别定位访客。

1. 选择下列选项之一：

   * **从**&#x200B;[!UICONTROL &#x200B;受众&#x200B;]&#x200B;**列表中创建新受众：**，单击&#x200B;**[!UICONTROL 创建受众]**。
   * **复制现有受众：**&#x200B;从&#x200B;**[!UICONTROL 受众]**&#x200B;列表中，将鼠标悬停在所需受众上，然后单击&#x200B;**[!UICONTROL 复制]**&#x200B;图标。 然后，可以编辑副本以创建类似受众。

1. 键入描述性受众名称。

1. 单击 **[!UICONTROL + 添加规则]** > **[!UICONTROL 访客配置文件]**。

1. 从&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;下拉列表中，选择&#x200B;**[!UICONTROL 类别亲和度]**。

   ![“访客轮廓”>“类别亲和度”](assets/affinity.png)

1. Select所需的类别：最喜爱的类别、第一个类别、第二个类别、第三个类别、第四个类别或第五个类别。 “最喜爱的类别”和“第一个类别”选项是等效的。

   ![“类别亲和度”>“类别”](assets/affinity-category.png)

1. 选择计算器：包含（不区分大小写）、不包含（不区分大小写）或等于。

1. 在单独的一行中指定每个新值（例如，“鞋子”）。

1. 单击&#x200B;**[!UICONTROL 保存]**。

### 在活动中使用类别亲和度受众 {#use-in-activity}

类别亲和度受众可用于任何活动。 在三步引导式工作流中，在&#x200B;**[!UICONTROL Target]**&#x200B;步骤中选择所需的受众。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
