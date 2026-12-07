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

Ở mode `decision`, chỉ 37/1194 token (3,1%) mang loss: đúng một khối `<tool_call>` gọi `assign_vehicle` cộng `<|im_end|>`. Mọi thứ trước đó bị loại: system prompt có luật và schema tool, câu của người dùng, hai lượt gọi tool trước (`get_shipment`, `find_vehicles`) và các `<tool_response>`. Tool result không được tính loss vì nó là lời của thế giới (database trả về), không phải của model. Nếu train lên nó, model sẽ học cách tự bịa ra observation như danh sách xe hay trạng thái lô hàng, thay vì gọi tool rồi đọc kết quả thật. Mode `everything` đưa cả 1194 token vào loss (gấp khoảng 32 lần). Khi đó phần lớn gradient đi vào việc chép lại system prompt và tool output lặp đi lặp lại, chứ không vào quyết định cần học. Bảng kiểm tra cũng cho thấy khi render cả trajectory một lần thì chỉ lượt cuối (1/4) có prompt inference là prefix của text train. Lý do là chat template của Qwen3 bỏ khối `<think>` ở các lượt assistant cũ. Vì vậy pipeline tách mỗi quyết định thành một dòng riêng, để quyết định được train luôn nằm ở lượt cuối và khớp đúng prompt lúc inference.
