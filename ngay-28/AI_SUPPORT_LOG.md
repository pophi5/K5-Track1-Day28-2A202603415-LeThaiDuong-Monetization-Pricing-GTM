# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Value metric (Trạm 2) | Nên bán theo Outcome (thu tiền trên mỗi học viên đăng ký khóa) để lấy phần giá trị lớn hơn thay vì tính theo hội thoại | Từ chối | Attribution cho quyết định đăng ký khóa ở mức Thấp vì còn phụ thuộc buổi học thử và tư vấn viên chốt trực tiếp; dễ gây tranh cãi đối soát nên chốt Usage theo hội thoại hoàn thành |
| CFO stress test (Trạm 3) | Không được chia tổng chi phí 3.823.392đ cho 3.000 cuộc thử (ra 1.274đ) mà phải chia cho 2.100 cuộc hoàn thành (ra 1.821đ), tăng 43% so với tính nhầm | Chấp nhận | Kiểm tra lại trên tab `cost` (B39 vs B40) hoàn toàn chính xác; lấy 1.821đ làm mẫu số tính giá sàn 5.462đ |
| CFO stress test (Trạm 3) | Nên nâng tỷ lệ retry lên 20% để dự phòng lỗi API giờ cao điểm buổi tối | Từ chối | Không có căn cứ từ dữ liệu chạy thử; giữ mức 8% theo đề bài A (160.992đ/tháng) và ghi rõ là ước tính cần đo lại ở Tháng 1 |
| Kênh GTM 90 ngày (Trạm 4) | Ngân sách CAC 100,3 triệu gấp 4 lần chi phí sales 25 triệu nên có thể chạy song song cả Sales-led và Partner-led | Một phần | Công nhận về mặt toán học Sales-led không âm tiền (gấp 4,0 lần), nhưng từ chối chạy 2 kênh cùng lúc; 90 ngày đầu chỉ tập trung đúng 1 kênh Partner-led qua EduManager để không ứng trước tiền mặt và thoát rủi ro vùng chết 468,5 USD/tháng |
| Security & Procurement (Trạm 5) | Câu trả lời về dữ liệu và ngắt khẩn cấp cần nêu rõ nơi lưu tin nhắn gốc và có deadline cụ thể cho các tài liệu chưa hoàn thiện thay vì hứa chung chung | Chấp nhận | Đã bổ sung cam kết Zero Data Retention, cơ chế tin nhắn nằm sẵn trên Zalo OA/EduManager, xuất CSV/JSON và gắn deadline 22/12/2026 và 25/12/2026 cho 2 tài sản còn thiếu |
