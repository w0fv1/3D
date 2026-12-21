我的 3D 打印模型适配与个人改进记录。工程和工具见 [Releases](https://github.com/w0fv1/3D/releases)。仓库源码不含模型文件。

默认采用单色 PETG，颜色按用途选择：

- 普通工具、收纳用品：黑色。
- 玩具、摆件：白色。
- 调色板：固定白色，便于观察和判断颜色。
- 有特别要求时，以具体模型说明为准。

此约定用于后续新增和更新的模型；历史版本的实际材料与参数以对应 Release 和 3MF 为准。

## 目录约定

- 仓库只跟踪 `README.md` 与 `.gitignore`，其余内容一律忽略。
- 各版本的打印参数、附件和 SHA-256 校验文件见对应 Release。部分版本只提供本地生成或排盘工具，所需的原始工程见下表。
- 源网格、脚本、切片、试摆等中间文件不入库。

## 模型来源与许可

本页集中记录各版本的原作者、来源、版权和许可。调色平板由本仓库自制。其余模型的造型版权归各自权利人所有，本仓库仅记录个人打印适配和修改。下载、修改和使用模型请遵守原作者许可。

| Release | 原造型 | 原作者 | 来源 | 许可 |
|---|---|---|---|---|
| [Back-Scratcher V2](https://github.com/w0fv1/3D/releases/tag/Back-Scratcher-V2) / [V3](https://github.com/w0fv1/3D/releases/tag/Back-Scratcher-V3) | 痒痒挠 | 没事扑腾两下 | [MakerWorld 1101296](https://makerworld.com.cn/models/1101296)（A1mini 可打印，`痒痒挠+A1mini.3mf`） | Standard Digital File License |
| Scraper V6 / [V7](https://github.com/w0fv1/3D/releases/tag/Scraper-V7) | 打印板取件铲（刮刀） | zrispi | [MakerWorld 3177574](https://makerworld.com.cn/zh/models/3177574-gua-dao#profileId-3746403) | Standard Digital File License |
| Egg-Carton-Clicker V1 | 迷你蛋盒按压玩具 | PrintiPop | [无挂环版（nonkeychain）](https://makerworld.com.cn/zh/models/2922810-mi-ni-dan-he-an-ya-wan-ju#profileId-3426824) | Standard Digital File License |
| Cheese-Clicker V1 | 四宫格奶酪点击器 | 快乐小鸡 | [普通底座](https://makerworld.com.cn/zh/models/2673736-nai-luo-dian-ji-qi-mao-rong-di-zuo-si-gong-ge#profileId-3221535) · [优化键帽](https://makerworld.com.cn/zh/models/2673736-nai-luo-dian-ji-qi-mao-rong-di-zuo-si-gong-ge#profileId-3221537) | MakerWorld Exclusive License |
| Switch-Bin V1 / [V2](https://github.com/w0fv1/3D/releases/tag/Switch-Bin-V2) / [V3](https://github.com/w0fv1/3D/releases/tag/Switch-Bin-V3) | 键盘轴体收纳盒（无凹槽平盖版本） | Brian Lai | [MakerWorld 3190843](https://makerworld.com.cn/zh/models/3190843#profileId-3854304) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，仅限非商业使用 |
| Miku V9 / V10 | 初音未来分件 | 人造人18号 | MakerWorld，DesignModelId `CN131c8ab37567b`，Profile 173265585 | Standard Digital File License |
| Lamu V1–V4 | 拉姆人物分件 + 磁吸相框 | 表哥staydance | [MakerWorld 3037496](https://makerworld.com.cn/zh/models/3037496-re-cong-ling-kai-shi-de-yi-shi-jie-sheng-huo-la-mu) | Standard Digital File License |
| Leimu V1–V2 | 蕾姆人物与底座 | 表哥staydance | [MakerWorld 2995980](https://makerworld.com.cn/zh/models/2995980-re-cong-ling-kai-shi-de-yi-shi-jie-sheng-huo-lei-m) | Standard Digital File License |
| M9 V1 | M9 刺刀匕首 / M9 | user_3387472423 / 紫杉白岳 | [643698](https://makerworld.com.cn/zh/models/643698-m9ci-dao-bi-shou) · [951716](https://makerworld.com.cn/zh/models/951716-m9) | 见原发布页 |
| Cat-Figurine V1 | 放风的小猫咪 | 3D打印小王 | 原 3MF 元数据 | Standard Digital File License |
| Cat-Toys-Round-Holes V1 | Print-in-place Cat Toys V2 | LRB Design | 原 3MF 元数据 | Standard Digital File License |
| Bamboo-Poop-Basket V1 / [V2](https://github.com/w0fv1/3D/releases/tag/Bamboo-Poop-Basket-V2) / [V3](https://github.com/w0fv1/3D/releases/tag/Bamboo-Poop-Basket-V3) | A1竹屎桶 | user_4211097589 | 原 3MF 元数据，V2、V3 使用 [V1 加厚版工程](https://github.com/w0fv1/3D/releases/tag/Bamboo-Poop-Basket-V1) | Standard Digital File License |
| FDM-Test V1 | 全能 3D 极限测试 | Pgonzalez | 原 3MF 元数据（`ksr+FDMTest.3mf`） | Standard Digital File License |
| Storage-Box V1 / [V2](https://github.com/w0fv1/3D/releases/tag/Storage-Box-V2) / [V3](https://github.com/w0fv1/3D/releases/tag/Storage-Box-V3) | 可堆叠收纳盒 | atans | 原 3MF 元数据（`storage_box_stackable.3mf`），V2、V3 使用 [V1 工程](https://github.com/w0fv1/3D/releases/tag/Storage-Box-V1) | Standard Digital File License |
| Palette V1 / [V2](https://github.com/w0fv1/3D/releases/tag/Palette-V2) / [V3](https://github.com/w0fv1/3D/releases/tag/Palette-V3) | 参数化调色平板 | 本仓库自制 | — | — |

| [Laptop-Stand V3](https://github.com/w0fv1/3D/releases/tag/Laptop-Stand-V3) | 垂直笔记本电脑支架（17.2 mm 韧性版） | Alexyz（参考设计） | [MakerWorld 1340220](https://makerworld.com.cn/models/1340220) | 原参考设计为 Standard Digital File License，原文件权利归原作者所有。V3 为独立参数化几何重建。 |

Switch-Bin V1 基于 Brian Lai 的设计，加厚盒壁、底板和平盖，保留原卡扣配合面。V2 在 V1 基础上修圆平盖外沿与盒底，沿用 CC BY-NC 4.0。V3 保留 V2 的造型，调整首层参数。蛋盒和奶酪点击器的原始 3MF 请从上表的对应链接下载。原始文件中的作者与许可字段保持不变。

Laptop-Stand V3 参考 Alexyz 的笔记本支架用途，自行绘制截面、圆角、底座及纹理，并通过参数化程序生成网格，未将原始 3MF 或其网格纳入工程。来源模型版权归 Alexyz 所有，原分发许可适用于该来源模型，使用原文件时应遵守其许可。
