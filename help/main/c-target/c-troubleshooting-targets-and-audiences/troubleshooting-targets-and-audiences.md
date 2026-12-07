---
keywords: 故障诊断;常见问题解答;FAQ;锁定;受众
description: 查看有关Adobe [!DNL Target]活动中使用的体验定位和受众的常见问题解答(FAQ)。
title: 可在何处找到关于目标和受众的问答？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# 锁定和受众常见问题解答 {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;在[!DNL Adobe Target]中查找有关体验定位和受众的常见问题解答。

>[!ENDSHADEBOX]

以下问题是关于体验定位和受众的常见问题，以及关于[!DNL Target]如何评估用于定位它们的值。

## 评估URL和值 {#evaluate}

+++ [!DNL Target]如何在定位中评估URL？

[!DNL Target]根据在创建活动时是使用受众URL定位，还是在创建受众时使用URL定位，对URL的评估会有所不同。

请考虑以下URL：

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**受众URL定位**

要在创建活动时应用受众URL定位，请在&#x200B;**[!UICONTROL 体验]**&#x200B;页面（三步引导式工作流的步骤一）上单击&#x200B;**[!UICONTROL 配置]**&#x200B;图标（![配置图标](/help/main/assets/icons/Setting.svg)），单击&#x200B;**[!UICONTROL 页面交付]**，然后指定所需的URL。

![页面交付URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

受众URL定位会查找精确的URL匹配项。 如果URL匹配，[!DNL Target]不考虑进一步的逻辑。 在上述URL中，如果活动设置为在`www.example.com`上触发，则该URL与以下URL匹配，因为受众URL定位与查询无关：

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

除了URL上的受众定位之外，还可以指定查询中可以包含的特定值。

通过&#x200B;**[!UICONTROL 模板规则]**&#x200B;添加的受众URL定位和URL定位将评估为URL定位（请参阅下面的URL定位）。

**URL定位**

若要在创建受众时应用URL定位，请将&#x200B;**[!UICONTROL 网站页面]**&#x200B;拖放到&#x200B;**[!UICONTROL 创建受众]**&#x200B;窗格中，单击&#x200B;**[!UICONTROL 网站页面]**，从第一个下拉列表中选择一个选项（**[!UICONTROL 当前页面]**、**[!UICONTROL 上一页面]**&#x200B;或&#x200B;**[!UICONTROL 登陆页面]**），从第二个下拉列表中选择&#x200B;**[!UICONTROL URL]**，指定计算器，然后指定所需的URL。

![网站页面>当前页面> URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL定位会将URL转换为一组规则以进行评估：

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* 域= `example.com`
* 路径= `path1/path2/path3`
* 查询= `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ 创建复杂的URL字符串时，[!DNL Target]是否计算整个URL？

如果在URL字符串中多次使用相同的参数名称，则HTTP会考虑第一个参数名称，并忽略具有相同名称的后续参数。

例如，在以下URL字符串中：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

计算`Category`参数的第一个实例，并忽略第二个`Category`参数。

最佳实践为将多个值关联到单个类别，如下所示：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ [!DNL Target]如何比较表示数字的字符串？

表示数字的字符串（也支持浮点数）作为数字进行比较。 如果等式的左侧和右侧部分可以解析为数字，则这两部分将作为数字进行比较，而不是作为字符串进行比较。

例如：

| 值 | 定位标准 | 结果 |
| --- | --- | --- |
| 1.0 | 等于 1 | true |
| 1 | equalsIgnoreCase 1.0 | true |
| 1.230 | 等于 1 | true |
| 1.500 | 等于 1.5 | true |
| 1.200 | 小于 2 | true |
| 2 | 大于 3.0 | false |
| 045 | 等于 45 | true |

使用科学记数法编写的数字始终作为字符串进行比较。 例如，“4e-2”仅等于“4e-2”。 *不*&#x200B;等于“0.04”。

+++

## 受众和配置文件 {#audiences-profiles}

+++ 构建受众时，为何会在其他类别下找到[!DNL Target]库下的预构建受众？

“定位库”类别中预先构建的受众是旧版受众，它们存在于其他类别中。 例如，旧版“定位库”>“新访客”中的受众在更新后会相应地移到“访客配置文件”>“新访客”。

最佳实践是使用较新的受众，因为它们提高了性能。 某些客户可能正在使用旧版预建受众，因此未从[!DNL Target]界面中删除这些受众。

+++

+++ 为什么核心服务中的[!DNL Target]、Adobe Audience Manager (AAM)和受众库中的同一受众的名称不同？

[!DNL Target]中的受众名称是唯一的。 但是，在[!DNL AAM]和[!DNL Audience Library]中，同一名称可用于多个受众（如果它们位于不同的文件夹中）。 当[!DNL Target]遇到与[!DNL AAM]或[!DNL Audience Library]受众对应的受众名称时，[!DNL Target]会将“#&lt;number>”附加到该名称。

例如，可能会看到以下受众：“PC用户”（位于[!DNL AAM]中）和“PC用户#1”（位于[!DNL Target]中）。

+++

+++ 为何无法重命名受众？

某些[!DNL Target]受众是预定义受众，如“新访客”和“回访访客”。 用户无法对这些预先构建的受众进行重命名。

+++

+++ 为什么所有配置文件参数都没有显示在[!DNL Target]用户界面中？

[!DNL Target] 限制每个 mbox 调用只能包含 50 个唯一的轮廓属性。 如果必须将超过50个配置文件属性传递到[!DNL Target]，请使用&#x200B;**[!UICONTROL 配置文件更新]** API方法传递它们。 有关详细信息，请参阅[配置文件更新](https://developers.adobetarget.com/api/#authentication-tokens)。

+++

+++ 为何对通过API创建的受众所做的更改未反映在[!DNL Target] UI中？

与选件和配置文件脚本不同，API对通过[!DNL Target Standard]创建的受众所做的更改当前未同步回[!DNL Target] UI。

+++

## 体验和流量 {#experiences-traffic}

+++ 我如何了解受众间的流量分配方式？

默认情况下，流量会在体验之间平均拆分。 但是，可以为每个体验指定百分比目标。 在这种情况下，会生成随机编号，这个编号用于选择要显示的体验。 生成的百分比可能与指定的目标不完全匹配，但流量增多意味着体验的分割比例更接近目标目标。

+++

+++ 如果用户符合某个活动的参加条件，而该活动包含多个体验且具有多个符合条件的受众，那么会显示哪个体验？

该用户符合在活动的&#x200B;**[!UICONTROL Target]**&#x200B;页面上显示的第一个体验/受众的条件。

例如，假设该体验/受众将Windows列为体验A，将iOS列为体验B，将加利福尼亚列为体验C。 来自加利福尼亚州的使用Windows设备的用户同时符合体验A（Windows受众）和体验C（加利福尼亚受众）的条件。 此用户显示体验A，因为它显示在&#x200B;**[!UICONTROL Target]**&#x200B;页面上体验C上方的列表中。

+++

+++ 为什么访客在AP活动中看到他们不应看到的体验？

自动个性化活动会在每次会话中都进行一次评估。 如果存在符合特定体验条件的活动会话，并且之后在该会话中添加了新选件，则用户会看到新内容以及之前显示的选件。 在会话期间，以前符合这些体验条件的用户仍会看到这些体验。 要在每次访问单个页面时对此进行评估，请更改为体验定位(XT)活动类型。

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
