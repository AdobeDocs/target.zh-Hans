---
keywords: 自定义参数;Target 自定义参数;targetpageparams;定位 mbox 参数
description: 了解如何将自定义参数传递给[!DNL Adobe Target]以用于受众。
title: 我是否可以根据自定义参数定位访客？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# 自定义参数 {#custom-parameters}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何根据传递给[!DNL Adobe Target]的自定义参数创建受众，以及定位受众时需要考虑的事项。

>[!ENDSHADEBOX]

自定义参数是[!DNL Adobe Target]中的mbox参数。 传递到mbox或通过`targetPageParams`函数传递的任何mbox参数都会显示在&#x200B;**[!UICONTROL Custom]**&#x200B;类别中，以供在受众中使用。 有关详细信息，请参阅[将参数传递到全局mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=zh-Hans){target=_blank}。

创建基于mbox参数的自定义受众时，`mboxParameter`不再提示`mboxName`。 mbox 名称现在是可选的。 通过这项更改，可以使用多个mbox中的参数，或引用尚未在边缘上记录的参数。

## 基于自定义参数创建受众 {#create}

创建受众以根据mbox参数的值定位访客，而不管是哪个mbox传递了该参数。

1. 在[!DNL Target]界面中，单击&#x200B;**[!UICONTROL 受众]** > **[!UICONTROL 创建受众]**。

1. 命名受众并添加可选描述。

1. 将&#x200B;**[!UICONTROL 自定义]**&#x200B;拖放到受众生成器窗格中，然后通过以下方式之一选择所需的参数：

   * 从列表中Select参数名称，开始键入参数名称的前几个字符，或键入完整的参数名称。
   * 如果mbox名称是已知的，但参数名称未知，请使用&#x200B;**[!UICONTROL 筛选依据]**&#x200B;下拉列表来筛选传递所需参数的已知mbox。

   无论使用哪种选择方法，mbox和参数之间都没有任何链接。 受众在所有传递该参数的mbox中根据参数工作。 如果编辑了现有受众，则会显示筛选条件以及在创建期间提供的mbox名称。

   >[!NOTE]
   >
   >从&#x200B;**[!UICONTROL 筛选依据]**&#x200B;下拉列表中选择的mbox在创建活动时未保存。 此选项仅根据选定的mbox筛选参数。

1. 选取计算器：

   * 要比较值：包含（不区分大小写）、不包含（不区分大小写）、等于、不等于、大于、大于或等于、小于、小于或等于、开始于、结束于。
   * 检查参数或其值是否存在：参数存在，参数不存在，参数值存在，参数值不存在，参数或值不存在。

   ![自定义参数受众](assets/custom.png)

1. 在新行中输入每个值。

1. （可选）为受众设置其他规则。

1. 单击&#x200B;**[!UICONTROL 完成]**。

## 受众定义卡片 {#definition-card}

受众的[定义详细信息弹出卡](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780)显示&#x200B;**[!UICONTROL 规则]**&#x200B;部分中的参数名称。 没有对用于筛选的 mbox 的引用。

>[!NOTE]
>
>对于在[!DNL Target] 18.5.1版本（2018年5月22日）之前创建的自定义受众，mbox名称不会显示在受众的定义弹出卡片中。 再次保存自定义受众以在卡片中显示mbox名称。

## 注意事项 {#considerations}

* 针对特定 mbox 评估受众和活动。 例如，如果全局mbox传递了某个参数，但区域mbox没有，则针对该参数的活动或受众不符合区域mbox上的条件。
* 未对内部mbox参数（如mboxPC、mboxSession、mbox3rdPartyId、mboxMCSDID、mboxMCAVID、mboxMCGVID、mboxCount、mboxId和mboxVersion）评估定位。

## 培训视频 {#training-video}

+++ 创建受众

以下视频包含有关使用受众类别的信息：

* 创建受众
* 定义受众类别

>[!VIDEO](https://video.tv.adobe.com/v/3507778?captions=chi_hans)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
