---
keywords: faq;常见问题解答;analytics for target;a4T;报表;报告;查看报表;查看报告;计数方法;展示次数;访客;访问次数;默认量度;活动转化;未指定
description: 查找有关在使用Analytics for [!DNL Target] (A4T)时查看报表的常见问题解答。 A4T为[!DNL Target]活动启用Analytics报表。
title: 查看报表 - A4T 常见问题解答
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# 查看报表 - A4T 常见问题解答 {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解有关在使用[!DNL Analytics]作为[!DNL Target] (A4T)的报表源（包括[!DNL Analysis Workspace]、计数和归因、持久性和[!UICONTROL 自动定位]活动）时查看报表的常见问题解答。

>[!ENDSHADEBOX]

此页面回答了有关在使用[!DNL Adobe Analytics]作为[!DNL Adobe Target] (A4T)的报表源时查看报表的常见问题。

## Analysis Workspace和区段

+++ 在Analysis Workspace中查看目标活动数据

[!DNL Analysis Workspace]可用于分析[!DNL Target]活动和体验。 [Analytics for Target面板](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=zh-Hans)最多可显示三个成功量度的提升和置信度。 表格和可视化图表可用于进一步分析数据。

有关详细信息和示例，请打开由[!UICONTROL Adobe Experience League]提供的[Analytics &amp; Target： Analysis最佳实践教程](https://express.adobe.com/page/Lo3Spm4oBOvwF/)。

+++

+++ 在Analysis Workspace中应用区段

区段最常用于面板顶部的区段放置区域。 区段将应用于面板中的所有表格和可视化图表。 此技术对于查看测试如何影响一部分人最有用（例如，测试如何对英国人执行）。

区段也可以直接在自由格式表中分层。 要在A4T面板中保留提升度和置信度计算，区段必须覆盖整个表。 面板中当前不支持列级区段。

+++

+++ Analysis Workspace中使用的Attribution IQ模型

在[!DNL Analysis Workspace]中使用[!DNL Target]活动展示和转化时，“同一次接触”Attribution IQ模型是应用于量度的默认模型，以确保准确计数。 这种模式在99%的案例中效果很好。 但是，可以在Attribution IQ中覆盖此标准归因。

+++

+++ 将点击区段应用于Target活动时返回的不相关体验

发送到 [!DNL Target] 的 [!DNL Analytics] 变量具有 90 天的默认有效期。 如果需要，客户关怀团队可以调整此到期期限。 在此到期窗口内，当访客在网站中导航时，他们属于许多[!DNL Target]活动，这些活动都在维度中收集。

将区段应用于要存在于点击中的活动后，将返回属于该活动的所有体验，以及&#x200B;*加*&#x200B;任何其他在该点击中保留的体验。

+++

+++ 在Analysis Workspace中跟踪活动展示次数

应用同一联系归因模型时，活动展示次数在[!DNL Analysis Workspace]中精确计数。

1. 在[!DNL Target] UI中，单击&#x200B;**[!UICONTROL 在Analytics中查看]**。

1. 将&#x200B;**[!UICONTROL 活动展示次数]**&#x200B;列添加到[[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=zh-Hans){target=_blank}报表。

1. 在&#x200B;**[!UICONTROL 活动展示次数]**&#x200B;列上，单击&#x200B;**[!UICONTROL 齿轮]**&#x200B;图标。

1. 单击&#x200B;**[!UICONTROL 使用非默认归因模型]**。

1. Select **[!UICONTROL 同一联系模型]** > **[!UICONTROL 应用]**。

+++

## 计数和归因

+++ 标准化量度（计数方法）：访客数、访问次数或活动展示次数

有几个选项可用于在A4T报表中标准化量度。 此量度（也称为计数方法）将作为提升计算的分母。 此外，它也会在应用置信度计算之前影响数据汇总的方式。

* ***独特访客***&#x200B;在用户首次符合活动资格时递增一次。
* 用户（独特访客）进入活动后，即使后续访问中未查看该活动，每个会话的&#x200B;***访问次数***&#x200B;也会增加。
* 每次提供活动内容时，***活动展示次数***&#x200B;递增。 （由[!DNL Target]测量。）

当访客查看包含活动的页面时，系统会为该访客设置一个变量以包含该活动的名称。

请考虑以下事项：

* 当用户符合活动条件并从[!DNL Target]返回内容时，将触发上述量度。 这并不一定意味着用户查看了该产品建议。 如果活动体验未显示且用户未向下滚动页面，则表示该选件由[!DNL Target]提供，但用户未查看。
* **[!UICONTROL 活动展示次数]**（由[!DNL Target]测量）与&#x200B;**[!UICONTROL 实例]**（由[!DNL Analytics]测量）相等，除非同一活动的同一页面上有多个mbox调用。 这会导致“活动展示次数”被计入多次，而“实例”只被计入一次。

有关详细信息，请参阅&#x200B;*Analysis Workspace教程*&#x200B;中的[如何在Adobe Target中为自动定位活动设置A4T报告](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=zh-Hans)。

+++

+++ Analysis Workspace中的活动展示次数和活动转化率高于Reports &amp; Analytics中的水平

[!DNL Reports & Analytics]将同接触归因模型应用于“活动展示次数”和“活动转化次数”，而[!DNL Analysis Workspace]显示原始量度，由于[!DNL Target]维度的持久性，这些量度可能会虚增。

要计算[!DNL Analysis Workspace]中准确的&#x200B;**[!UICONTROL 活动展示次数]**&#x200B;和&#x200B;**[!UICONTROL 活动转化次数]**&#x200B;量度，请确保这两个量度都应用了&#x200B;**[!UICONTROL 同一接触]**&#x200B;归因模型。 可以通过单击列设置齿轮，启用&#x200B;**[!UICONTROL 非默认归因模型]**，然后选择&#x200B;**[!UICONTROL 同一联系]**&#x200B;来应用模型。 有关归因的详细信息，请参阅&#x200B;*Attribution IQ工具指南*&#x200B;中的[Analytics概述](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=zh-Hans)。

+++

+++ 在活动设置期间选择Analytics量度时，“活动转化”的含义

如果选择[!DNL Analytics]指标作为活动的转化指标，则“活动转化”为空。

+++

+++ Analytics和A4T中的不同独特访客数

当运行A/B测试(使用[Welch的t测试](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}（置信度量度）来选择测试的入选者时，其中一个假设是有固定的时间范围。 除非观察到固定的样本量，否则测试在统计上无效。

只有在查看的期间短于实际测试的时段时，**[!UICONTROL 独特访客]**&#x200B;量度在[!DNL Analytics]和[!DNL Target]中才会不同。 如果尚未达到样本量，则测试不可靠。 有关详细信息，请参阅[Evan Miller的网站](https://www.evanmiller.org/index.html)上的[如何不运行A/B测试](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)。

**[!UICONTROL 独特访客]**&#x200B;指标显示在指定时间段内接触过测试并访问过网站的人数。 这些人是测试的一部分，应该被计入。 要仅查看一周内曝光的人数，请创建一个具有活动印象的访客区段，并将其应用于报表。

[!DNL Target]变量的保留时间可以缩短为会话。 但是，对于转化事件不太可能在同一会话中发生的测试而言，这会产生问题。

+++

+++ 在Analytics中，同一访客被计入多个体验

出于以下原因，同一访客可在[!DNL Analytics]中的多个体验中计数：

* [!DNL Target]配置文件已过期，但[!DNL Analytics] Cookie仍然存在。 在此情况下，[!DNL Target]会重新评估用户，但[!DNL Analytics]会将该访客视为同一个人。
* 如果访客使用`mbox3rdPartyId`，则当匿名访客与第三方ID配置文件合并时，[!DNL Target]可能会将该访客带入不同的体验以与第三方ID匹配。 有关更多信息，请参阅 [mbox3rdPartyID 的实时轮廓同步](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732)。
* [!DNL Analytics]可能会以与[!DNL Target]不同的方式跟踪作为同一访客的不同设备，以跟踪这些设备： [!DNL Target]中的第三方ID设置与[!DNL Analytics]中的设置不同。

+++

## 未指定的数据和持久性

+++ Analytics报表中的“未指定”

在其他报表中，“未指定”表示数据不符合分类规则，但在A4T中，这不应发生。 如果显示“未指定”，则表示分类服务尚未运行。 活动数据通常需要24到72小时才能显示在报表中。 即使这些活动在此时间之前并未显示在报表中，但与这些活动关联的所有访客数据都会被捕获，并在分类完成时显示。

分类期过后，数据会在从网站收集大约一小时后显示在这些报表中。 报表中的所有量度、区段和值都来自设置活动时选择的报表包。

如果对活动进行了分类，并且报告中仍显示“未指定”行，请确保报告未使用非[!DNL Target]指标显示数据。 除非报表使用特定于[!DNL Target]的量度，否则该“未指定”行包含与[!DNL Target]无关的调用事件。 该行不包含任何与[!DNL Target]关联的信息（例如，访客数、访问次数或展示次数）。

+++

+++ 在停用活动后发送到Analytics的Target量度

发送到 [!DNL Target] 的 [!DNL Analytics] 变量具有 90 天的默认有效期。 如果需要，客户关怀团队可以调整此到期期限。 但是，这是针对所有活动的全局设置，不能仅针对一个案例进行调整。

[!DNL Target]变量可以在过期后发送到[!DNL Analytics]，因为过期时间为90天，但前提是该用户从未看到另一个启用A4T的[!DNL Target]活动。 如果用户在第 45 天返回网站并查看了另一个活动，则整个 A4T eVar 值会将其计数器重置为 90 天。 这意味着从第1天开始的第一次营销活动现在最多可以保留45 + 90 = 135天。 如果用户不断返回，则较旧活动的量度可能会显示在报表中。 当用户删除Cookie且不再返回网站时，该活动中的数字会下降，但仍可以看到。

这意味着在活动结束后90天内，对于在活动处于活动状态时成为活动一部分的访客，活动将继续获得页面查看次数、访问次数等。 但是，**[!UICONTROL 活动展示次数]**&#x200B;量度在活动结束后不应显示任何展示次数。

这是正常的预期行为。 A4T变量的功能与任何其他eVar类似：该值会与用户关联，直到它到达过期时段（90天）为止。 因此，如果某个活动仅在2周内处于活动状态，则该值在至少接下来的90天内仍与用户相关联。

作为最佳实践，请仅查看该活动所在时段的报表。 在[!DNL Analytics]中查看活动时，默认情况下会正确设置日期，因此，除非手动延长日期，否则从报表的角度来看，这应该不是问题。

例如，假设A4T变量在90天后过期，并且测试在1月1日至1月15日期间处于活动状态。

在 1 月 1 日，某个用户访问该网站，然后查看了活动 XYZ 一次，之后又查看了五个页面。 在接下来的两周内，该用户未返回该网站。 此用户的数据如下所示：

| 活动名称 | 实例（展示次数） | 页面查看次数 | 访问次数 | 独特访客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

用户在2月1日返回，又查看了5个页面，没有再遇到任何[!DNL Target]活动，并且原始活动不再处于活动状态。 即使该活动不再处于上线状态，它仍会通过 eVar 持久性跟踪该用户。 现在，数据如下所示：

| 活动名称 | 实例（展示次数） | 页面查看次数 | 访问次数 | 独特访客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

3 月 1 日，该用户又返回网站，查看了一个新活动 ABC。 另外，该用户也查看了五个页面。 活动XYZ仍通过持久性跟踪用户，然后该用户设置了ABC，因此报表中会显示两行项目：

| 活动名称 | 实例（展示次数） | 页面查看次数 | 访问次数 | 独特访客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

之后，该用户在 4 月 1 日再次返回网站，查看了另外 5 个页面，并进行了一次购买。 第一个eVar值的90天过期日期将在4月1日重置，这反映在报表中。 用户看到的所有[!DNL Target]活动都将获得转化的点数，但转化的总数将消除重复项：

| 活动名称 | 实例（展示次数） | 页面查看次数 | 访问次数 | 独特访客 | 订单数 |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| 合计 | 2 | 20 | 3 | 1 | 1 |

这两种体验在转换之前均被看到，因此它们都会获得订单的“点数”。 但是，系统中只发生了一个订单，总数反映了这一点。 对于[!DNL Target]报表，不会将[!DNL Target]活动与另一个活动进行比较，以查看哪个活动更成功，因此用户看到的所有活动获得点数并不重要。 比较单个活动中两个项目的结果。 用户不可能在同一活动中看到不同的体验，因此订单信用交叉污染并不重要。

有关详细信息，请参阅&#x200B;*Analytics管理员指南*&#x200B;中的[转化变量(eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=zh-Hans)。

+++

+++ 停用活动后的更多展示次数

A4T活动停用后的报表中的展示次数来源可以是QA模式流量。 [!DNL Target]通常不会记录已停用活动的事件，但[!DNL Analytics]无法知道展示来自QA模式。 从[!DNL Analytics]中检索[!DNL Target]活动报告时，它会显示这些展示次数。 这是正常的，因为客户需要一种使用QA模式检查A4T报表的方法，即使活动未处于活动状态。

+++

## 活动设置和报表包

+++ 目标量度无法访问高级设置

对于使用[!DNL Analytics]作为报表源(A4T)的活动，目标量度在每次展示&#x200B;**设置时使用**&#x200B;[!UICONTROL &#x200B;递增计数并保持用户处于活动中&#x200B;]&#x200B;**和**。 这些设置是&#x200B;*不可配置的*。

有关详细信息，请参阅[指标定义 — A4T常见问题解答](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)中的“目标指标无法访问高级设置”。

+++

+++ 虚拟报表包

虽然虚拟报表包未包含在&#x200B;**[!UICONTROL 报表包]**&#x200B;列表中，但与链接到[!DNL Analytics]中虚拟报表包的报表包共享的任何A4T数据都可以访问该数据。 请注意，任何从虚拟报表包创建的受众都不能共享回[!DNL Target]。

+++

+++ 在激活活动后更改流量分配百分比

在激活后更改活动中的流量分配百分比可能会导致[!DNL Analytics]中的报表不一致，因为此更改仅影响新访客。 回访访客将不受影响。

作为最佳实践，请停止现有活动，然后创建新活动，而不是在激活后更改百分比。 新活动的报表从新访客开始，而来自回访访客的数据不会导致报表不一致。

+++

## 自动锁定

+++ 在使用A4T的自动定位活动中，计算访问次数并分配转化点数

当访客符合A4T活动的条件、在其中查看内容或在A4T活动中转换时，[!DNL Target]将事件数据发送到[!DNL Analytics]。 此事件数据允许[!DNL Analytics]将页面上发生的转化事件和其他点击流事件归因于相关的[!DNL Target]活动和体验。

查看[!DNL Analytics]报表时，请记住以下几点：

* 通常，作为最佳实践，报告窗口应从活动的开始日期开始。
* 如果转换发生在报表窗口之外，则该转换在[!DNL Analytics]中不可见。
* 当处于[!UICONTROL 自动定位]活动的“目标”流量部分时，访客可能会在不同会话间看到不同的体验。 例如，访客的配置文件或上下文可能已更改，而[!DNL Target]的机器学习算法决定访客更可能在新体验上转化。 随着访客从体验移至体验，所看到的每个体验的访问计数都会增加。 这不同于常规A/B测试活动，在常规测试活动中，体验会在访问期间对访客产生粘性。
* 如果访客在多次访问中看到多个体验，则任何转化始终会归因于访客看到的最后一次体验。 如前所述，访客看到的每个体验的访问计数都会递增。 在[!DNL Adobe Analytics]报表的&#x200B;**[!UICONTROL 目标]**&#x200B;维度下查看体验时，这可能会人为降低每个体验的转化率。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
