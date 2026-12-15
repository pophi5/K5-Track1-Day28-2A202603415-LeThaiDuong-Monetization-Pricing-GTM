# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trích xuất học phí, lịch khai giảng và chính sách ưu đãi từ bảng dữ liệu chuẩn của trung tâm (4.000 token đã khóa trong hệ thống); khi phụ huynh hỏi ngoài bảng dữ liệu, yêu cầu giảm giá đặc biệt hoặc khi điểm tin cậy dưới ngưỡng, hệ thống tự động ngắt trả lời và chuyển ngay sang tư vấn viên kèm tóm tắt ngữ cảnh (hiện chiếm 30% tổng cuộc hội thoại). Ngoài ra, đội QA nội bộ đọc kiểm tra ngẫu nhiên 5% hội thoại mỗi tháng và trung tâm có nút tắt trợ lý theo từng kênh Zalo OA/fanpage trong vòng 1 phút nếu phát hiện sai sót; mọi cam kết học phí chính thức chỉ có hiệu lực khi tư vấn viên xác nhận trên phiếu đăng ký.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Toàn bộ lịch sử tin nhắn trên Zalo OA và fanpage, số điện thoại phụ huynh, thông tin trình độ học sinh và bảng học phí của trung tâm chỉ được dùng để trả lời trong phiên tư vấn và lưu log đối soát riêng theo từng trung tâm. Chúng tôi gọi API mô hình doanh nghiệp có cam kết Zero Data Retention / không dùng dữ liệu đầu vào để huấn luyện lại mô hình nền (có phụ lục bảo mật kèm hợp đồng), đồng thời tách biệt hoàn toàn dữ liệu giữa các trung tâm khác nhau.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ tin nhắn gốc vẫn nằm trực tiếp trên Zalo OA và fanpage thuộc quyền sở hữu của trung tâm, còn lịch học thử và thông tin phụ huynh được đồng bộ liên tục theo thời gian thực về phần mềm EduManager của trung tâm. Ngoài ra, trung tâm có thể tự bấm xuất toàn bộ log hội thoại và bảng câu hỏi–trả lời định dạng CSV/JSON bất cứ lúc nào; nếu startup ngừng vận hành, chúng tôi cam kết thông báo trước tối thiểu 30 ngày và bàn giao toàn bộ bản sao lưu dữ liệu trước khi đóng máy chủ.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Kết quả eval và chạy thử 3.000 cuộc/tháng: containment đạt 70% (2.100 cuộc tự xong), 30% chuyển người kèm danh sách nhóm ca khó bắt buộc chuyển |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn phụ lục trách nhiệm báo giá sai và quy trình bồi hoàn/tắt khẩn cấp · deadline 22/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Luật chuyển người tự động khi câu hỏi ngoài bảng học phí, nút ngắt trợ lý theo từng kênh trong 1 phút và quy trình QA đọc lại 5% hội thoại mỗi tháng |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `3-cost-price.xlsx`: chi phí 1.821đ/job hoàn thành, giá bán 5.800đ, biên lãi gộp 68,6% (sau chia đối tác 55,2%), ngưỡng sống còn containment ≥ 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư vận hành dựng dashboard theo dõi đèn báo sớm containment (< 60% vàng, < 55% đỏ) và tỷ lệ retry theo từng trung tâm · deadline 25/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số (số phụ huynh được tư vấn ca tối, số lịch học thử đặt qua AI, chi phí tiết kiệm so với 2 tư vấn viên, tốc độ phản hồi) |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền, không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số hội thoại phụ huynh được AI tư vấn trọn vẹn (đặc biệt 18h–23h và cuối tuần) | 2.100 hội thoại (trong đó ~945 cuộc rơi vào ca tối và cuối tuần) | Cho thấy khối lượng việc thực tế trợ lý đã gánh thay tư vấn viên mà phụ huynh không bị bỏ lỡ ngoài giờ |
| Số lịch học thử được đặt thành công qua trợ lý AI | 180 lịch học thử (ước tính 54 học viên đăng ký, doanh thu ~324 triệu đồng) | Gắn trực tiếp hoạt động trực tin nhắn với doanh thu tuyển sinh của trung tâm |
| Chi phí tiết kiệm so với duy trì 2 tư vấn viên trực ca tối | 5.820.000đ/tháng (hóa đơn AI 12.180.000đ so với 18.000.000đ lương ca tối) | Chứng minh ngay bằng tiền mặt trên bảng lương rằng sản phẩm rẻ hơn cách làm cũ 32,3% |
| Thời gian phản hồi trung bình cho phụ huynh nhắn tin sau 18h | 15 giây (so với 2–10 giờ chờ đến sáng hôm sau trước đây) | Giải quyết trực tiếp nỗi đau mất khách vì trả lời chậm vào khung giờ vàng buổi tối |
