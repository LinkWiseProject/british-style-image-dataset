<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README_zh.md">简体中文</a></p>

<div align="center">

# 英伦建筑与文化风格数据集 | British Architectural & Cultural Style Image Dataset

### **17,526 Native >=2048px Photographs · 39.23 GiB · 5 Styles · 48 Metadata Fields**

High-resolution (>=2048px), open-licensed British architectural & cultural style photographs with 48 structured metadata fields and objective attribute tags.

[![Full Scale](https://img.shields.io/badge/Full%20Collection-17%2C526%20Images%20%C2%B7%2039.23%20GiB-0969DA)](DOCS.md)
[![Resolution](https://img.shields.io/badge/Resolution-Native%20%3E%3D2048px%20%28avg%203840x2896%29-1F883D)](#statistics--distribution)
[![Demo Included](https://img.shields.io/badge/This%20Repo-25--Image%20Demo-6E7781)](#dataset-tiers)
[![Code License](https://img.shields.io/badge/Code-MIT-lightgrey)](LICENSE)
[![Data License](https://img.shields.io/badge/Images-Multi--CC-orange)](DATA_LICENSE.md)
[![Sister Dataset](https://img.shields.io/badge/Sister%20Repo-Indian%20Style%20Dataset%20%2847%2C256%20Series%20Total%29-8250DF)](https://github.com/LinkWiseProject/indian-style-image-dataset)

<table>
  <tr>
    <td align="center"><b>Full Collection Scale</b><br/><h3>17,526 Images</h3><sub>39.23 GiB unmodified JPEGs</sub></td>
    <td align="center"><b>Native Resolution</b><br/><h3>&gt;= 2052px</h3><sub>Avg 3840 &times; 2896 px</sub></td>
    <td align="center"><b>Structured Schema</b><br/><h3>5 Styles &middot; 48 Fields</h3><sub>Objective tags &amp; FTS5 index</sub></td>
    <td align="center"><b>Series Total (IN + UK)</b><br/><h3>47,256 Images</h3><sub>101.40 GiB across 2 repos</sub></td>
  </tr>
</table>

<sub><b>Scope Note:</b> This public GitHub repository hosts a lightweight <b>25-image showcase demo</b> and the complete schema/tooling; the full <b>17,526-image (39.23 GiB)</b> dataset is maintained separately (see <a href="#dataset-tiers">Dataset Tiers</a>).</sub>

<br/>

**[Visual Preview](#visual-preview)** · **[Dataset Tiers](#dataset-tiers)** · **[Statistics](#statistics--distribution)** · **[Repository Structure](#repository-structure)** · **[Quick Start](#quick-start)** · **[Schema](DOCS.md)** · **[Datasheet](DATASHEET.md)** · **[Changelog](CHANGELOG.md)**

</div>

---

## Visual Preview

Five primary architectural and cultural styles, 5 curated demo samples per style (25 samples included in `demo/`):

![British Architectural & Cultural Style Image Dataset Preview Grid](assets/preview_grid.jpg)

## Updates

- **`2026-12-30`**: Released **v1.0.0** GitHub Demo with full bilingual English / Simplified Chinese documentation, localized charts, 25 showcase samples, SQLite/Parquet/JSONL schema, and runnable examples.
- **Upcoming**: 500-image full-resolution Hugging Face Demo (unmodified >=2048px JPEG bytes in native Parquet shards) — *Coming Soon*.

## Highlights

- **Unmodified High-Resolution Photographs**: Every image in the full 17,526-image collection has short edge `>= 2052px` (average `3840 x 2896px`, total `39.23 GiB`). No AI upscaling, cropping, or watermark removal.
- **48 Structured Metadata Columns + Normalized Tags**: Covers style labels, visual evidence, English captions, framing/shot/angle/lighting/weather, color palette, props, model aesthetic & style-fit scores (3-5), perceptual hashes, GPS, and per-image CC attribution.
- **Objective Attribute Filtering**: Replaces opaque tier buckets with explicit fields and tags (`no_people`, `has_people`, `crowd_or_uncounted`, `face_detector_flagged`, `people_uncertain_identifiability`, `geo:source_record`, `geo:gps_in_country`, `geo:metadata_only`, `has_gps`).
- **Deduplicated & Traceable**: Exact SHA-256 and perceptual hash (`phash`/`dhash`) deduplication across the full corpus; every sample retains per-image Creative Commons attribution metadata.

## Dataset Tiers

| Tier | Images | Image Resolution | Metadata Included | Availability |
| :--- | ---: | :--- | :--- | :--- |
| **GitHub Demo (this repo)** | **25** (5 / style) | 1280px lightweight previews (~10 MiB total) | Matching 25-row SQLite, Parquet & JSONL | Direct `git clone` |
| **Hugging Face Demo** | **500** (100 / style) | Original unmodified >=2048px JPEG bytes (~1.1 GiB) | Matching 500-row native Parquet | Coming Soon |
| **Full Dataset** | **17,526** | Original unmodified >=2048px JPEG bytes (39.23 GiB) | Full SQLite (FTS5 + tags) & Parquet + sharded TAR | Contact via [GitHub Issues](https://github.com/LinkWiseProject/british-style-image-dataset/issues) |

> Note: This repository intentionally distributes only the 25-sample demo metadata and does not expose full-dataset source URL dumps.

## Statistics & Distribution

![Full Dataset Statistics Overview](assets/stats_overview.png)

| Primary Style | Full Count | No People | Has People | Aesthetic >=4 | Has GPS | Volume (GiB) | Scope |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Cottage` | 6,616 | 6,305 | 311 | 1,904 | 5,862 | 15.57 | Rural stone and thatched cottages, country lanes, gardens, and village architecture |
| `Dark Academia` | 2,352 | 1,797 | 555 | 1,699 | 778 | 5.18 | Historic collegiate quads, Gothic libraries, timbered reading rooms, and academic cloisters |
| `Modern British` | 2,440 | 1,282 | 1,158 | 649 | 1,843 | 4.53 | Contemporary British urban architecture, civic landmarks, galleries, bridges, and modern streetscapes |
| `Tudor` | 2,373 | 1,966 | 407 | 1,398 | 1,213 | 5.73 | Half-timbered facades, Tudor arches, jettied stories, herringbone brickwork, and manor interiors |
| `Victorian` | 3,745 | 2,571 | 1,174 | 1,793 | 1,995 | 8.21 | Victorian red-brick terraces, ornate ironwork, civic halls, arcades, and municipal buildings |

## Repository Structure

```text
british-style-image-dataset/
├── README.md / README_zh.md           # Bilingual main documentation (EN / 简体中文)
├── DOCS.md / DOCS_zh.md               # Complete 48-column schema & tag dictionary (EN / 简体中文)
├── DATASHEET.md / DATASHEET_zh.md     # Datasheets for Datasets documentation (EN / 简体中文)
├── DATA_LICENSE.md / DATA_LICENSE_zh.md # Multi-CC license breakdown & compliance (EN / 简体中文)
├── CHANGELOG.md / CHANGELOG_zh.md     # Version history (EN / 简体中文)
├── LICENSE                            # MIT license (code & documentation only)
├── ATTRIBUTION.csv                    # Per-image author, license, and source URLs (25 samples)
├── schema.json / schema_zh.json       # Machine-readable column schemas (bilingual & Chinese)
├── assets/
│   ├── preview_grid.jpg / preview_grid_zh.jpg     # 5x5 showcase visual grid (EN / 简体中文)
│   └── stats_overview.png / stats_overview_zh.png # Full-dataset distribution chart (EN / 简体中文)
├── demo/
│   ├── images/<style>/*.jpg           # 25 lightweight 1280px preview photographs
│   ├── demo.sqlite3                   # 25-row SQLite DB (images, image_tags, images_fts, views)
│   ├── demo_metadata.parquet          # 25-row Apache Parquet metadata table
│   └── demo_metadata.jsonl            # 25-row JSONL metadata mirror
└── examples/
    ├── README.md / README_zh.md       # Usage instructions (EN / 简体中文)
    ├── query_demo.py                  # Standard-library SQLite CLI (summary, tags, FTS5 search)
    ├── load_with_pandas.py            # PyArrow Parquet loading & tag-filtering example
    └── sql_examples.sql               # Ready-to-run SQL query snippets
```

## Annotation Example

<details>
<summary>Click to expand a real metadata record from <code>demo/demo_metadata.jsonl</code></summary>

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

See [DOCS.md](DOCS.md) and [schema.json](schema.json) for the complete 48-column reference and all 10 objective tag groups.

## Quick Start

```bash
git clone https://github.com/LinkWiseProject/british-style-image-dataset.git
cd british-style-image-dataset

# 1. Inspect style summary in demo SQLite DB (Python stdlib only)
python examples/query_demo.py summary

# 2. List objective tags in the people or geo group
python examples/query_demo.py tags --group people

# 3. Filter strictly people-free, high-aesthetic samples
python examples/query_demo.py search --no-people --no-face-flag --min-aesthetic 4 --limit 10

# 4. Full-text search across captions, subjects, and visual evidence (SQLite FTS5)
python examples/query_demo.py search --fts "stone OR arch OR courtyard"

# 5. Load Parquet metadata with PyArrow
python examples/load_with_pandas.py
```

## Supported Tasks

- **Fine-Grained Style Classification**: 5 distinct regional architectural and cultural categories with visual evidence tags.
- **Style-Aligned Image Generation & LoRA Fine-Tuning**: Unmodified >=2048px originals paired with detailed framing, lighting, weather, and composition captions.
- **Vision-Language Model (VLM) Fine-Tuning**: 48-field structured scene, color, prop, and photography metadata per image.
- **Attribute-Constrained & Cross-Modal Retrieval**: Combine FTS5 text queries with `no_people`, `has_gps`, `shot:*`, `light:*`, and `aesthetic:*` filters.

## Licensing, Limitations & Ethics

- **Code & Documentation**: Licensed under [MIT](LICENSE).
- **Photographs & Annotations**: Distributed as a multi-license Creative Commons compilation; each photograph remains governed by its own CC license listed in [ATTRIBUTION.csv](ATTRIBUTION.csv) and [DATA_LICENSE.md](DATA_LICENSE.md).
- **AI Pre-Annotations**: Structured fields and captions were produced by vision-language models (Gemma 4 / Gemini) with automated quality screening rather than independent human expert review.
- **Portrait Screening**: Close-up identifiable portraits were excluded, and objective person/face-detector tags are retained for downstream filtering. See [DATASHEET.md](DATASHEET.md) for full details.

## Related Datasets

- **Sister Repository**: [LinkWiseProject/indian-style-image-dataset](https://github.com/LinkWiseProject/indian-style-image-dataset)

## Citation

If you reference this dataset schema or demo in research or engineering projects:

```bibtex
@misc{linkwiseproject2026britishstyle,
  title        = {British Architectural & Cultural Style Image Dataset},
  author       = {LinkWiseProject},
  year         = {2026},
  howpublished = {\url{https://github.com/LinkWiseProject/british-style-image-dataset}}
}
```
