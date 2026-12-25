---
layout: post
title: "🎲 3D 骰子｜按一下，看它翻轉回到中央"
title_image: /image/github.io/3D_Dice.gif
excerpt: 用 CSS 和 JavaScript 做的擲骰動畫。從拋出到回正，試著看出點數提示出現的時機。
date:   2025-04-22 00:00:00 +0800
categories: jekyll update
---

先看骰子飛出去，再看它回到中央。第二次看時，把視線移到點數提示。你能看出哪一個先發生嗎？

![3D 骰子隨機翻轉後回到中央，並顯示擲出的點數](/image/github.io/3D_Dice.gif)

## 一個按鈕，兩段動作

我用六個 HTML 元素組成骰子。按下按鈕後，它先往上拋，沿著不同方向翻轉。接著用半秒回到中央，把這次擲出的數字轉到正面。

提示會在第二段開始時出現。所以仔細看動圖，你有機會在骰子完全停穩前，就先知道結果。

## 自己擲一次

上面是操作錄影。想親手試試，可以[從 GitHub 下載專案](https://github.com/chiisen/Simulate_3D_dice_rolling_animation.js)，解壓縮後打開 `index.html`，按「擲骰子」或空白鍵，不需要安裝套件。

試著等到連續兩次出現相同點數。你會發現，兩次翻轉的路徑可能完全不同，最後朝向你的卻是同一面。這就是我想用 CSS 和 JavaScript 做出的效果。

---

**動手做**　[從固定 3 點開始，練習六個面的 CSS 角度與動畫時序](https://docs-axs.pages.dev/2026/12/24/2026-12-25-css-3d-dice/)
