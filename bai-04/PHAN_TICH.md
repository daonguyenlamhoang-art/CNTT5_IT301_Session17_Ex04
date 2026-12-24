# Phân tích lỗi: hai nút sắp xếp chuyến

## 1. by_price hiện tại: khóa và kết quả

Trong mã hiện tại, `by_price` chỉ dùng khóa `t[2]` (giá tiền). Với 6 chuyến đầu vào theo thứ tự mở bán:

| Chuyến | Khóa (`t[2]`) | Vị trí trong kết quả |
|---|---|---|
| `FT105` (`13:00`, 290, 4.6) | 290 | 4 |
| `FT103` (`09:15`, 250, 4.6) | 250 | 1 |
| `FT102` (`07:00`, 310, 4.8) | 310 | 6 |
| `FT108` (`06:30`, 290, 4.9) | 290 | 5 |
| `FT101` (`05:30`, 250, 4.8) | 250 | 2 |
| `FT110` (`10:00`, 275, 4.6) | 275 | 3 |

Kết quả của mã hiện tại: `FT103, FT101, FT110, FT105, FT108, FT102`.

`FT103` (`09:15`) đứng trước `FT101` (`05:30`) vì khóa hiện tại chỉ lấy giá `t[2]`, không có tiêu chí phụ là giờ khởi hành `t[1]`. Hai chuyến này có cùng khóa là `250`, mà thuật toán sắp xếp của Python (Timsort) có tính ổn định: khi hai phần tử có khóa bằng nhau thì giữ nguyên thứ tự tương đối trong list đầu vào. Do list đầu vào xếp theo thứ tự mở bán (trong đó `FT103` đứng trước `FT101`) nên sau khi xếp `FT103` vẫn đứng trước `FT101`. Nhóm giá `290` cũng bị lỗi tương tự (`FT105` `13:00` đứng trước `FT108` `06:30`).

## 2. Lỗi làm mất thứ tự mở bán

Dòng làm mất thứ tự mở bán là dòng 3 trong `sap_xep_chuyen.py`: `trips.sort(key=lambda t: t[2])`.

Phương thức `list.sort()` sắp xếp tại chỗ, sửa trực tiếp ngay trên list `trips` gốc truyền từ bên ngoài vào; dòng `return trips` chỉ trả lại chính tham chiếu tới list gốc đó chứ không tạo list mới. Vì thế lúc chạy dòng `print("Giá thấp đến cao:", codes(by_price(trips)))`, hàm vẫn trả về một list đã xếp để in ra, nhưng đồng thời thứ tự mở bán trong `trips` gốc đã bị ghi đè mất. Đến dòng in cuối `print("Thứ tự mở bán:", codes(trips))`, màn hình in ra thứ tự theo giá (`FT103, FT101, FT110, FT105, FT108, FT102`) thay vì thứ tự mở bán ban đầu.

## 3. Nếu viết return trips.sort(...)

Trong Python, `trips.sort(...)` luôn trả về `None` (vì nó chỉ sửa trực tiếp list `trips` tại chỗ).

Do đó nếu viết `return trips.sort(key=...)`:
- `by_price(trips)` sẽ trả về `None` (và vẫn làm thay đổi list `trips` gốc).
- Dòng in đầu `print("Giá thấp đến cao:", codes(by_price(trips)))` sẽ truyền `None` vào `codes(None)`, thực hiện `for t in None` và dừng chương trình với lỗi: `TypeError: 'NoneType' object is not iterable`.

## 4. by_rating hiện tại: khóa và kết quả

Trong mã hiện tại, `by_rating` dùng `sorted(trips, key=lambda t: (t[3], t[2]), reverse=True)`. Khóa `(điểm, giá)` của 6 chuyến và thứ tự sau khi đảo:

| Chuyến | Khóa `(điểm, giá)` | Vị trí sau khi đảo (`reverse=True`) |
|---|---|---|
| `FT108` (`06:30`, 290, 4.9) | `(4.9, 290)` | 1 |
| `FT102` (`07:00`, 310, 4.8) | `(4.8, 310)` | 2 |
| `FT101` (`05:30`, 250, 4.8) | `(4.8, 250)` | 3 |
| `FT105` (`13:00`, 290, 4.6) | `(4.6, 290)` | 4 |
| `FT110` (`10:00`, 275, 4.6) | `(4.6, 275)` | 5 |
| `FT103` (`09:15`, 250, 4.6) | `(4.6, 250)` | 6 |

Kết quả mã hiện tại: `FT108, FT102, FT101, FT105, FT110, FT103`.

Vì `reverse=True` đảo chiều cả tuple nên khi bằng điểm, giá cũng bị xếp giảm dần (đắt trước rẻ sau). Hai nhóm bằng điểm bị sai là:
- Nhóm 4.8 điểm: hiện `FT102` (310) trước `FT101` (250), đúng phải là `FT101` (250) trước `FT102` (310).
- Nhóm 4.6 điểm: hiện `FT105` (290), `FT110` (275), `FT103` (250), đúng phải là `FT103` (250), `FT110` (275), `FT105` (290).

## 5. Khóa đúng cho hai hàm

- `by_price`: `sorted(trips, key=lambda t: (t[2], t[1]))` — xếp giá `t[2]` tăng dần; cùng giá thì xếp giờ `t[1]` tăng dần (vì giờ dạng `"HH:MM"` nên so chuỗi cho đúng thứ tự sớm đến muộn).
- `by_rating`: `sorted(trips, key=lambda t: (-t[3], t[2]))` — xếp `-t[3]` tăng dần, cùng điểm thì xếp giá `t[2]` tăng dần.

`by_rating` không cần `reverse=True` vì hai tiêu chí ngược chiều nhau (điểm giảm dần, giá tăng dần). Khi đổi dấu điểm đánh giá thành `-t[3]`, điểm càng cao thì số âm càng nhỏ (`-4.9 < -4.8 < -4.6`), nên xếp tăng dần theo `-t[3]` chính là điểm giảm dần, trong khi tiêu chí phụ `t[2]` vẫn giữ nguyên chiều tăng dần (giá thấp đứng trước).

## 6. by_rating bằng hai lượt

Có thể viết `by_rating` bằng hai lượt `sorted` nhờ tính ổn định của `sorted` (xếp theo tiêu chí phụ trước, tiêu chí chính sau):

```python
def by_rating_two_pass(trips):
    step1 = sorted(trips, key=lambda t: t[2])               # Lượt 1: giá tăng dần (tiêu chí phụ)
    return sorted(step1, key=lambda t: t[3], reverse=True)  # Lượt 2: điểm giảm dần (tiêu chí chính)
```

Cách hoạt động: lượt 1 đã đưa các chuyến về thứ tự giá tăng dần; sang lượt 2 khi xếp theo điểm giảm dần, những chuyến có cùng điểm sẽ giữ nguyên thứ tự giá tăng dần từ lượt 1.

Tự chạy thử trên 6 chuyến mẫu:
- Bản khóa tuple `(-t[3], t[2])`: `FT108, FT101, FT102, FT103, FT110, FT105`
- Bản hai lượt `sorted`: `FT108, FT101, FT102, FT103, FT110, FT105`

Hai cách cho kết quả giống hệt nhau. Cách dùng khóa tuple ngắn gọn hơn và chỉ phải xếp 1 lượt (còn cách 2 lượt hữu ích khi tiêu chí cần đảo chiều là chuỗi, không đổi dấu âm được).

## 7. Độ phức tạp

Hàm `sorted` trong Python cài đặt thuật toán Timsort (kết hợp Merge sort và Insertion sort):
- Độ phức tạp thời gian: trung bình và xấu nhất là `O(n log n)`; tốt nhất là `O(n)` khi dữ liệu đã xếp sẵn hoặc gần như đã xếp.
- Bộ nhớ phụ: `O(n)` vì `sorted` tạo một list mới gồm `n` phần tử để trả về (không sửa list gốc), đồng thời bước trộn của Timsort cũng dùng vùng nhớ phụ tỉ lệ với `n`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `[]` | `by_price`: `[]`; `by_rating`: `[]` | `by_price`: `[]`; `by_rating`: `[]` (đúng) |
| Một chuyến: `[("FT105", "13:00", 290, 4.6)]` | `by_price`: `FT105`; `by_rating`: `FT105` | `by_price`: `FT105`; `by_rating`: `FT105` (đúng) |
| Ba chuyến cùng giá khác giờ: `[("FT201", "14:00", 250, 4.9), ("FT202", "06:30", 250, 4.5), ("FT203", "09:15", 250, 4.7)]` | `by_price`: `FT202, FT203, FT201`; `by_rating`: `FT201, FT203, FT202` | `by_price`: `FT202, FT203, FT201`; `by_rating`: `FT201, FT203, FT202` (đúng) |
| Ba chuyến cùng điểm khác giá: `[("FT301", "08:00", 310, 4.8), ("FT302", "10:00", 250, 4.8), ("FT303", "07:00", 280, 4.8)]` | `by_rating`: `FT302, FT303, FT301`; `by_price`: `FT302, FT303, FT301` | `by_rating`: `FT302, FT303, FT301`; `by_price`: `FT302, FT303, FT301` (đúng) |
