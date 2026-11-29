# 天才小畫家

瀏覽器裡的專業繪圖工具，操作方式參考 PaintTool SAI。可以安裝成 PWA：電腦、平板、手機都能離線使用。

## 功能

- **筆刷**：鋼筆、鉛筆、筆（混色）、水彩筆（混色＋水分）、麥克筆、噴槍、塗抹、模糊、橡皮擦、選取筆、選取擦、油漆桶、形狀
- **筆刷參數**：尺寸、最小尺寸、濃度、不透明度、筆形、紙質紋理、混色、水分量、色延伸、間距、筆壓對應
- **圖層**：17 種混合模式、剪裁群組、保護不透明度、合併、複製、縮圖
- **選取**：矩形、套索、魔術棒、選取筆；加選、減選、反轉；自由變形（Ctrl+T）
- **濾鏡**：色相／飽和度／明度、亮度／對比、色階、高斯模糊、反轉、灰階、白色轉透明、黑色轉透明
- **檢視**：旋轉、翻轉、導覽器、防手震 S-0～S-15、對稱繪圖（左右、上下、四向、放射）
- **工作桌**：所有面板都能拖曳停靠到左右任一欄或浮在畫布上，另有 5 種內建版面和專注模式
- **快捷輪盤**：右鍵（或筆的側鍵）呼叫
- **檔案**：自動儲存（IndexedDB）、`.tcp` 專案檔、PNG、**PSD 匯出（保留圖層）**；支援貼上剪貼簿圖片和拖曳圖片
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
| Ctrl+S / Ctrl+Shift+S / Ctrl+O | 儲存／另存／開啟專案 |
| Ctrl+Shift+E | 匯出 PNG |

觸控：兩指可縮放、平移、旋轉；兩指點一下是復原，三指點一下是重做。

## 注意事項

- 自動儲存放在瀏覽器的 IndexedDB 裡，清除網站資料就會不見。重要的作品請另外「儲存專案」或匯出 PSD
- 瀏覽器分頁的記憶體有上限，大畫布（A3 300dpi 以上）搭配很多圖層時，建議分成多個檔案
- 「分享到 App」和「雙擊開啟 .tcp」只有安裝成 PWA 後才有效（Chrome／Edge）
