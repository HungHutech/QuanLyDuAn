# Tờ trình khởi tạo dự án

**Quản lý điện thoại trẻ em** · Bài 1 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## 1. Đề nghị phê duyệt

| Khoản mục | Quyết định đề xuất |
| --- | --- |
| Vấn đề | Phụ huynh khó biết thiết bị nào đang dùng hạn mức và đã dùng bao lâu. Trẻ cần nhìn thấy thời gian còn lại. |
| Mục tiêu | Bàn giao bản thử Android cho hai hồ sơ giả, quản lý 60 phút mỗi ngày và xem báo cáo theo thiết bị trước khi kết thúc ngày 25. |
| Trong phạm vi | Đăng nhập, ghép một lần, giới hạn, báo cáo, thu hồi liên kết, hướng dẫn và bằng chứng thử. |
| Ngoài phạm vi | Đọc nội dung tin nhắn, theo dõi vị trí, phát hành thương mại, quản lý thiết bị thật của trẻ và phiên bản iOS. |
| Nhân sự | Nguyễn Thanh Tùng điều phối, phân tích và kiểm thử. Bùi Mạnh Toàn phụ trách liên kết, tích hợp. Nguyễn Mạnh Hùng làm hạn mức và báo cáo. |
| Mốc kế hoạch | Chốt yêu cầu ngày 6, thiết kế ngày 10, tích hợp ngày 20, kiểm thử ngày 23, bàn giao ngày 25. |
| Ngân sách | 75 ngày công quy đổi 67,50 triệu đồng, chi khác 4,00 triệu. BAC 71,50 triệu. Dự phòng quản lý 1,00 triệu nằm ngoài BAC. |
| Thẩm quyền | Tùng đề xuất thay đổi và dừng bản thử có lỗi chặn. Giảng viên đóng vai người duyệt phạm vi, lịch và ngân sách. Chưa có chữ ký thật. |

**Giả định cần xác nhận.** Trước ngày 3, Hùng xác nhận có hai hồ sơ thử độc lập và thiết bị mô phỏng. Ngày 6, Tùng chốt quy ước phút theo ngày địa phương. Nếu không đáp ứng, ghi rủi ro và hẹn ngày xem xét mới. Trạng thái tờ trình là chờ duyệt.

## 2. Đánh đổi khi lịch gấp

| Ràng buộc | Mục tiêu | Cách xử lý |
| --- | --- | --- |
| Phạm vi | Giữ bốn chức năng chính | Lùi phần trang trí nếu thiếu giờ |
| Thời gian | Mốc giao ngày 25 | Đánh giá lại đường tới hạn trước khi đổi |
| Chi phí | BAC 71,50 triệu | Xin duyệt mọi khoản vượt cơ sở |
| Chất lượng | Không chấp nhận liên kết sai | Dừng buổi thử nếu mã đã dùng vẫn ghép được |
| Nguồn lực | Ba người, 5 ngày mỗi tuần | Hùng hỗ trợ D sau khi E hoàn tất |

## 3. Chọn cách làm

Làm tuần tự giúp khóa được phạm vi và các mốc. Làm lặp giúp phát hiện sớm việc nhập mã gây nhầm lẫn. Nhóm chọn phương án kết hợp. Tùng chốt yêu cầu trước thiết kế. Toàn và Hùng trình diễn từng phần với dữ liệu giả vào mỗi thứ Sáu. Chỉ ghép hai nhánh khi đạt điều kiện tích hợp.

| Công cụ | Cách nhóm sử dụng | Người quản lý |
| --- | --- | --- |
| GitHub Issues | Mỗi yêu cầu và lỗi có mã, người nhận, hạn và bằng chứng | Tùng |
| Git | Một nhánh cho mỗi thay đổi, người khác đọc trước khi gộp | Toàn |
| Bảng tính | Cập nhật công, chi phí và mốc thực tế mỗi tuần | Hùng |
| Thư mục có phân quyền | Lưu bản hướng dẫn có số phiên bản và ảnh đã che | Tùng |

## 4. Đo thành công

| Chỉ số | Ngưỡng | Cách kiểm tra |
| --- | --- | --- |
| Tiến độ | Hoàn tất trước hoặc vào ngày 25 | Đối chiếu ngày ký và Gantt |
| Chi phí | Không vượt BAC đã duyệt | Đối chiếu chi phí cuối kỳ với dự toán |
| Chất lượng | 0 lỗi chặn và đủ các ca bắt buộc đạt | Tùng kiểm tra nhật ký, ảnh và ca hồi quy |
| Sử dụng | Ít nhất 4/5 lượt mô phỏng tự đặt được hạn mức | Quan sát theo cùng một kịch bản |
| Dữ liệu | 0 thông tin thật của trẻ trong hồ sơ | Kiểm tra tệp trước khi nộp |

## 5. Phòng ngừa tám nguy cơ

| Nhóm | Dấu hiệu | Biện pháp và chủ trì |
| --- | --- | --- |
| Phạm vi | Xin thêm định vị | Tùng lập yêu cầu thay đổi |
| Con người | Chỉ Toàn hiểu ghép máy | Hùng thực hành trên bộ dữ liệu giả |
| Quy trình | Đổi tiêu chí giữa đợt | Tùng ghi phiên bản và lý do |
| Công nghệ | Thiếu thiết bị tương thích | Hùng đặt máy thử dự phòng |
| Tiến độ | D chậm nên F phải chờ | Toàn cập nhật phần còn lại mỗi ngày |
| Chi phí | Phát sinh phí thuê máy | Tùng kiểm tra báo giá trước khi đặt |
| Dữ liệu | Ảnh chụp chứa mã ghép | Hùng che thông tin và kiểm tra lại |
| Kiểm thử | Thiếu ca mã cũ | Tùng yêu cầu chạy lại sau mỗi bản sửa |

**Câu hỏi cho nhóm.** Nếu đề nghị bổ sung định vị xuất hiện vào ngày 15, ai có thể duyệt và mục tiêu nào có thể bị ảnh hưởng?
