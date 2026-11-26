---
type: 国家
title: 巴西
version_scope: 1.36+
sources:
  - path: raw/wiki_md/02_国家/巴西.md
    lines: 1-519
confidence: low
last_compiled: 2026-11-22
tag: BRZ
en: Brazil
---

# 巴西

![Brazil.png](../../images/thumb/8/8c/Brazil.png/330px-Brazil.png)

**巴西**

**政府等级**：王国

**主流文化**：巴西（伊比利亚）

**首都**：巴伊亚（Bahia） [756]

**政体**：独裁制

**国教**：天主教

**科技组**：西欧科技组

## 巴西的理念

---

**传统**

**+1** 敌军损耗
**−25%** 使者行程时间

---

**野心**

**+10%** 商品产出

---

**理念**

**大总督**

- **+10%** 全国税收

---

**拿骚的约翰的研究**

- **+10%** 思潮传播

---

**米纳斯吉拉斯的金矿**

- **+0.10** 每年通货膨胀减量

---

**抵御外国侵犯**

- **+10%** 步兵作战能力

---

**进入与探险**

- **−15%** 核心化花费

---

**米纳斯密谋**

- **−10%** 提升稳定度花费

---

**帝国宝座**

- **+1** 每年正统性
- **+0.3** 每年共和传统
- **+1** 每年奉献度
- **+1** 每年贤能值
- **+1** 每年游牧团结

- **关于同名地区，请见巴西（地区）。**

**巴西**（英文：**Brazil**） 是位于[[机制-可成立国家|南美洲]]的[[机制-可成立国家]]，它不存在于任何剧本中，成立后拥有专属国家理念。它是巴西文化的文化母国。南美洲的葡萄牙文化殖民领可通过事件“殖民地的新兴文化”转为巴西文化。

## 成立国家

巴西可由任意首都位于[[POR_葡萄牙|巴西殖民区]]且在该殖民区域拥有至少 10 个已殖民省份的国家成立。此外， [[POR_葡萄牙]]可以在其欧洲的省份少于 5 个、且在巴西殖民区域拥有一个足够大的殖民领时通过决议“转进巴西”成立巴西，并释放葡萄牙作为被联统国。

### 成立巴西

> 事件 ID: `brazil_nation`

这条信息可能已不适合当前版本，最后更新于1.36。

---

那些想奴役我们的殖民地主人已经离开。现在是时候真正成立我们自己的独立国家了。从今日起，巴西的口号将是「独立或者灭亡！」

---

#### 潜在需求

- 不是：
  - 国家 flag `changed_from_colonial_nation` 已设置
- 从未是[[机制-可成立国家#EGT|结局标签]]国家
- **不**是草原游牧
- **不**在使用随机新世界
- 不是：
  - 是  [[机制-神圣罗马帝国]]
- 不是：
  - 是  [[机制-教宗国]]
- 至少满足之一：
  - 是前殖民领国家
  - 是殖民领
  - 全部：
    - 不是：
      - 至少满足之一：
        - 科技组是 北美
        - 科技组是 中美洲
        - 科技组是 安第斯
        - 科技组是 南美
        - 科技组是 高等美洲
    - 首都：
      - 在巴西殖民区域
      - 是我国的核心
- 任意省份位于巴西殖民区域：
  - 我国拥有该省份
- 至少满足之一：
  - 由玩家控制
  - 全部：
    - 由AI控制
    - 拥有至少3个非殖民地省份

#### 接受

- 行政科技至少为 10 级
- 是前殖民领国家
- 该国**是**独立国家**或**[[事件-朝贡国]]
- **未**处于战争中
- 首都：
  - 位于巴西殖民区域
  - 是（该国）的核心
- 至少 10 个拥有的省份：
  - 省份位于巴西地区
  - 是城市
- 不是：
  - 巴西存在

---

#### 效果

- 潜在效果：
  - 如果：
    - 仅限于：
      - 不是：
        - 是前殖民领国家
    - 我国
      - 保存事件目标名为 `old_tag_target`
    - 设置国家 flag `was_not_former_colonial_nation`

- 国家成为  巴西
- 如果：
  - 仅限于：
    - 不是：
      - 是前殖民领国家
  -
    ```
    restore_old_nation_on_formation_effect = yes
    ```
  - 除非是选帝侯或帝国皇帝，否则全部省份退出神圣罗马帝国
- 如果：
  - 仅限于：
    - 不是：
      - 政府等级至少为 王国或 帝国
  - 设置政府等级为 王国
- 如果：
  - 仅限于：
    - 属于伊比利亚文化组
    - 不是：
      - 主流文化是巴西
  - 转变主流文化至巴西
- 巴西殖民区域：
  - 仅限于：
    - 不是：
      - （该国）拥有该省份
  - 巴西获得该省永久宣称
- 获得国家修正 **“加强中央集权”** 7300 天，并具有以下效果：
  - **−0.05** 月度自治度变化
  - **+1** 全国叛乱
- 获得 **25** 威望
- 如果：
  - 仅限于：
    - 没有自定义理念
  - 触发国家事件 **“新的国家传统和野心”**
- 如果：
  - 仅限于：
    - 制定了**「选举君主制」**政府改革
  - 改变政体为君主制
  - 实行政府改革「封建贵族制」
- 设置国家 flag `changed_from_colonial_nation`

---

AI决议因子：

- 基础权重：1

### 转进巴西

> 事件 ID: `por_flee_to_brazil`

这条信息可能已不适合当前版本，最后更新于1.36。

---

葡萄牙已成废墟！在敌人再次降临在我们头上之前，王室必须赶快从海上逃离。虽然离开葡萄牙将是痛苦的，但我们一定会在巴西创造一个光荣的新帝国。

---

#### 潜在需求

- 不是：
  - 国家 flag `changed_from_colonial_nation` 已设置
- 不是：
  - 国家 flag `fled_to_brazil` 已设置
- 该国 未曾拥有结局标签
- Is *not* playing with a Random New World
- 使用一般或历史国家
- 是  [[POR_葡萄牙]]
- 政体是monarchy
- 任意附属国：
  - Is a colonial nation
  - 首都：
    - Is in colonial region 巴西殖民地
- 不是：
  - 至少 5 个拥有的省份：
    - 大陆是欧洲

#### 接受

- 行政科技至少为 10
- Is independent or a tributary
- **未**处于战争中
- 任意附属国：
  - Is a colonial nation
  - 首都：
    - Is in colonial region 巴西殖民地
  - 拥有至少20个非殖民地省份

---

#### 效果

- Country becomes  巴西
- 所有附属国：
  - 仅限于：
    - Is a colonial nation
    - 首都：
      - Is in colonial region 巴西殖民地
  - 前者
    - 继承先前提到的国家
- *Tooltip: 「如果拥有里约热内卢，首都将会迁移于此，否则将会迁移至巴西殖民区域的一个随机省份。」*
- 潜在效果：
  - 如果：
    - 仅限于：
      - 省份里约热内卢 (763)：
        - 我国拥有该省份
    - 省份里约热内卢 (763)：
      - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
  - 否则：
    - 随机一个拥有的省份：
      - 仅限于：
        - Is in colonial region 巴西殖民地
      - Province becomes the new capital. If it was in the empire and the country isn't, it is removed from the empire.
- 除非是选帝侯或帝国皇帝，否则全部省份退出神圣罗马帝国
- 如果：
  - 仅限于：
    - 宗教属于基督教宗教组
  - *Tooltip: 「葡萄牙将会被释放为巴西的被联统国。」*
  - 潜在效果：
    - 所有拥有的省份：
      - 仅限于：
        - 大陆是欧洲
      - [[POR_葡萄牙]] 获得该省核心
    - 作为附庸国释放  [[POR_葡萄牙]]
    - [[POR_葡萄牙]]:
      - 改变政体为monarchy
      - 实行政府改革「独裁制」
      - Gets new missions
    - Make  [[POR_葡萄牙]] a junior partner in a personal union
  - 潜在效果：
    - 全球所有省份：
      - 仅限于：
        - 大陆是欧洲
        - 是我国的核心
      - [[POR_葡萄牙]] 获得该省核心
      - 巴西失去该省核心
- 失去 **2** 稳定度
- 失去 **25** 威望
- 如果：
  - 仅限于：
    - 该国**没有**自定义理念
  - 触发国家事件 **「新的国家传统和野心」**
- 设置国家 flag `changed_from_colonial_nation`
- 设置国家 flag `fled_to_brazil`

---

AI决议权重：

- Base weight: 1

## 决议

葡萄牙或巴西文化国家在启用特有的5级政府改革“征召兵制度”后，可解锁以下特殊决议：

### 征集征召兵

> 事件 ID: `por_raise_the_ordenancas`

这条信息可能已不适合当前版本，最后更新于1.35。

---

〈GovernmentName〉现在需要征集征召兵以保卫〈GetUsableName〉，抗击外国侵略者。

---

#### 潜在需求

- 拥有的政府类型包含：启用决议「征集征召兵」，允许我国从靠近首都的省份获取人力与水手。

#### 接受

- 处于战争中
- 至少满足之一：
  - 不是：
    - 国家 flag `raised_the_ordenancas` 已设置
  - 已拥有国家 flag `raised_the_ordenancas` 至少10年
- 至少满足之一：
  - 我国处于防御战争中
  - 支付 **50** 军事点数

---

#### 效果

- 清除国家 flag `raised_the_ordenancas`
- 设置国家 flag `raised_the_ordenancas`
- 如果：
  - 仅限于：
    - 我国处于防御战争中
- 否则：
  - 支付 **50** 军事点数
- 潜在效果：
  - 首都：
    - 保存事件目标名为 `capital_province`
    - All provinces in this region:
      - 仅限于：
        - 我国拥有该省份
        - 不是：
          - 与事件目标省份 `capital_province` 距离大于 50
      - 设置省份 flag `ordencas_province_flag`
  - 获得 **1** years of 人力 income from provinces which fulfill the following conditions:
    - 省份 flag `ordencas_province_flag` 已设置
  -
    ```
    add_years_of_owned_provinces_sailors
    ```
    -
      ```
      years = 1
      ```
    -
      ```
      trigger
      ```
      - 省份 flag `ordencas_province_flag` 已设置
  - 所有拥有的省份：
    - 仅限于：
      - 省份 flag `ordencas_province_flag` 已设置
    - 清除省份 flag `ordencas_province_flag`
- 失去 **2** 厌战度

---

AI决议权重：

- 基础权重：1

## 策略

了解巴西不错的玩法？
+[来写点东西](https://www.eu4cn.com/index.php?title=%E5%B7%B4%E8%A5%BF&action=edit)帮助其他玩家吧！
请记得参考编辑规范。

## 参考资料

**殖民区域可成立国家**

**加拿大**：[[CAN_加拿大]]  [[QUE_魁北克]]

**东美洲**：[[FLO_佛罗里达]]  [[USA_美利坚]]  [[VRM_佛蒙特]]

**加勒比**：[[CUB_古巴]]  [[HAT_海地]]  [[地区-西印度群岛]]

**路易斯安那**：[[ILI_伊利诺伊]]  [[LOU_路易斯安那]]

**墨西哥**：[[MEX_墨西哥]]  [[TEX_得克萨斯]]  [[CAM_中美洲联邦]]

**卡斯卡迪亚**：[[ALA_阿拉斯加]]  [[CSC_卡斯卡迪亚]]

**加利福尼亚**：[[CAL_加利福尼亚]]  [[SNA_索诺拉]]

**巴西**：巴西

**哥伦比亚**：[[COL_哥伦比亚]]  [[VNZ_委内瑞拉]]

**秘鲁**：[[PEU_秘鲁]]

**拉普拉塔**：[[CHL_智利]]  [[LAP_拉普拉塔]]  [[PRG_巴拉圭]]

**澳大利亚**：[[AUS_澳大利亚]]  [[NZL_西兰蒂亚]]  [[AOT_奥特亚罗瓦]]

**国家玩法策略索引**

**南美北部**：[[CAB_加勒比]]  [[ARW_阿拉瓦克]]  [[MCA_穆伊斯卡]]

**安第斯山区**：[[INC_印加]]  [[CUS_库斯科]]  [[CRA_查卡|基多]]  [[CHM_奇穆]]  [[CRA_查卡]]

**南美东部**：[[TPQ_图皮尼金]]  [[TUA_塔普亚]]

**南美南部**：[[CUA_查鲁亚]]  [[GUA_瓜拉尼]]  [[MPC_马普切]]

**前殖民领国家**：巴西  [[COL_哥伦比亚]]  [[LAP_拉普拉塔]]

**北非**：[[MOR_摩洛哥]]  [[TET_得土安]]  [[SLE_塞拉]]  [[ALG_阿尔及尔]]  [[TUN_突尼斯]]  [[MZB_姆扎卜]]  [[MAM_马穆鲁克]]  [[EGY_埃及]]

**东非**：[[NBI_努比亚]]  [[ETH_埃塞俄比亚]]  [[BTI_塞米恩]]  [[KAF_咖法]]  [[AKS_阿克苏姆]]  [[ADA_阿达尔]]  [[AJU_阿朱兰]]  [[SOM_索马里]]

**中非**：[[BUG_布干达]]  [[KIT_基塔拉]]

**东南非**：[[ZAN_基尔瓦]]  [[MRA_马拉维]]  [[ZIM_穆塔帕]]  [[RZW_布图阿]]  [[ZUL_祖鲁]]  [[MIR_梅里纳]]  [[SKA_萨卡拉瓦]]  [[LIB_利贝塔蒂亚]]

**西非**：[[JOL_卓洛夫]]  [[FUL_富洛]]  [[MAL_马里]]  [[SON_桑海]]  [[MSI_莫西]]  [[DAH_达荷美]]  [[BEN_贝宁]]  [[OYO_奥约]]  [[HAU_豪萨]]  [[SOK_索科托]]  [[KBO_卡奈姆-博尔努]]  [[AIR_阿伊尔]]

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

**澳大利亚**：[[TIW_提维]]  [[LAR_拉拉基亚]]  [[EOR_约拉]]  [[GMI_卡米勒罗伊]]  [[KAU_高纳]]  [[PLW_帕拉瓦]]

**南太平洋**：[[AOT_奥特亚罗瓦]]  [[TOG_汤加]]  [[SAM_萨摩亚]]  [[VIT_斐济]]

**北太平洋**：[[UHW_夏威夷]]

**前殖民领国家**：[[AUS_澳大利亚]]  [[NZL_西兰蒂亚]]

NewPP limit report Cached time: 20240527042512 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 5.971 seconds Real time usage: 26.449 seconds Preprocessor visited node count: 26098/1000000 Post‐expand include size: 472908/2097152 bytes Template argument size: 130232/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 155174/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 23288.973 1 -total 73.08% 17018.674 2 Template:Navbox 69.20% 16114.946 1 Template:Country_navbox 49.71% 11577.874 52 Template:Navboxgroup 48.38% 11266.674 343 Template:Country_navbox/country 48.16% 11215.491 357 Template:Flag 19.16% 4463.218 1 Template:Country_navbox/Europe 16.35% 3807.894 1 Template:Version 9.94% 2314.267 1 Template:Country_navbox/Asia 5.56% 1294.630 1 Template:Country_navbox/North_America   Saved in parser cache with key wiki-wiki_:pcache:idhash:2992-0!canonical!zh and timestamp 20240527042445 and revision id 101759.
