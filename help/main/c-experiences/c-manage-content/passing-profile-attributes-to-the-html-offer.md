---
keywords: 动态数据;资产;数据;产品建议;个性化产品建议;个人产品建议;令牌替换
description: 了解如何在带有[!DNL Adobe Target]在服务器端替换的动态值的选件中显示访客和活动信息。
title: 将动态数据传递给选件
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# 将动态数据传递给选件 {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在具有[!DNL Adobe Target]在服务器端替换的动态值的选件中显示访客和活动信息。

>[!ENDSHADEBOX]

选件可以显示存储在[!DNL Adobe Target]配置文件中的访客信息。 活动信息（如活动名称或体验名称）的使用方式相同。 然后，单个选件会根据每位访客的兴趣、过去行为和总体配置文件返回个性化内容。

访客的偏好、行为和状态可以存储在配置文件中，以便下次访问时可以重复显示该消息。 动态选件还可以扩展：活动中的单个选件会显示针对所有访客的个性化消息。 随着访客意向的改变，网站的内容会自动反映这些变化。

## 商业案例

* 促销折扣产品建议，以“填充”或“补充”上次购买的产品。 一个包含动态文本的选件会从配置文件中读取“上次购买的产品”并在选件中显示链接，而不是为目录中的每个项目单独提供选件。
* 一个访客通过`keyword=world cup`到达登陆页面。 选件显示术语&#x200B;*世界杯*。
* 使用以下信息来个性化推荐标签，例如(1)添加到访客购物车的最后一个项目(Nike Air Max 1000s)、(2)访客的颜色偏好（黑色）以及(3)访客最喜爱的非鞋类产品（连帽上衣）。 示例：“用这些炫酷的‘黑色’‘连帽衫’来搭配您的‘Nike Air Max 1000s’！”

## 示例

使用at.js 2.x时，配置文件参数通过[targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html)在页面加载请求中传递：

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

选件随后会使用参数：

* HTML选件代码： `Get your ${profile.keyword} information here!`
* 向访客显示的文本：在此处获取世界杯信息！

## 可用于令牌替换的值 {#token-values}

以下值可由选件中的内容替换：

| 值 | 示例 |
|--- |--- |
| mbox 内配置文件参数 | `${profile.age}` |
| 脚本轮廓参数 | `${user.lifetimeSpend}` |
| Mbox 参数 | `${mbox.favoriteColor}` |
| 营销活动信息 | `${campaign.name}`、`${campaign.recipe.name}`、`${campaign.id}`、`${campaign.recipe.id}` 和 `${campaign.recipe.trafficType}` |
| 独特访客ID | `${user.pcId}` |
| 唯一的会话 ID | `${user.sessionId}` |
| 访客的第一个会话（true或false） | `${user.isFirstSession}` |
| 过去的行为 | `${user.endpoint.lastPurchasedEntity}`、`${user.endpoint.lastViewedEntity}`、`${user.endpoint.mostViewedEntity}`、`${user.endpoint.categoryAffinity}` |

出于调试目的，可在控制台中记录诸如`${campaign.name}`、`${campaign.id}`、`${campaign.recipe.name}`、`${campaign.recipe.id}`、`${offer.name}`和`${offer.id}`之类的信息。

有关[!DNL Recommendations]设计，请参阅[设计概述](/help/main/c-recommendations/c-design-overview/design-overview.md)中的其他示例。

## 实施

传递到mbox的配置文件参数使用以下语法：

```text
${profile.parameter}
```

在配置文件脚本中创建的配置文件参数使用以下语法：

```text
${user.parameter}
```

在[!DNL Recommendations]设计中，动态属性仅在美元符号( $ )之前使用反斜杠( \ )正确呈现：

```text
\${user.endpoint.lastViewedEntity}
```

这些变量在服务器端被替换为它们的值，因此显示不需要使用引号或其他JavaScript。

向选件公开的值也可以具有默认值，其语法如下：

```text
${user.testAttribute default="All Items!"}
```

当`testAttribute`不存在或为空时， 写出来了。 当空属性值有效并且必须写出而不是默认值时，使用：

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

显示的值也可以进行转义和未转义。 例如，带撇号的值可以进行转义，这样它就不会破坏页面上的JavaScript：选件是使用JavaScript编写的，因此单撇号可以与引号混淆。 例如：

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

在体验级别评估选件内容中使用的选件参数(`offer.name`、`offer.id`)。 如果选件是体验上设置的多个选件之一，则参数会采用上次添加选件的值。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
