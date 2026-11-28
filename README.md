# PNG Slimmer

[![make.fun bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sukamtiindrawati-dot/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sukamtiindrawati-dot/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG re-encoder for 1280×720 RGBA screenshots, written for the
[make.fun bounty png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127):
one program answers all 8 instances in a single run, writing
`/output/<id>/image.png` for each — every pixel, including a fully
transparent pixel's colour, decodes back exactly, in as few bytes as possible.

## How it works

`main.ts` (Node 22, standard library only, no network) does three things:

1. **Shrinks the colour form.** A flat screenshot with at most 256 distinct
   colours becomes a palette PNG (one byte per pixel, transparent entries
   first, most frequent colours first); a grey capture becomes grey or
   grey+alpha; a capture whose only non-opaque pixels share one fully
   transparent colour drops the alpha channel and keys it with `tRNS`.
   Everything else stays RGB or RGBA.
2. **Picks filters row by row.** Each row is tried under None, Sub, Up,
   Average and Paeth, and the winner is chosen by signed-sum and by
   distinct-neighbour-pair count. Fixed unfiltered and fixed Paeth rows are
   also screened — on photo-like rows any filter adds entropy, so the raw
   samples compress better.
3. **Deflates the winner twice.** Candidates are screened with zlib level 6;
   the winning filtered data is re-deflated at level 9 (default and filtered
   strategies) and the smaller stream is kept.

Only the chunks `IHDR` / `PLTE` / `tRNS` / `IDAT` / `IEND` are written, bit
depth 8, never interlaced. The work per image is fixed — no clock, no
randomness — so two runs write identical bytes.

## Practice-set result

On the kit's practice set the entry writes **554,472 bytes in total**
(baseline fixed-paeth 1.0.0: 708,151; scale compressor: 578,079) and scores
**699,897 / 1,000,000** against the baseline's 420,399 — all 8 instances
answered exactly, verified with the kit's own scorer.

| instance | theme | bytes | points (×1,000) |
|----------|-------|------:|----------------:|
| i001 | flat  | 12,496 | 718,370 |
| i002 | rich  | 52,273 | 700,442 |
| i003 | alpha | 108,320 | 664,022 |
| i004 | grey  | 110,259 | 668,245 |
| i005 | flat  | 16,552 | 742,251 |
| i006 | rich  | 178,840 | 689,890 |
| i007 | alpha | 60,890 | 701,871 |
| i008 | grey  | 24,900 | 714,083 |

## Run it

```sh
node main.ts
# reads /input/<id>/image.png, writes /output/<id>/image.png
# MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR override the directories
```

## License

MIT — see [LICENSE](LICENSE).
