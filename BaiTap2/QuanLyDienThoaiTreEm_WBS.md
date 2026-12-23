# Đường cơ sở phạm vi

**Quản lý điện thoại trẻ em** · Bài 2 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## 1. Mô tả công việc (SOW)

Bàn giao bản thử trên thiết bị mô phỏng, giúp phụ huynh ghép đúng thiết bị, đặt giới hạn và xem số phút theo ngày. Người dùng đóng vai trẻ thấy thời gian còn lại. Bao gồm bản cài, hướng dẫn, ma trận truy vết, kết quả thử và biên bản. Loại trừ theo dõi vị trí, nội dung liên lạc, triển khai thương mại và iOS.

| Mã | Yêu cầu | Điều kiện chấp nhận |
| --- | --- | --- |
| Y01 | Đăng nhập và phân quyền | Phụ huynh chỉ thấy máy đã liên kết của mình |
| Y02 | Ghép máy một lần | Chỉ mã chưa dùng, tuổi dưới 300 giây được chấp nhận |
| Y03 | Hạn mức 60 phút | Không còn phút khi tổng dùng đạt 60 |
| Y04 | Báo cáo ngày | Cộng thời lượng cùng máy trong cùng ngày |
| Y05 | Thu hồi liên kết | Máy đã gỡ không còn xuất hiện trong phiên mới |

## 2. Phê duyệt rút gọn

Tùng phụ trách phạm vi và kiểm thử. Toàn và Hùng chịu trách nhiệm từng chức năng. Mốc ngày 25, BAC 71,50 triệu đồng. Giảng viên đóng vai người duyệt. Khi có thay đổi, ghi lý do, mã yêu cầu bị tác động, ngày công, chi phí và người phê duyệt trước khi thay đổi bản gốc.

## 3. WBS bốn cấp

```mermaid
flowchart LR
 P["1. Quản lý điện thoại trẻ em"] --- M1["1.1 Khởi tạo"]
 M1 --- N1["1.1.1 Phạm vi và đặc tả"]
 N1 --- A["A. Khảo sát"]
 N1 --- B["B. Yêu cầu"]
 P --- M2["1.2 Xây dựng"]
 M2 --- N2["1.2.1 Thiết kế và liên kết"]
 N2 --- C["C. Thiết kế"]
 N2 --- D["D. Tài khoản và liên kết"]
 P --- M3["1.3 Hoàn thiện chức năng"]
 M3 --- N3["1.3.1 Quy tắc và tích hợp"]
 N3 --- E["E. Giới hạn và báo cáo"]
 N3 --- F["F. Tích hợp"]
 P --- M4["1.4 Chuyển giao"]
 M4 --- N4["1.4.1 Chất lượng và bàn giao"]
 N4 --- G["G. Kiểm thử và sửa lỗi"]
 N4 --- H["H. Tài liệu và bàn giao"]
```

| Mã WBS | Cấp | Sản phẩm hoặc gói công việc | Mã lịch |
| --- | --- | --- | --- |
| 1 | 1 | Quản lý điện thoại trẻ em | – |
| 1.1 | 2 | Khởi tạo | – |
| 1.1.1 | 3 | Phạm vi và đặc tả | – |
| 1.1.1.1 | 4 | Khảo sát và xác định nhu cầu | A |
| 1.1.1.2 | 4 | Phân tích yêu cầu | B |
| 1.2 | 2 | Xây dựng | – |
| 1.2.1 | 3 | Thiết kế và liên kết | – |
| 1.2.1.1 | 4 | Thiết kế giao diện và dữ liệu | C |
| 1.2.1.2 | 4 | Tài khoản và liên kết thiết bị | D |
| 1.3 | 2 | Hoàn thiện chức năng | – |
| 1.3.1 | 3 | Quy tắc và tích hợp | – |
| 1.3.1.1 | 4 | Giới hạn và báo cáo | E |
| 1.3.1.2 | 4 | Tích hợp chức năng | F |
| 1.4 | 2 | Chuyển giao | – |
| 1.4.1 | 3 | Chất lượng và bàn giao | – |
| 1.4.1.1 | 4 | Kiểm thử và sửa lỗi | G |
| 1.4.1.2 | 4 | Tài liệu và bàn giao | H |

## 4. Từ điển gói công việc

| Mã | Phụ trách | Phạm vi gói | Cách nghiệm thu | Ngày công | Số ngày | Trước |
| --- | --- | --- | --- | --- | --- | --- |
| A | Tùng | Tổng hợp hai kịch bản gia đình | Biên bản có mục tiêu và giới hạn dữ liệu | 9 | 3 | – |
| B | Tùng | Xác định năm yêu cầu Y01–Y05 | Mỗi yêu cầu có tiêu chí đạt và mã ca thử | 9 | 3 | A |
| C | Tùng | Vẽ luồng ghép máy, quyền xem và mô hình dữ liệu | Nhóm duyệt mẫu màn hình và sơ đồ | 12 | 4 | B |
| D | Toàn | Tạo tài khoản, cấp và thu hồi mã ghép | Mã hợp lệ dùng một lần, mã hết hạn bị từ chối | 13 | 6 | C |
| E | Hùng | Tính phút còn lại và tổng phút theo ngày | Đúng tại phút 59, 60, 61 và đầu ngày mới | 5 | 5 | C |
| F | Toàn | Gắn hạn mức với đúng thiết bị đã liên kết | Thử hai hồ sơ, không lẫn dữ liệu | 12 | 4 | D, E |
| G | Tùng | Chạy lại các ca chính và ca hồi quy | Không còn lỗi chặn, đủ bằng chứng và người xác nhận | 9 | 3 | F |
| H | Tùng | Bàn giao bản thử và hướng dẫn có phiên bản | Biên bản duyệt, thu hồi quyền và xóa dữ liệu thử | 6 | 2 | G |

## 5. Đối chiếu 100%

Chỉ cộng tám gói lá. Tổng 9 + 9 + 12 + 13 + 5 + 12 + 9 + 6 = 75 ngày công. D và E chạy song song nên thời lượng dự án 25 ngày. Bốn cấp là dự án, nhóm sản phẩm, sản phẩm trung gian và gói công việc. Cấu trúc WBS phân loại đầu ra, còn quan hệ trước sau nằm ở cột Predecessors.

Trong CSV, giữ WBSCode và ParentCode ở dạng văn bản. Mỗi gói có ScheduleID riêng. Mã cha phải tồn tại. Khi thêm gói, kiểm tra cả lịch, chi phí, người chịu trách nhiệm và mã yêu cầu.
