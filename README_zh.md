<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b></p>

<div align="center">

# 英伦建筑与文化风格高清图像数据集

### **全量 17,526 张原生 ≥2048px 高清原图 · 39.23 GiB · 5 大风格 · 48 列结构化字段**

全量短边 ≥2048 像素、开放许可的英伦建筑与文化风格高清图像数据集，配备 48 列结构化标注与客观属性标签。

[![全量规模](https://img.shields.io/badge/%E5%85%A8%E9%87%8F%E8%A7%84%E6%A8%A1-17%2C526%20%E5%BC%A0%20%C2%B7%2039.23%20GiB-0969DA)](DOCS_zh.md)
[![原生分辨率](https://img.shields.io/badge/%E5%8E%9F%E7%94%9F%E5%88%86%E8%BE%A8%E7%8E%87-%3E%3D2048px%20%28%E5%9D%87%E5%80%BC%203840x2896%29-1F883D)](#全量统计与风格分布)
[![仓库样例](https://img.shields.io/badge/%E6%9C%AC%E4%BB%93%E5%86%85%E5%AE%B9-25%20%E5%BC%A0%E6%A0%B7%E4%BE%8B%20Demo-6E7781)](#发布层级对比)
[![代码协议](https://img.shields.io/badge/%E4%BB%A3%E7%A0%81%E5%8D%8F%E8%AE%AE-MIT-lightgrey)](LICENSE)
[![数据协议](https://img.shields.io/badge/%E5%9B%BE%E7%89%87%E5%8D%8F%E8%AE%AE-%E5%A4%9A%E8%AE%B8%E5%8F%AF%20CC%20%E6%B1%87%E7%BC%96-orange)](DATA_LICENSE_zh.md)
[![姊妹仓库](https://img.shields.io/badge/%E5%A7%8A%E5%A6%B9%E4%BB%93%E5%BA%93-%E5%8D%B0%E5%BA%A6%E9%A3%8E%E6%95%B0%E6%8D%AE%E9%9B%86%EF%BC%88%E5%8F%8C%E5%BA%93%E5%90%88%E8%AE%A1%2047%2C256%20%E5%BC%A0%EF%BC%89-8250DF)](https://github.com/LinkWiseProject/indian-style-image-dataset/blob/main/README_zh.md)

<table>
  <tr>
    <td align="center"><b>全量数据规模</b><br/><h3>17,526 张</h3><sub>39.23 GiB 未缩放原图</sub></td>
    <td align="center"><b>原生分辨率</b><br/><h3>&ge; 2052 像素</h3><sub>平均 3840 &times; 2896</sub></td>
    <td align="center"><b>结构化体系</b><br/><h3>5 风格 &middot; 48 字段</h3><sub>客观标签与 FTS5 全文检索</sub></td>
    <td align="center"><b>双库系列合计</b><br/><h3>47,256 张</h3><sub>英印双库总计 101.40 GiB</sub></td>
  </tr>
</table>

<sub><b>发布范围说明：</b>本 GitHub 仓库为轻量 <b>25 张展示 Demo</b> 与完整字段/工具规范；全量 <b>17,526 张（39.23 GiB）</b> 完整数据集独立托管（详见 <a href="#发布层级对比">发布层级对比</a>）。</sub>

<br/>

**[视觉预览](#视觉预览)** · **[发布层级](#发布层级对比)** · **[全量统计](#全量统计与风格分布)** · **[仓库结构](#仓库结构)** · **[字段样例](#标注字段示例)** · **[快速上手](#快速上手)** · **[字段手册](DOCS_zh.md)** · **[数据集说明书](DATASHEET_zh.md)** · **[更新日志](CHANGELOG_zh.md)**

</div>

---

## 视觉预览

覆盖 5 类核心建筑与文化风格，每类精选 5 张展示样例（共 25 张已收录在 `demo/` 目录）：

![英伦建筑与文化风格高清图像数据集 样例预览拼图](assets/preview_grid_zh.jpg)

## 更新动态

- **`2026-12-30`**：发布 **v1.0.0** GitHub 轻量展示仓，提供完整中英文双语文档、中文统计图表、25 张样图、48 列 SQLite / Parquet / JSONL 样例与可运行查询脚本。
- **后续计划**：500 张未缩放 ≥2048px 原图 Hugging Face 原生 Parquet Demo 仓库 —— *即将上线*。

## 核心特点

- **未缩放高分辨率原图**：全量 17,526 张照片最小短边 `>= 2052` 像素（平均分辨率 `3840 × 2896` 像素，逻辑体积 `39.23 GiB`），不做超分、裁剪或水印擦除。
- **48 列结构化元数据与归一化标签**：涵盖主/次风格、视觉依据、画面描述、场景、景别、机位角度、光照、天气、色调、道具、模型审美与风格契合分（3–5）、感知哈希、GPS 经纬度及逐图 CC 许可署名。完整字段中英对照见 [DOCS_zh.md](DOCS_zh.md) 与 [schema_zh.json](schema_zh.json)。
- **客观属性筛选（无黑箱分级）**：不人为划分不透明的“严格/放宽”桶，统一保留客观字段与标签（如 `no_people` 画面无人、`has_people` 画面有人、`crowd_or_uncounted` 人群、`face_detector_flagged` 人脸框提示、`geo:source_record` 来源档案核实、`geo:gps_in_country` GPS 境内核实、`geo:metadata_only` 元数据排外保留），方便下游按需组合过滤。
- **严格去重与来源可追溯**：全库经 SHA-256 精确去重与感知哈希（`phash` / `dhash`）近重复去重，逐图保留原始作者署名、开源许可链接与来源网页。

## 发布层级对比

| 发布层级 | 样本规模 | 图像规格 | 元数据范围 | 获取方式 |
| :--- | ---: | :--- | :--- | :--- |
| **GitHub 轻仓库（本仓）** | **25 张**（每类 5 张） | 1280px 轻量预览图（整仓约 10 MiB） | 对应 25 行 SQLite / Parquet / JSONL | 直接 `git clone` |
| **Hugging Face Demo** | **500 张**（每类 100 张） | 未缩放 ≥2048px 原图字节（约 1.1 GiB） | 对应 500 行原生 Parquet 分片 | 即将上线 |
| **完整数据集** | **17,526 张** | 未缩放 ≥2048px 原图（39.23 GiB） | 全量 SQLite（含 FTS5 与标签表）+ Parquet + 分卷 TAR | 通过 [GitHub Issues](https://github.com/LinkWiseProject/british-style-image-dataset/issues) 联系 |

> 说明：本仓库仅公开 25 张 Demo 样本对应的元数据与来源链接，不泄露全量数据集原图链接清单。

## 全量统计与风格分布

![全量数据集统计总览（中文）](assets/stats_overview_zh.png)

| 主风格（中 / 英） | 全量张数 | 画面无人 | 画面有人 | 审美 ≥4 | 带 GPS | 体积 (GiB) | 覆盖内容 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 乡村农舍（`Cottage`） | 6,616 | 6,305 | 311 | 1,904 | 5,862 | 15.57 | 英国乡村石砌与茅草农舍、田园小径与村落风貌 |
| 复古学院（`Dark Academia`） | 2,352 | 1,797 | 555 | 1,699 | 778 | 5.18 | 古典学院庭院、哥特式图书馆、木饰阅览室与回廊 |
| 当代英伦（`Modern British`） | 2,440 | 1,282 | 1,158 | 649 | 1,843 | 4.53 | 当代英国城市建筑、公共文化地标、桥梁与现代街景 |
| 都铎风格（`Tudor`） | 2,373 | 1,966 | 407 | 1,398 | 1,213 | 5.73 | 都铎半木结构立面、都铎拱券、砖木庄园与室内细部 |
| 维多利亚风格（`Victorian`） | 3,745 | 2,571 | 1,174 | 1,793 | 1,995 | 8.21 | 维多利亚红砖排屋、铸铁装饰、市政厅堂与拱廊建筑 |

## 仓库结构

```text
british-style-image-dataset/
├── README.md / README_zh.md             # 仓库主文档（英文 / 简体中文）
├── DOCS.md / DOCS_zh.md                 # 完整 48 列字段手册与 10 组客观标签字典（英文 / 简体中文）
├── DATASHEET.md / DATASHEET_zh.md       # 数据集说明书（英文 / 简体中文）
├── DATA_LICENSE.md / DATA_LICENSE_zh.md # 多许可 CC 构成与合规说明（英文 / 简体中文）
├── CHANGELOG.md / CHANGELOG_zh.md       # 版本更新日志（英文 / 简体中文）
├── LICENSE                              # MIT 开源协议（仅适用于代码与文档）
├── ATTRIBUTION.csv                      # 逐图作者署名、许可与来源页清单（25 张样例）
├── schema.json / schema_zh.json         # 机器可读字段规范（双语版 / 纯中文对照版）
├── assets/
│   ├── preview_grid.jpg / preview_grid_zh.jpg     # 5×5 视觉预览拼图（英文 / 简体中文）
│   └── stats_overview.png / stats_overview_zh.png # 全量数据集统计图（英文 / 简体中文）
├── demo/
│   ├── images/<style>/*.jpg             # 25 张 1280px 轻量预览样图
│   ├── demo.sqlite3                     # 25 行 SQLite 样例库（主表、标签表、FTS5 全文索引与视图）
│   ├── demo_metadata.parquet            # 25 行 Apache Parquet 元数据表
│   └── demo_metadata.jsonl              # 25 行 JSONL 元数据副本
└── examples/
    ├── README.md / README_zh.md         # 示例运行说明（英文 / 简体中文）
    ├── query_demo.py                    # 零外部依赖 SQLite 查询命令行工具
    ├── load_with_pandas.py              # PyArrow 读取 Parquet 与标签筛选示例
    └── sql_examples.sql                 # 可直接执行的 SQL 查询片段
```

## 标注字段示例

为保证 SQL 与 Python 代码在不同语言环境下可直接复用，数据文件底层保留国际通用的英文列名和枚举键；全部 48 列字段的中文名称、含义及枚举值对照均收录在 [DOCS_zh.md](DOCS_zh.md) 和 [schema_zh.json](schema_zh.json)。下方为 `demo/demo_metadata.jsonl` 中一条真实样本的中文对照解读：

| 字段中文名 | 原始字段键名 | 样例取值 | 中文含义说明 |
| :--- | :--- | :--- | :--- |
| 图像唯一标识 | `image_uid` | `britain:101395764` | 国家与编目主键 |
| 主风格 | `primary_style` | `Cottage` | 乡村农舍 |
| 原图分辨率与方向 | `width` × `height` / `orientation` | `3840 × 2880` / `landscape` | 原图尺寸，横幅 |
| 人物与人脸标记 | `has_people` / `people_count` / `face_detector_flagged` | `False` / `0` / `False` | 画面无人，未触发人脸检测框 |
| 场景与拍摄参数 | `scene` / `shot` / `angle` / `light` / `weather` | `rural` / `wide` / `eye_level` / `diffuse_daylight` / `overcast` | 乡村风貌 / 全景/远景 / 平视 / 漫射日光 / 阴天 |
| 质量评分 | `aesthetic` / `style_fit` | `5` / `5` | 审美 5 分，风格契合度 5 分（满分 5 分） |
| 地理核验来源 | `geo_source` / `has_gps` | `source_record` / `True` | 来源档案已核实拍摄地 |
| 许可与作者 | `license` / `attribution` | `CC BY-SA 4.0` / `Kolforn ( Kolforn ) I'd appreciate if you could mail me (Kolforn@gmail.com) if you want to use this picture out of the Wikimedia project scope. This file is licensed under the Creative Commons Attribution-Share Alike 4.0 International license. You are free: to share – to copy, distribute and transmit the work to remix – to adapt the work Under the following conditions: attribution – You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use. share alike – If you remix, transform, or build upon the material, you must distribute your contributions under the same or compatible license as the original. https://creativecommons.org/licenses/by-sa/4.0 CC BY-SA 4.0 Creative Commons Attribution-Share Alike 4.0 true true` | 逐图遵循原始知识共享许可与作者署名 |

<details>
<summary>点击展开该样本的完整原始 JSON（来自 <code>demo/demo_metadata.jsonl</code>）</summary>

```json
{
  "image_uid": "britain:101395764",
  "country": "britain",
  "primary_style": "Cottage",
  "secondary_styles": [
    "Victorian"
  ],
  "width": 3840,
  "height": 2880,
  "orientation": "landscape",
  "has_people": false,
  "people_count": 0,
  "people_identifiable": "false",
  "face_detector_flagged": false,
  "scene": "rural",
  "shot": "wide",
  "angle": "eye_level",
  "light": "diffuse_daylight",
  "weather": "overcast",
  "aesthetic": 5,
  "style_fit": 5,
  "geo_source": "source_record",
  "has_gps": true,
  "license": "CC BY-SA 4.0",
  "attribution": "Kolforn ( Kolforn ) I'd appreciate if you could mail me (Kolforn@gmail.com) if you want to use this picture out of the Wikimedia project scope. This file is licensed under the Creative Commons Attribution-Share Alike 4.0 International license. You are free: to share – to copy, distribute and transmit the work to remix – to adapt the work Under the following conditions: attribution – You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use. share alike – If you remix, transform, or build upon the material, you must distribute your contributions under the same or compatible license as the original. https://creativecommons.org/licenses/by-sa/4.0 CC BY-SA 4.0 Creative Commons Attribution-Share Alike 4.0 true true",
  "subject": "thatched cottage, flint rubble wall, and white picket gate",
  "caption": "Charming whitewashed thatched cottage with eyebrow dormers and brick chimneys behind a flint and stone boundary wall.",
  "style_evidence": [
    "Traditional English reed-thatched roof with characteristic curved eyebrow dormers",
    "Whitewashed vernacular cob/brick walls and vernacular flint rubble boundary wall"
  ],
  "colors": [
    "thatch_brown",
    "lime_whitewash",
    "flint_grey"
  ],
  "tags": [
    "no_people",
    "geo:source_record",
    "has_gps",
    "country:britain",
    "style:Cottage",
    "secondary_style:Victorian",
    "scene:rural",
    "shot:wide",
    "angle:eye_level",
    "light:diffuse_daylight",
    "weather:overcast",
    "orient:landscape",
    "aesthetic:5",
    "style_fit:5",
    "color:thatch_brown",
    "color:lime_whitewash",
    "color:flint_grey",
    "license:CC BY-SA 4.0"
  ]
}
```

</details>

完整 48 列字段手册、枚举值中英对照及 10 组客观标签详见 [DOCS_zh.md](DOCS_zh.md)。

## 快速上手

```bash
git clone https://github.com/LinkWiseProject/british-style-image-dataset.git
cd british-style-image-dataset

# 1. 查看 25 行样例 SQLite 数据库风格汇总（仅用 Python 标准库）
python examples/query_demo.py summary

# 2. 查看人物（people）或地理（geo）标签统计
python examples/query_demo.py tags --group people

# 3. 筛选严格无人、无人脸框提示、审美 >= 4 的高质样本
python examples/query_demo.py search --no-people --no-face-flag --min-aesthetic 4 --limit 10

# 4. 利用 SQLite FTS5 对描述、主体与视觉依据做全文检索
python examples/query_demo.py search --fts "stone OR arch OR courtyard"

# 5. 使用 PyArrow 读取 Parquet 元数据并按标签过滤
python examples/load_with_pandas.py
```

更多用法与 SQL 查询片段见 [examples/README_zh.md](examples/README_zh.md)。

## 适用任务

- **细粒度风格分类**：5 类地域建筑与文化风格，每图附可解释的视觉依据列表。
- **风格文生图与 LoRA 微调**：未缩放 ≥2048 像素原图搭配景别、机位、光照、天气与构图描述。
- **多模态大模型指令微调**：48 列细粒度场景、色彩、元素道具与摄影参数标注。
- **多条件组合检索与评测**：结合 FTS5 全文搜索与 `no_people`、`has_gps`、`shot:*`、`light:*`、`aesthetic:*` 等客观标签做子集切片。

## 许可协议、局限与合规声明

- **代码与文档**：采用 [MIT 协议](LICENSE)。
- **图片本体与标注**：图片属于多许可知识共享协议汇编，单图须遵守 [ATTRIBUTION.csv](ATTRIBUTION.csv) 与 [DATA_LICENSE_zh.md](DATA_LICENSE_zh.md) 中的各自 CC 许可与署名要求。
- **AI 预标注声明**：结构化字段与英文画面描述由视觉大模型（Gemma 4 / Gemini）预标注及自动质检生成，未经独立人工专家逐图金标终审。
- **人物与肖像说明**：全库已筛除近景可识别真人肖像，并对远景路人与人脸检测框保留客观标签供下游自主排除；公开 CC 许可不构成签署的肖像权或物权授权，详见 [DATASHEET_zh.md](DATASHEET_zh.md)。

## 相关数据集

- **姊妹仓库**：[LinkWiseProject/indian-style-image-dataset（印度风数据集）](https://github.com/LinkWiseProject/indian-style-image-dataset/blob/main/README_zh.md)

## 引用方式

如果在科研或工程项目中参考了本数据集字段规范或 Demo：

```bibtex
@misc{linkwiseproject2026britishstyle,
  title        = {British Architectural & Cultural Style Image Dataset},
  author       = {LinkWiseProject},
  year         = {2026},
  howpublished = {\url{https://github.com/LinkWiseProject/british-style-image-dataset}}
}
```
