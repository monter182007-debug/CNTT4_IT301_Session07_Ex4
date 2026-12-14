# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

**Vị trí không phải `int` / ngoài `[1, n]`:**

Thông báo lỗi vị trí theo đề

| Chức năng | Dữ liệu nhập (kiểu)                                                                                        | Kết quả in ra khi hợp lệ                                                                                                                                                                     | Thông báo trong các bẫy                                                                                                                                                                             |
| --------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1         | Không có                                                                                                   | In ra: 1. Vị trí 1 ->2. Vị trí 2-> 3. Vị trí 3 ........                                                                                                                                      | Lộ trình rỗng: Thông báo lộ trình đang rỗng                                                                                                                                                         |
| 2         | Vị trí i trong [1,n+1] (int)<br />Tên hợp lệ (str)                                                         | In ra : Đã chèn vào vị trí i (dịch số điểm)                                                                                                                                                  | Vị trí không phải `int`hoặc ngoài [1,n+1]: Thông báo lỗi vị trí theo đề<br /><br />Tên trống:Thông báo lỗi tên theo đề                                                                              |
| 4         | Lựa chọn menu phụ (`1` hoặc `2`, `str` / `int`)<br />Nếu chọn `2`: điểm bắt đầu `k` trong `[1, n]` (`int`) | **Nhánh `1` (Đảo ngược):** Đảo tại chỗ và in số lần đổi chỗ<br /><br />**Nhánh `2` (Bắt đầu từ điểm thứ `k`):** Đưa điểm thứ `k` lên đầu, các điểm trước dời xuống cuối và in số lần đổi chỗ | **Menu phụ sai:** Thông báo lỗi menu phụ theo đề<br />**`k` không phải `int` / ngoài `[1, n]`:** Thông báo lỗi theo đề<br /><br />**Bẫy 3 & 4:** `k = 1` giữ nguyên, `k = n` đưa điểm cuối lên đầu; |
| 3         | Vị trí `i` trong `[1, n]` (`int`)                                                                          | In ra: Đã xóa <tên> (dịch <k></k> điểm)                                                                                                                                                      | **Lộ trình rỗng:** Thông báo lộ trình rỗng khi xóa<br />**Vị trí không phải `int` / ngoài `[1, n]`:** Thông báo lỗi vị trí theo đề                                                                  |
| 5         | Không có                                                                                                   | Thoát khỏi vòng lặp chương trình an toàn                                                                                                                                                     | **Menu chính sai** (nhập ngoài `1-5`, chữ, rỗng): Thông báo lỗi menu chính theo đề và in lại menu,                                                                                                  |

## 2. Luồng chương trình

- Khởi tạo lộ trình ban đầu bằng `make_route()`.
- Vào vòng lặp menu chính (chức năng `1` đến `5`).
- Với chức năng `1`: nếu rỗng thì báo lộ trình rỗng; nếu có dữ liệu thì in theo định dạng `1. ... -> 2. ...`.
- Với chức năng `2`: kiểm tra `i` (`int` trong `[1, n+1]`) và tên hợp lệ (`check_name`), sau đó dịch ngược từ cuối về vị trí chèn, gán tên mới và in số điểm đã dịch.
- Với chức năng `3`: kiểm tra lộ trình không rỗng và `i` (`int` trong `[1, n]`), lưu tên bị xóa, dịch thuận các phần tử phía sau lên trước và in tên cùng số điểm đã dịch.
- Với chức năng `4`: mở menu phụ (`1` đảo ngược, `2` bắt đầu từ điểm thứ `k`), thực hiện đảo tại chỗ (hoặc 3 lần đảo đoạn cho xoay vòng), đếm số lần đổi chỗ và in kết quả.
- Với chức năng `5`: thoát vòng lặp và kết thúc; mọi đầu vào sai ở menu hoặc tham số đều báo lỗi đúng chuẩn đề và quay lại vòng lặp an toàn.

## 3. Số điểm phải dịch

| Thao tác                 | Vị trí 1      | Giữa                 | Cuối                    | Big-O                                          |
| ------------------------ | ------------- | -------------------- | ----------------------- | ---------------------------------------------- |
| Chèn                     | Dịch n điểm   | Dịch khoảng n/2 điểm | Vị trí n+1: Dịch 0 điểm | Đầu/ giữa: O(n)<br />Cuối/Không gian phụ O(1)  |
| Xóa                      | Dịch n-1 điểm | Dịch khoảng n/2 điểm | vị trí n: Dịch 0 điểm   | Đầu/ giữa: O(n)                                |
| Cuối/Không gian phụ O(1) |

## 4. Xoay bằng ba lần đảo

- `rotate_route` = ["A", "B", "C", "D", "E"] , k =3

| Bước         | Lộ trình sau bước                                              |
| ------------ | -------------------------------------------------------------- |
| Đảo đoạn đầu | `["B", "A", "C", "D", "E"]` (đảo chỉ số `0..1`, 1 lần đổi chỗ) |
| Đảo đoạn sau | `["B", "A", "E", "D", "C"]` (đảo chỉ số `2..4`, 1 lần đổi chỗ) |
| Đảo cả list  | `["C", "D", "E", "A", "B"]` (đảo chỉ số `0..4`, 2 lần đổi chỗ) |

- Ba lần đảo hoạt động vì đảo đoạn đầu đưa các phần tử trước điểm `k` về đúng thứ tự ngược, đảo đoạn sau đưa các phần tử từ điểm `k` trở đi về đúng thứ tự ngược, rồi đảo toàn bộ list đổi hai nhóm sang thứ tự kết quả mong muốn.
- Với `n` phần tử, số lần đổi chỗ bằng:
  - `floor((k - 1) / 2)` cho đoạn đầu;
  - `floor((n - k + 1) / 2)` cho đoạn sau;
  - `floor(n / 2)` cho cả lộ trình.
- Tổng ba phần là `floor((k - 1) / 2) + floor((n - k + 1) / 2) + floor(n / 2)`.
- Thao tác xoay không tạo list mới, chỉ hoán đổi từng cặp phần tử bằng hai chỉ số nên bộ nhớ phụ là `O(1)`. Cách cắt lát hoặc ghép list mới thường tạo thêm một hoặc nhiều bản sao và có không gian phụ `O(n)`.
