---
type: 事件
title: 里加事件
version_scope: 1.34+
sources:
  - path: raw/wiki_md/05_事件/里加事件.md
    lines: 1-705
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: RIG
en: Rigan_events
---

# 里加事件

这是  [里加](https://www.eu4cn.com/wiki/%E9%87%8C%E5%8A%A0)的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorRIG.txt。

## 征服条顿骑士团

> 事件 ID: `flavor_rig.1`

这条信息可能已不适合当前版本，最后更新于1.34。

---

The following description is used if:

- Religion is Catholic

- *条顿骑士团已经守卫了我们南方的普鲁士地区很长时间。刚开始，他们被教宗派遣至此，来转化定居此地的异教徒们，但他们早已失去了作用，在袭击和骚扰与他们有共同信仰的同胞的过程中作贱自己。

按照教宗的意愿，这些放荡不羁的迷失灵魂已经被带回了美德与真正的天主教之道。他们的服役将会大大帮助我们和罗马教廷自身。*

The following description is used if:

- None of:
  - Religion is Catholic

- *条顿骑士团已经守卫了我们南方的普鲁士地区很长时间。刚开始，他们被教宗派遣至此，来转化定居此地的异教徒们，但他们早已失去了作用，在袭击和骚扰与他们有共同信仰的同胞的过程中作贱自己。

尽管我们在宗教方面存在差异，并且在神性与信仰方面存在分歧，但我们必须承认他们作为优秀战士的经验和专长。或许，严格约束他们是更为明智且谨慎的选择……*

---

### 触发条件

- 无

#### 只触发于

Completing the *“Punish the Teutonic Order”* mission

---

**他们将会在战场上证明自己。**

- Add  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2) as a historical friend
- [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2):
  - Ruler dies
  - If:
    - Limited to:
      - Has an heir
    - Heir dies
  - Add Our country as a historical friend
- Gain **25** prestige

### 里加影响力日益衰落

> 事件 ID: `flavor_rig.2`

这条信息可能已不适合当前版本，最后更新于1.34。

---

长久以来，我们被〈Overlord.Capital.GetCapitalName〉的宫廷所束缚。西波罗的海岸最近发生的事件则让我们的前宗主失去其对我们国内事务的掌握。通过我们最近的独立，上帝希望我们战胜一度强大的〈Overlord.GetName〉。

---

#### 触发条件

- Has country modifier *“Knights of Riga”*
- At least one of:
  - Is independent or a tributary
  - All of:
    - The country is *or* was  [[LIV_利沃尼亚骑士团]]
    - Overlord:
      - None of:
        - Has country modifier *“Masters of the Livonian Order”*
  - All of:
    - The country is *or* was  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)
    - Overlord:
      - None of:
        - Has country modifier *“Masters of the Teutonic Order”*

#### 平均发生时间

1 month

---

**愿我们不再向另一个野心勃勃的征服者祈祷！**

- Remove country modifier *"Knights of Riga"*

### 往昔的力量

> 事件 ID: `flavor_rig.3`

这条信息可能已不适合当前版本，最后更新于1.34。

---

最近我们领土上的失败，以及我们对普鲁士威权的逐渐衰微，导致闻名遐迩的条顿骑士团脱离我们的掌控。这一事态发展导致许多人认为末日将近，我们的敌人将从四面八方侵犯我国疆界……

---

#### 触发条件

- Has country modifier *“Masters of the Teutonic Order”*
- None of:
  - Any subject:
    - The country is *or* was  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)

#### 平均发生时间

1 month

---

**我们能挺过来吗？**

- Remove country modifier *"Masters of the Teutonic Order"*

### 领土流失

> 事件 ID: `flavor_rig.4`

这条信息可能已不适合当前版本，最后更新于1.34。

---

最近我们领土上的失败，以及我们对利沃尼亚威权的逐渐衰微，导致闻名遐迩的利沃尼亚骑士团脱离我们的掌控。这一事态发展导致许多人认为末日将近，我们的敌人将从四面八方侵犯我国疆界……

---

#### 触发条件

- Has country modifier *“Masters of the Livonian Order”*
- None of:
  - Any subject:
    - The country is *or* was  [[LIV_利沃尼亚骑士团]]

#### 平均发生时间

1 month

---

**未来充满了不确定性……**

- Remove country modifier *"Masters of the Livonian Order"*

### *（无事件标题）*

> 事件 ID: `flavor_rig.5`

这条信息可能已不适合当前版本，最后更新于1.34。

---

（该事件是隐藏事件，没有文本描述。）

---

#### 触发条件

- 无

#### 只触发于

(please describe trigger here)

---

#### 立即生效

- Hidden effect:
  - Export Our country's internal variable `monthly_income` to `rig_money_to_transfer`
  - Multiply variable `rig_money_to_transfer` by 3

---

**(Dummy option for hidden event)**

-
  ```
  transfer_treasury
  ```
  -
    ```
    giver = ROOT
    ```
  -
    ```
    taker = FROM
    ```
  -
    ```
    variable = rig_money_to_transfer
    ```

### 解散主教区

> 事件 ID: `flavor_rig.6`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们的军队准备强行解散利沃尼亚联盟中的一方。问题是：要对哪一个主教区动手？

---

#### 触发条件

- 无

#### 只触发于

Taking the decision *“Dissolve Livonian Bishopric”*

---

选择条件

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Dorpat”* estate privilege
- Dorpat (1834) is owned by the country or or its non-tributary subjects

**多尔帕特主教区一直是我们的眼中钉。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Dorpat”*
- Clergy loses **10** loyalty
- Province Dorpat (1834):
  - Religious rebels (size 3) with the religion of this province, rise in revolt
- Gain **15** absolutism

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Ösel-Wiek”* estate privilege
- Ösel (35) is owned by the country or or its non-tributary subjects

**我们必须粉碎厄塞尔主教区。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Ösel-Wiek”*
- Clergy loses **10** loyalty
- Province Ösel (35):
  - Religious rebels (size 3) with the religion of this province, rise in revolt
- Gain **15** absolutism

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Courland”* estate privilege
- Goldingen (39) is owned by the country or or its non-tributary subjects

**是时候结束库尔兰主教区了。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Courland”*
- Clergy loses **5** loyalty
- Province Goldingen (39):
  - Religious rebels (size 2) with the religion of this province, rise in revolt
- Gain **10** absolutism

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Reval”* estate privilege
- Reval (36) is owned by the country or or its non-tributary subjects

**雷瓦尔主教必须屈从我们。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Reval”*
- Province Reval (36):
  - Religious rebels (size 1) with the religion of this province, rise in revolt
- Gain **5** absolutism

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - At least one of:
    - Has the *“Bishopric of Dorpat”* estate privilege
    - Has the *“Bishopric of Ösel-Wiek”* estate privilege
    - Has the *“Bishopric of Courland”* estate privilege
    - Has the *“Bishopric of Reval”* estate privilege
- None of:
  - Dorpat (1834) is owned by the country or or its non-tributary subjects
- None of:
  - Ösel (35) is owned by the country or or its non-tributary subjects
- None of:
  - Goldingen (39) is owned by the country or or its non-tributary subjects
- None of:
  - Reval (36) is owned by the country or or its non-tributary subjects

**我们无力解散任何主教区……**

(Nothing)

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - None of:
    - At least one of:
      - Has the *“Bishopric of Dorpat”* estate privilege
      - Has the *“Bishopric of Ösel-Wiek”* estate privilege
      - Has the *“Bishopric of Courland”* estate privilege
      - Has the *“Bishopric of Reval”* estate privilege

**什么主教区？**

(Nothing)

---

### 购买主教区

> 事件 ID: `flavor_rig.7`

这条信息可能已不适合当前版本，最后更新于1.34。

---

利沃尼亚联盟让我们在库尔兰、利沃尼亚和爱沙尼亚的土地上难以施政。幸运的是，这些主教都不是他们自命的圣徒，都愿意出售土地给我们。

---

#### 触发条件

- 无

#### 只触发于

Taking the decision *“Purchase Livonian Bishopric”*

---

选择条件

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Dorpat”* estate privilege
- Dorpat (1834) is owned by the country or or its non-tributary subjects

**多尔帕特主教区一直是我们的眼中钉。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Dorpat”*
- Clergy loses **10** loyalty
- Lose ducats equal to **4** years of income

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Ösel-Wiek”* estate privilege
- Ösel (35) is owned by the country or or its non-tributary subjects

**我们必须买下厄塞尔主教区。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Ösel-Wiek”*
- Clergy loses **10** loyalty
- Lose ducats equal to **2** years of income

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Courland”* estate privilege
- Goldingen (39) is owned by the country or or its non-tributary subjects

**是时候结束库尔兰主教区了。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Courland”*
- Clergy loses **5** loyalty
- Lose ducats equal to **1** years of income

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - Has the *“Bishopric of Reval”* estate privilege
- Reval (36) is owned by the country or or its non-tributary subjects

**雷瓦尔的主教会喜欢这笔钱的。**

- [[LIV_利沃尼亚骑士团]]:
  - Remove the estate privilege *“Bishopric of Reval”*
- Lose ducats equal to **0.5** years of income

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - Is a subject of Our country
  - At least one of:
    - Has the *“Bishopric of Dorpat”* estate privilege
    - Has the *“Bishopric of Ösel-Wiek”* estate privilege
    - Has the *“Bishopric of Courland”* estate privilege
    - Has the *“Bishopric of Reval”* estate privilege
- None of:
  - Dorpat (1834) is owned by the country or or its non-tributary subjects
- None of:
  - Ösel (35) is owned by the country or or its non-tributary subjects
- None of:
  - Goldingen (39) is owned by the country or or its non-tributary subjects
- None of:
  - Reval (36) is owned by the country or or its non-tributary subjects

**我们无力解散任何主教区……**

(Nothing)

---

**满足则可用**：

- [[LIV_利沃尼亚骑士团]]:
  - None of:
    - At least one of:
      - Has the *“Bishopric of Dorpat”* estate privilege
      - Has the *“Bishopric of Ösel-Wiek”* estate privilege
      - Has the *“Bishopric of Courland”* estate privilege
      - Has the *“Bishopric of Reval”* estate privilege

**什么主教区？**

(Nothing)

---

### 神圣罗马帝国中的一席？

> 事件 ID: `flavor_rig.9`

这条信息可能已不适合当前版本，最后更新于1.34。

---

波罗的海的局势十分严峻。我们的邻国——来自利沃尼亚和普鲁士的骑士团已然和南方的波兰和立陶宛进行了长达数十年的斗争。为了未来的发展，我们不能放任这种地区不确定性继续下去。为此，我们可以派遣皇家使者前往皇帝的殿堂，请求加入他们庇护下的防御联盟。鉴于加入帝国意味着放弃一部分自治权、接受帝国法律和管辖的约束，议院之中讨论纷纭。

---

#### 触发条件

- 无

#### 只触发于

Completing the *“Contact the Emperor”* mission

---

**我们将加入帝国！**

- Province joins the Holy Roman Empire

**尽管说去吧，我们不会加入帝国。**

- Gain **10** prestige

### 宗教亦生意

> 事件 ID: `flavor_rig.10`

这条信息可能已不适合当前版本，最后更新于1.34。

---

尽管信仰是并将永远是我们政府的驱动力，但很明显，我们的社会具有财阀的性质。所有阶级的商人都出售耶稣受难像，这些声称是主亲自祝福的物品，当然，首先是为了赎罪而出售这些物品。
宗教也是生意——如果我们拥抱以其为中心的商业与贸易，就能从中受益。

---

#### 触发条件

- 无

#### 只触发于

- Completing the *“Compete with the Swedes”* mission
- Completing the *“Papal Embassy”* mission
- Completing the *“Trade Presence in Lübeck”* mission

---

#### 立即生效

- Hidden effect:
  - Unlock the *“Blessed Plutocracy”* government reform

---

**当然，主会应允我们这样做。**

- Unlock the *“Blessed Plutocracy”* government reform
- If:
  - Limited to:
    - None of:
      - Government is theocracy
  - Change government to theocracy
- Enact government reform Blessed Plutocracy

**这是渎神！主的怜悯不能当做商贾牟利的手段！**

- Hidden effect:
  - Unlock the *“Blessed Plutocracy”* government reform
- Gain **50** government reform progress
- Gain **50** papal influence
- 若该国的稳定度小于 **+3**
- 则获得 **1** 稳定度
- 否则获得 **50** 行政点数
- Burghers gains **20** loyalty

### 宗教亦生意

> 事件 ID: `flavor_rig.11`

这条信息可能已不适合当前版本，最后更新于1.34。

---

宗教改革冲击了我们的国家，我们已经决定抛弃天主教会的邪恶和贪腐。但是，即使是像我们一样狂热的国家都必须承认来自异端赎罪券的经济收入。〈Monarch.GetTitle〉的顾问们建议我们应该继续关注商业和贸易——不是为了个人利益，而是为了宗教改革的大业。

---

#### 触发条件

- 无

#### 只触发于

- Completing the *“Compete with the Swedes”* mission
- Completing the *“Papal Embassy”* mission
- Completing the *“Trade Presence in Lübeck”* mission

---

#### 立即生效

- Hidden effect:
  - Unlock the *“Blessed Plutocracy”* government reform

---

**顾问们说的有道理。**

- Unlock the *“Salvific Plutocracy”* government reform
- If:
  - Limited to:
    - None of:
      - Government is theocracy
  - Change government to theocracy
- Enact government reform Salvific Plutocracy

**那我们还比天主教高明在哪里呢？不，我们忠于宗教改革。**

- Hidden effect:
  - Unlock the *“Salvific Plutocracy”* government reform
- 若该国的稳定度小于 **+3**
- 则获得 **1** 稳定度
- 否则获得 **50** 行政点数
- Gain **100** government reform progress
- Burghers gains **20** loyalty

### 汉萨同盟的解体？

> 事件 ID: `flavor_rig.12`

这条信息可能已不适合当前版本，最后更新于1.34。

---

麻烦的时代已经出现在我们面前！由于其自身力量的影响力的增长，我们同盟的成员已经失去了对我们领导权的信任。他们变得如此厚颜无耻，以至于今天上午一个来自里加的使团要求我们结束商业协议，否则就将面对可怕的后果！

---

#### 触发条件

- 无

#### 只触发于

Completing the *“Break the Hansa”* mission

---

#### 立即生效

- Hidden effect:
  - FROM:
    - Save as global event target named `rigan_trade_league`

---

**我们必须接受……**

- Hidden effect:
  - Every known country:
    - Limited to:
      - Is *not* the leader of a trade league
      - Is in the same trade league as Our country
      - None of:
        - Is [From]
    - Set country flag `former_hansa_member`
- If:
  - Limited to:
    - Prestige is at least **−30**
  - Hidden effect:
    - Lose **200** prestige
    - Gain **30** prestige
- Every known country:
  - Limited to:
    - Country flag `former_hansa_member` is set
  - Trigger country event *“Merchant Crossroads?”* in 3 days

**除非从我冰冷的尸体上踏过去！**

- Gain country modifier *“Disaster of the Hansa”* for 50 years, giving the following effects:
  - **−33%** Trade efficiency
  - **−20%** Global trade power

### 商人的十字路口？

> 事件 ID: `flavor_rig.13`

这条信息可能已不适合当前版本，最后更新于1.34。

---

吕贝克商人们日益减少的影响力给了里加城崛起的机会。通过发挥其不断增长的影响力，里加的商人们成功迫使汉萨同盟解体，要求其前成员加入他们现在领导的贸易同盟。无论我们决定加入还是走自己的路，一股不确定的感觉弥漫在空气中……

---

#### 触发条件

- 无

#### 只触发于

The event *“The Dissolution of the Hanseatic League?”* option *“We must accept...”*

---

**里加和吕贝克没什么区别，钱就是钱！**

- Event target `rigan_trade_league`:
  -
    ```
    join_trade_league = ROOT
    ```
- [From] gains opinion modifier *“离开汉萨同盟”* （ **−100** 观点 / **+2** 年度衰减） towards this country

**这是什么过时的愚人节笑话吗？**

- [From] gains opinion modifier *“留在汉萨同盟”* （ **+100** 观点 / **−2** 年度衰减） towards this country

---

#### 选择任意选项后的效果

- Clear country flag `former_hansa_member`

## 脚注

NewPP limit report Cached time: 20240527051306 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 2.003 seconds Real time usage: 6.827 seconds Preprocessor visited node count: 8923/1000000 Post‐expand include size: 196317/2097152 bytes Template argument size: 108951/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 152/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 5147.326 1 -total 57.21% 2944.564 1 Template:Version 40.01% 2059.632 12 Template:Event 39.44% 2030.289 12 Template:Infobox 31.23% 1607.615 27 Template:Option 20.16% 1037.751 2 Template:Opinion_modifier 8.26% 424.930 30 Template:Icon 3.87% 199.348 12 Template:SVersion_event 2.69% 138.255 27 Template:Flag 2.68% 137.962 12 Template:Ambox   Saved in parser cache with key wiki-wiki_:pcache:idhash:28752-0!canonical!zh and timestamp 20240527051300 and revision id 94512.
