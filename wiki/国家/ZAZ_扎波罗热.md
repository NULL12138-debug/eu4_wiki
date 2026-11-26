---
type: 国家
title: 扎波罗热
version_scope: 1.35+
sources:
  - path: raw/wiki_md/02_国家/扎波罗热.md
    lines: 1-566
confidence: low
last_compiled: 2026-11-22
tag: ZAZ
en: Zaporozhie
---

# 扎波罗热

![Zaporozhie.png](../../images/thumb/8/80/Zaporozhie.png/330px-Zaporozhie.png)

**扎波罗热**

**政府等级**：公国

**主流文化**：鲁塞尼亚（东斯拉夫）

**首都**：扎波罗热（Zaporozhia） [283]

**政体**：谢契拉达

**国教**：东正教

**科技组**：游牧科技组

## 扎波罗热的理念

---

**传统**

**+10%** 人力恢复速度
**+25%** 掠夺速度

---

**野心**

**+20%** 全国人力修正

---

**理念**

**迅速扎营**

- **−10%** 发展成本

---

**盖特曼国**

- **−1** 国家叛乱度

---

**大草原骑手**

- **−15%** 陆军损耗

---

**打了就跑**

- **+1** 陆军将领机动

---

**野蛮外交**

- **+100%** 来自侮辱的力量投射

---

**游牧容忍**

- **+25%** 宗教统一度

---

**陆军优先**

- **−10%** 步兵花费
- **−10%** 骑兵花费

**扎波罗热**（英文：**Zaporozhie**）哥萨克酋长国是一个位于[[RUS_俄罗斯|鲁塞尼亚（区域）]]的小国。它从1555年至1647年是  [[POL_波兰]]（之后是  [[PLC_波兰立陶宛联邦]]）的附庸，在经过1648年至1653年的短暂独立后，从1654年开始至1763年为止是  [[RUS_俄罗斯]]的附庸。

## 任务

- **主条目：[[任务-通用_俄罗斯公国]]**

## 成立国家

作为主流文化是鲁塞尼亚的国家，扎波罗热可以成立  [[UKR_鲁塞尼亚]]。扎波罗热事实上是游戏历史剧本中出现的唯一一个文化属于鲁塞尼亚或白俄罗斯的国家。

### 收回鲁塞尼亚的遗产

> 事件 ID: `ruthenian_nation`

这条信息可能已不适合当前版本，最后更新于1.35。

---

几个世纪之前，罗斯人的土地团结在一面旗帜下，定都在传奇般的城市基辅。然而蒙古入侵来临，游牧部族从大草原席卷而来，烧杀抢掠。他们将我们的宫殿和城镇一一踏为平地，连基辅也难逃厄运。在恐惧之中，我们的族人离开了罗斯的平原，向北部的腹地和深林里逃亡。那里就是我们今天所知的俄罗斯。
现在一个全新而倨傲的城市在北部冉冉升起。他们兼并周围的小国，它的统治者构想一个全新的罗斯人的国家。一个中心在莫斯科而非基辅的罗斯。
尽管如此，我们鲁塞尼亚人不会悄无声息地变成历史书中的一页。我们绝不允许冒牌货拿走属于我们父辈的遗产。基辅将迎来新生，我们要将其恢复到昔日的辉煌和荣耀，整个罗斯也将如此。

---

#### 潜在需求

- 使用一般或历史国家
- 从未是[[机制-可成立国家#EGT|结局标签]]国家
- 不是：
  - 国家 flag `formed_ruthenia_flag` 已设置
- 至少满足之一：
  - 由玩家控制
  - **不**在使用自定义国家
- 至少满足之一：
  - 是独立国家或是朝贡国
  - 由玩家控制
- 不是：
  - 是  [[机制-教宗国]]
- 不是：
  - 是  [[机制-神圣罗马帝国]]
- 不是：
  - [[UKR_鲁塞尼亚]]存在
- 至少满足之一：
  - 主流文化是白俄罗斯（东斯拉夫）
  - 主流文化是鲁塞尼亚（东斯拉夫）
  - 主流文化是白俄罗斯（斯拉夫）
  - 主流文化是鲁塞尼亚（斯拉夫）
- 至少满足之一：
  - 由玩家控制
  - 全部：
    - 由AI控制
    - 拥有至少3个非殖民地省份
- **不**是殖民领
- 至少满足之一：
  - **不**是前殖民领国家
  - 全部：
    - 是前殖民领国家
    - 由玩家控制

#### 接受

- 行政科技至少为 10 级
- (THIS) **是**独立国家**或**[[事件-朝贡国]]
- **不**是草原游牧
- **未**处于战争中
- 至少满足之一：
  - 全部：
    - 拥有核心省份基辅
    - 拥有核心省份哈利奇
    - 拥有核心省份沃里尼亚
    - 拥有核心省份扎波罗热
    - 省份基辅：
      - 在直属州中
  - 全部：
    - 拥有核心省份基辅
    - 拥有核心省份扎波罗热
    - 省份基辅：
      - 在直属州中
    - 君主的 外交技能至少为 5

---

#### 效果

- 省份基辅：
  -
    - 如果是[[机制-神圣罗马帝国]]领土但拥有者不是帝国成员
      - 该省份退出帝国
      - 皇帝收到“从帝国移除的省份（Removed provinces from the Empire）”观点修正
      - 帝国权威 **-1**
    - 该省份成为[[机制-首都]]

- 所有省份位于鲁塞尼亚地区：
  - 仅限于：
    - 不是：
      - （该国）拥有该省份
    - 不是：
      - （该国）拥有该省宣称
  - [[UKR_鲁塞尼亚]]获得该省永久宣称
- 所有省份位于红鲁塞尼亚区域：
  - 仅限于：
    - 不是：
      - （该国）拥有该省份
    - 不是：
      - （该国）拥有该省宣称
  - [[UKR_鲁塞尼亚]]获得该省永久宣称
- 获得 **25** 威望
- 国家成为  [[UKR_鲁塞尼亚]]
- 刷新非[[任务-通用_通用]]，获得新[[机制-任务]]
- 如果：
  - 仅限于：
    - 科技组是 游牧
  - 转变科技组至 东欧
  - 转变兵种组至 东欧
- 若不是选帝侯或帝国皇帝，全部省份退出神圣罗马帝国
- 设置政府等级为 帝国
- 如果：
  - 仅限于：
    - 不是革命国家
    - 政体是 君主制
  - 实行政府改革 鲁塞尼亚沙皇国
- 如果：
  - 仅限于：
    - 没有自定义理念
  - 触发国家事件 **“新的国家传统和野心”**

![成立鲁塞尼亚需要拥有全部绿色和黄色省份且为核心；或者拥有全部绿色省份作为核心的同时，有一位 外交技能至少为 5 的统治者。成立鲁塞尼亚后将获得全部阴影省份的永久宣称。](../../images/thumb/6/63/FormRuthenia.png/350px-FormRuthenia.png)

## 谢契拉达政体

谢契拉达（英语：Sich Rada；乌克兰语：Січова Рада；俄语：Сечевая Рада），是扎波罗热哥萨克国家的政府体制。“谢契”（或译“塞契”），是哥萨克部族的营寨、要塞，也是其政治、军事中心的所在；“拉达”是乌克兰语“大会、委员会”的音译。

谢契拉达政府不使用[[机制-阶层]]机制，且可以征召哥萨克骑兵。该政府改革给予以下增益：

- **−20%** 骑兵花费
- **+20%** 骑兵作战能力
- **+50** 行政容量
- **+20%** 骑兵比例

第三罗马

只适用于DLC[[DLC-第三罗马]]激活时。

每年，谢契拉达政府会获得“3 +统治者属性”的特殊君主点数（分别对应 //）。当有100点某种点数后，可以在  [[机制-国家界面#政府|政府界面]]选择相应的互动功能：

- 接收逃亡农奴： 在一个随机省份增加 **1** 发展度，种类随机；使一个随机邻国（优先选择宿敌）获得修正“农奴们投奔哥萨克”，持续10年，具有以下效果：
  - **-10%** 国家税收修正；
- 组建劫掠队：获得修正“劫掠队”，持续10年，具有以下效果：
  - **+1** 敌方损耗
  - **+10%**移动速度；
- 召集哥萨克诸部： **−2** 厌战度, 在首都征召占 20% 陆军上限的[[机制-陆军#哥萨克骑兵|哥萨克骑兵]]。

点数的上限是150；若不使用政体功能，点数会一直累计到150点后便不再增加。

扎波罗热可以通过如下特有决议采用谢契拉达政体：

### 大草原的呼唤

> 事件 ID: `cossack_nation`

这条信息可能已不适合当前版本，最后更新于1.35。

---

我们必须忠实于祖先的传统且以哥萨克的方式统治我们的国家！

---

#### 潜在需求

- 是  扎波罗热
- 不是：
  - 制定了**「谢契拉达」**政府改革
- DLC The Cossacks已激活
- 不是：
  - 是[[事件-中国皇帝]]
- 不是：
  - Is revolutionary

#### 接受

- 稳定度至少为 **0**
- 不是：
  - 政体是dictatorship
- 不是：
  - 制定了**「总统独裁」**政府改革

---

#### 效果

- 如果：
  - 仅限于：
    - 不是：
      - 政体是republic
  - 改变政体为republic
- 实行政府改革 谢契拉达

---

AI决议权重：

- 基础权重：1

## 策略

了解扎波罗热不错的玩法？
+[来写点东西](https://www.eu4cn.com/index.php?title=%E6%89%8E%E6%B3%A2%E7%BD%97%E7%83%AD&action=edit)帮助其他玩家吧！
请记得参考编辑规范。

开局时  扎波罗热可以被  [[LIT_立陶宛]]作为附庸轻松释放。然而，它是一个非常强大的国家，有独特的游戏机制。要完全解锁这些潜能，需要走一条有些不寻常的路。

简而言之，“全翼骑兵+哥萨克骑兵波兰-扎波罗热游牧共和国”策略要求：

1. 以  [[POL_波兰]]开局
2. 尽快从立陶宛南部得到释放扎波罗热作为附庸所需的土地
3. 10年后开始吞并扎波罗热
4. 然后在吞并时将几乎整个波兰的土地喂给这个附庸
5. 当完全吞并时，准备再次释放，然后
6. 释放并扮演  扎波罗热，选择贵族理念组，然后通过决议转为[[机制-共和制#谢契拉达|谢契拉达]]政府改革以解锁游牧理念组
7. 重建波兰并选择波兰国家理念

通过这些步骤意味着玩家可以将一套机制和想法与游戏中的一个国家 扎波罗热结合起来。 它的成功实施将提供…

1. **频繁的共和选举** 通过谢契拉达 共和政府改革可以培养很多666的统治者
2. **焚掠机制** 类似于[[机制-草原游牧]]以便从被征服的领土上提取大量的神力值
3. **不像部落** **那样遭受非平坦地形的惩罚，**最重要的是……
4. **组成100%骑兵、轻骑兵和哥萨克部队** 通过成立  [[POL_波兰]]
5. **无可匹敌的骑兵作战能力** 超过**+110%** 骑兵作战能力 (总共获得 **+20%** 来自谢契拉达，**+30%** 来自波兰 4th 理念 - 翼骑兵, **+25%** 来自游牧理念的奖励, **+15%** 贵族理念 1st 理念 - 贵族骑士, **+20%** 来自一个忠诚的 60%影响力的哥萨克阶层. 这110% 还可以 从**+10%** 质量理念 3rd 理念- 优良马匹进一步提升到140%, 还有两个政策 **+10%** 贵族-间谍 ‘贵族忠诚法案’和**+10%** 游牧-间谍 ‘部落心理战法案’）
6. **Polish mission tree and ideas** gaining access to Poland's powerful military buffs including **+5%** discipline, **+15%** morale, **+25%** manpower and **-0.02** monthly war exhaustion
7. **both Aristocratic and Horde ideas**
8. **Cossacks-government interactions** for free **+1** development or **-2** war exhaustion and can raise **20%** of force limit stacks of cossacks infantry in the capital, all while it ...
9. **benefits of a parliament** gained from its seat allocation bonuses and the buffs from successful parliamentary debates. Typically enacting a parliament will disable the Nobility estate, however, this is offset by Zaporozhie being able to have a Cossacks estate; especially when granting the most powerful Cossack privileges

### 早期游戏

Instead of starting as  [[LIT_立陶宛]] rather start the game as  [[POL_波兰]].

Poland starts the game without a king and there is little it can do but wait for the event *“Successor of Wladyslaw III”* to fire, allowing Poland to form a personal union over Lithuania.

However, do *not* accept this personal union, the player should rather choose a powerful local king instead. This will avoid the elective monarchy government form and its debuffs but most importantly will allow rivalry of Lithuania and gaining claims over its territory.

It is important to take the southern part of Lithuania in order to release  扎波罗热 as a vassal immediately after this first war. It takes ten years to re-annex a vassal so the earlier they are released the better.

Be sure to take an extra steppe province or two east of the Zaporozhien cores to allow Poland access to steppe terrain (which will unlock the  Cossacks Estate to improve Poland's cavalry) as well as a route to war for cash and humiliation with  [[MOS_莫斯科]],  [[GOL_大帐]] and  [[CRI_克里米亚]].

After this critical first phase of releasing Zaporozhie, the player can add key territory to Poland - all with the aim to feed it to its Zaporozhien vassal - but not too much land as it will take longer to annex a vassal too bloated in size. Most of the land acquisition should be left until after the released Zaporozhie has re-formed Poland.

Suggested first stage expansion targets (hence before the release and playing as Zaporozhie and subsequent reforming of Poland) could be:

- immediately take Danzig from rival  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)[[机制-条顿骑士团|Teutonic]] - or wait for the release of  [[DNZ_但泽]] from  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2) who can then choose to become your vassal,
- definitely integrating  [[MAZ_马佐夫舍]] as soon as possible to free up a diplomatic slot,
- possibly the gold province from  [[HUN_匈牙利]] depending on whether  [[HAB_奥地利]] has allied them or not
- taking Silesia from  [[BOH_波希米亚]].
- possibly carving a ring around the eastern border of Lithuania to cut it off from an aggressive  [[MOS_莫斯科]] - this is after all to be the future and rightful territory of Poland's esteemed vassal Zaporozhie.

Continue to grant Polish provinces to Zaporozhie as they get closer to 80%+ annexation progress. Each grant will reduce their liberty desire together with frequently paying off their debt (which can be hastened by forcing them to divert their trade income to Poland). This focus on reduced liberty desire will become more important as their relative size to Poland will continue to grow.

Once nearly all of Poland has been granted to Zaporozhie and they are at 80%+ annexation they can be annexed almost immediately by doing two things:

1. enact the parliament debate 'Create Offices for Vassal Nobles' which gives an instant **−15%** Diplomatic annexation cost (this debate requires at least 2 monarchy subjects that are vassals or a personal union) and
2. granting the 'Nobility Integration Policy' as a privilege to the nobility estate which also grants an instant **−5%** diplomatic annexation cost.

### 早期政治

Politically it may be safe to stay friendly toward and even be allied to  [[HAB_奥地利]] and  [[BOH_波希米亚]] until just before being ready to release and play as  扎波罗热. This will protect a weakened Poland (from generously granting so much land to Zaporozhie and consequently drastically losing force limit after each such grant) from its powerful and aggressive neighbour  [[TUR_奥斯曼]] in the south. These alliances will become even more important should Poland gain  [[MOL_摩尔达维亚]] as a vassal and border state to the Ottomans.

### 早期经济

Setting up the three trade centres around Danzig for the future home trade node of Zaporozhie are essential to building a powerful economy to support the cavalry-heavy troops. For example, developing the flat terrain in Danzig, a 15 development  gem producing Danzig which has embraced the  Renaissance institution will trigger the faceting event within 1MTTH. Inventing faceting creates a *Diamond District* giving Danzig a permanent province modifier of  **+0.5** Local goods produced and  **+15%** Trade value modifier.

While annexing Zaporozhie be sure to set them to divert all their trade income to Poland (the setting can be found in the subject interaction tab) and only grant Zaporozhie the trade centres last, after it has been given all of the non-trade centre provinces. This will allow Poland maximum trade income even while it is shrinking each year (especially in production and taxes) from its generous donations of land to its vassal.

### 剥削波兰来为最终的扎波罗热铺路

Be sure to keep Poland updated on all technology. It is not required to invest in ideas much since all this will be lost on releasing and playing as Zaporozhie.

What will transfer from Poland to newly releasable Zaporozhie are the following:

- **Army tradition** - hence fight many continual battles, see

- **主条目：Military tradition#Army tradition**

- **Army professionalism** - from not hiring mercenaries and frequent drilling see Army#Army professionalism
- **Mercantilism** - gain **+1%** Mercantilism each time when granting and renewing every ten years as many trade monopolies as possible and frequently selecting the Papal interaction 'Sanction commercial monopoly'
- **Technology** levels and **Institutions** embraced, hence the suggestion for developing renaissance in Danzig, a triple benefit
- **Stability** - be sure to increase stability to **+3** to mitigate the future **-3** loss when declaring independence
- **Inflation** - loans can certainly be taken to embrace institutions and to build as many markets, barracks and workshops in future Zaporozhien land as possible, but know the level of inflation will transfer to the released vassal

Lost on transfer will be any innovativeness, so no point pursuing such benefits.

It is extremely useful to be able to have a 1st golden age as Poland as early as possible to help win wars, develop provinces for cheaper and gain technologies quicker. Once released and playing as Zaporozhie the player will be able to have a 2nd golden age and therefore *Zaporozhien Poland can in fact have two golden ages* this way.

Be aware that Polish missions cannot be done twice. Even if annexed. Once Poland is reformed it continues where its predecessor left off. So be sure to keep missions with useful claims and long-term bonuses for later when the new Poland has been formed.

### 重建波兰的最终步骤

Before releasing  扎波罗热 be sure to insult and set to rivals all Zaporozhie's possible future supporters of its independence. Cancel all ideas and use the refunded mana to develop key provinces. Use debt to embrace institutions or try to use admin mana to boost stability to +3 (the future stability cost of declaring independence from one's liege).

On playing as a newly released  扎波罗热 be sure to do the following in order:

1. cancel the first idea group (defensive) for some minor mana credits
2. select Aristocratic ideas, then only after that ...
3. take the 'Call of the Steppes' decision to enact the [[ZAZ_扎波罗热|Sich Rada]] government reform, this will disable Aristocratic ideas (but since it has already been selected in the place of Defensive ideas it will remain unlocked) and allow Horde ideas (one could of course choose to be a Russian principality but this plays sub-par to Zaporozhie's unique mechanics as it does not have the military benefits of the [[ZAZ_扎波罗热|Sich Rada]] and access to both Aristocratic and Horde ideas at the same time)
4. one can therefore have both Aristocratic and Horde ideas for super powerful cavalry boosted by the Polish cavalry ideas
5. before forming Poland use Zaporozhie 1st idea - Fast Fort Builders - for cheaper development of any institutions or trade provinces
6. state *only* Polish provinces at first, accept Polish culture and state enough Polish land to have more than 50% Polish culture and culture shift
7. the decision to form Poland will now appear
8. form Poland and be sure to take their more powerful ideas and traditions
9. the mix of Catholic and Orthodox provinces allow one to easily choose either religion; either by focused development in targeted provinces before being released and hence be released as a particular religion or by using religious rebels with only a few provincial conversions needed.

### 理念组选择

The newly formed Poland built on Zaporozhie [[ZAZ_扎波罗热|Sich Rada]] mechanics can make use of many unusual idea combinations.

Combining  Aristocratic and  Horde ideas to boost the already powerful Polish ideas around cavalry and military buffs like manpower make for easy conquests. These conquests allow for new land to be razed using the [[ZAZ_扎波罗热|Sich Rada]] government reform mechanic generating vast quantities of mana while the same  republican mechanics allow for even more mana by frequently having 666 rulers.

Being either Orthodox or Catholic, but specifically Orthodox, allows for the liberal use of the 'deus vult' CB from  Religious ideas on the many Catholic and Sunni neighbours. It also helps to convert the diverse region to one's religion quickly in order to gain the true faith provincial bonuses.

Administrative ideas will help with governing capacity constraints from the quick expansion of the Polish hussar horde and  Diplomatic ideas will help to ally electors and ultimately dismantle the HRE as well as gaining from the war score reduction when taking so much land.

### 作为扎波罗热波兰所能获得的最大加成

The powerful [[ZAZ_扎波罗热|Sich Rada]] government reform which is unique to  扎波罗热 allows for:

- **−20%** Cavalry cost
- **+20%** Cavalry combat ability
- **+50** Governing capacity
- **+25%** Cavalry to infantry ratio
- **+25%** Special unit force limit

As mentioned all these abilities are enhanced by:

- Polish ideas: **+5%** discipline, **+15%** morale, **+25%** manpower and **-0.02** monthly war exhaustion
- Others ideas and policies to for example give **unmatched cavalry combat ability** of over **+110%** cavalry combat ability (a total achieved as **+20%** from Sich Rada, **+30%** from Polish 4th idea - Winged Hussars, **+25%** full Horde ideas, **+15%** Aristocratic 1st idea - Noble knights, up to **+20%** from a loyal 60%+ influence Cossack estate. This can further be increased to 140% by **+10%** Quality 3rd idea - Finest Horses, and two policies namely **+10%** Aristocratic-Espionage Noble Loyalty Act and **+10%** Horde-Espionage Psychological Warfare Act, refer Land units#Combat ability 2).

Importantly  扎波罗热 can field 100% cavalry armies as this 'all Winged Hussar & Cossack cavalry horde of the Polish Zaporozhien Republic' strategy allows the  Cavalry to infantry ratio to be stretched to its limit, namely:

- base **+50%** Cavalry to infantry ratio,
- add **+25%** from Sich Rada,
- add **+10%** from Aristocratic idea 3 - Noble Connections and
- add **+10%** Horde government idea 1 - Horse-lords of the Steppes and
- add **+10%** from a loyal Cossacks estate (max value).

This makes for a permanent **+105%**  cavalry to infantry ratio for Zaporozhien Poland. Of course there is still the temporary **+20%** ![Ab cavalry armies.png](../../images/1/19/Ab_cavalry_armies.png) Cavalry Armies ability during the  Age of Discovery.

Not only do these Zaporozhien Polish armies comprise 100% cavalry units with insane combat abilities, morale and discipline, they also comprise mostly of special unit types.

Zaporozhien Poland benefits from **+25%**  Special unit force limit from Sich Rada, enacting the Polish Tier 5 - Military Doctrines and Organization reforms called 'Cossack Registry' which allows for another **+10%**  special unit force limit and then, depending on the land given to the estate, from the  Cossacks estate privileges "Establish the Cossacks regiments" and "Expand the Cossacks regiments" increase  Special unit force limit by :

哥萨克

只适用于DLC[[事件-哥萨克]]激活时。

$$
\text {force limit} \cdot \frac{\text{Cossack estate land share}}{2}
$$

, or :

$$
\text {force limit} \cdot {\text{Cossack estate land share}}
$$

, if both are given.

Therefore at least half of the all-cavalry armies could comprise  Special units of huge stacks of  Cossacks cavalry. Cossacks can be either  infantry or  cavalry units but they all benefit from

- **+15%** 冲击伤害.

That was the 'Smackus' part as resulting from the powerful all-cavalry armies. As to the 'Maximus' part which is all economy-based, even there  扎波罗热 excels as it:

1. can field *dirt cheap* all-powerful **−80%** cavalry cost armies and it
2. has easy direct access to the world's most valuable trade nodes (able to boost each trade node by **+100%** trade power from placing it inside a trade company).

Firstly the Zaporozhien Poland cavalry armies are cheap, dirt cheap, at the maximum allowed **−80%**  cavalry cost discount, making them even significantly cheaper than infantry:

- **−10%** from Polish traditions
- **−20%** from [[ZAZ_扎波罗热|Sich Rada]] government reform (only with )
- **−20%** from Cossacks estates (scales with loyalty and influence) (only with )
- **−33%** from Horde 1st idea - Horse-lords of the Steppes
- **−20%** from Aristocratic 3rd idea - Noble Resilience
- there is still to add perhaps the Aristocratic-Economic policy of The Court of Wards and Liveries for another **−10%**
- Many combinations of these cost discounts total more than **−80%** but be aware that regiment cost has a floor of 20% after applying the aggregate of all possible discounts

Secondly, Zaporozhien Poland's capital is based in the Eastern European subcontinent which means all the trade nodes of Western Europe - all of them - and each of the trade nodes in Anatolia and Egypt can be made into a trade company (be sure to leave the non-trade centres outside the trade companies so their production can be boosted from "nearby trade companies" bonuses).

扎波罗热 should therefore strategically and quickly move from the Danzig trade node to set a path via Lubeck and the Baltic to the English channel. Cossack cavalries should take London early and move its main trade node there soonest. Then take all the trade nodes in the English channel, thereby connecting the upstream and downstream lines from Moscow, Novgorod, Stockholm and Lubeck to the Dutch and English home node. After this money will flow in buckets and all other expansion can feed into this stream.

## 参考资料

视频战报

- [https://www.bilibili.com/video/BV1164y1k7cX/](https://www.bilibili.com/video/BV1164y1k7cX/)

**国家玩法策略索引**

**伊比利亚**：[[POR_葡萄牙]]  [[CAS_卡斯蒂利亚]]  [[ARA_阿拉贡]]  [[NAV_纳瓦拉]]  [[ASU_阿斯图里亚斯]]  [[SPA_西班牙]]  [[GRA_格拉纳达]]  [[ADU_安达卢西亚]]

**法兰西**：[[FRA_法兰西]]  [[BUR_勃艮第]]  [[PRO_普罗旺斯]]  [[BRI_布列塔尼]]  [[ORL_奥尔良]]

**低地**：[[NED_尼德兰]]  [[HOL_荷兰]]  [[BRB_布拉班特]]  [[UTR_乌得勒支]]

**不列颠**：[[ENG_英格兰]]  [[SCO_苏格兰]]  [[NOL_诺森伯兰]]  [[CRN_康沃尔]]  [[GBR_大不列颠]]  [[AVE_安茹王国]]  [[IRE_爱尔兰]]

**北欧及波罗的**：[[DAN_丹麦]]  [[SWE_瑞典]]  [[NOR_挪威]]  [[GOT_哥得兰]]  [[FIN_芬兰]]  [斯堪的纳维亚](https://www.eu4cn.com/wiki/%E6%96%AF%E5%A0%AA%E7%9A%84%E7%BA%B3%E7%BB%B4%E4%BA%9A)  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)  [[LIV_利沃尼亚骑士团]]  [里加](https://www.eu4cn.com/wiki/%E9%87%8C%E5%8A%A0)  [[PRU_普鲁士]]  [[LVA_利沃尼亚]]

**中欧**：[[POL_波兰]]  [[LIT_立陶宛]]  [[PLC_波兰立陶宛联邦]]  [[HUN_匈牙利]]  [[WAL_瓦拉几亚]]  [[MOL_摩尔达维亚]]  [[RMN_罗马尼亚]]

**北德意志**：[[KOL_科隆]]  [[TRI_特里尔]]  [[MAI_美因茨]]  [[HES_黑森]]  [[BRU_不伦瑞克]]  [[DTT_迪特马尔申]]  [[HSA_吕贝克]]  [[BRA_勃兰登堡]]  [[SAX_萨克森]]  [[BOH_波希米亚]]  [[WES_威斯特伐利亚]]  [[HAN_汉诺威]]  [[POM_波美拉尼亚]]  [[PRU_普鲁士]]  [[GER_德意志]]

**南德意志**：[[HAB_奥地利]]  [[LBV_兰茨胡特]]  [[WBG_维尔茨堡]]  [[ANS_安斯巴赫]]  [[ROT_罗滕堡]]  [[PAL_普法尔茨]]  [[WUR_符腾堡]]  [[SWI_瑞士]]  [[BAV_巴伐利亚]]  [[FKN_法兰克尼亚]]  [[SWA_施瓦本]]  [[机制-神圣罗马帝国]]

**意大利**：[[SAV_萨伏依]]  [[MFA_蒙费拉托]]  [[SZO_萨卢佐]]  [[GEN_热那亚]]  [[MLO_米兰]]  [[VEN_威尼斯]]  [[LAN_佛罗伦萨]]  [[机制-教宗国]]  [[NAP_那不勒斯]]  [[ITA_意大利]]  [[SPI_撒丁-皮埃蒙特]]  [[TTS_两西西里]]  [[ROM_罗马帝国]]

**巴尔干及安纳托利亚**：[[CRO_克罗地亚]]  [[RAG_拉古萨]]  [[SER_塞尔维亚]]  [[ALB_阿尔巴尼亚]]  [[BYZ_拜占庭]]  [[TUR_奥斯曼]]  [[KAR_卡拉曼]]  [[CND_詹达尔]]  [[TRE_特拉比松]]  [[EPI_伊庇鲁斯]]  [[机制-医院骑士团]]  [[CYP_塞浦路斯]]  [[DAL_达尔马提亚]]  [[BUL_保加利亚]]  [[GRE_希腊]]  [[RUM_罗姆]]  [[LAE_拉丁帝国]]

**东欧**：[[MOS_莫斯科]]  [[NOV_诺夫哥罗德]]  [[RYA_梁赞]]  [[TVE_特维尔]]  [[PRM_彼尔姆]]  [[CHR_切尔尼戈夫]]  扎波罗热  [[FEO_狄奥多罗]]  [[CRI_克里米亚]]  [[GOL_大帐]]  [[KAZ_喀山]]  [[GEO_格鲁吉亚]]  [[RUS_俄罗斯]]  [[UKR_鲁塞尼亚]]  [[GLH_金帐]]

**北非**：[[MOR_摩洛哥]]  [[TET_得土安]]  [[SLE_塞拉]]  [[ALG_阿尔及尔]]  [[TUN_突尼斯]]  [[MZB_姆扎卜]]  [[MAM_马穆鲁克]]  [[EGY_埃及]]

**东非**：[[NBI_努比亚]]  [[ETH_埃塞俄比亚]]  [[BTI_塞米恩]]  [[KAF_咖法]]  [[AKS_阿克苏姆]]  [[ADA_阿达尔]]  [[AJU_阿朱兰]]  [[SOM_索马里]]

**中非**：[[BUG_布干达]]  [[KIT_基塔拉]]

**东南非**：[[ZAN_基尔瓦]]  [[MRA_马拉维]]  [[ZIM_穆塔帕]]  [[RZW_布图阿]]  [[ZUL_祖鲁]]  [[MIR_梅里纳]]  [[SKA_萨卡拉瓦]]  [[LIB_利贝塔蒂亚]]

**西非**：[[JOL_卓洛夫]]  [[FUL_富洛]]  [[MAL_马里]]  [[SON_桑海]]  [[MSI_莫西]]  [[DAH_达荷美]]  [[BEN_贝宁]]  [[OYO_奥约]]  [[HAU_豪萨]]  [[SOK_索科托]]  [[KBO_卡奈姆-博尔努]]  [[AIR_阿伊尔]]

**西南非**：[[KON_刚果]]  [[KUB_库巴]]

**近东**：[[AKK_白羊]]  [[QAR_黑羊]]  [[MLK_卡拉巴赫]]  [哈桑凯伊夫](https://www.eu4cn.com/wiki/%E5%93%88%E6%A1%91%E5%87%AF%E4%BC%8A%E5%A4%AB)  [[HED_汉志]]  [[NAJ_内志]]  [[RAS_拉西]]  [[YEM_也门]]  [[OMA_阿曼]]  [[ORM_霍尔木兹]]  [[ARB_阿拉伯]]  [[KOJ_耶路撒冷]]  [[ISR_以色列]]  [[ARM_亚美尼亚]]

**波斯及中亚**：[[ARL_阿尔达比勒]]  [[TAB_马赞德兰]]  [[QOM_阿贾姆]]  [[TIM_帖木儿]]  [[AFG_阿富汗]]  [[TRS_河中]]  [[SHY_乌兹别克]]  [[PER_波斯]]  [[ERS_埃兰沙赫尔]]

**北亚**：[[CHG_东察合台]]  [[OIR_瓦剌]]  [[KHA_蒙古]]  [[MJZ_建州女真]]  [[MCH_满洲]]

**东亚**：[[MNG_大明]]  [[CSH_大顺]]  [[QNG_大清]]  [[YUA_大元]]  [[KOR_朝鲜]]  [[ASK_足利家]]  [[UES_上杉家]]  [[HSK_细川家]]  [[YMN_山名家]]  [[ODA_织田家]]  [[TKG_德川家]]  [[TKD_武田家]]  [[SOO_宗家]]  [[JAP_日本]]  [[RYU_琉球]]  [[TIB_吐蕃]]

**东南亚**：[[DAI_大越]]  [[KHM_高棉]]  [[LXA_澜沧]]  [[AYU_阿瑜陀耶]]  [[SUK_素可泰]]  [[SST_掸邦]]  [[SIA_暹罗]]  [[AVA_阿瓦]]  [[TAU_东吁]]  [[PEG_勃固]]  [[MLC_马六甲]]  [[ATJ_亚齐]]  [[PLB_巴邻旁]]  [[SUN_巽他]]  [[MAJ_满者伯夷]]  [[BEI_文莱]]  [[LFA_兰芳]]  [[TDO_汤都]]  [[MAS_马加斯]]  [[MSA_马来亚]]

**印度**：[[DLH_德里]]  [[SRH_西尔欣德]]  [[GRK_廓尔喀]]  [[JNP_章普尔]]  [[BNG_孟加拉]]  [[ORI_奥里萨]]  [[MLW_摩腊婆]]  [[MER_梅瓦尔]]  [[GUJ_古吉拉特]]  [[BAH_巴赫曼尼]]  [[VIJ_毗奢耶那伽罗]]  [[MYS_迈索尔]]  [[CEY_科特]]  [[MUG_莫卧儿]]  [[PUN_旁遮普]]  [[NPL_尼泊尔]]  [[NAG_那格浦尔]]  [[RJP_拉杰普塔纳]]  [[MAR_马拉塔]]  [[EIC_东印度公司]]

**中美洲**：[[MAY_玛雅]]  [[HST_瓦斯特克|休]]  科科姆  [[HST_瓦斯特克]]

**墨西哥**：[[AZT_阿兹特克]]  [[TLX_特拉斯卡拉]]  [[TAR_普雷佩查]]  萨波特克

**北美东北**：[[POW_波瓦坦|克里]]  [[ONO_奥农多加]]  [[MOH_莫霍克]]  [[ATT_阿蒂格纳万坦]]  [[POT_波塔瓦托米]]  [[OJI_奥吉布瓦]]  [[PEO_皮奥里亚]]  卡霍基亚  查拉高萨  [[POW_波瓦坦]]

**北美东南**：[[QUI_基斯基斯|考维塔]]  库萨  [[CHE_切罗基]]  [[CHI_奇克索]]  [[QUI_基斯基斯]]

**北美中西部**：[[SIO_苏族]]  [[PAW_波尼族|波尼]]  [[WIC_威奇托]]  [[KER_齐亚]]  [[NAH_纳瓦霍]]  [[SAL_萨利什|阿帕奇]]  [[YKT_约库特]]  [[SAL_萨利什]]

**部落联盟国家**：[[IRO_易洛魁]]  [[HUR_休伦]]  [[CRE_克里克]]  [[ILL_伊利尼维克]]  [[SHA_肖尼]]

**前殖民领国家**：[[CAN_加拿大]]  [[USA_美利坚]]  [[MEX_墨西哥]]  [[ALA_阿拉斯加]]  [[CSC_卡斯卡迪亚]]  [[QUE_魁北克]]  [[SNA_索诺拉]]  [[TEX_得克萨斯]]  [[VRM_佛蒙特]]  [[地区-西印度群岛]]

**海盗共和国**：[[NSS_新普罗维登斯]]  [[TOR_托尔图加]]  [[PRY_皇家港]]

**南美北部**：[[CAB_加勒比]]  [[ARW_阿拉瓦克]]  [[MCA_穆伊斯卡]]

**安第斯山区**：[[INC_印加]]  [[CUS_库斯科]]  [[CRA_查卡|基多]]  [[CHM_奇穆]]  [[CRA_查卡]]

**南美东部**：[[TPQ_图皮尼金]]  [[TUA_塔普亚]]

**南美南部**：[[CUA_查鲁亚]]  [[GUA_瓜拉尼]]  [[MPC_马普切]]

**前殖民领国家**：[[BRZ_巴西]]  [[COL_哥伦比亚]]  [[LAP_拉普拉塔]]

**澳大利亚**：[[TIW_提维]]  [[LAR_拉拉基亚]]  [[EOR_约拉]]  [[GMI_卡米勒罗伊]]  [[KAU_高纳]]  [[PLW_帕拉瓦]]

**南太平洋**：[[AOT_奥特亚罗瓦]]  [[TOG_汤加]]  [[SAM_萨摩亚]]  [[VIT_斐济]]

**北太平洋**：[[UHW_夏威夷]]

**前殖民领国家**：[[AUS_澳大利亚]]  [[NZL_西兰蒂亚]]

NewPP limit report Cached time: 20240526205651 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 6.577 seconds Real time usage: 18.394 seconds Preprocessor visited node count: 33869/1000000 Post‐expand include size: 464702/2097152 bytes Template argument size: 111808/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 154212/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 14362.508 1 -total 74.96% 10766.744 1 Template:Country_navbox 74.90% 10758.047 1 Template:Navbox 45.80% 6578.264 40 Template:Navboxgroup 45.33% 6511.226 358 Template:Flag 44.75% 6427.201 316 Template:Country_navbox/country 14.16% 2033.848 1 Template:Country_navbox/Asia 12.07% 1732.917 1 Template:Country_navbox/Europe 10.63% 1526.861 1 Template:Country_navbox/North_America 9.77% 1402.515 2 Template:Version   Saved in parser cache with key wiki-wiki_:pcache:idhash:7478-0!canonical!zh and timestamp 20240526205633 and revision id 102143.
