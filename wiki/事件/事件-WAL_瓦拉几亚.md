---
type: 事件
title: 瓦拉几亚事件
version_scope: 1.35+
sources:
  - path: raw/wiki_md/05_事件/瓦拉几亚事件.md
    lines: 1-227
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: WAL
en: Wallachian_events
---

# 瓦拉几亚事件

这是  [[WAL_瓦拉几亚]]的全部事件列表。脚本代码位于：/Europa Universalis IV/events/flavorWAL.txt。

## 穿刺公弗拉德

> 事件 ID: `flavor_wal.1`

这条信息可能已不适合当前版本，最后更新于1.35。

---

感到瓦拉几亚统治的薄弱，在土耳其被囚禁多年过后，公国的宣称者回到了军队的指挥部。弗拉德三世，这个被称为龙之子的人嗜血且残暴。他的到来标志着被派去与他谈判的大使们都受到了阴森可怖的刺刑，也明确表示着他将对任何反对他统治的人施加巨大的暴力。

---

### 触发条件

- 是  [[WAL_瓦拉几亚]]
- 不是：
  - 年份是 1477 或更晚

### 只触发于

Curent ruler dying

---

**我们不欠土耳其人任何东西！把他们穿刺在木桩上挣扎去吧！**

- 新的统治者掌权并拥有以下统治者能力：
  - 名为「弗拉德 采佩什」
  - 属 德古拉 王朝
  - 时龄 23 岁
  - 固定 1 行政能力
  - 固定 0 外交能力
  - 固定 5 军事能力
- 使统治者成为 将领具有：
  - **4** 冲击
  - **3** 火力
  - **4** 机动
  - **0** 围城
- 如果：
  - 仅限于：
    - 政府采用联省议会机制
  - 加强 君主派 **100%**
- 如果：
  - 仅限于：
    - DLC Rights of Man已激活
  - 潜在效果：
    - 统治者获得特质 残暴
- 获得 **50** 行政点数
- [[TUR_奥斯曼]]:
  - 获得对 我国的观点修正 *“不悦”* （ **−50** 观点 / **+2** 年度衰减 / 5 年） 50 年

**向苏丹致歉**

- 随机一个拥有的省份：
  - 仅限于：
    - 位于所有者的首都区域
  - Pretender rebels（1规模）的叛乱爆发 (由弗拉德 采佩什主导)
- [[TUR_奥斯曼]]:
  - 获得对 我国的观点修正 *“关系良好”* （ **+50** 观点 / **−1** 年度衰减） 50 年

## 穿刺处决[TUR.Monarch.GetTitle]

> 事件 ID: `flavor_wal.2`

这条信息可能已不适合当前版本，最后更新于1.35。

---

在以下情况下使用以下描述：

- **未**处于摄政会议中
- [[TUR_奥斯曼]]:
  - **未**处于摄政会议中
  - 拥有继承人

- *〈Monarch.GetName〉停下了〈Monarch.GetHerHis〉对战场的视察，以一种令人不安的冷静注视着[TUR.Capital.GetName]燃烧的废墟。
〈Monarch.GetHerHisCap〉聚集起来的随从，准备好了他们的长矛和气势，面对即将到来的审判。士兵们将[TUR.Monarch.GetName][TUR.Monarch.GetTitle]残破的躯体从[TUR.Monarch.GetHerHis]倚靠的位置拉起来，然后将[TUR.Monarch.GetHerHim]扶正。往日崇高的[TUR.Monarch.GetTitle]在尖桩穿过[TUR.Monarch.GetHerHis]心脏，从[TUR.Monarch.GetHerHis]背后透出之时，发出了最后一声令人毛骨悚然的惨叫。
被强迫观看这场骇人惨剧的[TUR.Heir.GetTitle][TUR.Heir.GetName]脸上露出了扭曲的表情，[TUR.Heir.GetHerHis]眼中透出强烈的恐惧，意识到下一个就将轮到[TUR.Heir.GetSheHe]自己了。*

在以下情况下使用以下描述：

- **未**处于摄政会议中
- [[TUR_奥斯曼]]:
  - **未**处于摄政会议中
  - **没有**继承人

- *〈Monarch.GetName〉停下了〈Monarch.GetHerHis〉对战场的视察，以一种令人不安的冷静注视着[TUR.Capital.GetName]燃烧的废墟。〈Monarch.GetHerHisCap〉聚集起来的随从，准备好了他们的长矛和气势，面对即将到来的审判。士兵们将[TUR.Monarch.GetName][TUR.Monarch.GetTitle]残破的躯体从[TUR.Monarch.GetHerHis]倚靠的位置拉起来，然后将[TUR.Monarch.GetHerHim]扶正。往日崇高的[TUR.Monarch.GetTitle]在尖桩穿过[TUR.Monarch.GetHerHis]心脏，从[TUR.Monarch.GetHerHis]背后透出之时，发出了最后一声令人毛骨悚然的惨叫。*

在以下情况下使用以下描述：

- 处于摄政会议中
- [[TUR_奥斯曼]]:
  - **未**处于摄政会议中
  - 拥有继承人

- *聚集起来的随从，准备好了他们的长矛和气势，面对即将到来的审判。士兵们将[TUR.Monarch.GetName][TUR.Monarch.GetTitle]残破的躯体从[TUR.Monarch.GetHerHis]倚靠的位置拉起来，然后将[TUR.Monarch.GetHerHim]扶正。往日崇高的[TUR.Monarch.GetTitle]在尖桩穿过[TUR.Monarch.GetHerHis]心脏，从[TUR.Monarch.GetHerHis]背后透出之时，发出了最后一声令人毛骨悚然的惨叫。
被强迫观看这场骇人惨剧的[TUR.Heir.GetTitle][TUR.Heir.GetName]脸上露出了扭曲的表情，[TUR.Heir.GetHerHis]眼中透出强烈的恐惧，意识到下一个就将轮到[TUR.Heir.GetSheHe]自己了。*

在以下情况下使用以下描述：

- **未**处于摄政会议中
- [[TUR_奥斯曼]]:
  - 处于摄政会议中
  - **没有**继承人

- *〈Monarch.GetName〉暂时中止了〈Monarch.GetHerHim〉对战场的视察，并以一种令人不安的冷静注视着燃烧着的[TUR.Capital.GetName]废墟。
〈Monarch.GetHerHisCap〉整装待发的随从们准备好了他们的长矛和气势，面对即将到来的审判。对奥斯曼宫廷的残忍刺刑开始了。*

在以下情况下使用以下描述：

- **未**处于摄政会议中
- [[TUR_奥斯曼]]:
  - 处于摄政会议中
  - 拥有继承人

- *〈Monarch.GetName〉暂时中止了〈Monarch.GetHerHim〉对战场的视察，并以一种令人不安的冷静注视着燃烧着的[TUR.Capital.GetName]废墟。
〈Monarch.GetHerHisCap〉整装待发的随从们准备好了他们的长矛和气势，面对即将到来的审判。对奥斯曼宫廷的残忍刺刑开始了。
被强迫观看这场骇人惨剧的[TUR.Heir.GetTitle][TUR.Heir.GetName]脸上露出了扭曲的表情，[TUR.Heir.GetHerHis]眼中透出强烈的恐惧，意识到下一个就将轮到[TUR.Heir.GetSheHe]自己了。*

在以下情况下使用以下描述：

- 处于摄政会议中
- [[TUR_奥斯曼]]:
  - 处于摄政会议中
  - 拥有继承人

- *随从们已经聚集起来，准备好了他们的长矛和他们的胃，准备迎接即将到来的审判。对奥斯曼宫廷的残忍刺刑开始了。
被强迫观看这场骇人惨剧的[TUR.Heir.GetTitle][TUR.Heir.GetName]脸上露出了扭曲的表情，[TUR.Heir.GetHerHis]眼中透出强烈的恐惧，意识到下一个就将轮到[TUR.Heir.GetSheHe]自己了。*

在以下情况下使用以下描述：

- 处于摄政会议中
- [[TUR_奥斯曼]]:
  - **未**处于摄政会议中
  - **没有**继承人

- *聚集起来的随从，准备好了他们的长矛和气势，面对即将到来的审判。士兵们将[TUR.Monarch.GetName][TUR.Monarch.GetTitle]残破的躯体从[TUR.Monarch.GetHerHis]倚靠的位置拉起来，然后将[TUR.Monarch.GetHerHim]扶正。往日崇高的[TUR.Monarch.GetTitle]在尖桩穿过[TUR.Monarch.GetHerHis]心脏，从[TUR.Monarch.GetHerHis]背后透出之时，发出了最后一声令人毛骨悚然的惨叫。*

在以下情况下使用以下描述：

- 处于摄政会议中
- [[TUR_奥斯曼]]:
  - 处于摄政会议中
  - **没有**继承人

- *聚集的随从们准备好了他们的长矛和他们的胃，准备迎接即将到来的审判。对奥斯曼宫廷的残忍刺刑开始了。*

---

### 触发条件

- 无

### 只触发于

已完成 **「穿刺苏丹」** 任务

---

**他们可怕的结局是罪有应得。**

- [[TUR_奥斯曼]]:
  - 所有宿敌：
    - 仅限于：
      - 不是：
        - 是  [[机制-教宗国]]
    - 获得对 我国的观点修正 *“穿刺处决奥斯曼苏丹”* （ **+50** 观点 / **−1** 年度衰减）
  - 潜在效果：
    - 触发国家事件 **「苏丹的刺刑」** 于1 天内
- [[机制-教宗国]]:
  - 获得对 我国的观点修正 *“穿刺处决奥斯曼苏丹”* （ **+50** 观点 / **−1** 年度衰减）

## 苏丹的刺刑

> 事件 ID: `flavor_wal.3`

这条信息可能已不适合当前版本，最后更新于1.35。

---

残忍的〈Country.GetName〉野蛮人以最不人道的方式杀害了我们高贵的〈Monarch.GetTitle〉以及〈Monarch.GetHerHis〉孩子和妻妾。他们的尸体被刺穿在山丘上，俯瞰着燃烧的都市〈Capital.GetName〉。

---

### 触发条件

- 无

### 只触发于

在事件**「穿刺处决[TUR.Monarch.GetTitle]」**中选择**「他们可怕的结局是罪有应得。」**

---

**这些残暴的野蛮人将为此付出代价！**

- 如果：
  - 仅限于：
    - 拥有配偶
  - Contry's consort is removed
- 如果：
  - 仅限于：
    - **未**处于摄政会议中
  - 统治者去世
- 如果：
  - 仅限于：
    - 拥有继承人
  - 继承人去世
- 首都：
  - 获得 **20** 荒废度
- 获得对 [From]的观点修正 *“穿刺杀害我国苏丹”* （ **−200** 观点 / **+1** 年度衰减）

NewPP limit report Cached time: 20240527202853 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.736 seconds Real time usage: 9.391 seconds Preprocessor visited node count: 5502/1000000 Post‐expand include size: 75374/2097152 bytes Template argument size: 40853/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 8062.422 1 -total 53.79% 4336.711 1 Template:Version 43.83% 3533.802 3 Template:Event 43.35% 3494.757 3 Template:Infobox 38.82% 3129.551 4 Template:Option 23.90% 1927.172 5 Template:Opinion_modifier 8.52% 687.057 11 Template:Parse_icon 8.11% 653.643 19 Template:Icon 3.70% 298.164 15 Template:Flag 1.88% 151.375 2 Template:Icon/m   Saved in parser cache with key wiki-wiki_:pcache:idhash:15179-0!canonical!zh and timestamp 20240527202844 and revision id 96923.
