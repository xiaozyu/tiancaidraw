# 天才小畫家

> v2.0.0：繪圖引擎改為記憶體磁磚式，5 個圖層下每格畫面處理時間比 v1 少 70～85%。Android APP 打包方式見 [android/README-android.md](android/README-android.md)。

瀏覽器裡的專業繪圖工具，操作方式參考 PaintTool SAI。可以安裝成 PWA：電腦、平板、手機都能離線使用。

## 功能

- **筆刷**：鋼筆、鉛筆、筆（混色）、水彩筆（混色＋水分）、麥克筆、噴槍、塗抹、模糊、橡皮擦、選取筆、選取擦、油漆桶、形狀
- **筆刷參數**：尺寸、最小尺寸、濃度、不透明度、筆形、紙質紋理、混色、水分量、色延伸、間距、筆壓對應
- **圖層**：17 種混合模式、剪裁群組、保護不透明度、合併、複製、縮圖
- **選取**：矩形、套索、魔術棒、選取筆；加選、減選、反轉；自由變形（Ctrl+T）
- **濾鏡**：色相／飽和度／明度、亮度／對比、色階、高斯模糊、反轉、灰階、白色轉透明、黑色轉透明
- **檢視**：旋轉、翻轉、導覽器、防手震 S-0～S-15、對稱繪圖（左右、上下、四向、放射）
- **工作桌**：所有面板都能拖曳停靠到左右任一欄或浮在畫布上，另有 5 種內建版面和專注模式
- **v2 記憶體引擎（同 SAI 做法）**：圖層是記憶體陣列，筆刷直接寫入像素；畫面切成 128×128 磁磚，只重算有變動的區塊，畫筆期間「目前圖層以下」的合成結果會暫存；最後整張交給 GPU 顯示（縮放、旋轉不吃 CPU）。混色筆會真的混到畫布和自己剛畫的顏色
- **快捷輪盤**：右鍵（或筆的側鍵）呼叫
- **檔案**：自動儲存（IndexedDB）、`.tcp` 專案檔、PNG、**PSD 匯入／匯出**（保留圖層名稱、混合模式、不透明度、剪裁、隱藏狀態；匯入時群組會攤平）；支援貼上剪貼簿圖片和拖曳圖片
- **連線共畫**：多人同一張畫布即時共畫（每人一個自己的圖層）、聊天、你畫我猜；房主離開時自動換人，晚加入的人會自動同步整張畫布
- **PWA**：可安裝、可離線使用、有新版時提示更新；Android 可從其他 App「分享」圖片進來；電腦安裝版可以直接雙擊開啟 `.tcp`

## 部署到 GitHub Pages

1. 在 GitHub 新增 repository（例如 `tiancai-draw`），把這個資料夾的所有檔案推上去
2. 到 **Settings → Pages**，Source 選 `Deploy from a branch`，分支選 `main`，資料夾選 `/ (root)`
3. 大約 1 分鐘後就能從 `https://<帳號>.github.io/tiancai-draw/` 開啟
4. 用 Chrome 開啟後，網址列右側會出現「安裝」圖示；iPad／iPhone 用 Safari 的「分享 → 加入主畫面」

```bash
git init
git add .
git commit -m "天才小畫家 v1.0.0"
git branch -M main
git remote add origin https://github.com/<帳號>/tiancai-draw.git
git push -u origin main
```

## 開啟連線功能（Supabase 免費方案）

1. 到 [supabase.com](https://supabase.com) 註冊，**新建一個 Organization**（免費額度是以 Organization 計算，跟其他專案分開比較不會互搶），在裡面建一個 Project
2. 到 Project Settings → API，複製 **Project URL** 和 **anon public key**
3. 打開天才小畫家 → 選單「連線 → 開啟連線面板」→ 貼上兩個值 → 儲存設定（只存在你這台裝置）
4. 輸入暱稱 → 建立房間 → 按「邀請」把連結傳給朋友。朋友打開連結後，連線面板也要先填同一組設定

不需要建資料表，也不需要開 Database Realtime。用的是 Realtime 的 Broadcast 和 Presence，畫面資料不會寫進資料庫。

**流量估算**：完成一筆筆畫約 1～3 則訊息（改到的區域編成 PNG 傳送），畫的過程中每秒約 6 則預覽訊息。免費方案每月 200 萬則、同時 200 人連線，朋友之間一起畫綽綽有餘。

> 在 Claude 的預覽頁面中無法連線（瀏覽器安全限制），請從 GitHub Pages 開啟。

## 發布新版

每次改完 `index.html`，記得同時修改：

- `sw.js` 第一行的 `VERSION`（例如 `tc-1.0.1`）
- `index.html` 裡的 `APP_VER`

使用者下次開啟時會出現「有新版本可以用了」，按下「立即更新」才會換版，不會畫到一半被重新整理。

## 檔案結構

```
index.html             主程式（單檔，沒有外部相依套件）
manifest.webmanifest   PWA 設定：名稱、圖示、檔案關聯、分享目標
sw.js                  Service Worker：離線快取、更新流程、接收分享
icons/                 App 圖示（一般、maskable、Apple）
android/               Android APP（TWA）打包設定與說明
```

## 快捷鍵

| 按鍵 | 功能 |
|---|---|
| P N B W K A | 鋼筆／鉛筆／筆／水彩筆／麥克筆／噴槍 |
| S J E | 塗抹／模糊／橡皮擦 |
| G U O T | 油漆桶／形狀／選取筆／選取擦 |
| V M L Y | 移動／矩形選取／套索／魔術棒 |
| Z R H I | 縮放／旋轉／手／滴管 |
| 空白鍵 | 移動畫布；加 Alt 旋轉，加 Ctrl 縮放 |
| Alt（按住） | 暫時滴管 |
| 右鍵 | 快捷輪盤 |
| [ ] | 筆刷尺寸 |
| X / D | 交換前景／背景色、重設黑白 |
| Delete / End / Home | 畫面左轉／右轉／歸零 |
| F | 左右翻轉檢視 |
| 0 / 1 | 符合視窗／100% |
| Tab | 專注模式 |
| Ctrl+Z / Ctrl+Y | 復原／重做 |
| Ctrl+A / Ctrl+D / Ctrl+Shift+I | 全選／取消選取／反轉選取 |
| Ctrl+T | 自由變形（Enter 套用、Esc 取消） |
| Ctrl+C / X / V | 複製／剪下／貼上 |
| Ctrl+E | 向下合併 |
| Ctrl+S / Ctrl+Shift+S / Ctrl+O | 儲存／另存／開啟專案（也能開 PSD） |
| Ctrl+Shift+E | 匯出 PNG |

觸控：兩指可縮放、平移、旋轉；兩指點一下是復原，三指點一下是重做。

## 注意事項

- 自動儲存放在瀏覽器的 IndexedDB 裡，清除網站資料就會不見。重要的作品請另外「儲存專案」或匯出 PSD
- 瀏覽器分頁的記憶體有上限，大畫布（A3 300dpi 以上）搭配很多圖層時，建議分成多個檔案
- 「分享到 App」和「雙擊開啟 .tcp／.psd」只有安裝成 PWA 後才有效（Chrome／Edge）
- PSD 匯入只支援 8-bit RGB（Photoshop、CSP、SAI 預設都是）；圖層遮罩、調整圖層、文字圖層會變成一般點陣圖層或被略過
- 連線中只能畫在自己的圖層上，新增、刪除、合併圖層與貼上會暫時停用；離開房間時可以先把房間裡的畫存成專案檔
