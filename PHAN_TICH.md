# phân tích và thiết kế công cụ đo số phép so sánh
## 1 input / output
| hàm | đầu vào (kiểu dữ liệu) | trả về khi hợp lệ | trả về trong các bẫy |
| `make_data` | `kind` (`str`) `n` (`int`) `seed` (`int`) | `list` gồm `n` số nguyên khác nhau theo loại | bẫy 1 luôn ra cùng `list` khi cùng tham số bẫy 3 báo `ValueError` với `Loại dữ liệu không hợp lệ: <loại>` bẫy 5 `n < 2` thì không đổi chỗ |
| `count` | `algorithm` (`str`) `data` (`list`) | `int` là số phép so sánh hai phần tử | bẫy 2 không sửa `data` gốc bẫy 3 báo `ValueError` với `Thuật toán không hợp lệ: <tên>` bẫy 5 `list` rỗng hoặc 1 phần tử trả về `0` |
| `growth` | `algorithm` (`str`) `kind` (`str`) `n` (`int`) | `str` dạng `c1 -> c2 (×ti_le)` | bẫy 3 báo `ValueError` nếu tên sai khi `n >= 2` bẫy 5 `n < 2` trả về `Không đủ dữ liệu` để tránh chia cho 0 |
| `recommend` | `n` (`int`) | `list` gồm 4 `str` theo thứ tự 4 loại dữ liệu | bẫy 4 nếu 2 thuật toán bằng nhau thì nối bằng `hoặc` nếu cả 3 bằng nhau thì ghi `như nhau` |
## 2 quy trình đo từng bước và hàm tương ứng
- b1 chọn phép toán đếm chọn phép so sánh hai phần tử trong hàm `count` với bộ đếm đặt ngay trên dòng điều kiện
- b2 tạo dữ liệu thử đủ bốn loại dùng `make_data` để sinh `xáo trộn` `gần xếp xong` `đã xếp` và `xếp ngược`
- b3 chạy đo trên bản sao dùng `count` xếp một bản chép của dữ liệu để đếm công bằng mà không làm hỏng dữ liệu gốc
- b4 tổng hợp kết quả theo từng loại dùng `recommend` chạy đủ ba thuật toán trên bốn loại và chọn thuật toán ít phép nhất
- b5 kiểm tra tốc độ tăng khi gấp đôi kích thước dùng `growth` so sánh số phép giữa `n` và `2n`
- b6 rút ra kết luận dựa vào bảng của `recommend` và tỉ lệ của `growth` để chọn thuật toán cho từng màn hình
## 3 hạt giống riêng và bản chép
- `make_data` phải dùng `random.Random(seed)` riêng thay vì gọi trực tiếp `random.sample` để tách biệt bộ sinh số ngẫu nhiên khỏi trạng thái toàn cục nhờ vậy gọi hàm nhiều lần với cùng `(kind n seed)` luôn tạo ra đúng một `list` giống nhau giúp kết quả lặp lại được
- `count` phải xếp trên bản chép `data[:]` để không làm thay đổi thứ tự `list` gốc của người dùng và giúp các lần gọi `count` liên tiếp trên cùng một biến `data` đều đo trên cùng dữ liệu ban đầu
## 4 chạy tay count trên [13 10 14]
- `selection` lần lặp `i = 0` so sánh `10 < 13` đúng cập nhật vị trí nhỏ nhất rồi so sánh `14 < 10` sai đổi chỗ được `[10 13 14]` tốn 2 phép lần lặp `i = 1` so sánh `14 < 13` sai tốn 1 phép tổng cộng 3 phép so sánh
- `bubble` lượt `i = 0` so sánh `13 > 10` đúng đổi chỗ thành `[10 13 14]` và bật cờ đổi chỗ rồi so sánh `13 > 14` sai tốn 2 phép lượt `i = 1` so sánh `10 > 13` sai cờ không bật nên dừng sớm tốn 1 phép tổng cộng 3 phép so sánh
- `insertion` lần `i = 1` với `key = 10` so sánh `13 > 10` đúng dịch `13` sang phải và chèn `10` được `[10 13 14]` tốn 1 phép lần `i = 2` với `key = 14` so sánh `13 > 14` sai nên dừng vòng lặp tốn 1 phép tổng cộng 2 phép so sánh
## 5 kết luận gửi nhóm
- với dữ liệu `xáo trộn` và `gần xếp xong` nhóm nên dùng `insertion` vì tốn ít phép so sánh nhất (`2388` và `104` phép)
- với dữ liệu `đã xếp` nhóm có thể chọn `bubble` hoặc `insertion` vì cả hai chỉ tốn `99` phép trong khi `selection` vẫn tốn `4950` phép
- với dữ liệu `xếp ngược` cả ba thuật toán đều tốn `4950` phép như nhau
- dấu hiệu `o(n)` thấy rõ ở `insertion` trên dữ liệu `gần xếp xong` khi gấp đôi `n` số phép tăng từ `104` lên `204` tỉ lệ khoảng 2 lần (`×1.96`)
- dấu hiệu `o(n²)` thấy rõ ở `selection` trên dữ liệu `đã xếp` khi gấp đôi `n` số phép tăng từ `4950` lên `19900` tỉ lệ khoảng 4 lần (`×4.02`)
## 6 bộ dữ liệu thử
| đầu vào | kết quả mong đợi | kết quả chạy thật |
| `make_data("xáo trộn" 5)` gọi 2 lần | hai `list` giống nhau `[988 213 11 533 753]` | `True [988 213 11 533 753]` |
| `d = [3 1 2]` rồi gọi `count("insertion" d)` | trả về `3` và `d` vẫn là `[3 1 2]` | `3 [3 1 2]` |
| `count("heap" data)` | báo `ValueError` `Thuật toán không hợp lệ: heap` | `Thuật toán không hợp lệ: heap` |
| `make_data("ngẫu nhiên" 5)` | báo `ValueError` `Loại dữ liệu không hợp lệ: ngẫu nhiên` | `Loại dữ liệu không hợp lệ: ngẫu nhiên` |
| `recommend(100)` dòng 3 và dòng 4 | dòng 3 `Bubble hoặc Insertion` dòng 4 `như nhau` | `đã xếp: 4950 / 99 / 99 -> Bubble hoặc Insertion` và `xếp ngược: 4950 / 4950 / 4950 -> như nhau` |
| `count("selection" [])` và `growth("bubble" "xáo trộn" 1)` | trả về `0` và `Không đủ dữ liệu` | `0` và `Không đủ dữ liệu` |
## 7 độ phức tạp
- `count` với `selection` tốt nhất `O(n²)` và xấu nhất `O(n²)` vì luôn duyệt hết hai vòng lặp lồng nhau
- `count` với `bubble` tốt nhất `O(n)` khi dữ liệu đã xếp và dừng sớm ở lượt đầu xấu nhất `O(n²)` khi dữ liệu xếp ngược
- `count` với `insertion` tốt nhất `O(n)` khi dữ liệu đã xếp xấu nhất `O(n²)` khi dữ liệu xếp ngược
- `recommend(n)` có độ phức tạp `O(n²)` vì gọi `make_data` và chạy `count` cho ba thuật toán trên bốn loại dữ liệu kích thước `n`
