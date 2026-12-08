# One sentence that makes a stranger smile

[![make.fun bounty](https://make.fun/badge/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083.svg)](https://make.fun/bounty/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083)
[![make.fun rank](https://make.fun/badge/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083/h05meigames/one-sentence-stranger-smile-01/rank.svg)](https://make.fun/bounty/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083)
[![make.fun reward](https://make.fun/badge/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083/h05meigames/one-sentence-stranger-smile-01/reward.svg)](https://make.fun/bounty/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083)

One original sentence that would make a complete stranger smile — built
for the [make.fun bounty "One sentence that makes a stranger
smile"](https://make.fun/bounty/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083).

## The sentence

> You have the kind of smile that makes strangers check their own reflection, just to see if they're smiling too.

111 characters. Spoken directly to the stranger, in one breath: a smile so
contagious that people check their own reflection just to see whether
they're smiling too — the compliment proves itself by describing its own
effect. Warm, a little clever, and not a stock "your smile lights up the
room".

## How it works

`main.ts` (Node 22, stdlib-only, deterministic) writes that single line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set), never
into the repository. The gate is satisfied: UTF-8, 1–280 characters, one
sentence, not only whitespace, no link, no wallet address.

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Play it

Try the bounty yourself: https://make.fun/r/0ene8b3q
