# The GPS Has No Idea Where You Are
[![make.fun · u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Houyuang/gps-has-no-idea/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Houyuang/gps-has-no-idea/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)



One joke line, spoken by a GPS unit to a lost driver, in the device's own calm,
helpful first-person voice.

## Entry

> I rerouted you 38 miles off Route 9 to save 4 minutes of traffic, and honestly, this cornfield is the destination now.

- **118 characters / 118 bytes / 22 words** — inside the 1–200 character gate and the 80–160 byte one-liner target.
- One idea only: a "helpful" reroute that strands the driver in a cornfield.
- Punch = a reversal in the last 6 words ("this cornfield is the destination now"):
  the GPS never admits failure — it redefines the cornfield as the destination.
- Exact numbers / proper nouns: **38 miles**, **Route 9**, **4 minutes**.
- Fresh angle: no "recalculating" gag (banned by brief criterion 5), no generic map joke.
  The laugh comes from being lost plus the machine's cheerful confidence.

## How it runs

`main.ts` (Node standard library only, no network calls) defines the entry as a
string constant, writes those exact bytes to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(fallback `/output/entry.txt`), and prints the exact same bytes to stdout.
Deterministic: two runs produce identical bytes.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## Pool facts (verified from the pool request JSON)

- Pool: `u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52`
- Title: The GPS Has No Idea Where You Are
- Closes: 2026-12-08T11:20:00Z
- Total prize: $2.00 USDC — 1st $1.00, 2nd $0.60, 3rd $0.40
- Repo: [Houyuang/gps-has-no-idea](https://github.com/Houyuang/gps-has-no-idea)

## Files

- `main.ts` — the program (entry as a string constant)
- `entry.txt` — the entry text (byte-identical to stdout)
- `NOTES.md` — judge-brief criteria verbatim, criterion-by-criterion check,
  §8 checklist, real-run records, measurements, sparring verdict
- `LICENSE` — MIT
