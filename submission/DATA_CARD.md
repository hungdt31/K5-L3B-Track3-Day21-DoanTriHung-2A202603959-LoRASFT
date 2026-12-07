# Data card · chỉ cho đường tự do

## Dữ liệu train
- Nguồn: Dữ liệu synthetic được sinh từ script mẫu trong repo lab `examples/free/make_orders.py` (`seed=21`, 240 tin nhắn đặt hàng tiếng Việt từ 6 mẫu câu × 8 sản phẩm × 8 tỉnh thành → `examples/free/orders.jsonl`), sau đó tách tự động thành `data/custom/train.jsonl` và `data/custom/dev.jsonl`.
- License, quyền dùng: Script sinh dữ liệu thuộc bộ tài liệu LAB 21 của khoá học; toàn bộ dữ liệu là synthetic (không có khách hàng, cửa hàng hay địa chỉ thật, không chứa PII hay nội dung có bản quyền bên thứ ba) nên được phép sử dụng và fine-tune.
- Số example → số row: `210` → `210` · token p50 / p95: `121` / `127` (`max: 130`) · share được tính loss: `30.84%` (`0.3084`, chế độ `mask = last`, `skipped = 0`).
- Đã làm sạch gì, bỏ gì, vì sao: Kiểm tra toàn bộ 240 dòng đều là JSON hợp lệ và độ dài đều ngắn hơn nhiều so với `--max-length 1536` nên không bỏ dòng nào (`skipped = 0`); dữ liệu được tách theo `group = tpl{ti}-{san_pham}` (tỉ lệ `0.15` → 210 train / 30 dev) để tránh các câu diễn đạt gần giống nhau của cùng mẫu câu và sản phẩm xuất hiện ở cả train lẫn dev.

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo khả năng trích xuất tin nhắn đặt hàng tiếng Việt tự nhiên (gồm viết tắt và số viết bằng chữ như `"một"`..`"năm"`) thành đúng một đối tượng JSON chuẩn hoá 4 trường (`san_pham`, `so_luong`, `tinh`, `giao_nhanh`) — đây là tác vụ trích xuất cấu trúc thiết thực trong xử lý đơn hàng tự động.
- Nguồn và số item: `data/custom/dev.jsonl` (`30` item, tách held-out từ `examples/free/orders.jsonl`) · scorer: `json` (`s_json` trong `labkit/custom.py`) · ngưỡng PASS: `1.0` (khớp đầy đủ cả 4 trường theo đúng kiểu và giá trị).
- Vì sao benchmark là held-out: Tách theo `group = tpl{ti}-{san_pham}` trước khi train; kiểm tra tự động ghi trong `results/free_check.json` và `results/compare.json` xác nhận overlap `exact / near / group = 0 / 0 / 0`.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua):
  - *Sai mà vẫn qua (false positive):* `s_json` dùng `first_json()` và kiểm tra tập con `_subset(ref, got)` nên vẫn chấm PASS ngay cả khi model sinh thêm key thừa hoặc thêm văn bản giải thích/markdown bên ngoài khối JSON (dù system prompt yêu cầu chỉ trả về đúng một JSON, không giải thích).
  - *Đúng mà bị chấm sai (false negative):* `s_json` so sánh chuỗi theo `norm()` nên không chấp nhận cách viết đồng nghĩa/viết tắt khác chuẩn (ví dụ `"TP.HCM"` vs `"Hồ Chí Minh"`), và nếu model xuất `so_luong` dưới dạng chuỗi `"3"` thay vì số nguyên `3` thì sẽ bị chấm `0.0`.

## Regression
- Đo thứ gì không được train: Đo trên benchmark **LogiX SQL** (`60` dev task, `k = 3`, prompt `few-shot`, so sánh `base-sql-few` vs `adapted-sql-few`) để kiểm tra xem việc fine-tune xuất JSON trần có làm hỏng khả năng sinh câu truy vấn SQL trong khối ```` ```sql ```` hay không. Kết quả cho thấy có regression rõ rệt (`pass^k: 0.13 → 0.00`, `delta = -0.13`, 180/180 lượt sai format vì model bỏ khung ```` ```sql ````).
