---
name: reel-scorer
description: "Blind pre-post scorer for Raheem's Instagram reels (personal page + OBEYOS). Use on a FINAL edited reel (video file, or transcript + frames + on-screen text) BEFORE posting, or on past reels without looking at their metrics (backtest). Predicts Instagram metrics (skip rate, avg watch %, sends/saves/likes per 1k reach, non-follower %), saves the prediction, then compares with real Insights at 48h and 7d to calibrate. Never edits the reel."
---

# Reel Scorer (blind prediction → calibration)

Purpose: learn how Instagram distributes OUR reels by predicting numbers before we see them, then measuring the error. The score never changes the reel. It only calibrates our judgment.

## Hard rules
1. **Blind.** Never look at a reel's metrics (views, likes, saves, shares, insights) before its prediction is saved and committed. If metrics were already seen, mark the entry `contaminated: true` and exclude it from calibration.
2. **Score the final cut**, not the script: first frame, cuts, on-screen text, audio, pacing all matter.
3. **Strict and independent.** Run in a context that did not write the script when possible. Don't be generous to our own content.
4. **Predict numbers, not vibes.** Every rubric score must map to predicted metrics with a range.
5. **Save before posting.** Write `content/scoring/predictions.jsonl` (one JSON per reel) and commit it. The commit time proves the prediction was blind.

## Inputs to collect (non-negotiable)
- **The actual video file, watched**: view the frames at 0.0s, 0.5s, 1s, 2s, 3s and one per cut yourself. No frames viewed = no score (mark `insufficient_input`). Backtest #2 proved that scoring from captions/transcripts alone predicts nothing on the personal page.
- A proper transcript (Whisper small or better for Egyptian Arabic; tiny/base output is unusable).
- Video → duration, cut timestamps (scene change > 0.3), frames at 1 fps, on-screen text per second (OCR), transcript with timestamps (whisper).
- First 3 seconds described precisely: what is on screen at 0.0s, first spoken words, first on-screen text, motion or not.
- Caption first line, CTA type (comment keyword, question, none), hashtags, page (personal / OBEYOS), language, posting time.

## Rubric (each 1–10, with the one-line reason)
| # | Dimension | What it measures | Main metric it drives |
|---|---|---|---|
| H | Hook (0–3s) | Visual + spoken + on-screen hook land together; belief → flip → open loop; no logo/intro | skip rate |
| C | Clarity | A stranger understands what this is about by 3s, no insider context needed | skip rate, non-follower % |
| R | Retention structure | Re-hook every ~8–10s, visual change every 3–5s, no flat stretch >10s, payoff before CTA | avg watch % |
| V | Value density | New useful info per 10s, simple language | avg watch %, saves |
| S | Share trigger | Clear "send this to X" person/reason; myth flip, identity, debate | sends/1k |
| K | Save trigger | Keepable rule/checklist/number on screen | saves/1k |
| M | Comment trigger | Real binary/short question or debatable-but-true line | comments/1k |
| P | Product weight | 10 = no ad feel; low if it reads as an ad or the product is the hook | skip rate, sends |
| A | Audio/production | Voice clarity, captions burned in, sound-off readable, pacing of speech | avg watch % |

## Predictions (always ranges)
- skip_rate_pct (first 3s swipe %)
- avg_watch_pct (average watch time ÷ duration)
- sends_per_1k_reach, saves_per_1k_reach, likes_per_1k_reach, comments_per_1k_reach
- non_follower_reach_pct
- views_multiple: predicted views ÷ account median (e.g. 0.6×, 1×, 3×) and views_rank within the batch (unknown until calibrated; start from the rubric)

**Calibrated baselines — OBEYOS account (backtest #1, n=9, Dec 2026):** views median ~390 · skip rate median ~68% (best 51%) · avg watch ~20% of length (best ~24%, i.e. 10–12s on a 50s reel) · saves ≈0 except educational formats. Predict relative to these, not generic benchmarks. Educational tier-list format ≈3–4× median views; product/build-in-public reels ≈0.6–1× median. Story/character skits can beat a weak hook. For reach under ~500, judge sends/comments as absolute counts (<5 = noise); "comment INVITE" inflates comments. **Personal page (raheem_bedair, backtest #2, n=10, Dec 2026):** views median ~1,860 (p25 ~930, p75 ~2,770) · skip median ~54% · winners: skip 24–36%, avg watch 18–29s; flops: skip 67–70%, 7–8s. Under-the-radar supplement explainers and personal/entertainment reels outperformed gym-exercise tips (0.2–0.3× median). Predicting from text alone failed (rank ρ≈0); predict mainly from the first 3s as seen on video.

Starting heuristics (generic; overridden by the baselines above):
- H ≤4 → skip rate high; H ≥8 → skip rate low for the account.
- Avg watch % falls with length: hold the bar higher for reels >45s.
- S ≥8 is the main path to high non-follower reach.

## Output format (one block per reel)
```
REEL <n> | <permalink> | <duration>s | <page>
First 3s: <exact description>
Scores: H x C x R x V x S x K x M x P x A x → total /90
Predicted: skip a–b% | watch a–b% | sends a–b/1k | saves a–b/1k | likes a–b/1k | comments a–b/1k | non-followers a–b% | tier low/mid/high
Biggest risk: <one line, with timestamp>
Biggest strength: <one line>
```
Then append the JSON line to `content/scoring/predictions.jsonl`.

## Calibration (after real numbers arrive)
1. Pull Insights at 48h and 7d: views, reach, likes, comments, saved, shares, ig_reels_avg_watch_time, reels_skip_rate (if available), follows. Compute per-1k-reach rates and watch % = avg_watch_time ÷ duration.
2. Write `content/scoring/actuals.jsonl` and a table in `content/scoring/calibration.md`: predicted range vs actual, hit/miss, error.
3. Every 5 reels: which rubric dimensions actually correlated with the metric they claim to drive? Adjust heuristics and weights here, and push learnings into the content-writer-advisor skill (hooks, structure, length). Record each change with the evidence (n, which reels).
4. Never tune on a sample under 5. Say when a pattern is a hunch vs supported.
