# LAB 21 · Báo cáo (1 trang)

Nhóm: Đoàn Trí Hùng (cá nhân) · Máy: Colab T4 · Adapter: live do cá nhân train (`adapters/free-lora`)
Đường: tự do (dữ liệu và benchmark `examples/free/orders.jsonl` → `data/custom/{train,dev}.jsonl`, scorer `json`; chi tiết trong `submission/DATA_CARD.md`) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-DoanTriHung-2A202603959-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: *(Cần bổ sung link Google Drive / Hugging Face sau khi upload `adapters/free-lora` và `out/custom-*.gguf`)* · Công cụ AI đã dùng: Antigravity (hỗ trợ hướng dẫn chạy Colab, chẩn đoán lỗi OOM/CPU trên T4 và tổng hợp báo cáo từ `results/`)

## 1 · Mask audit
Trên đường tự do (`results/free_check.json`, `mask = last`, `210` dòng train), chỉ phần đầu ra JSON của assistant + `<|im_end|>` mang loss (trung bình `30.84%` tổng số token; ví dụ `ord-0000` chỉ tính loss trên `{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>`), còn system prompt và tin nhắn người dùng hoàn toàn bị loại khỏi loss. Trước đó ở bản audit trên LogiX (`submission/mask_audit.md`, `A-0002`, `37/1194` token = `3.1%`), cũng đã xác nhận mọi `<tool_response>` bị loại khỏi loss để tránh dạy model tự bịa observation và giữ `prompt_alignment_ok = True`.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `mask=last` · rows: `210` (`data/custom/train.jsonl`, tách theo `group` với `30` item `data/custom/dev.jsonl`, overlap `exact/near/same_group = 0/0/0`) · thời gian: chạy live 1 epoch trên Colab T4 (không lưu log số phút riêng).
Loss giảm trên tập train chỉ cho thấy model khớp chuỗi JSON trên 210 mẫu huấn luyện chứ không chứng minh khả năng tổng quát sang các tổ hợp `group` held-out hay tác động lên tác vụ không train, nên chỉ kết luận bằng phép đo `pass^k` và regression ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 item dev, tất cả `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4-shot) | 0.87 | 432 |
| adapted | zero | 0.93 | 129 |
| regression: LogiX SQL | base → adapted (few) | 0.13 → 0.00 | 2216 → — |

Kết luận: Trên benchmark trích xuất đơn hàng tiếng Việt (`30` item held-out), fine-tune LoRA thắng baseline prompt mạnh nhất của base (`few-shot`: `pass^k = 0.87`, mạnh hơn rất nhiều so với `zero-shot`: `0.03`), đạt `pass^k = 0.93` (`+0.07`, `pass^1 = 0.93`) đồng thời giảm hơn **3.3 lần** chi phí token trên mỗi lượt giải được (`432 → 129`, prompt rút từ `347` xuống `83` token/call). Đổi lại, regression check trên **LogiX SQL** (`60` task) phơi bày hiện tượng quên định dạng nghiêm trọng: `pass^k` tụt từ `0.13 → 0.00` (`delta = -0.13`, `format` rơi từ `0.69 → 0.00` với `180/180` lượt lỗi `sai format: cần đúng một khối ```sql````) vì adapter bị overfit sang thói quen xuất văn bản trần ngắn gọn không bọc markdown code fence.

## 4 · Export
| file | MB | pass^k | pass^1 |
|---|---|---|---|
| trước export (HF) | — | 0.93 | 0.93 |
| `custom-f16.gguf` | 1198.2 | 0.93 | 0.94 |
| `custom-Q8_0.gguf` | 639.4 | 0.93 | 0.96 |
| `custom-Q4_K_M.gguf` | 396.7 | 0.93 | 0.96 |

Export sang GGUF `f16` và lượng tử hoá xuống `Q8_0` (`639.4 MB`) và `Q4_K_M` (`396.7 MB`, nhẹ hơn 3 lần so với `f16`) không làm mất điểm — `pass^k` giữ nguyên `0.93` trên cả 3 file (`same_task_ids = true`), `pass^1` dao động nhẹ `0.94–0.96` trong phạm vi sampling. Chat template được nhúng đầy đủ trong GGUF (`template_in_gguf = true`) và chạy đúng qua `llama-server --jinja`.

## 5 · Điều tôi chưa chắc
- Dữ liệu `examples/free/orders.jsonl` là dữ liệu synthetic sinh từ 6 template cố định với quy mô nhỏ (`210` train / `30` dev), chưa bao quát hết độ nhiễu của tin nhắn đặt hàng thực tế (lỗi chính tả, nhiều mặt hàng trong một câu, thiếu thông tin).
- Lỗi regression nặng trên LogiX SQL (`0.13 → 0.00`) cho thấy fine-tune đơn tác vụ với 210 mẫu JSON trần làm hỏng mạnh thói quen dùng markdown fence ở tác vụ khác; chưa thử pha thêm dữ liệu đa tác vụ/replay để khắc phục.
- Phép đo mới thực hiện với 1 seed, 1 cấu hình LoRA cố định và `k = 3` ở `temperature = 0.7`, chưa chạy sweep siêu tham số.
- Thư mục `results/` còn lưu lại một số file JSON từ lượt chạy thử đường LogiX trước đó (`base-tool-*`, `adapted-tool-zero.json`, `export-n21-*`); toàn bộ kết quả nộp chính thức (`compare.json`, `summary.md`, `free_check.json`, `export.json`) đều thuộc đường tự do.
