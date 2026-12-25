---
layout: post
title: "🛠️ fixJson.js｜把 JSON 修補過程列給你看"
excerpt: 一個多餘的逗號，讓整份資料讀不進來。看看工具如何回報位置、原文和修改結果。
date: 2022-03-16 00:00:00 +0800
categories: jekyll update
---

一個外部系統送來 `{"a":1,}`。人看得懂，程式卻讀不進去。若只交出一份修好的檔案，下一個接手的人還得逐字比對，找出到底改了哪裡。

我把這件事做成 [npm 套件 fix-json-format](https://www.npmjs.com/package/fix-json-format)。它可以在終端機處理檔案，也能接到 JavaScript 或 TypeScript 程式裡。

## 一次修復，留下兩份結果

這是 1.2.0 處理上面那一行的結果。修好的資料可以交給下一段程式。

```json
{"a":1}
```

另一份是給維護人員看的報告。

```text
1:7 [trailing_comma] Removed trailing comma
```

回頭看原文，第 1 行第 7 欄正是多出來的逗號。工程師可以帶著位置和修改原因去找資料來源，省下重現問題的時間。

## 哪些事還是要留給人？

少一個逗號容易判斷。換成訂單少了折扣，工具就無法替店家決定該收多少錢。我在教學裡留了一張修復前後的對照圖，讓你看看這兩種情況差在哪裡。

[瀏覽 fixJson.js 專案](https://github.com/chiisen/fixJson.js)

---

**動手做**　[用訂單範例檢查欄名、型別與空值](https://docs-axs.pages.dev/2022/03/15/2022-03-16-fixJson-js/)
