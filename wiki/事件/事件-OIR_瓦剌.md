---
type: 事件
title: 瓦剌事件
version_scope: 1.30+
sources:
  - path: raw/wiki_md/05_事件/瓦剌事件.md
    lines: 1-426
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: OIR
en: Oirat_events
---

# 瓦剌事件

这是  [[OIR_瓦剌]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorOIR.txt。

## 土木之变

> 事件 ID: `flavor_oir.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

我国与瓦剌的冲突发展到兵戎相见的地步，天子轻率地决定御驾亲征。尽管本人将才欠佳，但皇帝仍不顾廷臣三番劝谏，执意要亲自领兵。

---

### 触发条件

- 是  [[MNG_大明]]
- 处于与  [[OIR_瓦剌]]的战争中
- 不是：
  - 年份是1500或更晚
- 不是：
  - 统治者的 军事能力至少为 2
- 不是：
  - 处于摄政会议中
- 是男性

### 平均发生时间

1 月

---

**皇上，恭请三思啊！**

- 如果：
  - 仅限于：
    - 不是：
      - 统治者是 将领
  -
    ```
    define_ruler_to_general = {
    ```

fire = 1 shock = 0 manuever = 0 siege = 0 }

- 设置统治者 flag `mng_militry_incompetence`

## 明朝天子受俘

> 事件 ID: `flavor_oir.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

战事进展令人惊喜，明朝天子居然亲自带兵。[MNG.Monarch.GetSheHeCap]竟敢在战场上直面我军，实在愚蠢；我们花了点工夫便处理掉了他那可怜又孱弱的士兵，甚至设法抓住了天子本人。

我们拿到了针对南朝朝廷的强力筹码，但必须尽快采取行动以便利用。我们得赶紧占领北京，以便强制执行我们的条款。

---

### 触发条件

- 无

### 只触发于

（请在这里描述触发条件）

---

### 立即生效

- 潜在效果：
  - 设置国家 flag `captured_mng_emperor`
  - [[MNG_大明]]:
    - 设置国家 flag `mng_emperor_captured`
    - 触发国家事件 **「俘获明朝天子」**

---

**向北京前进！**

- (custom tooltip - delete this line)
- 获得统治者修正 **「俘虏皇帝」** 持续至游戏结束，并给予以下效果：
  - **+25%** 围城能力
  - **+20%** 陆军士气

## 明朝天子受俘

> 事件 ID: `flavor_oir.3`

这条信息可能已不适合当前版本，最后更新于1.30。

---

大祸临头了！皇上亲征瓦剌之际决断不明，六师大溃，圣驾已陷于瓦剌之手！

我们决不能让敌人攻陷北京城，否则就不得不接受那些鞑子的无理要求。然而一旦皇帝被敌人羁押过久，其它〈Monarch.Dynasty.GetName〉家宗室成员亦将承续大统。

---

### 触发条件

- 无

### 只触发于

（请在这里描述触发条件）

---

**国祚危矣！**

- 如果：
  - 仅限于：
    -
      ```
      is_emperor_of_china = yes
      ```
  - 失去 **20%** 天命值
- 失去 **1** 稳定度
- 潜在效果：
  - 如果：
    - 仅限于：
      - 拥有继承人
    -
      ```
      exile_heir_as = mng_exiled_heir
      ```
    - 设置国家 flag `mng_exiled_heir_flag`
  -
    ```
    exile_ruler_as = mng_exiled_ruler
    ```
- 新的摄政会议掌权并拥有以下统治者能力：
  - 固定 2 行政能力
  - 固定 2 外交能力
  - 固定 2 军事能力

## 新帝即位

> 事件 ID: `flavor_oir.4`

这条信息可能已不适合当前版本，最后更新于1.30。

---

当满足以下条件时显示以下事件描述：

- 拥有继承人

- *皇帝北狩已久，鞑虏迟迟不肯归还。天命不可有违，帝位不得虚悬——懿旨已下，〈Heir.GetName〉须即刻正位。*

当满足以下条件时显示以下事件描述：

- **没有**继承人

- *皇帝北狩已久，鞑虏迟迟不肯归还。天命不可有违，帝位不得虚悬——懿旨已下，〈Monarch.Dynasty.GetName〉家宗室须另择新君承续大统。*

---

### 触发条件

- 是  [[MNG_大明]]
- 处于与  [[OIR_瓦剌]]的战争中
- 已拥有国家flag `mng_emperor_captured` 至少 1 825 天
- 不是：
  - [[OIR_瓦剌]]:
    - 国家 flag `oir_demands_sent` 已设置
- 不是：
  - 省份北京：
    -
      ```
      num_of_units_in_province = {
      ```

```
   who = OIR
   amount = 9
```

}

### 平均发生时间

1 月

---

### 立即生效

- 潜在效果：
  - [[OIR_瓦剌]]:
    - 清除国家 flag `captured_mng_emperor`
  - 清除国家 flag `mng_emperor_captured`

---

**但愿新帝的识断胜于太上皇帝。**

- 如果：
  - 仅限于：
    - 国家 flag `mng_exiled_heir_flag` 已设置
  -
    ```
    set_heir = mng_exiled_heir
    ```
- 否则：
  - 失去 **1** 稳定度
  - 新的统治者掌权并拥有以下统治者能力：
    - 属Zhu王朝

## 攻占北京

> 事件 ID: `flavor_oir.5`

这条信息可能已不适合当前版本，最后更新于1.30。

---

北京城已破！南朝的都城和皇帝都在我们手里，如此窘境想必只能对我们有求必应了。大汗已向南朝朝廷递交文书，敦促其投降。

---

### 触发条件

- 是  [[OIR_瓦剌]]
- 前者
  - 省份是北京
- [[MNG_大明]]:
  - 国家 flag `mng_emperor_captured` 已设置

### 只触发于

（请在这里描述触发条件）

---

### 立即生效

- 潜在效果：
  - 设置国家 flag `oir_demands_sent`
  - 清除国家 flag `captured_mng_emperor`
  - 设置国家 flag `tumu_crisis_victory`

---

**我们只接受无条件投降。**

- [[MNG_大明]]:
  - 触发国家事件 **「瓦剌占领北京」**
- (custom tooltip - delete this line)
- 潜在效果：
  - [[MNG_大明]]:
    - 所有拥有的省份：
      - 仅限于：
        - 至少满足之一：
          - 省份位于华北区域
          - 省份位于蒙古区域
        - 省份由  [[MNG_大明]]控制
      -
        ```
        change_controller = OIR
        ```

## 瓦剌占领北京

> 事件 ID: `flavor_oir.6`

这条信息可能已不适合当前版本，最后更新于1.30。

---

瓦剌鞑子攻占了北京城。除了投降就范外，我们已束手无策。

---

### 触发条件

- 无

### 只触发于

（请在这里描述触发条件）

---

选择条件

**满足则可用**：

- 国家 flag `mng_emperor_captured` 已设置

**我们别无选择。**

- (explanatory tooltip - delete this line)
- 如果：
  - 仅限于：
    -
      ```
      is_emperor_of_china = yes
      ```
  - 失去 **50%** 天命值
-
  ```
  set_ruler = mng_exiled_ruler
  ```
- 如果：
  - 仅限于：
    - 国家 flag `mng_exiled_heir_flag` 已设置
  -
    ```
    set_heir = mng_exiled_heir
    ```
- 清除国家 flag `mng_emperor_captured`

---

## 天子瘐崩

> 事件 ID: `flavor_oir.7`

这条信息可能已不适合当前版本，最后更新于1.30。

---

尽管我们待大明天子不可谓不尽心尽力，但他依然在我们眼皮底下一命呜呼。我们本希望用他作筹码来逼迫南朝就范，但这条道如今已经行不通了。

---

### 触发条件

- 是  [[OIR_瓦剌]]
- [[MNG_大明]]:
  - 国家 flag `mng_emperor_captured` 已设置

### 平均发生时间

120 月

---

**我们的筹码没了！**

- [[MNG_大明]]:
  - 清除国家 flag `mng_emperor_captured`
- 如果：
  - 仅限于：
    - [[MNG_大明]]:
      - 国家 flag `mng_exiled_heir_flag` 已设置
  - [[MNG_大明]]:
    -
      ```
      set_heir = mng_exiled_heir
      ```
    - 清除国家 flag `mng_exiled_heir_flag`

## 准噶尔

> 事件 ID: `flavor_oir.8`

这条信息可能已不适合当前版本，最后更新于1.30。

---

瓦剌四部崩溃后，曾经的成员部落分离出去，产生了新的认同。其中准噶尔部最为强盛，在天山以北夺取了大片地区用作自家牧场。目前，尚不清楚他们是否会成为〈GetName〉的威胁。

---

### 触发条件

- 年份是1600或更晚
- 不是：
  - 存在  [[ZUN_准噶尔]]
- 任意拥有的省份：
  - 位于北准噶尔地区
- 至少满足之一：
  - 不是：
    - 存在  [[OIR_瓦剌]]
  - 不是：
    - [[OIR_瓦剌]]:
      - 拥有至少10个非殖民地省份

### 平均发生时间

12 月
**修正**

-
  ```
  num_of_owned_provinces_with = {
  ```

```
   OR = {
       area = north_zungaria
       area = zungaria_area
   }
   value = 5
```

}：**×0.5**

---

**但愿他们能以和为贵。**

- 北准噶尔：
  - [[ZUN_准噶尔]]获得了该省核心
- 南准噶尔：
  - [[ZUN_准噶尔]]获得了该省核心

NewPP limit report Cached time: 20240527015938 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.463 seconds Real time usage: 9.500 seconds Preprocessor visited node count: 4622/1000000 Post‐expand include size: 87459/2097152 bytes Template argument size: 42570/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 644/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7752.779 1 -total 76.27% 5913.118 1 Template:Version 20.26% 1570.827 8 Template:Event 19.27% 1493.957 8 Template:Infobox 9.19% 712.542 8 Template:Option 5.33% 413.573 23 Template:Flag 4.77% 369.797 9 Template:Icon 3.73% 289.494 8 Template:SVersion_event 2.35% 182.145 8 Template:Ambox 1.92% 149.175 8 Template:Ambox/core   Saved in parser cache with key wiki-wiki_:pcache:idhash:19546-0!canonical!zh and timestamp 20240527015929 and revision id 102428.
