# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ `decision` (LogiX `A-0002`), chỉ quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`) được tính loss với `37 / 1194` token (~3.1%), còn toàn bộ system prompt, schema tool, câu hỏi người dùng, các lượt gọi trước đó và mọi `<tool_response>` đều bị loại khỏi loss (`Tool result có bị tính loss không = False`). Các `<tool_response>` tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ môi trường/SQLite chứ không phải đầu ra do model sinh ra; nếu train lên chúng, model sẽ học cách tự bịa observation thay vì chờ kết quả thực tế từ tool. Nếu dùng chế độ `everything`, toàn bộ `1194 / 1194` token (gấp hơn 32 lần chế độ `decision`) đều mang loss, làm nhiễu gradient và phá hỏng hành vi gọi tool chuẩn. Khi chuyển sang đường tự do (`results/free_check.json`, `examples/free/orders.jsonl`, `mask = last`, `210` dòng train), nguyên tắc mask được giữ nguyên: chỉ JSON đầu ra của assistant + `<|im_end|>` mang loss (chiếm `30.84%` tổng số token, ví dụ dòng `ord-0000`), còn system/user prompt không mang loss và bộ benchmark `30` item hoàn toàn held-out (`overlap exact/near/same_group = 0/0/0`).
