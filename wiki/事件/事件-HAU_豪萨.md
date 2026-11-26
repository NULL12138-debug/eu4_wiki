---
type: 事件
title: 豪萨事件
version_scope: 1.32+
sources:
  - path: raw/wiki_md/05_事件/豪萨事件.md
    lines: 1-196
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: HAU
en: Hausa_events
---

# 豪萨事件

这是  [[HAU_豪萨]]及其它豪萨文化国家的全部趣味事件列表；这些事件均是在完成某项豪萨任务后触发的。脚本代码位于：/Europa Universalis IV/events/flavorHAU.txt。

## 援军请求

> 事件 ID: `flavor_hau.1`

这条信息可能已不适合当前版本，最后更新于1.32。

---

豪萨的城市各自为政，外交手段被置若罔闻。只有一种途径能统一我们的人民：武力！
现在只有一个问题：敌对的城邦正纠集盟友进行自卫。我们如果想发动有效的进攻，就需要自己的军事援助。在这个问题上，我们应该向我们的盟友寻求帮助。

---

### 触发条件

- 无

#### 只触发于

Completing the *“建立同盟”* mission

---

#### 立即生效

- 潜在效果：
  - 随机一个盟友：
    - 保存事件目标名为 `first_ally`
  - 随机一个盟友：
    - 仅限于：
      - 不是：
        - 是 事件目标`first_ally`
    - 保存事件目标名为 `second_ally`

---

**这计划不错。**

- 事件目标 `first_ally`：
  - 触发国家事件 *“〈GetName〉向我们寻求军事援助”*
- 事件目标 `second_ally`：
  - 触发国家事件 *“〈GetName〉向我们寻求军事援助”*

**求援？绝不可能！**

- 获得 **80** 军事点数

### 〈GetName〉向我们寻求军事援助

> 事件 ID: `flavor_hau.2`

这条信息可能已不适合当前版本，最后更新于1.32。

---

〈GetName〉〈GovernmentName〉野心勃勃：他们意图统一豪萨诸国，终结城邦之间的纷争。然而由于国力有限，他们缺乏达成这一目标的人力。来自〈GetName〉的大使最近到访了我国宫廷，请求给予军事援助，以帮助他们达成这一壮志。他们的不自量力显然十分可笑，但如果〈GetName〉真有机会成为地区强国，这也不失为一笔有价值的投资……

---

#### 触发条件

- 无

#### 只触发于

- The event *“援军请求”* option *“这计划不错。”*
- The event *“援军请求”* option *“这计划不错。”*

---

**为了帮助一个国家实现理想，几个士兵算什么？**

- 前者
  - 触发国家事件 *“来自〈GetName〉的人力抵达了！”*
- 失去 **25** 军事点数
- 失去 **1 000** 人力
- [From]获得对该国的观点修正 *“给予我们军事援助”* （ **+50** 观点 / **−1** 年度衰减）
- 获得 **10** 对 [From]的信任

**这不过是白白牺牲〈GetAdjective〉人的命。**

- 前者
  - 触发国家事件 *“〈GetName〉拒绝援助我们！”*
- [From]获得对该国的观点修正 *“拒绝帮助我国”* （ **−50** 观点 / **+1** 年度衰减）
- 获得 **10** 对 [From]的信任

### 来自〈GetName〉的人力抵达了！

> 事件 ID: `flavor_hau.3`

这条信息可能已不适合当前版本，最后更新于1.32。

---

好消息！我们的请求得以同意，〈GetAdjective〉派遣了他们最好的1000个人来协助我们的战斗！

---

#### 触发条件

- 无

#### 只触发于

The event *“〈GetName〉向我们寻求军事援助”* option *“为了帮助一个国家实现理想，几个士兵算什么？”*

---

**好极了。**

- 获得 **15** 陆军传统
- 获得 **1 000** 人力

### 〈GetName〉拒绝援助我们！

> 事件 ID: `flavor_hau.4`

这条信息可能已不适合当前版本，最后更新于1.32。

---

尽管我们在外交上尽力了，但〈GetName〉这帮懦夫仍无视援助我们光荣战争的任何理由！很明显，他们不值得当我们的盟友。

---

#### 触发条件

- 无

#### 只触发于

The event *“〈GetName〉向我们寻求军事援助”* option *“这不过是白白牺牲〈GetAdjective〉人的命。”*

---

**〈GetAdjective〉人都下地狱去吧！**

- 获得 **20** 军事点数

### 富拉尼穆斯林学者

> 事件 ID: `flavor_hau.5`

这条信息可能已不适合当前版本，最后更新于1.32。

---

据传，富拉尼人正在经历一场宗教革命。虽然谣言难信，但〈Capital.GetName〉的一位富拉尼穆斯林学者突发灵感，想在我国组织一次改革。他有力的宣扬和他的个人魅力使我们一些民众受到感染，但西方圣战的成果仍不明了，这让他无法走得更远。尽管如此，这位学者如此受欢迎，以致富拉尼文化在我国一度非常流行——这一事件甚至使我们最睿智的顾问也感到困惑。

---

#### 触发条件

- 无

#### 只触发于

Completing the *“与富拉尼的联系”* mission

---

**不知道是好是坏……**

- 如果：
  - 仅限于：
    - 不是：
      - 富拉尼 是已接受的文化
    - 至少满足之一：
      - 不是：
        - 政府等级至少为 帝国
      - 全部：
        - 不是：
          - 文化属于萨赫勒文化组
        - 政府等级至少为 帝国
  - 获得富拉尼作为可接受的文化
- 否则：
  - 获得 **50** 外交点数
- 获得 3 级神学家 顾问 (75% cheaper to employ)

## 参考资料

NewPP limit report Cached time: 20240527162944 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.509 seconds Real time usage: 10.375 seconds Preprocessor visited node count: 2917/1000000 Post‐expand include size: 55881/2097152 bytes Template argument size: 27072/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 8600.502 1 -total 69.89% 6010.864 1 Template:Version 27.84% 2394.775 5 Template:Event 27.24% 2342.503 5 Template:Infobox 23.21% 1995.821 7 Template:Option 17.34% 1491.546 2 Template:Opinion_modifier 5.28% 454.250 13 Template:Icon 1.75% 150.586 7 Template:Icon/m 1.69% 145.234 5 Template:SVersion_event 1.13% 97.612 1 Template:Icon/a   Saved in parser cache with key wiki-wiki_:pcache:idhash:26702-0!canonical!zh and timestamp 20240527162934 and revision id 88261.
