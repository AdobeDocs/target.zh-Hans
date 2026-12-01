---
solution: Target
product: target
title: Adobe Target MCP服务器入门
description: 了解如何将Adobe Target MCP服务器连接到AI助手，包括先决条件、客户端配置和疑难解答。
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
source-wordcount: '771'
ht-degree: 0%
---
# 开始使用[!DNL Adobe Target] MCP服务器 {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将[!DNL Adobe Target] MCP服务器连接到AI助手、验证连接以及解决常见连接问题。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP服务器可用于&#x200B;**公共Beta**&#x200B;中的所有客户。 当前在&#x200B;**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**&#x200B;中支持它。

将[!DNL Adobe Target] MCP服务器连接到AI助手可使[!DNL Target]工具在该助手中可用，以便通过提示来检查和管理活动、受众和选件。

>[!IMPORTANT]
>
>模型上下文协议(MCP)是一种新兴的开源标准，可能会带来安全性或可靠性风险。 Adobe MCP服务器集成和相关文档按“原样”提供，不提供任何类型的担保。
>
>将MCP客户端或服务器连接到Adobe产品是客户选择的配置，客户负责评估任何MCP集成的安全性和适用性。 Adobe对于因错误配置、滥用MCP、第三方实施中的漏洞或通过支持MCP的工作流执行的意外操作而产生的问题，概不负责。
>
>为了降低风险，Adobe鼓励您在生产使用之前在沙盒环境中测试集成，并在确认或依赖集成之前，仔细审查和验证所有MCP启动的操作和响应。

## 先决条件 {#mcp-prerequisites}

在[!DNL Adobe Target] MCP服务器连接到MCP客户端之前，必须满足以下条件：

* Adobe Experience Platform组织的有效[!DNL Adobe Target]许可证（Adobe Experience Cloud订阅）。
* 支持MCP兼容的应用程序（当前为Claude Web 、 Claude Desktop 、 Claude Code 、 Cursor或ChatGPT ）。
* 在Adobe Admin Console中配置了[!DNL Adobe Target]权限。 所需的角色取决于要执行的操作：
  * **观察者**&#x200B;角色或更高版本：访问所有只读工具（检查、报告、审核）
  * **编辑者**&#x200B;角色或更高版本：访问读取工具和写入工具（创建、更新）
  * **审批者**&#x200B;角色：访问所有工具，包括激活和停用

## 连接[!DNL Adobe Target] MCP服务器 {#mcp-connect}

每个MCP客户端都使用相同的URL注册服务器，第一次使用工具即完成身份验证。

>[!NOTE]
>
>[!DNL Adobe Target] MCP服务器使用OAuth 2.0进行身份验证。 首次使用[!DNL Target] MCP工具时，浏览器将重定向到Adobe Experience Cloud以登录、选择组织并授予所请求的权限。 不需要静态凭据。

**从Claude Desktop或Claude Web连接：**

1. 打开MCP客户端的设置并添加MCP服务器。
1. 输入服务器URL： `https://targetmcp.adobe.io/mcp`
1. 出现提示时，使用Adobe Experience Cloud凭据完成Adobe IMS OAuth登录。
1. 验证后，所有工具均可用。 要验证连接，请尝试提示“列出所有活动的Target活动”。

**从克劳德代码连接：**

将以下内容添加到Claude代码的MCP配置中：

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

在首次使用时，在出现提示时完成OAuth浏览器流程。

**从游标连接：**

1. 打开&#x200B;**Cursor**&#x200B;并导航到&#x200B;**设置** > **MCP** > **添加新的全局MCP服务器**。
1. 添加以下配置：

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. 保存配置。 然后，[!DNL Target] MCP服务器出现在可用的MCP服务器中。

## 故障排除 {#mcp-troubleshooting}

+++OAuth流失败或重定向不正确

1. 完全注销Adobe Experience Cloud。
1. 清除adobe.com域的浏览器Cookie。
1. 重试身份验证流程。
1. 出现提示时，Select是正确的组织。
+++

+++出现来自错误组织的活动或数据

1. 完全注销Adobe Experience Cloud。
1. 在客户端设置中，断开并重新连接MCP服务器。
1. 在重新身份验证期间，Select会认真考虑正确的组织。
+++

+++工具返回错误消息

1. 验证用户是否具有操作所需的[!DNL Adobe Target]角色（请参阅[先决条件](#mcp-prerequisites)）。 只读工具需要Observer或更高版本，写入工具需要Editor或更高版本，激活和停用需要审批者。
1. 检查组织中是否存在引用的资源（活动、选件、受众）。
1. 确认活动ID和其他标识符正确无误。
+++

+++无法连接到MCP服务器

1. 验证互联网连接。
1. 检查在客户端配置中是否正确输入了MCP服务器URL。
1. 删除服务器，然后在MCP客户端设置中再次添加该服务器。
+++

## 安全性和权限 {#mcp-security}

[!DNL Adobe Target] MCP服务器只能访问Adobe用户帐户有权查看或修改的数据。 所有操作都遵循该用户的[!DNL Target]角色分配和工作区权限。

服务器请求以下OAuth作用域：

* `AdobeID`：基本Adobe标识
* `openid`： OpenID Connect身份验证
* `additional_info.projectedProductContext`：租户发现
* `read_organizations`：组织级别的操作
* `additional_info.roles`：基于角色的访问控制

OAuth令牌将在每个请求中根据Adobe IMS进行验证，并且不会由MCP服务器永久存储。 所有通信都使用HTTPS。

## 相关资源 {#mcp-get-started-related}

* [概述](target-mcp.md)
* [用例和演练](target-mcp-use-cases.md)
* [MCP服务器工具参考](target-mcp-tools-reference.md)
* [模型上下文协议文档](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理员API引用](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
