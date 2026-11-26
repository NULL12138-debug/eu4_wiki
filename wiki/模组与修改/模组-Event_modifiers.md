---
type: 模组
title: Event_modifiers
version_scope: 1.29+
sources:
  - path: raw/wiki_md/09_模组与修改/Event_modifiers.md
    lines: 1-2837
confidence: low
last_compiled: 2026-11-22
en: 
---

# Event modifiers

这是从游戏数据构造的事件修正（Event modifiers）列表。脚本代码位于：/Europa Universalis IV/common/event_modifiers/*.txt。

作为修改资料，这个列表专注于快速查找代码，而且有可能随后续游戏版本重新构造。

程序员们可以从汉化包的.yml文件直接提取翻译文本，所以本页面未作翻译。如果确有必要的话，建议写在说明一列，或者在说明左侧插入名称列。

## 事件修正列表

脚本代码位于：/Europa Universalis IV/common/event_modifiers/00_event_modifiers.txt。

| 代码 | 修正作用 | 说明 |
| --- | --- | --- |
| `national_bank_interest` | • interest = -0.5 |  |
| `national_bank_inflation` | • inflation_reduction = 0.05 |  |
| `the_proper_old_ways` | • raze_power_gain = 0.20<br>• land_morale = 0.1<br>• global_trade_goods_size_modifier = -0.25 |  |
| `eth_mil_aid_from_portugal` | • land_morale = 0.25<br>• mil_tech_cost_modifier = -0.25<br>• discipline = 0.05<br>• global_manpower_modifier = 0.25 |  |
| `incompetent_fabrication` | • fabricate_claims_cost = 0.5<br>• ae_impact = 0.05 |  |
| `brilliant_diplomat` | • diplomatic_upkeep = 1<br>• ae_impact = -0.05 |  |
| `eng_tolerates_lollards` | • papal_influence = -1<br>• tolerance_heretic = 1 | #England / Great Britain |
| `eng_opposes_lollards` | • papal_influence = 1<br>• tolerance_own = 1 |  |
| `eng_court_star_chamber` | • global_unrest = -1<br>• stability_cost_modifier = 0.05 |  |
| `annexers_legacy` | • diplomatic_reputation = -3 |  |
| `improved_dip_reputation` | • diplomatic_reputation = 1 |  |
| `reduced_dip_reputation` | • diplomatic_reputation = -1 |  |
| `dip_jusitified_demands` | • unjustified_demands = -0.20<br>• ae_impact = -0.05 |  |
| `tolerant_society` | • stability_cost_modifier = 0.5<br>• tolerance_heretic = 1 |  |
| `intolerant_society` | • global_heretic_missionary_strength = 0.02<br>• tolerance_heretic = -2 |  |
| `religious_intolerance` | • global_heretic_missionary_strength = 0.01<br>• tolerance_heretic = -2<br>• tolerance_heathen = -2 |  |
| `religious_intolerance_enforced` | • technology_cost = 0.1<br>• tolerance_heretic = -2<br>• tolerance_heathen = -2 |  |
| `religious_tolerance` | • stability_cost_modifier = -0.1<br>• tolerance_heretic = 1<br>• tolerance_heathen = 1<br>• tolerance_own = -2 |  |
| `heretic_tolerance` | • global_missionary_strength = -0.1<br>• tolerance_heretic = 4<br>• tolerance_own = -3 |  |
| `forced_conversion` | • local_manpower_modifier = -0.4<br>• local_tax_modifier = -0.33<br>• local_unrest = 2 |  |
| `decreased_morale` | • land_morale = -0.10<br>• naval_morale = -0.10 |  |
| `domestic_improvements` | • diplomatic_reputation = -5 |  |
| `enforce_serfdom` | • global_unrest = 1<br>• global_manpower_modifier = 0.25 |  |
| `restrict_serfdom` | • global_unrest = -1<br>• global_manpower_modifier = -0.25 |  |
| `disarmament` | • global_manpower_modifier = -0.25<br>• land_morale = -0.25 |  |
| `support_monarch` | • legitimacy = 0.5 |  |
| `oppose_monarch` | • global_unrest = -1 |  |
| `alleviate_population` | • global_unrest = -1* |  |
| `starvation` | • global_autonomy = 0.05 |  |
| `suppress_free_thinkers` | • global_unrest = 1 |  |
| `bureaucratic_expansion` | • global_unrest = 1 |  |
| `bureaucratic_reduction` | • global_tax_modifier = -0.15 |  |
| `fight_inflation` | • interest = 3 |  |
| `mint_money` | • infantry_cost = 0.1<br>• build_cost = 0.1 |  |
| `financial_disaster` | • interest = 2<br>• global_unrest = 2<br>• global_autonomy = 0.02 |  |
| `encomienda_system` | • trade_goods_size = 1.0 |  |
| `support_troops` | • global_manpower_modifier = 0.10 |  |
| `obsolete_forces` | • global_unrest = 2<br>• infantry_cost = 0.25<br>• cavalry_cost = 0.25 |  |
| `isolate_rebels` | • global_unrest = 2<br>• stability_cost_modifier = 0.25 |  |
| `peasant_negotiation` | • global_tax_modifier = -0.25<br>• global_unrest = -2 |  |
| `rebel_negotiation` | • global_tax_modifier = -0.05<br>• stability_cost_modifier = 0.1 |  |
| `suppress_minority` | • local_manpower_modifier = -0.1<br>• local_unrest = 10 |  |
| `army_reform` | • land_morale = 0.20<br>• mil_tech_cost_modifier = -0.10 |  |
| `naval_reform` | • naval_morale = 0.20<br>• dip_tech_cost_modifier = -0.10 |  |
| `military_reform` | • dip_tech_cost_modifier = -0.05<br>• mil_tech_cost_modifier = -0.05<br>• naval_morale = 0.10<br>• land_morale = 0.10 |  |
| `competitive_advantage` | • trade_steering = 0.1 |  |
| `cooperation_with_merchant_class` | • trade_efficiency = 0.05<br>• yearly_corruption = -0.1 |  |
| `trade_collapse` | • trade_efficiency = -0.20 |  |
| `diplomatic_negotiation` | • global_tariffs = -0.25 |  |
| `trade_investment` | • dip_tech_cost_modifier = -0.1 |  |
| `disregard_natives` | • colonist_placement_chance = -0.05<br>• global_colonial_growth = -5 |  |
| `aid_natives` | • colonist_placement_chance = 0.02<br>• global_colonial_growth = 2 |  |
| `expand_colonial_territory` | • colonist_placement_chance = 0.05<br>• global_colonial_growth = 1 |  |
| `restrict_colonial_expansion` | • global_colonial_growth = -10 |  |
| `export_restrictions` | • global_trade_power = -0.2 |  |
| `military_reinforcement` | • local_manpower_modifier = 0.3 |  |
| `convert_heretics` | • global_unrest = 3<br>• global_missionary_strength = 0.01 |  |
| `heresy` | • local_manpower_modifier = -0.4<br>• local_unrest = 2<br>• local_tax_modifier = -0.33<br>• local_autonomy = 0.05 |  |
| `military_funding` | • global_manpower_modifier = 0.15 |  |
| `military_funding2` | • global_manpower_modifier = 0.15 |  |
| `disorder` | • global_unrest = 2 |  |
| `cut_military_investments` | • mil_tech_cost_modifier = 0.1 |  |
| `cut_trade_investments` | • dip_tech_cost_modifier = 0.1 |  |
| `cut_government_investments` | • adm_tech_cost_modifier = 0.1 |  |
| `debt_funding_plan` | • interest = -0.5 |  |
| `tax_reform` | • global_tax_modifier = 0.1 |  |
| `naval_improvements` | • dip_tech_cost_modifier = -0.1<br>• heavy_ship_cost = 0.10<br>• light_ship_cost = 0.10 |  |
| `naval_disarmament` | • dip_tech_cost_modifier = 0.10 |  |
| `tax_revolt` | • local_tax_modifier = -0.5 |  |
| `tax_reduction` | • local_tax_modifier = -0.1 |  |
| `church_functions` | • global_tax_modifier = -0.15<br>• papal_influence = 0.5 |  |
| `reduced_taxes_off` | • global_tax_modifier = -0.10 |  |
| `obscurantism` | • global_unrest = 2 |  |
| `blissful_ignorance` | • global_institution_spread = -0.05 |  |
| `exceptional_year` | • global_tax_modifier = 0.50 |  |
| `monetary_benefits` | • global_tax_modifier = 0.1 |  |
| `plague` | • trade_goods_size_modifier = -0.25 |  |
| `severe_plague_local` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• trade_goods_size_modifier = -0.25<br>• local_unrest = -3<br>• local_autonomy = 0.05 |  |
| `contained_plague_local` | • local_manpower_modifier = -0.1<br>• local_tax_modifier = -0.1<br>• trade_goods_size_modifier = -0.1<br>• local_unrest = -1<br>• local_autonomy = 0.01 |  |
| `trade_disaster` | • trade_efficiency = -0.15 |  |
| `medical_evolution` | • trade_goods_size_modifier = 0.25 |  |
| `trade_income_increase` | • trade_efficiency = 0.15 |  |
| `trade_income_loss` | • trade_efficiency = -0.05 |  |
| `tax_income_loss` | • global_tax_modifier = -0.1 |  |
| `tax_income_boost` | • global_tax_modifier = 0.1 |  |
| `scientific_evolution` | • adm_tech_cost_modifier = -0.1 |  |
| `land_investment` | • mil_tech_cost_modifier = -0.1 |  |
| `naval_investment` | • dip_tech_cost_modifier = -0.1 |  |
| `trading_investment` | • dip_tech_cost_modifier = -0.1 |  |
| `government_investment` | • adm_tech_cost_modifier = -0.1 |  |
| `reduced_stability_cost` | • stability_cost_modifier = -0.2 |  |
| `crushed_local_authority` | • max_absolutism = 20 | #Court and Country #Foreve |
| `central_authority_asserted` | • max_absolutism = 10 | #Foreve |
| `central_authority_subjected` | • max_absolutism = -10 | #For 10 years |
| `cnc_refused_to_pay_taxes` | • local_autonomy = 0.13 | #10 years |
| `cnc_local_authority_asserted` | • local_unrest = 4 | #5 Years |
| `hardline_court_and_country` | • global_unrest = 2<br>• global_autonomy = -0.05 |  |
| `negotiating_court_and_country` | • global_unrest = -1<br>• global_autonomy = 0.05 |  |
| `court_and_country_hardline_vs_separatists` | • local_unrest = 8 |  |
| `court_and_country_concessions_to_separatists` | • local_unrest = -2<br>• local_autonomy = 0.15 | #End Court and Country |
| `reform_tensions` | • global_unrest = 2 | #not used anymore |
| `colonial_tensions` | • local_unrest = 15 |  |
| `morale_boost` | • land_morale = 0.10<br>• discipline = 0.05<br>• recover_army_morale_speed = 0.2 |  |
| `deserters` | • land_morale = -0.10 |  |
| `battle_preparations` | • land_morale = 0.05<br>• global_regiment_recruit_speed = -0.1 |  |
| `theology` | • global_missionary_strength = 0.02 |  |
| `colonial_enthusiasm` | • colonist_placement_chance = 0.05<br>• global_colonial_growth = 25 |  |
| `colonial` | • colonist_placement_chance = 0.15 |  |
| `spy` | • spy_offence = 0.15<br>• global_spy_defence = 0.15 |  |
| `faster_ships` | • naval_maintenance_modifier = -0.05 |  |
| `slower_ships` | • naval_maintenance_modifier = 0.05 |  |
| `naval_developments` | • dip_tech_cost_modifier = -0.1 |  |
| `naval_hubris` | • dip_tech_cost_modifier = 0.10 |  |
| `blockade_tactics` | • blockade_efficiency = 0.20 |  |
| `slipping_standards` | • blockade_efficiency = -0.25 |  |
| `naval_technical_developments` | • dip_tech_cost_modifier = -0.1 |  |
| `concerned_shipwrights` | • dip_tech_cost_modifier = 0.1 |  |
| `recruits_flock` | • global_regiment_recruit_speed = -0.3 |  |
| `resist_conscription` | • global_regiment_recruit_speed = 0.3 |  |
| `grander_army` | • infantry_cost = -0.1<br>• cavalry_cost = -0.1 |  |
| `less_grand_army` | • infantry_cost = 0.1<br>• cavalry_cost = 0.1 |  |
| `military_improvements` | • mil_tech_cost_modifier = -0.1 |  |
| `military_complacency` | • mil_tech_cost_modifier = 0.1 |  |
| `adventuring_merchants` | • trade_range_modifier = 0.25<br>• envoy_travel_time = -0.20 |  |
| `poor_merchants` | • dip_tech_cost_modifier = 0.1 |  |
| `out_of_date_commerce` | • global_trade_power = -0.10 |  |
| `excellent_administration` | • global_tariffs = 0.2 |  |
| `corrupt_viceroys` | • global_tariffs = -0.10<br>• yearly_corruption = 0.1 |  |
| `production_improvements` | • production_efficiency = 0.10 |  |
| `production_stifled` | • production_efficiency = -0.10 |  |
| `successful_bureaucracy` | • global_tax_modifier = 0.1<br>• yearly_corruption = -0.1 |  |
| `hidden_agents` | • discovered_relations_impact = -0.50 |  |
| `better_rebel_support` | • rebel_support_efficiency = 0.5 |  |
| `extra_heir` | • heir_chance = 0.50 |  |
| `focus_on_covert_actions` | • diplomatic_upkeep = -1 |  |
| `corrupt_bureaucracy` | • yearly_corruption = 0.1 |  |
| `trade_policy_working` | • trade_efficiency = 0.05<br>• trade_range_modifier = 0.25 |  |
| `trade_policy_failing` | • trade_efficiency = -0.05 |  |
| `enhanced_spies` | • spy_offence = 0.2 |  |
| `spy_defections` | • spy_offence = -0.5 |  |
| `cabinet_dynamism` | • global_tax_modifier = 0.10 |  |
| `government_corruption` | • yearly_corruption = 0.1 |  |
| `minority_prospers` | • local_tax_modifier = 0.25 |  |
| `missionary_zeal` | • global_missionary_strength = 0.01 |  |
| `mil_boost` | • mil_tech_cost_modifier = -0.1 |  |
| `dip_boost` | • dip_tech_cost_modifier = -0.1 |  |
| `adm_boost` | • adm_tech_cost_modifier = -0.1 |  |
| `revolution_suffers` | • technology_cost = 0.05 |  |
| `serf_exploitation` | • global_trade_goods_size_modifier = 0.1 |  |
| `happy_people` | • stability_cost_modifier = -0.05 |  |
| `land_focus` | • mil_tech_cost_modifier = -0.10 |  |
| `naval_focus` | • dip_tech_cost_modifier = -0.10* |  |
| `lack_of_protection` | • trade_efficiency = -0.10<br>• trade_range_modifier = -0.1 |  |
| `innovation_wave` | • adm_tech_cost_modifier = -0.05<br>• dip_tech_cost_modifier = -0.05<br>• mil_tech_cost_modifier = -0.05 |  |
| `centralised_state` | • yearly_corruption = -0.1<br>• global_autonomy = -0.05 |  |
| `happy_provinces` | • global_tax_modifier = 0.1 |  |
| `unhappy_merchants` | • trade_efficiency = -0.10 |  |
| `excellent_vintage` | • global_unrest = -1 |  |
| `poor_uniforms` | • land_morale = -0.05 |  |
| `salt_crisis` | • production_efficiency = -0.1 |  |
| `good_supplies` | • heavy_ship_cost = -0.10<br>• light_ship_cost = -0.10 |  |
| `poor_copper` | • artillery_cost = 0.20 |  |
| `poor_iron` | • infantry_cost = 0.10<br>• cavalry_cost = 0.10 |  |
| `epidemic` | • production_efficiency = -0.05 |  |
| `storms` | • trade_goods_size_modifier = -0.50 |  |
| `harvest_fails` | • trade_goods_size_modifier = -0.50 |  |
| `tribal_succession_crisis` | • global_unrest = 10 |  |
| `the_statue_in_restraint_of_appeals` | • stability_cost_modifier = -0.10<br>• global_unrest = -1<br>• prestige = 0.5<br>• papal_influence = -10<br>• religion = yes |  |
| `the_abolish_slavery_act` | • global_tax_modifier = -0.05<br>• stability_cost_modifier = -0.05 |  |
| `old_rights_granted_to_nobility` | • global_autonomy = 0.05 |  |
| `condemn_western_influences` | • trade_efficiency = -0.08<br>• trade_efficiency = -0.08<br>• stability_cost_modifier = -0.06<br>• prestige = 0.5 |  |
| `revocation_of_restraint_of_appeals` | • global_missionary_strength = 0.01<br>• prestige = -1 |  |
| `hire_privateers` | • embargo_efficiency = 0.1<br>• privateer_efficiency = 0.25<br>• improve_relation_modifier = -0.10 |  |
| `counter_reformation` | • global_heretic_missionary_strength = 0.03<br>• papal_influence = 0.5<br>• missionaries = 2<br>• technology_cost = 0.05<br>• idea_cost = 0.05<br>• religion = yes |  |
| `russian_patriarchate` | • war_exhaustion_cost = -0.20 |  |
| `edict_de_nantes` | • tolerance_heretic = 2<br>• tolerance_own = -1<br>• religious_unity = 0.25 |  |
| `the_state_is_me` | • prestige = 0.5<br>• yearly_absolutism = 0.5 |  |
| `habsburg_dominance` | • diplomatic_reputation = 1 |  |
| `the_devshirme_system` | • global_manpower_modifier = 0.1 |  |
| `the_provincial_system` | • global_tax_modifier = 0.1<br>• global_unrest = 1 |  |
| `friday_prayers` | • tolerance_own = 1<br>• monthly_piety = -0.001<br>• diplomatic_reputation = -1 |  |
| `national_merchants` | • local_tax_modifier = -0.1<br>• global_trade_power = 0.05 |  |
| `the_societas_jesu` | • global_missionary_strength = 0.01<br>• papal_influence = 0.5 |  |
| `great_wall_reparations` | • defensiveness = 0.25<br>• fort_maintenance_modifier = 0.10 |  |
| `british_merchant_navy` | • global_tariffs = 0.05 |  |
| `britanna_rules_the_waves` | • leader_naval_manuever = 1 |  |
| `more_merchants` | • merchants = 1 |  |
| `efficienct_merchants` | • global_trade_power = 0.15 |  |
| `local_trade_focus` | • global_own_trade_power = 0.05<br>• global_foreign_trade_power = -0.05 |  |
| `global_trade_focus` | • global_own_trade_power = -0.05<br>• global_foreign_trade_power = 0.05 |  |
| `military_focus` | • infantry_cost = -0.05<br>• cavalry_cost = -0.05<br>• trade_efficiency = -0.02 |  |
| `trade_focus` | • trade_efficiency = 0.02<br>• infantry_cost = 0.05<br>• cavalry_cost = 0.05 |  |
| `trade_and_production_cutbacks` | • trade_efficiency = -0.08<br>• production_efficiency = -0.08<br>• global_manpower_modifier = 0.06<br>• global_ship_recruit_speed = -0.05<br>• global_regiment_recruit_speed = -0.05 |  |
| `military_cutbacks` | • trade_efficiency = 0.08<br>• production_efficiency = 0.08*<br>• global_manpower_modifier = -0.06<br>• global_ship_recruit_speed = 0.05<br>• global_regiment_recruit_speed = 0.05 |  |
| `short_term_boost` | • global_tax_modifier = 0.12<br>• global_unrest = 4 |  |
| `long_term_boost` | • global_tax_modifier = 0.06<br>• global_unrest = 1 |  |
| `decreased_military_funding` | • land_morale = -0.10<br>• discipline = -0.05<br>• global_manpower_modifier = -0.05 |  |
| `even_spread_of_investments` | • stability_cost_modifier = 0.1<br>• technology_cost = -0.06 |  |
| `financial_arguments` | • stability_cost_modifier = 0.2 |  |
| `emergency_plan` | • spy_offence = 0.3 |  |
| `bothersome_parliament` | • diplomatic_reputation = -1 |  |
| `infiltrator_in_the_cardinal_office` | • global_spy_defence = -0.1<br>• defensiveness = -0.10 |  |
| `religious_restriction` | • global_missionary_strength = 0.01<br>• stability_cost_modifier = 0.15 |  |
| `india_trade_co` | • merchants = 1<br>• global_trade_power = 0.05 |  |
| `dutch_india_trade_co` | • merchants = 1<br>• global_trade_power = 0.05<br>• range = 0.25 |  |
| `portuguese_india_trade_co` | • #merchants = 1<br>• #global_trade_power = 0.05<br>• trade_efficiency = 0.10 |  |
| `the_staple_port` | • province_trade_power_modifier = 0.25<br>• local_tax_modifier = 0.50 |  |
| `the_theme_system` | • global_manpower_modifier = 0.25 |  |
| `severe_trade_crisis` | • trade_efficiency = -0.25 |  |
| `minor_trade_crisis` | • trade_efficiency = -0.10 |  |
| `evangelical_system` | • local_missionary_strength = 0.05 |  |
| `missionary_falls_ill` | • local_missionary_strength = -0.05 |  |
| `missionary_failure` | • local_missionary_strength = -0.10 |  |
| `religious_tensions` | • local_tax_modifier = -0.25 |  |
| `founding_father` | • local_unrest = 3<br>• local_tax_modifier = 0.2 |  |
| `loyalist_stronghold` | • local_unrest = -1<br>• local_autonomy = -0.05 |  |
| `the_advancement_of_true_religion_act` | • global_institution_spread = -0.05<br>• global_missionary_strength = 0.005<br>• religion = yes |  |
| `the_blasphemy_act` | • global_missionary_strength = 0.01<br>• tolerance_heretic = -1<br>• religion = yes |  |
| `the_act_of_uniformity` | • global_missionary_strength = 0.01<br>• embracement_cost = 0.1<br>• religion = yes |  |
| `the_suffragan_bishop_act` | • stability_cost_modifier = -0.08<br>• global_tax_modifier = -0.04<br>• religion = yes |  |
| `the_conventicle_act` | • tolerance_heretic = -1<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `the_declaration_of_indulgence` | • tolerance_heretic = 1<br>• stability_cost_modifier = 0.05<br>• religion = yes |  |
| `de_heretico_comburendo` | • global_missionary_strength = 0.005<br>• global_tax_modifier = 0.02<br>• religion = yes |  |
| `the_test_act` | • tolerance_heretic = -1<br>• global_missionary_strength = 0.005<br>• religion = yes |  |
| `the_dissolution_of_the_monasteries` | • global_tax_modifier = 0.06<br>• stability_cost_modifier = 0.05<br>• religion = yes |  |
| `the_popery_act` | • global_missionary_strength = 0.005<br>• religion = yes |  |
| `the_sheikh_ul_islam` | • global_missionary_strength = 0.01<br>• religion = yes |  |
| `muslim_enforced_religion` | • global_heretic_missionary_strength = 0.02<br>• religion = yes |  |
| `khalifah` | • prestige = 0.5<br>• religion = yes |  |
| `sect_practices` | • global_unrest = -1<br>• religion = yes |  |
| `islamic_scholarly_centre` | • technology_cost = -0.05<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `superintendent_office` | • global_unrest = -1<br>• stability_cost_modifier = 0.06<br>• religion = yes |  |
| `monastic_education_system` | • global_missionary_strength = 0.01<br>• num_accepted_cultures = 1<br>• religion = yes |  |
| `the_anti_christian_edict` | • global_missionary_strength = 0.02<br>• improve_relation_modifier = -0.10<br>• religion = yes |  |
| `more_tariffs` | • global_tariffs = 0.10 |  |
| `master_of_mint_boost` | • inflation_reduction = 0.1 |  |
| `navigator_boost` | • range = 0.1 |  |
| `grand_captain_boost` | • land_morale = 0.20 |  |
| `army_organiser_boost` | • land_forcelimit_modifier = 0.1 |  |
| `commandant_boost` | • discipline = 0.1 |  |
| `quartermaster_boost` | • reinforce_speed = 0.15 |  |
| `recruitmaster_boost` | • global_manpower_modifier = 0.1 |  |
| `fortification_expert_boost` | • defensiveness = 0.20<br>• fort_maintenance_modifier = -0.25 |  |
| `inquisitor_boost` | • global_spy_defence = 0.1 |  |
| `religious_migration` | • local_missionary_strength = -0.25 |  |
| `improved_fortifications` | • local_defensiveness = 0.1 |  |
| `per_capita_tax` | • global_tax_modifier = 0.05<br>• religion = yes |  |
| `house_of_worship` | • idea_cost = -0.05<br>• stability_cost_modifier = 0.1<br>• religion = yes |  |
| `divine_faith` | • technology_cost = -0.06<br>• religion = yes |  |
| `muslim_resistance` | • tolerance_heathen = -2<br>• global_missionary_strength = 0.005<br>• religion = yes |  |
| `religious_sect_tolerance` | • tolerance_heretic = 1<br>• global_heretic_missionary_strength = -0.02<br>• religion = yes |  |
| `the_haridasa_movement` | • global_missionary_strength = 0.02<br>• stability_cost_modifier = -0.10<br>• religion = yes |  |
| `the_advaita_movement` | • global_missionary_strength = 0.02<br>• global_unrest = -1<br>• religion = yes |  |
| `godly_inspiration` | • global_unrest = -1<br>• stability_cost_modifier = 0.05<br>• religion = yes |  |
| `religious_sacrifices` | • prestige = 1<br>• stability_cost_modifier = -0.20<br>• religion = yes<br>• # global_unrest = 1 |  |
| `rite_of_passage` | • prestige = 0.5<br>• stability_cost_modifier = 0.05<br>• religion = yes |  |
| `church_taxes` | • global_tax_modifier = 0.1<br>• legitimacy = -0.1<br>• devotion = -0.1<br>• religion = yes |  |
| `neo_confucianism` | • tolerance_heretic = 2<br>• religion = yes |  |
| `denounce_taoism` | • global_unrest = 1<br>• global_missionary_strength = 0.005<br>• legitimacy = 1<br>• religion = yes |  |
| `enforcing_heritage` | • global_missionary_strength = 0.02<br>• tolerance_heathen = -1<br>• religion = yes |  |
| `sunday_schools` | • global_missionary_strength = 0.01<br>• religion = yes |  |
| `bad_discipline` | • discipline = -0.05 |  |
| `good_discipline` | • discipline = 0.025 |  |
| `local_fortress` | • local_defensiveness = 0.25 |  |
| `improved_fort_defense` | • defensiveness = 0.1 |  |
| `compromised_spy_defence` | • global_spy_defence = -0.25 |  |
| `smugglers_dominating` | • global_tax_modifier = -0.1<br>• trade_efficiency = -0.1 |  |
| `kingdom_of_god` | • global_manpower_modifier = 0.1<br>• prestige = 1<br>• devotion = 1 |  |
| `power_to_nobles` | • global_tax_modifier = -0.1 |  |
| `power_to_provinces` | • global_autonomy = 0.05 |  |
| `free_shipping_through_the_sound` | • province_trade_power_value = 15<br>• province_trade_power_modifier = 0.25 |  |
| `illegitimate_ruler` | • legitimacy = -1<br>• global_unrest = 2<br>• global_autonomy = 0.05 |  |
| `thalassocracy` | • navy_tradition = 0.25<br>• light_ship_cost = -0.1<br>• merchants = 1<br>• dip_tech_cost_modifier = -0.05 |  |
| `boom_economy` | • trade_efficiency = 0.3<br>• prestige = 1<br>• global_autonomy = -0.05 |  |
| `separation_of_powers` | • prestige = 0.5 |  |
| `cult_of_reason` | • global_unrest = 4<br>• prestige = -1<br>• technology_cost = -0.15<br>• stability_cost_modifier = 0.10 |  |
| `relief_from` | • global_unrest = -2<br>• stability_cost_modifier = -0.1 |  |
| `sought_after_bachelor` | • prestige = 1 |  |
| `a_woman_scorned` | • prestige = -2<br>• legitimacy = -5 |  |
| `blooming_renaissance` | • technology_cost = -0.05<br>• papal_influence = -1<br>• prestige = 0.5 |  |
| `the_sound_of_music` | • prestige = 1 |  |
| `way_of_tea` | • prestige = 0.5 |  |
| `controls_tea_trade` | • trade_value_modifier = 0.20 |  |
| `diwani_script` | • legitimacy = 1<br>• horde_unity = 1 |  |
| `dutch_masters` | • prestige = 0.5<br>• dip_tech_cost_modifier = -0.03<br>• trade_efficiency = 0.02<br>• global_tax_modifier = -0.04 |  |
| `guild_of_st_luke` | • prestige = 1<br>• global_tax_modifier = -0.05 |  |
| `the_last_joust` | • army_tradition = 1<br>• prestige = 0.5<br>• land_morale = 0.1 |  |
| `florentine_school` | • prestige = 1 |  |
| `byzantine_influx` | • technology_cost = -0.10 |  |
| `epic_to_monarch` | • prestige = 1 |  |
| `commedia_dellarte` | • prestige = 1 |  |
| `enlightenment_movement` | • technology_cost = -0.2<br>• global_missionary_strength = -0.03<br>• dip_tech_cost_modifier = -0.1<br>• adm_tech_cost_modifier = -0.15<br>• prestige = 0.1<br>• papal_influence = -10<br>• monthly_fervor_increase = -1<br>• church_power_modifier = -0.75<br>• global_unrest = 8 |  |
| `action_and_reaction` | • prestige = -1<br>• global_unrest = 6<br>• adm_tech_cost_modifier = 0.03<br>• mil_tech_cost_modifier = 0.03<br>• dip_tech_cost_modifier = 0.03<br>• stability_cost_modifier = 0.25 |  |
| `krantor_crane` | • global_trade_power = 0.05<br>• trade_efficiency = 0.1<br>• dip_tech_cost_modifier = -0.01 |  |
| `adler_von_lubeck` | • heavy_ship_cost = -0.02<br>• dip_tech_cost_modifier = -0.02<br>• global_ship_recruit_speed = -0.1<br>• naval_morale = 0.2 |  |
| `south_german_organ_tradition` | • prestige = 0.5 |  |
| `rome_reborn` | • prestige = 1<br>• global_tax_modifier = 0.05 |  |
| `rebel_sentiment` | • local_unrest = 15 |  |
| `conversion_zeal` | • global_heretic_missionary_strength = 0.10<br>• missionary_maintenance_cost = -0.33 |  |
| `religious_zeal_at_conv` | • local_missionary_strength = -1 |  |
| `papal_sanction_for_church_taxes` | • global_tax_modifier = 0.15<br>• religion = yes |  |
| `papal_indulgence` | • legitimacy = 1<br>• religion = yes |  |
| `usury_forgiven` | • interest = -0.25<br>• inflation_reduction = 0.1<br>• religion = yes |  |
| `severe_tax_reduction` | • local_tax_modifier = -0.5 |  |
| `papal_blessing` | • prestige = 1<br>• religion = yes |  |
| `papal_sanction_for_holy_war` | • manpower_recovery_speed = 0.15<br>• religion = yes |  |
| `papal_legate` | • diplomatic_reputation = 1<br>• religion = yes |  |
| `powerful_noble` | • local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.5 | ### EU3: ROTW ### |
| `mount_fuji_fail` | • prestige = -1 |  |
| `new_temple` | • prestige = 0.5 |  |
| `sword_hunter` | • prestige = 0.5 |  |
| `ninjas` | • spy_offence = 0.5<br>• global_spy_defence = 0.5 |  |
| `western_embassy_mission` | • adm_tech_cost_modifier = -0.05<br>• dip_tech_cost_modifier = -0.05<br>• mil_tech_cost_modifier = -0.05 |  |
| `local_christian_mission` | • local_unrest = 4<br>• adm_tech_cost_modifier = -0.03 |  |
| `a_batch_of_western_muskets` | • discipline = 0.05<br>• mil_tech_cost_modifier = -0.1 |  |
| `karesansui_garden` | • prestige = 0.5<br>• local_unrest = -1 |  |
| `sakoku_law` | • global_missionary_strength = 0.01<br>• global_institution_spread = -0.15<br>• tolerance_heathen = -2 |  |
| `sankin_kotai_daimyo` | • global_tax_modifier = -0.10<br>• global_manpower_modifier = -0.10 |  |
| `sankin_kotai` | • global_tax_modifier = 0.2<br>• global_manpower_modifier = 0.2 |  |
| `western_trade` | • global_missionary_strength = -0.05<br>• mil_tech_cost_modifier = -0.05<br>• prestige = -1 |  |
| `state_council` | • adm_tech_cost_modifier = -0.05 | #Korean modifiers |
| `hall_of_worthies` | • prestige = 0.5 |  |
| `sinmun_office` | • stability_cost_modifier = -0.05<br>• global_unrest = -1 |  |
| `sinmun_office_rejected` | • global_unrest = 2 |  |
| `manchu_alphabet` | • adm_tech_cost_modifier = -0.05 |  |
| `the_forbidden_city` | • stability_cost_modifier = -0.1<br>• prestige = 0.5 |  |
| `primas_germaniae` | • prestige = 0.5<br>• diplomatic_reputation = 1 | #HRE modifiers |
| `legatus_natus` | • prestige = 0.5<br>• papal_influence = 1<br>• #Not religion = yes as it's revoked via event. |  |
| `fort_in_disrepair` | • local_defensiveness = -0.5 |  |
| `unlawful_territory` | • local_manpower_modifier = -0.5<br>• local_unrest = 10<br>• local_tax_modifier = -0.33<br>• local_autonomy = 0.1 |  |
| `braveheart` |  | # Braveheart time |
| `bosphorous_sound_toll` | • province_trade_power_value = 10 | #for the toll |
| `sound_toll` | • province_trade_power_value = 20 |  |
| `centralization_modifier` | • global_autonomy = -0.05<br>• global_unrest = 1 | #Slider Replacements |
| `decentralization_modifier` | • global_autonomy = 0.05<br>• global_unrest = -1 |  |
| `aristocracy_modifier` | • cavalry_cost = -0.1<br>• trade_efficiency = -0.05 |  |
| `plutocracy_modifier` | • cavalry_cost = 0.1<br>• trade_efficiency = 0.05 |  |
| `serfdom_modifier` | • stability_cost_modifier = -0.15<br>• land_morale = -0.10<br>• yearly_corruption = 0.1 |  |
| `freesubjects_modifier` | • land_morale = 0.10<br>• stability_cost_modifier = 0.1 |  |
| `innovative_modifier` | • technology_cost = -0.05<br>• global_missionary_strength = -0.01 |  |
| `narrowminded_modifier` | • technology_cost = 0.05<br>• global_missionary_strength = 0.01 |  |
| `mercantilism_modifier` | • global_prov_trade_power_modifier = 0.1<br>• global_spy_defence = 0.1 |  |
| `freetrade_modifier` | • trade_efficiency = 0.1<br>• global_spy_defence = -0.1 |  |
| `offensive_modifier` | • siege_ability = 0.10 |  |
| `defensive_modifier` | • defensiveness = 0.20 |  |
| `land_modifier` | • infantry_cost = -0.2<br>• cavalry_cost = -0.2 |  |
| `naval_modifier` | • heavy_ship_cost = -0.1<br>• light_ship_cost = -0.1<br>• galley_cost = -0.1 |  |
| `quality_modifier` | • discipline = 0.05<br>• global_manpower_modifier = -0.1 |  |
| `quantity_modifier` | • discipline = -0.05<br>• global_manpower_modifier = 0.25 |  |
| `spread_of_enlightenment_ideals` | • global_unrest = 4<br>• global_institution_spread = 0.15 |  |
| `stora_kopparberget_modifier` | • trade_goods_size = 5.0 | #Special places #Great Copper Mountain |
| `cerro_rico_modifier` | • trade_goods_size = 3.0 | #Mountain of Riches - Potosí Silver Mines |
| `spice_islands_modifier` | • trade_goods_size = 3.0 | #Main entrepots of the Mollucas, point of origin for a large portion of the worlds spices |
| `skanemarket` | • trade_goods_size = 1.5 | #Skånemarknaden - Biggest Herring Market in Europe |
| `granary_of_the_mediterranean` | • trade_goods_size = 2.0 |  |
| `ven_murano_glass_industry` | • trade_goods_size = 2.0<br>• mr_guilds_influence = 0.02 |  |
| `diamond_mines_of_golconda_modifier` | • trade_goods_size = 4.0 | #The only major source of diamonds in the world for most of the game. |
| `jingdezhen_kilns` | • trade_goods_size = 2.5 |  |
| `coffea_arabica_modifier` | • trade_goods_size = 3.0 | #Removed by prices.32 event |
| `bookmarket_of_x` | • trade_goods_size = 1.0<br>• local_institution_spread = 0.25 | #Added by prices.36 event |
| `grand_bank_fisheries` | • trade_goods_size = 2.0 |  |
| `diamond_district` | • trade_goods_size = 0.5<br>• trade_value_modifier = 0.15 |  |
| `perfume_capital` | • trade_value_modifier = 0.15<br>• trade_goods_size = 0.5 |  |
| `comet_ore_modifier` | • trade_goods_size = 5.0 | #RNW Comet Mine |
| `paradise_modifier` | • trade_goods_size = 1<br>• local_development_cost = -0.1 | #RNW Paradise |
| `devils_gate_modifier` | • province_trade_power_value = 10<br>• local_development_cost = -0.05<br>• naval_forcelimit = 2<br>• picture = "province_trade_power_value" | #RNW Dividing Tile Modifie |
| `atlantean_remnants_modifier` | • technology_cost = -0.05<br>• local_institution_spread = 0.10 |  |
| `important_natural_harbor` | • province_trade_power_value = 10<br>• naval_forcelimit = 1<br>• local_development_cost = -0.05<br>• local_sailors_modifier = 0.25<br>• picture = "province_trade_power_value" | # Important Natural Harbo |
| `trade_post_modifier` | • province_trade_power_value = 10<br>• #naval_forcelimit = 1<br>• picture = "province_trade_power_value" | #Tradepost |
| `river_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" | # Important river estuaries # If you add any be sure to update the has_river_estuary_trigger scripted trigger too. |
| `neva_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `daugava_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `neman_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `vistula_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `oder_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `elbe_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `weser_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `ems_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `rhine_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `thames_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `rhone_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `gironde_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `loire_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `seine_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `ebro_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `douro_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `tagus_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `guadiana_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `po_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `danube_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `dnestr_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `dnieper_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `volga_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `don_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `yangtze_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `huang_he_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `ganges_estuary_modifier` | • province_trade_power_value = 5<br>• picture = "estuary_icon" | #One for each Ganges Mouth |
| `djanges_estuary_modifier` | • province_trade_power_value = 5<br>• picture = "estuary_icon" | #RNW |
| `indus_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `sindus_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" | #RNW |
| `euphrates_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `nile_estuary_modifier` | • province_trade_power_value = 5<br>• picture = "estuary_icon" | #Split between Rashid and Dumyat |
| `gambia_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `pearl_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `parana_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `mekong_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `mississippi_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `rio_grande_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `niger_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `saint_lawrence_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `hudson_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `nelson_eastuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `godavari_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `krodavari_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `krishna_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `chrishna_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" | #RNW |
| `kura_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `mangaeza_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `columbia_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `delaware_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `james_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `santee_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `guayas_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `senegal_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `zambezi_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `red_river_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `irrawaddy_estuary_modifier` | • province_trade_power_value = 5<br>• picture = "estuary_icon" | #Split over 2 provinces |
| `kongo_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `lollards` | • local_unrest = 20<br>• local_autonomy = 0.1 | # England flavor modifiers |
| `justices_of_peace` | • stability_cost_modifier = -0.1<br>• state_maintenance_modifier = -0.1 |  |
| `the_admirality` | • navy_tradition = 0.5<br>• prestige_from_naval = 0.05 |  |
| `the_royal_army` | • army_tradition = 0.3<br>• prestige_from_land = 0.03 |  |
| `the_heresy_act` | • tolerance_heretic = -2<br>• global_unrest = 1<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `religious_freedom_act` | • tolerance_heretic = 2<br>• global_unrest = -1<br>• global_missionary_strength = -0.01<br>• religion = yes |  |
| `the_petition_of_rights` | • global_trade_goods_size_modifier = 0.05<br>• global_tax_modifier = -0.05<br>• global_manpower_modifier = -0.05<br>• global_unrest = -1 |  |
| `refusal_of_petition_of_rights` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.1<br>• local_unrest = 3 |  |
| `the_decree_of_indulgence` | • tolerance_heretic = 2<br>• global_missionary_strength = -0.01 |  |
| `bill_of_test` | • tolerance_heretic = -2<br>• global_missionary_strength = 0.01 |  |
| `harsh_punishment` | • local_unrest = 3 |  |
| `the_muskovy_trade_company` | • trade_efficiency = 0.01 |  |
| `low_fertility` | • heir_chance = -0.5 |  |
| `importing_food` | • global_unrest = -1<br>• global_tax_modifier = -0.25 |  |
| `plundering_soldiers` | • global_unrest = 2<br>• global_autonomy = 0.05 |  |
| `legitimacy_questioned` | • land_morale = -0.1<br>• global_regiment_recruit_speed = -0.1 |  |
| `benign_ruler` | • global_unrest = -1 |  |
| `rebel_leaders_executed` | • global_unrest = 3 |  |
| `wotr_local_support` | • local_unrest = -3 |  |
| `wotr_local_support_for_lancaster` | • local_unrest = 10 |  |
| `wotr_local_support_for_york` | • local_unrest = 10 |  |
| `local_concessions` | • local_unrest = -3 |  |
| `disgruntled_nobles` | • local_unrest = 1 |  |
| `rebel_refugees` | • local_unrest = 10<br>• local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.5 |  |
| `rebel_stronghold` | • local_defensiveness = 2.0<br>• local_unrest = 10<br>• local_manpower_modifier = -1.0<br>• local_tax_modifier = -1.0<br>• local_autonomy = 0.25 |  |
| `new_model_army` | • land_morale = 0.10<br>• naval_morale = 0.10<br>• global_manpower_modifier = -0.1<br>• global_unrest = 1 |  |
| `vasa_centralization_reforms` | • global_autonomy = -0.05 | # Sweden flavor modifiers |
| `church_reduction` | • global_unrest = 1<br>• religion = yes |  |
| `wallon_immigrants` | • trade_goods_size = 0.2 |  |
| `swedish_military_reforms` | • infantry_cost = -0.1<br>• land_morale = 0.05 |  |
| `swedish_mercenary_core` | • merc_maintenance_modifier = -0.1<br>• possible_mercenaries = 0.5 |  |
| `swedish_naval_reforms` | • heavy_ship_cost = -0.1<br>• naval_morale = 0.05 |  |
| `swedish_mercantile_reforms` | • global_prov_trade_power_modifier = 0.10 |  |
| `swedish_free_trade_policy` | • trade_efficiency = 0.1 |  |
| `swedish_colonial_reforms` | • global_tariffs = 0.10 |  |
| `the_absolutism` | • global_autonomy = -0.05<br>• max_absolutism = 20 |  |
| `swedish_court_of_appeals` | • stability_cost_modifier = -0.1 |  |
| `aristocratic_privileges` | • global_tax_modifier = -0.10 |  |
| `quarter_reduction_of_charles_x` | • local_unrest = 3 |  |
| `quarter_reduction_of_christina` | • local_unrest = 3 |  |
| `reduction_of_charles_xi` | • global_unrest = 5 |  |
| `increased_contributions` | • cavalry_cost = -0.10 |  |
| `aligned_with_aristocracy` | • global_autonomy = 0.1 |  |
| `reduction_compromise` | • global_tax_modifier = -0.10 |  |
| `the_great_army_reorganization` | • land_maintenance_modifier = -0.10 |  |
| `tenement_soldiers` | • local_manpower_modifier = 0.1<br>• local_tax_modifier = -0.1 |  |
| `the_product_act` | • trade_efficiency = 0.05<br>• trade_range_modifier = 0.1 |  |
| `the_conventicle_edict` | • tolerance_own = 1 |  |
| `pietism` | • tolerance_heretic = 1 |  |
| `traitorous_officers` | • local_unrest = 5 |  |
| `executed_officers` | • land_morale = -0.1<br>• naval_morale = -0.1<br>• global_regiment_recruit_speed = -0.1<br>• global_ship_recruit_speed = -0.1 |  |
| `gustav_iv_reforms` | • local_unrest = 1 |  |
| `the_act_of_union_and_security` | • global_unrest = -1 |  |
| `the_great_agricultural_reform` | • production_efficiency = 0.05 |  |
| `improved_industrialization` | • production_efficiency = 0.05<br>• trade_efficiency = 0.05<br>• trade_range_modifier = 0.1 |  |
| `age_of_fredom` | • global_unrest = -1<br>• max_absolutism = -20 |  |
| `dacke_feud_trade_embargo` | • local_production_efficiency = -0.1<br>• local_manpower_modifier = -0.25<br>• local_unrest = -3 |  |
| `the_hats_trade_restrictions` | • local_tax_modifier = 0.1<br>• local_unrest = 1 |  |
| `local_free_trade` | • trade_goods_size_modifier = -0.5 |  |
| `dhimmi_building_restrictions` | • tolerance_own = 0.5<br>• tolerance_heathen = -0.5 |  |
| `pomjestija_reform` | • mil_tech_cost_modifier = -0.10<br>• land_morale = 0.1 | # Russia flavor modifiers |
| `novgorodian_reform` | • global_institution_spread = 0.25<br>• trade_efficiency = 0.1 |  |
| `opposition_crushed` | • stability_cost_modifier = -0.1 |  |
| `kormlenije_abolished` | • adm_tech_cost_modifier = -0.1 |  |
| `chamber_of_finance` | • global_tax_modifier = 0.1 |  |
| `enserfed_peasants` | • global_manpower_modifier = 0.1<br>• global_institution_spread = -0.10<br>• global_unrest = -1 |  |
| `legal_serfdom` | • global_manpower_modifier = 0.2<br>• global_institution_spread = -0.20 |  |
| `deteriorating_economy` | • global_trade_goods_size_modifier = -0.25<br>• global_unrest = 5 |  |
| `autonomous_provinces` | • global_unrest = -1<br>• global_autonomy = 0.05 |  |
| `governmental_reforms` | • production_efficiency = 0.1<br>• trade_efficiency = 0.1 |  |
| `russian_absolutism` | • legitimacy = 1<br>• global_autonomy = -0.04<br>• yearly_absolutism = 1.0 |  |
| `state_controlled_church` | • global_tax_modifier = 0.1<br>• stability_cost_modifier = -0.1 |  |
| `mercantilist_reforms` | • global_prov_trade_power_modifier = 0.05 |  |
| `free_trade_reforms` | • trade_efficiency = 0.05 |  |
| `complete_serfdom` | • global_manpower_modifier = 0.25<br>• global_institution_spread = -0.30 |  |
| `increased_freedom` | • land_morale = 0.1 |  |
| `restricted_serfdom` | • global_unrest = -1<br>• technology_cost = 0.25 |  |
| `western_reforms` | • embracement_cost = -0.2<br>• global_institution_spread = 0.25 |  |
| `reversed_reforms` | • technology_cost = 0.1 |  |
| `western_governmental_influence` | • adm_tech_cost_modifier = -0.1 |  |
| `western_military_influence` | • global_regiment_recruit_speed = -0.05<br>• artillery_cost = 0.1 |  |
| `western_naval_influence` | • global_ship_recruit_speed = -0.05<br>• global_ship_cost = -0.05 |  |
| `insane_ruler` | • heir_chance = -0.75<br>• global_unrest = 3 |  |
| `famine` | • global_trade_goods_size_modifier = -0.25 |  |
| `fighting_famine` | • global_trade_goods_size_modifier = -0.1 |  |
| `severe_famine` | • global_trade_goods_size_modifier = -0.5 |  |
| `severe_plague` | • global_tax_modifier = -0.1<br>• global_manpower_modifier = -0.25 |  |
| `contained_plague` | • global_tax_modifier = -0.05<br>• global_manpower_modifier = -0.1 |  |
| `armed_brigands` | • local_tax_modifier = -0.5<br>• local_manpower_modifier = -0.5 |  |
| `usurper_on_the_throne` | • technology_cost = 0.33<br>• stability_cost_modifier = 0.33<br>• global_unrest = 5<br>• advisor_cost = 0.5 |  |
| `bad_free_trade_merchants` | • global_own_trade_power = -0.33 |  |
| `public_works_of_cairo` | • local_development_cost = -0.1 |  |
| `mam_large_festitives` | • global_unrest = -2 |  |
| `mam_recover_from_plague` | • local_manpower_modifier = -0.25<br>• local_unrest = -3<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 | #yes, its less likely with revolts. |
| `mlo_cheap_mercs` | • merc_maintenance_modifier = -0.33 |  |
| `encourage_culture` | • prestige_decay = -0.01 |  |
| `laws_of_the_burgos` | • global_trade_goods_size_modifier = -0.05<br>• global_unrest = -2 |  |
| `native_unrest` | • local_unrest = 5 |  |
| `the_new_laws` | • local_production_efficiency = -0.1<br>• local_unrest = 1 |  |
| `severe_native_unrest` | • local_unrest = 10 |  |
| `casa_de_contratacion` | • colonist_placement_chance = 0.01<br>• global_colonial_growth = 5 |  |
| `port_to_the_new_world` | • province_trade_power_value = 20 |  |
| `the_fuggers` | • interest = -0.25 |  |
| `concessions_to_the_peasantry` | • global_tax_modifier = -0.1<br>• global_autonomy = 0.05 |  |
| `foreign_ruler` | • local_unrest = 3<br>• local_tax_modifier = -0.25<br>• local_autonomy = 0.05 |  |
| `colonial_governors` | • global_tariffs = 0.10<br>• local_unrest = 10 |  |
| `centralized_colony_rule` | • global_tariffs = -0.25<br>• local_unrest = 3 |  |
| `liberal_constitution` | • reduced_liberty_desire = 5<br>• state_maintenance_modifier = -0.05 |  |
| `noble_influences` | • global_tax_modifier = -0.1<br>• production_efficiency = 0.1<br>• stability_cost_modifier = 0.1 |  |
| `religious_fanatics` | • local_defensiveness = 2.0<br>• local_missionary_strength = -0.25 |  |
| `religious_violence` | • local_manpower_modifier = -0.15<br>• local_tax_modifier = -0.15 |  |
| `religious_massacre` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• global_missionary_strength = 0.01 |  |
| `support_heretics` | • tolerance_heretic = 4<br>• tolerance_own = -2<br>• global_unrest = 3 |  |
| `french_catholics` | • tolerance_heretic = -2<br>• tolerance_own = 1<br>• global_unrest = 3 |  |
| `french_protestants` | • tolerance_heretic = -2<br>• tolerance_own = 1<br>• global_unrest = 3 |  |
| `permanent_tax_system` | • local_unrest = 5 |  |
| `concessions_to_the_nobility` | • global_tax_modifier = -0.1<br>• adm_tech_cost_modifier = 0.1 |  |
| `academie_francaise` | • adm_tech_cost_modifier = -0.025 |  |
| `colbert_economic_reforms` | • global_tax_modifier = 0.10<br>• production_efficiency = 0.10 |  |
| `colbert_trade_reforms` | • global_own_trade_power = 0.15<br>• trade_steering = 0.20 |  |
| `colbert_naval_reforms` | • global_ship_cost = -0.1 |  |
| `construction_of_versailles` | • global_tax_modifier = -0.03 |  |
| `versailles` | • prestige = 0.25<br>• legitimacy = 0.5 |  |
| `five_percent_tax` | • global_tax_modifier = 0.10<br>• global_unrest = 1 |  |
| `five_percent_tax_with_exceptions` | • global_tax_modifier = 0.05 |  |
| `turgots_economic_reforms` | • global_tax_modifier = 0.10<br>• inflation_reduction = -0.1<br>• global_unrest = 1 |  |
| `necker_reforms` | • interest = -0.25 |  |
| `economic_reforms` | • global_unrest = 2<br>• global_tax_modifier = 0.05<br>• interest = -0.25 |  |
| `social_reforms` | • stability_cost_modifier = -0.1 |  |
| `the_reign_of_terror` | • global_unrest = -1<br>• global_tax_modifier = -0.1<br>• production_efficiency = -0.1<br>• global_autonomy = -0.05 |  |
| `counter_espionage` | • spy_offence = 0.20 |  |
| `spies_investigate` | • spy_offence = 0.20 |  |
| `investigating_spies` | • spy_offence = 0.20 |  |
| `shady_people` | • spy_offence = 0.20 |  |
| `reduceed_war_expenditures` | • war_exhaustion = 0.1 |  |
| `mehmeds_economic_reforms` | • global_own_trade_power = 0.25* |  |
| `tur_army_reform` | • infantry_power = 0.1 |  |
| `tur_army_and_navy_reform` | • infantry_power = 0.05<br>• galley_power = 0.1 |  |
| `tur_navy_reform` | • galley_power = 0.2 |  |
| `tur_janissaries_timer` |  |  |
| `tur_janissaries_salary` | • is_janissary_modifier = yes<br>• land_maintenance_modifier = 0.1 | #Without CoC this part is ignored and this becomes a normal global modifier. |
| `enderun_academy` | • discipline = 0.025 |  |
| `expanded_timariot_system` | • cavalry_power = 0.10 |  |
| `expanded_royal_bureaucracy` | • technology_cost = -0.1<br>• idea_cost = -0.1<br>• global_tax_modifier = 0.1<br>• stability_cost_modifier = 0.1 |  |
| `imperial_halic_shipyard` | • global_ship_cost = -0.05 |  |
| `kosem_sultana` | • technology_cost = -0.1<br>• idea_cost = -0.1 |  |
| `koprulu_family` | • global_tax_modifier = 0.1<br>• yearly_corruption = -0.2 |  |
| `reformes_of_kemankes` | • global_tax_modifier = 0.05<br>• global_ship_cost = -0.1 |  |
| `semi_autonomous_bey` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.5<br>• local_production_efficiency = -0.5<br>• local_missionary_strength = -0.05<br>• local_unrest = -2<br>• local_autonomy = 0.05 |  |
| `autonomous_bey` | • local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.75<br>• local_production_efficiency = -0.75<br>• local_missionary_strength = -0.1<br>• local_unrest = -4<br>• local_autonomy = 0.1 |  |
| `upset_bey` | • local_unrest = 10 |  |
| `corrupt_bey` | • local_tax_modifier = -0.1 |  |
| `mutinous_soldiers` | • local_manpower_modifier = -0.5<br>• local_unrest = 3 |  |
| `janissaries_denied_reward` | • is_janissary_modifier = yes<br>• reinforce_cost_modifier = 0.25<br>• discipline = -0.05 |  |
| `strictly_enforced_janissary_discipline` | • is_janissary_modifier = yes<br>• discipline = 0.015 |  |
| `non_christian_janissaries` | • is_janissary_modifier = yes<br>• reinforce_cost_modifier = -0.5 |  |
| `increased_janissary_recruitment` | • global_manpower_modifier = 0.25<br>• manpower_recovery_speed = 0.15<br>• infantry_power = -0.1<br>• discipline = -0.05 |  |
| `janissary_landholders` | • is_janissary_modifier = yes<br>• discipline = -0.025 |  |
| `janissaries_upset` | • global_unrest = 2 |  |
| `janissaries_disciplined` | • is_janissary_modifier = yes<br>• land_maintenance_modifier = 0.1 |  |
| `janissary_coup_pay` | • is_janissary_modifier = yes<br>• land_maintenance_modifier = 0.15 | #Janissary Disaster: |
| `tur_janissary` | • manpower_recovery_speed = 0.1<br>• infantry_power = 0.05<br>• discipline = 0.025 |  |
| `hun_black_army` | • mercenary_discipline = 0.1<br>• army_tradition = 1<br>• land_forcelimit_modifier = -0.05 |  |
| `mercenary_concessions` | • local_autonomy = 0.15<br>• local_tax_modifier = -0.25 |  |
| `hun_power_to_magnates` | • global_tax_modifier = -0.10<br>• global_unrest = -3<br>• technology_cost = 0.25<br>• idea_cost = 0.25 |  |
| `hun_banditry_in_upper_hungary` | • local_monthly_devastation = 0.03 |  |
| `hun_curtailing_banditry_in_upper_hungary` | • local_monthly_devastation = -0.02 |  |
| `hun_poorly_maintained_fortifications` | • local_defensiveness = -0.15 |  |
| `hun_frontier_fortresses` | • defensiveness = 0.25<br>• global_tax_modifier = -0.1 |  |
| `hun_reformed_colleges` | • local_missionary_strength = -1.0<br>• local_institution_spread = 0.3<br>• local_development_cost = -0.1 | #Same as religious zeal |
| `hun_counter_reformation` | • global_missionary_strength = 0.01<br>• papal_influence = 2 |  |
| `hun_military_frontier_modifier` | • local_tax_modifier = -0.35<br>• local_missionary_strength = -1<br>• local_defensiveness = 0.25<br>• local_manpower_modifier = 0.25 |  |
| `hun_great_balkan_migration` | • local_development_cost = -0.1<br>• local_tax_modifier = -0.35 |  |
| `hun_city_league_obligation` | • local_defensiveness = 0.25<br>• local_manpower_modifier = 0.1<br>• trade_goods_size = 0.05 |  |
| `hun_city_leagues_protected` | • local_manpower_modifier = -0.9<br>• trade_goods_size = 0.15<br>• local_development_cost = -0.1 |  |
| `slovak_autonomy` | • local_autonomy = 0.1 |  |
| `slovak_national_awakening` | • local_unrest = 6 |  |
| `hab_royal_hungary` | • local_autonomy = 0.05<br>• local_tax_modifier = -0.15<br>• local_defensiveness = 0.1 |  |
| `hun_kurucs` | • infantry_power = 0.1<br>• cavalry_power = 0.05<br>• global_tax_modifier = -0.1 |  |
| `nap_renaissance_culture` | • prestige_decay = -0.01<br>• advisor_cost = -0.10 |  |
| `nap_renaissance_glory` | • idea_cost = -0.10<br>• war_exhaustion_cost = -0.20 |  |
| `nap_recover_from_plague` | • local_manpower_modifier = -0.25<br>• local_unrest = -3<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 | #yes, its less likely with revolts. |
| `boh_strong_nobles` | • stability_cost_modifier = 0.25<br>• global_tax_modifier = -0.10<br>• technology_cost = 0.10 |  |
| `boh_hussite_king` | • diplomatic_reputation = -1<br>• papal_influence = -5<br>• ae_impact = 0.1<br>• tolerance_own = 2<br>• infantry_power = 0.1 #Hussite tactics |  |
| `merchant_investement` | • province_trade_power_value = 0.25 |  |
| `rush_of_merchants` | • trade_efficiency = 0.1 |  |
| `business_booming` | • trade_efficiency = 0.05 |  |
| `competent_diplomacy` | • improve_relation_modifier = 0.10 |  |
| `incompetent_diplomacy` | • improve_relation_modifier = -0.10 |  |
| `benign_neglect_trade` | • province_trade_power_modifier = 1.0 |  |
| `benign_neglect_tax` | • local_tax_modifier = 1.0 |  |
| `benign_neglect_manpower` | • local_manpower_modifier = 1.0 |  |
| `gen_lost_trade_support` | • trade_goods_size = -0.33 |  |
| `bavarian_jesuits` | • papal_influence = 1<br>• tolerance_heretic = -2 |  |
| `colonial_policy` | • global_colonial_growth = 10 |  |
| `less_colonial_corruption` | • global_tariffs = 0.10 |  |
| `duke_of_coimbra` | • global_tax_modifier = 0.1<br>• trade_efficiency = 0.1 |  |
| `portuguese_privateers` | • province_trade_power_value = 5 |  |
| `governor_de_sousa` | • global_colonial_growth = 30 |  |
| `earthquake` | • trade_goods_size = -0.66<br>• local_manpower_modifier = -0.66 |  |
| `reactionary_policies` | • global_tax_modifier = -0.1<br>• technology_cost = 0.25 |  |
| `african_slaves` | • global_tariffs = 0.1 |  |
| `portuguese_missionaries` | • global_missionary_strength = 0.01 |  |
| `the_tower_or_belem` | • local_defensiveness = 0.25 |  |
| `reichshofrat` | • idea_cost = -0.05<br>• diplomatic_reputation = 1 |  |
| `reform_of_the_bureaucracy` | • advisor_cost = -0.1<br>• idea_cost = -0.1<br>• technology_cost = -0.1 |  |
| `the_triumphal_procession` | • prestige = 1 |  |
| `burgundian_succession_crisis` | • heir_chance = -1.0 |  |
| `spurn_habsburgs` |  |  |
| `budgetary_disagreements_timer` |  | #Republic Timers |
| `disagreements_in_the_parliament_timer` |  |  |
| `parliamentary_problems_timer` |  |  |
| `heated_debates_timer` |  |  |
| `conflicting_opinions_timer` |  |  |
| `traitor_in_parliament_timer` |  |  |
| `bad_relations_timer` |  |  |
| `political_chaos_timer` |  |  |
| `influenced_decisions_timer` |  |  |
| `financial_disagreements_timer` |  |  |
| `foreign_control_timer` |  |  |
| `too_many_liberties_timer` |  |  |
| `military_maintenance_timer` |  |  |
| `sympathisers_of_old_government_timer` |  |  |
| `a_new_constitution_timer` |  |  |
| `areas_of_research_timer` |  |  |
| `premature_election_timer` |  |  |
| `anxious_parliament_timer` |  |  |
| `over_budget_timer` |  |  |
| `embezzlement_timer` |  |  |
| `planned_coup_timer` |  |  |
| `possible_traitors_timer` |  |  |
| `choosing_a_tomb_timer` |  | # Chinse ruler time |
| `prussian_african_trade_company` | • trade_steering = 0.05 |  |
| `pru_enlightenment_reforms` | • idea_cost = -0.25 |  |
| `pru_prutenic_tables` | • technology_cost = -0.1 |  |
| `pru_reaction_reforms` | • technology_cost = -0.25 |  |
| `bra_berliner_unwille` | • build_cost = 0.20 |  |
| `bra_sell_indulgences` | • global_tax_modifier = 0.10 |  |
| `bra_grain_tax` | • global_tax_modifier = 0.10<br>• global_unrest = 1 |  |
| `pol_nieszawa_privileges` | • stability_cost_modifier = -0.2<br>• technology_cost = 0.05 |  |
| `pol_statute_piotrkow` | • technology_cost = 0.10 |  |
| `pol_religious_freedom` | • religious_unity = 0.20<br>• tolerance_heretic = 1 |  |
| `pol_jesuit_king` | • tolerance_own = 3<br>• papal_influence = 2 |  |
| `pol_pact_conventa` | • war_exhaustion_cost = 0.5<br>• inflation_action_cost = 0.5 |  |
| `pol_sejm_veto` | • idea_cost = 0.1<br>• technology_cost = 0.1<br>• stability_cost_modifier = 0.1 |  |
| `pol_sejm_comply_policies` | • technology_cost = -0.10<br>• idea_cost = -0.10<br>• inflation_reduction = 0.1 |  |
| `pol_sejm_refuse_troops` | • global_regiment_recruit_speed = 0.5<br>• manpower_recovery_speed = -0.5 |  |
| `pol_sigismunds_column` | • prestige = 0.5<br>• idea_cost = -0.10* |  |
| `pol_merkuriusz_polski_ordynaryjny` | • technology_cost = -0.05<br>• idea_cost = -0.05 |  |
| `pol_konfederacja` | • idea_cost = 0.25<br>• global_unrest = -2 |  |
| `pol_zebrzydowski_rebellion_flag` | • global_unrest = 10<br>• stability_cost_modifier = 0.25<br>• global_trade_goods_size_modifier = -0.25 |  |
| `economic_development_of_mazovia` | • local_development_cost = -0.1 |  |
| `pol_not_ending_stagnation_timer` |  | #Polish timers |
| `pol_sejm_refuse_timer` |  |  |
| `pol_sejm_veto_timer` |  |  |
| `pol_tur_tension_timer` |  |  |
| `mng_closed_china` | • idea_cost = 0.10<br>• global_institution_spread = -0.1<br>• global_prov_trade_power_modifier = 0.4 |  |
| `mng_open_china` | • idea_cost = -0.10<br>• technology_cost = -0.10<br>• global_prov_trade_power_modifier = -0.25 |  |
| `hol_expand_loan_market` | • interest = -0.25 |  |
| `hol_strict_control` | • inflation_reduction = 0.1 |  |
| `hol_gomarism` | • tolerance_own = 1<br>• tolerance_heretic = -1<br>• stability_cost_modifier = 0.1 |  |
| `hol_arminianism` | • tolerance_own = -1<br>• tolerance_heretic = 1<br>• stability_cost_modifier = 0.1 |  |
| `hol_de_witt` | • diplomatic_reputation = 1<br>• diplomatic_upkeep = 1 |  |
| `hol_anthony_heinsius` | • trade_efficiency = 0.1 |  |
| `hol_statenbijbel` | • global_missionary_strength = 0.01<br>• stability_cost_modifier = -0.05 |  |
| `hol_wilhelmus` | • prestige = 0.25 |  |
| `hol_tulip_crisis` | • stability_cost_modifier = 0.5<br>• global_unrest = 3<br>• global_trade_goods_size_modifier= -0.25 |  |
| `holland_polders` | • local_development_cost = -0.25 |  |
| `ayu_wat_chaiwatthanaram_temple` | • global_unrest = -1<br>• global_missionary_strength = 0.01<br>• religion = yes | #Ayutthaya |
| `ayu_buddha_footprint_temple` | • global_unrest = -1<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `ayu_wat_ratchaburan_temple` | • global_unrest = -1<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `sco_religious_strife` | • religious_unity = -0.25 | #Scotland |
| `sco_free_trade` | • global_foreign_trade_power = 0.10 |  |
| `sco_witchcraft_act` | • papal_influence = 1<br>• technology_cost = 0.05 |  |
| `jap_sengoku_jidai` | • army_tradition_decay = -0.01 |  |
| `jap_wokou` | • global_tax_modifier = 0.2 |  |
| `jap_follow_sakoku` | • global_missionary_strength = 0.01<br>• global_unrest = -1 | # Japan |
| `jap_question_sakoku` | • local_unrest = 1<br>• adm_tech_cost_modifier = -0.05 |  |
| `jap_rangaku` | • technology_cost = -0.05<br>• stability_cost_modifier = 0.1 |  |
| `jap_closed` | • global_missionary_strength = 0.05 |  |
| `jap_western_wrecked_ship` | • technology_cost = -0.1<br>• improve_relation_modifier = 0.05 |  |
| `jap_culture` | • dip_tech_cost_modifier = -0.15 |  |
| `jap_education_literacy` | • adm_tech_cost_modifier = -0.15 |  |
| `jap_military_developments` | • mil_tech_cost_modifier = -0.15 |  |
| `jap_za` | • global_trade_power = 0.2 |  |
| `jap_za_monopoly` | • global_trade_power = 0.20<br>• trade_efficiency = -0.10 |  |
| `jap_za_monopoly_province` | • local_autonomy = 0.1 |  |
| `jap_higashiyama_culture` | • dip_tech_cost_modifier = -0.05<br>• adm_tech_cost_modifier = -0.05 |  |
| `jap_sekisho` | • defensiveness = 0.1<br>• global_tax_modifier = 0.05<br>• global_unrest = -1 |  |
| `jap_buke_shohatto` | • stability_cost_modifier = 0.1<br>• army_tradition = 1<br>• prestige = 0.5 |  |
| `jap_gokaido` | • global_tax_modifier = 0.1<br>• global_prov_trade_power_modifier = 0.1 |  |
| `jap_terakoya` | • advisor_pool = 1<br>• technology_cost = -0.05 |  |
| `jap_genroku` | • technology_cost = -0.15<br>• idea_cost = -0.15 |  |
| `jap_kokugaku` | • stability_cost_modifier = -0.05<br>• global_unrest = -0.5<br>• idea_cost = -0.05 |  |
| `jap_trade_reform` | • global_trade_power = 0.2 |  |
| `jap_military_reform` | • global_manpower_modifier = 0.1<br>• land_morale = 0.1 |  |
| `jap_economic_reform` | • global_tax_modifier = 0.1 |  |
| `jap_first_sake` | • global_trade_power = 0.1<br>• trade_efficiency = 0.1 |  |
| `jap_recruits` | • global_manpower_modifier = 0.1<br>• global_unrest = 2 |  |
| `jap_gossip` | • diplomatic_reputation = -1<br>• prestige = -0.5 |  |
| `jap_gossip_spies` | • spy_offence = 0.25 |  |
| `japanese_downprioritized_military` | • land_morale = -0.1 |  |
| `japanese_jokamachi` | • local_defensiveness = 0.25<br>• local_development_cost = -0.1 |  |
| `jap_sword_of_the_daimyo` | • diplomatic_reputation = 1 |  |
| `jap_unruly_samurai` | • global_unrest = 2 |  |
| `heian_kyo` | • prestige = 1<br>• advisor_pool = 1 |  |
| `ise_grand_shrine` | • tolerance_own = 1<br>• legitimacy = 0.5 |  |
| `restructuring_edo_safer` | • local_monthly_devastation = -0.05<br>• local_tax_modifier = -0.35 |  |
| `restructuring_edo_charitable` | • local_monthly_devastation = -0.01<br>• local_development_cost = -0.15<br>• local_tax_modifier = -0.5<br>• local_unrest = -2 |  |
| `nankai_tsunami` | • local_defensiveness = -0.35<br>• local_tax_modifier = -0.15 |  |
| `ashes_of_mount_fuji` | • trade_goods_size = -0.5<br>• local_development_cost = 0.1 |  |
| `chushingura` | • army_tradition = 0.5 |  |
| `chushingura_popular_bandits` | • global_unrest = 2 |  |
| `kyoto_of_the_west_modifier` | • prestige = 0.5<br>• development_cost = -0.1 |  |
| `merchant_council_of_sakai` | • local_tax_modifier = -0.75<br>• province_trade_power_value = 10<br>• trade_goods_size = 0.5 |  |
| `azuchi_castle` | • legitimacy = 0.25<br>• defensiveness = 0.1 |  |
| `jap_kabuki_timer` |  | #Japan Timers |
| `jap_ronin_timer` |  |  |
| `jap_nogaku_timer` |  |  |
| `jap_loyal_samurai_timer` |  |  |
| `jap_monk_timer` |  |  |
| `jap_shrine_timer` |  |  |
| `jap_hanami_timer` |  |  |
| `jap_koku_tax_timer` |  |  |
| `jap_geisha_timer` |  |  |
| `jap_unruly_daimyo_timer` |  |  |
| `jap_koku_reform_timer` |  |  |
| `jap_rangaku_timer` |  |  |
| `jap_rice_fail_timer` |  |  |
| `jap_red_ship_timer` |  |  |
| `jap_kirishitan_harrassed_timer` |  |  |
| `jap_tempura_timer` |  |  |
| `ikko_ikkis_timer` |  |  |
| `hsa_stop_shipbuilding_technology` | • diplomatic_upkeep = -1<br>• dip_tech_cost_modifier = -0.1 | #Hansa |
| `hsa_spread_shipbuilding_technology` | • diplomatic_upkeep = 1 |  |
| `hsa_trade_reform` | • global_trade_power = 0.1<br>• trade_efficiency = 0.2* |  |
| `hsa_economic_reform` | • build_cost = -0.1<br>• global_ship_cost = -0.1<br>• advisor_cost = -0.1 |  |
| `hsa_military_reform` | • army_tradition = 0.1<br>• navy_tradition = 0.1<br>• global_regiment_cost = -0.1 |  |
| `hsa_adler_ship` | • global_ship_cost = -0.10<br>• naval_morale = 0.1 |  |
| `hsa_peter_ship` | • global_ship_cost = -0.10<br>• naval_morale = 0.1 |  |
| `ara_consulate_sea` | • global_trade_power = 0.1<br>• trade_efficiency = 0.2 | #Aragon |
| `ara_book_consulate_sea` | • prestige = 0.25<br>• dip_tech_cost_modifier = -0.05<br>• global_trade_power = 0.1<br>• trade_efficiency = 0.05 |  |
| `ara_monastery_maria` | • global_missionary_strength = 0.02 |  |
| `ara_monastery_painter` | • prestige = 0.25 |  |
| `ara_sindicat_remenca` | • trade_goods_size = 0.2<br>• local_manpower_modifier = -0.1<br>• local_unrest = -1<br>• local_autonomy = 0.05 |  |
| `pap_saint_peters_basilica` | • prestige = 1 | #Papal States |
| `pap_spanish_inquisition` | • global_missionary_strength = 0.05<br>• tolerance_heretic = -3 |  |
| `pap_moderate_inquisition` | • global_missionary_strength = 0.02 |  |
| `pap_burned_heretic` | • papal_influence = 2 |  |
| `mch_jesuits` | • technology_cost = -0.05 | # Manchu |
| `kni_accepted_cultures` | • global_manpower_modifier = 0.05<br>• garrison_size = 0.25<br>• global_garrison_growth = 0.15 | #Knights of St:John |
| `kni_martinengo` | • local_defensiveness = 0.25 |  |
| `kni_valetta` | • local_defensiveness = 0.25 |  |
| `football_modifier` | • local_unrest = 1 | # Random Events |
| `watching_ancestors` | • local_unrest = 1 |  |
| `lowered_defense` | • local_defensiveness = -1 |  |
| `inside_man` | • siege_ability = 0.05 |  |
| `mecca_timer` |  |  |
| `pious_ruler` | • global_missionary_strength = 0.01<br>• trade_efficiency = 0.05 |  |
| `archery_muskets` | • mil_tech_cost_modifier = 0.05 |  |
| `gaps_blockade` | • global_tax_modifier = -0.05<br>• war_exhaustion = -0.05 |  |
| `merchants_gaps_blockade` | • trade_efficiency = -0.1<br>• war_exhaustion = -0.05 |  |
| `jesuit_mission` | • local_colonial_growth = 10 | # Colonial events |
| `roman_fever_timer` |  |  |
| `organised_colony` | • local_colonial_growth = -10 |  |
| `quarantine_colony` | • local_colonial_growth = -30 |  |
| `roman_fever_colony` | • local_colonial_growth = -15 |  |
| `fra_musketeers_timer` |  |  |
| `mousquetaires_du_roi` | • local_manpower_modifier = 0.25<br>• local_defensiveness = 0.1<br>• garrison_growth = 0.1 |  |
| `diplomatic_moves` | • diplomatic_upkeep = 1 |  |
| `ship_building_boom` | • global_ship_recruit_speed = -0.1 |  |
| `enhanced_reputation` | • diplomatic_reputation = 1 |  |
| `trade_success = {* trade_efficiency = 0.05` |  |  |
| `trade_failure` | • trade_efficiency = -0.10 |  |
| `ship_building_problems` | • global_ship_recruit_speed = 0.50 |  |
| `diplo_fuax_pas` | • diplomatic_reputation = -1 |  |
| `mercenaries_to_the_standard` | • possible_mercenaries = 0.5 |  |
| `for_freedom` | • land_morale = 0.1 |  |
| `our_rights` | • global_unrest = -2 |  |
| `agricultural_boom` | • global_trade_goods_size_modifier= 0.05 |  |
| `tolerance_for_all` | • tolerance_heretic = 2<br>• tolerance_heathen = 2 |  |
| `to_the_colours` | • reinforce_speed = 0.25<br>• manpower_recovery_speed = 0.25 |  |
| `horse_population_boom` | • cavalry_cost = -0.1 |  |
| `surplus_equipment` | • infantry_cost = -0.1 |  |
| `cheap_iron` | • artillery_cost = -0.1 |  |
| `timber_surplus` | • global_ship_cost = -0.05 |  |
| `timber_shortage` | • global_ship_cost = 0.10 |  |
| `admin_problems` | • land_maintenance_modifier = 0.10 |  |
| `iron_ships` | • heavy_ship_power = 0.05 |  |
| `protected_commerce` | • light_ship_power = 0.05<br>• trade_steering = 0.1 |  |
| `power_of_the_fleet` | • recover_navy_morale_speed = 0.1 |  |
| `back_to_the_front` | • recover_army_morale_speed = 0.1 |  |
| `love_of_devoted` | • tolerance_own = 1 |  |
| `full_elan` | • land_morale = 0.15 |  |
| `finest_infantry` | • infantry_power = 0.05 |  |
| `cavalry_companions` | • cavalry_power = 0.05 |  |
| `trust_from_mercs` | • merc_maintenance_modifier = -0.10 |  |
| `glut_of_mercs` | • possible_mercenaries = 0.5 |  |
| `generous_terms` | • interest = -0.25 |  |
| `good_advise` | • advisor_pool = 1 |  |
| `payment_demands` | • merc_maintenance_modifier = 0.5 |  |
| `relentless_drill` | • land_morale = 0.15 |  |
| `regimental_pride` | • land_maintenance_modifier = -0.10 |  |
| `prepared_defence` | • hostile_attrition = 0.5 |  |
| `to_the_last_man` | • defensiveness = 0.25 |  |
| `regimental_spirit` | • land_attrition = -0.10 |  |
| `adopted_heir` | • global_unrest = 2 |  |
| `golden_age_of_timbuktu` | • technology_cost = -0.10<br>• idea_cost = -0.10<br>• advisor_pool = 3 |  |
| `perfected_porcelain` | • local_production_efficiency = 0.05 |  |
| `vij_dodda_ganeshana_gudi_temple` | • global_unrest = -1<br>• global_missionary_strength = 0.01<br>• religion = yes | #Vijayanaga |
| `vij_veerabhadra_temple` | • global_unrest = -1<br>• global_missionary_strength = 0.01<br>• religion = yes |  |
| `vij_astadiggajas` | • idea_cost = -0.25 |  |
| `tamil_traders_content` | • local_autonomy = 0.15<br>• trade_goods_size = 0.1 |  |
| `tamil_traders_angered` | • trade_goods_size = -0.5<br>• local_unrest = 10 |  |
| `vadugan_settlement` | • local_unrest = 5<br>• local_manpower_modifier = 0.1 |  |
| `rural_tamil_autonomy` | • local_autonomy = 0.1 |  |
| `tamil_grandee` | • local_autonomy = 0.25 |  |
| `pulicat_booming` | • province_trade_power_value = 10<br>• picture = "province_trade_power_value" |  |
| `tirupati_tirumala_temple_complex` | • local_autonomy = 0.05<br>• legitimacy = 0.5<br>• prestige = 0.5 |  |
| `eth_zara_yakob_centralisation` | • global_unrest = 1<br>• global_autonomy = -0.02 | #Ethiopia |
| `eth_itinerant_capital` | • stability_cost_modifier = 0.1<br>• culture_conversion_cost = -0.05<br>• global_unrest = -0.5 |  |
| `eth_independent_church` | • stability_cost_modifier = 0.1<br>• idea_cost = -0.05<br>• religion = yes |  |
| `eth_oromo_migration` | • local_unrest = 2<br>• local_missionary_strength = -0.08 |  |
| `eth_mount_geshen` | • heir_chance = 0.2 |  |
| `bah_bidriware_boom` | • local_tax_modifier = 0.35<br>• prestige = 0.5 | #Bahmanis |
| `bah_deccanis` | • global_unrest = -1<br>• stability_cost_modifier = 0.1 |  |
| `bah_gharbians` | • land_morale = 0.05<br>• stability_cost_modifier = 0.1 |  |
| `bah_deccanis_gharbians` | • global_unrest = 1 |  |
| `bah_habhsis` | • defensiveness = 0.05 |  |
| `bah_attracting_the_right_people` | • advisor_cost = -0.1<br>• advisor_pool = 1 |  |
| `bah_bidar_fort` | • prestige = 0.5<br>• local_defensiveness = 0.25 |  |
| `mor_crisis` | • global_trade_power = -0.025<br>• stability_cost_modifier = 0.05<br>• global_institution_spread = -0.025 | #Morocco |
| `mor_andalucian_moors` | • technology_cost = -0.05<br>• idea_cost = -0.05<br>• global_institution_spread = 0.05 |  |
| `mor_idrisid_cult_soaring` | • global_unrest = 1<br>• legitimacy = 1 |  |
| `guj_walls_of_ahmedabad` | • local_defensiveness = 0.25<br>• local_manpower_modifier = 0.15 | #Gujarat |
| `guj_champaner_project` | • prestige = 0.5<br>• global_tax_modifier = -0.05<br>• local_build_cost = -0.15 |  |
| `guj_champaner` | • prestige = 0.5<br>• local_defensiveness = 0.25<br>• local_state_maintenance_modifier = -0.8 |  |
| `guj_merchants_doing_well` | • trade_efficiency = 0.05<br>• religious_unity = 0.20 |  |
| `guj_hardline_rel_policy` | • global_unrest = 1<br>• legitimacy = 1<br>• religion = yes |  |
| `per_abbas_advisors` | • technology_cost = -0.20 | #Persia |
| `per_political_turmoil_timer` |  |  |
| `per_political_fragmentation_timer` |  |  |
| `per_miniature_school` | • prestige = 1 |  |
| `per_mushashaiya` | • local_unrest = 5 |  |
| `per_safawiya` | • local_unrest = 5 |  |
| `per_shia_conversion_policy` | • global_heretic_missionary_strength = 0.02<br>• tolerance_heretic = -3<br>• religion = yes |  |
| `per_pragmatic_ulema` | • religious_unity = 0.2<br>• religion = yes |  |
| `per_conversion_of_the_clergy` | • global_heretic_missionary_strength = 0.01<br>• religion = yes |  |
| `per_shiite_immigration` | • advisor_cost = -0.1<br>• idea_cost = -0.05<br>• global_institution_spread = 0.05<br>• religion = yes |  |
| `per_najaf` | • legitimacy = 0.5<br>• religion = yes |  |
| `per_building_isfahan` | • local_tax_modifier = -0.25<br>• local_development_cost = -0.1 |  |
| `per_isfahan_maidan` | • legitimacy = 1<br>• local_production_efficiency = 0.1<br>• local_development_cost = -0.1 |  |
| `mer_vijaya_sthambha` | • prestige = 1 | #Mewa |
| `mer_kumbalgarh` | • local_defensiveness = 0.2 |  |
| `mer_fortification_effort` | • defensiveness = 0.1 |  |
| `granada_influx` | • technology_cost = -0.05<br>• idea_cost = -0.05<br>• development_cost = -0.05 | #Granada |
| `jnp_jaunpur_qila` | • local_defensiveness = 0.15 | #Jaunpu |
| `jnp_kabir` | • religious_unity = 0.1<br>• prestige = 1 |  |
| `jnp_rajput_recruitment` | • infantry_cost = -0.1 |  |
| `jnp_decline_of_delhi` | • advisor_cost = -0.10 |  |
| `jnp_pilgrim_tax` | • global_tax_modifier = 0.05<br>• global_unrest = 1<br>• religion = yes |  |
| `jnp_sadak_e_azam` | • trade_efficiency = 0.05 |  |
| `mlc_economic_boom` | • trade_efficiency = 0.15 | #Malacca |
| `mlc_islamic_laws_enforced` | • legitimacy = 0.5<br>• prestige = 0.5<br>• tolerance_heathen = -1<br>• global_unrest = 1 #Fear of Marginalisation among non-muslim groups<br>• religion = yes |  |
| `mlc_piracy_controlled` | • trade_efficiency = 0.05 |  |
| `mlc_tun_perak` | • dip_tech_cost_modifier = -0.05<br>• stability_cost_modifier = -0.05 |  |
| `ori_jagannath_cult` | • global_tax_modifier = -0.05<br>• tolerance_own = 1<br>• religion = yes | #Orissa |
| `ori_no_salt_tax` | • trade_efficiency = -0.05<br>• global_unrest = -1<br>• legitimacy = 0.5 |  |
| `ori_popular_unrest` | • global_unrest = 2 |  |
| `ori_support_for_pretender` | • local_unrest = 3 |  |
| `zan_religious_unrest` | • global_unrest = 2<br>• legitimacy = -0.05<br>• religion = yes | #Kilwa |
| `zan_sacked_by_the_zimba` | • trade_efficiency = -0.05<br>• local_tax_modifier = -0.25 |  |
| `zan_kilwa_chronicle` | • legitimacy = 0.5 |  |
| `ful_marabout_wars` | • local_unrest = 3<br>• local_missionary_strength = -0.08 | #Fulo |
| `ful_fulani_wars` | • global_unrest = 4 |  |
| `kbo_gazargamu` | • legitimacy = 0.5<br>• local_defensiveness = 0.15 | #Kanem Borno |
| `kbo_religious_orthodoxy` | • tolerance_own = 1<br>• tolerance_heathen = -2<br>• religion = yes |  |
| `kbo_death_to_kingmakers` | • global_tax_modifier = 0.1 |  |
| `ven_recover_from_plague` | • local_manpower_modifier = -0.25<br>• local_unrest = -3<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 | #Venice #yes, its less likely with revolts. |
| `venice_ghetto` | • trade_goods_size = 0.1 |  |
| `fortezza_di_sant_andrea` | • local_defensiveness = 0.25 |  |
| `ven_monte_nuovo` | • interest = -0.5 |  |
| `ven_venetian_first` | • papal_influence = -2<br>• tolerance_heretic = 2<br>• religious_unity = 0.10 |  |
| `ven_christian_first` | • papal_influence = 2<br>• tolerance_heretic = -2<br>• global_missionary_strength = 0.01 |  |
| `venice_galley_conscription` | • naval_forcelimit_modifier = 0.10<br>• stability_cost_modifier = 0.05 |  |
| `ven_ministers_of_waterways` | • local_development_cost = -0.25 |  |
| `ven_black_gondolas` | • local_unrest = -1 |  |
| `ven_venetian_school` | • prestige = 1 |  |
| `ven_nobility_bought` | • global_tax_modifier = 0.05 #Income from sold titles<br>• mr_traders_influence = 0.02 |  |
| `ven_accademia_della_guidecca` | • republican_tradition = 0.2 |  |
| `ven_barnabotti` | • republican_tradition = -0.1<br>• stability_cost_modifier = 0.1<br>• mr_traders_influence = 0.05 #Vote Buying |  |
| `ven_expanded_council` | • republican_tradition = 0.1<br>• mr_traders_influence = 0.05 | #Bigger council is more representative and has a bigger chance to act as a counterweight to powerful doges or other institutions. |
| `ven_ten_restrained` | • republican_tradition = 0.1<br>• stability_cost_modifier = 0.1<br>• mr_aristocrats_influence = -0.05 | #By stopping a single institution from exercising too much power #Inefficient Government |
| `ven_council_of_ten_strong` | • mr_aristocrats_influence = 0.05<br>• #global_tax_modifier = 0.1<br>• global_autonomy = -0.05<br>• republican_tradition = -1 | #By giving a single institution much larger influence than any other. |
| `ned_house_of_elzevir` | • trade_goods_size = 0.5<br>• local_institution_spread = 0.05<br>• prestige = 0.5 | #Netherlands |
| `ned_shipbuilding_industry` | • ship_recruit_speed = -0.1<br>• transport_cost = -0.1 |  |
| `ned_bank_crisis` | • inflation_reduction = -0.1<br>• interest = 2 |  |
| `ned_pruikentijd` | • interest = 0.5<br>• adm_tech_cost_modifier = 0.05<br>• dip_tech_cost_modifier = 0.05 |  |
| `pol_collegium_hosianum` | • global_heretic_missionary_strength = 0.01<br>• papal_influence = 1 | #Poland |
| `hab_ostende_company` | • merchants = 1<br>• global_trade_power = 0.05<br>• range = 0.25 | #Austria |
| `hab_geheime_kabinettskanzlei` | • spy_offence = 0.1<br>• global_spy_defence = 0.1 |  |
| `hab_melchior_klesl` | • global_missionary_strength = 0.01<br>• missionaries = 1 |  |
| `hab_plague_of_vienna` | • local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.5<br>• trade_goods_size = -0.5<br>• local_unrest = -3 |  |
| `hab_schwaz_mine` | • trade_goods_size = 1.0 |  |
| `hab_centralization_of_austria` | • global_autonomy = -0.02 |  |
| `mng_st_pauls_college` | • local_missionary_strength = -0.08<br>• #dip_tech_cost_modifier = -0.05 | #Ming |
| `mng_ricci_at_court` | • prestige = 0.5<br>• dip_tech_cost_modifier = -0.1<br>• global_institution_spread = 0.05 |  |
| `mng_christian_minister` | • dip_tech_cost_modifier = -0.05<br>• global_institution_spread = 0.05 |  |
| `inc_cusco_construction` | • prestige = 0.5<br>• local_manpower_modifier = -0.15 | #Inca/Cusco |
| `inc_cusco_reconstructed` | • prestige = 0.5<br>• legitimacy = 0.5 |  |
| `inc_machu_pichu` | • legitimacy = 0.5 |  |
| `inc_hostage_huacas` | • global_unrest = -1<br>• religion = yes |  |
| `inc_chimu_integration` | • adm_tech_cost_modifier = -0.05<br>• dip_tech_cost_modifier = -0.05<br>• stability_cost_modifier = 0.10 |  |
| `inc_no_chimu_soldiers` | • local_manpower_modifier = -1<br>• local_unrest = -3 | #No manpowe |
| `inc_smallpox_outbreak` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25<br>• local_unrest = -3<br>• local_autonomy = 0.05 |  |
| `inc_pacific_expedition` | • dip_tech_cost_modifier = -0.1 |  |
| `azt_contribution_to_great_temple` | • local_autonomy = -0.02 | #Aztec |
| `azt_templo_mayor` | • prestige = 1 |  |
| `azt_sumptuary_laws` | • discipline = 0.025<br>• war_exhaustion = -0.05 |  |
| `azt_one_rabit` | • stability_cost_modifier = 0.15<br>• global_trade_goods_size_modifier = -0.25<br>• global_unrest = 1 |  |
| `azt_recovery` | • stability_cost_modifier = -0.15<br>• global_unrest = -1 |  |
| `azt_texcoco_rising` | • adm_tech_cost_modifier = -0.05<br>• global_autonomy = 0.02 |  |
| `nezahualcoyotls_laws` | • global_autonomy = -0.03 |  |
| `azt_cocoliztli` | • stability_cost_modifier = 0.15<br>• global_tax_modifier = -0.25<br>• global_trade_goods_size_modifier = -0.25<br>• global_unrest = -3<br>• global_autonomy = 0.05 |  |
| `bra_new_chancellery` | • global_autonomy = -0.05<br>• global_unrest = 1 | #New Brandenburg / Prussia Events |
| `pru_berlin_renovations` | • local_tax_modifier = -0.2<br>• local_build_cost = -0.1<br>• local_development_cost = -0.15 | #Nullifies Development Penalty from Forest Terrain |
| `pru_unification_of_berlin` | • prestige = 0.5<br>• local_build_cost = -0.1<br>• local_development_cost = -0.15 | #Nullifies Development Penalty from Forest Terrain |
| `bra_dispositio_achillea` | • heir_chance = 0.25<br>• stability_cost_modifier = -0.1 |  |
| `pru_unified_legal_system` | • adm_tech_cost_modifier = -0.1 |  |
| `pru_building_sanssouci` | • local_tax_modifier = -0.5 |  |
| `pru_sanssouci_palace` | • advisor_pool = 2<br>• advisor_cost = -0.05 |  |
| `brandenburg_recess` | • land_maintenance_modifier = -0.1 |  |
| `bra_burghers_unhappy` | • global_unrest = 1<br>• production_efficiency = -0.1 |  |
| `bra_nobles_unhappy` | • global_unrest = 1<br>• global_tax_modifier = -0.1 |  |
| `bra_crushing_the_robber_barons` | • legitimacy = 0.5<br>• development_cost = -0.05 |  |
| `bra_robber_baron_resurgence` | • global_autonomy = 0.05<br>• global_unrest = 1 |  |
| `bra_kreditwerk` | • interest = -1<br>• global_autonomy = 0.05 |  |
| `nor_bohus_fortress` | • local_manpower_modifier = 0.1 | #Norway |
| `nor_prospecting_the_skands` | • global_tax_modifier = -0.05 |  |
| `nor_kongsberg_mine` | • tax_income = 5 |  |
| `nor_rebuilding_oslo` | • local_tax_modifier = -0.4<br>• local_development_cost = -0.1<br>• local_defensiveness = 0.1 |  |
| `nor_hollendertiden` | • dip_tech_cost_modifier = -0.1<br>• trade_efficiency = 0.1 |  |
| `nor_global_integration` | • global_institution_spread = 0.1<br>• trade_efficiency = 0.1<br>• global_ship_cost = -0.1 |  |
| `dan_crown_lands_recovered` | • global_tax_modifier = 0.1<br>• global_unrest = 1 | #Denmark |
| `dan_crown_lands_lost` | • global_tax_modifier = -0.1 |  |
| `dan_bavarian_holdings` | • global_tax_income = 8 |  |
| `dansborg_factory` | • trade_goods_size_modifier = 0.25<br>• local_institution_spread = 0.1 |  |
| `dan_pluralistic_government` | • global_institution_spread = 0.1<br>• embracement_cost = -0.1<br>• dip_tech_cost_modifier = -0.1<br>• global_unrest = 2 |  |
| `growth_of_the_cattle_trade` | • global_trade_goods_size_modifier = 0.1<br>• trade_efficiency = 0.1<br>• development_cost = 0.1 |  |
| `dan_council_empowered` | • legitimacy = -0.5<br>• global_tax_modifier = -0.1<br>• global_unrest = -1 |  |
| `dan_ulfeldt_deposed` | • legitimacy = 0.5<br>• global_tax_modifier = 0.1<br>• global_unrest = 1 |  |
| `shahrukhs_empire` | • reduced_liberty_desire = 50 | #Timurids |
| `city_of_the_kings` | • local_defensiveness = 0.25<br>• local_manpower_modifier = 0.1 | # Argonese Decisions |
| `ignored_ramadan_timer` |  | # Muslim DLC |
| `ramadan_timer` |  | # Muslim DLC |
| `tahtawi_timer` |  | # Muslim DLC |
| `ignored_hajj_timer` |  | # Muslim DLC |
| `chisti_timer` |  | # Muslim DLC |
| `qadiriyya_timer` |  | # Muslim DLC |
| `mahdi_timer` |  | # Muslim DLC |
| `ghulam_timer` |  | # Muslim DLC |
| `suhrawardiyya_timer` |  | # Muslim DLC |
| `muslim_hajj` | • stability_cost_modifier = -0.15<br>• religion = yes |  |
| `completed_hajj` | • stability_cost_modifier = -0.15<br>• prestige = 0.5<br>• religion = yes |  |
| `repaired_masjid_al_haram` | • tolerance_own = 1<br>• religion = yes |  |
| `mimar_sinan` | • build_cost = -0.1<br>• development_cost = -0.1 |  |
| `banned_alcohol_tobacco_coffee` | • tolerance_own = 1<br>• religion = yes |  |
| `tax_alcohol_tobacco_coffee` | • global_tax_modifier = 0.2<br>• religion = yes |  |
| `red_fort` | • local_defensiveness = 0.15 |  |
| `celestial_globe` | • technology_cost = -0.1<br>• idea_cost = -0.1 |  |
| `mian_mir` | • idea_cost = -0.05 |  |
| `reza_abbasi` | • idea_cost = -0.05 |  |
| `baha_al_din_al_amili` | • idea_cost = -0.05 |  |
| `muslim_madrassa` | • prestige = 0.5<br>• technology_cost = -0.1 |  |
| `province_madrassa` | • local_tax_modifier = 0.1 |  |
| `darb_zubaidah` | • prestige = 0.5 |  |
| `serafeddin_sabuncuoglu` | • idea_cost = -0.05 |  |
| `al_birjandi` | • idea_cost = -0.05 |  |
| `dhimmi_residence` | • local_development_cost = -0.1<br>• local_missionary_strength = -0.1 |  |
| `true_mahdi` | • global_missionary_strength = 0.01<br>• tolerance_heretic = -1<br>• tolerance_heathen = -1<br>• religion = yes |  |
| `unified_islam` | • stability_cost_modifier = -0.2<br>• global_missionary_strength = 0.02<br>• tolerance_own = 2<br>• tolerance_heretic = 1<br>• religion = yes |  |
| `hardened_oak` | • ship_durability = 0.10 | # New Idea Group Events |
| `patriotic_curriculum` | • naval_morale = 0.05 |  |
| `maintenance_curriculum` | • ship_durability = 0.05 |  |
| `galley_veterans` | • galley_power = 0.10 |  |
| `heavy_ship_veterans` | • heavy_ship_power = 0.05 |  |
| `grieving_sailors` | • naval_morale = -0.10 |  |
| `repairing_decayed_ships` | • naval_maintenance_modifier = 0.10 |  |
| `rotting_wood` | • ship_durability = -0.05 |  |
| `shipyard_fire` | • ship_recruit_speed = 0.25 |  |
| `skilled_diplomat` | • diplomatic_upkeep = 1 |  |
| `just_causes` | • ae_impact = -0.20 |  |
| `popular_noble` | • diplomatic_reputation = 1 |  |
| `vassals_feel_safe` | • vassal_income = 0.10 |  |
| `firm_hand` | • vassal_income = 0.25<br>• vassal_forcelimit_bonus = 1 |  |
| `emissary_authority` | • envoy_travel_time = -0.33 |  |
| `suspected_diplomats` | • envoy_travel_time = 0.25 |  |
| `slow_negotiations` | • diplomatic_annexation_cost = 0.10 |  |
| `hostile_rhetoric` | • ae_impact = 0.05 |  |
| `free_freethinkers` | • idea_cost = -0.10 |  |
| `fair_laws` | • global_unrest = -1<br>• yearly_corruption = -0.1 |  |
| `ineffective_missionary` | • local_missionary_strength = -0.25 |  |
| `religious_deviants` | • global_missionary_strength = -0.01<br>• religion = yes |  |
| `proclamation_of_year_modifier` | • fabricate_claims_cost = 0.35 |  |
| `gbr_weapons` | • technology_cost = -0.1<br>• global_manpower_modifier = 0.15 | # USA DLC |
| `cultural_assimilation` | • global_unrest = 2<br>• global_colonial_growth = 10 |  |
| `american_academy_of_arts_and_sciences` | • idea_cost = -0.1 |  |
| `indian_trade_and_intercourse_act` | • global_unrest = 2<br>• trade_efficiency = 0.1 |  |
| `indian_trade` | • global_unrest = -1 |  |
| `north_american_fur_trade` | • trade_goods_size = 0.2 |  |
| `dunlap_broadside` | • global_unrest = -2 |  |
| `american_philosophical_society` | • idea_cost = -0.2 |  |
| `massachusetts_humane_society` | • global_manpower_modifier = 0.1 |  |
| `committee_of_safety` | • land_morale = 0.1 |  |
| `great_fire` | • local_manpower_modifier = -0.1<br>• local_tax_modifier = -0.1<br>• trade_goods_size = -0.1<br>• local_unrest = -1 |  |
| `first_bank_usa` | • global_tax_modifier = 0.10<br>• interest = -2 |  |
| `us_mint` | • global_tax_modifier = 0.1<br>• interest = -0.25 |  |
| `cotton_gin` | • trade_goods_size = 0.2 |  |
| `articles_of_confederation` | • prestige = 2 |  |
| `new_articles_of_confederation` | • prestige = 1 |  |
| `protest_manumission_society` | • local_unrest = 1 |  |
| `manumission_society` | • local_unrest = 2 |  |
| `northwest_ordinance_slavery_prohibited` | • local_unrest = 1<br>• local_tax_modifier = 0.01 |  |
| `usa_slavery` | • local_unrest = 1<br>• local_production_efficiency = 0.1 |  |
| `abolish_slavery` | • stability_cost_modifier = -0.1 |  |
| `harsh_laws_usa` | • global_unrest = 1 |  |
| `medium_laws_usa` | • land_morale = 0.1<br>• global_spy_defence = -0.1 |  |
| `mild_laws_usa` | • discipline = -0.025<br>• global_unrest = -1 |  |
| `easy_laws_usa` | • land_morale = -0.1<br>• global_unrest = -1 |  |
| `smuggling_of_grain` | • global_tax_modifier = -0.05 | # Colonial Nations |
| `smuggling_of_wine` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_wool` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_cloth` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_fish` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_fur` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_salt` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_naval_supplies` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_copper` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_iron` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_ivory` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_tea` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_chinaware` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_spices` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_coffee` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_cotton` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_sugar` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_tobacco` | • global_tax_modifier = -0.05 |  |
| `smuggling_of_cocoa` | • global_tax_modifier = -0.05 |  |
| `the_proclamation_of_year_timer` |  |  |
| `restricted_colonial_expansion` | • global_colonial_growth = -10 |  |
| `revolutionary_spirit` | • land_forcelimit_modifier = 0.25 |  |
| `penal_colony` | • local_colonial_growth = 10<br>• local_unrest = 3 |  |
| `quarantined_influenza` | • province_trade_power_modifier = -0.25<br>• local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 |  |
| `influenza` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 |  |
| `iconoclastic_fury` | • global_tax_modifier = -0.1<br>• global_missionary_strength = -0.01 |  |
| `ban_fur_trade` | • local_production_efficiency = -0.5<br>• local_unrest = 1 |  |
| `construction_wages` | • build_cost = -0.05 |  |
| `tax_break_ore` | • local_tax_modifier = -1.0 |  |
| `tax_break_wharf` | • local_tax_modifier = -1.0 |  |
| `banned_tobacco_planting` | • local_production_efficiency = -1.0<br>• local_unrest = 1 |  |
| `foreign_settlers` | • local_production_efficiency = -0.75 |  |
| `militia_raid` | • local_production_efficiency = -0.1 |  |
| `severe_militia_raid` | • local_production_efficiency = -0.75 |  |
| `colonial_assembly` | • stability_cost_modifier = -0.05<br>• global_tariffs = -0.05 |  |
| `enhanced_colonial_militia` | • land_forcelimit_modifier = 0.1<br>• defensiveness = 0.1 |  |
| `last_of_the_mahican` | • province_trade_power_value = 1 |  |
| `religious_persecution` | • local_tax_modifier = -0.75<br>• local_manpower_modifier = -0.75<br>• local_missionary_strength = 0.03 | # Reformed/Fervo |
| `foreign_reformed_ministers` | • local_missionary_strength = -0.02 |  |
| `reformed_work_ethic` | • production_efficiency = 0.1 |  |
| `banned_musical_instruments_in_church` | • stability_cost_modifier = 0.1<br>• monthly_fervor_increase = 0.1<br>• religion = yes |  |
| `learning_from_the_land` | • local_production_efficiency = -0.25 | # Native Americans |
| `counting_coup` | • infantry_power = -0.05<br>• army_tradition = 1 |  |
| `intercultural_exchange` | • trade_efficiency = 0.05 |  |
| `restricted_tobacco` | • local_production_efficiency = -0.1 |  |
| `encouraged_tobacco` | • local_production_efficiency = 0.1<br>• local_manpower_modifier = -0.2 |  |
| `great_hunters` | • local_production_efficiency = 0.1 |  |
| `land_shaped_by_fire` | • local_production_efficiency = 0.1 |  |
| `trade_company_annoyed` | • local_unrest = 3<br>• province_trade_power_modifier = -0.25 | # Trade Companies |
| `trade_company_upset` | • local_unrest = 5<br>• province_trade_power_modifier = -0.5 |  |
| `trade_company_greatly_upset` | • local_unrest = 10<br>• province_trade_power_modifier = -0.75 |  |
| `trade_company_boom` | • trade_efficiency = 0.1 |  |
| `trade_company_trouble` | • trade_efficiency = -0.1 |  |
| `guru_angad` | • technology_cost = -0.05<br>• religion = yes | # Sikh Gurus |
| `guru_amar_das` | • global_missionary_strength = 0.02<br>• global_unrest = -2<br>• religion = yes |  |
| `guru_ram_das` | • stability_cost_modifier = -0.1<br>• religion = yes |  |
| `guru_arjan` | • dip_tech_cost_modifier = -0.05<br>• religion = yes |  |
| `guru_hargobind` | • discipline = 0.05<br>• religion = yes |  |
| `guru_har_rai` | • diplomatic_reputation = 1<br>• religion = yes |  |
| `guru_har_krishan` | • tolerance_own = 2<br>• diplomatic_reputation = -1<br>• religion = yes |  |
| `guru_tegh_bahadur` | • tolerance_heretic = 4<br>• religion = yes |  |
| `guru_gobind_singh` | • discipline = 0.05<br>• religious_unity = 0.2<br>• religion = yes |  |
| `guru_granth_sahib_spread` | • missionaries = 1<br>• state_maintenance_modifier = -0.15<br>• religion = yes |  |
| `guru_granth_sahib_military` | • drill_gain_modifier = 0.5<br>• drill_decay_modifier = -0.25<br>• religion = yes |  |
| `saving_the_burning_world` | • global_missionary_strength = 0.03<br>• tolerance_heretic = -1<br>• religion = yes | # Sikh Missionary Decision |
| `refused_aid_traders` | • trade_goods_size = -0.5<br>• local_unrest = 4 | # Privateers |
| `reckless_privateer` | • privateer_efficiency = 0.15<br>• improve_relation_modifier = -0.15 |  |
| `curtailed_privateer` | • privateer_efficiency = -0.15<br>• improve_relation_modifier = 0.15 |  |
| `rogue_privateer` | • trade_efficiency = -0.15 |  |
| `employed_pirates` | • privateer_efficiency = 0.2 |  |
| `supported_republic_feud` | • privateer_efficiency = 0.15 |  |
| `denied_knowledge_privateer` | • privateer_efficiency = -0.2 |  |
| `merchants_prepare_war` | • global_ship_recruit_speed = -0.1<br>• global_ship_cost = -0.15 |  |
| `merchants_ignored` | • global_unrest = 2 |  |
| `refused_food_import` | • global_unrest = 2<br>• global_manpower_modifier = -0.10 | # Mercantilism Events |
| `buying_american` | • trade_steering = 0.1 |  |
| `importing_cocoa` | • global_unrest = -1<br>• manpower_recovery_speed = 0.1 |  |
| `importing_coffee` | • global_unrest = -1<br>• defensiveness = 0.1 |  |
| `importing_tea` | • global_unrest = -1<br>• advisor_cost = -0.10 |  |
| `#shaiva` | # advisor_cost = -0.05 | # Hinduism Events |
| `#shakta` | # heir_chance = 0.2 |  |
| `#vaishnava` | # stability_cost_modifier = -0.05 |  |
| `#smartha` | # global_unrest = -1 |  |
| `shiva_srishti` | • build_cost = -0.1<br>• religion = yes |  |
| `shiva_tirodhana` | • stability_cost_modifier = -0.05<br>• religion = yes |  |
| `shiva_anugraha` | • global_missionary_strength = 0.01<br>• religion = yes |  |
| `shakti_parvati` | • diplomatic_upkeep = 1<br>• religion = yes |  |
| `shakti_prakrti` | • global_unrest = -2<br>• religion = yes |  |
| `shakti_kali` | • unjustified_demands = -0.15<br>• religion = yes |  |
| `shakti_tara` | • land_morale = 0.05<br>• religion = yes |  |
| `vishnu_lakshmi` | • heir_chance = 0.2<br>• religion = yes |  |
| `vishnu_brahma` | • advisor_cost = -0.1<br>• religion = yes |  |
| `vishnu_celibacy` | • heir_chance = -1.0<br>• religion = yes |  |
| `hindu_withdrawn_contemplation` | • heir_chance = -0.5<br>• diplomatic_upkeep = -1<br>• legitimacy = -1<br>• religion = yes |  |
| `hindu_withdrawn_meditation` | • heir_chance = -0.5<br>• diplomatic_upkeep = -1<br>• legitimacy = -1<br>• global_unrest = 1<br>• religion = yes |  |
| `hindu_ganges_pilgrimage` | • diplomatic_upkeep = -1<br>• stability_cost_modifier = 0.3<br>• religion = yes |  |
| `jnana` | • prestige = 0.5<br>• religion = yes |  |
| `hindu_shaiva_1` |  | # Hidden modifiers for choices |
| `hindu_shaiva_2` |  |  |
| `hindu_shaiva_3` |  |  |
| `hindu_shaiva_4` |  |  |
| `hindu_shaiva_5` |  |  |
| `hindu_shakta_1` |  |  |
| `hindu_shakta_1_rejected` |  |  |
| `hindu_shakta_1t_a` |  |  |
| `hindu_shakta_1t_b` |  |  |
| `hindu_shakta_2` |  |  |
| `hindu_shakta_2t_a` |  |  |
| `hindu_shakta_2t_b` |  |  |
| `hindu_vaishnava_1a` |  |  |
| `hindu_vaishnava_1b` |  |  |
| `hindu_vaishnava_2a` |  |  |
| `hindu_vaishnava_2b` |  |  |
| `hindu_vaishnava_3a` |  |  |
| `hindu_vaishnava_3b` |  |  |
| `hindu_vaishnava_4a` |  |  |
| `hindu_vaishnava_4b` |  |  |
| `hindu_ganesha` |  |  |
| `hindu_ganga` |  |  |
| `hindu_surya` |  |  |
| `sermons_for_princes` | • tolerance_heretic = -3<br>• religion = yes | # Dutch Republic |
| `sermons_for_princes_monarchist` | • tolerance_heretic = -3<br>• religion = yes |  |
| `no_sermons_for_princes` | • global_missionary_strength = -0.02<br>• religion = yes |  |
| `angered_traders` | • trade_efficiency = -0.1 |  |
| `no_taxes_for_tyrants` | • global_tax_modifier = -0.10 |  |
| `act_of_seclusion` | • prestige = -0.5<br>• republican_tradition = 0.5 |  |
| `act_of_seclusion_monarchists` | • prestige = -0.5<br>• republican_tradition = 0.5 |  |
| `distrust_among_nobles` | • discipline = -0.05 |  |
| `distrust_among_nobles_monarchists` | • discipline = -0.05 |  |
| `orangists_rally_against_rival` | • land_morale = 0.05<br>• naval_morale = 0.05 |  |
| `monarchists_rally_against_rival` | • land_morale = 0.05<br>• naval_morale = 0.05 |  |
| `supported_orangists_in_war` |  | # Hidden timed modifier after supporting Orangists in a wa |
| `local_regenten_upset` | • local_tax_modifier = -0.2<br>• local_unrest = 2 |  |
| `local_nobles_upset` | • local_manpower_modifier = -0.4<br>• local_unrest = 2 |  |
| `strong_guild` | • local_production_efficiency = 0.25<br>• local_unrest = 3 | # Republic Factions |
| `free_trade_of_goods` | • province_trade_power_value = 2<br>• local_production_efficiency = -0.2 |  |
| `influential_guild_members` | • local_production_efficiency = 0.2 |  |
| `influential_nobles` | • local_manpower_modifier = 0.4 |  |
| `foreign_guild_infiltrated` | • spy_offence = 0.25 |  |
| `guilds_compromised` | • global_spy_defence = -0.25 |  |
| `suspended_diplomat` | • diplomats = -1 |  |
| `paranoid_recruitment` | • advisor_cost = 0.25 |  |
| `trade_with_neighbor` | • province_trade_power_value = 5 |  |
| `guilds_cooperating` | • production_efficiency = 0.10<br>• global_own_trade_power = 0.05 |  |
| `traders_look_abroad` | • trade_efficiency = 0.10<br>• global_foreign_trade_power = 0.05 |  |
| `aristocracy_united` | • discipline = 0.05<br>• global_unrest = -1 |  |
| `guilds_obstruct_trade` | • province_trade_power_value = -5 |  |
| `converted_monarch` | • global_missionary_strength = 0.02<br>• tolerance_heretic = -1 | # Elective Monarchy |
| `local_popularity` | • local_unrest = -3<br>• local_tax_modifier = 0.3 |  |
| `golden_liberty` | • stability_cost_modifier = 0.2<br>• advisor_cost = -0.2 |  |
| `famine_refused_aid` | • trade_goods_size = -0.25 | # Art of Wa |
| `plundered_in_war` | • local_tax_modifier = -0.5<br>• local_manpower_modifier = -0.5 |  |
| `plague_at_siege` | • local_manpower_modifier = -0.25<br>• local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 |  |
| `defender_evacuated_siege` |  |  |
| `attacker_evacuated_siege` |  |  |
| `lingering_plague` | • supply_limit_modifier = -0.5<br>• local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.5<br>• trade_goods_size = -0.5 |  |
| `terrorized_by_mercenaries` | • local_unrest = 8 |  |
| `curtailed_mercenaries` | • merc_maintenance_modifier = 0.3<br>• possible_mercenaries = -0.15 |  |
| `post_war_tax_relief` | • global_tax_modifier = -0.15 |  |
| `decreased_drafting` | • global_manpower_modifier = -0.2 |  |
| `suffering_bereaved` | • global_unrest = 2 |  |
| `local_witch_hunts` | • local_unrest = -3<br>• local_autonomy = 0.1 |  |
| `nationwide_witch_hunts` | • global_missionary_strength = 0.02<br>• global_unrest = -1<br>• tolerance_heretic = -3<br>• tolerance_heathen = -3 |  |
| `forbade_witch_hunts` | • global_unrest = 2 |  |
| `loyal_unbelievers` | • spy_offence = 0.30 |  |
| `disloyal_unbelievers` | • global_spy_defence = -0.3 |  |
| `abadoned_religious_rebels` | • tolerance_own = -2 |  |
| `animist_syncretism` | • tolerance_own = -1.5<br>• tolerance_heathen = 1.5<br>• global_missionary_strength = 0.01 |  |
| `dogmatic_preacher` | • local_missionary_strength = -0.05 |  |
| `buying_firearms_from_neighbor` | • global_own_trade_power = -0.15 |  |
| `refused_slave_trade_with_europeans` | • global_own_trade_power = 0.15 |  |
| `slave_trade_with_europeans` | • trade_goods_size = 0.2 |  |
| `raided_by_cavalry` | • local_defensiveness = -0.4 |  |
| `new_dyeing_methods` | • local_production_efficiency = 0.2 |  |
| `used_to_tropical` | • local_colonial_growth = 25 |  |
| `mal_portuguese_traders` | • cavalry_cost = -0.05<br>• trade_efficiency = 0.03 |  |
| `mal_portuguese_meddling` | • local_unrest = 3 |  |
| `mal_wangaras_upset` | • trade_efficiency = -0.1 |  |
| `mal_islamisation_of_the_aristocracy` | • global_missionary_strength = 0.01<br>• tolerance_heathen = -1 |  |
| `mal_fulani_migration` | • local_unrest = 5 |  |
| `mal_unsafe_roads` | • local_unrest = 4<br>• trade_goods_size = -0.5 |  |
| `bng_nabibangsha` | • tolerance_heathen = 1 |  |
| `bng_mosque_city_of_bagerhat` | • prestige = 1 |  |
| `bng_delta_reclaimed` | • local_development_cost = -0.1<br>• local_missionary_strength = 0.02 |  |
| `bng_delhian_refugees` | • global_unrest = 1<br>• army_tradition = 1 |  |
| `bng_port_of_calcutta` | • local_institution_spread = 0.05<br>• local_autonomy = 0.1<br>• local_development_cost = -0.1<br>• local_tax_modifier = 0.4 |  |
| `mca_zaque_capital` | • local_autonomy = 0.15 |  |
| `mca_zipa_capital` | • local_autonomy = 0.15 |  |
| `mca_iraca_intervention` | • tolerance_own = 2<br>• defensiveness = 0.10 |  |
| `mca_salt_mines_of_zipaquira` | • trade_goods_size = 0.5 |  |
| `tupi_hostility` | • local_tax_modifier = -0.1<br>• local_colonial_growth = -15<br>• local_unrest = 1 |  |
| `tupi_caramuru_trade` | • trade_efficiency = 0.05 |  |
| `garifuna_migration` | • global_manpower_modifier = 0.15<br>• global_colonial_growth = 5<br>• global_unrest = 2 |  |
| `hub_of_orinoco_trade` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `arw_preparing_defences` | • defensiveness = 0.15 |  |
| `joined_league_war` | • army_tradition = 0.5<br>• mil_tech_cost_modifier = -0.05 |  |
| `unaided_during_blockade` | • local_unrest = 2<br>• local_autonomy = 0.1 |  |
| `scottish_mercenaries` | • merc_maintenance_modifier = -0.25<br>• possible_mercenaries = 0.25 |  |
| `huguenot_stronghold` | • local_unrest = 3<br>• local_missionary_strength = -0.03<br>• defensiveness = 0.1<br>• local_autonomy = 0.1 |  |
| `jesuit_ruler` | • tolerance_own = 2<br>• tolerance_heretic = -2 |  |
| `nobles_fled` | • global_tax_modifier = -0.1<br>• global_autonomy = 0.05 |  |
| `golden_age_transylvania` | • build_cost = -0.2<br>• prestige = 1.5 |  |
| `god_is_spanish` | • land_morale = 0.15*<br>• prestige = 1 |  |
| `god_wants_peace` | • land_morale = -0.15*<br>• war_exhaustion = 0.05 |  |
| `in_league_for_land` | • unjustified_demands = -0.20 |  |
| `in_league_for_faith` | • land_morale = 0.10 |  |
| `distrusts_heathens` | • tolerance_heathen = -2 |  |
| `cardinal_in_administration` | • religion = yes<br>• global_missionary_strength = 0.01<br>• papal_influence = 0.5<br>• stability_cost_modifier = -0.05<br>• tolerance_own = 1<br>• tolerance_heretic = -2 |  |
| `blackmailing_cardinal` | • spy_offence = 0.25 |  |
| `may_popol_vuh` | • tolerance_heathen = 3 |  |
| `tar_tzintzuntzan` | • global_autonomy = -0.2<br>• defensiveness = 0.1 |  |
| `tar_princess_erendira` | • land_morale = 0.05 |  |
| `gua_bandeirantes` | • global_manpower_modifier = -0.05<br>• global_tax_modifier = 0.05 |  |
| `gua_yerba_mate` | • production_efficiency = 0.05 |  |
| `gua_yerba_mate_production` | • trade_goods_size = 0.2 |  |
| `chm_great_artisans` | • prestige = 0.05<br>• global_trade_goods_size_modifier = 0.15 |  |
| `kizilirmak_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `menderes_estuary_modifier` | • province_trade_power_value = 10<br>• picture = "estuary_icon" |  |
| `ignored_unrest` | • local_unrest = 10 |  |
| `lower_taxes_unrest` | • local_unrest = -5 |  |
| `drunken_explorer` | • prestige = -0.25 | # Exploration Events |
| `sce_search_eldorado` | • prestige = 0.25 | # Seven Cities |
| `sce_search_fountainofyouth` | • prestige = 0.25 |  |
| `sce_search_cibola` | • prestige = 0.25 |  |
| `sce_search_cityofcaesars` | • prestige = 0.25 |  |
| `sce_search_sierradelaplata` | • prestige = 0.25 |  |
| `sce_search_norumbega` | • prestige = 0.25 |  |
| `sce_search_saguenay` | • prestige = 0.25 |  |
| `sce_search_quivira` | • prestige = 0.25 |  |
| `el_dorado_mod` | • trade_goods_size_modifier = 0.5<br>• local_development_cost = -0.2<br>• local_unrest = -3 |  |
| `sce_life_water` | • local_build_cost = -0.5<br>• local_colonial_growth = 30<br>• local_unrest = -3<br>• local_tax_modifier = 0.25 |  |
| `sce_cibola_silver` | • global_tax_income = 5 |  |
| `sce_sierradelaplata_quartz` | • local_tax_modifier = 0.5<br>• local_institution_spread = 1<br>• local_development_cost = -0.2 |  |
| `sce_golden_cups` | • local_production_efficiency = 0.25<br>• local_tax_modifier = 0.25<br>• local_build_cost = -0.5<br>• local_development_cost = -0.2 |  |
| `sce_norumbega_abandoned` | • local_development_cost = -0.2<br>• province_trade_power_modifier = 0.5<br>• trade_goods_size_modifier = 0.5 |  |
| `sce_saguenay_abandoned` | • trade_goods_size_modifier = 0.25<br>• province_trade_power_modifier = 0.25<br>• local_development_cost = -0.2 |  |
| `sce_city_of_caesars` | • province_trade_power_modifier = 1<br>• trade_goods_size_modifier = 0.5<br>• local_development_cost = -0.2 |  |
| `sce_quivira` | • prestige = 0.5<br>• global_tax_income = 10 |  |
| `sce_sacagawea` | • land_morale = 0.05<br>• reinforce_speed = 0.05 |  |
| `sce_lost_woods` | • local_hostile_movement_speed = -0.5 |  |
| `sce_lost_woods_tooltip` | • local_hostile_movement_speed = -0.5 |  |
| `sce_shortcut` | • local_hostile_movement_speed = 0.33 |  |
| `sce_shortcut_tooltip` | • local_hostile_movement_speed = 0.33 |  |
| `sce_jeanne_baret` | • land_morale = 0.05 |  |
| `sce_poison_rock` | • local_hostile_movement_speed = -0.5 |  |
| `sce_poison_rock_tooltip` | • local_hostile_movement_speed = -0.5 |  |
| `sce_cart_peddler_stopped` | • global_spy_defence = 0.1 |  |
| `sce_cart_peddler_killed` | • spy_offence = 0.1 |  |
| `sce_new_domains` | • global_colonial_growth = 10 |  |
| `sce_mounds` | • local_hostile_movement_speed = -0.5 |  |
| `sce_monster_lake` | • local_hostile_movement_speed = -0.5 |  |
| `sce_mutiny_timer` |  |  |
| `sce_estevanico_timer` |  |  |
| `sce_poison_rock_timer` |  |  |
| `sce_lost_woods_timer` |  |  |
| `sce_shortcut_timer` |  |  |
| `sce_mounds_timer` |  |  |
| `sce_monster_lake_timer` |  |  |
| `maya_blodletting` | • global_unrest = -0.5<br>• land_morale = -0.05<br>• religion = yes | # Maya Religion |
| `maya_chaos_creation` | • global_unrest = 1<br>• religion = yes |  |
| `maya_pilgrimages` | • prestige = 0.2<br>• global_manpower_modifier = 0.1<br>• religion = yes |  |
| `maya_embers` | • stability_cost_modifier = -0.1<br>• religion = yes |  |
| `maya_ek_chuaj` | • production_efficiency = 0.05<br>• province_trade_power_modifier = 0.05 |  |
| `maya_creation_cycle_timer` |  |  |
| `maya_hero_twins_timer` |  |  |
| `nahuatl_sorcerer` | • local_unrest = 5<br>• local_tax_modifier = -0.1 | #Nahuatl Events |
| `nahuatl_angered_pochtecas` | • trade_efficiency = -0.05<br>• global_spy_defence = 0.2 |  |
| `nahuatl_allowed_spying_pochtecas` | • global_spy_defence = -0.2 |  |
| `cholula_temples` | • legitimacy = 0.5<br>• devotion = 0.5<br>• prestige = 0.5 |  |
| `nahuatl_grace_of_xipe_totec` | • discipline = 0.05<br>• prestige = 0.5<br>• religion = yes |  |
| `nahuatl_grace_of_huitzilopochtli` | • land_morale = 0.1<br>• prestige = 0.5<br>• religion = yes |  |
| `nahuatl_grace_of_quetzalcoatl` | • stability_cost_modifier = -0.1<br>• advisor_cost = -0.1<br>• prestige = 0.5<br>• religion = yes |  |
| `nahuatl_grace_of_tezcatlipoca` | • legitimacy = 1<br>• global_unrest = -2<br>• religion = yes |  |
| `nahuatl_earth_quake_devestation` | • local_tax_modifier = -0.25<br>• trade_goods_size = -0.1 |  |
| `inti_pachamac_oracle` | • tolerance_own = 0.5 |  |
| `inti_yana_lord` | • local_autonomy = -0.1<br>• local_unrest = -2 |  |
| `inti_major_huaca_temple` | • local_autonomy = 0.1<br>• local_tax_modifier = 0.25 |  |
| `inti_arranged_marriages` | • local_unrest = 3 |  |
| `inti_low_fertility` | • local_unrest = -1<br>• local_manpower_modifier = -0.25 |  |
| `inti_shrine_of_virocacha` | • tolerance_own = 0.5 |  |
| `inti_royal_guard` | • land_morale = 0.05<br>• discipline = 0.025<br>• global_unrest = 0.5 |  |
| `inti_alarmed_nobles` | • stability_cost_modifier = 0.15<br>• advisor_cost = 0.05 |  |
| `great_inti_festivals` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `nahuatl_sacrificial_stones` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `codification_of_mayan_faith` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `reunification_with_parsees` | • advisor_cost = -0.1<br>• stability_cost_modifier = -0.1<br>• tolerance_own = 1<br>• religion = yes | #Zoroastrianism |
| `royal_fires_modifier` | • prestige = 0.5<br>• legitimacy = 0.5<br>• devotion = 0.5<br>• religion = yes |  |
| `rites_of_admission_modifier` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `black_shamanism_modifier` | • global_missionary_strength = 0.02<br>• religion = yes | #Tengri |
| `yellow_shamanism_modifier` | • tolerance_heathen = 2<br>• religion = yes |  |
| `ritual_education_modifier` | • global_missionary_strength = 0.02<br>• religion = yes | #Animism |
| `wandering_shamans_modifier` | • global_missionary_strength = 0.02<br>• religion = yes | #Shamanism |
| `purification_movement_modifier` | • global_missionary_strength = 0.02<br>• religion = yes | #Totemism |
| `spreading_norse_rituals` | • global_missionary_strength = 0.01<br>• religion = yes | #Norse |
| `restricted_offices` | • global_missionary_strength = 0.02<br>• tolerance_heathen = -1<br>• religion = yes | #Jewish |
| `only_noble_officers` | • army_tradition = -1 | #Estates |
| `amir_dominance` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25* |  |
| `mamluk_amir_dominance` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `noble_power_elective_monarchy` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `noble_power_monarchy` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `bushi_power_japan` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `junker_dominance_prussian_monarchy` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `umera_dominance_ottoman_government` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `boyar_dominance` | • legitimacy = -0.5<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `serf_desertion` | • development_cost = 0.15<br>• global_tax_modifier = -0.1<br>• cavalry_cost = 0.1 |  |
| `gentry_dominance` | • imperial_authority = -0.05 #(currently replaced by direct hit when disaster triggers)<br>• meritocracy = -1<br>• global_autonomy = 0.03<br>• infantry_cost = 0.1<br>• cavalry_cost = 0.25 |  |
| `overzealous_qazi` | • global_missionary_strength = -0.02 |  |
| `repression_of_influential_dhimmi` | • local_unrest = 8<br>• local_tax_modifier = -0.25 |  |
| `heathen_taxes_abolished` | • global_tax_modifier = -0.25 |  |
| `dhimmi_administrators` | • advisor_cost = -0.15<br>• advisor_pool = 1 |  |
| `elaborate_court_ceremonies` | • advisor_pool = 1<br>• prestige = 0.5<br>• global_tax_modifier = -0.10 |  |
| `disloyal_noble_officers` | • army_tradition = -1 |  |
| `noble_minister` | • diplomatic_upkeep = 1 |  |
| `burgher_minister` | • global_trade_power = 0.1 |  |
| `church_minister` | • global_autonomy = -0.03 |  |
| `dhimmi_minister` | • tolerance_heathen = 1 |  |
| `nobility_sumptuary_restrictions` | • trade_efficiency = -0.1 |  |
| `burgher_favorable_trade_laws` | • trade_efficiency = 0.1 |  |
| `burgher_unfavorable_trade_laws` | • trade_efficiency = -0.1 |  |
| `unsanitary_suburbs` | • local_development_cost = 0.15<br>• local_unrest = 4 |  |
| `new_men` | • advisor_cost = -0.15 |  |
| `conflict_within_city` | • local_unrest = 8 |  |
| `thankful_guilds` | • local_unrest = -2<br>• local_tax_modifier = 0.15 |  |
| `held_back_commoners` | • global_trade_power = -0.05 |  |
| `religious_court_life` | • stability_cost_modifier = 0.15 |  |
| `missionary_syncretism` | • global_missionary_strength = 0.01 |  |
| `campaign_against_syncretism` | • tolerance_own = 1 |  |
| `cossack_settlers` | • global_colonial_growth = 10<br>• colonist_placement_chance = 0.05 |  |
| `new_world_company` | • global_colonial_growth = 10 |  |
| `new_world_missions` | • native_uprising_chance = -0.25<br>• native_assimilation = 0.25 |  |
| `dhimmi_nobles` | • free_leader_pool = 1 |  |
| `no_tribal_leaders` | • free_leader_pool = -1 |  |
| `armed_cossacks` | • land_forcelimit_modifier = 0.15 |  |
| `wih_aphra_behn` | • fabricate_claims_cost = -0.25 | ### Women in History ### |
| `wih_eliza_lucas` | • global_tax_modifier = 0.1 |  |
| `wih_juanainesdelacruz` | • global_missionary_strength = 0.01 |  |
| `wih_jane_austen` | • advisor_cost = -0.1 |  |
| `wih_louise_pru` | • diplomatic_reputation = 1 |  |
| `wih_abigail_adams` | • diplomatic_reputation = 1 |  |
| `wih_meera_bai` | • global_missionary_strength = 0.01 |  |
| `wih_hoxuanhuong` | • technology_cost = -0.05 |  |
| `wih_kateritekakwitha` | • global_missionary_strength = 0.01 |  |
| `wih_mariasibyllamerian` | • technology_cost = -0.05 |  |
| `wih_kenausimonsdochterhasselaer` | • defensiveness = 0.1 |  |
| `wih_elenacornaropiscopia` | • prestige = 0.25 |  |
| `wih_yekaterinaromanovnavorontsovadashkova` | • technology_cost = -0.05 | wih_m |
| `riecrous` | • technology_cost = -0.05 |  |
| `wih_ohatsu` | • diplomatic_reputation = 1 |  |
| `wih_wangzhenyi` | • technology_cost = -0.1 |  |
| `wih_suriyothai` | • prestige = 0.5 |  |
| `wih_olympedegouges` | • global_unrest = -1 |  |
| `wih_izumonookuni` | • prestige = 0.25 |  |
| `wih_marthawashington` | • diplomatic_reputation = 1 |  |
| `wih_elizabethwilbraham` | • build_cost = -0.1 |  |
| `wih_annabunina` | • prestige = 0.25 |  |
| `wih_nanyehi` | • diplomatic_reputation = 1 |  |
| `wih_vendelaskytte` | • prestige = 0.25<br>• advisor_cost = -0.1 |  |
| `wih_mumtazmahal` | • prestige = 0.25 |  |
| `wih_pokou` | • prestige = 0.25 |  |
| `wih_mariamuzzamani` | • trade_efficiency = 0.1<br>• global_prov_trade_power_modifier = 0.1 |  |
| `wih_heonanseolheon` | • prestige = 0.25 |  |
| `pap_swiss_guard` | • global_manpower_modifier = 0.1 | # The Papal States |
| `mil_vatican_library` | • mil_tech_cost_modifier = -0.05<br>• army_tradition_from_battle = 0.5 |  |
| `dip_vatican_library` | • dip_tech_cost_modifier = -0.05<br>• diplomatic_reputation = 1 |  |
| `adm_vatican_library` | • adm_tech_cost_modifier = -0.05<br>• global_unrest = -2 |  |
| `pap_sistine_chapel` | • devotion = 0.1 |  |
| `pap_sistinechapel_botticelli` | • devotion = 0.1<br>• global_unrest = -1 |  |
| `pap_sistinechapel_ghirlandaio` | • devotion = 0.1<br>• prestige = 0.5 |  |
| `pap_sistinechapel_perugino` | • devotion = 0.1<br>• improve_relation_modifier = 0.1 |  |
| `pap_sistinechapel_michelangelo` | • devotion = 0.1<br>• idea_cost = -0.05 |  |
| `pap_sistinechapel_decorated` | • devotion = 0.1<br>• global_missionary_strength = 0.01 |  |
| `pap_indulgences` | • global_tax_income = 5 |  |
| `pap_simony` | • global_tax_income = 5 |  |
| `pap_veneration_relics` | • global_tax_income = 5 |  |
| `pap_condemn_slavery` | • global_tariffs = -0.05 |  |
| `pap_swiss_guard_timer` |  |  |
| `pap_passetto_di_borgo_timer` |  |  |
| `pap_rome_loot_timer` |  |  |
| `dev_general_hospital` | • global_manpower_modifier = 0.1<br>• manpower_recovery_speed = 0.05 | # Theocracies |
| `dev_fort_maintenance` | • fort_maintenance_modifier = 0.10 |  |
| `dev_modern_forts` | • defensiveness = 0.25<br>• fort_maintenance_modifier = 0.10 |  |
| `dev_heretical_expulsion` | • local_missionary_strength = 0.03<br>• local_unrest = 5 |  |
| `dev_jubilee` | • global_heretic_missionary_strength = 0.03<br>• global_unrest = -1 |  |
| `dev_confiscated_reformed_church` | • local_unrest = 5 |  |
| `dev_educated_women` | • advisor_cost = -0.1 |  |
| `dev_religious_cleansing` | • local_missionary_strength = 0.05<br>• local_unrest = 2.5 |  |
| `dev_rafida` | • local_missionary_strength = 0.025<br>• local_unrest = 4 |  |
| `dev_nasibi` | • local_missionary_strength = 0.025<br>• local_unrest = 4 |  |
| `dev_idolatry_abolished` | • devotion = 1<br>• global_unrest = 2 |  |
| `dev_focus_taxes` | • global_tax_income = 5 |  |
| `dev_focus_agriculture` | • production_efficiency = 0.10 |  |
| `dev_balance_tax_agriculture` | • global_tax_income = 2.5<br>• production_efficiency = 0.05 |  |
| `dev_hadith_madrasa` | • global_missionary_strength = 0.02 |  |
| `dev_fiqah_madrasa` | • technology_cost = -0.1 |  |
| `dev_hadith_fiqah_madrasa` | • prestige = 0.25<br>• global_missionary_strength = 0.01<br>• technology_cost = -0.05 |  |
| `dev_mutaween` | • technology_cost = 0.1<br>• global_missionary_strength = 0.02 |  |
| `dev_bonfire_vanities_timer` |  |  |
| `add_unrest_5_modifier` | • local_unrest = 5 |  |
| `add_unrest_10_modifier` | • local_unrest = 10 |  |
| `remove_unrest_5_modifier` | • local_unrest = -5 |  |
| `add_country_unrest_5_modifier` | • global_unrest = 5 |  |
| `indian_religious_tensions` | • tolerance_heathen = -1<br>• global_unrest = 3<br>• religion = yes | #Indian Religious Event |
| `valladolid_sepulveda` | • global_missionary_strength = 0.005<br>• tolerance_heathen = -1<br>• global_colonial_growth = 10 | #Spanish Modifiers #Applied to colonial underlings as a result of Valladolid Debate |
| `valladolid_sepulveda_motherland` | • global_tariffs = 0.1 | #Applied to colonial underlings as a result of Valladolid Debate |
| `valladolid_las_casas` | • global_missionary_strength = -0.01<br>• tolerance_heathen = 1<br>• global_colonial_growth = 15 | #Applied to colonial underlings as a result of Valladolid Debate |
| `alhambra_decree` | • trade_efficiency = -0.10<br>• stability_cost_modifier = -0.1<br>• tolerance_own = 1 |  |
| `unification_of_spain` | • global_autonomy = -0.05<br>• stability_cost_modifier = 0.05 |  |
| `cortes_defended` | • global_unrest = -1<br>• global_autonomy = 0.05 |  |
| `promote_regional_languages` | • num_accepted_cultures = 1<br>• global_autonomy = 0.02 |  |
| `castilian_grammar` | • culture_conversion_cost = -0.15<br>• stability_cost_modifier = 0.1 |  |
| `solo_madrid_es_corte` | • prestige = 1<br>• global_autonomy = -0.03 |  |
| `supressing_spanish_protestantism` | • global_heretic_missionary_strength = 0.01<br>• tolerance_heretic = -1<br>• religion = yes |  |
| `spanish_bible_translation` | • global_heretic_missionary_strength = -0.01<br>• tolerance_heretic = 1<br>• religion = yes |  |
| `spa_new_colonial_reforms` | • global_tariffs = 0.1 |  |
| `spa_new_colonial_reforms_subject` | • stability_cost_modifier = 0.1<br>• tolerance_heathen = -1<br>• production_efficiency = 0.1<br>• global_trade_power = 0.05 |  |
| `jesuits_expelled` | • technology_cost = 0.1<br>• global_missionary_strength = -0.01 | #Long term effect on colonies |
| `harbouring_reformer` | • church_power_modifier = 0.15<br>• prestige = 1<br>• religion = yes | #Protestantism Events |
| `catholics_in_hiding` | • church_power_modifier = 0.1<br>• tolerance_own = 0.5 #Church and state is one.<br>• tolerance_heretic = -1 #Strikes directly at Catholic provinces.<br>• religion = yes |  |
| `rumored_crypto_catholics` | • global_unrest = 1<br>• religion = yes |  |
| `millenarianism` | • local_unrest = 5<br>• trade_goods_size = -0.1 |  |
| `fear_of_god` | • global_unrest = 1<br>• church_power_modifier = 0.15<br>• religion = yes |  |
| `prot_economic_downturn` | • local_unrest = 2<br>• trade_goods_size = -0.1 |  |
| `stricter_usury_regulations` | • production_efficiency = -0.05 #modifies the +0.1 from allowed usury<br>• religion = yes |  |
| `prot_peace` | • war_exhaustion = -0.01<br>• religion = yes |  |
| `prot_wars` | • unjustified_demands = -0.1<br>• religion = yes |  |
| `prot_purity_of_faith` | • global_heretic_missionary_strength = 0.01<br>• religion = yes |  |
| `prot_christian_unity` | • tolerance_own = 0.5<br>• religion = yes |  |
| `catholic_zealot` | • global_heretic_missionary_strength = 0.015<br>• religion = yes |  |
| `tolerant_monarch` | • tolerance_heretic = 1.5<br>• religion = yes |  |
| `catholic_stronghold` | • local_missionary_strength = -0.05<br>• local_tax_modifier = -0.1 |  |
| `plagued_concience` | • tolerance_own = -0.5<br>• religion = yes |  |
| `phillipists` | • global_heretic_missionary_strength = -0.02<br>• tolerance_heretic = 0.5<br>• religion = yes |  |
| `protestant_influx` | • advisor_cost = -0.1<br>• stability_cost_modifier = 0.1<br>• religion = yes |  |
| `protestant_refugees` | • local_tax_modifier = 0.1<br>• trade_goods_size = 0.1<br>• local_unrest = 2 |  |
| `protestant_refugees_to_the_colonies` | • global_colonial_growth = 5<br>• colonists = 1<br>• religion = yes |  |
| `controversy_over_official_bible` | • tolerance_own = -0.5<br>• legitimacy = 0.5<br>• republican_tradition = 0.2<br>• devotion = 0.5<br>• religion = yes |  |
| `new_bible_translation` | • prestige = 1<br>• church_power_modifier = 0.1<br>• religion = yes |  |
| `protestant_bigamy` | • heir_chance = 1<br>• diplomatic_upkeep = 2<br>• religion = yes |  |
| `mosaic_law_accusations` | • local_unrest = 2<br>• trade_goods_size = -0.05 |  |
| `stern_theologian_education` | • tolerance_own = 0.5<br>• global_heretic_missionary_strength = 0.01<br>• religion = yes |  |
| `stern_theologian_mission` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `stern_theologian_leader` | • global_unrest = -1<br>• church_power_modifier = 0.1<br>• religion = yes |  |
| `spread_of_pietism` | • tolerance_heretic = 1<br>• global_missionary_strength = 0.01<br>• church_power_modifier = -0.2<br>• religion = yes |  |
| `iconoclast_riot` | • local_unrest = 2 |  |
| `colonial_religious_tensions` | • local_unrest = 2 |  |
| `loyalist_preacher` | • local_missionary_strength = 0.02<br>• local_unrest = -1 |  |
| `patriot_preacher` | • local_missionary_strength = -0.05<br>• local_unrest = 1 |  |
| `prot_stopped_witch_trials` | • local_unrest = 1 |  |
| `prot_witch_trials` | • local_unrest = 2<br>• trade_goods_size = -0.1 |  |
| `escalated_witch_trials` | • local_unrest = 2<br>• trade_goods_size = -0.5 |  |
| `dyn_newborn_daughter` | • heir_chance = -1<br>• global_unrest = 3 |  |
| `withdrawn_parliamentary_seat` | • local_unrest = 3 | #Parliament Events |
| `rotten_borough` | • local_autonomy = 0.03 |  |
| `parliamentary_scandal` | • local_unrest = 4 |  |
| `demands_representation` | • local_unrest = 4 |  |
| `yearning_for_representation` | • global_unrest = 2 |  |
| `si_state_smuggling` | • trade_efficiency = 0.05<br>• global_tax_modifier = 0.01 | # Subject Interactions |
| `si_scutage_unwilling_vassals` | • vassal_income = -0.05 |  |
| `si_enchanced_production` | • production_efficiency = 0.1 |  |
| `si_better_exports` | • trade_efficiency = 0.05<br>• global_trade_power = 0.05 |  |
| `loyal_subjects` | • diplomatic_reputation = 1<br>• diplomatic_annexation_cost = -0.15 |  |
| `disloyal_subjects` | • diplomatic_reputation = -1<br>• diplomatic_annexation_cost = 0.15 |  |
| `si_incompetent_ruler_timer` |  |  |
| `si_competent_ruler_timer` |  |  |
| `si_squandering_loyalists_timer` |  |  |
| `si_liberty_desire_timer` |  |  |
| `si_bankrupt_timer` |  |  |
| `strict_punishment_of_monks` | • local_unrest = 4<br>• local_tax_modifier = 0.15 | #Buddhism |
| `cleansing_of_monasteries` | • local_unrest = 3 |  |
| `lacking_monastic_discipline` | • local_tax_modifier = -0.25<br>• trade_goods_size = -0.25 |  |
| `monastaries_blooming` | • local_development_cost = -0.1 |  |
| `wedge_throw` | • local_tax_modifier = -0.25 |  |
| `poor_rice_harvests` | • trade_goods_size = -0.25 |  |
| `forced_labor` | • local_development_cost = -0.1<br>• local_unrest = 4 |  |
| `human_sacrifice` | • local_development_cost = -0.1<br>• local_tax_modifier = -0.5 |  |
| `grain_for_the_poor` | • global_unrest = -2<br>• religion = yes |  |
| `grain_reserves` | • stability_cost_modifier = -0.1<br>• religion = yes |  |
| `political_rival_crushed` | • global_unrest = -2 |  |
| `hostile_monastery` | • local_unrest = 4<br>• local_autonomy = 0.05 |  |
| `social_bandit` | • local_unrest = 4<br>• local_autonomy = 0.05 |  |
| `social_bandit_local_search` | • local_unrest = 4<br>• local_tax_modifier = -0.25<br>• local_autonomy = 0.05 |  |
| `social_bandit_myth` | • global_unrest = 1 |  |
| `bandit_leader_returned` | • local_unrest = 4<br>• local_autonomy = 0.1 |  |
| `upset_theravada_monks` | • local_development_cost = 0.05 |  |
| `upset_theravada_nobles` | • local_autonomy = 0.02 |  |
| `pleased_theravada_nobles` | • local_autonomy = -0.02 |  |
| `pleased_theravada_monks` | • local_development_cost = -0.05 |  |
| `regulated_monasteries` | • tolerance_own = 1<br>• stability_cost_modifier = 0.05 |  |
| `vajrayana_lama` | • legitimacy = 1<br>• tolerance_own = 1 |  |
| `influx_of_tibetan_monks` | • global_missionary_strength = 0.02<br>• religion = yes |  |
| `vajrayana_great_monastery` | • local_tax_modifier = -0.25<br>• local_development_cost = -0.05 |  |
| `destruction_of_idols` | • global_missionary_strength = 0.03<br>• tolerance_heathen = -2<br>• global_unrest = 2<br>• religion = yes |  |
| `powerful_hostile_monastery` | • local_unrest = 4 |  |
| `powerful_benevolent_monastery` | • prestige = 0.5<br>• local_autonomy = 0.05 |  |
| `powerful_buddhist_monastery` | • local_autonomy = 0.01 |  |
| `improvement_program` | • local_tax_modifier = -0.5<br>• local_development_cost = -0.05 |  |
| `hampered_growth` | • local_unrest = 4 |  |
| `supporting_local_monastic_traditions` | • global_autonomy = -0.02<br>• diplomatic_upkeep = -1<br>• religion = yes |  |
| `buddhist_nepotism` | • local_unrest = 2 |  |
| `governor_replaced` | • local_autonomy = 0.05 |  |
| `monks_from_ceylon` | • tolerance_own = 1<br>• prestige = 0.5<br>• religion = yes |  |
| `provincial_religious_migration` | • local_development_cost = -0.1 |  |
| `fc_hre_privileges` | • global_trade_power = 0.1<br>• trade_efficiency = 0.05 | # Free Cities |
| `fc_city_league` | • global_trade_power = 0.05<br>• global_manpower_modifier = 0.1<br>• global_unrest = -1 |  |
| `fc_calvinist_rebels` | • local_unrest = 10 |  |
| `fc_league_reforms` | • idea_cost = -0.05<br>• global_trade_power = 0.05 |  |
| `fc_treatyconference_timer` |  |  |
| `fc_league_timer` |  |  |
| `fc_league_reforms_timer` |  |  |
| `tengri_insincere_leadership` | • local_unrest = 4<br>• local_tax_modifier = -0.2<br>• secondary_religion = yes | #Tengri Modifiers |
| `tengri_abandoning_the_old_ways` | • local_unrest = 4<br>• local_tax_modifier = -0.2 |  |
| `tengri_clergy_conflicts` | • tolerance_own = -1<br>• religion = yes |  |
| `tengri_settled_warriors` | • land_morale = -0.1 |  |
| `tengri_local_plight` | • local_unrest = 4<br>• local_tax_modifier = -0.2 |  |
| `tengri_shamans_spurned` | • horde_unity = -0.25<br>• legitimacy = -0.25<br>• republican_tradition = -0.125<br>• devotion = -0.25<br>• religion = yes |  |
| `tengri_religious_influx` | • local_missionary_strength = -0.1 #Stays even if you Switch favored faith<br>• local_tax_modifier = 0.15 |  |
| `tengri_ibadi_scholars` | • tolerance_own = 1<br>• legitimacy = 0.5<br>• devotion = 0.5<br>• horde_unity = 0.5<br>• republican_tradition = 0.25 |  |
| `tengri_sufi_teacher` | • devotion = 0.5<br>• legitimacy = 0.5<br>• horde_unity = 0.5<br>• stability_cost_modifier = 0.15 |  |
| `tengri_qadi` | • global_autonomy = -0.05<br>• stability_cost_modifier = 0.15 |  |
| `tengri_stood_up_for_yassa` | • horde_unity = 0.5<br>• global_autonomy = 0.02 |  |
| `tengri_devout_muslim` | • horde_unity = -0.5<br>• legitimacy = -0.5<br>• republican_tradition = -0.25<br>• devotion = -0.25<br>• diplomatic_reputation = 1<br>• trade_efficiency = 0.1 |  |
| `tengri_ruler_questioned` | • local_unrest = 5 |  |
| `tengri_jihad` | • land_morale = 0.1 |  |
| `tengri_strengthened_local_clans` | • local_manpower_modifier = 0.25 |  |
| `tengri_growing_cities` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1 |  |
| `tengri_influx_of_monks` | • local_development_cost = -0.1<br>• local_unrest = 4 #Tensions |  |
| `tengri_monks_in_capital` | • diplomatic_reputation = 1 |  |
| `tengri_religious_pilgrimages` | • adm_tech_cost_modifier = -0.1 |  |
| `tengri_confucian_administrators` | • core_creation = -0.05<br>• global_tax_modifier = -0.1 |  |
| `tengri_confucian_nobles` | • technology_cost = -0.1 |  |
| `tengri_traditionalists_strengthened` | • stability_cost_modifier = 0.15 |  |
| `tengri_confucian_titles` | • army_tradition = -0.5 |  |
| `tengri_traditional_elites_alienated` | • land_morale = -0.1<br>• global_tax_modifier = 0.1 |  |
| `tengri_confucian_elites_alienated` | • global_tax_modifier = -0.1<br>• global_manpower_modifier = 0.1 |  |
| `tengri_christian_mission` | • local_unrest = 4 |  |
| `tengri_personal_confessor` | • prestige = 1<br>• stability_cost_modifier = -0.1 |  |
| `tengri_devout_christian_ruler` | • prestige = 1<br>• diplomatic_reputation = 1<br>• horde_unity = -0.5<br>• legitimacy = -0.5<br>• devotion = -0.3<br>• republican_tradition = -0.3<br>• heir_chance = -0.25 |  |
| `tengri_unchristian_values` | • local_unrest = 6 |  |
| `tengri_hindu_syncretism` | • tolerance_heathen = 1<br>• religious_unity = 0.25 |  |
| `hindufication` | • local_unrest = -2<br>• development_cost = -0.1 |  |
| `tengri_hindu_conflict` | • global_unrest = 2 |  |
| `tengri_support_of_shamans` | • global_tax_modifier = -0.1 |  |
| `tengri_support_of_brahmins` | • global_manpower_modifier = -0.1 |  |
| `tengri_bow_and_arrow_defended` | • land_morale = 0.05 |  |
| `tengri_japanese_swordsmithing` | • infantry_power = 0.05 |  |
| `tengri_tea_ceremony` | • diplomatic_reputation = 1 |  |
| `spread_of_tengri_tea_ceremony` | • trade_efficiency = 0.1 |  |
| `tengri_monastic_order` | • local_development_cost = -0.15<br>• local_production_efficiency = 0.15 |  |
| `tengri_pali_legal_traditions` | • global_autonomy = -0.05 |  |
| `tengri_shiite_immigration` | • manpower_recovery_speed = 0.05<br>• stability_cost_modifier = 0.1 |  |
| `tengri_shiite_settled_in_capital` | • development_cost = -0.1<br>• stability_cost_modifier = 0.1 |  |
| `support_of_the_khojas` | • legitimacy = 1<br>• horde_unity = 1<br>• stability_cost_modifier = 0.15 |  |
| `zoroastrian_traders` | • trade_efficiency = 0.1 |  |
| `tengri_animist_pantheon` | • tolerance_heathen = 1 |  |
| `controlled_the_pope_mission` | • tolerance_own = 2<br>• papal_influence = 0.5 | #Mission Rewards |
| `achieved_religious_unity_mission` | • tolerance_own = 1 |  |
| `restored_holy_see_mission` | • tolerance_own = 2<br>• papal_influence = 3 |  |
| `solidified_papal_relations_modifier` | • papal_influence = 0.5 |  |
| `force_converted_province_mission` | • global_missionary_strength = 0.01 |  |
| `force_converted_country_mission` | • global_heretic_missionary_strength = 0.01<br>• papal_influence = 0.5 |  |
| `naval_enthusiasm_mission` | • naval_morale = 0.1<br>• navy_tradition = 0.1<br>• global_sailors_modifier = 0.20 |  |
| `thriving_ship_building_sector` | • naval_maintenance_modifier = -0.15<br>• global_ship_recruit_speed = -0.15 |  |
| `thriving_arms_industry` | • global_regiment_recruit_speed = -0.15<br>• land_maintenance_modifier = -0.1 |  |
| `liberator_of_mecca` | • tolerance_own = 2 |  |
| `liberator_of_jerusalem` | • tolerance_own = 2<br>• papal_influence = 1 |  |
| `east_india_trade_rush` | • trade_efficiency = 0.3<br>• global_trade_power = 0.02 |  |
| `faster_integration` | • local_autonomy = -0.05 |  |
| `military_victory` | • prestige = 1<br>• manpower_recovery_speed = 0.1 |  |
| `military_vassalization` | • prestige = 1<br>• manpower_recovery_speed = 0.1 |  |
| `protected_italian_interests` | • tax_income = 1<br>• local_production_efficiency = 0.1 |  |
| `italian_ambition_modifier` | • advisor_cost = -0.1<br>• trade_efficiency = 0.15 |  |
| `expansion_of_the_shipbuilding_industry` | • global_ship_recruit_speed = -0.15<br>• naval_maintenance_modifier = -0.15<br>• naval_forcelimit_modifier = 0.1 |  |
| `growing_chinaware_trade` | • global_tax_income = 5 |  |
| `growing_spice_trade` | • global_tax_income = 5 |  |
| `merchant_society` | • trade_efficiency = 0.15 |  |
| `impressed_financial_sector` | • interest = -0.25<br>• trade_efficiency = 0.1 |  |
| `national_recovery` | • manpower_recovery_speed = 0.1<br>• global_unrest = -1 |  |
| `recovering_economy` | • global_unrest = -0.5<br>• global_tax_modifier = 0.1 |  |
| `foreign_contacts` | • diplomatic_reputation = 1 |  |
| `converting_the_pagans` | • global_missionary_strength = 0.005 |  |
| `local_colonial_expansion` | • local_development_cost = -0.15 |  |
| `legitimacy_defended` | • diplomatic_reputation = 1<br>• legitimacy = 0.5 |  |
| `baltic_ambition` | • trade_efficiency = 0.1 |  |
| `russian_ambition_modifier` | • global_autonomy = -0.05 |  |
| `indian_ambition` | • trade_efficiency = 0.1<br>• land_morale = 0.05 |  |
| `british_ambition` | • diplomatic_reputation = 1<br>• global_tax_modifier = 0.05 |  |
| `completing_the_reconquista` | • land_morale = 0.15<br>• manpower_recovery_speed = 0.15 |  |
| `death_of_lithuania` | • diplomatic_reputation = 1<br>• ae_impact = -0.1 |  |
| `emperor_friendly_with_elector` | • imperial_authority = 0.1 |  |
| `pushing_back_the_tatars` | • culture_conversion_cost = -0.1 |  |
| `conquest_of_siberia` | • trade_efficiency = 0.1 |  |
| `bavarian_ambition` | • improve_relation_modifier = 0.3<br>• prestige = 1 | #Bav: |
| `defended_the_lowlands` | • global_unrest = -1<br>• legitimacy = 1 #for monarchies<br>• republican_tradition = 0.5 #for republics<br>• war_exhaustion = -0.02 | #NED: |
| `fought_back_the_hungarians` | • legitimacy = 1 | #BOH: |
| `uniter_of_the_manchus` | • manpower_recovery_speed = 0.1<br>• land_morale = 0.1 | #China: |
| `english_out_of_france` | • manpower_recovery_speed = 0.1<br>• legitimacy = 1 | #FRA: |
| `french_ambition` | • global_autonomy = -0.05 |  |
| `defended_denmark` | • manpower_recovery_speed = 0.1<br>• legitimacy = 1 | #DAN |
| `korean_frontier` | • local_hostile_attrition = 3 | #KOR |
| `catholic_italy_modifier` | • tolerance_own = 1<br>• prestige = 1<br>• devotion = 1 | #Pap |
| `venetian_terra_firma` | • global_tax_modifier = 0.1 | #VEN |
| `defended_against_shybanids` | • legitimacy = 1<br>• horde_unity = 1 | #TIM |
| `afghanistan_secured_mug` | • manpower_recovery_speed = 0.1 |  |
| `conquest_of_persia` | • legitimacy = 1<br>• manpower_recovery_speed = 0.05<br>• trade_efficiency = 0.1 |  |
| `lithuanian_russian_ambition` | • global_unrest = -1 | #LIT |
| `polish_ambition` | • legitimacy = 1<br>• global_unrest = -2 | #POL/PLC |
| `kapilendras_ambition` | • manpower_recovery_speed = 0.1<br>• land_morale = 0.1 | #ORI |
| `swahili_ports_under_portuguese_thumb` | • global_trade_power = 0.01<br>• trade_efficiency = 0.15 | #POR |
| `sea_route_to_india` | • range = 0.2<br>• global_colonial_growth = 25 |  |
| `por_conquest_of_hormuz` | • trade_efficiency = 0.15<br>• global_trade_power = 0.03 |  |
| `sultan_of_muscat` | • trade_efficiency = 0.15<br>• land_morale = 0.1 | #OMA |
| `omani_ambition` | • naval_maintenance_modifier = -0.15<br>• legitimacy = 1 |  |
| `emperor_condemns_tuscany` | • fabricate_claims_cost = -0.25<br>• ae_impact = 0.1 | #TUS |
| `tuscany_fernandino_construction` | • build_cost = -0.2<br>• development_cost = -0.1 |  |
| `tuscany_duke_treasury` | • prestige_decay = -0.01<br>• development_cost = -0.05 |  |
| `tuscany_state_treasury` | • legitimacy = 0.05<br>• global_tax_modifier = 0.05 |  |
| `peter_tuscan_reforms` | • global_unrest = 1<br>• stability_cost_modifier = 0.1<br>• global_tax_modifier = 0.1<br>• yearly_corruption = -0.1<br>• global_autonomy = -0.02 |  |
| `accademia_cimento` | • idea_cost = -0.1 |  |
| `institution_cimento` | • technology_cost = -0.1 |  |
| `oriental_press` | • idea_cost = -0.05 |  |
| `tus_bonfire_timer` |  |  |
| `maroserana` | • legitimacy = 1<br>• production_efficiency = 0.05<br>• global_autonomy = -0.05 | # SKA/MFY |
| `expanded_mbudye` | • advisor_cost = -0.15 | # Luba |
| `increased_african_indian_trade` | • trade_efficiency = 0.1 | #East African Coast |
| `maravi_land_of_flames` | • global_regiment_cost = -0.2<br>• manpower_recovery_speed = 0.25 |  |
| `the_chewa` | • diplomatic_reputation = 1 |  |
| `nyau_secret_society` | • local_unrest = -2<br>• local_missionary_strength = -0.02 |  |
| `chose_rememberance` |  |  |
| `secret_society_timer` |  |  |
| `katikkiri_timer` |  | #BUG |
| `abatembuzy_timer` |  |  |
| `trusted_merchants` | • global_trade_power = 0.10 | # Corruption-triggered |
| `recruited_smugglers` | • spy_offence = 0.25 |  |
| `honest_administrators` | • state_maintenance_modifier = -0.1 |  |
| `embezzled_goods` | • local_production_efficiency = -0.2 |  |
| `distrusted_merchants` | • global_trade_power = -0.10 |  |
| `friction_among_troops` | • land_morale = -0.1 | # Trade League Events |
| `merchants_angered` | • trade_efficiency = -0.1 |  |
| `recruited_pirates` | • privateer_efficiency = 0.33 |  |
| `executed_pirates` | • global_unrest = -2 |  |
| `cheap_timber` | • global_ship_cost = -0.1<br>• naval_maintenance_modifier = -0.1<br>• ship_durability = -0.1 |  |
| `double_entry_booking` | • trade_efficiency = 0.1 |  |
| `birthplace_of_the_renaissance` | • local_development_cost = -0.05 | #Institution Birthplaces |
| `birthplace_of_the_new_world` | • province_trade_power_value = 5 |  |
| `birthplace_of_printing_press` | • local_institution_spread = 0.1 |  |
| `birthplace_of_global_trade` | • province_trade_power_modifier = 0.1 |  |
| `birthplace_of_manufactories` | • trade_goods_size = 0.5 |  |
| `birthplace_of_enlightenment` | • local_autonomy = -0.05 |  |
| `religious_center` | • local_missionary_strength = -0.05 |  |
| `growth_of_global_trade` | • province_trade_power_value = 5 | #Institution Events/Missions |
| `unruly_population` | • local_unrest = 3 |  |
| `government_reform_feudalism` | • global_institution_spread = 0.1<br>• legitimacy = -0.5<br>• horde_unity = -0.5<br>• republican_tradition = -0.25<br>• devotion = -0.3 |  |
| `trade_company_factory` | • province_trade_power_modifier = -0.9<br>• trade_goods_size_modifier = 0.5<br>• local_unrest = 2 |  |
| `upset_magnates` | • global_unrest = 2 |  |
| `introduction_of_new_world_crops` | • trade_goods_size = 0.25<br>• local_unrest = 2 |  |
| `hostile_publications` | • local_unrest = 6<br>• local_missionary_strength = -0.03 |  |
| `state_censorship` | • local_unrest = -2<br>• local_institution_spread = -0.05 |  |
| `botanist_secrets_revealed` | • global_spy_defence = -0.2 |  |
| `coffee_house_culture` | • local_institution_spread = 0.1<br>• local_unrest = 5 |  |
| `restrictions_on_public_meetings` | • local_institution_spread = -0.1 |  |
| `local_slave_chief` | • local_autonomy = 0.05<br>• local_unrest = 4 |  |
| `slave_entrepot` | • province_trade_power_value = 5<br>• local_institution_spread = 0.1 |  |
| `major_slave_market` | • trade_goods_size = 1<br>• local_institution_spread = 0.15 |  |
| `slave_empire` | • global_institution_spread = 0.05<br>• global_trade_power = 0.05<br>• global_unrest = 5<br>• improve_relation_modifier = -0.2 |  |
| `heir_in_training` | • local_autonomy = 0.1 |  |
| `waqf_for_dead_valide_sultan` | • local_tax_modifier = -0.1<br>• local_unrest = -2 | #Harem Events: |
| `architectural_work_of_valide_sultan` | • local_tax_modifier = -0.25<br>• local_build_cost = -0.1<br>• local_development_cost = -0.05<br>• prestige = 0.5 |  |
| `charitable_work_of_haseki` | • local_development_cost = -0.1 |  |
| `excellent_diplomacy_modifier` | • diplomatic_reputation = 1 | #Personalities |
| `gun_designer_ruler` | • infantry_power = 0.05 |  |
| `military_perfectionism` | • discipline = 0.025<br>• global_manpower_modifier = -0.15 |  |
| `renegotiated_loans` | • interest = -0.25 |  |
| `cruel_overlord` | • local_unrest = 10 |  |
| `naive_employer` | • advisor_cost = -0.1 |  |
| `increasing_local_authority` | • local_autonomy = -0.05 |  |
| `just_settlement_modifier` | • prestige = 0.5 |  |
| `inspiring_spiritual_guide` | • idea_cost = -0.05<br>• global_institution_spread = 0.05 |  |
| `chastised_governor` | • local_unrest = -2<br>• local_tax_modifier = -0.25 |  |
| `defended_governor` | • local_unrest = 1<br>• local_tax_modifier = 0.25 |  |
| `true_republican_virtues_modifier` | • yearly_corruption = -0.1 |  |
| `secretive_new_cipher` | • yearly_corruption = -0.1 |  |
| `kind_hearted_healing_ravages_of_war` | • local_unrest = -5<br>• local_tax_modifier = -0.15 |  |
| `not_so_kind_hearted` | • local_autonomy = -0.02 |  |
| `tolerance_backlash` | • tolerance_own = -1<br>• global_spy_defence = -0.1 |  |
| `intolerant_tolerance` | • global_spy_defence = 0.1<br>• tolerance_heretic = -1 #Nullifies personality bonus<br>• tolerance_heathen = -1 #Nullifies personality bonus |  |
| `corrupted_incorruptible_ruler` | • yearly_corruption = 0.05 #Nullifies personality bonus |  |
| `local_legal_reform` | • local_autonomy = -0.05 |  |
| `monumental_architecture` | • prestige = 0.5<br>• local_development_cost = -0.1 |  |
| `industrious_boost` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1 |  |
| `economic_development_entrepreneur` | • local_tax_modifier = -0.05<br>• trade_goods_size = 0.15 |  |
| `economic_downturn_modifier` | • local_tax_modifier = -0.15<br>• trade_goods_size = -0.15 |  |
| `silver_tongued_leverage` | • province_warscore_cost = -0.1 |  |
| `conquerors_presence` | • land_morale = 0.10 |  |
| `the_beating_of_the_drums` | • siege_ability = 0.15 |  |
| `hosting_tournament` | • global_manpower_modifier = 0.15<br>• land_morale = 0.05 |  |
| `drilling_troops` | • mil_tech_cost_modifier = -0.1 |  |
| `power_to_advisors` | • prestige = 0.5 |  |
| `the_faithful_liberated` | • local_missionary_strength = 0.02 | #Copts |
| `enthusiastic_believer` | • global_missionary_strength = 0.01 |  |
| `scripture_studies` | • prestige = 1 |  |
| `songs_of_the_pious` | • prestige = 0.5<br>• local_autonomy = -0.05 |  |
| `inspired_workers` | • local_production_efficiency = 0.10 |  |
| `inspired_soldiers` | • local_manpower_modifier = 0.1 |  |
| `monastery_repaired` | • local_development_cost = -0.1 |  |
| `celebrating_lords_feast` | • tolerance_own = 1 |  |
| `administration_monastery_school` | • adm_tech_cost_modifier = -0.05 |  |
| `diplomacy_monastery_school` | • dip_tech_cost_modifier = -0.05 |  |
| `beta_israel_community` | • local_missionary_strength = -0.05 |  |
| `rains_of_fertility` | • local_production_efficiency = 0.15 | #Fetishists |
| `barren_lands` | • local_production_efficiency = -0.1 |  |
| `god_is_black` | • local_production_efficiency = 0.15 |  |
| `god_is_red` | • local_production_efficiency = -0.1 |  |
| `forced_sacrifice` | • local_unrest = 3 |  |
| `devout_ruler` | • tolerance_own = 1 |  |
| `persecuting_infidels` | • tolerance_heathen = -0.5<br>• tolerance_heathen = -0.5<br>• global_missionary_strength = 0.05 |  |
| `grand_ancestral_tomb` | • legitimacy = 1<br>• horde_unity = 1<br>• republican_tradition = 0.5<br>• devotion = 0.5<br>• local_autonomy = 0.08 |  |
| `hit_by_earthquake` | • local_manpower_modifier = -0.15<br>• local_tax_modifier = -0.15<br>• local_production_efficiency = -0.15 |  |
| `rebuilding_efforts` | • local_build_cost = -0.2<br>• local_development_cost = -0.1 |  |
| `ancestral_tomb` | • legitimacy = 0.5<br>• horde_unity = 0.5<br>• republican_tradition = 0.5<br>• devotion = 0.25<br>• local_autonomy = 0.08 |  |
| `crumbling_ancestral_tomb` | • legitimacy = -0.25<br>• horde_unity = -0.25<br>• republican_tradition = -0.1<br>• devotion = -0.1 |  |
| `decisive_ruler` | • infantry_power = 0.05<br>• legitimacy = 0.5 |  |
| `nonchalant_ruler` | • devotion = -0.1<br>• legitimacy = -0.1 |  |
| `bold_warriors` | • land_morale = 0.05 |  |
| `disciplined_warriors` | • discipline = 0.025 |  |
| `fertility_concerns` | • local_production_efficiency = -0.1<br>• local_development_cost = 0.1<br>• local_manpower_modifier = -0.1 |  |
| `serenity_of_faith` | • land_morale = 0.05<br>• global_regiment_recruit_speed = -0.2 |  |
| `the_will_of_tano` | • local_manpower_modifier = 0.1<br>• local_defensiveness = 0.1 |  |
| `the_whim_of_anansi` | • local_tax_modifier = 0.1<br>• local_production_efficiency = 0.1 |  |
| `warrior_of_the_sun` | • discipline = 0.02 |  |
| `observatory_building` | • adm_tech_cost_modifier = -0.1<br>• dip_tech_cost_modifier = -0.1 |  |
| `rioting_workers` | • local_manpower_modifier = -0.1<br>• local_production_efficiency = -0.1<br>• local_unrest = 2 |  |
| `shrine_with_privileges` | • local_tax_modifier = -0.2<br>• local_autonomy = 0.05 |  |
| `local_demagogue` | • local_unrest = 4 |  |
| `enforced_mwari_orthodoxy` | • local_autonomy = -0.1<br>• local_unrest = 1 |  |
| `displeased_the_wotan` | • tolerance_own = -1 |  |
| `greed_of_freyja` | • discipline = -0.025 |  |
| `freyjas_chosen` | • discipline = 0.025 |  |
| `beloved_diplomats` | • improve_relation_modifier = 0.1 |  |
| `scorned_diplomats` | • improve_relation_modifier = -0.1 |  |
| `artisan_of_gold` | • local_tax_modifier = 0.1 |  |
| `religious_leniency` | • local_unrest = -3 |  |
| `mwari_forced_conversions_of_heathens` | • local_unrest = 2<br>• local_missionary_strength = 0.01 |  |
| `forced_mwari_adherence` | • global_unrest = 1<br>• global_autonomy = -0.02 |  |
| `firexit` | • global_autonomy = 0.03<br>• global_unrest = -1 |  |
| `ancestral_support` | • stability_cost_modifier = -0.1 |  |
| `ancestral_shrine_caretaker` | • global_unrest = -2<br>• global_tax_modifier = -0.05 |  |
| `christian_mission_fetishism` | • local_development_cost = -0.1<br>• local_manpower_modifier = 0.1 |  |
| `presence_of_the_ancestors` | • local_missionary_strength = 0.02 |  |
| `shirazi_merchant_presence` | • province_trade_power_value = 5<br>• province_trade_power_modifier = 0.25 |  |
| `qadi_in_fetishist_lands` | • adm_tech_cost_modifier = -0.05<br>• prestige = 0.5 |  |
| `in_honor_of_the_sun_god` | • local_manpower_modifier = -0.1<br>• land_morale = 0.1 |  |
| `blessed_rains` | • local_production_efficiency = 0.2 |  |
| `distrust_of_the_elders` | • local_production_efficiency = -0.1<br>• local_unrest = 1 |  |
| `doing_no_harm` | • local_manpower_modifier = -0.25 |  |
| `forced_conscription` | • regiment_recruit_speed = 0.2<br>• local_unrest = 2 |  |
| `selfless_ruler` | • tolerance_own = 0.5 |  |
| `selfless_guru` | • global_unrest = -1 |  |
| `zoroastrian_migration_into_africa` | • local_development_cost = -0.15<br>• local_missionary_strength = -0.01 |  |
| `zoroastrian_unrest` | • local_unrest = 4 |  |
| `jewish_immigrants` | • local_missionary_strength = -0.01 |  |
| `blasphemous_advisor` | • tolerance_own = -0.5 |  |
| `dissatisfied_jews` | • local_unrest = 3* |  |
| `domain_of_spouses_family` | • local_autonomy = 0.1<br>• local_missionary_strength = -0.05<br>• local_unrest = -3 | #Consort Events |
| `angered_nobles` | • local_unrest = 3<br>• local_tax_modifier = -0.2<br>• local_manpower_modifier = -0.2 |  |
| `heretic_royalty` | • global_unrest = 2 |  |
| `without_spouse_advice` | • legitimacy = -0.05 |  |
| `consort_adm_advice` | • adm_tech_cost_modifier = -0.10 |  |
| `consort_dip_advice` | • dip_tech_cost_modifier = -0.10 |  |
| `consort_mil_advice` | • mil_tech_cost_modifier = -0.10 |  |
| `consort_of_the_people` | • global_unrest = -2 |  |
| `home_of_consort` | • local_unrest = -3<br>• local_production_efficiency = 0.1 |  |
| `nobles_displeased_with_consort` | • local_tax_modifier = -0.1<br>• local_manpower_modifier = -0.1 |  |
| `life_of_the_party` | • legitimacy = 0.5 |  |
| `tyrannical_ruler` | • local_unrest = 3 |  |
| `affectionate_royal_couple` | • legitimacy = 0.1* |  |
| `commemorative_statue` | • legitimacy = 0.1 |  |
| `attention_to_detail` | • adm_tech_cost_modifier = -0.15<br>• dip_tech_cost_modifier = 0.05<br>• mil_tech_cost_modifier = 0.05 |  |
| `focused_listener` | • dip_tech_cost_modifier = -0.15<br>• adm_tech_cost_modifier = 0.05<br>• mil_tech_cost_modifier = 0.05 |  |
| `dedicated_strategist` | • mil_tech_cost_modifier = -0.15<br>• adm_tech_cost_modifier = 0.05<br>• dip_tech_cost_modifier = 0.05 |  |
| `overworked_ruler_adm` | • adm_tech_cost_modifier = 0.1 |  |
| `overworked_ruler_dip` | • dip_tech_cost_modifier = 0.1 |  |
| `overworked_ruler_mil` | • mil_tech_cost_modifier = 0.1 |  |
| `angered_believers` | • local_unrest = 3<br>• local_missionary_strength = 0.01 |  |
| `devious_ruler` | • legitimacy = -0.1 |  |
| `consolidation_of_power` | • republican_tradition = -0.1<br>• global_unrest = -1 | #Revolutionary Republic Factions |
| `constitutional_project` | • global_trade_goods_size_modifier = 0.1 |  |
| `revolutionary_tribunals` | • republican_tradition = 0.1 |  |
| `radical_massacres` | • trade_goods_size = -0.15<br>• local_unrest = 2 |  |
| `imperial_faction_in_army` | • republican_tradition = -0.1 |  |
| `state_atheism` | • tolerance_own = -1 |  |
| `clerical_support` | • stability_cost_modifier = 0.1 |  |
| `clerical_pragmatism` | • global_autonomy = 0.05 |  |
| `suffering_administration` | • global_autonomy = 0.1 | #Base reduction is high due to government rank 3. |
| `wrecked_by_factional_riots` | • local_unrest = 8<br>• local_tax_modifier = -0.25<br>• province_trade_power_value = -5 |  |
| `chi_local_trade_regulations` | • province_trade_power_value = 2<br>• local_tax_modifier = -0.35 | # Chinese Modifiers |
| `chi_local_trade_down_turn` | • local_unrest = 2 |  |
| `chinese_millenarianism_area` | • local_unrest = 6 |  |
| `chi_upset_local_nobles` | • local_unrest = 4 |  |
| `chi_false_edicts_modifier` | • global_autonomy = 0.12 | #Base reduction is high due to government rank 3. |
| `chi_military_protecting_traders` | • land_forcelimit_modifier = -0.2 |  |
| `chi_no_law_and_order` | • global_tax_modifier = -0.2<br>• global_trade_power = -0.2 |  |
| `chi_lowered_taxes_in_state` | • local_tax_modifier = -0.2 |  |
| `chi_efficient_taxation` | • global_tax_modifier = 0.1 |  |
| `chi_forts_underfunded` | • local_defensiveness = -0.5 |  |
| `chi_purging_officials` | • meritocracy = -0.5<br>• global_tax_modifier = -0.25 |  |
| `chi_order_restored` | • local_unrest = -4<br>• local_tax_modifier = -0.1 |  |
| `chi_renewing_the_examination_essay` | • technology_cost = -0.1 |  |
| `chi_unhealthy_political_climate` | • meritocracy = -0.5<br>• global_autonomy = 0.1 |  |
| `chi_separatist_sentiments` | • local_unrest = 10 |  |
| `china_gifted_official` | • trade_goods_size = 0.25 |  |
| `resistance_to_cultural_changes` | • local_unrest = 8<br>• local_autonomy = 0.1 |  |
| `tributary_smuggling_ring_overlord` | • trade_efficiency = 0.1<br>• prestige = 1 | # Tributary Related Modifiers |
| `tributary_smuggling_ring_subject` | • global_trade_goods_size_modifier = 0.1 |  |
| `tributary_institution_influence` | • global_institution_spread = 0.05 |  |
| `tributary_diplomatic_influence` | • diplomatic_reputation = 0.5 |  |
| `tributary_diffusion_of_knowledge` | • technology_cost = -0.05<br>• global_institution_spread = 0.05 |  |
| `tributary_overlord_trading_port` | • province_trade_power_value = 5<br>• local_development_cost = -0.1<br>• picture = "province_trade_power_value" |  |
| `influential_tributary_network` | • diplomatic_reputation = 1 |  |
| `tributary_overlord_refugees` | • development_cost = -0.1<br>• production_efficiency = 0.1 |  |
| `tributary_mission_piracy` | • naval_maintenance_modifier = 0.15<br>• trade_efficiency = -0.1 |  |
| `horde_slave_raid` | • global_colonial_growth = -10<br>• development_cost = 0.1 |  |
| `overlord_military_mission` | • manpower_recovery_speed = 0.15<br>• land_maintenance_modifier = -0.10 |  |
| `harmonized_vajrayana` | • production_efficiency = 0.05<br>• religion = yes | # Harmonized Modifiers # Religions |
| `harmonized_buddhism` | • advisor_cost = -0.05<br>• religion = yes | #Theravada |
| `harmonized_mahayana` | • idea_cost = -0.07<br>• religion = yes |  |
| `harmonized_shinto` | • infantry_power = 0.05<br>• religion = yes |  |
| `harmonized_pagan` | • global_unrest = -0.5<br>• religion = yes | # Religion Groups |
| `harmonized_jewish_group` | • global_institution_spread = 0.15<br>• religion = yes |  |
| `harmonized_zoroastrian_group` | • trade_efficiency = 0.1<br>• religion = yes |  |
| `harmonized_dharmic` | • tolerance_own = 1<br>• religion = yes |  |
| `harmonized_muslim` | • trade_efficiency = 0.05<br>• religion = yes |  |
| `harmonized_christian` | • stability_cost_modifier = -0.05<br>• religion = yes |  |
| `harmonization_classics_translated` | • idea_cost = -0.05<br>• yearly_harmony = -1<br>• religion = yes | #On the route to Harmonization: |
| `harmonization_classics_defended` | • stability_cost_modifier = 0.1<br>• yearly_harmony = 1 |  |
| `harmonization_converted_minister` | • global_institution_spread = 0.1<br>• tolerance_own = -2 |  |
| `harmonization_local_rites_refused` | • local_unrest = 2<br>• local_autonomy = -0.05 |  |
| `harmony_banned_book` | • global_unrest = 1 | #Harmony |
| `wokou_closed_ending` | • global_prov_trade_power_modifier = 0.2 | #Shinto Incidents |
| `wokou_no_effort_ending` | • trade_efficiency = 0.2 |  |
| `wokou_turned_to_navy` | • ship_durability = 0.2 |  |
| `wokou_pirate_stronghold_hostile` | • local_unrest = 8 |  |
| `wokou_pirate_stronghold_friendly` | • local_autonomy = 0.1<br>• ship_recruit_speed = -0.1 |  |
| `wokou_pirate_stronghold_indifferent` | • local_autonomy = 0.2 |  |
| `urbanization_social_mobility` | • technology_cost = -0.10 |  |
| `urbanization_middle_road` | • development_cost = -0.10 |  |
| `urbanization_in_order` | • global_trade_goods_size_modifier = 0.15 |  |
| `movement_restrictions` | • global_tax_modifier = -0.1<br>• stability_cost_modifier = -0.1 |  |
| `urban_growing_pains` | • local_tax_modifier = -0.75<br>• local_unrest = 3 |  |
| `enraged_ikko_ikki` | • local_unrest = 8 |  |
| `ikkos_crushed` | • global_unrest = -2<br>• global_autonomy = -0.05 |  |
| `ikkos_empowered` | • global_manpower_modifier = 0.15 |  |
| `support_of_ikkos` | • land_morale = 0.05 |  |
| `shinto_support_for_court` | • legitimacy = 1 |  |
| `shinto_self_made_men` | • advisor_cost = -0.1 |  |
| `shinto_traditions_supported` | • tolerance_own = 1 |  |
| `shinto_rational_administration` | • global_autonomy = -0.05<br>• global_unrest = 1 |  |
| `supported_loyal_retainers` | • global_unrest = -1 |  |
| `neo_confucian_administration` | • global_autonomy = -0.1 |  |
| `neo_confucianism_middle_road` | • technology_cost = -0.05 |  |
| `traditionalist_administration` | • legitimacy = 1<br>• prestige = 1 |  |
| `incident_end_open_ports` | • global_institution_spread = 0.1<br>• idea_cost = -0.05 |  |
| `incident_end_trade_with_west` | • trade_efficiency = 0.15 |  |
| `incident_end_dejima` | • trade_efficiency = 0.1<br>• tolerance_own = 2 |  |
| `nanban_port` | • province_trade_power_value = 10<br>• trade_goods_size = 0.3 |  |
| `nanban_trade_restrictions` | • global_own_trade_power = 0.05 |  |
| `nanban_production_investments` | • global_trade_goods_size_modifier = 0.05<br>• dip_tech_cost_modifier = -0.1 |  |
| `nanban_dependent_on_imports` | • trade_efficiency = -0.05 |  |
| `rangaku_incident_modifier` | • global_institution_spread = 0.1<br>• tolerance_own = -2<br>• global_spy_defence = -0.25 |  |
| `shinto_religious_tensions` | • tolerance_own = -1<br>• trade_efficiency = 0.1 |  |
| `shinto_harsh_initial_stance_on_christianity` | • tolerance_own = 1 |  |
| `in_defence_of_shintoism` | • tolerance_own = 1<br>• land_morale = 0.1 |  |
| `perfecting_the_musket` | • fire_damage = 0.1 |  |
| `guns_commonplace` | • infantry_power = 0.1 |  |
| `traditional_warfare` | • land_morale = 0.15 |  |
| `firearm_restrictions` | • global_manpower_modifier = -0.15<br>• land_morale = 0.1 |  |
| `christian_ruler` | • tolerance_own = -1<br>• global_institution_spread = 0.05<br>• trade_efficiency = 0.1 |  |
| `shinto_local_christian_mission` | • local_unrest = 3<br>• local_development_cost = -0.15 |  |
| `shinto_strenghtened_local_traders` | • trade_efficiency = 0.1 |  |
| `shinto_converted_to_christianity` | • global_missionary_strength = 0.03 |  |
| `shinto_converted_to_mahayana` | • global_missionary_strength = 0.03 |  |
| `shinto_kirishitan_realm` | • advisor_cost = -0.25 |  |
| `significant_christian_presence` | • idea_cost = -0.1 |  |
| `christianity_defeated` | • tolerance_own = 3 |  |
| `sashidashi_modifier` | • global_autonomy = -0.1<br>• global_tax_modifier = -0.15 |  |
| `cadastral_survey_modifier` | • global_autonomy = -0.05<br>• global_tax_modifier = -0.15 |  |
| `adherence_to_shogunate` | • legitimacy = 1<br>• diplomatic_reputation = 1 |  |
| `growing_power_of_the_shogunate` | • diplomatic_reputation = 2 |  |
| `rise_of_the_daimyo` | • legitimacy = 1<br>• global_autonomy = -0.1 |  |
| `famous_icon` | • local_unrest = -4<br>• local_development_cost = -0.05 | # Third Rome Events |
| `stroganov_deal_provinces` | • trade_goods_size = -0.5<br>• local_manpower_modifier = -1.0<br>• local_tax_modifier = -1.0 |  |
| `siberian_investors` | • province_trade_power_value = 5<br>• local_autonomy = 0.1<br>• local_tax_modifier = -0.1 |  |
| `siberian_local_problems` | • trade_goods_size = -0.5<br>• local_unrest = 6 |  |
| `russian_famine` | • trade_goods_size_modifier = -0.15 |  |
| `tr_kremlin_improvements` | • local_defensiveness = 0.25<br>• local_development_cost = -0.1 |  |
| `restricted_movement` | • local_unrest = 6<br>• local_development_cost = 0.1 |  |
| `serfs_moving_away` | • trade_goods_size_modifier = -0.25<br>• local_manpower_modifier = -0.25 |  |
| `confiscated_appanage` | • local_development_cost = -0.1<br>• local_tax_modifier = 0.25 |  |
| `tatar_feudatories` | • cavalry_cost = -0.1<br>• cavalry_power = 0.05 |  |
| `tatar_feudatory_province` | • local_missionary_strength = -1<br>• local_autonomy = 0.1 |  |
| `tatar_raided_province_modifier` | • local_tax_modifier = -0.15 |  |
| `tolerated_tatar_communities` | • local_unrest = -5<br>• local_missionary_strength = -0.1<br>• local_culture_conversion_cost = 0.5 |  |
| `settling_russians_in_steppe` | • local_missionary_strength = 0.03<br>• local_culture_conversion_cost = -0.25<br>• local_unrest = 4 |  |
| `cossack_province` | • local_tax_modifier = -0.25<br>• local_development_cost = -0.1<br>• local_culture_conversion_cost = -0.1 |  |
| `peasants_fleeing_military_service_or_taxes` | • local_state_maintenance_modifier = -0.25<br>• local_manpower_modifier = -0.1<br>• local_tax_modifier = -0.1 |  |
| `restrictions_on_social_mobility` | • local_state_maintenance_modifier = 0.75<br>• local_manpower_modifier = 0.15<br>• local_tax_modifier = 0.15 |  |
| `fugitive_christian_converts` | • local_unrest = 4<br>• local_culture_conversion_cost = -0.25 |  |
| `corrupt_governor_modifier` | • local_autonomy = 0.1<br>• local_unrest = -2 |  |
| `streltsy_concessions` | • land_maintenance_modifier = 0.1 |  |
| `streltsy_angered` | • global_unrest = 2 |  |
| `streltsy_revolted` | • global_unrest = -1 |  |
| `streltsy_inspection` | • land_morale = 0.05<br>• global_tax_modifier = -0.1 |  |
| `streltsy_garrison` | • defensiveness = 0.1<br>• garrison_size = 0.1 |  |
| `saints_enforced` | • local_culture_conversion_cost = -0.25<br>• local_unrest = 6 |  |
| `orthodox_cathedral` | • local_unrest = -3<br>• local_state_maintenance_modifier = 0.1 |  |
| `rooting_out_heresy` | • local_unrest = 4<br>• local_state_maintenance_modifier = 0.25 |  |
| `took_land_from_monastics` | • local_unrest = 2<br>• local_development_cost = 0.2 |  |
| `enemies_sacked_city` | • global_unrest = -2 | #Professionalism Events |
| `soldiers_stimulating_local_economy` | • local_production_efficiency = 0.1<br>• local_tax_modifier = 0.1 |  |
| `integration_of_local_militias` | • defensiveness = 0.25<br>• manpower_recovery_speed = -0.2 |  |
| `thriving_weapons_industry` | • local_development_cost = -0.15<br>• trade_goods_size_modifier = 0.35 |  |
| `regimental_town` | • local_manpower_modifier = 0.25<br>• local_development_cost = -0.15 |  |
| `wargames` | • yearly_army_professionalism = 0.01<br>• land_maintenance_modifier = 0.1 |  |
| `cheated_rolls` | • local_manpower_modifier = -0.5 |  |
| `reassessement_provinces` | • local_unrest = 8<br>• local_manpower_modifier = -0.25 |  |
| `gunpowder_core` | • drill_gain_modifier = 0.4<br>• land_maintenance_modifier = 0.15 |  |
| `standardized_uniforms_modifier` | • drill_gain_modifier = 0.4<br>• land_maintenance_modifier = 0.1 |  |
| `wahabism_modifier` | • religion = yes<br>• land_morale = 0.15<br>• missionaries = 1<br>• tolerance_heathen = -2<br>• tolerance_heretic = -3 | #Muslim Schools |
| `talented_qadi` | • local_state_maintenance_modifier = -0.25<br>• local_unrest = -2<br>• local_build_cost = -0.15 |  |
| `ghazis_from_abroad` | • manpower_recovery_speed = 0.15 |  |
| `sufi_shrine` | • local_unrest = -2<br>• tax_income = 2<br>• local_autonomy = 0.1 |  |
| `sought_sufi_sheikh` | • tolerance_own = 1<br>• tolerance_heretic = 1 |  |
| `ruler_not_favoring_sufis` | • legitimacy = 1<br>• adm_tech_cost_modifier = -0.1 |  |
| `alevi_modifier` | • local_unrest = 6<br>• local_missionary_strength = 0.03<br>• local_autonomy = 0.03 |  |
| `new_madrassah` | • local_development_cost = -0.1<br>• local_missionary_strength = 0.01<br>• local_tax_modifier = 0.15 |  |
| `foreign_shiite_settlers` | • local_missionary_strength = 0.02<br>• trade_goods_size_modifier = 0.15<br>• local_unrest = 2 |  |
| `foreign_shiite_urbanites` | • local_development_cost = -0.1<br>• trade_goods_size_modifier = 0.15<br>• local_unrest = 2 |  |
| `local_sufi` | • local_missionary_strength = 0.03<br>• local_autonomy = 0.1 |  |
| `local_sufi_chased_away` | • local_missionary_strength = -0.05<br>• local_autonomy = -0.1 |  |
| `courtly_disorder` | • trade_goods_size_modifier = -0.25<br>• local_autonomy = 0.05 |  |
| `ruler_overriding_ulema` | • local_state_maintenance_modifier = 0.5<br>• local_unrest = 2 |  |
| `upset_lodges` | • local_unrest = 4<br>• local_missionary_strength = 0.01 |  |
| `agreed_with_mufti` | • local_tax_modifier = -0.25<br>• local_manpower_modifier = -0.25 |  |
| `disagreed_with_mufti` | • local_unrest = 5 |  |
| `waqfs_donated` | • local_tax_modifier = -0.6<br>• local_development_cost = -0.15 |  |
| `urban_decay` | • local_development_cost = 0.5 |  |
| `upkeep_of_holy_cities` | • global_tax_modifier = -0.2 |  |
| `expanded_madrasah` | • local_development_cost = -0.15<br>• local_tax_modifier = -0.75<br>• trade_goods_size_modifier = -0.5 |  |
| `hampered_expansion_of_madrasah` | • local_development_cost = 0.15 |  |
| `corrupt_sadrs` | • yearly_corruption = 0.01<br>• global_tax_modifier = -0.1 |  |
| `ulema_displeased` | • tolerance_own = -1 |  |
| `religious_heterodoxy` | • local_tax_modifier = -0.75<br>• local_unrest = -2 |  |
| `imposed_religious_orthodoxy` | • local_unrest = -2 |  |
| `bad_loyal_mufti_modifier` | • religion = yes<br>• global_tax_modifier = 0.05 | #Sheik ul Islams: |
| `ok_loyal_mufti_modifier` | • religion = yes<br>• global_tax_modifier = 0.1 |  |
| `good_loyal_mufti_modifier` | • religion = yes<br>• global_tax_modifier = 0.1<br>• global_autonomy = -0.05 |  |
| `bad_pious_mufti_modifier` | • religion = yes<br>• tolerance_own = 0.5 |  |
| `ok_pious_mufti_modifier` | • religion = yes<br>• tolerance_own = 1 |  |
| `good_pious_mufti_modifier` | • religion = yes<br>• tolerance_own = 1<br>• yearly_corruption = -0.05 |  |
| `bad_sufi_modifier` | • religion = yes<br>• legitimacy = 0.5 |  |
| `ok_sufi_modifier` | • religion = yes<br>• legitimacy = 1 |  |
| `good_sufi_modifier` | • religion = yes<br>• legitimacy = 1<br>• global_missionary_strength = 0.02 |  |
| `foreign_merchant_community` | • trade_goods_size_modifier = 0.25<br>• local_development_cost = -0.1 | #Trade Policy Events |
| `foreign_merchants_discriminated` | • province_trade_power_value = 5<br>• province_trade_power_modifier = 0.1 |  |
| `local_goods_in_demand` | • trade_goods_size = 1.0<br>• province_trade_power_value = 5 |  |
| `outsiders_cleared_our_merchants` | • trade_goods_size = 1.0<br>• local_autonomy = -0.05 |  |
| `local_merchants_outcompeted` | • trade_goods_size_modifier = 0.25<br>• local_unrest = 2<br>• province_trade_power_modifier = -0.25 |  |
| `local_protectionism` | • trade_goods_size_modifier = -0.25<br>• local_unrest = -2<br>• province_trade_power_modifier = 0.25 |  |
| `regulated_economic_growth` | • trade_goods_size_modifier = 0.15<br>• trade_value_modifier = 0.15 |  |
| `unregulated_economic_growth` | • local_unrest = 4<br>• trade_goods_size_modifier = 0.15<br>• trade_goods_size = 0.25<br>• trade_value_modifier = 0.15 |  |
| `lack_of_demand_for_local_goods` | • trade_goods_size = -0.25 |  |
| `traditional_values_supported` | • local_unrest = -6<br>• local_tax_modifier = 0.15 |  |
| `influx_of_foreign_ideas` | • local_institution_spread = 0.25<br>• local_development_cost = -0.15<br>• local_unrest = 8 |  |
| `trading_settlement` | • local_missionary_strength = 0.03<br>• local_development_cost = -0.15 |  |
| `muslim_traders_controlled` | • local_missionary_strength = -0.01<br>• local_tax_modifier = 0.25<br>• local_development_cost = 0.15 |  |
| `islamic_missionaries` | • local_autonomy = 0.1<br>• local_missionary_strength = 0.03 |  |
| `muslim_sailor_community` | • local_missionary_strength = 0.02<br>• local_sailors_modifier = 0.5 |  |
| `mosque_of_x` | • local_missionary_strength = 0.03<br>• local_autonomy = 0.1 | #Applied in other provinces |
| `religious_community_isolated` | • local_missionary_strength = 0.05 | #Applied in the origin province |
| `islamic_titles` | • advisor_cost = -0.15<br>• tolerance_own = -2<br>• religion = yes |  |
| `defended_traditional_kingship` | • tolerance_own = 2<br>• tolerance_heathen = -1<br>• legitimacy = 1<br>• religion = yes |  |
| `chiefs_with_pretensions` | • local_missionary_strength = -0.03<br>• local_autonomy = 0.2<br>• local_unrest = 6 |  |
| `rejection_of_syncretism` | • global_missionary_strength = 0.01<br>• tolerance_own = 1<br>• religion = yes |  |
| `unruly_tribes` | • local_unrest = 6 | #Tribal Federation Events |
| `urbanites_chastised` | • local_tax_modifier = 0.15<br>• local_development_cost = 0.1<br>• trade_goods_size = -0.15 |  |
| `city_protected` | • local_defensiveness = 0.25<br>• local_development_cost = -0.1<br>• trade_goods_size = 0.15 |  |
| `religious_fervor_among_tribesmen` | • land_morale = 0.1 |  |
| `religious_propaganda` | • local_unrest = 6 |  |
| `divided_loyalties` | • local_manpower_modifier = -0.5<br>• local_tax_modifier = -0.5 |  |
| `favored_clan` | • local_tax_modifier = -0.25<br>• local_state_maintenance_modifier = 0.1 |  |
| `disfavored_clan` | • local_unrest = 6 |  |
| `strong_local_clan` | • local_manpower_modifier = 0.25<br>• local_unrest = -4 |  |
| `strong_national_clan` | • local_tax_modifier = 0.15<br>• local_development_cost = -0.1<br>• local_unrest = 4 |  |
| `unsafe_roads_hurting_demand` | • trade_value_modifier = -0.25 |  |
| `rooting_out_raiders` | • local_unrest = 8 |  |
| `caravans_protected_by_raiders` | • local_unrest = -4<br>• local_tax_modifier = -0.25 |  |
| `pasha_removed_modifier` | • local_unrest = 5 |  |
| `crushed_non_mamluk_rebels` | • global_unrest = -1 | #Mamluk GOvernment |
| `placated_non_mamluk_rebels` | • global_manpower_modifier = 0.05 |  |
| `tarh` | • trade_goods_size = -0.25 |  |
| `unprofitable_monopolies` | • trade_value_modifier = -0.5 |  |
| `factionalism` | • stability_cost_modifier = 0.15<br>• legitimacy = 0.5 |  |
| `ruler_supporting_faction` | • global_manpower_modifier = 0.15<br>• legitimacy = -0.5 |  |
| `cairo_markets` | • local_tax_modifier = -0.5<br>• trade_goods_size = 0.25<br>• trade_value_modifier = 0.1 |  |
| `cairo_slums` | • development_cost = -0.15<br>• local_tax_modifier = -0.15<br>• local_build_cost = 0.1 |  |
| `cairo_al_ahzar` | • monthly_piety = 0.002<br>• technology_cost = -0.05<br>• local_tax_modifier = -0.5<br>• local_production_efficiency = -0.5 |  |
| `cairo_defences` | • local_defensiveness = 0.25<br>• local_build_cost = -0.15 |  |
| `monuments_of_cairo` | • legitimacy = 0.5<br>• local_development_cost = 0.15 |  |
| `bedouin_amir_al_hajj` | • global_manpower_modifier = 0.1<br>• prestige = -0.5 |  |
| `warrior_amir_al_hajj` | • prestige = 0.5 |  |
| `diplomat_amir_al_hajj` | • trade_efficiency = 0.05 |  |
| `mamluk_amir_al_hajj` | • global_manpower_modifier = 0.1 |  |
| `awlad_al_nas_commander` | • local_defensiveness = 0.15<br>• local_manpower_modifier = 0.25 |  |
| `mamluk_commander` | • local_unrest = -4<br>• local_defensiveness = 0.15 |  |
| `trusting_old_guard` | • legitimacy = -1.5<br>• state_maintenance_modifier = -0.1 |  |
| `loyal_mamluks_in_high_positions` | • legitimacy = 1.5<br>• state_maintenance_modifier = 0.1 |  |
| `purification_of_tax_laws` | • global_tax_modifier = -0.15<br>• global_unrest = -1 |  |
| `furusiyya` | • cavalry_power = 0.1<br>• cavalry_cost = 0.1 |  |
| `heir_is_our_heir` | • local_unrest = -3 | #Agent Culture/Religion Events |
| `foreigner_on_throne` | • local_unrest = 2 |  |
| `support_for_ruler` | • local_unrest = -2 |  |
| `heretic_on_throne` | • local_unrest = 3<br>• local_missionary_strength = -0.05 |  |
| `heathen_on_throne` | • local_unrest = 5<br>• local_missionary_strength = -0.05 |  |
| `support_for_heretic_ruler` | • local_unrest = -3<br>• local_missionary_strength = -0.05 |  |
| `support_for_heathen_ruler` | • local_unrest = -3<br>• local_missionary_strength = -0.05 |  |
| `alien_ruler` | • local_unrest = 5<br>• local_missionary_strength = -0.05 |  |
| `increased_tolerance_of_heretics` | • tolerance_heretic = 1<br>• global_heretic_missionary_strength = -0.02 |  |
| `supressing_personal_faith` | • legitimacy = 0.5<br>• religion = yes |  |
| `supressed_religious_minority` | • local_unrest = 3 |  |
| `heathen_ruler_religious_tensions` | • local_unrest = 4 |  |
| `learning_from_cultural_brethren` | • technology_cost = -0.05 |  |
| `support_for_advisor` | • local_unrest = -2<br>• local_production_efficiency = 0.1 |  |
| `influential_power_holder` | • state_maintenance_modifier = -0.1<br>• local_manpower_modifier = 0.1<br>• local_tax_modifier = 0.1<br>• local_development_cost = -0.1 |  |
| `social_unrest_mysticism` | • local_unrest = 6 |  |
| `loss_of_legal_competence` | • advisor_cost = 0.1 |  |
| `fraternities_strengthened` | • trade_goods_size_modifier = 0.25<br>• local_autonomy = 0.03 |  |
| `coffee_house_turmoil` | • local_unrest = 6 |  |
| `sufi_orders_in_check` | • local_autonomy = -0.05 |  |
| `sufi_order_integration` | • local_unrest = -4 |  |
| `introduction_of_newcommen_engine` | • local_development_cost = -0.1<br>• local_build_cost = -0.1<br>• local_production_efficiency = 0.1 | #Industrialization |
| `introduction_of_coke_blast_furnaces` | • local_development_cost = -0.1<br>• local_build_cost = -0.1<br>• local_production_efficiency = 0.1 |  |
| `introduction_of_rotherham_plough` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1<br>• trade_goods_size_modifier = 0.15 |  |
| `introduction_of_watt_engine` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1<br>• trade_goods_size_modifier = 0.15 |  |
| `introduction_of_flying_shuttle` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1<br>• trade_goods_size_modifier = 0.1<br>• local_unrest = 4 |  |
| `introduction_of_spinning_jenny` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.1<br>• trade_goods_size_modifier = 0.1<br>• local_unrest = 4 |  |
| `canals_and_turnpikes` | • local_development_cost = -0.1<br>• local_friendly_movement_speed = 0.1 |  |
| `agricultural_revolution` | • local_production_efficiency = 0.1<br>• trade_goods_size_modifier = 0.1 |  |
| `economic_urbanization_modifier` | • local_build_cost = -0.15<br>• local_tax_modifier = 0.1 |  |
| `industrial_urbanization_modifier` | • local_build_cost = -0.15<br>• local_development_cost = -0.1<br>• local_unrest = 4 |  |
| `metalworks_modifier` | • trade_goods_size_modifier = 0.15<br>• trade_goods_size = 0.5 |  |
| `textile_mills_modifier` | • trade_goods_size_modifier = 0.15<br>• trade_goods_size = 0.5 |  |
| `shipyards_of_x_modifier` | • trade_goods_size_modifier = 0.15<br>• local_ship_cost = -0.15<br>• local_ship_repair = 0.15 |  |
| `gave_in_to_luddite_protests` | • trade_goods_size_modifier = -0.25<br>• local_unrest = -4 |  |
| `impoverished_artisans` | • local_unrest = 4<br>• local_tax_modifier = -0.25<br>• trade_goods_size_modifier = -0.15 |  |
| `fire_compensation` | • local_unrest = -2<br>• local_tax_modifier = -0.25<br>• trade_goods_size_modifier = -0.2 |  |
| `critical_press` | • global_unrest = 2 | #Innovativeness |
| `new_royal_society` | • global_tax_modifier = -0.1<br>• prestige = 0.5 |  |
| `public_schools` | • local_unrest = 4<br>• local_development_cost = -0.05 |  |
| `unpopular_dissections` | • local_unrest = 5 |  |
| `dissenting_academies` | • global_heretic_missionary_strength = -0.03<br>• religious_unity = -0.1 |  |
| `religion_mocked` | • tolerance_own = -1 |  |
| `blasphemous_scientist_punished` | • tolerance_own = 1 |  |
| `coffee_houses` | • global_unrest = 2 |  |
| `coffee_houses_banned` | • global_unrest = -1 |  |
| `cabinet_of_curiosities` | • prestige = 1 |  |
| `new_colony` | • trade_efficiency = 0.1<br>• prestige = 1 | #Mission: |
| `trading_post_modifier` | • province_trade_power_modifier = 0.2<br>• province_trade_power_value = 1<br>• trade_value = 0.5<br>• picture = "province_trade_power_value" |  |
| `rise_of_the_ayyubids` | • years_of_nationalism = -5<br>• prestige = 1 |  |
| `political_recusancy` | • spy_offence = 0.2 | # Anglican Church event modifiers |
| `commons_decide_doctrine` | • prestige = -1 |  |
| `prayer_book_rebels_appeased` | • local_missionary_strength = -0.05 |  |
| `prayers_to_saints_banned` | • local_missionary_strength = 0.02 |  |
| `prayers_to_saints_allowed` | • local_unrest = -5 |  |
| `feast_days_abolished` | • global_unrest = 3 |  |
| `anglican_feast_days` | • church_power_modifier = -0.5 |  |
| `puritan_colonists` | • global_colonial_growth = 10 |  |
| `puritan_settlement` | • local_missionary_strength = -1<br>• local_colonial_growth = 20 |  |
| `priest_hunters` | • global_spy_defence = 0.25 |  |
| `anglican_evangelism` | • diplomatic_reputation = -3 |  |
| `ignore_marprelate` | • global_missionary_strength = -0.01 |  |
| `respond_marprelate` | • prestige = -0.5 |  |
| `imprison_marprelate` | • global_unrest = 1 |  |
| `fancy_vestments` | • prestige = 1 |  |
| `anglican_iconoclasm` | • local_unrest = 10 |  |
| `nonconformist_anglican_monarch` | • church_power_modifier = -1<br>• tolerance_own = -2 |  |
| `angry_nonconformists` | • tolerance_heretic = -2 |  |
| `look_up_purbias` | • is_rajput_modifier = yes<br>• fire_damage = 0.1 | # Indian Estates |
| `look_up_purbias_upgraded` | • is_rajput_modifier = yes<br>• discipline = 0.05<br>• fire_damage = 0.1 |  |
| `jain_temples_built` | • local_development_cost = -0.1 |  |
| `marathi_poet_saint` | • local_unrest = -3 |  |
| `marathi_poet_saint_suppressed` | • local_unrest = 8 |  |
| `bargi_giri` | • cavalry_power = 0.15<br>• movement_speed = 0.15 |  |
| `marathi_expensive_horses` | • cavalry_cost = 0.25 |  |
| `maratha_stopped_militarizing` | • local_manpower_modifier = -0.33<br>• local_unrest = 5 |  |
| `muslim_brahmin_legitimacy` | • religious_unity = 0.2<br>• tolerance_heathen = 1 |  |
| `popular_palkhis` | • local_unrest = -3<br>• local_monthly_devastation = -0.03<br>• local_development_cost = -0.05 |  |
| `organized_palkhis` | • tolerance_own = 1 |  |
| `organized_palkhis_nonhindu` | • tolerance_heathen = 1<br>• tolerance_heretic = 1 |  |
| `brahmin_peshwa` | • religion = yes<br>• global_missionary_strength = 0.01<br>• stability_cost_modifier = -0.05<br>• tolerance_own = 1<br>• tolerance_heretic = -1<br>• tolerance_heathen = -1 |  |
| `brahmin_peshwa_nonhindu` | • religion = yes<br>• religious_unity = 0.2<br>• stability_cost_modifier = -0.05<br>• tolerance_own = -1<br>• tolerance_heathen = 1 |  |
| `brahmins_alienating_merchants` | • province_trade_power_modifier = -0.33<br>• local_development_cost = 0.1 |  |
| `brahmins_stopped_alienating_merchants` | • province_trade_power_modifier = 0.33<br>• local_development_cost = -0.1 |  |
| `brahmin_orthodoxy_enforced` | • local_unrest = 5<br>• local_autonomy = -0.05 |  |
| `nonbrahmin_movements` | • local_unrest = -5<br>• local_autonomy = 0.05 |  |
| `brahmin_fort` | • local_defensiveness = -0.2<br>• local_unrest = -3 |  |
| `nobles_retain_fort` | • local_defensiveness = 0.2<br>• local_unrest = 3 |  |
| `social_banditry_modiifer` | • province_trade_power_modifier = -0.33 |  |
| `addressing_social_banditry` | • local_autonomy = 0.5<br>• local_tax_modifier = -0.33<br>• local_production_efficiency = -0.33 |  |
| `vaisya_manufactories` | • local_production_efficiency = 0.25<br>• local_development_cost = -0.15 |  |
| `vaisya_gem_production` | • local_production_efficiency = 0.2 |  |
| `vaisya_spices_trade` | • province_trade_power_modifier = 0.2 |  |
| `vaisya_silk_goods` | • trade_goods_size_modifier = 0.2 |  |
| `vaisya_caste_system_enforced` | • stability_cost_modifier = -0.1 |  |
| `drylands_frontier_development` | • local_development_cost = -0.2<br>• local_tax_modifier = -0.15 |  |
| `drylands_stagnation` | • local_tax_modifier = -0.2<br>• local_production_efficiency = -0.2<br>• local_manpower_modifier = -0.2<br>• province_trade_power_modifier = -0.2 |  |
| `jain_resistance` | • interest = 2<br>• yearly_corruption = 0.02 |  |
| `passive_resistance` | • local_tax_modifier = -0.33<br>• local_production_efficiency = -0.33<br>• province_trade_power_modifier = -0.33 |  |
| `preferred_jain_bankers` | • interest = -0.5 |  |
| `preferred_brahmin_bankers` | • stability_cost_modifier = -0.1 |  |
| `jain_administration` | • interest = -0.5<br>• yearly_corruption = -0.02 |  |
| `paryushana` | • local_unrest = -3<br>• local_state_maintenance_modifier = -0.2 |  |
| `suppressed_jain_festivals` | • local_unrest = 3 |  |
| `vaisya_merchant_debt` | • production_efficiency = -0.1 |  |
| `jain_debt_forgiven` | • interest = 1 |  |
| `jain_theological_debates` | • tolerance_heathen = 1 |  |
| `jains_denounced_as_khafirs` | • tolerance_own = 1 |  |
| `jain_religious_concessions` | • tolerance_own = -1<br>• tolerance_heathen = -1 |  |
| `jain_peshwa` | • land_maintenance_modifier = -0.1<br>• global_tax_modifier = 0.1<br>• development_cost = -0.05 |  |
| `rajput_marriage_alliances` | • diplomatic_upkeep = -1 |  |
| `rajput_scion_province_modifier` | • local_development_cost = -0.15 |  |
| `rajput_dharma` | • is_rajput_modifier = yes<br>• reinforce_cost_modifier = -0.25<br>• land_morale = 0.05 |  |
| `rajput_connections` | • diplomatic_reputation = 1 |  |
| `rajput_claims_modifier` | • fabricate_claims_cost = -0.25 |  |
| `rajputs_curtailed_modifier` | • is_rajput_modifier = yes<br>• land_morale = -0.1 |  |
| `maratha_benign_neglect` | • local_manpower_modifier = 0.25 |  |
| `sepoys_modifier` | • local_regiment_cost = -0.2<br>• regiment_recruit_speed = -0.25 | # Investment events |
| `fair_land_negotiations` | • diplomatic_reputation = 1 |  |
| `opium_modifier` | • trade_goods_size_modifier = 0.5<br>• province_trade_power_modifier = 0.25 |  |
| `trade_company_rule` | • trade_efficiency = 0.15 |  |
| `restricted_company_missionaries` | • tolerance_heathen = 1 |  |
| `approprioated_currency` | • inflation_reduction = 0.02 |  |
| `company_and_personal_interests` | • province_trade_power_modifier = 0.25<br>• local_production_efficiency = 0.15<br>• local_unrest = -3 |  |
| `honorable_company` | • yearly_corruption = -0.05 |  |
| `company_missionary_activity` | • local_unrest = 10 |  |
| `company_mint` | • trade_value_modifier = 0.25 |  |
| `developing_company_settlement` | • local_build_cost = -0.33 |  |
| `monopoly_enforced` | • province_trade_power_modifier = 0.25 |  |
| `rogue_traders_prosecuted` | • global_ship_trade_power = 0.2 |  |
| `province_rogue_traders_prosecuted` | • trade_value_modifier = 0.25 |  |
| `company_interference` | • spy_offence = 0.2 |  |
| `failed_monsoon` | • local_tax_modifier = -0.2<br>• local_monthly_devastation = 0.15 | # Monsoon |
| `good_monsoon_modifier` | • local_tax_modifier = 0.2 |  |
| `company_drought` | • local_tax_modifier = -0.2<br>• trade_goods_size_modifier = -0.2<br>• local_development_cost = 0.25 |  |
| `plum_rains` | • local_production_efficiency = 0.2 |  |
| `revoked_estate_modifier` | • local_unrest = 5 |  |
| `pru_confederation_curtailed_modifier` | • global_unrest = -1 |  |
| `mayan_dinosaur_cavalry` | • cavalry_power = 0.5 |  |
| `mayan_ufo_support` | • fire_damage = 0.33 |  |
| `swiss_guard_last_stand` | • discipline = 0.1 |  |
| `expelled_minority` | • local_missionary_strength = -1<br>• local_culture_conversion_cost = 1 |  |
| `redmans_burden` | • local_missionary_strength = 0.03<br>• local_development_cost = -0.1 | # High American missions |
| `tutorial_modifier` | • colonists = 1<br>• global_missionary_strength = 0.90<br>• core_creation = -0.90<br>• naval_attrition = -0.90<br>• global_ship_recruit_speed = -0.9<br>• global_unrest = -15<br>• global_regiment_recruit_speed = -0.5<br>• naval_morale = 5<br>• land_morale = 1<br>• discipline = 0.15<br>• ship_durability = 5<br>• heavy_ship_power = 2<br>• land_attrition = -1 | # Tutorial only |
| `tutorial_negative_modifier` | • defensiveness = -0.90 |  |
| `hints_timer` |  |  |
| `rb_eng_passage_spheres` | • global_institution_spread = 0.15 | ## RB Oxbridge events |
| `rb_eng_theory_warfare` | • army_tradition = 0.5 |  |
| `rb_eng_philosophy_royalty` | • legitimacy = 0.5 |  |
| `rb_eng_divine_common` | • global_unrest = -1 |  |
| `rb_eng_national_economy` | • global_tax_modifier = 0.0 |  |
| `delicious_tortoises` | • trade_value_modifier = 1 | ## Tortoise Easter Egg Modifie |
| `thorough_careening` | • ship_durability = 0.1 | # Pirate modifiers |
| `relaxed_careening` | • naval_morale = 0.05<br>• ship_durability = -0.05 |  |
| `smugglers_struggling` | • trade_efficiency = -0.05 |  |
| `blacklisted_crew` | • stability_cost_modifier = 0.1 |  |
| `sublimis_deus` | • establish_order_cost = -0.2 | # Misc for GC |
| `sublimis_deus_not_enforced` | • global_trade_goods_size_modifier = 0.05 |  |
| `merino_wool` | • local_production_efficiency = 0.2<br>• local_development_cost = 0.1 |  |
| `mesta_privileged_revoked` | • local_development_cost = -0.2 |  |
| `mor_looks_outward` | • diplomatic_annexation_cost = -0.2 |  |
| `mor_looks_inward` | • local_development_cost = -0.2 |  |
| `oe_jesuit_unrest` | • local_unrest = 3 |  |
| `mufti_event_timer` |  |  |
| `taqiyya_event_timer` |  |  |
| `muslim_playing_court_event_timer` |  |  |
| `converted_natives_colony_timer` |  |  |
| `had_pretty_colonial_borders_timer` |  |  |
| `repaired_great_wall` | • local_defensiveness = 0.15 |  |
| `oir_captured_mng_emperor` | • siege_ability = 0.25<br>• land_morale = 0.2 |  |
| `mng_militry_incompetence` | • land_morale = -0.1<br>• discipline = -0.05 |  |
| `warriors_do_not_read_books` | • adm_tech_cost_modifier = 0.1<br>• dip_tech_cost_modifier = 0.1 |  |
| `new_mandate_holder` | • imperial_mandate = 0.05 | #EoC Rebalance |

## 任务修正列表

脚本代码位于：/Europa Universalis IV/common/event_modifiers/01_mission_modifiers.txt。

| 代码 | 修正作用 | 说明 |
| --- | --- | --- |
| `thriving_arms_industry` | • land_morale = 0.05<br>• land_maintenance_modifier = -0.05 | #Generic Military Mission Rewards: |
| `growth_of_capital` | • local_development_cost = -0.1<br>• local_build_cost = -0.1 |  |
| `expansionist_country` | • harsh_treatment_cost = -0.33<br>• state_maintenance_modifier = -0.25 |  |
| `army_enthusiasm` | • manpower_recovery_speed = 0.1<br>• army_tradition = 1 |  |
| `hegemonic_ambition` | • global_autonomy = -0.05 |  |
| `influential_diplomacy` | • diplomatic_reputation = 1 | #Generic Diplomatic Mission Rewards: |
| `obedient_subjects` | • diplomatic_annexation_cost = -0.15 |  |
| `naval_enthusiasm_mission` | • naval_morale = 0.1<br>• navy_tradition = 1<br>• global_sailors_modifier = 0.20 |  |
| `dominant_trade_hub` | • province_trade_power_value = 10<br>• local_development_cost = -0.05<br>• picture = "province_trade_power_value" |  |
| `east_india_trade_rush` | • trade_efficiency = 0.3<br>• global_trade_power = 0.02 |  |
| `growing_economy` | • build_cost = -0.10<br>• build_time = -0.25 | #Generic Administrative Mission Rewards: |
| `building_spree` | • global_tax_income = 10 |  |
| `strong_treasury` | • inflation_reduction = 0.1 |  |
| `proto_industrialization` | • production_efficiency = 0.1 |  |
| `imperial_ambition` | • years_of_nationalism = -5 |  |
| `austria_reunited` | • legitimacy = 1<br>• diplomatic_reputation = 1 | #Austrian Missions: |
| `drove_back_the_turk` | • tolerance_own = 1<br>• tolerance_heretic = 1 |  |
| `succesful_bid_for_imperial_crown` | • prestige = 1<br>• diplomatic_reputation = 1 |  |
| `austrian_silesia` | • local_development_cost = -0.15 |  |
| `habsburg_bohemia` | • imperial_authority = 0.1<br>• legitimacy = 1 |  |
| `austrian_empire` | • diplomatic_reputation = 1<br>• global_unrest = -1 |  |
| `royal_hungary` | • global_manpower_modifier = 0.15 |  |
| `defeated_byzantine_empire` | • legitimacy = 1<br>• tolerance_own = 1 | #Ottoman Missions: |
| `ottoman_hungary` | • land_maintenance_modifier = -0.1 |  |
| `at_the_gates_of_europe` | • manpower_recovery_speed = 0.1<br>• prestige = 1 |  |
| `ottoman_naval_expansion` | • global_sailors_modifier = 0.20<br>• navy_tradition = 0.1 |  |
| `principality_of_transylvania` | • production_efficiency = 0.1 |  |
| `anatolia_eyalet` | • cavalry_cost = -0.1<br>• manpower_recovery_speed = 0.1 |  |
| `mediterranean_ambition` | • trade_efficiency = 0.15 |  |
| `indian_ocean_ambition` | • trade_efficiency = 0.1 |  |
| `tur_barbary_pirates` | • global_ship_recruit_speed = -0.15<br>• naval_maintenance_modifier = -0.15<br>• naval_forcelimit_modifier = 0.1 |  |
| `conquest_of_the_levant` | • global_tax_modifier = 0.1<br>• trade_efficiency = 0.1 |  |
| `ottoman_naval_dominance` | • ship_durability = 0.05 |  |
| `russian_integration` | • diplomatic_reputation = 3 | # Russian missions |
| `ruthenian_integration` | • local_autonomy = -0.1 |  |
| `convert_the_steppes` | • local_missionary_strength = 0.02<br>• local_unrest = -2 |  |
| `baltic_ambition_new` | • trade_efficiency = 0.15<br>• global_sailors_modifier = 0.33 |  |
| `conquest_of_finland` | • land_morale = 0.1<br>• land_attrition = -0.2 |  |
| `russian_pacific_port` | • local_sailors_modifier = 1<br>• local_ship_cost = -0.1 |  |
| `siberian_fur_production` | • trade_goods_size_modifier = 0.2 |  |
| `controlling_the_steppes` | • tolerance_own = 2 |  |
| `integrating_mazovia` | • diplomatic_reputation = 2 | # Polish missions |
| `integration_of_lithuania` | • global_autonomy = -0.05 |  |
| `teutons_pacified` | • discipline = 0.05 |  |
| `silesia_conquered` | • manpower_recovery_speed = 0.2 |  |
| `theme_of_sicily` | • manpower_recovery_speed = 0.1<br>• naval_maintenance_modifier = -0.15 | #Byzantine |
| `roman_italy` | • global_unrest = -2<br>• ae_impact = -0.05 |  |
| `byzantium_resurgent` | • legitimacy = 1<br>• ae_impact = -0.05 |  |
| `growth_of_the_orthodox_church` | • global_missionary_strength = 0.01<br>• culture_conversion_cost = -0.15 |  |
| `healing_the_schism` | • tolerance_own = 2<br>• global_missionary_strength = 0.02 |  |
| `conversion_of_rome` | • legitimacy = 1<br>• global_heretic_missionary_strength = 0.1 |  |
| `byzantine_unification_of_italy` | • core_creation = -0.1 |  |
| `venetian_revenge` | • land_morale = 0.1<br>• manpower_recovery_speed = 0.1 |  |
| `balkan_empire` | • manpower_recovery_speed = 0.1<br>• land_maintenance_modifier = -0.1 |  |
| `byzantine_treasures_returned` | • local_development_cost = -0.1 |  |
| `chastening_of_venice` | • local_development_cost = 0.1<br>• local_autonomy = -0.05<br>• local_unrest = -4 |  |
| `per_tribal_warriors` | • manpower_recovery_speed = 0.1 | # Persian Missions |
| `per_pashtun_warriors` | • manpower_recovery_speed = 0.1<br>• infantry_power = 0.1 |  |
| `per_pearl_of_khorasan` | • local_state_maintenance_modifier = -0.25<br>• local_development_cost = -0.1 |  |
| `consolidated_sweden` | • legitimacy = 1 | # Swedish missions |
| `norway_subjugated_swe` | • manpower_recovery_speed = 0.1 |  |
| `swe_pommerania_conquered` | • land_morale = 0.1 |  |
| `denmark_norway_united` | • global_autonomy = -0.05 | # Danish missions |
| `united_scandinavia` | • legitimacy = 1 |  |
| `prussian_ambition` | • global_autonomy = -0.05 | # Prussian missions |
| `polish_partitions` | • diplomatic_reputation = 1<br>• trade_efficiency = 0.1 |  |
| `prussian_rhine` | • ae_impact = -0.15 |  |
| `por_makeshift_defenses` | • local_defensiveness = 0.25<br>• supply_limit_modifier = 0.25 | # Portuguese missions |
| `buffer_zone_commerce` | • province_trade_power_modifier = 0.25<br>• local_unrest = -2 |  |
| `the_unknown_frontier` | • colonist_placement_chance = 0.2 |  |
| `por_ivory_gains` | • trade_efficiency = 0.15<br>• naval_maintenance_modifier = -0.15 |  |
| `por_brazil_colonial` | • envoy_travel_time = -0.3<br>• global_ship_trade_power = 0.1<br>• naval_morale = 0.1 |  |
| `por_brazil_tariffs` | • global_tariffs = 0.25 |  |
| `por_spice_trade` | • trade_efficiency = 0.15<br>• trade_steering = 0.15 |  |
| `por_johor_dominance` | • global_trade_power = 0.15 |  |
| `por_erudite_explorers` | • province_trade_power_modifier = 0.25 |  |
| `black_sea_ambition` | • global_ship_cost = -0.33 | # Genoese missions |
| `eng_irish_revolts` | • trade_goods_size_modifier = 0.35 | # English missions |
| `eng_culture_mission` | • promote_culture_cost = -0.25<br>• same_culture_advisor_cost = -0.25 |  |
| `eng_french_recovery` | • manpower_recovery_speed = 0.2<br>• harsh_treatment_cost = -0.25 |  |
| `eng_caribbean_trade` | • global_tariffs = 0.25<br>• native_assimilation = 0.25 |  |
| `eng_chesapeake_dominance` | • global_trade_power = 0.1 |  |
| `eng_australian_colony` | • global_colonial_growth = 20<br>• trade_steering = 0.1 |  |
| `eng_channel_dominance` | • placed_merchant_power = 10<br>• global_ship_trade_power = 0.2 |  |
| `eng_rb_gibraltar_mod` | • naval_maintenance_modifier = -0.1<br>• galley_power = 0.15 |  |
| `eng_rb_faro_coast` | • naval_attrition = -0.25 |  |
| `eng_rb_thirteen_colonies_mod` | • reduced_liberty_desire = 10 |  |
| `eng_rb_roses_legit` | • legitimacy = 1<br>• ae_impact = -0.1 |  |
| `eng_rb_state_religion_mod` | • tolerance_own = 1<br>• global_heretic_missionary_strength = 0.01 |  |
| `eng_rb_colony_chance` | • colonist_placement_chance*= 0.05 |  |
| `eng_rb_established_shipping` | • trade_steering = 0.2<br>• global_foreign_trade_power = 0.15 |  |
| `eng_rb_promulgation` | • heir_chance = 0.3<br>• prestige = 0.5 |  |
| `eng_rb_angers_summer_court` | • supply_limit_modifier = 1<br>• regiment_recruit_speed = -0.5<br>• local_development_cost = -0.25<br>• local_state_maintenance_modifier = -0.15 |  |
| `eng_rb_hre_relations` | • diplomatic_upkeep = 1<br>• improve_relation_modifier = 0.25 |  |
| `eng_rb_liberty` | • liberty_desire_from_subject_development = -0.25 |  |
| `eng_rb_university_institution` | • global_institution_spread = 0.1 |  |
| `eng_rb_local_conv` | • local_unrest = -3<br>• local_core_creation = -0.25 |  |
| `eng_rb_trade_value_mod` | • trade_efficiency = 0.25<br>• global_trade_goods_size_modifier = 0.05 |  |
| `gbr_rb_indian_integration` | • global_manpower_modifier = 0.25<br>• tolerance_heathen = 2 |  |
| `eng_rb_coal_produced_mod` | • trade_goods_size_modifier = 0.15 |  |
| `gbr_inland_trade` | • local_unrest = -3<br>• province_trade_power_modifier = 0.15 |  |
| `college_of_justice` | • global_unrest = -2<br>• build_cost = -0.2 | # Scottish Missions |
| `sco_the_education_acts` | • technology_cost = -0.05<br>• idea_cost = -0.05 |  |
| `sco_reformation` | • tolerance_own = 2 |  |
| `bank_of_scotland` | • inflation_reduction = 0.1<br>• global_tax_modifier = 0.1 |  |
| `central_belt_coal` | • trade_goods_size_modifier = 0.25 |  |
| `rule_britannia` | • prestige = 1<br>• legitimacy = 1<br>• republican_tradition = 0.6<br>• devotion = 1<br>• global_ship_recruit_speed = -0.25<br>• global_ship_cost = -0.25<br>• naval_morale = 0.2<br>• heavy_ship_power = 0.1 |  |
| `conquest_of_ireland` | • land_morale = 0.1 |  |
| `north_sea_ambition` | • trade_efficiency = 0.15 |  |
| `the_darien_scheme` | • global_colonial_growth = 15<br>• colonist_placement_chance = 0.05 |  |
| `nova_scotia_modifier` | • global_tariffs = 0.15 |  |
| `cod_boom` | • trade_goods_size = 2.0 |  |
| `highlands_consolidated` | • local_manpower_modifier = 0.25 |  |
| `edinburgh_london_modifier` | • local_development_cost = -0.15<br>• local_build_cost = -0.15 |  |
| `spa_hispaniola_discovered` | • global_colonial_growth = 15 | # Spanish Missions (CAS, SPA) |
| `spa_rb_morale` | • land_morale = 0.05<br>• naval_morale = 0.05 |  |
| `spa_rb_culture_shift` | • local_culture_conversion_cost = -0.2 |  |
| `spa_rb_gold_rush` | • trade_goods_size_modifier = 0.5 |  |
| `spa_rb_christian_iberia` | • tolerance_own = 2 |  |
| `spa_rb_italian_ambition_mod` | • galley_power = 0.15<br>• naval_maintenance_modifier = -0.15 |  |
| `spa_rb_overseas_trade` | • global_tariffs = 0.25 |  |
| `ned_brazil_mod` | • global_tariffs = 0.1<br>• colonist_placement_chance = 0.03 | # Dutch Missions |
| `ned_ceylon_mod` | • trade_steering = 0.2<br>• ship_power_propagation = 0.2 |  |
| `ned_zeelandia_mod` | • local_defensiveness = 0.25<br>• province_trade_power_modifier = 0.5 |  |
| `ned_lowlands_victory` | • land_morale = 0.1<br>• recover_army_morale_speed = 0.15 |  |
| `trinity_college` | • technology_cost = -0.05<br>• idea_cost = -0.05 | # Irish Missions |
| `irish_new_world` | • global_colonial_growth = 15<br>• colonist_placement_chance = 0.05 |  |
| `high_king_of_ireland` | • prestige = 1<br>• legitimacy = 1 |  |
| `beyond_the_pale_modifier` | • army_tradition = 0.5 |  |
| `ire_recruiting_from_clans` | • local_manpower_modifier = 0.25 |  |
| `irish_potatoes` | • development_cost = -0.1<br>• production_efficiency = 0.1 |  |
| `fra_to_india` | • range = 0.2<br>• global_colonial_growth = 15 | # French missions |
| `french_callais` | • province_trade_power_modifier = 0.25 |  |
| `french_tariffs` | • global_tariffs = 0.2 |  |
| `fra_into_germany` | • ae_impact = -0.20 |  |
| `oma_buildforces_mod` | • land_morale = 0.05<br>• recover_army_morale_speed = 0.1 | # Omani missions |
| `oma_maritime_mod` | • global_ship_trade_power = 0.25<br>• trade_efficiency = 0.15 |  |
| `three_koreas_mod` | • local_tax_modifier = 0.1<br>• local_development_cost = -0.1 | # Korean missions |
| `ori_coastal_trade` | • trade_efficiency = 0.15 | # Orissan Missions |
| `ori_diamonds_golconda` | • prestige = 1 |  |
| `solanki_fortress` | • local_defensiveness = 0.5<br>• supply_limit_modifier = 0.25 |  |
| `tim_mountain_reconquest` | • land_attrition = -0.2 | # Timurid Missions |
| `tim_heartland_reconquest` | • core_creation = -0.2 |  |
| `tim_steppe_reconquest` | • shock_damage = 0.15 |  |
| `conquest_of_beijing` | • manpower_recovery_speed = 0.2<br>• land_maintenance_modifier = -0.15 | # Chinese missions |
| `improved_han` | • local_development_cost = -0.1 | # Daimyo missions |
| `supported_kabuki` | • advisor_cost = -0.15 |  |
| `cherry_blossoms` | • legitimacy = 1 |  |
| `strengthened_shinobi` | • spy_offence = 0.33<br>• global_spy_defence = 0.33 |  |
| `strengthened_bushido` | • discipline = 0.015 |  |
| `divine_wind_modifier` | • navy_tradition = 0.25<br>• recover_navy_morale_speed = 0.1 |  |
| `mug_hindustan_mod` | • manpower_recovery_speed = 0.2<br>• global_manpower_modifier = 0.1 | # Mughal missions |
| `mug_gujarat_mod` | • trade_steering = 0.2<br>• trade_efficiency = 0.1 |  |
| `mug_malwa_mod` | • trade_goods_size_modifier = 0.25 |  |
| `mug_south_bengal_mod` | • supply_limit_modifier = 0.25 |  |
| `africa_slave_trade_mission` | • trade_efficiency = 0.1 | # African misions |
| `african_abolitionists` | • global_unrest = -3 |  |
| `wealth_of_africa_modifier` | • inflation_reduction = 0.1<br>• production_efficiency = 0.1 |  |
| `gen_eur_trade_node_mod` | • trade_efficiency = 0.15 | # Generic European missions |
| `gen_eur_defender` | • land_morale = 0.05<br>• global_heretic_missionary_strength = 0.01 |  |
| `gen_asia_holding_mod` | • global_foreign_trade_power = 0.2 |  |
| `gen_america_holding_mod` | • global_colonial_growth = 20<br>• colonist_placement_chance = 0.02<br>• global_tariffs = 0.15 |  |
| `gen_indian_holding_mod` | • trade_efficiency = 0.25<br>• trade_steering = 0.1 |  |
| `gen_hre_diplomacy_mod` | • diplomats = 1<br>• improve_relation_modifier = 0.25 |  |
| `gen_hre_emperor_mod` | • diplomatic_reputation = 3 |  |
| `gen_hre_imperial_ban_mod` | • imperial_authority_value = 0.1 |  |
| `eng_rb_imperial_ban_mod` | • prestige_decay = -0.02<br>• imperial_authority_value = 0.1 |  |
| `spice_trade_controlled` | • trade_efficiency = 0.1 | # Asian missions |
| `silk_road_modifier` | • trade_steering = 0.20 |  |
| `bur_diplo_mod` | • diplomatic_reputation = 2 | # Burgundian missions |
| `bur_arles_mod` | • prestige = 2<br>• legitimacy = 1<br>• promote_culture_cost = -0.25 |  |
| `ara_gen_goods_mod` | • global_trade_goods_size_modifier = 0.15 | # Arabian missions |
| `yemeni_trade_modifier` | • trade_efficiency = 0.1 | # Mamluk missions |
| `bedouins_pacified` | • global_unrest = -2 |  |
| `beyliks_subjugated` | • land_morale = 0.1 |  |
| `boh_hussite_revolt` | • global_unrest = -1<br>• stability_cost_modifier*= -0.25 | # Bohemian missions |
| `boh_premysl_mod` | • legitimacy = 1<br>• prestige = 1 |  |
| `white_sheep_ascendant` | • cavalry_power = 0.1<br>• manpower_recovery_speed = 0.15 | # AKK missions |
| `akk_caucasus` | • tolerance_heathen = 2 |  |
| `akk_persia` | • global_tax_modifier = 0.1<br>• discipline = 0.025 |  |
| `akk_iraq` | • global_missionary_strength = 0.02<br>• tolerance_own = 1 |  |
| `hun_moldavia_mod` | • local_defensiveness = 0.25<br>• local_hostile_movement_speed = -0.25 | # Hungarian missions |
| `hun_constantinople` | • legitimacy = 1<br>• prestige = 1<br>• tolerance_heretic = 2 |  |
| `japanese_cot_dominated` | • trade_efficiency = 0.1 | # Japanese missions |
| `integrating_ainu` | • local_unrest = -2<br>• local_tax_modifier = 0.1 |  |
| `jap_three_mountains` | • prestige = 1 |  |
| `vij_maratha_modifier` | • cavalry_power = 0.15 | # Vijayanagar missions |
| `vij_africa_trade_modifier` | • trade_efficiency = 0.15 |  |
| `vij_lanka_modifier` | • global_missionary_strength = 0.02 |  |
| `vij_hormuz_modifier` | • global_trade_power = 0.15 |  |
| `vij_malabar_modifier` | • trade_goods_size_modifier = 0.2 |  |
| `vij_andhra_modifier` | • land_morale = 0.1 |  |
| `vij_plunder_modifier` | • development_cost = -0.1 |  |
| `vij_local_gods_modifier` | • tolerance_own = 2 |  |
| `vij_building` | • local_build_cost = -0.2 |  |
| `city_of_victory_modifier` | • prestige = 1<br>• local_development_cost = -0.1 |  |
| `dlh_textile_modifier` | • production_efficiency = 0.2 | # Delhi missions |
| `dlh_bengal_modifier` | • land_morale = 0.15 |  |
| `dlh_grand_trunk_road_modifier` | • local_friendly_movement_speed = 0.25 |  |
| `dlh_orissa_conquest_modifier` | • land_attrition = -0.25 |  |
| `dlh_afghan_conquest_modifier` | • stability_cost_modifier*= -0.2 |  |
| `dlh_sind_conquest_modifier` | • religious_unity = 0.2<br>• tolerance_own = 1 |  |
| `dlh_rajput_conquest_modifier` | • manpower_recovery_speed = 0.1<br>• infantry_power = 0.1 |  |
| `dlh_deccan_conquest_modifier` | • cavalry_power = 0.1<br>• cavalry_cost = -0.1 |  |
| `ori_jagannath_cult_dh` | • tolerance_own = 1 | # Orissa missions |
| `ori_bahmanis_modifier` | • cavalry_power = 0.15 |  |
| `ori_coromandel_modifier` | • trade_steering = 0.2<br>• global_ship_trade_power = 0.2 |  |
| `ori_vedic_education` | • idea_cost = -0.1 |  |
| `ori_bengal_inland_modifier` | • land_morale = 0.15 |  |
| `rus_partition_poland_modifier` | • core_creation = -0.1 | # TR Russian missions |
| `loyal_streltsy` | • stability_cost_modifier = -0.2 |  |
| `russian_autocracy` | • global_autonomy = -0.1 |  |
| `prikazy_modifier` | • advisor_cost = -0.15 |  |
| `rus_alaska_modifier` | • trade_steering = 0.2 |  |
| `third_rome_modifier` | • legitimacy = 1<br>• local_manpower_modifier = 1<br>• local_development_cost = -0.2<br>• local_defensiveness = 0.2<br>• local_tax_modifier = 0.2 |  |
| `rus_reactionary_zeal` | • administrative_efficiency = 0.05 |  |
| `nov_defeated_muscovy` | • manpower_recovery_speed = 0.15<br>• land_morale = 0.1 | # TR Novgorodian missions |
| `nov_tver_conquest` | • local_unrest = -5<br>• local_autonomy = -0.1 |  |
| `nov_ruriks_eliminated` | • republican_tradition = 1<br>• prestige = 1 |  |
| `neva_fleet` | • ship_recruit_speed = -0.2<br>• local_sailors_modifier = 1<br>• navy_tradition = 0.5 |  |
| `nov_the_great` | • prestige = 1<br>• local_development_cost = -0.2<br>• allowed_num_of_buildings = 3<br>• local_institution_spread = 0.5 |  |
| `arkhangelsk_modifier` | • local_development_cost = -0.15<br>• province_trade_power_modifier = 1 |  |
| `nov_grand_duchy_finland` | • diplomatic_upkeep = 1 |  |
| `nov_archbishop` | • war_exhaustion = -0.15<br>• stability_cost_modifier = -0.15 |  |
| `nov_cathedrals_modifier` | • global_missionary_strength = 0.05 |  |
| `nov_north_sea_trade` | • trade_steering = 0.3<br>• global_ship_trade_power = 0.25 |  |
| `nov_lubeck_conquest` | • trade_efficiency = 0.15 |  |
| `tr_united_russia` | • core_creation = -0.1<br>• ae_impact = -0.1 | # TR Minors missions |
| `tr_ended_tatar_yoke` | • global_missionary_strength = 0.03<br>• prestige_from_land = 1 |  |
| `tr_conquered_nov` | • trade_efficiency = 0.15 |  |
| `bng_arabian_sea_trade` | • global_trade_power = 0.15<br>• trade_efficiency = 0.1 | # Bengal missions |
| `bng_defied_china` | • legitimacy = 1<br>• land_morale = 0.05 |  |
| `converted_bengal` | • tolerance_own = 2<br>• global_missionary_strength = 0.01 |  |
| `mint_towns_bng` | • production_efficiency = 0.1<br>• inflation_reduction = 0.1 |  |
| `bng_textiles` | • dip_tech_cost_modifier = -0.1<br>• global_institution_spread = 0.2 |  |
| `bng_sufi_mystic_settlers` | • build_cost = -0.15<br>• religious_unity = 0.1 |  |
| `bng_proto_industrial_shipyards` | • ship_durability = 0.05<br>• heavy_ship_power = 0.05<br>• dip_tech_cost_modifier = -0.05 |  |
| `garjat_fealty` | • diplomatic_reputation = 2 |  |
| `bng_orissa_conquest` | • province_warscore_cost = -0.15 |  |
| `bng_conquest_burma` | • local_autonomy = -0.05 |  |
| `tiger_triumphant` | • core_creation = -0.05<br>• diplomatic_annexation_cost = -0.05 |  |
| `mlw_gujarat_modifier` | • light_ship_cost = -0.2<br>• global_sailors_modifier = 0.2 | # Malwa missions |
| `mlw_conquest_delhi` | • legitimacy = 1<br>• prestige = 1 |  |
| `mlw_vassals_integrated` | • global_autonomy = -0.05 |  |
| `mlw_well_fed` | • land_attrition = -0.5 |  |
| `mlw_interfaith_marriage` | • diplomatic_reputation = 2 |  |
| `mlw_coalition` | • ae_impact = -0.2 |  |
| `mlw_fortified` | • defensiveness = 0.2<br>• build_cost = -0.2 |  |
| `mlw_education` | • idea_cost = -0.1<br>• embracement_cost = -0.25 |  |
| `growing_importance_of_golconda` | • local_development_cost = -0.15<br>• local_build_cost = -0.1 | #Bahmanis |
| `coromandel_exports` | • global_trade_power = 0.1 |  |
| `coromandel_trade` | • trade_efficiency = 0.15 |  |
| `master_of_southern_india` | • merchants = 1<br>• range = 0.15 |  |
| `fall_of_vijayanagar` | • reduced_liberty_desire = -5 |  |
| `spoils_of_vijayanagar` | • legitimacy = 1<br>• prestige = 1 |  |
| `bijapur_karnatak_modifier` | • manpower_recovery_speed = 0.1<br>• trade_efficiency = 0.1 |  |
| `bah_conquest_of_gujarat` | • global_trade_power = 0.1 |  |
| `direct_link_with_iran` | • advisor_cost = -0.15<br>• cavalry_cost = -0.1 |  |
| `monuments_of_delhi` | • prestige = 0.5 |  |
| `bah_conquest_of_malwa` | • global_trade_goods_size_modifier = 0.1 |  |
| `bah_persianate_empire` | • prestige = 1<br>• advisor_cost = -0.15 |  |
| `bah_access_to_the_sea` | • cavalry_cost = -0.1<br>• cavalry_power = 0.1 |  |
| `mahmud_gawans_madrassah_modifier` | • local_development_cost = -0.1<br>• local_institution_spread = 0.1 |  |
| `marathi_fiefs_modifier` | • cavalry_cost = -0.1<br>• army_tradition = 1 |  |
| `metropolis_of_the_deccan_modifier` | • local_development_cost = -0.1<br>• local_build_cost = -0.1 |  |
| `brahmin_administrators_modifier` | • adm_tech_cost_modifier = -0.1 |  |
| `capital_of_rajputana` | • local_development_cost = -0.1<br>• local_build_cost = -0.1<br>• prestige = 0.5 | #Mewa |
| `kannauj_restored_modifier` | • local_development_cost = -0.1<br>• local_defensiveness = 0.1 |  |
| `mer_marwari_cavalry` | • cavalry_power = 0.1<br>• cavalry_cost = -0.1 |  |
| `mer_purbias` | • infantry_power = 0.1 |  |
| `mer_rajput_army` | • artillery_power = 0.05 |  |
| `empower_rajput_trade_guilds` | • trade_efficiency = 0.2<br>• global_trade_power = 0.05 |  |
| `masters_of_malwa` | • cavalry_cost = -0.15<br>• discipline = 0.025 |  |
| `mer_united_rajputana` | • land_morale = 0.1 |  |
| `mer_tribal_recruitment` | • land_attrition = -0.2 |  |
| `magadha_conquered` | • legitimacy = 1<br>• tolerance_own = 1 |  |
| `forts_of_rajputana` | • fort_maintenance_modifier = -0.1<br>• state_maintenance_modifier = -0.05<br>• global_autonomy = -0.02 |  |
| `city_of_lakes` | • prestige = 0.5<br>• local_development_cost = -0.1 |  |
| `mer_plains_of_punjab` | • global_trade_goods_size_modifier = 0.1<br>• manpower_recovery_speed = 0.1 |  |
| `gujarati_naval_dominance_modifier` | • dip_tech_cost_modifier = -0.1<br>• trade_efficiency = 0.15 | #Gujarat |
| `united_saurashtra` | • manpower_recovery_speed = 0.1<br>• infantry_cost = -0.1 |  |
| `guj_conquest_of_malwa` | • global_trade_goods_size_modifier = 0.1 |  |
| `guj_rajput_governor` | • local_state_maintenance_modifier = -0.25 |  |
| `guj_rajputana_mewar` | • local_core_creation = -0.1 |  |
| `ahmadabad_paper` | • local_development_cost = -0.1<br>• local_production_efficiency = 0.2 |  |
| `guj_textile_industry` | • global_trade_goods_size_modifier = 0.1<br>• trade_efficiency = 0.1 |  |
| `gujarati_south_africa` | • range = 0.2<br>• global_colonial_growth = 15<br>• trade_efficiency = 0.1 |  |
| `gujarati_shipyards` | • dip_tech_cost_modifier = -0.1<br>• ship_durability = 0.1 |  |
| `new_cambay` | • local_development_cost = -0.1 |  |
| `port_of_surat` | • province_trade_power_modifier = 0.25 |  |
| `hin_riches_modifier` | • global_trade_goods_size_modifier = 0.1 | # Hindustan/Bharat missions |
| `industrialized_bengal` | • technology_cost = -0.1 |  |
| `dharma_modifier` | • tolerance_own = 1 |  |
| `united_bengal` | • local_development_cost = -0.2 |  |
| `hin_rajput_integration` | • local_autonomy = -0.05 |  |
| `peacock_throne` | • legitimacy = 1<br>• local_development_cost = -0.2 |  |
| `hindu_ganges` | • stability_cost_modifier = -0.1<br>• global_missionary_strength = 0.01 |  |
| `exaggerated_military_statistics` | • cavalry_cost = -0.2<br>• land_forcelimit_modifier = 0.2 | # Taungu |
| `million_rice_fields` | • land_attrition = -0.2 |  |
| `chakravarti` | • global_autonomy = -0.03<br>• legitimacy = 1 |  |
| `tau_arakan_trade` | • global_trade_power = 0.1<br>• trade_steering = 0.2 |  |
| `tau_elephant_battle` | • cavalry_power = 0.2 |  |
| `tau_expansionism` | • max_states = 3 |  |
| `tau_buddhist_defender` | • global_missionary_strength = 0.02 |  |
| `tau_mandala` | • liberty_desire_from_subject_development = -0.25 |  |
| `shan_relocation` | • culture_conversion_cost = -0.2 |  |
| `tau_new_capital` | • local_development_cost = -0.15<br>• local_build_cost = -0.15 |  |
| `lahore_subah` | • local_state_maintenance_modifier = -0.35<br>• local_production_efficiency = 0.1 | #Mughals |
| `mughal_stronghold` | • local_defensiveness = 0.15 |  |
| `heirs_of_timur` | • cavalry_power = 0.15<br>• legitimacy = 1 |  |
| `mug_burmese_ruby_trade` | • trade_efficiency = 0.1<br>• prestige = 0.5 |  |
| `mughal_china` | • trade_efficiency = 0.2<br>• global_trade_goods_size_modifier = 0.1 |  |
| `mug_general_land_assessement_modifier` | • state_maintenance_modifier = -0.15<br>• #government_reform_progress_modifier = 0.1 |  |
| `mug_malay_seamanship` | • global_sailors_modifier = 0.2<br>• ship_durability = 0.05 |  |
| `subah_of_ayuddhya_modifier` | • local_state_maintenance_modifier = -0.2<br>• local_development_cost = -0.1<br>• local_autonomy = -0.02 |  |
| `mug_garjat_recruitment` | • infantry_power = 0.05<br>• infantry_cost = -0.1 |  |
| `mug_conquest_of_bengal` | • production_efficiency = 0.1<br>• prestige = 0.5 |  |
| `conquest_of_bihar_and_bengal` | • manpower_recovery_speed = 0.1<br>• global_trade_goods_size_modifier = 0.1 |  |
| `mug_formation_hope` | • manpower_recovery_speed = 0.1<br>• land_morale = 0.1 |  |
| `mug_looting` | • manpower_recovery_speed = 0.1<br>• shock_damage = 0.1 |  |
| `mug_fall_of_delhi` | • discipline = 0.025 |  |
| `fortified_the_doab` | • trade_value = 0.2<br>• local_development_cost = -0.1 |  |
| `western_trade_relations` | • trade_range_modifier = 0.45<br>• trade_efficiency = 0.1<br>• dip_tech_cost_modifier = -0.1 |  |
| `maratha_recruitment` | • cavalry_power = 0.1 |  |
| `mug_control_of_sufi_shrines` | • tolerance_own = 2<br>• global_missionary_strength = 0.01 |  |
| `ajmer_subah` | • local_defensiveness = 0.25<br>• local_state_maintenance_modifier = -0.3<br>• local_development_cost = -0.1 |  |
| `mug_watan_jagirs_rajputs` | • is_rajput_modifier = yes<br>• land_maintenance_modifier = -0.1 |  |
| `mughal_imperial_capital` | • local_development_cost = -0.1<br>• local_build_cost = -0.1<br>• legitimacy = 0.5 |  |
| `mug_divine_faith` | • tolerance_heathen = 1<br>• legitimacy = 1 |  |
| `city_of_aurangabad` | • local_development_cost = -0.15<br>• local_defensiveness = 0.1 |  |
| `mug_southern_markets` | • global_trade_goods_size_modifier = 0.1<br>• army_tradition = 1 |  |
| `viceroyalty_of_the_deccan` | • liberty_desire = -100 |  |
| `mug_viceroyalty_of_the_deccan` | • administrative_efficiency = 0.1 |  |
| `mughal_strongholds` | • fort_maintenance_modifier = -0.1<br>• land_morale = 0.05 |  |
| `mug_conquest_of_rajputana` | • manpower_recovery_speed = 0.1<br>• land_morale = 0.05 |  |
| `hajj_ports` | • global_trade_goods_size_modifier = 0.1<br>• trade_range_modifier = 0.25 |  |
| `mug_riches_of_golconda_modifier` | • global_trade_goods_size_modifier = 0.1<br>• inflation_reduction = 0.1 |  |
| `coromandel_traders` | • global_trade_goods_size_modifier = 0.1<br>• global_trade_power = 0.05 |  |
| `gen_delhi_conquest` | • land_morale = 0.15 | # Generic Indian missions |
| `warrior_castes_promoted` | • discipline = 0.025 |  |
| `indian_empire` | • legitimacy = 1<br>• core_creation = -0.1 |  |
| `south_india_construction` | • build_cost = -0.1<br>• development_cost = -0.05 |  |
| `south_india_forts` | • defensiveness = 0.2<br>• garrison_size = 0.2 |  |
| `deccan_conquest` | • discipline = 0.025 |  |
| `india_gunpowder_empire` | • fire_damage = 0.1<br>• artillery_power = 0.1 |  |
| `india_powerful_subject` | • diplomatic_reputation = 2 |  |
| `india_guj_bng_trade` | • trade_efficiency = 0.2 |  |
| `india_jains_promoted` | • yearly_corruption = -0.02<br>• build_cost = -0.1 |  |
| `india_production` | • production_efficiency = 0.1<br>• light_ship_cost = -0.2 |  |
| `india_light_ships` | • global_ship_trade_power = 0.2 |  |
| `india_goods_produced` | • global_trade_goods_size_modifier = 0.15 |  |
| `india_expanded_harem` | • ae_impact = -0.15<br>• diplomatic_upkeep = 1 |  |
| `sikh_golden_temple` | • prestige = 1<br>• local_tax_modifier = 0.25 |  |
| `hazur_sahib` | • local_tax_modifier = 0.2 |  |
| `harmandar_sahib` | • local_tax_modifier = 0.2 |  |
| `sikh_empire` | • infantry_power = 0.15 |  |
| `hindu_education` | • technology_cost = -0.05<br>• idea_cost = -0.05 |  |
| `sapta_puri_modifier` | • tolerance_own = 2<br>• global_missionary_strength = 0.03 |  |
| `ulemma_appeased` | • tolerance_own = 1<br>• religious_unity = 0.25 |  |
| `gen_brahmin_loyalty` | • tolerance_heathen = 1<br>• religious_unity = 0.25 |  |
| `gen_sufi_shrines` | • global_missionary_strength = 0.03 |  |
| `sikh_conversion` | • global_missionary_strength = 0.03 |  |
| `tibet_restored_pala` | • land_morale = 0.15 | # Tibetan modifiers |
| `tibet_china_defeated` | • army_tradition = 0.5<br>• infantry_power = 0.1 |  |
| `varna_avenged` | • tolerance_own = 1<br>• global_missionary_strength = 0.02 | # New Polish modifiers |
| `greater_commonwealth` | • diplomatic_reputation = 1<br>• diplomatic_annexation_cost = -0.15 |  |
| `broke_the_rus` | • diplomatic_upkeep = 1<br>• cavalry_power = 0.1 |  |
| `polish_renaissance` | • adm_tech_cost_modifier = -0.1 |  |
| `pol_thriving_jewish_community` | • interest = -0.5 |  |
| `kazimierz_modifier` | • local_production_efficiency = 0.15 |  |
| `dealt_with_the_sejm` | • harsh_treatment_cost = -0.25<br>• autonomy_change_time = -0.25 |  |
| `invested_in_eastern_poland` | • trade_goods_size_modifier = 0.2<br>• province_trade_power_modifier = 0.2 |  |
| `restored_ruthenia` | • local_unrest = -2<br>• local_development_cost = -0.05 |  |
| `pol_swedish_deluge` | • land_morale = 0.1<br>• culture_conversion_cost = -0.1 |  |
| `order_of_the_dragon_restored` | • diplomatic_reputation = 1<br>• improve_relation_modifier = 0.25 | # Romanian missions |
| `roman_romania` | • legitimacy = 1<br>• tolerance_own = 2 |  |
| `united_voivodes` | • state_maintenance_modifier = -0.25<br>• global_autonomy = -0.03 |  |
| `bucharest_summer_capital` | • local_development_cost = -0.1 |  |
| `rmn_consolidating_transylvania` | • build_cost = -0.2<br>• global_unrest = -2 |  |
| `rmn_bulwark` | • defensiveness = 0.25<br>• hostile_attrition = 1 |  |
| `dregatori_modifier` | • advisor_cost = -0.2 |  |
| `silk_road_controlled` | • trade_efficiency = 0.15 |  |
| `integrating_the_steppe_peoples` | • num_accepted_cultures = 1 | # Tatar missions |
| `fall_of_china` | • administrative_efficiency = 0.1 |  |
| `integrated_polish_nobility` | • max_states = 3 | # Lithuanian missions |
| `sluck_sashes` | • trade_goods_size = 2<br>• province_trade_power_value = 5 |  |
| `lit_conferedation_on_religion` | • tolerance_heretic = 2 |  |
| `lithuanian_counter_reformation` | • stability_cost_modifier = -0.2 |  |
| `lit_lord_of_the_rus` | • liberty_desire_from_subject_development = -0.25 |  |
| `restoration_of_kiev` | • local_build_cost = -0.25<br>• allowed_num_of_buildings = 1 |  |
| `renovated_jag_uni` | • idea_cost = -0.1<br>• technology_cost = -0.05 |  |
| `lit_conquered_rus` | • core_creation = -0.1<br>• ae_impact = -0.1 |  |
| `mor_saharan_trade` | • caravan_power = 0.33 | # Moroccan missions |
| `conquest_of_benin_mor` | • global_autonomy = -0.05 |  |
| `mor_privateering` | • capture_ship_chance = 0.25 |  |
| `mor_el_badi_palace` | • legitimacy = 1<br>• devotion = 1<br>• republican_tradition = 0.5 |  |
| `mor_black_guard` | • discipline = 0.025 |  |
| `mor_conquest_of_kanem` | • land_morale = 0.1<br>• movement_speed = 0.1 |  |
| `mor_barbary_pirate_coast` | • privateer_efficiency = 0.2 |  |
| `mor_north_sea_corsairs` | • heavy_ship_power = 0.1 |  |
| `mor_andalucia` | • global_missionary_strength = 0.03<br>• land_morale = 0.1 |  |
| `mor_tunis_conquest` | • galley_power = 0.2 |  |
| `mor_beyond_the_canaries` | • range = 0.25 |  |
| `mor_colonized_brazil` | • global_colonial_growth = 20 |  |
| `mor_new_world_power` | • global_tariffs = 0.05 |  |
| `spa_plus_ultra` | • range = 0.2 | # Golden Century Spanish modifiers |
| `fortified_navarra` | • local_defensiveness = 0.2 |  |
| `viceroyalty_of_new_spain` | • global_tariffs = 0.15 |  |
| `spa_native_reductions` | • culture_conversion_cost = -0.33 |  |
| `spa_milan` | • diplomatic_reputation = 2 |  |
| `spa_new_granada` | • reduced_liberty_desire = 15 |  |
| `displaced_moriscos` | • development_cost = -0.1 |  |
| `spanish_imperial_ambition` | • improve_relation_modifier = 0.25<br>• diplomatic_reputation = 1 |  |
| `fortified_florida_modifier` | • local_defensiveness = 0.25 |  |
| `spa_prepared_armada` | • naval_morale = 0.2 |  |
| `tun_berbers_pacified` | • global_unrest = -2 | # Tunisian missions |
| `conquest_of_air` | • movement_speed = 0.1 |  |
| `tun_conquest_of_kanem` | • land_morale = 0.15 |  |
| `tun_med_conquest` | • galley_power = 0.2 |  |
| `tun_med_conquest_east` | • capture_ship_chance = 0.25 |  |
| `tun_barbary_pirates` | • privateer_efficiency = 0.2 |  |
| `tun_morocco` | • ship_durability = 0.1 |  |
| `tun_restoration_of_alexandra` | • province_trade_power_modifier = 0.2 |  |
| `llotja_de_la_seda` | • trade_goods_size_modifier = 0.25 | # Aragonese Missions |
| `industria_sedera` | • production_efficiency = 0.2 |  |
| `ara_golden_age` | • all_power_cost = -0.01 |  |
| `barcelona_guilds` | • local_production_efficiency = 0.25 |  |
| `taula_de_canvi` | • interest = -0.5<br>• inflation_reduction = 0.15 |  |
| `ara_toulon_dockyard` | • local_ship_cost = -0.1<br>• local_ship_repair = 0.2 |  |
| `refoming_barbary_pirates` | • global_sailors_modifier = 0.1<br>• global_missionary_strength = 0.02 |  |
| `ara_ship_trade_modifier` | • ship_power_propagation = 0.2 |  |
| `ara_envoy_to_ethiopia` | • diplomatic_reputation = 2 |  |
| `por_padroado` | • papal_influence = 2 | # Portuguese missions |
| `por_minas_gerais` | • trade_goods_size = 2 |  |
| `por_wine_monopolies` | • trade_steering = 0.2 |  |
| `por_houses_of_trade` | • global_trade_power = 0.15 |  |
| `por_arts_and_letters` | • advisor_cost = -0.1<br>• adm_tech_cost_modifier = -0.05 |  |
| `por_triangle_trade_modifier` | • trade_goods_size_modifier = 0.2 |  |
| `por_african_gold_modifier` | • trade_goods_size_modifier = 0.2 |  |
| `portuguese_carib_modifier` | • trade_efficiency = 0.1 |  |
| `persian_gulf_trade_por` | • province_trade_power_modifier = 0.1<br>• local_defensiveness = 0.1 |  |
| `portuguese_malacca` | • province_trade_power_modifier = 0.1<br>• local_defensiveness = 0.1 |  |
| `renovated_palace_of_alhambra` | • local_institution_spread = 0.5<br>• local_unrest = -2 |  |
| `gra_bolstered_morale` | • land_morale = 0.05 |  |
| `portuguese_surat_modifier` | • trade_company_investment_cost = -0.2 |  |
| `berber_fleet` | • privateer_efficiency = 0.2 | # Berber missions |
| `berber_piracy` | • galley_power = 0.2<br>• light_ship_power = 0.2 |  |
| `berber_turkish_diplomacy` | • diplomatic_reputation = 1<br>• ae_impact = -0.15 |  |
| `berber_new_world_pirates` | • trade_steering = 0.2<br>• naval_attrition = -0.25 |  |
| `pirate_trade_practices` | • light_ship_power = 0.2<br>• global_ship_trade_power = 0.2 | # Pirate missions |
| `pirate_trade_ports` | • trade_efficiency = 0.1<br>• trade_steering = 0.1 |  |
| `pirate_trade_in_gold` | • global_trade_power = 0.2 |  |
| `pirate_triangle_trade` | • production_efficiency = 0.1<br>• global_sailors_modifier = 0.1<br>• global_manpower_modifier = 0.1 |  |
| `pirate_a_pirate_fleet` | • privateer_efficiency = 0.3<br>• naval_maintenance_modifier = -0.1 |  |
| `pirate_a_scourge_on_the_seven_seas` | • navy_tradition = 0.5<br>• global_sailors_modifier = 0.1 |  |
| `pirate_the_pirate_code` | • discipline = 0.05 |  |
| `pirate_diplomacy` | • ae_impact = -0.1 |  |
| `pirate_the_pirate_threat` | • army_tradition = 0.5<br>• global_manpower_modifier = 0.1 |  |
| `pirate_a_second_madagascar` | • global_tax_modifier = 0.1<br>• build_cost = -0.1 |  |
| `pirate_all_of_the_gold` | • global_unrest = -2<br>• inflation_reduction = 0.2 |  |
| `pirate_hoard` | • cavalry_cost = -0.2<br>• prestige = 1<br>• global_tax_modifier = 0.1 |  |
| `pirate_federation` | • diplomatic_reputation = 1<br>• land_forcelimit_modifier = 0.1<br>• manpower_recovery_speed = 0.1 |  |
| `pirate_a_famous_pirate` | • global_tax_modifier = 0.1<br>• land_morale = 0.1 |  |
| `nav_reclaimed_coast` | • global_sailors_modifier = 0.2<br>• global_ship_cost = -0.2 | # Navarra missions |
| `nav_reclaimed_coast` | • global_sailors_modifier = 0.2<br>• global_ship_cost = -0.2 |  |
| `basque_fisheries_modifier` | • global_tax_modifier = 0.25 |  |
| `basque_exploration` | • range = 0.33 |  |
| `nav_newfoundland` | • global_trade_power = 0.1 |  |
| `conquest_of_espainiako` | • army_tradition = 0.5 |  |
| `renovated_palace_of_alhambra` | • local_institution_spread = 0.5<br>• local_unrest = -2 | #Andalusian Missions/Granadan Missions |
| `gra_bolstered_morale` | • land_morale = 0.05 |  |
| `gra_rebuilding_mosques` | • local_unrest = -2<br>• local_missionary_strength = 0.03 |  |
| `gra_seperation_of_power` | • ae_impact = -0.15<br>• improve_relation_modifier = 0.2 |  |
| `gra_mouth_of_mediterranean` | • province_trade_power_modifier = 0.25 |  |
| `gra_reconvert_giralda` | • local_development_cost = -0.15<br>• local_monthly_devastation = -0.1<br>• local_unrest = -3 |  |
| `gra_merchants_inspired` | • global_ship_trade_power = 0.2<br>• embargo_efficiency = 0.2 |  |
| `gra_eagerness_to_serve` | • manpower_recovery_speed = 0.2 |  |
| `adu_new_world_discoveries` | • global_colonial_growth = 25<br>• range = 0.25 |  |
| `adu_trade_hub` | • trade_goods_size_modifier = 0.25<br>• province_trade_power_modifier = 0.25 |  |
| `adu_native_concord` | • native_uprising_chance = -0.5 |  |
| `sicily_in_safe_hands` | • local_missionary_strength = 0.03<br>• province_trade_power_modifier = 0.5 |  |
| `adu_popular_appeal` | • advisor_cost = -0.25<br>• global_heretic_missionary_strength = 0.02 |  |
| `adu_conservative_backlash` | • tolerance_own = 2 |  |
| `adu_righteous_conquest` | • warscore_cost_vs_other_religion = -0.25 |  |
| `adu_white_phoenix` | • land_morale = 0.1 |  |
| `adu_summer_capital` | • local_monthly_devastation = -0.1<br>• local_institution_spread = 1 |  |
| `adu_tolerance_heretics_mod` | • tolerance_heretic = 1<br>• monthly_piety = -0.1 |  |
| `adu_greater_than_alexander` | • core_creation = -0.2 |  |
| `adu_trade_company_founded` | • global_sailors_modifier = 0.2 |  |
| `breached_great_wall` | • siege_ability = 0.15 | # Manchu/Qing missions |
| `mch_treason_modifier` | • local_defensiveness = -0.5 |  |
| `mukden_palace_modifier` | • imperial_mandate = 0.05<br>• years_of_nationalism = -2 |  |
| `mukden_palace_modifier_fallback` | • legitimacy = 0.25<br>• years_of_nationalism = -2 |  |
| `terrified_china` | • province_warscore_cost = -0.2<br>• siege_ability = 0.2 |  |
| `confucian_administration` | • meritocracy = 1<br>• state_maintenance_modifier = -0.33 |  |
| `confucian_administration_fallback` | • advisor_cost = -0.2<br>• state_maintenance_modifier = -0.33 |  |
| `qing_censorate` | • global_tax_modifier = 0.2 |  |
| `the_sacred_edict` | • tolerance_own = 1 |  |
| `mch_sacred_mountain` | • horde_unity = 0.5<br>• legitimacy = 0.5 |  |
| `mch_korean_subjugation` | • diplomatic_reputation = 2 |  |
| `library_of_the_four_treasuries` | • institution_spread_from_true_faith = 0.5<br>• embracement_cost = -0.2 |  |
| `inner_asian_trade` | • province_trade_power_modifier = 0.2 |  |
| `mch_combat_modifier` | • shock_damage = 0.1 |  |
| `tibetan_missionaries` | • global_missionary_strength = 0.03<br>• missionary_maintenance_cost = -0.5 | # Mongol missions |
| `mongol_religion_unity` | • tolerance_own = 1 |  |
| `mongol_rule_tibet` | • local_autonomy = -0.05<br>• local_unrest = -3 |  |
| `mongol_fleet_modifier` | • global_ship_cost = -0.15<br>• global_ship_recruit_speed = -0.2 |  |
| `mongol_defeated_japan` | • prestige = 1 |  |
| `pax_mongolica` | • global_unrest = -3<br>• stability_cost_modifier = -0.15 |  |
| `mongol_european_conquest` | • province_warscore_cost = -0.15 |  |
| `reorganized_mongols` | • num_accepted_cultures = 3 |  |
| `genghis_khan_reborn` | • prestige = 1<br>• horde_unity = 1 |  |
| `JAP_siberian_boom` | • trade_goods_size_modifier = 0.15 | # Japanese Missions |
| `JAP_gokaido_stations` | • local_autonomy = -0.05<br>• local_friendly_movement_speed = 0.1 |  |
| `JAP_sankin_kotai_modifier` | • diplomatic_upkeep = 1 |  |
| `JAP_social_hierarchy` | • stability_cost_modifier*= -0.1<br>• max_absolutism = 10 |  |
| `JAP_indochinese_trade` | • trade_efficiency = 0.1 |  |
| `JAP_trade_hegemon` | • merchants = 1 |  |
| `JAP_cadastral_surveys` | • production_efficiency = 0.1 |  |
| `JAP_currency_regulations` | • inflation_reduction = 0.1<br>• global_tax_modifier = 0.05 |  |
| `JAP_sengoku_contender` | • prestige = 1<br>• legitimacy = 1 |  |
| `hwacha_firepower_bonus` | • fire_damage = 0.25 | # New Korean Missions |
| `kor_conquest_manchuria` | • local_autonomy = -0.05 |  |
| `kor_emperor_of_china` | • prestige = 1<br>• development_cost = -0.15<br>• imperial_mandate = 0.03 |  |
| `kor_chinese_patronage` | • diplomatic_reputation = 1 |  |
| `kor_built_the_wall` | • local_defensiveness = 0.25 |  |
| `kor_built_the_wall_2` | • fort_maintenance_modifier = -0.15 |  |
| `kor_mission_traders` | • trade_efficiency = 0.15<br>• dip_tech_cost_modifier = -0.1 |  |
| `kor_japanese_loot` | • development_cost = -0.05<br>• local_development_cost = -0.05<br>• prestige = 0.5 |  |
| `kor_manchurian_korea` | • local_culture_conversion_cost = -0.2 |  |
| `kor_turtle_fleets` | • naval_morale = 0.1<br>• global_ship_cost = -0.1 |  |
| `kor_growing_economy` | • build_cost = -0.10<br>• development_cost = -0.10 |  |
| `kor_prosperous_korea` | • local_tax_modifier = 0.05<br>• local_production_efficiency = 0.05<br>• local_build_cost = -0.10 |  |
| `korea_in_balance` | • global_unrest = -2<br>• diplomatic_reputation = 2<br>• stability_cost_modifier = -0.1 |  |
| `kor_developed_capital` | • prestige = 1<br>• legitimacy = 0.5 |  |
| `kor_peasant_struggles` | • global_unrest = 2.5<br>• global_tax_modifier = -0.1 |  |
| `kor_factionalism_boils_over_timer` |  |  |
| `kor_reforms_of_third_literati` | • global_tax_modifier = 0.1<br>• stability_cost_modifier = -0.1 |  |
| `kor_manchurian_expedition` | • discipline = 0.05 |  |
| `kor_factional_upheaval` |  |  |

## 参考资料

**模组制作**

**文档**：[[机制-控制台指令|效果指令]] • [[机制-条件|触发条件]] • [[机制-修正列表|修正]] • [[机制-作用域]] • [[机制-变量]] • [[模组-本地化]] • [[模组-可定制的本地化]]

**脚本**：[[模组-顾问修改|顾问]] • [[模组-时代修改|时代]] • [[模组-书签修改|书签]] • [[模组-建筑修改|建筑]] • [[模组-宣战理由修改|宣战理由]] • [[模组-殖民区域修改|殖民区域]] • [[机制-新建国家]] • [[模组-文化修改|文化]] • [[模组-决议修改|决议]] • [[模组-Defines|定义]] • [[模组-外交行动修改|外交行动]] • [[模组-灾难修改|灾难]] • [[模组-阶层修改|阶层]]• [[模组-事件修改|事件]] • [[模组-派系修改|派系]] • [[模组-政府修改|政府]] • [[模组-政府互动修改|政府互动（1.35）]] • [[模组-伟大工程修改|伟大工程]] • [[模组-历史修改|历史]] • [[模组-理念组修改|理念组]] • [[模组-思潮修改|思潮]] • [[模组-任务树修改|任务树]] • [[模组-旗舰修改|修正]] • [[模组-自定义国家修改|自定义国家]] • [[模组-政策修改|政策]] • [[模组-宗教修改|宗教]] •  [[模组-叛军修改|叛军]] • [[模组-附属国类型修改|附属国类型]] • [[模组-科技修改|科技]] • [[模组-贸易公司修改|贸易公司]] • [[模组-商品修改|商品]] • [[模组-单位修改|单位]] • [[模组-旗舰修改|旗舰]]

**地图**：[[模组-地图修改|地图]] • [[模组-随机新世界修改|随机新世界]] • [[模组-贸易节点修改|贸易节点]]

**图形**：[[模组-模型修改|3D模型]] • [[模组-界面修改|界面]] • [[模组-贴图库修改|贴图库]] • [[模组-字体修改|字体]] • 粒子特效 • 着色器 • [[机制-兵模]]

**音频**：[[模组-音乐修改|音乐]] • [[模组-音效修改|音效]]

**其它**：[[机制-控制台指令]] • 校验码 • JoroDox模组制作工具 • [[模组-Mod文件结构]] • Mod错误调试 • 验证器 • 运行文件

**教程**：[[模组-省份修改|添加省份]] • [[模组-成就修改]] • On actions • [[模组-模组制作]]

NewPP limit report Cached time: 20240527092808 Cache expiry: 86400 Reduced expiry: false Complications: [] CPU time usage: 3.335 seconds Real time usage: 15.152 seconds Preprocessor visited node count: 513/1000000 Post‐expand include size: 17214/2097152 bytes Template argument size: 7470/2097152 bytes Highest expansion depth: 9/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 3777.714 1 -total 93.33% 3525.832 1 Template:Version 4.14% 156.570 1 Template:Modding_navbox 3.35% 126.608 1 Template:Navbox 1.95% 73.619 7 Template:Navboxgroup 1.27% 48.068 2 Template:Sversion 1.06% 40.066 7 Template:悬停 0.29% 10.802 1 Template:Clear 0.18% 6.620 3 Template:Path 0.14% 5.343 8 Template:白字   Saved in parser cache with key wiki-wiki_:pcache:idhash:17484-0!canonical!zh and timestamp 20240527092753 and revision id 59919.
