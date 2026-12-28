# PlayTime

A tiny badge that sits on top of [florr.io](https://florr.io) and counts how long you have actually been playing.

**[Try the demo or get PlayTime ($5.99, one-time)](https://overlaytools.vercel.app)**

![PlayTime shop page with the live badge demo](screenshots/shop.png)

## What it does

- **Lifetime total:** every visit adds to one running total
- **Daily streaks:** play a minute a day to keep yours going
- **7-day chart:** see where your week went
- **Nine ranks and achievements:** from Baby Flower to Please Touch Grass
- **Break reminders:** an hourly nudge you can switch off
- **Drag it anywhere:** the badge remembers its spot

![Rank ladder](screenshots/ranks.png)

![Seven-day play time chart with sample data](screenshots/week-chart.png)

## How it works

PlayTime is a userscript. It runs in Chrome, Edge, Firefox and Safari through a script manager such as Tampermonkey. In Chrome you also need to turn on "Allow User Scripts" for that extension. Install steps are on the [shop page](https://overlaytools.vercel.app/#install).

It only counts seconds while the tab is visible. It does not read, change or automate anything in the game.

Your stats are kept in your browser. If you choose to join the leaderboard, the name you pick and your total time are stored on the PlayTime server.

## About this repo

This is a showcase page. PlayTime is a paid product, so its source code is not here. For help, use "Message the developer" at the bottom of the [shop page](https://overlaytools.vercel.app).

PlayTime is an independent project. It is not affiliated with or endorsed by florr.io or its developers.
