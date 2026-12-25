---
layout: post
title: "🎙️ C# 語音助理｜不用按錄音鍵的問候"
title_image: /image/github.io/Voice-activated_assistant.gif
excerpt: 我把收音、Whisper 轉錄和關鍵字回覆接在一起，讓 Windows 電腦聽到一句話就能回應。
date:   2024-03-21 00:00:00 +0800
categories: jekyll update
---

有時候，雙手都在鍵盤上，只想對電腦說一句話。我做了這個 Windows 小工具，讓它自己等人開口、把話轉成文字，聽到設定好的關鍵字再出聲回應。

![Windows 語音助理](/image/github.io/voice-activated-assistant.jpg)

## 看動圖時，留意說話前後

![C# 語音助理操作錄影](/image/github.io/Voice-activated_assistant.gif)

開始前不用按錄音鍵。說話停下來以後，程式會等一小段時間，讓人有機會把句子接完。助理自己朗讀時，也會暫停收音，減少把回答當成下一個指令的機會。

## 可以自己換台詞

想像工作桌旁有個小幫手。你說「準備開會」，它提醒你「記得帶筆記本」。這是可以自行設定的情境範例，改一份關鍵字表就能換台詞。

這個版本使用 C#、Whisper 和 Windows 語音服務。回應取決於事先寫好的規則，適合試做固定口令。

[瀏覽 Voice-activated_assistant 專案](https://github.com/chiisen/Voice-activated_assistant)

---

**動手做**　[分開測試開頭收音和句尾停頓](https://docs-axs.pages.dev/2024/03/20/2024-03-21-Voice-activated_assistant/)
