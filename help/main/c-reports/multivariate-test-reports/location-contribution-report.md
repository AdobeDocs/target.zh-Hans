---
keywords: MVT;多变量测试;位置贡献报表
description: 了解如何对Adobe [!DNL Target] [!UICONTROL 体验定位]活动使用位置贡献报表，以显示每个元素和每个选件的性能。
title: 如何为[!UICONTROL 多变量测试]活动使用[!UICONTROL 位置贡献]报表？
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL 位置贡献]报表(MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何阅读多变量测试的&#x200B;**[!UICONTROL 位置贡献]**&#x200B;报告，包括其元素表和选件表。

>[!ENDSHADEBOX]

**[!UICONTROL 位置贡献]**&#x200B;报表显示多变量测试(MVT)活动中的每个元素和每个选件的性能。 报表顶部显示了报表中使用的量度、开始和结束日期以及受众。 您可以对所有这些元素进行更改。

要显示报表，请单击活动&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡上的&#x200B;**[!UICONTROL 位置贡献]** （![位置贡献图标](/help/main/assets/icons/LocationContribution.svg) ）图标。 有关其他视图和报告，请参阅[显示报告](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。

## 注意事项

在使用&#x200B;**[!UICONTROL 位置贡献]**&#x200B;报表时，请记住以下信息：

* 只有使用[!DNL Analytics]作为报表源(A4T)时，受众和量度选取器才可用。
* 报表的数据是从[!DNL Target]后端获取的，即使活动配置为使用&#x200B;**[!UICONTROL Analytics作为报表源]** (A4T)也是如此。
* 即使在[!DNL Target]帐户级别定义了其他默认环境，也会为“生产”环境获取报表的数据。

## 报告表

**[!UICONTROL 位置贡献]**&#x200B;报表包含两个表。

### 元素表

第一个表显示了每个元素的相对影响力。 它会显示您在其中添加优惠的元素中哪些导致了最多转化。

![带有影响图和元素表的位置贡献报表](/help/main/c-reports/assets/locationcontributiontop.png)

### 选件表

第二个表提供了选件级别的报表。 它显示每个元素中每个选件的转化率、提升度和置信度。 此表可帮助您确定哪些选件最成功。 第二列显示优惠和一种标准化的选定量度的值（转化率、RPV、AOV、订单或参与量度）。

带有选件表的![位置贡献报表](/help/main/c-reports/assets/locationcontributionbottom.png)

## 培训视频：创建 MVT 测试

本视频演示了如何使用[!DNL Target]三步引导式工作流创建多变量测试。 从8:45开始描述&#x200B;**[!UICONTROL 位置贡献]**&#x200B;报表。

>[!VIDEO](https://video.tv.adobe.com/v/30337?captions=chi_hans)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
