---
type: 模组
title: CU_dist
version_scope: 未知
sources:
  - path: raw/wiki_md/09_模组与修改/CU_dist.md
    lines: 1-24
confidence: medium
last_compiled: 2026-11-22
en: 
---

# CU:dist

和meiou&tax一样，mod为远离首都的省份添加了自治度上涨的debuff。但是有所不同的是，mt有一套完整的基于道路、地形与省份大小计算的沟通天数（效率）系统，而CU则简单粗暴，直接利用省份距离来计算自治度变动。

当然，像mt一样，你可以在某地修建陪都，但是陪都的计算也被简化：如果某地到陪都的距离短于首都，则取后者距离。每个陪都都会产生0.05腐败。

**环球风云 • Common Universalis**

**省份机制**：行政负荷与容量 • 文化接纳度 • 识字率与思潮 • 发展机制 • 自动核心化 • 建筑 • 艺术品• 省份距离

**省份法令**：经济法案 • 文化与艺术法案 • 其他

**国家机制**：政府政策 • 顾问 • 征兵制 • 将领生成 • 阶层 • 殖民与贸易公司 • 宗教变动 • 科技• 理念组 • 理念政策 • 天朝 • 其他决议 • 其他新机制

**其他**：触发修正 • 静态修正 • 定义文件 • 加载界面 • 文件名列表

NewPP limit report Cached time: 20240530040844 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 0.100 seconds Real time usage: 0.242 seconds Preprocessor visited node count: 112/1000000 Post‐expand include size: 6523/2097152 bytes Template argument size: 2889/2097152 bytes Highest expansion depth: 7/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 30.256 1 Template:CUnavbox 100.00% 30.256 1 -total 42.54% 12.870 1 Template:Navbox 15.29% 4.627 4 Template:Navboxgroup 8.34% 2.523 1 Template:Clear   Saved in parser cache with key wiki-wiki_:pcache:idhash:20028-0!canonical!zh and timestamp 20240530040844 and revision id 64498.
