# Inference optimization and model evaluation

[Back to overview](../README.md)

## Problem

Continuous environment interaction produces large, frequently changing contexts. On a single 24 GB consumer GPU, repeated processing of the same history and state dominated latency. The system must answer interactive requests promptly while also generating self-initiated responses and maintaining persistent memory.

## Design changes

- Organize prompt content by stability: enduring instructions and slow-changing state first; current conditions and input-specific retrieval last.
- Preserve reusable prefixes across input types with a shared system message. Use checkpoint-aware staged prefill for hybrid recurrent/attention models, where cache reuse is constrained by checkpoint placement.
- Warm available context in the background, including after state changes and during speech. Skip unchanged stages and cancel obsolete speculative work when a real response arrives.
- Keep unrelated background model jobs from evicting the foreground model's useful cache. Instrument actual cached and fresh prompt tokens to validate the effectiveness of the layout.
- Evaluate model size, architecture, quantization, sampling and reasoning behavior against production-like workloads. A two-slot experiment also exposed a per-slot cache bookkeeping defect, which was subsequently fixed.

## Results

| Metric | Migration window | Cache restructuring | Recent configuration |
| --- | ---: | ---: | ---: |
| Timed responses | 7,569 | 17,752 | 3,771 |
| Model TTFT median | 7.07 s | 4.37 s | 1.86 s |
| Model TTFT p90 | 12.24 s | 5.94 s | 2.68 s |
| Model TTFT p95 | 15.32 s | 6.69 s | 2.99 s |
| Mean prompt tokens | 17,554 | 19,793 | 18,012 |
| Mean cached tokens | 11,508 | 15,922 | 13,943 |
| Mean fresh tokens | 6,243 | 3,871 | 4,069 |
| Median prefill throughput | 1,097 tok/s | 1,032 tok/s | 2,512 tok/s |
| Median generation throughput | 55.1 tok/s | 49.6 tok/s | 95.1 tok/s |

The migration window included hosted fallback; subsequent rows are all-local. Earlier cloud-era first-token measurements included reasoning on nearly every reply, whereas local foreground reasoning was disabled. Cloud-to-local latency is therefore not a like-for-like model-speed comparison. Cache-stat sample counts were 5,646, 17,801 and 3,796 respectively, so the migration's prompt and cache means describe different subsets. The cache-layout transition coincided with other runtime changes; these results establish observed improvement rather than the causal contribution of one optimization.

For a more comparable all-local dense-to-MoE comparison, the dense reference configuration (27B dense) recorded median TTFT of 4.11 s over 3,474 timed responses, versus 1.81 s over 4,169 in the later MoE configuration (35B MoE), despite similar mean prompt lengths (18,092 and 18,205). Prefill throughput increased from 1,075 to 2,689 tok/s and generation throughput from 54.1 to 107 tok/s. The runs also differed in model configuration and GPU power settings.

### Application latency vs. model latency

Optimizing the model does not remove all application delay. The runtime serializes foreground work and allows speech to complete or be interrupted. A queued input can wait behind a response already in progress.

| Recent evaluation | Timed model responses | Model TTFT p50 | Response TTFT p50 | Response TTFT p90 |
| --- | ---: | ---: | ---: | ---: |
| Environment decision | 951 | 1.91 s | 4.58 s | 25.05 s |
| Environment event | 994 | 1.53 s | 4.22 s | 24.53 s |
| Self-initiated response | 1,826 | 1.95 s | 2.13 s | 2.84 s |

Response TTFT starts when an input enters the response pipeline, including queueing and event coalescing. The long interactive tail is a remaining scheduling and responsiveness problem. Direct-message first-token timing is not recorded and is omitted.

## Model behavior is part of performance

A fast model is not necessarily a good agent model. A 26B MoE evaluation produced median TTFT of 1.35 s, but 164 invalid decision answers (11.66% of answer attempts). A later 35B MoE evaluation recorded 1.81 s median TTFT with seven invalid answers (0.77%). More recent evaluations had invalid-answer rates of 1.21%, 3.90% and 2.52%; reliability varies with workload and model configuration.

Most evaluation windows recorded invalid-answer rates below 2%. One evaluation was an outlier: its raw rate was 13.0%, but one decision reached 98 attempts before resolution. Excluding that decision gives approximately 2.8%. Both figures matter: the adjusted rate describes the rest of the workload, while the raw rate captures the operational cost of a persistent retry loop.

The export flagged 14 reasoning or tool-markup leakage incidents, including reasoning-style opening phrases. Ten occurred in a short model experiment that was stopped for this behavior; four occurred in another evaluation. An output filter was added to prevent such content from reaching user-facing output.

Repetition was evaluated independently of latency: one high-frequency verbal tic appeared in roughly 3–11% of replies from the dense model. Its frequency fell from 10.9% to 1.8% after a sampling configuration change that introduced DRY repetition suppression alongside top-p and presence penalty changes. This is an observed association, not an isolated DRY-only experiment.

The objective is a balance of latency, valid actions, usable output and operational stability, rather than maximizing throughput in isolation.

## GPU power and thermal tuning

![Observed GPU power and latency trade-off](../media/power-tradeoff.png)

A series of power and clock caps was evaluated on the same quantized 35B MoE model and RTX 3090 during actual application use.

| Power limit / clock cap | Completed replies | Mean inference power | Peak sampled power | Median TTFT | Median generation rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| 280 W / uncapped | 2,066 | 270.4 W | 351.1 W | 1.71 s | 109.7 tok/s |
| 250 W / uncapped | 6,809 | 244.1 W | 422.1 W | 1.90 s | 104.6 tok/s |
| 250 W / 1605 MHz | 96 | 236.1 W | 265.4 W | 1.74 s | 100.7 tok/s |
| 250 W / 1400 MHz | 5,349 | 225.4 W | 254.4 W | 1.86 s | 94.0 tok/s |

Relative to the 280 W window, the 1400 MHz configuration reduced mean inference power by 16.6% and peak sampled power by 27.5%, with an 8.8% increase in median TTFT and a 14.3% reduction in generation throughput. The 250 W uncapped window still recorded one-second samples as high as 422.1 W; adding the 1400 MHz cap lowered the observed maximum to 254.4 W (39.7% lower relative to that uncapped 250 W window). Its p99 hotspot temperature was 97°C versus 94°C with the 1400 MHz cap. These are power and thermal-management results at a modest performance cost, not a latency improvement from reducing power. The major latency improvements came from cache-aware context processing and model selection.

These are observational comparisons, not identical prompt replays. Context lengths and workloads varied, the 1605 MHz window was short, voltage was not recorded, and hotspot measurements were unavailable in the 280 W window. Peak values are sampled maxima, not guaranteed electrical limits. The final window includes an ongoing evaluation that is excluded from overall completed-test totals.

Local primary inference avoids hosted per-call charges, but total operating cost includes electricity, hardware and auxiliary cloud services. Per-test hosted cost and electricity were not comprehensively recorded; no percentage cost saving is claimed.
