---
type: 模组
title: Scripted_function
version_scope: 全版本
sources:
  - path: raw/wiki_md/09_模组与修改/Scripted_function.md
    lines: 1-52
confidence: high
last_compiled: 2026-11-22
en: 
---

# Scripted function

功能脚本允许modders修改指定的硬编码机制。所有的脚本条目都是限制固定的，modders无法添加新的脚本。而且许多硬编码条目存在未显示的硬编码条件，这会导致modders的修改因为这些硬编码条件的限制而无法实现。

功能脚本允许拥有多个条件（condition），每个条件（condition）中可以包括有一个提示工具（tooltip），一个潜在条件（potential）和一个允许条件（allow）。 在省级功能脚本的代码中，ROOT指代省份，FROM指代国家。

潜在条件（potential）是应用功能脚本效果的前提条件。满足条件才能**可能**显示触发功相关能脚本。潜在条件（potential）同样也是提示工具（tooltip）能否显示的条件。

允许条件（allow）是应用功能脚本的筛选条件。满足条件就能触发功相关能脚本，当然，前提是要满足潜在条件（potential）。

例如，限制殖民国家只能在其首都所在的大陆进行殖民的功能脚本如下：

```
   can_colonize_province = {
       condition = {
           tooltip = "colonial_expansion_limit_tooltip"
           potential = {
               FROM = { is_colonial_nation = yes }
           }
           allow = {
               FROM = { capital_scope = { colonial_region = ROOT } }
           }
       }
   }
```

**模组制作**

**文档**：[[机制-控制台指令|效果指令]] • [[机制-条件|触发条件]] • [[机制-修正列表|修正]] • [[机制-作用域]] • [[机制-变量]] • [[模组-本地化]] • [[模组-可定制的本地化]]

**脚本**：[[模组-顾问修改|顾问]] • [[模组-时代修改|时代]] • [[模组-书签修改|书签]] • [[模组-建筑修改|建筑]] • [[模组-宣战理由修改|宣战理由]] • [[模组-殖民区域修改|殖民区域]] • [[机制-新建国家]] • [[模组-文化修改|文化]] • [[模组-决议修改|决议]] • [[模组-Defines|定义]] • [[模组-外交行动修改|外交行动]] • [[模组-灾难修改|灾难]] • [[模组-阶层修改|阶层]]• [[模组-事件修改|事件]] • [[模组-派系修改|派系]] • [[模组-政府修改|政府]] • [[模组-政府互动修改|政府互动（1.35）]] • [[模组-伟大工程修改|伟大工程]] • [[模组-历史修改|历史]] • [[模组-理念组修改|理念组]] • [[模组-思潮修改|思潮]] • [[模组-任务树修改|任务树]] • [[模组-旗舰修改|修正]] • [[模组-自定义国家修改|自定义国家]] • [[模组-政策修改|政策]] • [[模组-宗教修改|宗教]] •  [[模组-叛军修改|叛军]] • [[模组-附属国类型修改|附属国类型]] • [[模组-科技修改|科技]] • [[模组-贸易公司修改|贸易公司]] • [[模组-商品修改|商品]] • [[模组-单位修改|单位]] • [[模组-旗舰修改|旗舰]]

**地图**：[[模组-地图修改|地图]] • [[模组-随机新世界修改|随机新世界]] • [[模组-贸易节点修改|贸易节点]]

**图形**：[[模组-模型修改|3D模型]] • [[模组-界面修改|界面]] • [[模组-贴图库修改|贴图库]] • [[模组-字体修改|字体]] • 粒子特效 • 着色器 • [[机制-兵模]]

**音频**：[[模组-音乐修改|音乐]] • [[模组-音效修改|音效]]

**其它**：[[机制-控制台指令]] • 校验码 • JoroDox模组制作工具 • [[模组-Mod文件结构]] • Mod错误调试 • 验证器 • 运行文件

**教程**：[[模组-省份修改|添加省份]] • [[模组-成就修改]] • On actions • [[模组-模组制作]]

NewPP limit report Cached time: 20240528080542 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 0.952 seconds Real time usage: 8.670 seconds Preprocessor visited node count: 313/1000000 Post‐expand include size: 14725/2097152 bytes Template argument size: 7026/2097152 bytes Highest expansion depth: 9/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7976.392 1 -total 95.55% 7621.134 1 Template:Version 4.44% 353.900 1 Template:Modding_navbox 3.48% 277.786 1 Template:Navbox 2.60% 207.702 7 Template:Navboxgroup 0.83% 65.894 7 Template:悬停 0.46% 36.577 8 Template:白字 0.04% 2.857 1 Template:Clear   Saved in parser cache with key wiki-wiki_:pcache:idhash:24216-0!canonical!zh and timestamp 20240528080533 and revision id 81262.
