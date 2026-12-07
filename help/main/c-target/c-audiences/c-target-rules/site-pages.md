---
keywords: 网站页面；定位网站页面；定位；当前页面；定位当前页面；上一页；定位上一页；登陆页面；定位登陆页面；http标头
description: 了解如何使用[!DNL Adobe Target]定位您网站上特定页面的访客。
title: 我是否可以根据网站页面定位访客？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# 网站页面 {#site-pages}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何根据访客查看的页面、来自的页面、登陆的页面或请求的HTTP标头定位受众中的访客。

>[!ENDSHADEBOX]

Audience Builder的[!UICONTROL 网站页面]类别面向使用访问网站上特定页面的[!DNL Adobe Target]的访客。

## 创建定位网站页面的受众 {#create}

创建受众以根据访客访问的页面或其请求的HTTP标头中的信息来定位访客。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 网站页面]**&#x200B;拖放到受众生成器窗格中。

   ![“网站页面”受众](assets/target_site_pages.png)

1. 单击&#x200B;**[!UICONTROL Select]**&#x200B;下拉列表，选择[站点页面选项](#site-page-options)中描述的选项之一，然后根据需要配置规则。

   规则的后续下拉列表中的可用选项和计算器因所选选项而异。 下图显示了在选择&#x200B;**[!UICONTROL 当前页面]**&#x200B;时可用的选项：

   ![当前页](assets/current-page.png)

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

## 站点页面选项 {#site-page-options}

选择&#x200B;**[!UICONTROL Select]**&#x200B;时，初始下拉列表中提供以下选项。

| 选项 | 目标 | 第二个下拉列表中的选项 |
| --- | --- | --- |
| **[!UICONTROL 当前页]** | 用户正在查看的页面。 | **[!UICONTROL URL]**，**[!UICONTROL 域]**，**[!UICONTROL 查询]**，**[!UICONTROL 子域]**，**[!UICONTROL 顶级域]**，**[!UICONTROL 路径]**，**[!UICONTROL 哈希(#)片段]** |
| **[!UICONTROL 上一页]** | 用户在单击到当前页面之前查看的页面。 | **[!UICONTROL URL]**，**[!UICONTROL 域]**，**[!UICONTROL 查询]**，**[!UICONTROL 子域]**，**[!UICONTROL 顶级域]**，**[!UICONTROL 路径]** |
| **[!UICONTROL 登陆页面]** | 访客访问网站时看到的第一个页面。 | **[!UICONTROL URL]**，**[!UICONTROL 域]**，**[!UICONTROL 查询]**，**[!UICONTROL 子域]**，**[!UICONTROL 顶级域]**，**[!UICONTROL 路径]**，**[!UICONTROL 哈希(#)片段]** |
| **[!UICONTROL HTTP 标头]** | [!DNL Target]请求的HTTP标头中的信息。 | [HTTP标头](#http-header)中列出的HTTP标头 |

有关[!DNL Target]如何评估URL的详细信息，请参阅[定位和受众常见问题解答](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)。

### 上一页面 {#previous-page}

用户必须从上一页面单击到当前页面，才能跟踪页面。 如果用户在浏览器中键入新URL，则不会跟踪上一页。 此页面的实际内容取决于站点的设计。 例如，如果当前页面显示有关特定产品的信息，则上一页可能是访客在其中选择特定项目的类别页面（例如，显示特定类型多个摄像头的页面），也可能是指向最终页面的主页。

### 登录页面 {#landing-page}

登陆页面是访客访问网站时看到的第一个页面。 例如，如果访客点击了 Google 上的某个通往类别页面的链接，则该类别页面即登陆页面。 如果链接指向主页，则主页为登陆页面。 登陆页面将记在访客的会话中，因此可以根据该会话中访客的登陆页面在站点中更深入地定位。

>[!NOTE]
>
>`landing.url` 对象会在更改子域或直接替换 URL 时重置。

### HTTP 头 {#http-header}

此选项评估[!DNL Target]请求的HTTP标头中的信息。 例如，如果HTTP标头包含语言信息，则包含`Accept-Language: es`条件的规则将定向访问西班牙语页面的访客。

+++ 可用的HTTP标头

**[!UICONTROL Accept]**，**[!UICONTROL Accept-Charset]**，**[!UICONTROL Accept-Encoding]**，**[!UICONTROL Accept-Language]**，**[!UICONTROL Authorization]**，**[!UICONTROL Cache-Control]**，**[!UICONTROL Connection]**，**[!UICONTROL Content-Length]**，**[!UICONTROL Content-MDS]**，**[!UICONTROL Content-Type]**，**[!UICONTROL Date]**，**[!UICONTROL 期望]**，**[!UICONTROL 自]**，**[!UICONTROL 主机]**，**[!UICONTROL If-Match]**，**[!UICONTROL If-Modified-Since]**，**[!UICONTROL If-None-Match]**，**[!UICONTROL If-Range]**，**[!UICONTROL If-Unmodified-Since]**，**[!UICONTROL Max-Forwards]**，**[!UICONTROL Pragma]**，**[!UICONTROL 授权]**、**[!UICONTROL 范围]**、**[!UICONTROL 反向链接]**、**[!UICONTROL TE]**、**[!UICONTROL 升级]**、**[!UICONTROL 用户代理]**、**[!UICONTROL 通过]**&#x200B;和&#x200B;**[!UICONTROL 警告]**

+++

### 域和查询 {#domain-query}

如果选择&#x200B;**[!UICONTROL 当前页面]**、**[!UICONTROL 上一页面]**&#x200B;或&#x200B;**[!UICONTROL 登陆页面]**，则&#x200B;**[!UICONTROL 域]**&#x200B;和&#x200B;**[!UICONTROL 查询]**&#x200B;选项可用。 选择这些选项时，请考虑以下事项：

* **域：**&#x200B;页面的完整域。 指定域时，最佳做法是使用“包含”。 例如，“域等于facebook.com”不接受`m.facebook.com`或`www.facebook.com`。 “域包含facebook.com”接受facebook.com的任何变体。
* **查询：** URL中第一个问号(？)后面的内容。

  `foo.html?e0a72cb2a2c7`

### 用户定义的查询参数和标头 {#user-defined}

也可以使用“用户定义的查询参数”或“用户定义的标头”来创建网站页面受众。 使用：

* 用户选择的规则为&#x200B;**[!UICONTROL 当前页面]**、**[!UICONTROL 登陆页面]**&#x200B;或&#x200B;**[!UICONTROL 上一页面]**&#x200B;时查询参数
* 标头（如果用户选择的规则是HTTP标头）

## 故障排除 {#ts}

* 要使登陆页面受众正常运行，请求必须具有`mboxReferrer`参数集（对于投放API，`context.address.referringUrl`参数），at.js JavaScript库使用`document.referrer`属性从页面中获取该参数。 此`HTMLDocument`属性返回用户从中导航的页面的URI。 当用户直接导航到页面（不是通过链接，而是例如，通过书签）时，此属性的值是空字符串。

  如果此行为不符合要求，请考虑执行以下操作之一：

  * 将[mbox参数](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=zh-Hans){target=_blank}传递给[!DNL Target]以用于定位目的。
  * 使用[A/B测试活动](/help/main/c-activities/t-test-ab/test-ab.md)而不是登陆页面活动。 A/B测试活动不会切换同一访客的体验。
  * 请改用[访客资料](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md)。

* 对包含逗号的字符串使用“starts/ends with”计算器时，这些字符串将作为一组值计算，其中每个值都用逗号分隔。 例如，标头的值`Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7`符合以下条件：

  * 以zh开头，
  * 以en开头，
  * 以0.7结尾，
  * 结尾为0.8。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
