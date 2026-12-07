---
keywords: 浏览器选项;类型;浏览器类型;浏览器语言;语言;版本;浏览器版本
description: 了解如何在[!DNL Adobe Target]中创建受众，以定位访问您的页面时使用特定浏览器或特定浏览器选项的用户。
title: 我是否可以根据浏览器类型定位访客？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL 浏览器] {#browser}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何根据受众使用的浏览器、其语言或版本来定位或排除受众中的访客，以及如何更新iPad和iPhone属性。

>[!ENDSHADEBOX]

受众生成器的[!UICONTROL 浏览器]类别针对访问页面时使用特定浏览器或特定浏览器选项的用户。 可以定位以下浏览器：

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

## 选择定位浏览器的方式 {#how-to-target}

定位浏览器的方法有两种。

### 预建受众 {#pre-built-audience}

使用预建受众来仅定位使用特定浏览器访问网站的访客。 例如，对于[!DNL Chrome]扩展，仅定位[!DNL Chrome]用户。

设置活动时，从下拉列表中选择浏览器。 此选项可将活动仅定位到使用指定浏览器的访客。

![定位Chrome用户](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### 自定义的浏览器受众规则 {#customized-rule}

自定义受众可定位多个浏览器，或为特定浏览器、浏览器版本或浏览器语言设置规则或排除项。 根据浏览器属性定位活动时，此功能可提供极大的灵活性。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 浏览器]**&#x200B;拖放到受众生成器窗格中。

   ![规则>浏览器](assets/target_browser.png)

1. 单击&#x200B;**[!UICONTROL Select]**，然后选择以下选项之一。 有关详细信息，请参阅[浏览器选项](#browser-options)。

   * **类型：**&#x200B;定位或排除特定浏览器。
   * **语言：**&#x200B;定位或排除设置为使用特定语言的特定浏览器。
   * **版本：**&#x200B;定位或排除特定浏览器版本。

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

以下示例显示了一个受众，其中包含版本91或92上的[!DNL Microsoft Edge]用户：

![定位Edge 91或92](assets/target_edge.png)

## 浏览器选项 {#browser-options}

根据活动参加者的浏览器类型、语言或版本定位或排除活动参加者。 多个选项之间使用 OR 进行连接。

| 选项 | 使用它可以 | 运算符 |
| --- | --- | --- |
| **[!UICONTROL 类型]** | 锁定或排除特定浏览器。 选择一种或多种浏览器。 | **[!UICONTROL 等于]**&#x200B;定位所选的浏览器。 **[!UICONTROL 不等于]**&#x200B;不包括选定的浏览器。 |
| **[!UICONTROL 语言]** | 锁定或排除设置为使用特定语言的特定浏览器。 选择一种或多种浏览器语言。 | **[!UICONTROL 等于]**&#x200B;以选定的浏览器语言为目标。 **[!UICONTROL 不等于]**&#x200B;不包括所选的浏览器语言。 |
| **[!UICONTROL 版本]** | 定位或排除特定浏览器版本。 | **[!UICONTROL 等于]**，**[!UICONTROL 不等于]**，**[!UICONTROL 大于]**，**[!UICONTROL 大于或等于]**，**[!UICONTROL 小于]**&#x200B;且&#x200B;**[!UICONTROL 小于或等于]** |

### 语言 {#language}

例如，如果某个选件仅以英语提供，则定位将语言设置为英语的浏览器。 或者，如果页面未启用双字节，则排除设置为东亚语言的浏览器。

在语言比位置更为重要的情况下，包含或排除浏览器语言与根据地域进行定位相比，前者可以实现更准确的访客定位。 例如，要提供以英语编写的文章，请定位英语国家/地区或设置为英语的浏览器。 不过，使用后者，您还可以将这篇文章提供给来自主要语言并不是英语的国家/地区、但却会讲英语的用户。

可以定位或排除以下浏览器语言：英语、法语、德语、日语、韩语、葡萄牙语、俄语、西班牙语和繁体中文。

### 版本 {#version}

例如，如果页面在[!DNL Internet Explorer]版本11或更早版本中无法正确显示，请创建排除这些版本的受众。 设置浏览器类型等于[!DNL Internet Explorer]的规则，并添加版本小于或等于11的第二个规则。

在文本字段中只能输入主要版本。 指定的版本包括该版本的任何次要版本。 例如，如果指定版本10，则还包括版本10.1上的访客。

### 使用[!DNL Target] UI创建的受众 {#ui}

以后可以使用以下设置：

* **对于浏览器匹配[!DNL Apple]**： **[!UICONTROL 移动设备]** > **[!UICONTROL 设备供应商]** **[!UICONTROL 匹配]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **对于与平板电脑匹配的浏览器**： **[!UICONTROL 移动设备]** > **[!UICONTROL 是平板电脑]** > **[!UICONTROL true]**

  ![移动设备为平板电脑](/help/main/r-release-notes/assets/is-tablet.png)

* **对于与iPad**&#x200B;匹配的浏览器： **[!UICONTROL 移动设备]** > **[!UICONTROL 设备营销名称]** **[!UICONTROL 匹配]** [!DNL iPad]，其中的And容器为&#x200B;**[!UICONTROL 移动设备]** > **[!UICONTROL 是平板电脑]**&#x200B;是[!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **对于与iPhone**&#x200B;匹配的浏览器： **[!UICONTROL 移动设备]** > **[!UICONTROL 设备营销名称]** **[!UICONTROL 匹配]** [!DNL iPhone]，其中的And容器为&#x200B;**[!UICONTROL 移动设备]** > **[!UICONTROL 是移动电话]**&#x200B;是[!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

例如，当条件被否定时，可以使用许多其他设置。 否定条件的示例包括：

* **对于浏览器与iPhone不匹配**： **[!UICONTROL 移动设备]** > **[!UICONTROL 设备供应商]** **[!UICONTROL 与具有带有**&#x200B;[!UICONTROL &#x200B;移动设备&#x200B;]&#x200B;**>**&#x200B;[!UICONTROL &#x200B;是移动电话&#x200B;]&#x200B;**的Or容器的]** **[!UICONTROL Apple]**&#x200B;不匹配&#x200B;**[!UICONTROL False]**

  ![不是手机](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **对于浏览器与iPad不匹配**： **[!UICONTROL 移动设备]** > **[!UICONTROL 设备供应商]** **[!UICONTROL 不匹配具有带有**&#x200B;[!UICONTROL &#x200B;移动设备&#x200B;]&#x200B;**>**&#x200B;[!UICONTROL &#x200B;是平板电脑&#x200B;]&#x200B;**的Or容器的]** **[!UICONTROL Apple]**&#x200B;为&#x200B;**[!UICONTROL false]**

  ![不是平板电脑](/help/main/r-release-notes/assets/tablet-false.png)

### 使用个人资料脚本创建的受众 {#profile-scripts}

如果在旧版[!DNL Target Classic]受众或配置文件脚本中使用`user.browserType`，请进行以下更改：

* **BrowserType是iPhone：**&#x200B;将`user.browserType=="iphone"`替换为`profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`。
* **BrowserType不是iPhone：**&#x200B;请将`user.browserType!="iphone"`替换为`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`。
* **BrowserType是iPad：**&#x200B;将`user.browserType=="ipad"`替换为`profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`。
* **BrowserType不是iPad：**&#x200B;请将`user.browserType!="ipad"`替换为`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
