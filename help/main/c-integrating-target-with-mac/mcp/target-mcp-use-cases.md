---
solution: Target
product: target
title: Adobe Target MCP服务器的用例和演练
description: 探索Adobe Target MCP服务器的常见用例和分步提示演练。
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 1%
---
# [!DNL Adobe Target] MCP服务器的用例和演练 {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解[!DNL Adobe Target] MCP服务器通过自然语言提示执行的任务，以及AI助手使用的示例提示和工具。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP服务器可用于&#x200B;**公共Beta**&#x200B;中的所有客户。 当前在&#x200B;**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**&#x200B;中支持它。

[!DNL Adobe Target] MCP服务器处理以自然语言提示表示的任务，从快速查找到多步骤分析和报告。

>[!IMPORTANT]
>
>模型上下文协议(MCP)是一种新兴的开源标准，可能会带来安全性或可靠性风险。 Adobe MCP服务器集成和相关文档按“原样”提供，不提供任何类型的担保。
>
>将MCP客户端或服务器连接到Adobe产品是客户选择的配置，客户负责评估任何MCP集成的安全性和适用性。 Adobe对于因错误配置、滥用MCP、第三方实施中的漏洞或通过支持MCP的工作流执行的意外操作而产生的问题，概不负责。
>
>为了降低风险，Adobe鼓励您在生产使用之前在沙盒环境中测试集成，并在确认或依赖集成之前，仔细审查和验证所有MCP启动的操作和响应。

## 用例 {#mcp-use-cases}

以下示例提示涵盖[!DNL Adobe Target] MCP服务器的主要任务：

| 目标 | 示例提示 |
|---|---|
| **试验状态审核** | “当前在主页上有哪些A/B测试处于活动状态？ 向我显示状态、流量分配，以及每个流量已运行的时长。” |
| **绩效审核** | “向我显示所有已达到统计意义的活动测试 — 哪些体验入选？” |
| **收入分析** | “获取活动AT4821的订单和收入报表，并总结哪个体验为每位访客带来了最大的收入。” |
| **A4T报告** | “提取A4T报告用于我的签出优化测试，并汇总Analytics端转化数据。” |
| **活动分析** | “了解我的‘夏季促销横幅’测试 — 性能是什么样的，是否存在任何异常？” |
| **受众管理** | “列出所有以移动用户为目标的受众，并向我显示他们关联的活动。” |
| **QA和预览** | “为活动12345生成QA预览URL，以便我可以在激活之前查看所有变体。” |
| **实施审核** | “配置的at.js版本以及当前活动的响应令牌是什么？” |
| **更改审核** | “向我显示过去30天内对活动98765所做的所有更改以及谁进行了更改。” |
| **创建A/B测试** | “使用两种体验创建名为‘主页主页主页主页图像测试’的A/B测试：‘控制’和‘变量’，以主页主页主页主页主页为mbox。” |
| **创建选件** | “创建一个名为‘夏季促销横幅’的HTML优惠，其中包含‘所有夏季商品20%折扣’的促销横幅。” |
| **构建受众** | “在CA创建一个名为‘来自加利福尼亚的移动访客’的受众，以移动用户为目标。” |
| **创建XT活动** | “创建一个名为‘地域Personalization’的体验定位活动，向来自不同地区的访客显示不同的主页横幅。” |
| **计划活动** | “更新活动12345的时间表，使其从6月1日开始，到6月30日结束。” |
| **激活或暂停** | “激活活动12345”或“暂停主页主页主页测试”。 |
| **更新流量拆分** | “将活动12345的流量分摊更改为控制占70%，变量A占30%。” |
| **添加变体** | “使用选件67890将名为‘假日主题’的新变体添加到A/B活12345。” |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## 用例演练 {#mcp-use-case-walkthroughs}

每次演练都会提示用户输入一项共同任务以及AI助手用来完成该任务的工具。

+++创建 A/B 测试

**提示：**
“使用两种体验创建名为‘主页主页主页主页主页图像测试’的A/B测试：‘控制’显示当前主页，而‘变量’显示新的夏季主题主页图像。 定位主页mbox。”

AI助手使用`create_ab_activity`工具创建具有所描述配置的活动。 该工具会返回新活动的ID以及对已创建体验的确认。

+++

+++检查活动的性能

**提示：**
“向我显示过去30天内我的‘签出流优化’活动的性能量度。”

AI助手根据活动类型使用`get_ab_performance_report`或`get_xt_performance_report`检索指定时间范围的转化率、访客计数和其他量度。

+++

+++管理优惠

**提示：**
“创建一个名为‘夏季促销横幅’的HTML优惠，该优惠的促销横幅上写着‘所有夏季商品20%的折扣’。”

AI助手使用`create_target_offer`工具创建具有指定HTML内容的选件，并返回带有新选件ID的确认。

+++

+++构建受众

**提示：**
“创建一个名为‘来自加利福尼亚的移动访客’的受众，该受众定位位于加利福尼亚的移动设备上的用户。”

AI助手将`create_target_audience`工具与从描述派生的定位规则一起使用。

+++

+++生成QA预览链接

**提示：**
“为活动12345生成预览URL，以便我测试每个体验。”

AI助手使用`preview_activity`工具生成绕过受众定位的可点击URL，以便可以在浏览器中直接查看每个体验。

+++

+++创建体验定位活动

**提示：**
“创建一个名为‘地域Personalization’的体验定位活动，向来自不同地区的访客显示不同的主页横幅。”

AI助手使用`create_xt_activity`构建活动，其中基于受众的体验映射将遵循所描述的区域。

+++

+++计划活动

**提示：**
“更新活动12345的时间表，从5月1日开始，到5月31日结束。”

AI助手使用`update_activity_schedule`工具将新的开始日期和结束日期应用于活动。

+++

## 相关资源 {#mcp-use-cases-related}

* [概述](target-mcp.md)
* [快速入门](target-mcp-get-started.md)
* [MCP服务器工具参考](target-mcp-tools-reference.md)
* [模型上下文协议文档](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理员API引用](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
