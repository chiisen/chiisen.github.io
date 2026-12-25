---
layout: post
title: "📂 gofm｜留在終端機裡找檔案"
title_image: /image/github.io/Terminal_File_Manager.gif
excerpt: 從一段實際操作動畫，看看鍵盤搜尋、目錄導覽與窄視窗預覽如何配合。
date:   2026-03-10 00:00:00 +0800
categories: jekyll update
---

我常在終端機裡跑建置，接著就得翻說明文件。做 gofm 時，我想把這兩個動作留在同一個視窗裡。

![gofm 瀏覽檔案的操作動畫](/image/github.io/Terminal_File_Manager.gif)

## 從一份清單找到要看的內容

先用幾個字母把長長的檔名清單縮短，再選一份文字檔打開預覽。看完就能退回清單，繼續找下一份。整段操作可以只用鍵盤完成。

## 視窗只剩半個螢幕呢？

跟編輯器並排時，終端機往往比較窄。我讓 gofm 在空間足夠時把清單和預覽並排，空間縮小時一次顯示一個面板，留給文件多一點寬度。

這是用 Go 和 Bubble Tea 寫的終端機工具。除了本機瀏覽，專案還提供 SFTP 遠端瀏覽與下載。上面的動畫供你先看本機操作方式，完整鍵位與遠端功能收在專案說明裡。

[瀏覽 terminal-file-manager.go 專案](https://github.com/chiisen/terminal-file-manager.go)

---

**動手做**　[用範例目錄練習搜尋和預覽](https://docs-axs.pages.dev/2026/03/09/2026-03-10-terminal-file-manager.go/)
