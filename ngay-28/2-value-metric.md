# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Với đơn vị "hội thoại tư vấn hoàn thành", log Zalo OA/fanpage chứng minh trực tiếp 100% phiên do AI trả lời không chuyển người (`escalated = false`); ngược lại, nếu đo theo "học viên đăng ký khóa" thì attribution Thấp vì phụ huynh quyết định còn phụ thuộc buổi học thử và tư vấn viên chốt trực tiếp. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Eval và chạy thử cho thấy AI tự xử lý trọn vẹn 70% cuộc hội thoại (2.100/3.000 cuộc/tháng); 30% còn lại (900 cuộc) vẫn phải chuyển tư vấn viên xử lý ca khó hoặc yêu cầu gặp người. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời tin nhắn hỗ trợ khách hàng và chuyển người khi gặp ca khó | Usage / Resolution (mỗi hội thoại AI giải quyết xong, không tính ca chuyển người) | 0,99 USD / hội thoại giải quyết xong (~25.740đ theo tỷ giá 26.000đ/USD) | https://www.intercom.com/pricing | 15/12/2026 |
| Tidio Lyro AI Agent | Chatbot AI tư vấn đa kênh trả lời câu hỏi thường gặp và hỗ trợ đặt lịch/mua hàng | Usage (gói theo số cuộc hội thoại AI xử lý mỗi tháng) | Từ 39 USD/tháng (50 hội thoại) đến 350 USD/tháng (500 hội thoại), tương đương ~0,70–0,78 USD/hội thoại | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage — tính tiền theo mỗi cuộc hội thoại tư vấn hoàn thành (một job hoàn thành mà AI tự trả lời xong, không chuyển cho tư vấn viên).
2. Attribution và autonomy, bằng chứng: Ở cấp độ hội thoại hoàn thành, Attribution đạt mức Cao (log Zalo OA/fanpage xác nhận trực tiếp phiên do AI xử lý xong không chuyển người) và Autonomy ở mức Trung bình (containment 70% theo eval và chạy thử, còn 30% chuyển tư vấn viên).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không chọn Outcome theo "học viên đăng ký khóa" vì attribution cho quyết định đóng học phí còn phụ thuộc buổi học thử nên dễ gây tranh cãi đối soát; chọn Usage theo hội thoại hoàn thành khớp với thực tế Attribution Cao × Autonomy Trung bình, giống cách Intercom Fin chỉ thu tiền trên ca AI giải quyết xong để chủ trung tâm không thấy bị tính oan ca chuyển người.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (giai đoạn đầu dùng Usage thuần theo hội thoại hoàn thành để dễ so trực tiếp với lương tư vấn viên; có thể cân nhắc gói nền cố định kèm hạn mức sau 6 tháng nếu khách biến động lượng tin nhắn quá mạnh theo mùa tuyển sinh).
