---
type: 事件
title: 那不勒斯事件
version_scope: 1.30+
sources:
  - path: raw/wiki_md/05_事件/那不勒斯事件.md
    lines: 1-707
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: NAP
en: Neapolitan_events
---

# 那不勒斯事件

这是  [[NAP_那不勒斯]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorNAP.txt。

## 趣味事件

### 贵族叛乱

> 事件 ID: `flavor_nap.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

1459-1464年和1485-1486年期间那不勒斯国王费兰特治下发生了两次贵族叛乱。叛乱受到法国篡位者的支持，因为费兰特国王推行的政策牺牲了贵族们的利益以加强王权。

---

#### 触发条件

- 是  [[NAP_那不勒斯]]
- 年份是1459或更晚
- 不是：
  - 年份是1495或更晚
- 不是：
  - 正统性至少为 90
- **不**是附属国
- 是男性
- **不**联合统治中被统治的一方
- 政体是 [[机制-君主制]]
- **未处于**摄政会议中
- 不是：
  - 国家 flag `naples_submits_to_the_pope` 已设置
- 不是：
  -
    ```
    dynasty="de Valois"
    ```
- 存在  [[FRA_法兰西]]
- [[FRA_法兰西]]:
  - **未处于**摄政会议中
  - **不**联合统治中被统治的一方

#### 平均发生时间

36 月

---

**我是那不勒斯之王！**

- 失去 **2** 稳定度
- 随机一个拥有的省份：
  - Noble rebels（2规模）的叛乱爆发
- [[FRA_法兰西]]:
  - 获得对 我国的观点修正**「安茹王朝的宣称权被否决了」**

**禅让予[FRA.Monarch.GetTitle][FRA.Monarch.GetName]！**

- [[FRA_法兰西]]:
  - 触发国家事件 **「[NAP.Monarch.GetTitle][NAP.Monarch.GetName]退位」**
  -
    ```
    create_union = NAP
    ```

### [NAP.Monarch.GetTitle][NAP.Monarch.GetName]退位

> 事件 ID: `flavor_nap.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

那不勒斯贵族已图谋逼宫[NAP.Monarch.GetTitle][NAP.Monarch.GetName]，强迫他退位。由于我们拥有王位宣称权，他们将那不勒斯王冠拱手奉上。

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**法兰西万岁！**

- 获得 **10** 威望

### 那不勒斯的文艺复兴

> 事件 ID: `flavor_nap.3`

这条信息可能已不适合当前版本，最后更新于1.30。

---

伟大的那不勒斯城成为意大利文艺复兴最重要的中心。像雅可波·桑纳扎罗、弗朗西斯科·劳拉那、安吉罗·皮里齐亚诺还有安托内罗·德·梅西这样的智者，引领了文化和学术的新时代。

---

#### 触发条件

- 至少满足之一：
  - 国家 flag `naples_renaissance_flag` 已设置
  - 全部：
    - 不是：
      -
        ```
        has_mission = emp_nap_renaissance_city
        ```
    - 至少满足之一：
      - 是  [[NAP_那不勒斯]]
      - 是  [[TTS_两西西里]]
    - 年份是1460或更晚
    - 不是：
      - 年份是1530或更晚
    - 稳定度至少为 **+3**
    - **未**处于战争中

#### 平均发生时间

4 月

---

**文化的时代！**

- 获得 **10** 威望
- 如果：
  - 仅限于：
    - 不是：
      -
        ```
        has_completed_all_reforms_trigger = yes
        ```
  - 获得 **15** 改革进度
- 获得国家修正 **「文艺复兴的文化」** 持续 18250 天，并给予以下效果：
  - **−1%** 威望衰退
  - **−10%** 顾问花费

**荣耀的时代！**

- 获得 **10** 正统性
- 如果：
  - 仅限于：
    - 不是：
      -
        ```
        has_completed_all_reforms_trigger = yes
        ```
  - 获得 **15** 改革进度
- 获得国家修正 **「文艺复兴的荣耀」** 持续 18250 天，并给予以下效果：
  - **−10%** 理念花费
  - **−20%** 减少厌战度花费

### 伟大的巴洛克之城

> 事件 ID: `flavor_nap.4`

这条信息可能已不适合当前版本，最后更新于1.30。

---

17世纪头几十年在那不勒斯历史上被称为黄金时代。城市逐渐变得现代化，并且是欧洲最大的城市之一。庄园、教堂、歌剧和剧院都难以置信地层出不穷。城市里到处都有艺术巨匠的身影，像卡拉瓦乔、罗莎、特勒肖、布鲁诺、维科、马里诺等等。

---

#### 触发条件

- 至少满足之一：
  - 是  [[NAP_那不勒斯]]
  - 是  [[TTS_两西西里]]
- 年份是1600或更晚
- 不是：
  - 年份是1650或更晚
- 稳定度至少为 **+3**
- **未**处于战争中
- 拥有核心省份那波利

#### 平均发生时间

4 月

---

**一城抵万城……**

- 省份那波利：
  - 获得 **3** 基础税收
  - 获得 **2** 基础人力

### 马萨涅洛起义

> 事件 ID: `flavor_nap.5`

这条信息可能已不适合当前版本，最后更新于1.30。

---

因无数那不勒斯的人民对〈Monarch.GetTitle〉〈Monarch.GetName〉的苛捐杂税、残酷暴政与荒淫无度的忍耐已达极限，他们在一位没有文化但是极富魅力的渔民马萨涅洛——他此前只是因躲避收税官的事迹而闻名——的带领下发起了起义。〈Monarch.GetTitle〉是如此的不受欢迎，以至于许多乡村也加入了起义的行列，起义军的人数已经足以产生压倒我们部队的威胁。

---

#### 触发条件

- 至少满足之一：
  - 是  [[NAP_那不勒斯]]
  - 是  [[TTS_两西西里]]
- 不是：
  - 正处于 地理大发现时代
- 不是：
  - 正处于 大革命时代
- **不**联合统治中被统治的一方
- 政体是 [[机制-君主制]]
- 不是：
  - 国家 flag `nap_republican_uprising_happened` 已设置
- 至少满足之一：
  - 不是：
    - 稳定度至少为 **+1**
  - 过度扩张至少为 10%
  - 厌战度至少为 **5**
  - 通货膨胀至少为 **5%**
  - 不是：
    - 正统性至少为 90
  - 拥有至少10笔贷款
- 拥有核心省份那波利
- 省份那波利：
  - 省份由 我国控制

#### 平均发生时间

15 年

---

#### 立即生效

- 潜在效果：
  - 随机一个拥有的省份：
    - 仅限于：
      - 不是：
        - 省份是那波利
    - 设置省份 flag `particularist_rebels`
  - 随机一个拥有的省份：
    - 仅限于：
      - 不是：
        - 省份是那波利
      - 不是：
        - 省份 flag `particularist_rebels` 已设置
    - 设置省份 flag `particularist_rebels`
  - 设置国家 flag `nap_masaniello_happened`

---

**铁腕粉碎那些农民！**

- 失去 **1** 稳定度
- 省份那波利：
  - Particularist rebels（2规模）的叛乱爆发 (由 Masaniello主导)
- 所有拥有的省份：
  - 仅限于：
    - 省份 flag `particularist_rebels` 已设置
  -
    ```
    particularist_rebels = 1
    ```

**收买他们的将领**

- 失去 **50** 金币
- 失去 **25** 正统性
- 失去 **25** 共和传统
- 获得 **2** 腐败度
- 省份那波利：
  -
    ```
    particularist_rebels = 1
    ```

### 那不勒斯的瘟疫

> 事件 ID: `flavor_nap.6`

这条信息可能已不适合当前版本，最后更新于1.30。

---

瘟疫爆发于1656年1月，当时一名从撒丁岛来的西班牙战士被送去安农齐亚医院。发现疫情的医生被政府拘禁以防走漏消息，但是瘟疫还是像野火一样蔓延开来。6个月之内那不勒斯城就已经死掉了一半的人口。

---

#### 触发条件

- 至少满足之一：
  - 是  [[NAP_那不勒斯]]
  - 是  [[TTS_两西西里]]
- 年份是1656或更晚
- 不是：
  - 年份是1660或更晚
- 拥有核心省份那波利

#### 平均发生时间

12 月

---

**这简直是一副地狱的景象**

- 省份那波利：
  - 获得省份修正 **「从瘟疫中恢复」** 持续 3650 天，并给予以下效果：
    - **−25%** 本地人力修正
    - **−3** 本地叛乱
    - **−25%** 本地税收修正
    - **−0.25** 本地商品产出

## 那不勒斯起义事件链

### 那不勒斯元老院与人民

> 事件 ID: `new_flavour_nap.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

民众对马萨涅洛起义的结果仍不满足。现在他们再一次揭竿而起，这一回他们要求共和国政府治下的自由。在夺取并控制城市之后，他们的领袖真纳罗·安内塞，一个有勇有谋的军火商，马萨涅洛成名背后的主脑，宣称成立了「那不勒斯王国中最尊贵的共和国」，共和国由那不勒斯元老院与人民统治，即 S.P.Q.N.。

贵族们分裂成忠于〈Monarch.GetTitle〉和支持新生共和国的两大派系。无论我们如何应对，动荡已然在所难免！

---

#### 触发条件

- 至少满足之一：
  - 是  [[NAP_那不勒斯]]
  - 是  [[TTS_两西西里]]
- 不是：
  - 正处于 地理大发现时代
- 不是：
  - 正处于 大革命时代
- 政体是 [[机制-君主制]]
- **不**联合统治中被统治的一方
- 国家 flag `nap_masaniello_happened` 已设置
- 不是：
  - 国家 flag `nap_republican_uprising_happened` 已设置
- 不是：
  - 国家当前至少存在1队叛军
- 不是：
  - 任意拥有的省份：
    - 不是：
      - 省份由 我国控制
- 拥有核心省份那波利

#### 平均发生时间

6 月

---

#### 立即生效

- 潜在效果：
  - 设置国家 flag `nap_republican_uprising_happened`

---

**我们必须消灭这些叛军！**

- 省份那波利：
  - （3规模）的叛乱爆发 (由 Gennaro Annese主导)并占领省份

**最尊贵的共和国万岁！**

-
  ```
  change_government_to_republic = yes
  ```
- 实行政府改革「意大利执政团」
- 获得 **5** 共和传统
- 所有相邻国家：
  - 仅限于：
    - **不**是附属国
    - 政体是 [[机制-君主制]]
    - 宗教是 天主教
  - 获得对 我国的观点修正**「反对那不勒斯共和国。」**
  - 如果：
    - 仅限于：
      - 政体是 [[机制-君主制]]
      - 不是：
        - 有政府改革：elective_monarchy
    - 获得对我国的宣战理由 政体战争 120 个月

### 那不勒斯元老院与人民

> 事件 ID: `new_flavour_nap.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

由于受够了〈Monarch.GetTitle〉〈Monarch.GetName〉严苛的税收政策以及[overlord_country.GetAdjective]总督的强取豪夺，那不勒斯的民众奋起反抗，寻求共和国政府治下的自由。这场起义由马萨涅洛以及真纳罗·安内塞领导，前者是一个富有魅力的渔夫，早前只是因为他逃税的行为而闻名；后者则是一名军火商，并且是马萨涅洛成名背后的主脑。他们夺取并控制了城市，宣称成立了「那不勒斯王国中最尊贵的共和国」。共和国由那不勒斯元老院与人民统治，即 S.P.Q.N.。

城市中不满的贵族们联合起来支持新生的共和国，而那些与[rival_of_overlord.GetUsableName]有联系的贵族们则组成了一个代表团以寻求[rival_of_overlord.GetRulerAdjAndTitle]对他们事业的支持。

---

#### 触发条件

- 至少满足之一：
  - 是  [[NAP_那不勒斯]]
  - 是  [[TTS_两西西里]]
- 不是：
  - 正处于 地理大发现时代
- 不是：
  - 正处于 大革命时代
- 政体是 [[机制-君主制]]
- 联合统治中被统治的一方
- 不是：
  - 国家 flag `nap_republican_uprising_happened` 已设置
- 不是：
  - 国家当前至少存在1队叛军
- 不是：
  - 任意拥有的省份：
    - 不是：
      - 省份由 我国控制
- 宗主国：
  - 任意宿敌：
    - 宗教属于基督教组
- 拥有核心省份那波利

#### 平均发生时间

15 年

---

#### 立即生效

- 潜在效果：
  - 设置国家 flag `nap_republican_uprising_happened`
  - 宗主国：
    - 保存事件目标名为`overlord_country`
    - 如果：
      - 仅限于：
        - 文化属于伊比利亚文化组
        - 任意宿敌：
          - 是  [[FRA_法兰西]]
      - [[FRA_法兰西]]:
        - 保存事件目标名为`rival_of_overlord`
    - 如果：
      - 仅限于：
        - 文化属于法兰西文化组
        - 任意宿敌：
          - 是  [[SPA_西班牙]]或  [[ARA_阿拉贡]]或  [[CAS_卡斯蒂利亚]]
      - 该国家：
        - 保存事件目标名为`rival_of_overlord`

-
  -
    - 如果：
      - 仅限于：
        - 是基督教宗教组
        - 任意宿敌：
        - 保存事件目标名为`rival_of_overlord`
    - 触发国家事件 **「那不勒斯元老院与人民」**

---

**我们必须消灭这些叛军！**

- 省份那波利：
  - （3规模）的叛乱爆发 (由 Masaniello主导)并占领省份
- 事件目标`rival_of_overlord`：
  - 触发国家事件 **「那不勒斯共和国使节」** 于30天内

### 那不勒斯元老院与人民

> 事件 ID: `new_flavour_nap.3`

这条信息可能已不适合当前版本，最后更新于1.30。

---

由于受够了〈Monarch.GetTitle〉〈Monarch.GetName〉严苛的税收政策以及[overlord_country.GetAdjective]总督的强取豪夺，那不勒斯的民众奋起反抗，寻求共和国政府治下的自由。这场起义由马萨涅洛以及真纳罗·安内塞领导，前者是一个富有魅力的渔夫，早前只是因为他逃税的行为而闻名；后者则是一名军火商，并且是马萨涅洛成名背后的主脑。他们夺取并控制了城市，宣称成立了「那不勒斯王国中最尊贵的共和国」。共和国由那不勒斯元老院与人民统治，即 S.P.Q.N.。

城市中不满的贵族们联合起来支持新生的共和国，而那些与[rival_of_overlord.GetUsableName]有联系的贵族们则组成了一个代表团以寻求[rival_of_overlord.GetRulerAdjAndTitle]对他们事业的支持。

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**我们必须消灭这些叛军！**

### 那不勒斯共和国使节

> 事件 ID: `new_flavour_nap.4`

这条信息可能已不适合当前版本，最后更新于1.30。

---

一个从那不勒斯来的代表团抵达了我国，那里爆发了一场反对我们敌人[overlord_country.GetUsableName]的大起义并且建立了一个新生的共和国。他们希望我们帮助他们反对他们的宗主[overlord_country.GetRulerAdjAndTitle]，在暴君的统治之下他们已经喘不过气很久了。作为回报，他们会尽力给我们的一个贵族以共和国之主的地位入主那不勒斯。如果我们能够分一些资源和精力在这上面，这是一个削弱[overlord_country.GetAdjective]的绝佳机会。

---

#### 触发条件

- 至少满足之一：
  - 前者
    - 国家当前至少存在1队叛军
  - 省份那波利：
    - 省份由  [[事件-叛军]]控制

#### 只触发于

（请在这里描述触发条件）

---

**我们应该支持那不勒斯共和国。**

- 失去 **100** 金币
- 潜在效果：
  - 设置国家 flag `nap_republican_uprising_supporting_country`
- 前者
  - 潜在效果：
    - 设置国家 flag `nap_republican_uprising_foreign_support`
    -
      ```
      set_saved_name = {
      ```

key = nap_foreign_republican type = advisor scope = ROOT }

-
  - 如果：
    - 仅限于：
      - 任意拥有的省份：
        - 不是：
          - 省份是那波利
        - 任意相邻省份：
          - [[机制-教宗国]]拥有该省份
    - 随机一个拥有的省份：
      - 仅限于：
        - 不是：
          - 省份是那波利
        - 任意相邻省份：
          - [[机制-教宗国]]拥有该省份
      - （2规模）的叛乱爆发 (由 nap_foreign_republican主导)
      - 设置省份 flag `nap_foreigner_arrives_here`
  - 否则：
    - 省份那波利：
      - （2规模）的叛乱爆发 (由 nap_foreign_republican主导)
      - 设置省份 flag `nap_foreigner_arrives_here`
- 事件目标`overlord_country`：
  - 获得对 我国的观点修正**「受到支持的那不勒斯共和主义叛军发起暴动了」**
  - 潜在效果：
    - 触发国家事件 **「在〈From.GetUsableName〉〈GetAdjective〉的干涉」**
- 潜在效果：
  - 前者
    - 触发国家事件 **「派往〈GetUsableName〉的共和国使者回来了」**

**我们不能支出这笔资金。**

- 失去 **10** 威望
- 潜在效果：
  - 前者
    - 触发国家事件 **「派往〈GetUsableName〉的共和国使者回来了」** 于5天内

### 派往〈GetUsableName〉的共和国使者回来了

> 事件 ID: `new_flavour_nap.5`

这条信息可能已不适合当前版本，最后更新于1.30。

---

派往〈GetRulerAdjAndTitle〉的共和国使者回来了。他们兴奋地向人们通报〈GetAdjective〉将会派遣一个显赫的贵族〈nap_foreign_republican.GetName〉率领一支雇佣军来成为我们的尊贵总督大人。

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**我们必须集结力量对付这一新威胁！**

- 随机一个拥有的省份：
  - 仅限于：
    - 省份 flag `nap_foreigner_arrives_here` 已设置
  - 清除省份 flag `nap_foreigner_arrives_here`

**也许我们也应该支持这些叛军。**

- 随机一个拥有的省份：
  - 仅限于：
    - 省份 flag `nap_foreigner_arrives_here` 已设置
  - 清除省份 flag `nap_foreigner_arrives_here`
  -
    ```
    change_controller = REB
    ```

### 派往〈GetUsableName〉的共和国使者回来了

> 事件 ID: `new_flavour_nap.6`

这条信息可能已不适合当前版本，最后更新于1.30。

---

派往〈GetRulerAdjAndTitle〉的共和国使者回来了，失望写在他们脸上：在那些地方的人们不会为我们的事业提供任何的支持。

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**〈GovernmentName〉万岁！**

（没有效果）

### 在〈From.GetUsableName〉〈GetAdjective〉的干涉

> 事件 ID: `new_flavour_nap.7`

这条信息可能已不适合当前版本，最后更新于1.30。

---

卑鄙的[rival_of_overlord.GetAdjective]选择为那不勒斯的共和起义提供支持！应那不勒斯人的要求，他们派出一个显赫的贵族〈From.nap_foreign_republican.GetName〉率领着一支雇佣军接管了共和国，并成为了共和国的统治者。我们必须团结我们的力量来对付这个新的威胁！

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**他们将为此付出代价。**

### 那不勒斯元老院与人民

> 事件 ID: `new_flavour_nap.8`

这条信息可能已不适合当前版本，最后更新于1.30。

---

多亏了我们的支持，那不勒斯的共和主义者们打破了局面，并且宣布在〈GetName〉王国建立了最尊贵的共和国，并尊我们的大人〈Monarch.GetName〉为他们的〈Monarch.GetTitle〉。如果万事顺利，这将开启〈GetAdjective〉影响〈GetName〉的新时代。

---

#### 触发条件

- 无

#### 只触发于

（请在这里描述触发条件）

---

**很好。**

NewPP limit report Cached time: 20240601123745 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.860 seconds Real time usage: 16.654 seconds Preprocessor visited node count: 8307/1000000 Post‐expand include size: 178338/2097152 bytes Template argument size: 92968/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 458/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 12027.416 1 -total 62.05% 7463.125 1 Template:Version 35.82% 4308.722 14 Template:Event 35.01% 4210.995 14 Template:Infobox 16.81% 2021.430 20 Template:Option 13.78% 1656.953 39 Template:Icon 9.22% 1108.800 26 Template:Flag 4.28% 514.527 26 Template:Flag/core 4.02% 483.768 14 Template:SVersion_event 2.85% 342.600 14 Template:Ambox   Saved in parser cache with key wiki-wiki_:pcache:idhash:5535-0!canonical!zh and timestamp 20240601123728 and revision id 76533.
