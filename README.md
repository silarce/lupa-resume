# Lupa 簡史（lupa-resume）

> **Lupa Heavy Industries & Demolition Corp.** —— 哈士奇「Lupa 首席拆家與巡邏執行官」的官方個人履歷與事蹟展示網站。

本專案以 **Nuxt 4** 與 **Nuxt UI v4** 建置，將毛孩的日常成長紀錄、拆家戰績、鄰里巡邏路線與生活點滴，包裝為兼具幽默敘事與現代化互動體驗的單頁式履歷網站。

---

## 專案特色

- **13 個主題章節完整呈現履歷架構**：
  - **焦點輪播（Carousel）**：響應式卡片與背景舞台切換，展示核心職能定位。
  - **硬體構造剖析（Specifications）**：可互動的哈士奇藍圖 SVG 構造圖與零件指標說明。
  - **關於 Lupa（About）**：進入視窗觸發的逐字顯現自傳介紹。
  - **學經歷（Experience）**：搭配滾動進場動畫的職涯晉升時間軸。
  - **破壞戰績統計（Achievement）**：整合 `vue-countup-v3` 的滾動數字動畫 KPI 卡片。
  - **拆家紀錄存證（Demolition Record）**：案件卡片與 Modal 彈窗，檢視現場照片與受災標的清單。
  - **四大巡邏據點（Stronghold）**：轉角 7-11、遊藝場保全亭、路口全家、巷口藥局等據點情報。
  - **成長時間軸（Timeline）**：從出生到現在的成長里程碑照片紀錄。
  - **生活照藝廊（Gallery）**：整合 `vue-easy-lightbox`，支援點擊放大與全螢幕縮放瀏覽。
  - **戰略合作夥伴（Strategic Partners）**：自訂 SVG 動畫呈現的犬貓夥伴卡片。
  - **未來規劃（Future）**：階段性目標與關鍵執行指標卡片。
  - **常見問題（FAQ）**：手風琴展開式官方問答澄清。
  - **聯絡 Lupa（Contact）**：含表單驗證的投餵、巡邏與拆家委託預約介面。
- **多主題配色與深淺色模式切換**：
  - 內建 **櫻花奶糖**、**薄荷汽水**、**經典商務** 三套主題色（定義於 `app/theme/themes.ts`），支援淺色 / 深色模式切換，並透過 Cookie 與 SSR `<head>` 注入維持跨頁與重新整理後的一致視覺。
- **章節快速導覽（Side Menu）**：
  - 右下角懸浮導覽按鈕，結合 `IntersectionObserver` 自動偵測目前瀏覽章節並支援平滑捲動定位。
- **GitHub Pages 自動化靜態部署**：
  - 推送至 `master` 分支時，自動透過 GitHub Actions 執行 `nuxt generate` 產生靜態網站並部署至 GitHub Pages。

---

## 技術棧

- **核心框架**：[Nuxt 4](https://nuxt.com/)（`^4.6.4`）、[Vue 3](https://vuejs.org/)（`^3.5.44`）、TypeScript
- **UI 與樣式**：[Nuxt UI v4](https://ui.nuxt.com/)、[Tailwind CSS v4](https://tailwindcss.com/)
- **互動與動畫**：`motion-v`、`@vueuse/core`、`vue-countup-v3`、`vue-easy-lightbox`
- **程式碼品質**：`@nuxt/eslint`、`eslint`

---

## 專案結構

```text
lupa-resume/
├── .github/workflows/deploy.yml   # GitHub Pages 自動建置與部署流程
├── app/
│   ├── app.vue                    # 全站外框（Header、Footer、ThemeSwitcher）
│   ├── assets/css/                # 全域樣式與自訂色階 (main.css, palettes.css)
│   ├── components/
│   │   ├── ThemeSwitcher/         # 主題色與深淺色切換元件
│   │   ├── card/Destroy/          # 破壞戰績 KPI 數字卡片
│   │   ├── container/             # 版面容器元件
│   │   └── pages/home/            # 首頁 13 個章節元件與 SideMenu
│   ├── composables/useSiteTheme.ts # 主題狀態管理（Cookie + useState）
│   ├── layouts/default.vue        # 預設版型
│   ├── pages/index.vue            # 首頁入口（彙整各履歷章節）
│   ├── plugins/site-theme.ts      # 動態注入主題 CSS 變數至 <head>
│   └── theme/themes.ts            # 主題配色與 token 設定檔
├── public/img/                    # 輪播、拆家存證、時間軸與生活照圖檔
├── nuxt.config.ts                 # Nuxt 設定
└── package.json                   # 相依套件與指令腳本
```

---

## 本機開發與建置

### 安裝相依套件

```bash
npm install
```

### 啟動開發伺服器

```bash
npm run dev
```

啟動後預設可在 `http://localhost:3000` 預覽網站。

### 其他常用指令

```bash
# 建置正式環境輸出
npm run build

# 產生靜態網站（SSG，輸出至 .output/public）
npm run generate

# 預覽建置結果
npm run preview
```

---

## 專業技能成長（Skill Growth & Quantified Impact）

透過本專案共 **52 次 Git 迭代開發**、**20 個 Vue 檔案（含 17 個自訂元件）** 與完整 **GitHub Pages CI/CD 靜態部署** 的實戰打磨，開發者達成以下三項核心能力的顯著躍遷：

| 核心能力 | 起始狀態 | 達成階段 | 專案實戰量化成果與能力驗證 |
| :--- | :--- | :--- | :--- |
| **Vue / Nuxt 前端開發** | 陌生 | **熟悉** | 獨立完成 **13 個首頁業務章節**、**17 個模組化 Vue 元件**與 **1 組客製化 Composable（`useSiteTheme`）**，全面採用 `<script setup lang="ts">` 與 TypeScript 嚴格型別；掌握 **SSR + Cookie 狀態同步**、**`IntersectionObserver` 滾動偵測**、**響應式斷點適配（RWD）**、**表單驗證**與 **3 套主題 × 深淺色雙模式（共 6 種視覺狀態）** 架構設計，並成功串接 **4 套外部動畫與互動套件**（`motion-v`、`@vueuse/core`、`vue-countup-v3`、`vue-easy-lightbox`）。 |
| **Vibe Coding（AI 協作開發）** | 陌生 | **會用** | 建立「**需求拆解 → 提示詞迭代 → 程式碼審查 → 除錯收斂**」的 AI 輔助開發工作流，將全站設計、SVG 動態插畫（藍圖架構與犬貓夥伴動畫）、樣式 token 系統與 GitHub Actions 部署流程由零推進至上線；累計完成 **52 筆功能與修復提交**，能精準識別並修正跨裝置跑版（手機版 Carousel 遮擋）、SSR 水合與 Modal 捲動軸跳動等實務問題，顯著提升從原型發想到正式發佈的交付效率。 |
| **GitHub Actions 自動化部署（CI/CD）** | 陌生 | **有經驗** | 從零撰寫 `.github/workflows/deploy.yml` 雙階段部署管線（**`build` → `deploy` 2 個 Job、7 個自動化步驟**），串接 `master` 分支觸發與 `workflow_dispatch` 手動觸發機制；配置 **OIDC 權限控管**（`pages: write`、`id-token: write`）、**`concurrency` 佇列防衝突保護**、**Node.js 24 + `npm ci` 快取建置**與 **SSG 靜態產物發佈**（`npx nuxt generate`），並完成 **3 輪以上跨環境部署排錯**（含動態注入 `NUXT_APP_BASE_URL` 修正 GitHub Pages 子路徑靜態資源、升級 Node 24 與設定 `build.transpile`），實現 push 後全自動零手動介入上線。 |

### 關鍵能力里程碑拆解

- **Vue 生態系實務熟悉度躍升（0 → 獨立交付完整 Nuxt 4 SSG 專案）**：
  - **元件化與狀態管理**：拆分出 **17 個高內聚元件**，整合 `@nuxt/ui`（`UCarousel`、`UModal`、`UAccordion`、`UForm`、`UPopover` 等）與跨層級狀態共享（`useState` + `useCookie`）。
  - **視覺與效能最佳化**：實作進場動畫、逐字顯現特效與滾動計數器，並完成 **21 張 WebP 圖檔資源** 最佳化與生產環境 `baseURL` 路徑相容處理，順利透過 `nuxt generate` 產出零錯誤靜態站點。
- **Vibe Coding 實戰應用能力建立（0 → 具備高效人機協作與品質把關能力）**：
  - **設計轉實作**：運用 AI 快速探索排版與文案風格，維持全站一致的企業級幽默敘事語調與 CSS 語意變數架構（`--ui-primary`、`--ui-bg` 等）。
  - **問題定位與品質把關**：不僅止於生成程式碼，亦能針對生成結果進行 **ESLint 規範檢查**、**build/deploy 除錯（如 `transpile: ["vue-countup-v3"]`、Node 24 CI 環境升級）** 與 **RWD 細節修正**，確保 AI 產出符合正式上線標準。
- **GitHub Actions CI/CD 實戰落地（0 → 獨立建置並除錯自動化靜態部署流水線）**：
  - **管線設計與權限治理**：掌握 GitHub Pages 官方 Action 工作流（`actions/checkout@v4`、`actions/setup-node@v4`、`upload-pages-artifact@v3`、`deploy-pages@v4`），獨立設定最小權限原則與 `concurrency` 並行保護，避免多次推送互相覆蓋。
  - **生產環境相容與故障排除**：透過實際 CI 執行回饋定位並解決 **環境版本差異（Node 升級至 24）**、**第三方 ESM 套件轉譯失敗（`vue-countup-v3`）** 與 **子路徑 `/lupa-resume/` 靜態圖檔 404 問題**，確保每一次推送皆可穩定產出並部署至線上環境。