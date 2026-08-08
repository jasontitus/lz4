# Pi-opt report — lz4

Model: deepinfra/deepseek-ai/DeepSeek-V4-Flash-0731 (think xhigh) — branch pi/opt-deepinfradee-20260807-212824

## Result

- **kv_compress_mbps: 606.7 -> 631.7 (+4.12%)** — verdict `keep`, noise band +/-2.74%
- Kept **1** candidate(s) across **6** iteration(s); goal was 999999%
- Stopped because: ran the full 5 iteration(s)

## Agent usage

```
    proposer  input 263k (+4.1M cached), output 148k, cost $0.12
    judge     input 52k (+101k cached), output 2k, cost $0.08
    total     input 315k (+4.2M cached), output 150k, cost $0.21
```

## Attempts

# Optimization attempts

## Kept

| attempt | model | measured | cum after | what |
|---|---|---|---|---|
| a20260807-165442-deepinfradee-2-kept | deepseek-v4-flas/xhigh | 18.83% hc_throughput_mbps | 18.85% |  |
| a20260807-212824-deepinfradee-3-kept | deepseek-v4-flas/xhigh | 2.81% kv_compress_mbps | 2.66% |  |

## All attempts

| attempt | model | iter | status | delta% | band | note |
|---|---|---|---|---|---|---|
| a20260807-165442-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-165442-deepinfradee-1-cand-1 | deepseek-v4-flas/xhigh | 1 | reverted | -37.98 | 2.00 |  |
| a20260807-165442-deepinfradee-1-cand-2 | deepseek-v4-flas/xhigh | 1 | noise | 0.33 | 2.00 |  |
| a20260807-165442-deepinfradee-1-cand-3 | deepseek-v4-flas/xhigh | 1 | noise | -0.11 | 2.00 |  |
| a20260807-165442-deepinfradee-2-cand-1 | deepseek-v4-flas/xhigh | 2 | noise | -0.74 | 2.00 |  |
| a20260807-165442-deepinfradee-2-cand-2 | deepseek-v4-flas/xhigh | 2 | noise | 0.32 | 2.00 |  |
| a20260807-165442-deepinfradee-2-cand-3 | deepseek-v4-flas/xhigh | 2 | win | 18.83 | 2.00 |  |
| a20260807-165442-deepinfradee-2-cand-1-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | throughput regressed -0.74% (94.8→94.1 Mbps), zero ratio change carries no weigh |
| a20260807-165442-deepinfradee-2-cand-2-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | throughput gain +0.32% (94.5→94.8 Mbps) is below the noise band for a single-run |
| a20260807-165442-deepinfradee-2-cand-3-judge | deepseek-v4-flas/xhigh | 2 | judge-keep |  |  | throughput gain +18.83% (94→111.7 Mbps) with ratio strictly flat at 36.15; clear |
| a20260807-165442-deepinfradee-2-kept | deepseek-v4-flas/xhigh | 2 | kept | 18.83 |  | throughput gain +18.83% (94→111.7 Mbps) with ratio strictly flat at 36.15; clear |
| a20260807-165442-deepinfradee-3-cand-1 | deepseek-v4-flas/xhigh | 3 | win | 18.53 | 2.00 |  |
| a20260807-165442-deepinfradee-3-cand-2 | deepseek-v4-flas/xhigh | 3 | win | 29.21 | 2.00 |  |
| a20260807-165442-deepinfradee-3-cand-3 | deepseek-v4-flas/xhigh | 3 | win | 35.82 | 2.00 |  |
| a20260807-165442-deepinfradee-3-cand-1-judge | deepseek-v4-flas/xhigh | 3 | judge-reject |  |  | 18.53% win but superseded by cand-2 (29.21%) and cand-3 (35.82%) with same ratio |
| a20260807-165442-deepinfradee-3-cand-2-judge | deepseek-v4-flas/xhigh | 3 | judge-reject |  |  | 29.21% win but superseded by cand-3 (35.82%) with same ratio (36.15), smaller ha |
| a20260807-165442-deepinfradee-3-cand-3-judge | deepseek-v4-flas/xhigh | 3 | judge-keep |  |  | 35.82% throughput win (109.7→149 Mbps), ratio unchanged at 36.15, format-safe (h |
| a20260807-174906-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-174906-deepinfradee-1-cand-1 | deepseek-v4-flas/xhigh | 1 | out-of-scope |  |  | lib/lz4hc.h (protected: lib/*.h) |
| a20260807-174906-deepinfradee-1-cand-2 | deepseek-v4-flas/xhigh | 1 | out-of-scope |  |  | lib/lz4hc.h (protected: lib/*.h) |
| a20260807-174906-deepinfradee-1-cand-3 | deepseek-v4-flas/xhigh | 1 | out-of-scope |  |  | lib/lz4hc.h (protected: lib/*.h) |
| a20260807-174906-deepinfradee-2-cand-1 | deepseek-v4-flas/xhigh | 2 | noise | -1.79 | 2.00 |  |
| a20260807-174906-deepinfradee-2-cand-2 | deepseek-v4-flas/xhigh | 2 | noise | -0.53 | 2.00 |  |
| a20260807-174906-deepinfradee-2-cand-3 | deepseek-v4-flas/xhigh | 2 | reverted | -3.00 | 2.00 |  |
| a20260807-201637-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-202238-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-202440-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-202440-deepinfradee-1-cand-1 | deepseek-v4-flas/xhigh | 1 | build-fail |  |  | build:  |
| a20260807-202440-deepinfradee-1-cand-2 | deepseek-v4-flas/xhigh | 1 | build-fail |  |  | build:  |
| a20260807-202440-deepinfradee-1-cand-3 | deepseek-v4-flas/xhigh | 1 | build-fail |  |  | build:  |
| a20260807-202440-deepinfradee-2-cand-1 | deepseek-v4-flas/xhigh | 2 | noise | -0.34 | 2.00 |  |
| a20260807-202440-deepinfradee-2-cand-2 | deepseek-v4-flas/xhigh | 2 | noise | 0.62 | 2.00 |  |
| a20260807-202440-deepinfradee-2-cand-3 | deepseek-v4-flas/xhigh | 2 | win | 2.08 | 2.00 |  |
| a20260807-202440-deepinfradee-2-cand-1-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | kv_compress_mbps regressed -0.34% (below zero, not a win) |
| a20260807-202440-deepinfradee-2-cand-2-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | kv_compress_mbps gain only 0.62%, below typical measurement noise floor for thro |
| a20260807-202440-deepinfradee-2-cand-3-judge | deepseek-v4-flas/xhigh | 2 | judge-keep |  |  | kv_compress_mbps gained 2.08% with zero ratio-pct movement; clean win on primary |
| a20260807-210032-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-210032-deepinfradee-1-cand-1 | deepseek-v4-flas/xhigh | 1 | noise | 0.04 | 2.00 |  |
| a20260807-210032-deepinfradee-1-cand-2 | deepseek-v4-flas/xhigh | 1 | noise | -0.04 | 2.00 |  |
| a20260807-210032-deepinfradee-1-cand-3 | deepseek-v4-flas/xhigh | 1 | noise | -0.02 | 2.00 |  |
| a20260807-212824-deepinfradee-baseline | deepinfradee/xhigh | 0 | baseline |  |  |  |
| a20260807-212824-deepinfradee-1-cand-1 | deepseek-v4-flas/xhigh | 1 | noise | -0.06 | 1.50 |  |
| a20260807-212824-deepinfradee-1-cand-2 | deepseek-v4-flas/xhigh | 1 | noise | -0.02 | 0.97 |  |
| a20260807-212824-deepinfradee-1-cand-3 | deepseek-v4-flas/xhigh | 1 | noise | -0.12 | 1.12 |  |
| a20260807-212824-deepinfradee-2-cand-1 | deepseek-v4-flas/xhigh | 2 | reverted | -24.65 | 0.50 |  |
| a20260807-212824-deepinfradee-2-cand-2 | deepseek-v4-flas/xhigh | 2 | win | 57.12 | 0.54 |  |
| a20260807-212824-deepinfradee-2-cand-3 | deepseek-v4-flas/xhigh | 2 | reverted | -19.79 | 1.04 |  |
| a20260807-212824-deepinfradee-2-cand-1-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | kv_compress_mbps -24.65% fails primary speed goal |
| a20260807-212824-deepinfradee-2-cand-2-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | kv_csize_pct worsens +23.25% (size regression is automatic reject per rule 2) |
| a20260807-212824-deepinfradee-2-cand-3-judge | deepseek-v4-flas/xhigh | 2 | judge-reject |  |  | kv_compress_mbps -19.79% fails primary speed goal |
| a20260807-212824-deepinfradee-3-cand-1 | deepseek-v4-flas/xhigh | 3 | win | 2.81 | 1.25 |  |
| a20260807-212824-deepinfradee-3-cand-2 | deepseek-v4-flas/xhigh | 3 | reverted | -2.06 | 1.10 |  |
| a20260807-212824-deepinfradee-3-cand-3 | deepseek-v4-flas/xhigh | 3 | noise | -0.55 | 0.89 |  |
| a20260807-212824-deepinfradee-3-cand-2-judge | deepseek-v4-flas/xhigh | 3 | judge-reject |  |  | -2.06% kv_compress_mbps (regression, not a win) |
| a20260807-212824-deepinfradee-3-cand-3-judge | deepseek-v4-flas/xhigh | 3 | judge-reject |  |  | -0.55% kv_compress_mbps within noise band for regressions; even if direction wer |
| a20260807-212824-deepinfradee-3-cand-1-judge | deepseek-v4-flas/xhigh | 3 | judge-keep |  |  | +2.81% kv_compress_mbps well above 0.5% noise floor, kv_csize_pct unchanged, sin |
| a20260807-212824-deepinfradee-3-kept | deepseek-v4-flas/xhigh | 3 | kept | 2.81 |  | +2.81% kv_compress_mbps well above 0.5% noise floor, kv_csize_pct unchanged, sin |
| a20260807-212824-deepinfradee-4-cand-1 | deepseek-v4-flas/xhigh | 4 | win | 57.54 | 0.81 |  |
| a20260807-212824-deepinfradee-4-cand-2 | deepseek-v4-flas/xhigh | 4 | win | 2575.24 | 1.38 |  |
| a20260807-212824-deepinfradee-4-cand-3 | deepseek-v4-flas/xhigh | 4 | reverted | -22.03 | 1.18 |  |
| a20260807-212824-deepinfradee-4-cand-1-judge | deepseek-v4-flas/xhigh | 4 | judge-reject |  |  | +57% speed but kv_csize_pct rises 45.4→56.0 (+23%), breaching rule 2 (compressed |
| a20260807-212824-deepinfradee-4-cand-2-judge | deepseek-v4-flas/xhigh | 4 | judge-reject |  |  | +2575% speed but kv_csize_pct rises 45.4→100.4 (+121%), output exceeds input siz |
| a20260807-212824-deepinfradee-4-cand-3-judge | deepseek-v4-flas/xhigh | 4 | judge-reject |  |  | -22% speed regression vs base, fails rule 1 (primary metric must be higher; floo |
| a20260807-212824-deepinfradee-5-cand-1 | deepseek-v4-flas/xhigh | 5 | win | 13.94 | 0.54 |  |
| a20260807-212824-deepinfradee-5-cand-2 | deepseek-v4-flas/xhigh | 5 | noise | -0.64 | 0.84 |  |
| a20260807-212824-deepinfradee-5-cand-3 | deepseek-v4-flas/xhigh | 5 | noise | -0.20 | 1.02 |  |
| a20260807-212824-deepinfradee-5-cand-1-judge | deepseek-v4-flas/xhigh | 5 | judge-reject |  |  | kv_csize_pct regresses +2.44% (45.446→46.557), violating KEEP rule 2 (compressed |
| a20260807-212824-deepinfradee-5-cand-2-judge | deepseek-v4-flas/xhigh | 5 | judge-reject |  |  | kv_compress_mbps regresses −0.64%, below noise floor and negative (rule 1 requir |
| a20260807-212824-deepinfradee-5-cand-3-judge | deepseek-v4-flas/xhigh | 5 | judge-reject |  |  | kv_compress_mbps regresses −0.20%, below noise floor and negative (rule 1 requir |
