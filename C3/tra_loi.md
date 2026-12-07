# Lý do chọn các hàng trong bảng trường hợp `dueSoon`

- **A 09:00 07/12**: Kiểm tra giờ ban ngày có cả việc chưa xong hôm nay (`T2`), ngày mai (`T4`, `T6`) và việc đã xong hôm nay (`T5`), để bắt lỗi quên kiểm tra `!t.done`, chỉ lấy hôm nay, chỉ lấy ngày mai hoặc gộp nhầm việc quá hạn (`T1`).
- **B 06:30 07/12**: Kiểm tra lúc sáng sớm trước 07:00 (ứng với 23:30 ngày 06/12 theo giờ UTC) để làm lộ bản sai lấy ngày theo UTC, vốn vẫn trông đúng ở hàng A lúc 09:00.
- **C 09:00 31/12**: Kiểm tra ngày cuối tháng và cuối năm để bắt lỗi tính ngày mai bằng cách cộng `1` vào số ngày (ra `2026-12-32` thay vì `2027-01-01`) khiến bỏ sót `T7`.
- **D 09:00 05/12**: Kiểm tra trường hợp hôm nay không có việc nào nhưng ngày mai có cả việc chưa xong (`T1`) và việc đã xong (`T3`), xác nhận bộ lọc vẫn lấy đúng việc ngày mai và loại việc đã xong.
- **E 09:00 09/12**: Kiểm tra trường hợp không có việc nào hạn hôm nay hoặc ngày mai (kết quả rỗng `''`), đảm bảo hàm không trả về việc quá hạn hay việc không có hạn (`T8` có `due: null`).
