# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh. Các cam kết dưới đây là bản thảo để đưa vào hợp đồng, chưa ký với khách nào.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai. Trợ lý chỉ được trả lời học phí, lịch khai giảng theo bảng do trung tâm cung cấp và duyệt; không có trong bảng thì nói chưa có thông tin và chuyển tư vấn viên. Trợ lý không hứa ưu đãi, không cam kết đầu ra, không tự kết luận xếp lớp. Hiện 30% số cuộc (900/3.000) được chuyển cho người.

Khi sai: chúng tôi đọc lại 5% số cuộc mỗi tháng (150 cuộc); phát hiện báo sai học phí hoặc lịch thì báo trung tâm trong ngày làm việc để tư vấn viên đính chính với phụ huynh, và không tính tiền cuộc đó. Trung tâm có thể tắt trợ lý bất cứ lúc nào, tin nhắn trở lại hộp thư của tư vấn viên. Khoảng trống: đọc 5% nghĩa là có lỗi sẽ lọt, và chúng tôi chưa có số đo tỷ lệ báo sai học phí.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Tin nhắn, tên và số điện thoại phụ huynh, tên và trình độ của học viên chỉ dùng để trả lời và để kiểm tra chất lượng cho chính trung tâm đó; không dùng để huấn luyện mô hình, không dùng chung giữa các trung tâm. Nội dung tin nhắn có đi qua nhà cung cấp mô hình AI để tạo câu trả lời, nên chúng tôi chỉ chọn nhà cung cấp có điều khoản bằng văn bản là không huấn luyện trên dữ liệu gửi qua API, và đính kèm điều khoản đó vào hợp đồng. Khoảng trống: chưa chốt nhà cung cấp nên chưa có văn bản này; Founder hoàn tất trước 22/12/2026, chưa có thì chưa nhận dữ liệu thật.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Zalo OA và fanpage là tài khoản của trung tâm, nên kênh và phụ huynh vẫn thuộc về trung tâm; gỡ trợ lý ra thì tư vấn viên trả lời tiếp như cũ. Phần chúng tôi giữ là log hội thoại, danh sách lịch học thử và bộ câu trả lời. Cam kết dự thảo: trung tâm được xuất các phần này ra file CSV khi yêu cầu; nếu ngừng dịch vụ, chúng tôi báo trước 30 ngày, bàn giao file rồi xóa dữ liệu trong 30 ngày sau bàn giao và gửi xác nhận bằng văn bản. Khoảng trống: chức năng xuất file chưa chạy thử; Founder thử và lưu file mẫu trước 05/01/2027.

## Bộ bằng chứng

"Đã có" chỉ ghi cho tài liệu làm đúng cho sản phẩm này. Các bài Day 21–27 của tôi làm cho sản phẩm khác, nên chỉ dùng lại khung.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Mức 70% là số của đề, chưa có báo cáo kèm theo. Founder làm, hạn 29/12/2026: dùng lại khung Day 21 (bộ ca theo 6 nhóm, đếm riêng lỗi nghiêm trọng), thêm ca báo sai học phí và lịch |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder làm, hạn 22/12/2026: dùng khung Harm Map Day 22 cho 3 rủi ro (báo sai học phí, lộ số điện thoại phụ huynh, bỏ sót phụ huynh cần gặp người), kèm bảng ai chịu, ai được tắt |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Founder làm, hạn 05/01/2027: dùng khung 4 mức tự động Day 23, bắt đầu từ mức tư vấn viên duyệt trước khi gửi; containment dưới 60% thì dừng bán mới |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ, giá 5.800đ mỗi cuộc hoàn thành, biên lãi gộp 68,6%, ngưỡng sống còn 54,9%. Là mô hình trên số của đề, chưa phải số thu chi thật |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Founder làm, hạn 12/01/2027: dùng khung đèn xanh, vàng, đỏ của Day 27, theo dõi hằng tuần containment, số cuộc chờ người xử lý và chi phí mỗi cuộc |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 con số ở mục dưới, dùng số của đề; bản số thật đầu tiên có sau tháng chạy đầu của trung tâm đầu tiên |

## Báo cáo tháng gửi người giữ tiền

Gửi giám đốc trung tâm. Giá trị mẫu tính từ số của đề.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Phụ huynh nhắn buổi tối, cuối tuần được trả lời xong không cần nhân viên | 945 cuộc (1.350 × 70%, giả định buổi tối cũng đạt 70%) | Đây là phần việc của ca tối mà trung tâm đang trả lương |
| Lịch học thử đặt qua trợ lý | 180 lịch | Là đầu vào của doanh thu. Không ghi là học viên do trợ lý mang về, vì chưa chứng minh được |
| Tổng tiền trung tâm bỏ ra | 17.580.000đ = 12.180.000đ tiền trợ lý + 5.400.000đ công xử lý cuộc chuyển, so với 18.000.000đ lương ca tối | Thấy thẳng là đỡ tốn hơn hay không, kể cả phần công nhân viên vẫn phải làm |
| Cuộc chuyển cho tư vấn viên | 900 cuộc, khoảng 90 giờ công (6 phút mỗi cuộc) | Biết cần giữ bao nhiêu người và có phụ huynh nào đang chờ |
