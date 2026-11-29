<h1>
  <picture>
    <source media="(max-width: 900px)" srcset="assets/header-mobile.svg" />
    <img src="assets/header.svg" width="1040" alt="MingRay · Full-Stack Engineer" />
  </picture>
</h1>

我是 MingRay，從前端走到全端。工作上，我用 TypeScript、React、Canvas 和 DuckDB 查詢大量資料、繪製互動圖表。工作之外，我做瀏覽器影像工具，也做過一款能坐進駕駛座練習停車的 3D 遊戲。

[閱讀 MR Coding 技術筆記](https://ntustray.github.io/mr-blog/) · [瀏覽公開專案](https://github.com/ntustRay?tab=repositories)

## 精選作品

### 慢慢停 · Parallel Parking Lab

坐進駕駛座，從三面後視鏡判斷車身和路緣的距離。可以先看分步示範，再自己練習路邊停車、倒車入庫、S 彎和迴轉。我用 Three.js 和 WebGL 做出車輛動態與碰撞判定，也把練習場打包成可離線執行的單一 HTML。

[![慢慢停的第一人稱駕駛畫面，從中央與左右後視鏡可以看到車後的街道](assets/readme/parallel-parking.webp)](https://ntustray.github.io/parallel-parking-lab/)

**[進入停車練習場](https://ntustray.github.io/parallel-parking-lab/)** · [查看原始碼](https://github.com/ntustRay/parallel-parking-lab)

### 瀏覽器影像工具

- **Shade Lab · AR 妝容** — 開啟相機或選一張照片，並排比較上妝前後的差異。MediaPipe 追蹤臉部，WebGL2 合成妝效，照片留在裝置上。[試用妝容](https://shade-room.vercel.app/)
- **Pixel Workbench** — 在瀏覽器用 Canvas 和 MediaPipe 替人像去背、製作貼紙、遮住人臉，再把整批結果匯出成 ZIP。[開啟圖片工作台](https://pixel-workbench-eta.vercel.app/) · [原始碼](https://github.com/ntustRay/pixel-workbench)
- **Framecheck** — 把兩個版本的 UI 截圖配對，同步縮放、拖曳，檢查哪些像素改變了。圖片比對在 Web Worker 裡執行。[試用截圖比對](https://visual-regression-hub.vercel.app/demo) · [架構說明](https://visual-regression-hub.vercel.app/source)

### 資料與學習工具

- **工程師選股網** — 用多個條件篩選台股，再看個股走勢、財報與同業比較。GitHub Actions 更新公開行情，會員可以另存追蹤清單。[開啟選股器](https://engineer-stock-web.vercel.app/) · [資料更新程式](https://github.com/ntustRay/engineer-stock-data)
- **職域圖譜** — 探索雙北工程職缺，對照自己的技能與職缺原文，再用履歷工作室整理可列印的 PDF。[原始碼與本機啟動方式](https://github.com/ntustRay/ai-engineer-job-platform) · [資料規劃](https://github.com/ntustRay/ai-engineer-job-data)
- **Dev Map Lab** — 沿著學習路線讀教材、寫筆記，在瀏覽器執行 JS／TS 題目的測資。用 QuickJS WASM 和 Web Worker 隔離程式執行，IndexedDB 保存學習進度。[原始碼與本機啟動方式](https://github.com/ntustRay/dev-map-lab)

<details>
<summary>專案管理、React 元件與本機編輯器</summary>

- **GitHub Kanban** — 把 GitHub repositories 放上六欄看板，用拖曳或 Agent API 更新進度與備註。[開啟看板](https://github-kanban-ntustray.vercel.app/) · [免登入試用](https://github-kanban-ntustray.vercel.app/demo) · [原始碼](https://github.com/ntustRay/github-kanban)
- **React DateTime Range Picker** — 為圖表和 logs 選取時間區間。元件以時間戳記交換資料，支援 IANA 時區，分開處理編輯中的範圍和已送出的範圍。[試用元件](https://ntustray.github.io/react-datetime-range-picker/) · [npm](https://www.npmjs.com/package/@ntustray/react-datetime-range-picker) · [原始碼](https://github.com/ntustRay/react-datetime-range-picker)
- **Markdown Reader** — 用 Tauri 與 TypeScript 製作的本機 Markdown 編輯器。[原始碼](https://github.com/ntustRay/markdown-file-reader)

</details>

## MR Coding 技術筆記

我用繁體中文記下實作時遇到的問題、試過的做法，以及怎麼驗證結果。

- [Coding Agent 需要多少 Harness？](https://ntustray.github.io/mr-blog/posts/coding-agent-harness-176-configurations/) 把研究裡的 176 組實驗拆開看，釐清規劃、工具和上下文設定各自影響了什麼。
- [AI 都會寫程式了，刷 LeetCode 還在練什麼？](https://ntustray.github.io/mr-blog/posts/ai-era-leetcode-thinking/) 從讀題、對齊輸入輸出到解釋取捨，整理我會帶回工作現場的練習。
- [Bun + Biome：讓 Agent 每次重跑都快一點](https://ntustray.github.io/mr-blog/posts/bun-biome-agent-iteration-compound-time/) 把一次性的環境準備和每輪檢查分開算，看看工具省下的時間花在哪裡。

[瀏覽所有文章](https://ntustray.github.io/mr-blog/archive/)

<details>
<summary>最新五篇文章，每日更新</summary>

<!-- BLOG:START -->
- [\[Guide\] PostgreSQL 面試題：兩個請求同時建立標籤，怎麼拿到同一個 ID？](https://ntustray.github.io/mr-blog/posts/interview-postgresql-get-or-create/)
- [\[News\] Qwen Code 0.29.0：開 Git worktree 時，Agent 會讀哪份記憶？](https://ntustray.github.io/mr-blog/posts/qwen-code-worktree-workspace-memory/)
- [\[Guide\] TypeScript 面試題：升到 6.0，為什麼找不到 process？](https://ntustray.github.io/mr-blog/posts/interview-typescript-tsconfig-node-globals/)
- [\[Guide\] npm 自動發版怎麼驗收？從 CLI tarball 查到 OIDC](https://ntustray.github.io/mr-blog/posts/npm-oidc-release-verification/)
- [\[Guide\] 用 GA4 做 GitHub Pages 瀏覽量（2）：程式架構、JSON 快取與自動部署](https://ntustray.github.io/mr-blog/posts/ga4-apps-script-page-views-2/)
<!-- BLOG:END -->

</details>

## 我如何與 AI 一起工作

我先用領域知識釐清需求，寫下能驗收的行為，再和 Agent 做一個小到可以驗證的改動。遇到異常就一起追根因，保留能重現問題的案例。合併前我會逐段讀 diff，跑過代表性的端到端流程，把還有疑問的取捨帶回團隊討論。

<details>
<summary>近期 GitHub 動態與語言統計</summary>

<!-- REPOS:START -->
- [rust-auto-shutdown](https://github.com/ntustRay/rust-auto-shutdown) — Windows 自動關機工具：24 小時制時間、每週重複排程、單次倒數與模擬模式，以 Rust 與 egui 製作。 <sub>2026-11-29</sub>
- [mr-financial-blog](https://github.com/ntustRay/mr-financial-blog) <sub>2026-11-29</sub>
- [mr-blog](https://github.com/ntustRay/mr-blog) <sub>2026-11-29</sub>
- [engineer-stock-data](https://github.com/ntustRay/engineer-stock-data) <sub>2026-11-27</sub>
- [github-kanban](https://github.com/ntustRay/github-kanban) <sub>2026-11-27</sub>
<!-- REPOS:END -->

<p>
  <img align="top" src="assets/stats.svg" width="380" alt="公開原創 GitHub 專案、Stars 與 Forks 數量" />
  <img align="top" src="assets/top-langs.svg" width="380" alt="公開原創專案的語言分布，以原始碼位元組計算" />
</p>

</details>

<!-- UPDATED:START -->
<sub>更新於 2026-11-29 · [GitHub Actions 每日更新](https://github.com/ntustRay/ntustRay/actions/workflows/update-profile.yml).</sub>
<!-- UPDATED:END -->
