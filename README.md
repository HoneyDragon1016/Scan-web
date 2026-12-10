<div align="center">

# 📠 Scan-Web

### 雲端自助掃描服務 · Cloud Self-Service Scanning

**不用電腦、不用驅動、不用隨身碟——打開網頁，就能使用實體掃描器。**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](./LICENSE)

</div>

---

## 📖 專案緣起

宿舍裡只有一台多功能印表機，卻連在我的電腦上。朋友半夜要掃描證件、作業或文件時，總得等我開電腦、傳檔案，雙方都麻煩。

**Scan-Web 把這台掃描器變成一座自助服務站**：使用者只要站在機器前，用手機打開網頁、通過人機驗證、輸入一次性授權碼，掃描器就會自己動起來，完成後直接在手機下載 PDF。整個過程不需要任何人的電腦介入。

這套系統已在宿舍實際上線運作，搭配姊妹專案 [Print-Web](https://github.com/HoneyDragon1016/Print-web)（自助列印），組成一套完整的無人值守文件服務。

## ✨ 功能特色

| 功能 | 說明 |
| --- | --- |
| 🔑 一次性授權碼 | 每組 passcode 成功啟動掃描後立即核銷，無法重複使用，避免授權碼外流濫用 |
| 🛡️ Cloudflare Turnstile | 啟動硬體前先通過人機驗證，擋下自動化請求 |
| 🔒 硬體獨佔鎖定 | 以 `scan.lock` 確保同一時間只有一個工作能操作掃描器，逾時鎖定自動回收 |
| 📡 即時狀態輪詢 | 前端輪詢工作狀態，掃描進度（喚醒硬體 → 掃描中 → 完成）即時呈現 |
| 🧹 隱私自動清理 | 掃描產生的 PDF 僅暫存 10 分鐘，逾期自動銷毀，不長期留存敏感文件 |
| 🎛️ 管理後台 | 查看硬體鎖定狀態、強制解鎖、即時更新授權密碼本 |
| 🌐 中英雙語介面 | 繁體中文 / English 一鍵切換，服務不同使用者 |
| 📱 行動優先設計 | 專為「站在機器前用手機操作」的情境設計，步驟少、提示清楚 |


## 📸 介面預覽

<div align="center">

<img src="./docs/images/preview.svg" alt="Scan-Web 介面預覽：桌面版與手機版" width="880" />

<br />

<img src="./docs/images/mobile.svg" alt="Scan-Web 手機版介面" width="300" />

*行動優先的深色介面：通過人機驗證、輸入一次性授權碼，即可啟動掃描並下載 PDF*

</div>

## 🧱 系統架構

```mermaid
flowchart LR
    subgraph Client["📱 使用者（手機瀏覽器）"]
        UI["Next.js 前端<br/>Turnstile + 授權碼輸入"]
    end

    subgraph Server["🖥️ Windows 主機（連接掃描器）"]
        API["Next.js API Routes<br/>/api/scan/*"]
        LOCK["scan.lock<br/>硬體獨佔鎖定"]
        NAPS2["NAPS2 Console<br/>掃描引擎"]
        TMP["暫存 PDF<br/>10 分鐘自動銷毀"]
        ADMIN["管理後台<br/>/admin-panel-888"]
    end

    subgraph Cloud["☁️ Cloudflare"]
        TS["Turnstile<br/>人機驗證"]
        TUN["Tunnel（可選）<br/>對外連線"]
    end

    UI -->|POST /api/scan/start| API
    API -->|驗證 token| TS
    API --> LOCK
    API -->|啟動工作| NAPS2
    NAPS2 -->|輸出 PDF| TMP
    UI -->|輪詢狀態 / 下載| API
    ADMIN -->|解鎖 / 更新密碼本| API
    TUN -.->|反向代理| API
```

| 領域 | 技術 |
| --- | --- |
| Web 框架 | Next.js 16（App Router）、React 19、TypeScript 5 |
| UI | Tailwind CSS 4、Lucide React |
| 掃描引擎 | NAPS2 Console（Windows） |
| 人機驗證 | Cloudflare Turnstile |
| 進程管理 | PM2 |
| 對外連線 | Cloudflare Tunnel（可選） |

## 🖥️ 使用流程

### 使用者

1. 將文件面朝下放在掃描器玻璃台上
2. 用手機開啟服務網頁，通過 Cloudflare Turnstile 人機驗證
3. 輸入一次性授權碼，點擊「開始掃描」
4. 等待掃描完成（約 40–60 秒），下載產生的 PDF
5. 暫存檔案會在 10 分鐘後自動銷毀

### 管理員

1. 開啟 `/admin-panel-888`，輸入管理員密碼
2. 在「授權密碼本」中維護一次性授權碼（每行一組），發給使用者
3. 若硬體異常中斷，可在後台查看鎖定狀態並「強制解鎖」

## ✅ 環境需求

- **Windows 主機**，已連接並正確設定實體掃描器
- **Node.js 20.9** 或更新版本
- **[NAPS2](https://www.naps2.com/)**，並已建立名為 `L360` 的掃描設定檔
- **Cloudflare Turnstile** site key 與 secret key
- 管理後台用的高強度密碼

## 🚀 快速開始

### 1. 安裝依賴

```bash
npm install
```

### 2. 設定環境變數

在專案根目錄建立 `.env.local`（**請勿提交至版本庫**）：

```env
TURNSTILE_SECRET_KEY=your_cloudflare_turnstile_secret
ADMIN_PASSWORD=<your-strong-admin-password>
```

> 前端的 Turnstile site key 設定於 `app/page.tsx` 的 `Turnstile` 元件中，部署前請確認它對應你的正式網域。

### 3. 建置與啟動

```bash
npm run build
npm run start
```

開發模式：

```bash
npm run dev   # http://localhost:3000
```

正式環境建議以 PM2 守護進程：

```bash
pm2 start ecosystem.config.js
pm2 save
```

> `ecosystem.config.js` 預設使用連接埠 `3001`；若以反向代理或 Cloudflare Tunnel 對外服務，請將流量導向相同連接埠。

## ⚙️ 環境變數

| 變數 | 必填 | 說明 |
| --- | --- | --- |
| `TURNSTILE_SECRET_KEY` | ✅ | 後端向 Cloudflare 驗證 Turnstile token 的 secret key |
| `ADMIN_PASSWORD` | ✅ | `/admin-panel-888` 管理後台的登入密碼 |

## 🗂️ API 端點

| 方法 | 路徑 | 用途 |
| --- | --- | --- |
| `POST` | `/api/scan/start` | 驗證 Turnstile 與一次性授權碼，啟動 NAPS2 掃描工作 |
| `GET` | `/api/scan/status?jobId=...` | 查詢掃描工作狀態 |
| `GET` | `/api/scan/download?jobId=...` | 下載掃描完成的 PDF |
| `GET` | `/api/scan/admin` | 讀取管理狀態與授權碼本（需管理員驗證） |
| `POST` | `/api/scan/admin` | 執行強制解鎖、更新授權碼本等管理操作 |

## 📁 專案結構

```text
Scan-web/
├── app/
│   ├── page.tsx              # 使用者掃描介面（中英雙語）
│   ├── admin-panel-888/      # 管理後台
│   └── api/scan/             # 掃描工作 API（start / status / download / admin）
├── docs/images/              # README 介面截圖
├── ecosystem.config.js       # PM2 進程設定
├── passcodes.txt             # 一次性授權密碼本（機密，勿外流）
└── .env.local                # 環境變數（自行建立，勿提交）
```

## 🔐 安全與營運注意事項

- 正式環境務必設定高強度 `ADMIN_PASSWORD`，並使用正式的 `TURNSTILE_SECRET_KEY`，不要沿用測試值
- `passcodes.txt` 含有可直接使用的授權碼，請限制檔案權限，部署前更換範例內容
- 管理後台路徑本身不是安全機制；請搭配 HTTPS、反向代理存取控制、速率限制與網路隔離
- 掃描文件可能包含個人或機密資料：請評估主機磁碟權限、備份與日誌政策，並確認 10 分鐘自動清理符合你的隱私需求
- 公開部署前，請逐項確認 NAPS2 路徑、掃描器 profile、Cloudflare 網域設定與 PM2 連接埠

## 🗺️ Roadmap

- [ ] 掃描參數自選（彩色 / 灰階、解析度、單雙面）
- [ ] 多頁連續掃描合併為單一 PDF
- [ ] 授權碼批次產生與使用紀錄查詢
- [ ] 掃描完成通知（LINE / Email）

## 🤝 貢獻

歡迎透過 Issue 或 Pull Request 回報問題、提出改善建議。提交程式碼前請先執行：

```bash
npm run lint
npm run build
```

## 🔗 相關專案

- [Print-Web](https://github.com/HoneyDragon1016/Print-web) — 姊妹專案：自助列印服務，兩者共同組成宿舍文件服務站

## ⚖️ 授權協議 (License)

本專案採用 **雙重授權模式 (Dual-Licensing)**：

**1. 開源與非商業 / 個人用途**

本專案預設採用 [GNU General Public License v3.0 (GPLv3)](https://www.gnu.org/licenses/gpl-3.0.html) 授權。你可以自由使用、修改與散佈本程式碼；但依據 GPLv3 的傳染性條款，任何使用本專案程式碼的衍生專案，都必須同樣以 GPLv3 完全開源。

**2. 商業與閉源用途**

若希望將本專案用於商業產品或公司內部專案，且不願意或無法開源你的原始碼，必須在發布前向作者取得商業授權。未經授權將本專案用於閉源商業產品，即構成對 GPLv3 的違反與侵權。

📩 商業授權聯絡：[service@honeychen.uk](mailto:service@honeychen.uk)

完整的 GPLv3 官方條文請參閱根目錄 [`LICENSE`](./LICENSE) 檔案。

---

<div align="center">

Made with ❤️ by [HoneyDragon1016](https://github.com/HoneyDragon1016) · *I WAS CREATED TO CREATE*

</div>
