---
keywords: 定位;网络;定位网络;ISP;域名;连接速度;定位 ISP;定位域名;定位连接速度
description: 了解如何在[!DNL Adobe Target]中基于网络详细信息创建受众。
title: 我可以根据网络选项定位访客吗？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 35%
---
# 网络 {#network}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在[!DNL Adobe Target]中根据网络详细信息（如ISP、域名和连接速度）创建受众。

>[!ENDSHADEBOX]

受众生成器的[!UICONTROL 网络]类别根据网络详细信息（如ISP、域名和连接速度）来定位访客。

## 根据网络详细信息创建受众 {#create}

创建受众以根据访客访问网站所使用的网络来包含或排除访客。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 网络]**&#x200B;拖放到受众生成器窗格中。

1. 单击&#x200B;**[!UICONTROL Select]**，然后选择以下选项之一。 有关详细信息，请参阅[网络选项](#network-options)。

   * **ISP：**&#x200B;为访客提供Internet访问的组织。
   * **域名：**&#x200B;访客IP地址的域名。
   * **连接速度：**&#x200B;访客的Internet连接类型。

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

下图显示了一个受众，它定位的是使用AT&amp;T且连接速度为&#x200B;**[!UICONTROL 移动设备]**&#x200B;的访客。

![锁定网络](assets/target_network.png)

## 网络选项 {#network-options}

### ISP {#isp}

ISP是指向订户提供Internet接入服务的组织，订户需按月或按年向该组织缴纳相应费用。 很多 ISP 还提供其他服务项目，例如 Web 托管或电子邮件服务。 “ISP”字段中填写的内容可以是一个商业 ISP（例如 Comcast 或 TimeWarner），也可以是其他实体（例如企业或教育机构）。

>[!NOTE]
>
>基于 ISP 进行定位时，请使用 ISP 名称，而不要使用通用名。 确保将规则构建为不区分大小写，或始终使用小写格式。

可以测试ISP和域名值。 [https://www.whoismyisp.org](https://www.whoismyisp.org)是用于定位的有用资源。 使用下表给出的示例IP地址，或输入其他IP地址。 然后使用`mboxOverride.browserIp=` URL参数来模拟该IP地址。

下面列举了美国常用的一些 ISP：

| 常用名 | ISP 名称 | 域名 | 示例 IP 地址 |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | IP 地址 |  |
| T-Mobile | T-Mobile USA, Inc. | IP 地址 | 208.54.86.0 |
| Verizon Wireless | Cellco合作伙伴DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### 域名 {#domain-name}

域名是访客IP地址的域名。 它不是与[!DNL Target]一起使用的网站的域名。 此域名与访客的IP地址相关，有时称为主机名。 它与ISP名称类似。 有时，主机名会引用公司在变更其 ISP 名称之前使用的旧名称，而不引用域名。

### 连接速度 {#connection-speed}

连接速度是访客连接到Internet的速度。 选项包括：宽带、电缆、拨号、移动设备、oc3、oc12、卫星、t1、t2、无线和xdsl。

此字段基于连接类型，而并非实际速度本身。 [!DNL Target] 无法确定各种连接方式的精确连接速度。 如果没有迹象显示存在其他连接类型，则使用宽带连接类型，因此无法选择特定类型。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
