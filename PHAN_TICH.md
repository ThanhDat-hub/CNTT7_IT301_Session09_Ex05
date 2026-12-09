# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau `push("PX01")`, `push("PX02")`, `push("PX03")`:

```
head -> [PX03 | •] -> [PX02 | •] -> [PX01 | None]        _size = 3
```

Mã hiện tại, `pop()` chỉ làm `value = self.head.value; return value`. Nó **không chuyển head và không giảm `_size`**. Sau lần pop đầu tiên:

```
head -> [PX03 | •] -> [PX02 | •] -> [PX01 | None]        _size = 3   (không đổi)
```

`head` vẫn trỏ tới nút PX03. Vì vậy lần pop sau lại đọc đúng nút đó và ra PX03. Chồng không bao giờ rỗng (`head` không thành `None`), `size()` luôn là 3, và `peek()` luôn hiện PX03 thay vì báo rỗng.

## 2. Sửa pop; thứ tự các dòng

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # 1. đọc giá trị
    self.head = self.head.next   # 2. chuyển head sang nút thứ hai
    self._size -= 1              # 3. giảm số phiếu
    return value                 # 4. trả giá trị đã lưu
```

Nếu đổi thứ tự (chuyển head trước, đọc giá trị sau): `self.head.value` lúc đó là giá trị của **nút thứ hai**, nên trả sai phiếu (PX02 thay vì PX03). Với phiếu cuối cùng, `self.head` đã là `None`, và `None.value` gây `AttributeError`. Muốn chuyển head trước thì phải giữ nút cũ vào biến tạm (`node = self.head; self.head = node.next; return node.value`).

## 3. Nút PX03 cũ sau khi sửa

Sau khi sửa, không còn gì trỏ tới nút PX03: `head` đã chuyển sang nút PX02 và không nút nào có `next` trỏ về PX03. Chỉ còn chuỗi "PX03" (giá trị) được biến `value` giữ để trả về. Python (CPython) đếm tham chiếu; khi số tham chiếu của nút về 0 thì nút được giải phóng ngay khi `pop()` kết thúc, lập trình viên không cần tự xóa. (Chuỗi nút một chiều không tạo vòng tham chiếu nên không cần bộ gom rác chu kỳ.)

## 4. peek trả None

Đặc tả yêu cầu chồng rỗng thì `peek()` báo `IndexError("ngăn xếp rỗng")`. Trả `None` sai vì `None` trông như một giá trị bình thường: người gọi không phân biệt được "chồng rỗng" với "phiếu trên cùng là None", và lỗi bị che đi thay vì dừng lại.

Tình huống ở màn hình quầy: màn hình hiển thị phiếu tiếp theo bằng `"Phiếu kế: " + peek().upper()` hoặc `len(peek())`. Khi chồng rỗng, `peek()` trả `None` nên chương trình sập với `AttributeError`/`TypeError` ở nơi khác, khó truy ra nguyên nhân; hoặc màn hình in "Phiếu kế: None" như thể còn một phiếu tên là None.

## 5. Big-O; vì sao cần _size

| Phương thức | Độ phức tạp | Lý do |
|---|---|---|
| `push` | O(1) | tạo một nút, sửa `head` |
| `pop` | O(1) | đọc `head`, chuyển `head` |
| `peek` | O(1) | đọc `head.value` |
| `size` | O(1) | trả `_size` |

Nếu không có `_size` thì phải duyệt cả chuỗi để đếm nút, tốn O(n). Màn hình quầy làm mới số phiếu rất thường xuyên, nên O(n) mỗi lần là lãng phí. Đổi lại, `push` và `pop` phải cập nhật `_size` (thêm một phép cộng/trừ O(1)); quên cập nhật thì số hiển thị sai, đó chính là lỗi "luôn báo còn 3 phiếu".

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng 1 phiếu: push A, pop | pop trả A; `is_empty()` True; `size()` 0 | Đúng |
| pop trên chồng rỗng | `IndexError("ngăn xếp rỗng")` (peek cũng vậy) | Đúng |
| push A, B; pop; push X; pop, pop | pop trả X rồi A; `size()` 0 | Đúng |
| push A; peek, peek | cả hai trả A; `size()` vẫn 1 (peek không lấy phiếu) | Đúng |

## 7. So sánh SlipStack (chuỗi nút) với ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | SlipStack (chuỗi nút) | ArrayStack (list) |
|---|---|---|
| push | O(1) thật sự | O(1) khấu hao (thỉnh thoảng list đầy phải cấp lại mảng, lúc đó O(n)) |
| pop | O(1) | O(1) |
| peek | O(1) | O(1) (`list[-1]`) |
| size | O(1) nhờ `_size` | O(1) (`len`) |
| Bộ nhớ thêm | mỗi phiếu thêm một đối tượng Node và một con trỏ `next` (vài chục byte mỗi nút) | mỗi phần tử chỉ một con trỏ; thêm một ít chỗ trống dự phòng chưa dùng |
| Ưu điểm khác | không bao giờ phải cấp lại và sao chép cả mảng | các phần tử nằm liền nhau trong bộ nhớ nên truy cập nhanh hơn nhờ bộ nhớ đệm CPU |

Cả hai cùng độ phức tạp thời gian cho các thao tác chính. Chuỗi nút tốn bộ nhớ hơn trên mỗi phần tử nhưng thời gian mỗi push ổn định, còn ArrayStack gọn hơn và nhanh hơn trong thực tế.
