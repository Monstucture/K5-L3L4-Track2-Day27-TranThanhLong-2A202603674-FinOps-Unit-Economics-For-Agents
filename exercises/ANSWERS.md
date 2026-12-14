# Bài làm Ngày 27 · FinOps

Họ tên: Tran Thanh Long
Mã sinh viên: 2A202603674

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh cấu hình A (Sonnet) và B (Haiku):**
   - **Per call:** B (`$0.0005/call`) rẻ hơn A (`$0.0100/call`) đúng **20 lần**.
   - **Per resolved ticket:** B (`$0.6486/resolved ticket`) lại đắt hơn A (`$0.1652/resolved ticket`) khoảng **3.93 lần** (`0.6486 / 0.1652`).
   - **Term chiếm phần lớn cost của B:** chi phí human escalation (`30 ticket × $1.50 = $45.00` trên tổng `$45.40`, chiếm **99.1%** tổng chi phí của B).
2. **Điểm hoà vốn cho chi phí escalation (`H`):**
   - Giải `(3.20 + 8H) / 92 = (0.40 + 30H) / 70` ⇒ `187.2 = 2200H` ⇒ **`H ≈ $0.0851/ticket`** (~8.5 cents). Chỉ khi chi phí xử lý bằng người thấp hơn `$0.085/ticket` thì B mới rẻ hơn A; với mọi mức lương nhân sự thực tế, A luôn hiệu quả hơn.
3. **Vì sao "requests served" hay "per token" dễ đánh lừa:**
   - Giá per token/per call không phản ánh **tỉ lệ giải quyết thành công**, **số vòng retry/loop**, **chi phí tool**, và **chi phí escalate sang người**. Model rẻ per call nhưng chất lượng thấp sẽ làm tăng retry và đẩy nhiều ticket sang con người, kéo tổng **cost per business outcome (resolved ticket)** tăng mạnh.

## Bài 2 · Visibility & attribution

1. **Trả lời CFO ("tenant nào tốn nhất tháng này?"):**
   - Trên môi trường prod (tổng `$0.3237`), tenant tốn nhất là **`acme`** (`$0.1320`, chiếm **40.8%**), tiếp theo là **`lawfirm`** (`$0.1160`, **35.8%**) và **`startup_x`** (`$0.0487`, **15.1%**).
   - Nhóm **`(untagged)`** chiếm `$0.0270` (**8.3%** spend prod theo tenant; và tỉ lệ spend prod thiếu ít nhất một tag bắt buộc là **5.8%**). Phần không gắn nhãn này làm sai lệch phân bổ — nếu thực chất thuộc về `lawfirm`, `lawfirm` có thể vượt `acme` (`$0.1160 + $0.0270 = $0.1430 > $0.1320`).
2. **Luật ở gateway để đưa `untagged_share` về 0 mà không chặn nhầm request hợp lệ:**
   - Gắn **API key / service token riêng theo từng `(tenant, feature, env)`** để gateway tự suy ra và điền tag mặc định ở server-side; đồng thời triển khai theo 2 giai đoạn: (1) cảnh báo/log thiếu tag ở staging & canary, (2) chỉ bật hard-reject (`400 Bad Request`) ở gateway khi thiếu tag bắt buộc trên prod sau khi mọi client đã migrate.
3. **Bắt đầu bằng showback hay chargeback:**
   - Bắt đầu bằng **showback** (hiển thị chi phí để các team tự điều chỉnh) trước khi chuyển sang chargeback, nhất là khi vẫn còn `8.3%` spend chưa quy được tenant.
   - **Rủi ro của showback:** không có chế tài ngân sách trực tiếp nên các team có thể xem báo cáo nhưng chậm tối ưu hoặc phớt lờ cảnh báo chi phí.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng chọn với gate 90% (`human_cost_usd = 0`):**
   - Ngưỡng được chọn là **`0.6`**: đạt **90.5%** resolution rate, escalation rate **17.4%**, chi phí **`$0.00199/resolved`**.
   - So với baseline 100% Sonnet (`$0.00819/resolved`, resolution 98.3%), cascade tiết kiệm **75.7%** cost per resolved ticket (`1 - 0.00199 / 0.00819`).
2. **Khi chạy lại với `human_cost_usd = 1.5`:**
   - Ngưỡng tối ưu nhảy lên **`1.0`** (`$0.03454/resolved`, resolution 98.3%, escalate 100%), thậm chí gọi thẳng Sonnet (`$0.03413/resolved`) còn rẻ hơn mọi ngưỡng cascade.
   - **Lý do:** chi phí mỗi ticket thất bại (`$1.50`) lớn hơn chi phí gọi Sonnet (~`$0.008`) gần 200 lần, nên mỗi phần trăm resolution mất đi do giữ lại ở Haiku tốn nhiều tiền escalation hơn rất nhiều so với tiền model tiết kiệm được.
3. **Khi nào cascade đắt hơn gọi thẳng Sonnet:**
   - Ở ngưỡng **`1.0`** (`$0.00860/resolved` > `$0.00819/resolved` của 100% Sonnet), khi gần như mọi ticket đều bị escalate.
   - Do cơ chế cascade **luôn phải trả cả 2 lần call (Haiku + Sonnet)** cho các ticket bị escalate, khi tỉ lệ escalate quá cao, chi phí gọi Haiku bị lãng phí vượt quá khoản tiết kiệm từ số ít ticket không escalate.
4. **Cần kiểm thêm gì trước khi đưa lên production:**
   - Kiểm tra trên **tập eval thực tế (production traffic)**, độ hiệu chuẩn (calibration) của confidence score theo từng loại câu hỏi/domain, **p95 latency & TTFT** (do ticket escalate phải chờ tuần tự 2 model), phân bố drift theo thời gian, và chạy **shadow/canary rollout** kèm cut-validation gate.

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn (Sonnet 5.5):**
   - **TTL 5 phút** (`write = 1.25x, read = 0.05x`): `0.25 / 1.20 =` **20.8%**.
   - **TTL 1 giờ** (`write = 2.00x, read = 0.05x`): `1.00 / 1.95 =` **51.3%**.
   - **Khi nào nên trả thêm cho TTL 1 giờ:** khi traffic thưa hơn (khoảng cách giữa các request cùng prefix > 5 phút nhưng < 1 giờ, ví dụ session agent kéo dài hoặc batch/internal tool) khiến TTL 5 phút liên tục hết hạn và hit rate thấp hơn nhiều so với mức đạt được ở TTL 1 giờ.
2. **Vì sao layout "order ID lên đầu" làm hit rate gần như về 0 mà vẫn trả write premium:**
   - Prefix cache khớp theo **exact prefix từ token đầu tiên** (`shared_prefix_tokens = 0` khi `order_id` khác nhau). Với 10 request mẫu, layout ổn định trước đạt **9 hit / 1 miss**, còn layout đặt order ID lên đầu chỉ đạt **2 hit / 8 miss** (chỉ hit khi trùng đúng `order_id`). Mỗi lần miss, hệ thống vẫn phải **ghi lại toàn bộ 8,020 token vào cache với giá write premium (1.25x)** nên tổng chi phí còn cao hơn không bật cache.
3. **Tỉ trọng output sau khi cache và đòn bẩy tiếp theo:**
   - Với Sonnet 5.5 (`500` output tokens = `$0.00500`), sau khi bật cache 80% hit (`$0.01004/req`), **output chiếm ~49.8% (~50%) tổng chi phí request** (tăng từ 23.4% trước khi cache).
   - **Đòn bẩy tiếp theo:** kiểm soát độ dài output (`max_tokens`, prompt trả lời ngắn gọn/structured output), dùng **model routing/cascade** sang model nhỏ hơn cho câu dễ, hoặc dùng **Batch API** (giảm 50% cả output) cho workload bất đồng bộ.
4. *(Tuỳ chọn — chưa chạy thí nghiệm llama.cpp trong bài nộp offline này.)*

## Bài 5 · Semantic-cache trap

1. **Ở ngưỡng `0.85` (ngưỡng trong `semantic_cache.py`):**
   - Có **8 hits**, trong đó **7 false hits** → **false-hit rate = 88%** (`7/8`).
   - **Hậu quả:** khách hỏi về đơn `#48291` hoặc mã `SALE20` lại nhận câu trả lời của đơn `#48213` hoặc mã `SALE50` — gây sai thông tin giao dịch/hoàn tiền, thậm chí **rò rỉ dữ liệu cá nhân của khách hàng khác** (số điện thoại, địa chỉ, trạng thái đơn).
2. **Vì sao tăng ngưỡng lên `0.95` không phải lời giải tốt:**
   - Ở ngưỡng `0.95`, **hits = 0** (cả true hits lẫn false hits đều bằng 0). Cache mất hoàn toàn tác dụng tiết kiệm chi phí, trong khi vẫn tốn thêm chi phí & latency gọi embedding cho mọi request.
3. **Loại khác biệt `entity_guard` (chỉ kiểm từ chứa chữ số) sẽ bỏ sót:**
   - Từ phủ định/đối lập (**"có"** vs **"không"**, **"được"** vs **"không được"**), ngày tháng/số lượng viết bằng chữ (**"thứ hai"** vs **"chủ nhật"**), tên sản phẩm/địa danh/chi nhánh không có chữ số (**"Hà Nội"** vs **"TP.HCM"**), hoặc ngữ cảnh theo **user_id/tenant** khác nhau.
4. **Tác động của embedding thật lên bẫy near-miss:**
   - Embedding ngữ nghĩa thật đẩy điểm similarity của các câu **paraphrase** lên cao hơn, nhưng đồng thời các câu **near-miss** (cùng cấu trúc/ý định, chỉ khác một mã đơn hay số điện thoại) cũng có similarity rất cao (thường > 0.90). Vì vậy embedding mạnh hơn **không tự loại bỏ được bẫy near-miss** — thậm chí có thể làm false hit tăng ở ngưỡng thấp nếu không kết hợp **entity guard / tenant-scoped cache key**.

## Bài 6 · Log sampling

1. **Mức giảm volume đo được:**
   - Từ **50,000 log** giảm còn **8,538 log** (**giảm 5.9×**), vẫn giữ trọn **98/98 ERROR**; chi phí mẫu (1M log/ngày, 4 KB/log) giảm từ **`$2.10/ngày` → `$0.36/ngày`**.
   - **Vì sao thấp hơn mức 10–100× trên slide:** vì ~10% trace rơi vào luật `must_keep_trace` (5% WARN + 2% ERROR + 3% chậm > 10s + 1% cost > $1) nên được giữ **100% cả 10 log**; cộng thêm 10% INFO của ~90% trace bình thường làm tổng lượng giữ lại quanh ~17% (`1 / 0.17 ≈ 5.9×`).
2. **Vì sao dùng chung `bucket(trace_id)` cho mọi log trong cùng một trace:**
   - Để quyết định giữ/bỏ **nhất quán ở cấp trace** — khi một trace được chọn giữ lại, ta có đầy đủ chuỗi các bước (step 0 → step 9) để debug end-to-end, tránh tình trạng log rời rạc từng mảnh vô nghĩa khi tung đồng xu độc lập cho mỗi dòng log.
3. **Head sampling sẽ bỏ sót gì:**
   - Head sampling quyết định ngay khi request vừa bắt đầu, nên **chưa biết** request đó có chạy chậm > 10s, có phát sinh `ERROR/WARN` ở các bước sau, hay có retry/loop tốn > `$1` hay không. Kết quả là head sampling bỏ sót tới ~90–99% các trace chậm và trace cost outlier.
4. **Cách cho đội debug xem pattern của request bình thường mà không vỡ ngân sách:**
   - Giữ tỉ lệ sample nhỏ cố định cho traffic bình thường (ví dụ 1–5% toàn trace theo `bucket(trace_id)` hoặc stratified sampling theo `feature`/`tenant`), kết hợp **dynamic/temporary sampling rule** (tăng tỉ lệ sample cục bộ cho đúng 1 `feature` hoặc 1 `user_id` trong khung giờ ngắn khi cần điều tra) và xuất **metrics/aggregates** cho 100% traffic thay vì lưu raw log.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất và lý do bị loại:**
   - **`cut_haiku_only.json` (100% Haiku 5.5)** rẻ nhất, giảm tới **-94%** cost per resolved ticket (`p95 latency 1900ms`, `p95 TTFT 300ms`).
   - Tuy nhiên bị loại với 2 lỗi: **`eval_below_min`** (eval `0.818` < ngưỡng tối thiểu `0.90`) và **`eval_regression`** (giảm `0.102` so với baseline `0.920`, vượt quá mức cho phép).
2. **Cách xử lý cho `cut_scale_to_zero.json` (giữ tiết kiệm nhưng qua SLO TTFT):**
   - Ứng viên này giữ nguyên eval `0.920` và giảm **-17%** cost, nhưng FAIL cả `latency_p95` (`9400ms`) và `ttft_p95` (`8900ms`) do cold start.
   - **Giải pháp:** duy trì **minimum warm replica (min=1)** hoặc **scheduled pre-warming** theo khung giờ traffic, kết hợp **fallback sang API hosted (như Sonnet/Haiku)** cho các request đầu tiên trong lúc container đang khởi động để loại bỏ cold-start spike ở p95 TTFT.
3. **Vì sao gate phải fail khi cost không giảm (`cut_prefix_order_id_first.json`):**
   - Ứng viên đặt order ID lên đầu làm cost **tăng +11%** (`no_savings`). Nếu gate không kiểm tra tiết kiệm thực tế, một thay đổi "tối ưu trên giấy" nhưng cấu hình sai có thể được ship vào production, vừa thêm độ phức tạp vận hành vừa làm tăng hoá đơn.
4. **Vị trí gắn script trong quy trình và quyền override:**
   - Gắn trực tiếp vào **CI/CD pipeline** (chặn merge/deploy khi thay đổi prompt, model, router config, hoặc infra scaling; exit code `1` làm fail job) và chạy lại trên **staging/canary** trước khi rollout 100%.
   - **Quyền override:** chỉ giới hạn cho **Tech Lead / Engineering Manager cùng Product/FinOps owner** (cần ghi rõ lý do, thời hạn rollback, và cảnh báo theo dõi sự cố — ví dụ khi cần cắt khẩn cấp do sự cố ngân sách hoặc outage của provider).
