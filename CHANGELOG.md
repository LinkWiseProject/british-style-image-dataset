<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="CHANGELOG_zh.md">简体中文</a></p>

# Changelog

← [Back to README](README.md)

All notable changes to **British Architectural & Cultural Style Image Dataset** are documented in this file.

## [1.0.1] - 2026-12-30

### Added
- Top-of-page centered bilingual switcher (`English | 简体中文`) on all Markdown documentation files.
- Symmetrical Simplified Chinese documentation suite (`README_zh.md`, `DOCS_zh.md`, `DATASHEET_zh.md`, `DATA_LICENSE_zh.md`, `CHANGELOG_zh.md`, `examples/README_zh.md`).
- Bilingual `schema.json` (with `label_zh` and `description_zh`), Chinese-only `schema_zh.json`, and localized charts (`assets/preview_grid_zh.jpg`, `assets/stats_overview_zh.png`).

## [1.0.0] - 2026-12-30

### Added
- Initial public GitHub Demo release under `LinkWiseProject/british-style-image-dataset` covering 5 primary styles (Cottage, Dark Academia, Modern British, Tudor, Victorian).
- 25 curated 1280px demo preview images (5 per style) and 5x5 overview grid (`assets/preview_grid.jpg`).
- Full-dataset statistical summary chart (`assets/stats_overview.png`) reflecting the 17,526-image (39.23 GiB) full collection.
- Matching 25-row SQLite database (with `image_tags` and FTS5 full-text search), Parquet snapshot, JSONL mirror, and runnable examples under `examples/`.
