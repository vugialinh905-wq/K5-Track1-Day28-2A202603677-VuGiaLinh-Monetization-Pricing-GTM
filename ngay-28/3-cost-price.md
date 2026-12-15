# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ mỗi cuộc hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000đ một tháng, tức 6.000đ mỗi cuộc (theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800đ mỗi cuộc hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm tự xử lý 900 cuộc chuyển mỗi tháng nên khoản 5.400.000đ này không nằm trong chi phí của startup; nếu nhận về (biến thể B), tổng chi phí lên 9.223.392đ, giá sàn 27.670.176đ một tháng, vượt xa trần 12.600.000đ.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9.000.000–12.600.000đ một tháng (50–70% của 18.000.000đ), theo giá trị ra 32.400.000–81.000.000đ (10–25% của 324.000.000đ học phí), chênh khoảng 6,4 lần ở mức cao. Chọn nhân công vì trung tâm tự kiểm được từ bảng lương, còn học phí thì chưa chứng minh được là nhờ trợ lý.

## Ngưỡng sống còn

- Một câu: Containment phải từ 54,9% trở lên để biên lãi gộp đạt 60% ở giá 5.800đ; eval hiện tại 70%, dư 15,1 điểm.

Biên lãi gộp theo containment (vùng nháp tab `price`, cột G–H): 50% → 56,1%; 60% → 63,4%; 70% → 68,6%; 80% → 72,5%; 90% → 75,6%. Các số này chưa tính trần hóa đơn: khi chạm trần 12.600.000đ (containment khoảng 72% trở lên), biên dừng ở 69,7% = 1 − 3.823.392 ÷ 12.600.000.

## Điểm yếu cần nói trước

- Trần hóa đơn: 12.600.000đ một tháng cho mức dùng tới 3.000 cuộc, bằng giá trần. Ở giá 5.800đ, mức này chạm khi có khoảng 2.172 cuộc hoàn thành (containment khoảng 72%).
- Phần công trung tâm vẫn gánh: cộng 5.400.000đ xử lý 900 cuộc chuyển, trung tâm tốn 12.180.000 + 5.400.000 = 17.580.000đ, gần bằng 18.000.000đ đang trả. Vậy phần tiết kiệm tiền là nhỏ; lợi ích chính là phụ huynh được trả lời ngay buổi tối và cuối tuần.
- Mốc 18.000.000đ chỉ là lương ca tối và cuối tuần, trong khi 2.100 cuộc tính cả ngày. Giảm được bao nhiêu công ban ngày: chưa có số, cần hỏi trung tâm.
