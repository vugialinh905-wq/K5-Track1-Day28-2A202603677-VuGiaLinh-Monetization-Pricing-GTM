# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log cho biết cuộc nào chỉ có trợ lý trả lời, không chuyển người, nên biết ai làm xong việc. Nhưng phụ huynh im lặng 24 giờ chưa chắc đã được giải đáp (đọc lại 5% số cuộc để kiểm), và chưa chứng minh được phụ huynh đăng ký khóa là nhờ trợ lý |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Đề bài A: eval và chạy thử cho thấy trợ lý tự làm xong 70% (2.100/3.000 cuộc); 30% (900 cuộc) vẫn cần tư vấn viên |

## Hai sản phẩm thật để so

Giá đọc trực tiếp trên trang giá của hãng. Quy đổi theo tỷ giá của đề 26.000đ/USD.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Fin AI Agent (Intercom) | Tự trả lời tin nhắn của khách, ca không làm được thì chuyển người | Mỗi outcome, tối đa 1 lần một cuộc; khách xin gặp người thì không tính tiền | 0,99 USD/outcome (khoảng 25.740đ), chưa gồm phí helpdesk | https://fin.ai/pricing | 15/12/2026 |
| Tidio (Lyro AI) | AI trả lời câu hỏi thường gặp cho doanh nghiệp nhỏ, phần còn lại chuyển nhân viên | Gói tháng theo hạn mức cuộc hội thoại, gộp cả cuộc AI và cuộc người trả lời | Growth từ 63 USD/tháng cho 100 cuộc, trả theo năm (khoảng 0,63 USD, tức 16.380đ/cuộc) | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Outcome ở mức hẹp, tính tiền theo mỗi cuộc hội thoại hoàn thành đúng định nghĩa job ở Trạm 1; cuộc chuyển tư vấn viên không tính tiền.
2. Attribution và autonomy, bằng chứng: cả hai ở mức trung bình, vì log chỉ ra được cuộc nào trợ lý tự làm xong và eval cho containment 70%, nhưng chưa có bằng chứng nối tới đăng ký khóa học nên không tính tiền theo lịch học thử hay học viên mới.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: có lệch. Ma trận chỉ gợi ý outcome khi cả hai trục cao; sản phẩm này ở mức trung bình, nằm giữa bốn ô, và slide khuyên hybrid khi chưa chắc. Vẫn chọn tính theo cuộc hoàn thành vì chỉ thu tiền cho việc hẹp mà log chỉ ra được ai làm xong, không thu theo lịch học thử hay đăng ký; Fin đã bán theo cách này; và trung tâm chỉ trả cho việc tư vấn viên không phải làm. Hai điều kiện đi kèm: hai bên ký định nghĩa "cuộc hoàn thành" trong hợp đồng, và có báo cáo eval (hạn 29/12/2026, xem Trạm 5) trước khi xuất hóa đơn đầu tiên. Không đặt trần hóa đơn nên hóa đơn thay đổi theo tháng; chúng tôi báo trước mức dự kiến dựa trên số cuộc tháng trước.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
