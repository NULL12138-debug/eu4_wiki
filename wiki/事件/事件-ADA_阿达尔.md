---
type: 事件
title: 阿达尔事件
version_scope: 1.36+
sources:
  - path: raw/wiki_md/05_事件/阿达尔事件.md
    lines: 1-431
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: ADA
en: Adalan_events
---

# 阿达尔事件

这是  [[ADA_阿达尔]]的全部趣味[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorADA.txt。

## 趣味事件

### 无

> 事件 ID: `flavor_ada.1`

这条信息可能已不适合当前版本，最后更新于1.36。

---

(This event is hidden and has no description.)

---

#### 触发条件

- 无

#### 只触发于

已完成 **「接洽土耳其人」** 任务

---

**(Dummy option for hidden event)**

- 如果：
  - 仅限于：
    - [[TUR_奥斯曼]]存在
  - [[TUR_奥斯曼]]:
    - 触发国家事件 **「〈GetAdjective〉军团抵达〈Capital.GetName〉」**
- 否则：
  -
    ```
    select_biggest_country_of_region
    ```
    - 省份位于安纳托利亚地区
  - 如果：
    - 仅限于：
      - 事件目标`selected_biggest_country_of_region`：
        - 主流文化是土耳其
        - 宗教是 逊尼派
    - 事件目标`selected_biggest_country_of_region`：
      - 触发国家事件 **「〈GetAdjective〉军团抵达〈Capital.GetName〉」**
  - 否则：
    - 触发国家事件 **「安纳托利亚没有帝国」**

### 〈GetAdjective〉军团抵达〈Capital.GetName〉

> 事件 ID: `flavor_ada.2`

这条信息可能已不适合当前版本，最后更新于1.36。

---

外邦来客今天到访了〈GetAdjective〉宫廷——一整支军团，护送着一位使节。显然他们是从〈Capital.GetName〉远道而来，前往〈Capital.GetName〉寻求与〈Monarch.GetTitle〉〈Monarch.GetName〉会面。使节请求我们与〈GetName〉联盟，以阻止那些威胁我们同信仰兄弟的[ETH.GetAdjective]人。

---

#### 触发条件

- 无

#### 只触发于

(please describe trigger here)

---

**我们应该支持〈GetName〉！**

- *Tooltip: 「如果与[ETH.GetName]爆发战争，〈GetName〉将能够雇佣耶尼切里军团雇佣兵团。」*
- 添加 [From]作为历史盟友
- 前者
  - *The game displays a tooltip block without any actual effects in this place*
  - 触发国家事件 **「〈GetAdjective〉接受了同盟！」**
- 失去 **50** 军事点数

**这不是我们的战争。**

- 前者
  - 触发国家事件 **「〈GetAdjective〉拒绝了结盟！」**
- 获得 **50** 军事点数
- 失去 **10** 威望

### 〈GetAdjective〉接受了同盟！

> 事件 ID: `flavor_ada.3`

这条信息可能已不适合当前版本，最后更新于1.36。

---

我们的外交官从〈Capital.GetName〉安全返回——他带来了好消息！明智的〈Monarch.GetTitle〉接受了盟约并将会在我们与埃塞俄比亚交战时提供军事援助！

---

#### 触发条件

- 无

#### 只触发于

在事件**「〈GetAdjective〉军团抵达〈Capital.GetName〉」**中选择**「我们应该支持〈GetName〉！」**

---

**棒极了！**

- *Tooltip: 「我们会在下次与[ETH.GetName]的战争中得到〈GetName〉的援助！」*
- *Tooltip: 「发现安纳托利亚。」*
- 潜在效果：
  - 所有省份位于安纳托利亚地区：
    - 发现 我国
  - 设置国家 flag `ada_has_turkish_help`
- 添加 [From]作为历史盟友
- 前者
  - 添加 我国作为历史盟友

### 〈GetAdjective〉拒绝了结盟！

> 事件 ID: `flavor_ada.4`

这条信息可能已不适合当前版本，最后更新于1.36。

---

我们的外交官带着坏消息回来了：〈GetAdjective〉拒绝了结盟的提议，因为他们认为不值得为我们浪费时间。尽管这种想法非常可笑，但是我们在外交上仍然没能取得优势……

---

#### 触发条件

- 无

#### 只触发于

在事件**「〈GetAdjective〉军团抵达〈Capital.GetName〉」**中选择**「这不是我们的战争。」**

---

**该死！**

- *Tooltip: 「发现安纳托利亚。」*
- 潜在效果：
  - 所有省份位于安纳托利亚地区：
    - 发现 我国

### 安纳托利亚没有帝国

> 事件 ID: `flavor_ada.5`

这条信息可能已不适合当前版本，最后更新于1.36。

---

我们的外交官回来了。但是他看上去备受挫折，甚至是震惊。显然，安纳托利亚并不存在一个愿意帮助我们的强大帝国。异教徒和异端们已经征服了安纳托利亚，原本能作为我国盟友的土耳其人现在已经沦为了敌对势力的附庸。

---

#### 触发条件

- 无

#### 只触发于

(please describe trigger here)

---

选择条件

**满足则可用**：

- [[MAM_马穆鲁克]]存在

**我们没有别的选择了。我们只能去向马穆鲁克寻求帮助。**

- *Tooltip: 「发现安纳托利亚。」*
- 潜在效果：
  - 所有省份位于安纳托利亚地区：
    - 发现 我国
- [[MAM_马穆鲁克]]:
  - 触发国家事件 **「〈GetAdjective〉军团抵达〈Capital.GetName〉」**

---

**满足则可用**：

- 不是：
  - [[MAM_马穆鲁克]]存在

**不妙……**

- *Tooltip: 「发现安纳托利亚。」*
- 潜在效果：
  - 所有省份位于安纳托利亚地区：
    - 发现 我国

---

### 〈GetAdjective〉军团抵达〈Capital.GetName〉

> 事件 ID: `flavor_ada.6`

这条信息可能已不适合当前版本，最后更新于1.36。

---

外邦来客今天到访了〈GetAdjective〉宫廷——一整支军团，护送着一位使节。显然他们是从〈Capital.GetName〉远道而来，前往〈Capital.GetName〉寻求与〈Monarch.GetTitle〉〈Monarch.GetName〉会面。使节请求我们与〈GetName〉联盟，以阻止那些威胁我们同信仰兄弟的[ETH.GetAdjective]人。

---

#### 触发条件

- 无

#### 只触发于

在事件**「安纳托利亚没有帝国」**中选择**「我们没有别的选择了。我们只能去向马穆鲁克寻求帮助。」**

---

**我们应该支持〈GetName〉！**

- *Tooltip: 「〈GetName〉启用马穆鲁克士兵雇佣兵团，直到游戏结束。」*
- 前者
  - 触发国家事件 **「马穆鲁克支持〈GetName〉」**

**这不是我们的战争。**

- 前者
  - 触发国家事件 **「马穆鲁克拒绝帮助〈GetName〉」**

### 马穆鲁克支持〈GetName〉

> 事件 ID: `flavor_ada.7`

这条信息可能已不适合当前版本，最后更新于1.36。

---

尽管马穆鲁克并不是盟友的第一选择，但他们仍认识到了埃塞俄比亚的威胁并决定提供一小队马穆鲁克士兵帮助我们。

---

#### 触发条件

- 无

#### 只触发于

在事件**「〈GetAdjective〉军团抵达〈Capital.GetName〉」**中选择**「我们应该支持〈GetName〉！」**

---

**好吧，至少比没有好。**

- *Tooltip: 「马穆鲁克士兵雇佣兵团可以被〈GetName〉雇佣。」*
- 潜在效果：
  - 设置国家 flag `ada_mamluk_mercs`

### 马穆鲁克拒绝帮助〈GetName〉

> 事件 ID: `flavor_ada.8`

这条信息可能已不适合当前版本，最后更新于1.36。

---

我们得到了来自马穆鲁克的消息。尽管我们进行了尽可能的外交努力，马穆鲁克仍然认为没有理由帮助我们对抗埃塞俄比亚。

---

#### 触发条件

- 无

#### 只触发于

在事件**「〈GetAdjective〉军团抵达〈Capital.GetName〉」**中选择**「这不是我们的战争。」**

---

**他们该死！**

- 获得 **25** 外交点数

## 其它事件

以下事件位于[[事件-ETH_埃塞俄比亚]]的脚本文件中。

### 奥斯曼的支持

> 事件 ID: `flavor_eth.49`

这条信息可能已不适合当前版本，最后更新于1.32。

---

The following description is used if:

- 存在  [[TUR_奥斯曼]]

- *在1529年那场声势浩大的埃塞俄比亚-阿达尔战争中，奥斯曼与阿达尔苏丹结盟，意图击败埃塞俄比亚帝国，并摧毁基督徒在非洲之角最后的堡垒。然而，奥斯曼人并不想打一场全面战争，而是派出了几支突厥人部队支援阿达尔。*

The following description is used if:

- 不是：
  - 存在  [[TUR_奥斯曼]]

- *〈GetName〉和[ETH.GetName]正酣战不休，鹿死谁手尚不明朗，在几条战线上〈GetAdjective〉军队甚至正在被击退。可喜可贺的是，我们早有准备，从安纳托利亚开来的精锐士兵已经抵达〈GetName〉，并加入到这场铲除基督徒威胁的战争中。*

---

#### 触发条件

- 国家 flag `ada_has_turkish_help` 已设置
- 不是：
  - 年份是1600或更晚
- 处于与  [[ETH_埃塞俄比亚]]的战争中

#### 平均发生时间

12 月

---

**感谢奥斯曼人的帮助！**

- 潜在效果：
  - 设置全局 flag `eth_ottoman_company_available`
  - 清除国家 flag `ada_has_turkish_help`
- Gain a new general with:
  - **3** shock
  - **3** fire
  - **2** maneuver
  - **0** siege
  - 名为 “Sayid Mehmed”
- 获得 **5%** 陆军职业度
- 获得 **25** 陆军传统

## 隐藏事件：“阿达尔-埃塞俄比亚战争”修正

### 无

> 事件 ID: `flavor_ada.100`

这条信息可能已不适合当前版本，最后更新于1.36。

---

(This event is hidden and has no description.)

---

#### 触发条件

- 拥有国家修正 **「阿达尔的战争准备」**
- 不是：
  - 拥有国家修正 **「阿达尔-埃塞俄比亚战争」**
- 处于与  [[ETH_埃塞俄比亚]]的战争中
- [[ETH_埃塞俄比亚]]:
  - Own or non-tributary subject development is at least that of 我国

#### 平均发生时间

1 日

---

**(Dummy option for hidden event)**

- 获得国家修正 **「阿达尔-埃塞俄比亚战争」** 持续至游戏结束，并给予以下效果：
  - **+5%** 陆军士气
  - **+10%** 人力恢复速度
  - Template:Icon/每 **+0.1** 每月虔诚

### 无

> 事件 ID: `flavor_ada.101`

这条信息可能已不适合当前版本，最后更新于1.36。

---

(This event is hidden and has no description.)

---

#### 触发条件

- 至少满足之一：
  - 不是：
    - 拥有国家修正 **「阿达尔的战争准备」**
  - 不是：
    - [[ETH_埃塞俄比亚]]存在
  - 不是：
    - 处于与  [[ETH_埃塞俄比亚]]的战争中
  - [[ETH_埃塞俄比亚]]:
    - 不是：
      - Own or non-tributary subject development is at least that of 我国
- 拥有国家修正 **「阿达尔-埃塞俄比亚战争」**

#### 平均发生时间

1 日

---

**(Dummy option for hidden event)**

- 移除国家修正 **「阿达尔-埃塞俄比亚战争」**

## 参考资料

NewPP limit report Cached time: 20240527200748 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.652 seconds Real time usage: 7.443 seconds Preprocessor visited node count: 5415/1000000 Post‐expand include size: 119592/2097152 bytes Template argument size: 56192/2097152 bytes Highest expansion depth: 18/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 43/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 6208.993 1 -total 69.33% 4304.557 1 Template:Version 25.08% 1557.475 11 Template:Event 24.67% 1531.556 11 Template:Infobox 14.63% 908.241 14 Template:Option 8.75% 543.168 10 Template:Parse_icon 5.65% 350.673 19 Template:Icon 4.87% 302.288 14 Template:Flag 3.13% 194.500 11 Template:SVersion_event 2.25% 139.628 11 Template:Ambox   Saved in parser cache with key wiki-wiki_:pcache:idhash:26705-0!canonical!zh and timestamp 20240527200741 and revision id 101733.
