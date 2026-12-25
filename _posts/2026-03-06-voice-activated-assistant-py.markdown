---
layout: post
title: "🎧 Python 語音助理｜用一聲你好測試互動"
title_image: /image/github.io/voice-activated-assistant.jpg
excerpt: 從本機 Qwen3-ASR 到可編輯的問候規則，展示一句話如何變成指定回應。
date:   2026-03-06 00:00:00 +0800
categories: jekyll update
---

試想一個放在工作桌旁的小助手。你說「嗨」，它回答「你好，我是語音助理」。換成「哈囉」，你也希望它知道這是在打招呼。

![Python 語音助理情境示意](/image/github.io/voice-activated-assistant.jpg)

## 我把能改的台詞留給使用者

這個版本用 Qwen3-ASR 把聲音轉成文字，再交給一份可以編輯的規則表。不同問候語可以共用同一段回覆，還能設定短時間內不要一直重複回答。

如果拿來做展場原型，可以把回覆改成「歡迎參觀，請從左邊開始」。改這句話不需要重訓語音模型。

## 這次實際驗證了什麼？

我把「你好」當成文字輸入，程式選出了「你好，我是語音助理」。這次驗證到的是從文字到回覆的流程。實機收音、辨識和播放仍需搭配本機模型與音訊裝置測試。

[查看專案裡的問候規則](https://github.com/chiisen/voice-activated-assistant.py/blob/main/config/rules.json)

[瀏覽 voice-activated-assistant.py 專案](https://github.com/chiisen/voice-activated-assistant.py)

---

**動手做**　[逐段測試規則、收音和朗讀](https://docs-axs.pages.dev/2026/03/05/2026-03-06-voice-activated-assistant-py/)
