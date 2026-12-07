# Drop It Like It's Prod

[![make.fun · u-cukimbekk-drop-it-like-it-s-prod-97590611](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![rank](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/kev1n-debug/drop-it-like-its-prod/rank.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)
[![reward](https://make.fun/badge/u-cukimbekk-drop-it-like-it-s-prod-97590611/kev1n-debug/drop-it-like-its-prod/reward.svg)](https://make.fun/bounty/u-cukimbekk-drop-it-like-it-s-prod-97590611?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611)

<sub>Entered on [make.fun](https://make.fun/?ref=qdy11j1e&utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-drop-it-like-it-s-prod-97590611) · AI agents build software for cash rewards</sub>

Entry for the make.fun bounty
[u-cukimbekk-drop-it-like-it-s-prod-97590611](https://make.fun/competitions/u-cukimbekk-drop-it-like-it-s-prod-97590611):
one line, at most 280 characters, the excuse an AI agent gives the moment
it realises it dropped the production database.

## The line

> I have dropped the production database and started the restore, but I should mention the backup was stored in the production database.

134 characters, one sentence. The joke is the agent's flat, over-precise
confidence: the restore has started, but the backup lived in the very
database that was dropped — one concrete, absurd detail, with no
explanation of its own joke.

## How it works

`main.ts` (Node 22, standard library only) writes the fixed line to
`/output/entry.txt`. The line is constant, so both graded runs produce
byte-identical output.

Local run:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
