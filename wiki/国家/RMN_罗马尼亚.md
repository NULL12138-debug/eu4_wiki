---
type: 国家
title: 罗马尼亚
version_scope: 1.30+
sources:
  - path: raw/wiki_md/02_国家/罗马尼亚.md
    lines: 1-299
confidence: low
last_compiled: 2026-11-22
tag: RMN
en: Romania
---

# 罗马尼亚

![Romania.png](../../images/thumb/8/8f/Romania.png/330px-Romania.png)

**罗马尼亚**

**政府等级**：王国

**主流文化**：罗马尼亚（喀尔巴阡）

**首都**：特尔戈维什泰（Tîrgoviste） [161]

**政体**：封建贵族制

**国教**：东正教

**科技组**：东欧科技组

## 罗马尼亚的理念

---

**传统**

**+5%** 训练度
**+2** 正统信仰容忍度

---

**野心**

**+25%** 关系改善

---

**理念**

**灵活募兵**

- **+20%** 人力恢复速度

---

**熟练的指挥官**

- **+1** 陆军将领机动

---

**焦土政策**

- **+1** 敌军损耗

---

**拉丁孤岛**

- **+1** 每年正统性
- **+0.3** 每年共和传统
- **+1** 每年奉献度
- **+1** 每年贤能值
- **+1** 每年游牧团结

---

**农民士兵**

- **+10%** 全国人力修正
- **−10%** 步兵花费

---

**法纳尔贸易商**

- **+15%** 全局贸易竞争力

---

**法纳尔税收制度**

- **+10%** 国家税收

**罗马尼亚**（英文：**Romania**）是一个位于东欧的[[机制-可成立国家]]。任意以罗马尼亚为主流文化的国家都可以成立它；如果不转换文化的话，只有  [[MOL_摩尔达维亚]]或  [[WAL_瓦拉几亚]]符合要求。（历史上的罗马尼亚王国也是由这两个国家合并而来）罗马尼亚的位置可谓是岌岌可危，因为邻国就是  [[TUR_奥斯曼]]和  [[HUN_匈牙利]]。

## 任务

- **主条目：[[任务-RMN_罗马尼亚]]**

罗马尼亚可以使用罗马尼亚任务。

## 成立国家

出处请见/Europa Universalis IV/decisions/RomanianNation.txt。

### 成立罗马尼亚

> 事件 ID: `romanian_nation`

这条信息可能已不适合当前版本，最后更新于1.30。

---

罗马帝国最后的遗迹也已被磨灭，尽管很多国家宣称他们是帝国皇冠的继承人，但我们才是罗马的真正子孙，我们将进入一个新的繁荣时代。我们是罗马尼亚人，罗马之子！

---

#### 潜在需求

- 使用一般或历史国家
-
  ```
  was_never_end_game_tag_trigger = yes
  ```
- 不是：
  - 国家 flag `formed_romania_flag` 已设置
- 至少满足之一：
  - 由玩家控制
  - **不**在使用自定义国家
- 不是：
  - 是  [[机制-神圣罗马帝国]]
- 不是：
  - 是  [[机制-教宗国]]
- 不是：
  - 存在  罗马尼亚
- 主流文化是罗马尼亚
- **不**是殖民领
- 至少满足之一：
  - **不**是前殖民领国家
  - 全部：
    - 是前殖民领国家
    - 由玩家控制

#### 接受

- 是独立国家或是朝贡国
- **不**是草原游牧
- **未**处于战争中
- 不是：
  - 存在  [[BYZ_拜占庭]]
- 拥有核心省份毛罗什
- 拥有核心省份锡利斯特拉
- 拥有核心省份奥尔特尼亚
- 拥有核心省份特尔戈维什泰
- 拥有核心省份苏恰瓦
- 拥有核心省份比萨拉比亚

---

#### 效果

- 国家成为  罗马尼亚
- 除非是选帝侯或帝国皇帝，否则全部省份退出神圣罗马帝国
-
  ```
  swap_non_generic_missions = yes
  ```
- 如果：
  - 仅限于：
    - 不是：
      - 政府等级至少为 王国或 帝国
  - 设置政府等级为 王国
- 随机一个拥有的省份：
  - 获得 **1** 基础税收
- 获得国家修正 **「加强中央集权」** 持续 7300 天，并给予以下效果：
  - **−0.05** 月度自治度变化
  - **+1** 全国叛乱
- 获得 **25** 威望
- 如果：
  - 仅限于：
    -
      ```
      has_custom_ideas = no
      ```
  - 触发国家事件 **「新的国家传统和野心」**
- 设置国家 flag `formed_romania_flag`

---

AI decision factors:

- 基础权重：1

![要成立罗马尼亚必须拥有所有深蓝色省份且为核心。](../../images/e/e9/Formromania.png)

![要成立罗马尼亚必须拥有所有深蓝色省份且为核心。](../../images/e/e9/Formromania.png)

## 策略

- **主条目：[[WAL_瓦拉几亚#策略|瓦拉几亚#策略]]、[[MOL_摩尔达维亚#策略|摩尔达维亚#策略]]**

## 成就

![Dracula's Revenge.png](../../images/0/06/Dracula's_Revenge.png)

Dracula's Revenge

[[成就-德古拉的复仇]]

用瓦拉几亚或摩尔达维亚开局，成立罗马尼亚，且本国或附属国拥有整个巴尔干半岛。

## 参考资料

视频战报

- 恋爱到休克：[https://www.bilibili.com/video/BV1cp4y1v7EU](https://www.bilibili.com/video/BV1cp4y1v7EU)

**国家玩法策略索引**

**伊比利亚**：[[POR_葡萄牙]]  [[CAS_卡斯蒂利亚]]  [[ARA_阿拉贡]]  [[NAV_纳瓦拉]]  [[ASU_阿斯图里亚斯]]  [[SPA_西班牙]]  [[GRA_格拉纳达]]  [[ADU_安达卢西亚]]

**法兰西**：[[FRA_法兰西]]  [[BUR_勃艮第]]  [[PRO_普罗旺斯]]  [[BRI_布列塔尼]]  [[ORL_奥尔良]]

**低地**：[[NED_尼德兰]]  [[HOL_荷兰]]  [[BRB_布拉班特]]  [[UTR_乌得勒支]]

**不列颠**：[[ENG_英格兰]]  [[SCO_苏格兰]]  [[NOL_诺森伯兰]]  [[CRN_康沃尔]]  [[GBR_大不列颠]]  [[AVE_安茹王国]]  [[IRE_爱尔兰]]

**北欧及波罗的**：[[DAN_丹麦]]  [[SWE_瑞典]]  [[NOR_挪威]]  [[GOT_哥得兰]]  [[FIN_芬兰]]  [斯堪的纳维亚](https://www.eu4cn.com/wiki/%E6%96%AF%E5%A0%AA%E7%9A%84%E7%BA%B3%E7%BB%B4%E4%BA%9A)  [条顿骑士团](https://www.eu4cn.com/wiki/%E6%9D%A1%E9%A1%BF%E9%AA%91%E5%A3%AB%E5%9B%A2)  [[LIV_利沃尼亚骑士团]]  [里加](https://www.eu4cn.com/wiki/%E9%87%8C%E5%8A%A0)  [[PRU_普鲁士]]  [[LVA_利沃尼亚]]

**中欧**：[[POL_波兰]]  [[LIT_立陶宛]]  [[PLC_波兰立陶宛联邦]]  [[HUN_匈牙利]]  [[WAL_瓦拉几亚]]  [[MOL_摩尔达维亚]]  罗马尼亚

**北德意志**：[[KOL_科隆]]  [[TRI_特里尔]]  [[MAI_美因茨]]  [[HES_黑森]]  [[BRU_不伦瑞克]]  [[DTT_迪特马尔申]]  [[HSA_吕贝克]]  [[BRA_勃兰登堡]]  [[SAX_萨克森]]  [[BOH_波希米亚]]  [[WES_威斯特伐利亚]]  [[HAN_汉诺威]]  [[POM_波美拉尼亚]]  [[PRU_普鲁士]]  [[GER_德意志]]

**南德意志**：[[HAB_奥地利]]  [[LBV_兰茨胡特]]  [[WBG_维尔茨堡]]  [[ANS_安斯巴赫]]  [[ROT_罗滕堡]]  [[PAL_普法尔茨]]  [[WUR_符腾堡]]  [[SWI_瑞士]]  [[BAV_巴伐利亚]]  [[FKN_法兰克尼亚]]  [[SWA_施瓦本]]  [[机制-神圣罗马帝国]]

**意大利**：[[SAV_萨伏依]]  [[MFA_蒙费拉托]]  [[SZO_萨卢佐]]  [[GEN_热那亚]]  [[MLO_米兰]]  [[VEN_威尼斯]]  [[LAN_佛罗伦萨]]  [[机制-教宗国]]  [[NAP_那不勒斯]]  [[ITA_意大利]]  [[SPI_撒丁-皮埃蒙特]]  [[TTS_两西西里]]  [[ROM_罗马帝国]]

**巴尔干及安纳托利亚**：[[CRO_克罗地亚]]  [[RAG_拉古萨]]  [[SER_塞尔维亚]]  [[ALB_阿尔巴尼亚]]  [[BYZ_拜占庭]]  [[TUR_奥斯曼]]  [[KAR_卡拉曼]]  [[CND_詹达尔]]  [[TRE_特拉比松]]  [[EPI_伊庇鲁斯]]  [[机制-医院骑士团]]  [[CYP_塞浦路斯]]  [[DAL_达尔马提亚]]  [[BUL_保加利亚]]  [[GRE_希腊]]  [[RUM_罗姆]]  [[LAE_拉丁帝国]]

**东欧**：[[MOS_莫斯科]]  [[NOV_诺夫哥罗德]]  [[RYA_梁赞]]  [[TVE_特维尔]]  [[PRM_彼尔姆]]  [[CHR_切尔尼戈夫]]  [[ZAZ_扎波罗热]]  [[FEO_狄奥多罗]]  [[CRI_克里米亚]]  [[GOL_大帐]]  [[KAZ_喀山]]  [[GEO_格鲁吉亚]]  [[RUS_俄罗斯]]  [[UKR_鲁塞尼亚]]  [[GLH_金帐]]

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

NewPP limit report Cached time: 20240528050314 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 5.263 seconds Real time usage: 38.947 seconds Preprocessor visited node count: 21513/1000000 Post‐expand include size: 402662/2097152 bytes Template argument size: 96978/2097152 bytes Highest expansion depth: 17/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 153746/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 35019.153 1 -total 80.11% 28054.000 1 Template:Country_navbox 80.01% 28017.778 1 Template:Navbox 51.36% 17987.263 40 Template:Navboxgroup 50.00% 17509.145 316 Template:Country_navbox/country 49.82% 17446.174 325 Template:Flag 20.75% 7267.752 1 Template:Country_navbox/Europe 13.84% 4845.751 1 Template:Country_navbox/Asia 13.66% 4784.331 1 Template:Version 7.43% 2603.303 1 Template:Country_navbox/North_America   Saved in parser cache with key wiki-wiki_:pcache:idhash:6328-0!canonical!zh and timestamp 20240528050235 and revision id 78377.
