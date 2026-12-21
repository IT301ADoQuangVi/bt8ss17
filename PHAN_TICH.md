# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay `count_out_of_order` trên list đã xếp

Dữ liệu: `[75, 99, 99, 129, 149]`.

| `k` | Cặp được so | Điều kiện cũ `prices[k] >= prices[k + 1]` | Kết quả |
|---:|---|---|---|
| 0 | (75, 99) | `75 >= 99` | Sai, không tăng đếm |
| 1 | (99, 99) | `99 >= 99` | Đúng, tăng đếm lên 1 (nhưng đây không phải cặp lệch) |
| 2 | (99, 129) | `99 >= 129` | Sai, không tăng đếm |
| 3 | (129, 149) | `129 >= 149` | Sai, không tăng đếm |
| 4 | truy cập `(149, prices[5])` | `prices[5]` không tồn tại | `IndexError` |

Lỗi truy cập ngoài phạm vi xuất hiện tại `k = 4`. List có 5 phần tử chỉ có 4 cặp kề nhau, nên chỉ được duyệt `k = 0, 1, 2, 3`.

## 2. Nếu chỉ sửa phạm vi vòng lặp

Nếu đổi thành `range(len(prices) - 1)` nhưng vẫn giữ điều kiện `>=`, list `[75, 99, 99, 129, 149]` bị đếm thành `bad = 1` và nhận gợi ý `Gần xếp xong: Insertion sort`. Nguyên nhân là dòng `if prices[k] >= prices[k + 1]`: cặp giá bằng nhau `(99, 99)` bị tính nhầm là sai thứ tự. Điều kiện đúng phải là `>`.

## 3. Lỗi với list một phần tử

Với `[120]`, sau khi sửa hàm đếm, `bad = 0` và `len(prices) - 1 = 0`. Trong `choose_algorithm` cũ, nhánh `bad == len(prices) - 1` đứng trước nhánh `bad == 0`, nên điều kiện đầu tiên đúng và hàm trả `Xếp ngược: đảo list`. Cách sửa không cần thêm trường hợp riêng: đưa nhánh `bad == 0` lên trước nhánh kiểm tra xếp ngược. Khi đó list rỗng và list một phần tử đều được nhận diện là đã xếp.

## 4. Có 3 lỗi

| Lỗi | Nguyên nhân | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| 1. Vượt chỉ số | `range(len(prices))` khiến lần cuối truy cập `prices[len(prices)]` | `[1]` gây `IndexError` tại `k = 0` |
| 2. Tính giá bằng nhau là lệch | Dùng `>=` thay vì `>` | `[1, 1]`, cặp bằng nhau bị đếm là 1 |
| 3. Nhánh xếp ngược bắt list một phần tử | Kiểm tra `bad == len(prices) - 1` trước `bad == 0` | `[1]`, vì cả hai vế đều bằng 0 |

## 5. List xếp ngược

Với list gồm `n` phần tử xếp giảm dần, cả `n - 1` cặp kề nhau đều lệch, nên `count_out_of_order` trả `n - 1`. Chỉ cần đảo list một lần để có thứ tự tăng dần. Bubble sort cần `(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2` phép so sánh trong trường hợp xếp ngược. Với `n = 1.000`, số phép so sánh là `1.000 × 999 / 2 = 499.500`.

## 6. Chi phí đo trước

`count_out_of_order` duyệt `n - 1` cặp và thực hiện đúng `n - 1` phép so sánh giá trị (với `n >= 1`; list rỗng không có phép so sánh). Chi phí là `O(n)`. Đo trước không phải lúc nào cũng đáng: với list gần xếp xong, Insertion sort có thể cũng chỉ cần cỡ `n` phép so sánh, nên bước đo thêm một lượt tuyến tính có thể làm tổng công việc tăng gần gấp đôi. Bộ chọn chỉ hữu ích khi kết quả giúp tránh một thuật toán tốn kém hơn, chẳng hạn đảo list giảm dần thay vì chạy Bubble sort.

## 7. Một cặp lệch nhưng Insertion sort vẫn tốn nhiều

Ví dụ `[2, 3, 4, 5, 6, 1]` có đúng một cặp kề nhau lệch: `(6, 1)`. Khi chạy Insertion sort, bốn lượt đầu mỗi lượt cần 1 phép so sánh khóa với phần tử đứng trước; lượt cuối đưa `1` qua năm phần tử và cần 5 phép so sánh. Tổng cộng `1 + 1 + 1 + 1 + 5 = 9` phép so sánh khóa với phần tử. Vì vậy số cặp kề nhau lệch ít không đảm bảo Insertion sort chỉ cần đúng `n` phép so sánh.

## 8. Sáu bộ dữ liệu thử

| Dữ liệu | `bad` mong đợi | Gợi ý mong đợi |
|---|---:|---|
| `[]` | 0 | `Đã xếp: không cần xếp` |
| `[120]` | 0 | `Đã xếp: không cần xếp` |
| `[20, 20]` | 0 | `Đã xếp: không cần xếp` |
| `[20, 10]` | 1 | `Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` | 0 | `Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` | 3 | `Xáo trộn: sorted()` |

Kết quả chạy thực tế sau khi sửa:

| Dữ liệu | `bad` thực tế | Gợi ý thực tế |
|---|---:|---|
| `[]` | 0 | `Đã xếp: không cần xếp` |
| `[120]` | 0 | `Đã xếp: không cần xếp` |
| `[20, 20]` | 0 | `Đã xếp: không cần xếp` |
| `[20, 10]` | 1 | `Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` | 0 | `Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` | 3 | `Xáo trộn: sorted()` |
