---
keywords: 定位;A4T;地域;地域定位;地域定位的精准度;国家/地区;省/州;城市;邮政编码;DMA;移动设备运营商;城市代码;地区代码;国家/地区代码;大都市代码;轮廓脚本;地域定位轮廓脚本;地域定位移动设备
description: 了解如何在[!DNL Adobe Target]中创建受众，以根据用户的地理位置定位用户。
title: 我是否可以根据位置定位访客？
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# 地域 {#geo}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何根据用户的地理位置定位受众中的用户、地理定位的准确性如何，以及如何在个人资料脚本和令牌中使用地理信息。

>[!ENDSHADEBOX]

地理位置参数根据访客的地理位置定位活动和体验。 可根据访客的国家/地区、省/自治区/直辖市、城市、邮编/邮政编码、纬度、经度、DMA或移动设备运营商来包含或排除访客。 此数据基于访客的IP地址，随每个[!DNL Target]请求一起发送。 选择这些参数的方式与选择任何其他定位值的方式相同。

## 通过地域定位创建受众 {#create}

创建受众，以根据访客访问活动的位置来包含或排除访客。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 地域]**&#x200B;拖放到受众生成器窗格中。

1. 单击&#x200B;**[!UICONTROL 选择]**，然后选择以下选项之一：

   * **[!UICONTROL 国家/地区]**
   * **[!UICONTROL 状态]**
   * **[!UICONTROL 城市]**
   * **[!UICONTROL 邮政编码]**
   * **[!UICONTROL 经度]**
   * **[!UICONTROL 纬度]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL 移动运营商]**

1. 指定运算符和相应的值。

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

下图展示了一个受众，它定位的是从纬度大于44°且经度小于22°的纬度访问活动的用户。

![target_geo图像](assets/target_geo.png)

### 如何确定地理信息 {#geo-determined}

访客的地理信息是根据[!DNL Target]位置请求（mbox请求）的原始IP地址确定的。 IP 到地理位置的解析是在新会话的第一次调用时完成的。 这意味着如果访客的IP地址在会话期间发生更改，地理信息仍基于首次调用的IP地址。

对于&#x200B;**[!UICONTROL 移动设备运营商]**，[!DNL Target]使用IP地址注册数据（拥有IP地址块）通过[移动设备国家/地区代码(MCC)和移动设备网络代码(MNC)](https://www.mcc-mnc.com)来确定相应的移动设备运营商。

## 精准度 {#accuracy}

地域定位的准确性取决于几个因素：

* 与蜂窝网络相比，使用 WiFi 连接进行地域定位会更加精准。 使用基于蜂窝塔的网络连接进行地域定位可能没有使用有线或 WiFi 连接精准。
* 当访客使用手机网络数据连接时，地理查询的准确性可能会受位置、提供商与[DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester)的数据关系及其他因素的影响。
* 访客的IP地址可能会映射到访客ISP的位置，这可能与访客的实际位置不同。

使用[地理位置API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)可以解决一些移动设备地理位置问题。

下表显示了使用有线或 WiFi Internet 连接时根据 IP 获取的地理位置信息的精准度，此数据由 [DigitalEnvoy](https://www.digitalelement.com/solutions/) 提供。 国家一级的全球准确率超过99.9%，城市一级高达97%。 此精准度信息不适用于基于蜂窝塔的网络。

| 国家/地区 | 省/自治区/直辖市 | 城市 | 地区 |
|--- |--- |--- |--- |
| 美国 | 99.99% | 96% | 94% |
| 加拿大 | 99.99% | 96% | 94% |
| 欧洲 | 99.99% |  |  |
| 英国 | 99.99% |  | 87% |
| 德国 | 99.99% | 95% | 93% |
| 斯堪的纳维亚半岛 | 99% | 90% - 95% | 85% 左右 |
| 西班牙 | 99.99% | 大概 90% | 95% - 99% |
| 亚洲 | 99% | 95% 左右 | 90% - 95% |
| 日本 | 99.99% | 95% 左右 | 90% - 95% |
| 澳大利亚 | 99.99% | 94% | 91% |

## 在配置文件脚本和令牌中使用地理信息 {#profile-scripts-tokens}

地理信息可在配置文件脚本中使用，`profile.geolocation`值可直接用作选件、插件和其他位置中的令牌。

| 数值 | 配置文件脚本 | 令牌 |
| --- | --- | --- |
| 国家/地区 | `profile.geolocation.country` | `${profile.geolocation.country}` |
| 省/自治区/直辖市 | `profile.geolocation.state` | `${profile.geolocation.state}` |
| 城市 | `profile.geolocation.city` | `${profile.geolocation.city}` |
| 邮政编码 | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| 域名 | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP名称 | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| 连接速度 | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| 移动设备运营商 | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| 纬度 | | `${profile.geolocation.latitude}` |
| 经度 | | `${profile.geolocation.longitude}` |

例如，可以使用以下代码编写名为“来自北美”的目标表达式：

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## 地域定位常见问题解答 {#faq}

以下是关于地理定位的常见问题。

+++ 如何指定纬度和经度？

* 纬度和经度的值应该是一个以度为单位的数字值。
* 纬度和经度的值最多可以精确到五位小数。
* 纬度值应介于 -90 到 90 之间。
* 经度值应介于 -180 到 180 之间。

+++

+++ 使用移动设备时进行地域定位的效果如何？

大多数移动设备用户通过WiFi访问内容，这意味着[!DNL Target]基于IP的地理定位与桌面一样准确。 基于蜂窝塔的连接可能不太准确，因为访客的IP地址基于接收信号的塔设备。 使用[地理位置API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)可以解决一些移动设备地理位置问题。

+++

+++ 地域定位功能如何处理来自AOL的访客？

由于AOL代理其流量的方式，[!DNL Target]只能在国家/地区级别定位他们。 例如，针对法国的营销活动已成功定位法国的AOL用户。 但针对巴黎的营销活动未能成功针对巴黎的AOL用户。 要专门针对AOL用户，请将region字段设置为“aol”。 例如，可以通过指定两个定位条件来定位美国AOL用户：国家/地区完全匹配“美国”，地区完全匹配“aol”。

+++

+++ 地理定位提供了哪些位置粒度？

* 国家/地区 - 全球
* 州/省/地区 - 全球
* 市 - 全球
* 邮政编码 - 美国、德国、加拿大
* DMA/ITV (UK) - 美国、英国
* 移动设备运营商 - 全球

+++

+++ 如何模拟访客来自不同位置的方式测试活动？

* **at.js 1.*x***：使用`mboxOverride.browserIp` URL参数覆盖来自其他位置的IP地址。 例如，如果一家公司位于英国，但其全球营销活动要定位新西兰奥克兰的访客，则可使用以下形式的URL，假设`60.234.0.39`是奥克兰的一个IP地址：

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  在测试活动之前清除Cookie。

  >[!NOTE]
  >
  >仅at.js 1.*x*&#x200B;支持`mboxOverride.browserIp`。 at.js 2.*x*&#x200B;不支持此功能。

* **at.js 2.*x***：要使用at.js 2.*x*覆盖IP地址，请安装浏览器扩展/插件（例如Chrome或Firefox的X-Forwarded-For标头）。 此扩展传递页面请求中的x-forwarded-for标头。

+++

+++ 波多黎各和香港等地区如何定位到地域定位结构中？

系统将波多黎各、中国香港特别行政区和其他区域视为单独的“国家/地区”值。

+++

+++ 使用地理位置定位功能定位活动时，[!DNL Target]是否会捕获（和存储）信息（如邮政编码）？

否，[!DNL Target]仅在会话期间使用地理数据，然后丢弃该数据。

+++

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
