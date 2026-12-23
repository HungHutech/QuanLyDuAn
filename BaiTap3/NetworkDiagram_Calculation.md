# Tính đường tới hạn, PERT và nén lịch

**Quản lý điện thoại trẻ em** · Bài 3 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## 1. Tính thuận và nghịch

Dùng mốc 0. ES là bắt đầu sớm, EF là kết thúc sớm. ES lấy EF lớn nhất của các việc trước, EF = ES + thời lượng. Tính ngược từ mốc 25. LF lấy LS nhỏ nhất của các việc sau, LS = LF − thời lượng. Dự trữ = LS − ES. Ngày làm việc đầu tiên là ES + 1.

| Mã | Ngày | Trước | ES | EF | LS | LF | Dự trữ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 3 | – | 0 | 3 | 0 | 3 | 0 |
| B | 3 | A | 3 | 6 | 3 | 6 | 0 |
| C | 4 | B | 6 | 10 | 6 | 10 | 0 |
| D | 6 | C | 10 | 16 | 10 | 16 | 0 |
| E | 5 | C | 10 | 15 | 11 | 16 | 1 |
| F | 4 | D, E | 16 | 20 | 16 | 20 | 0 |
| G | 3 | F | 20 | 23 | 20 | 23 | 0 |
| H | 2 | G | 23 | 25 | 23 | 25 | 0 |

A–B–C–D–F–G–H dài 25 ngày. Nhánh qua E dài 24 ngày. Ví dụ tại F, ES = max(16, 15) = 16. Tại C, LF = min(10, 11) = 10. Không có chu trình vì các quan hệ đều đi từ mã trước sang mã sau.

## 2. Xác suất hoàn thành trong 26 ngày

Với mỗi thời lượng m trong bảng, giả sử lạc quan a = m − 1, bi quan b = m + 1. Thời gian kỳ vọng (a + 4m + b)/6 = m. Phương sai ((b − a)/6)² = 1/9. Với D, ba ước lượng là 5, 6, 7 ngày.

Giả sử các việc độc lập, đường tới hạn giữ nguyên. Tổng kỳ vọng 25 ngày, phương sai 7/9, độ lệch chuẩn 0,882 ngày. Z = (26 − 25)/0,882 ≈ 1,134. Xấp xỉ chuẩn cho xác suất 87,16%. Nhánh E gần tới hạn nên cần kiểm tra khả năng đổi đường khi biến động.

## 3. Giảm ba ngày

Mỗi việc được giảm tối đa một ngày. Phụ phí lần lượt A–H bằng 0,30 / 0,40 / 0,80 / 0,70 / 0,20 / 0,50 / 0,90 / 1,00 triệu đồng. E rẻ nhất nhưng đang có dự trữ. Giảm E riêng không rút ngắn dự án.

| Bước | Việc giảm | Qua D | Qua E | Chi tăng lũy kế (triệu đồng) |
| --- | --- | --- | --- | --- |
| 1 | A | 24 | 23 | 0,30 |
| 2 | B | 23 | 22 | 0,70 |
| 3 | F | 22 | 21 | 1,20 |

Phương án 22 ngày cần thêm 1,20 triệu đồng. Đây là tình huống so sánh. Chưa có phê duyệt nên các bài sau vẫn dùng lịch gốc 25 ngày.
