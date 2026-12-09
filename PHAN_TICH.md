# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Mỗi `push` tạo nút mới trỏ tới head cũ rồi gán head = nút mới (như `add_first`). Sau `push("PX01")`, `push("PX02")`, `push("PX03")`:

```
head
 │
 ▼
[PX03 | •]──►[PX02 | •]──►[PX01 | None]
                                       _size = 3
```

**Mã cũ, sau lần `pop()` đầu tiên:** `pop` chỉ đọc `self.head.value` rồi `return`, không đụng tới `head` và `_size`. Vì vậy head **vẫn trỏ tới nút PX03**, chuỗi nút y nguyên, `_size` vẫn là 3:

```
head (không đổi)
 │
 ▼
[PX03 | •]──►[PX02 | •]──►[PX01 | None]      _size = 3
```

**Vì sao lần pop tiếp theo vẫn ra PX03?** Lần pop sau lại đọc `self.head.value`, mà head vẫn là nút PX03, nên kết quả lại là PX03. Cứ thế mãi: PX02, PX01 không bao giờ lên đỉnh, `size()` luôn 3, `is_empty()` luôn `False` (head không bao giờ thành `None`), và `peek()` "khi lẽ ra đã rỗng" vẫn ra PX03.

## 2. Sửa pop; thứ tự các dòng

Thêm **hai dòng** vào giữa dòng đọc giá trị và `return`:

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # (1) đọc giá trị phiếu trên cùng
    self.head = self.head.next   # (2) chuyển head sang nút thứ hai   ← thêm
    self._size -= 1              # (3) giảm số phiếu                  ← thêm
    return value                 # (4) trả mã phiếu
```

Thứ tự bắt buộc: **đọc giá trị → chuyển head → (giảm _size) → return**. Dòng (3) có thể đặt trước hoặc sau (2), nhưng phải trước `return` (sau `return` thì không bao giờ chạy).

**Nếu đổi thứ tự "đọc giá trị" và "chuyển head":**

```python
self.head = self.head.next
value = self.head.value      # sai
```

- Nút PX03 đã bị bỏ qua trước khi kịp đọc, nên `pop()` đầu tiên trả **PX02** chứ không phải PX03. Phiếu PX03 bị mất mà không ai xử lý.
- Khi chồng chỉ còn một phiếu: sau khi chuyển head thì `self.head` là `None`, nên `self.head.value` gây **`AttributeError: 'NoneType' object has no attribute 'value'`** chứ không phải trả về phiếu cuối.

(Nếu muốn chuyển head trước, phải giữ nút cũ: `old = self.head; self.head = old.next; return old.value`. Đây vẫn là "đọc trước khi mất tham chiếu".)

## 3. Nút PX03 cũ sau khi sửa

Sau `pop()` đã sửa, `self.head` trỏ tới nút PX02. Nút PX03:

- Không còn được `head` trỏ tới.
- Không nút nào khác trỏ tới nó: liên kết chỉ đi xuôi (PX03 → PX02), không có liên kết ngược.
- Biến cục bộ `value` chỉ giữ **chuỗi** `"PX03"`, không giữ **nút**; khi `pop` kết thúc, khung hàm cũng bị huỷ.

Vậy nút PX03 **không còn tham chiếu nào**. CPython dùng **đếm tham chiếu**: số tham chiếu của nút về 0 thì bộ nhớ được giải phóng ngay (garbage collection). Không cần (và không thể) `delete` thủ công như C/C++. Chuỗi `"PX03"` vẫn sống chừng nào người gọi còn giữ nó (ví dụ đang in ra màn hình).

## 4. peek trả None

**Vì sao sai đặc tả:** đặc tả nói rõ *"Chồng rỗng: pop() và peek() báo IndexError("ngăn xếp rỗng")"*. Trả `None` là âm thầm "thành công" với một giá trị không phải mã phiếu:

- `None` không phân biệt được với trường hợp có một phần tử là `None` thật (nếu ai đó `push(None)` do lỗi dữ liệu).
- Lỗi không bị chặn tại chỗ mà trôi đi xa, tới khi nổ ở một nơi khó truy vết.
- `pop` và `peek` báo rỗng theo hai kiểu khác nhau, nên code gọi phải xử lý hai cách.

**Tình huống ở màn hình quầy:** màn hình hiển thị `"Phiếu trên cùng: " + str(slips.peek())`. Khi chồng rỗng, màn hình hiện **"Phiếu trên cùng: None"**. Nhân viên tưởng có một phiếu mã "None", đi tìm trong chồng giấy không thấy, nên ca không đóng được. Hoặc màn hình tra cứu đơn hàng theo mã phiếu: `lookup(slips.peek())` gửi `None` xuống CSDL, truy vấn lỗi, hoặc tệ hơn là `"Phiếu trên cùng: " + slips.peek()` gây `TypeError` làm treo giao diện quầy. Với `IndexError("ngăn xếp rỗng")`, giao diện bắt lỗi và hiện rõ "Hết phiếu, có thể kết thúc ca".

## 5. Big-O; vì sao cần _size

| Thao tác | Big-O | Lý do |
|---|---|---|
| `push` | O(1) | tạo 1 nút, gán head (như `add_first`) |
| `pop` | O(1) | đọc head, chuyển head sang `head.next` (như `remove_first`) |
| `peek` | O(1) | đọc `head.value` |
| `is_empty` | O(1) | so sánh `head is None` |
| `size` | O(1) | trả `_size` |

**Vì sao cần `_size` thay vì đếm nút:** đếm nút phải duyệt từ head tới `None`, mất **O(n)** mỗi lần gọi. Màn hình quầy gọi `size()` liên tục (mỗi lần push/pop, mỗi lần làm mới màn hình), nên với chồng hàng nghìn phiếu, mỗi lần cập nhật là một lần duyệt toàn bộ. Giữ biến `_size` tăng ở `push` và giảm ở `pop` chỉ tốn O(1) mỗi thao tác. Đổi lại, **mọi** thao tác thay đổi chuỗi phải cập nhật `_size`. Quên giảm `_size` trong `pop` chính là lý do màn hình luôn báo "còn 3 phiếu".

## 6. Bộ dữ liệu thử

| # | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| 1 | Chồng 1 phiếu: `push("PX01")`, `pop()`, rồi `is_empty()`, `size()` | `pop()` → `"PX01"`; `is_empty()` → `True`; `size()` → `0`; `head is None` | Đúng ✅ (mã cũ: `False`, `1`) |
| 2 | Pop trên chồng rỗng: `SlipStack().pop()` | `IndexError("ngăn xếp rỗng")`; `size()` vẫn `0` (không bị âm) | Đúng ✅ |
| 3 | Push sau khi pop hết: `push("A")`, `push("B")`, `pop()`, `pop()`, `push("X")`, rồi `peek()`, `size()`, `pop()`, `is_empty()` | `peek()` → `"X"`; `size()` → `1`; `pop()` → `"X"`; `is_empty()` → `True` | Đúng ✅ |
| 4 | Peek hai lần liên tiếp: `push("A")`, `push("B")`, `peek()`, `peek()`, `size()` | Cả hai lần `"B"`; `size()` vẫn `2` (peek không lấy phiếu) | Đúng ✅ |

Kịch bản chính sau khi sửa (`python chong_phieu.py`):

```
Xử lý: PX03 PX02 | còn 1 phiếu, trên cùng: PX01
Xử lý: PX01 | rỗng: True | còn 0 phiếu
Xem chồng rỗng: ngăn xếp rỗng
```

`pytest -q`: 4 passed.

## 7. So sánh SlipStack (chuỗi nút) với ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | SlipStack (chuỗi nút, đỉnh = head) | ArrayStack (list, đỉnh = cuối list) |
|---|---|---|
| `push` | O(1) luôn luôn | O(1) **khấu hao** (`append`); thỉnh thoảng O(n) khi list phải cấp phát lại và chép mảng |
| `pop` | O(1) | O(1) (`pop()` ở cuối) |
| `peek` | O(1) | O(1) (`self._data[-1]`) |
| `size` | O(1) nhờ `_size` | O(1) (`len()`) |
| Bộ nhớ thêm | Mỗi phiếu một đối tượng `Node`: tham chiếu `value` + tham chiếu `next` + phần đầu đối tượng Python, nên mỗi phần tử tốn thêm khá nhiều byte | Mỗi phiếu chỉ 1 tham chiếu trong mảng liên tục, cộng thêm **dung lượng dự trữ** (list cấp dư để `append` nhanh), tối đa cỡ hằng số × n ô trống |
| Cấp phát | Nhiều đối tượng nhỏ rải rác, kém thân thiện cache | Một khối liên tục, duyệt nhanh hơn |
| Khi nào hợp | Cần đảm bảo O(1) **mỗi** thao tác (không có lần chép mảng đột ngột), hoặc bài học về chuỗi nút | Thực tế trong Python thường nhanh và gọn hơn; `list` đã tối ưu sẵn bằng C |

Lưu ý: ArrayStack phải đặt đỉnh ở **cuối** list; nếu đặt ở đầu (`insert(0, x)`, `pop(0)`) thì push/pop thành O(n). SlipStack thì ngược lại: đỉnh phải ở **head**. Nếu đặt ở đuôi thì `pop` phải duyệt tìm nút áp chót, mất O(n).
