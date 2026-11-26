---
type: 国家
title: 莫西
version_scope: 1.35+
sources:
  - path: raw/wiki_md/02_国家/莫西.md
    lines: 1-492
confidence: low
last_compiled: 2026-11-22
tag: MSI
en: Mossi
---

# 莫西

![Mossi.png](../../images/thumb/4/4a/Mossi.png/330px-Mossi.png)

**莫西**

**政府等级**：王国

**主流文化**：莫西（西非）

**首都**：瓦加杜古（Wagadugu） [1137]

**政体**：部落独裁制

**国教**：拜物教

**科技组**：西非科技组

## 莫西的理念

---

**注释**

所有主流文化为  莫西的国家。

---

**传统**

**−1** 国家叛乱度
**+10%** 骑兵作战能力

---

**野心**

**+1** 外交关系

---

**理念**

**雷奥和叶妮佳**

- **+1** 每年正统性
- **+0.3** 每年共和传统
- **+1** 每年奉献度
- **+1** 每年贤能值
- **+1** 每年游牧团结

---

**轻骑兵突袭**

- **+50%** 骑兵侧翼攻击能力

---

**农人部族的附庸**

- **+1** 可接受的文化

---

**莫西皇帝的亲族**

- **−0.05** 月度自治

---

**先祖之地**

- **+15%** 要塞防御

---

**荣耀面具**

- **+2** 正统信仰容忍度

---

**周五议会**

- **−10%** 稳定度花费

![莫西](../../images/thumb/4/4a/Mossi.png/100px-Mossi.png)

![Shield fancy overlay.png](../../images/thumb/1/1e/Shield_fancy_overlay.png/130px-Shield_fancy_overlay.png)

在西非和几内亚湾，伟大的马里帝国曾经是该地区的霸主，从大西洋穿过尼日尔河流域，一直延伸到豪萨诸邦；在统治者曼萨穆萨著名的麦加朝圣之旅之后，它的名声在北方广为人知。然而，内部冲突削弱并分裂了曾经强大的帝国，其生存岌岌可危。

一个多世纪以来，骏马之王莫西人占领了尼日尔河弯的高地，袭击了他们的邻居，甚至洗劫了廷巴克图这样的富裕城市。然而，他们在彼此分立的王国中仍然存在分歧，他们各自的利益时常产生龃龉。然而，如果有一位统治者可以成为所有部族的宗主，他们的实力可以大大提高，也有可能会让他们成为地区列强，尽管首先必须战胜他们的邻居马里和桑海。

**莫西**（英文：**Mossi**）是一个可成立国家，可以被任何一个主流文化为莫西的国家成立；开局时符合条件的国家有  [[YAT_雅滕加]]、 [[事件-西非|瓦加杜古]]和  法达恩古尔马。成立后，其能够成为位于西非中部的地区大国。

## 任务

- **主条目：[[任务-MSI_莫西]]**

DLC  起源开启时，莫西和其它莫西文化国家共用一组任务。

## 事件

- **主条目：[[事件-MSI_莫西]]**

莫西拥有一组特有的趣味事件，主要与莫西邦联王国的内部事务有关。

## 决议

在拥有政府改革“邦联王国”时，莫西可以通过若干项特有决议。脚本代码位于：/Europa Universalis IV/decisions/MossiDecisions.txt。

### 邦联王国：庆祝仪式

> 事件 ID: `federal_celebrate_rituals_together`

这条信息可能已不适合当前版本，最后更新于1.35。

---

在特殊的时刻里，记住是什么把我们联系在一起、庆祝我们人民的节日是很重要的。

---

#### 潜在需求

- 拥有的政府类型包含：有邦联王国
- 至少 1 个拥有的省份：
  - 文化和 我国相同
  - 不是：
    - 是 我国的首都

#### 接受

- **未**处于战争中
- 正统性至少为 20
- 至少满足之一：
  - 不是：
    - 国家 flag `celebrated_rituals_with_kingdoms` 已设置
  - 已拥有国家 flag `celebrated_rituals_with_kingdoms` 至少20年

---

#### 效果

- 失去 **20** 正统性
- 潜在效果：
  - 清除国家 flag `celebrated_rituals_with_kingdoms`
  - 设置国家 flag `celebrated_rituals_with_kingdoms`
  - 设置国家 flag `fed_kingdom_celebrating`
  - 所有拥有的省份：
    - 仅限于：
      - 文化和 我国相同
    - 获得 **10%** 本地自治度

---

AI决议权重：

- 基础权重：1

### 邦联王国：获得部落忠诚

> 事件 ID: `federal_gain_tribal_allegiance`

这条信息可能已不适合当前版本，最后更新于1.35。

---

各个王国宣布他们效忠于〈Monarch.GetTitle〉。

---

#### 潜在需求

- 拥有的政府类型包含：有邦联王国
- 至少 1 个拥有的省份：
  - 文化和 我国相同
  - 不是：
    - 是 我国的首都
- 政府拥有**「部落联盟」**

#### 接受

- **未**处于战争中
- 正统性至少为 20
- 至少满足之一：
  - 不是：
    - 国家 flag `gained_tribal_allegiance_from_kings` 已设置
  - 已拥有国家 flag `gained_tribal_allegiance_from_kings` 至少20年

---

#### 效果

- 失去 **20** 正统性
- 潜在效果：
  - 清除国家 flag `gained_tribal_allegiance_from_kings`
  - 设置国家 flag `gained_tribal_allegiance_from_kings`
  - 设置国家 flag `fed_kingdom_allegience_support`

---

AI决议权重：

- 基础权重：1

### 邦联王国：集结军队

> 事件 ID: `federal_kingdoms_gather_the_armies`

这条信息可能已不适合当前版本，最后更新于1.35。

---

我们可以通过和几个〈GetName〉的王国的关系，来征募几支新的部队。

---

#### 潜在需求

- 拥有的政府类型包含：有邦联王国
- 至少 1 个拥有的省份：
  - 文化和 我国相同
  - 不是：
    - 是 我国的首都

#### 接受

- 处于战争中
- 正统性至少为 20
- 稳定度至少为 **+1**
- 至少满足之一：
  - 不是：
    - 国家 flag `asked_for_manpower_from_kingdoms` 已设置
  - 已拥有国家 flag `asked_for_manpower_from_kingdoms` 至少20年

---

#### 效果

- 失去 **20** 正统性
- 潜在效果：
  - 清除国家 flag `asked_for_manpower_from_kingdoms`
  - 设置国家 flag `asked_for_manpower_from_kingdoms`
  - 设置国家 flag `collecting_manpower_from_kingdoms`
  - 所有拥有的省份：
    - 仅限于：
      - 文化和 我国相同
    - 获得省份修正 **「集结军队」** 持续200天，并给予以下效果：
      - （未识别的字符串“local build time”用于 `{{ Icon }}`） **+25%** 本地建造时间
    - 获得 **20%** 本地自治度
- 触发国家事件 **「来自莫西诸邦的人力补充」** 于180天内

---

AI决议权重：

- 基础权重：1

### 邦联王国：安排联姻

> 事件 ID: `federal_kingdoms_internal_royal_marriage`

这条信息可能已不适合当前版本，最后更新于1.35。

---

我们可以用我们的内部关系，为〈Monarch.GetName〉安排一场与一名属于我们邦联其他王国的合适配偶的联姻。

---

#### 潜在需求

- 拥有的政府类型包含：有邦联王国
- 至少 1 个拥有的省份：
  - 文化和 我国相同
  - 不是：
    - 是 我国的首都
- **不**是联合统治中被统治的一方

#### 接受

- 正统性至少为 20
- 稳定度至少为 **+1**
- 至少满足之一：
  - 不是：
    - 国家 flag `asked_for_internal_royal_marriage` 已设置
  - 已拥有国家 flag `asked_for_internal_royal_marriage` 至少20年

---

#### 效果

- 失去 **20** 正统性
- 潜在效果：
  - 清除国家 flag `asked_for_internal_royal_marriage`
  - 设置国家 flag `asked_for_internal_royal_marriage`
  - 设置国家 flag `fed_kingdom_prepares_marriage`

---

AI决议权重：

- 基础权重：1

## 成立国家

主流文化为莫西的国家在符合条件时可以成立莫西。

### 统一莫西诸国

> 事件 ID: `mossi_nation`

这条信息可能已不适合当前版本，最后更新于1.35。

---

长久以来，耶能加公主的子孙们争斗不休。而如今，多年的争斗已经平息，兄弟阋于墙，外御其侮。时机已到，我们将把目光转向世界，告诉世人——莫西已经统一。

---

#### 潜在需求

- 使用一般或历史国家
- 不是结局标签国家
- 不是：
  - 国家 flag `formed_mossi_flag` 已设置
- 至少满足之一：
  - 由玩家控制
  - **不**在使用自定义国家
- 至少满足之一：
  - 是独立国家或是朝贡国
  - 由玩家控制
- 不是：
  - 是  莫西
- 不是：
  - 是  [[机制-神圣罗马帝国]]
- 不是：
  - 是  [[机制-教宗国]]
- 主流文化是莫西
- **不**是殖民领
- 至少满足之一：
  - **不**是前殖民领国家
  - 全部：
    - 是前殖民领国家
    - 由玩家控制

#### 接受

- 不是：
  - 存在  莫西
- **未**处于战争
- 是独立国家或是朝贡国
- **不**是草原游牧
- 上沃尔特地区所有省份：
  - 我国拥有该省份
  - 是我国的核心
- 拥有核心省份滕科多戈 (2267)

---

#### 效果

- 国家成为  莫西
- 除非是选帝侯或帝国皇帝，否则全部省份退出神圣罗马帝国
- 如果：
  - 仅限于：
    - 不是：
      - 政府等级至少为 王国或 帝国
  - 设置政府等级为 王国
- 获得 **25** 威望
- 如果：
  - 仅限于：
    - 不使用自定义理念
    - 不是：
      - 已激活莫西理念
  - 触发国家事件 *“新的国家传统和野心”*
- 设置国家 flag `formed_mossi_flag`
- 如果：
  - 仅限于：
    - DLC 起源已激活
  - 获得新任务

---

AI决议因子：

- 基础权重：1

## 策略

了解莫西不错的玩法？
+[来写点东西](https://www.eu4cn.com/index.php?title=%E8%8E%AB%E8%A5%BF&action=edit)帮助其他玩家吧！
请记得参考编辑规范。

## 参考资料

**国家玩法策略索引**

**北非**：[[MOR_摩洛哥]]  [[TET_得土安]]  [[SLE_塞拉]]  [[ALG_阿尔及尔]]  [[TUN_突尼斯]]  [[MZB_姆扎卜]]  [[MAM_马穆鲁克]]  [[EGY_埃及]]

**东非**：[[NBI_努比亚]]  [[ETH_埃塞俄比亚]]  [[BTI_塞米恩]]  [[KAF_咖法]]  [[AKS_阿克苏姆]]  [[ADA_阿达尔]]  [[AJU_阿朱兰]]  [[SOM_索马里]]

**中非**：[[BUG_布干达]]  [[KIT_基塔拉]]

**东南非**：[[ZAN_基尔瓦]]  [[MRA_马拉维]]  [[ZIM_穆塔帕]]  [[RZW_布图阿]]  [[ZUL_祖鲁]]  [[MIR_梅里纳]]  [[SKA_萨卡拉瓦]]  [[LIB_利贝塔蒂亚]]

**西非**：[[JOL_卓洛夫]]  [[FUL_富洛]]  [[MAL_马里]]  [[SON_桑海]]  莫西  [[DAH_达荷美]]  [[BEN_贝宁]]  [[OYO_奥约]]  [[HAU_豪萨]]  [[SOK_索科托]]  [[KBO_卡奈姆-博尔努]]  [[AIR_阿伊尔]]

**西南非**：[[KON_刚果]]  [[KUB_库巴]]

**近东**：[[AKK_白羊]]  [[QAR_黑羊]]  [[MLK_卡拉巴赫]]  [哈桑凯伊夫](https://www.eu4cn.com/wiki/%E5%93%88%E6%A1%91%E5%87%AF%E4%BC%8A%E5%A4%AB)  [[HED_汉志]]  [[NAJ_内志]]  [[RAS_拉西]]  [[YEM_也门]]  [[OMA_阿曼]]  [[ORM_霍尔木兹]]  [[ARB_阿拉伯]]  [[KOJ_耶路撒冷]]  [[ISR_以色列]]  [[ARM_亚美尼亚]]

**波斯及中亚**：[[ARL_阿尔达比勒]]  [[TAB_马赞德兰]]  [[QOM_阿贾姆]]  [[TIM_帖木儿]]  [[AFG_阿富汗]]  [[TRS_河中]]  [[SHY_乌兹别克]]  [[PER_波斯]]  [[ERS_埃兰沙赫尔]]

**北亚**：[[CHG_东察合台]]  [[OIR_瓦剌]]  [[KHA_蒙古]]  [[MJZ_建州女真]]  [[MCH_满洲]]

**东亚**：[[MNG_大明]]  [[CSH_大顺]]  [[QNG_大清]]  [[YUA_大元]]  [[KOR_朝鲜]]  [[ASK_足利家]]  [[UES_上杉家]]  [[HSK_细川家]]  [[YMN_山名家]]  [[ODA_织田家]]  [[TKG_德川家]]  [[TKD_武田家]]  [[SOO_宗家]]  [[JAP_日本]]  [[RYU_琉球]]  [[TIB_吐蕃]]

**东南亚**：[[DAI_大越]]  [[KHM_高棉]]  [[LXA_澜沧]]  [[AYU_阿瑜陀耶]]  [[SUK_素可泰]]  [[SST_掸邦]]  [[SIA_暹罗]]  [[AVA_阿瓦]]  [[TAU_东吁]]  [[PEG_勃固]]  [[MLC_马六甲]]  [[ATJ_亚齐]]  [[PLB_巴邻旁]]  [[SUN_巽他]]  [[MAJ_满者伯夷]]  [[BEI_文莱]]  [[LFA_兰芳]]  [[TDO_汤都]]  [[MAS_马加斯]]  [[MSA_马来亚]]

**印度**：[[DLH_德里]]  [[SRH_西尔欣德]]  [[GRK_廓尔喀]]  [[JNP_章普尔]]  [[BNG_孟加拉]]  [[ORI_奥里萨]]  [[MLW_摩腊婆]]  [[MER_梅瓦尔]]  [[GUJ_古吉拉特]]  [[BAH_巴赫曼尼]]  [[VIJ_毗奢耶那伽罗]]  [[MYS_迈索尔]]  [[CEY_科特]]  [[MUG_莫卧儿]]  [[PUN_旁遮普]]  [[NPL_尼泊尔]]  [[NAG_那格浦尔]]  [[RJP_拉杰普塔纳]]  [[MAR_马拉塔]]  [[EIC_东印度公司]]

**伊比利亚**：[[POR_葡萄牙]]  [[CAS_卡斯蒂利亚]]  [[ARA_阿拉贡]]  [[NAV_纳瓦拉]]  [[ASU_阿斯图里亚斯]]  [[SPA_西班牙]]  [[GRA_格拉纳达]]  [[ADU_安达卢西亚]]

**法兰西**：[[FRA_法兰西]]  [[BUR_勃艮第]]  [[PRO_普罗旺斯]]  [[BRI_布列塔尼]]  [[ORL_奥尔良]]

**低地**：[[NED_尼德兰]]  [[HOL_荷兰]]  [[BRB_布拉班特]]  [[UTR_乌得勒支]]

**不列颠**：[[ENG_英格兰]]  [[SCO_苏格兰]]  [[NOL_诺森伯兰]]  [[CRN_康沃尔]]  [[GBR_大不列颠]]  [[AVE_安茹王国]]  [[IRE_爱尔兰]]

**北欧及波罗的**：[[DAN_丹麦]]  [[SWE_瑞典]]  [[NOR_挪威]]  [[GOT_哥得兰]]  [[FIN_芬兰]]  [斯堪的纳维亚](https://www.eu4cn.com/wiki/%E6%96%AF%E5%A0%AA%E7%9A%84%E7%BA%B3%E7%BB%B4%E4%BA%9A)  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)  [[LIV_利沃尼亚骑士团]]  [里加](https://www.eu4cn.com/wiki/%E9%87%8C%E5%8A%A0)  [[PRU_普鲁士]]  [[LVA_利沃尼亚]]

**中欧**：[[POL_波兰]]  [[LIT_立陶宛]]  [[PLC_波兰立陶宛联邦]]  [[HUN_匈牙利]]  [[WAL_瓦拉几亚]]  [[MOL_摩尔达维亚]]  [[RMN_罗马尼亚]]

**北德意志**：[[KOL_科隆]]  [[TRI_特里尔]]  [[MAI_美因茨]]  [[HES_黑森]]  [[BRU_不伦瑞克]]  [[DTT_迪特马尔申]]  [[HSA_吕贝克]]  [[BRA_勃兰登堡]]  [[SAX_萨克森]]  [[BOH_波希米亚]]  [[WES_威斯特伐利亚]]  [[HAN_汉诺威]]  [[POM_波美拉尼亚]]  [[PRU_普鲁士]]  [[GER_德意志]]

**南德意志**：[[HAB_奥地利]]  [[LBV_兰茨胡特]]  [[WBG_维尔茨堡]]  [[ANS_安斯巴赫]]  [[ROT_罗滕堡]]  [[PAL_普法尔茨]]  [[WUR_符腾堡]]  [[SWI_瑞士]]  [[BAV_巴伐利亚]]  [[FKN_法兰克尼亚]]  [[SWA_施瓦本]]  [[机制-神圣罗马帝国]]

**意大利**：[[SAV_萨伏依]]  [[MFA_蒙费拉托]]  [[SZO_萨卢佐]]  [[GEN_热那亚]]  [[MLO_米兰]]  [[VEN_威尼斯]]  [[LAN_佛罗伦萨]]  [[机制-教宗国]]  [[NAP_那不勒斯]]  [[ITA_意大利]]  [[SPI_撒丁-皮埃蒙特]]  [[TTS_两西西里]]  [[ROM_罗马帝国]]

**巴尔干及安纳托利亚**：[[CRO_克罗地亚]]  [[RAG_拉古萨]]  [[SER_塞尔维亚]]  [[ALB_阿尔巴尼亚]]  [[BYZ_拜占庭]]  [[TUR_奥斯曼]]  [[KAR_卡拉曼]]  [[CND_詹达尔]]  [[TRE_特拉比松]]  [[EPI_伊庇鲁斯]]  [[机制-医院骑士团]]  [[CYP_塞浦路斯]]  [[DAL_达尔马提亚]]  [[BUL_保加利亚]]  [[GRE_希腊]]  [[RUM_罗姆]]  [[LAE_拉丁帝国]]

**东欧**：[[MOS_莫斯科]]  [[NOV_诺夫哥罗德]]  [[RYA_梁赞]]  [[TVE_特维尔]]  [[PRM_彼尔姆]]  [[CHR_切尔尼戈夫]]  [[ZAZ_扎波罗热]]  [[FEO_狄奥多罗]]  [[CRI_克里米亚]]  [[GOL_大帐]]  [[KAZ_喀山]]  [[GEO_格鲁吉亚]]  [[RUS_俄罗斯]]  [[UKR_鲁塞尼亚]]  [[GLH_金帐]]

**中美洲**：[[MAY_玛雅]]  [[HST_瓦斯特克|休]]  科科姆  [[HST_瓦斯特克]]

**墨西哥**：[[AZT_阿兹特克]]  [[TLX_特拉斯卡拉]]  [[TAR_普雷佩查]]  萨波特克

**北美东北**：[[POW_波瓦坦|克里]]  [[ONO_奥农多加]]  [[MOH_莫霍克]]  [[ATT_阿蒂格纳万坦]]  [[POT_波塔瓦托米]]  [[OJI_奥吉布瓦]]  [[PEO_皮奥里亚]]  卡霍基亚  查拉高萨  [[POW_波瓦坦]]

**北美东南**：[[QUI_基斯基斯|考维塔]]  库萨  [[CHE_切罗基]]  [[CHI_奇克索]]  [[QUI_基斯基斯]]

**北美中西部**：[[SIO_苏族]]  [[PAW_波尼族|波尼]]  [[WIC_威奇托]]  [[KER_齐亚]]  [[NAH_纳瓦霍]]  [[SAL_萨利什|阿帕奇]]  [[YKT_约库特]]  [[SAL_萨利什]]

**部落联盟国家**：[[IRO_易洛魁]]  [[HUR_休伦]]  [[CRE_克里克]]  [[ILL_伊利尼维克]]  [[SHA_肖尼]]

**前殖民领国家**：[[CAN_加拿大]]  [[USA_美利坚]]  [[MEX_墨西哥]]  [[ALA_阿拉斯加]]  [[CSC_卡斯卡迪亚]]  [[QUE_魁北克]]  [[SNA_索诺拉]]  [[TEX_得克萨斯]]  [[VRM_佛蒙特]]  [[地区-西印度群岛]]

**海盗共和国**：[[NSS_新普罗维登斯]]  [[TOR_托尔图加]]  [[PRY_皇家港]]

**南美北部**：[[CAB_加勒比]]  [[ARW_阿拉瓦克]]  [[MCA_穆伊斯卡]]

**安第斯山区**：[[INC_印加]]  [[CUS_库斯科]]  [[CRA_查卡|基多]]  [[CHM_奇穆]]  [[CRA_查卡]]

**南美东部**：[[TPQ_图皮尼金]]  [[TUA_塔普亚]]

**南美南部**：[[CUA_查鲁亚]]  [[GUA_瓜拉尼]]  [[MPC_马普切]]

**前殖民领国家**：[[BRZ_巴西]]  [[COL_哥伦比亚]]  [[LAP_拉普拉塔]]

**澳大利亚**：[[TIW_提维]]  [[LAR_拉拉基亚]]  [[EOR_约拉]]  [[GMI_卡米勒罗伊]]  [[KAU_高纳]]  [[PLW_帕拉瓦]]

**南太平洋**：[[AOT_奥特亚罗瓦]]  [[TOG_汤加]]  [[SAM_萨摩亚]]  [[VIT_斐济]]

**北太平洋**：[[UHW_夏威夷]]

**前殖民领国家**：[[AUS_澳大利亚]]  [[NZL_西兰蒂亚]]

NewPP limit report Cached time: 20240526190506 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 5.054 seconds Real time usage: 7.602 seconds Preprocessor visited node count: 24497/1000000 Post‐expand include size: 437158/2097152 bytes Template argument size: 113171/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 153621/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 7037.032 1 -total 66.63% 4688.877 1 Template:Country_navbox 66.54% 4682.744 1 Template:Navbox 43.43% 3056.454 40 Template:Navboxgroup 41.92% 2949.624 316 Template:Country_navbox/country 41.09% 2891.464 324 Template:Flag 19.34% 1361.301 1 Template:Version 15.92% 1120.039 1 Template:Country_navbox/Europe 12.46% 876.828 1 Template:Country_navbox/Asia 6.01% 423.198 1 Template:Country_navbox/North_America   Saved in parser cache with key wiki-wiki_:pcache:idhash:5375-0!canonical!zh and timestamp 20240526190459 and revision id 99534.
