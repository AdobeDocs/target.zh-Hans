---
keywords: 轮廓脚本;轮廓脚本属性;轮廓脚本最佳实践;调试;调试;脚本;轮廓脚本;属性;属性;参数
description: 了解访客专属的一些属性，这些属性存储在访客的配置文件中，以提供可在您的Adobe [!DNL Target]活动中使用的信息。
title: 什么是轮廓属性？
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# 轮廓属性 {#profile-attributes}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target]中特定于访客的配置文件属性，如何创建和调试配置文件脚本，以及脚本的最佳实践和JavaScript参考。

>[!ENDSHADEBOX]

[!DNL Adobe Target] 中的轮廓属性是特定于某个访客的参数。 这些属性存储在访客的配置文件中，提供了可在活动中使用的有关访客的信息。

用户轮廓包含网页访客的人口统计和行为信息。 这些信息可以包括年龄、性别、购买的产品、上次访问时间等。 [!DNL Target]使用此信息来个性化为该访客提供的内容。 当访客浏览网站或返回网站进行另一个会话时，可以使用保存的配置文件属性定位内容或记录信息以便筛选区段。

## 配置文件属性类型 {#attribute-types}

可以使用以下类型的配置文件属性：

| 参数类型 | 描述 |
|--- |--- |
| mbox | 在创建 mbox 时通过页面代码直接传入。 请参阅[将参数传递到全局Mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=zh-Hans){target=_blank}。<P>**注意**：[!DNL Target] 对于每个 mbox 调用有 50 个唯一轮廓属性的限制。 如果必须将超过50个配置文件属性传递到[!DNL Target]，请使用&#x200B;**[!UICONTROL 配置文件更新API]**&#x200B;方法传递它们。 有关详细信息，请参阅[更新用户档案](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=zh-Hans){target=_blank}。 |
| 轮廓 | 直接使用 JavaScript 代码段定义。 这些代码段可存储运行总计，如消费者消费的总金额，并在每次 mbox 请求时执行这些代码段。 请参阅[配置文件脚本](#profile-scripts)。 |

## 轮廓脚本 {#profile-scripts}

可使用关联的 JavaScript 代码段定义配置文件脚本属性。 配置文件脚本可捕获多次访问中的访客属性。 它们是在[!DNL Target]中使用某种形式的服务器端JavaScript定义的代码段。 例如，配置文件脚本可捕获某位访客访问网站的频率以及该访客上次访问的时间。

轮廓脚本与轮廓参数不同。 轮廓参数使用 [!DNL Target] 的 mbox 代码实现捕获关于访客的信息。

### 创建配置文件脚本 {#create}

创建配置文件脚本以使用JavaScript代码片段捕获访客属性。 配置文件脚本在[!DNL Target]界面的&#x200B;**[!UICONTROL 受众]**&#x200B;选项卡下可用。

1. 单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 配置文件脚本]**。

   ![“轮廓脚本”选项卡](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. 选择下列选项之一：

   * **创建新的配置文件脚本：**&#x200B;单击&#x200B;**[!UICONTROL 创建脚本]**，然后编写该脚本。

     ![“创建轮廓脚本”对话框](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **复制现有的配置文件脚本：**&#x200B;从&#x200B;**[!UICONTROL 配置文件脚本]**&#x200B;列表中，单击所需脚本的高级菜单，然后单击&#x200B;**[!UICONTROL 复制]**。 然后，可以编辑副本以创建类似的配置文件脚本。

     ![“创建轮廓脚本”对话框](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### 配置文件脚本的运行方式 {#how-scripts-run}

轮廓脚本对每个位置请求都运行轮廓属性“catchers”。 收到位置请求后，[!DNL Target] 确定应该运行什么活动，并显示适合该活动和该体验的内容。 [!DNL Target] 还跟踪该活动的成功情况，并运行任何相关的轮廓脚本。 通过此过程可跟踪有关访问的信息，如访客的位置、访问时间是几点、访客访问网站的次数、访客以前是否购买过等等。 然后，将这些信息添加到访客的配置文件，以便更好地跟踪该访客在网站上的活动。

轮廓脚本属性在属性名称之前插入 `user.` 标记。 例如：

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

请记住以下信息：

* 在代码中使用 `user.get('parameterName')` 引用轮廓脚本属性（包括本身）。
* 使用 `user.setLocal('variable_name', 'value')` 保存下次运行脚本时可以访问的变量（在下一个 mbox 请求上）。 使用 `user.getLocal('variable_name')` 引用变量。 此过程对于需要上次请求的日期和时间的情况非常有用。

  这些值就像配置文件脚本一样持续存在，但它们只能在设置它们的脚本中访问。

* 参数和值区分大小写。 请匹配在活动或测试期间收到的参数和值的大小写。
* 有关更多JavaScript语法，请参阅脚本配置文件参数的[JavaScript引用](#javascript-reference)。
* 禁用脚本后，参数保留在轮廓中。 其配置文件已包含活动受众使用的参数的用户有资格参加该活动。
* 无法删除活动中正在使用的配置文件脚本。
* 建议不要创建在一个轮廓脚本中使用另一个轮廓脚本所得结果的依赖性轮廓脚本。 因为无法保证轮廓脚本执行的顺序。

### 配置文件脚本信息卡片 {#info-cards}

配置文件脚本信息弹出卡片与选件信息卡片类似，显示引用所选配置文件脚本的活动以及其他元数据。 要打开信息卡，请单击列表中所需配置文件脚本的&#x200B;**[!UICONTROL 信息]**&#x200B;图标（**[!UICONTROL 受众]** > **[!UICONTROL 配置文件脚本]**）。

**[!UICONTROL 脚本信息]**&#x200B;选项卡包含配置文件脚本的名称、描述和脚本代码。

![轮廓脚本信息卡片](assets/profile_script_info_card.png)

**[!UICONTROL 脚本使用情况]**&#x200B;选项卡显示引用所选配置文件脚本的受众和活动。 单击&#x200B;**[!UICONTROL 查看完整的详细信息]**&#x200B;以将其打开。

![轮廓脚本信息卡片 >“脚本使用情况”选项卡](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>在下列情况下，**[!UICONTROL 脚本用法]**&#x200B;选项卡不显示引用所选配置文件脚本的活动：
>
> * 该活动处于&#x200B;**[!UICONTROL 草稿]**&#x200B;状态。
> * 活动中使用的内容或产品建议使用了脚本变量（活动中的内联产品建议或产品建议库中的产品建议）。

### Target禁用的配置文件脚本 {#disabled}

[!DNL Target] 在某些情况下自动禁用轮廓脚本，例如，如果脚本执行耗时过长或其指令过多。

禁用某个配置文件脚本后，Target UI中的该配置文件脚本旁边会显示一个黄色警报图标![profile_script_invalid image](assets/profile_script_invalid.png)，如下图所示：

将鼠标悬停在该配置文件脚本上时，会显示有关错误的详细信息，如下图所示：

![profile_script_hover 图像](assets/profile_script_hover.png)

系统禁用配置文件脚本的典型原因包括：

* 引用了未定义的变量。
* 引用了无效值。 此错误一般是引用 URL 值和其他用户输入的数据但未经适当的验证所致。
* 使用了过多 JavaScript 指令。 [!DNL Target]具有每个脚本2,000条JavaScript指令的限制，但无法通过手动读取JavaScript来计算此限制。 例如，Rhino 将所有函数调用和“new”调用视为 100 条指令。 对任何函数的任何调用占用 100 条指令。 此外，任何输入数据（例如 URL 值）的大小可能会对指令计数产生影响。
* 未遵循[最佳实践](#best)部分中高亮显示的项目。

## 最佳实践 {#best}

以下准则有助于编写会正常失败的简化配置文件脚本，以便在不强制系统脚本停止的情况下处理脚本。 这些准则源自经证明有效运作的最佳做法，将与犀牛发展界的原则和建议一并适用。

### 编写简单脚本 {#write-simple}

* 将当前脚本值设置为用户脚本中的局部变量，并将故障转移设置为空字符串。
* 通过确保该局部变量不是空白字符串而验证它。
* 使用基于字符串的操作函数，而不使用正则表达式。
* 使用有限制的for循环而不是开放式for或while循环。
* 使轮廓脚本保持小规模且尽可能简洁。
* 避免使用正则表达式或仅使用简单的正则表达式。 即使简单的表达式也需要使用许多指令求值。
* 在正则表达式中，几乎从不需要以点星开头（例如：`/.*match/`、`/a|.*b/`）。 正则表达式搜索将从字符串中的任意位置开始（除非与 `^` 绑定），因此其已经假定包含点和星形符号。 如果此类正则表达式与足够长的输入数据相匹配（最少可达几百个字符），则脚本执行可能会中断。
* 避免出现递归。
* 如果轮廓脚本过于复杂，请考虑改为使用[响应令牌](/help/main/administrating-target/response-tokens.md)。

### 保持在限制之内 {#limits}

轮廓脚本可执行的指令数量有限。 清点指令数量并不明显，但将自动禁用超过2000条指令的脚本。

| 限制 | 数值 |
| --- | --- |
| 脚本中的字符 | 不超过1,300 |
| 脚本中的循环迭代 | 不超过50 |
| 每个脚本的JavaScript说明 | 不要超过2,000。 请参阅[Target禁用的配置文件脚本](#disabled)，了解指令的计数方式。 |
| JavaScript说明总数 | [!DNL Adobe]建议少于5,000个 |
| 活动配置文件脚本 | 不应超过300 |

不仅要注意脚本的性能，还要注意所有脚本的综合性能。 由于每个脚本随每个mbox调用执行，因此请仅运行所需数量的脚本。

### 测试和处理故障 {#test-failures}

* 在将配置文件脚本添加到[!DNL Target]之前，对其进行性能测试。 在每次执行 mbox 请求时执行所有轮廓脚本。 如果轮廓脚本无法正确执行，则执行 mbox 请求耗时更长，而这可能会影响流量和转化。
* 如果全部失败，则将脚本封装在try/catch中。

有关更多信息，请参阅JS Rhino引擎文档。

## 调试轮廓脚本 {#debug}

>[!NOTE]
>
>在轮廓脚本中使用 [!DNL console.log] 不会输出轮廓值，因为轮廓脚本在服务器端执行。

以下方法可用于调试轮廓脚本：

* **添加配置文件脚本作为响应令牌：**&#x200B;在[!DNL Target]中，单击&#x200B;**[!UICONTROL 管理]**，单击&#x200B;**[!UICONTROL 响应令牌]**，然后启用配置文件脚本以进行调试。

  每当加载上面有[!DNL Target]的网站页面时，[!DNL Target]的部分响应都将包含给定配置文件脚本的值，如下所示：

  ![debug_profile_script_1 图像](assets/debug_profile_script_1.png)

* **使用mboxTrace调试工具：**&#x200B;此方法需要授权令牌，该令牌可通过在&#x200B;**[!UICONTROL 调试工具]**&#x200B;部分中单击&#x200B;**[!UICONTROL Target]** > **[!UICONTROL 管理]** > **[!UICONTROL 实施]** > **[!UICONTROL 生成授权令牌]**&#x200B;生成。

  然后将这两个参数添加到“？”之后的页面URL中： `mboxTrace=window&authorization=YOURTOKEN`。

  添加这些参数比响应令牌能够提供更多的信息，因为它显示配置文件的执行前快照和执行后快照。 它还会显示所有可用的配置文件。

  ![debug_profile_script_2 图像](assets/debug_profile_script_2.png)

## 从数据层捕获数据 {#data-layer}

配置文件脚本无法直接读取页面，包括驻留在数据层中的页面，因为它们是在服务器端执行的。 数据必须通过mbox请求或将数据传入Target[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hans){target=_blank}的其他方法传入。 当数据进入 [!DNL Target] 之后，轮廓脚本可按照 mbox 参数或轮廓参数的形式读取数据。

## 脚本轮廓参数的 JavaScript 参考 {#javascript-reference}

需要具备基本的JavaScript知识才能有效地使用脚本配置文件参数。 本节可用作此功能的快速参考。

“脚本轮廓参数”位于 mbox/轮廓选项卡下。 可以编写返回任何JavaScript类型（字符串、整数、数组等）的JavaScript程序。

### 脚本轮廓参数示例 {#examples}

**名称：***user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

创建一个以毫秒为单位的“天数”变量。 如果 mbox 名称为 `orderThankyouPage`，请设置一个名为 `lastPurchaseTime` 的局部（不可见）用户轮廓属性以显示当前日期和时间的值。 其中读取上次购买时间的值，如果已定义，[!DNL Target] 还返回自上次购买时间以来过去的时间除以一天的毫秒数（得出自上次购买以来的天数）。

**名称：***user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

创建名为 `frequency` 的变量，并将其初始化为以前的值，如果没有以前的值，则初始化为 0。 如果 mbox 名称为 `orderThankyouPage`，则返回递增的值。

**名称：***user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

创建一个名为 `monetaryValue` 的变量，查找给定访客的当前值（如果没有前一个值，则设置为 0）。 如果 mbox 名称为 `orderThankyouPage`，则通过添加前一个值和传递给 mbox 的 `orderTotal` 参数值来返回新的货币值。

**名称：** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

创建名为 `adobeQA` 的变量以跟踪[活动 QA](/help/main/c-activities/c-activity-qa/activity-qa.md) 的用户。

### 对象和方法 {#objects}

脚本轮廓参数可引用以下对象和方法：

| 对象或方法 | 详细信息 |
| --- | --- |
| `page.url` | 当前 URL。 |
| `page.protocol` | 页面使用的协议（http 或 https）。 |
| `page.domain` | 当前的 URL 域（第一个斜杠之前的所有内容）。 例如，`http://www.acme.com/categories/men_jeans?color=blue&size=small` 中的 `www.acme.com`。 |
| `page.query` | 当前页面的查询字符串。 “?”之后的所有内容。 例如，`http://www.acme.com/categories/mens_jeans?color=blue&size=small` 中的 `blue&size=small`。 |
| `page.param('<par_name>')` | `<par_name>` 表示的参数的值。 例如，对于URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`，`page.param('hl')`返回“en”。 |
| `page.referrer` | 与上述相同的一组操作适用于反向链接和登陆（例如，referrer.url是反向链接的URL地址）。 |
| `landing.url`, `landing.protocol`, `landing.query`, 和 `landing.param` | 类似于此类页面，但登陆页面除外。<P>要使登陆页面 URL 按预期工作，请设置 `context` > `browser` > `host`。 |
| `mbox.name` | 活动 mbox 的名称。 |
| `mbox.param('<par_name>')` | 活动 mbox 中给定名称的 mbox 参数。 |
| `profile.get('<par_name>')` | 客户端创建的用户轮廓参数，名称为 `<par_name>`。 例如，如果用户设置了名为“gender”的配置文件参数，则可以使用“profile.gender”提取该值。 返回为当前访客设置的“`profile.<par_name>`”值；如果尚未设置任何值，则返回 null。 请注意，`profile.get(<par_name>)` 被认定为函数调用。 |
| `user.get('<par_name>')` | 返回为当前访客设置的“`user.<par_name>`”值；如果尚未设置任何值，则返回 null。 |
| `user.categoryAffinity` | 返回最佳类别的名称。 |
| `user.categoryAffinities` | 返回具有最佳类别的数组。 |
| `user.isFirstSession` | 如果这是访客的第一个会话，则返回true。 |
| `user.browser` | 返回 HTTP 标头中的用户代理。 例如，表达式目标只能针对Safari用户： `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### 常用运算符 {#operators}

所有标准的 JavaScript 运算符均已列出并可用。 JavaScript 运算符可用于字符串和数字（和其他数据类型）。 简要介绍：

| 运算符 | 描述 |
| --- | --- |
| `==` | 表示相等。 当两边的操作数相等时，为 true。 |
| `!=` | 表示不相等。 当两边的操作数不相等时，为 true。 |
| `<` | 表示左侧的变量小于右侧的变量。 如果变量相等，则得出的值为 false。 |
| `>` | 表示左侧的变量大于右侧的变量。 如果变量相等，则得出的值为 false。 |
| `<=` | 除了如果变量相等，则其所得的值为 true 之外，与 `<` 相同。 |
| `>=` | 除了如果变量相等，则其所得的值为 true 之外，与 `>` 相同。 |
| `&&` | 从逻辑上讲，对于“AND”左侧和右侧的表达式，仅当两侧都为 true 时才为 true（否则为 false）。 |
| `\|\|` | 从逻辑上讲，对于“OR”左侧和右侧的表达式，仅当一侧为 true 时才为 true（否则为 false）。 |
| `//` | 检查源是否包含目标布尔值包含的所有元素（源数组，目标数组）。<br>`//` 从目标（对应于regexp）中提取子字符串并将它解码`Array/*String*/ decode(String encoding, String regexp, String target)`。<br>此功能还支持使用常量字符串值、分组(`condition1 \|\| condition2) && condition3`)和正则表达式(`/[^a-z]$/.test(landing.referring.url)`)。 |

## 培训视频 {#training-video}

+++ 轮廓脚本

以下视频包含有关使用和创建配置文件脚本的信息：

* 阐明配置文件脚本是什么
* 介绍配置文件脚本与配置文件参数的不同之处
* 创建简单的配置文件脚本
* 使用“可用令牌”菜单访问可用选项
* 启用和禁用配置文件脚本

>[!VIDEO](https://video.tv.adobe.com/v/3507915?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
