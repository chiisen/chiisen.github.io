---
layout: post
title: "🧪 [實作驗證] ReAct-Agent 的工具呼叫紀錄"
excerpt: 用一筆可以手算的題目，檢查 Python 代理怎麼取資料、做運算，以及何時停下來。
date: 2026-03-06 00:00:00 +0800
categories: jekyll update
---

我做了一個 Python 教學原型，讓人可以把 AI 的答案拆開來核對。題目是「請查出範例人物的出生年份，再算出他在 2030 年會滿幾歲」。

## 一次任務，兩筆工具紀錄

以下是依程式內建資料整理的示意，實際呼叫順序由模型決定。

1. **查詢紀錄**　把「賴清德出生年份」交給本機查詢工具，取得範例值 1959。
2. **計算紀錄**　計算機接到 `2030 - 1959`，回傳 71。

只看最後的 71，很難分辨模型用了哪些資料。兩筆紀錄分開後，查錯年份就回頭看查詢，減錯數字就看算式。

## 如果問的是今天的事呢？

這個版本只提供三筆歷史示範查詢。遇到「今天的天氣」，查詢工具會明確回報查無資料。程式也限制模型能跑幾輪，讓人分得出任務已完成，還是用完步數而停止。

[查看 Python 原始碼](https://github.com/chiisen/ReAct-Agent/blob/main/main.py) · [看離線測試涵蓋的案例](https://github.com/chiisen/ReAct-Agent/blob/main/tests/test_agent.py)

---

**動手做**　[設定 Python 環境並追蹤工具呼叫](https://docs-axs.pages.dev/2026/03/05/2026-03-06-ReAct-Agent/)
