# Ưu tiên cải tiến chất lượng

**Quản lý điện thoại trẻ em** · Bài 5 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## Pareto

Tách 20 lượt ghi nhận lịch sử khỏi sáu ca chạy trên B15. Sắp số lượt giảm dần, chia từng loại cho tổng rồi cộng dồn.

| Nhóm lỗi | Lượt | Tỷ lệ | Lũy kế |
| --- | --- | --- | --- |
| Liên kết | 9 | 45% | 45% |
| Đồng bộ | 5 | 25% | 70% |
| Giao diện | 3 | 15% | 85% |
| Báo cáo | 2 | 10% | 95% |
| Khác | 1 | 5% | 100% |

Ba nhóm đầu giải thích 85% số lượt. Lỗi liên kết sai vẫn chặn phát hành dù hiếm gặp. Không dùng tần suất làm tiêu chí duy nhất.

## Mở rộng có số liệu

- DPMO = 3 lỗi / (100 phiên × 2 cơ hội) × 1.000.000 = 15.000. Đây là tập dữ liệu độc lập.
- Với Z = 1,96, p = 0,5 và sai số 0,05, làm tròn lên Z²p(1−p)/0,05² được 385 quan sát.
- Từ 10 lần đo trên trang 04 của Excel, thời gian trung bình 1,47 giây, P95 = 1,965 giây. So với mục tiêu 2 giây. Cận kiểm soát trung bình ± 3 độ lệch chuẩn mẫu mô tả biến thiên của dữ liệu.
- Ví dụ chi phí chất lượng quy đổi 0,20 phòng ngừa + 0,40 thẩm định + 0,50 sửa nội bộ + 0,20 hỗ trợ sau bàn giao = 1,30 triệu đồng.

**PDCA.** Chọn LK01 làm mục tiêu, sửa kiểm tra hạn mã, Tùng chạy lại ba mốc biên rồi bổ sung các ca đạt vào bộ hồi quy. Nếu còn sai, mở lại phiếu với mã bản mới.
