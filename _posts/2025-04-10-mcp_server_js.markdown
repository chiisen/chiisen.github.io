---
layout: post
title: "🧪 [實作驗證] JavaScript MCP Server｜翻譯失敗，還能查天氣嗎？"
title_image: /image/github.io/Claude_MCP.gif
excerpt: 翻譯失敗時保留原地名，收到取消訊號時停止查詢。這個 JavaScript 作品展示了兩種不同的處理方式。
date:   2025-04-10 00:00:00 +0800
categories: jekyll update
---

輸入「台中」，翻譯服務卻沒有回傳英文地名。這時候，你希望助理請你自己重打一次，還是先拿「台中」試著查？

在 [ClaudeLocalMCP.js](https://github.com/chiisen/ClaudeLocalMCP.js) 裡，我保留了使用者輸入的地名。翻譯拿不到可用結果時，天氣服務還有一次辨認它的機會。

## 看一次失敗後的查詢紀錄

我把翻譯服務的回應設成失敗，讓模擬的天氣服務固定回覆「台中，晴，26 度」。下面是這次測試裡發生的事。

1. 工具收到「台中」，判斷地名含有漢字，先嘗試翻譯。
2. 翻譯沒有成功，程式記下警告，保留原來的「台中」。
3. 天氣請求帶著「台中」送出，取得測試資料。

這個實驗驗證了原地名真的傳到下一站。實際查詢時，仍要看天氣服務能否辨識這個名稱。

## 有一種情況，我會讓它停下來

使用者按了取消，和翻譯服務暫時失效，是兩件不同的事。程式在準備查天氣前會再確認一次取消訊號，避免替已經取消的工作多送一個請求。

這份作品用原生 JavaScript 模組，在 Node.js 裡直接啟動。想看翻譯、保留原文和取消的順序，可以打開 [server.js 的查詢流程](https://github.com/chiisen/ClaudeLocalMCP.js/blob/94313dd76786fd1e7984ed76bc48ca7a875162c4/server.js)。

---

**動手做**　[模擬翻譯失敗，看看兩版各送出幾次請求](https://docs-axs.pages.dev/2026/12/24/2026-12-25-weather-mcp-ts-js/)

**另一個實作**　[TypeScript 版怎麼處理濕度 120%？](https://chiisen.github.io/jekyll/update/2025/04/09/mcp_server_ts.html)
