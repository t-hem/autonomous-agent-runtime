# Autonomous Agent Runtime

A real-time, event-driven AI agent platform for continuous operation, persistent semantic memory, asynchronous communication, and autonomous interaction with external environments. Designed and independently developed to run large language models and a complete speech pipeline on consumer-grade GPU hardware.

The primary development workload is a long-running, stateful interactive environment. It exercises goal selection, resource management, constrained decision-making, asynchronous communication and recovery over extended sessions. The environment itself is not identified in this showcase.

This repository is an engineering showcase. It documents the architecture, design trade-offs, operational experience, and measured results of a working system. The production implementation and deployment data remain private.

## Results at a glance

| Area | Measured result |
| --- | --- |
| Sustained evaluation | **1,655 wall-clock / 1,470 active test hours** across 29 evaluation windows |
| Local inference | **1.86 s median / 2.68 s p90** model time to first token (TTFT), across 3,771 timed responses in a recent evaluation |
| Context processing | Approximately **77% of prompt tokens reused** from cache in the same evaluation; 18K-token mean context |
| Inference throughput | **2,512 prefill tokens/s** and **95.1 generation tokens/s** (medians, quantized 35B MoE on RTX 3090) |
| GPU efficiency | **17% lower average inference power** and reduced sampled spikes, at a 9% median TTFT penalty and 14% lower generation throughput in a same-model comparison |
| Autonomous environment interaction | **38.9K environment decisions** and 22 successful end-to-end runs |
| Operational scale | **166K lifetime LLM calls**, 138K foreground model generations during tests, 22.2M telemetry and related records, 121.5 GB of databases |
| Speech pipeline | **621 hours of recorded synthesized speech**; recent median first-chunk synthesis of 108 ms |
| Regression coverage | 373 Python test functions, 60 Node.js tests and nine routing fixtures |

All results come from application logs and databases rather than synthetic benchmark prompts. Some totals cover the entire recorded project, while others cover tagged evaluation windows. Model TTFT excludes application queueing and is not equivalent to end-to-end voice latency. See [benchmark methodology](docs/benchmark-methodology.md).

## System architecture

```mermaid
flowchart TD
    Voice[Voice input] --> ASR[VAD / streaming ASR / speaker identification]
    ASR --> Queue[Prioritized input queue]
    Text[Text and direct messages] --> Queue
    Proactive[Proactive scheduler] --> Queue
    Env[Independent environment engine] -->|State, events, legal options| Queue
    Queue --> Context[Memory retrieval and context assembly]
    Memory[(SQLite / vector index)] <--> Context
    Context --> LLM[Local or hosted LLM]
    Prefill[Background prefix warming] --> LLM
    LLM --> Router[Stream parsing and response routing]
    Router -->|Validated decisions| Env
    Router -->|Sentence chunks| TTS[Speech synthesis]
    Router -->|Text| TextOut[Messaging adapters]
    TTS --> Playback[Audio playback and presentation]
    Bus[Typed events / instrumentation] -.-> Queue
    Bus -.-> Context
    Bus -.-> LLM
    Bus -.-> Playback
    Bus --> Telemetry[(Telemetry / generation history)]
    Telemetry --> Admin[Operations and diagnostics]
```

The runtime uses a hybrid architecture: sequential processing where strict ordering is required, typed event messages for decoupled consumers and observers, and asynchronous workers for streaming inference, synthesis and playback. Provider-specific behavior stays behind capability interfaces and factories.

- **Input orchestration:** multiple input sources share priority, expiry, interruption and preservation policies. A foreground interaction can be cancelled without allowing stale output to reach playback.
- **Inference:** pluggable local and hosted models, cache-aware context assembly, staged background prefill, and routing with configurable fallback paths.
- **Memory:** persistent SQLite storage, semantic vector retrieval, memory classification, consolidation, provenance and lifecycle management. Background jobs are decoupled from the foreground response path.
- **Environment integration:** an independent environment engine communicates through versioned JSON messages over a Unix domain socket. It exposes structured state and legal choices, validates responses, and handles deterministic actions.
- **Speech pipeline:** streaming ASR, concurrent speaker identification, sentence-level TTS and interruptible audio playback.
- **Operations:** browser-based administration, structured generation traces, stage-level timing, replay tools, error notifications and verified archival of historical records.

## Engineering case study: local inference optimization

Moving inference onto a single RTX 3090 eliminated per-call hosted inference fees for the primary model, but initially introduced substantial prompt-processing latency. The agent's context changes constantly as it communicates and acts in an external environment, so simply enabling a server-side prompt cache was insufficient.

I restructured context around its rate of change, moved input-specific material into the final prompt segment, added checkpoint-aware background prefill, and ensured real responses take priority over speculative work. Later, I evaluated dense and mixture-of-experts models against both latency and application behavior.

![Model inference latency across selected evaluations](media/inference-latency.png)

| Evaluation | Model | Timed responses | Median TTFT | p90 TTFT | Mean uncached tokens |
| --- | --- | ---: | ---: | ---: | ---: |
| Early local migration | 27B dense / hosted fallback | 7,569 | 7.07 s | 12.24 s | 6,243 |
| Cache restructuring | 27B dense | 17,752 | 4.37 s | 5.94 s | 3,871 |
| Dense reference | 27B dense | 3,474 | 4.11 s | 5.70 s | 3,826 |
| MoE evaluation | 35B / 3B active | 4,169 | 1.81 s | 2.51 s | 4,162 |
| Recent evaluation | 35B / 3B active | 3,771 | 1.86 s | 2.68 s | 4,069 |

Across these development workloads, median model TTFT decreased approximately 74% from the early migration to the recent configuration. The all-local dense reference to the recent MoE configuration shows a 55% decrease. These are observational comparisons across real workloads, not controlled single-variable experiments. The migration window included hosted fallback, and cache statistics cover only calls with recorded cache data. Earlier hosted reasoning-enabled evaluations are not used as a directly comparable inference-speed baseline.

[Read the inference, evaluation and GPU efficiency case study →](docs/inference-optimization.md)

## Engineering case study: autonomous execution

The model is responsible for strategic decisions and communication, not low-level input automation. A deterministic environment engine owns state acquisition, routine execution and action validation. It requests a decision only when a policy or meaningful choice requires one.

Across the recorded evaluation windows, the system processed approximately 38,900 agent decisions and 39,300 environment events, completing 22 successful end-to-end runs under varying development and task settings. Several complete evaluations ran without either application restarting, including one lasting approximately 42 hours. Human guidance was still present; restart-free operation is not a claim of zero human intervention.

The environment workload provides a practical test of persistent state, context growth, error recovery, goal management and multi-hour operation under uncertainty. Invalid decisions can be returned to the model for correction rather than executed unchecked.

[Read the autonomous execution and reliability case study →](docs/runtime-and-reliability.md)

## Engineering case study: observability at scale

The system records full generation context internally, along with response outcomes, provider/model attribution, token usage, cache statistics, pipeline events and per-stage timings. This supports regression analysis and distinguishes model inference latency from queue wait, application processing and audio playback.

Operational data grew to over 121 GB across four databases, with a further 69 GB of archived audio. To keep live queries manageable, I implemented schema-aware archival that copies records in batches, verifies their presence in the archive before deletion, and can safely resume an interrupted run.

The internal evaluation tooling tracks 166K model calls, 5,499 historical memory records, over 159K memory-encoding decisions and over 9,500 consolidation operations. Raw prompts, conversations and recordings are not included here.

## Technology

Python, asyncio, Node.js, Flask, Socket.IO, SQLite, sqlite-vec, PyTorch, CUDA, llama.cpp / llama-server, GGUF quantization, Silero VAD, NeMo, faster-whisper, local speech synthesis and audio alignment.

The main local inference host uses an NVIDIA RTX 3090 (24 GB VRAM); speech processing workloads can run on a separate RTX 3080 (10 GB VRAM) host. The runtime supports eight LLM backend implementations and seven TTS implementations, allowing models and providers to be evaluated without rewriting the application pipeline.

## Repository contents

- [Inference optimization and GPU efficiency](docs/inference-optimization.md)
- [Runtime design, autonomy and reliability](docs/runtime-and-reliability.md)
- [Benchmark definitions and limitations](docs/benchmark-methodology.md)
- [Sanitized inference benchmark table](benchmarks/inference.csv)
- [Sanitized power and clock comparison](benchmarks/power.csv)

The public datasets contain only selected aggregate measurements. This is a documentation repository, not a distribution of the production application.
