# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Với hàm băm hiện tại: `h` bắt đầu bằng `0`, mỗi bước `h = h + ord(ch)`, cuối cùng `return h % 8`.

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| (khởi tạo) | 0 | 0 |
| `'T'` (84) | 0 + 84 = 84 | 0 + 84 = 84 |
| `'X'` (88) | 84 + 88 = 172 | 84 + 88 = 172 |
| `'1'` (49) | 172 + 49 = 221 | 172 + 49 = 221 |
| `'0'` (48) | 221 + 48 = 269 | 221 + 48 = 269 |
| `'0'` (48) / `'1'` (49) | 269 + 48 = 317 | 269 + 49 = 318 |
| `'1'` (49) / `'0'` (48) | 317 + 49 = 366 | 318 + 48 = 366 |
| Kết quả `h % 8` | 366 % 8 = 6 | 366 % 8 = 6 |

**Vì sao hai mã cho cùng `h`?**
Vì vòng lặp chỉ cộng dồn mã ASCII (`h = h + ord(ch)`), mà phép cộng có tính giao hoán và kết hợp (`a + b = b + a`), nên thứ tự ký tự không ảnh hưởng tới kết quả. Hai mã `"TX1001"` và `"TX1010"` đều gồm các ký tự `'T'`, `'X'`, hai số `'1'`, hai số `'0'` (chỉ hoán vị vị trí hai chữ số cuối), nên chắc chắn cho cùng tổng `h = 366` và cùng rơi vào ô `6`.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã gồm `"TX"` và 5 chữ số (từ `"TX00000"` đến `"TX99999"`):
- Phần `"TX"`: `ord('T') + ord('X') = 84 + 88 = 172`.
- Mỗi chữ số `'0'`–`'9'` có mã ASCII từ `48` đến `57`, nên 5 chữ số có tổng từ `5 × 48 = 240` đến `5 × 57 = 285`.
- Vậy `h` luôn nằm trong khoảng **`412` đến `457`** (`172 + 240 = 412` với `"TX00000"`, `172 + 285 = 457` với `"TX99999"`).

**Số ô tối đa có thể được dùng dù bảng có 32.768 ô:**
- Chỉ xét riêng khoảng giá trị `h ∈ [412, 457]`, chỉ có `457 - 412 + 1 = 46` giá trị `h` khác nhau; do đó kể cả khi chia lấy dư cho `32.768` (`h % 32768`), cũng chỉ có **tối đa 46 ô** (từ ô 412 đến ô 457) có thể được dùng.
- Hơn nữa, vì mã hiện tại còn viết cứng `return h % 8`, thực tế chỉ có **tối đa 8 ô** (các ô `0..7`) có thể được dùng.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

- Dòng làm các ô từ `8` trở đi luôn rỗng là dòng 17 trong `danh_ba_tai_xe.py`:
  ```python
  return h % 8
  ```
  Do chia lấy dư cho hằng số `8` thay vì số ô hiện có `self._capacity`, kết quả `_index` luôn nằm trong `0..7` nên mọi ô từ `8` trở đi không bao giờ được trỏ tới.
- **Cách sửa:** sửa thân `_index` đúng đặc tả thành:
  ```python
  def _index(self, code):
      h = 0
      for ch in code:
          h = h * 31 + ord(ch)
      return h % self._capacity
  ```
  Vì `h >= 0` và `self._capacity > 0`, `h % self._capacity` luôn trả về chỉ số hợp lệ trong khoảng `0` đến `self._capacity - 1` của chính bảng hiện tại.

## 4. Chạy tay hàm băm đúng (h % 16)

Với công thức `h = h * 31 + ord(ch)` trên bảng 16 ô (theo tính chất đồng dư, `(h * 31 + ord(ch)) % 16` ở mỗi bước cho cùng kết quả với tính `h` đầy đủ rồi `% 16` ở cuối). Khởi tạo `h = 0`:

| Ký tự | `TX1001`: `(h * 31 + ord(ch)) % 16` | `TX1010`: `(h * 31 + ord(ch)) % 16` |
|---|---|---|
| (khởi tạo) | 0 | 0 |
| `'T'` (84) | `(0 * 31 + 84) % 16 = 84 % 16 = 4` | `(0 * 31 + 84) % 16 = 84 % 16 = 4` |
| `'X'` (88) | `(4 * 31 + 88) % 16 = 212 % 16 = 4` | `(4 * 31 + 88) % 16 = 212 % 16 = 4` |
| `'1'` (49) | `(4 * 31 + 49) % 16 = 173 % 16 = 13` | `(4 * 31 + 49) % 16 = 173 % 16 = 13` |
| `'0'` (48) | `(13 * 31 + 48) % 16 = 451 % 16 = 3` | `(13 * 31 + 48) % 16 = 451 % 16 = 3` |
| `'0'` (48) / `'1'` (49) | `(3 * 31 + 48) % 16 = 141 % 16 = 13` | `(3 * 31 + 49) % 16 = 142 % 16 = 14` |
| `'1'` (49) / `'0'` (48) | `(13 * 31 + 49) % 16 = 452 % 16 = 4` | `(14 * 31 + 48) % 16 = 482 % 16 = 2` |
| Chỉ số ô cuối | **4** | **2** |

**Hai mã còn chung ô không?** Không. `TX1001` vào ô **4**, còn `TX1010` vào ô **2**.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Chạy thử với `20.000` tài xế có mã `"TX00000"` đến `"TX19999"` trên bảng `DriverTable(32768)` (giống bài kiểm tra hiệu năng `test_20000_tai_xe_rai_deu`):

- **Trước khi sửa (`h = h + ord(ch)`, `return h % 8`):**
  - Số ô đang dùng: `8` ô (chỉ dùng các ô `0..7`, chứa lần lượt `[2501, 2497, 2496, 2496, 2497, 2501, 2506, 2506]` cặp).
  - Ô dài nhất: **`2.506` cặp**.
  - Số cặp phải so sánh trung bình trong một lần `get`:
    - Tra mã có trong bảng (chọn đều trong 20.000 mã): trung bình **`1.250,50` cặp** (gần nửa độ dài trung bình `2.500` của mỗi ô).
    - Tra mã không có trong bảng (rơi vào 1 trong 8 ô): phải duyệt hết cả ô nên trung bình **`2.500` cặp**.
- **Sau khi sửa (`h = h * 31 + ord(ch)`, `return h % self._capacity`):**
  - Số ô đang dùng: `7.982` ô.
  - Ô dài nhất: **`7` cặp**.
  - Số cặp phải so sánh trung bình trong một lần `get`:
    - Tra mã có trong bảng (chọn đều trong 20.000 mã): trung bình **`2,24` cặp** (`2.2437` cặp).
    - Tra mã không có trong bảng (tính trung bình trên toàn bảng 32.768 ô): **`0,61` cặp** (`0.6104` cặp; nếu rơi vào ô có dữ liệu thì trung bình duyệt `2,51` cặp).

## 6. Tính đúng hay tốc độ

- **Vì sao `put` và `get` vẫn trả đúng tên?**
  Hàm băm kém vẫn có tính tất định (cùng một `code` luôn trả về cùng một chỉ số ô cả khi `put` lẫn khi `get`). Khi vào đúng ô đó, `put` và `get` đều duyệt tuần tự và so sánh chính xác toàn bộ chuỗi mã `pair[0] == code`, nên không bị mất hay nhầm tên tài xế.
- **Lỗi hàm băm ảnh hưởng tới điều gì?**
  Ảnh hưởng tới **tốc độ** (không ảnh hưởng tính đúng). Khi hàng nghìn mã bị dồn vào tối đa 8 ô, thao tác tra cứu và cập nhật không còn đạt thời gian $O(1)$ mà thoái hóa thành duyệt tuyến tính $O(n)$ như trên `list`, làm tổng đài viên phải chờ lâu khi dữ liệu lên tới hàng chục nghìn tài xế.

## 7. Tăng số ô mà quên sửa dòng return

Nếu tăng số ô của bảng từ `16` lên `32` (`self._buckets` có 32 list con từ `0` đến `31`) nhưng quên sửa dòng `return h % 8`:
- Toàn bộ **16 ô mới** (từ ô `16` đến ô `31`), cùng với các ô `8..15` (tổng cộng 24 ô từ `8` đến `31`), sẽ **luôn rỗng** và không bao giờ được sử dụng.
- Mọi dữ liệu vẫn dồn hết vào 8 ô đầu (`0..7`), làm lãng phí bộ nhớ cấp phát thêm mà tốc độ tra cứu không hề nhanh lên.

## 8. Bộ dữ liệu thử

Thử nghiệm trên bảng `table = DriverTable(16)`:

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị chữ số: `"TX1001"` và `"TX1010"` | Rơi vào 2 ô khác nhau (`TX1001` vào ô `4`, `TX1010` vào ô `2`); `put("TX1001", "An")`, `put("TX1010", "Bình")` thì `get` trả đúng `"An"` và `"Bình"`, `used_buckets() == 2` | `_index("TX1001") == 4`, `_index("TX1010") == 2`; `get` trả đúng `"An"` và `"Bình"`, `used_buckets() == 2` |
| Mã có chỉ số lớn hơn 8 trên bảng 16 ô: `"TX1009"` | `_index("TX1009") == 12` (lớn hơn 8, nằm trong `0..15`); sau `put("TX1009", "Cường")`, ô `12` có dữ liệu và `get("TX1009") == "Cường"` | `_index("TX1009") == 12`; `get("TX1009") == "Cường"` |
| Mã không có trong bảng: `table.get("TX9999", "không có")` | Trả về `"không có"` (hoặc `None` nếu không truyền `default`); không làm tăng `_size` | Trả về `"không có"`, `_size` không đổi |
| Cập nhật tên của mã đã có: `put("TX1001", "An")` rồi `put("TX1001", "An (ca tối)")` | `get("TX1001") == "An (ca tối)"`; không tạo thêm cặp trùng lặp nên `_size` không tăng | `get("TX1001") == "An (ca tối)"`, `_size` giữ nguyên |
