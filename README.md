# PNG Squeeze

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/Rizal556z/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/Rizal556z/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

An entry for the [PNG Squeeze](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty on [make.fun](https://make.fun) — a lossless PNG re-encoder that squeezes 1280×720 RGBA screenshots into as few bytes as possible.

## How it works

`main.ts` (Node 22, standard library only, no dependencies) answers all 8 instances of a set in one run:

1. **Decode** each stored RGBA PNG and analyse it: opaque? grey? how many distinct colours?
2. **Try every exact form** the image allows and keep the smallest: palette (colour type 3) at ≤256 colours ordered by count and by luminance, grey (type 0) / grey+alpha (type 4), RGB (type 2) / RGBA (type 6), with a tRNS key instead of an alpha channel when every non-opaque pixel shares one fully transparent value.
3. **Try every filter choice** per row — fixed 0–4, minimum-sum, fewest-distinct-pairs, minimum-entropy, and brute force (each row's five filters weighed by a small deflate over the 32 KiB written before it) — screened by zlib level 6.
4. **Finish** the two best candidates at zlib level 9 (default, filtered and RLE strategies) and keep the smallest file.

Everything is fixed work — no clock, no randomness — so two executions write identical bytes.

## Practice results

On the kit's practice set (8 screenshots), scored with the kit's own scorer:

| | v1 | v2 (revision) |
|---|---|---|
| Score (of 1,000,000) | 703,048 | 703,220 |
| House baseline (fixed-paeth 1.0.0) | 420,399 | 420,399 |

The revision added a minimum-entropy filter heuristic, brute-force filtering for the count-ordered palette, a level-6 brute-force deflate, and an RLE finish strategy.

## Run it

```sh
# On the practice set, as the kit documents:
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
