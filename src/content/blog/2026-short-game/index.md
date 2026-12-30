---
slug: short-game
title: "Short Game: how a putting toy became a daily golf game"
subtitle: How a small 3D putting game on four famous courses turned into Short Game, a daily pitch-and-putt on the real greens of 51 courses.
date: 2026-12-30
tags:
  - side-project
  - game
  - threejs
  - solidjs
  - cloudflare
opengraphImage: short-game.jpg
---

I've spent most of my time over the past few weeks making a golf game. It's called [Short Game](https://golf.zander.wtf), it's free, and there's a new course to play in your browser every day. [Go and play today's](https://golf.zander.wtf), then come back and read this.

I've never made anything like it before. My side projects are usually web apps, npm packages and tools for developers, so a 3D game with ball physics was a really interesting diversion.

![A 46 yard pitch to the first green at Pebble Beach](/images/projects/short-game/tee.webp)

## From putting to a daily game

It started on 1 December as putting only, on the greens of the four 2026 majors: Augusta National, Aronimink, Shinnecock Hills and Royal Birkdale.

Two days later I moved the start of each hole off the green, so you had to pitch on before you could putt. Now there was a decision to make, because where you land the pitch decides which putt you get.

Then I made it daily, like Wordle. Everyone gets the same course, pins and wind, and only your first round of the day counts on the leaderboard. That was a big hit with the friends who were testing it.

## One finger is enough

I usually play on my phone, and I love it there. You pull back anywhere on the screen, let go, and the ball flies the other way. That's all there is to a shot, so you can play a whole round with one hand.

Simple controls don't make it an easy game. Far from it. You still have to judge the distance, the wind and the slope yourself. It's easy to pick up and hard to master, which is what I want from a game I play every day.

<img src="/images/projects/short-game/phone.webp" alt="Short Game on a phone, with a pitch to the green ready to play" width="320" class="mx-auto" />

## My friends made it better

They sent me a lot of feedback, and the game has kept changing because of it. Since the daily launched on 8 December it has gained wind, truer ball flight, longer pitches, a tutorial, a driving range, player stats and a replay of your best shot. The [changelog](https://golf.zander.wtf/changelog/) has the full list.

## Real greens, but not photo-real

I've seen quite a few vibe-coded golf games on Twitter recently. Everyone seems to be interested in this space, probably because golf is so popular. I built mine with Claude too, but I haven't seen many that look or play like it.

It isn't trying to be photo-real, and you never play a whole hole. There are no drives and no long walks up the fairway. You start within 90 yards of the pin, and every hole is a little scale model, cut out of the ground like a slice of cake. The daily gets that look on 31 December, and it's in practice mode now.

![A hole at Pebble Beach zoomed out, a round block of land with layers of soil down the side](/images/projects/short-game/scale-model.webp)

The ground is real, though. The shapes come from [OpenStreetMap](https://www.openstreetmap.org) and nearly all of the slopes come from public LiDAR surveys, which measure the land with lasers from a plane. There are 51 courses now, and a putt at Augusta breaks the way it does because Augusta does.

It's unique in its own way, and I love it.

## Play it

[Today's course is waiting for you](https://golf.zander.wtf). There's nothing to install and no email to hand over, and a tutorial hole shows you how it works first. Play your 18, get on the board, then send it to a friend and see if they can beat you.
