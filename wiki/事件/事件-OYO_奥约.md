---
type: 事件
title: 奥约事件
version_scope: 1.32+
sources:
  - path: raw/wiki_md/05_事件/奥约事件.md
    lines: 1-175
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: OYO
en: Oyo_events
---

# 奥约事件

这是  [[OYO_奥约]]的全部趣味[[事件-]]列表。脚本代码位于/Europa Universalis IV/events/flavorOYO.txt。

## 马匹交易

> 事件 ID: `flavor_oyo.1`

这条信息可能已不适合当前版本，最后更新于1.32。

---

在将我们的贸易扩展到穆斯林占主导地位的地区后，我们可以选择开始联系并购买我们土地上的稀缺商品：马匹。获取这种动物不仅有利于我们的农民，也有利于我们的军队，因为我们能够开始组建骑兵团。这是一个非常重要不能错过的机会。

---

### 触发条件

- 无

#### 只触发于

Completing the *“与穆斯林贸易”* mission

---

**我们必须买下马匹**

- 随机一个已知国家：
  - 仅限于：
    - 任意拥有的省份：
      - Province has a center of trade of at least level **1**
      - 至少满足之一：
        - 位于西撒哈拉地区
        - 位于尼日尔河套地区
        - 位于登迪地区
        - 位于巴格纳地区
        - 位于阿塔科拉韦梅地区
        - 位于下沃尔特地区
        - 位于孔地区
        - 位于上沃尔特地区
        - 位于杰内地区
        - 位于马西纳地区
        - 位于曼丁地区
        - 位于特克鲁尔地区
    - 至少满足之一：
      - 是 我国的附属国
      - 对我国的 观点至少为 **+90**
  - 触发国家事件 *“〈GetAdjective〉官方商人到访我国求购马匹！”*
- 失去 **50** 金币

**现在与他们建立外交关系就足够了**

- 获得 **50** 外交点数

### 〈GetAdjective〉官方商人到访我国求购马匹！

> 事件 ID: `flavor_oyo.2`

这条信息可能已不适合当前版本，最后更新于1.32。

---

最近，〈GetName〉正在将其贸易发展到我们的地区。我们并没有多加思考，但他们的商人向我们提出了贸易建议：他们打算购买我们的一些马匹，并会相应地付给我们报酬。我们很幸运拥有丰富的马匹资源，如果能从中受益，我们没有什么可抱怨的。

---

#### 触发条件

- 无

#### 只触发于

The event *“马匹交易”* option *“我们必须买下马匹”*

---

**不错**

- 获得 **50** 金币
- 潜在效果：
  - 前者
    - 触发国家事件 *“来自〈GetName〉的马匹”* 于20 日

### 来自〈GetName〉的马匹

> 事件 ID: `flavor_oyo.3`

这条信息可能已不适合当前版本，最后更新于1.32。

---

我们派往〈GetName〉的商人带着好消息回来了。他们设法在那里谈判购买了一些马匹，并把它们带回了我国。现在我们可以模仿建立他们的骑兵团了。

---

#### 触发条件

- 无

#### 只触发于

The event *“〈GetAdjective〉官方商人到访我国求购马匹！”* option *“不错”*

---

**不错**

- 获得 **25** 军事点数
- 获得国家修正 *“马匹来源”* 持续 9125 天，并给予以下效果：
  - **−25%** 骑兵花费

### 奥约梅西强迫统治者退位

> 事件 ID: `flavor_oyo.4`

这条信息可能已不适合当前版本，最后更新于1.32。

---

奥约梅西一直以来是我国政府中的重要部分。他们控制着统治者的登基，并有义务逼迫暴君退位。不幸的是，他们做出了关于〈Monarch.GetTitle〉〈Monarch.GetName〉命运的决定。〈Monarch.GetTitle〉按照传统收到了一个葫芦，这是要求〈Monarch.GetSheHe〉执行自杀仪式的信号。
他们过于强大，难以违抗。〈Monarch.GetTitle〉别无选择，只能遵从。

---

#### 触发条件

- 是  [[OYO_奥约]]
- 至少满足之一：
  - 贵族 至少拥有 50 影响力
  - Has the *“授予巴肖龙权力”* estate privilege
- 不是：
  - 稳定度至少为 **0**
- 至少满足之一：
  - 厌战度至少为 **5**
  - 国家当前至少存在3队叛军
  - 至少5个省份被叛军控制
  - 不是：
    - 稳定度至少为 **+2**

#### 平均发生时间

120 月
**修正**

- 不是：
  - 统治者的 行政能力至少为 3: **×0.5**
- 不是：
  - 统治者的 外交能力至少为 3: **×0.5**
- 不是：
  - 统治者的 军事能力至少为 3: **×0.5**
- 统治者的 行政能力至少为 5: **×2**
- 统治者的 外交能力至少为 5: **×2**
- 统治者的 军事能力至少为 5: **×2**

---

**别无选择**

- 统治者去世
- 获得 **3** 稳定度

## 参考资料

NewPP limit report Cached time: 20240527071736 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.231 seconds Real time usage: 12.048 seconds Preprocessor visited node count: 2623/1000000 Post‐expand include size: 46120/2097152 bytes Template argument size: 23140/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 10433.525 1 -total 81.54% 8507.395 1 Template:Version 16.02% 1671.732 4 Template:Event 15.34% 1600.589 4 Template:Infobox 9.14% 953.432 18 Template:Icon 5.63% 586.947 5 Template:Option 2.31% 240.855 4 Template:SVersion_event 2.23% 232.593 4 Template:Ambox 1.45% 151.721 3 Template:Icon/m 1.28% 133.149 2 Template:Icon/a   Saved in parser cache with key wiki-wiki_:pcache:idhash:26697-0!canonical!zh and timestamp 20240527071724 and revision id 88216.
