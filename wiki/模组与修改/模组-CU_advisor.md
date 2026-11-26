---
type: 模组
title: CU_advisor
version_scope: 未知
sources:
  - path: raw/wiki_md/09_模组与修改/CU_advisor.md
    lines: 1-69
confidence: medium
last_compiled: 2026-11-22
en: 
---

# CU:advisor

mod中的顾问会产生腐败。每一级顾问等级是**+0.05**年度腐败。（由于AI不知道这一点，因此mod会给使用2、3级顾问的AI各减少**0.02**和**0.05**腐败。）同时，对于中国皇帝而言，每一级等级还会提供**+0.05**天命。

与此同时，mod中还有**专家顾问**的概念。相较普通顾问，它们产生的腐败更少（**+0.03**/级）、天命更多（**+0.08**/级）、提供的加成也是普通顾问的1.2或者1.25倍。但是，他们的权重只有1，小于普通顾问（一般是4）。

还可以通过以下方式获取**专家顾问**：

- 阶级互动。但是这种互动一般会增加**1**腐败，也就是说一名3级顾问至少要存活17年才能“赚到”。
- 威望法案，消耗25威望获取一个2级顾问，只能确定其大类而不能确定其具体类型。
- 大学人才事件选项之一。这种情况下不能确定其大类。
- 儒教国家科举殿试阶段，也无法确定其大类。

mod中顾问能力同原版也有所不同。以下仅列出普通顾问能力

## 行政类

| 类型 | 加成 |
| --- | --- |
| 哲学家 | 教育效率**+10%** |
| 自然科学家 | 同原版 |
| 艺术家 | 年度威望**+1** |
| 财政专家 | 同原版 |
| 神学家 | 叛乱度**-1** |
| 市政官 | 商品产出**+10%** |
| 审讯官 | 传教力量**+0.8%** |

## 外交类

| 类型 | 加成 |
| --- | --- |
| 政治家 | 同原版 |
| 海军改革者 | 年度海军传统**+1** |
| 商人 | 同原版 |
| 殖民总督 | 移民增长**+10** |
| 外交家 | 改善关系效率**+25%** |
| 间谍首脑 | 同原版 |
| 航海家 | 额外移民概率**+5%**<br>每级别：殖民范围**+10%** |

## 军事类

| 类型 | 加成 |
| --- | --- |
| 陆军改革者 | 年度陆军传统**+1** |
| 陆军组织者 | 陆军士气**+10%** |
| 教官**（权重2）** | 同原版 |
| 军需官 | 增援速度**+25%** |
| 征兵官员 | 人力修正**+15%** |
| 要塞工程师 | 堡垒防御**+25%** |
| 陆军队长**（权重3）** | 同原版 |

**环球风云 • Common Universalis**

**省份机制**：行政负荷与容量 • 文化接纳度 • 识字率与思潮 • 发展机制 • 自动核心化 • 建筑 • 艺术品• 省份距离

**省份法令**：经济法案 • 文化与艺术法案 • 其他

**国家机制**：政府政策 • 顾问 • 征兵制 • 将领生成 • 阶层 • 殖民与贸易公司 • 宗教变动 • 科技• 理念组 • 理念政策 • 天朝 • 其他决议 • 其他新机制

**其他**：触发修正 • 静态修正 • 定义文件 • 加载界面 • 文件名列表

NewPP limit report Cached time: 20240530040853 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 0.132 seconds Real time usage: 0.155 seconds Preprocessor visited node count: 448/1000000 Post‐expand include size: 8143/2097152 bytes Template argument size: 3118/2097152 bytes Highest expansion depth: 8/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 46.997 1 -total 31.07% 14.601 1 Template:CUnavbox 22.34% 10.501 1 Template:Icon 22.07% 10.373 1 Template:Navbox 15.45% 7.260 1 Template:Icon/m 10.07% 4.732 2 Template:悬停 9.51% 4.471 19 Template:Green 8.62% 4.052 4 Template:Navboxgroup 6.30% 2.963 5 Template:Red 4.01% 1.886 1 Template:Clear   Saved in parser cache with key wiki-wiki_:pcache:idhash:19691-0!canonical!zh and timestamp 20240530040853 and revision id 61366.
