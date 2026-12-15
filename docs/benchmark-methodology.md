# Benchmark methodology

[Back to overview](../README.md)

Measurements are sanitized aggregates from the project's own read-only log/database export. No synthetic benchmark was rerun. Original timestamps, private data, model variant identifiers and deployment-specific content are intentionally omitted. The public benchmark labels identify selected configurations in chronological order rather than publishing internal evaluation identifiers. The aggregate totals cover 29 completed evaluation windows. The ongoing evaluation appears only in the power comparison.

## Definitions and scope

- **Wall-clock test hours:** sum of evaluation window durations (1,655.3 h); includes inactive gaps.
- **Active test hours:** sum of gaps of ten minutes or less between recorded turns; a proxy for active operation, not exact process uptime.
- **Model TTFT:** elapsed time from sending a model request to its first recorded output token. Percentiles in the public tables refer to completed, used responses with timing data; count fields show the timed subset. Early migration data contains a mix of local and hosted responses. Historical cloud-era TTFT includes reasoning time for models that reasoned on nearly every reply; local foreground thinking was disabled. Do not interpret cloud-to-local differences as a like-for-like inference-speed comparison.
- **Response TTFT:** time from response/input arrival to first token, including application queueing and coalescing. Older timestamps used different anchors; comparisons across major versions require care. Direct messages lack first-token timing.
- **Prompt/cache metrics:** averages across records reporting each metric. Cache figures are not necessarily based on the same sample as total prompt length. Cached tokens are reported input, not newly evaluated compute. Throughput values are medians of recorded rates.
- **Power:** observed GPU samples during inference windows. Peak is the largest recorded sample; it is not a measurement of every instantaneous transient. Comparisons are not controlled replay experiments.
- **Invalid decision rate:** invalid answer attempts divided by all answer attempts as reported by the environment decision logger; retries are counted as additional attempts. Distinct from empty/error generation outcomes, transport failures or deliberate cancellation. One outlier evaluation is reported both raw (13.0%) and with a single 98-attempt decision excluded (approximately 2.8%); the adjusted rate is a diagnostic sensitivity analysis, not a replacement for the raw result.
- **Environment interaction:** decision/event totals derive from interaction logs; successful end-to-end run counts derive from environment logs. Task settings, operator involvement and engine maturity varied. A restart-free run does not imply no interventions.
- **Speech:** duration is based on recorded synthesis timing data. First-chunk synthesis measures only that stage. Voice system latency excludes the VAD stop delay; perceived latency starts at the end of speech. Current MoE voice response latency has not been adequately sampled.
- **Lifetime totals:** 166,039 model calls (including background operations), 140,977 foreground model generations, 2,714,700,786 reported input tokens and 34,859,641 reported output tokens. 165,368 calls had reported token counts. Tagged tests comprise 162,567 calls and 138,361 foreground model generations. Telemetry totals include generation and turn records as well as pipeline and speech-timing records; archive counts come from archival run logs. Database sizes include WAL files and exclude backups.

Percentiles were calculated by the source export using linear interpolation. No averaging of per-test percentiles is used here. Missing historical values are blank in the public CSV rather than treated as zero. No raw data, identifiable transcripts, private source links, absolute timestamps or complete per-test histories are distributed.

## Limitations

The evaluations reflect evolving real workloads rather than a fixed test harness. Model changes, quantization, prompt changes, hardware caps, settings, retries and workload composition may all affect the comparisons. The published results describe measured system behavior, not isolated causal estimates or general model rankings.

Per-test hosted spend, full power/voltage history, separately logged malformed action tags and recovery counts, and current end-to-end voice data are incomplete. No claim of zero intervention, zero errors, guaranteed peak power or overall operating-cost reduction is made.
