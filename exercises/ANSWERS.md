# Bài làm Ngày 27 · FinOps

Họ tên: Lương Đức Anh
Mã sinh viên: 2A202603931

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh cấu hình A (Sonnet) và B (Haiku):**
   - **Per call:** B tốn `$0.0005/call`, A tốn `$0.0100/call` → B rẻ hơn **20 lần** per call.
   - **Per resolved ticket:** A tốn `$0.1652/resolved ticket` (`$15.20 / 92`), B tốn `$0.6486/resolved ticket` (`$45.40 / 70`) → B đắt hơn **3.93 lần** per resolved ticket.
   - **Term chiếm phần lớn cost của B:** chi phí **human escalation** chiếm `$45.00 / $45.40` (**99.1%** tổng cost của B; 30 ticket escalate × `$1.50`), trong khi model calls và tool cost mỗi loại chỉ `$0.20` (0.44%).
2. **Giá trị `human_cost_usd` để A và B hoà nhau:**
   - Giải phương trình `(3.20 + 8H) / 92 = (0.40 + 30H) / 70` → `2200H = 187.2` → **`H ≈ $0.0851/ticket`** (khoảng 8.5 cent/lần escalate). Khi chi phí escalation vượt `$0.0851`, Sonnet rẻ hơn Haiku tính trên mỗi ticket giải quyết được.
3. **Vì sao đo "requests served" hay "per token" dễ đánh lừa:**
   - Hai chỉ số này bỏ qua **chất lượng giải quyết (resolution rate)**, **số vòng lặp/retry** của agent và **chi phí downstream** (tool call, human escalation). Tối ưu theo cost/token dễ đẩy đội vận hành chọn model rẻ hơn nhưng giải quyết kém hơn, làm tổng chi phí trên mỗi đơn vị giá trị nghiệp vụ (*cost per resolved ticket*) tăng vọt.

## Bài 2 · Visibility & attribution

1. **Tenant tốn nhất & tác động của `(untagged)`:**
   - Theo bảng showback prod (`Tổng = $0.3237`), tenant tốn nhất là **`acme` (`$0.1320`, chiếm 40.8%)**, theo sau là `lawfirm` (`$0.1160`, 35.8%) và `startup_x` (`$0.0487`, 15.1%).
   - Nhóm **`(untagged)` chiếm `$0.0270` (8.3%)** theo tenant (và tỷ lệ spend prod thiếu tag bắt buộc là **5.8%** từ `req-007` thiếu `user_id` và `req-008` thiếu `feature`). Vì chênh lệch giữa `acme` và `lawfirm` chỉ là `$0.0160` (5.0%), nhỏ hơn phần `(untagged)` (`$0.0270`, 8.3%), nên nếu toàn bộ phần `(untagged)` thực chất thuộc về `lawfirm` thì `lawfirm` mới là tenant tốn nhất (`$0.1430` > `$0.1320`).
2. **Luật ở gateway để `untagged_share` về 0 mà không chặn nhầm request hợp lệ:**
   - Gắn cứng `tenant` và `feature` (hoặc default `feature` theo route/service) vào **virtual API key / service token** tại gateway thay vì bắt client tự truyền thủ công; với `user_id`, trích tự động từ JWT/session ở lớp gateway.
   - Triển khai theo hai pha: pha đầu ở chế độ **warn/audit** (ghi cảnh báo + điền fallback theo key) cho đến khi log thiếu tag về 0, sau đó mới bật **reject (HTTP 400)** cho request prod thiếu tag bắt buộc.
3. **Bắt đầu bằng showback hay chargeback:**
   - Nên bắt đầu bằng **showback** (minh bạch chi phí trước, chưa trừ ngân sách/xuất hoá đơn trực tiếp) vì hiện vẫn còn **8.3% spend prod chưa gắn được tenant** và **5.8% thiếu tag bắt buộc**.
   - **Rủi ro của showback:** vì không gắn trực tiếp vào ngân sách/P&L của từng team/tenant, các bên có thể phớt lờ báo cáo và thiếu động lực tối ưu chi phí nếu không có quy trình review định kỳ và lộ trình chuyển sang chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng chọn với gate 90% (`human_cost_usd=0`):**
   - Ngưỡng được chọn là **`0.6`** (`escalation_rate = 17.4%`, `resolution_rate = 90.5%`, `cost_per_resolved = $0.00199`).
   - So với baseline 100% Sonnet (`$0.00819/resolved`, `resolution = 98.3%`), cascade ngưỡng `0.6` tiết kiệm **`75.7%`** cost per resolved ticket (`1 - 0.00199 / 0.00819`).
2. **Chạy lại với `human_cost_usd = 1.5`:**
   - Ngưỡng tối ưu nhảy lên **`1.0`** (escalate 100%, `resolution = 98.3%`, `cost_per_resolved = $0.03454`), thậm chí **gọi thẳng Sonnet** còn rẻ hơn nữa (`$0.03413/resolved`, không mất thêm phí Haiku). Trong khi đó ngưỡng `0.6` tốn tới `$0.15945/resolved`.
   - **Lý do:** mỗi ticket agent giải quyết sai tốn `$1.50` chi phí escalate sang người — cao hơn gấp ~180 lần chi phí một call Sonnet (`~$0.008`). Do đó bất kỳ sự sụt giảm nào về `resolution_rate` đều bị phạt rất nặng, khiến việc gọi model mạnh ngay từ đầu kinh tế hơn.
3. **Ở ngưỡng nào cascade đắt hơn gọi thẳng Sonnet:**
   - Ở ngưỡng **`1.0`** (`escalation_rate = 100%`), cascade tốn **`$0.00860/resolved`**, đắt hơn gọi thẳng Sonnet (`$0.00819/resolved`, cao hơn ~5%).
   - **Giải thích:** vì mọi ticket bị escalate đều phải trả **cả hai lần gọi** (`Haiku + Sonnet`), nên khi tỉ lệ escalate quá cao (đạt 100% ở `th=1.0`), chi phí gọi Haiku trở thành overhead thuần túy mà không tiết kiệm được call Sonnet nào.
4. **Cần kiểm thêm gì trước khi đưa vào production:**
   - Đánh giá trên **tập dữ liệu thực tế (golden set / production shadow traffic)** thay vì dữ liệu giả lập, kiểm tra **calibration** của điểm confidence từ Haiku (có bị overconfident trên ca khó/OOD không).
   - Kiểm tra thêm **p95 latency / TTFT** (vì ticket bị escalate phải chờ tuần tự 2 lần gọi model), phân tích **cost bao gồm human escalation thực tế**, và triển khai **canary / A/B test** kèm rollback gate.

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn (Sonnet 5.5):**
   - **TTL 5 phút** (`write = 1.25×`, `read = 0.05×`): `h = (1.25 - 1) / (1.25 - 0.05) =` **`20.8%`**.
   - **TTL 1 giờ** (`write = 2.0×`, `read = 0.05×`): `h = (2.0 - 1) / (2.0 - 0.05) =` **`51.3%`**.
   - **Khi nào nên trả thêm cho TTL 1 giờ:** khi traffic có **khoảng cách giữa các request lớn hơn 5 phút nhưng dưới 1 giờ** (ví dụ agent nội bộ, phiên chat dài của từng user, hoặc hệ thống có lưu lượng thấp vào giờ thấp điểm) khiến TTL 5m bị expire liên tục và hit rate thực tế tăng đủ mạnh (vượt điểm hoà vốn 51.3% và rẻ hơn tổng chi phí TTL 5m).
2. **Vì sao layout "order ID lên đầu" làm hit rate gần như về 0 mà vẫn trả write premium:**
   - Prefix cache khớp **từ đầu prompt** theo đúng chuỗi token (`shared_prefix_tokens = 0` khi khác `order_id`). Đặt `order_id` biến thiên ở vị trí đầu tiên làm mất khớp toàn bộ phần ổn định phía sau (`system + policy + tools = 8,000 tokens`).
   - Kết quả mô phỏng trên 10 đơn hàng: layout ổn định trước đạt **9 hit / 1 miss (90% hit)**, còn đặt order ID lên đầu chỉ đạt **2 hit / 8 miss (20% hit)** — thấp hơn điểm hoà vốn 20.8%. Mỗi lần miss vẫn bị tính **write premium (`1.25×` với TTL 5m hoặc `2.0×` với TTL 1h)** nên tổng chi phí còn **đắt hơn cả không dùng cache**.
3. **Tỉ trọng output sau khi cache và đòn bẩy tiếp theo:**
   - Với hit rate 80% trên Sonnet 5.5 (`$0.01004/req`), riêng **500 output tokens** tốn `$0.00500/req`, chiếm **`49.8%`** (gần một nửa) tổng cost của request.
   - **Đòn bẩy tiếp theo:** kiểm soát độ dài output (prompt yêu cầu trả lời ngắn gọn/JSON gọn, đặt `max_tokens` hợp lý) và kết hợp **model routing/cascade** (đẩy các câu hỏi đơn giản sang model có giá output rẻ hơn nhiều như Haiku).
4. (tuỳ chọn) Không chạy thí nghiệm `llama.cpp` cục bộ trong môi trường này; về nguyên lý, đặt phần ổn định lên đầu giúp KV-cache tái sử dụng được 8,000 token prefix nên hit rate cao (~90%) và **TTFT giảm mạnh** do bỏ qua bước prefill lại toàn bộ prefix.

## Bài 5 · Semantic-cache trap

1. **Ở ngưỡng `0.85`:**
   - Không có guard: `8 hits`, trong đó có **`7 false hits`** → **false-hit rate = `88%`** (`7/8`, chỉ có 1 true hit).
   - **Hậu quả cho khách hàng:** trả nhầm thông tin cá nhân/trạng thái đơn hàng của người khác (lộ dữ liệu đơn hàng, số điện thoại), báo sai mã giảm giá (`SALE50` vs `SALE20`), sai phí ship hoặc sai trạng thái hoàn tiền/huỷ đơn — gây mất niềm tin, khiếu nại và rủi ro bảo mật/quyền riêng tư (PII).
2. **Vì sao tăng ngưỡng lên `0.95` không phải lời giải tốt:**
   - Ở ngưỡng `0.95`, `false hits = 0` nhưng **`hits = 0`** (0/16 cặp được hit, kể cả 8 cặp paraphrase hợp lệ — điểm cao nhất của paraphrase là `0.924`). Cache trở nên vô dụng, không tiết kiệm được chi phí nào mà vẫn tốn thêm chi phí tính embedding và độ trễ tra cứu.
3. **Hạn chế của `entity_guard` hiện tại:**
   - Chỉ bắt các token có chứa chữ số, nên sẽ **bỏ sót** các khác biệt làm đảo ngược hoặc đổi hẳn đáp án nhưng không chứa số, ví dụ:
     - **Phủ định / cực tính:** `"có"` vs `"không"`, `"được"` vs `"không được"`, `"đã"` vs `"chưa"`.
     - **Thời gian viết bằng chữ:** `"hôm nay"` vs `"ngày mai"`, `"chủ nhật"` vs `"thứ hai"`, `"tuần này"` vs `"tháng trước"`.
     - **Tên sản phẩm, địa danh, gói cước, hạng thành viên không có số:** `"Hà Nội"` vs `"TP.HCM"`, `"gói Basic"` vs `"gói Pro"`, `"iPhone"` vs `"Samsung"`.
4. (tuỳ chọn) Với embedding ngữ nghĩa thật (như Gemini embedding), cả paraphrase lẫn near-miss đều có cosine similarity rất cao (các câu chỉ khác 1 mã đơn vẫn gần như đồng nhất về ngữ nghĩa trong không gian vector). Điều này có thể làm **bẫy near-miss nặng thêm** nếu chỉ dựa vào ngưỡng similarity mà không có entity guard / phân loại intent cacheable (chỉ cache FAQ tĩnh, cấm cache truy vấn theo đơn hàng/tài khoản).

## Bài 6 · Log sampling

1. **Mức giảm volume đo được & so sánh với slide ("10–100×"):**
   - Từ `50,000` log còn `8,538` log → **giảm `5.9×`** (chi phí 1M log/ngày ở 4 KB/log giảm từ `$2.10/ngày` xuống `$0.36/ngày`, vẫn giữ trọn **98/98 ERROR**).
   - **Vì sao thấp hơn mức 10–100× trên slide:** vì trong tập giả lập này tỉ lệ trace bất thường phải giữ 100% khá cao (~11% trace có WARN 5%, ERROR 2%, chậm >10s 3%, hoặc cost >$1 1%), cộng thêm 60% log của trace bình thường là `INFO` (giữ 10%) và chỉ 40% là `DEBUG` (giữ 1%). Ở hệ thống production ổn định (tỉ lệ lỗi/outlier <1% và phần lớn volume là `DEBUG` giữ 1% hoặc 0.1%), mức giảm sẽ đạt 10–100×.
2. **Vì sao dùng chung một `bucket(trace_id)` cho mọi log của một trace:**
   - Để quyết định giữ hay bỏ ở mức **cả trace (trace-coherent sampling)**. Nếu tung đồng xu độc lập cho từng log, mỗi trace chỉ còn vài mảnh log rời rạc (thiếu bước đầu, tool call hoặc ngữ cảnh), khiến việc debug một vòng lặp agent trở nên vô ích.
3. **Head sampling sẽ bỏ sót gì đối với luật "chậm > 10s" và "cost > $1":**
   - Head sampling quyết định ngay khi request **mới bắt đầu**, lúc đó chưa biết request sẽ chạy mất bao lâu, gọi bao nhiêu bước/retry, tốn bao nhiêu token hay có sinh ERROR ở bước cuối hay không. Do đó head sampling sẽ **bỏ sót ~90–99%** các trace chậm bất thường (>10s), trace bị loop/retry tốn >$1, và các trace gặp lỗi muộn.
4. **Cách chỉnh policy để đội debug xem được pattern request bình thường mà không vỡ ngân sách:**
   - **Dynamic / targeted sampling theo thuộc tính:** tăng tỉ lệ giữ (ví dụ tạm nâng lên 5–10% DEBUG hoặc 100% trong cửa sổ ngắn) **chỉ cho một `feature`, `tenant`, `user_id` test hoặc một version/canary cụ thể**, kèm **rate limit / quota cứng** (ví dụ tối đa N trace/phút) và tự động hết hạn (TTL) sau vài giờ.
   - Hoặc tách **metrics/structured summary** (luôn giữ 100% dạng gọn) khỏi full payload log (chỉ sample tỉ lệ nhỏ).

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất và lý do bị loại:**
   - Rẻ nhất là **`100% Haiku 5.5`** (`cut_haiku_only.json`), giảm **-94%** cost per resolved ticket (`p95 latency = 1900 ms`, `p95 TTFT = 300 ms`).
   - Tuy nhiên bị loại với 2 lỗi: **`eval_below_min`** và **`eval_regression`** vì `eval_score = 0.818` thấp hơn ngưỡng tối thiểu và tụt quá mức cho phép so với baseline (`0.920`).
   - Duy nhất **`cascade Haiku → Sonnet, ngưỡng 0.6`** (`cut_cascade_th06.json`) **PASS** (giảm **-76%** cost, `eval = 0.905`, `p95 latency = 3900 ms`, `p95 TTFT = 700 ms`).
2. **Cách giữ phần lớn tiết kiệm của scale-to-zero mà vẫn qua SLO TTFT:**
   - `cut_scale_to_zero.json` giảm -17% cost và giữ nguyên `eval = 0.920`, nhưng FAIL **`latency_p95` (`9400 ms`)** và **`ttft_p95` (`8900 ms`)** do cold start ban đêm.
   - **Giải pháp:** thay vì scale xuống 0 hoàn toàn, kết hợp **fallback sang API serverless/hosted (ví dụ Sonnet/Haiku API)** cho các request đầu tiên trong lúc GPU đang khởi động (warm-up), hoặc **pre-warm theo lịch** trước giờ có traffic / giữ **1 replica nhỏ (hoặc model quantized nhẹ)** làm buffer để không bao giờ dính cold start 8.9s ở TTFT.
3. **Vì sao gate phải FAIL khi cost không giảm (ứng viên order ID lên đầu):**
   - `cut_prefix_order_id_first.json` tăng cost thêm **`+11%`** (`FAIL [no_savings]`) do đặt `order_id` lên đầu làm miss cache liên tục và phải trả write premium.
   - Mục đích của một "cost cut" là giảm chi phí đơn vị; nếu ship một thay đổi vừa **tăng độ phức tạp/rủi ro vận hành** vừa **không giảm (thậm chí tăng) cost**, đó là cấu hình lỗi cần bị chặn tự động ngay trước khi ra production.
4. **Vị trí gắn script trong quy trình và quyền override:**
   - **Vị trí gắn:** tích hợp làm **required check trong CI/CD** cho mọi PR thay đổi cấu hình router, prompt layout, model version hoặc hạ tầng serving (chạy trên golden eval set / staging replay), đồng thời chạy lại ở bước **canary promotion gate** trước khi đẩy 100% traffic.
   - **Quyền override:** không cho phép tự override đơn lẻ; chỉ cho phép override trong tình huống khẩn cấp (ví dụ cắt lỗ do sự cố chi phí/rate-limit) khi có **phê duyệt kép của Tech Lead/Service Owner và Product/FinOps Owner**, kèm **lý do ghi log audit** và **hạn mức thời gian (expiry)** bắt buộc phải khắc phục.
