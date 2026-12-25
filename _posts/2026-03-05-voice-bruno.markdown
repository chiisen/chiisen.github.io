---
layout: post
title: "📝 [技術筆記] Bruno 遷移檢查工具與筆記"
excerpt: 我整理了 Postman 腳本對照表與檢查工具，方便團隊找出匯入後容易漏看的地方。
date: 2026-03-05 00:00:00 +0800
categories: jekyll update
---

把幾十支請求搬進 Bruno 後，哪幾支需要先打開來看？我把常遇到的腳本差異整理成 [遷移筆記](https://github.com/chiisen/Bruno)，再寫成一支能列出檔名與原因的 [Node.js 掃描腳本](https://github.com/chiisen/Bruno/blob/main/.agents/skills/bruno-debugger/scripts/check_bruno_scripts.js)。

[Bruno](https://www.usebruno.com/) 是第三方開源 API 工具。這份作品展示的是我整理的檢查方法，以及如何縮小人工審查範圍。

## 一個檔案就能看懂掃描結果

我拿一份名叫 `demo.yml` 的測試檔，放入一行舊的 `pm.environment.get('id')`。下面是這次掃描的摘要，省略本機路徑。

```text
掃描 API 檔案：1
需檢查：demo.yml
原因：殘留 Postman 語法 (pm.*)
```

接手的人可以直接去看那個檔案，確認變數從哪裡取得。掃描器也會標出可能重複編碼的查詢參數，讓人逐一判斷。

## 這份清單能回答什麼？

目前腳本會找出 `.yml` 和 `.bru`，只分析同時有 `scripts:` 與 `code: |-` 的內容。其他格式可能被略過。即使清單是空的，仍要送出實際請求，比對回應。

---

**動手做**　[逐筆驗證匯入的請求與測試](https://docs-axs.pages.dev/2026/03/04/2026-03-05-bruno-py/)
