---
keywords: FAQ；常见问题解答；Analytics for Target；A4T；分类；分类导入程序；post-tnt-action；事件代码
description: 查找有关分类和使用[!UICONTROL Analytics for Target] (A4T)的问题的答案。
title: 分类 - A4T 常见问题解答
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# 分类 - A4T 常见问题解答 {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用[!DNL Target] (A4T)的[!DNL Analytics]分类将`post_tnt_action`值与活动名称匹配。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 分类导入器]**&#x200B;下载分类后，`post_tnt_action`值可与活动名称匹配。 本页说明了TNT字符串的格式以及如何进行说明。

## 下载分类

可以从管理工具[分类导入器](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=zh-Hans)下载A4T/TNT字符串的分类。 该变量在导出列表中称为“TNT”。 下载的数据包括活动、体验等的友好名称。

此查找文件对于接收[!DNL Adobe]的点击流数据馈送的客户非常有用。 该文件为 `post_tnt` 和 `post_tnt_action` 列提供了友好名称。

## TNT字符串格式 {#tnt-string-format}

TNT字符串的格式取决于活动类型。

| 活动类型 | 格式 |
|---|---|
| 标准&#x200B;**[!UICONTROL A/B测试]**&#x200B;和&#x200B;**[!UICONTROL 体验定位]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]** | `activityId:experienceId:targettype:algorithmId\|event` |

`targettype`和`algorithmId`值是&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL 自动定位]**&#x200B;活动使用的内部标识符。

`event`值是以下值之一：

| 事件 | 含义 |
|---|---|
| 0 | 体验入口。 |
| 1 | 体验访问。 |
| 2 | 活动展示。 |
| 3-32766 | [!DNL Analytics]成功量度ID。 |
| 32767 | 活动转换。 |
| -1或65535 | 将从活动或体验中删除用户。 这种情况经常在访客转化时发生。 访客已从体验中释放，现在可以有资格体验任何其他体验。 |

## 导入分类文件

可以使用[浏览器导入](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=zh-Hans)或[FTP导入](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=zh-Hans)，经常从UI导入分类文件。 也可以联系工程技术服务部门，以便在获取点击流数据馈送的同时获取该文件作为查询表。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
