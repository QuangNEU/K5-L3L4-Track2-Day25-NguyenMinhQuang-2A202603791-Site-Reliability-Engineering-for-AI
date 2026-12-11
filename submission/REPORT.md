# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Nguyễn Minh Quang · MSSV: 2A202603791 · Máy đo (CPU, số lõi, OS, Python): Intel64 (16 lõi), Windows 11, Python 3.14.0

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **Latency:** TTFT (p95) tính bằng `ttft_ms` cho các request thành công (`status == 200`), mục tiêu SLO ≤ 800 ms. Baseline đo được ở `results/baseline.json`: `ttft_ms.p95 = 216.7 ms` (`p50 = 139.1 ms`, `p99 = 290.5 ms`).
- **Availability / Goodput:** Availability tính bằng `success_rate` (tỉ lệ request `status == 200`, mục tiêu SLO ≥ 0.99); theo dõi thêm Goodput bằng `good_rate` (tỉ lệ request vừa `status == 200` vừa đạt `ttft_ms ≤ 800 ms`). Baseline trong `results/baseline.json`: `success_rate = 1.0`, `good_rate = 1.0`, `meets_slo = true`.
- **Theo dõi thêm:** `tpot_ms.p95` (`8.91 ms` ở `results/baseline.json`) để giám sát tốc độ pha decode.
- **Lý do tách TTFT và TPOT:**
  - Tổng thời gian (`total_ms`) phụ thuộc tuyến tính vào `output_tokens` — câu trả lời dài tự nhiên mất nhiều `total_ms` hơn câu ngắn dù hệ thống không hề chậm.
  - TTFT phản ánh thời gian chờ hàng đợi (queue), xử lý retry/network và prefill prompt; đây là thứ quyết định người dùng có thấy hệ thống "đơ" hay không.
  - TPOT phản ánh tốc độ pha decode (từng token nối tiếp) và mức độ nghẽn slot decode trên provider. Tách ra mới chẩn đoán đúng nghẽn ở khâu nào.

**A2.** p95 TTFT tự tính từ `results/baseline.requests.jsonl` và so với `results/baseline.json`:
- Với `count = 137` request thành công (`status == 200`), sắp xếp tăng dần `ttft_ms`:
  - Theo cách tính `idx = int(0.95 * (n - 1)) = 129`, giá trị là `214.8 ms`.
  - Trong `results/baseline.json`, `ttft_ms.p95` là `216.7 ms` (tương ứng phần tử ở chỉ số `130`).
- **So sánh & giải thích độ lệch:** Lệch `1.9 ms` (`214.8 ms` vs `216.7 ms`) do hàm `pct(xs, q)` của lab (`vlab/gateway.py`) lấy chỉ số `min(len(s) - 1, int(q * len(s)))` (`int(0.95 * 137) = 130`), khác với cách đánh chỉ số theo `n - 1` (`int(0.95 * 136) = 129`). Nếu dùng đúng `int(0.95 * 137) = 130`, kết quả tự tính khớp hoàn toàn `216.7 ms` với `results/baseline.json`.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
Với SLO khả dụng 99% (`availability = 0.99`) trong cửa sổ 30 ngày, tỉ lệ lỗi cho phép là `1% = 0.01`:
- **Số phút lỗi cho phép:**
  - Tổng số phút trong 30 ngày: `30 × 24 × 60 = 43,200 phút`
  - Error budget (phút): `43,200 × 1% = 432 phút`
- **Số request lỗi cho phép ở mức tải 300 req/phút:**
  - Tổng request trong 30 ngày: `43,200 phút × 300 req/phút = 12,960,000 request`
  - Error budget (request): `12,960,000 × 1% = 129,600 request lỗi` (tương đương `432 phút × 300 req/phút = 129,600 request lỗi`)

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 170.0 ms / 1.0 | 0.0 / null / 1.0 | 0.8519 / 198.7 ms / 1.0 |
| `+ CircuitBreaker` (`max_attempts=1`, `results/chaos.json`) | 0.7681 / 170.1 ms / 1.0 | 0.0 / null / 0.13 | 0.8519 / 205.8 ms / 1.0 |
| `+ Retry` (`max_attempts=3`, `results/chaos.json`) | 1.0 / 232.3 ms / 1.29 | 0.0 / null / 0.304 | 0.8889 / 1168.1 ms / 1.407 |
| `+ Fallback` (`fallback_model="fallback-small"`, `results/chaos.json`) | 1.0 / 234.9 ms / 1.29 | 1.0 / 207.0 ms / 1.304 | 0.9136 / 1629.9 ms / 1.63 |

**B2.** Status được retry và lý do:
- **Retry:** Chỉ retry các lỗi tạm thời (transient): `429` (rate limit) và `5xx` (`500–599`, như `503`), vì các lỗi này có khả năng thành công khi thử lại sau một khoảng chờ có backoff + full jitter.
- **Không retry `4xx` khác (như `400`, `401`, `403`, `404`):** Đây là lỗi cố định (sai payload, thiếu/sai xác thực, không có quyền, sai endpoint), thử lại cũng cho cùng kết quả lỗi. Việc retry `400` hay `401` không cứu được request mà chỉ nhân tải vô ích (`amplification` tăng), tốn quota/chi phí và có thể kích hoạt khóa key hoặc gây retry storm.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- So với `starter` trong `results/before/chaos.json` (`success_rate = 0.8519`, `good_rate = 0.8519`, `ttft_ms.p95 = 198.7 ms`), khi bật retry (`max_attempts = 3`, có `fallback-small`) ở `results/chaos.json`:
  - `success_rate` tăng lên `0.9136` (74/81 request thành công), `amplification = 1.63`.
  - Tuy nhiên `ttft_ms.p95` tăng vọt từ `198.7 ms` lên `1629.9 ms` (vượt ngưỡng SLO `800 ms`), khiến `good_rate` (thành công **và** đạt TTFT SLO) giảm xuống `0.8272`.
- **Cơ chế đánh đổi:** Kịch bản `ratelimit` cắt ITPM xuống 15k/key và trả `429` kèm `retry-after ≥ 1 s`. Nếu chờ đủ `retry-after` (hoặc retry nhiều lần với `cap = 0.5 s` cộng thêm độ trễ xử lý), cửa sổ rate limit có thời gian hồi phục giúp tăng `success_rate`, nhưng tổng thời gian chờ trước token đầu tiên gần như chắc chắn vượt SLO `TTFT p95 ≤ 800 ms`.
- **Lựa chọn:** Giới hạn `cap = 0.5 s` trong `backoff_delay` và `max_attempts = 3` để ưu tiên không kéo dài vô hạn độ trễ TTFT của hệ thống, chấp nhận `429` nhanh hơn nếu rate limit kéo dài quá ngưỡng SLO thay vì giữ request treo quá lâu.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Từ `results/baseline.requests.jsonl`, thời gian phục vụ trung bình của một request là `W ≈ 0.419 s`. Với `S = 6` decode slot của `main-large`, thông lượng tối đa lý thuyết là `S / W = 6 / 0.419 ≈ 14.31 req/s` (khớp với `max_goodput_rps = 15.0` ở `results/before/ramp_meta.json`).
- Vì trong `baseline` và `chaos`, một mình tenant `shop` gửi 137 request (~10–14 req/s), nếu đặt `tenant_rate_per_s` quá thấp (như `5`) sẽ tự bóp `baseline`/`chaos` thành `429`. Ngược lại, đặt quá cao (như `15`) sẽ để `noisy` ở `fairness` chiếm kín `max_inflight` và làm `shop` bị `503`. Do đó chọn `tenant_rate_per_s = 13` (thấp hơn công suất bão hòa ~14.3 req/s và thấp hơn mức spam ~30 req/s của `noisy`) và `tenant_burst = 6` để hấp thụ cụm Poisson tự nhiên ở `baseline`/`chaos` mà vẫn chặn được `noisy`.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- **Vì sao trả `503` / `429` ngay tốt hơn xếp hàng:** Khi tải vượt 6 decode slot, để request xếp hàng vô hạn khiến thời gian chờ phình to, kéo *toàn bộ* request (kể cả `shop`) vượt ngưỡng `TTFT ≤ 800 ms` và làm sập goodput. Từ chối sớm (`503` khi `inflight >= max_inflight = 13`, `429` qua `TokenBucket`) giữ hàng đợi ngắn để các request được nhận luôn đạt SLO.
- **Số liệu trước** (starter `CONFIG`, `results/fairness.json` lúc `17:04:06`):
  - `shop`: `requests = 36`, `success_rate = 0.9722`, `good_rate = 0.1111`, `ttft_ms.p95 = 12685.1 ms`.
  - `noisy`: `requests = 305`, `success_rate = 0.9574`, `good_rate = 0.059`, `ttft_ms.p95 = 10361.6 ms`.
- **Số liệu sau** (`tenant_rate_per_s = 13`, `tenant_burst = 6`, `max_inflight = 13`, `results/fairness.json`):
  - `shop`: `success_rate = 0.9167`, `good_rate = 0.9167`, `ttft_ms.p95 = 584.8 ms` (`33` HTTP `200`, `3` HTTP `503`).
  - `noisy`: `success_rate = 0.4131`, `good_rate = 0.4131`, `ttft_ms.p95 = 572.6 ms` (`126` HTTP `200`, `170` HTTP `429`, `9` HTTP `503`).

**C3.** Token bucket khi có nhiều replica và bản production:
- Khi chạy **3 replica gateway**, `TokenBucket` lưu trong bộ nhớ (in-memory) khiến mỗi replica đếm độc lập: một tenant có thể dùng tới `3 × rate` và `3 × burst`, làm vỡ giới hạn chung.
- **Bản production cần:**
  - Lưu trạng thái bucket tập trung trên **Redis** và dùng **Lua script nguyên tử** (atomic check-and-decrement) để tránh race condition giữa các replica.
  - Giới hạn theo **token (TPM — input + output tokens)** thay vì chỉ đếm số request, vì một prompt dài tiêu tốn prefill và decode slot gấp nhiều lần prompt ngắn.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:
- Bảng so sánh từ `results/before/ramp.csv` (starter) và `results/ramp.csv` (policy sau khi sửa):

| `offered_rps` | Trước: `goodput_rps` / `ttft_p95_ms` | Sau: `goodput_rps` / `ttft_p95_ms` |
|---:|---|---|
| 4 | 3.5 / 167.8 ms | 3.5 / 164.3 ms |
| 8 | 6.33 / 206.0 ms | 6.33 / 204.2 ms |
| 12 | 11.83 / 419.8 ms | 11.83 / 420.2 ms |
| 16 | 15.0 / 932.0 ms | 16.33 / 603.4 ms |
| 20 | 6.83 / 1674.7 ms | 16.17 / 613.0 ms |
| 24 | 7.0 / 3252.7 ms | 16.33 / 639.3 ms |
| 28 | 3.17 / 5458.7 ms | 16.5 / 693.2 ms |

- **Nhận xét đầu gối:**
  - **Trước (starter, `results/before/ramp_meta.json`):** Đầu gối ở quanh `15–16 req/s` (`max_goodput_rps = 15.0`, `first_step_below_slo_rps = 16`). Quá đầu gối, goodput **sụp mạnh** từ `15.0` xuống `3.17 req/s` ở bậc `28 req/s` (`ttft_p95_ms = 5458.7 ms`).
  - **Sau (`results/ramp_meta.json`):** Nhờ token bucket và load shedding (`max_inflight = 13`), goodput **không bị sụp** sau đầu gối mà giữ ổn định và đạt `max_goodput_rps = 16.5 req/s` ở bậc `28 req/s` với `ttft_p95_ms = 693.2 ms` (đạt SLO `≤ 800 ms`).

**D2.** Kiểm Little's law:
- Theo định luật Little: $L = \lambda \cdot W$.
- Provider `main-large` có `S = 6` decode slot; từ `results/baseline.requests.jsonl`, thời gian phục vụ trung bình mỗi request là `W = 0.419 s`.
- Khi hệ thống bão hòa toàn bộ `L = S = 6` slot, thông lượng tối đa lý thuyết là:
  $$\lambda_{\max} = \frac{S}{W} = \frac{6}{0.419} \approx 14.31\text{ req/s}$$
- Đối chiếu với số đo thực nghiệm: `max_goodput_rps = 15.0 req/s` (`results/before/ramp_meta.json`) và `16.5 req/s` (`results/ramp_meta.json`), phù hợp với dự đoán lý thuyết (~14.3 req/s; phần chênh lệch nhẹ do dao động Poisson và có một phần nhỏ lưu lượng qua `fallback-small` 12 slot).

**D3.** Số replica cho 60 req/s và giả định:
- **Provider (`main-large`):** Mỗi replica xử lý được ~15 req/s. Để phục vụ `60 req/s` cần tối thiểu `60 / 15 = 4` replica ở mức tải 100%; để giữ `TTFT p95 ≤ 800 ms` dưới dao động Poisson (mục tiêu tải ≤ 75–80%) và có dự phòng N+1 khi 1 replica lỗi, cần **5–6 replica provider**.
- **Gateway:** Gateway chủ yếu I/O-bound (chờ stream SSE), tốn ít CPU, nên **2–3 replica gateway** sau load balancer là đủ cho tính sẵn sàng cao (N+1) và chịu tải `60 req/s`.
- **Giả định:** Phân bố độ dài prompt/output tương đương baseline (`W ≈ 0.414 s`), mỗi replica provider có 6 decode slot, gateway dùng Redis + Lua tập trung cho rate limiting, và giữ khoảng trống 20–25% headroom tránh chạm đầu gối.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule:
Trong cửa sổ SLO 30 ngày (`720 giờ`), công thức phần trăm error budget bị tiêu ở cửa sổ dài $T_{\text{long}}$ (giờ) với ngưỡng `burn_rate` $B$ là $\frac{B \times T_{\text{long}}}{720} \times 100\%$:
- **`page-fast`** (`severity: "page"`, `long = 60m` = `1h`, `short = 5m`, `burn_rate = 14.4`):
  - Tiêu `14.4 × 1 / 720 = 2%` error budget trong 1 giờ. Cửa sổ ngắn `5m` (= 1/12 cửa sổ dài) giúp tắt cảnh báo nhanh khi sự cố hết. Bắt được `fast_burn` (`error_ratio = 0.25`, burn `25×`) sau `34 phút` (`results/alerts.json`), đồng thời lọc được `blip` (chỉ kéo dài 3 phút).
- **`page-slow`** (`severity: "page"`, `long = 360m` = `6h`, `short = 30m`, `burn_rate = 6.0`):
  - Tiêu `6.0 × 6 / 720 = 5%` error budget trong 6 giờ. Bắt được `slow_burn` (`error_ratio = 0.08`, burn `8×`) sau `273 phút`, nhưng không kích hoạt với `chronic` (`2×`).
- **`ticket-chronic`** (`severity: "ticket"`, `long = 4320m` = `72h`, `short = 360m` = `6h`, `burn_rate = 1.0`):
  - Tiêu `1.0 × 72 / 720 = 10%` error budget trong 3 ngày. Mở ticket cho sự cố âm ỉ `chronic` (`error_ratio = 0.02`, burn `2×`) sau `2200 phút` để xử lý trong giờ làm việc mà không đánh thức on-call.
- **Kết quả kiểm thử (`results/alerts.json`):** `fast_burn_paged = true`, `slow_burn_paged = true`, `chronic_ticketed = true`, `chronic_paged = false`, `blip_paged = false`, `noise_pages = 0`.

**E2.** Runbook cảnh báo page nhanh (`page-fast`):
- **Triệu chứng:** Cảnh báo `page-fast` kích hoạt (cả cửa sổ `5m` và `60m` đều vượt `14.4×` burn rate), tỉ lệ lỗi (`503`/`429`) tăng vọt hoặc `TTFT p95 > 800 ms` khiến `good_rate` tụt mạnh.
- **Dashboard & log cần xem:**
  - Log JSON của gateway (`results/*.requests.jsonl`): kiểm tra các trường `status`, `reason` (`provider_503`, `provider_429`, `breaker_open`, `tenant_rate_limit`, `shed`), `tenant`, `model`, `fallback`, `attempts`, `ttft_ms`, `correlation_id`.
  - Trace/span OTel GenAI (`results/*.spans.jsonl`): kiểm tra `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.usage.input_tokens` và kiểm tra `/readyz` của gateway.
- **Các bước giảm thiểu theo thứ tự:**
  1. **Khoanh vùng theo `status` & `reason`:** Xác định lỗi đến từ provider (`503`/`429`), từ một tenant ồn (`tenant`), hay do nghẽn hàng đợi gateway (`shed`).
  2. **Nếu lỗi từ model chính (`main-large`):** Xác nhận `CircuitBreaker` đang mở đúng cách và đảm bảo `fallback_model = "fallback-small"` đang bật để chuyển lưu lượng sang model dự phòng.
  3. **Nếu do rate limit (`429`) hoặc một tenant spam:** Siết `tenant_rate_per_s` / `tenant_burst` cho tenant gây ồn để bảo vệ `shop` và giảm `provider_calls`.
  4. **Nếu hàng đợi phình làm tăng TTFT:** Giảm `max_inflight` để kích hoạt load shedding (`503` sớm), giữ TTFT của các request được nhận dưới `800 ms`.
- **Khi nào escalate:** Nếu đã bật fallback và siết tải nhưng tỉ lệ lỗi vẫn > `5%` sau `15–30 phút`, hoặc `fallback-small` cũng trả `503`/`429`, báo ngay cho SRE Lead và đội vận hành LLM provider kèm `correlation_id` mẫu.
- **Khi nào đóng cảnh báo:** Khi cả cửa sổ `5m` và `60m` đều hạ xuống dưới ngưỡng `14.4×`, `success_rate >= 0.99`, `ttft_ms.p95 <= 800 ms` ổn định ít nhất 15 phút và `/readyz` trả `200`.

**E3.** Postmortem sự cố `fast_burn` (không đổ lỗi):
- **Tóm tắt:** Sự cố `fast_burn` xảy ra từ phút `7800` trong kịch bản mô phỏng 30 ngày (`results/alerts.json`), kéo dài `60 phút` với tỉ lệ lỗi `error_ratio = 0.25` (burn rate `25×`). Cảnh báo `page-fast` phát hiện sau `34 phút`.
- **Tác động:** Tiêu thụ `4.66%` (`budget_consumed = 0.0466`) tổng error budget 30 ngày (~20.1 phút tương đương trong ngân sách 432 phút); không gây sập hoàn toàn dịch vụ nhưng làm giảm mạnh SLO khả dụng trong khung giờ sự cố.
- **Timeline (phút mô phỏng):**
  - `T+0` (phút `7800`): Tỉ lệ lỗi tăng đột biến lên `25%` (`burn_rate = 25×`).
  - `T+5` (phút `7805`): Cửa sổ ngắn `5m` vượt ngưỡng `14.4×`, cửa sổ dài `60m` bắt đầu tích lũy.
  - `T+34` (phút `7834`): Cửa sổ dài `60m` vượt `14.4×` $\Rightarrow$ `page-fast` bắn cảnh báo page on-call (`page_delay_min = 34`).
  - `T+60` (phút `7860`): Sự cố kết thúc, tỉ lệ lỗi trở về nền bình thường; cửa sổ ngắn `5m` tắt nhanh sau đó.
- **Nguyên nhân gốc giả định:** Suy giảm năng lực đột ngột phía upstream provider (trả `503` hoặc nghẽn slot decode) vượt quá khả năng bù đắp tức thời của retry hoặc chậm kích hoạt fallback trước khi cảnh báo nổ.
- **Điều làm tốt:** Hệ thống cảnh báo multi-window (`60m / 5m`, `14.4×`) phát hiện đúng sự cố thật mà không tạo bất kỳ cảnh báo giả nào (`noise_pages = 0`, `blip_paged = false`).
- **Điều cần cải thiện:** Độ trễ phát hiện `34 phút` khiến sự cố tiêu `4.66%` budget trước khi on-call được page; cần tự động hóa chuyển fallback và kiểm tra ngưỡng `CircuitBreaker` nhạy hơn khi tỉ lệ `503` tăng cao.
- **Action items:**
  1. *(SRE On-call)* Rà soát lại runbook `page-fast` và kiểm thử tự động chuyển `fallback-small` khi `main-large` lỗi > 20%.
  2. *(Platform Team)* Bổ sung dashboard theo dõi real-time `fallback_share` và `amplification` theo từng model để phát hiện sớm trước khi chạm ngưỡng page.
  3. *(Service Owner)* Kiểm tra lại `breaker_failure_threshold` và `breaker_reset_s` định kỳ qua `python lab.py chaos`.

## Ghi chú dùng AI

- **Công cụ đã dùng:** Antigravity (Gemini).
- **Mục đích sử dụng:** Giải thích các khái niệm SRE (TTFT/TPOT, error budget, exponential backoff + full jitter, Little's law, multi-window burn rate), hướng dẫn đọc log/kết quả và rà soát đối chiếu báo cáo với rubric trước khi nộp.
- **Cách kiểm chứng:** Tự chạy toàn bộ kịch bản trên máy (`python lab.py all`, `python -m labkit`), tự kiểm tra và đối chiếu mọi số liệu, tỷ lệ và kết quả trong `REPORT.md` khớp trực tiếp với các tệp JSON/CSV trong thư mục `results/`. Không đưa API key hay thông tin nhạy cảm vào prompt.
