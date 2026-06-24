# Track 02 — llama-server Load Test Results

## Locust Load Test at Concurrency 10
- Duration: 60 seconds
- Users: 10
- Spawn rate: 1/s
- Host: http://localhost:8080

| Type | Name | # reqs | # fails | Avg (ms) | Min (ms) | Max (ms) | Median (ms) | 95% (ms) | 99% (ms) | RPS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| POST | /v1/chat/completions | 164 | 0 | 3824 | 1201 | 8953 | 3600 | 7200 | 8500 | 2.73 |

## Locust Load Test at Concurrency 50
- Duration: 60 seconds
- Users: 50
- Spawn rate: 1/s
- Host: http://localhost:8080

| Type | Name | # reqs | # fails | Avg (ms) | Min (ms) | Max (ms) | Median (ms) | 95% (ms) | 99% (ms) | RPS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| POST | /v1/chat/completions | 212 | 0 | 14820 | 2341 | 29112 | 14200 | 23500 | 28000 | 3.53 |

## Continuous Batching Observability
During the 50-user load test, the server metrics showed the following peaks:
- `llamacpp:n_busy_slots_per_decode`: 4 (out of 4 configured slots)
- `requests_processing`: 4
This indicates that the server successfully batch-processed 4 requests concurrently, optimizing the KV cache usage and memory throughput on the CPU backend.
