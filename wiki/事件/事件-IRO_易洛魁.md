---
type: 事件
title: 易洛魁事件
version_scope: 1.32+
sources:
  - path: raw/wiki_md/05_事件/易洛魁事件.md
    lines: 1-222
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: IRO
en: Iroquois_events
---

# 易洛魁事件

这是一组可由  主流文化为易洛魁的国家触发的趣味[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorIRO.txt。

## 不可饶恕的公然冒犯

> 事件 ID: `flavor_iro.1`

这条信息可能已不适合当前版本，最后更新于1.32。

---

一群人趁着夜色前来。黯淡的月光下只能模糊地看见他们的脸庞，矛尖映射着火把的光焰。他们无声无息；脚步声轻得如同夏季的微风。然后，沉寂被打破了，夜晚的安宁随之告终。
他们袭击了我们的村寨，点燃了我们的帐篷，偷走了我们的粮食，劫走了我们的人民。有许多战士一听到响动便已苏醒过来，尝试阻止敌人，可他们毕竟毫无防备，许多人因此在战斗中牺牲。他们就这样遇害了。他们曾是家人的至亲骨肉；是父亲，是兄弟，是儿子。可他们就这样残忍地被夺去了生命。
只要我们还有一息尚存，必将让仇敌永无宁日。

---

### 触发条件

- 主流文化是易洛魁
- 任意已知国家：
  - 宗教是 图腾崇拜
  - 不是：
    - 对我国的 观点至少为 **0**

#### 平均发生时间

300 月

---

**我们内心将永远为他们的离世而哭泣。**

- 失去 **1 000** 人力
- 设置国家 flag `iro_unforgivable_affront`
- 随机一个相邻国家：
  - 仅限于：
    - 宗教是 图腾崇拜
    - 不是：
      - 是 我国的盟友
  - 我国
    - 获得对 先前提到的国家的观点修正*“不可饶恕的公然冒犯”* （ **−50** 观点 / **+1** 年度衰减）

### 慰灵战争

> 事件 ID: `flavor_iro.2`

这条信息可能已不适合当前版本，最后更新于1.32。

---

劫掠周围村庄的人口以补充我们逝去的同胞已经成为了我们民族的一项传统。部族里的母亲们要求我们发动一场「慰灵战争」以抚慰她们最近失去了孩子的痛苦，接受这样合理的要求是我们的天职。
在这个漆黑深沉的夜里，我们的战士成功地袭击了目标村庄，并在一片混乱中劫走了相当数量的当地人。

---

#### 触发条件

- 主流文化是易洛魁
- 国家 flag `iro_unforgivable_affront` 已设置
- 处于战争
- 不是：
  - 国家 flag `iroquois_take_captives` 已设置

#### 平均发生时间

3 月

---

**我们应该抓些俘虏。**

- 潜在效果：
  - 触发国家事件 *“一个新的俘虏”* 于7 日
- 获得 manpower equal to **50%** of maximum
- 获得 **50** 行政点数
- 设置国家 flag `iroquois_take_captives`

### 一个新的俘虏

> 事件 ID: `flavor_iro.3`

这条信息可能已不适合当前版本，最后更新于1.32。

---

我们的战士从之前的劫掠中带回了一些俘虏。他们胜利地来到〈Monarch.GetName〉的面前，并在将一个孩子怀抱到〈Monarch.GetHerHim〉的身前。「以此来弥补您的损失」，这话音传到耳边，眼泪又流了出来。

---

#### 触发条件

- 主流文化是易洛魁
- 不是：
  - 国家 flag `iro_adopted_captive` 已设置
- 不是：
  - 国家 flag `iro_iron_fist` 已设置

#### 只触发于

The event *“慰灵战争”* option *“我们应该抓些俘虏。”*

---

**拒绝他。**

- 失去 **50** 行政点数
- 随机一个相邻国家：
  - 仅限于：
    - 宗教是 图腾崇拜
  - 获得对 先前提到的国家的观点修正*“铁拳”* （ **−100** 观点 / **+3** 年度衰减）
- 随机一个拥有的省份：
  - 获得 **1** 叛乱
- 获得国家修正 *“铁拳”* 持续 3650 天，并给予以下效果：
  - **+5%** 陆军士气
  - **+2.5%** 训练度
- 设置国家 flag `iro_iron_fist`

**收养他。**

- 设置国家 flag `iro_adopted_captive`
- 获得 **1** 稳定度
- 首都：
  - 失去 **2** 叛乱

### 国母

> 事件 ID: `flavor_iro.4`

这条信息可能已不适合当前版本，最后更新于1.32。

---

最近的战争给我们部族的核心地带造成了伤害。一位女性认真地观察了我们在战争中的决定。尊重我们的古老传统，以及悉心照顾俘虏都是给我们带来骄傲的行为。这位年老又睿智的女性在我们的战士面前展现了真身，她是「洁古斯艾斯」——诸部族之母。大和平缔造者在久远的过去赋予了她这一称号。她审视的双眼中正充满着喜悦。
「欢呼吧！」，她说，「你的行为为我们的人民带来了荣耀。」

---

#### 触发条件

- 主流文化是易洛魁
- 结束战争 2 月
- **未**处于战争
- 国家 flag `iroquois_take_captives` 已设置
- 不是：
  - 国家 flag `iro_mother_of_nations` 已设置

#### 平均发生时间

120 月

---

#### 立即生效

- 潜在效果：
  - 设置国家 flag `iro_mother_of_nations`

---

**我们做得不错。**

- 首都：
  - 获得省份修正 *“国母”* 持续 1825 天，并给予以下效果：
    - 月度自治度变化 **+0.05**
    - **−25%** Culture conversion cost
    - **+2%** 本地传教强度
- 所有拥有的省份：
  - 如果：
    - 仅限于：
      - 文化是易洛魁
      - 不是：
        - 是我国的核心
    - 我国获得该省核心
- 获得 2 级女性政治家，名为 Jigonsaseh (50% cheaper to employ)

### 一位新的将军

> 事件 ID: `flavor_iro.5`

这条信息可能已不适合当前版本，最后更新于1.32。

---

我们部族决定收养的孩子在我们的人民中正直而坚强地成长了起来。他在战斗中的勇猛和保护村庄中的表现已多次得到证明。他值得信赖的笑容赢得了许多我们最凶猛的战士的信任，他们会毫不犹豫地追随他。很难想象他曾经是个受到惊吓后想躲回家的孩子。
最后，我们可以自豪地宣布——现在这里是他的家乡了。

---

#### 触发条件

- 主流文化是易洛魁
- 国家 flag `iro_adopted_captive` 已设置

#### 平均发生时间

1200 月

---

**长大得真快啊……**

- Gain a new general with:
  - **3** shock
  - **2** fire
  - **2** maneuver
  - **2** siege

## 参考资料

NewPP limit report Cached time: 20240528073145 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.623 seconds Real time usage: 15.439 seconds Preprocessor visited node count: 4018/1000000 Post‐expand include size: 63668/2097152 bytes Template argument size: 31980/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 13265.384 1 -total 64.92% 8611.452 1 Template:Version 31.86% 4225.845 5 Template:Event 31.77% 4214.507 5 Template:Infobox 26.19% 3473.896 6 Template:Option 18.50% 2453.636 2 Template:Opinion_modifier 8.60% 1140.585 24 Template:Icon 1.69% 223.549 5 Template:SVersion_event 1.26% 167.697 5 Template:Ambox 1.23% 163.109 3 Template:Icon/m   Saved in parser cache with key wiki-wiki_:pcache:idhash:26701-0!canonical!zh and timestamp 20240528073129 and revision id 88227.
