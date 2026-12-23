# Kiểm thử bản B15

**Quản lý điện thoại trẻ em** · Bài 5 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## Điều kiện và kết quả mong đợi

Dùng hai hồ sơ giả P1, P2 cùng hai máy mô phỏng. Đặt lại liên kết và bộ đếm trước mỗi ca độc lập. Mã dùng một lần có hiệu lực khi tuổi mã nhỏ hơn 300 giây. Hạn mức là 60 phút mỗi ngày. Phút còn lại = max(0, 60 − số phút đã dùng). Ngày mới tính theo giờ địa phương.

Khi dùng 25 + 35 phút, số phút còn lại bằng 0. Với mã chưa dùng ở giây 299, máy được ghép. Tại giây 300, máy phải từ chối. Khi thử mã đã dùng, giữ nguyên liên kết đầu tiên.

## Nhật ký mô phỏng

| Ca | Yêu cầu | Điều kiện và thao tác | Kỳ vọng | Quan sát giả định | Kết luận |
| --- | --- | --- | --- | --- | --- |
| TC01 | Y01 | Đăng nhập P1, mở danh sách máy P1 và P2 | Chỉ thấy máy P1 | Chỉ thấy máy P1 | Đạt |
| TC02 | Y02 | Nhập mã mới ở giây 299 | Ghép đúng 1 máy | Ghép đúng 1 máy | Đạt |
| LK01 | Y02 | Nhập mã chưa dùng ở giây 301 | Từ chối, 0 liên kết mới | Tạo 1 liên kết | Chưa đạt |
| LK02 | Y02 | Nhập lại mã đã ghép ở giây 90 trên máy thứ hai | Từ chối, 0 liên kết mới | Ghép thêm máy | Chưa đạt |
| TC03 | Y03 | Dùng 25 phút rồi thêm 35 phút, mở lại | Còn 0 phút và chặn phiên mới | Còn 0 phút và chặn | Đạt |
| TC04 | Y04 | Xem báo cáo sau hai phiên 12 và 18 phút | 30 phút cùng ngày | 30 phút | Đạt |
| TC05 | Y05 | Gỡ máy P1 và mở lại danh sách | Máy đã gỡ biến mất | Chờ bản sửa | Chưa chạy |

## Hai phiếu lỗi chặn

| Mã | Cách tái hiện trên B15 | Sai lệch và tác động | Chủ trì và cách đóng |
| --- | --- | --- | --- |
| LK01 | Cấp mã, đợi 301 giây, nhập trên máy chưa ghép | Ghép được thay vì từ chối. Mã cũ có thể liên kết sai thiết bị | Toàn sửa. Tùng đối chiếu giây 299, 300, 301 |
| LK02 | Dùng mã đúng một lần rồi nhập lại trên máy thứ hai lúc 90 giây | Tạo thêm một liên kết. Hai máy cùng dùng mã | Toàn sửa. Tùng kiểm tra số liên kết giữ nguyên và mã mới vẫn hoạt động |

## Truy vết và kết luận

Mở 1.2_TestDesign/RTM.csv. Có sáu ca đã chạy, bốn đạt và hai chưa đạt, tỷ lệ 4/6 = 66,67%. TC05 đang chờ nên chưa đưa vào mẫu số. Bổ sung ít nhất hai ca biên, ví dụ đúng 300 giây và chuyển ngày từ 23 giờ 59 sang 0 giờ. Không cho dùng thử khi hai lỗi chặn còn mở.

Với bài nhóm, ghi bản, giờ, người thử và thiết bị. Mỗi ca chưa đạt phải có mã lỗi và ảnh đã che thông tin. Ví dụ tên tệp MinhChung/LK01_01.png. Không tạo ảnh giả nếu chưa chạy được. Ghi rõ bị chặn và lý do. Không đưa thông tin thật của trẻ lên kho.
