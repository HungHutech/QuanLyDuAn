# Kế hoạch truyền thông và xử lý bất đồng

**Quản lý điện thoại trẻ em** · Bài 7 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## 1. Chọn người nhận

Tại ngày 15, D mới đạt 40% so với 80% dự kiến. Có hai lỗi LK01 và LK02. Nhật ký bản dựng không gửi cảnh báo. Người thử nhận ba bản hướng dẫn khác nhau. Để xác định ai cần ra quyết định, dùng quyền duyệt và mức quan tâm.

| Quyền lực | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| Cao | Phòng máy xác nhận thiết bị | Giảng viên duyệt thay đổi, Tùng điều phối |
| Thấp | Bên cho mượn máy nhận lịch | Toàn, Hùng, phụ huynh thử và người đóng vai trẻ nhận hướng dẫn phù hợp |

## 2. Ma trận truyền thông

| Mã | Việc | Gửi | Nhận | Khi nào | Kênh | Định dạng | Kho | Báo tiếp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| COM-01 | Đồng bộ việc và vướng mắc | Tùng | Toàn, Hùng | 9 giờ mỗi ngày làm việc | Họp 15 phút (Interactive) | Đã làm, sẽ làm, việc bị chặn | Bảng việc nhóm | Vướng quá 4 giờ, người làm báo Tùng. Sau 1 ngày chưa gỡ, Tùng báo giảng viên. |
| COM-02 | Tình trạng, tiến độ, chi phí | Tùng | Giảng viên, Toàn, Hùng | Trước 16 giờ thứ Sáu | Email (Push) và họp (Interactive) | Báo cáo RAG một trang | Drive / Báo cáo | Mức Đỏ hoặc mốc F bị đe dọa, Tùng trình giảng viên trong 24 giờ. |
| COM-03 | Lập kế hoạch tuần | Tùng | Toàn, Hùng | 8 giờ thứ Hai | Họp nhóm (Interactive) | Danh sách việc, hạn, tiêu chí đạt | Bảng việc nhóm | Sau 2 giờ chưa rõ phạm vi, Tùng xin giảng viên quyết định trong ngày. |
| COM-04 | Trình diễn và lấy ý kiến | Hùng | Tùng, Toàn, phụ huynh, người đóng vai trẻ | Cuối tuần nếu bản thử đủ điều kiện | Chạy thử (Interactive) | Biên bản và ý kiến người dùng | Drive / Chạy thử | Sai chức năng chính, Hùng báo Tùng trong 15 phút để dừng buổi thử. |
| COM-05 | Rút kinh nghiệm | Tùng | Toàn, Hùng | Cuối tuần sau rà soát | Họp nhóm (Interactive) | Việc giữ, bỏ, thử và người làm | Drive / Cải tiến | Vướng mắc lặp 2 tuần, Tùng gửi giảng viên trong 1 ngày làm việc. |
| COM-06 | Cảnh báo bản dựng lỗi | Toàn | Tùng, Hùng, Toàn | Ngay khi tạo bản thử thất bại | Tin tự động (Push) | Mã bản, giờ lỗi, liên kết nhật ký | Kho mã / CI | Sau 15 phút chưa ai nhận, Hùng gọi Toàn. Sau 2 giờ chưa khắc phục, báo Tùng. |
| COM-07 | Rà soát rủi ro và kết quả thử | Tùng | Toàn, Hùng | 15 giờ thứ Năm | Họp kỹ thuật (Interactive) | Lỗi mở, mức độ và ca cần chạy lại | Sổ rủi ro | Có lỗi chặn, Tùng mở COM-09 trong 15 phút và báo giảng viên. |
| COM-08 | Xin đổi mốc tích hợp | Tùng | Giảng viên, Toàn, Hùng | Khi D có thể làm trễ F | Email (Push) và họp (Interactive) | Phiếu thay đổi và Gantt mới dự kiến | Sổ thay đổi | Trong 24 giờ, Tùng trình giảng viên. Chưa được duyệt thì giữ lịch gốc để đối chiếu. |
| COM-09 | Xử lý lỗi chặn liên kết | Tùng | Toàn, Hùng, giảng viên | Trong 15 phút từ lúc phát hiện | Gọi nhóm (Interactive), tin báo (Push) | Phiếu lỗi, ảnh đã che và hạn thử lại | Sổ lỗi / P1 | Sau 2 giờ chưa có hướng xử lý, Tùng xin giảng viên hoãn buổi thử. |
| COM-10 | Điều phối máy thử | Hùng | Phòng máy, bên cho mượn, Tùng | Trước khi mượn 5 ngày và khi nhận | Email (Push), kiểm tra (Interactive) | Mã máy, phiên bản và tình trạng | Drive / Thiết bị | Trễ 24 giờ, Hùng báo Tùng xin máy thay thế và xác nhận với phòng máy. |
| COM-11 | Phát hành hướng dẫn dùng thử | Hùng | Phụ huynh, người đóng vai trẻ, Tùng | Trước buổi thử 3 ngày và mỗi lần đổi bản | Gửi liên kết (Push), kho chung (Pull) | Hướng dẫn, mã bản và ca thử | Drive / UAT | Phát hiện hai bản khác nhau, Hùng báo Tùng trong 15 phút. Tùng chốt bản trong 2 giờ. |
| COM-12 | Nghiệm thu và bàn giao | Tùng | Giảng viên, cả nhóm, phòng máy | Trước bàn giao 24 giờ và khi ký | Email (Push), họp duyệt (Interactive) | Biên bản, bản cài, danh mục hồ sơ | Drive / Bàn giao | Còn lỗi chặn, Tùng báo giảng viên trong 15 phút để dừng bàn giao và hẹn duyệt lại. |

COM-06 gửi cảnh báo tự động thay vì chờ mọi người tự xem nhật ký. COM-11 dùng một liên kết có phiên bản và yêu cầu xác nhận. Mỗi sự cố có người nhận và hạn xử lý ở cột cuối.

## 3. Số kênh

K = n(n − 1)/2. Ba thành viên tạo 3 cặp. Với 5, 10, 12, 20 người lần lượt có 10, 45, 66, 190 cặp. Dùng một phiếu cho mỗi lỗi và chọn Tùng tổng hợp báo cáo để hạn chế trao đổi trùng.

## 4. Quyết định về bản thử

Toàn muốn trình diễn liên kết vào ngày 16. Tùng và Hùng đối chiếu hai lỗi với Y02. Tùng dừng phần ghép máy và đề nghị giảng viên duyệt lịch mới. So sánh hợp tác, thỏa hiệp, xoa dịu, quyết định theo thẩm quyền và tạm hoãn trong biểu mẫu 4. Trang 6 có tin nhắn, email và biên bản đã điền.

## 5. Báo cáo trạng thái

Mức Đỏ tại ngày 15 do D nằm trên đường tới hạn, hai lỗi còn mở, CPI ≈ 0,7822 và SPI ≈ 0,8775. Báo cáo tại trang 7 ghi rõ công việc đã xong, dự báo và yêu cầu duyệt. Trang 8 có mười quy tắc. Dùng bản NhomXX để làm bài.
