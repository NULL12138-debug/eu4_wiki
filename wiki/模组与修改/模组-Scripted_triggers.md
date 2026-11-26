---
type: 模组
title: Scripted_triggers
version_scope: 1.29+
sources:
  - path: raw/wiki_md/09_模组与修改/Scripted_triggers.md
    lines: 1-686
confidence: low
last_compiled: 2026-11-22
en: 
---

# Scripted triggers

- **主条目：[[机制-条件]]**

这是从游戏数据构造的[[机制-条件#脚本触发|脚本触发条件]]（Scripted triggers）列表。脚本代码位于：/Europa Universalis IV/common/scripted_triggers/:.txt。

作为修改资料，这个列表专注于快速查找代码，而且有可能随后续游戏版本重新构造。

程序员们可以从汉化包的.yml文件直接提取翻译文本，所以本页面未作翻译。如果确有必要的话，建议写在说明一列，或者在说明左侧插入名称列。

## 脚本触发列表

脚本代码位于：/Europa Universalis IV/common/scripted_triggers/00_scripted_triggers.txt。

### has_mil_advisor
- **条件**：其中之一： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]：
- **说明**：＃GENERAL TRIGGERS
#### has_mil_advisor_2
- **条件**：其中之一： ：2 ：2 ：2 ：2 ：2 ：2 ：2
#### has_mil_advisor_3
- **条件**：其中之一： ：3 ：3 ：3 ：3 ：3 ：3 ：3
#### has_adm_advisor
- **条件**：其中之一： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]：
#### has_adm_advisor_2
- **条件**：其中之一： ：2 ：2 ：2 ：2 ：2 ：2 ：2
#### has_adm_advisor_3
- **条件**：其中之一： ：3 ：3 ：3 ：3 ：3 ：3 ：3
#### has_dip_advisor
- **条件**：其中之一： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]： [[机制-顾问]]：
#### has_dip_advisor_2
- **条件**：其中之一： ：2 ：2 ：2 ：2 ：2 ：2 ：2
#### has_dip_advisor_3
- **条件**：其中之一： ：3 ：3 ：3 ：3 ：3 ：3 ：3
#### is_subject_other_than_tributary_trigger
- **条件**
  - custom_trigger_tooltip： • tooltip = is_subject_other_than_tributary_trigger_tooltip • 是[[机制-附属国]]：yes • 不是： 是[[机制-附属国]]类型：tributary_state
- **说明**：＃Ie Tags that cannot conduct independent diplomacy
#### is_free_or_tributary_trigger
- **条件**
  - custom_trigger_tooltip： • tooltip = is_free_or_tributary_trigger_tooltip • 其中之一： • 是[[机制-附属国]]：no • 是[[机制-附属国]]类型：tributary_state
- **说明**
  - ＃I.e. Tags that can conduct independent diplomacy
  - <br>
#### has_russian_government_interaction
- **条件**
  - 有DLC："Third Rome"
  - 其中之一： • 有政府改革：tsardom • 有政府改革：principality • 有政府改革：veche_republic
- **说明**：＃ Third Rome Triggers
#### ruler_has_good_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“calm personality”用于Template:Icon） • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“pious personality”用于 Template:Icon) • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“architectural visionary personality”用于 Template:Icon） • 统治者有[[机制-特质]]：
- **说明**
  - ＃RIGHTS OF MAN TRIGGERS
  - ＃Ruler personality triggers
#### ruler_has_good_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 统治者有[[机制-特质]]：（未识别的字符串“careful personality”用于Template:Icon） • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“benevolent personality”用于 Template:Icon） • 统治者有[[机制-特质]]：（未识别的字符串“charismatic negotiator personality”用于Template:Icon） • 统治者有[[机制-特质]]：
#### ruler_has_good_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 统治者有[[机制-特质]]：（未识别的字符串“bold fighter personality”用于 Template:Icon） • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“conqueror personality”用于Template:Icon） • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：
#### ruler_has_bad_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：
#### ruler_has_bad_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：（未识别的字符串“babbling buffoon personality”用于 Template:Icon） • 统治者有[[机制-特质]]：（未识别的字符串“cruel personality”用于Template:Icon） • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]： • 统治者有[[机制-特质]]：
#### ruler_has_bad_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - ＃其中之一：
  - 统治者有[[机制-特质]]：（未识别的字符串“craven personality”用于Template:Icon）
  - ＃
#### heir_has_good_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“calm personality”用于Template:Icon） • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“pious personality”用于 Template:Icon) • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“architectural visionary personality”用于 Template:Icon） • 继承人有[[机制-特质]]：
- **说明**：＃Heir personality triggers
#### heir_has_good_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 继承人有[[机制-特质]]：（未识别的字符串“careful personality”用于Template:Icon） • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“benevolent personality”用于 Template:Icon） • 继承人有[[机制-特质]]：（未识别的字符串“charismatic negotiator personality”用于Template:Icon） • 继承人有[[机制-特质]]：
#### heir_has_good_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 继承人有[[机制-特质]]：（未识别的字符串“bold fighter personality”用于 Template:Icon） • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“conqueror personality”用于Template:Icon） • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：
#### heir_has_bad_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：
#### heir_has_bad_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：（未识别的字符串“babbling buffoon personality”用于 Template:Icon） • 继承人有[[机制-特质]]：（未识别的字符串“cruel personality”用于Template:Icon） • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]： • 继承人有[[机制-特质]]：
#### heir_has_bad_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - ＃其中之一：
  - 继承人有[[机制-特质]]：（未识别的字符串“craven personality”用于Template:Icon）
  - ＃
#### consort_has_good_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“calm personality”用于Template:Icon） • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“pious personality”用于 Template:Icon) • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“architectural visionary personality”用于 Template:Icon） • 配偶有[[机制-特质]]：
- **说明**：＃Queen personality triggers
#### consort_has_good_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 配偶有[[机制-特质]]：（未识别的字符串“careful personality”用于Template:Icon） • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“benevolent personality”用于 Template:Icon） • 配偶有[[机制-特质]]：（未识别的字符串“charismatic negotiator personality”用于Template:Icon） • 配偶有[[机制-特质]]：
#### consort_has_good_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 配偶有[[机制-特质]]：（未识别的字符串“bold fighter personality”用于 Template:Icon） • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“conqueror personality”用于Template:Icon） • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：
#### consort_has_bad_adm_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：
#### consort_has_bad_dip_personality
- **条件**
  - 有DLC："Rights of Man"
  - 其中之一： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：（未识别的字符串“babbling buffoon personality”用于 Template:Icon） • 配偶有[[机制-特质]]：（未识别的字符串“cruel personality”用于Template:Icon） • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]： • 配偶有[[机制-特质]]：
#### consort_has_bad_mil_personality
- **条件**
  - 有DLC："Rights of Man"
  - ＃其中之一：
  - 配偶有[[机制-特质]]：（未识别的字符串“craven personality”用于Template:Icon）
  - ＃
#### can_have_center_of_reformation_trigger
- **条件**
  - 大陆：europe
  - 其中之一： • 宗教： 新教 • 宗教： 天主教 • 宗教： 改革宗
  - 不是： province_id = 118
  - 是在首都地区：yes
  - 是宗教改革中心：no
  - 是岛屿：no
  - expelling_minorities = no
  - [[机制-发展度]]：10
  - 不是： • 任何邻接省份： • 是宗教改革中心：yes
  - 不是： • 任何省份： • 地区：PREV • 是宗教改革中心：yes • 宗教：〈RELIGION〉
  - 不是： 有气候：arctic
  - 不是： 有气候：arid
  - 不是： 有地形：coastline
  - 不是： 有地形：coastal_desert
  - 不是： 有地形：steppe
  - 不是： 有地形：desert
  - 不是： 有地形：glacier
  - 不是： 有气候：tropical
- **说明**
  - ＃Province Scope
  - ＃〈RELIGION〉 needs to match the religion of the center that is being spawned.
#### province_viable_for_industrialization_events_trigger
- **条件**
  - 是直属州：yes
  - 不是： devastation = 1
  - 其中之一： • 是在首都地区：yes • 大陆：CAPITAL
  - ：100
- **说明**：＃Province Scope
#### unindustrialized_province_trigger
- **条件**
  - ＃不是： 有省份标识：canals_and_turnpikes_flag
  - ＃不是： 有省份标识：agricultural_revolution_province
  - 不是： 有省份标识：had_economic_urbanization
  - 不是： 有省份标识：swapped_to_cloth
  - 不是： 有省份标识：swapped_to_paper
  - 不是： 有省份标识：swapped_to_glass
  - 不是： 有省份标识：industrial_urbanization
  - 不是： 有省份标识：metalwork_center
  - 不是： 有省份标识：textile_center
  - 不是： 有省份标识：shipyards_of_x
- **说明**：＃Province Scope
#### industrialized_province_trigger
- **条件**
  - 其中之一： • ＃有省份标识：canals_and_turnpikes_flag • ＃有省份标识：agricultural_revolution_province • 有省份标识：had_economic_urbanization • 有省份标识：swapped_to_cloth • 有省份标识：swapped_to_paper • 有省份标识：swapped_to_glass • 有省份标识：industrial_urbanization • 有省份标识：metalwork_center • 有省份标识：textile_center • 有省份标识：shipyards_of_x
- **说明**：＃Province Scope
#### was_never_end_game_tag_trigger
- **条件**
  - :
  - 不是：was_tag = MUG
  - 不是：was_tag = TUR
  - 不是：was_tag = BYZ
  - 不是：was_tag = ROM
  - 不是：was_tag = HLR
  - 不是：was_tag = RUM
  - 不是：was_tag = QNG
  - 不是：was_tag = RUS
  - 不是：was_tag = PLC
  - 不是：was_tag = JAP
  - 不是：was_tag = YUA
  - 不是：was_tag = HIN
  - 不是：was_tag = BHA
  - 不是：was_tag = ARB
  - 不是：was_tag = PAP
  - 不是：was_tag = SPA
  - 不是：was_tag = GBR
  - 不是：was_tag = ITA
  - 不是：was_tag = GER
  - 不是：was_tag = MNG
  - 不是：was_tag = MGE
  - 不是：was_tag = SYN
  - 不是：was_tag = ADU
  - 不是：tag = MUG
  - 不是：tag = TUR
  - 不是：tag = BYZ
  - 不是：tag = ROM
  - 不是：tag = HLR
  - 不是：tag = RUM
  - 不是：tag = QNG
  - 不是：tag = RUS
  - 不是：tag = PLC
  - 不是：tag = JAP
  - 不是：tag = YUA
  - 不是：tag = HIN
  - 不是：tag = BHA
  - 不是：tag = ARB
  - 不是：tag = PAP
  - 不是：tag = SPA
  - 不是：tag = GBR
  - 不是：tag = ITA
  - 不是：tag = GER
  - 不是：tag = MNG
  - 不是：tag = MGE
  - 不是：tag = SYN
  - 不是：tag = ADU
- **说明**
  - ＃Country Scope
  - 不曾是：  [[MUG_莫卧儿]]
  - 不曾是：  [[TUR_奥斯曼]]
  - 不曾是：  [[BYZ_拜占庭]]
  - 不曾是：  [[ROM_罗马帝国]]
  - 不曾是：  [[机制-神圣罗马帝国]]
  - 不曾是：  [[RUM_罗姆]]
  - 不曾是：  [[QNG_大清]]
  - 不曾是：  [[RUS_俄罗斯]]
  - 不曾是：  [[PLC_波兰立陶宛联邦]]
  - 不曾是：  [[JAP_日本]]
  - 不曾是：  [[YUA_大元]]
  - 不曾是：  [[HIN_印度斯坦]]
  - 不曾是：  [[BHA_婆罗多]]
  - 不曾是：  [[ARB_阿拉伯]]
  - 不曾是：  [[机制-教宗国]]
  - 不曾是：  [[SPA_西班牙]]
  - 不曾是：  [[GBR_大不列颠]]
  - 不曾是：  [[ITA_意大利]]
  - 不曾是：  [[GER_德意志]]
  - 不曾是：  [[MNG_大明]]
  - 不曾是：  [[MGE_蒙古帝国]]
  - 不曾是：  智械
  - 不曾是：  [[ADU_安达卢西亚]]
  - 不是：  [[MUG_莫卧儿]]
  - 不是：  [[TUR_奥斯曼]]
  - 不是：  [[BYZ_拜占庭]]
  - 不是：  [[ROM_罗马帝国]]
  - 不是：  [[机制-神圣罗马帝国]]
  - 不是：  [[RUM_罗姆]]
  - 不是：  [[QNG_大清]]
  - 不是：  [[RUS_俄罗斯]]
  - 不是：  [[PLC_波兰立陶宛联邦]]
  - 不是：  [[JAP_日本]]
  - 不是：  [[YUA_大元]]
  - 不是：  [[HIN_印度斯坦]]
  - 不是：  [[BHA_婆罗多]]
  - 不是：  [[ARB_阿拉伯]]
  - 不是：  [[机制-教宗国]]
  - 不是：  [[SPA_西班牙]]
  - 不是：  [[GBR_大不列颠]]
  - 不是：  [[ITA_意大利]]
  - 不是：  [[GER_德意志]]
  - 不是：  [[MNG_大明]]
  - 不是：  [[MGE_蒙古帝国]]
  - 不是：  智械
  - 不是：  [[ADU_安达卢西亚]]
#### has_manufactory_trigger
- **条件**
  - custom_trigger_tooltip： • tooltip = has_manufactory_trigger_tooltip • 如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • 其中之一： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]： • [[机制-商品]]：
  - • • 有[[机制-建筑]]： • 否则如果： • 仅限于： • [[机制-商品]]： • 有[[机制-建筑]]： • 否则： • 有[[机制-建筑]]：
- **说明**：＃Province Scope
#### has_no_manufactory_trigger
- **条件**
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
  - 不是： 有[[机制-建筑]]：
- **说明**：＃Province Scope
#### has_dharma_elephants_trigger
- **条件**
  - 其中之一： • 有DLC："Dharma" • 有DLC："Dharma - Indian Sultanate Pack" • 有DLC："Dharma - Hindu Unit Pack" • 其中之一： • [[机制-文化]]组：hindusthani • [[机制-文化]]组：eastern_aryan • [[机制-文化]]组：western_aryan • [[机制-文化]]组：dravidian • [[机制-文化]]组：central_indic • [[机制-文化]]组：southeastasian_group • [[机制-文化]]组：burman • 主流文化：cham • 主流文化：sumatran • 主流文化：javanese • 主流文化：malayan • tag = CDL
- **说明**：＃Dali  [[CDL_大理]]
#### has_completed_all_reforms_trigger
- **条件**
  - 有DLC："Dharma"
  - 其中之一： • 有政府改革：political_absolutism_reform • 有政府改革：legislative_houses_reform • 有政府改革：strengthen_executive_powers_reform • 有政府改革：reinforce_republican_values_reform • 有政府改革：maintain_religious_head_reform • 有政府改革：battle_pope_reform
#### has_holy_order_trigger
- **条件**
  - custom_trigger_tooltip： • tooltip = "has_holy_order_trigger_tooltip" • 其中之一： • holy_order = jesuit_order • holy_order = dominican_order • holy_order = franciscan_order • holy_order = shadhili_order • holy_order = qadiri_order • holy_order = aissawa_order
#### same_govt_as_root_trigger
- **条件**
  - 其中之一： • 并且： • [[机制-政府]]：theocracy • **ROOT**： • [[机制-政府]]：theocracy
  - • 并且： • [[机制-政府]]：monarchy • **ROOT**： • [[机制-政府]]：monarchy
  - • 并且： • [[机制-政府]]：republic • **ROOT**： • [[机制-政府]]：republic
  - • 并且： • [[机制-政府]]：dictatorship • **ROOT**： • [[机制-政府]]：dictatorship
  - • 并且： • [[机制-政府]]：tribal • **ROOT**： • [[机制-政府]]：tribal
  - • 并且： • [[机制-政府]]：native • **ROOT**： • [[机制-政府]]：native
- **说明**：<br>
#### has_tax_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
- **说明**：＃ Building triggers
#### has_trade_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_production_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_manpower_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_shipyard_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_dock_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_forcelimit_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：
#### has_courthouse_building_trigger
- **条件**：其中之一： 有[[机制-建筑]]： 有[[机制-建筑]]：

## 开始屏幕脚本触发列表

脚本代码位于：/Europa Universalis IV/common/scripted_triggers/00_scripted_triggers_startup_screen.txt。

| 代码 | 条件 | 说明 |
| --- | --- | --- |
| `tag_with_plural_name_trigger` | • 其中之一： • tag = AKK • tag = ANU • tag = AZT • tag = BAH • tag = BLA • tag = CHG • tag = CHU • tag = CHV • tag = HOD • tag = HUR • tag = INC • tag = IRO • tag = KAC • tag = KMC • tag = MAM • tag = MAR • tag = MSY • tag = MUG • tag = OIR • tag = QAR • tag = RAS • tag = SHY • tag = TIM • tag = TUR • tag = YAS | #这些tag使用它们名字的复数形式<br>• • [[AKK_白羊]] • [[ANU_阿伊努]] • [[AZT_阿兹特克]] • [[BAH_巴赫曼尼]] • 黑脚 • [[CHG_东察合台]] • 楚科奇 • 察夫楚万尼 • 霍京 • [[HUR_休伦]] • [[INC_印加]] • [[IRO_易洛魁]] • 卡恰尔 • 堪察加 • [[MAM_马穆鲁克]] • [[MAR_马拉塔]] • [[MSY_穆沙沙]] • [[MUG_莫卧儿]] • [[OIR_瓦剌]] • [[QAR_黑羊]] • [[RAS_拉西]] • [[SHY_乌兹别克]] • [[TIM_帖木儿]] • [[TUR_奥斯曼]] • 亚斯 |

## 穆斯林学派脚本触发列表

脚本代码位于：/Europa Universalis IV/common/scripted_triggers/01_scripted_triggers_muslim_schools.txt。

| 代码 | 条件 | 说明 |
| --- | --- | --- |
| `has_sufi_sheikh_ul_islam_trigger` | • 有DLC = "Cradle of Civilization"<br>• 其中之一： • 有统治者修正：bad_sufi_modifier • 有统治者修正：ok_sufi_modifier • 有统治者修正：good_sufi_modifie | #Sheikh Ul Islam Triggers #Country Scope |
| `has_pious_sheikh_ul_islam_trigger` | • 有DLC = "Cradle of Civilization"<br>• 其中之一： • 有统治者修正：bad_pious_mufti_modifier • 有统治者修正：ok_pious_mufti_modifier • 有统治者修正：good_pious_mufti_modifie |  |
| `has_loyal_sheikh_ul_islam_trigger` | • 有DLC = "Cradle of Civilization"<br>• 其中之一： • 有统治者修正：bad_loyal_mufti_modifier • 有统治者修正：ok_loyal_mufti_modifier • 有统治者修正：good_loyal_mufti_modifie |  |
| `has_religious_scholars_trigger` | • custom_trigger_tooltip = { • tooltip = has_religious_scholars_trigger_tooltip • 其中之一： • 有国家修正：hanafi_scholar_modifier • 有国家修正：hanbali_scholar_modifier • 有国家修正：maliki_scholar_modifier • 有国家修正：shafii_scholar_modifier • 有国家修正：ismaili_scholar_modifier • 有国家修正：jafari_scholar_modifier • 有国家修正：zaidi_scholar_modifier<br>• } | #Any religious Scholar? #Country Scope |
| `scholar_from_our_school_trigger` | • 有国家修正：〈school〉_scholar_modifier<br>• ROOT = { • religious_school = { • group = muslim • school = 〈school〉_school • }<br>• } | #Scholars from where? #Country Scope |
| `our_scholar_matches_their_school_trigger` | • PREV = { 有国家修正：〈school〉_scholar_modifier }<br>• religious_school = { • group = muslim • school = 〈school〉_school<br>• } |  |
| `has_shia_school_trigger` | • 其中之一： • religious_school = { • group = muslim • school = ismaili_school • } • religious_school = { • group = muslim • school = jafari_school • } • religious_school = { • group = muslim • school = zaidi_school • } | #Uses one of the Shia schools: #Country |
| `has_sunni_school_trigger` | • 其中之一： • religious_school = { • group = muslim • school = hanbali_school • } • religious_school = { • group = muslim • school = hanafi_school • } • religious_school = { • group = muslim • school = shafii_school • } • religious_school = { • group = muslim • school = maliki_school • } | #Uses one of the Sunni schools: #Country |
| `hidden_progressive_opinion_for_scholar_trigger` | • hidden_trigger = { • reverse_has_opinion = { who = FROM value = -50 } • reverse_has_opinion = { who = FROM value = -25 } • reverse_has_opinion = { who = FROM value = 0 } • reverse_has_opinion = { who = FROM value = 25 } • reverse_has_opinion = { who = FROM value = 50 } • reverse_has_opinion = { who = FROM value = 75 } • reverse_has_opinion = { who = FROM value = 100 } • reverse_has_opinion = { who = FROM value = 125 }<br>• } | #Country Scope #Used to pick best fit to invite scholar. |
| `knows_of_scholar_country_capital_trigger` | • FROM = { • exists = yes • capital_scope = { • ROOT = { • has_discovered = PREV • } • }<br>• } | #Must know from scope to use this - Currently used only for religious scholars in religion file. |

## 省份修正脚本触发列表

脚本代码位于：/Europa Universalis IV/common/scripted_triggers/01_scripted_triggers_province_modifiers.txt。

代码

条件

说明

`has_river_estuary_trigger`

- custom_trigger_tooltip = {
  - tooltip = has_river_estuary_tooltip
  - 其中之一：
    - 有省份修正：river_estuary_modifier
    - 有省份修正：neva_estuary_modifier
    - 有省份修正：daugava_estuary_modifier
    - 有省份修正：neman_estuary_modifier
    - 有省份修正：vistula_estuary_modifier
    - 有省份修正：oder_estuary_modifier
    - 有省份修正：elbe_estuary_modifier
    - 有省份修正：weser_estuary_modifier
    - 有省份修正：ems_estuary_modifier
    - 有省份修正：rhine_estuary_modifier
    - 有省份修正：thames_estuary_modifier
    - 有省份修正：rhone_estuary_modifier
    - 有省份修正：gironde_estuary_modifier
    - 有省份修正：loire_estuary_modifier
    - 有省份修正：seine_estuary_modifier
    - 有省份修正：ebro_estuary_modifier
    - 有省份修正：douro_estuary_modifier
    - 有省份修正：tagus_estuary_modifier
    - 有省份修正：guadiana_estuary_modifier
    - 有省份修正：po_estuary_modifier
    - 有省份修正：danube_estuary_modifier
    - 有省份修正：dnestr_estuary_modifier
    - 有省份修正：dnieper_estuary_modifier
    - 有省份修正：volga_estuary_modifier
    - 有省份修正：don_estuary_modifier
    - 有省份修正：yangtze_estuary_modifier
    - 有省份修正：huang_he_estuary_modifier
    - 有省份修正：ganges_estuary_modifier
    - 有省份修正：djanges_estuary_modifier
    - 有省份修正：indus_estuary_modifier
    - 有省份修正：sindus_estuary_modifier
    - 有省份修正：euphrates_estuary_modifier
    - 有省份修正：nile_estuary_modifier
    - 有省份修正：gambia_estuary_modifier
    - 有省份修正：pearl_estuary_modifier
    - 有省份修正：parana_estuary_modifier
    - 有省份修正：mekong_estuary_modifier
    - 有省份修正：mississippi_estuary_modifier
    - 有省份修正：rio_grande_estuary_modifier
    - 有省份修正：niger_estuary_modifier
    - 有省份修正：saint_lawrence_estuary_modifier
    - 有省份修正：hudson_estuary_modifier
    - 有省份修正：nelson_eastuary_modifier
    - 有省份修正：godavari_estuary_modifier
    - 有省份修正：krodavari_estuary_modifier
    - 有省份修正：krishna_estuary_modifier
    - 有省份修正：chrishna_estuary_modifier
    - 有省份修正：kura_estuary_modifier
    - 有省份修正：mangaeza_estuary_modifier
    - 有省份修正：columbia_estuary_modifier
    - 有省份修正：delaware_estuary_modifier
    - 有省份修正：james_estuary_modifier
    - 有省份修正：santee_estuary_modifier
    - 有省份修正：guayas_estuary_modifier
    - 有省份修正：senegal_estuary_modifier
    - 有省份修正：zambezi_estuary_modifier
    - 有省份修正：red_river_estuary_modifier
    - 有省份修正：irrawaddy_estuary_modifier
    - 有省份修正：kongo_estuary_modifier
  - }
- }

- #不特别声明作用域则遍历所有省份
- #凡拥有表中所列任意一个河口修正的：

- 河口
- 涅瓦河河口
- 道加瓦河河口
- 尼曼河河口
- 维斯杜拉河口
- 奥得河河口
- 易北河河口
- 威悉河河口
- 埃姆斯河河口
- 莱茵河河口
- 泰晤士河河口
- 罗纳河河口
- 吉伦特河口
- 卢瓦尔河河口
- 塞纳河河口
- 埃布罗河河口
- 杜罗河河口
- 塔霍河河口
- 瓜达尔基维尔河河口
- 波河河口
- 多瑙河河口
- 德涅斯特河河口
- 第聂伯河河口
- 伏尔加河河口
- 顿河河口
- 长江口
- 黄河河口
- 恒河河口
- 江格斯河口
- 印度河河口
- 信度河河口
- 幼发拉底河河口
- 尼罗河河口
- 冈比亚河河口
- 珠江口
- 巴拉那河河口
- 湄公河河口
- 密西西比河河口
- 格兰德河河口
- 尼日尔河河口
- 圣劳伦斯河口
- 哈德孙河河口
- 纳尔逊河河口
- 哥达瓦里河河口
- 克罗达瓦里河河口
- 克里希纳河河口
- 克里希纳河河口
- 库那河河口
- 塔兹河河口
- 哥伦比亚河河口
- 特拉华河河口
- 詹姆斯河河口
- 桑蒂河河口
- 瓜亚斯河河口
- 塞内加尔河河口
- 赞比西河河口
- 红河河口
- 伊洛瓦底江口
- 刚果河河口

`has_no_river_estuary_trigger`

- custom_trigger_tooltip = {
  - tooltip = has_no_river_estuary_tooltip
  - 不是：{
    - 有省份修正：river_estuary_modifier
    - 有省份修正：neva_estuary_modifier
    - 有省份修正：daugava_estuary_modifier
    - 有省份修正：neman_estuary_modifier
    - 有省份修正：vistula_estuary_modifier
    - 有省份修正：oder_estuary_modifier
    - 有省份修正：elbe_estuary_modifier
    - 有省份修正：weser_estuary_modifier
    - 有省份修正：ems_estuary_modifier
    - 有省份修正：rhine_estuary_modifier
    - 有省份修正：thames_estuary_modifier
    - 有省份修正：rhone_estuary_modifier
    - 有省份修正：gironde_estuary_modifier
    - 有省份修正：loire_estuary_modifier
    - 有省份修正：seine_estuary_modifier
    - 有省份修正：ebro_estuary_modifier
    - 有省份修正：douro_estuary_modifier
    - 有省份修正：tagus_estuary_modifier
    - 有省份修正：guadiana_estuary_modifier
    - 有省份修正：po_estuary_modifier
    - 有省份修正：danube_estuary_modifier
    - 有省份修正：dnestr_estuary_modifier
    - 有省份修正：dnieper_estuary_modifier
    - 有省份修正：volga_estuary_modifier
    - 有省份修正：don_estuary_modifier
    - 有省份修正：yangtze_estuary_modifier
    - 有省份修正：huang_he_estuary_modifier
    - 有省份修正：ganges_estuary_modifier
    - 有省份修正：djanges_estuary_modifier
    - 有省份修正：indus_estuary_modifier
    - 有省份修正：sindus_estuary_modifier
    - 有省份修正：euphrates_estuary_modifier
    - 有省份修正：nile_estuary_modifier
    - 有省份修正：gambia_estuary_modifier
    - 有省份修正：pearl_estuary_modifier
    - 有省份修正：parana_estuary_modifier
    - 有省份修正：mekong_estuary_modifier
    - 有省份修正：mississippi_estuary_modifier
    - 有省份修正：rio_grande_estuary_modifier
    - 有省份修正：niger_estuary_modifier
    - 有省份修正：saint_lawrence_estuary_modifier
    - 有省份修正：hudson_estuary_modifier
    - 有省份修正：nelson_eastuary_modifier
    - 有省份修正：godavari_estuary_modifier
    - 有省份修正：krodavari_estuary_modifier
    - 有省份修正：krishna_estuary_modifier
    - 有省份修正：chrishna_estuary_modifier
    - 有省份修正：kura_estuary_modifier
    - 有省份修正：mangaeza_estuary_modifier
    - 有省份修正：columbia_estuary_modifier
    - 有省份修正：delaware_estuary_modifier
    - 有省份修正：james_estuary_modifier
    - 有省份修正：santee_estuary_modifier
    - 有省份修正：guayas_estuary_modifier
    - 有省份修正：senegal_estuary_modifier
    - 有省份修正：zambezi_estuary_modifier
    - 有省份修正：red_river_estuary_modifier
    - 有省份修正：irrawaddy_estuary_modifier
    - 有省份修正：kongo_estuary_modifier
  - }
- }

#未拥有表中任何一个河口修正的：

`province_with_special_goods_produced_trigger`

- 其中之一：
  - 有省份修正：stora_kopparberget_modifier
  - 有省份修正：granary_of_the_mediterranean
  - 有省份修正：ven_murano_glass_industry
  - 有省份修正：diamond_mines_of_golconda_modifier
  - 有省份修正：coffea_arabica_modifier
  - 有省份修正：skanemarket
  - 有省份修正：spice_islands_modifier
  - 有省份修正：comet_ore_modifier
  - 有省份修正：paradise_modifier
  - 有省份修正：cerro_rico_modifier
  - 有省份修正：ned_house_of_elzevir
  - 有省份修正：bookmarket_of_x
  - 有省份修正：grand_bank_fisheries
  - 有省份修正：diamond_district
  - 有省份修正：jingdezhen_kilns
  - 有省份修正：perfume_capital
- }

#凡拥有表中所列任何一个特殊产出修正的：

- 科帕尔贝里铜矿
- 地中海粮仓
- 穆拉诺玻璃工厂
- 戈尔孔达的钻石
- 阿拉比卡咖啡
- 斯科讷鱼市
- 香料群岛
- 彗星矿（随机新世界专属）
- 火山天堂（随机新世界专属）
- 富饶山
- 埃尔塞维尔家族
- 大书市
- 大浅滩渔场
- 钻石区
- 景德镇窑
- 香水之都

`province_without_special_goods_produced_trigger`

- 不是：{
  - 有省份修正：stora_kopparberget_modifier
  - 有省份修正：granary_of_the_mediterranean
  - 有省份修正：ven_murano_glass_industry
  - 有省份修正：diamond_mines_of_golconda_modifier
  - 有省份修正：coffea_arabica_modifier
  - 有省份修正：skanemarket
  - 有省份修正：spice_islands_modifier
  - 有省份修正：comet_ore_modifier
  - 有省份修正：paradise_modifier
  - 有省份修正：cerro_rico_modifier
  - 有省份修正：ned_house_of_elzevir
  - 有省份修正：bookmarket_of_x
  - 有省份修正：grand_bank_fisheries
  - 有省份修正：diamond_district
  - 有省份修正：jingdezhen_kilns
  - 有省份修正：perfume_capital
  - has_latent_trade_goods = coal
- }

未拥有表中所列任何一个特殊产出修正的：

`is_religious_center_province`

- 其中之一：
  - province_id = 118
  - province_id = 2075
  - province_id = 2099
  - province_id = 677
  - province_id = 385
  - province_id = 2311
  - province_id = 409
  - province_id = 2221
  - province_id = 2095

省份[[机制-触发修正]]：`religious_center`

- 罗马（118）是天主教
- 麦加（385）是逊尼派
- 希拉（409）是什叶派
- 拉萨（677）是金刚乘佛教
- 多亚巴（2075）是锡克教
- 瓦拉纳西（2095）是印度教
- 康提（2099）是佛教
- 萨马维（2311）是什叶派
- 马什哈德（2221）是什叶派
- 伊势（4359）是神道教——截至1.29.0版不在左侧的条件内。

## 参考资料

**模组制作**

**文档**：[[机制-控制台指令|效果指令]] • [[机制-条件|触发条件]] • [[机制-修正列表|修正]] • [[机制-作用域]] • [[机制-变量]] • [[模组-本地化]] • [[模组-可定制的本地化]]

**脚本**：[[模组-顾问修改|顾问]] • [[模组-时代修改|时代]] • [[模组-书签修改|书签]] • [[模组-建筑修改|建筑]] • [[模组-宣战理由修改|宣战理由]] • [[模组-殖民区域修改|殖民区域]] • [[机制-新建国家]] • [[模组-文化修改|文化]] • [[模组-决议修改|决议]] • [[模组-Defines|定义]] • [[模组-外交行动修改|外交行动]] • [[模组-灾难修改|灾难]] • [[模组-阶层修改|阶层]]• [[模组-事件修改|事件]] • [[模组-派系修改|派系]] • [[模组-政府修改|政府]] • [[模组-政府互动修改|政府互动（1.35）]] • [[模组-伟大工程修改|伟大工程]] • [[模组-历史修改|历史]] • [[模组-理念组修改|理念组]] • [[模组-思潮修改|思潮]] • [[模组-任务树修改|任务树]] • [[模组-旗舰修改|修正]] • [[模组-自定义国家修改|自定义国家]] • [[模组-政策修改|政策]] • [[模组-宗教修改|宗教]] •  [[模组-叛军修改|叛军]] • [[模组-附属国类型修改|附属国类型]] • [[模组-科技修改|科技]] • [[模组-贸易公司修改|贸易公司]] • [[模组-商品修改|商品]] • [[模组-单位修改|单位]] • [[模组-旗舰修改|旗舰]]

**地图**：[[模组-地图修改|地图]] • [[模组-随机新世界修改|随机新世界]] • [[模组-贸易节点修改|贸易节点]]

**图形**：[[模组-模型修改|3D模型]] • [[模组-界面修改|界面]] • [[模组-贴图库修改|贴图库]] • [[模组-字体修改|字体]] • 粒子特效 • 着色器 • [[机制-兵模]]

**音频**：[[模组-音乐修改|音乐]] • [[模组-音效修改|音效]]

**其它**：[[机制-控制台指令]] • 校验码 • JoroDox模组制作工具 • [[模组-Mod文件结构]] • Mod错误调试 • 验证器 • 运行文件

**教程**：[[模组-省份修改|添加省份]] • [[模组-成就修改]] • On actions • [[模组-模组制作]]

NewPP limit report Cached time: 20240527192022 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 3.364 seconds Real time usage: 15.621 seconds Preprocessor visited node count: 24908/1000000 Post‐expand include size: 117542/2097152 bytes Template argument size: 27914/2097152 bytes Highest expansion depth: 11/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 11427.997 1 -total 53.02% 6059.092 1 Template:Version 26.37% 3013.688 249 Template:Icon 13.59% 1553.051 72 Template:Flag 3.96% 452.772 33 Template:Icon/c 2.15% 245.616 27 Template:Icon/s 1.88% 214.315 15 Template:Icon/m 1.58% 180.816 3 Template:Religion 1.53% 174.301 12 Template:Icon/a 1.17% 133.188 10 Template:Icon/g   Saved in parser cache with key wiki-wiki_:pcache:idhash:17490-0!canonical!zh and timestamp 20240527192006 and revision id 80763.
