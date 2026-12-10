---
name: "travelplan"
description: "在 Shu Chi 的 5457travelplan（GitHub Pages 手機行程網站）新增或修改旅行頁：資料驅動的每日行程、每站 Google Maps 導航、分段嵌入 Google 地圖。使用者說 travelplan 或要做行程網站時使用。"
---

# travelplan：5457travelplan 行程網站

手機優先的靜態行程網站（HTML + CSS + JS，不用任何套件），放在 GitHub repo `Ashur5457/5457travelplan`，用 GitHub Pages 發佈：
https://ashur5457.github.io/5457travelplan/

一趟旅行 = 一個資料夾（例：`kansai-1122/`），裡面 `index.html`、`styles.css`、`app.js`、`favicon.svg`。**`kansai-1122/` 就是範本**，新旅行從它複製，不要重寫渲染程式。

## 開始前

> 這份 skill 同時給 Claude 與 Codex 用。文中的 `add_repo`、`resize_window`、`javascript_tool` 是 Claude 的工具名稱；用 Codex 或其他代理時，改用自己的 git 與瀏覽器工具做同樣的事（clone/push 這個 repo、用手機寬度 375×812 開網頁檢查）。

1. 依使用者的寫程式流程：先用一句話重述目標與邊界，給實作建議，**等使用者確認再動手**。
2. 取得 repo：用 `add_repo`（owner `Ashur5457`、repo `5457travelplan`、access `push`），照它回傳的指示 clone。沒有 add_repo 就推不上去（git proxy 會擋）。
3. 行程內容需要查證（營業時間、票價、班次、紅葉/花況）時先上網查，來源放進頁面的「資料來源」卡。

## 資料格式（只改 `app.js` 最上方的資料區）

```js
const TRIP = 'kansai-1122';            // localStorage 前綴，每趟旅行唯一
const kindLabel = {bus:'巴士', train:'電車', sight:'景點', night:'夜景', meal:'用餐', hotel:'住宿', event:'會議', free:'自由'};
const days = [{ date:'2026-11-23', tab:'11/23 一・祝', title:'…', note:'…',
  events:[ [start, end, title, desc, kind, mapQuery?, flag?], … ] }];
const places = { 'mapQuery 字串': [lat, lng], … };   // 用來判斷走路/搭車與切地圖段落
const checklist = [ [標題, 說明], … ];
```

規則：
- `kind` 決定顏色與交通方式；`train`/`bus` 一律算搭車，`free` 一律算步行。
- **移動類事件的 mapQuery 寫目的地**（例：「泉涌寺道 → 京都站（公車）」的地點是 `京都駅`，不是公車站），否則導航起訖會接錯。
- mapQuery 用 Google 查得到的名稱（日文名＋城市，例 `永観堂 京都`）；導航與嵌入地圖用名稱，座標只用來算距離。
- 兩個名稱同一座標＝同一站（例 `南禅寺 京都`／`南禅寺 三門`）。
- 沒放進 `places` 的地點照樣有按鈕，只是不進地圖。座標是手填近似值，填之前確認大致正確。
- 內文寫日文漢字地名時附平假名讀音（例：永観堂（えいかんどう））；片假名附原文與中文說明。
- 不放預約號碼、姓名等個資。

## 已有功能（改動時不可弄壞）

- 日期分頁固定頂端；依東京時間自動開「今天」、標出「現在」的行程。
- 每張卡：「📍 Google Maps」＋「🧭 上一站 → 這站」（同座標的上一站不顯示）。
- 頂端「🧭 從我現在位置 → 下一站」（不給 origin，Google Maps 用手機定位；行程已過的日子不顯示）。
- 地圖區：嵌入的 Google 地圖，依段落切換；行程卡左邊站號點了會切到所在段落；「在 Google Maps 開啟這段 ↗」。
- 行前清單存在本機瀏覽器（localStorage，包 try/catch）。

## 核心規則（單一來源，別另寫特例）

- `legMode(kind, from, to)`：train/bus → `transit`；free → `walking`；其他依距離，< 1.5 km 走路，否則搭車。卡片按鈕與地圖分段**共用這條規則**。
- `segments()`：把當天有座標的站依序走一遍，連續走路的站併成一段 🚶（多站步行），搭車的一腿自成一段 🚃（兩點大眾運輸）。
- 網址：
  - 地點：`https://www.google.com/maps/search/?api=1&query=…`
  - 導航：`https://www.google.com/maps/dir/?api=1&origin=…&destination=…&travelmode=walking|transit`，多站加 `&waypoints=A%7CB`
  - 嵌入（免金鑰、非官方）：`https://www.google.com/maps?saddr=A&daddr=B+to:C&dirflg=w|r&hl=zh-TW&output=embed`
- Google 限制：大眾運輸不能多站；手機瀏覽器（沒裝 App）中途點最多 3 個；一條路線最多 10 站。官方 Embed API 需要金鑰＋帳單帳戶，不要用。

## 新增一趟旅行

1. 複製 `kansai-1122/` 成新資料夾（命名 `地區-月日`，例 `tokyo-1211`）。
2. 只改 `app.js` 資料區（`TRIP`、`kindLabel` 標籤、`days`、`places`、`checklist`）與 `index.html` 的標題、header、住宿/費用/來源卡片。
3. 根目錄 `index.html` 加一張行程卡；README 行程表加一列，**連結用完整網址** `https://ashur5457.github.io/5457travelplan/<資料夾>/`（相對路徑在 GitHub 上會打開原始碼）。
4. 改了 css/js 就把 `index.html` 裡的 `?v=N` 加一，避免手機吃舊快取。

## 驗證（推送前必做）

1. 語法：`node -e "new (require('vm').Script)(require('fs').readFileSync('<資料夾>/app.js','utf8'))"`
2. 邏輯：在 Node 裡載入 app.js（把最後的 `renderChecklist(); show(initialDay());` 去掉、用假 document），印出每天的 `segments()` 段落、站號、`legMode`，人工檢查走路/搭車是否合理。
3. 畫面：用使用者電腦上的內建瀏覽器，`resize_window` 設 mobile（375×812）。容器裡的檔案使用者瀏覽器讀不到，所以在線上頁面（同網域）用 `javascript_tool` 抓 `./index.html`，換成新的 css/js 後 `document.open(); document.write(…)` 預覽。檢查：段落按鈕、iframe 有出現 Google 路線、站號跳段、沒有座標的日子不出錯。測完 `resize_window` 設回 desktop。
4. 只改網址 `#` 後面不會重新載入，要加 `?x=…` 才會。

## 推送

- 只有使用者說要推才推。推 `main`，commit 訊息結尾加上系統提供的 attribution。
- Pages 約 1 分鐘更新；用 `curl -s <網址>/app.js?x=$RANDOM | grep …` 確認新版已上線。
- repo 設定（About 網站欄位）proxy 不准改：請使用者自己在 About ⚙️ 勾「Use your GitHub Pages website」。

## 踩過的坑

- CARTO 底圖現在要 API key；Leaflet＋OSM 已移除，別再加回來。
- Threads（脆）網址 WebFetch 會被 robots 擋：用已登入的 Claude in Chrome 開；影片可把 `<video>` 畫到放大的 canvas 逐格看。
- `output=embed` 是非官方寫法，可能失效；失效時「在 Google Maps 開啟」按鈕仍可用，屆時再評估改用官方金鑰。

## 之後可加（使用者看過的參考做法，等使用者要求再做）

兩站間移動時間、每日摘要卡（站數／起訖時間／花費）、讓旅伴投票的路線或餐廳選擇題、備案（Plan B）、首頁封面照片、「複製當日行程」按鈕。