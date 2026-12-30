# 英伦建筑与文化风格高清图像数据集

[English README](README.md) · [字段手册](DOCS.md) · [数据集说明书](DATASHEET.md) · [许可说明](DATA_LICENSE.md) · [姊妹仓库：indian-style-image-dataset](https://github.com/LinkWiseProject/indian-style-image-dataset)

全量短边 ≥2048 像素、开放许可的英伦建筑与文化风格高清图像数据集，配备 48 列结构化标注与客观属性标签。

本仓库为 `LinkWiseProject` 发布的 **25 张轻量展示 Demo**（5 类风格 × 5 张，1280px 预览图，整仓 < 10 MiB），附完整 48 列字段规范、样例 SQLite/Parquet 数据库与可运行示例脚本，不含全量原图链接。

## 视觉预览（5 风格 × 5 样本）

![样本视觉预览](assets/preview_grid.jpg)

## 发布层级对比

| 层级 | 样本数 | 图像规格 | 元数据范围 | 获取方式 |
| :--- | ---: | :--- | :--- | :--- |
| **GitHub 轻仓库（本仓）** | **25 张**（每类 5 张） | 1280px 预览图（< 10 MiB） | 对应 25 行 SQLite / Parquet / JSONL | 直接 `git clone` |
| **Hugging Face Demo** | **500 张**（每类 100 张） | 未缩放 ≥2048px 原图 Parquet（约 1.1 GiB） | 对应 500 行内嵌原图 Parquet | 即将上线 |
| **完整数据集** | **17,526 张** | 未缩放 ≥2048px 原图（39.23 GiB） | 全量 SQLite（含 FTS5 与标签表）+ Parquet + 分卷 TAR | 通过 [GitHub Issues](https://github.com/LinkWiseProject/british-style-image-dataset/issues) 联系 |

## 全量数据集统计与风格分布

![全量数据集统计总览](assets/stats_overview.png)

| 主风格 | 全量张数 | 画面无人 | 画面有人 | 审美 ≥4 | 带 GPS | 体积 (GiB) | 覆盖内容 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Cottage` | 6,616 | 6,305 | 311 | 1,904 | 5,862 | 15.57 | 英国乡村石砌与茅草农舍、田园小径与村落风貌 |
| `Dark Academia` | 2,352 | 1,797 | 555 | 1,699 | 778 | 5.18 | 古典学院庭院、哥特式图书馆、木饰阅览室与回廊 |
| `Modern British` | 2,440 | 1,282 | 1,158 | 649 | 1,843 | 4.53 | 当代英国城市建筑、公共文化地标、桥梁与现代街景 |
| `Tudor` | 2,373 | 1,966 | 407 | 1,398 | 1,213 | 5.73 | 都铎半木结构立面、都铎拱券、砖木庄园与室内细部 |
| `Victorian` | 3,745 | 2,571 | 1,174 | 1,793 | 1,995 | 8.21 | 维多利亚红砖排屋、铸铁装饰、市政厅堂与拱廊建筑 |

## 快速上手

```bash
git clone https://github.com/LinkWiseProject/british-style-image-dataset.git
cd british-style-image-dataset

python examples/query_demo.py summary
python examples/query_demo.py tags --group people
python examples/query_demo.py search --no-people --no-face-flag --min-aesthetic 4 --limit 10
python examples/load_with_pandas.py
```

## 许可与边界说明

- **代码与文档**：MIT 协议（见 [LICENSE](LICENSE)）。
- **图片与标注**：图片为多许可知识共享协议混合汇编，逐图遵循 [ATTRIBUTION.csv](ATTRIBUTION.csv) 与 [DATA_LICENSE.md](DATA_LICENSE.md) 中的原图许可和署名义务。
- **AI 预标注声明**：48 列标注与英文描述由视觉大模型预标注加自动质检生成，未经独立人工逐图金标终审；全库已过滤近景可识别人脸并保留 `has_people`、`face_detector_flagged` 等客观标签供下游自主筛选，但公开许可不构成签署的肖像或物权授权。
