---
type: 事件
title: 塞尔维亚事件
version_scope: 1.30+
sources:
  - path: raw/wiki_md/05_事件/塞尔维亚事件.md
    lines: 1-187
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: SER
en: Serbian_events
---

# 塞尔维亚事件

这是  [[SER_塞尔维亚]]的全部[[事件-]]列表。脚本代码位于：/Europa Universalis IV/events/flavorSER.txt。

## 塞尔维亚的职责

> 事件 ID: `flavor_ser.1`

这条信息可能已不适合当前版本，最后更新于1.30。

---

塞尔维亚政府与我们接触，要求我们把[4239.GetName]交给他们。他们提醒我们，在早些时候，为了维护两国的友谊，我们曾两次将这座城市交给塞尔维亚，而再次这样做只是遵循既定的传统。自然，如果我们接受他们的要求，他们会非常高兴，如果我们拒绝，他们会非常生气。

---

### 触发条件

- 无

### 只触发于

由  [[HUN_匈牙利]]触发

---

选择条件

**满足则可用**：

- 至少拥有两个核心省份

**[4239.GetName]将被交给塞尔维亚。**

- 潜在效果：
  - [[SER_塞尔维亚]]
    - 触发国家事件 **「匈牙利交出了[4239.GetName]」**

---

**总是可用：**

**荒唐！[4239.GetName]是我们的，而且仅仅属于我们。**

- 获得 **5** 威望
- [[SER_塞尔维亚]]
  - 触发国家事件 **「匈牙利拒绝了我们的请求！」**

---

## 匈牙利交出了[4239.GetName]

> 事件 ID: `flavor_ser.2`

这条信息可能已不适合当前版本，最后更新于1.30。

---

匈牙利接受了我们的请求，割让[4239.GetName]作为向我们再次释放善意的姿态。

---

### 触发条件

- 无

### 只触发于

（请在这里描述触发条件）

---

**友谊万岁！**

- 省份贝尔格莱德：
  - 割让省份给 我国
  - 我国获得了该省核心
  - [[HUN_匈牙利]]失去该省核心

## 匈牙利拒绝了我们的请求！

> 事件 ID: `flavor_ser.3`

这条信息可能已不适合当前版本，最后更新于1.30。

---

匈牙利粗鲁地回绝了我们的请求，他们并不明白，国家间的友谊需要相互的共同努力！

---

### 触发条件

- 无

### 只触发于

（请在这里描述触发条件）

---

**他们不知道如何展开外交工作吗？**

- 失去 **5** 威望
- 省份贝尔格莱德：
  - 如果：
    - 仅限于：
      - 不是：
        -
          ```
          is_permanent_claim = ROOT
          ```
        - 是和我国一样的核心
    - 我国获得该省永久宣称

## 第三罗马

> 事件 ID: `flavor_ser.4`

这条信息可能已不适合当前版本，最后更新于1.30。

---

为了庆祝我方的史诗般胜利，我军在新命名的沙皇格勒（前君士坦丁堡）举行了盛大的阅兵游行。于此，〈GetName〉的第三罗马之名将享誉世界，青史传名！

接下来就是决定我们新国家的首都。是留在我们伟大的城市〈Capital.GetName〉之中，还是迁都沙皇格勒？

---

### 触发条件

- DLC Emperor已激活

### 只触发于

（请在这里描述触发条件） 1 日

---

选择条件

**满足则可用**：

- 省份君士坦丁堡：
  - **不**是该国首都

**沙皇格勒将成为我们的首都！**

- 省份君士坦丁堡：
  - 省份成为新的 首都。若省份属于神罗但国家不属于，则省份离开神罗。
  - 转变为我国的宗教
  - 转变为 我国的文化
  - 省份首府改名为Carigrad
  - 获得省份修正 **「第三罗马」** 持续至游戏结束，并给予以下效果：
    - **+1** 年度正统性
    - **+100%** 本地人力修正
    - **−20%** 本地提升发展度花费
    - **+20%** 本地防御
    - **+20%** 本地税收修正

---

**总是可用：**

**〈Capital.GetName〉将流芳百世！**

- 首都：
  - 获得省份修正 **「第三罗马」** 持续至游戏结束，并给予以下效果：
    - **+1** 年度正统性
    - **+100%** 本地人力修正
    - **−20%** 本地提升发展度花费
    - **+20%** 本地防御
    - **+20%** 本地税收修正

---

NewPP limit report Cached time: 20240527102756 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.199 seconds Real time usage: 3.634 seconds Preprocessor visited node count: 2576/1000000 Post‐expand include size: 51587/2097152 bytes Template argument size: 24960/2097152 bytes Highest expansion depth: 15/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 36/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 3089.708 1 -total 83.34% 2574.856 1 Template:Version 13.09% 404.495 4 Template:Event 12.56% 388.066 4 Template:Infobox 9.26% 286.044 6 Template:Option 7.61% 235.261 14 Template:Icon 4.06% 125.358 10 Template:Icon/l 2.27% 70.127 5 Template:Flag 1.38% 42.721 1 Template:Icon/c 1.35% 41.703 4 Template:SVersion_event   Saved in parser cache with key wiki-wiki_:pcache:idhash:21514-0!canonical!zh and timestamp 20240527102753 and revision id 74682.
