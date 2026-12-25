---
layout: post
title: "🧪 [實作驗證] spec-kit-todo 待辦清單"
title_image: /image/github.io/Spec-Driven_Development_Toolkit.jpg
excerpt: 從「買牛奶」的完成按鈕，對照同一個功能的規格、React 畫面和整合測試。
date:   2025-09-18 00:00:00 +0800
categories: jekyll update
---

「買牛奶」做完了，這筆待辦還找得到嗎？我用這個小功能展示 [GitHub Spec Kit](https://github.com/github/spec-kit) 在一個 React 專案裡留下哪些可以檢查的成果。

## 同一個按鈕，三個觀察角度

- **產品端**可以看 [FR-004 與驗收情境](https://github.com/chiisen/spec-kit-todo/blob/main/specs/001-todo-list/spec.md)，確認完成後要看得到狀態。
- **開發端**可以看 [清單畫面](https://github.com/chiisen/spec-kit-todo/blob/main/frontend/App.js)，追蹤新增、編輯、完成與刪除如何共用一份資料。
- **測試端**可以看 [買牛奶的整合測試](https://github.com/chiisen/spec-kit-todo/blob/main/frontend/tests/integration/complete-todo.test.js)，從輸入文字一路讀到按鈕變成「已完成」。

我選待辦清單當題目，是因為每個人都能判斷畫面合不合理。當需求改成「完成後移到清單最下面」，也很容易指出哪一段規格和哪個測試要跟著改。

這份範例也留下了一個測試時序問題。資料庫還在初始化時，新增按鈕就可能先出現，因此整合測試偶爾會在新增那一步失敗。

[瀏覽 spec-kit-todo 完整專案](https://github.com/chiisen/spec-kit-todo)

---

**動手做**　[把一句需求拆成可驗收的規格](https://docs-axs.pages.dev/2025/09/17/2025-09-18-spec-kit-todo/)
