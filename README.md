# Side Projects — AI-Co-developed Personal Android Apps

> Three local-first Android apps, built and iterated with an AI coding partner.
> Showcase only: architecture, features, and engineering discipline. Source code and personal data stay private.

![Side projects overview](assets/08-side-projects.svg)

**Problem → Solution → Value**
- Problem: personal data scattered across apps, privacy and ownership not in my hands; off-the-shelf tools don't fit real family workflows; ideas are many, landing them is slow.
- Solution: co-develop three personal Android apps with AI — family finance, family trip planning, footprint history — on a local-first architecture with data on device.
- Value: three apps in daily use and continuously iterated; full version management, testing, signing, and release process; an AI-collaboration methodology transferable to engineering work.

---

## The Apps

### 《家底》Jiadi — Family Finance · v0.2.68
A household finance ledger for one device, one family.

- Five tabs: Overview / Assets / Cashflow / Insurance / Settings
- Monthly closing with change decomposition — every month-end delta traced to its sources
- Assets across Taiwan / US / mainland China markets, real-estate valuation, insurance policies
- Layered statistics: household first, then per-member; joint assets counted once
- Encrypted local storage, biometric unlock, import preview with automatic snapshot before writing
- Excel template import, OCR-assisted entry with per-item human confirmation

### 《家遊記》Jiayouji — Family Trip Planning · v0.1.13
Plan a three-generation family trip in the app, share it with family for voting and rating.

- Place granularity: city → place → experience record, linked by ID to the footprint app
- Three-layer scoring kept separate: external rating / fit rating / own experience rating
- Parameter planning (date, party, budget, drive-time limit) generating draft itineraries
- Daily timeline, route playback, load warnings for elders and young children
- Publish modes: pick-one-of-three / go-or-not / decided itinerary, shared via a web board
- AI optimisation suggestions (provider-switchable, own API key) — suggestions never auto-applied

### 《踩點史記》Caidian Shiji — Footprint History · v1.9.33
A personal gazetteer of places visited, planned, and remembered.

- Map / Chronicle / Standings / Profile / Guide tabs, place-library denominators selectable (100 / 157 / 300)
- Auto check-in (elapsed time + movement) and local calendar scanning — future plans only, per-item confirmation
- Photo EXIF location reading, snapshots with two-step delete confirmation
- Widgets: large map, small recent places; clean no-seed builds, data separated from the app
- Manual version always matches the installed build

---

## Architecture — Local-First by Design

- **Data on device**: no account, no backend; uninstall removes the data, backup is a user-controlled export
- **Clean builds**: release APKs carry no personal seed data; restore happens through import preview
- **Same-signing upgrades**: overwrite install preserves data across versions
- **Confirmation queues**: anything scanned or suggested (calendar plans, AI suggestions, ratings) waits for per-item human confirmation — never silent writes
- **External APIs guarded**: own keys stored masked on device, request counting, 80% warning, hard stop at free-tier limits
- **Foldable-aware UI**: layouts verified folded and unfolded; consistent controls, style, and position across pages

## AI Collaboration Workflow

1. **Spec first** — requirements and rules recorded before building; record/build boundary is explicit
2. **Build the whole list** — feedback batched item by item, implemented in one pass
3. **Root-cause fixes** — recurring defects traced to mechanism, not patched per screen; consistency sweeps app-wide
4. **Changed-area testing** — unit tests scoped to what changed; real-device confirmation stated plainly, never claimed from tests alone
5. **Version discipline** — every release: version number, date, additions, fixes, known limits in commit message and CHANGELOG
6. **Human owns the irreversible** — release publishing, payments, signing-key backups, and final confirmation stay with the product owner

## Version Discipline

| App | Current | Iterations |
|---|---|---|
| 《家底》Jiadi | v0.2.68 | 68+ releases |
| 《家遊記》Jiayouji | v0.1.13 | 13+ releases |
| 《踩點史記》Caidian Shiji | v1.9.33 | 33+ releases in the 1.9 line |

See [CHANGELOG.md](CHANGELOG.md) for the summary history.

---

# 個人專案 — 與 AI 協作開發的 Android App

> 三款本地優先 Android App，與 AI 協作開發並持續迭代。
> 本 repo 僅作展示：架構、功能與工程紀律。原始碼與個人資料不公開。

**問題 → 方案 → 價值**
- 問題：個人資料散落各 App，隱私與主權不在自己手上；現成工具不符合家庭實際使用流程；想法多、落地慢，缺完整產品迭代經驗。
- 方案：與 AI 協作開發三款個人 Android App——家庭財務、旅行規劃、足跡記錄——本地優先架構，資料存於裝置端。
- 價值：三款 App 持續迭代使用中；完整版本管理、測試、簽名與發布流程；AI 協作開發方法論可遷移至工程場景。

## 三款 App

### 《家底》家庭財務 · v0.2.68
單裝置、一個家庭的財務帳本。

- 五分頁：總覽／資產／收支／保險／設定
- 月結與變化拆解——每月差異可追溯來源
- 台灣／美國／中國大陸市場資產、不動產估值、保險保單
- 分層統計：家戶優先、再到成員；共同資產只計一次
- 本地加密儲存、生物辨識解鎖、匯入預覽＋寫入前自動快照
- Excel 範本匯入、OCR 輔助輸入逐項人工確認

### 《家遊記》家庭旅行規劃 · v0.1.13
在 App 規劃三代家庭旅行，分享給家人投票與評分。

- 地點粒度：城市 → 地點 → 體驗紀錄，以 ID 與足跡 App 關聯
- 三層評分分開呈現：外部評分／適配評分／自家體驗評分
- 參數規劃（日期、人數、預算、車程上限）產生草稿行程
- 逐日時間軸、路線播放、長輩與幼兒負荷提醒
- 發布模式：三選一／去不去／已定案推送，經網頁分享板給家人
- AI 優化建議（供應商可切換、自備金鑰）——建議永不自動套用

### 《踩點史記》足跡記錄 · v1.9.33
個人到訪、計劃與回憶的地誌。

- 地圖／史記／戰況／設定檔／指引分頁，地點庫分母可選（100／157／300）
- 自動打卡（時間＋移動雙條件）與本機行事曆掃描——只關心未來計劃，逐項確認
- 照片 EXIF 定位讀取、存檔點快照、刪除二次確認
- 小工具：大尺寸地圖、小尺寸近期地點；乾淨無種子版本，資料與 App 分離
- 說明書版本永遠與安裝版本一致

## 架構 — 本地優先

- **資料在裝置端**：無帳號、無後端；解除安裝即刪除，備份由使用者掌控匯出
- **乾淨版本**：發布 APK 不含個人種子資料；還原經匯入預覽
- **同簽名升級**：覆蓋安裝保留資料
- **確認佇列**：掃描或建議產生的內容（行事曆計劃、AI 建議、評分）一律逐項人工確認，永不靜默寫入
- **外部 API 護欄**：自備金鑰裝置端遮罩儲存、請求計數、80% 警告、免費額度硬停止
- **折疊螢幕適配**：摺疊／展開版面皆驗證；控制項樣式與位置全 App 一致

## AI 協作流程

1. **規格先行**——需求與規則先記錄；記錄與動工邊界明確
2. **整批實作**——回饋逐項累積，一次做完整批
3. **根因修正**——重複缺陷追機制，不逐頁打補丁；一致性全 App 掃描
4. **改動範圍測試**——單元測試只測改動部分；真機確認如實說明，不以測試冒充
5. **版本紀律**——每次發布：版本號、日期、新增、修正、已知限制，寫入 commit 與 CHANGELOG
6. **不可逆事項歸人**——發布、付款、簽名金鑰備份、最終確認，永遠由產品決策者執行

## 經歷可視化（離線版）/ Career Visualization (Offline)

**直接下載 / Direct download：**

- 📄 [下載 resume.html（單檔，離線開啟）](https://raw.githubusercontent.com/MessiC/messi-side-projects/main/resume.html) — Download `resume.html` (single file, opens offline)
- 📦 [下載整個 repo（ZIP）](https://github.com/MessiC/messi-side-projects/archive/refs/heads/main.zip) — Download the whole repository (ZIP)

下載 `resume.html` 後直接以瀏覽器開啟即可瀏覽，無需連網、無需伺服器。Download `resume.html` and open it in any browser — fully self-contained, works offline.
