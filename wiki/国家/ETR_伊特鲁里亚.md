---
type: 国家
title: 伊特鲁里亚
version_scope: 1.35+
sources:
  - path: raw/wiki_md/02_国家/伊特鲁里亚.md
    lines: 1-198
confidence: low
last_compiled: 2026-11-22
en: 
tag: ETR
tag_source: 推断（英文wiki Countries 表未收录）
---

# 伊特鲁里亚

![Etruria.png](../../images/thumb/8/88/Etruria.png/330px-Etruria.png)

**伊特鲁里亚**

**政府等级**：公国

**主流文化**：托斯卡纳（拉丁）

**首都**：佛罗伦萨（Firenze） [116]

**政体**：封建贵族制

**国教**：天主教

**科技组**：西欧科技组

## 意大利的理念

---

**注释**

所有首都在[[地区-欧洲大陆#意大利|意大利（地区）]]的  拉丁文化组的国家。

---

**传统**

**+10%** 贸易效率
**+2** 年度教廷影响力

---

**野心**

**+1** 每年正统性

- **+0.3** 每年共和传统
- **+1** 每年奉献度
- **+1** 每年贤能值
- **+1** 每年游牧团结

---

**理念**

**意大利文艺复兴**

- **−5%** 理念花费

---

**意大利佣兵团**

- **−15%** 雇佣兵维护

---

**意大利贵族**

- **+20%** 国外间谍网发现几率

---

**意大利式要塞**

- **+5%** 堡垒防御
- **+10%** 卫戍数量

---

**文艺复兴式艺术与建筑**

- **+1** 年度威望

---

**意大利外交**

- **+10%** 间谍网建造速度
- **+1** 外交关系

---

**即兴喜剧**

- **−10%** 稳定花费

伊特鲁里亚是一个位于意大利的国家，于1801年3月21日作为  [[SPA_西班牙]]的附庸国出现在由  革命法兰西控制的前  [[TUS_托斯卡纳]]领土上，并于1807年12月10日被  革命法兰西再次吞并。正常游戏中，它有极小概率可以通过分离主义叛军出现。

## 决议

### 成立意大利

> 事件 ID: `italian_nation`

这条信息可能已不适合当前版本，最后更新于1.30。

---

作为文艺复兴的中心，我们国家的文化蓬勃发展。我们已经进入了一个持久的艺术革命的时代，特别是在建筑和文学方面。但是文化的进步却没能帮助我们的国家保持内部的和平。我们一直被外来的追求力量和侵吞领土的国家侵扰着。

---

#### 潜在需求

- 使用一般或历史国家
- 从未是结局标签国家
- 不是：
  - 国家 flag `formed_italy_flag` 已设置
- 至少满足之一：
  - 由玩家控制
  - **不**在使用自定义国家
- 不是：
  - 存在  [[ITA_意大利]]
- 不是：
  - 是  [[机制-教宗国]]
- 不是：
  - 是  [[机制-神圣罗马帝国]]
- 文化属于拉丁文化组
- 至少满足之一：
  - 由玩家控制
  - 全部：
    - 由AI控制
    - 拥有至少15个非殖民地省份
- **不**是殖民领
- 至少满足之一：
  - **不**是前殖民领国家
  - 全部：
    - 是前殖民领国家
    - 由玩家控制

#### 接受

- 行政科技至少为 10 级
- 是独立国家或是朝贡国
- **未**处于战争中
- 拥有核心省份热那亚
- 拥有核心省份米兰
- 拥有核心省份佛罗伦萨
- 拥有核心省份罗马
- 在意大利区域拥有至少20个核心省份

---

#### 效果

- 如果：
  - 仅限于：
    - 是神圣罗马帝国成员
    - **不**是神圣罗马帝国的选帝侯
    - **不**是神圣罗马帝国皇帝
  - 神圣罗马帝国皇帝
    - 获得对 我国的观点修正**「脱离神圣罗马帝国」**
  - 省份离开神圣罗马帝国
  - 神圣罗马帝国皇帝
    - 触发国家事件 **「〈GetName〉脱离帝国」**
- 如果：
  - 仅限于：
    - 不是：
      - 政府等级至少为 王国或 帝国
  - 设置政府等级为 王国
- 国家成为  [[ITA_意大利]]
- 意大利：
  - 仅限于：
    - 不是：
      - 我国拥有该省份
  - [[ITA_意大利]]获得该省永久宣称
- 获得 **25** 威望
- [[ITA_意大利]]:
  - 迁移首都至罗马
- 如果：
  - 仅限于：
    - 没有自定义理念
  - 触发国家事件 **「新的国家传统和野心」**
- 刷新任务为[[任务-ITA_意大利]]
- 设置国家 flag `formed_italy_flag`

---

AI decision factors:

- 基础权重：1

![要成立意大利，必须拥有所有深色省份且为核心，且在意大利区域（有色地区）拥有至少20个核心省份。成立意大利后将获得对所有浅色省份的永久宣称。](../../images/0/00/Formitaly.png)

NewPP limit report Cached time: 20240526164919 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 1.488 seconds Real time usage: 13.796 seconds Preprocessor visited node count: 2543/1000000 Post‐expand include size: 46405/2097152 bytes Template argument size: 12627/2097152 bytes Highest expansion depth: 16/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 11778.296 1 -total 66.30% 7809.438 1 Template:Version 21.65% 2549.491 1 Template:Country 12.07% 1421.916 1 Template:Group_NI 6.46% 760.340 1 Template:Decision 6.03% 710.138 1 Template:Infobox 4.44% 523.072 11 Template:Icon 3.72% 438.071 9 Template:Flag 2.09% 245.692 1 Template:Idea_group 1.60% 188.304 2 Template:Flagicon   Saved in parser cache with key wiki-wiki_:pcache:idhash:13481-0!canonical!zh and timestamp 20240526164905 and revision id 100991.
