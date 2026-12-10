# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác         | Nội dung hàng sau thao tác | Kết quả trả về           |
| ---------------- | -------------------------- | ------------------------ |
| join YC01..YC04  | [YC01, YC02, YC03, YC04]   | None                     |
| serve()          | [YC01, YC02, YC03]         | YC04 (đúng phải là YC01) |
| serve()          | [YC01, YC02]               | YC03 (đúng phải là YC02) |
| position("YC04") | [YC01, YC02]               | Lỗi `ValueError`         |

Thao tác làm sai thứ tự: `serve()`, vì `pop()` lấy phần tử **cuối** (người đến sau cùng).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

```python
def serve(self):
    if not self._items:
        return None
    return self._items.pop(0)
```

`pop(0)` có độ phức tạp **O(n)**, vì phải dồn n − 1 phần tử còn lại sang trái.

- 300 người: mỗi lượt dồn 299 phần tử, rất nhanh, dùng list là đủ.
- 200.000 người: mỗi lượt dồn 199.999 phần tử. Phục vụ hết hàng tốn khoảng 20 tỉ lần dồn (O(n²)). Khi đó nên dùng `collections.deque`, vì `popleft()` chỉ tốn O(1).

## 3. position: vì sao nhỏ hơn một; mã không có

- `index()` đếm từ 0, còn số thứ tự nói với khách đếm từ 1. Vì vậy phải cộng thêm 1.
- Mã không có trong hàng thì `index()` báo `ValueError`. Cần kiểm tra bằng `in` trước và trả `None`.

## 4. cancel

`remove()` báo `ValueError` khi mã không có trong hàng: chưa từng đặt, đã được phục vụ hoặc đã hủy. Sửa bằng cách kiểm tra `if code not in self._items: return False` trước khi xóa.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

Gọi n là số người trong hàng.

- `position`: xấu nhất khi mã đứng cuối. `in` xét n phần tử, `index` xét lại n phần tử, tổng **2n**. Mã không có thì xét n.
- `cancel`: xấu nhất khi mã đứng cuối. `in` xét n phần tử, `remove` xét lại n phần tử, tổng **2n**. Mã không có thì xét n. Mã đứng đầu thì tìm thấy ngay, nhưng `remove` phải dồn n − 1 phần tử.

Cả hai đều là **O(n)**.

## 6. Bộ dữ liệu thử

| Dữ liệu                                                                                        | Kết quả mong đợi     | Sau khi sửa |
| ---------------------------------------------------------------------------------------------- | -------------------- | ----------- |
| Hàng rỗng: `serve()`, `position("YC01")`, `cancel("YC01")`, `size()`                           | None, None, False, 0 | Đúng        |
| Hủy mã không có: hàng [YC01, YC02, YC03], `cancel("YC09")`, `size()`                           | False, 3             | Đúng        |
| Mã đứng đầu: hàng [YC01, YC02, YC03], `position("YC01")`, `cancel("YC01")`, `position("YC02")` | 1, True, 1           | Đúng        |
| Mã đứng cuối: hàng [YC01, YC02, YC03], `position("YC03")`, `cancel("YC03")`, `size()`          | 3, True, 2           | Đúng        |
