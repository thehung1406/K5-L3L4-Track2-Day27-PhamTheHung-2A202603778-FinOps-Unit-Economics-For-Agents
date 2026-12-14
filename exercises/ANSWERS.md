# Bài làm Ngày 27 · FinOps

Họ tên: Phạm Thế Hùng
Mã sinh viên: 2A202603778

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Chạy `cost_calculator.py` cho kết quả:
   - **A (Sonnet 5.5):** `$0.0100/call`, `$0.1652/resolved ticket` (`$15.20 / 92`).
   - **B (Haiku 5.5):** `$0.0005/call`, `$0.6486/resolved ticket` (`$45.40 / 70`).
   - Cấu hình B rẻ hơn A **20 lần per call**, nhưng lại **đắt hơn 3.93 lần per resolved ticket**. Term chiếm phần lớn chi phí của B là **chi phí human escalation**: `$45.00 / $45.40 = 99.1%` (30 ticket không giải quyết được × `$1.50`).
2. Chi phí LLM + tool cho 100 ticket của A là `$3.20` (8 ticket escalate), của B là `$0.40` (30 ticket escalate). Giải phương trình hoà vốn `(3.20 + 8H) / 92 = (0.40 + 30H) / 70` thu được **`H ≈ $0.0851/ticket`** (~8.5 cent). Hễ chi phí escalate vượt quá `$0.0851` thì A (Sonnet) rẻ hơn B (Haiku) trên mỗi ticket giải quyết được.
3. Đo theo "requests served" hay "per token" bỏ qua số vòng gọi lặp/retry của agent, tỷ lệ hoàn thành công việc thực tế (resolution rate) và chi phí hậu quả ở khâu sau (nhân sự xử lý lại/escalation). Tối ưu mù theo đơn giá token dễ làm đội tổng chi phí vận hành thực tế (như trường hợp B rẻ hơn 20× per call nhưng đắt hơn gần 4× per resolved ticket).

## Bài 2 · Visibility & attribution

1. Theo báo cáo showback môi trường `prod` (`exercises/showback.md`):
   - **acme** tốn nhất: `$0.1320` (**40.8%**), tiếp theo là `lawfirm` (`$0.1160`, 35.8%), `startup_x` (`$0.0487`, 15.1%), và `(untagged)` (`$0.0270`, **8.3%** — đến từ `req-012` không có cả `tenant` lẫn `team_id`).
   - Tỷ lệ spend prod thiếu ít nhất 1 trong 3 tag bắt buộc (`user_id`, `feature`, `model`) là **5.8%** (`$0.01875 / $0.32375`, từ `req-007` thiếu `user_id` và `req-008` thiếu `feature`).
   - Phần `(untagged)` **8.3% (`$0.0270`)** lớn hơn khoảng cách giữa `acme` và `lawfirm` (`$0.0160`), nên nếu phần này thực chất thuộc `lawfirm` thì câu trả lời "tenant nào tốn nhất" sẽ đảo ngược hoàn toàn.
2. Luật ở gateway để `untagged_share` về 0 mà không chặn nhầm request hợp lệ:
   - **Tự động gán (server-side enrichment)** các tag từ ngữ cảnh xác thực thay vì phó mặc cho client: suy ra `tenant` và `feature` từ API key / service token, `user_id` từ JWT/session (hoặc service account cho batch job), và lấy `model` trực tiếp từ request body.
   - Triển khai theo 2 giai đoạn: bật **warn/log** trước ở dev/staging để phát hiện caller thiếu tag, sau đó mới bật **reject HTTP 400** ở `prod` cho mọi request vẫn thiếu tag bắt buộc.
3. Nên bắt đầu bằng **showback** trước rồi mới tiến tới chargeback, để các team nhìn thấy chi phí của mình và tối ưu mà không gây xung đột ngân sách đột ngột khi dữ liệu attribution còn đang hoàn thiện (vẫn còn 8.3% untagged). **Rủi ro của showback:** vì không bị trừ ngân sách thật ("không đau ví"), các team có thể thờ ơ với báo cáo và không ưu tiên tối ưu chi phí nếu không kèm mục tiêu/quota rõ ràng.

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate 90% (`human_cost_usd = 0`), ngưỡng được chọn là **0.6**:
   - Resolution: **90.5%**, escalation rate: **17.4%**, cost: **`$0.00199/resolved`**.
   - So với baseline 100% Sonnet (resolution 98.3%, **`$0.00819/resolved`**), ngưỡng 0.6 tiết kiệm **75.6%** cost per resolved ticket.
2. Khi chạy lại với `human_cost_usd = 1.5`:
   - Ngưỡng tối ưu nhảy từ **0.6 lên 1.0** (`resolution 98.3%`, `$0.03454/resolved`; trong khi ngưỡng 0.6 vọt lên `$0.15945/resolved`, còn gọi thẳng Sonnet là `$0.03413/resolved`).
   - **Lý do:** Mỗi ticket agent làm sai tốn tới `$1.50` cho người xử lý — đắt gấp ~180 lần một lần gọi Sonnet (`~$0.008`). Tiết kiệm vài phần nghìn USD tiền LLM không bù nổi chi phí escalation, nên tối ưu kinh tế buộc hệ thống phải ưu tiên resolution rate cao nhất.
3. Ở ngưỡng **1.0** (`escalation_rate = 100%`), cascade có cost **`$0.00860/resolved`**, đắt hơn gọi thẳng Sonnet (**`$0.00819/resolved`**). Cơ chế: mọi ticket bị escalate đều phải **trả tiền cả hai lần gọi** (gọi Haiku trước rồi mới gọi Sonnet), nên khi tỷ lệ escalate tiến tới 100%, toàn bộ chi phí gọi Haiku trở thành khoản chi thừa.
4. Trước khi đưa ngưỡng vào production cần kiểm thêm:
   - **Hiệu chuẩn confidence (calibration)** trên traffic thật (model nhỏ dễ tự tin sai trên dữ liệu ngoài phân phối).
   - **Latency p95/p99** cho các ticket bị escalate (vì phải chạy tuần tự 2 model).
   - **Chi phí human escalation thực tế** và độ dịch chuyển phân phối ticket dễ/khó (data drift) theo thời gian.
   - Chạy **shadow/canary test** và kiểm tra qua **cut-validation gate** (Bài 7) trước khi bật 100%.

## Bài 4 · Prompt caching

1. Trên Sonnet 5.5 (`read_mult = 0.05`):
   - **TTL 5 phút** (`write_mult = 1.25`): hit rate hoà vốn = `(1.25 - 1) / (1.25 - 0.05) =` **20.8%**.
   - **TTL 1 giờ** (`write_mult = 2.00`): hit rate hoà vốn = `(2.00 - 1) / (2.00 - 0.05) =` **51.3%**.
   - Nên trả thêm cho TTL 1 giờ khi traffic có khoảng nghỉ giữa các request chung prefix nằm trong khoảng **5 phút đến 1 giờ** (ví dụ phiên làm việc dài của từng tenant/agent hoặc workload thưa) khiến TTL 5 phút bị hết hạn liên tục (hit < 20.8%), trong khi TTL 1 giờ duy trì được hit rate cao vượt ngưỡng 51.3%.
2. Prompt caching khớp **prefix liên tiếp tính từ token đầu tiên**. Đặt `order ID` lên đầu làm token đầu khác nhau giữa mọi đơn hàng, phá vỡ toàn bộ 8.000 token ổn định phía sau (`shared_prefix_tokens = 0`; trong mô phỏng 10 request chỉ đạt **2 hit / 8 miss** thay vì **9 hit / 1 miss** khi đặt phần ổn định lên đầu). Tệ hơn, mỗi lần miss hệ thống vẫn phải trả **write premium** (1.25× hoặc 2.0×), làm chi phí cao hơn cả khi không bật cache.
3. Sau khi cache ở hit rate 80%, chi phí còn **`$0.01004/req`** (`$30,120/tháng` so với `$64,200/tháng` không cache), trong đó 500 output token (`$0.00500`) chiếm **49.8%** (~một nửa) tổng chi phí request. Đòn bẩy tiếp theo là tối ưu **output và model**: rút gọn câu trả lời / ép định dạng ngắn gọn (`max_tokens`, structured output), dùng **model cascade** (Bài 3) cho các yêu cầu dễ, hoặc dùng **Batch API (-50%)** cho tác vụ không cần realtime.
4. (tuỳ chọn) Chưa thực hiện trên `llama.cpp` do bài làm chạy offline.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **0.85** (ngưỡng trong `semantic_cache.py`): có **8 hits**, trong đó **7 false hits** → **false-hit rate = 88%** (`7/8`). Với `entity_guard`, false hits giảm về **0** (còn `1 hit, 0 false`).
   - **Hậu quả cho khách hàng:** Trả sai thông tin đơn hàng/khuyến mãi (ví dụ hỏi đơn `#48291` nhận trạng thái đơn `#48213`, hỏi mã `SALE20` nhận thông tin `SALE50`) và nghiêm trọng hơn là **rò rỉ thông tin cá nhân (PII)** như số điện thoại/đơn hàng của khách khác.
2. Tăng ngưỡng lên **0.95** không phải lời giải tốt vì số hits rơi về **0** (`0 hits, 0 false hits`). Trên tập dữ liệu, các cặp near-miss đạt similarity tới `0.892–0.930` — cao hơn cả toàn bộ các cặp paraphrase hợp lệ (cao nhất chỉ `0.924`, phần lớn `0.509–0.832`). Nâng ngưỡng để tránh false hit sẽ triệt tiêu luôn khả năng hit của paraphrase, làm cache vô dụng.
3. `entity_guard` chỉ bắt token có chữ số nên sẽ bỏ sót các khác biệt quan trọng không chứa số:
   - **Phủ định / khẳng định** ("có" vs "không", "được" vs "chưa").
   - **Tên riêng, tên sản phẩm, địa danh** ("Hà Nội" vs "TP.HCM", "gói Pro" vs "gói Free").
   - **Thời gian/số lượng viết bằng chữ** ("thứ hai" vs "thứ sáu", "hôm qua" vs "tuần trước").
   - **Ngữ cảnh người dùng/tenant** (cùng câu "đơn gần nhất của tôi ở đâu?" nhưng hai tài khoản khác nhau).
4. Với embedding thật (như Gemini), các câu paraphrase có điểm cao hơn, nhưng các cặp near-miss (giống nhau gần như toàn bộ câu chữ lẫn ý định, chỉ khác 1 mã số) cũng đạt similarity rất cao (~0.95–0.99). Do đó bẫy near-miss **không tự biến mất mà càng dễ lọt qua ngưỡng cao** — vẫn bắt buộc phải dùng entity/tenant guard hoặc chỉ bật semantic cache cho nhóm câu hỏi FAQ tĩnh, không chứa trạng thái cá nhân.

## Bài 6 · Log sampling

1. Kết quả chạy `sampler.py` trên 5.000 trace (50.000 log):
   - Giữ **8,538 / 50,000 log** → mức giảm **5.9×** (giữ nguyên **98/98 ERROR**, giảm chi phí cho 1M log/ngày loại 4 KB từ **`$2.10/ngày` xuống `$0.36/ngày`**).
   - Thấp hơn mức "10–100×" trên slide vì tập giả lập có tỷ lệ `must_keep_trace` khá cao (**567 / 5,000 = 11.3%** trace rơi vào ERROR/WARN/chậm > 10s/cost > `$1`, riêng nhóm này đã giữ 100% tương đương 5,670 log, tạo trần giảm < 8.8×), cộng thêm 6/10 log là INFO (giữ 10% nên giữ thêm ~2,660 log). Trong hệ thống production có tỷ lệ lỗi/outlier thấp hơn (< 1%) và log DEBUG chiếm áp đảo, mức giảm sẽ đạt 10–100×.
2. Dùng chung một `bucket(trace_id)` cho mọi log của cùng một trace để đảm bảo **tính nhất quán ở mức trace (trace-level coherence)**: khi một trace bình thường được chọn mẫu, ta có đủ toàn bộ chuỗi bước của agent để đọc hiểu ngữ cảnh. Nếu tung đồng xu độc lập từng log, mỗi trace chỉ còn các dòng rời rạc, rất khó debug.
3. Head sampling phải quyết định giữ/bỏ **ngay lúc request bắt đầu**, khi chưa biết tổng latency, tổng cost hay kết quả bước cuối. Vì vậy head sampling sẽ **bỏ sót ~90% (INFO) đến 99% (DEBUG)** các trace chạy chậm > 10s, trace vượt `$1` (do agent lặp/retry nhiều), và các trace khởi đầu bình thường nhưng phát sinh lỗi ở bước sau.
4. Để đội debug xem được pattern của request bình thường mà không vỡ ngân sách log:
   - Áp dụng **rate-limited sampling theo từng feature/route** (ví dụ giữ tối đa N trace bình thường mỗi phút thay vì % cố định tăng tuyến tính theo traffic).
   - Tách **structured trace summary/metrics** (1 event nhỏ mỗi trace) khỏi raw DEBUG logs.
   - Hỗ trợ **dynamic sampling tạm thời** (tăng tỷ lệ giữ log cho riêng 1 `feature` hoặc `user_id` trong 15–30 phút có TTL tự động tắt).

## Bài 7 · Cut-validation gate

Kết quả chạy `gate.py` trên cả 4 ứng viên (baseline: `eval 0.920`, SLO: `min_eval 0.90`, `max_eval_drop 0.02`, `p95_latency <= 4000 ms`, `p95_ttft <= 800 ms`):
- `cut_cascade_th06.json`: `eval 0.905`, `p95 latency 3900 ms`, `p95 TTFT 700 ms`, `cost -76%` → **PASS (`exit=0`)**.
- `cut_haiku_only.json`: `eval 0.818`, `p95 latency 1900 ms`, `p95 TTFT 300 ms`, `cost -94%` → **FAIL (`exit=1`)** `[eval_below_min, eval_regression]`.
- `cut_scale_to_zero.json`: `eval 0.920`, `p95 latency 9400 ms`, `p95 TTFT 8900 ms`, `cost -17%` → **FAIL (`exit=1`)** `[latency_p95, ttft_p95]`.
- `cut_prefix_order_id_first.json`: `eval 0.920`, `p95 latency 3350 ms`, `p95 TTFT 560 ms`, `cost +11%` → **FAIL (`exit=1`)** `[no_savings]`.

1. Ứng viên rẻ nhất là **`cut_haiku_only.json` (100% Haiku 5.5, giảm 94% cost)**. Nó vẫn bị loại vì vi phạm đồng thời 2 tiêu chí chất lượng: `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (giảm `0.102`, vượt xa giới hạn `0.020`).
2. `cut_scale_to_zero.json` fail do cold start ban đêm đẩy `p95 TTFT` lên `8900 ms` (> `800 ms`) và `p95 latency` lên `9400 ms` (> `4000 ms`). Để giữ phần lớn khoản tiết kiệm mà vẫn đạt SLO TTFT: giữ **`min_replicas = 1` trên GPU nhỏ/quantized** cho lưu lượng thấp ban đêm, hoặc **route fallback tự động sang API hosted** trong lúc replica self-hosted đang warm-up rồi mới chuyển traffic về khi sẵn sàng (kết hợp scheduled pre-warm trước giờ cao điểm).
3. Gate bắt buộc fail khi cost **không giảm** (`cut_prefix_order_id_first.json` tăng `+11%` vì miss cache nhưng vẫn trả write premium) bởi mục tiêu của đợt thay đổi là cắt giảm chi phí. Nếu không chặn `no_savings`, các cấu hình tối ưu sai sẽ lọt lên production, vừa tăng độ phức tạp hệ thống vừa làm tốn tiền hơn baseline.
4. Nên gắn script vào **CI/CD pipeline** (check tự động trên Pull Request và bước pre-deploy gate trước khi đổi cấu hình router, prompt template, cache policy hoặc infra scaling). Quyền **override** chỉ nên cấp cho **Tech Lead / On-call SRE cùng Product/FinOps Owner**, bắt buộc ghi audit log nêu rõ lý do (ví dụ xử lý sự cố khẩn cấp) và gắn thời hạn/ticket để khắc phục.
