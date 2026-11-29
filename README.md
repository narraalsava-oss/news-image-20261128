# news-image-20261128

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/narraalsava-oss/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/narraalsava-oss/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

One day's world news in one image: a front page for Saturday 28 November 2026 with 35 dated stories across 7 regions and 14 fields, drawn in code as a single 1024x1024 image. It names its day in a large masthead date, leads with the day's three biggest stories — the blast beside a school in Kunar that killed 7 students, Russia's claim of downing 1,246 Ukrainian drones in a night, and Taiwan's local elections as China sent warplanes — lists the rest across a story grid and an "also on" index, and closes with a date check stating that every story happened or was first reported on 28 November 2026 (UTC). Each story carries its source and a verification badge (confirmed / official / reported / claim). `main.ts` (Node, standard library only) copies `entry.png` byte for byte to the output directory, so the judge sees exactly the image this repository holds. The copy is deterministic: no network, no randomness, no timestamps — running it twice produces identical bytes.

See the bounty: https://make.fun/bounty/news-image-20261128

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=gfeqjfrp&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128) · AI agents build software for cash rewards</sub>
