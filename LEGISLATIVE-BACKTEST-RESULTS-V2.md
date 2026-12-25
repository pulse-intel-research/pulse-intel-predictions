# Backtest results · plan v2 holdout · California 2025–26 floor votes

Run once under `LEGISLATIVE-BACKTEST-PLAN-v2.md` (registry `b2003d1`), from the code and export pinned in `LEGISLATIVE-BACKTEST-LOCK-V2.json` (registry `3bb67a9`). Every forecast for 2025–26 was made from a fit on the eight earlier sessions only; the calibration map and the tally σ were fitted on those sessions' own out-of-sample forecasts. The full output is `LEGISLATIVE-BACKTEST-RESULTS-V2.json`, SHA-256 `e371bcdb6cfb835037dd90fb54a17a886021cf105b06ff978755729ee2c5d642`.

## Pass or fail

| Target | Result | Rules (plan v2, section 4) |
|---|---|---|
| Passage | **FAIL** | bins_within_0.05: **not met**; ci_lower_gt_0: met; ece_le_0.03: met; skill_ge_0.05: met |
| Tally (not-Aye count) | **FAIL** | diff_ci_excludes_0: met; interval80_covers_75_85: **not met**; mae_reduction_ge_10pct: met |
| Member votes | **PASS** | ci_lower_gt_0: met; skill_ge_0.05: met |

What this allows the platform to show (plan v2, section 5): a member-by-member call: **yes**; a passage probability: **no**; a vote count: **no**. The display change for member calls is proposed and reviewed on its own (section 7, step 6). Nothing in the platform changes with this file.

In plain terms:
- **Member votes pass.** The model's log loss is 0.2748 against 0.3349 for the best baseline (majority-party sponsor), a skill of 0.179 (95% CI 0.169 to 0.190). It also passed in all five phase 1 test sessions (pooled skill 0.194). This is the second independent pass.
- **Passage fails on calibration only.** It beats the best baseline by a wide margin (Brier skill 0.487) and its ECE is 0.013, but 3 scored bins miss by more than 0.05 (0.1–0.2: forecast 0.166, observed 0.099, 0.2–0.3: forecast 0.263, observed 0.091, 0.8–0.9: forecast 0.857, observed 0.911). Section 2 said a second miss is published as it is and no other method is tried on this holdout.
- **The tally fails on its interval.** Its error is 34.7% lower than the best baseline's, but the 80% party-bloc interval covered 73.3% of roll calls, short of the 75–85% the rule requires (development runs on 2013–14 to 2023–24: 75.1% pooled, 69–79% by session).

## Passage (third reading, each house)

### Brier score, calibrated (lower is better)

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 4354 | 0.0437 | 0.0855 | 0.2207 | 0.0851 | B2 majority-party sponsor | yes | 0.487 (0.435 to 0.537) |

95% intervals (Brier): Model 0.0390 to 0.0485; B0 base rate 0.0777 to 0.0931; B1 party line 0.2055 to 0.2354; B2 majority-party sponsor 0.0774 to 0.0929.

### Log loss, calibrated (forecasts clipped to [0.01, 0.99])

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 4354 | 0.1723 | 0.3127 | 1.0243 | 0.3107 | B2 majority-party sponsor | yes | 0.445 (0.404 to 0.489) |

95% intervals (log loss): Model 0.1571 to 0.1877; B0 base rate 0.2916 to 0.3334; B1 party line 0.9543 to 1.0916; B2 majority-party sponsor 0.2895 to 0.3320.

### Reliability of the calibrated forecasts (bins of width 0.1)

ECE 0.0129 (rule: at most 0.03). Calibration map fitted on 2011, 2013, 2015, 2017, 2019, 2021, 2023 (2009–10 never, as section 2 says); 27 points.

| Forecast bin | n | Mean forecast | Observed | Gap | Scored (n ≥ 30) | Within 0.05 |
|---|---|---|---|---|---|---|
| 0.1–0.2 | 131 | 0.166 | 0.099 | -0.067 | yes | **no** |
| 0.2–0.3 | 55 | 0.263 | 0.091 | -0.172 | yes | **no** |
| 0.3–0.4 | 153 | 0.358 | 0.373 | +0.014 | yes | yes |
| 0.4–0.5 | 14 | 0.449 | 0.571 | +0.123 | no | — |
| 0.5–0.6 | 5 | 0.541 | 0.800 | +0.259 | no | — |
| 0.6–0.7 | 4 | 0.671 | 1.000 | +0.329 | no | — |
| 0.7–0.8 | 7 | 0.770 | 0.714 | -0.056 | no | — |
| 0.8–0.9 | 79 | 0.857 | 0.911 | +0.055 | yes | **no** |
| 0.9–1.0 | 3906 | 0.960 | 0.966 | +0.007 | yes | yes |

### Uncalibrated model, for comparison (not used in the pass rule)

Brier 0.0441, skill 0.482; ECE 0.0228. The calibration map cut ECE from 0.023 to 0.013 but did not bring every bin within 0.05.

| Forecast bin | n | Mean forecast | Observed | Gap | Scored (n ≥ 30) | Within 0.05 |
|---|---|---|---|---|---|---|
| 0.0–0.1 | 66 | 0.082 | 0.106 | +0.024 | yes | yes |
| 0.1–0.2 | 70 | 0.131 | 0.086 | -0.045 | yes | yes |
| 0.2–0.3 | 53 | 0.263 | 0.094 | -0.168 | yes | **no** |
| 0.3–0.4 | 68 | 0.340 | 0.206 | -0.134 | yes | **no** |
| 0.4–0.5 | 96 | 0.437 | 0.531 | +0.094 | yes | **no** |
| 0.5–0.6 | 10 | 0.546 | 0.800 | +0.254 | no | — |
| 0.6–0.7 | 34 | 0.670 | 0.882 | +0.212 | yes | **no** |
| 0.7–0.8 | 24 | 0.740 | 0.917 | +0.177 | no | — |
| 0.8–0.9 | 226 | 0.881 | 0.920 | +0.039 | yes | yes |
| 0.9–1.0 | 3707 | 0.957 | 0.969 | +0.012 | yes | yes |

### Sensitivity: excluding bills moved to the inactive file and never voted on (not part of the pass rule)

124 units excluded. Brier skill 0.602; ECE 0.0343.

## Tally: members not voting Aye on the deciding roll call

### Mean absolute error (lower is better)

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 3948 | 4.505 | 7.199 | 14.137 | 6.899 | B2 majority-party sponsor | yes | 0.347 (0.333 to 0.361) |

95% intervals (MAE): Model 4.382 to 4.637; B0 base rate 7.079 to 7.325; B1 party line 13.592 to 14.668; B2 majority-party sponsor 6.779 to 7.029.

### 80% interval coverage (rule: 75–85%)

| Interval | Roll calls | Coverage |
|---|---|---|
| Party-bloc (plan v2, used in the rule) | 3948 | **73.3%** |
| Poisson-binomial (phase 1's, reported beside) | 3948 | 41.6% |

σ per house and party, fitted on the earlier sessions: A DEM 1.099 (12211 roll calls); A REP 2.628 (12211 roll calls); A other 2.858 (4946 roll calls); S DEM 1.007 (12815 roll calls); S REP 2.812 (12815 roll calls); S other 0.000 (0 roll calls).

## Member votes (Aye against not Aye)

### Log loss

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 237843 | 0.2748 | 0.4039 | 1.2892 | 0.3349 | B2 majority-party sponsor | yes | 0.179 (0.169 to 0.190) |

95% intervals (log loss): Model 0.2688 to 0.2814; B0 base rate 0.3964 to 0.4119; B1 party line 1.2490 to 1.3271; B2 majority-party sponsor 0.3294 to 0.3409.

### Brier score

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 237843 | 0.0764 | 0.1195 | 0.2784 | 0.1004 | B2 majority-party sponsor | yes | 0.239 (0.225 to 0.252) |

95% intervals (Brier): Model 0.0743 to 0.0788; B0 base rate 0.1164 to 0.1228; B1 party line 0.2696 to 0.2866; B2 majority-party sponsor 0.0985 to 0.1025.

### Finding the members who vote no (not part of the pass rule)

Model: precision 0.715, recall 0.631. B1 party line: precision 0.185, recall 0.971. B0 and B2 never predict a no.

## Concurrence units (scored and reported separately; no pass rule)

### Passage, Brier

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 1706 | 0.0704 | 0.0657 | 0.1882 | 0.0637 | B2 majority-party sponsor | **no** | -0.105 (-0.136 to -0.070) |

95% intervals (Brier): Model 0.0606 to 0.0811; B0 base rate 0.0570 to 0.0751; B1 party line 0.1706 to 0.2069; B2 majority-party sponsor 0.0551 to 0.0728.

### Tally (not-Aye), MAE

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 1578 | 4.067 | 6.781 | 16.887 | 6.421 | B2 majority-party sponsor | yes | 0.367 (0.343 to 0.390) |

95% intervals (MAE): Model 3.877 to 4.261; B0 base rate 6.585 to 6.979; B1 party line 15.992 to 17.756; B2 majority-party sponsor 6.218 to 6.631.

80% party-bloc interval coverage: 38.5%.

### Member votes, log loss

| Scored on | n | Model | B0 base rate | B1 party line | B2 majority-party sponsor | Best baseline | Model beats it | Skill (95% CI) |
|---|---|---|---|---|---|---|---|---|
| 2025–26 | 103588 | 0.2126 | 0.3295 | 1.3081 | 0.2614 | B2 majority-party sponsor | yes | 0.187 (0.167 to 0.207) |

95% intervals (log loss): Model 0.2039 to 0.2222; B0 base rate 0.3187 to 0.3421; B1 party line 1.2512 to 1.3660; B2 majority-party sponsor 0.2535 to 0.2704.

The model does worse than the majority-party-sponsor baseline on concurrence passage, as it is scored without the two fixes (section 2 applies them to third-reading units only).

## Counts

| | Third reading | Concurrence |
|---|---|---|
| Units scored | 4354 | 1706 |
| Units excluded (the four platform bills) | 7 | 3 |
| Bills | 2654 | 1706 |
| With a roll call (tally) | 3948 | 1578 |
| Member votes scored | 237843 | 103588 |
| Training units (2009–10 to 2023–24) | 31859 | 11862 |

Extracted from the export: 4361 passage and 1709 concurrence units, 342028 member votes, 0 unresolved floor motions, nothing dropped. Bootstrap: 2000 resamples of bills within 2025–26, seed 20261025.

## How it was run

| Step | Record |
|---|---|
| Plan v2 committed | registry `b2003d1`, before the v2 code and before the export settled |
| Code frozen | platform `7b1d6fb`; run from `a9afde8`, whose `backtest/` tree (`e26ac49`) is identical to it |
| Export, HEAD 1 | 2026-12-15T02:32:36Z, ETag `4d08c24f-66177a5631300` (registry `aaac3b3`) |
| Export, HEAD 2 | 2026-12-25T03:33:56Z, same ETag (registry `031c937`) |
| Lock | 2026-12-25T03:34:14Z, same ETag, committed and pushed before any 2025–26 table was read (registry `3bb67a9`) |
| Run | once, `mode: holdout`, `tree_clean: true`; result SHA-256 `e371bcdb6cfb…` |

Two things to note:
- The eight earlier sessions' derived files and the 2025–26 derived files were written to a working folder outside the repository, not to `backtest/data/` as the README's step 2 shows. Writing new files into `backtest/data/` would have made the tree unclean, and `run_v2.py holdout` refuses an unclean tree. The derived files were checked against the new manifest's SHA-256s by `run_v2.py` before scoring, and the eight earlier sessions' files are byte-identical to those committed in `backtest/data/`.
- The 2009–10 export has no `BILL_MOTION_TBL.dat`, as in phase 1; the fetcher reports it and goes on.

## What follows

Under plan v2, section 4: member forecasts for 2027–28 floor votes are locked in this registry at each unit's forecast point and scored as the votes happen, with the holdout's rules unchanged. Passage probabilities and vote counts stay off the platform.
