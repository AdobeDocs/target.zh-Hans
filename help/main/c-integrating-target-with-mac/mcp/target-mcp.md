---
solution: Target
product: target
title: Adobe Target MCP服务器概述
description: 了解Adobe Target MCP服务器是什么、它可以做什么，以及它如何将Target连接到AI助手。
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
source-wordcount: '1057'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP服务器 {#target-mcp}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解[!DNL Adobe Target] MCP服务器是什么、它可做什么，以及它如何将[!DNL Target]连接到AI助手。

>[!ENDSHADEBOX]

[!DNL Adobe Target] MCP集成允许AI助手直接访问A/B测试和个性化活动，以检查、分析和管理它们。 [!DNL Target]的试验数据和个性化数据可通过纯语言的工作流提供：审核试验组合、审查性能报表、探索受众和选件、创建活动和进行更新，而无需导航UI或编写API调用。

>[!AVAILABILITY]
>
>**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**&#x200B;当前支持[!DNL Adobe Target] MCP服务器。 未来版本中将增加对其他MCP兼容应用程序的支持。

## 什么是模型上下文协议？ {#mcp-overview}

营销和优化团队的日常工作越来越依赖基于聊天的应用程序和开发人员工具，例如Anthropic Claude、OpenAI ChatGPT、Cursor和Microsoft Copilot Studio。 这些应用程序支持&#x200B;**模型上下文协议(MCP)**，这是一个开放标准，允许应用程序以统一的方式向大型语言模型(LLM)公开后端工具。

[!DNL Adobe Target]提供了一个MCP服务器，使实验和个性化操作在任何与MCP兼容的应用程序中均可用。 [!DNL Adobe Target]作为决策和执行层，AI助手负责推理和解释。 然后，团队无需导航多个产品屏幕或针对[!DNL Adobe Target] REST API编写查询即可获得优化见解。

>[!IMPORTANT]
>
>模型上下文协议(MCP)是一种新兴的开源标准，可能会带来安全性或可靠性风险。 Adobe MCP服务器集成和相关文档按“原样”提供，不提供任何类型的担保。
>
>将MCP客户端或服务器连接到Adobe产品是客户选择的配置，客户负责评估任何MCP集成的安全性和适用性。 Adobe对于因错误配置、滥用MCP、第三方实施中的漏洞或通过支持MCP的工作流执行的意外操作而产生的问题，概不负责。
>
>为了降低风险，Adobe鼓励您在生产使用之前在沙盒环境中测试集成，并在确认或依赖集成之前，仔细审查和验证所有MCP启动的操作和响应。

## 主要功能 {#mcp-capabilities}

[!DNL Adobe Target] MCP服务器提供对活动、受众、选件和实施配置的读写访问权限。 该集成支持以下任务：

* **检查和审核实验**：无需浏览UI，即可获取任何活动的状态、性能、更改历史记录和QA预览链接。
* **分析结果**：检索A/B、XT、AP和自动定位活动的性能、收入和A4T报表。
* **浏览活动**：列出、检查和分析A/B和XT活动。
* **创建和更新活动**：创建A/B和体验定位活动，更新配置，管理流量拆分，添加或删除变体，以及控制活动状态（激活、暂停、停用）。
* **浏览和管理受众和选件**：列出、检查、创建和更新受众、HTML选件和JSON选件。
* **管理推荐**：列出、检查、创建和更新标准、收藏集、设计、促销和排除项，并搜索产品目录。 这需要[!DNL Target Premium]权利。
* **审核实施**：查看at.js设置、响应令牌和每个实体的修订历史记录。

[!DNL Adobe Target] MCP服务器公开了11个类别的62种工具，从活动创建和报告到受众管理、QA预览和推荐配置。 有关完整的参数引用，请参阅[MCP服务器工具引用](target-mcp-tools-reference.md)。

有关使用[!DNL Adobe Target] MCP服务器的任务示例，包括逐步提示演练，请参阅[用例和演练](target-mcp-use-cases.md)。

有关[!DNL Adobe Target] MCP服务器与AI助理的连接（包括先决条件、特定于客户端的配置以及疑难解答），请参阅[入门](target-mcp-get-started.md)。

## 常见问题解答 {#mcp-faq}

+++支持哪些MCP客户端？

[!DNL Adobe Target] MCP服务器当前可用于&#x200B;**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**。 未来版本中可能会添加对其他MCP兼容应用程序的支持。
+++

+++哪些[!DNL Adobe Target]对象可通过MCP使用？

MCP服务器授予对活动(A/B、XT、AP)、受众、选件、属性、mbox、响应令牌、at.js配置、A4T报表、实体的修订历史记录以及“推荐”配置（标准、收藏集、设计、促销、排除和目录搜索）的访问权限。 它的62种工具涵盖了读写操作。 推荐工具需要[!DNL Target Premium]权利，但在其他帐户中不可用。
+++

+++MCP服务器是否可以创建或修改活动？

是. MCP服务器支持写入操作，包括创建A/B活动和体验定位活动、更新活动配置、管理流量拆分、添加或删除变体，以及激活、暂停和停用活动。 写入操作需要“编辑者”角色或更高角色，激活和停用操作需要“审批者”角色。
+++

+++使用MCP服务器是否需要开发人员访问权限？

否. MCP服务器专为营销和技术人员而设计。 营销人员通过任何受支持的MCP客户端中的自然语言提示与其交互，开发人员可以在克劳德代码或光标等工具中使用它。
+++

+++[!DNL Adobe Target]数据是否发送到MCP客户端提供程序？

在提交提示时，MCP客户端可以将相关上下文（包括MCP服务器返回的[!DNL Adobe Target]数据）发送到其模型以进行处理。 在连接到生产数据之前，请查看MCP客户端提供商的隐私和数据处理策略。 Adobe的数据处理受[Adobe隐私政策](https://www.adobe.com/cn/privacy.html)和[数据保护条款](https://www.adobe.com/go/dpt-ww)管辖。
+++

+++写入操作能否对实时活动造成意外更改？

编写工具包括安全注释和确认关口，因此无需用户明确确认，任何状态更改操作都不会运行。 Adobe建议先在沙盒环境中测试集成，然后再在生产中使用写入工具，并且在确认集成之前仔细查看所有MCP启动的操作。
+++

+++[!DNL Adobe Target]中需要哪些权限？

**观察者**&#x200B;角色或更高版本授予对所有只读工具的访问权限。 写入工具（创建、更新）需要&#x200B;**编辑者**&#x200B;角色或更高版本。 状态更改工具（激活、停用）需要&#x200B;**审批者**&#x200B;角色。 如果对当前访问级别有疑问，请联系[!DNL Adobe Target]管理员。
+++

+++MCP服务器能否在多个Target组织或属性间工作？

MCP服务器将操作限制为与经过身份验证的Adobe IMS凭据关联的组织。 由于可以访问该组织内的多个属性，`list_target_properties`工具会列出这些属性，并且可以根据属性筛选以下请求。
+++

## 相关资源 {#mcp-related}

* [快速入门](target-mcp-get-started.md)
* [用例和演练](target-mcp-use-cases.md)
* [MCP服务器工具参考](target-mcp-tools-reference.md)
* [模型上下文协议文档](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理员API引用](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [光标文档](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
