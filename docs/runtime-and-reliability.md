# Runtime, autonomous execution and reliability

[Back to overview](../README.md)

## Architecture and responsibility boundaries

The runtime coordinates asynchronous inputs, memory, model calls and streamed output. A stateful sequential audio path preserves ordering; a typed message bus supports fan-out and event observation, and queue-backed workers handle streaming text, synthesis and playback. Urgent interruption commands can invalidate an interaction so obsolete data is not played later.

The independent environment engine owns the external environment lifecycle and domain-specific state. A versioned JSON-lines protocol over a Unix socket provides state snapshots, event notifications, legal options and decision requests. The runtime builds model context and chooses how to answer; the engine checks the answer before applying it. Routine execution, resource management and repetitive actions can be handled by deterministic policies rather than spending an LLM call on every input.

The workload is a stateful interactive environment with constrained actions and multi-step objectives. It provides an extended integration test of model behavior, state tracking and recovery rather than a standardized agent benchmark.

## Evaluation at scale

| Metric | Recorded amount |
| --- | ---: |
| Evaluation windows | 29 |
| Wall-clock evaluation hours | 1,655.3 |
| Active hours (turn gaps of 10 minutes or less) | 1,469.6 |
| LLM calls during evaluations | 162,567 |
| Foreground model generations during evaluations | 138,361 |
| Environment decisions / events | ~38,900 / ~39,300 |
| Successful end-to-end runs | 22 |

Three completed evaluation windows ran without a restart of either application. One recent successful run lasted approximately 42 hours and its evaluation window recorded roughly 1,000 decisions. Operator goal changes and manual selections were recorded, so this demonstrates restart-free operation rather than a fully unattended run. Task and test settings varied, and early intervention logging was incomplete. The longest hands-off proxy in the export is 21.5 hours without an operator goal change or app restart; this does not exclude every form of human intervention.

## Handling failure

The environment validates decision identifiers and legal actions; rejected answers can trigger another decision request. Model-generated control markup is routed separately from spoken text. Output filters protect speech from reasoning/tool markup. Structured errors, notifications, reconnect behavior and regression fixtures support diagnosis and recovery.

Recent evaluations show zero generation outcomes logged as empty or error (four recent evaluations), alongside nonzero invalid decision answers. Those are different failure classes. Cancellations are often intentional when a higher-priority input interrupts a response, and are not counted as model failures. Some errors and recovery attempts are not recorded separately; a zero count is not a guarantee of no runtime issues.

## Voice and persistent memory

Streaming recognition can process speech as it arrives; the final transcript and speaker identification feed the same context pipeline. Output is chunked into sentences for synthesis and interruptible playback. A separate asynchronous audio-alignment stage does not block playback. A recent evaluation recorded median first-chunk synthesis of 108 ms (p90 132 ms). This measures synthesis only, not a complete voice response.

Historical voice measurements vary considerably by model and context: one early cloud configuration recorded 0.92 s median system time to first audio across a window of 848 voice replies, excluding end-of-speech detection. A later cloud voice window recorded 2.53 s median perceived latency (141 voice replies), while a dense local model window recorded 7.50 s (90 replies). Current MoE end-to-end voice measurements are not available; these historical values are not presented as current performance.

The memory subsystem stores semantic records in SQLite, uses vector retrieval and model-assisted classification, and supports consolidation and scoped lifecycle management. Historical records remain available for auditing while completed evaluation memories can be archived to isolate later experiments. The project recorded 5,499 historical memory rows, 159,462 encoding decisions and 9,520 consolidations. Recent evaluation median memory-context preparation was 284 ms (p90 567 ms over 1,945 measured stages); prompt construction was 4 ms median.

## Observability and storage

The system records model inputs and outputs internally with timing, token counts, provider attribution, outcome and context provenance. Interaction identifiers join generation records to pipeline metrics. This makes it possible to diagnose whether an issue originates in input handling, retrieval, the model, synthesis or playback.

The internal database footprint is 121.5 GB (including write-ahead logs), and recorded telemetry and related records total 22,189,813. The archive process aligns schemas, copies rows in bounded batches, verifies copied IDs, and deletes source rows only after verification. Idempotent inserts allow interrupted runs to resume without silently dropping data. Progress and failures are logged.

The test suite includes 373 Python test functions across 58 smoke scripts, 60 Node tests and nine routing fixtures. Counts describe implemented tests, not a claimed coverage percentage or evidence that every test passed at the export point.
