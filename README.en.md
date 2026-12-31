# Cyber (fifaba) · English

> 語言 / Language：[中文](README.zh.md)｜English（this file）

15+ years in business operations management. Reporting used to be manual assembly; now it is a repeatable Python pipeline — drop the data in, double-click, and Excel, a Word summary and an anomaly list come out together.

**Open to**: operations analytics / data analyst roles in Hong Kong (Kowloon, Hong Kong Island), plus remote data analyst positions.

## Portfolio (self-built)

All four repos carry the `portfolio` topic, so this link filters them out of everything else:
[`github.com/fifaba?tab=repositories&q=topic%3Aportfolio`](https://github.com/fifaba?tab=repositories&q=topic%3Aportfolio)

### 1. monthly-report-automation — monthly ops reporting

The month-end reporting loop for multi-store retail: load raw line items → clean anomalies → compute core metrics → export an Excel workbook (with native charts), a Word management summary and a CSV anomaly list.

- Stack: Python · pandas · openpyxl · python-docx
- Verified: bundled demo data reads 1,906 rows, 1,901 valid, net revenue 1,895,670, 697 orders, average ticket 2,732, 10 anomalies; Excel output has 8 worksheets and 2 native charts; `tests/smoke_test.py` passes 19 assertions
- Repo: [monthly-report-automation](https://github.com/fifaba/monthly-report-automation)

### 2. hk-property-price-analysis — HK property prices vs index

Lead–lag correlation between the Hong Kong private domestic price index and the Hang Seng Properties Index (^HSNP), 2015-01 to 2026-10.

- Stack: Python · Jupyter Notebook · time-series statistics
- Output: notebook + 6-page bilingual README + analysis report
- Repo: [hk-property-price-analysis](https://github.com/fifaba/hk-property-price-analysis)

### 3. cli-anything-powerbi — generated Power BI projects

Describe the model and visuals in one `spec.json`, point at CSV/XLSX data, and get an openable Power BI PBIP project (TMDL semantic model + PBIR report) with a built-in schema self-check.

- Stack: Python · Power BI · PBIP / TMDL / PBIR
- Verified: refreshes in Power BI Desktop after generation, `pbip_check.py` passes
- Repo: [cli-anything-powerbi](https://github.com/fifaba/cli-anything-powerbi)

### 4. game-and-watch-manhole — 1981 handheld remake

A remake of Nintendo's 1981 Game & Watch "MANHOLE": Python/tkinter desktop build plus an HTML5 browser build.

- Stack: Python · tkinter · HTML5
- Play instantly: [fifaba.github.io/game-and-watch-manhole](https://fifaba.github.io/game-and-watch-manhole/)
- Repo: [game-and-watch-manhole](https://github.com/fifaba/game-and-watch-manhole)

## Forked repos (learning only, not claimed as my work)

| Repo | Why it is here |
| --- | --- |
| [pandas](https://github.com/fifaba/pandas) | Reading the source to learn how data operations are implemented; tagged `reference` |
| [SponsorBlock](https://github.com/fifaba/SponsorBlock) | Reference for browser-extension engineering structure |
| [awesome-vpn](https://github.com/fifaba/awesome-vpn) | Reference for curating and maintaining a data list |

All three carry `learning` + `fork` topics, kept separate from the portfolio; the profile Pinned section only pins the four portfolio repos.

## Tech stack

- Languages and analysis: Python (pandas / NumPy / matplotlib / openpyxl / python-docx), SQL
- BI: Power BI (PBIP automation), Excel / WPS office automation
- Engineering habits: Jupyter Notebook, Git, automated tests and verification scripts

## Repo guide

| What you want | Where to go |
| --- | --- |
| My portfolio | [`?tab=repositories&q=topic%3Aportfolio`](https://github.com/fifaba?tab=repositories&q=topic%3Aportfolio) |
| All repos I wrote (no forks) | [`?tab=repositories&type=source`](https://github.com/fifaba?tab=repositories&type=source) |
| Forks I learn from | [`?tab=repositories&type=fork`](https://github.com/fifaba?tab=repositories&type=fork) |
| Chinese version | [README.zh.md](README.zh.md) |
