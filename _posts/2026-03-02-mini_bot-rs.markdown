---
layout: post
title: "🦀 MiniBot 作品 03｜Rust｜同一個助理，三種使用方式"
excerpt: 從終端機的一次提問，到讓應用程式接入對話，看看這個 Rust 原型如何區分不同使用情境。
date:   2026-03-02 00:00:00 +0800
categories: jekyll update
---

<details class="series-map">
<summary style="cursor:pointer;font-weight:bold">📚 MiniBot 作品（第 3 篇，共 3 篇）</summary>
<ul>
<li><a href="{% post_url 2026-02-21-mini_bot %}">01　Python｜能接著聊的助理</a></li>
<li><a href="{% post_url 2026-02-22-mini_bot-go %}">02　Go｜讀懂一份交接檔</a></li>
<li><strong aria-current="page">03　Rust｜同一個助理，三種使用方式（本篇）</strong></li>
</ul>
</details>

我想把同一個 Rust 助理用在三個地方。寫腳本時問完就結束，坐在終端機前可以追問，接到其他應用程式時則由常駐的 Gateway 接收訊息。

## 最值得看的，是兩段對話交錯的時候

假設第一個視窗在整理台北的行程，第二個視窗在整理高雄的行程。兩個視窗都只問「下一站呢？」如果兩邊共用一份歷史，助理就可能把你從台北車站送到高雄港。

MiniBot.rs 的 Gateway 依對話編號分開管理紀錄。歷史資料寫進本機資料庫，重新啟動後，同一個編號可以在設定的歷史上限內接續對話。

## 這個版本的取捨

我用 Rust 把命令列和服務入口做進同一個執行檔。要整理一小段文字時，可以直接用命令列。要同時處理多段對話時，再啟動服務。

專案說明也保留了 Apple Silicon 上的啟動與記憶體量測。執行檔大小、程式啟動時間和等模型回答的時間分開看，才知道慢的是哪一段。

[瀏覽 mini_bot.rs 專案](https://github.com/chiisen/mini_bot.rs)

---

**動手做**　[用 Cargo 逐步驗證三種執行模式](https://docs-axs.pages.dev/2026/03/01/2026-03-02-mini_bot-rs/)

<nav class="series-nav" aria-label="MiniBot 作品篇章導覽">
<p><a href="{% post_url 2026-02-22-mini_bot-go %}">上一篇 02　Go｜讀懂一份交接檔</a></p>
</nav>
