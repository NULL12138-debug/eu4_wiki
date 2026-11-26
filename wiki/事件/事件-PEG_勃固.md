---
type: 事件
title: 勃固事件
version_scope: 1.31+
sources:
  - path: raw/wiki_md/05_事件/勃固事件.md
    lines: 1-146
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: PEG
en: Pegu_events
---

# 勃固事件

这是  [[PEG_勃固]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/FlavorPEG.txt。

## 信修浮

> 事件 ID: `flavor_peg.1`

这条信息可能已不适合当前版本，最后更新于1.31。

---

**文本在符合下列条件时会显示：**

- 有摄政议会：

- 勃固王室的男性血脉几乎断绝，而〈Heir.GetName〉还是个孩子，勃固王国如今陷入了群龙无首的境地。在战争和动荡的时代，人们期待着信修浮，频耶伐流国王的母亲来指引他们。 信修浮是一位已经监督王室数十年的杰出的行政天才和虔诚的信女。 宣布她为摄政女王肯定会在人民当中广受欢迎。

---

**文本在符合下列条件时会显示：**

- 没有继承人：

- 勃固王室的男性血脉几乎断绝，王位的继承陷入了危机。在战争和动荡的时代，人们期待着信修浮，频耶伐流国王的母亲来指引他们。 信修浮是一位已经监督王室数十年的杰出的行政天才和虔诚的信女。 宣布她为王位继承人肯定会在人民当中广受欢迎。

---

### 触发条件

- 该国：
  - 是  [[PEG_勃固]]
  - 是 君主制
  - 有摄政议会或没有继承人
- 不是：
  - 年份是1471或更晚

#### 平均发生时间

3 月

---

**信修浮应当成为我们的女王。**

- 如果  [[PEG_勃固]]没有继承人：
  - 获得新的君主：
    - 女性
    - 名为 Shin Sawbu
    - 属于 Wareru 王朝
    - 宣称强度为 100
    - 年龄为 60
    - 5 行政能力
    - 4 外交能力
    - 2 军事能力
- 否则：
  - 获得新的摄政议会并由以下人物领导：
    - 女性
    - 名为 Shin Sawbu
    - 属于 Wareru 王朝
    - 宣称强度为 100
    - 年龄为 60
    - 固定 5 行政能力
    - 固定 4 外交能力
    - 固定 2 军事能力

**她与王位不相称。**

- [[PEG_勃固]]：
  - 失去 **10** 威望

### 达磨悉提王

> 事件 ID: `flavor_peg.2`

这条信息可能已不适合当前版本，最后更新于1.31。

---

在信修浮女王不太得意的日子里，她遇见了一位名叫比摘迦诃罗的孟族僧人。这位僧人求得了心灵的开悟，也在世俗世界中通达无碍，故而信修浮女王选择了资助他。比摘迦诃罗对于女王的忠诚无可挑剔，正是他与女王一起策划了逃回勃固的计划，现在他已经成为了女王最亲近的顾问。而女王年事已高，她也日益渴望能够原离开尘世，投入精神世界的怀抱。于是她打算将自己的一位女儿嫁给比摘迦诃罗，尊他为达磨悉提，并奉他为勃固的国王。

---

#### 触发条件

- 该国：
  - 是  [[PEG_勃固]]
  - 有摄政议会，或君主是 Shin Sawbu
  - 没有继承人
- 不是：
  - 年份是1492或更晚

#### 平均发生时间

3 月

---

**达磨悉提应速登王位，刻不容缓。**

- 获得新的君主：
  - 名为 Dhammazedi
  - 属于 Wareru 王朝
  - 宣称强度为 70
  - 年龄至少为 35
  - 固定 5 行政能力
  - 固定 4 外交能力
  - 固定 3 军事能力
- 获得新的继承人：
  - 名为 Binnya Ran
  - 属于 Wareru 王朝
  - 宣称强度为 70
  - 生于1409.1.1
  - 固定 3 行政能力
  - 固定 4 外交能力
  - 固定 5 军事能力

**达磨悉提可以作为我国的继承人。**

- 获得新的继承人：
  - 名为 Dhammazedi
  - 属于 Wareru 王朝
  - 宣称强度为 100
  - 生于1409.1.1
  - 固定 4 行政能力
  - 固定 4 外交能力
  - 固定 3 军事能力

**不能让僧人统治我们。**

- [[PEG_勃固]]：
  - 失去 **10** 威望

## 参考资料

NewPP limit report Cached time: 20240528052611 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.189 seconds Real time usage: 9.534 seconds Preprocessor visited node count: 2243/1000000 Post‐expand include size: 37091/2097152 bytes Template argument size: 19495/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7966.922 1 -total 84.55% 6735.886 1 Template:Version 13.03% 1038.381 2 Template:Event 12.15% 968.157 2 Template:Infobox 7.50% 597.224 5 Template:Option 7.14% 568.546 18 Template:Icon 2.27% 180.848 6 Template:Icon/m 1.48% 117.665 2 Template:SVersion_event 1.19% 94.860 5 Template:Icon/d 1.16% 92.585 5 Template:Icon/a   Saved in parser cache with key wiki-wiki_:pcache:idhash:25330-0!canonical!zh and timestamp 20240528052601 and revision id 84439.
