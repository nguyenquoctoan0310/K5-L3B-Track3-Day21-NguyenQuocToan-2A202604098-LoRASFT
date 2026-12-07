# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Quốc Toàn (cá nhân) · Máy: Colab T4 (fp16) · Adapter: live do tôi train trên Colab
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenQuocToan-2A202604098-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link (Google Drive): adapter `n21-lora` https://drive.google.com/drive/folders/1CLVGuPDU_nC7n-8Ie5jzBsHknV-urGFq?usp=sharing · GGUF (Q8_0, Q4_K_M) https://drive.google.com/drive/folders/1DJ-2avW8EOanuTMOuPdLJGSg1qywrQOH?usp=sharing · cả thư mục `lab21` https://drive.google.com/drive/folders/1wj-AzfwFKikTrWZpdKchVmEENNh5YkC3?usp=sharing · Công cụ AI đã dùng: Claude Code (viết notebook Colab, đọc kết quả, soạn báo cáo; mọi số lấy từ `results/`)

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3,1%) mang loss: một khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu người dùng, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là output của database chứ không phải của model; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (`prompt_alignment_ok: true`).

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, warmup 10, max_length 1536, seed 21, fp16 · rows: 1040 (pool 1058 → lọc verdict 782 → khử trùng 727 trajectory → 1040 dòng quyết định, contract tool, tách theo `task_id`, task dev không vào train) · 10.09M tham số train (1.67%) · thời gian: 11.6 phút (693 s, 130 step).
Loss giảm từ 0.645 xuống khoảng 0.002–0.005 sau ~30 step (`results/train_meta.json`). Loss thấp chỉ nói model chép lại được quyết định trong dữ liệu train, nằm trên 3% token; nó không nói model chạy đúng cả episode nhiều bước trên task chưa thấy, nên không dùng loss để chọn hay đánh giá adapter.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)
60 task dev contract A, cùng task IDs cho mọi run, temperature 0.7.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 (0.2667) | 13283 |
| adapted | zero | 0.98 (0.9833) | 3393 |
| regression: contract B (SQL, cùng prompt few) | base → adapted | 0.17 → 0.30 | 1816 → 1335 |

Base zero chỉ đạt 0.07 (pass@1 0.11); few-shot nâng lên 0.27 nhưng tốn gấp đôi prompt (1920 so với 947 token/call). Lỗi chính của base: huỷ/trả lời mà không gọi `get_shipment` trước, quên tạo ticket, gửi tin nhắn hay đổi xe.

Kết luận: trên contract A, adapter LoRA với prompt zero thắng prompt tốt nhất của chính base rất xa (pass^3 0.98 so với 0.27; 59/60 task đúng cả 3 lượt). Nó cũng rẻ hơn khoảng 4 lần token mỗi task giải được, vì không cần ví dụ trong prompt và ít lượt hỏng. Trên contract B (không train), không thấy regression: pass^3 tăng từ 0.17 lên 0.30. Phần tăng chủ yếu đến từ format: base hỏng format ở 58 lượt (format 0.68), adapted đạt format 0.97. Đổi lại phải train 12 phút trên GPU và giữ thêm một adapter; adapter chỉ học tốt phân phối task LogiX này.

## 4 · Export
Dev slice 30 task đầu, k = 3, `llama-server --jinja` có gửi `enable_thinking=false`.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 (0.9667) |
| n21-Q8_0.gguf | 639.4 | 0.97 (0.9667) |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự). Export và đổi backend làm mất một ít: f16 và Q8_0 hỏng 1/30 task, Q4_K_M hỏng 3/30 task (lỗi đổi xe / đổi trạng thái lô). Q8_0 giữ nguyên điểm của f16 với một nửa dung lượng; Q4_K_M nhỏ nhất nhưng tụt rõ hơn. Bonus `--no-template-kwargs` chưa chạy xong vì Colab ngắt kết nối.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 task dev, k = 3, một seed train. Mỗi task chiếm 1.7 điểm phần trăm pass^k. Cùng config, run base-zero chạy hai lần (batch 16 và batch 4) cho 0.083 và 0.067, nên chênh lệch ±1–2 task là nhiễu.
- Bước 2 đã chạy hai lần cùng config và seed (loss gần như trùng, 717 s và 693 s, do GPU không tất định). Bước 3–4 dùng adapter của lần sau, khớp `results/train_meta.json`. `results/train.log` trên Drive bị cắt cụt; log loss đầy đủ nằm trong `train_meta.json`.
- Bước 3 chạy với `--batch 4` vì few-shot batch 16 bị OOM trên T4. Batch chỉ đổi tốc độ, không đổi task, k hay cách chấm.
- Task dev được tách theo `task_id` nhưng sinh từ cùng bộ template với task train. Điểm 0.98 là trên phân phối quen, không nói gì về câu hỏi kiểu mới.
- Base chỉ được thử zero và few (4 ví dụ), chưa thử many-shot (`--many`).
- Export chỉ đo trên 30 task, khác backend (llama.cpp so với HF) nên chênh lệch nhỏ có thể do sampler chứ không chỉ do quantize.
