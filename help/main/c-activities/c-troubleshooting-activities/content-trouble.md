---
keywords: 调试 mbox;mbox 故障诊断;mbox 问题;闪烁;mboxDebug;mboxTrace;令牌;调试器;优先级;活动优先级;Adobe Experience Cloud 调试器;orderConfirmPage mbox;SiteCatalyst 购买 mbox;最畅销;最畅销商品
description: 如果页面未显示预期的内容，可查找建议以帮助解决问题。 了解如何在 Adobe Target 中调试内容投放。
title: 如何为内容投放排除故障？
feature: Activities
role: Developer, User
level: Intermediate, Experienced
exl-id: 887b7956-1d61-439a-8339-c150deb9a378
TQID: 'https://experienceleague.adobe.com/nkaoqcuoqMm67AnEjSg6dCnFDy-jvlwvD1a6YeXTkwk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1677'
ht-degree: 55%
---
# 内容交付故障诊断 {#content-trouble}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在页面未显示预期内容时在[!DNL Adobe Target]中调试内容投放。

>[!ENDSHADEBOX]

当页面不显示预期内容时，原因可能是活动代码错误、[!DNL Target]请求缺失或放置错误，或与另一个活动冲突。 请仔细检查您的活动或营销策划代码，因为拼写错误或其他错误可能会阻止显示预期的内容。 然后使用mboxTrace、mboxDebug或Adobe Experience Cloud调试器检查[!DNL Target]请求。

当您在页面上设置[!DNL Target]时，**mboxDebug**&#x200B;特别有用，以确保触发[!DNL Target]请求并设置Cookie。 但是，不会转到调试内容交付时有用的详细信息。 如果活动未显示在页面上或页面上显示了不需要的内容，请使用 mboxTrace 对页面进行细致的检查和调试。

## 调试工具 {#debugging-tools}

### 检索授权令牌 {#section_BED130298E794D1FA229DB7C3358BA54}

mboxTrace和mboxDebug可将营销活动数据和配置文件数据公开给外部各方，因此需要授权令牌。 可在 [!DNL Target] UI 中检索授权令牌。 令牌的有效时间为 6 个小时。

您必须具有以下用户权限之一才能生成身份验证令牌：

* 至少&#x200B;**[!UICONTROL 编辑者]**&#x200B;权限（或&#x200B;**[!UICONTROL 审批者]**）

  有关 [!DNL Target Standard] 客户的详细信息，请在“用户”**&#x200B;中参阅[指定角色和权限](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)。 有关 [!DNL Target Premium] 客户的详细信息，请参阅[配置企业权限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)。

* 工作区/产品配置文件级别的管理员角色

  工作区仅对 [!DNL Target Premium] 客户可用。 有关更多信息，请参阅[配置企业权限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)。

* [!DNL Adobe Target] 产品级别的管理员权限（系统管理员权限）

要检索授权令牌，请执行以下操作：

1. 访问&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 实现]**。
1. 在“调试器工具”部分中，单击&#x200B;**[!UICONTROL 生成新的身份验证令牌]**。

   ![生成新的身份验证令牌](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/debugger-auth-token.png)

1. 将生成的令牌作为一个参数添加到 URL 中，以启用任一高级调试工具。

   ![授权令牌](/help/main/c-implementing-target/c-considerations-before-you-implement-target/c-methods-to-get-data-into-target/assets/auth-token.png)

### mboxTrace {#section_256FCF7C14BB435BA2C68049EF0BA99E}

通过 mboxTrace，可接收附加到 [!DNL Target] 响应的跟踪信息。 跟踪信息反映 [!DNL Target] 调用的结果（例如，转化或展示）以及任何其他可能有助于确定为何发生此特定结果的数据，如在营销活动中从中作出选择的一组可用分支。 使用此信息可调试内容发送服务。

可用的参数如下：

| mboxTrace 选项 | 结果 |
|--- |--- |
| `?mboxTrace=console` | 作为对象打印到控制台日志中。<br>对于 at.js，不会像在 mbox.js 中一样弹出新的浏览器窗口或输出到控制台（现已弃用），而是需要检查网络请求，并在“预览”(Chrome) 或“响应”(Firefox) 下查看。 |
| `?mboxTrace=json` | 作为 JSON 文字字符串打印到控制台日志中 |
| `?mboxTrace=window` | 作为 JSON 字符串打印到弹出窗口中 |
| `?mboxTrace=disable` | 关闭跟踪会话模式 |

**示例 mboxTrace 调用**

`https://www.mysite.com/page.html?mboxTrace=window&authorization=f543abf-0111-4061-9619-d41d665c59a6`

输出显示有关您内容的详细信息。 mboxTrace会显示有关您的促销活动或活动和个人资料的详细信息。 它还提供执行前的配置文件快照，以及执行后的更改内容的快照。 同时，也显示为各个位置评估了哪些营销活动或活动。

某些信息包含匹配和不匹配的客户群和定位 ID：

* **SegmentId**：客户群的 ID，来自可重复使用的客户群库或为特定营销活动创建的匿名客户群库。
* **TargetId**：定位的 ID，来自定位表达式库或营销活动中任意客户群的匿名定位。
* **Unmatched**：在此调用中，请求不符合这些客户群或锁定的要求。
* **Matched**：请求符合指定客户群或锁定的要求。

**在推荐页面上使用 mboxTrace**：在具有推荐的页面上添加 mboxTrace 作为查询参数会将页面上的推荐设计替换为 mboxTrace 详细信息窗口，后者显示关于您的推荐的深入信息，包括：

* 返回的推荐与请求的推荐
* 使用的键值，以及该键值是否在生成推荐
* 标准生成的推荐与备用推荐
* 标准配置
* 应用的排除和包含
* 收集规则

您不需要在查询参数中包含`=console`、`=json`或`=window`。 完成mboxTrace详细信息后，添加`=disable`并按&#x200B;**[!UICONTROL Enter]**&#x200B;以返回正常显示模式。

您网站的正常功能和外观不受 mboxTrace 的影响。 访客可以看到您的常规推荐设计。

### mboxDebug {#mboxdebug}

要使用 mboxDebug，请将 mboxDebug 参数附加到您 URL 的末尾。 下表包含关于与 [!DNL Target] 响应相关的 URL 参数的信息。

请注意，某些mboxDebug参数无论是否进行身份验证均可用。

| URL 参数 | 用途 |
|--- |--- |
| `mboxDebug=1` | 调试器<br>将此参数添加到任何定义了 Target 请求的 URL 将打开一个弹出窗口，其中显示有用的调试详细信息。 Cookie 信息、PCid 和会话 ID 值都会写出，并且用户可看到所有 URL。 单击 Target 请求 URL 以显示对该 [!DNL Target] 要求的响应。 有关更多信息，请参阅 [mbox_debug.pdf](/help/main/assets/mbox_debug.pdf)。 |
| `mboxDisable=1` | 停用页面上的 mbox |
| `mboxOverride.browserIp=<Insert IP address>` | 测试地理定位<br>使用此 URL 参数测试地理定位。 键入IP地址作为此属性的值，[!DNL Target]地理定位将评估该IP地址，以与营销活动中设置的任何地理定位或分段相匹配。 |

>[!NOTE]
>
>确保 URL 片段位于查询字符串参数之后。 第一个 `#` 之后的任何内容均为片段标识符，并导致调试参数无法正常运行。

### Adobe Experience Cloud Debugger {#section_A2798ED3A431409690A4BE08A1BFCF17}

Adobe Experience Cloud Debugger可帮助您了解[!DNL Target]实施。 您可以查看库配置、验证自定义参数是否正确传递、打开控制台日志记录并禁用所有[!DNL Target]请求。 在Experience Cloud中进行身份验证后，您可以使用mboxTrace检查您的活动、受众资格以及访客资料。

有关详细信息，请参阅本页末尾的[培训视频](#training-videos)和使用Adobe Experience Cloud调试器[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/target-debugging-atjs.html){target=_blank}调试at.js。

## 常见问题 {#common-problems}

+++ 推荐中未显示最畅销商品

*`SiteCatalyst: purchase`*&#x200B;调用无法用于“购买”算法流量数据。 请改用 *`orderConfirmPage`* 调用。

+++

</br>

+++ 基于表单的活动与Target Classic活动发生冲突

用 [!DNL Target Standard/Premium] 创建的基于表单的活动可能与在 [!DNL Target Classic] UI 中创建的优先级相同并使用相同 [!DNL Target] 请求的活动发生冲突。 有关详细信息，请参阅[活动优先级](/help/main/c-activities/priority.md)。

+++

</br>

+++ 未设置[!DNL Target] Cookie

如果您的网站具有子域，例如[!DNL us.domain.com]，但您需要在[!DNL domain.com]（而不是[!DNL us.domain.com]）上设置[!DNL Target] Cookie，则必须覆盖`cookieDomain`设置。 有关更多信息，请参阅 [targetGlobalSettings()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetglobalsettings.html){target=_blank}。

+++

</br>

+++ 当某个元素也是Adobe Experience Manager个性化的一部分时，内容会闪烁或无法显示

如果DOM元素是Adobe Experience Manager (AEM)个性化定位和[!DNL Target]活动的一部分，则[!DNL Target]内容可能会闪烁或无法显示。

要解决这种情况，您可以在运行[!DNL Target]的页面上禁用AEM个性化。

+++

</br>

+++ 由于URL无效，重定向和远程选件无法交付

如果重定向产品建议或远程产品建议使用无效的 URL，则可能无法交付该产品建议。

* 对于重定向选件，[!DNL Target]响应可以包含`/* invalid redirect offer URL */`。
* 对于远程选件，[!DNL Target]响应可以包含`/* invalid remote offer URL */`。

您可以在浏览器中或使用mboxTrace检查[!DNL Target]响应。 有关有效 URL 的更多信息，请参阅 [https://tools.ietf.org/html/std66](https://tools.ietf.org/html/std66)。

+++

</br>

+++ 我的网站上未触发[!DNL Target]请求

如果您使用无效的doctype，at.js不会触发[!DNL Target]请求。 at.js 需要 HTML 5 doctype。

+++

## URL中包含查询字符串参数的活动 {#query-strings}

**[!UICONTROL 活动URL]**&#x200B;确定授予访客参加活动资格并向用户呈现活动体验的页面。 在活动创建期间出现提示时，键入完整的 URL 并不总是能确保在该网站页面上提供内容，尤其是当 URL 包含查询字符串参数时。

默认情况下，[!UICONTROL 可视化体验编辑器] (VEC)会打开[可视化体验编辑器设置](/help/main/administrating-target/visual-experience-composer-set-up.md)中指定的页面。 您也可以在活动创建期间指定不同页面。

要在VEC打开后显示其他页面，请单击&#x200B;**[!UICONTROL 配置齿轮图标]** >选择&#x200B;**[!UICONTROL 页面交付]** >然后在&#x200B;**[!UICONTROL 活动URL]**&#x200B;字段中指定所需URL。

![配置页面传递设置 UI](assets/configure-page-delivery.png)

当URL包含查询字符串参数时，页面可能不符合活动资格或显示个性化内容。 无论目标受众是谁，您都可以在基础URL之外包括模板规则，以定义查询参数。

以下选项可用于包括额外的模板规则：

* **选项1：**&#x200B;复制URL并使用“包含”选项将其保留在模板规则中

  +++ 查看模板规则设置

  此选项确保该 URL 符合活动的条件，但请注意，其上可能会附加极端情况，会影响您的报告数据，包含基础 URL 的 URL 会有额外的记录。

  在此场景中，URL 是 `https://shopping.mycart.com?type=Summers%20Offers` 而额外的模板规则“包含”相同的 URL，以 OR 分隔符分隔：

  ![在模板规则中复制 URL](assets/option1.png)

  +++

* **选项2：**&#x200B;限制URL“包含”只包含查询字符串的条件

  +++ 查看模板规则设置

  之前选项中讨论的极端情况适用于此选项，但这里的条件性设置仅限为查询字符串。

  在此场景中，URL 是 `https://shopping.mycart.com?type=Summers%20Offers` 而额外的模板规则仅“包含”查询字符串，以 OR 分隔符分隔：

  ![仅包含查询字符串的模板规则](assets/option2.png)

  +++

* **选项3：**&#x200B;不定向到完整URL，而是利用URL的特定部分

  +++ 查看模板规则设置

  在此方案中，URL是`https://shopping.mycart.com?type=Summers%20Offers`，额外的模板规则指定具有&#x200B;**[!UICONTROL type]** > **[!UICONTROL 的**&#x200B;[!UICONTROL &#x200B;查询&#x200B;]&#x200B;**是（区分大小写）]** > type=Summers%20Offers，以OR分隔符分隔：

  ![模板规则利用 URL 的特定部分](assets/option3.png)

  +++

## 在配置文件属性值中转义双引号 {#escape}

当您在[!DNL Target]配置文件属性中发送包含双引号的值时，必须对其进行双重转义，如下所示。

```
adobe.target.trackEvent({
    "mbox": "data-collection",
    "params":    {
        "profile.tagLine": "Escape \\\"Double Quotes\\\" like this."
    }
});
```

## 培训视频 {#training-videos}

以下视频包含有关本文中所讨论概念的详细信息。

### 添加扩展![Tutorial徽章](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33301?captions=chi_hans)

### 基本 Adobe Target 调试 ![课程徽章](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33302?captions=chi_hans)

### Mbox 跟踪 ![教程徽章](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/33303?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-troubleshooting-activities-content-trouble.md}}
