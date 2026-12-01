---
keywords: 自定义设计;Velocity;小数;逗号;自定义设计
description: 了解如何使用开源[!DNL Velocity]设计语言自定义[!DNL Target]推荐中的推荐设计。
title: 使用 Velocity 自定义设计
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#premium newtab=true" tooltip="查看Target Premium中包含的内容。"
feature: Recommendations
role: Developer, User
level: Intermediate, Experienced
exl-id: 035d7988-80d8-4080-bb0d-1d0e9f8856d1
TQID: 'https://experienceleague.adobe.com/cccBRfwqqn-eL2hraSDAoJHPYSCkcA9tVne3OWDXxEU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '1086'
ht-degree: 12%
---
# 使用[!DNL Velocity]自定义设计 {#customize-design}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用开源[!DNL Velocity]设计语言自定义[!DNL Adobe Target Recommendations]中的推荐设计。

>[!ENDSHADEBOX]

## [!DNL Velocity] 概述 {#velocity-overview}

有关[!DNL Velocity]的信息可在[https://velocity.apache.org](https://velocity.apache.org)中找到。

所有[!DNL Velocity]逻辑、语法等均可用于推荐设计。 这意味着可以使用[!DNL Velocity]而不是JavaScript创建&#x200B;*for*&#x200B;循环、*if*&#x200B;语句和其他代码。

发送到`productPage` mbox中的[!DNL Recommendations]或CSV上传的实体属性可以在设计中显示，但“多值”属性除外。 可以发送任何类型的属性；但是，[!DNL Target]不会将“多值”类型的属性作为设计可对其进行迭代的数组传递（例如`entityN.categoriesList`）。

这些值引用了下列语法：

```
$entityN.variable
```

实体属性名称必须跟在[!DNL Velocity]速记符号之后，速记符号由前导&#x200B;*$*&#x200B;字符组成，后跟[!DNL Velocity]模板语言(VTL)标识符。 VTL 标识符必须以字母字符（a-z 或 A-Z）开头。

[!DNL Velocity]实体属性名称限制为以下字符类型：

* 字母（a-z、A-Z）
* 数字 (0-9)
* 连字符 ( - )
* 下划线 ( _ )

以下属性可用作[!DNL Velocity]数组。 因此，它们可以循环使用，也可以通过索引引用。

* `entities`
* `entityN.categoriesList`

例如：

```
#foreach ($category in $entity1.categoriesList) 
<br/>$category 
#end
```

或

```
#if ($entities[0].categoriesList.size() >= 3 ) 
$entities[0].categoriesList[2] 
#end
```

有关[!DNL Velocity]变量（属性）的详细信息，请参阅[Velocity文档](https://velocity.apache.org/engine/releases/velocity-1.7/user-guide.html#variables)。

如果设计中使用了配置文件脚本，脚本名称前面的$必须用`\`（反斜杠）进行转义。 例如：

`\${user.script_name}`

>[!NOTE]
>
>设计中可引用（硬编码或通过循环）的最大实体数为99。 设计脚本最多可包含65,000个字符。

显示与下图类似内容的设计：

![标题为“其他有趣的活动”的4 x 1设计示例，其中四个项目分别显示照片、名称、价格、评分和距离](/help/main/c-recommendations/c-design-overview/assets/velocity_example.png)

可以使用以下代码：

```
<table style="border:1px solid #CCCCCC;"> 
<tr> 
<td colspan="3" style="font-size: 130%; border-bottom:1px solid  
#CCCCCC;"> You May Also Like... </td> 
</tr> 
<tr> 
<td style="border-right:1px solid #CCCCCC;"> 
<div class="search_content_inner" style="border-bottom:0px;"> 
<div class="search_title"><a href="$entity1.pageUrl"  
style="color: rgb(112, 161, 0); font-weight: bold;"> 
$entity1.id</a></div> 
By $entity1.message <a href="?x14=brand;q14=$entity1.message"> 
(More)</a><br/> 
sku: $entity1.prodId<br/> Price: $$entity1.value 
<br/><br/> 
</div> 
</td> 
<td style="border-right:1px solid #CCCCCC; padding-left:10px;"> 
<div class="search_content_inner" style="border-bottom:0px;">  
<div class="search_title"><a href="$entity2.pageUrl"  
style="color: rgb(112, 161, 0); font-weight: bold;"> 
$entity2.id</a></div> 
By $entity2.message <a href="?x14=brand;q14=$entity2.message"> 
(More)</a><br/> 
sku: $entity2.prodId<br/> 
Price: $$entity2.value 
<br/><br/> 
</div> 
</td> 
<td style="padding-left:10px;"> 
<div class="search_content_inner" style="border-bottom:0px;"> 
<div class="search_title"><a href="$entity3.pageUrl"  
style="color: rgb(112, 161, 0); font-weight: bold;"> 
$entity3.id</a></div> 
By $entity3.message <a href="?x14=brand;q14=$entity3.message"> 
(More)</a><br/> 
sku: $entity3.prodId<br/> Price: $$entity3.value 
<br/><br/> 
</div> 
</td> 
</tr>  
</table>
```

>[!NOTE]
>
>若要在属性值之后添加文本，在指示属性名称已完成的标记之前添加文本，请使用正式表示法将属性名称括起来。 例如：`${entity1.thumbnailUrl}.gif`。

`algorithm.name`和`algorithm.dayCount`也可用作设计中的实体属性，因此一个设计可用于测试多个标准，并且标准名称可在设计中动态显示。 这会向访客显示访客正在查看“最畅销商品”或“查看了这个项目，但购买了那个项目的人”。 也可以显示`dayCount`（标准中使用的数据的天数，例如“过去2天的最畅销商品”）。

## 使用[!DNL Velocity]设计中的数字 {#numbers}

默认情况下，[!DNL Velocity]设计将所有实体属性视为字符串值。 可能需要将实体属性视为数字值，以执行数学运算或将其与另一个数值进行比较。 要将实体属性视为数字值，请执行以下步骤：

1. 声明一个虚拟变量并将其初始化为一个任意整数或双精度值。
1. 确保要使用的实体属性不为空（为[!DNL Target Recommendations]的设计解析器验证并保存设计所必需的）。
1. 将实体属性传递到步骤1中创建的虚拟变量的`parseInt`或`parseDouble`方法中，以将字符串转换为整数或双精度值。
1. 对新数值执行数学运算或比较。

### 示例：计算折扣价

要将项目的显示价格降低0.99美元以应用折扣，可以使用以下方法：

```
#set( $double = 0.1 )

#if( $entity1.get('priceBeforeDiscount') != '' )
    #set( $discountedPrice = $double.parseDouble($entity1.get('priceBeforeDiscount')) - 0.99 )
    Item price: $$discountedPrice
#else
    Item price unavailable
#end
```

### 示例：根据项目的评级选择要显示的星级数

要根据项目的数字平均客户评级显示适当的星级数，可以使用以下方法：

```
#set( $double = 0.1 )

#if( $entity1.get('rating') != '' )
    #set( $rating = $double.parseDouble($entity1.get('rating')) )
    #if( $rating >= 4.5 )
        <img src="5_stars.jpg">
    #elseif( $rating >= 3.5 )
        <img src="4_stars.jpg">
    #elseif( $rating >= 2.5 )
        <img src="3_stars.jpg">
    #elseif( $rating >= 1.5 )
        <img src="2_stars.jpg">
    #else
        <img src="1_star.jpg">
    #end
#else
    <img src="no_rating_default.jpg">
#end
```

### 示例：根据项目的长度（分钟）以小时和分钟计算时间

要在以分钟为单位存储影片长度时，以小时和分钟为单位显示影片长度，可以使用以下方法：

```
#if( $entity1.get('length_minutes') )
#set( $Integer = 1 )
#set( $nbr = $Integer.parseInt($entity1.get('length_minutes')) )
#set( $hrs = $nbr / 60)
#set( $mins = $nbr % 60)
#end
```

## 显示带有推荐产品的关键项目 {#key-item}

设计可以将该关键项目与其他推荐产品一起显示。 例如，可以在推荐旁边显示当前项目以供参考。

为此，请在设计中创建一个列，该列使用推荐所基于的`$key`属性，而不是`$entity`属性。 例如，键列的代码可能如下所示：

```
<div class="at-table-column"> 
   <a href="$key.pageURL"> 
      <img src=$key.thumbnailUrl" class="at-thumbnail"/> 
      <br/><h3>$key.name</h3> 
      <br/><p class="at-light">$key.message</p> 
      <br/><p class="at-light">$key.value</p> 
   </a> 
</div>
```

最终生成的设计如下所示，其中有一列显示了关键项目。

![设计四列，第一列显示标记为当前产品的键项](/help/main/c-recommendations/c-design-overview/assets/rec_key.png)

创建[!DNL Recommendations]活动时，如果关键项是从访客的配置文件中获取的（例如“上次购买的项目”），则[!DNL Target]将在&#x200B;**[!UICONTROL 可视化体验编辑器]** (VEC)中显示一个随机产品。 这是因为在设计活动时，用户档案不可用。 当访客查看页面时，他们会看到预期的关键项目。

## 在字符串值中执行替换 {#replacements}

设计可以替换字符串中的值。 例如，美国使用的小数点分隔符可以使用欧洲和其他国家使用的逗号分隔符替换。

以下代码显示了条件销售定价示例中的一行内容：

```
<span class="price">$entity1.value.replace(".", ",") &euro;</span><br>
```

以下代码显示了完整的条件销售价格示例：

```
<div class="price"> 
    #if($entity1.hasSalesprice==true) 
    <span class="old">Statt <s>$entity1.salesprice.replace(".", ",") &euro;</s></span><br> 
    <span style="font-size: 10px; float: left;">jetzt nur</span> $entity1.value.replace(".", ",") &euro;<br> #else 
    <span class="price">$entity1.value.replace(".", ",") &euro;</span><br> #end 
    <span style="font-weight:normal; font-size:10px;"> 
                                        $entity1.vatclassDisplay 
                                        <br/> 
                                        $entity1.delivery 
                                        <br> 
                                    </span>
</div>
```

## 自定义设计大小并检查空白值 {#default}

[!DNL Velocity]脚本可以控制实体显示的动态大小。 以下设计可容纳一对多结果，以避免在从[!DNL Recommendations]返回的匹配实体不足时创建空的HTML元素。 此脚本最适合备份推荐没有意义且已启用&#x200B;**[!UICONTROL 部分设计渲染]**&#x200B;的情况。

以下 HTML 代码段将替换 4x2 默认设计中的现有 HTML 部分（为简便起见，此处不包括 CSS）：

* 如果存在第五个实体，脚本将插入一个闭合 div，并使用 `<div class="at-table-row">` 另起一个新行。
* 在4x2设计中，显示的结果数量最多为8个，但可以通过修改`$count <=8`对该值进行自定义，以适应较小或较大的列表。
* 该逻辑不会平衡多行中的实体。 例如，如果有五个或六个实体要显示，则不会动态地变为顶行显示三个，底行显示两个（或顶行显示三个，底行显示三个）。 顶行显示四个项目，然后再开始第二行。

```
<div class="at-table">
  <div class="at-table-row">
    #set($count=1) 
    #foreach($e in $entities)  
        #if($e.id != "" && $count < $entities.size() && $count <=8) 
            #if($count==5) 
                </div>
                <div class="at-table-row">
            #end
            <div class="at-table-column">
                <a href="$e.pageUrl"><img src="$e.thumbnailUrl" class="at-thumbnail" />
                    <br/>
                    <h3>$e.name</h3>
                    <br/>
                    <p class="at-light">$e.message</p>
                    <br/>
                    <p class="at-light">$$e.value</p>
                </a>
            </div>
            #set($count = $count + 1) 
        #end 
    #end
  </div>
</div>
```

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-design-overview-customizing-a-template.md}}
