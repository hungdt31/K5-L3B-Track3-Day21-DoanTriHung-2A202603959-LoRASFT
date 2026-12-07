# LAB 21 · Báo cáo (1 trang)

Nhóm: Đoàn Trí Hùng (cá nhân) · Máy: Colab T4 · Adapter: live do cá nhân train (`adapters/n21-lora`)
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-DoanTriHung-2A202603959-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: *(Cần bổ sung link Google Drive / Hugging Face sau khi upload `adapters/n21-lora` và `out/n21-*.gguf`)* · Công cụ AI đã dùng: Antigravity (hỗ trợ hướng dẫn chạy Colab, chẩn đoán lỗi OOM/CPU trên T4 và tổng hợp báo cáo từ `results/`)

## 1 · Mask audit
Ở chế độ `decision` trên mẫu `A-0002` (decision 3/4), chỉ có `37 / 1194` token (~3.1%) nằm trong `<tool_call>…</tool_call><|im_end|>` cuối cùng mang loss; toàn bộ system prompt, định nghĩa tool, câu hỏi người dùng, các lượt trước và mọi `<tool_response>` đều bị mask (`Tool result supervised = False`, `prompt_alignment_ok = True`). Tool result phải bị loại khỏi loss vì đó là phản hồi từ thế giới/SQLite chứ không phải đầu ra của model; nếu dùng `everything` (`1194 / 1194` token), model sẽ bị tính loss trên cả observation và tự bịa kết quả tool.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, contract `tool` · rows: `1040` dòng quyết định (từ 360 trajectory train contract `tool`, sau phễu lọc `1058 → 782` qua verdict checker `→ 727` sau khử trùng, tách theo `task_id` nên 0 dev task vào train) · thời gian: chạy live 1 epoch trên Colab T4 (không lưu log số phút riêng).
Loss giảm trên tập train chỉ cho thấy model học khớp chuỗi token trên dữ liệu đã lọc chứ chưa đảm bảo model tuân thủ 5 luật vận hành và tạo ra state SQLite cuối đúng trên task held-out, nên không dùng loss để kết luận mà chấm trực tiếp bằng `pass^k` ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 20 task/contract, tất cả `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10407 |
| adapted | zero | 0.90 | 3111 |
| regression: contract còn lại (sql) | base → adapted (few) | 0.15 → 0.35 | 1894 → 1335 |

Kết luận: Fine-tune LoRA thắng vượt trội baseline prompt tốt nhất của base (`few-shot`: `pass^k = 0.35`, cao hơn `zero-shot`: `0.15`) trên contract `tool`, nâng `pass^k` lên `0.90` (`+0.55`, `pass^1 = 0.97`, chỉ hỏng 2/60 lượt) đồng thời giảm ~3.3 lần chi phí token cho mỗi lượt giải được (`10407 → 3111`, prompt rút từ `1917` xuống `1035` token/call). Trên contract không được train (`sql`), adapter không gây regression mà tăng `pass^k` từ `0.15 → 0.35` (`delta = +0.20`) chủ yếu do sửa triệt để lỗi định dạng khối ```` ```sql ```` (`format` tăng từ `0.63 → 1.00`).

## 4 · Export
| file | MB | pass^k (20 task chung) | pass^k (30 task) |
|---|---|---|---|
| trước export (HF) | — | 0.90 | — |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 | 0.97 |

Export sang GGUF `f16` và lượng tử hoá `Q8_0` (giảm gần một nửa dung lượng còn `639.4 MB`) không làm mất điểm hay hỏng format gọi tool (`format = 1.00` trên cả hai file; ở 30 task, `Q8_0` chỉ hỏng 1/90 lượt). File GGUF đã mang đầy đủ chat template (`template_in_gguf = true`, `4168` ký tự) và hoạt động ổn định với `llama-server --jinja`; mức `0.90 → 1.00` trên 20 task chung nằm trong dao động sampling (`temperature = 0.7`, bản HF chỉ trượt 2/60 lượt).

## 5 · Điều tôi chưa chắc
- Phép đo bước 3 dùng `--limit 20` dev tasks/contract (`60` lượt/run) thay vì toàn bộ 60 dev tasks do giới hạn thời gian và VRAM `fp32` trên Colab T4 (`--batch 8`).
- Bước 4 chạy `n21-f16.gguf` và `n21-Q8_0.gguf` với `--limit 30` (khi ghép `results/export.json` đã đối chiếu trên đúng 20 task IDs chung `A-0019..A-0087` để đảm bảo `same_task_ids = true`, đồng thời giữ số liệu đủ 30 task), và chưa chạy bản `n21-Q4_K_M.gguf` vì `llama-server` mặc định chạy CPU trên Colab tốn >30 phút/file.
- Kết quả chỉ dựa trên 1 lần train (1 seed, 1 cấu hình LoRA cố định) và `k = 3` ở `temperature = 0.7`, nên vẫn có dao động ngẫu nhiên giữa các lần chạy.
- `results/mask_audit.json` ghi lại lần chạy thứ hai ở mode `everything` (theo đúng thứ tự 2 lệnh trong notebook Colab), trong khi `submission/mask_audit.md` lưu kết quả của mode `decision`.
