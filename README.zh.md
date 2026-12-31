# Cyber（fifaba）· 中文版

> 語言 / Language：中文（本檔）｜[English](README.en.md)

十年以上企業運營管理經驗。過去報表靠人手湊，現在用 Python 把它變成可重複執行的流程：把數據放進去，雙擊一下，Excel、Word 摘要、異常清單一起出來。

**求職方向**：香港（九龍 / 港島）運營分析、數據分析；遠程數據分析崗位。

## 作品集（自己寫的）

這 4 個倉庫都帶 `portfolio` topic，可以直接用下面的連結篩出來：
[`github.com/fifaba?tab=repositories&q=topic%3Aportfolio`](https://github.com/fifaba?tab=repositories&q=topic%3Aportfolio)

### 1. monthly-report-automation · 月度經營報表自動化

多店零售的月度報表流程：讀入原始明細 → 清洗異常 → 算核心指標 → 輸出 Excel（含原生圖表）、Word 管理層摘要、異常清單 CSV。

- 技術：Python · pandas · openpyxl · python-docx
- 驗證：用內建演示數據跑通，讀入 1,906 筆、有效 1,901 筆、淨營收 1,895,670、697 單、客單價 2,732、異常 10 條；Excel 8 個工作表 + 2 張原生圖表；`tests/smoke_test.py` 19 項斷言全過
- 倉庫：[monthly-report-automation](https://github.com/fifaba/monthly-report-automation)

### 2. hk-property-price-analysis · 香港樓價與地產指數

香港私人住宅售價指數 與 恒生地產分類指數（^HSNP）的滯後相關性研究，2015-01 至 2026-10。

- 技術：Python · Jupyter Notebook · 時間序列統計
- 產出：Notebook + 6 頁中英雙語說明 + 分析報告
- 倉庫：[hk-property-price-analysis](https://github.com/fifaba/hk-property-price-analysis)

### 3. cli-anything-powerbi · Power BI 專案自動生成

用一份 `spec.json` 描述模型與圖表，配 CSV/XLSX 數據，自動產出可被 Power BI Desktop 打開的 PBIP 專案（TMDL 模型 + PBIR 報表），並自帶 schema 自查。

- 技術：Python · Power BI · PBIP / TMDL / PBIR
- 驗證：生成後在 Power BI Desktop 刷新成功，`pbip_check.py` 自查通過
- 倉庫：[cli-anything-powerbi](https://github.com/fifaba/cli-anything-powerbi)

### 4. game-and-watch-manhole · 1981 掌機復刻

Nintendo 1981 年 Game & Watch《MANHOLE》復刻：Python/tkinter 桌面版 + HTML5 網頁版。

- 技術：Python · tkinter · HTML5
- 直接玩：[fifaba.github.io/game-and-watch-manhole](https://fifaba.github.io/game-and-watch-manhole/)
- 倉庫：[game-and-watch-manhole](https://github.com/fifaba/game-and-watch-manhole)

## Fork 的倉庫（學習用，不當作品）

| 倉庫 | 用途 |
| --- | --- |
| [pandas](https://github.com/fifaba/pandas) | 讀源碼學資料處理的實現方式，帶 `reference` topic |
| [SponsorBlock](https://github.com/fifaba/SponsorBlock) | 瀏覽器擴充的工程結構參考 |
| [awesome-vpn](https://github.com/fifaba/awesome-vpn) | 資料整理與清單維護方式參考 |

這三個都標了 `learning` + `fork` topic，和作品集分開；主頁 Pinned 只釘 4 個作品集。

## 技術棧

- 語言與分析：Python（pandas / NumPy / matplotlib / openpyxl / python-docx）、SQL
- 商業智能：Power BI（PBIP 自動化）、Excel / WPS 辦公自動化
- 工程習慣：Jupyter Notebook、Git、自動化測試與驗證腳本

## 倉庫導覽

| 想看什麼 | 去哪裡 |
| --- | --- |
| 我的作品集 | [`?tab=repositories&q=topic%3Aportfolio`](https://github.com/fifaba?tab=repositories&q=topic%3Aportfolio) |
| 我寫的全部專案（不含 fork） | [`?tab=repositories&type=source`](https://github.com/fifaba?tab=repositories&type=source) |
| 我 fork 的學習資料 | [`?tab=repositories&type=fork`](https://github.com/fifaba?tab=repositories&type=fork) |
| 英文版說明 | [README.en.md](README.en.md) |
