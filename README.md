<h1>
  <picture>
    <source media="(max-width: 900px)" srcset="assets/header-mobile.svg" />
    <img src="assets/header.svg" width="900" alt="MingRay · Full-Stack Engineer，關注 TypeScript、React、Canvas 與 DuckDB" />
  </picture>
</h1>

工作上用 DuckDB 查詢大量資料，用 React 和 Canvas 把結果畫成可以操作的圖表。下面的 Side Projects 都是 **MingRay 與 Codex 共同開發**的作品。

[MR Coding 技術筆記](https://ntustray.github.io/mr-blog/) · [GitHub Kanban](https://github-kanban-ntustray.vercel.app/) · [所有公開專案](https://github.com/ntustRay?tab=repositories)

## <img src="assets/readme/icons/blocks.svg" width="26" height="26" alt="" /> 精選專案

### ChartBuilderLibrary · Canvas 圖表核心

用 TypeScript 和 Canvas 實作數值 XY 軸、資料座標轉換與圖形繪製。密集散點用 `Path2D` 批次繪製，減少逐點呼叫 Canvas API。Storybook 的 CI 透過 Framecheck CLI 比對 PR 前後的圖表截圖。

[Canvas、SVG、WebGL 與 WebGPU 選型筆記](https://ntustray.github.io/mr-blog/posts/tool-review-11-canvas-svg-webgl-webgpu/)

### Framecheck · Visual Regression Hub

在瀏覽器用 Web Worker 逐像素比對截圖，支援同步縮放和拖曳來查看差異。CLI 可接進 CI，批次比對並產出 JSON 與 HTML 報告。

[試用截圖比對](https://visual-regression-hub.vercel.app/demo) · [架構說明](https://visual-regression-hub.vercel.app/source) · [npm CLI](https://www.npmjs.com/package/@ntustray/visual-regression-cli)

### Shade Lab · 即時 AR 試妝

用 MediaPipe 定位臉部 landmarks，再由 WebGL2 合成唇妝、眼妝與腮紅。可用照片或相機試妝，並排比對原圖與妝效。照片留在裝置上。

[試用 AR 妝容](https://shade-room.vercel.app/)

### GitHub Kanban · Repository 看板與 Agent 協作

用 GitHub App 同步 repositories，以拖曳、優先級與標籤整理進度。使用者和 Agent 都能更新卡片，寫入時檢查版本，避免同時編輯互相覆寫。

[免登入試用](https://github-kanban-ntustray.vercel.app/demo) · [原始碼](https://github.com/ntustRay/github-kanban)

## <img src="assets/readme/icons/layers.svg" width="26" height="26" alt="" /> 更多共作專案

<details>
<summary>慢慢停、工程師選股網與時間選擇器的工程細節</summary>

### 慢慢停 · 三面後視鏡各看哪裡？

<picture>
  <source media="(max-width: 900px)" srcset="assets/readme/parking-mirrors-mobile.svg" />
  <img src="assets/readme/parking-mirrors.svg" width="900" alt="車身俯視圖。中央鏡朝向正後方，水平視角 72°。左右側鏡各朝外約 16°，水平視角各 64°。" />
</picture>

從駕駛座倒車入庫時，中央鏡用來看車後的路況，側鏡可以觀察車身和格線之間的距離。在 Three.js 裡，鏡頭朝向和視角是兩個獨立設定。圖中的虛線是鏡頭指向，扇形才是它能看到的範圍。可以打開分步示範，暫停後放大鏡面，對照同一時刻的三幅畫面。

[進入停車練習場](https://ntustray.github.io/parallel-parking-lab/) · [查看實機畫面](assets/readme/parallel-parking.webp) · [鏡頭設定原始碼](https://github.com/ntustRay/parallel-parking-lab/blob/12b4340c786989a9b88302fe1ebdadcc0d5e16df/camera-rig.js#L23-L50)

### 工程師選股網 · 一次查詢讀到哪一天的行情？

<picture>
  <source media="(max-width: 900px)" srcset="assets/readme/stock-data-mobile.svg" />
  <img src="assets/readme/stock-data.svg" width="900" alt="GitHub Actions 驗證上市與上櫃行情後發布 JSON 快照。Next.js 以同一個 commit SHA 讀取當次查詢所需檔案，會員追蹤清單由 Supabase 和 RLS 管理。" />
</picture>

如果上市行情已經更新、上櫃還停在前一個交易日，直接合併會讓同一張篩選表混進兩天的價格。更新程式會重抓並核對日期，必要資料仍不齊時，網站繼續提供上一份完整快照。讀取時固定同一個 commit SHA，同一次讀取用到的索引與個股資料就能對應到同一版。

[試用選股器](https://engineer-stock-web.vercel.app/) · [公開資料更新程式](https://github.com/ntustRay/engineer-stock-data) · [快照與會員資料的架構拆解](https://ntustray.github.io/mr-blog/posts/engineer-stock-09-architecture/)

### React DateTime Range Picker · 什麼時候該重新查詢？

<picture>
  <source media="(max-width: 900px)" srcset="assets/range-contract-mobile.svg" />
  <img src="assets/range-contract.svg" width="900" alt="有效編輯觸發 onChange 更新草稿，套用完整區間才觸發 onCommit。查詢 UTC 6 月 10 日時，當天 00:00 算入，6 月 11 日 00:00 歸入隔天。" />
</picture>

圖表可以把輸入欄位接到 `onChange`，把資料查詢接到 `onCommit`。這樣使用者改完起點、還在選終點時，圖表能繼續顯示上一次套用的結果。查詢採用半開區間 `[start, end)`，剛好在午夜的紀錄只會落進新的一天。元件傳遞 epoch 毫秒，顯示時才套用 IANA 時區。

[試選時間範圍](https://ntustray.github.io/react-datetime-range-picker/) · [元件 API 與範例](https://github.com/ntustRay/react-datetime-range-picker#range-contract) · [npm](https://www.npmjs.com/package/@ntustray/react-datetime-range-picker)

</details>

| 專案 | 實作重點與入口 |
| --- | --- |
| **Pixel Workbench** | 在瀏覽器裡人像去背、產生貼紙或替人臉加上馬賽克，同一批圖片能一起匯出 ZIP。[圖片工作台](https://pixel-workbench-eta.vercel.app/) · [原始碼](https://github.com/ntustRay/pixel-workbench) |
| **職域圖譜** | 把技能比對結果連回雙北職缺的原句，也能在履歷工作室編輯草稿、列印 PDF。[原始碼與本機啟動](https://github.com/ntustRay/ai-engineer-job-platform) · [資料規劃](https://github.com/ntustRay/ai-engineer-job-data) |
| **Dev Map Lab** | JS／TS 題目交給 Worker 裡的 QuickJS WASM 執行，筆記、作答與程式草稿存入 IndexedDB。[原始碼與本機啟動](https://github.com/ntustRay/dev-map-lab) |
| **Markdown Reader** | 用 Tauri 和 TypeScript 製作的本機 Markdown 編輯器。[原始碼](https://github.com/ntustRay/markdown-file-reader) |

## <img src="assets/readme/icons/check-check.svg" width="26" height="26" alt="" /> 和 Codex 一起開發

合作從一個能重現的問題開始。像是「午夜那筆資料會被算幾次」或「兩個市場的日期不同時，訪客會看到什麼」。先把預期結果說清楚，再一起比較做法、實作和補測試。Code review 時逐段讀 diff，回到同一個情境驗收，遇到不確定的行為，就查原始碼或用最小案例驗證。

## <img src="assets/readme/icons/book-open.svg" width="26" height="26" alt="" /> MR Coding 技術筆記

- [Coding Agent 需要多少 Harness？](https://ntustray.github.io/mr-blog/posts/coding-agent-harness-176-configurations/) 從 176 組實驗比較規劃、工具與上下文設定，讀懂哪些結論可以帶回自己的工作流程。
- [AI 都會寫程式了，刷 LeetCode 還在練什麼？](https://ntustray.github.io/mr-blog/posts/ai-era-leetcode-thinking/) 從讀題、對齊輸入輸出到解釋取捨，整理能帶回工作現場的練習。
- [Bun + Biome：讓 Agent 每次重跑都快一點](https://ntustray.github.io/mr-blog/posts/bun-biome-agent-iteration-compound-time/) 分開計算一次性的環境準備與每一輪檢查，看看省下的時間落在哪裡。

[瀏覽全部繁中筆記](https://ntustray.github.io/mr-blog/archive/)

<details>
<summary>最新五篇文章，每日更新</summary>

<!-- BLOG:START -->
- [\[News\] DuckDB 2.0.1 改了 MERGE 的多筆匹配行為，批次更新前先挑定來源列](https://ntustray.github.io/mr-blog/posts/duckdb-201-merge-source-deduplication/)
- [\[Guide\] Node.js 面試題：截圖比對一跑，為什麼其他 API 也變慢？](https://ntustray.github.io/mr-blog/posts/interview-node-worker-threads-screenshot-diff/)
- [\[Guide\] PostgreSQL 面試題：兩個請求同時建立標籤，怎麼拿到同一個 ID？](https://ntustray.github.io/mr-blog/posts/interview-postgresql-get-or-create/)
- [\[News\] Qwen Code 0.29.0：開 Git worktree 時，Agent 會讀哪份記憶？](https://ntustray.github.io/mr-blog/posts/qwen-code-worktree-workspace-memory/)
- [\[Guide\] TypeScript 面試題：升到 6.0，為什麼找不到 process？](https://ntustray.github.io/mr-blog/posts/interview-typescript-tsconfig-node-globals/)
<!-- BLOG:END -->

</details>

<details>
<summary>近期 GitHub 動態與語言統計</summary>

<!-- REPOS:START -->
- [mr-financial-blog](https://github.com/ntustRay/mr-financial-blog) <sub>2026-11-30</sub>
- [github-kanban](https://github.com/ntustRay/github-kanban) <sub>2026-11-30</sub>
- [mr-blog](https://github.com/ntustRay/mr-blog) <sub>2026-11-30</sub>
- [rust-auto-shutdown](https://github.com/ntustRay/rust-auto-shutdown) — Windows 自動關機工具：24 小時制時間、每週重複排程、單次倒數與模擬模式，以 Rust 與 egui 製作。 <sub>2026-11-29</sub>
- [engineer-stock-data](https://github.com/ntustRay/engineer-stock-data) <sub>2026-11-27</sub>
<!-- REPOS:END -->

<p>
  <img align="top" src="assets/stats.svg" width="380" alt="公開專案、Stars 與 Forks 數量" />
  <img align="top" src="assets/top-langs.svg" width="380" alt="公開專案的語言分布，以原始碼位元組計算" />
</p>

</details>

<!-- UPDATED:START -->
<sub>更新於 2026-11-30 · [GitHub Actions 每日更新](https://github.com/ntustRay/ntustRay/actions/workflows/update-profile.yml).</sub>
<!-- UPDATED:END -->

<sub>章節圖示採用 <a href="https://lucide.dev/">Lucide</a>。<a href="assets/readme/LICENSE-lucide.txt">圖示授權</a></sub>
