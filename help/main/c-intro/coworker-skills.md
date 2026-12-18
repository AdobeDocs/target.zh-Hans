---
keywords: Adobe Target；Co-worker；AI；技能；试验；推荐
title: Adobe Target的同事技能
description: 了解可用于Adobe Target的同事技能，包括活动发现、测试创建、分析、受众构成和建议疑难解答。
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Adobe Target的同事技能 {#coworker-skills}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解可用于Adobe Target的同事技能，包括探索活动和受众、创建和配置测试、分析性能、撰写受众和管理推荐的技能。

>[!ENDSHADEBOX]

同事技能可帮助Adobe Target从业人员使用自然语言探索其测试和个性化计划、创建和配置活动、分析结果以及解决交付问题。 在同事聊天中，描述任务，然后查看返回的建议、配置或分析，然后再执行操作。

[!DNL Adobe Target] MCP工具和协同工作将单独进行记录，并提供不同的功能：

* [目标MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)记录直接MCP服务器公开的各个工具，包括其支持的活动类型、参数、权限以及读取或写入范围。
* [Co-worker](https://experienceleague.adobe.com/zh-hans/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences)提供了一个单独的自然语言编排层，可以组合功能并应用其他工作流。

下表是对相关功能的高层次比较。

| 功能 | 目标MCP | Coworker |
|---|---|---|
| 列出正在运行的实验、受众、选件或最近更改的项目 | 是 | 是 |
| 创建 Automated Personalization 活动 | 否 | 否 |
| 创建Target观众 | 是 | 是 |
| 创建Target VEC活动、体验定位活动或A/B测试 | 是 | 是 |
| 创建Target“推荐”活动 | 是 | 是 |
| 在Target中创建HTML或JSON选件 | 是 | 是 |
| 查找以纯语言描述的页面元素，并在保存之前预览更改 | 否 | 是 |
| 在Target活动中使用AEM内容片段 | 否 | 是 |
| 推荐正在使用的功能以及下一步要测试的功能 | 无建议或一般建议 | 是 |

## Target插件 {#target-plugin}

**Target**&#x200B;插件下提供了以下技能。

| 技能 | 作用 | 示例提示 |
|---|---|---|
| **浏览目标实体** | 提供Target实体（包括活动、受众、选件和相关配置）的只读发现、检查和计数功能。 | “列出我的活跃活动。”<br>“当前正在运行多少活动？”<br>“显示此活动使用的受众和选件。” |
| **Target活动裁决** | 使用重要性计算和配置检查来确定活动是否已准备就绪、应等待更多数据、应停止还是需要修复。 | “我是否应该发送此测试？”<br>“此活动是否准备好停止？”<br>“当前活动配置是否有任何问题？” |
| **管理目标实体** | 创建和配置活动和选件，生成QA URL，以及创作或优化选件内容。 | 为主页创建A/B测试。“<br>”为回访访客体验创建选件。“<br>”为此活动生成QA URL。 |
| **Target可视化体验编辑器** | 通过预览之前和之后，创建和编辑可视化体验编辑器活动及其页面交付受众。 | “为主页创建VEC A/B测试。”<br>“编辑我的VEC活动中的主页标题。”<br>“为此VEC活动创建页面交付受众。” |
| **目标页面** | 读取网页，查找您描述的元素，并计划在预览前后进行更改，在保存之前获得您的批准。 | “`<URL>`上有什么内容？”<br>“查找主页CTA。”<br>“将主页CTA文本更改为Shop Summer。” |
| **设置Target活动** | 指南完成A/B、体验定位或可视化体验编辑器活动创建，包括先决条件、计划、QA和激活。 | “帮助我创建我的第一个测试。”<br>“在创建体验定位活动之前，我需要什么？”<br>“指导我完成计划、QA和激活此活动。” |
| **Target Intelligence** | 审核Target项目中的风险、冲突、配置错误、卫生问题和快速入门。 | “审核我的Target活动。”<br>“查找我的活动中的冲突或配置风险。”<br>“哪些快速入选可以改善我的Target项目的健康状况？” |
| **目标策略** | 分析历史Target数据以了解入选模式，并推荐未来的测试。 | “我接下来应该根据过去的结果测试什么？”<br>“在我表现最好的测试中出现了什么模式？”<br>“建议根据此活动的结果开展后续测试。” |
| **计算目标测试大小** | 规划A/B/n样本量、持续时间和可检测的转化和收入量度提升，并对多个比较进行Bonferroni校正。 | “我需要什么样本量？”<br>“为了检测到5%的提升，我应该运行此A/B测试多长时间？”<br>“对于此流量，可以测量哪些可检测到的提升？” |
| **目标Portfolio报表** | 提供只读、项目范围的性能汇总以及活动趋势和动因分析。 | “我的最佳和最差测试是什么？”<br>“显示我的活动的性能趋势。”<br>“哪些活动最近增长或失去动力？” |
| **撰写目标受众** | 根据自然语言描述或显式规则创建或编辑Target本地受众。 | “为回访移动访客创建受众。”<br>“编辑此受众以包含来自自然搜索的访客。”<br>“为查看定价页面的访客创建Target受众。” |
| **管理Target推荐** | 管理和使用Target Recommendations活动和配置。 | “创建推荐活动。”<br>“显示我的推荐活动和配置。”<br>“更新此推荐活动的设置。” |
| **诊断目标推荐** | 诊断“推荐”交付、配置、目录和馈送问题。 | “为什么没有显示我的推荐？”<br>“诊断此推荐活动的信息源和目录配置。”<br>“投放或配置问题是否会影响我的推荐？” |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
