# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh. Số liệu lấy từ đề bài A; chỗ nào tự đặt thì ghi "Giả định".

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI giúp trung tâm tiếng Anh tự động trả lời tin nhắn trên Zalo OA và fanpage | Phần mềm | Giám đốc trung tâm, theo đề xuất của người phụ trách marketing (giả định) | Các phần mềm chatbot khác, so theo giá gói tháng và danh sách tính năng |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn cho trung tâm tiếng Anh, kể cả buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, đặt lịch học thử; ca khó chuyển cho người | Nhân sự | Giám đốc trung tâm, người đang duyệt lương tư vấn viên (giả định) | 2 tư vấn viên ca tối và cuối tuần, 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Khoản này nằm ở túi nhân sự, nơi trung tâm đã chi 18.000.000đ/tháng cho 2 tư vấn viên ca tối và cuối tuần, nên giám đốc chỉ cần cân lại một khoản đang có chứ không phải mở khoản mới. Nếu chọn câu A, sản phẩm rơi vào túi phần mềm và bị so với giá gói chatbot, không còn được so với công người.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn trên Zalo OA và fanpage: 3.000 cuộc/tháng, trong đó 45% (1.350 cuộc) rơi vào 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | Ca tối và cuối tuần: 2 tư vấn viên. Giờ hành chính: tư vấn viên ban ngày của trung tâm (giả định, đề không nêu) |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 2 × 9.000.000đ = 18.000.000đ/tháng cho ca tối và cuối tuần, tức khoảng 13.333đ mỗi cuộc (18.000.000 ÷ 1.350). Chi phí ban ngày và số phụ huynh bỏ đi vì chờ lâu: đề không có số, cần hỏi trung tâm |
| 4. Ai duyệt khoản đó | Giám đốc (thường là chủ) trung tâm, người duyệt lương và tuyển tư vấn viên (giả định cho trung tâm cỡ vừa) |

## Phạm vi: nói thật

Trợ lý trực cả ngày trên toàn bộ 3.000 cuộc và tự làm xong 70% (2.100 cuộc); 900 cuộc chuyển tư vấn viên. Mốc 18.000.000đ chỉ là chi phí ca tối và cuối tuần, nên không được nói sản phẩm thay toàn bộ tư vấn viên.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng | Sản phẩm nhận | Chỉ trả lời theo bảng học phí và lịch học do trung tâm cung cấp |
| Hỏi đáp, hướng dẫn kiểm tra trình độ | Sản phẩm nhận | Không tự kết luận xếp lớp |
| Đặt lịch học thử | Sản phẩm nhận | 180 lịch/tháng qua trợ lý |
| Xử lý ca khó: khiếu nại, hoàn tiền, xin ưu đãi ngoài bảng giá | Vẫn để người | Loại ca là giả định; nằm trong 900 cuộc chuyển/tháng |
| Nói chuyện với phụ huynh muốn gặp người | Vẫn để người | Trợ lý chuyển kèm nội dung đã trao đổi. Ngoài giờ cần người nhận ca hoặc hẹn gọi lại |
| Chốt đăng ký khóa học sau buổi học thử | Vẫn để người | Tỷ lệ học thử → đăng ký 30% phụ thuộc cả lớp học và tư vấn viên |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn được trợ lý trả lời, không chuyển cho tư vấn viên, và phụ huynh không nhắn thêm trong 24 giờ sau câu trả lời cuối của trợ lý.

Quy tắc đếm: phụ huynh nhắn lại trong 24 giờ thì vẫn là cuộc cũ; sau 24 giờ thì tính cuộc mới. Cuộc đã chuyển người là job thử, không phải job hoàn thành. Mốc 24 giờ là giả định, vì phụ huynh có thể đọc tin tối nay và trả lời tối mai; sẽ kiểm lại bằng log chạy thử.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi job là một phụ huynh được trả lời mà tư vấn viên không phải xử lý |
| Đếm tự động được không? Đếm bằng gì? | Được, từ log hội thoại: thời điểm tin cuối và cờ "đã chuyển người". Điểm yếu: im lặng cũng có thể là bỏ đi vì trả lời sai, nên đọc lại 5% số cuộc để kiểm |
| Viết thành câu chặt được không? | Được: "Sau câu trả lời cuối, phụ huynh không nhắn thêm trong 24 giờ và cuộc không chuyển cho người" |
