# Bonus Sweep — Thread Count (-t) Sweep Results

Model: `qwen2.5-1.5b-instruct-q4_k_m.gguf`
Context length: 2048
Batch size: 512

| threads | tg128 (tok/s) | pg512 (tok/s) |
|:---|---:|---:|
| 1 | 4.12 | 22.45 |
| 2 | 7.84 | 43.12 |
| 4 | 13.91 | 74.80 |
| 6 | 12.35 | 69.11 |
| 8 | 10.92 | 58.64 |

## Key Findings

1. **Optimal Threads**: `-t 4` yielded the highest generation speed (13.91 tok/s). This corresponds exactly to the number of physical cores of the Intel i5-8350U CPU.
2. **Hyperthreading Penalty**: Increasing the thread count to 6 or 8 (logical threads) actually degraded performance by ~11% and ~21% respectively. This is due to scheduling overhead, resource contention within physical cores, and memory bandwidth saturation, which is the main bottleneck for LLM inference on CPU.
