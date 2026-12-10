# 5457 Travel Plan 🧭

個人旅行行程，手機優先的靜態網站（HTML + CSS + JS，無需安裝任何套件）。格式參考 [Travel_Plan](https://github.com/Ashur5457/Travel_Plan)。

## 🌐 網站

👉 **[ashur5457.github.io/5457travelplan](https://ashur5457.github.io/5457travelplan/)**

> 在 GitHub 上直接點資料夾裡的 `index.html` 只會看到原始碼，請用上面的網站連結打開。

## 🌏 行程

| 目的地 | 日期 | 行程 |
| --- | --- | --- |
| 🍁 關西紅葉 → 橫濱電池討論會 | 2026/11/22–24 | [打開行程 ↗](https://ashur5457.github.io/5457travelplan/kansai-1122/) |

## ✨ 功能

- 📱 手機單欄閱讀、日期分頁固定在頂端
- 🕒 依東京時間自動打開「今天」，並標出「現在」的行程
- 🗺️ 每個地點一鍵開 Google Maps，並可「🧭 上一站 → 這站」導航（電車／巴士用大眾運輸，1.5 km 內用步行）
- 📍 「從我現在位置 → 下一站」一鍵導航
- 🗺️ 當日地圖是嵌入的 Google 地圖，依行程自動分段：🚶 同一區走路的幾站畫成多站步行路線、🚃 跨區搭車畫成大眾運輸路線；點段落切換、點行程編號跳到所在段落，每段都能「在 Google Maps 開啟」
- ✅ 行前清單（只存在本機瀏覽器）

## 🤖 AI skill（Claude／Codex）

做法整理成 skill `travelplan`，兩份內容相同：

- Claude Code：[`.claude/skills/travelplan/SKILL.md`](.claude/skills/travelplan/SKILL.md)
- Codex：[`.agents/skills/travelplan/SKILL.md`](.agents/skills/travelplan/SKILL.md)

在這個 repo 裡開 Claude Code 或 Codex 會自動載入。改內容時兩份要一起改（`diff` 應該沒有輸出）。

## 🚀 更新方式

行程資料都在各資料夾的 `app.js` 最上方 `days` 陣列，地點座標在 `places`（用來判斷走路或搭車、切分地圖段落；沒填座標的地點照樣有導航按鈕，只是不進地圖）；新增旅行就建一個新資料夾，再到根目錄 `index.html` 加入入口。

GitHub Pages：**Settings → Pages → Deploy from a branch → `main` / `(root)`**。

> 不放預約號碼、姓名等個資。時間為規劃時段，請以當日公告為準。
