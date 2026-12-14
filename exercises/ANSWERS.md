# Bài làm Ngày 27 · FinOps

Họ tên: Vũ Hải Tuân
Mã sinh viên: 2A202603689

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

`pytest -q` trong `exercises/` → 55 passed.

## Bài 1 · Unit economics

1. Rẻ hơn **20×** per call ($0,0005 vs $0,0100), đắt hơn **3,93×** per resolved ticket ($0,6486 vs $0,1652); human escalation chiếm $45,00/$45,40 = **99,1%** cost của B.
2. **H ≈ $0,085/ticket** (tại H = 0,0851 cả hai đều $0,04218/resolved).
3. Vì chúng đếm việc agent đã làm chứ không phải việc làm xong: token rẻ hơn 20× vẫn làm cost per resolved ticket tăng ~4× khi resolution rơi 92% → 70%.

## Bài 2 · Visibility & attribution

1. **acme $0,1320 (40,8%)**, nhưng `(untagged)` $0,0270 (8,3%) lớn hơn khoảng cách acme–lawfirm ($0,0160) nên chưa chắc chắn; `untagged_share` = 5,8%.
2. Gateway tự điền `model`/`user_id`/`tenant`/`env` từ payload và API key, chỉ `feature` do client khai — thiếu thì gắn `feature:unknown` + cảnh báo, sau 1 tuần ân hạn mới reject ở prod.
3. **Showback trước**, chargeback khi `untagged_share` = 0; rủi ro là showback không ràng buộc ngân sách nên các đội đọc rồi để đó.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng 0,6** (resolution 90,5%, $0,00199/resolved) — tiết kiệm **75,7%** so với Sonnet-only ($0,00819/resolved).
2. Nhảy lên **1,0** ($0,03454/resolved, baseline Sonnet-only còn rẻ hơn: $0,03413) vì $1,50/ticket thất bại áp đảo chênh lệch giá model.
3. **Ngưỡng 1,0**: $8,4493 vs $8,0470 (+5%) — mọi ticket trả cả hai call nên $0,4023 cost Haiku là lãng phí; cascade chỉ lời khi `(1 − escalation_rate) × cost_large > cost_small`.
4. Confidence có calibrated không, phân phối ticket thật, latency của ticket escalate, resolution theo từng segment, và drift (quét lại ngưỡng + canary + rollback).

## Bài 4 · Prompt caching

1. **20,8%** (TTL 5m) và **51,3%** (TTL 1h); chỉ trả thêm cho 1h khi khoảng cách giữa hai lần chạm prefix dài hơn 5 phút nhưng ngắn hơn 1 giờ.
2. Cache khớp theo tiền tố từ đầu prompt nên `shared_prefix_tokens` = 0 (**2 hit/8 miss** so với **9 hit/1 miss**), mà mỗi miss vẫn ghi cache nên vẫn trả write premium 1,25×.
3. Output ≈ **49,8%** ($0,005/$0,01004, trước cache là 23,4%); đòn bẩy tiếp theo là cắt output (câu trả lời ngắn, structured output, bớt reasoning tokens).
4. (Tuỳ chọn — chưa chạy) Dự kiến chạy llama.cpp `--prompt-cache` để so hit rate và TTFT hai layout; kỳ vọng prefix ổn định trước có TTFT thấp hơn rõ rệt.

## Bài 5 · Semantic-cache trap

1. **88%** (7 false hit / 8 hit); khách nhận trạng thái và tình trạng hoàn tiền của đơn người khác — sai nghiệp vụ và lộ dữ liệu cá nhân.
2. Ở 0,95 thì **hit = 0** (cache tắt hẳn) vì near-miss 0,89–0,92 còn điểm cao hơn cả paraphrase thật (≤ 0,832) — phải dùng guard cấu trúc, `entity_guard` cho 3 hit / **0 false hit** ở ngưỡng 0,80.
3. Phủ định ("đã giao" vs "chưa giao"), ngày tháng viết bằng chữ, thực thể bằng chữ (tên người nhận, "Hà Nội" vs "Hồ Chí Minh"), khác tenant/hạng thành viên, và câu trả lời phụ thuộc thời điểm.
4. (Tuỳ chọn — chưa chạy) Dự đoán **nặng thêm**: embedding thật coi "#48213" và "#48291" gần như đồng nghĩa nên near-miss cũng lên cao theo.

## Bài 6 · Log sampling

1. **5,9×** (50.000 → 8.538 log, giữ 98/98 ERROR, $2,10 → $0,36/ngày); thấp vì 11,3% trace thuộc diện must-keep và giữ cả 10 log → chiếm 66% lượng log giữ lại.
2. Vì đơn vị debug là cả trace — tung đồng xu từng log cho ra trace thủng lỗ chỗ, không dựng lại được chuỗi tool call; hash còn ổn định trên mọi collector.
3. Head sampling quyết định khi chưa có latency tổng, chưa có cost tổng và chưa thấy ERROR (thường ở bước cuối) → bỏ sót đúng trace 25s, trace $3,20 và trace hỏng cuối loop.
4. Hạ độ chi tiết thay vì hạ tỉ lệ (bỏ payload, giữ metadata), chuyển pattern sang metric + exemplar, sampling phân tầng cho nhánh hiếm, bật 100% tạm thời khi điều tra, retention theo tầng.

## Bài 7 · Cut-validation gate

1. **`cut_haiku_only`** ($0,00049/resolved, −94%), bị loại vì eval 0,818 < 0,90 (`eval_below_min`) và tụt 0,102 > 0,02 (`eval_regression`).
2. Vi phạm đến từ cold start (p95 TTFT 8.900 ms / SLO 800) → giữ 1 replica ấm trong giờ có traffic, pre-warm theo lịch, route tạm sang API khi instance đang cold.
3. Vì `cut_prefix_order_id_first` đạt mọi SLO nhưng cost per resolved **tăng** $0,00819 → $0,00910 (+11%): không fail thì một thay đổi làm tăng cost vẫn được ship dưới nhãn "tối ưu cost".
4. CI (required check), trước khi đổi cấu hình runtime (trên kết quả canary/shadow), và chạy lại hằng ngày để bắt drift; override cần owner service **và** owner eval gate cùng duyệt, riêng `eval_below_min` là hard fail.
