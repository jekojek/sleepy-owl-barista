# Sleepy Owl Barista — 1 half-shut eye, 1 ruffled tuft, 1 crooked latte heart, 1024x1024

[![make.fun · u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)
[![rank](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/jekojek/sleepy-owl-barista/rank.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)
[![reward](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/jekojek/sleepy-owl-barista/reward.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)

A tiny owl barista on the morning shift, one eye half-shut and head
feathers ruffled, pours steamed milk with total concentration — and lands
a proudly crooked heart in the latte foam, tilted like it is falling
asleep too.

![Sleepy Owl Barista entry image](entry.png)

Bounty: https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db
Referral: https://make.fun/?ref=xesesfrd

## Run it

Node 22, standard library only, no network, no arguments. `main.ts` validates
the committed `entry.png` against the gate and copies it byte-for-byte to
`/output/entry.png`:

```sh
node main.ts
# local check without touching /output:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts && ls -l out/entry.png
```

## Brief checklist (all present in the picture)

1. Tiny owl barista, centre frame, standing on the cafe counter.
2. Cozy morning cafe apron with pocket and heart stitching.
3. One eye half-shut, the other barely open — unmistakably sleepy.
4. Head feathers ruffled and sticking up like bed-head.
5. Carefully pouring steamed milk from a steel pitcher, thin white stream.
6. Big ceramic mug in the foreground so the foam art reads clearly.
7. Crooked, tilted latte heart — the comedic payoff, off-centre in the cup.
8. The owl squints at its heart with sleepy pride.
9. Morning window light, espresso machine and cups behind.
10. Coffee beans, scoop and croissant dressing the counter.
11. Family-friendly, no text, no watermark.
12. Square 1024x1024; face, pour and crooked heart read at a glance.

## Validation

- Method: gate check in `main.ts` (PNG signature, IHDR 1024x1024, full
  chunk walk ending exactly at IEND, size at most 1,048,576 bytes), then a
  byte-for-byte copy; run twice locally and compared with `cmp`.
- Comparator: the published gate — whole PNG/JPEG, 1024x1024, at most
  1 MiB; a picture drifting off the sleepy owl and crooked heart loses.
- Result: two local runs produced identical bytes; entry.png is
  1024x1024 and under the 1 MiB cap.
- Alternatives considered and dropped: a wide cafe scene with customers
  (dilutes the frozen moment) and a top-down cup-only shot (loses the
  owl's sleepy expression, the charm carrier).
- Limitation: pairwise judging is subjective; the picture optimises the
  published order — character charm, crooked-heart payoff, visual
  clarity — but no local test can measure judge taste.
- Reproduce: `MAKEFUN_OUTPUT_DIR=out node main.ts` twice into two folders
  and `cmp` the two `entry.png` files; they must be byte-identical.
