# 天才小畫家 Android APP 打包

這個 APP 是 **TWA（Trusted Web Activity）**：外殼是 Android 原生 APP，裡面跑的是 GitHub Pages 上的天才小畫家，核心是手機上的 Chrome。

- 你推新版到 GitHub，APP 下次開啟就會更新，不用重新打包 APK
- 筆壓、多指手勢、離線使用都跟 Chrome 版一樣
- 可以直接安裝 APK，也可以上架 Google Play

---

## 方法 A：PWABuilder（不用裝任何東西，建議）

1. 先確認網站已經上線：`https://xiaozyu.github.io/tiancai-draw/`
2. 打開 **https://www.pwabuilder.com** → 輸入上面的網址 → Start
3. 分數頁面按 **Package For Stores → Android → Generate Package**
4. 選項建議：
   - **Package ID**：`io.github.xiaozyu.tiancai`
   - **App name**：天才小畫家
   - **Display mode**：`Fullscreen`（隱藏狀態列，畫畫空間最大）；想保留時間、電量就選 `Standalone`
   - **Signing key**：選「New」，讓它幫你產生（**下載後一定要備份 `signing.keystore` 和密碼**，之後更新 APP 都要用同一把）
5. 下載的 zip 裡會有：
   - `*.apk`：直接傳到平板安裝（要允許「安裝未知來源 App」）
   - `*.aab`：上架 Google Play 用
   - `assetlinks.json`：下一步要用
   - `signing.keystore` 與 `signing-key-info.txt`：**備份好**

## 讓 APP 全螢幕、沒有網址列（Digital Asset Links）

TWA 會先確認「這個網站信任這個 APP」，確認方式是讀網域根目錄的 `/.well-known/assetlinks.json`。
如果讀不到，APP 一樣能用，但上方會多一條 Chrome 網址列。

因為天才小畫家放在 `xiaozyu.github.io/tiancai-draw/`（子目錄），檔案必須放在網域根目錄：

1. 在 GitHub 建一個 repo，名稱**一定要是** `xiaozyu.github.io`（已經有的話就直接用那個）
2. 把這個資料夾裡 `user-site/` 的內容放進去：
   ```
   xiaozyu.github.io/
   ├── .nojekyll                  ← 必要：沒有它，GitHub Pages 會略過 .well-known 資料夾
   └── .well-known/
       └── assetlinks.json        ← 換成 PWABuilder 給你的那份（或把指紋貼進範本）
   ```
3. 推上去後打開 `https://xiaozyu.github.io/.well-known/assetlinks.json`，確認看得到內容
4. 重新開啟 APP，網址列就會消失（第一次可能要清除 APP 資料或重新安裝）

> Google Play 上架時，Play 會用自己的金鑰重新簽署 APP，指紋會變。到 Play Console → 設定 → 應用程式完整性，把「應用程式簽署金鑰」的 SHA-256 也加進 `sha256_cert_fingerprints` 陣列（可以同時放好幾個）。

---

## 方法 B：Bubblewrap CLI（自己在電腦上打包）

需要 Node.js 18 以上，第一次執行時 Bubblewrap 會自動下載 JDK 與 Android SDK。

```bash
npm i -g @bubblewrap/cli
cd android
bubblewrap init --manifest https://xiaozyu.github.io/tiancai-draw/manifest.webmanifest
# 問答時可以參考 twa-manifest.json 範本（packageId、display: fullscreen 等）
bubblewrap build
# 產出 app-release-signed.apk 和 app-release-bundle.aab
bubblewrap fingerprint list   # 列出 SHA-256，貼進 assetlinks.json
```

---

## 版本更新

- **只改網頁**（大部分情況）：照平常推到 GitHub 就好，APP 會自動拿到新版（記得改 `sw.js` 的 `VERSION`）
- **要改 APP 本身**（名稱、圖示、全螢幕設定）：用**同一把簽章金鑰**重新打包，`appVersionCode` 加 1
