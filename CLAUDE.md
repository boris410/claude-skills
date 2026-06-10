# CLAUDE.md — AI 協作網頁風格樣板庫

這個 repo 是一個**可重複取用的 UI 設計風格樣板庫**。目的：日後與 AI 協作做網頁時，從這裡挑一個既有風格、套用它的設計規格，產出風格一致的頁面，而不是每次從零猜設計方向。

## 這個 repo 是什麼

- 57 個獨立、自包含的 HTML 風格範例，位於 `styles/NN-name.html`。
- 每個範例對應一份**結構化設計規格** `style-guides/NN-name.md`（字型、配色、招牌技法、程式片段、Do/Don't）。
- `style-guides/INDEX.md` 是 57 種風格的速查表。
- `index.html` 是把全部 57 種串起來的畫廊首頁。

## AI 該怎麼用這個庫（重要工作流程）

當使用者要「做一個 XX 頁面」時：

1. **挑風格**：先讀 `style-guides/INDEX.md`。依使用者情境或點名挑出 1-3 個候選。情境不明確時，先問使用者想要哪種調性，或直接推薦。
2. **讀規格**：只讀選定那一份 `style-guides/NN-name.md`（不要一次讀全部 57 份，浪費 context）。需要更多細節時才開對應的 `styles/NN-name.html` 原始檔當參考。
3. **產頁面**：依規格的字型、配色、招牌技法產出新頁面。**嚴格遵守下方「技術慣例」**，讓新頁面與庫內風格一致。
4. **（選用）登錄首頁**：若新頁面要放進這個 repo 的畫廊，依「如何新增一個風格」加進 `styles/` 與 `index.html`。

## 技術慣例（所有頁面共用，務必遵守）

- **純靜態單檔 HTML**，無建置流程、無 npm。每個檔案自包含、可直接 `open`。
- **`<html lang="zh-TW">`**，`<meta charset="UTF-8">`、`<meta name="viewport" content="width=device-width, initial-scale=1.0">`。
- **Tailwind CSS 透過 CDN**：`<script src="https://cdn.tailwindcss.com"></script>`。優先用 Tailwind utility class，風格專屬效果才寫進 `<style>`。
- **字型用 Google Fonts**：在 `<head>` 以 `<link>` 載入，並在 `<style>` 用 `* { font-family: ... }` 套用。字型選擇見各風格規格。
- **風格專屬 CSS**（自訂 class、`@keyframes`、漸層、陰影）集中寫在 `<head>` 的 `<style>` 區塊。
- **響應式**：使用 `max-w-*`、`md:`/`lg:` 斷點，確保桌機與行動皆可用。
- **頂部導覽列**固定一個返回畫廊的連結與風格標示：
  ```html
  <nav class="fixed top-4 left-4 right-4 ... z-50">
      <a href="../index.html">&larr; Back to Gallery</a>
      <span>#NN 風格名稱</span>
      <span>分類</span>
  </nav>
  ```
- **內容用繁體中文**（範例文案可中英混用，符合各風格調性）。

## 如何新增一個風格

1. 用下一個編號建立 `styles/NN-name.html`，遵守上面所有技術慣例。
2. 建立對應規格 `style-guides/NN-name.md`，沿用既有規格的模板（標題、分類、一句話、字型、配色、招牌技法、程式片段、Do/Don't）。配色與字型請填**實際用到的值**，不要捏造。
3. 在 `style-guides/INDEX.md` 對應分類表格新增一列。
4. 在 `index.html` 的卡片網格新增一張卡（沿用既有卡片結構）：
   ```html
   <a href="styles/NN-name.html" class="card-hover ...">
       <div class="h-40 ...">  <!-- 縮圖區，用該風格代表色 --> </div>
       <div class="p-5">
           <span class="text-xs font-medium text-slate-400">#NN</span>
           <h4 class="text-lg font-semibold text-slate-900">風格名稱</h4>
           <p class="text-sm text-slate-500 mt-1">一句話描述</p>
       </div>
   </a>
   ```

## 分類

- **General（01-19）**：通用元件與基礎風格（Minimalism、Glassmorphism、Skeuomorphism…）
- **Landing（20-27）**：著陸頁／行銷頁（Hero-Centric、Conversion-Optimized、Storytelling…）
- **BI-Analytics（28-37）**：儀表板／數據分析（Dashboard、Heatmap、Predictive…）
- **Modern（38-57）**：前衛潮流（Neubrutalism、Cyberpunk、Vaporwave、Spatial UI…）

## 注意

- 原始 `README.md` 的 1-19 風格清單與實際檔名**不符**（舊版內容），請以 `style-guides/INDEX.md` 與實際檔名為準。
- Tailwind CDN 僅適合開發／展示用途；若要正式上線高流量站，改用 Tailwind CLI 預編譯精簡 CSS。
