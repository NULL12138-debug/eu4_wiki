---
type: 事件
title: 芬吉事件
version_scope: 1.30+
sources:
  - path: raw/wiki_md/05_事件/芬吉事件.md
    lines: 1-179
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: NUB
en: Funj_events
---

# 芬吉事件

这是  [[NUB_芬吉]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorNUB.txt。

## 苏丹诞生新的国家!

> 事件 ID: `flavor_nub.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

我们长期以来一直忽略苏丹地区。旧努比亚基督王国的末裔在那里苟延残喘。但这种忽略不再是一种可能。来自南方的被称为丰吉人的移民建立了一个充满活力的新国家森纳尔。他们来到这里征服了这些努比亚人的残余并建立了一个庞大的新国家并扩张到了我们的边境。

---

### 触发条件

- 省份是萨瓦金
- 不是：
  - [[NUB_芬吉]]存在
- 年份是1500或更晚
- 科尔多凡：
  - 是空地

### 平均发生时间

180 月

---

### 立即生效

- 潜在效果：
  - 全球所有省份：
    - 仅限于：
      - 不是：
        - （该国）拥有该省份
      - 至少满足之一：
        - 位于科尔多凡地区
        - 位于上努比亚地区
        - 位于森纳尔地区
        - 省份是达尔富尔
        - 省份是梅德瓦
        - 省份是科贝
    - 省份所有者：
      - 设置国家 flag `funj_information`

---

**我们为什么要关心谁拥有这些不毛之地？**

- 世界所有国家：
  - 仅限于：
    - 国家 flag `funj_information` 已设置
  - 触发国家事件 **“苏丹诞生新的国家!”**
  - 清除国家 flag `funj_information`
- 科尔多凡：
  - [[NUB_芬吉]]获得了该省核心
- 森纳尔：
  - [[NUB_芬吉]]获得了该省核心
- 上努比亚：
  - [[NUB_芬吉]]获得了该省核心
- 省份达尔富尔：
  - [[NUB_芬吉]]获得了该省核心
- 省份梅德瓦：
  - [[NUB_芬吉]]获得了该省核心
- 省份科贝：
  - [[NUB_芬吉]]获得了该省核心
- 全球所有省份：
  - 仅限于：
    - 是空地
    - 是 [[NUB_芬吉]]的核心
  - 割让省份给  [[NUB_芬吉]]
- [[NUB_芬吉]]:
  -
    ```
    adopt_reform_progress = ROOT
    ```

## 改宗伊斯兰？

> 事件 ID: `flavor_nub.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

虽然我们传统上混合信奉基督教和动物信仰，但是我们北方的穆斯林国家的实力增长让该宗伊斯兰成为一个政治上有吸引力的选择。这也将为我们和这些强大的帝国外交提供新的可能。然而，我们的人民可能并不那么热心。

---

### 触发条件

- 是  [[NUB_芬吉]]
- 宗教属于基督教组
- 不是：
  - 稳定度至少为 **+3**

### 平均发生时间

240 月

---

**万物非主，唯有真主!**

- 改变宗教为 逊尼派
- 所有相邻国家：
  - 仅限于：
    - 宗教属于穆斯林组
  - 获得对 （该国）的观点修正**“改宗伊斯兰”**
- 所有相邻国家：
  - 仅限于：
    - 宗教属于基督教组
  - 获得对 （该国）的观点修正**“改宗伊斯兰”**

**放弃我们父辈的信仰？ 绝不!**

- 若该国的稳定度小于 **+3**
- 则获得 **1** 稳定度
- 否则获得 **50** 行政点数

## 苏丹诞生新的国家！

> 事件 ID: `flavor_nub.3`

这条信息可能已不适合当前版本，最后更新于1.32。

---

我们长期以来一直忽略了苏丹地区，旧努比亚基督王国的末裔在那里苟延残喘。但这种忽略无法继续下去了。来自南方的被称为丰吉人的移民建立了一个充满活力的新国家森纳尔。他们来到这里，征服了这些努比亚人的残部，建立了一个庞大的新国家，并扩张到了我们的边境。

---

### 触发条件

- 不是：
  - 拥有省份萨瓦金 (1232)

### 只触发于

The event *“苏丹诞生新的国家！”* option *“我们为什么要关心谁拥有这些不毛之地？”*

---

选择条件

**总是可用：**

**我们为什么要关心谁拥有这些不毛之地？**

---

**满足则可用**：

- 不是：
  - 至少有下述 2 项成立：
    - 世界所有国家：
      - 由玩家控制
- 由玩家控制

**不知他们愿不愿意接受我的统治……**

- 将所游玩的国家切换为  [[NUB_芬吉]]

---

NewPP limit report Cached time: 20240527134559 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.152 seconds Real time usage: 11.924 seconds Preprocessor visited node count: 1976/1000000 Post‐expand include size: 44061/2097152 bytes Template argument size: 22236/2097152 bytes Highest expansion depth: 16/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 39/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 10652.635 1 -total 89.17% 9498.767 1 Template:Version 8.49% 904.782 3 Template:Event 7.63% 813.153 3 Template:Infobox 3.34% 356.078 5 Template:Option 2.19% 233.747 13 Template:Flag 2.07% 220.200 12 Template:Country_data_Funj 1.85% 197.415 4 Template:Icon 1.60% 170.533 3 Template:SVersion_event 1.50% 159.853 3 Template:Ambox   Saved in parser cache with key wiki-wiki_:pcache:idhash:4181-0!canonical!zh and timestamp 20240527134547 and revision id 88219.
