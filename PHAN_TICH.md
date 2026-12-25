# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

Dữ liệu kiểm tra:

- Bảng máy chủ A (`dung`): `[("05:30", 250, "FT101"), ("09:15", 250, "FT103"), ("10:00", 275, "FT110"), ("06:30", 290, "FT108")]` (`len = 4`)
- Tuyến một chuyến: `[("07:00", 310, "FT102")]` (`len = 1`)

| Bảng | k | Cặp được so | Kết quả |
|---|---|---|---|
| Máy chủ A (`dung`) | `0` | `a = ("05:30", 250, "FT101")`, `b = ("09:15", 250, "FT103")` → kiểm tra `250 >= 250` (`True`) | Dừng sớm, trả về `"Sai ở vị trí 1: FT101 đứng trước FT103"` (không chạy tới `k = 1, 2, 3`) |
| Tuyến một chuyến | `0` | `a = ranking[0]` là `("07:00", 310, "FT102")`, `b = ranking[1]` (chỉ số `1` vượt giới hạn list dài 1) | Phát sinh ngoại lệ `IndexError: list index out of range` tại dòng 4, chương trình dừng |

*(Lưu ý: Nếu bảng máy chủ A không bị dừng sớm ở `k = 0` bởi điều kiện `>=`, vòng lặp sẽ chạy đến `k = 3`, truy cập `ranking[4]` và cũng gây `IndexError`.)*

## 2. Lỗi báo sai bảng đúng

- **Dòng gây lỗi:** Dòng 5 (`if a[1] >= b[1]:`).
- **Quy tắc bị hiểu sai:** Đặc tả quy định **giá tăng dần; cùng giá thì giờ sớm trước** (hai chuyến cùng giá là hợp lệ miễn là giờ khởi hành không giảm, kể cả trùng cả giá lẫn giờ cũng hợp lệ). Phép so `a[1] >= b[1]` đã coi mọi cặp **bằng giá** (`a[1] == b[1]`) đều là vi phạm, nên báo sai ngay cặp hợp lệ `("05:30", 250, "FT101")` và `("09:15", 250, "FT103")` của máy chủ A.

## 3. Lỗi IndexError

- **Dòng gây lỗi:** Dòng 3 (`for k in range(len(ranking)):`) kết hợp dòng 4 (`a, b = ranking[k], ranking[k + 1]`).
  - Một bảng gồm $n$ chuyến có chỉ số hợp lệ từ `0` đến `n - 1`, và chỉ có $n - 1$ cặp kề nhau ứng với `k` từ `0` đến `n - 2` (`range(len(ranking) - 1)`).
  - Do vòng lặp chạy tới `k = len(ranking) - 1`, biểu thức `ranking[k + 1]` truy cập vào `ranking[len(ranking)]`, vượt ngoài chỉ số hợp lệ nên gây `IndexError`.
- **Vì sao máy chủ B và C không báo lỗi Python dù dùng cùng vòng lặp:**
  - Ở máy chủ B (`len = 3`), ngay `k = 0` đã thỏa `250 >= 250` nên hàm `return` sớm trước khi `k` chạm `2`.
  - Ở máy chủ C (`len = 3`), tới `k = 1` đã thỏa `290 >= 275` nên hàm cũng `return` sớm trước khi `k` chạm `2`.
  - Cả hai đều chưa bao giờ thực thi vòng lặp cuối (`k = 2`), nên lỗi vượt biên bị che khuất.

## 4. Điều kiện còn thiếu

- **Sau khi đổi `>=` thành `>`, máy chủ B có còn bị phát hiện không?** **Không.**
- **Vì sao:** Ở máy chủ B, cặp đầu là `("09:15", 250, "FT103")` và `("05:30", 250, "FT101")`. Cả hai có cùng giá `250`, nên `250 > 250` cho kết quả `False`; cặp sau `250 > 275` cũng `False`. Hàm bỏ lọt hoàn toàn lỗi sai giờ (và nếu chưa sửa `range(len(ranking))` thì còn bị dừng bởi `IndexError` ở `k = 2`).
- **Điều kiện còn thiếu:** Thiếu kiểm tra **tiêu chí phụ (giờ khởi hành)** khi hai chuyến bằng giá: nếu `a[1] == b[1]` mà `a[0] > b[0]` (chuyến đứng trước có giờ khởi hành muộn hơn chuyến đứng sau) thì cặp đó vi phạm quy tắc.

## 5. Điều kiện đúng hai cách

### Cách 1: So sánh tuple `(giá, giờ)`

```python
if (a[1], a[0]) > (b[1], b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

### Cách 2: Dùng `if` lồng nhau

```python
if a[1] > b[1]:
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
elif a[1] == b[1]:
    if a[0] > b[0]:
        return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

### Chạy tay cả hai cách trên bảng máy chủ B

Dữ liệu `sai_gio = [("09:15", 250, "FT103"), ("05:30", 250, "FT101"), ("10:00", 275, "FT110")]`, vòng lặp `k` chạy trong `range(2)` (`0, 1`):

- Tại `k = 0`: `a = ("09:15", 250, "FT103")`, `b = ("05:30", 250, "FT101")`.
  - **Cách 1:** So `(250, "09:15") > (250, "05:30")`. Phần tử đầu bằng nhau (`250 == 250`), Python so tiếp phần tử thứ hai `"09:15" > "05:30"` → `True` → trả về `"Sai ở vị trí 1: FT103 đứng trước FT101"`.
  - **Cách 2:** Kiểm tra `a[1] > b[1]` (`250 > 250` → `False`) → xuống nhánh `elif a[1] == b[1]` (`250 == 250` → `True`) → vào `if` lồng bên trong kiểm tra `a[0] > b[0]` (`"09:15" > "05:30"` → `True`) → trả về `"Sai ở vị trí 1: FT103 đứng trước FT101"`.

Cả hai cách đều phát hiện đúng nguyên nhân sai giờ và trả về kết quả giống nhau.

## 6. Lỗi và loại bảng bị ảnh hưởng

Mã cũ có 3 lỗi: **(L1)** vòng lặp `range(len(ranking))` gây `IndexError`; **(L2)** dùng `>=` báo sai các cặp bằng giá; **(L3)** thiếu điều kiện kiểm tra giờ khi bằng giá.

| Loại bảng | Ảnh hưởng của các lỗi trong mã cũ |
|---|---|
| **Bảng đúng** | Bị **(L2)** báo sai nếu có cặp chuyến cùng giá (như máy chủ A); nếu tất cả các chuyến đều khác giá (hoặc sau khi đã sửa `>=` thành `>`) thì bị **(L1)** gây `IndexError` ở phần tử cuối. |
| **Bảng sai giờ** (cùng giá, giờ đảo ngược) | Trong mã gốc bị **(L2)** bắt nhầm vì lý do sai (bằng giá chứ không phải sai giờ). Sau khi đổi `>=` thành `>`, bị **(L3)** bỏ lọt hoàn toàn (và rơi vào **(L1)** `IndexError` nếu chưa sửa vòng lặp). |
| **Bảng sai giá** | Không gặp **(L1)** vì `return` sớm tại cặp sai giá; nhưng nếu trước cặp sai giá có cặp hợp lệ cùng giá thì vẫn bị **(L2)** báo sai nhầm vị trí trước đó. |
| **Bảng rỗng (`[]`)** | **Không bị ảnh hưởng** bởi cả 3 lỗi: `range(0)` không chạy vòng nào, hàm trả đúng `"Đúng thứ tự"`. |
| **Bảng một chuyến** | Bị **(L1)** làm chương trình dừng ngay lập tức với `IndexError` tại `k = 0`. |

## 7. Độ phức tạp, so với xếp lại

- **Số phép so sánh cặp nhiều nhất với bảng $n$ chuyến:** $n - 1$ phép so sánh cặp (với $n \ge 1$; khi $n = 0$ là $0$ phép). Trường hợp xấu nhất xảy ra khi bảng đúng thứ tự hoặc cặp vi phạm nằm ở vị trí cuối cùng.
- **Độ phức tạp của `check_ranking`:**
  - Thời gian: $O(n)$ (duyệt qua bảng tối đa một lượt và dừng ngay khi thấy cặp sai đầu tiên).
  - Bộ nhớ phụ: $O(1)$ (chỉ dùng biến vòng lặp `k` và tham chiếu `a`, `b`; không tạo bản sao bảng).
- **So với cách "xếp lại bằng `sorted` rồi so hai list" (`ranking == sorted(ranking, key=lambda t: (t[1], t[0]))`):**
  - **Thời gian:** `sorted()` tốn $O(n \log n)$ trong trường hợp tổng quát (Timsort chỉ đạt $O(n)$ khi dữ liệu đã gần như có thứ tự, và vẫn cần thêm một lượt so sánh toàn bộ hai list), trong khi `check_ranking` luôn đạt $O(n)$ và dừng sớm ở lỗi đầu tiên (trường hợp tốt nhất $O(1)$).
  - **Bộ nhớ phụ:** `sorted()` phải cấp phát một list mới có $n$ phần tử, tốn $O(n)$ bộ nhớ phụ (chưa kể bộ nhớ tạm của Timsort), còn `check_ranking` chỉ tốn $O(1)$.
  - Ngoài ra, so sánh bằng `sorted()` chỉ cho biết đúng/sai chung chung chứ không trực tiếp chỉ ra vị trí cặp kề vi phạm đầu tiên như đặc tả yêu cầu.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| **1. Bảng rỗng:** `[]` | `"Đúng thứ tự"` | `Đúng thứ tự` |
| **2. Hai chuyến trùng cả giá lẫn giờ:** `[("07:00", 310, "FT102"), ("07:00", 310, "FT112")]` | `"Đúng thứ tự"` | `Đúng thứ tự` |
| **3. Cặp sai ở cuối bảng:** `[("05:30", 250, "FT101"), ("06:00", 275, "FT105"), ("08:00", 290, "FT108"), ("07:00", 290, "FT109")]` | `"Sai ở vị trí 3: FT108 đứng trước FT109"` | `Sai ở vị trí 3: FT108 đứng trước FT109` |
| **4. Cặp sai ở đầu bảng:** `[("08:00", 300, "FT201"), ("06:00", 250, "FT202"), ("09:00", 275, "FT203")]` | `"Sai ở vị trí 1: FT201 đứng trước FT202"` | `Sai ở vị trí 1: FT201 đứng trước FT202` |
