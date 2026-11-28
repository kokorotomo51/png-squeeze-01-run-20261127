# png-squeeze

A lossless PNG minimiser for 1280x720 RGBA screenshots, written for the
[make.fun png-squeeze bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).

[![badge](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/kokorotomo51/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/kokorotomo51/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

## How it works

`main.ts` (Node 22, standard library only) reads each screenshot under
`/input/<id>/image.png` and writes the smallest lossless PNG it can to
`/output/<id>/image.png`, inside one 60-second budget for the whole set of 8:

1. **Decode** the stored RGBA PNG (bit depth 8, all colour types).
2. **Census**: whether every pixel is opaque, whether every pixel is grey,
   and the distinct colours when there are at most 256.
3. **Candidate forms**: palette ordered by count, palette ordered by
   luminance, grey / RGB / RGBA, with a tRNS transparency key when the image
   has exactly one fully-transparent value and no opaque pixel shares it.
4. **Filter candidates** per form: four fixed filters, per-row minimum-sum,
   per-row fewest-pairs, and per-row brute force weighed by a real deflate
   of each row against the bytes before it.
5. **Two-stage deflate**: every candidate screened at zlib level 6, the best
   two re-run at level 9 with the default and filtered strategies; the
   smallest stream wins.

The program is a pure function of its input bytes: no clock, environment
or outside file is read, so two runs write identical bytes.
