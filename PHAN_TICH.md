# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sơ đồ chuỗi nút sau khi gọi `enqueue("TK101")`, `enqueue("TK102")`, `enqueue("TK103")` với mã cũ:

```text
head -> [TK101] -> [TK103] -> None
           ^
          tail

(Nút mồ côi / mất liên kết): [TK102] -> None
```

- **`head` trỏ tới đâu:** `head` trỏ tới nút `TK101` (được giữ nguyên từ lần `enqueue` đầu tiên).
- **`tail` trỏ tới đâu:** `tail` vẫn trỏ tới nút `TK101` vì nhánh `else` trong `enqueue` không cập nhật `self.tail = node`.
- **Nút `TK102` nằm ở đâu và vì sao bị mất:**
  - Ở lần `enqueue("TK102")`, `self.tail.next = node` gắn `TK102` vào `TK101.next`, nhưng `self.tail` vẫn là `TK101`.
  - Ở lần `enqueue("TK103")`, `self.tail.next = node` ghi đè `TK101.next` thành `TK103`. Vì không có tham chiếu nào trỏ tới `TK102`, nút `TK102` bị mất khỏi chuỗi nút (chỉ còn `TK101 -> TK103 -> None`), khiến lần `dequeue()` thứ 3 gặp `None` và ném `IndexError("hàng đợi rỗng")` dù `_size` vẫn là `1`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue(order)`:** Khi hàng rỗng (`self.tail is None`), đặt `self.head = node` và `self.tail = node`; ngược lại (`else`), gắn `self.tail.next = node` và cập nhật `self.tail = node`.
- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn:**
  - `peek()` có nhiệm vụ xem đơn ở **đầu hàng** (đơn sẽ được đóng gói tiếp theo), nhưng mã cũ lại viết `return self.tail.value` (trả về đơn ở **cuối hàng**). Khi có nhiều đơn (`TK101`, `TK102`, `TK103`), `peek()` trả về `TK103` thay vì `TK101`.
- **Sửa `peek()`:** Đổi thành `return self.head.value` (sau khi đã kiểm tra `if self.head is None: raise IndexError("hàng đợi rỗng")`).

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek` (chưa sửa `dequeue`), chạy tay đoạn `"đóng gói ba đơn; thêm TK104, TK105"`:

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau khi `dequeue()` lấy `TK101` | `TK102` | `TK103` | `[TK102] -> [TK103] -> None` |
| Sau khi `dequeue()` lấy `TK102` | `TK103` | `TK103` | `[TK103] -> None` |
| Sau khi `dequeue()` lấy `TK103` | `None` | `TK103` | `(rỗng theo head, nhưng tail vẫn giữ [TK103])` |
| Sau khi `enqueue("TK104")` | `None` | `TK103` | `[TK103] -> [TK104] -> None` (`head` vẫn là `None`!) |
| Sau khi `enqueue("TK105")` | `None` | `TK103` | `[TK103] -> [TK104] -> [TK105] -> None` (`head` vẫn là `None`!) |

- **Sau lần `dequeue` lấy `TK103`:** `head` trỏ tới `None`, nhưng `tail` vẫn trỏ tới nút `TK103` (vì `dequeue` chưa đưa `tail` về `None`).
- **Lần `enqueue("TK104")` gắn nút vào đâu:** Vì `self.tail` không phải `None` (đang trỏ tới nút `TK103`), `enqueue` đi vào nhánh `else` và gắn `TK104` vào sau nút `TK103` (`self.tail.next = node_TK104`), trong khi `self.head` vẫn là `None` nên các đơn mới không thể lấy ra qua `dequeue()`.

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue()`:** Sau khi cập nhật `self.head = self.head.next` và giảm `self._size -= 1`, kiểm tra `if self.head is None: self.tail = None`.
- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng:**
  - Trong bất biến (invariant) của hàng đợi liên kết có `head` và `tail`, hàng đợi rỗng khi và chỉ khi cả `head` và `tail` đều là `None`. Khi `dequeue` lấy phần tử cuối cùng và đặt `self.tail = None` (cùng lúc `self.head` thành `None`), `self.tail is None` phản ánh chính xác trạng thái hàng đợi rỗng để lần `enqueue` kế tiếp gán lại cả `head` và `tail`.

## 5. Big-O; nếu không có tail

Gọi $n$ là số đơn hiện có trong hàng đợi:

- `enqueue(order)`: $O(1)$
- `dequeue()`: $O(1)$
- `peek()`: $O(1)$
- `size()`: $O(1)$
- **Nếu không có `tail`:** `enqueue(order)` phải duyệt từ `head` đến nút cuối cùng để nối đơn mới vào cuối chuỗi, nên tốn **$O(n)$**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn (`enqueue("TK101")`, `peek()`, `dequeue()`, `size()`) | `peek() -> "TK101"`, `dequeue() -> "TK101"`, `size() -> 0`, `tail is None` | Đạt |
| Lấy hết rồi thêm lại (`enqueue("A")`, `dequeue()`, `enqueue("X")`, `enqueue("Y")`, `dequeue() x 2`) | `"X"`, `"Y"`, `size() -> 0` | Đạt |
| `peek` khi rỗng (`q = PackingQueue(); q.peek()`) | Báo `IndexError("hàng đợi rỗng")` | Đạt |
| Thêm xen kẽ lấy (`enqueue("1")`, `enqueue("2")`, `dequeue()`, `enqueue("3")`, `dequeue() x 2`) | Lần lượt trả `"1"`, `"2"`, `"3"`, `size() -> 0` | Đạt |

## 7. Vì sao kiểm tra `q.tail is None` ngay sau khi lấy hết

- Dù `dequeue()` lấy đúng giá trị phần tử cuối cùng, nếu `q.tail` vẫn trỏ tới nút cũ (không về `None`), trạng thái nội bộ của cấu trúc dữ liệu đã bị hỏng (dangling pointer / mất đồng bộ bất biến).
- Khi có đơn mới thêm vào sau đó, lỗi này sẽ bộc lộ (hoặc giữ tham chiếu tới nút đã bị loại bỏ khỏi hàng đợi). Kiểm tra `assert q.tail is None` giúp phát hiện sớm lỗi đồng bộ `tail` ngay tại thời điểm hàng vừa rỗng.
