---
keywords: json选件；创建json选件
description: 了解如何在[!DNL Adobe Target]中创建JSON选件，以及如何在页面或应用程序中检索其内容。
title: 创建 JSON 选件
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# 创建 JSON 选件 {#create-json-offers}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在[!DNL Adobe Target]中创建JSON选件，以及如何在页面或应用程序中检索其内容。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]的&#x200B;**[!UICONTROL 选件库]**&#x200B;中创建JSON选件，以便在&#x200B;**[!UICONTROL 基于表单的体验编辑器]**&#x200B;中使用。 在基于表单的活动中，它们支持以下用例：[!DNL Target]决策必须以JSON格式发送选件，以在SPA框架或服务器端集成中使用。

## JSON注意事项

以下信息适用于JSON选件：

* JSON选件当前仅适用于&#x200B;**[!UICONTROL A/B测试]**、**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 体验定位]** (XT)活动。
* JSON选件只能在[基于表单的活动](/help/main/c-experiences/form-experience-composer.md)中使用。
* 可以使用[服务器端API和Mobile Node.js、Java、.NET和Python SDK](https://experienceleague.adobe.com/zh-hans/docs/target-dev/developer/server-side/server-side-overview){target=_blank}直接检索JSON选件。
* 在浏览器中，只能通过[getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}，使用at.js 1.2.3或更高版本通过筛选`setJson`操作上的操作来检索JSON选件。
* JSON 选件可作为原生 JSON 对象而不是字符串来交付。 这些对象的使用者不再需要将它们作为字符串处理并将其转换为JSON对象。
* 与其他选件不同（例如HTML选件），JSON选件不会自动应用，因为它们是非可视化的。 开发人员必须编写代码以明确获取[getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}的选件。

## 创建JSON选件 {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

JSON选件包含[!DNL Target]决策发送到SPA框架或服务器端集成的JSON内容。

1. 单击&#x200B;**[!UICONTROL 选件]** > **[!UICONTROL 代码选件]**。

1. 单击&#x200B;**[!UICONTROL 创建选件]** > **[!UICONTROL JSON选件]**。

   ![选择一个重定向选件并按“添加”按钮，更改重定向选件对话框](assets/json_offer.png)

1. 输入优惠的名称。

1. （视情况而定）对于[[!DNL Target Premium] 帐户](/help/main/c-intro/intro.md#premium)，请选择[工作区](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。
1. （视情况而定）Select配置文件属性。

   可以与[!DNL Target]共享Real-Time CDP配置文件属性，以便在HTML和JSON选件中使用。 请参阅[与 [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes)共享Real-Time CDP配置文件属性。

1. 在&#x200B;**[!UICONTROL 代码]**&#x200B;框中键入或粘贴JSON代码。

   ![创建包含名称和Workspace字段的JSON选件对话框，包含Adobe Experience Platform和Adobe Target文件夹的“配置文件属性”列表，以及代码框](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. 单击&#x200B;**[!UICONTROL 创建]**。

要在&#x200B;**[!UICONTROL 选件]**&#x200B;库中仅显示JSON选件，请单击&#x200B;**[!UICONTROL 显示筛选器]**&#x200B;图标（![显示筛选器图标](/help/main/assets/icons/Filter.svg)），然后选中&#x200B;**[!UICONTROL JSON选件]**&#x200B;复选框。

## 操作数组的结构 {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

仅在使用基于表单的体验编辑器[创建的活动中支持JSON选件。 &#x200B;](/help/main/c-experiences/form-experience-composer.md)目前，只能通过直接API或SDK调用使用JSON选件。

传递给成功回调的操作是一个对象数组。 例如，单个JSON选件可以具有以下内容：

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

然后，操作数组的结构如下所示：

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

要提取JSON选件，请循环遍历各个操作，找到包含`setJson`操作的操作，然后循环遍历内容数组。

## 示例：访问属性 {#section_85B07907B51A43239C8E3498EF58B1E5}

在本例中，以下JSON选件交付到网页：

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

以下代码访问`greeting`属性：

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
