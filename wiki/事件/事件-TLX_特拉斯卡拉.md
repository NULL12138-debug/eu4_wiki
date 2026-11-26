---
type: 事件
title: 特拉斯卡拉事件
version_scope: 1.30+
sources:
  - path: raw/wiki_md/05_事件/特拉斯卡拉事件.md
    lines: 1-97
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: TLX
en: Tlaxcala_events
---

# 特拉斯卡拉事件

这是  [[TLX_特拉斯卡拉]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorTLX.txt。

## 荣冠战争

> 事件 ID: `flavor_tlx.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

阿兹特克人以令人生厌的战争方式而闻名。他们喜欢活捉敌人而不是杀死他们。这从阿兹特克的皇家顾问特拉卡埃莱尔发起第一次荣冠战争时就开始了。他下令将所有俘虏献祭以取悦给阿兹特克降下饥荒之灾的众神。这种传统依然延续着，即使我们的国家也畏惧与阿兹特克作战。因为在战斗中被俘虏将只意味着一件事——被献祭给他们渴望鲜血的众神。

---

### 触发条件

- 是  [[TLX_特拉斯卡拉]]
-
  ```
  knows_country = AZT
  ```
- 至少满足之一：
  - 拥有与  [[AZT_阿兹特克]]的和约
  -
    ```
    is_rival = AZT
    ```
  - 任意核心省份：
    - 是（该国）的核心
    - [[AZT_阿兹特克]]拥有该省份

### 平均发生时间

64 月

---

**抢夺他们的土地和人，烧毁他们的领地！**

- 获得对 [[AZT_阿兹特克]]的宣战理由 边境摩擦 24 个月

**原谅他们**

- [[AZT_阿兹特克]]获得对该国的观点修正 **“弥补关系”**

## 劳呼科传奇

> 事件 ID: `flavor_tlx.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

名为特拉尔维科莱的特拉斯卡拉战士被阿兹特克抓住了！直到现在我们才得知关于他命运的消息。阿兹特克的统治者被特拉尔维科莱的勇敢所打动并下令释放了他。特拉尔维科莱拒绝了国王的好意并要求接受和其他俘虏一样的命运。阿兹特克国王提议让他带领一支即将出发前去击退塔拉斯卡人的军队。特拉尔维科莱接受了，以期能在接下来的战斗中获得荣耀的死亡。尽管塔拉斯卡军队在绝望中进行了激烈的抵抗，特拉尔维科莱还是击败了他们并带着战利品和俘虏返回了阿兹特克。尽管阿兹特克国王试图说服他，但特拉尔维科莱即不愿意接受军队统帅的位置，也不愿意返回特拉斯卡拉。因为前者将会是对祖国的背叛，而后者则将是对他荣耀的玷污。特拉尔维科莱最终得到了他想要的，他被绑在角斗士之石上以战斗的方式献祭给众神。八个战士一个接一个的攻击特拉尔维科莱，但都被他击败了。第九个战士成功地击晕了他，特拉尔维科莱被以献祭仪式的方式处决。

---

### 触发条件

- 是  [[TLX_特拉斯卡拉]]
-
  ```
  knows_country = AZT
  ```
- 至少满足之一：
  - 拥有与  [[AZT_阿兹特克]]的和约
  -
    ```
    is_rival = AZT
    ```
  - 任意核心省份：
    - 是（该国）的核心
    - [[AZT_阿兹特克]]拥有该省份

### 平均发生时间

100 月

---

**他将被历史铭记。**

- 获得 **15** 威望

NewPP limit report Cached time: 20240527132227 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.042 seconds Real time usage: 9.749 seconds Preprocessor visited node count: 1156/1000000 Post‐expand include size: 28091/2097152 bytes Template argument size: 14119/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 110/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 8793.740 1 -total 88.57% 7788.758 1 Template:Version 8.02% 705.560 2 Template:Event 7.21% 633.644 2 Template:Infobox 2.43% 213.484 9 Template:Flag 2.19% 192.469 2 Template:SVersion_event 1.72% 151.663 3 Template:Option 1.24% 109.461 2 Template:Ambox 1.14% 100.272 6 Template:Country_data_阿兹特克 0.93% 81.868 1 Template:Icon   Saved in parser cache with key wiki-wiki_:pcache:idhash:6996-0!canonical!zh and timestamp 20240527132217 and revision id 70387.
