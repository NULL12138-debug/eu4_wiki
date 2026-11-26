---
type: 事件
title: 东弗里斯兰事件
version_scope: 1.35+
sources:
  - path: raw/wiki_md/05_事件/东弗里斯兰事件.md
    lines: 1-226
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: EFR
en: East_Frisian_events
---

# 东弗里斯兰事件

这里是  [[EFR_东弗里斯兰]]的全部事件列表。脚本代码位于： /Europa Universalis IV/events/FlavorEFR.txt。

## 〈Monarch.GetName〉对东弗里斯兰的宣称

> 事件 ID: `flavor_efr.1`

这条信息可能已不适合当前版本，最后更新于1.35。

---

1381年以来，东弗里斯兰的独立地位就面临着质疑和挑战。最后一位正牌的东弗里斯兰伯爵欧库二世将自己的头衔卖给了荷兰伯爵威廉五世。这个出卖国家的欧库二世最终在荒野之战中被我们农民起义军推翻，而〈Monarch.GetName〉的东弗里斯兰伯爵头衔并未得到帝国的认可。

[dutch_east_frisia_claimant.GetName][dutch_east_frisia_claimant.Monarch.GetTitle][dutch_east_frisia_claimant.Monarch.GetName]声称〈Monarch.GetName〉不过是个反抗〈Monarch.GetHerHis〉统治的农民叛军头领，没有权利宣称对东弗里斯兰的主权。向帝国皇帝寻求帮助也许能强化我们的宣称，并阻止[dutch_east_frisia_claimant.GetName]。

---

### 触发条件

- 是  [[EFR_东弗里斯兰]]
- **不**是神圣罗马帝国成员
- 省份东弗里斯兰 (1931)：
  - [[EFR_东弗里斯兰]]拥有该省份
- [[HOL_荷兰]]存在

### 平均发生时间

60 月

---

### 立即生效

- 潜在效果：
  - [[HOL_荷兰]]:
    - 保存全局事件名为 `dutch_east_frisia_claimant`

---

**向皇帝提出我们的请求。**

- 神圣罗马帝国皇帝
  - 触发国家事件 **「东弗里斯兰请求加入帝国」** 于10天内

**我不会向任何帝王屈服。**

- 如果：
  - 仅限于：
    - 事件目标`dutch_east_frisia_claimant`：
      - 存在
      - 是神圣罗马帝国成员
  - 省份东弗里斯兰 (1931)：
    - 事件目标`dutch_east_frisia_claimant`获得该省宣称

## 东弗里斯兰请求加入帝国

> 事件 ID: `flavor_efr.2`

这条信息可能已不适合当前版本，最后更新于1.35。

---

东弗里斯兰的农民领袖派来了一位使节，请求〈Monarch.GetTitle〉〈Monarch.GetName〉支持[EFR.Monarch.GetName]成为东弗里斯兰伯爵。而作为提供支持的答谢，〈Monarch.GetSheHe〉表示愿意向皇帝效忠、成为神圣罗马帝国的一个诸侯。

在法律上，东弗里斯兰伯国应当属于荷兰的[dutch_east_frisia_claimant.Monarch.GetName]。神圣罗马帝国对这一问题此前没有持任何正式的立场，而现在皇帝的一句话就可能为这场冲突带来终结。

---

### 触发条件

- 无

### 只触发于

The event **「〈Monarch.GetName〉对东弗里斯兰的宣称」** option **「向皇帝提出我们的请求。」**

---

**欢迎加入帝国。**

- [[EFR_东弗里斯兰]]:
  - 触发国家事件 **「东弗里斯兰和帝国」**

**支持[dutch_east_frisia_claimant.GetAdjective]对东弗里斯兰的宣称。**

- 潜在效果：
  - [[EFR_东弗里斯兰]]:
    - 设置国家 flag `east_frisia_unrecognised`
    - 触发国家事件 **「东弗里斯兰和帝国」** 于10天内
  - 如果：
    - 仅限于：
      - 事件目标`dutch_east_frisia_claimant`：
        - 存在
    - 事件目标`dutch_east_frisia_claimant`：
      - 触发国家事件 **「东弗里斯兰和帝国」** 于10天内
- 如果：
  - 仅限于：
    - 事件目标`dutch_east_frisia_claimant`：
      - 存在
  - 省份东弗里斯兰 (1931)：
    - 事件目标`dutch_east_frisia_claimant` 获得该省核心
- 否则：
  - 省份东弗里斯兰 (1931)：
    - 我国获得该省核心

## 东弗里斯兰和帝国

> 事件 ID: `flavor_efr.3`

这条信息可能已不适合当前版本，最后更新于1.35。

---

是  [[EFR_东弗里斯兰]]
国家 flag `east_frisia_unrecognised` **未**设置

是  [[EFR_东弗里斯兰]]
国家 flag `east_frisia_unrecognised` 已设置

不是  [[EFR_东弗里斯兰]]
[[EFR_东弗里斯兰]]的国家 flag `east_frisia_unrecognised` 已设置

---

*经过〈Monarch.GetName〉的批准，〈Monarch.GetName〉不再是藉藉无名的农民领袖了。〈Monarch.GetSheHeCap〉成为了东弗里斯兰的〈Monarch.GetName〉伯爵。经过帝国皇帝的认可和批准，[dutch_east_frisia_claimant.GetAdjective]对东弗里斯兰的宣称将被彻底遗忘。*

---

*皇帝决定支持[dutch_east_frisia_claimant.GetName]，并认可他们的宣称，因而拒绝了我们加入神圣罗马帝国的请求。尽管现在还不知道[dutch_east_frisia_claimant.Monarch.GetName]会怎么处理[dutch_east_frisia_claimant.Monarch.GetHerHis]对东弗里斯兰的宣称，但这对我们的国家肯定不是什么好兆头。*

---

*长期以来，东弗里斯兰这片不值一提的小地方一直由农民领袖统治，并没什么争议。现在有了〈Monarch.GetTitle〉〈Monarch.GetName〉的支持，我们对于东弗里斯兰已经年深日久的宣称得以大大增强，〈Monarch.GetTitle〉还支持我们侵入东弗里斯兰这个小小的共和国。*

---

### 触发条件

- 无

### 只触发于

- The event **「东弗里斯兰请求加入帝国」** option **「欢迎加入帝国。」**
- The event **「东弗里斯兰请求加入帝国」** option **「支持[dutch_east_frisia_claimant.GetAdjective]对东弗里斯兰的宣称。」**
- The event **「东弗里斯兰请求加入帝国」** option **「支持[dutch_east_frisia_claimant.GetAdjective]对东弗里斯兰的宣称。」**

---

### 立即生效

- 潜在效果：
  - 如果：
    - 仅限于：
      - 是  [[EFR_东弗里斯兰]]
      - 不是：
        - 国家 flag `east_frisia_unrecognised` 已设置
    - 省份加入神圣罗马帝国
    - 改变政体为monarchy

---

选择条件

**满足则可用**：

- 是  [[EFR_东弗里斯兰]]
- 不是：
  - 国家 flag `east_frisia_unrecognised` 已设置

**伯爵万岁。**

- 如果：
  - 仅限于：
    - 拥有「恩诺 伊泽瑞兹纳」作为统治者
  - 获得具备下列属性的新继承人：
    - 名为「乌尔里希」
    - 属 西尔克塞纳 王朝
    - 固定 2 行政能力
    - 固定 3 外交能力
    - 固定 3 军事能力
    - 宣称强度 100
    - 是男性
- 否则：
  - 获得具备下列属性的新继承人：
    - 属 西尔克塞纳 王朝
    - 宣称强度 95

---

**满足则可用**：

- 是  [[EFR_东弗里斯兰]]
- 国家 flag `east_frisia_unrecognised` 已设置

**皇帝就是个臃肿的蠢蛋！**

- 失去 **25** 威望

---

**满足则可用**：

- 不是：
  - 是  [[EFR_东弗里斯兰]]
- [[EFR_东弗里斯兰]]:
  - 国家 flag `east_frisia_unrecognised` 已设置

**让我们去终结[EFR.Monarch.GetName]的统治。**

- 获得 **5** 正统性
- 获得 **5** 威望

---

NewPP limit report Cached time: 20240527075135 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.251 seconds Real time usage: 11.168 seconds Preprocessor visited node count: 2414/1000000 Post‐expand include size: 65128/2097152 bytes Template argument size: 38547/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 9557.440 1 -total 80.56% 7699.431 1 Template:Version 17.32% 1655.567 3 Template:Event 16.76% 1602.037 3 Template:Infobox 10.22% 976.978 7 Template:Option 6.08% 581.153 8 Template:Icon 3.48% 332.896 16 Template:Flag 2.00% 190.870 1 Template:Icon/m 1.71% 163.667 3 Template:Parse_icon 1.49% 142.035 3 Template:SVersion_event   Saved in parser cache with key wiki-wiki_:pcache:idhash:21510-0!canonical!zh and timestamp 20240527075124 and revision id 96311.
