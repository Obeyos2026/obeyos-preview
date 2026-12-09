# Calibration — Backtest #2 (last 10 personal-page reels, raheem_bedair)

Predictions committed blind in `0972194` (2026-12-08 20:41 UTC) before metrics were pulled. Reels posted 3–6 Dec (2+ days old when pulled). Account median views (50 reels since 24 Nov, excluding last 2 days) = **1,857**.

| # | Reel | Score /90 | Pred rank → Actual | Views (× median) | Skip % pred → actual | Watch % pred → actual | Avg watch | Sends/1k | Saves/1k |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Psyllium husk myth-bust | 53 | 4 → 5 | 3,228 (1.74×) | 50–65 → **43.6** ❌ | 15–25 → **17.7** ✅ | 12.5s | 4.7 | 12.2 |
| 2 | Meme skit: stop posting lifting on IG stories | 55 | 2 → 9 | 415 (0.22×) | 40–55 → **42.8** ✅ | 45–70 → **46.8** ✅ | 8.5s | 3.4 | 3.4 |
| 3 | 3 leg-day moves + OBEYOS CTA | 44 | 8 → 10 | 372 (0.2×) | 55–70 → **70.3** ❌ | 18–28 → **14.3** ❌ | 6.7s | 3.2 | 9.6 |
| 4 | L-theanine explainer (talking head) | 49 | 7 → 1 | 62,668 (33.75×) | 55–70 → **36.1** ❌ | 15–25 → **33.9** ❌ | 17.8s | 23.2 | 38.6 |
| 5 | Song/personal reel replying to a comment | 36 | 9 → 2 | 40,846 (22.0×) | 55–75 → **24.3** ❌ | 10–20 → **40.3** ❌ | 28.9s | 8.2 | 7.0 |
| 6 | Protein sources tier list (Q&A) | 63 | 3 → 4 | 3,525 (1.9×) | 45–60 → **43.2** ❌ | 15–25 → **36.2** ❌ | 25.4s | 7.5 | 6.3 |
| 7 | S-tier biceps exercises | 52 | 5 → 8 | 505 (0.27×) | 50–65 → **67.6** ❌ | 18–28 → **13.9** ❌ | 8.0s | 0.0 | 4.3 |
| 8 | Personal fun video, music only | 31 | 10 → 6 | 2,373 (1.28×) | 55–75 → **47.8** ❌ | 8–18 → **25.5** ❌ | 21.8s | 4.5 | 1.0 |
| 9 | Food order (fiber/protein first) myth-check | 51 | 6 → 7 | 1,507 (0.81×) | 50–65 → **56.0** ✅ | 20–30 → **21.1** ✅ | 9.6s | 0.8 | 3.2 |
| 10 | Creatine & kidney stones debunk (news hook) | 64 | 1 → 3 | 3,687 (1.99×) | 45–60 → **47.3** ✅ | 18–30 → **18.1** ✅ | 14.6s | 5.8 | 4.0 |

**Range hit rate (n=10):** skip 3/10 · watch 4/10 · sends 5/10 · saves 6/10 · views multiple 2/10

**Spearman (n=10):** predicted rank vs actual views = -0.03 · hook vs skip = -0.02 · total score vs views = 0.03 · share score vs sends rate = -0.02 · save score vs saves rate = 0.36 · (low skip) vs views = 0.7 · avg watch seconds vs views = 0.82


## What backtest #2 taught us (honest read)
1. **My pre-post judgment failed on this page** (rank correlation ≈ 0). The two biggest reels — L-theanine (62.7k views, 34× median, 2,092 saves, 1,259 shares) and the song/comment-reply reel (40.8k, 22×) — were ranked 7th and 9th.
2. **Instagram's own early signals do predict reach here:** low skip rate ↔ views (0.70), longer avg watch seconds ↔ views (0.82). The winners had skip 24–36% and avg watch 18–29s; the flops had skip 67–70% and 7–8s.
3. **Why I missed:** I scored from captions + a broken Arabic transcript (tiny Whisper) and no images. I could not see the first frame, face, energy, on-screen hook or music. On a personal, face-to-camera page those are exactly what decide skip rate. → **A scorer that can't watch the video can't score it.** Next runs must use the actual file with frames viewed and a proper transcript.
4. **Topic signal (hunch, n=10):** an under-the-radar supplement explained simply (L-theanine: "nobody talks about this", tea vs dose) massively beat well-known gym content (biceps/leg moves 0.2–0.3×). English exercise-tip reels underperform on this page.
5. **Personal/entertainment content is not "low value" for reach here:** the song reel and the music-only personal video beat median. The audience follows Raheem the person, not only the info.
6. **Baselines (personal page, 24 Nov–6 Dec, n=50):** views median 1,857 (p25 929, p75 2,774; max 495k) · skip median ~54%.
