---
keywords: 客户关系管理；客户记录服务；crs；crm；mbox3rdpartyid；客户属性；定位；csv；crm；adobe experience cloud人员
description: 了解如何使用客户关系管理(CRM)数据库中的企业客户数据在[!DNL Adobe Target]中进行内容定位。
title: 什么是客户属性以及如何使用它们？
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# 客户属性 {#customer-attributes}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何使用客户关系管理(CRM)数据库中的企业客户数据在[!DNL Adobe Target]中定位内容，以及如何解决最常见的问题。

>[!ENDSHADEBOX]

通过使用客户属性服务，客户关系管理(CRM)数据库中的企业客户数据可用于[!DNL Adobe Target]中的内容定位。

通过多个源收集并存储在CRM数据库中的企业客户数据可以在[!DNL Target]中使用，以便向客户战略性地交付最相关的内容，特别是旧客户。 受众和客户属性将数据收集和分析与测试和优化结合在一起，使数据和分析具有可操作性。

## 客户属性的工作方式 {#overview}

[客户属性](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=zh-Hans)服务是[!DNL Adobe Experience Cloud]的一部分，为企业提供了一个将其客户数据推送到[!DNL Experience Cloud]平台的工具。

载入到 [!DNL Experience Cloud] 的数据适用于所有 [!DNL Experience Cloud] 工作流。 [!DNL Target]使用此数据根据属性定位旧客户。 [!DNL Adobe Analytics]会使用这些属性，它们可用于分析和分段。

![crs示例](/help/main/c-target/c-visitor-profile/assets/crs.png)

## 开始之前 {#before-you-begin}

使用客户属性和[!DNL Target]时，请考虑以下信息。

### 先决条件和上传 {#prerequisites-uploads}

* 在使用&#x200B;**[!UICONTROL 客户属性]**&#x200B;服务之前，必须满足一些先决条件要求。 有关详细信息，请参阅[客户属性](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=zh-Hans#section_BD38693AFBF34926BA28E964963B4EA0)。
* 了解文件上传的限制，如[客户属性数据文件和源](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=cn)中所述。 作为最佳实践：

  * 上载单个大型文件（在指定的[限制内](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=cn)）。 单个大文件优先于多个较小文件。
  * 如果上载操作必须拆分为多个文件，请确保先完全处理批次中的每个文件，然后再在批次中提交下一个文件。

### 数据可用性 {#data-availability}

* [!DNL Adobe]不保证CRM数据库中100%的客户属性（访客配置文件）数据将加载到[!DNL Experience Cloud]，因此可用于在[!DNL Target]中定位。 在当前设计中，有可能不加载一小部分数据（最多占大批量生产的0.1%）。
* 从[!DNL Experience Cloud]导入到[!DNL Target]的客户属性数据的生命周期取决于访客配置文件的生命周期，默认情况下为14天。 有关详细信息，请参阅[访客配置文件生命周期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime)。

### 访客识别 {#visitor-identification}

* 如果`vst.*`参数是对访客进行标识的唯一参数，只要`authState`是UNAUTHENTICATED (0)，就不会获取现有的“已经过身份验证”的配置文件。 只有在`authState`更改为AUTHENTICATED (1)时，配置文件才会起作用。

  例如，如果使用`vst.myDataSource.id`参数识别访客（其中`myDataSource`是数据源别名），并且没有MCID或第三方ID，则使用参数`vst.myDataSource.authState=0`不会获取可能已通过“客户属性”导入而创建的配置文件。 如果获取经过身份验证的配置文件是必需的行为，则`vst.myDataSource.authState`的值必须为1 (AUTHENTICATED)。

* 以下字符不能在`mbox3rdPartyID`中发送：加号(+)和正斜线(/)。

## 在[!DNL Target]中使用CRM数据 {#use-crm-data}

通过将客户数据文件上载到[!DNL Customer Attributes]服务并订阅[!DNL Target]属性，在[!DNL Target]中使用CRM数据。

完成以下步骤以在 [!DNL Target] 中使用 CRM 数据，如下所示：

![crm工作流](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

有关完成以下每项任务的详细说明，请参阅[创建客户属性来源并上传数据文件](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=zh-Hans)。

1. 在[!DNL Experience Cloud]中，单击菜单图标（![菜单图标](/help/main/c-target/c-visitor-profile/assets/menu-icon.png)），然后单击&#x200B;**[!UICONTROL 客户属性]**。

   ![人员](/help/main/c-target/c-visitor-profile/assets/people.png)

1. 创建数据文件。

   将客户数据从CRM导出为CSV格式以创建.csv文件。 或者，也可以创建 zip 或 gzip 文件进行上传。 确保CSV文件的第一行是标题，并且所有行（客户数据）的条目数量相同。

   下图显示了一个示例企业客户数据文件：

   ![crs示例](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   下图显示了一个示例企业客户.csv文件：

   ![csv示例](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. 创建属性来源并上传数据文件。

   指定数据源的名称和说明以及别名ID。 别名ID是在`VisitorAPI.js`中的客户属性代码中使用的唯一ID。

   >[!IMPORTANT]
   >
   >数据源名称和属性名称不得包含句点。

   数据文件必须符合文件上传要求，并且不能超过100 MB。 如果文件过大，或者必须定期上传数据，则可以改为通过FTP上传文件。

   * **HTTPS：**&#x200B;拖放.csv数据文件或单击&#x200B;**[!UICONTROL 浏览]**&#x200B;从文件系统上传。
   * **FTP：**&#x200B;单击FTP链接以[通过FTP上传文件](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=zh-Hans)。 首先，提供Adobe提供的FTP服务器的密码。 指定密码，然后单击&#x200B;**[!UICONTROL 完成]**。

   然后将CSV、ZIP或GZIP文件传输到FTP服务器。 此文件传输成功后，请创建一个具有相同名称和`.fin`扩展名的文件。 将此空文件传输到服务器。 这表示传输结束，[!DNL Experience Cloud]开始处理数据文件。

1. 验证架构。

   通过验证过程，可以将显示名称和描述映射到已上传的属性（字符串、整数、数字等）。 将每个属性映射到其正确的数据类型、显示名称和描述。

   架构验证完成后，单击&#x200B;**[!UICONTROL 保存]**。 文件上传时间因其大小而异。

   ![验证架构](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. 配置订阅并激活属性来源。

   单击&#x200B;**[!UICONTROL 添加订阅]**，然后选择解决方案以订阅这些属性。 [配置订阅](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=zh-Hans)设置[!DNL Experience Cloud]和解决方案之间的数据流。 激活属性来源允许数据流动到订阅的解决方案。 已上传的客户记录与来自网站或应用程序的传入ID信号相匹配。 有关适用于此步骤的限制，请参阅[限制](#limits)。

### 限制 {#limits}

在上传数据文件和订阅属性时，请注意以下限制：

| 限制 | 数值 |
| --- | --- |
| 使用HTTP方法每次上载的最大文件大小 | 100 MB |
| 使用FTP方法每次上载的最大文件大小 | 4 GB |
| 允许订阅的属性数 | 5表示[!DNL Target Standard]，200表示[!DNL Target Premium] |

## 在[!DNL Target]中使用客户属性 {#use-in-target}

可以通过以下方式在[!DNL Target]中使用客户属性。

### 创建定位受众 {#targeting-audiences}

在[!DNL Target]中，创建受众时从&#x200B;**[!UICONTROL 访客配置文件]**&#x200B;区域选择一个客户属性。 列表中的所有客户属性都有前缀 &lt; data_source_name >。 可根据需要，将这些属性与其他数据属性结合使用以构建受众。

![Target 受众](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### 使用令牌创建配置文件脚本 {#profile-scripts}

可以在配置文件脚本中使用格式`crs.get('<Datasource Name>.<Attribute name>')`引用客户属性。

此轮廓脚本可直接在产品建议中使用以交付属于当前访客的属性。

### 在网站中使用mbox3rdPartyID {#mbox3rdpartyid}

要获得成功的实施，请将`mbox3rdPartyId`作为参数传递给`targetPageParams()`方法内的全局mbox。 `mbox3rdPartyId`的值应设置为CSV数据文件中存在的客户ID。

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### 使用Experience Cloud ID服务 {#experience-cloud-id}

如果使用Experience Cloud ID服务，则必须将客户ID和身份验证状态设置为在定位中使用客户属性。 有关详细信息，请参阅[客户ID和身份验证状态](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=zh-Hans)。

有关在[!DNL Target]中使用客户属性的更多信息，请参阅[创建和上传客户属性数据](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=zh-Hans)。

## 经常遇到的问题 {#issues}

使用客户属性和[!DNL Target]时，可能会遇到以下问题。

| 问题 | 详细信息 |
| --- | --- |
| 客户属性因配置文件过大而被删除 | 用户配置文件中的特定字段没有字符限制，但如果配置文件大于64 K，则会通过删除最旧的属性将其截断，直到配置文件再次低于64 K。 |
| 即使在几天之后，[!DNL Target]的受众库中仍未列出属性 | 这通常是管道连接问题。 要解决此问题，请要求客户属性团队重新发布信息源。 |
| 不能根据属性进行交付 | 该配置文件尚未在 Edge 上更新。 要解决此问题，请要求客户属性团队重新发布信息源。 |
| 实施问题 | 访客ID未正确传递（ID是在`mboxMCGVID`，而不是`setCustomerId`中传递），或者访客ID已正确传递，但AUTHENTICATION状态未设置为Authenticated，或者`mbox3rdPartyId`未正确传递。 |
| 未正确执行`mboxUpdate` | 未正确使用`mbox3rdPartyId`执行`mboxUpdate`。 |
| 客户属性未导入到[!DNL Target]中 | 如果在[!DNL Target]中找不到客户属性数据，请确保导入过程在最近&#x200B;*x*&#x200B;天内完成，其中&#x200B;*x*&#x200B;是[!DNL Target] [访客配置文件生命周期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)值（默认为14天）。 |

## 培训视频 {#training-video}

+++ 使用客户属性上传离线数据

此视频介绍如何将离线CRM、支持中心、销售点和其他营销数据导入[!DNL Customer Attributes]服务，并使用访客已知ID将其与访客关联。

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
