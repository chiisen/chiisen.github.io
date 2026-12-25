---
layout: post
title: "🧪 [實作驗證] TypeScript MCP Server｜濕度 120% 要回報嗎？"
title_image: /image/github.io/Claude_MCP.gif
excerpt: 同一份模擬天氣資料，只改濕度就得到不同結果。這個 TypeScript 作品展示了資料進入 Claude 前的檢查。
date:   2025-04-09 00:00:00 +0800
categories: jekyll update
---

有一筆天氣資料，城市是台中，氣溫 26 度，濕度卻寫著 120%。你會把這一行放進明天的報表嗎？

我在 [ClaudeLocalMCP.ts](https://github.com/chiisen/ClaudeLocalMCP.ts) 裡，把這個決定放在天氣服務回傳資料之後、交給 Claude 之前。

## 同一筆資料，只改一個數字

我用固定資料測試 `get_weather`，輸入 `Taichung,TW`，讓兩次查詢都直接走到天氣服務。

| 模擬服務回傳 | 工具交給用戶端的結果 |
| --- | --- |
| 濕度 70% | 回傳城市、氣溫、濕度等六個欄位 |
| 濕度 120% | 標記錯誤，提示天氣服務回應異常 |

第二次測試連氣溫也沒有送出去。這是這個版本的取捨。下游拿到的是一整份通過檢查的資料，或一個明確的錯誤。

## 為什麼還要多做一次檢查？

TypeScript 能在編譯時檢查我寫的程式。外部服務今天實際傳回什麼，得等資料抵達才知道。我用 Zod 把這兩個時間點接起來。除了濕度，風速也不能是負數。

想看這項決定寫在哪裡，可以從 [server.ts 的 WEATHER_SCHEMA](https://github.com/chiisen/ClaudeLocalMCP.ts/blob/1c4cd363f14b989dde6c6b7c12cc47f50015cc62/src/server.ts) 開始。這是本機執行的天氣工具，示例數字來自模擬測試。

---

**動手做**　[用同一支測試程式比較兩版 MCP Server](https://docs-axs.pages.dev/2025/04/08/2025-04-09-weather-mcp-ts-js/)

**另一個實作**　[JavaScript 版遇到翻譯失敗會怎麼做？](https://chiisen.github.io/jekyll/update/2025/04/10/mcp_server_js.html)
