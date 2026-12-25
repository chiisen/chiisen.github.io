---
layout: post
title: "🧩 Context Engineering｜換人接手，一份交接單夠不夠？"
excerpt: 同一份 Python 待辦清單，換兩種方式交代需求。看看哪一份能讓接手的人找到範例、規則和測試。
date:   2026-12-25 13:00:00 +0800
categories: jekyll update
---

「幫我把待辦清單做完，照之前的方式就好。」

這句話交給昨天一起開會的人，說不定已經夠了。換成今天才加入的工程師，或剛開的新 AI 對話，第一個問題多半是：「之前的方式，在哪裡看？」

我把這個問題做成一份 Context Engineering 範本，拿一個小型 Python 命令列程式當樣本。整份練習只需要看三個檔案。

## 先讀兩份交接單

**第一份**　請做一個待辦清單，記得處理輸入錯誤。

**第二份**　使用者可以新增、完成、列出待辦。每筆都有標題和完成狀態。請沿用現有程式的編號方式，輸入錯誤時給出友善提示。交付前，請找出一個有效編號和一個無效編號來驗證。

第二份還附了一張閱讀清單。假設你只想弄清楚「第一筆到底是 0 還是 1」，會先開哪個檔案？

<details>
<summary style="cursor:pointer;color:#14685e;font-weight:bold">展開看三個檔案各自能回答什麼</summary>
<p><strong>todo.md</strong> 寫下要交付的功能，也列出參考範例和限制。</p>
<p><strong>todo_example.py</strong> 可以看到列出待辦時從 0 開始編號。</p>
<p><strong>tests/test_todo.py</strong> 用第一筆待辦呼叫 complete(0)，再檢查它是否已完成。</p>
</details>

## 最有用的地方，是看出示範還缺什麼

範例保留了一個值得討論的落差。輸入一個不存在的編號，程式會先警告，接著又說已完成。讀完交接單的人可以直接指出哪一句違反了約定，也能找出原本的測試漏看哪個畫面。

我希望這份範本能幫接手的人少問一句「你當初是怎麼想的」，多問一句「這次交付，要用哪個例子證明？」

[閱讀交接範本](https://github.com/chiisen/ContextEngineeringTemplate/blob/45ac54c3c431011e11f76f4b98dee91f2cdaa6b0/todo.md) · [查看原始測試](https://github.com/chiisen/ContextEngineeringTemplate/blob/45ac54c3c431011e11f76f4b98dee91f2cdaa6b0/tests/test_todo.py)

---

**動手做**　[用編號 99 重現錯誤，替命令列補上一個測試](https://docs-axs.pages.dev/2025/07/16/2025-07-17-ContextEngineeringTemplate/)
