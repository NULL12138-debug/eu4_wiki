---
type: 事件
title: 利沃尼亚骑士团事件
version_scope: 1.34+
sources:
  - path: raw/wiki_md/05_事件/利沃尼亚骑士团事件.md
    lines: 1-1589
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: LIV
en: Livonian_Order_events
---

# 利沃尼亚骑士团事件

这是  [[LIV_利沃尼亚骑士团]]的[[事件-]]列表，取自：/Europa Universalis IV/events/flavorLIV.txt。

## 事件

### 利沃尼亚骑士团的现况

> 事件 ID: `flavor_liv.0`

这条信息可能已不适合当前版本，最后更新于1.34。

---

在1236年宝剑兄弟会被萨莫吉希亚人击败后，利沃尼亚骑士团作为其继承者而诞生。严格上说，利沃尼亚骑士团是条顿骑士团的附庸，不过几乎是自治的。
然而，我们的骑士团正面临着不少挑战。卡尔马联盟——北方饥饿的雄狮，正伺机征服我们。立陶宛人在其波兰盟友的支持下，妄图吞并波罗的海地区。东部的诺夫哥罗德人则正考虑向西扩张。
不止如此，在1435年，主教们以里加主教区为中心成立了利沃尼亚联盟，将宝贵的资源从骑士团治下转走，以中饱私囊。
不过，并非所有事情都很糟糕。时代在变化，利沃尼亚骑士团正处于命运的十字路口。如果我们成功地终结联盟，并击退我们的敌人，那么我国就可以选择自己要走的道路。

---

#### 触发条件

- 由玩家控制
- 启用DLC 北方雄狮
- 是  [[LIV_利沃尼亚骑士团]]

#### 平均发生时间

6 个月

---

**只有时间才能告诉我们接下来会发生什么。**

- None

### 利沃尼亚骑士团的未来

> 事件 ID: `flavor_liv.1`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们骑士团成功辖制住了利沃尼亚联盟，确保了自己仍有未来。然而，我们骑士团的发展方向仍不明朗。新时代的黎明即将到来，比起以往任何时候，现在抉择我们国家的方向更应是第一要务。

---

#### 触发条件

- 无

#### 只触发于

完成 *“Strengthen Our Authority”*任务

---

**十字军的时代结束了。我们将成为一个世俗化的国度！**

- 隐藏效果：
  - 设置国家flag`liv_livonian_path`
  - 清除国家flag`liv_crusader_path`
- 如果
  - 仅限于：
    - Has the mission *“Strengthen Our Authority”*
  - 获得新 任务

**在弥合分裂之前，我们的圣战绝不停歇！**

- 隐藏效果：
  - 设置国家flag`liv_crusader_path`
  - 清除国家flag`liv_livonian_path`
  - 设置国家flag`formed_livonia_flag`
  - 设置国家flag`formed_courland_flag`
- 如果
  - 仅限于：
    - Has the mission *“Strengthen Our Authority”*
  - 获得新 任务
- 所有地区的省份Aukstaitija area:
  - 仅限于：
    - 没有：
      - 是我国的核心
    - 没有：
      - 是我国的永久宣称
  - 获得对该省的永久宣称
- 所有地区的省份Samogitia area:
  - 仅限于：
    - 没有：
      - 是我国的核心
    - 没有：
      - 是我国的永久宣称
  - 获得对该省的永久宣称
- 所有地区的省份South Karelia area:
  - 仅限于：
    - 没有：
      - 是我国的核心
    - 没有：
      - 是我国的永久宣称
  - 获得对该省的永久宣称
- 所有地区的省份Novgorod area:
  - 仅限于：
    - 没有：
      - 是我国的核心
    - 没有：
      - 是我国的永久宣称
  - 获得对该省的永久宣称
- 所有地区的省份Pskov area:
  - 仅限于：
    - 没有：
      - 是我国的核心
    - 没有：
      - 是我国的永久宣称
  - 获得对该省的永久宣称

### 解散主教区

> 事件 ID: `flavor_liv.2`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们的军队准备强行解散利沃尼亚联盟中的一方。问题是：要对哪一个主教区动手？

---

#### 触发条件

- 无

#### 只触发于

采用决议 *“Dissolve Bishopric”*

---

选择条件

**满足则可用**：

- 拥有*“多尔帕特主教区”*阶层特权
- 拥有核心省份多尔帕特（Dorpat） [1834]

**多尔帕特主教区一直是我们的眼中钉。**

- 移除阶层特权*“多尔帕特主教区”*
- 教士失去 **10**忠诚度
- 省份多尔帕特（Dorpat） [1834]:
  - 宗教叛军（规模3）在该省发动起义
- 获得 **15**专制度

---

**满足则可用**：

- 拥有*“厄塞尔-维克主教区”*阶层特权
- 拥有核心省份厄塞尔（Ösel） [35]

**我们必须粉碎厄塞尔主教区。**

- 移除阶层特权*“厄塞尔-维克主教区”*
- 教士失去 **10**忠诚度
- 省份厄塞尔（Ösel） [35]:
  - 宗教叛军（规模3）在该省发动起义
- 获得 **15**专制度

---

**满足则可用**：

- 拥有*“库尔兰主教区”*阶层特权
- 拥有核心省份库尔迪加（Goldingen） [39]

**是时候结束库尔兰主教区了。**

- 移除阶层特权*“库尔兰主教区”*
- 教士失去 **5**忠诚度
- 省份库尔迪加（Goldingen） [39]:
  - 宗教叛军（规模2）在该省发动起义
- 获得 **10**专制度

---

**满足则可用**：

- 拥有*“雷维尔主教区”*阶层特权
- 拥有核心省份日瓦尔（Reval） [36]

**雷瓦尔主教必须屈从我们。**

- 移除阶层特权*“雷维尔主教区”*
- 省份日瓦尔（Reval） [36]:
  - 宗教叛军（规模1）在该省发动起义
- 获得 **5**专制度

---

**满足则可用**：

- 至少其一
  - 拥有*“多尔帕特主教区”*阶层特权
  - 拥有*“厄塞尔-维克主教区”*阶层特权
  - 拥有*“库尔兰主教区”*阶层特权
  - 拥有*“雷维尔主教区”*阶层特权
- 没有：
  - 拥有核心省份多尔帕特（Dorpat） [1834]
- 没有：
  - 拥有核心省份厄塞尔（Ösel） [35]
- 没有：
  - 拥有核心省份库尔迪加（Goldingen） [39]
- 没有：
  - 拥有核心省份日瓦尔（Reval） [36]

**我们无力解散任何主教区……**

（无事发生）

---

**满足则可用**：

- 没有：
  - 至少其一
    - 拥有*“多尔帕特主教区”*阶层特权
    - 拥有*“厄塞尔-维克主教区”*阶层特权
    - 拥有*“库尔兰主教区”*阶层特权
    - 拥有*“雷维尔主教区”*阶层特权

**什么主教区？**

（无事发生）

---

### 购买主教区

> 事件 ID: `flavor_liv.3`

这条信息可能已不适合当前版本，最后更新于1.34。

---

利沃尼亚联盟让我们在库尔兰、利沃尼亚和爱沙尼亚的土地上难以施政。幸运的是，这些主教都不是他们自命的圣徒，都愿意出售土地给我们。

---

#### 触发条件

- 无

#### 只触发于

采用决议 *“购买主教区”*

---

选择条件

**满足则可用**：

- 拥有*“多尔帕特主教区”*阶层特权
- 拥有核心省份多尔帕特（Dorpat） [1834]

**多尔帕特主教区一直是我们的眼中钉。**

- 移除阶层特权*“多尔帕特主教区”*
- 教士失去 **10**忠诚度
- 失去等同于 **1**年份收入的 金币

---

**满足则可用**：

- 拥有*“厄塞尔-维克主教区”*阶层特权
- 拥有核心省份厄塞尔（Ösel） [35]

**我们必须买下厄塞尔主教区。**

- 移除阶层特权*“厄塞尔-维克主教区”*
- 教士失去 **10**忠诚度
- 失去等同于 **2**年份收入的 金币

---

**满足则可用**：

- 拥有*“库尔兰主教区”*阶层特权
- 拥有核心省份库尔迪加（Goldingen） [39]

**是时候结束库尔兰主教区了。**

- 移除阶层特权*“库尔兰主教区”*
- 教士失去 **5**忠诚度
- 失去等同于 **0.25**年份收入的 金币

---

**满足则可用**：

- 拥有*“雷维尔主教区”*阶层特权
- 拥有核心省份日瓦尔（Reval） [36]

**雷瓦尔的主教会喜欢这笔钱的。**

- 移除阶层特权*“雷维尔主教区”*
- 失去等同于 **0.5**年份收入的 金币

---

**满足则可用**：

- 至少其一
  - 拥有*“多尔帕特主教区”*阶层特权
  - 拥有*“厄塞尔-维克主教区”*阶层特权
  - 拥有*“库尔兰主教区”*阶层特权
  - 拥有*“雷维尔主教区”*阶层特权
- 没有：
  - 拥有核心省份多尔帕特（Dorpat） [1834]
- 没有：
  - 拥有核心省份厄塞尔（Ösel） [35]
- 没有：
  - 拥有核心省份库尔迪加（Goldingen） [39]
- 没有：
  - 拥有核心省份日瓦尔（Reval） [36]

**我们无力解散任何主教区……**

（无事发生）

---

**满足则可用**：

- 没有：
  - 至少其一
    - 拥有*“多尔帕特主教区”*阶层特权
    - 拥有*“厄塞尔-维克主教区”*阶层特权
    - 拥有*“库尔兰主教区”*阶层特权
    - 拥有*“雷维尔主教区”*阶层特权

**什么主教区？**

（无事发生）

---

### 利沃尼亚骑士团世俗化

> 事件 ID: `flavor_liv.4`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们是骑士团，目标只有一个：教化波罗的海地区——我们已然做到了。然而，随着宗教改革的传播，我们越来越清楚地认识到，骑士团已经失去了它的意义。根据顾问们的说法，一场针对其他天主教徒同胞的十字军是十分荒谬的。
也许是时候解散旧日的利沃尼亚骑士团，建立一个真正的王国——利沃尼亚王国了。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“Secularize the Order”*任务
- 完成 *“〈GetSelectableMissionTitle〉”*任务

---

**从今日起，全世界都将知晓我们利沃尼亚之名！**

- 国家成为  [[LVA_利沃尼亚]]
- 如果
  - 仅限于：
    - The country does *not* have custom ideas
  - 触发国家事件 *“New Traditions & Ambitions”*
- 获得国家修正*“Increased Centralization”* 持续 10 年，给予如下效果：
  - **−0.05** Monthly autonomy change
  - **+1** National unrest
- 如果
  - 仅限于：
    - Government is theocracy
  - 改变政体为君主制
  - Every neighbouring country:
    - 仅限于：
      - 政体是君主制
    - Gain opinion modifier *“世俗化的隐修会”* （ **+25** 观点 / **−2.5** 年度衰减 / **+25** 最大） towards Our country
- 设置国家flag`formed_livonia_flag`
- 如果
  - 仅限于：
    - 没有：
      - 政府等级是 Kingdom or Empire
  - Set government rank to Kingdom
- 获得 **25** prestige

**我们还不该解散骑士团。**

- 获得 **100** devotion
- 获得 **100** papal influence
- 获得 **100** church power
- 获得 **50** fervor
- 获得 **1** stability

### 普鲁士-利沃尼亚盟约

> 事件 ID: `flavor_liv.5`

这条信息可能已不适合当前版本，最后更新于1.34。

---

普鲁士是条顿骑士团的继任者，我们旧日的盟友与往昔的宗主国。我国与普鲁士之间的深厚情谊正是在那段并肩作战击退波罗的海的原始信仰教徒与波兰军队的共同历史之中自然而然地建立起来的。
近期的战争表明，虽然双方已经独立于彼此，但我们的友谊至今仍未褪色。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“A Prussian Alliance”*任务

---

**我们两国将团结一致，抵御任何威胁！**

- 将  [[PRU_普鲁士]]设为历史友邦
- [[PRU_普鲁士]]:
  - 将我国设为历史友邦
- 获得国家修正*“Prussian Military”* 持续 50 年，给予如下效果：
  - **+1%** Yearly army professionalism
  - **+1** Yearly army tradition
- 隐藏效果：
  - [[PRU_普鲁士]]:
    - 将  [[LVA_利沃尼亚]]设为历史友邦
  - [[LVA_利沃尼亚]]:
    - 将  [[PRU_普鲁士]]设为历史友邦

### 利沃尼亚宣布大分裂终结

> 事件 ID: `flavor_liv.7`

这条信息可能已不适合当前版本，最后更新于1.34。

---

俄罗斯人的土地已尽数落入天主教之手，利沃尼亚的骑士们宣布大分裂已经结束，基督教世界的所有国家都将遵循教宗的领导。然而，教宗本人却还未认可，因此该宣言的有效性仍存有疑问，但这些征服可能表明上帝对天主教情有独钟。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“Heal the Schism”*任务

---

**上帝的旨意已然明晰，教宗应领导一切。**

- Change religion to Catholic
- Capital
  - 如果
    - 仅限于：
      - 没有：
        - Religion is Catholic
    - Change religion to Catholic
- 失去 **1** stability
- 失去 **30** prestige

**区区骑士怎能罢黜牧首。**

- 失去 **3** stability

### 吕贝克贸易主导地位衰落

> 事件 ID: `flavor_liv.8`

这条信息可能已不适合当前版本，最后更新于1.34。

---

通过各种手段进驻吕贝克贸易后，我们的财富和国力大幅增长。我们成功西扩，在吕贝克附进获取了一个贸易中心。
汉萨同盟对我们的进展深感威胁，并开始限制我们进入他们的市场。

---

#### 触发条件

- 国家flag`liv_lva_dominate_lubeck_trade_flag`已设置
- 至少其一
  - 拥有省份Hoya (2971)
  - 拥有省份Hamburg (44)
  - 拥有省份Lübeck (45)
  - 拥有省份Holstein (1775)
  - 拥有省份Stralsund (47)
  - 拥有省份Stettin (1858)
  - 拥有省份Østjylland (4142)
  - 拥有省份Sjælland (12)
  - 拥有省份Elfsborg (4163)
  - 拥有省份Akershus (17)

#### 平均发生时间

15 days

---

#### 立即生效

- 隐藏效果：
  - 清除国家flag`liv_lva_dominate_lubeck_trade_flag`

---

**十分不幸。**

- Lübeck trade node:
  - Remove trade modifier “Hansa Trade Access” for Our country
  - Our country gains trade modifier *“Limited Hansa Trade Access”* (**+20** Power) for the rest of the game

### 条顿骑士团与利沃尼亚骑士团的关系

> 事件 ID: `flavor_liv.13`

这条信息可能已不适合当前版本，最后更新于1.34。

---

自建立以来，我们和条顿骑士团就一直是信仰和军事上的兄弟。我们协力合作，成功基督化了这片土地。如今合作还能更进一步，如果我们强化彼此的联系，将对信仰事业的益处将不可估量。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“Unite the Orders”*任务
- 完成 *“〈GetSelectableMissionTitle〉”*任务

---

**岂曰无衣，与子同袍。**

- 设置国家flag`teu_liv_alliance_flag`
- Capital
  - Gain province modifier *“Embassy of the Orders”*直到游戏结束，具有以下效果：
    - **+1** 外交关系
    - **+0.5%** Yearly army professionalism
    - **+25%** Local manpower modifier
    - **−5%** Local development cost
    - 仅限于：
      - 省份拥有者：
        - 至少其一
          - 是  [[LIV_利沃尼亚骑士团]]
          - 国家从前是  [[LIV_利沃尼亚骑士团]]
        - 结盟  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)
- [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2):
  - 触发国家事件 *“Bound between Livonia and the Teutonic Order”*

**与条顿骑士团的同盟不过是手段。**

（无事发生）

### 利沃尼亚-条顿骑士团纽带

> 事件 ID: `flavor_liv.14`

这条信息可能已不适合当前版本，最后更新于1.34。

---

自建立以来，我们和利沃尼亚骑士团就一直是信仰和军事上的兄弟。我们协力合作，成功基督化了这片土地。如今合作还能更进一步，利沃尼亚的骑士为此找到我们，并在我们首都建立了总部。我们应当回报这份恩义。

---

#### 触发条件

- 无

#### 只触发于

The event *“Question of Teutonic-Livonian Relations”* option *“Let us strengthen the bond between us, and see each other eye to eye.”*

---

**这份联系将会硕果累累。**

- 设置国家flag`teu_liv_alliance_flag`
- Capital
  - Gain province modifier *“Embassy of the Orders”*直到游戏结束，具有以下效果：
    - **+1** 外交关系
    - **+1%** Yearly army professionalism
    - **+25%** Local manpower modifier
    - **−5%** Local development cost
    - 仅限于：
      - 省份拥有者：
        - 至少其一
          - 是  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)
          - 国家从前是  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)
        - 结盟  [[LIV_利沃尼亚骑士团]]

### 骑士军事化

> 事件 ID: `flavor_liv.15`

这条信息可能已不适合当前版本，最后更新于1.34。

---

骑士团从建立伊始就是军事化的修会。但通过改进支持骑士们的组织和行政，现在的骑士团已不仅只是一群十字军骑士，而是一支正规的军队。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“Militarize the Knights”*任务
- 完成 *“〈GetSelectableMissionTitle〉”*任务

---

**骑士团必胜。**

- Gain **100**政府改革 progress
- 获得国家修正*“Knightly Militarlization”* 持续 25 年，给予如下效果：
  - **+200%** Army tradition from battles
  - **−75%** Regiment drill loss

### 拥有修道院的军队

> 事件 ID: `flavor_liv.16`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们最近的军事改革大大提高了我们的作战能力，但仍有进步的空间。通过完全接受骑士团的军事化，我们将拥有一支与任何大国相媲美的军队。我们将从拥有军队的修道院转变为拥有修道院的军队。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“An Army with a Monastery”*任务
- 完成 *“〈GetSelectableMissionTitle〉”*任务

---

**接受转变。**

- 解锁*“Crusading Empire”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - Government is theocracy
  - Change government to theocracy
- 启用政府改革 Crusading Empire
- 如果
  - 仅限于：
    - 没有：
      - 政府等级是 帝国
  - Set government rank to Empire

**莫要越界。**

- 解锁*“Crusading Empire”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政府等级是 帝国
  - Set government rank to Empire

### 第二次楚德湖之战

> 事件 ID: `flavor_liv.17`

这条信息可能已不适合当前版本，最后更新于1.34。

---

1242年，我们败在诺夫哥罗德的亚历山大·涅夫斯基大公及其弗拉基米尔盟军的手下，这一直是我军历史上的一个污点。如今形式扭转，我们也让他们尝到了失败的滋味。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“Second Battle on the Ice”*任务

---

**杀鸡儆猴。**

- 获得 **50** prestige
- 解锁*“Issue the Anti-Heresy Act”*阶层特权

### 十字军王国

> 事件 ID: `flavor_liv.18`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们的十字军国度已经远远超过了最初的目标，并极大地扩展了疆域。如今我们不仅仅是一个十字军国家，而是一个真正的十字军王国。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“End the Third Rome”*任务

---

**利沃尼亚万岁！**

- 解锁*“Crusader Order”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - Government is theocracy
  - Change government to theocracy
- 启用政府改革 Crusader Order

**保持谦逊。**

- 解锁*“Crusader Order”*政府改革

## 利沃尼亚政府改革

### 新政府的诞生

> 事件 ID: `flavor_liv.6`

这条信息可能已不适合当前版本，最后更新于1.34。

---

世俗化令我国像周围的许多其他国家那样成为君主制国家。然而，这个新生的国度还很年轻，缺乏邻国在漫长的岁月中所积累下来的经验与传统。甚至我们的普鲁士盟友也开始在他们的君主制中引入卓有成效的治理体系。
现在是时候从邻国的经验中学习，并塑造一个符合我们需要的君主制了。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“Reform the Government”*任务

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_creating_an_own_government_flag`
  - Set variable `liv_adm` to 0
  - Set variable `liv_dip` to 0
  - Set variable `liv_mil` to 0
  - Set variable `liv_event_counter` to 0

---

**让我们建立一个与利沃尼亚相称的君主制！**

- 花费 **500**行政点数
- Gain **100**政府改革 progress

### 行政混乱

> 事件 ID: `flavor_liv.20`

这条信息可能已不适合当前版本，最后更新于1.34。

---

尽管我们〈GovernmentName〉的行政管理通常能够颇为有效地运转，但也有政令不行的时节。官僚处理地方庶务的压力超出力所能及；市长已将自己的职责抛诸脑后。换言之：我们正经历未曾设想的混乱。
最终，要由〈Monarch.GetTitle〉〈Monarch.GetName〉本人出面整治行政管理。

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_administration_event`已设置

#### 平均发生时间

60 个月
**Modifiers**

- 过度扩张至少 25%: **×0.5**
- 过度扩张至少 50%: **×0.5**
- 过度扩张至少 100%: **×0.5**
- 过度扩张至少 200%: **×0.01**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_administration_event`

---

**把所有的精力集中到行政管理上！**

- Increase variable `liv_adm` by 1
- 失去 **150**行政点数
- One random owned province:
  - 仅限于：
    - 属于直属州
  - 获得 **1** base production

**建立属国，为我们管理领土。**

- Increase variable `liv_dip` by 1
- 每个拥有的省份：
  - 仅限于：
    - 是我国的直属州核心
    - 属于直属州
  - 获得 **20%** local autonomy
- 获得 **100**行政点数

**我们需要军队来帮忙。**

- Increase variable `liv_mil` by 1
- 每个拥有的省份：
  - 仅限于：
    - 是我国的直属州核心
    - 属于直属州
  - 失去 **20%** local autonomy
- 失去 **1** stability
- 获得 **100** military power

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 战事问题

> 事件 ID: `flavor_liv.21`

这条信息可能已不适合当前版本，最后更新于1.34。

---

战争是昂贵的，需要资源、人力和辛劳，而胜利却又难以保证。尽管雇佣兵是战场上追求胜利的常见方式，周围邻国已经为了激烈的战事而引入了训练有素的常备军。

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_warfare_event`已设置

#### 平均发生时间

60 个月
**Modifiers**

- Army size is at least 90% of force limit: **×0.5**
- Is at war: **×0.5**
- Ruler's military skill is at least 5: **×0.5**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_warfare_event`

---

**雇佣兵就是为战而生。**

- Increase variable `liv_adm` by 1
- 获得国家修正*“Renewed Mercenary Contracts”* 持续 25 年，给予如下效果：
  - **−25%** Mercenary maintenance
  - **+25%** Mercenary manpower
- 失去 **5** army tradition

**常备军？完全可以用我们的海军陆战部队代替。**

- Increase variable `liv_dip` by 1
- 获得 **3** years' worth of sailors
- 获得国家修正*“Focus on Marines”* 持续 25 年，给予如下效果：
  - **+33%** Marines force limit
  - **+20%** National sailors modifier

**我们理应投资常备军。**

- Increase variable `liv_mil` by 1
- 获得 **20** army tradition
- 失去 **100** military power

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 〈GetAdjective〉阶层要求特权

> 事件 ID: `flavor_liv.22`

这条信息可能已不适合当前版本，最后更新于1.34。

---

〈GovernmentName〉在建立顺应〈Monarch.GetTitle〉与〈Monarch.GetHerHis〉人民需求的政府方面正取得长足进展。
然而，并非所有人都乐见政府的进步。〈GetName〉阶层已经聚集于〈Monarch.GetName〉宫中，扬言如果〈Monarch.GetTitle〉在新国家中不向他们授予特权，他们就将发动政变。

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_nobility_event`已设置

#### 平均发生时间

60 个月
**Modifiers**

- 国家flag`liv_lva_had_warfare_event`已设置: **×0.5**
- 国家flag`liv_lva_had_administration_event`已设置: **×0.5**
- 国家flag`liv_lva_had_trade_event`已设置: **×0.5**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_nobility_event`

---

**给他们那些没用的权利吧。他们看不出来。**

- Increase variable `liv_adm` by 1
- Nobility gains **5**忠诚度
- 花费 **200**行政点数

**保证他们的特权。**

- Increase variable `liv_dip` by 1
- （未识别的字符串“all”用于 Template:Icon） `all` gains **20**忠诚度
- Burghers gains influence modifier *“Assured Privileges”* (**20** influence) for 25 years
- Clergy gains influence modifier *“Assured Privileges”* (**20** influence) for 25 years
- Nobility gains influence modifier *“Assured Privileges”* (**20** influence) for 25 years

**以叛国罪处决他们。**

- Increase variable `liv_mil` by 1
- 失去 **100** military power
- （未识别的字符串“all”用于 Template:Icon） `all` loses **20**忠诚度
- Burghers gains influence modifier *“Lost Speakers to Execution”* (**20** influence) for 25 years
- Clergy gains influence modifier *“Lost Speakers to Execution”* (**20** influence) for 25 years
- Nobility gains influence modifier *“Lost Speakers to Execution”* (**20** influence) for 25 years
- Capital
  - Noble rebels (size 3) rise in revolt

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 经济的小黄金时代

> 事件 ID: `flavor_liv.23`

这条信息可能已不适合当前版本，最后更新于1.34。

---

我们的经济正经历一个小黄金时代。尽管花钱大手大脚，我们还是设法实现了正收入。我们的顾问建议将储蓄用于投资我国的一个关键领域。

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_trade_event`已设置
- Is *not* bankrupt
- 没有：
  - Has at least 10 loans
- 没有：
  - Corruption is at least 10

#### 平均发生时间

60 个月
**Modifiers**

- Stability is at least **+2**: **×0.5**
- Has completed Economic Ideas: **×0.5**
- 至少其一
  - Has a level 2 Trader advisor
  - Has a level 2 Master of Mint advisor
  - Has a level 2 Treasurer advisor: **×0.5**
- Country's monthly income has increased to 200% of the starting monthly income: **×0.5**
- Is *not* running a deficit: **×0.5**
- Is running a deficit: **×2**
- Has at least 3 loans: **×2**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_trade_event`

---

**我们将投资行政机构以保证未来的利益。**

- Increase variable `liv_adm` by 1
- 失去等同于 **1**年份收入的 金币
- 获得 **50**行政点数

**这笔钱应该花在我们的大使馆和海军上。**

- Increase variable `liv_dip` by 1
- 失去等同于 **1**年份收入的 金币
- 获得 **50** diplomatic power

**我们的军队可以更换一些新装备。**

- Increase variable `liv_mil` by 1
- 失去等同于 **1**年份收入的 金币
- 获得 **50** military power

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 〈GetName〉的宗教争论

> 事件 ID: `flavor_liv.24`

这条信息可能已不适合当前版本，最后更新于1.34。

---

宗教在我国社会扮演了重要角色，但自从我们背离了传统，〈GetName〉人便只知家族统治，而不知修持美德了。
教士阶层想要做出改变，并和〈Monarch.GetTitle〉以及其他阶层展开了一场辩论，以寻求让宗教在我国扮演更重要的角色。

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_religion_event`已设置

#### 平均发生时间

60 个月
**Modifiers**

- 至少其一
  - Has a level 2 Inquisitor advisor
  - Has a level 2 Theologian advisor: **×0.5**
- 至少其一
  - Has completed Religious Ideas
  - Has completed Divine Ideas
  - Has completed Humanist Ideas: **×0.5**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_religion_event`

---

**教士们是对的，我们应当多多倚重宗教。**

- Increase variable `liv_adm` by 1
- 失去 **30** legitimacy
- Clergy gains **20**忠诚度
- Clergy gains influence modifier *“Religious Focus of the State”* (**10** influence) for 25 years
- Capital
  - Build Cathedral

**宗教确实是国家的一部分，但不能高于〈Monarch.GetTitle〉的治权。**

- Increase variable `liv_dip` by 1
- 获得 **1** stability
- 获得 **10** legitimacy
- Capital
  - 宗教叛军（规模2）在该省发动起义

**我国应将宗教视作谋利工具而非什么传统。**

- Increase variable `liv_mil` by 1
- 教士失去 **30**忠诚度
- 失去 **1** stability
- Gain **2** years of manpower income from provinces which fulfill the following conditions:
  - Religion is same as Our country

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 〈Monarch.GetTitle〉的职分

> 事件 ID: `flavor_liv.25`

这条信息可能已不适合当前版本，最后更新于1.34。

---

〈Monarch.GetTitle〉是个颇有威望的头衔，而这个头衔在其他〈GovernmentName〉中的角色很明确：那就是统御整个国家。然而〈Monarch.GetSheHe〉的选择何其多也。纵观历史，君王专注理政者有之，折冲樽俎者有之，用兵夺胜者亦有之。
如今便是我们〈Monarch.GetTitle〉选择其中一条道路的时候了……

---

#### 触发条件

- DLC Lions of the North is active
- 国家flag`liv_lva_creating_an_own_government_flag`已设置
- 没有：
  - 国家flag`liv_lva_had_sick_monarch_event`已设置
- *没有*正在进行的灾难
- Is *not* bankrupt
- Is *not* at war
- Ruler's administrative skill is at least 3
- Ruler's diplomatic skill is at least 3
- Ruler's military skill is at least 3

#### 平均发生时间

60 个月
**Modifiers**

- Ruler is a general: **×0.5**
- Is Defender of the Faith: **×0.5**
- **×0.5**:
  - Ruler's administrative skill is at least 4
  - Ruler's diplomatic skill is at least 4
  - Ruler's military skill is at least 4
- Legitimacy is at least 95: **×0.5**
- Prestige is at least **+50**: **×0.5**

---

#### 立即生效

- 隐藏效果：
  - 设置国家flag`liv_lva_had_sick_monarch_event`

---

**国库和政务离不开头脑清醒之人，譬如我。**

- Increase variable `liv_adm` by 1
- Ruler gains **1** administrative skill
- 获得统治者修正*“The Administrator”* 持续到游戏结束，具有以下效果：
  - **−25%** Construction cost
  - **+20%** Production efficiency

**外交乃国之大事，当由我亲自过问。**

- Increase variable `liv_dip` by 1
- Ruler gains **1** diplomatic skill
- 获得统治者修正*“The Diplomat”* 持续到游戏结束，具有以下效果：
  - **+2** Diplomatic reputation
  - **+1** 外交关系

**唯有战争可得荣耀，领军致胜非我莫属！**

- Increase variable `liv_mil` by 1
- Ruler gains **1** military skill
-
  ```
  convert_ruler_to_general = 100
  ```
- 获得统治者修正*“The General”* 持续到游戏结束，具有以下效果：
  - **+10%** Morale of armies
  - **+0.5** Yearly army tradition

---

#### 选择任意选项后的效果

- Increase variable `liv_event_counter` by 1

### 〈GetName〉的政府

> 事件 ID: `flavor_liv.31`

这条信息可能已不适合当前版本，最后更新于1.34。

---

利沃尼亚秩序的世俗化已经持续了几十年，它们当然在我们的文化、社会和政府中留下了足够的痕迹。我们迎接了诸多挑战、内部争论和其他种种问题。但最终，我们的政府取得了丰硕成绩，并且终于演变成一个能够发挥国家全部力量的职能体系。

---

#### 触发条件

- 无

#### 只触发于

- 完成 *“〈GetSelectableMissionTitle〉”*任务
- 完成 *“The Livonian Monarchy”*任务

---

选择条件

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Militarist Monarchy”*

**我们是拥有国家的军队！**

- 花费 **200**行政点数
- 解锁*“Livonian Militarist Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Militarist Monarchy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian States General”*

**糅杂共和制与君主制方是我国所需。**

- 花费 **200**行政点数
- 解锁*“Livonian States General”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian States General

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Plutocracy”*

**贸易和商业应当是我国的重心。**

- 花费 **200**行政点数
- 解锁*“Livonian Plutocracy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Plutocracy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Constitutional Monarchy”*

**没有正规议会的君主制是有缺陷的。**

- 花费 **200**行政点数
- 解锁*“Livonian Constitutional Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Constitutional Monarchy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Theocracy”*

**我的统治即主的意志。**

- 花费 **200**行政点数
- 解锁*“Livonian Theocracy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Theocracy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Elective Monarchy”*

**只有公平的选举制能保障国家稳定。**

- 花费 **200**行政点数
- 解锁*“Livonian Elective Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Elective Monarchy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian States Council”*

**外交是我国的灵魂。**

- 花费 **200**行政点数
- 解锁*“Livonian States Council”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian States Council

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Imperial Reign”*

**我国政府正是为了成为帝国而设计的！**

- 花费 **200**行政点数
- 解锁*“Livonian Imperial Reign”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Imperial Reign

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Mercenary State”*

**我们是拥有国家的佣兵团！**

- 花费 **200**行政点数
- 解锁*“Livonian Mercenary State”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Mercenary State

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Admiralty”*

**海军是我国政府的核心。**

- 花费 **200**行政点数
- 解锁*“Livonian Admiralty”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Admiralty

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Thalassocracy”*

**我们必将统御七海！**

- 花费 **200**行政点数
- 解锁*“Livonian Thalassocracy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Thalassocracy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Autocracy”*

**我们都为军队服务。**

- 花费 **200**行政点数
- 解锁*“Livonian Autocracy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Autocracy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Absolute Monarchy”*

**朕即国家！**

- 花费 **200**行政点数
- 解锁*“Livonian Absolute Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Absolute Monarchy

---

**满足则可用**：

- 如果
  - 仅限于：
    - 没有：
      - 国家flag`liv_lva_debug_flag`已设置
  - The country variables `liv_adm`, `liv_dip` and `liv_mil` have exactly the values which are required for the政府改革 *“Livonian Enlightened Monarchy”*

**我们当以智慧与力量统治。**

- 花费 **200**行政点数
- 解锁*“Livonian Enlightened Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Enlightened Monarchy

---

**总是可用：**

**我国政府是君主制的典范。**

- 失去 **50**行政点数
- 解锁*“Livonian Monarchy”*政府改革
- 如果
  - 仅限于：
    - 没有：
      - 政体是君主制
  - 改变政体为君主制
- 启用政府改革 Livonian Monarchy

---

**总是可用：**

**我国现在的政府已经足够好了。**

- 获得 **50**行政点数
- 解锁*“Livonian Monarchy”*政府改革

---

NewPP limit report Cached time: 20240528040634 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 3.588 seconds Real time usage: 28.369 seconds Preprocessor visited node count: 22447/1000000 Post‐expand include size: 468365/2097152 bytes Template argument size: 261331/2097152 bytes Highest expansion depth: 19/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 1823/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 25230.899 1 -total 46.67% 11775.905 22 Template:Event 46.19% 11654.737 22 Template:Infobox 35.57% 8974.335 65 Template:Option 28.84% 7276.457 1 Template:Version 14.82% 3738.358 152 Template:Icon 9.70% 2447.696 20 Template:P 8.31% 2097.804 1 Template:Opinion_modifier 3.01% 758.368 34 Template:Icon/a 2.92% 737.126 22 Template:SVersion_event   Saved in parser cache with key wiki-wiki_:pcache:idhash:28433-0!canonical!zh and timestamp 20240528040605 and revision id 94488.
