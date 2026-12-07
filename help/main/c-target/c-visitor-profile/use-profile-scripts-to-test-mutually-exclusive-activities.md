---
keywords: 配置文件脚本；配置文件脚本属性；互斥活动
description: 了解如何使用配置文件属性在Adobe [!DNL Target]中设置测试，该测试比较多个活动但不允许同一访客参与每个活动。
title: 我能否使用配置文件脚本测试互斥活动？
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 23%
---
# 使用轮廓脚本测试互斥活动 {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用[!DNL Adobe Target]中的配置文件属性来设置测试，以比较两个或多个活动，而不让同一访客参与每个活动。

>[!ENDSHADEBOX]

测试互斥活动可防止一个活动中的访客影响其他活动的测试结果。 当访客参与多个活动时，可能很难确定提升是因访客在一个活动中的体验而正还是负，或者多个活动之间的交互是否影响一个或多个活动的结果。

例如，可以测试电子商务系统的两个方面：将“添加到购物车”按钮变为红色而不是蓝色；新的结账流程可将步骤数从5个减少到2个。 如果两个活动具有相同的成功事件（已完成购买），则可能难以确定红色按钮是否改进了转化，或者这些相同的转化是否也由于改进的结账流程而有所增加。 通过将测试分为互斥活动，可以独立测试每个更改。

## 开始之前 {#before-you-begin}

在使用这些配置文件脚本时，请牢记以下信息：

* 配置文件脚本必须在活动启动之前运行，并且该脚本在活动期间必须保持不变。
* 此方法可减少活动中的流量，这可能需要活动运行更长时间。 在估计活动的持续时间时，请注意这一事实。

## 设置两个活动 {#two-activities}

设置两个分别看到不同访客组的活动，以便没有访客参与这两个活动。

1. 要将访客分类到各自看到不同活动的组中，请创建配置文件属性。 配置文件属性能够将一个访客分类到两个或多个群组的某一组中。 创建下面的脚本可设置名为“twogroups”的配置文件属性：

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   脚本的以下行决定了访客的组：

   | 线形图 | 作用 |
   | --- | --- |
   | `if (!user.get('twogroups'))` | 确定是否为当前访客设置了&#x200B;*twogroups*&#x200B;配置文件属性。 如果已设置属性，则无需执行其他操作。 |
   | `var ran_number=Math.floor(Math.random() *100)` | 声明了一个名为ran_number的新变量，将其值设置为介于0和1之间的随机小数，然后乘以100并进行四舍五入以创建100 (0-100)的范围。 此范围可用于指定查看活动的访客百分比。 |
   | `if (ran_number <= 49)` | 开始一个例程，确定访客属于哪个组。 如果返回 0-49，则将访客分配到 GroupA。 如果返回 50-100，则分配到 GroupB。 组决定了访客可查看的活动。 |

1. 创建配置文件属性后，通过要求用户配置文件参数`user.twogroups`与为GroupA指定的值匹配，设置第一个活动以定向所需群体。

   >[!NOTE]
   >
   >请尽早在页面上选择一个 mbox。 此代码可确定访客是否体验到该活动。 只要浏览器第一次遇到 mbox，就能利用该 mbox 设置此值。

1. 设置第二个活动，以便用户配置文件参数`user.twogroups`与为GroupB指定的值匹配。

## 设置三个或更多活动 {#three-or-more}

设置三个或更多互斥活动与设置两个类似，但必须更改配置文件属性JavaScript，为每个活动创建单独的组并确定谁可以查看每个活动。 随机数的生成方式不同，具体取决于是创建奇数组还是创建偶数组。

例如，要创建四个组，请使用下面的 JavaScript：

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

在此例中，用于创建随机数的数学方法与创建两个组的方法相同，该随机数用于将访客分配到某个组。 随机小数生成之后，向下取整创建一个整数。

### 使用奇数组 {#odd-groups}

如果创建了奇数组或100未平均分到的任何数字，则不要将小数点下舍入为整数。 不四舍五入小数点可指定非整数范围。 为此，请更改以下行：

| | 线形图 |
| --- | --- |
| 替换 | `var ran_number=Math.floor(Math.random()*100);` |
| 通过 | `var ran_number=Math.random()*100;` |

例如，若要将访客划分到三个相等的群组时，可使用如下代码：

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
