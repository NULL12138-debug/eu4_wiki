---
type: 模组
title: Europa_Universalis_IV_to_Victoria_II_Converter
version_scope: 全版本
sources:
  - path: raw/wiki_md/09_模组与修改/Europa_Universalis_IV_to_Victoria_II_Converter.md
    lines: 1-587
confidence: high
last_compiled: 2026-11-22
en: Europa_Universalis_IV_to_Victoria_II_Converter
---

# Europa Universalis IV to Victoria II Converter

The EU4 to Vic2 converter is a tool that takes a Europa Universalis 4 save and generates a Victoria 2 scenario from it. It can be downloaded from [this forum thread](https://forum.paradoxplaza.com/forum/index.php?threads/973026) or from [Steam](http://steamcommunity.com/sharedfiles/filedetails/?id=392447667).

## Versions

A list of version and their changes will go here.

## FAQ

Q: Can this be used on Mac or Linux?
A: Not at this time, sadly. While the code should be easily portable, we do not have any Mac or Linux developers to actually build the converters on those platforms. If you know any who would be willing to help, we would love their assistance!

Q: Does the converter work with the latest version of Europa Universalis?
A: The last version of the converter, the 1.0G, works with patch 1.22.

Q: I have an ironman save. Can it be converted?
A: Yes! But you need to convert it to a non-ironman save. Unfortunately, the method to do so changes frequently and the converter team have stopped researching how to do so. You will need to find help elsewhere to de-ironman your save.

Q: I loaded my mod, but nothing changed. What's wrong?
A: You probably placed the mod in the My Documents mod folder. It needs to go in the Vic2 install location's mod folder. Alternately, you don't have AHD of HoD. The converter doesn't support non-HoD Vic2 (though it might work anyway), and vanilla Vic2's mod folder doesn't work at all. If you really want to try, you'll have to make a copy of your game install and copy the mod on top of the copy. But really, do yourself a favor and get AHD and HoD.

Q: Vic2 is crashing at converting history. What do I do?
A: Try going into the mod and deleting history/units. If it now loads, likely a navy got placed badly. Open up log.txt and search for warnings. If any mention whitelisting and blacklisting, open port_blacklist.txt and add the provinces in the warnings to file file. Save it and reconvert. Repeat checking for the warnings and adding the provinces until there are no more warnings. You should now get a working mod. Make sure to inform the team of any provinces you had to add so we can include them in future releases.

Q: Vic2 is crashing at Initializing Maplogic. What do I do?
A: Clear your map cache by deleting the cache folder inside ".../victoria 2/map/" in both My Documents and the Victoria 2 install location.

Q: Vic2's map is all blue. What do I do?
A: Clear your map cache by deleting the cache folder inside ".../victoria 2/map/" in both My Documents and the Victoria 2 install location.

Q: The converter crashes after no time with no errors and no log.txt (when running through the frontend). What went wrong?
A: You may need to install this if you are not on Windows 10: [https://support.microsoft.com/en-us/kb/2999226](https://support.microsoft.com/en-us/kb/2999226)

Q: The converter says my save is compressed. What do I do?
A: You'll need to save it again in EU4. When you do, the save dialog has an option to compress the save. Make sure it is not selected.

Q: The converter says my save is ironman. What do I do?
A: You will need to convert your save to a non-ironman save. Unfortunately, the method to do so changes frequently and the converter team have stopped researching how to do so. You will need to find help elsewhere to de-ironman your save..

Q: How can I customize my game after converting?
A: Use the guide in after_converting.txt in the converter subdirectory.

## Helping with development

V2 Modders - We're going to need your expertise in generating things, fixing bugs, etc.

Programmers - We always need more programmers. If you give me your GitHub username, I'll follow you. But you can always fork and get right to work.

Everyone - Review the existing mappings. We can post the existing ones here, or I can give you repository access.
Do some thread archaeology to find the details of the EU3 to V2 Converter (and why we did things how we did)
Discuss various conversion mechanics
Invite as many programmers as you know to help out

## Conversion details

This section details how the converter handles various items. More information will be added in time.

### Configuration Options

These options are best set in the frontend, but the descriptions there are somewhat short and potentially cryptic. And every so often, it is useful to set them manually by editing configuration.txt and then running the converter manually. Here is some more detail on the different options.

**Feature**：Status

#### Europa Universalis 4 Directory

A path on your computer where Europa Universalis 4 is installed. The converter uses this to look up the various localisations, country colors, the military unit strengths, the continents, the cultures, the religions, the regions, and the colonial regions.

It will typically be in the Steam folder, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.

```
   EU4directory = "C:\Program Files (x86)\Steam\SteamApps\common\Europa Universalis IV"
```

Europa Universalis 4 Documents Directory

A path on your computer where Europa Universalis 4 keeps temporary files. It is used to look up needed mods.

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.

```
   EU4DocumentsDirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Europa Universalis IV"
```

Crusader Kings 2 export directory

A path on your computer where Crusader Kings 2 keeps exported games. It is used to look up needed mods. If the game was not a CK2->EU4 conversion game, this does not need to be set.

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.

```
   CK2ExportDirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Crusader Kings II\eu4_export\mod"
```

#### Victoria 2 directory

A path on your computer where Victoria 2 is installed. It isused to look up a great many items for the converter.

If Victoria 2 was installed from Steam, it will typically be in the Steam folder, and the frontend should find it automatically. If Victoria 2 was not installed from Steam, it will be wherever the game was installed, and the frontend will need to be shown where it is. When properly set in the configurations file, it should look something like the following.

```
   V2directory = "D:\Paradox Interactive\Victoria 2"
```

#### Victoria 2 Documents directory

A path on your computer where Victoria 2 keeps temporary files. It is used to look up province adjacencies.

It will typically be in My Documents, and the frontend should find it automatically. When properly set in the configurations file, it should look something like the following.

```
   V2Documentsdirectory = "C:\Users\Stephen\Documents\Paradox Interactive\Victoria II"
```

#### Victoria 2 Mod Directory

Used by the frontend to copy the converted mod so that you don't have to. Note that while Victoria 2 may have created a mod directory under My Documents, this needs to be set to the mod directory under the Victoria 2 install location.

This setting does not get saved to configuration.txt.

#### Converter .exe

Used by the frontend to start the converter. It should be set automatically.

This setting does not get saved to configuration.txt.

#### Save game

Used to instruct the frontend on which game to convert. It must contain the full path and the save game itself. If the EU4 Documents Directory has been set properly, the browse button should easily lead you to the save.

This setting does not get saved to configuration.txt.

#### Vic2 Game Type

What version of Vic2 to convert to. Note that while many options are listed, only the HOD option is currently fully supported. HoD_NNM will hopefully be supported in the future, but Vanilla Vic2 and AHD will likely never be supported.

When properly set in the configurations file, this setting should look something like the following.

```
   V2gametype = "HOD"
```

#### Start Date

The date on which the Vic2 game is to start. The default is January first 1836. Note that setting this to January first 1835 or before will, in all likelyhood, crash Victoria 2! Though with more modding, that could be a valid option.

When properly set in the configurations file, this setting should look something like the following.

```
   start_date = 1836.1.1
```

#### Reset Provinces

Provinces that are marked as 'resettable' in the province mappings will be reset to the vanilla Victoria 2 state. Most often used for 'decolonizing' western Africa.

When properly set in the configurations file, this setting should look something like the following.

```
   resetProvinces = "no"
```

#### Max Literacy

The maximum literacy a nation will start with. If a nation would otherwise convert with higher literacy, it will be capped to this value. The default is 100%. Note that setting this to less than 10% will begin to cause counter-intuitive behavior. See the literacy section for more information.

This setting is in decimal notation, from 0.0 to 1.0. This matches how Victoria 2 stores literacy internally.

When properly set in the configurations file, this setting should look something like the following.

```
   max_literacy = 1.0
```

Remove type/Types of Landless Nations to Remove

Which landless nations to remove. The possible options are

- None - all EU4 cores will be converted to Vic2. Nations that have no provinces and no cores will not be converted.
- Dead - if a nation has no cores on provinces that share its primary culture, all of its cores will be removed and it will not be converted.
- All - any nation with no provinces will have all of its cores removed, and will not be converted.

The converter's method of handling landless nations is probably out of date given the differences in culture conversion between EU3 and EU4, and how cores fade over time in EU4. For that matter, we don't need to worry about converting too many nations as we did for most of EU3->Vic2's life. So it unlikely you will need to change this option from None, and it may be removed in future version of the converter.

When properly set in the configurations file, this setting should look something like the following.

```
   Removetype = "none"
```

#### Liberty Desire Threshold

Colonies with liberty desire above this value will convert as satellites of their overlord. Colonies with liberty desire below this value will be absorbed on conversion, but cores will remain. The default is 100%, meaning colonies are always absorbed.

This is set from 0 to 100, to match how EU4 stores liberty desire. However, it has been reported that the converter does not calculate liberty desire properly, so even if this setting is changed, all colonial nations may be absorbed during conversion.

When properly set in the configurations file, this setting should look something like the following.

```
   libertyThreshold = 100
```

#### Convert pop totals

Whether or not the total population in a province should be determined from the EU4 game. By default, the total population in each province is unchanged from default Victoria 2 (though the culture, religion, and jobs of all the pops will be changed). If this is set to yes, then the pops will be moved throughout the world based on a number of factors. See the pop totals section for more details.

When properly set in the configurations file, this setting should look something like the following.

```
   convertPopTotals = "no"
```

*Relevant Links*
[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19416082) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19417077) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19417226) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19417262) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19422831)

### General Conversion Topics

#### Religions
- **Status**
  - Religions are relevant two places in Victoria 2: as the primary religions of nations, and as the religions of pops. The nuances of pops' religions is further discussed in the pops culture and religions section and in the minority pops section. But in both cases, an EU4 religion must become a Victoria 2 religion. These are simply mapped from one to the other, with the occasional extra condition. The mappings are in religionMap.txt in the converter directory. As well, many religions have been added to the converter for a better transition. They have new icons, but some are missing localisations.
- **Relevant Links**
  - [1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/#post-15917903) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/#post-15917947) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-2#post-16106314) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-2#post-16123875) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-46#post-17437229) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-46#post-17440680) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-52#post-17625386) [8](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-53#post-17659444) [9](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-70#post-18039580) [10](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-74#post-18157079) [11](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645391) [12](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645471) [13](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645565) [14](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18646710) [15](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18653376) [16](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-112#post-18786788) [17](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-123#post-18940119) [18](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-146#post-19753404)
#### Cultures
- **Status**
  - Cultures are relevant two places in Victoria 2: as the primary or accepted cultures of nations, and as the cultures of pops. The nuances of pops' cultures is further discussed in the pops culture and religions section and the minority pops section. But in both cases, an EU4 culture must become a Victoria 2 culture. These are simply mapped from one to the other, with the occasional extra condition. The mappings are in cultureMap.txt. As well, several cultures have been added to the culture for a smoother transition.
- **Relevant Links**
  - [1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-2#post-16123875) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-2#post-16124215) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-2#post-16124256) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-3#post-16124614) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-3#post-16124972) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-3#post-16125116) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-3#post-16125202) [8](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-3#post-16126136) [9](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-7#post-16501242) [10](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-7#post-16502487) [11](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-21#post-17025583) [12](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-35#post-17303774) [13](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-36#post-17308781) [14](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-33#post-17271630) [15](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgz0h6f) [16](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgz0h6f) [17](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgz2euw) [18](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgyg7gw) [19](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgyhv6y) [20](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgz2jr4) [21](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgyltkr) [22](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgyql0y) [23](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgz18jh) [24](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgzdixc) [25](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgzhyzr) [26](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgza9xt) [27](http://www.reddit.com/r/paradoxplaza/comments/23m6ju/eu4_to_v2_converter_help_needed_culture_mappings/cgzclma) [28](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-39#post-17354960) [29](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-39#post-17355088) [30](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-42#post-17394236) [31](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-60#post-17798515) [32](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-66#post-17934163) [33](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-66#post-17934346) [34](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-75#post-18170420) [35](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-76#post-18174869) [36](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-76#post-18174927) [37](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-76#post-18175608) [38](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-76#post-18175804) [39](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18181631) [40](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18183857) [41](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18186749) [42](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18188109) [43](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18193899) [44](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18196826) [45](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18197025) [46](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18197045) [47](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-77#post-18198272) [48](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-78#post-18258313) [49](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-78#post-18260083) [50](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-78#post-18264510) [51](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-79#post-18277912) [52](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-79#post-18295400) [53](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-79#post-18296732) [54](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-79#post-18297572) [55](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-79#post-18297621) [56](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-80#post-18299125) [57](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-83#post-18399628) [58](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-83#post-18400001) [59](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18410792) [60](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18410971) [61](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18413898) [62](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18414069) [63](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18415669) [64](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18415731) [65](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18415793) [66](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18415885) [67](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18416327) [68](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18416478) [69](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18416763) [70](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18417878) [71](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18417941) [72](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-84#post-18417990) [73](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-85#post-18425080) [74](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645391) [75](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645471) [76](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18645565) [77](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-97#post-18646710) [78](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-98#post-18648072) [79](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-98#post-18648398) [80](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-98#post-18650494) [81](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18653376) [82](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18670949) [83](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18671091) [84](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18671158) [85](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18671207) [86](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18679245) [87](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18679688) [88](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18680691) [89](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18681655) [90](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-119#post-18901654) [91](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-119#post-18903093) [92](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-119#post-18904143) [93](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18904818) [94](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18904865) [95](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18906396) [96](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18906406) [97](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18906446) [98](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-120#post-18906885) [99](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-123#post-18940119) [100](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-123#post-18942677) [101](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-123#post-18945309) [102](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-124#post-18946742) [103](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-124#post-18955233) [104](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-126#post-18992204) [105](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-18996876) [106](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-18997993) [107](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-19001457) [108](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-19004274) [109](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-128#post-19035009) [110](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-146#post-19753404)
#### Start Date
- **Status**
  - The converted game starts in 1836, which leaves a fifteen year gap between EU4 and Vic2. Future updates might close that gap, if members of the community provide the needed modding changes for the converter to work between 1821 and 1836.
- **Relevant Links**
  - [1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-112#post-18794515) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-112#post-18794790) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-112#post-18795451)
#### Random World
- **Status**：EU4 Random world saves are fully supported, and convert just as you would expect.
- **Relevant Links**
  - [1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-19003603) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-19003698) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-19005127)
#### Random New World
- **Status**
  - Random New World games cannot be converted in a sensible way. They may convert if you try, but everything in the Americas would be a mess.

### Country Conversion

Feature

Status

Relevant Links

Capital

Capitals are directly converted from the EU4 capital location. If the converted capital somehow does not correspond with a province owned by the country in Vic2, Vic2 will automatically make the lowest-numbered province a capital.

As well, there are reports of capitals ending up in strange locations. If you observe this, please report it. If you are able to adjust the province mappings to keep this from happening, please provide those.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022)

Primary culture

Mapped directly, using the rules described in the culture conversion section.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830912)

Additional cultures

Mapped directly, using the rules described in the culture conversion section. If any vassals are absorbed, all of their accepted cultures and their primary culture will become accepted culture of the nation that absorbed them. For cultural unions, all cultures in the union will become additional cultures

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830912)

Religion

Mapped directly, using the rules described in the religion conversion section.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830912)

Plurality

Plurality is simply set to zero

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-132#post-19121497) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-132#post-19121833) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-133#post-19124118) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-133#post-19124136) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-134#post-19139588)

Prestige

Prestige comes from the score in EU4. The nation with the highest score gets 100 prestige, and all other nations get an amount of prestige proportional to that according to their scores.

Victoria 2 automatically assigns prestige for the prestige inventions unlocked at the start of the game.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-49#post-17548805)

Consciousness

Consciousness is set to zero at the point of conversion.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-55#post-17711574) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-55#post-17712439)

Technology

Tech conversion is based on the default V2 tech progression at the 1836 start.

There are three tech categories in EU4 and five in V2. Combinations of EU4 categories map to the V2 categories:
Army: Military + Admin
Navy: Military + Diplomacy
Commerce: Admin + Diplomacy
Culture: Diplomacy
Industry: Military + Admin + Diplomacy

Each nation's tech scores are calculated where the world's average level corresponds to zero and the highest tech level corresponds to 1. If this tech score is greater than or equal to level specified below, it gets the specified technology.

**Army**

| Technology | Required Score |
| --- | --- |
| Flintlock Rifles | -1.0 |
| Bronze Muzzle Loaded Artillery | -0.9 |
| Post-Napoleonic Army Doctrine | -0.2 |
| Army Command Principle | 0.2 |
| Military Staff System | 0.6 |
| Army Professionalism | 1.0 |

**Navy**

| Technology | Required Score |
| --- | --- |
| Post-Nelsonial Thought | 0 |
| The Command Principle | 0.036 |
| Clipper Design | 0.571 |
| Naval Design Bureaus | 0.571 |
| Alphabetic Flag Signalling | 0.571 |
| Battleship Column Doctrine | 0.857 |
| Steamers | 0.857 |
| Naval Professionalism | 1.0 |

**Commerce**

| Technology | Required Score |
| --- | --- |
| No Standard | Any |
| Guild Based Production | -0.777 |
| Private Banks | -0.555 |
| Early Classical Theory | -0.333 |
| Freedom of Trade | -0.277 |
| Stock Exchange | 0.333 |
| Ad Hoc Money Bill Printing | 0.777 |
| Market Structure | 0.777 |
| Late Classical Theory | 1.0 |

**Culture**

| Technology | Required Score |
| --- | --- |
| Classicism and Early Romanticism | Any |
| Late Enlightenment Philosophy | Any |
| Enlightenment Thought | -0.333 |
| Malthusian Thought | 0.333 |
| Introspectionism | 0.333 |
| Romanticism | 0.666 |

**Industry**

| Technology | Required Score |
| --- | --- |
| Water Wheel Powe | -1.0 |
| Publishing Industry | -0.714 |
| Mechanized Mining | -0.143 |
| Basic Chemistry | -0.143 |
| Practical Steam Engine | 0.143 |
| Experimental Railroad | 0.428 |
| Mechanical Production | 0.714 |
| Clean Coal | 1.0 |

As well, achieving certain idea levels count as Vic2 tech levels before the calculation happens. Each level of the idea (as well as taking the idea group) counts as the specified number of EU4 tech levels. This is defined in idea_effects.txt and can easily adjusted.

| Idea Group | Tech Affected | Amount Affected |
| --- | --- | --- |
| Offensive | Army | 0.25 |
| Defensive | Army | 0.10 |
| Trade | Commerce | 0.15 |
| Martime | Navy | 0.10 |
| Martime | Commerce | 0.10 |
| Quality | Army | 0.15 |
| Quality | Navy | 0.10 |
| Administrative | Industry | 0.15 |
| Humanist | Culture | 0.20 |
| Naval | Navy | 0.25 |

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-24#post-17090399) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-25#post-17109627) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18672860) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18675123) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18677606) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18679741) [8](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18680119) [9](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-138#post-19262443) [10](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-140#post-19288725) [11](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-142#post-19415641)

Literacy

Literacy is set on a per-country basis for accepted cultures. Non-accepted cultures receive the default literacy of 10%. It is possible to set a maximum literacy in the configuration file. The default maximum is 100%.

Literacy starts at 10%, and is adjusted by the following factors.

*Ideas*

Each of these ideas increases literacy by 10%:

- Level 3 of Innovative Ideas
- Level 4 of Innovative Ideas
- Level 2 of Religious Ideas
- Level 1 of Economic Ideas
- Level 2 of Economic Ideas
- Level 5 of Economic Ideas
- Level 6 of Administrative Ideas

*Religions*

The following religions get a 5% literacy boost:

- Protestant
- Reformed
- Confucianism

*Modifiers*

The following modifiers each give a 4% boost to literacy:

- The School Establishment Act
- Sunday Schools
- The Education Act
- Monastic Education System
- Western Embassy Mission

*Colleges*

Either the ratio of colleges to provinces or the number of colleges (whichever is greater) is directly added to literacy, with a maximum of a 20% bonus.

*Universities*

Each University gives a 10% boost to literacy.

*Tech Group*

Any country not in the Western, Eastern, Ottoman, or High American tech groups will have its literacy divided by ten.

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-26#post-17116144) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-26#post-17117160) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-27#post-17153932) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-27#post-17155898) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-27#post-17155924) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-28#post-17156630) [8](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-28#post-17156708) [9](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-29#post-17197404) [10](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-29#post-17197530) [11](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-29#post-17198827) [12](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-30#post-17205589) [13](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-30#post-17206496) [14](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-30#post-17207983) [15](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-30#post-17210644) [16](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18652850) [17](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18653000) [18](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18653020) [19](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-100#post-18653161) [20](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-101#post-18654470) [21](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-101#post-18654484) [22](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18676307) [23](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18676608) [24](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-103#post-18676608) [25](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18679245) [26](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18679688) [27](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18680691) [28](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18681655) [29](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18682698) [30](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18685465) [31](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18685578) [32](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18686647) [33](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-104#post-18687740) [34](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-109#post-18760412) [35](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-116#post-18842008) [36](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-117#post-18863813) [37](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-126#post-18992204) [38](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-127#post-18996876) [39](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-138#post-19248048) [40](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-138#post-19252424) [41](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-140#post-19289905) [42](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19448049) [43](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19450905) [44](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-143#post-19451049) [45](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-147#post-19764055)

National Values

Each nation calculates scores towards Order, Equality, and Liberty. The nations are sorted according to the values of these scores. The first five nations with equality as their highest score get the equality national value. Of the remaining nations, the first twenty with a higher liberty score than an order score get the liberty national value. The remaining nations get the order national value.

The national value scores are derived from the EU4 ideas. Taking an idea group adds or removes a point towards the respective value, each idea taken in the group does the same, and completing the group adds or removes one final point.

*Equality*

| Idea Group | Add or Remove |
| --- | --- |
| Aristocracy | Remove |
| Plutocracy | Add |
| Innovative | Add |
| Religious | Remove |
| Quantity | Add |

*Liberty*

| Idea Group | Add or Remove |
| --- | --- |
| Aristocracy | Remove |
| Plutocracy | Add |
| Spy | Remove |
| Administrative | Remove |

*Order*

| Idea Group | Add or Remove |
| --- | --- |
| Innovative | Remove |
| Religious | Add |
| Quality | Add |
| Quantity | Remove |

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830912) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-17#post-16896474) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-17#post-16898948) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-26#post-17116144) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-27#post-17154180) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-27#post-17155729) [8](http://www.reddit.com/r/paradoxplaza/comments/21oywg/eu4_to_v2_converter_national_idea/cgf5e9n) [9](http://www.reddit.com/r/paradoxplaza/comments/21oywg/eu4_to_v2_converter_national_idea/cgf5iz6) [10](http://www.reddit.com/r/paradoxplaza/comments/21oywg/eu4_to_v2_converter_national_idea/cgf5zbu) [11](http://www.reddit.com/r/paradoxplaza/comments/21oywg/eu4_to_v2_converter_national_idea/cgfarbm) [12](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-28#post-17164028) [13](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-28#post-17164600) [14](http://www.reddit.com/r/paradoxplaza/comments/21oywg/eu4_to_v2_converter_national_idea/cgf5zbu) [15](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-40#post-17360066) [16](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-42#post-17399613)

Social Reforms

Social reforms are not converted, and all nations start with no social reforms.

Political Reforms

Each reform is decided by a country's 'score' for that reform type. The score starts by looking at the upper house composition, which is rated from -1 (reactionaries and no liberals) to 1 (liberals and no reactionaries). This is multiplied by a constant, then added to another constant. See this table for the exact constants.

| Reform Type | Multiplicative Constant | Additive Constant |
| --- | --- | --- |
| Vote Franchise | 9.5 | 10 |
| Upper House Composition | 4.5 | 5 |
| Voting System | 3 | 4 |
| Public Meetings | 12 | 10.5 |
| Press Rights | 24 | 0 |
| Trade Unions | 1.0 | 0 |
| Political Parties | 2.0 | 0 |

So the voting franchise score is

```
   vote_franchise == (9.5 * Upper House Factor) + 10
```

For trade unions, this score is then multiplied by a constant determined by the (Victoria 2) government type.

| Government Type | Constant |
| --- | --- |
| absolute monarchy | 0.0 |
| democracy | 5.0 |
| presidential dictatorship | 1.0 |
| hms government | 2.0 |

Government type either adds a constant, multiplies by a constant, or sets the reform to a certain value.

| Government Type | Slavery | Vote Franchise | UH Composition | Voting System | Public Meetings | Press Rights | Trade Unions | Political Parties |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| absolute monarchy | + 0 | = -1 | = 0 | + 1 | + 2.5 | - 16 | + 0 | + 4 |  |
| democracy | + 0 | + 0 | - 5 | - 1 | = 20 | * 10000000 | - 0.26 | + 1.0 |  |
| presidential dictatorship | + 0 | = -1 | = 0 | - 2 | + 2.5 | + 2 | * 10000000 | + 0.14 | - 4.0 |
| hms government | + 0 | + 0 | + 0 | + 1 | = 20 | + 8 | + 0.14 | + 1.5 |  |

Finally, this score is compared to various numbers to see which reform applies.

| Vote Franchise Option | Required Score |
| --- | --- |
| universal voting | 20 |
| universal weighted voting | 15 |
| wealth voting | 10 |
| wealth weighted voting | 5 |
| landed voting | 0 |
| none voting |  |

| Upper House Option | Required Score |
| --- | --- |
| population equal weight | 10 |
| state equal weight | 5 |
| appointed | 0 |
| party appointed |  |

| Voting System Option | Required Score |
| --- | --- |
| proportional representation | 10 |
| jefferson method | 5 |
| first past the post | 0 |

| Public Meetings Option | Required Score |
| --- | --- |
| yes meeting | 10 |
| no meeting |  |

| Press Rights Option | Required Score |
| --- | --- |
| free press | 8 |
| censored press | -8 |
| state press |  |

| Trade Unions Option | Required Score |
| --- | --- |
| all trade unions | 1 |
| non-socialist | 0.01 |
| no trade unions |  |

| Political Parties Options | Required Score |
| --- | --- |
| non-secret ballots | 0 |
| gerrymandering | -0.66 |
| harassment | -0.75 |
| underground parties |  |

Uncivilized Nation Reforms

Unicvilized nation reforms are based on the nation's tech group. Different tech groups give varying levels of reform progress, and this progress is placed into reforms. Reforms are selected based on the focus into either admin tech or military tech, and leftover reform progress is used wherever it can be.

| Tech Group | Reform Progress |
| --- | --- |
| Sub-Saharan | 20% |
| Nomad | 30% |
| Chinese | 36% |
| Indian | 40% |
| Muslim | 44% |

[1](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-15#post-16830022) [2](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-17#post-16896474) [3](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-26#post-17116144) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-28#post-17157837) [4](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17403818) [5](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17403857) [6](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17403888) [7](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17403913) [8](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17404098) [9](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17404199) [10](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17404435)) [11](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-43#post-17404785) [12](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17404909)) [13](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17405767) [14](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17408630) [15](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17410263) [16](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17410353) [17](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17410433) [18](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-44#post-17417689) [19](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-45#post-17432870) [20](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-45#post-17432938) [21](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-46#post-17439295) [22](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-47#post-17444374) [23](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-47#post-17444548) [24](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-47#post-17444696) [25](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-47#post-17444782) [26](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-51#post-17594191) [27](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-51#post-17615270) [28](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-52#post-17625093) [29](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-52#post-17637073) [30](https://forum.paradoxplaza.com/forum/index.php?threads/707362/page-102#post-18670756)

NewPP limit report Cached time: 20240527215751 Cache expiry: 86400 Reduced expiry: false Complications: [show‐toc] CPU time usage: 1.114 seconds Real time usage: 4.713 seconds Preprocessor visited node count: 166/1000000 Post‐expand include size: 149/2097152 bytes Template argument size: 8/2097152 bytes Highest expansion depth: 6/100 Expensive parser function count: 0/100 Unstrip recursion depth: 0/20 Unstrip post‐expand size: 0/5000000 bytes   Transclusion expansion time report (%,ms,calls,template) 100.00% 3732.614 1 Template:Version 100.00% 3732.614 1 -total   Saved in parser cache with key wiki-wiki_:pcache:idhash:1259-0!canonical!zh and timestamp 20240527215747 and revision id 61379.
