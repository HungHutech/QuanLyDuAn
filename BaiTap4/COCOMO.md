# Ước lượng công sức và lập ngân sách

**Quản lý điện thoại trẻ em** · Bài 4 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## Đối chiếu ba mô hình

Với giả định 1.500 dòng mã mới, KLOC = 1,5. Công sức E = a × KLOC^b (người-tháng). Thời gian T = c × E^d (tháng). Nhân sự bình quân = E/T.

| Mô hình | a | b | c | d | E | T | E/T |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Đơn giản | 2.4 | 1.05 | 2.5 | 0.38 | 3.674 | 4.099 | 0.896 |
| Trung gian | 3 | 1.12 | 2.5 | 0.35 | 4.724 | 4.305 | 1.097 |
| Phức tạp | 3.6 | 1.2 | 2.5 | 0.32 | 5.856 | 4.401 | 1.331 |

Nhóm quen nền tảng, phạm vi bản thử nhỏ nên dùng mô hình đơn giản làm phép kiểm tra. Với 20 ngày công mỗi tháng, so E × 20 với dự toán dưới đây. Chênh lệch cần giải thích bằng phân tích, kiểm thử và công bàn giao. Không cộng hai ước lượng.

## Lập dự toán từ từng gói

Tùng 1.000.000 đồng, Toàn 900.000 đồng, Hùng 800.000 đồng cho một ngày. Ba cột thành viên tính bằng ngày công. Chi phí tính bằng triệu đồng.

| Gói | Tùng | Toàn | Hùng | Chi khác | Tổng |
| --- | --- | --- | --- | --- | --- |
| A | 3 | 3 | 3 | 0 | 8.1 |
| B | 3 | 3 | 3 | 0 | 8.1 |
| C | 4 | 4 | 4 | 0.3 | 11.1 |
| D | 6 | 6 | 1 | 0.7 | 12.9 |
| E | 0 | 0 | 5 | 0.5 | 4.5 |
| F | 4 | 4 | 4 | 0.7 | 11.5 |
| G | 3 | 3 | 3 | 1.3 | 9.4 |
| H | 2 | 2 | 2 | 0.5 | 5.9 |
| Tổng | 25 | 25 | 25 | 4 | 71.5 |

D gồm 6 ngày công Tùng hỗ trợ, 6 ngày Toàn thực hiện và 1 ngày Hùng hỗ trợ vào ngày 16 sau khi xong E. Chi phí D = 6 × 1 + 6 × 0,9 + 1 × 0,8 + 0,7 = 12,9. Tổng nhân công 67,50, chi khác 4,00. BAC = 71,50 và dự phòng quản lý 1,00 nằm ngoài BAC.
