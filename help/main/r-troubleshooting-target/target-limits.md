---
keywords: 字符限制;mbox 参数;批量投放 api;轮廓参数;限制;内置轮廓;最大值;限制;约束;字符;最佳实践;orderid;orderTotal;mbox3rdPartyID;类别;categoryID;故障排除
description: 查看影响[!DNL Adobe Target]中活动和其他元素的字符限制和其他限制的列表。
title: '[!DNL Adobe Target]中的各种字符、大小和其他限制是什么？'
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# 限制 {#target-limits}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;查找影响[!DNL Adobe Target]中活动和其他元素的字符限制和其他限制（选件大小、受众、配置文件、值、参数等），并按区域分组。

>[!ENDSHADEBOX]

了解[!DNL Adobe Target]的限制可帮助您设计按预期执行的活动、受众和实施。 在表中，**Type**&#x200B;列显示限制是硬限制还是建议限制。

>[!NOTE]
>
>本页中列出的限制是硬性限制，除非将它们指定为推荐的限制。
>
>达到或超过建议的限制时，性能可能会降低。 极其复杂的活动（例如一个活动中同时具有多个受众、目标和体验）也可能会导致界面加载速度缓慢。
>
>与[!DNL Adobe]咨询团队一起审查高度复杂的活动，并在将活动发布到生产环境之前在受限的环境中测试这些活动。

## 活动和体验

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 活动名称 | 250 个字符 | 硬 | |
| 每个帐户的活动实时活动 | 10,000 | 推荐 | |
| 每个帐户处于活动状态的已保存（且未结束）活动 | 10,000 | 推荐 | |
| 体验名称 | 50 个字符 | 硬 | |
| 每个&#x200B;**[!UICONTROL 体验定位]** (XT)、**[!UICONTROL A/B测试]**、**[!UICONTROL 多变量测试]** (MVT)和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动的体验 | 2,000 | 硬 | |
| 每个Automated Personalization (AP)活动的体验数 | 30,000 | 硬 | |
| 每体验的修改数 | 50 | 硬 | 适用于任何活动。 |
| 每个活动的成功量度 | 200 | 硬 | |

## 受众、定位和报表

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 受众名称 | 255 个字符 | 硬 | |
| 每个帐户的可重用受众 | 20,000 | 推荐 | |
| 每个mbox、量度或体验的受众 | 50 | 硬 | |
| 每个活动的报表受众/区段 | 50 | 硬 | |
| 目标条件值 | 1,000 | 推荐 | 目标文本区域中以行分隔的值数量，例如，在邮政编码目标中输入1,000个邮政编码。 |

### 定位规则 {#targeting-rules}

| 项目 | 限制 | 类型 |
|---|---|---|
| 每个定位规则值的字符数 | 2,500 | 推荐 |
| 各定位规则中每个受众的唯一值 | 50,000 | 推荐 |
| 每个活动的唯一定位规则值 | 100,000 | 推荐 |

## Mbox和参数

| 项目 | 限制 | 类型 |
|---|---|---|
| mbox 内轮廓名称 | 128 个字符 | 硬 |
| mbox 请求 URL | 2,083 个字符 | 硬 |
| mbox3rdPartyId 参数 | 256 个字符 | 硬 |

### mbox 名称 {#mbox-names}

mbox名称的限制为250个字符（硬限制）。

对于[!DNL Delivery API] (at.js 2.*x*)、批处理mbox V2和[!DNL Adobe Experience Platform Web SDK] (alloy.js)集成，mbox名称&#x200B;*可以*&#x200B;包含字母数字字符(A-Z、a-z、0-9)和以下任意字符：

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

对于at.js 1.*x*&#x200B;集成，mbox名称&#x200B;*不能*&#x200B;包含以下任何字符：

```
' " %22 %27 < > %3C %3E 
```

### mbox 内轮廓属性值 {#in-mbox}

mbox内配置文件属性值的限制为256个字符（硬限制）。

使用at.js 1.*x*&#x200B;时，超过256个字符的值会被截断。 使用at.js 2.*x*&#x200B;或[!DNL Adobe Experience Platform Web SDK]时，发送超过256个字符的值会返回错误消息。 值不会自动截断。

### mbox 参数 {#mbox-parameters}

以下限制适用于mbox参数（硬限制）。

+++ 对于标准mbox调用

| 参数类型 | 限制 |
|---|---|
| mbox 参数 | 每个mbox 500 |
| 配置文件参数 | 每个mbox 500 |
| 其他参数（URL、反向链接URL等） | 对于每种参数类型，每个mbox 50个 |

除非因 Web 浏览器限制而缩短请求，否则将应用这些限制。

+++

+++ 用于批量交付API

对于批量交付API，存在以下限制：

| 请求 | 限制 |
|---|---|
| 批量交付API | 每个批处理请求50个mbox |
| Mobile Services SDK中的批量交付API | 50个mbox参数、50个配置文件参数以及50个参数类型（每个参数类型各占） |

Mobile Services SDK本身的限制是API本身的限制，因此无法发送包含的请求数超过这些数字。 如果请求超出这些限制，则API返回以下错误消息：

“mbox 参数的数量不得超过 50。”
+++

+++ 对于&#x200B;**批处理mbox v2**&#x200B;和&#x200B;**投放API**&#x200B;端点

为&#x200B;**批处理mbox v2**&#x200B;和&#x200B;**投放API**&#x200B;端点设置了以下限制（两者的限制相同）：

| 参数 | 限制 |
|---|---|
| mbox 参数 | 100 |
| mbox参数名称 | 最大长度为128 |
| mbox参数值 | 不能为null。 限制为5000。 |
| 配置文件参数 | 50 |
| 配置文件参数名称 | 最大长度为128 |
| 配置文件参数值 | 不能为null。 最大长度为256。 |

+++

### sessionID

会话ID可以是任何可打印的字符串，但空格、问号( ？ )、大括号( { } )或正斜杠( / )。 长度必须为1至128个字符。

## 内容交付和API调用

### Target API 调用

管理员、报表和批量配置文件更新API的限制为每分钟50次调用（硬限制）。 此限制不适用于交付和单个轮廓更新 API。

如果您每分钟进行的 API 调用超过 50 次，[!DNL Target] 将返回一个“503 HTTP 状态”错误消息。

### 内容投放 {#content-delivery}

| 项目 | 限制 | 类型 |
|---|---|---|
| 每个用户会话并发的[!DNL Target]个内容投放请求 | 100 | 硬 |
| 每个[!DNL Target]内容投放批次mbox请求的mbox | 50 | 硬 |
| [!DNL Target]内容投放请求的HTTP POST正文大小 | 60 MB | 硬 |
| 每个[!DNL Target]投放批次请求的通知 | 50 | 推荐 |

#### 并发请求

如果为给定用户会话发送的并发[!DNL Target]内容投放请求超过100个，则会阻止该用户会话的所有后续请求。 如果有两个或更多请求均发送到 [!DNL Target] 服务器且尚未收到任何请求的响应，则将这些请求视为并发请求。 [!DNL Target] 按顺序处理相同会话的并发请求。

错误行为取决于集成：

| 集成 | 错误行为 |
|---|---|
| 投放API和批处理mbox v2 | 错误代码： HTTP 420请求太多<br>错误消息：“相同会话ID的请求太多” |
| 旧版mbox API | 显示默认内容，并带有注释“相同会话 ID 的请求太多” |
| at.js | 显示默认内容 |

#### 批处理mbox请求

每个[!DNL Target]内容投放批次mbox请求超过50个mbox会导致响应错误代码`HTTP 400`，并出现错误消息`size must be between 0 and 50`。

按顺序处理批处理mbox请求，从而增加每个迭代的整体响应时间。 批量请求上的mbox越多，预期的响应延迟就越多，因此越有可能发生超时。 如果在这些高延迟的批量请求上阻止体验渲染，则延迟可能会导致用户体验降低，因为用户会等待体验渲染。

#### 请求正文大小

[!DNL Target]内容投放请求的HTTP POST正文大小超过60 MB会导致响应错误代码`HTTP 413 Request Entity Too Large`。

#### 批量通知

每[!DNL Target]个投放批次请求超过50个通知可能会导致响应延迟和超时增加。

批量通知请求按顺序处理，从而增加每个迭代的整体响应时间。 批量请求上的通知越多，预期的响应延迟就越多，因此越有可能发生超时。 对于某些客户，批处理通知请求可能会出现一些额外的延迟，但是请注意，超时和任何后续重试都可能导致更多延迟。

## 产品建议

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 产品建议名称 | 250 个字符 | 硬 | |
| 产品建议数 | 总共150,000个选件 | 硬 | 如果超过150,000个选件的限制，则会发生活动同步错误。 |

### 产品建议大小 {#offer-size}

以下大小限制适用于选件（硬限制）：

* HTML 产品建议为 1024 KB。
* UI 中的可视产品建议为 1024 KB（对于每个体验）。
* API 中的产品建议为 1024 KB。

如果您使用的是全局 mbox，则限制适用于为该页面返回的整个内容集。 限制选件大小会提升页面加载时间。 如果超出限制，则会出现以下消息：

“体验的内容过大，无法发送。 请修改体验，以减少受影响的页面代码。”

## 配置文件和脚本

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 活动的配置文件脚本（已启用的脚本） | 300 | 推荐 | |
| 每个帐户的个人资料脚本总数 | 2,000 | 推荐 | |
| [!DNL Target] UI 中的脚本轮廓输入框 | 2,000 个字符 | 推荐 | 此限制取决于编码字符串的大小，其长度可能比原始字符串长得多。 如果字符串过大，则在达到[!DNL Adobe Target]之前将失败。 |
| 脚本轮廓名称 | 50 个字符 | 硬 | |
| 脚本轮廓值 | 2,048个字符 | 硬 | 请参阅以下部分。 |

轮廓脚本可执行的指令数量有限。 有关限制配置文件脚本复杂性的详细信息，请参阅[最佳实践](/help/main/c-target/c-visitor-profile/profile-parameters.md#best)。

### 脚本轮廓值

出于性能原因，建议返回值不要超过256个字符。

* 对于字符串返回值，如果返回值的大小超过2,048个字符，则系统将禁用该脚本。
* 对于数组返回值，如果数组的连接值的大小超过 2,048 个字符，则系统将禁用该脚本。

## 推荐

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| categoryId 参数 | 256 个字符 | 硬 | |
| orderId 参数 | 120 个字符 | 推荐 | |
| orderTotal 参数 | 120 个字符 | 推荐 | |
| productPurchasedId 参数 | 每个逗号分隔值的字符数为50，总字符数为250 | 硬 | 系统会截断长度大于 50 个字符的个别值。 总长度大于 250 个字符会导致 400 错误。 |

### 实体数

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 设计中引用的实体（硬编码或通过循环） | 99 | 最大值 | |
| 目录大小以获得最佳性能 | 每个环境中的项目数量少于100万，所有环境中的项目数量少于1000万 | 推荐 | |
| 目录大小 | 每个环境中一千万个项目，所有环境中1亿个项目 | 最大值 | 如果您在每个环境中的项目数量介于一百万和一千万个之间，**[!UICONTROL 目录搜索]** UI的性能会受到影响。 但是，[!DNL Target Recommendations]会继续生成并提供推荐。 |

### 实体自定义属性

自定义实体属性的最大数量为100。 最大长度取决于属性类型和语言。

| 属性类型 | 限制 |
|---|---|
| 单值 | 单字节和双字节UTF-8编码语言的15,000个字符，例如英语和其他拉丁文字字母<br>三字节UTF-8编码语言的10,000个字符，例如中文、日语和韩语 |
| 多值 | 500个值，每个值100个字符 |

多值属性所有值的字符总数必须符合单值实体自定义属性的最大长度限制。

### entity.id

| 实施 | 限制 |
|---|---|
| 需要捕获购买信息的实施 | 50 个字符 |
| 仅需要基于查看数的算法的实施 | 1,000 个字符 |

强制限制50个字符，因为`productPurchasedId` mbox参数捕获entity.ids，这将字符数限制为50个。

基于查看数的算法包括查看/查看、查看次数最多、最近查看等等。

### excludedIds {#excludedid}

对于POST请求，限制为5 KB；对于GET请求，限制为2,083个字符减去URL长度。

对于GET请求，尽管后端的限制为5 KB，但Microsoft Internet Explorer将URL限制为2,083个字符，因此实际限制为2,083个字符减去URL的当前长度。

## 客户属性和属性

| 项目 | 限制 | 类型 | 详细信息 |
|---|---|---|---|
| 客户属性名称 | 250 个字符 | 硬 | 通过信息源或API。 |
| 客户属性别名 ID | 50 个字符 | 硬 | |
| 使用HTTP方法上传每个客户属性的最大文件大小 | 100 MB | 硬 | |
| 使用FTP方法上传每个客户属性的最大文件大小 | 4 GB | 硬 | |
| 允许订阅的客户属性 | 5表示[!DNL Target Standard]，200表示[!DNL Target Premium] | 硬 | |
| 属性 | 5,000 | 建议 | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
