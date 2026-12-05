# GitHub Profile 專案架構

[Profile README](../../README.md) 同時含手動編輯的作品介紹與程式維護的清單。只想更新個別作品介紹時，先辨識產生器替換的 Markdown 標記區，避免下一次排程蓋過變更。

1. [update_profile.py](../../scripts/update_profile.py) 的 `main()` 分頁讀取 GitHub repository 資料，選取公開、非 fork 的專案。語言分布按原始碼位元組彙總；近期專案另依封存狀態、排除清單及最後 push 時間選取。
2. 程式讀取部落格 RSS 後，用 `section()` 更新 README 的指定區段，並以 `card()` 建立 [stats.svg](../../assets/stats.svg) 與 [top-langs.svg](../../assets/top-langs.svg)。RSS 清單為空時會中止寫入。
3. [Update profile](../../.github/workflows/update-profile.yml) 以 Python 3.12 執行，排程、手動觸發或指定路徑的 main push 都可能啟動。它只提交產生器負責的三份檔案，沒有變更便略過提交。

語法檢查可用 `python3 -m py_compile scripts/update_profile.py`。測試線上來源時，在本機 checkout 執行產生器，檢查這三份檔案的 diff 及 README 其他區段是否完整。
