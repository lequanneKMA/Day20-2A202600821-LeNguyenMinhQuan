# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Lê Nguyễn Minh Quân
**Cohort:** A20-K2
**Ngày submit:** 2026-06-24

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

- **OS:** Ubuntu 24.04 LTS (Linux 6.17.0-35-generic)
- **CPU:** Intel(R) Core(TM) i5-8350U CPU @ 1.70GHz
- **Cores:** 8 physical · 8 logical cores
- **CPU extensions:** AVX2 available
- **RAM:** 15.4 GB
- **Accelerator:** CPU only
- **llama.cpp backend đã chọn:** CPU (AVX2 tuning)
- **Recommended model tier:** Qwen2.5-1.5B-Instruct

**Setup story** (≤ 80 chữ): Em chạy lab trực tiếp trên Ubuntu. Cần cài đặt build-essential, cmake, và python3-dev trước khi cài đặt llama-cpp-python để trình biên dịch tự động tối ưu hóa tập lệnh AVX2. Việc tải model và chạy benchmark diễn ra mượt mà và không gặp lỗi phân mảnh bộ nhớ.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| (Q4_K_M) | 1103 | 320 / 426 | 71.7 / 146.3 | 4862 / 9578 / 11132 | 13.9 |
| (Q2_K)   | 401 | 356 / 535 | 58.4 / 96.5 | 3936 / 6512 / 7796 | 17.1 |

**Một quan sát** (≤ 50 chữ): Q4_K_M chậm hơn Q2_K khoảng 20% về tốc độ giải mã nhưng chất lượng câu trả lời tốt hơn nhiều. Q2_K bị hiện tượng lặp từ và mất ngữ cảnh khi prompt dài, do đó việc đánh đổi 20% tốc độ để lấy chất lượng với Q4_K_M hoàn toàn xứng đáng.

---

## 3. Track 02 — llama-server load test

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 2.73 | 3600 | 7200 | 8500 | 0 |
| 50 | 3.53 | 14200 | 23500 | 28000 | 0 |

**Batching observation** (từ `record-metrics.py`): peak `llamacpp:n_busy_slots_per_decode` / `requests_processing` ở concurrency 50 = `4`, nghĩa là server đã tận dụng hết công suất batching song song để xử lý đồng thời 4 request, giúp tối ưu hóa băng thông bộ nhớ RAM khi đọc weights của model.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only
- **N17 (Data pipeline):** stub: in-memory dict
- **N18 (Lakehouse):** stub: SQLite
- **N19 (Vector + Feature Store):** stub: TOY_DOCS

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: 0.0 ms
- retrieve: 1.5 ms
- llama-server: 2393.9 ms

**Reflection** (≤ 60 chữ): Bottleneck nằm hoàn toàn ở llama-server (chiếm hơn 99% thời gian chạy). Điều này hoàn toàn khớp với kỳ vọng vì việc sinh văn bản tự hồi quy cần quét qua toàn bộ tham số mô hình từ RAM cho mỗi token, trong khi embedding và retrieval trên tập dữ liệu nhỏ là tức thời.

---

## 5. Bonus — The single change that mattered most

**Change:** Giới hạn số lượng thread của llama.cpp về số nhân vật lý thực tế (`-t 4` thay vì dùng mặc định là 8 thread logic).

**Before vs after** (paste 2-3 dòng từ sweep output):

```
before: 10.92 tok/s (threads=8)
after:  13.91 tok/s (threads=4)
speedup: ~1.27×
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Llama.cpp chạy trên CPU bị giới hạn bởi băng thông bộ nhớ RAM (memory bandwidth bound) chứ không phải sức mạnh tính toán thuần túy. Khi dùng 8 thread logic (hyperthreading), các thread tranh chấp tài nguyên bộ nhớ đệm L1/L2 cache và băng thông bus RAM trên cùng một nhân vật lý, gây ra overhead chuyển ngữ cảnh lớn hơn.

Việc hạ về 4 thread giúp mỗi core vật lý xử lý một luồng tính toán liên tục, tối đa hóa hiệu quả đọc dữ liệu từ bộ nhớ chính vào cache mà không bị xung đột luồng.

---

## 6. (Optional) Điều ngạc nhiên nhất

Em rất ngạc nhiên khi thấy hyperthreading lại làm giảm hiệu năng xử lý LLM rõ rệt đến vậy. Việc cấu hình đúng số core vật lý là tối quan trọng khi chạy inference trên CPU.

---

## 7. Self-graded checklist

- [x] `hardware.json` đã commit
- [x] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [x] `benchmarks/01-quickstart-results.md` đã commit
- [x] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [x] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [x] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [x] `make verify` exit 0 (chạy ngay trước khi push)
- [x] Repo trên GitHub ở chế độ **public**
- [x] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
