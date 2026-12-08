# Calibration — Backtest #1 (last 10 OBEYOS reels)

Predictions committed blind in `3c5ce41` (2026-12-08 19:27 UTC) before metrics were pulled. Reel 7 excluded (7 views total: it was barely distributed, so it can't be scored).

| # | Reel | Score /90 | Pred rank → Actual rank | Views | Skip % pred → actual | Watch % pred → actual | Sends/1k pred → actual | Saves/1k pred → actual | Comments/1k pred → actual |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 70% recovery (UI, no VO) | 30 | 5 → 9 | 223 | 55–70 → **82.2** ❌ | 35–50 → **13.8** ❌ | 0.5–2 → **5.6** ❌ | 1–4 → **0.0** ❌ | 1–4 → **5.6** ❌ |
| 2 | Sleep report | 42 | 4 → 4 | 440 | 40–55 → **73.6** ❌ | 25–40 → **12.0** ❌ | 1–4 → **6.9** ❌ | 2–6 → **0.0** ❌ | 1–5 → **6.9** ❌ |
| 3 | S-tier shoulders (repost) | 65 | 2 → 2 | 1273 | 25–40 → **51.4** ❌ | 30–45 → **24.1** ❌ | 3–8 → **1.7** ❌ | 8–20 → **6.0** ❌ | 2–6 → **0.0** ❌ |
| 4 | Dumbbell brand spot | 24 | 8 → 7 | 264 | 50–65 → **82.7** ❌ | 45–65 → **21.2** ❌ | 0–1 → **10.1** ❌ | 0–2 → **0.0** ✅ | 0–3 → **10.1** ❌ |
| 5 | S-tier shoulders (original) | 65 | 1 → 1 | 1475 | 25–40 → **60.8** ❌ | 30–45 → **20.7** ❌ | 3–8 → **3.1** ✅ | 8–20 → **8.6** ✅ | 2–6 → **0.0** ❌ |
| 6 | Deadlift tier (skit) | 56 | 3 → 5 | 386 | 30–45 → **68.0** ❌ | 30–45 → **20.2** ❌ | 2–6 → **7.0** ❌ | 4–12 → **0.0** ❌ | 2–6 → **10.5** ❌ |
| 7 | How to get in | 30 | excluded | 7 | — | — | — | — | — |
| 8 | 83 requests | 31 | 6 → 8 | 263 | 45–60 → **85.4** ❌ | 25–40 → **8.9** ❌ | 0–1.5 → **9.9** ❌ | 1–3 → **5.0** ❌ | 1–5 → **19.8** ❌ |
| 9 | AI vs founder skit | 29 | 7 → 3 | 654 | 50–65 → **62.6** ✅ | 20–35 → **19.8** ❌ | 0–2 → **10.0** ❌ | 0–2 → **0.0** ✅ | 1–5 → **15.0** ❌ |
| 10 | Build 50 launch | 25 | 9 → 6 | 341 | 50–65 → **65.6** ❌ | 15–30 → **15.5** ✅ | 0–1 → **8.7** ❌ | 0–2 → **4.4** ❌ | 1–4 → **43.7** ❌ |

**Range hit rate (n=9):** skip 1/9, watch 1/9, sends 1/9, saves 3/9, likes 3/9, comments 0/9

**Rank correlations (Spearman, n=9):** predicted views rank vs actual = 0.58 · Hook score vs skip rate = -0.58 (should be negative) · total score vs views = 0.62 · Hook vs watch % = 0.32 · Share score vs sends/1k = -0.48 · Comment score vs comments/1k = -0.3


## What backtest #1 taught us (n=9, OBEYOS account; hunches until n≥20)
1. **Ranking works, absolute levels don't.** Top 2 predicted correctly (S-tier shoulders original + repost); rank correlation 0.58; hook score vs skip rate −0.58 (right direction). But every absolute range was too optimistic: this account's baseline is much harsher than generic creator benchmarks.
2. **Account baselines (OBEYOS, Oct–Nov 2026):** views median 386 (range 223–1475) · skip rate median 68% (51–85%) · avg watch 3–12s = 9–24% of length (median ~20%) · saves 0 on everything except the educational tier list.
3. **Format beats production:** the educational tier list (S-tier shoulders) got ~3–4× the median views, lowest skip (51–61%), longest watch (10–12s) and the only real saves. Product/build-in-public reels hit a ceiling around 200–400 views (followers only).
4. **Repost test:** same video posted twice: 1475 vs 1273 views (−14%). So the content, not the posting slot, drives most of the result; ~15% is noise.
5. **I underrated the AI-vs-founder skit** (predicted rank 7, actual 3; 654 views, 9.6s avg watch). A character/story can carry a weak hook. Raise the weight of story/novelty.
6. **Sends and comments per 1k are noise on small reach.** 2 shares on 200 reach = 10/1k. Comments are mostly "INVITE" keyword replies from followers, not content signal. Use absolute counts; treat <5 as noise. The share/comment scores showed no real relationship yet.
