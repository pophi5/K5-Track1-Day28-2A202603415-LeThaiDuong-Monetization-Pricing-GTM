# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h30 các ngày trong tuần và chiều/tối Thứ Bảy – Chủ Nhật (khung 18h–23h và cuối tuần chiếm 45% tổng lượng tin nhắn tư vấn) |
| Khách đang làm gì | Chủ trung tâm hoặc trưởng nhóm tuyển sinh kiểm tra tin nhắn chưa trả lời sau giờ hành chính, thấy hàng chục phụ huynh hỏi học phí và lịch học thử bị bỏ lỡ hoặc phải chờ tới sáng hôm sau mới có người nhắn lại |
| Đang nhìn vào app, kênh nào | Ứng dụng Zalo OA (Zalo Official Account Admin), hộp thư Facebook Page (Meta Business Suite) và màn hình quản lý danh sách học viên tiềm năng trên phần mềm EduManager |

## Điểm nhúng

- Sản phẩm nằm ở: Tiện ích (add-on) tích hợp trực tiếp trên Zalo OA và fanpage Facebook của trung tâm, được kích hoạt một chạm ngay trong mục "Tin nhắn & Tuyển sinh" của phần mềm quản lý trung tâm EduManager để tự động đọc bảng học phí, lịch khai giảng và đẩy lịch học thử về CRM.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.180.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 468,5 USD | channel, B14 |
| Ngân sách CAC | 100.279.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,0 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,2% | channel, B18 |

- Kết luận vùng chết: Doanh thu một trung tâm là 468,5 USD/tháng, rơi thẳng vào vùng chết (50–1.000 USD/tháng): quá đắt và cần tích hợp sâu (Zalo OA, bảng học phí, chạy thử) nên chủ trung tâm không thể tự quẹt thẻ PLG, nhưng nếu tự đi bán trực tiếp (Sales-led) phải ứng trước 25.000.000đ tiền mặt cho mỗi khách và tốn thời gian tìm từng trung tâm lẻ dù ngân sách CAC 12 tháng gấp 4,0 lần.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 12.180.000đ/tháng (468,5 USD) nằm trong vùng chết khiến PLG khó tự chốt còn Sales-led tốn trước 25.000.000đ/khách; chọn Partner-led qua EduManager giúp tiếp cận ngay tệp 1.200 trung tâm đang dùng đúng lúc pain moment mà không đốt vốn lưu động, đồng thời biên lãi gộp sau chia 30% doanh thu vẫn đạt 55,2% (trên ngưỡng an toàn 50%).
- Tên công ty đối tác: EduManager
- Đối tác được gì ngoài hoa hồng: Có thêm tính năng "Trợ lý AI trực tin nhắn ca tối" gắn thẳng vào hệ sinh thái mà không tốn đội kỹ sư tự xây, giúp giữ chân 1.200 trung tâm đang dùng (giảm tỷ lệ rời bỏ phần mềm) và tạo lợi thế bán mới so với các phần mềm quản lý trung tâm khác.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất nguồn thu chia sẻ 30% định kỳ (~3,65 triệu/trung tâm/tháng, tương đương ~365 triệu/tháng nếu chỉ 100 trung tâm bật tính năng), mất công tích hợp đồng bộ bảng học phí/lịch học thử và gây gián đoạn trải nghiệm của chính các trung tâm đang bật trợ lý trên Zalo OA.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Triển khai thử nghiệm tận tay cho 5 trung tâm cỡ vừa do EduManager giới thiệu; đạt containment ≥ 70% và đặt được ≥ 150 lịch học thử/trung tâm/tháng | Founder (gặp trực tiếp chủ trung tâm) + 1 kỹ sư tích hợp + 1 QA nội bộ | Cắm trực tiếp vào Zalo OA/fanpage, nạp bảng học phí & lịch khai giảng, đọc lại 100% ca chuyển người để đo containment thực tế, tỷ lệ retry thật và ghi lại bằng chứng tiết kiệm lương ca tối |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Đạt 25 trung tâm trả phí (tỷ lệ chuyển đổi ~2% tệp 1.200 trung tâm của EduManager), doanh thu ~304,5 triệu/tháng (sau chia đối tác còn ~213 triệu/tháng) | Account Manager phía EduManager (giới thiệu trong app & webinar) + 1 nhân sự onboarding của startup | Bật nút kích hoạt add-on ngay trong giao diện EduManager, đồng tổ chức 2 buổi demo nhóm/tháng; theo dõi đèn báo sớm Day 27: containment từng trung tâm (< 60% bật cảnh báo vàng, < 55% bật cảnh báo đỏ), thời gian onboarding < 3 ngày |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng sang đối tác phần mềm thứ 2 hoặc chuỗi trung tâm kỹ năng/toán tư duy khi đạt ≥ 40 trung tâm tiếng Anh trả phí, tỷ lệ gia hạn tháng thứ 3 ≥ 85% và containment trung bình ≥ 72% | Founder + Trưởng nhóm vận hành đối tác | Chuẩn hóa quy trình tự kết nối bảng học phí không cần kỹ sư làm tay, sau đó mới đàm phán đối tác quản lý giáo dục tiếp theo |
