---
type: 模组
title: CU_defines
version_scope: 未知
sources:
  - path: raw/wiki_md/09_模组与修改/CU_defines.md
    lines: 1-63
confidence: medium
last_compiled: 2026-11-22
en: 
---

# CU:defines

mod中的定义文件（defines.lua）同原版有所不同。这里汇总所有defines.lua中变动之处。

## NGame

- 结束时间改为1836.1.1，精V2狂喜

## NDiplomacy

- 和平条约部分：
  - 仅能从赔款中获取相当于对方3笔贷款的金币，每一笔20战争分数。
  - 转移贸易竞争力消耗120战争分数。
- 侵略扩张部分：
  - 割让省份，每发展度产生0.35AE
- 天朝与朝贡国部分：
  - 天朝不能从朝贡国那里得到所有的资源：人力、金钱、点数。（取而代之的是朝贡国转移贸易力量）
  - 每次改革消耗50天朝威望、100天威方可改革。
  - 每1稳定每年+0.5天威、发展度与荒废度的乘积和，每达到100，每年天威-2.0。
  - 朝贡、非朝贡、繁荣不加减天威。
- 其他：
  - 地图交换获取5威望。
  - 知识分享已经在1.28中恢复，每月增长0.05%，持续10年，消耗月收入的1%。

## NCountry

- 点数消耗：
  - 科技：700
  - 行政点造核：12/发展度
  - 降低通胀：100
  - 更换宿敌：50
  - 进攻土著：2
  - 降低厌战：50
  - 强化政府/改变文化/提升重商主义：9999（按钮被屏蔽）

## NEconomy

## NMilitary

## NAI

## NGovernment

- 政府改革与腐败脱钩并不再消耗行政点数（具体项目有具体的点数消耗）

**环球风云 • Common Universalis**

**省份机制**：行政负荷与容量 • 文化接纳度 • 识字率与思潮 • 发展机制 • 自动核心化 • 建筑 • 艺术品• 省份距离

**省份法令**：经济法案 • 文化与艺术法案 • 其他

**国家机制**：政府政策 • 顾问 • 征兵制 • 将领生成 • 阶层 • 殖民与贸易公司 • 宗教变动 • 科技• 理念组 • 理念政策 • 天朝 • 其他决议 • 其他新机制

**其他**：触发修正 • 静态修正 • 定义文件 • 加载界面 • 文件名列表

NewPP limit report Cached time: 20240530040917 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 0.075 seconds Real time usage: 0.087 seconds Preprocessor visited node count: 132/1000000 Post‐expand include size: 6523/2097152 bytes Template argument size: 2889/2097152 bytes Highest expansion depth: 7/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 11.787 1 Template:CUnavbox 100.00% 11.787 1 -total 72.23% 8.514 1 Template:Navbox 24.81% 2.924 4 Template:Navboxgroup 14.58% 1.719 1 Template:Clear   Saved in parser cache with key wiki-wiki_:pcache:idhash:19591-0!canonical!zh and timestamp 20240530040917 and revision id 61054.
