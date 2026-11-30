# 日麻 LLM Wiki 運作日誌 (log.md)

本檔案為 append-only 格式，記錄知識庫所有重要的更新、攝取（Ingest）、問答沉澱（Synthesis）與維護檢查（Lint）。

---

## [2026-11-23] init | 建立知識庫架構與規範
- 建立目錄架構：`raw/` (articles, books, paipu), `wiki/` (concepts, rules, reviews, entities)
- 完成 `AGENTS.md`：確立現代數位日麻體系、雀魂段位戰規則基準、繁體中文術語、MPSZ 牌記法標準與四大操作工作流。
- 初始化 `wiki/index.md` 與 `wiki/log.md`。

## [2026-11-23] ingest | 批次攝取 4 篇日麻核心戰術來源
- 來源檔案：
  - `raw/articles/01_牌效率基礎_五區塊理論與浮牌價值.md`
  - `raw/articles/02_防守論基礎_現物筋牌與壁牌安全度階梯.md`
  - `raw/articles/03_押引論核心_先制立直應對與一向聽邊界.md`
  - `raw/articles/04_雀魂段位戰特化_避四機制與南場點況論.md`
- 新增 Wiki 概念與規則頁面：
  - `wiki/concepts/五區塊理論.md`
  - `wiki/concepts/浮牌價值論.md`
  - `wiki/concepts/完全防守.md`
  - `wiki/concepts/筋牌理論.md`
  - `wiki/concepts/壁牌理論.md`
  - `wiki/concepts/安全度階梯.md`
  - `wiki/concepts/先制立直應對.md`
  - `wiki/concepts/一向聽推進與攻守邊界.md`
  - `wiki/concepts/追擊立直.md`
  - `wiki/concepts/默聽判斷.md`
  - `wiki/concepts/點況論與南場戰略.md`
  - `wiki/rules/雀魂段位戰機制.md`
- 更新全站目錄：`wiki/index.md` 建立分類索引與雙向連結。

## [2026-11-23] presentation | 產出「段位賽中的最佳牌效率」投影片
- 目標路徑：`slides/段位賽中的最佳牌效率.html`
- 核心提煉概念：`wiki/concepts/五區塊理論.md`、`wiki/concepts/浮牌價值論.md`、`wiki/concepts/安全度階梯.md`、`wiki/rules/雀魂段位戰機制.md`。
- 整合 `assets/` 貓咪迷因圖與自定義 MPSZ 麻將牌 CSS 視覺組件，支援鍵盤導航、全覽縮圖與全螢幕播放。

## [2026-11-30] presentation | 完成「段位賽中的最佳牌效率」Graph 決策模型投影片 (全8頁)
- 製程遵循 Graph 思考法（大綱Gate 1 ➔ 腳本Gate 2 ➔ 代碼實作Gate 3）。
- 產出檔案：`slides/段位賽中的最佳牌效率.html`
- 升級亮點：
  - 全 8 個決策圖節點（Root、狀態分類器、剪枝運算、擴張賦值、局況調節器、中斷跳轉機、案例走查、終局收斂）。
  - 純 CSS 渲染 MPSZ 麻將牌（區塊分組標籤、赤寶牌陰影）。
  - 8 大迷因圖情境錨定（貓咪迷因系列）。
  - 鍵盤快捷鍵、全螢幕播放、決策樹九宮格全覽導覽。
