---
type: 事件
title: 巽他事件
version_scope: 1.35+
sources:
  - path: raw/wiki_md/05_事件/巽他事件.md
    lines: 1-200
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: SUN
en: Sundanese_events
---

# 巽他事件

这是  [[SUN_巽他]]的全部[[事件-]]列表；这些事件均是在完成某项[[任务-SUN_巽他]]后触发的。脚本代码位于/Europa Universalis IV/events/flavorSUN.txt。

## 逊尼派信仰

> 事件 ID: `flavor_sun.1`

这条信息可能已不适合当前版本，最后更新于1.35。

---

随着我们的人民越来越多地皈依伊斯兰，我们必须认真考虑是否将伊斯兰作为我们的国教。有的人会指责这背叛了我们的过去，但我们必须考虑什么才是对国家和人民最有利的。

---

### 触发条件

- 无

#### 只触发于

已完成 **「考虑伊斯兰教」** 任务

---

**我们将皈依逊尼派。**

- 改变宗教为 逊尼派
- 如果：
  - 仅限于：
    - 首都：
      - 不是：
        - 宗教是 逊尼派
  - 首都：
    - 改变宗教为 逊尼派
- 随机一个拥有的省份：
  - 仅限于：
    - 省份位于东印度大区
    - 不是：
      - 宗教是 逊尼派
  - 改变宗教为 逊尼派
- 随机一个拥有的省份：
  - 仅限于：
    - 省份位于东印度大区
    - 不是：
      - 宗教是 逊尼派
  - 改变宗教为 逊尼派

**我们不会放弃〈Religion.GetName〉信仰。**

- 获得国家修正 **「坚持信仰」** 持续至游戏结束，并给予以下效果：
  - **+1%** 传教强度
  - **+1** 正统信仰容忍度

### 新的首都，新的〈GovernmentName〉

> 事件 ID: `flavor_sun.2`

这条信息可能已不适合当前版本，最后更新于1.35。

---

万丹和井里汶已经成为了我国的主要城市，同时我们还在噶喇吧附近建立了新城查雅加达。如果我们考虑迁都并开启一个新的时代，这些城市都将成为首都的理想地址。

---

#### 触发条件

- 无

#### 只触发于

已完成 **「发展新城」** 任务

---

选择条件

**满足则可用**：

- 省份万丹 (624)：
  - **不**是该国首都
- 省份井里汶 (4791)：
  - **不**是该国首都
- 省份噶喇吧 (630)：
  - **不**是该国首都

**〈Capital.GetCapitalName〉应当继续作为首都。**

- 首都：
  - 获得 **2** 基础税收
  - 获得 **2** 基础生产
  - 获得 **2** 基础人力

---

**总是可用：**

**万丹将成为首都。**

- 国家成为  [[BAN_万丹]]
- 如果：
  - 仅限于：
    - 该国**没有**自定义理念
    - 不是：
      - 已激活 万丹理念
  - 触发国家事件 **「新的国家传统和野心」**
- 省份万丹 (624)：
  - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
  - 获得 **2** 基础税收
  - 获得 **2** 基础生产
  - 获得 **2** 基础人力

---

**总是可用：**

**井里汶是一个不错的选择。**

- 国家成为  [[CRB_井里汶]]
- 如果：
  - 仅限于：
    - 该国**没有**自定义理念
    - 不是：
      - 已激活 File:井里汶.png 井里汶理念
  - 触发国家事件 **「新的国家传统和野心」**
- 省份井里汶 (4791)：
  - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
  - 获得 **2** 基础税收
  - 获得 **2** 基础生产
  - 获得 **2** 基础人力

---

**总是可用：**

**查雅加达将会为我们带来荣耀。**

- 省份噶喇吧 (630)：
  - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
  - 获得 **2** 基础税收
  - 获得 **2** 基础生产
  - 获得 **2** 基础人力

---

### 一次重要的联姻

> 事件 ID: `flavor_sun.3`

这条信息可能已不适合当前版本，最后更新于1.35。

---

许多年前，满者伯夷将军加查·玛达想通过一场政治联姻使得巽他成为满者伯夷的附庸国。但现在诡计已经烟消云散。在我们的王子娶了一位新的爪哇妻子后，使得满者伯夷臣服于〈GetName〉〈GovernmentName〉统治的条约将被正式签署。

---

#### 触发条件

- 无

#### 只触发于

已完成 **「布巴特的遗产」** 任务

---

**满者伯夷不会再给我们添麻烦了。**

- 如果：
  - 仅限于：
    - [[MAJ_满者伯夷]]:
      - **不**是附庸国
  - 使  [[MAJ_满者伯夷]]成为附庸国
- 如果：
  - 仅限于：
    - [[MAJ_满者伯夷]]:
      - **「满者伯夷的陨落」**灾难进行中
  - [[MAJ_满者伯夷]]:
    - 灾难**「满者伯夷的陨落」**结束
- [[MAJ_满者伯夷]]:
  - 新的统治者掌权并拥有以下统治者能力：
    - 与 我国属于同一王朝
  - 失去 **100%** 独立倾向

## 参考资料

NewPP limit report Cached time: 20240528050600 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.441 seconds Real time usage: 11.762 seconds Preprocessor visited node count: 3605/1000000 Post‐expand include size: 59919/2097152 bytes Template argument size: 30181/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 9074.382 1 -total 71.76% 6511.505 1 Template:Version 25.58% 2320.991 3 Template:Event 25.15% 2282.069 3 Template:Infobox 21.45% 1946.711 7 Template:Option 15.94% 1446.749 22 Template:Parse_icon 6.20% 563.058 26 Template:Icon 3.90% 353.868 8 Template:Flag 1.61% 146.159 3 Template:SVersion_event 1.56% 141.693 5 Template:Country_data_满者伯夷   Saved in parser cache with key wiki-wiki_:pcache:idhash:26685-0!canonical!zh and timestamp 20240528050548 and revision id 97018.
