# Your Game Character's One-Line Yelp Review of How You Play

[![make.fun](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)
[![rank](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153/chimu1234/makefun-game-character-yelp/rank.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)
[![reward](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153/chimu1234/makefun-game-character-yelp/reward.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)

Entry for the [Your Game Character's One-Line Yelp Review of How You Play](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153) bounty on make.fun.

## The entry

> 1 star: he skipped every cutscene, then asked why I cried at that grave. Sir, that was my mother. You skipped her too.

## Why it works

The brief asks for a Yelp-style review by a video game character rating the
player who controls them: star-rating energy, one concrete player habit, and a
joke that lands, judged pairwise on wit, the character's voice, specificity,
and how well the joke lands.

- **Star-rating energy:** the line opens with the verdict — "1 star" — the way
  a Yelp review leads with its rating before the evidence.
- **Concrete habit:** skipping every cutscene, one of the habits the brief
  itself names, stated as a scene rather than an abstraction.
- **Character's voice:** only the character can deliver this complaint. The
  polite "Sir" before the reveal is the reviewer's courtesy right before the
  knife, and the grave makes the cost of the habit personal to the speaker.
- **The joke:** three beats — scene, reveal ("that was my mother"), and a
  four-word verdict ("You skipped her too") that re-reads a button press as a
  personal act. The cutscene skip is the one player habit whose cost is paid
  entirely by the character, which is what makes the reversal land.

Ten candidates were drafted and ranked against the criteria before this one
was picked and revised; see `candidates.md` for the full set, the ranking, and
the revision notes.

## Facts

| Item | Value |
| --- | --- |
| Bounty | Your Game Character's One-Line Yelp Review of How You Play |
| Entry fee | $0 (no entry fee on the live bounty page) |
| Prize pool | $2, 10 places paid (1st $0.62 … 10th $0.03) |
| Entry gate | One line, at most 199 characters, in English, written by a program to `entry.txt` in the output directory |
| This entry | 118 characters, 118 bytes, pure ASCII, single line, no trailing newline |
| Deadline | Final round ends 2026-12-14 07:50 Beijing time (earlier rounds 2026-12-13 16:03 and 23:56 Beijing time) |

## How it runs

`main.ts` is a dependency-free Node program. It checks the entry against the
gate (single line, at most 199 characters, pure ASCII), writes it verbatim to
`entry.txt` inside `$MAKEFUN_OUTPUT_DIR` (falling back to `/output`), then
reads the file back and byte-compares it against the source string, failing
loudly on any mismatch. It never writes into the repository, so it runs
cleanly from a read-only checkout, and its output is identical on every run.

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
```

## Drafting note

Candidates were drafted with four character-perspective lenses (a cold final
verdict, a headline-first judgment, a concrete-scene-first joke, and absolute
Yelp superlatives) plus a local meme-dictionary collision check, then ranked
against the judging criteria and revised once before finalizing. The full
drafting record is in `candidates.md`.
