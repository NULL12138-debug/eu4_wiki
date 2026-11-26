---
type: 事件
title: 素可泰事件
version_scope: 1.31+
sources:
  - path: raw/wiki_md/05_事件/素可泰事件.md
    lines: 1-127
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: SUK
en: Sukhothai_events
---

# 素可泰事件

这是  [[SUK_素可泰]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/FlavorSUK.txt。

## 戴莱洛的登天之路

> 事件 ID: `flavor_suk.1`

这条信息可能已不适合当前版本，最后更新于1.31。

---

近年来，一度强盛的素可泰王国已经沦为了阿瑜陀耶的副王领地。为了更进一步掌握素可泰，一位阿瑜陀耶的王子在素可泰最后一位合法国王波隆摩班去世后，被封为素可泰之王。他便是如今登上了阿瑜陀耶王位的戴莱洛王子，这是将素可泰纳入我们统治之下的最好时机。

---

### 触发条件

- 是  [[AYU_阿瑜陀耶]]
- [[SUK_素可泰]]：
  - 是该国的附属国
  - 有统治者标识 `suk_monarch_flag`
- 有国家标识 `ayu_monarch_flag`

#### 只触发于

新君主上位时

---

选择条件

**满足则可用**：

- [[SUK_素可泰]]：
  - 由AI控制

**将素可泰并入阿瑜陀耶王国。**

- 继承  [[SUK_素可泰]]

---

**满足则可用**：

- [[SUK_素可泰]]：
  - 由AI控制

**在素可泰任命一位新的副王。**

- [[SUK_素可泰]]：
  - 获得与我国来自同一王朝的新君主

---

**满足则可用**：

- [[SUK_素可泰]]：
  - 由玩家控制

**让戴莱洛来做决定。**

- [[SUK_素可泰]]：
  - 触发事件“**戴莱洛的登天之路**”

---

### 戴莱洛的登天之路

> 事件 ID: `flavor_suk.2`

这条信息可能已不适合当前版本，最后更新于1.31。

---

近年来，一度强盛的素可泰王国已经沦为了阿瑜陀耶的副王领地。为了更进一步掌握素可泰，一位阿瑜陀耶的王子在素可泰最后一位合法国王波隆摩班去世后，被封为素可泰之王。他便是如今登上了阿瑜陀耶王位的戴莱洛王子，这是将素可泰纳入我们统治之下的最好时机。

---

#### 触发条件

- 无

#### 只触发于

（暂空）

---

**在素可泰进行统治，并在阿瑜陀耶分封一位王侯。**

- 本国成为独立国家
- [[AYU_阿瑜陀耶]]成为本国的附庸国
- [[AYU_阿瑜陀耶]]：
  - 获得与我国来自同一王朝的新君主
- 所有满足以下条件的省份：
  - 满足以下其一：
    - 位于北丹那沙林区域
    - 是素攀武里
    - 是碧差汶
  - 由  [[AYU_阿瑜陀耶]]拥有
  - 由  [[AYU_阿瑜陀耶]]控制
- 割让给本国

**拒绝接受阿瑜陀耶的王位。**

- 本国成为独立国家
- [[AYU_阿瑜陀耶]]：
  - 获得一个文化为 的新君主

**在素可泰任命一名新的总督。**

- 本国获得一位新君主

## 参考资料

NewPP limit report Cached time: 20240528145714 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 1.131 seconds Real time usage: 9.657 seconds Preprocessor visited node count: 1639/1000000 Post‐expand include size: 35987/2097152 bytes Template argument size: 18019/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 8464.025 1 -total 87.03% 7366.082 1 Template:Version 9.63% 815.476 2 Template:Event 9.01% 762.651 2 Template:Infobox 4.73% 400.491 6 Template:Option 2.95% 249.772 14 Template:Flag 2.20% 185.911 2 Template:SVersion_event 1.82% 153.632 1 Template:Icon 1.70% 143.803 2 Template:Ambox 1.63% 138.251 6 Template:Country_data_Ayutthaya   Saved in parser cache with key wiki-wiki_:pcache:idhash:25332-0!canonical!zh and timestamp 20240528145705 and revision id 84441.
