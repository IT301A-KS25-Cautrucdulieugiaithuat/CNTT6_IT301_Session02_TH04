# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn cách xem (chuỗi: 1 hoặc 2) | In từng dòng theo mẫu <STT>. <Mã> \| <Họ tên> \| <Doanh số> triệu (cách 1 giữ thứ tự gốc; cách 2 xếp giảm dần, bằng nhau giữ thứ tự gốc) | Bảng rỗng: Chưa có nhân viên nào. |
| 2 (2 thao tác) | Thao tác (chuỗi: 1 hoặc 2), mã NV (chuỗi), nếu 1 nhập thêm doanh số (chuỗi biểu diễn số nguyên dương) | Thao tác 1: Đã cập nhật: <Mã> \| <Họ tên> \| <Doanh số mới> triệu<br>Thao tác 2: Đã xóa <Mã> - <Họ tên>. Còn <số lượng> nhân viên. | Mã không có: Lỗi: Không có nhân viên <MÃ><br>Số không nguyên dương: Lỗi: Doanh số phải là số nguyên dương (bảng giữ nguyên) |
| 3 | Không nhập thêm | Cao nhất: <Mã> \| <Họ tên> \| <Doanh số> triệu<br>Thấp nhất: <Mã> \| <Họ tên> \| <Doanh số> triệu (bằng nhau lấy người đứng trước) | Bảng rỗng: Chưa có nhân viên nào. |
| 4 (2 thống kê) | Loại thống kê (chuỗi: 1 hoặc 2), nếu 1 nhập ngưỡng KPI (chuỗi biểu diễn số nguyên dương) | Thống kê 1: Đạt KPI <ngưỡng> triệu: <số đạt>/<tổng> nhân viên.<br>Thống kê 2: Doanh số trung bình: <TB 1 chữ số thập phân dùng dấu phẩy> triệu. | Ngưỡng sai: Lỗi: Ngưỡng KPI phải là số nguyên dương<br>Bảng rỗng: Chưa có nhân viên nào. |
| Menu chính, menu phụ | Chuỗi lựa chọn menu (chuỗi) | Điều hướng sang chức năng tương ứng; chọn 5 in Đã chốt bảng doanh số. Tạm biệt! và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.<br>Menu phụ sai: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. Khởi tạo danh sách staff bằng hàm make_staff().
2. Lặp vô hạn while True:
   - Gọi hàm show_menu() và nhận chuỗi lựa chọn choice đã loại bỏ khoảng trắng thừa.
   - Xét giá trị của choice để điều hướng:
     - 1: Gọi view_menu(staff). Nếu danh sách rỗng thì in Chưa có nhân viên nào. và quay lại menu chính; ngược lại hỏi cách xem 1 (thứ tự gốc) hoặc 2 (xếp hạng giảm dần).
     - 2: Gọi update_menu(staff) để cộng doanh số đơn mới hoặc xóa nhân viên nghỉ việc, bắt lỗi ValueError để in Lỗi: <thông báo> mà không làm đổi bảng.
     - 3: Gọi best_and_worst(staff); nếu trả về (None, None) thì in Chưa có nhân viên nào., ngược lại in dòng Cao nhất và Thấp nhất.
     - 4: Gọi stats_menu(staff). Nếu danh sách rỗng thì in Chưa có nhân viên nào. và quay lại menu chính; ngược lại hỏi loại thống kê 1 (đếm đạt KPI) hoặc 2 (tính doanh số trung bình).
     - 5: In Đã chốt bảng doanh số. Tạm biệt! và thoát vòng lặp.
     - Trường hợp khác: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại.

## 3. Xếp hạng: sort() hay sorted()

- Lựa chọn: Sử dụng hàm sorted(staff, key=lambda s: s[2], reverse=True).
- Lý do:
  1. Bảo toàn dữ liệu gốc: Phương thức list.sort() sắp xếp tại chỗ làm thay đổi trực tiếp thứ tự nhân viên trong danh sách staff, vi phạm yêu cầu giữ nguyên thứ tự gốc của bảng doanh số. Hàm sorted() tạo ra một danh sách mới nên giữ nguyên được danh sách gốc.
  2. Tính ổn định: Thuật toán Timsort của Python trong hàm sorted() có tính ổn định, đảm bảo khi hai nhân viên có cùng doanh số thì người xuất hiện trước trong danh sách gốc vẫn đứng trước sau khi xếp hạng.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |

- Giải thích:
  - Một lượt duyệt: Gán biến cao nhất và thấp nhất bằng phần tử đầu tiên staff[0], sau đó duyệt một lần qua các phần tử còn lại từ vị trí 1 đến n - 1 (tốn n - 1 bước lặp, chỉ dùng thêm 2 biến tham chiếu nên bộ nhớ phụ là O(1)). Dùng phép so sánh chặt > và < giúp giữ lại người đứng trước nếu có doanh số bằng nhau.
  - Sắp xếp rồi lấy đầu, cuối: Tốn chi phí sắp xếp toàn bộ mảng O(n log n) dù chỉ cần tìm 2 giá trị biên, đồng thời cần tạo bản sao mảng O(n) khi dùng sorted() để không làm xáo trộn thứ tự bảng gốc.