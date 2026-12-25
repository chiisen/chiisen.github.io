---
layout: post
title: "📖 WebSpeedReader｜整篇速讀，也能只選一段"
title_image: /image/github.io/WebSpeedReader.gif
excerpt: 把 Chrome 網頁整理成可複製的 Markdown 筆記，也能只摘一段，用自己的問題讀文章。
date:   2024-09-01 00:00:00 +0800
categories: jekyll update
---

看一篇十幾頁的更新公告，我通常只想先弄清楚兩件事。這次改了什麼？有哪些地方需要我回頭細讀？

我把這個閱讀習慣做成 [WebSpeedReader](https://github.com/chiisen/WebSpeedReader)，一款用來整理網頁的 Chrome 擴充功能。

![WebSpeedReader 早期版本在 Chrome 中摘要網頁的操作示範](/image/github.io/WebSpeedReader.gif)

## 一則公告，整理成兩行筆記

假設一篇公告寫著「週六北側步道封閉，南側照常開放，請改由南門進入」。我想在出發前翻到的筆記，讀起來會像這樣。

> **週六封閉**　北側步道
>
> **仍可通行**　南側步道，從南門進入

這是用虛構公告整理的格式示例，實際摘要會隨選用的模型與指令而變。

## 第一次看整篇，第二次只看例外

遇到陌生文章，我會先用簡明模式看大意。假設公告寫著「週末部分步道封閉」，我還想知道哪個入口能走，就會把交通管制那一段反白，按右鍵選「總結選取內容」，再開啟擴充功能視窗。

這時可以用自訂指令，請它分開列出「封閉路段、仍開放的入口、適用日期」。拿著這三項回原文核對，比從頭重讀更容易找到要確認的句子。

## 把摘要帶回自己的筆記

畫面會逐步顯示摘要，複製時則保留 Markdown 格式。想稍後再整理，可以從最近 10 筆摘要紀錄找回來，或匯出成 JSON。

目前的專案可以切換模型與摘要風格。實際使用需自行設定 Groq API 金鑰，選取或擷取的文字會傳送到外部服務。

[查看安裝方式與原始碼](https://github.com/chiisen/WebSpeedReader#readme)

---

**動手做**　[用三個記號檢查 AI 摘要前抓到了哪些文字](https://docs-axs.pages.dev/2024/08/31/2024-09-01-web-speed-reader/)
