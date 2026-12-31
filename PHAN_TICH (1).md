# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng   | Dữ liệu nhập (kiểu)              | Kết quả trong trường hợp thường         | Thông báo/bẫy                                         |
| ----------- | -------------------------------- | --------------------------------------- | ----------------------------------------------------- |
| Xem lịch    | Tiêu chí `"1"`, `"2"` hoặc `"3"` | In danh sách đã xếp, không đổi lịch gốc | `"0"`/`"4"`/rỗng: `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| Đặt vé      | Mã suất và số vé dạng chuỗi      | `Đã đặt vé suất <mã>, còn <n> ghế`      | Mã sai, suất hết vé, hoặc số vé ngoài khoảng          |
| Suất còn vé | Không nhập dữ liệu               | Danh sách ghế trống, xếp theo giờ tăng  | Suất 0 ghế không được hiển thị                        |
| Thoát       | Chọn `"4"`                       | In `Tạm biệt!` và kết thúc              | Chọn khác 1-4: thông báo menu sai                     |

## 2. Luồng chương trình

1. Tạo danh sách suất bằng `make_shows()`.
2. Xem chức năng: kiểm tra tiêu chí, gọi `sort_shows`, in kết quả bằng `show_rows`.
3. Đặt vé: gọi `book` để tìm mã, kiểm tra hết vé và số vé, rồi trừ ghế.
4. Suất còn vé: lọc `show[4] > 0`, gọi `sort_shows(..., "1")`.
5. Chọn 4 để thoát; mọi lỗi được bắt và in, không làm dừng chương trình.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- Tiêu chí 1: `(giờ, phòng)`.
- Tiêu chí 2: `(-ghế_trống, giờ, phòng)`.
- Tiêu chí 3: `(tên_phim, giờ)`.

Python so sánh tuple từ trái sang phải; phần tử đầu khác nhau quyết định thứ tự, chỉ khi bằng nhau mới so phần tử tiếp.

Chạy tiêu chí 2 trên dữ liệu mẫu:

| Suất | Khóa                 |
| ---- | -------------------- |
| S01  | `(-42, "19:30", 3)`  |
| S02  | `(-120, "09:15", 1)` |
| S03  | `(-42, "09:15", 2)`  |
| S04  | `(0, "21:50", 1)`    |
| S05  | `(-80, "14:00", 2)`  |
| S06  | `(-42, "19:30", 1)`  |

Kết quả: `S02, S05, S03, S06, S01, S04`.

## 4. Vì sao reverse=True sai

Khóa `(ghế trống, giờ, phòng)` với `reverse=True` đảo toàn bộ thứ tự. Nhóm 42 ghế sẽ được `S01 (19:30, P3)`, `S06 (19:30, P1)`, `S03 (09:15, P2)` thay vì mong muốn `S03, S06, S01`. Với bài này khóa giảm chỉ cần phần ghế trống là `-ghế_trống`, sau đó dùng so sánh tăng dần cho giờ và phòng.

## 5. Big-O, sorted và list.sort()

Mỗi tiêu chí dùng `sorted` một lần. Thời gian trung bình/tốt nhất là `O(n log n)` và bộ nhớ tạm là `O(n)`. `sorted(shows, key=...)` tạo list mới. `list.sort()` xếp tại chỗ và thường trả `None`, vì vậy không thể dùng kết quả hàm để nhận list vừa xếp.
