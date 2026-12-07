# LAB 21 · Báo cáo (1 trang)

Nhóm: PhamNguyenKhoa (cá nhân) · Máy: Google Colab T4 (miễn phí) · Adapter: live, tự train trên Colab
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-PhamNguyenKhoa-2A202603795-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1TtMnb8yYGAZ4-KSNZzttbzsw5tHGqLyH · Công cụ AI đã dùng: Claude Code

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng mang loss: một `<tool_call>…</tool_call><|im_end|>`, 37/1194 token (3,1%) ở dòng mẫu, 3,08% trên toàn bộ dữ liệu train. System prompt, câu người dùng và kết quả tool chỉ là ngữ cảnh. Kết quả tool bị loại vì đó là lời của database: train lên nó sẽ dạy model tự bịa kết quả thay vì gọi tool.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch, effective batch 8, fp16 trên T4 · rows: 1040 (727 trajectory sau lọc verdict và khử trùng) · 10,1 triệu tham số train (1,67%) · 130 bước · thời gian: 14,4 phút.
Loss giảm từ 0,645 (bước 5) xuống 0,004 (bước 130). Loss chỉ đo khả năng chép lại quyết định trong dữ liệu train, không nói model làm đúng task mới, nên kết luận dựa vào pass^k trên dev ở bước 3. Split theo `task_id`, script `assert` không có task dev nào trong dữ liệu train.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13929 |
| adapted | zero | 0.97 | 3439 |
| regression: contract còn lại | base → adapted | 0.18 → 0.23 | |

60 task dev tool-call và 60 task dev SQL, k = 3 lượt mỗi task, temperature 0.7. Base được thử zero-shot (pass^k 0.08) và few-shot 4 ví dụ (0.27), chọn few-shot làm baseline.

Kết luận: có, trên contract tool-call adapter thắng prompt mạnh nhất của base rất rõ (0.97 so với 0.27), và tốn ít token hơn khoảng 4 lần cho mỗi lượt giải được, vì không cần nhét ví dụ vào prompt. Lỗi chính của base là không làm hành động được yêu cầu (không đổi xe, không mở ticket, huỷ mà không tra lô trước). Contract SQL không được train nhưng không bị hỏng: pass^k nhích từ 0.18 lên 0.23, chủ yếu vì adapted viết đúng định dạng khối ```sql``` nhiều hơn (format 0.65 → 0.91).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Chạy lại trên 10 task dev tool-call đầu tiên, k = 3, qua `llama-server --jinja`; điểm "trước export" là của adapter HF trên đúng 10 task đó. Bản f16 giữ nguyên điểm (0.90), nên merge và chuyển sang GGUF không làm mất gì. Bản Q4_K_M nhỏ hơn 3 lần nhưng tụt xuống 0.80: có 1 lượt chọn sai loại xe và 1 lượt gán xe trước khi gọi `get_shipment`. Với 10 task, mỗi task hỏng làm giảm 0.10, nên chênh lệch này chỉ tương ứng 1 task. Chat template có nằm trong GGUF (`template_in_gguf: true`). Bản Q8_0 đã được tạo (639 MB, có trong thư mục Drive) nhưng không chạy lại vì thiếu thời gian.

## 5 · Điều chúng tôi chưa chắc
- Dev chỉ có 60 task mỗi contract và k = 3, một seed, một lần train: chênh lệch nhỏ (như +0.05 ở SQL) có thể chỉ là nhiễu.
- Task dev được sinh từ cùng template câu hỏi với task train (khác lô hàng, khác cách viết), nên adapter có thể đang học template hơn là hiểu yêu cầu. Kết quả trên yêu cầu thật của người dùng có thể thấp hơn.
- Checker chấm theo state cuối của database và một số luật về câu trả lời; nó có thể bỏ sót câu trả lời cuối sai nội dung nhưng không vi phạm luật nào.
- Không chạy many-shot: phiên Colab miễn phí bị ngắt khi đang chạy, và không đủ thời gian chạy lại.
- Bước 4 chỉ chạy lại trên 10 task dev (xem §4) vì giới hạn thời gian; llama-server trên Colab chạy bằng CPU nên rất chậm. Kết luận về Q4_K_M dựa trên 1 task chênh lệch, chưa đủ chắc.
- Không làm các thí nghiệm bonus.
