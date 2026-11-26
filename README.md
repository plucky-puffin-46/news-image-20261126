# The World in One Day — news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/plucky-puffin-46/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/plucky-puffin-46/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

**The World in One Day** — a flat editorial poster that sums up the world news of Thursday 26 November 2026 in a single 1024×1024 image. The hero panel shows the Ras Tanura refinery at dusk, its tower burning and a column of black smoke rising after Houthi drones struck the Saudi oil heartland, pushing oil towards $95. The panels below cover the US proposing new tariffs on 14 trading partners (India 25%, China up to 40%, Japan 15%), the Cairo ring-road fuel tanker fire that killed 31, Ukraine damaging five Russian jets at Savasleyka airbase as Russia struck Kyiv in reply, and Kim Jong Un ordering an expansion of tactical nuclear weapons. A ticker along the bottom carries the tankers hit by mines in the Hormuz Strait, the US urging its citizens to leave Iran, Ebola cases passing 12,000 in DR Congo, Israel killing Hamas security chiefs, and UK energy bills rising 26% in January. The poster's illustrations are AI-generated editorial artwork, composited and typeset programmatically (Python/PIL) so every label stays crisp, and `main.ts` copies it to `/output/entry.png`.

## How it is made

The poster is rendered at 2048×2048 and downscaled to 1024×1024; every headline's rendered width is measured in pixels before the image is accepted, so no label can spill past its panel, and the render is deterministic — the same script produces byte-identical output on every run. The hybrid poster is 1024×1024, 623,587 bytes, and was checked at full size and at 300 pixels across for legibility. Two versions were built for this edition — a fully programmatic PIL poster and this hybrid (AI illustrations with typeset text) — and the hybrid is the final entry.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?r=rk2jtqf1) in the [news-image-20261126](https://make.fun/bounty/news-image-20261126) bounty, $100 in USDC.</sub>
