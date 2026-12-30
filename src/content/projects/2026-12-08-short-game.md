---
slug: short-game
title: Short Game
subtitle: A daily 3D pitch-and-putt game on the real greens of 51 golf courses. Everyone gets the same course, pins and wind each day.
date: 2026-12-08
type: game
status: active
link: 'https://golf.zander.wtf'
image: '/images/projects/short-game/cover.jpg'
screenshots:
  - src: '/images/projects/short-game/course-intro.webp'
    alt: The card that opens a round at Pebble Beach, with a short text and a globe
  - src: '/images/projects/short-game/tee.webp'
    alt: A 46 yard pitch to the first green at Pebble Beach
  - src: '/images/projects/short-game/slope-heat.webp'
    alt: The putting green with the heat map on, blue where it is flat and red where it is steep
  - src: '/images/projects/short-game/scale-model.webp'
    alt: The same hole zoomed out, a round block of land cut like a cake
  - src: '/images/projects/short-game/driving-range.webp'
    alt: The driving range, with six target greens from 30 to 130 yards
tech: Astro, Solid, Three.js, Cloudflare D1
tags:
  - game
  - golf
  - threejs
  - solidjs
  - cloudflare
---

Short Game is golf without the long bit. Every hole starts with a pitch from up to 90 yards out, then you putt until it drops. There are 18 holes, par is three on each, and there's a new course every day with one leaderboard for everybody.

The greens are real. Their shapes come from OpenStreetMap and nearly all of their slopes come from public LiDAR surveys, so a putt at Augusta breaks the way the ground does.

- 51 courses in eight countries, plus the Iconic 18, a round made of famous holes from them
- Only your first round of the day counts. You can replay past days as often as you like
- Wind moves a pitch once it's 5 metres up. Sand stops the ball dead and rough slows it
- Four ways to see the slope of a green: contour lines, arrows, a heat map and a moving grid
- After your first shot on a hole, pink balls show where other players' first shots stopped
- A putting green, a driving range and free play on any course, for practice
- Stats, streaks, 16 badges and a slow-motion replay of your best shot

It runs in the browser on a phone or a computer, and you can add it to your home screen. I wrote about [how it went from a putting toy to a daily game](/blog/short-game), and the [changelog](https://golf.zander.wtf/changelog/) has every update since.
