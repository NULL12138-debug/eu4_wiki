---
type: 事件
title: 威斯特伐利亚事件
version_scope: 1.35+
sources:
  - path: raw/wiki_md/05_事件/威斯特伐利亚事件.md
    lines: 1-114
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: WES
en: Westphalia_events
---

# 威斯特伐利亚事件

以下列出所有与  [[WES_威斯特伐利亚]]相关的事件。

## 威斯特伐利亚事件

脚本代码位于：/Europa Universalis IV/events/Westphalia.txt。

### 威斯特伐利亚

> 事件 ID: `1012`

这条信息可能已不适合当前版本，最后更新于1.35。

---

最初，威斯特伐利亚只是莱茵河东岸建立于 12 世纪的一个小公国。但在中世纪，这一地区越来越重要，其中一些城市，比如明斯特和奥斯纳布吕克，成为了汉萨同盟的成员。

---

#### 触发条件

- 不是：
  - [[WES_威斯特伐利亚]]存在
- 是 革命目标
- 使用一般或历史国家
- 拥有省份吕讷堡 (53)
- 拥有省份奥斯纳布吕克 (56)
- 拥有省份上黑森 (81)
- 拥有省份威斯特法伦 (82)
- 拥有省份明斯特 (86)

#### 平均发生时间

180 月
**修正**

- 拥有省份马格德堡 (52): **×0.95**
- 拥有省份施塔德 (54): **×0.95**
- 拥有省份不伦瑞克 (57): **×0.95**
- 拥有省份拿骚 (83): **×0.95**

---

**支持建立独立的威斯特伐利亚。**

- [[WES_威斯特伐利亚]]:
  - 获得马格德堡 (52)的核心
  - 获得吕讷堡 (53)的核心
  - 获得施塔德 (54)的核心
  - 获得奥斯纳布吕克 (56)的核心
  - 获得不伦瑞克 (57)的核心
  - 获得上黑森 (81)的核心
  - 获得威斯特法伦 (82)的核心
  - 获得拿骚 (83)的核心
  - 获得明斯特 (86)的核心

## 威斯特伐利亚任务事件

脚本代码位于：/Europa Universalis IV/events/Westphalia_missions.txt。

### 宣称威斯特伐利亚

> 事件 ID: `westphalian_mission_events.1`

这条信息可能已不适合当前版本，最后更新于1.35。

---

我们在威斯特伐利亚的野心不断地增长。通过迁都到[82.GetName]，我们可以加强我们对威斯特伐利亚土地的宣称。有些人则认为这是一个糟糕的举动，因为〈Capital.GetName〉一直是我国的行政中心。

---

#### 触发条件

- 无

#### 只触发于

已完成 **「宣称威斯特伐利亚」** 任务

---

**我们必须巩固我们对威斯特伐利亚的宣称。**

- 省份威斯特法伦 (82)：
  - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
  - 失去 **10** 年的分裂主义
  - 转变为与 我国相同的文化
  - 转变为我国的宗教
  - 获得 **2** 基础税收
  - 获得 **2** 基础生产
  - 获得 **1** 基础人力
  - 获得省份修正 **「新首都」** 持续10年，并给予以下效果：
    - **−10%** 本地发展成本

**和伟大的〈Capital.GetName〉相比，[82.GetName]根本不值一提！**

- 省份威斯特法伦 (82)：
  - 获得 **2** 基础税收
  - 获得 **1** 基础生产
  - 获得 **1** 基础人力

NewPP limit report Cached time: 20240529172240 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.153 seconds Real time usage: 10.526 seconds Preprocessor visited node count: 1408/1000000 Post‐expand include size: 29283/2097152 bytes Template argument size: 14464/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 9558.227 1 -total 80.87% 7729.488 1 Template:Version 16.34% 1561.646 2 Template:Event 15.61% 1492.304 2 Template:Infobox 11.54% 1102.722 3 Template:Option 9.11% 870.572 7 Template:Parse_icon 6.87% 657.076 9 Template:Icon 2.42% 231.445 2 Template:Icon/m 1.67% 159.510 2 Template:SVersion_event 1.57% 150.161 2 Template:Ambox   Saved in parser cache with key wiki-wiki_:pcache:idhash:7416-0!canonical!zh and timestamp 20240529172229 and revision id 100042.
