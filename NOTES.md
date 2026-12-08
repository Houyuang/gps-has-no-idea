# NOTES — The GPS Has No Idea Where You Are

Pool: `u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52`
Closes: 2026-12-08T11:20:00Z. OpensAt 2026-12-07T11:19:19Z confirmed ≤ build time
(2026-12-08T03:02:25Z). Prize (verified from req JSON): total $2.00 USDC;
1st $1.00, 2nd $0.60, 3rd $0.40.

Entry (verbatim, 118 chars / 118 bytes / 22 words):

> I rerouted you 38 miles off Route 9 to save 4 minutes of traffic, and honestly, this cornfield is the destination now.

## 1. Judge brief — the 5 criteria, quoted VERBATIM in weight order

> 1. The joke is a line a GPS would say when you are lost, spoken by the device itself rather than a person reading a map, and it stays on that subject; an entry about getting lost with no GPS line in it loses to any joke that is a line a GPS says when you are lost.
> 2. The line sounds like something a navigation unit would actually say out loud, in its calm helpful register, and works as one spoken line rather than a dialogue, a list or a paragraph.
> 3. The laugh comes from the situation of being lost and from the machine's cheerful confidence, not from a generic technology or map joke that would work for any product.
> 4. The punchline lands on a first reading without the setup being explained, and it gets better rather than worse once the reader sees it coming.
> 5. The idea is fresh: it is not one of the well-worn GPS gags about recalculating that most readers have already heard.

Gate (verbatim): "A sealed scorer checks that /output/entry.txt is UTF-8 text of
1 to 200 characters, not only white space, and gives the entry a Valid column of
1 or 0."

## 2. Criterion-by-criterion check record

- **Criterion 1 — GPS line when lost, device speaking, on subject: PASS.**
  The line is spoken by the GPS ("I rerouted you…") to a lost driver, and never
  leaves that subject. No person reading a map appears.
- **Criterion 2 — Sounds like a navigation unit out loud, calm helpful register,
  one spoken line: PASS.** "I rerouted you … to save 4 minutes of traffic, and
  honestly, this cornfield is the destination now." One sentence, one spoken line,
  no dialogue, no list, no paragraph. The "honestly" keeps the calm helpful tone
  even as the content goes wrong.
- **Criterion 3 — Laugh from being lost + machine's cheerful confidence, not a
  generic tech/map joke: PASS.** The joke only works for a GPS: a reroute that
  trades 4 minutes of traffic for 38 lost miles, delivered with total confidence.
  It would not work for any other product.
- **Criterion 4 — Punchline lands on first reading, gets better on re-read:
  PASS.** The reversal ("this cornfield is the destination now") needs no
  explanation; on re-read the trade — 38 miles for 4 minutes — gets funnier,
  because the GPS is proud of it.
- **Criterion 5 — Fresh, not the recalculating gag: PASS.** The word
  "recalculating" never appears, and the idea (redefining the wrong place as the
  destination) is not the worn reroute loop. The GPS does not loop or apologise;
  it declares victory.

## 3. §8 checklist (WINNER-TRAITS-20261208.md §8), answered yes/no

Mechanical:
1. entry.txt written by main.ts AND stdout byte-identical; char count inside the
   gate cap; verified by server-style re-run ×2 in a clean directory — **YES**
   (see §4; 118 chars, gate 1–200).
2. Builder ≥6 text turns; full 40-char commit hash; `git remote -v` verified
   before push — **YES for turns (this session used 9 text turns; see final
   report); commit hash / remote verification is the submitter's step, not
   done in this build session (no kit bundle/check, no repo, no submit per task).**

Read the brief:
3. Brief quoted into the production brief, criteria in order; entry checked
   against each criterion in order, check written down criterion by criterion —
   **YES** (§1 + §2 above).
4. Criterion 1 first: entry unmistakably on the brief's subject — **YES**
   (GPS speaking to a lost driver).

One-liners / jokes:
5. ONE idea only; no list of 3 items, no second idea, no "and also" — **YES**
   (one idea: the reroute that strands you; the cornfield is its payoff, not
   a second idea).
6. Punch in the last 3–6 words; nothing after it explains the joke — **YES**
   (punch = last 6 words, "this cornfield is the destination now"; nothing follows).
7. ≥2 exact numbers or proper nouns — **YES** (38 miles, Route 9, 4 minutes = 3).
8. First-person voice of the named speaker — **YES** ("I rerouted you…").
9. Length: one-liners 80–160 bytes; never exceed a brief word cap by even 1 word —
   **YES** (118 bytes; the brief sets no word cap).
10. Ending REVERSES the setup's expectation — **YES** (setup: helpful reroute to
    save time; ending: the wrong place is declared the destination).
11. No stock shapes — **YES** (no "recalculating", no airplane-mode-style pun,
    no pitch list, no feeling-words).

Forecasts (12), Recipes (13), Images (14), News-image (15): **N/A — not
applicable to a one-line joke pool.** No headline number, recipe, image or
news front page is required; marking these N/A rather than forcing them.

**Result: no NO on any applicable item. Entry is shippable per §8.**

## 4. Clean-directory real-run records (server-style, ×2)

Method: `main.ts` copied alone into a fresh directory (`/tmp/gps-clean1`,
`/tmp/gps-clean2`); run as `MAKEFUN_OUTPUT_DIR=<clean>/out node main.ts`,
stdout captured to `stdout.txt`. Node v24.22.1. Ran 2026-12-08 ~03:10 UTC.

### Run 1 — /tmp/gps-clean1

- Exit code: **0**
- stdout: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- output file `/tmp/gps-clean1/out/entry.txt`: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- deliverable `entry.txt`: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- `cmp` stdout vs output file: **identical**; stdout vs deliverable entry.txt: **identical**

### Run 2 — /tmp/gps-clean2

- Exit code: **0**
- stdout: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- output file `/tmp/gps-clean2/out/entry.txt`: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- deliverable `entry.txt`: 118 bytes, md5 `17f1aadc31eb6780bf3c1bf0ff9082f1`
- `cmp` stdout vs output file: **identical**; run-1 stdout vs run-2 stdout: **identical (deterministic)**

## 5. Exact spec measurements

- Characters: 118 (gate: 1–200) — `printf '%s' "$ENTRY" | wc -m` = 118
- Bytes (UTF-8): 118 — `wc -c` = 118 (pure ASCII, so chars == bytes)
- Words: 22 — `wc -w` = 22
- Lines: 1 (single spoken line; no trailing newline in entry.txt or stdout)
- Numbers / proper nouns: 3 — "38 miles", "Route 9", "4 minutes"
- Punch position: last 6 words — "this cornfield is the destination now"
- Banned word check: "recalculating" absent; "recalculat*" absent

## 6. Sparring — 2 strongest plausible opponent drafts + head-to-head verdict

**Opponent A (generic tech/map joke):**
> I have lost the signal 6 times in 12 miles, but do not worry — the map and I are both guessing now.

**Opponent B (worn recalculating gag):**
> Recalculating — I have tried 9 routes in 14 minutes, and honestly, even I am lost now.

**Head-to-head verdict — MAIN WINS against both, criterion by criterion:**

vs Opponent A:
- C1: tie-ish — both are GPS lines when lost. A is a GPS line too.
- C2: main wins — A breaks the calm helpful register ("the map and I are both
  guessing now" is a shrug, not a navigation instruction); main stays in the
  device's helpful voice throughout.
- C3 (decisive): main wins clearly — A's laugh is a generic tech joke (lost
  signal, guessing) that would work for any gadget; main's laugh comes only
  from being lost plus the machine's cheerful confidence.
- C4: main wins — A's punch ("both guessing now") is a flat admission, not a
  reversal; main's reversal lands and improves on re-read.
- C5: main wins — A's "lost signal" is a stock GPS complaint; main's
  destination-redefinition is fresh.
- **Verdict vs A: main, margin 3.**

vs Opponent B:
- C1: main wins — B is a GPS line, but it is about the device's own failure
  ("even I am lost now"), not a line a GPS says *to* a lost driver as guidance.
- C2: main wins — B opens with "Recalculating —", a status bark, not a spoken
  guidance line; main is one flowing spoken line.
- C3: main wins — B's laugh is the device giving up; main's is the device
  staying cheerfully confident while lost, which is what C3 asks for.
- C4: main wins — B's punch is an admission, not a reversal.
- C5 (decisive, overwhelming): B IS the banned shape — the well-worn
  recalculating gag, named verbatim in the brief. Main avoids it entirely.
- **Verdict vs B: main, margin 4.**

**Overall sparring verdict: the main entry beats both strongest plausible
opponents. The sharpest risk is Opponent A on C1 (both are GPS lines), but the
main entry pulls ahead from C2 onward and wins decisively on C3/C5.**
