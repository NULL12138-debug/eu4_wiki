---
type: 事件
title: 兰纳事件
version_scope: 1.31+
sources:
  - path: raw/wiki_md/05_事件/兰纳事件.md
    lines: 1-121
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: LNA
en: Lan_Na_events
---

# 兰纳事件

这是  [[LNA_兰纳]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/FlavorLNA.txt。

该脚本文件中的事件均可被若干国家触发。

## 玉佛相关事件

### 玉佛

> 事件 ID: `flavor_lna.1`

这条信息可能已不适合当前版本，最后更新于1.31。

---

〈GetCapitalName〉的城门已经被攻陷，玉佛寺的大门已经敞开。尽管照看寺庙的和尚表示了抗议，但我们的士兵仍然夺取了这尊神圣的佛造像，并且准备将其运往〈Capital.GetCapitalName〉。在那里，它将被更有资格的守护者敬拜和保护。

---

#### 触发条件

- 宗教属于东方宗教组
- 被围攻的省份：
  - 拥有省份修正“玉佛”
  - **不**由我国拥有
- 省份拥有者不是与我国处在战争中的同一方

#### 只触发于

攻占拥有省份修正“**玉佛**”的省份后触发

---

**〈Owner.GetAdjective〉人简直连看上一眼这件珍宝都不配。**

- 被攻占的省份失去省份修正“**玉佛**”
- 省份拥有者触发事件“玉佛遭劫”
- 我国首都获得省份修正“**玉佛**”直到游戏结束，具有以下效果：
  - **+0.5** 年度威望
  - **+0.1** 月度业力

### 玉佛遭劫

> 事件 ID: `flavor_lna.2`

这条信息可能已不适合当前版本，最后更新于1.31。

---

[emerald_buddha_province.GetName]失陷，供奉玉佛的寺庙已向敌军敞开。尽管照看寺庙的僧众坚决抗议，但敌军士兵仍将这尊神圣的佛造像劫走、奉予他们亵渎佛法的〈Monarch.GetName〉，并准备将其迁至〈Capital.GetName〉供奉。

---

#### 触发条件

- 无

#### 只触发于

（暂无）

---

**奇耻大辱。**

- 如果：
  - 仅限于：
    - 宗教属于东方宗教组：
  - 失去 **20** 威望
  - 失去 **10** 正统性
- 否则：
  - 失去 **5** 威望

## 任务相关事件

### 〈GetAdjective〉专制主义

> 事件 ID: `flavor_lna.3`

这条信息可能已不适合当前版本，最后更新于1.31。

---

〈Monarch.GetTitle〉远非凡人。〈Monarch.GetSheHeCap〉是转轮圣王，是普照世人的神圣之光，是指引我们走向和谐与启蒙的伟大灯塔。〈Monarch.GetTitle〉〈Monarch.GetName〉的统治必须到达世界的每一个角落，以让世人都领受和平与繁荣。

---

#### 触发条件

- 无

#### 只触发于

（暂无）

---

**我们将为世界带来秩序。**

- 如果政体不是 君主制
  - 政体改为 君主制
- 获得政府改革“转轮圣王”

**我们现在的政府很适合我们。**

- 获得 **25** 威望

## 参考资料

NewPP limit report Cached time: 20240528234538 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.121 seconds Real time usage: 4.526 seconds Preprocessor visited node count: 1768/1000000 Post‐expand include size: 30490/2097152 bytes Template argument size: 14178/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 4082.343 1 -total 87.62% 3576.891 1 Template:Version 8.84% 360.862 3 Template:Event 8.36% 341.473 3 Template:Infobox 5.69% 232.455 4 Template:Option 4.86% 198.567 8 Template:Icon 2.13% 87.045 1 Template:Icon/l 1.52% 62.204 3 Template:Icon/m 1.51% 61.760 3 Template:SVersion_event 0.90% 36.862 1 Template:Flag   Saved in parser cache with key wiki-wiki_:pcache:idhash:25334-0!canonical!zh and timestamp 20240528234533 and revision id 84444.
