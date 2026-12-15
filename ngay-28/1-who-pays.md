# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tự động hóa tin nhắn trên Zalo OA và fanpage cho trung tâm tiếng Anh. | Phần mềm | Quản lý marketing hoặc phụ trách IT / vận hành công cụ | Các phần mềm chatbot kịch bản giá rẻ (1–2 triệu/tháng) hoặc ChatGPT Plus |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn tư vấn ca tối (18h–23h) và cuối tuần trên Zalo OA và fanpage, tự trả lời học phí, lịch khai giảng và đặt lịch học thử thay ca trực người. | Nhân sự | Chủ trung tâm hoặc Giám đốc vận hành / Tuyển sinh | Lương 2 tư vấn viên trực ca tối và cuối tuần (18.000.000đ/tháng) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chọn câu B để bán vào túi tiền nhân sự (18.000.000đ/tháng cho 2 tư vấn viên ca tối và cuối tuần) thay vì túi phần mềm nhỏ hẹp; người duyệt chi là chủ trung tâm hoặc Giám đốc tuyển sinh, họ so trực tiếp với chi phí lương ca tối nên mức giá khoảng 12 triệu/tháng dễ được gật đầu vì tiết kiệm rõ rệt ngay tháng đầu.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn tuyển sinh trên Zalo OA và fanpage (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử), đặc biệt khung 18h–23h và cuối tuần (chiếm 45% tổng lượng tin nhắn). |
| 2. Hôm nay ai làm | 2 tư vấn viên tuyển sinh trực xoay ca buổi tối và cuối tuần của trung tâm tiếng Anh. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng tiền lương cho 2 tư vấn viên ca tối (9.000.000đ/người/tháng), xử lý 3.000 cuộc hội thoại/tháng; ngoài ra còn rủi ro mất phụ huynh nếu trả lời chậm vào giờ cao điểm buổi tối. |
| 4. Ai duyệt khoản đó | Chủ trung tâm tiếng Anh (hoặc Giám đốc vận hành / Trưởng phòng tuyển sinh đối với chuỗi từ 3 cơ sở trở lên). |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi chuẩn về học phí, chương trình học, lịch khai giảng theo bảng dữ liệu của trung tâm | Sản phẩm nhận | 4.000 token tài liệu chuẩn được cache, trả lời tức thì 24/7 trên Zalo OA và fanpage |
| Hỏi nhu cầu trình độ đầu vào, gửi link/lịch kiểm tra trình độ và chốt lịch học thử | Sản phẩm nhận | Ghi nhận tự động lịch học thử (180 lịch/tháng) và đẩy về hệ thống trung tâm |
| Tư vấn ca khó (học sinh mất gốc nặng, lộ trình cá nhân hóa, khiếu nại chất lượng hoặc xin giảm học phí đặc biệt) | Vẫn để người | Chuyển ngay sang tư vấn viên kèm tóm tắt ngữ cảnh hội thoại (30% tổng cuộc, tức 900 cuộc/tháng) |
| Gọi điện nhắc lịch, đón phụ huynh đến học thử trực tiếp và chốt ký hợp đồng đóng học phí | Vẫn để người | Tư vấn viên trung tâm đảm nhận phần thuyết phục trực tiếp và thu tiền |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý AI trả lời đủ thông tin (học phí, lịch khai giảng, kiểm tra trình độ hoặc đặt lịch học thử), kết thúc mà không cần chuyển cho tư vấn viên và phụ huynh không nhắn hỏi lại trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Chủ trung tâm trả tiền cho một lượt phụ huynh được tư vấn trọn vẹn thay tư vấn viên ca tối, không quan tâm hệ thống gọi bao nhiêu lượt API hay bao nhiêu token. |
| Đếm tự động được không? Đếm bằng gì? | Đếm tự động được 100% bằng log hội thoại tích hợp Zalo OA / fanpage: kiểm tra cờ `escalated = false` và không có tin nhắn mới từ cùng `user_id` trong cửa sổ 24 giờ sau phản hồi cuối của AI. |
| Viết thành câu chặt được không? | Có: "Một hội thoại hoàn thành = phiên tư vấn có cờ `escalated = false` và không phát sinh tin nhắn hỏi tiếp từ phụ huynh trong 24 giờ kể từ câu trả lời cuối của trợ lý AI." |
