# AGENTS.md

- [README.md](README.md) 是 GitHub 公開個人頁。保留 Full-Stack Engineer 定位，專案、文章和圖片使用可公開查證的資料。本頁收錄的 Side Projects 由 MingRay 與 Codex 共同開發，介紹時保留共作署名。
- `scripts/update_profile.py` 用 Python 標準函式庫更新 README 內有標記的段落，以及 `assets/stats.svg` 和 `assets/top-langs.svg`。變更自動產生的內容時，調整產生器並保留 README 的起訖標記。
- 先用 `python -m py_compile scripts/update_profile.py` 檢查語法。需要檢查產生結果時，使用 Python 3.12 執行 `python scripts/update_profile.py`，再檢閱 README 與 SVG 的 diff。此步驟會讀取線上公開資料並更新本機檔案。

## 架構與交接

先讀[專案架構](agents/architecture/README.md)找出要改的資料流。看板從 [project.json](project.json) 讀取入口與驗證指令。程式流程變更後，以已啟用 RepoTrail 的 CodeGraph 執行 `codegraph sync`，核對 `.repotrail/workflow.json` 再一併提交。
