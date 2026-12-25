---
layout: post
title: "🎮 遊戲平台原型｜關掉介紹視窗，剛才看到哪一款？"
excerpt: 從目錄打開遊戲介紹，再按 Escape。看看鍵盤焦點落在哪裡，也試試手機選單如何收合。
date:   2026-12-25 14:00:00 +0800
categories: jekyll update
---

想像你正用鍵盤逛遊戲目錄。好不容易挑到一款，打開介紹看了兩眼，覺得不適合。關掉視窗，再按一下 Tab，結果又從頁首第一個按鈕開始走。

多按幾次就會發現，逛目錄最花時間的地方，有時候是找回剛才的位置。

我用 Vue 3 和 TypeScript 做了這個遊戲平台前端原型。這裡展示的是挑選遊戲、查看介紹和切換頁面的操作流程，沒有接上正式遊戲服務。

## 試著只用鍵盤逛一次

在目錄裡，用 Tab 移到一張卡片的「進入遊戲」，按 Enter 打開介紹。看到「立即試玩 (Demo)」後，按 Escape 關閉。

先猜一下，這時候再按一次 Enter，會打開哪一款？

<details>
<summary style="cursor:pointer;color:#14685e;font-weight:bold">展開看焦點停在哪裡</summary>
<p>焦點回到剛才那張卡片的「進入遊戲」。再按 Enter 會重開同一款的介紹。想繼續往下逛，按 Tab 就能從這裡接著走。</p>
</details>

## 換成手機，我會看另一個地方

在窄螢幕打開側選單，點「最新活動」。頁面切到活動內容後，選單應該一起收起來，讓出閱讀空間。若只是想看看有哪些選項，接上鍵盤按 Escape，也能關掉選單。

我把這兩段操作寫進測試。以後改卡片或導覽列時，除了看畫面有沒有跑掉，還能檢查關閉視窗之後，使用者能不能繼續剛才的動作。

[看操作預覽與專案說明](https://github.com/chiisen/VibeCodingGamingPlatform/blob/b1e0b2a0e84857053161c20e0996296bfa333b8b/README.md) · [查看鍵盤與手機測試](https://github.com/chiisen/VibeCodingGamingPlatform/blob/b1e0b2a0e84857053161c20e0996296bfa333b8b/vue-demo/src/__tests__/app.spec.ts)

---

**動手做**　[用 Comet 和 Antigravity 把畫面操作寫成可重跑的測試](https://docs-axs.pages.dev/2025/11/26/2025-11-27-Antigravity/)
