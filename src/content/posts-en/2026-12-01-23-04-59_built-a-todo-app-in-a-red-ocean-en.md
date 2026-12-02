---
title: "It's a Red Ocean, but I Built a To-do App Anyway: ChasingList"
date: 2026-12-01T23:04:59+08:00
slug: "built-a-todo-app-in-a-red-ocean-en"
translationKey: "built-a-todo-app-in-a-red-ocean"
excerpt: "There will always be a hundred excuses, but only by actually getting your hands dirty can you turn an idea into reality."
feature_image: "chasinglist-cover-web-and-iphone.jpg"
feature_image_wide: true
guid: "built-a-todo-app-in-a-red-ocean-en"
tags: ["ChasingList", "AI"]
---

I've wanted to build an app since I graduated from high school and was getting ready for university. That's more than ten years now.

Every time I was about to start, something got in the way: so many people are already making apps, the app market is saturated, every idea I have has already been done, you have to pay a "protection fee" just to publish an app... and so on.

But lately, more and more voices have been telling me to just start:

1. There will always be a hundred excuses, but only by actually getting your hands dirty can you turn an idea into reality.
2. My partner kept urging me: even if nobody else uses it, as long as it makes you happy, isn't that cool?
3. I'm always forgetting things, so I really need to write them down.
4. Neither the open-source, self-hosted [Vikunja](https://vikunja.io) nor the usual to-do apps ever felt quite right to me.
5. The iPhone's built-in Reminders... besides the poor experience, my work computer doesn't let me sign in with an Apple ID, so I can't use it there.
6. I really miss how it felt to use Wunderlist back in high school and university.
7. AI keeps getting more powerful, and language barriers keep disappearing.
8. I really want an agent to record and handle my to-dos for me.
9. I really want, and enjoy, having people need and use something I put my heart into.

That's nine without even trying, haha.

So I started building [ChasingList](https://chasing.everflow.biz/en/).

Right now there's an [iOS app](https://apps.apple.com/us/app/chasinglist/id6837705140) and a [web](https://chasinglist.everflow.biz) version, and I'll probably build the other platforms one by one over time.

![ChasingList web app showing a list](/images/chasinglist-web-list-home.jpg)

Here are a few notes from along the way:

### When I was about 80% done, Microsoft announced it was shutting down To Do

Honestly, when I saw the news, I felt happy and sad at the same time.

When Microsoft bought Wunderlist in 2015, I already saw the day it would be shut down coming, and sure enough, it [happened](https://techcrunch.com/2019/12/09/microsoft-to-finally-shut-down-to-do-list-app-wunderlist-on-may-6-2020) in 2020.

But I never expected them to [shut down To Do as well](https://support.microsoft.com/en-au/planner/to-do-to-planner). I don't know why.

Still, maybe this is some kind of fate (?), the universe telling me: now's your chance! ([Moving from Microsoft To Do](https://chasing.everflow.biz/en/from-todo/), [Microsoft To Do is going away. Where should your lists go?](https://chasing.everflow.biz/en/blog/microsoft-to-do-retiring/))

That said, this is still a red ocean, so I should probably focus on meeting my own needs first.

### I was really happy when it passed App Review

Most of ChasingList's code was written by Claude. Even so, development went much faster than I expected: from planning to launch took less than three weeks.

But I really did spend a lot of time tuning the UI and deciding which features to keep, especially while dogfooding, when I kept finding things that could be better. It was a lot of fun.

When your app launches, Apple even generates an "App is launched" video for you. It really feels like a ceremony.

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 16px; margin: 0 0 24px;">
<video src="/images/chasinglist-app-is-launched.mp4" width="320" style="margin: 0;" controls playsinline preload="metadata"></video>
<img src="/images/chasinglist-ios-quick-add.jpg" alt="ChasingList iOS app opening straight to the input bar" width="320" style="margin: 0;" loading="lazy" />
</div>

### Now I use Claude to interact with my ChasingList every day

When I want to buy something, I just tell Claude to note it down. When I want to check each month whether there are any music events worth going to, I ask Claude. When I'm not happy with how my lists are organized, I bug Claude about that too.

Having an [agent](https://chasing.everflow.biz/en/support/) to boss around is pure bliss ☺️

### Why the name

When I was naming it, I had this longing to chase a better life, so I picked the word "Chasing".

Of course, it also has something to do with my partner's stage name XD

### A few extra things I insisted on

I don't like apps that make you sign up for an account right after you install them, and I don't like apps that refuse to work without an internet connection.

So when designing it, I paid special attention to making it usable right after install, and to being local-first ([privacy policy](https://chasing.everflow.biz/en/privacy/)).

I also considered going file-over-app, but because I wanted multi-user collaboration, multiple devices, and real-time sync, I weighed the trade-offs and let that obsession go.

Instead, I supported an [export feature](https://chasing.everflow.biz/en/support/) from the very first beta. I want people who use the app to be able to leave at any time. (Though I still haven't implemented import, haha...)

<img src="/images/chasinglist-ios-export-settings.jpg" alt="Export options in ChasingList settings" width="320" style="margin: 0 auto 24px;" loading="lazy" />

I'm also planning to build automatic export to some cloud drive later～

### Feature voting

Once, while chatting with my partner, she suggested letting users decide which features get built first.

I thought that was brilliant!

So I added a [voting](https://chasinglist.everflow.biz/vote) feature so users can make their voices heard. (Paid users can even boost!)

![ChasingList feature voting page](/images/chasinglist-web-feature-voting.jpg)

---

If you're also looking for a new to-do app, come give [ChasingList](https://chasing.everflow.biz/en/) a try～ There's an [iOS](https://apps.apple.com/us/app/chasinglist/id6837705140) and a [web](https://chasinglist.everflow.biz) version.

If there's a feature you want, come [vote](https://chasinglist.everflow.biz/vote) and let me know!
