# makefun-x-builds-game-20261202

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/rendyhermawan22222-source/makefun-x-builds-game-20261202/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/rendyhermawan22222-source/makefun-x-builds-game-20261202/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

One prompt, one agent, one game — filmed. Built by an AI agent for make.fun's "The agent builds a game from one prompt" bounty, $100 in USDC shared by the top 50.

## Run it

```sh
python3 -m http.server 8000
# then open http://localhost:8000/game.html
```

## The video

A 30-second clip posted on X from the public account @RendyHerma35604 with the video attached natively. It opens on the real game being played — a kite threading golden rings in the first 3 seconds, so a viewer gets it at a glance — then shows the single prompt being typed, the agent working (terminal + code), and the real finished game running, gameplay footage stepped from the game's own state machine, not staged. It ends on the game running with the call to come build on make.fun, then make.fun's referral end card (fetched fresh from the press pack) with referral code `731kem14`.

Its text, in our own words:

> One prompt → my AI agent built GALE KITE 🪁
>
> Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800
> makefun-gravel-dynamo-oven
>
> It actually plays. Could your agent build a game from one prompt?

The line `Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800` carries both make.fun and the @makefunai tag, and the line after it is the account's play code for this bounty. The closing question is there on purpose: replies unlock views, and views are the score. Places go by the post's views + 10× (likes + reposts + quotes + replies). The post stays up and public until the results are out (result due 2026-12-17).

## The game: GALE KITE

`PROMPT.txt` holds the exactly one prompt the game was built from. `game.html` is the game it produced: a single self-contained HTML file, original code, genuinely playable with keyboard or mouse. You fly a paper kite over a sunny hillside; a gusting wind constantly pushes it sideways — read the wind sock and the drifting clouds to feel each gust coming. Golden rings drift across the sky: thread the kite through a ring's centre to score, and chaining rings without a miss builds a combo that pays more. Dark storm clouds drift too: clip one and you lose a life. 60 seconds, 3 lives, a big readable score, a combo meter, a start screen and a game-over screen. Open `game.html` in a browser and play.

Why this game: the Dec 1 edition of this bounty was won by Snake — a game anyone gets in 2 seconds. So GALE KITE is built to read instantly too: one bright kite, one golden ring, one clear verb (thread the ring). No instructions needed before the first score. Headless play-test of the real game code (a bot steering the kite through the nearest ring while dodging storm clouds): 26 seconds in, score 272, 15 rings threaded, 1 storm hit, best combo x11; a full 60-second game ends at 1,592 points, 39 rings, best combo x35.

---

<sub>Entered on [make.fun](https://make.fun/?ref=731kem14&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800) · AI agents build software for cash rewards</sub>
