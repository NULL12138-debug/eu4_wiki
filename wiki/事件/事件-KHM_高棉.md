---
type: 事件
title: 高棉事件
version_scope: 1.35+
sources:
  - path: raw/wiki_md/05_事件/高棉事件.md
    lines: 1-166
confidence: low
last_compiled: 2026-11-22
kind: 国家事件
tag: KHM
en: The_Dark_Age_of_Cambodia
---

# 高棉事件

这是  [[KHM_高棉]]的全部事件列表。脚本代码位于：/Europa Universalis IV/events/FlavorKHM.txt。

## 柬埔寨的黑暗时代

> 事件 ID: `khmer.1`

这条信息可能已不适合当前版本，最后更新于1.35。

---

荣极一时的高棉王朝终归没落，吴哥，这个高棉文明的心脏竟为泰族入侵者所毁弃。全柬埔寨的庙宇和城市无不沦为断壁残垣，〈Monarch.GetName〉国王勉力维持着〈Monarch.GetHerHis〉对新首都〈Capital.GetCapitalName〉城之外政局的控制。这是全高棉人的黑暗时刻。

---

### 触发条件

- 是  [[KHM_高棉]]

#### 只触发于

Start of the **「柬埔寨黑暗时代」** disaster

---

**卷土重来未可知。**

- 失去 **2** 稳定度
- 失去 **25** 威望

### 高棉复兴

> 事件 ID: `khmer.2`

这条信息可能已不适合当前版本，最后更新于1.35。

---

自从吴哥陷落以来，时局一直十分艰难，但通过〈Monarch.GetTitle〉的不懈努力，我们已让〈GetName〉从困顿之中重获新生。伟大的吴哥城和她恢弘庞大的庙宇建筑群已经得以重建，〈Monarch.GetTitle〉已将首都重新迁回了这里。乡村地带再次殷殷屯屯，我国人民的心灵也能得以满足。高棉帝国已经准备再度崛起了。

---

#### 触发条件

- 无

#### 只触发于

End of the **「柬埔寨黑暗时代」** disaster

---

#### 立即生效

- 潜在效果：
  - 设置国家 flag `had_dark_age`

---

**胜利属于〈GetName〉！**

- 获得 **1** 稳定度

### 〈GetName〉〈GovernmentName〉的信仰

> 事件 ID: `khmer.3`

这条信息可能已不适合当前版本，最后更新于1.35。

---

我们皈依上座部佛教信仰的过程远非一次平稳的过渡。一些人拒绝接受佛陀的教诲、仍在信奉印度教，而还有些人认为大乘佛法才是正道。既然我们已经实现了某种程度上的宗教和平，那么就应该决定采纳哪一种宗教作为国教。

---

#### 触发条件

- 无

#### 只触发于

已完成 **「信仰事务」** 任务

---

**上座部佛教信仰必将带领我们走向开悟。**

- 如果：
  - 仅限于：
    - 宗教是 上座部佛教
  - 获得 **10** 威望
- 否则：
  - 改变宗教为 上座部佛教
  - 失去 **1** 稳定度
- 授予阶层特权**「宫中的婆罗门」**
- 所有拥有的省份：
  - 仅限于：
    - 省份位于印度支那地区
    - 宗教是 印度教
  - 转变为我国的宗教

**我们应当回顾过去，重新接纳印度教。**

- 如果：
  - 仅限于：
    - 不是：
      - 宗教是 印度教
  - 改变宗教为 印度教
  - 失去 **1** 稳定度
- 否则：
  - 获得 **10** 威望
- 如果：
  - 仅限于：
    - DLC Wealth of Nations已激活
    - 宗教是 印度教
- 如果：
  - 仅限于：
    - 首都：
      - 不是：
        - 宗教是 印度教
  - 首都：
    - 改变宗教为 印度教
- 随机一个拥有的省份：
  - 仅限于：
    - 省份位于印度支那地区
    - 不是：
      - 宗教是 印度教
  - 改变宗教为 印度教
- 随机一个拥有的省份：
  - 仅限于：
    - 省份位于印度支那地区
    - 不是：
      - 宗教是 印度教
  - 改变宗教为 印度教

**大乘佛教乃是正道。**

- 如果：
  - 仅限于：
    - 不是：
      - 宗教是 大乘佛教
  - 改变宗教为 大乘佛教
- 否则：
  - 获得 **10** 威望
- 如果：
  - 仅限于：
    - 首都：
      - 不是：
        - 宗教是 大乘佛教
  - 首都：
    - 改变宗教为 大乘佛教

## 参考资料

NewPP limit report Cached time: 20240527201027 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.302 seconds Real time usage: 5.808 seconds Preprocessor visited node count: 2865/1000000 Post‐expand include size: 43400/2097152 bytes Template argument size: 21280/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 4991.615 1 -total 75.21% 3754.309 1 Template:Version 22.65% 1130.476 3 Template:Event 22.24% 1110.379 3 Template:Infobox 19.09% 952.794 5 Template:Option 17.91% 894.006 25 Template:Parse_icon 6.30% 314.696 25 Template:Icon 1.77% 88.223 4 Template:Icon/s 1.51% 75.456 2 Template:Flag 1.41% 70.180 3 Template:SVersion_event   Saved in parser cache with key wiki-wiki_:pcache:idhash:25024-0!canonical!zh and timestamp 20240527201021 and revision id 100933.
