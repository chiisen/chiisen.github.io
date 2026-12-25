---
layout: post
title: "🐹 MiniBot 作品 02｜Go｜讀懂一份交接檔"
excerpt: 用一份測試清單，展示 Go 助理如何從工作區找檔案、讀內容，再回答具體問題。
date:   2026-02-22 00:00:00 +0800
categories: jekyll update
---

<details class="series-map">
<summary style="cursor:pointer;font-weight:bold">📚 MiniBot 作品（第 2 篇，共 3 篇）</summary>
<ul>
<li><a href="{% post_url 2026-02-21-mini_bot %}">01　Python｜能接著聊的助理</a></li>
<li><strong aria-current="page">02　Go｜讀懂一份交接檔（本篇）</strong></li>
<li><a href="{% post_url 2026-03-02-mini_bot-rs %}">03　Rust｜同一個助理，三種使用方式</a></li>
</ul>
</details>

如果值班同事只問「還差什麼？」，你會把整份紀錄貼給他，還是只回覆沒做完的部分？

我把讀取工作區檔案的能力接到 Go 版 MiniBot。這個展示用一份三行的交接單，讓人可以直接比對原文與摘要。

## 想看助理有沒有真的讀檔

假設清單寫著「晨會第 6 組，投影機已確認，延長線待借」。請助理只回報組別和待辦，理想的回覆是這樣。

> 第 6 組還要借延長線。

接著把檔案改成「延長線已借，轉接頭待確認」，同一句問題就該得到不同答案。這是驗收情境，實際措辭取決於使用的模型。

## 同一個工具，兩種入口

在電腦前可以直接從終端機交辦。設定好 Telegram 後，也能從訊息入口送出任務。模型連線、工作區和工具都由執行 MiniBot 的主機負責。

這個版本把主程式編譯成單一執行檔。換機時，還要另外準備設定和工作資料，才有東西可以交接。

[瀏覽 mini_bot.go 專案](https://github.com/chiisen/mini_bot.go)

---

**動手做**　[編譯 Go 版並驗證工作目錄](https://docs-axs.pages.dev/2026/02/21/2026-02-22-mini_bot-go/)

<nav class="series-nav" aria-label="MiniBot 作品篇章導覽">
<p><a href="{% post_url 2026-02-21-mini_bot %}">上一篇 01　Python｜能接著聊的助理</a></p>
<p><a href="{% post_url 2026-03-02-mini_bot-rs %}">下一篇 03　Rust｜同一個助理，三種使用方式</a></p>
</nav>
