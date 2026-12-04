---
keywords: Target;报表;报表设置;预设;Target 预设;量度;受众;日期范围;设置;下载;表格视图;图形视图;平均提升度;提升度;提升度范围;置信区间;置信度;位置贡献;运行平均值;计数方法
description: 了解如何在Adobe Target中配置报表设置，包括量度、受众、日期范围等。
title: 如何配置报表设置？
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 14%
---
# 开始使用报告设置 {#report-settings}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何保存报表预设，选择报表的量度、受众和日期范围，并使用设置、表格视图和图形视图选项。

>[!ENDSHADEBOX]

报表设置确定[!DNL Adobe Target]中报表中显示的元素，如量度、受众、日期范围、计数方法和视图。 可将报表设置另存为预设以供将来使用。

要显示报表，请执行以下操作：

1. 单击“**[!UICONTROL 活动]**”，然后在列表中单击所需的活动。

1. 单击&#x200B;**[!UICONTROL 报表]**&#x200B;选项卡。

   ![报表 UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target 预设 {#section_51F67341465045BEB4F1A2FB638A8EB1}

在根据需要配置单个活动的报表（量度、日期范围、受众、高级设置等）之后，最多可以保存10个不同的活动预设。 所有[!DNL Target]用户都可以显示、编辑和删除预设，而不管这些预设是由谁创建的。

您还可以将配置另存为默认（收藏夹）预设。 这是您查看该活动的报表时显示的视图。

### 创建和管理预设

1. 根据需要配置活动报表。

   以下各节介绍了可用的设置。

1. 在&#x200B;**[!UICONTROL Target预设]**&#x200B;旁边，单击&#x200B;**[!UICONTROL 更多选项]** （![更多选项图标](/help/main/assets/icons/MoreSmallListVert.svg) ）图标> **[!UICONTROL 另存为新预设]**。

   此时将显示&#x200B;**[!UICONTROL 创建预设]**&#x200B;对话框。

   ![“新建预设”对话框](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. 添加&#x200B;**[!UICONTROL 预设名称]**&#x200B;并查看&#x200B;**[!UICONTROL 筛选器]**&#x200B;部分中的信息以确保根据需要配置报表。

1. （视情况而定）若要将此预设设置为默认报表视图，请将&#x200B;**[!UICONTROL 设置为默认预设]**&#x200B;切换开关滑动到“开”位置。

1. 单击&#x200B;**[!UICONTROL 创建]**。

1. 要使用现有预设，请执行下列操作之一：

   * **Select预设：**&#x200B;从&#x200B;**[!UICONTROL Target预设]**&#x200B;下拉列表中Select所需的预设。
   * **编辑预设：** Select该预设，然后根据需要编辑报表的配置。 编辑配置并单击&#x200B;**[!UICONTROL 保存]**&#x200B;后，预设名称后面会显示一个星号(&#42;)，表示预设已更改。 若要根据更改创建新预设，请单击&#x200B;**[!UICONTROL 更多选项]** （![更多选项图标](/help/main/assets/icons/MoreSmallListVert.svg) ）图标> **[!UICONTROL 更新]**。

     ![“新建预设”对话框](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **删除预设：** Select该预设，单击&#x200B;**[!UICONTROL 更多选项]** （![更多选项图标](/help/main/assets/icons/MoreSmallListVert.svg) ）图标> **[!UICONTROL 删除]**，然后再次单击&#x200B;**[!UICONTROL 删除]**&#x200B;以确认。 无法恢复已删除的预设。

### 预设错误处理

报表中的警报和消息指示预设何时无效。 警报或消息会指示您选择其他受众、量度、主机组或体验以创建有效预设。

预设可能在以下情况下失效：

* 已删除活动中的某个报表受众，但预设定义中仍引用该报表受众。
* 一个或多个量度已删除，但在预设定义中引用。 例如，您可能删除了活动中的一个或多个量度，然后添加了新量度。
* 一个或多个主机组（环境）不存在，但在预设定义中引用。
* 一个或多个体验在创建预设后已被删除，但在预设定义中引用。
* 引用的实体仍然存在，但更新方式改变了预设定义的含义。 例如，假设您创建了一个名为“Chrome上的收入”的预设，之后更新了活动以测量&#x200B;**[!UICONTROL 转化]**&#x200B;量度而不是&#x200B;**[!UICONTROL 收入]**。 此更新将在语义上使预设定义无效。

## 报表工具栏 {#report-toolbar}

通过报表的工具栏，您可以选择报表显示的内容以及保存、刷新或下载报表的方式。

![报告工具栏](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | 字段 | 详细信息 |
|--- |--- |--- |
| 1 | **[!UICONTROL 预设]** | 从下拉列表中Select已保存的预设。 请参阅[创建和管理预设](#create-and-manage-presets)。 |
| 2 | **[!UICONTROL 更多选项]** （![更多选项图标](/help/main/assets/icons/MoreSmallListVert.svg) ） | 访问&#x200B;**[!UICONTROL 另存为新]**&#x200B;和&#x200B;**[!UICONTROL 删除]**&#x200B;选项。 |
| 3 | **[!UICONTROL 报表量度]** | Select要显示在图形和图表中的其他[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)或多个量度。 默认情况下，主要量度是您在创建活动时在成功量度设置中确定的量度。 如果更改设置并再次保存活动，则将更新报表的主要量度。 有关选择多个量度的详细信息，请参阅[在报表中查看多个量度](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics)。 |
| 4 | **[!UICONTROL 受众]** | 更改报表中显示的受众。 有关更多信息，请参阅[受众](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)。 |
| 5 | **[!UICONTROL 预设日期范围]** | 选择预设的日期范围。 查看[日期范围](#date-range)。 |
| 6 | **[!UICONTROL 开始日期]** | 显示报表当前日期范围的开始日期。 |
| 7 | **[!UICONTROL 结束日期]** | 显示报表当前日期范围的结束日期。 单击&#x200B;**[!UICONTROL 日历]** （![日历图标](/help/main/assets/icons/Calendar.svg) ）图标可选择新的&#x200B;**[!UICONTROL 开始]**&#x200B;和&#x200B;**[!UICONTROL 结束]**&#x200B;日期。 |
| 8 | **[!UICONTROL 报表设置]** （![报表设置图标](/help/main/assets/icons/Setting.svg) ） | 配置计数方法、控制、环境等。 查看[报告设置](#section_D99CE462107D45CABE0960F820E1E972)。 |
| 9 | **[!UICONTROL 下载]** （![下载图标](/help/main/assets/icons/Download.svg) ） | 以[!DNL .csv]格式下载报表数据，以便快速导入到Excel、Access或其他数据分析程序中。 有关更多信息，请参阅[将数据下载到 CSV 文件](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)。 |
| 10 | **[!UICONTROL 刷新]** （ ![刷新图标](/help/main/assets/icons/Refresh.svg) ） | 刷新报告的表和图形视图，而不刷新整个页面、其配置或日期范围。 |

### 日期范围 {#section_A410A768403C4E01891F95CB357E63ED}

您可以选择&#x200B;**[!UICONTROL 最近7天]**、**[!UICONTROL 最近15天]**&#x200B;或&#x200B;**[!UICONTROL 最近30天]**&#x200B;范围，或&#x200B;**[!UICONTROL 活动开始]**&#x200B;和&#x200B;**[!UICONTROL 活动开始 — 活动结束]**&#x200B;范围。 这些范围是滚动范围：如果活动的开始日期少于选定的天数，则日历将显示从开始日期开始的范围。 然后，当开始日期早于在活动持续时间增加时选择的天数时，范围会向前滚动。

报表具有以下日期限制：

| 报表 | 限制 |
|--- |--- |
| 所有报告 | 开始日期必须在最近两年内。 |
| 选件组报表 | 从今天起限制在99天。 |
| 每小时报告 | 限制为15天。 |

### 报表设置 {#section_D99CE462107D45CABE0960F820E1E972}

可用选项因所选活动类型而异。 要配置报表设置，请执行以下操作：

1. 单击&#x200B;**[!UICONTROL 报表设置]** （![报表设置图标](/help/main/assets/icons/Setting.svg) ）图标(**8**)。

1. 进行所需的更改，如以下选项中所述：

   +++ 计数方法

   Select所需的方法： **[!UICONTROL 访客]**、**[!UICONTROL 访问]**&#x200B;或&#x200B;**[!UICONTROL 活动展示次数]**。

   在图形模式下查看报表时，也可以为报表的图形选择计数方法。 为此，请单击&#x200B;**[!UICONTROL 我的主要目标]**&#x200B;下拉列表，然后选择计数方法。 方法与&#x200B;**[!UICONTROL 报告设置]**&#x200B;对话框中选择的方法相同。 **[!UICONTROL Automated Personalization]** (AP)活动不支持图形的计数方法。

   请注意以下注意事项：

   * 对于[**[!UICONTROL 自动定位&#x200B;]**&#x200B;活动](/help/main/c-activities/auto-target/auto-target-to-optimize.md)，没有选项可用来选择&#x200B;**[!UICONTROL &#x200B;访客&#x200B;]**&#x200B;作为计数方法。**[!UICONTROL &#x200B;自动定位&#x200B;]**&#x200B;是唯一不能由访客绘制的活动类型。
   * 对于使用[Analytics作为报表源(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)的活动，不能累计绘制访客、访问次数或展示次数。

   +++

   +++ 控件

   Select计算并比较提升度时要使用的控制体验。

   +++

   +++ 环境

   Select要用于报表的环境（主机组）。 有关更多信息，请参阅[主机](/help/main/administrating-target/hosts.md#hosts)。

   如果贵组织使用[Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=zh-Hans){target=_blank} (AEP)将指标数据发送到[!DNL Target]，则AEP数据流中的环境必须与[!DNL Target]报表设置中的环境匹配。

   +++

   +++ 排除极端值

   **[!UICONTROL 排除极端值]**&#x200B;切换开关仅适用于具有&#x200B;**[!UICONTROL 收入]**&#x200B;和&#x200B;**[!UICONTROL 参与度]**&#x200B;度量类型的活动。 有关更多信息，请参阅[排除超常订单](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)。

   +++

   +++ 重置报表数据

   单击&#x200B;**[!UICONTROL 重置报表数据]**&#x200B;可删除旧报表数据。 当前的访客将保留在活动中。 此选项仅对具有&#x200B;**[!UICONTROL 审批者]**&#x200B;权限的用户可用。

   >[!IMPORTANT]
   >
   >这是永久性操作，无法撤消。

   +++

   +++ 维度

   Select维度：“每位访客带来的收入(RPV)”、“订单率”、“平均订单值(AOV)”或“总销售额”。

   +++

1. 完成后单击&#x200B;**[!UICONTROL 保存]**。

## 查看选项

根据活动类型，您可以查看各种格式的报告。 Select所需的图标：

| 查看 | 详细信息 |
|--- |--- |
| **[!UICONTROL 表格视图]** （![表格视图图标](/help/main/assets/icons/Table.svg) ） | 将报表显示为表格。 |
| **[!UICONTROL 图形视图]** （![图形视图图标](/help/main/assets/icons/GraphTrend.svg) ） | 将报表显示为图形。 |
| **[!UICONTROL 自动化区段]** （![自动化区段图标](/help/main/assets/icons/AutomatedSegment.svg) ） | 显示[自动化区段报表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。 仅适用于&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动。 |
| **[!UICONTROL 重要属性]** （![重要属性图标](/help/main/assets/icons/ViewList.svg) ） | 显示[重要属性报表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 仅适用于&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自动定位]** (AT)活动。 |

## 表格视图选项

### 平均提升度、提升度范围和置信区间 {#section_0D87615B1D3344B3858BA494EEBC16FB}

报表包含多个数据点和可视化图表，用于显示与活动关联的提升度范围和置信度级别。 这些元素可帮助您更准确地确定入选者。 有关详细信息，请参阅[A/Bn测试中的统计计算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

请考虑以下事项：

* 仅当您在&#x200B;**[!UICONTROL 表视图]**&#x200B;中查看报告时，此功能才可用。
* 此功能不可用于使用 [Analytics 作为报表源 (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) 的活动。

### 位置贡献 {#section_5832F126AC114AE1ABFFF4D9B904393B}

单击[**[!UICONTROL 位置贡献]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （![位置贡献图标](/help/main/assets/icons/LocationContribution.svg) ）图标可将报表切换为按位置显示多变量测试(MVT)活动的贡献。

## 图形视图选项

仅当您在&#x200B;**[!UICONTROL 图形视图]**&#x200B;中查看报表时，以下选项才可用。

### 体验 {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select或取消选择图表左侧的体验，以在图表中显示或隐藏相应的体验。

### 运行平均值 {#section_59066693158C4433B87D07402C2BC6CD}

运行平均值反映了累积转化次数（从报表窗口开始日期到图形上显示的日期）除以累积访客数。

从下拉列表中Select所需的图形视图。 此下拉列表的名称会因所选视图而异，具体名称为以下内容之一：

* **[!UICONTROL 运行平均值]**
* **[!UICONTROL 正在运行平均提升]**
* **[!UICONTROL 每天]**
* **[!UICONTROL 每日提升]**

默认情况下，图形会按“**[!UICONTROL 每日]**”模式进行绘制。 要更改模式，请单击&#x200B;**[!UICONTROL 每日]**&#x200B;下拉列表，然后选择累积选项。 此下拉列表的名称会因所选的模式而异。

**[!UICONTROL 自动定位]**&#x200B;活动有四种模式：**[!UICONTROL 每日控制]**、**[!UICONTROL 每日目标]**、**[!UICONTROL 累积控制]**&#x200B;和&#x200B;**[!UICONTROL 累积目标]**。

### 绘制顺序

图形的默认绘制顺序取决于活动类型：

| 活动类型 | 顺序 |
|--- |--- |
| **[!UICONTROL A/B测试]**（包括&#x200B;**[!UICONTROL 自动分配]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**） | 体验创建的顺序（按降序排列）。 |
| **[!UICONTROL 体验定位]** (XT) | 活动中的体验顺序。 |
| **[!UICONTROL 多变量测试]** (MVT) | 按体验名称的字母顺序。 |
| **[!UICONTROL 推荐]** | 体验创建的顺序（按降序排列）。 |

### 具有超过16个体验的图形

如果活动中的体验少于 16 个，则会在图形中分别用不同的颜色绘制每个体验。

如果某个活动有超过16个体验，则前16个体验的彩色线条会显示在图表中（某些线条重叠，因此似乎只有不到16条线条）。 在给定的时间，只能显示 16 个体验的线条。 左侧&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中每个体验名称旁边的彩色圆点表示体验的绘图线以相应的颜色显示。

其余体验在&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中呈灰显状态，图形中未显示相应的绘图线。 如果您在&#x200B;**[!UICONTROL 体验]**&#x200B;窗格中向下滚动，则第17个到第26个体验的名称将显示为灰色，如下图所示：

如果将鼠标悬停在灰显的体验上，则图形中会暂时显示一条与该体验对应的新灰色绘图线。

要以彩色显示灰显体验的绘图线，请单击体验名称以取消选择以彩色显示的体验，然后单击其名称以选择所需的灰显体验。 例如，假设您要显示体验R的绘图线，但不想看到体验P的绘图线。单击体验P的名称将其取消选中，然后单击体验R的名称将其选中，如下所示：

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
