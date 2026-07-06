# Stack Presets / 技術棧預設塊

選一塊貼進 T1 的「技術棧＋開發規範」欄位，版本依專案調整。
風格樣本必須用你自己的真實程式碼——預設塊給不了這個。

## Chrome Extension（Manifest V3）

- 前端：Chrome Extension MV3（service worker + content scripts）、
  TypeScript、[打包器：Vite / webpack]
- 後端：無（或列出配套 API）
- 儲存：chrome.storage.[local | sync]

額外規範：
- 事件驅動設計：用 chrome.alarms 與事件監聽；
  禁止用 setInterval 硬保活 service worker。
- 權限最小化：manifest permissions 逐項說明為何需要。
- content script 與 service worker 通訊一律走 chrome.runtime
  訊息，message type 定義成常數。

## Python / FastAPI

- 後端：FastAPI [0.x]、Python [3.x]、Pydantic v2
- 資料庫：[PostgreSQL x + SQLAlchemy 2 / 其他]

額外規範：
- 端點用 async def；I/O 一律 await，async 內禁止阻塞呼叫。
- 依賴注入用 Depends；授權檢查做成 dependency，不散寫在端點內。
- 一律宣告 response_model；錯誤用 HTTPException + 統一 error
  envelope。

## Laravel / PHP

- 後端：Laravel [11.x]、PHP [8.x]
- 資料庫：[MySQL / MariaDB] + Eloquent
- 環境：[WSL Ubuntu（Windows 主機時）]

額外規範：
- 驗證用 FormRequest，不在 controller 內散寫 validate。
- 授權用 Policy / Gate；查詢用 with() 預載防 N+1。
- 用框架內建的 auth、queue、migration——禁止手刻框架已提供
  的功能。

## Next.js + Node（通用範例棧）

- 前端：Next.js [14]、TypeScript、TailwindCSS、[Zustand / 其他]
- 後端：Node.js + Express [或 Next API routes]、TypeScript
- 資料庫：PostgreSQL + Prisma

額外規範：
- Server / Client Component 邊界明確，"use client" 只加在必要處。
- API 輸入用 zod 驗證；Prisma 查詢集中在 repository / service 層。
- 伺服器狀態用 [React Query / SWR]，客戶端狀態用 [Zustand]，
  不混用。
