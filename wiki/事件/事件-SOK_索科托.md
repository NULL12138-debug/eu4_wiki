---
type: 事件
title: 索科托事件
version_scope: 1.32+
sources:
  - path: raw/wiki_md/05_事件/索科托事件.md
    lines: 1-130
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: SOK
en: Sokoton_events
---

# 索科托事件

这是与  [[SOK_索科托]]相关的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/FlavorSOK.txt。

## 奥斯曼·丹·福迪奥

> 事件 ID: `flavor_sok.1`

这条信息可能已不适合当前版本，最后更新于1.32。

---

戈比尔的富拉尼族穆斯林学者乌斯曼·丹·福迪奥受富拉尼人宗教革命的鼓舞，开始在我国鼓吹改革。他强有力的训条和魅力非凡的仪表赢得了一方民众的青睐，掀起了一股建设一个按正统的伊斯兰传统统治、完全遵循沙里亚法、并以将正信散播到整个西非为己任的哈里发国。
他的训条对我们国家目前的政策持批评态度，戈比尔当局担忧乌斯曼·丹·福迪奥的追随者不日将会公开发动叛乱反抗我们的统治。

---

### 触发条件

- 拥有省份戈比尔
- 年份是1770或更晚
- [[SOK_索科托]]不存在
- 至少满足之一：
  - 不是：
    - 宗教是 逊尼派
  - 不是：
    - 虔诚至少为 **−30%**
- 任意已知国家：
  - 国家 flag `fulani_jihad_state` 已设置

#### 平均发生时间

150 月

---

选择条件

**满足则可用**：

- 首都：
  - 至少满足之一：
    - 位于卡诺地区
    - 位于卡齐纳地区
    - 位于扎造地区

**支持福迪奥改革我们的国家。**

- 如果：
  - 仅限于：
    - 不是：
      - 宗教是 逊尼派
  - 改变宗教为 逊尼派
- 失去 **2** 稳定度
- 获得 **50%** 教条主义
- 设置国家 flag `sok_dan_fodio_happened`

---

**总是可用：**

**这个危险的煽动家和他的追随者必须被放逐。**

- 失去 **1** 稳定度
- 获得 **10%** 神秘主义
- 获得国家修正 **“富拉尼人和正统派穆斯林的骚动”** 3650 天，并具有以下效果：
  - **+4** 全国叛乱
- (custom tooltip - delete this line)
- 潜在效果：
  - 所有相邻国家：
    - 仅限于：
      - 首都：
        - 至少满足之一：
          - 位于卡诺地区
          - 位于扎造地区
          - 位于卡齐纳地区
    - 设置国家 flag `sok_dan_fodio_happened`
    - 触发国家事件 **“福迪奥的追随者”**
  - 所有已知国家：
    - 仅限于：
      - 国家 flag `fulani_jihad_state` 已设置
      - 宗教是 逊尼派
      - 不是：
        - 国家 flag `sok_dan_fodio_happened` 已设置
    - 设置国家 flag `sok_dan_fodio_happened`
    - 触发国家事件 **“福迪奥的追随者”**

---

### 福迪奥的追随者

> 事件 ID: `flavor_sok.2`

这条信息可能已不适合当前版本，最后更新于1.32。

---

广受欢迎的伊斯兰改革家福迪奥最近被戈比尔当局流放。他和他的追随者现在正在找寻一位虔诚统治者，能允许他们在他的国家再一次宣称戈比尔的主权，并建立他们梦寐以求的正统伊斯兰国度。

---

#### 触发条件

- 无

#### 只触发于

（请将触发条件移至这里）

---

**好的**

文字提示：

- “*索科托哈里发国现在可以建立了。*”

## 参考资料

NewPP limit report Cached time: 20240527080155 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.150 seconds Real time usage: 8.684 seconds Preprocessor visited node count: 1832/1000000 Post‐expand include size: 29963/2097152 bytes Template argument size: 15402/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7795.277 1 -total 87.50% 6820.518 1 Template:Version 9.76% 760.609 2 Template:Event 9.07% 706.642 2 Template:Infobox 5.51% 429.384 10 Template:Icon 4.41% 343.538 3 Template:Option 1.89% 147.207 1 Template:Icon/m 1.83% 142.507 2 Template:SVersion_event 1.26% 98.498 2 Template:Ambox 1.16% 90.536 6 Template:Icon/s   Saved in parser cache with key wiki-wiki_:pcache:idhash:6574-0!canonical!zh and timestamp 20240527080146 and revision id 87489.
