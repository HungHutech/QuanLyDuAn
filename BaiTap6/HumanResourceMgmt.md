# Phân công và cân bằng tải

**Quản lý điện thoại trẻ em** · Bài 6 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## 1. Ma trận trách nhiệm

R trực tiếp làm, A chịu trách nhiệm cuối cùng, C được hỏi ý kiến, I nhận thông tin. A/R kiêm hai vai. Mỗi gói cần đúng một A.

| Gói | Công việc | Tùng | Toàn | Hùng |
| --- | --- | --- | --- | --- |
| A | Khảo sát và xác định nhu cầu | A/R | C | C |
| B | Phân tích yêu cầu | A/R | C | C |
| C | Thiết kế giao diện và dữ liệu | A/R | C | C |
| D | Tài khoản và liên kết thiết bị | A | R | C |
| E | Giới hạn và báo cáo | A | C | R |
| F | Tích hợp chức năng | A | R | C |
| G | Kiểm thử và sửa lỗi | A/R | R | R |
| H | Tài liệu và bàn giao | A/R | C | C |

## 2. Giải quyết quá tải trong tuần tích hợp

Một tuần 5 ngày, mỗi ngày 8 giờ, 20% dành cho họp và phối hợp. Mỗi người còn 32 giờ trực tiếp. Dưới đây là phương án phân bổ thử, chỉ áp dụng khi hai nhánh đủ điều kiện tích hợp.

| Người | Giờ ban đầu | Tải | Điều chỉnh | Sau điều chỉnh | Công việc cụ thể |
| --- | --- | --- | --- | --- | --- |
| Tùng | 32 | 100% | 0 | 32 | Duyệt ca thử và kiểm tra bằng chứng |
| Toàn | 40 | 125% | −8 | 32 | Xử lý ghép mã và giao diện kết nối |
| Hùng | 24 | 75% | +8 | 32 | Nhận chuẩn bị dữ liệu và ca tích hợp hạn mức |

## 3. Giá trị điều chuyển

Tổng 96 giờ trực tiếp giữ nguyên. Đơn giá theo giờ của Toàn và Hùng lần lượt là 112.500 và 100.000 đồng. Giá trị phân bổ thay đổi 8 × (100.000 − 112.500) = −100.000 đồng. Do ba thành viên vẫn đủ 25 ngày công, tổng nhân công dự toán vẫn là 67,50 triệu đồng. Không tự trừ chênh lệch này khỏi BAC.

## 4. Đào tạo và giải quyết bất đồng

Chỉ Toàn đạt từ 3/5 khi xử lý liên kết. Ngày 16, Toàn hướng dẫn Hùng tái hiện LK01 và LK02 bằng hồ sơ giả. Hùng tự chạy lại, Tùng xác nhận nếu phân biệt đúng ba tình huống mã hợp lệ, quá hạn và đã dùng.

Nếu Toàn muốn giữ buổi trình diễn, Tùng đối chiếu nhật ký với yêu cầu Y02. Có thể giữ buổi báo cáo tiến độ và hoãn thao tác ghép máy. Ghi quyết định, người sửa và giờ cập nhật.
