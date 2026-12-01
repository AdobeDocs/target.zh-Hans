---
keywords: 优化；个性化；adobe journey optimizer；ajo；用例；方案；添加内容；隐藏内容；添加组件；隐藏组件
description: 了解如何使用[!DNL Adobe Journey Optimizer]在网页上添加或隐藏组件。
title: 在[!DNL Adobe Journey Optimizer]中添加或隐藏网页中的组件
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hans#beta newtab=true" tooltip="[!DNL Adobe Target]中有哪些Beta功能。"
feature: Integrations
role: User
level: Intermediate
hide: true
hidefromtoc: true
exl-id: 8c4fba88-908e-4742-ac4b-bdf7f4c882db
TQID: https://experienceleague.adobe.com/sTvR771HCE-lkk9Fg7wXkP2p2ORPYehO23d76hVCOZU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# 向网页添加或隐藏组件

此使用案例可帮助您解锁密钥，以便在[!DNL Adobe Journey Optimizer]中有效A/B测试内容更改。

此用例演示了如何使用[!DNL Journey Optimizer]而不是[!DNL Adobe Target]执行熟悉的任务，例如对[A/B测试活动](/help/main/c-activities/t-test-ab/test-ab.md)执行A/B测试。

此使用案例旨在演示如何使用[!DNL Adobe Target]执行熟悉的任务，使用[A/B测试活动](/help/main/c-activities/t-test-ab/test-ab.md)但使用[!DNL Journey Optimizer]执行A/B测试。

## 优势和价值

* **增强用户参与度**：使用强调相关信息（如促销活动）的优化页面设计吸引用户的注意力。
* **提高可发现性**：从战略上在Web或移动应用程序上放置新组件或内容，以简化操作并增强导航。
* **增加其他接触点**：有效地引导用户了解转化事件和目标以加快业务影响。

## 可能的情况

* 一家金融服务公司计划在其主页上添加一个新图块，以便快速访问贷款计算器，减少搜索时间，并增加贷款申请。

* 一家服装公司通过在网页上添加新的call-to-action按钮来提高转化率。

## 步骤

>[!NOTE]
>
>此部分中的说明突出显示更改图像以及使用用户档案属性个性化文本消息的必要步骤。 有关[!DNL Journey Optimizer] Web设计器中可用选项的详细信息，请参阅&#x200B;*Journey Optimizer文档*&#x200B;中的[使用Web设计器](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank}。
>
>页面底部的视频特别有用。

执行以下步骤以添加组件或隐藏网页上的组件：

1. 在[!DNL Adobe Journey Optimizer]中，单击左边栏中的&#x200B;**促销活动**&#x200B;以显示[!UICONTROL 促销活动]页面。

   ![突出显示了“营销活动”选项卡的Adobe Journey Optimizer登陆页面。](/help/main/c-integrating-target-with-mac/ajo/assets/ajo-landing-page.png)

1. 单击[!UICONTROL 营销活动]页面右上角的&#x200B;**[!UICONTROL 创建营销活动]**。

1. Select **[!UICONTROL 已计划 — 营销]**（默认），然后单击&#x200B;**创建**&#x200B;以显示[!UICONTROL 营销活动]详细信息页面。

   Adobe Journey Optimizer中的![促销活动详细信息页面](/help/main/c-integrating-target-with-mac/ajo/assets/campaign-details.png)

1. 在&#x200B;**[!UICONTROL 属性]**&#x200B;部分中，为营销活动提供描述性名称和可选描述。

1. （视情况而定）在&#x200B;**[!UICONTROL 受众]**&#x200B;部分中，单击&#x200B;**[!UICONTROL Select受众]**，然后选择所需的受众。

   对于此用例，您可以为[!UICONTROL 所有访客]（默认）激活营销活动。

1. 在&#x200B;**[!UICONTROL 操作]**&#x200B;部分中，从&#x200B;**[!UICONTROL 操作]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL Web]**，然后选择或创建新的Web配置。

   Web配置或渠道界面是由系统管理员定义的配置。 Web配置包含用于发送消息的所有技术参数，如标头参数、子域、移动应用程序等。

   有关详细信息，请参阅&#x200B;*Journey Optimizer文档*&#x200B;中的[设置渠道平面](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/configuration/channel-surfaces#set-up-channel-surfaces){target=_blank}。

1. 在&#x200B;**[!UICONTROL 操作]**&#x200B;部分中，单击&#x200B;**[!UICONTROL 编辑内容]**&#x200B;以在[!DNL Journey Optimizer] Web设计器中打开您的网站。

   ![LUMA网站上的瑜伽登陆页面](/help/main/c-integrating-target-with-mac/ajo/assets/luma-yoga-landing.png)

1. 要添加隐藏元素，请单击右边栏中的&#x200B;**[!UICONTROL 编辑网页]**。

1. 单击要隐藏的元素，然后单击右边栏中的[!UICONTROL 隐藏]按钮。

   右边栏显示您可以对选定元素执行的选项。 这些选项会因所选的元素而异。

   ![隐藏元素按钮](/help/main/c-integrating-target-with-mac/ajo/assets/hide-element.png)

1. 单击左上角的返回箭头可返回到Web设计器。

   ![后退箭头](/help/main/c-integrating-target-with-mac/ajo/assets/back-arrow.png)

1. 单击&#x200B;**[!UICONTROL 查看以激活]**，确保一切按预期显示，然后单击&#x200B;**激活**。

## 查看报告

单击[!UICONTROL 报表]按钮，然后单击所需的报告周期：

* [!UICONTROL 查看所有时间报表]
* [!UICONTROL 查看最近24小时的报告]

有关详细信息，请参阅&#x200B;*Journey Optimizer文档*&#x200B;中的[开始使用新的报表接口](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/channel-report/report-gs-cja){target=_blank}。

>[!MORELIKETHIS]
>
>在&#x200B;*Journey Optimizer文档中[使用Web设计器](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank}*
>[在&#x200B;*Journey Optimizer教程*&#x200B;中创建营销活动](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer-learn/tutorials/create-campaigns/create-a-campaign){target=_blank}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-add-hide-content-using-ajo.md}}
