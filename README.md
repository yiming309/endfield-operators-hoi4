# 终末地全干员 · 将领与内阁

> **当前版本：1.1（天兆之国 & 哈布斯堡的黄昏双适配 + 阵营工业企业 + 正统终末地工业档案 UI 重制）**。适配原因与验证见 [1.1适配说明.md](1.1适配说明.md)。

包含 **38 名干员**（新增 **南契**、**华法琳** 两位陆军顾问）与 **9 大终末地阵营政府工业企业**（`industrial_concern`，各含 I/II/III 三档升级）。

| 岗位 | 人数 | 组成 |
|---|---:|---|
| 政府顾问 | 6 | 佩丽卡、洛茜、祀、梨诺、米米诺、赛希 |
| 陆军顾问 | 8 | 南契、华法琳、明河、弭弗、别礼、莱万汀、黎风、余烬 |
| 海军顾问 | 6 | 阿列什、昼雪、小刻、诀、萤石、噗切娜 |
| 空军顾问 | 6 | 提弗洛斯、汤汤、艾维文娜、洁尔佩塔、狼卫、埃特拉 |
| 总司令 | 6 | 管理员、骏卫、庄方宜、秋栗、卡缪、陈千语 |
| 理论家 | 6 | 伊冯、艾尔黛拉、大潘、安塔尔、弧光、卡契尔 |

## 获取方式

- 每名干员：**0 PP** 招募为将领；**50 PP** 解锁对应的“XX顾问资质”；任用该内阁角色 **100 PP**（角色自身的 cost）。
- 佩丽卡完全并入主名册：0 PP 招募、50 PP 解锁政府顾问资质、100 PP 任用；和其余 35 人使用同一套主名册分类。
- 只添加该干员对应的一个内阁槽位；不加其他槽位，不加 `field_marshal` 角色，不写晋升决议。
- 元帅晋升走原版机制；`on_army_leader_promoted` 只补回可能丢失的特质。
- 所有决议 `is_ai = no`、`ai_will_do = 0`，只有玩家可用。

## 启动器本地测试（已安装）

- 已安装到本机启动器可见目录：
  - `%USERPROFILE%\Documents\Paradox Interactive\Hearts of Iron IV\mod\endfield_operators\`
  - `%USERPROFILE%\Documents\Paradox Interactive\Hearts of Iron IV\mod\endfield_operators.mod`
- 启动器显示名称：**终末地全干员：将领与内阁**。打开/重启启动器后加入播放集即可。
- 包根目录已有 `descriptor.mod` 和 `thumbnail.png`；`launcher/endfield_operators.mod` 是本地 `.mod` 文件模板。
- **本包不依赖特定国家 tag，也不依赖主 mod。1.1 在描述文件中声明了对《【OMEGA】Celestialreich：天兆之国》与《哈布斯堡的黄昏（The Habsburg Twilight）》的加载顺序依赖；未启用上述模组时仍可独立使用。** 加载后，任意玩家国家都会在决议面板看到“「终末地」招募与企业终端”和“终末地：干员名册”两个分类，不需要切换到 `END` 或其他国家。
- `D:\Steam\steamapps\workshop\content\394360` 是 Steam 订阅 mod 目录；本包是本地安装，没有写入那里。

## 招募与企业档案 GUI（正统终末地工业档案风）

- 决议分类 **“「终末地」招募与企业终端”** 中有 0 PP 决议 **“「集成终端」打开招募与企业面板”**。
- 窗口包含 **38 张干员卡 + 9 张终末地阵营企业卡**（共 47 张），按“全部 / 政府顾问 / 陆军顾问 / 海军顾问 / 空军顾问 / 总司令 / 理论家 / 政府企业”8 个筛选页签切换。
- **干员卡片两步操作**：首次点击 **0 PP 招募** 为将领；招募后同一张卡片按钮自动切换为 **解锁顾问 (50PP)**，无需离开窗口即可直接解锁对应内阁顾问特质（与“干员名册”决议双向自动同步），随后可在内阁以 **100 PP** 任用。
- **9 大阵营工业企业**（终末地工业、塔卫二全联盟工团、环塔企业联合商会、宏山科学院、铁誓军兵工局、罗德岛制药、塞什卡天空城联合体、寂语修会工程院、汉纳比特原野共同体）：首次点击 **0 PP 解锁（I 级）**，在内阁“工业企业”栏 **100 PP 任用**；在终端内每次花费 **200 PP** 可升级至 **II 级 / III 级**（若企业在任则自动热替换升级）。
- **点击卡片图像**可切换上方“档案详情”面板，查看姓名、资质与简介。
- **美术视觉**：参考正统终末地工业档案视觉体系（`fz.wiki` 建筑制图浅色工业风）全新绘制——`#F4F5F6` 坐标网格底板、顶部三色光谱信号条（`#FFFA00 / #00FFA2 / #FF00F0`）、45° 斜纹筛选舱、实体信号黄 `#F2CC00` 激活页签、纯白斜切档案卡与自定义深炭黑无描边高清中英文字体。

## 玩家提示

- 招募窗口右上角新增 **“玩法提示”** 按钮，悬停可查看完整规则。
- 将领特质与内阁特质都会随将领等级升级：**将领 3 级升 II，5 级升 III**，不降档。
- 将干员任命为顾问后，该干员在任期间**每日获得 6/9/12 点将领经验**（I/II/III）；陆/海/空军顾问还会提供对应军种经验。
- 上述规则也写入“终末地：干员名册 / 干员招募”的分类描述、打开招募窗口决议描述，以及所有顾问特质的分档描述中。
- 顾问特质每天提供经验，所以即使暂时不担任战场将领，顾问任内也会升级；特质升级门槛就是其将领等级 3/5。

## 逐人详细数据

- [干员详细数据.md](干员详细数据.md)：36 人逐人完整数据（元数据、基础技能、3 个将领特质各 3 档、内阁特质各 3 档、经验、指挥上限、简介）。
- [干员详细数据_总览.csv](干员详细数据_总览.csv)：一人一行，方便按干员筛看。
- [干员详细数据_逐词条.csv](干员详细数据_逐词条.csv)：每条修正一行，带空白“修改后值 / 备注”列，可直接逐条填写修改。
- `source/operator_details.json`：上述数据的结构化版本（含 ID、原始数值、档位、基础属性、肖像信息）。

## 角色简介与 Wiki

- 36 名干员的简介来自 **Endfield Talos Wiki** 的 Profile 段落：`https://endfield.wiki.gg/wiki/<英文名>`。
- 每个角色的 Wiki 简介写入：
  - 角色描述 `ENDFIELD_<id>_desc`
  - 内阁特质描述 `endfield_<id>_advisor_desc`
  - 招募决议描述
  - 招募 GUI 的“干员档案”面板
- 英文摘要也同步写入英文本地化；中文为摘要整理。
- 完整中英简介、资质和 Wiki 链接见 [干员简介.md](干员简介.md)。

## 数值与设计

- 35 名新干员的内阁特质不再照搬蔚蓝档案的整套原型，而是**按每个干员的定位、经历和职能重新排列组合修正词条**。
- 每名干员的定位各不相同（例如“狼群领袖”“靖天剑骑”“武陵巡卫”“极地搜救”“鹰龙队长”“终末地管理员”“地质学者”“荒野向导”）。数值表用“定位”索引。
- 每套内阁特质 1–10 个修正；I/II/III 三档，第三档追加新效果；部分带 trade-off。佩丽卡保留独立五维设计。
- 陆/海/空军顾问的军种经验保持 **0.20/0.30/0.40**；总司令/理论家保持原有经验设定；军事类顾问指挥上限 +40。
- 每日顾问经验仍为 **6/9/12**（I/II/III；将领 `skill >2` 为 II，`>4` 为 III）。
- 将领特质改为**多修正组合**：每个特质由多个修正词条构成，I/II/III 逐档增加，不再直接增加将领的攻击/防御/计划/后勤/机动/协调等四维技能。
- 将领特质按职业/属性模板生成：主特质（职业主项）、副特质（职业副项）、属性特质；每个角色仍保留自己的三个 Wiki 专长名称。
- 所有数值均为整数百分比、整数等级或整数小时。
- 完整逐人数值见 [数值总表.md](数值总表.md) 和 [trait_values.csv](trait_values.csv)。

## 将领 / 元帅特质

- 本轮平衡：**基础四维各 -1（最低 1）**；将领特质与内阁特质的非经验数值按 **BA 2/3/4 档同词条中位数**为基准上调（本包已更高则保留，百分比取整，正负方向不变）；军种经验、每日顾问经验、指挥上限未改。

- 陆地将领的基础属性是 **四维：攻击 / 防御 / 计划 / 后勤**；机动与协调是海军将领的四维，本包陆地干员模板不再写入这两个字段。基础属性、详细数据和生成脚本已统一修正。

- 每名干员 3 个将领/元帅特质，每个 3 档；将领 3 级升 II，5 级升 III；变量 `endfield_general_tier` 记录最高档，不降档。
- 特质名来自该干员的两个 Wiki 专长 + 一个“职业·属性”方向（管理员/佩丽卡使用自定义方向）。
- 图标来自该干员的技能/天赋图标，制作成 23×33 DDS；每档带 I/II/III 数字和档位色边框。
- 效果已重写为多修正组合，不再直接 + 四维技能；职业主/副特质与属性特质的模板见数值总表。
- `on_unit_leader_level_up` 立即升级；`on_army_leader_promoted` 补回特质；每日兜底。
- 不添加元帅角色，不写晋升决议。

## 内阁特质

- **陆军顾问兵种区分**：不再使用泛用“陆军师攻击/防御”，改为单位类型词条。明河＝步兵/装甲；弭弗＝步兵/机械化；别礼＝装甲/摩托化；莱万汀＝炮兵/步兵；黎风＝摩托化/机械化；余烬＝机械化/装甲。攻防均保留，数值参考 BA 2/3/4 档同词条中位数（如步兵 15/20/25%、机械化攻击 12/16/20%、装甲防御 17/22/28%）。
- **政府顾问数值统一**：佩丽卡之外（洛茜、祀、梨诺、米米诺、赛希）的所有百分比词条统一为 I/II/III = 15%/20%/30%（负面保持负号）；按个数/固定值词条（志愿军规模 4/8/12、解密能力 30/60/90）不动。此前只在 II/III 档追加的百分比效果也已在三档统一。
- **佩丽卡**：稳定/战争支持改为每周 +0.20%/0.30%/0.40%；政治点数改为每日 +0.20/0.30/0.40；新增生产效率上限 +10%/15%/20%；科研、建造、工厂效率增长与指挥上限保留。

- 36 人每人 1 个内阁特质，每个 3 档。
- 每个角色的修正组合按定位独立生成，不再共用“岗位基础包 + 个人修正”；佩丽卡的“帝江号监督”保留独立设计。
- 内阁特质图标来自该干员的技能图标（`icon_skill_*`），追加到 `GFX_idea_traits_strip` 的第 20-54 帧；佩丽卡使用第 19 帧。
- 原版 18 帧保留；覆盖文件 `interface/zz_endfield_idea_traits.gfx` 为 54 帧。
- 在任时每日将领经验三档：**6/9/12**；将领 3/5 级换内阁特质档位；不降档。
- 每名干员只添加其对应的一个内阁槽位。

## 内阁肖像

- 已对照原版与已有将领包的做法：原版政治顾问图标是 **65×67** 的带框肖像 + 纸页/便签；明日方舟与蔚蓝档案将领包的内阁小头像同样使用 **65×67** 的“带框肖像 + 便签”构图，而不是直接塞一张无边框的脸部裁切。
- 本包的 37 张内阁头像（36 名干员 + 管理员男/女）已重制为同尺寸的终末地风格版本：烟黑框、信号黄/武陵青切角、右下角 Endfield 数据便签；保留角色面部与肩部，不再是无框的半身/脸部裁切。
- 更新了两组文件：`gfx/leaders/endfield/*_small.dds`（将领/内阁小头像）与 `gfx/ideas/endfield/*.dds`（顾问/政治顾问图标）；156×210 的大立绘保持不变。
- 这样政治顾问槽、军队顾问槽、总司令/理论家槽、角色详情页和招募卡会保持统一的肖像语言。

## 管理员

- 管理员只设计 **1 份**，走总司令（`high_command`）槽位。
- 新决议 **切换管理员肖像**（0 PP）：在男/女两套立绘之间切换。
- 招募窗口右上角始终显示 **“切换管理员肖像”** 按钮；管理员未招募时按钮禁用，并提示先招募管理员。
- 角色数据只有一份；不复制第二个管理员。

## 内战召回

- 通用决议 **召回终末地干员**（0 PP，内战期间可见）：把名册中 `endfield_roster_operator` 的干员 `set_nationality` 回本国。
- 佩丽卡也有自己的召回决议，和她的招募/资质解锁决议一起放在主名册分类里。
- 召回后如果内阁席位失效，重新任用即可。

## 文件结构

```text
common/decisions/endfield_roster_decisions.txt       36 人招募/资质解锁 + 佩丽卡召回 + 通用召回/管理员肖像
common/decisions/endfield_recruit_gui_decisions.txt  打开招募 GUI 的 0 PP 决议
common/decisions/categories/                         干员名册分类 + 招募 GUI 分类
common/scripted_effects/endfield_perlica_effects.txt 佩丽卡脚本
common/scripted_effects/endfield_roster_effects.txt  35 人生成、内阁解锁、特质升级、召回
common/scripted_effects/endfield_recruit_gui_effects.txt  招募 GUI 建表、筛选、招募、选中详情
common/scripted_guis/endfield_recruit_gui.txt        招募窗口点击/状态/选中
common/scripted_localisation/endfield_recruit_gui_loc.txt  卡片姓名/资质/状态 + 详情面板动态文本
common/on_actions/endfield_on_actions.txt            统一每日、升级、晋升钩子
common/unit_leader/endfield_perlica_traits.txt       佩丽卡将领特质
common/unit_leader/endfield_roster_traits.txt        35 人 × 3 特质 × 3 档
common/country_leader/endfield_perlica_advisor_traits.txt
common/country_leader/endfield_roster_advisor_traits.txt
interface/endfield_perlica.gfx                       佩丽卡头像与特质图标
interface/endfield_portraits.gfx                     全部干员头像 sprite
interface/endfield_roster.gfx                        35 人 × 9 个将领特质图标 sprite
interface/endfield_recruit_gui.gui                   招募窗口布局
interface/endfield_recruit_gui.gfx                   招募窗口与 36 张头像 sprite
interface/endfield_decision_icons.gfx                终末地风格决议/分类图标 sprite
interface/zz_endfield_idea_traits.gfx                54 帧顾问图标覆盖
gfx/leaders/endfield/                                全部角色大立绘 + 37 张 65×67 带框小头像
gfx/ideas/endfield/                                  37 张 65×67 带框顾问图标
gfx/interface/traits/                                佩丽卡 9 个 + 新 315 个将领特质图标
gfx/interface/ideas/endfield_idea_traits_strip.dds   54 帧顾问图标条
gfx/interface/endfield_recruit/                      window_bg / grid_panel / detail_panel / btn_cyan / btn_gold / btn_admin / close / card_frame
gfx/interface/decisions/                             终末地风格分类图标 + 招募/资质/GUI 决议图标
descriptor.mod                                       启动器/创意工坊 mod 描述文件
thumbnail.png                                        启动器缩略图（600×600）
launcher/endfield_operators.mod                      本地 .mod 文件模板
localisation/simp_chinese/                            佩丽卡、干员名册、招募 GUI 中文
localisation/english/                                 佩丽卡、干员名册、招募 GUI 英文
source/roster_data_final.json                         生成数据
source/operator_details.json                          36 人结构化详细数据（当前版本）
source/character_bios.json                            36 人 Wiki 中文简介 + 英文摘要 + Wiki 链接
source/wiki_profiles.json / wiki_profiles_clean.json  Wiki Profile 原始/清理文本
source/recruit_gui_index.json                         招募 GUI 36 人索引/头像映射
source/skill_icons/                                   下载的技能图标
roster.csv                                            36 人分配/特质/帧号/定位/简介总表
数值总表.md                                           36 人逐人合并数值 + 职业/属性模板 + 内阁定位索引
trait_values.csv                                      逐人数值 CSV（含佩丽卡、简介）
干员简介.md                                           36 人中文简介 + Wiki 链接
干员详细数据.md                                       36 人逐人完整数值数据
干员详细数据_总览.csv                                 一人一行总览（可筛选/编辑）
干员详细数据_逐词条.csv                               每条修正一行，带“修改后值/备注”空列
```

## 安装

1. 使用本包 **替代** 旧的 `佩丽卡_将领内阁设计` 包；本包已经包含佩丽卡全部文件。
2. 把 `common`、`interface`、`gfx`、`localisation` 合并进你的模组；合并后任意国家都可用，无需修改国家 tag。
3. 确认没有其他模组在 `zz_endfield_idea_traits.gfx` 之后再次覆盖 `GFX_idea_traits_strip`。
4. 不要同时加载旧的佩丽卡包和本包；否则佩丽卡文件、on_actions 和 54 帧 strip 会冲突。

## 已知说明

- 本轮平衡主要影响新开局/新招募的干员；旧存档中已经生成的角色四维不会自动减，但特质定义中的新数值会随脚本生效。

- 英文文件：角色名和决议已使用英文，部分特质名/描述仍为中文占位；中文文件为完整版。
- 将领特质的职业/属性模板按职业与元素统一生成；内阁特质按角色定位逐一组合。需要逐人微调时，改 `common/unit_leader/endfield_roster_traits.txt` 或 `common/country_leader/endfield_roster_advisor_traits.txt`。
- 角色基础属性按职业 + 星级生成，和佩丽卡一样起始技能 2；不再通过将领特质直接加四维。
- 所有数值均为整数百分比、整数等级或整数小时。
- 招募 GUI 只做 0 PP 招募；内阁资质仍需 50 PP 解锁。若个别情况下卡片状态未即时刷新，关闭窗口后重开即可。
- 已修复游戏日志中的问题：脚本创建顾问角色时删除了不允许的 `allowed`/`ai_will_do`；替换了只能用于装备的修正名；去掉了 `endfield_perlica_traits.txt` 的 BOM。
- 已修复招募 GUI/打开窗口决议全部显示原始 key 的问题：`endfield_recruit_gui_l_*.yml` 的 `endfield_recruit_gui_hint` 曾缺少引号，导致整份本地化文件加载失败；现已补齐。
- 管理员已招募时，主名册里有“切换管理员肖像”决议；招募窗口右上角也始终显示同名按钮，管理员未招募时按钮禁用并给出提示。
- 佩丽卡已并入主名册分类，不再有单独的“佩丽卡”决议框；GUI 中她和其余干员在同一条目列表中。

## 来源与致谢

- 干员简介来源：[Endfield Talos Wiki](https://endfield.wiki.gg/wiki/Operator/List) 的 Profile 页面；每个角色的具体链接见 [干员简介.md](干员简介.md)。
- 视觉风格参考：终末地官网/游戏 UI 及两套社区整理的设计语言（[endfield-ui](https://github.com/ArkEndfield/endfield-ui)、[endfield-design-skill](https://github.com/Statrue/endfield-design-skill)）：烟黑/暖灰纸底、信号黄 #FFF500、武陵青 #14D0D0、切角、括号标题与测绘线。窗口底图、卡片框、按钮、关闭键和决议图标为本包重新绘制；没有复用其他模组的贴图。
- 界面结构参考：明日方舟将领包的头像网格/筛选/动态头像列表，以及蔚蓝档案学生管理的角色筛选、状态卡和“头像卡 + 详情 + 操作”布局。
- 内阁特质的“多词条 + 多档位 + 档位追加 + trade-off”结构参考蔚蓝档案，但词条组合按本包 36 名干员的定位重新设计，不照搬 BA 的整套原型。
- 内阁肖像构图参考原版政治顾问图标和社区将领包：明日方舟罗德岛干员包、碧蓝档案将领包的 65×67 带框肖像 + 便签格式；只借鉴构图，肖像和边框均为本包重制。

## 创意工坊发布

- 上传步骤与注意事项见 [创意工坊发布说明.md](创意工坊发布说明.md)。
- 工坊简介可直接复制：[创意工坊简介_中文.txt](创意工坊简介_中文.txt)、[创意工坊简介_English.txt](创意工坊简介_English.txt)。
- 干净上传版压缩包：`终末地全干员_将领内阁_1.1_创意工坊版.zip`；启动器目录已经切换为只含运行文件的干净上传版。
- 现有工坊条目 ID：`3862776700`。1.1 应作为该条目的更新上传，不要新建第二个工坊条目。
- 完整开发资料仍保存在本目录；它们不会随干净上传版进入创意工坊。
