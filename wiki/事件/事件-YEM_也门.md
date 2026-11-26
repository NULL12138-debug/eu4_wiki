---
type: 事件
title: 也门事件
version_scope: 1.36+
sources:
  - path: raw/wiki_md/05_事件/也门事件.md
    lines: 1-242
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: YEM
en: Yemeni_events
---

# 也门事件

这是使用[[任务-YEM_也门]]的国家的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorYEM.txt。

## 控制也门资产

> 事件 ID: `flavor_YEM.1`

这条信息可能已不适合当前版本，最后更新于1.36。

---

几十年来，也门的商人一直和北方的霍尔木兹寡头们竞争。通过最近的征服和其他政策，我们成功地将他们赶出市场，牢固地确立了我们对东南阿拉伯的主导地位。从此以后，财富将不再从亚丁流向北方，而将保留在我们国家和我们商人的宝库中。

---

### 触发条件

- 无

#### 只触发于

Completing the **「击败霍尔木兹」** mission

---

**我们的计划中没有他们的位置！**

- 获得 **+30** 力量投射
- *Tooltip: 「 」*
- 亚丁湾贸易节点：
  - 我国获得贸易修正 **「消除竞争」** （**+100** 点数）游戏结束
- *Tooltip: 「 」*
- 获得等同于 60 海军传统时所招募的 海军上将

### 征服索马里海岸

> 事件 ID: `flavor_YEM.2`

这条信息可能已不适合当前版本，最后更新于1.36。

---

索马里海岸已被我们的先头部队占领。我们的旗帜正在被征服的城市上空飘扬，而且我们正慢慢赢得当地人的信任，提升地区贸易。当然，如果愿意，我们可以尝试对当地的熏香生产征税，来使我们的国库迅速增加，但这同时会损害索马里人民的信任。

---

#### 触发条件

- 无

#### 只触发于

Completing the **「穿过门扉」** mission

---

**重点开发乳香贸易。**

- 获得 **20** years of 生产 income from provinces which fulfill the following conditions:
  - 生产 熏香

**让我们确保整合索马里。**

- 获得**「索马里」**作为相容文化。如果文化已经是相容文化或已超出文化上限的话，获得 **100** 外交点数作为替代。

### 也门咖啡的秘密

> 事件 ID: `flavor_YEM.3`

这条信息可能已不适合当前版本，最后更新于1.36。

---

由于其独特性，阿拉比卡咖啡在全球范围内广为人知。人们认为其中含有一些独特的成分。这大大增加了全球对咖啡的需求，尤其是对我们这个地区生产的咖啡的需求。

---

#### 触发条件

- 无

#### 只触发于

Completing the **「咖啡垄断」** mission

---

**好消息！**

- The price of 咖啡 changes **+25%** due to **「也门咖啡的秘密」** for 游戏结束

### 延期垄断咖啡

> 事件 ID: `flavor_YEM.4`

这条信息可能已不适合当前版本，最后更新于1.36。

---

〈Monarch.GetTitle〉对咖啡种植特许已经到期。许多〈Get商人Name〉想要得知我们是否会延续这一善政，或是结束它。

---

#### 触发条件

- 无

#### 只触发于

When the following estate privilege can be revoked: **「垄断咖啡」**

---

#### 立即生效

- Remove estate privilege modifier for **「垄断咖啡」**

---

**延长垄断权期限。**

- Reapply estate privilege **「垄断咖啡」**

**现在不行。**

- *Tooltip: 「我们将能够剥夺垄断咖啡的阶层特权。」*
- 潜在效果：
  - 所有拥有的省份：
    - 仅限于：
      - 生产 咖啡
    - Apply estate privilege modifier for **「垄断咖啡」**

### 神圣教义

> 事件 ID: `flavor_YEM.5`

这条信息可能已不适合当前版本，最后更新于1.36。

---

毫无疑问，我们的〈GovernmentName〉受到了宗教扩张主义的影响。有人说我们应该采取更加积极的态度，指责更多的邻国背信弃义，而另一些人则认为我们应该专注于植入一个能够流传数百年的信息。

---

#### 触发条件

- 无

#### 只触发于

Completing the **「驱逐逊尼派」** mission

---

**我们需要的是一种积极主动的态度。**

- *Tooltip: 「升级「圣战制裁」封建神权制互动，将获得整个地区的宣称，而非是单个省份。」*
- 设置国家 flag `YEM_sanction_holy_war_claims_areas_flag`

**我们必须承认穆斯林在我们边境之外所面临的迫害。**

- *Tooltip: 「升级「圣战制裁」封建神权制互动，将给予省份的永久宣称。」*
- 设置国家 flag `YEM_sanction_holy_war_claims_permanent_flag`

### 受迫害者的避难所

> 事件 ID: `flavor_YEM.6`

这条信息可能已不适合当前版本，最后更新于1.36。

---

凭借我们接纳宗教少数派和难民的能力，〈GetName〉已成为许多什叶派穆斯林的安全庇护所，其中许多人甚至不属于宰德派。许多学者认为我们应该尝试邀请许多遵循贾法里派或伊斯玛仪派教义的学者，以期转化他们的领导者。相反，也有许多人主张我们应该让更多人进入我们的国家，以寻求更好的生活。

---

#### 触发条件

- 无

#### 只触发于

Completing the **「宰德派霸业」** mission

---

**欢迎一切什叶派信士！**

- *Tooltip: 「升级「邀请国外少数族群」封建神权制互动，将会使得国家随机获得共计5发展度。」*
- 设置国家 flag `YEM_invite_minorities_distribute_5_dev_flag`

**赢得学者的支持。**

- *Tooltip: 「升级「邀请国外少数族群」封建神权制互动，我们将获得一个-75.0%花费的什叶派神学家，其文化为随机什叶派省份文化。」*
- 设置国家 flag `YEM_invite_minorities_theologian_flag`

### 教会地产

> 事件 ID: `flavor_YEM.7`

这条信息可能已不适合当前版本，最后更新于1.36。

---

我国有许多领土属于〈Get教士Name〉。其中大部分土地甚至没有完全被利用，而是作为一种加强个人权力和影响政治的手段。我们完全有权从他们手中夺取这些领土。

---

#### 触发条件

- 无

#### 只触发于

Completing the **「改建逊尼派清真寺」** mission

---

**夺取城市中未使用的财产！**

- *Tooltip: 「升级「没收教会地产」封建神权制互动，其将给予+10.0%全国税收修正，同时拥有清真寺以及更高级建筑的省份将获得额外-10.0%本地建造花费。」*
- 设置国家 flag `YEM_seize_clerical_holdings_every_temple_provinces_flag`

**优先考虑其他领土。**

- *Tooltip: 「升级「没收教会地产」封建神权制互动，其将从〈Get教士Name〉阶层手中没收5.0%的领地为王冠领地。」*
- 设置国家 flag `YEM_seize_clerical_holdings_clergy_crownland_flag`

## 参考资料

NewPP limit report Cached time: 20240527073705 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.319 seconds Real time usage: 9.398 seconds Preprocessor visited node count: 2440/1000000 Post‐expand include size: 69594/2097152 bytes Template argument size: 33744/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7933.580 1 -total 82.26% 6526.292 1 Template:Version 16.07% 1275.088 7 Template:Event 14.80% 1174.219 7 Template:Infobox 7.90% 626.841 12 Template:Option 6.27% 497.169 6 Template:Icon 2.73% 216.579 7 Template:SVersion_event 2.05% 162.785 7 Template:Ambox 1.93% 152.987 1 Template:Icon/m 1.57% 124.837 7 Template:Ambox/core   Saved in parser cache with key wiki-wiki_:pcache:idhash:30123-0!canonical!zh and timestamp 20240527073655 and revision id 101645.
