# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ / tháng (6.000 đ / hội thoại hoàn thành) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Các ca khó hoặc phụ huynh muốn gặp người (900 cuộc/tháng) do tư vấn viên sẵn có của trung tâm trực tiếp xử lý như thiết kế sản phẩm, nên chi phí chuyển người (5.400.000đ/tháng) không nằm trong giá vốn của startup mà startup chỉ gánh 450.000đ/tháng chi phí QA nội bộ đọc lại 5% hội thoại.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công nằm trong khoảng 9.000.000đ – 12.600.000đ/tháng (50–70% lương 2 tư vấn viên ca tối là 18.000.000đ), còn trần theo giá trị là 32.400.000đ – 81.000.000đ/tháng (10–25% của 324.000.000đ doanh thu học phí từ 180 lịch học thử × 30% × 6 triệu), chênh nhau 6,4 lần; tôi chọn trần theo nhân công (12.600.000đ/tháng, tức 6.000đ/hội thoại hoàn thành) vì chủ trung tâm dễ tự kiểm ngay từ bảng lương đang trả mỗi tháng, còn giá trị học phí không thể quy công 100% cho AI.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn để giữ biên lãi gộp đạt mục tiêu 60% ở giá bán 5.800đ/hội thoại là containment ≥ 54,9%, trong khi eval hiện tại đạt 70,0% nên đang dư vùng đệm an toàn 15,1 điểm phần trăm (nếu tụt gần 55%, ưu tiên cải thiện prompt/dữ liệu để tăng containment trước khi phải tăng giá).
