---
type: 事件
title: 澜沧事件
version_scope: 1.34+
sources:
  - path: raw/wiki_md/05_事件/澜沧事件.md
    lines: 1-208
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: LXA
en: Civil_War
---

# 澜沧事件

这是  [[LXA_澜沧]]的全部趣味[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorLXA.txt。

## 占巴塞王国

> 事件 ID: `flavor_lxa.1`

这条信息可能已不适合当前版本，最后更新于1.34。

---

随着内战愈演愈烈，澜沧的一位王族公子已经在占巴塞建立了独立王国。我们敬爱的祖国今后也许将无立锥之地。

---

### 触发条件

- 是  [[LXA_澜沧]]
- DLC 利维坦已激活
- 占巴塞不存在
- 省份占巴塞：
  - 由（该国）拥有
  - 被 篡权叛军控制
- 有活跃的 篡权叛军

#### 只触发于

（暂空）

---

#### 立即生效

- 潜在效果：
  - 如果：
    - 仅限于：
      - 拥有以下省份之一：
        - 万象
        - 琅勃拉邦
    - 设置国家flag `champassak_flag`
    - 满足以下条件的省份：
      - 仅限于：
        - 由（该国）拥有
        - 位于占巴塞地区或呵叻地区
      - 占巴塞获得该省份核心
      - 清除叛军
    - 释放  占巴塞
    - 占巴塞：
      - 改变政体为君主制
      - 获得政府改革  曼荼罗制度
      - 获得与（该国）来自同一王朝的新统治者

---

**必须打败这些乱臣贼子……早晚要打败他们。**

- 失去 **1** 稳定度
- 失去 **25** 威望
- 如果拥有国家flag `champassak_flag`：
  - 潜在效果：
    - 占巴塞：
      - 在首都建造陆军单位至部队上限： 60%步兵、 30%骑兵、 10%炮兵
- 否则：
  - 国家成为  占巴塞

### 万象王国

> 事件 ID: `flavor_lxa.2`

这条信息可能已不适合当前版本，最后更新于1.34。

---

随着内战愈演愈烈，澜沧的一位王族公子已经在万象建立了独立王国。我们敬爱的祖国今后也许将无立锥之地。

---

#### 触发条件

- 是  [[LXA_澜沧]]
- DLC 利维坦已激活
- [[VIE_万象]]不存在
- 省份万象：
  - 由（该国）拥有
  - 被 篡权叛军控制
- 有活跃的 篡权叛军

#### 只触发于

（暂空）

---

#### 立即生效

- 潜在效果：
  - 如果：
    - 仅限于：
      - 拥有以下省份之一：
        - 占巴塞
        - 琅勃拉邦
    - 设置国家flag `vientiane_flag`
    - 满足以下条件的省份：
      - 仅限于：
        - 由（该国）拥有
        - 位于万象地区或呵叻地区
      - [[VIE_万象]]获得该省份核心
      - 清除叛军
    - 释放  [[VIE_万象]]
    - [[VIE_万象]]：
      - 改变政体为君主制
      - 获得政府改革  曼荼罗制度
      - 获得与（该国）来自同一王朝的新统治者

---

**必须打败这些乱臣贼子……早晚要打败他们。**

- 失去 **1** 稳定度
- 失去 **25** 威望
- 如果拥有国家flag `vientiane_flag`：
  - 潜在效果：
    - [[VIE_万象]]：
      - 在首都建造陆军单位至部队上限： 60%步兵、 30%骑兵、 10%炮兵
- 否则：
  - 国家成为  [[VIE_万象]]

### 琅勃拉邦王国

> 事件 ID: `flavor_lxa.3`

这条信息可能已不适合当前版本，最后更新于1.34。

---

随着内战愈演愈烈，澜沧的一位王族公子已经在琅勃拉邦建立了独立王国。我们敬爱的祖国今后也许将无立锥之地。

---

#### 触发条件

- 是  [[LXA_澜沧]]
- DLC 利维坦已激活
- 满足以下其一：
  - 全部：
    - 琅勃拉邦不存在
    - 省份琅勃拉邦：
      - 由（该国）拥有
      - 被 篡权叛军控制
    - 有活跃的 篡权叛军
  - 不拥有省份占巴塞和万象

#### 只触发于

（暂空）

---

#### 立即生效

- 潜在效果：
  - 如果：
    - 仅限于：
      - 拥有以下省份之一：
        - 占巴塞
        - 万象
    - 设置国家flag `luang_prabang_flag`
    - 满足以下条件的省份：
      - 仅限于：
        - 由（该国）拥有
        - 位于琅勃拉邦地区
      - 琅勃拉邦获得该省份核心
      - 清除叛军
    - 释放  琅勃拉邦
    - 琅勃拉邦：
      - 改变政体为君主制
      - 获得政府改革  曼荼罗制度
      - 获得与（该国）来自同一王朝的新统治者

---

**必须打败这些乱臣贼子……早晚要打败他们。**

- 失去 **1** 稳定度
- 失去 **25** 威望
- 如果：
  - 仅限于：
    - 拥有国家flag `luang_prabang_flag`：
  - 潜在效果：
    - 琅勃拉邦：
      - 在首都建造陆军单位至部队上限： 60%步兵、 30%骑兵、 10%炮兵
- 否则：
  - 国家成为  琅勃拉邦

## 参考资料

NewPP limit report Cached time: 20240527132025 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.377 seconds Real time usage: 12.816 seconds Preprocessor visited node count: 4134/1000000 Post‐expand include size: 55084/2097152 bytes Template argument size: 28740/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 10878.181 1 -total 77.16% 8393.650 1 Template:Version 20.82% 2264.681 3 Template:Event 20.15% 2191.871 3 Template:Infobox 9.36% 1018.472 27 Template:Icon 7.88% 857.313 3 Template:Option 4.18% 454.936 22 Template:Flag 2.32% 252.477 3 Template:Icon/s 2.06% 223.931 3 Template:Government 2.01% 218.922 9 Template:Icon/p   Saved in parser cache with key wiki-wiki_:pcache:idhash:25108-0!canonical!zh and timestamp 20240527132012 and revision id 94382.
