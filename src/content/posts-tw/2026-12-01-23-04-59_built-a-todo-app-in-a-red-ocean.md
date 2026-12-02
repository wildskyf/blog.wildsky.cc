---
title: "雖然是紅海，但我還是做了 To-do App：ChasingList"
date: 2026-12-01T23:04:59+08:00
slug: "built-a-todo-app-in-a-red-ocean"
translationKey: "built-a-todo-app-in-a-red-ocean"
excerpt: "藉口總是能有一百個，但真正開始弄髒雙手，才能把想法變成現實。"
feature_image: "chasinglist-cover-web-and-iphone.jpg"
feature_image_wide: true
guid: "built-a-todo-app-in-a-red-ocean"
category: "生活體驗"
tags: ["ChasingList", "AI"]
---

大概是從高三畢業準備念大學時就想寫 app，算起來也十幾年了。

每次要開始做的時候就會有很多阻礙：很多人在寫 app 了、app 市場飽和了、想做的點子都有人做過了、要上架 app 還要繳保護費⋯ 等等。

但最近開始越來越多叫我開始的聲音：

1. 藉口總是能有一百個，但真正開始弄髒雙手，才能把想法變成現實。
2. 伴侶的力勸：就算沒有其他人用，只要能讓自己滿意，這樣不是很酷嗎？
3. 我總是會忘東忘西，真的需要記下來
4. 開源自架的 [Vikunja](https://vikunja.io) 和一些常見的 to-do app 真的都用不太順手
5. iPhone 內建的提醒事項⋯ 除了體驗差之外，我公司電腦也不給登入 Apple ID，因此也用不了
6. 我很懷念以前高中、大學時期用 Wunderlist 的感覺
7. AI 越來越強大，語言隔閡也越來越被消弭了
8. 我實在很想讓 Agent 能幫我記錄 & 處理待辦
9. 我真的很想要/享受有人需要且使用我開發的心血。

隨便寫就九個了哈哈哈。

因此我便開始做了 [ChasingList](https://chasing.everflow.biz)

目前是做了 [iOS App](https://apps.apple.com/tw/app/chasinglist/id6837705140) 和 [web](https://chasinglist.everflow.biz) 兩個版本，之後應該會再慢慢把其他平台一個一個開發起來。

![ChasingList 網頁版的清單畫面](/images/chasinglist-web-list-home.jpg)

下面來分享一下一些小記錄：

### 開發完大概八成功能的時候，微軟就宣布了他們要把 To Do App 關掉的消息

老實說看到消息的當下是又歡喜又悲傷的。

當初 2015 年收購 Wunderlist 其實就預見了它會被關掉的那天，而 2020 年果然[發生](https://techcrunch.com/2019/12/09/microsoft-to-finally-shut-down-to-do-list-app-wunderlist-on-may-6-2020)。

但沒想到他們連 [To Do App 也收掉了](https://support.microsoft.com/en-au/planner/to-do-to-planner)。不知道是什麼原因。

不過這大概也是某種天意（？），上天在跟我說：大好時機來了！（[從 Microsoft To Do 搬過來](https://chasing.everflow.biz/from-todo/)、[Microsoft To Do 要停用了，可以搬去哪](https://chasing.everflow.biz/blog/microsoft-to-do-retiring/)）

不過這個應用仍是紅海，可能還是優先專注滿足自己的需求吧。

### 在上架審核通過時真的很開心

ChasingList 大部分的程式都是 Claude 寫的。即便如此，這個 App 的開發速度還是比我想像的還要快上許多，從開始規劃到正式上架應該不到三個禮拜。

但我是真的花了很多時間去調整 App 的各種 UI 和功能取捨，特別是 dogfooding 時也常常覺得哪裡可以更好。覺得很有趣。

Apple 在上架時還會幫開發者產生一個 App is launched 影片，看起來真是儀式感滿滿。

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 16px; margin: 0 0 24px;">
<video src="/images/chasinglist-app-is-launched.mp4" width="320" style="margin: 0;" controls playsinline preload="metadata"></video>
<img src="/images/chasinglist-ios-quick-add.jpg" alt="ChasingList iOS App 打開就能新增待辦" width="320" style="margin: 0;" loading="lazy" />
</div>

### 現在每天都在用 Claude 來跟我的 ChasingList 互動

想要買什麼東西就直接叫 Claude 幫我記錄、想要每個月去看看有沒有音樂活動可以聽也直接找 Claude、覺得清單分類得不是很滿意也去煩 Claude。

有 [Agent](https://chasing.everflow.biz/support/) 可以使喚真是幸福☺️

### 為什麼叫這個名字

當初在命名時，是有個追尋更好生活的嚮往，所以選擇 Chasing 這個詞。

當然也跟伴侶的藝名脫不了關係XD

### 一些額外堅持

不喜歡才剛安裝好就要人辦帳號才能用的 App，也不喜歡一堆沒網路就不給用的 App。

所以設計的時候特別注重能裝好就用，還有 local first 的部分（[隱私權政策](https://chasing.everflow.biz/privacy/)）。

也有在考慮 file-over-app 的方向，但因為我想要多人協作、多裝置、即時同步，所以在權衡之下，還是放下了這個執念。

取而代之的是，我在第一個測試版就支援了[匯出功能](https://chasing.everflow.biz/support/)，我希望來用 app 的使用者隨時可以離開。（不過匯入倒是到現在都還沒實作哈哈⋯）

<img src="/images/chasinglist-ios-export-settings.jpg" alt="ChasingList 設定裡的匯出功能" width="320" style="margin: 0 auto 24px;" loading="lazy" />

之後也打算開發「自動匯出到某某 Drive」的功能～

### 功能投票

某次在跟伴侶討論的時候，他也提供了讓使用者決定優先開發功能的想法。

我覺得超讚！

因此我也開了[投票](https://chasinglist.everflow.biz/vote)的功能讓使用者能表達心聲。（付費使用者還能 boost！）

![ChasingList 功能投票頁](/images/chasinglist-web-feature-voting.jpg)

---

如果你也在找新的 To-do App，歡迎來試試 [ChasingList](https://chasing.everflow.biz)～我們這裡有 [iOS](https://apps.apple.com/tw/app/chasinglist/id6837705140) 和 [web](https://chasinglist.everflow.biz) 版，喜歡都可以參考看看噢。多多綠好喝噢（？）

想要什麼功能，也歡迎去[投票](https://chasinglist.everflow.biz/vote)跟我說！
