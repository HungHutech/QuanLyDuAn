# Sơ đồ mạng và Gantt

**Quản lý điện thoại trẻ em** · Bài 3 của học phần MAN104. Các số liệu và kết quả kiểm thử trong ví dụ đều là giả định học tập.

## Quan hệ kết thúc – bắt đầu

Mũi tên nối công việc trước với công việc chỉ được bắt đầu sau đó. Nét đậm là đường tới hạn. Số ghi trong nút là số ngày làm việc.

```mermaid
flowchart LR
 A["A. Khảo sát (3)"] ==> B["B. Yêu cầu (3)"]
 B ==> C["C. Thiết kế (4)"]
 C ==> D["D. Liên kết (6)"]
 C --> E["E. Hạn mức (5)"]
 D ==> F["F. Tích hợp (4)"]
 E --> F
 F ==> G["G. Kiểm thử (3)"]
 G ==> H["H. Bàn giao (2)"]
```

## Lịch theo tuần

| Việc | Chủ trì | Ngày | Tuần 1 | Tuần 2 | Tuần 3 | Tuần 4 | Tuần 5 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A Khảo sát và xác định nhu cầu | Tùng | 1–3 | ■■■·· | ····· | ····· | ····· | ····· |
| B Phân tích yêu cầu | Tùng | 4–6 | ···■■ | ■···· | ····· | ····· | ····· |
| C Thiết kế giao diện và dữ liệu | Tùng | 7–10 | ····· | ·■■■■ | ····· | ····· | ····· |
| D Tài khoản và liên kết thiết bị | Toàn | 11–16 | ····· | ····· | ■■■■■ | ■···· | ····· |
| E Giới hạn và báo cáo | Hùng | 11–15 | ····· | ····· | ■■■■■ | ····· | ····· |
| F Tích hợp chức năng | Toàn | 17–20 | ····· | ····· | ····· | ·■■■■ | ····· |
| G Kiểm thử và sửa lỗi | Tùng | 21–23 | ····· | ····· | ····· | ····· | ■■■·· |
| H Tài liệu và bàn giao | Tùng | 24–25 | ····· | ····· | ····· | ····· | ···■■ |

Mỗi ký tự ứng với một ngày. Ô đen là ngày thực hiện. Nếu E kéo dài hai ngày, E kết thúc ngày 17, F bắt đầu ngày 18 và H kết thúc ngày 26, giả sử không bù tiến độ.
