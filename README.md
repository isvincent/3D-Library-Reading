# 📚 圖書館閱讀區 · 3D 互動場景

以學校圖書館閱讀區的**實景相片**為藍本，用 Three.js 在瀏覽器中重建整個閱讀區空間。場景裡有正在閱讀的高中生、四處散步的可愛小動物、會運轉的設備與各式儀表板，並搭配 Tone.js 即時生成的輕音樂。支援 **RWD**（桌機／平板／手機直橫向）與 **PWA**（可安裝、可離線）。

![實景相片：環形懸吊書架與閱讀桌](photos/p3.jpg)

---

## ✨ 功能特色

| 類別 | 內容 |
|---|---|
| 🏛️ 建築空間 | 環形懸吊書架（含嵌燈）、中央木地板閱讀區、黑色開放天花與線型燈、弧形矮書櫃與黃色坐墊座椅、窗邊吧台與吊燈、深色高書庫（分類標示）、白色圓柱、藍／綠／粉／橘彩色壁龕、玻璃門、出口燈、消防栓、避難平面圖 |
| ☀️ 光源與鏡頭 | 半球光＋環境光＋陽光（陰影）＋補光點光源；陽光穿過窗外鋁格柵在地面投出條紋光影；日／夜切換；可拖曳旋轉、縮放、平移，一鍵回全景 |
| 🧑‍🎓 人物 | 18 位穿制服的高中生：看書翻頁、寫筆記、打筆電、長凳閱讀、書庫挑書、查詢機操作。點擊會轉頭揮手並說話 |
| 🐧 小動物 | 企鵝爸爸帶兩隻企鵝寶寶散步、背書的小熊、小鹿、蹦跳的兔子、睡覺的小橘貓、還書機器人。點擊會跳躍轉圈、冒愛心、發出叫聲 |
| ⚙️ 可動物品 | 書本可抽出、空椅子可拉出、玻璃門開關、吊燈開關、地球儀旋轉、即時時鐘、空氣清淨機扇葉、冷氣出風口擺葉、機器人輪子 |
| 📺 儀表板／顯示器 | 即時環境儀表板（座位率、噪音、溫溼度、CO₂、入館人次、借閱分類）、實景相片輪播、館藏查詢 OPAC、座位狀態圖、自助借書機、PM2.5 面板、筆電畫面、機器人表情；左上角 HUD |
| 🖼️ 實景相片 | 9 張實景照：桌面木紋取樣、3×3 相片牆、螢幕輪播、相片列點擊後鏡頭飛到對應角度並並排對照 |
| 🎵 輕音樂 | Tone.js 即時生成三首曲目（Lo-fi 鋼琴、輕柔吉他風、搖籃曲），互動音效各不相同 |

> 儀表板上的數值為程式模擬，並非真實感測器資料；噪音數值會隨背景音樂音量變化。

---

## 🎮 操作方式

| 裝置 | 旋轉 | 縮放 | 平移 |
|---|---|---|---|
| 🖱️ 桌機 | 左鍵拖曳 | 滾輪 | 右鍵拖曳 |
| 📱 手機／平板 | 單指拖曳 | 雙指捏合 | 雙指拖曳 |

工具列按鈕：🏠 全景｜📖 閱讀桌｜🪟 窗邊｜📚 書庫｜📺 儀表板｜🐧 追蹤動物｜🖼️ 實景相片｜🎵 音樂｜⏭️ 換曲｜🔄 自動環繞｜🌗 日／夜｜📲 安裝 App（瀏覽器支援時才出現）

也可以用網址直接跳到視角：`index.html#reading`、`#window`、`#stacks`、`#dash`。

> 瀏覽器規定必須先有使用者點擊才能播放聲音，所以請按「▶ 進入閱讀區」或在畫面上點一下，音樂才會開始。

---

## 📱 RWD 響應式設計

- **桌機（> 1100px）**：完整 HUD、操作說明、工具列。
- **平板（761–1100px）**：HUD 縮小、隱藏操作說明。
- **手機直向（≤ 760px）**：HUD 收合成 📊 按鈕、工具列滿版可橫向滑動、按鈕觸控區 ≥ 44px；鏡頭視角放寬（FOV 60°）且全景自動拉遠。
- **手機橫向（高度 ≤ 520px）**：工具列改為單列小按鈕，相片列與對照框縮小。
- 支援 iPhone 瀏海與圓角的**安全區域**（`viewport-fit=cover` + `env(safe-area-inset-*)`）。
- 依裝置限制像素比（行動裝置最高 1.5x）以維持流暢；支援 `prefers-reduced-motion`。

## 📲 PWA 漸進式網頁應用

- `manifest.webmanifest`：名稱、圖示（含 maskable）、全螢幕顯示、主題色、捷徑（閱讀桌、儀表板）。
- `sw.js`：安裝時預先快取網站本體與 CDN 函式庫，第二次開啟即可**離線使用**；HTML 採網路優先、其他資源採快取優先＋背景更新。
- 支援「加到主畫面」：Android／桌面 Chrome、Edge 會出現 📲 安裝按鈕；iPhone 請用 Safari 的「分享 → 加入主畫面」。
- 離線時頂端會顯示「📴 離線模式」提示。

> Service Worker 只在 `https://` 或 `http://localhost` 下運作。直接雙擊 `index.html`（`file://`）可以看 3D 場景，但不會啟用 PWA 功能。

---

## 🗂️ 專案結構

```text
library3d/
├── index.html                # 首頁：3D 場景、UI、RWD 樣式、互動與音樂程式
├── photos.js                 # 9 張實景相片（1024×576，Base64 內嵌）
├── manifest.webmanifest      # PWA 設定
├── sw.js                     # Service Worker（離線快取）
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── maskable-512.png      # Android 自適應圖示
│   ├── apple-touch-icon.png  # iOS 主畫面圖示
│   └── favicon-32.png
├── photos/                   # 實景相片縮圖 p1–p9（README 展示用）
├── .github/workflows/
│   └── pages.yml             # 推送後自動部署到 GitHub Pages
├── .nojekyll                 # 讓 GitHub Pages 原樣提供所有檔案
├── .gitignore
└── README.md
```

## 🧰 使用技術

| 技術 | 用途 |
|---|---|
| [Three.js r160](https://threejs.org/) | 3D 幾何模型、材質、光源、陰影、鏡頭、OrbitControls、InstancedMesh（上萬本書） |
| [GSAP 3.12](https://gsap.com/) | 鏡頭飛行、人物揮手、動物跳躍、門與椅子動畫 |
| [Tone.js 14.8](https://tonejs.github.io/) | 即時生成輕音樂、互動音效、噪音儀表的音量偵測 |
| Canvas 2D | 儀表板、螢幕畫面、標示牌、木紋與地磚貼圖 |
| Web App Manifest + Service Worker | PWA 安裝與離線快取 |

函式庫皆由 jsDelivr CDN 載入，不需要安裝或打包（零建置）。

---

## 🚀 本機執行

任選一種方式在專案資料夾啟動網頁伺服器，再開啟 <http://localhost:8765>：

```powershell
python -m http.server 8765
```

```powershell
npx serve -l 8765
```

## ☁️ 上傳到 GitHub 並發佈

1. 在 GitHub 建立新的 repository（例如 `library3d`）。
2. 在專案資料夾執行：

```powershell
git init
```

```powershell
git add .
```

```powershell
git commit -m "圖書館閱讀區 3D 互動場景：RWD + PWA"
```

```powershell
git branch -M main
```

```powershell
git remote add origin https://github.com/<你的帳號>/library3d.git
```

```powershell
git push -u origin main
```

3. 開啟 GitHub Pages（二選一）：
   - **GitHub Actions（建議）**：Settings → Pages → Source 選「GitHub Actions」，之後每次 push 都會自動部署。
   - **分支部署**：Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`。
4. 約一分鐘後即可在 `https://<你的帳號>.github.io/library3d/` 瀏覽，並可安裝成 App。

> 🔄 更新網站內容後，請把 `sw.js` 裡的 `VERSION` 改成新版本（例如 `library3d-v2`），使用者重新開啟時就會拿到新版。

---

## 📷 更換成自己的相片

1. 把相片放到 `photos/`，維持 16:9 比例。
2. 重新產生 `photos.js`（內容格式為 `window.PHOTOS = ["data:image/jpeg;base64,...", ...]`）。
3. 修改 `index.html` 中的 `PHOTO_NAMES`（相片標題）與 `PHOTO_VIEWS`（每張相片對應的鏡頭位置）。

## ⚠️ 注意事項

- 實景相片拍攝於校園圖書館，公開上傳前請確認已取得學校同意。
- 需要支援 WebGL 2 的現代瀏覽器（Chrome、Edge、Safari 15+、Firefox）。
- 首次開啟需要網路以下載 CDN 函式庫；之後可離線瀏覽。

## 📄 授權

供教學與展示使用。如需開放授權，請自行加入 `LICENSE` 檔（例如 MIT）。
