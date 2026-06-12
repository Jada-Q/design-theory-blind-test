# Design Theory Blind Test — full experiment archive

> Can "good design" be measured? One evening, 60 blind AI-jury evaluations, a page iterated from **6.5/10 to 8.0/10** — with preregistered predictions, single-variable A/B pairs, and every verdict on file.

**Write-up (中文):** [把设计品味变成可测的科学](https://github.com/Jada-Q/AIlearn/blob/main/docs/18-design-theory-blind-test.md)

## What happened

1. **Synthesis** — 3 parallel agents read 54 website "design DNA cards" (from my private design library) and induced 5 laws of web design, every claim backed by in-corpus frequency counts.
2. **Preregistered A/B blind test** — 3 highest-stakes claims, one variable per pair, honest non-strawman violating versions, judges given zero theory. Result: **30/30 votes** for the rule-following versions. Preregistration in [`PREREGISTRATION.md`](PREREGISTRATION.md), blind mapping in [`ANSWER-KEY.md`](ANSWER-KEY.md).
3. **Final exam** — build a landing page for a fictional product using only the theory, then iterate through 20 rounds of 3-persona blind jury scoring (design director / picky Mac user / editorial art director, fresh agent instances every round).

```
6.5 → 7.0 → 7.0 → 7.17 → 7.67 → 7.83 → 7.83 → 8.0 → 7.83 → 8.0
→ 7.67 → 7.5 → 7.33 → 7.83 → 7.33 → 7.67 → 7.83 → 7.67 → 7.5 → 8.0 (unanimous, done)
```

## Key findings

- **Theory gets you to 6.5** (structure: site species, asset audit, type route, scarcity budget). **Craft gets you to 7.5** (curly quotes, baselines, mono "receipt" layer, motion proof). **Original systems get you to 8** (semantic punctuation, true-coordinate timeline, live dot-matrix wordmark).
- **Real assets ≠ automatically better.** Swapping vivid procedural tiles for real-but-dark production stills *dropped* the score. Judge quote: *"Real stills is a constraint you chose, but art direction of which still is still your job."*
- **Honesty converts.** Labeling the one static image "tonight's still" raised trust; two on-page clocks disagreeing by 46 minutes was called *"fatal to its own conceit."*
- **Scores hit a noise wall.** When critiques start contradicting each other across rounds, further iteration optimizes randomness — stop or change dimension.

## Files

| Path | What |
|---|---|
| `RESULTS.md` | Full campaign log: every round's scores, verdicts, and decisions |
| `PREREGISTRATION.md` / `ANSWER-KEY.md` | Pre-test predictions and blind mapping |
| `pair1-accent.html` / `pair2-typescale.html` / `pair3-rhythm.html` | A/B test pages (`?v=a` / `?v=b` toggles the variable) |
| `final-exam-v3.html` | The final 8.0 page (v22) — all canvases are live; open locally |
| `final-exam.html` | The original 6.5 first attempt, kept for comparison |
| `shots/` | 49 screenshots: every version, every A/B variant, blind-test frames |
| `assets/` | Production stills of the six real ambient pieces used in mid-experiment rounds |

## Method notes

- Judges are zero-context agent instances; they verify motion themselves by pixel-diffing two frames captured seconds apart.
- The fictional product ("AMBIENT — six windows that breathe") wraps six real generative wallpaper pieces I shipped earlier; all numbers shown on the page came from live data at capture time.
- Built and judged entirely with Claude Code. No humans were harmed in the scoring of this page.

## License

MIT
