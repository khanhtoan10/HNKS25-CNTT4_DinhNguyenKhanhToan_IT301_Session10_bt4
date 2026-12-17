# Phân tích lỗi: nút Quay lại, Tiến tới

## 1. Chạy tay kịch bản (mã hiện tại)

Viết tắt: ĐT là Điện thoại, IP là iPhone 15, ỐL là Ốp lưng, SDP là Sạc dự phòng. Khởi đầu: đang xem Trang chủ, hai ngăn rỗng

- visit ĐT: đang xem ĐT; ngăn quay lại [Trang chủ]; ngăn tiến tới []
- visit IP: đang xem IP; ngăn quay lại [Trang chủ, ĐT]; ngăn tiến tới []
- visit ỐL: đang xem ỐL; ngăn quay lại [Trang chủ, ĐT, IP]; ngăn tiến tới []
- back lần 1: đang xem IP; ngăn quay lại [Trang chủ, ĐT]; ngăn tiến tới [ỐL].
- back lần 2: đang xem ĐT; ngăn quay lại [Trang chủ]; ngăn tiến tới [ỐL, IP]. In ra "iPhone 15 -> Điện thoại" (đúng)
- forward: đang xem IP; ngăn quay lại [Trang chủ]; ngăn tiến tới [ỐL]. In ra "iPhone 15" (đúng). Chỗ này ĐT (trang vừa rời đi) không được cất vào ngăn quay lại, nên bị mất
- back (dòng thứ tư): đang xem Trang chủ; ngăn quay lại []; ngăn tiến tới [ỐL, IP]. In ra "Trang chủ", sai (phải là Điện thoại)
- visit SDP: đang xem SDP; ngăn quay lại [Trang chủ]; ngăn tiến tới [ỐL, IP] (không bị xóa)
- forward: đang xem IP (lấy từ ngăn tiến tới cũ), sai (phải giữ SDP).
- back lần 1 trong vòng 4 lần: về Trang chủ, ngăn quay lại rỗng. Lần 2: `pop()` trên ngăn rỗng nên báo `IndexError`

Dòng thứ tư sai vì `forward` lấy trang từ ngăn tiến tới ra xem nhưng không cất trang đang xem (ĐT) vào ngăn quay lại, nên ngăn quay lại thiếu ĐT. Quay lại tiếp thì lấy được Trang chủ, bỏ qua ĐT

## 2. Sửa forward; chạy tay lại

Trong `forward`, nếu ngăn tiến tới còn trang thì phải cất trang đang xem vào ngăn quay lại rồi mới lấy trang từ ngăn tiến tới:

```python
if self._forward:
    self._back.append(self._current)
    self._current = self._forward.pop()
return self._current
```

Chạy tay lại (sau khi đã sửa cả `visit` và `back`):

- Sau visit 3 trang: đang xem ỐL; quay lại [Trang chủ, ĐT, IP]; tiến tới []
- back, back: đang xem ĐT; quay lại [Trang chủ]; tiến tới [ỐL, IP]
- forward: đang xem IP; quay lại [Trang chủ, ĐT]; tiến tới [ỐL]. In "iPhone 15"
- back (dòng thứ tư): đang xem ĐT; quay lại [Trang chủ]; tiến tới [ỐL, IP]. In "Điện thoại" (đúng)

## 3. Sửa visit

Mở trang mới rồi vẫn tiến tới được vì `visit` không xóa ngăn tiến tới, nên các trang đã quay lại vẫn nằm đó. Mở trang mới là rẽ sang hướng khác, nên phải xóa sạch ngăn tiến tới:

```python
self._back.append(self._current)
self._current = page
self._forward.clear()
```

Sau khi sửa: visit SDP thì ngăn tiến tới rỗng, bấm forward giữ nguyên SDP (đúng)

## 4. Sửa back

Quay lại ở Trang chủ báo lỗi vì ngăn quay lại rỗng mà vẫn gọi `pop()`, list Python báo `IndexError`. Theo đặc tả, hết trang thì giữ nguyên trang đang xem, không báo lỗi, cần kiểm tra ngăn quay lại trước, và chỉ cất trang vào ngăn tiến tới khi thật sự quay lại được:

```python
if self._back:
    self._forward.append(self._current)
    self._current = self._back.pop()
return self._current
```

## 5. So sánh với hoàn tác, làm lại

Mình chưa xem được mã của lớp DescriptionEditor, nên so sánh theo cách hoàn tác và làm lại thông thường (hai ngăn xếp, giống như đề bài nhắc):

- visit tương ứng với thao tác chỉnh sửa mới: cất trạng thái hiện tại vào ngăn hoàn tác và xóa sạch ngăn làm lại
- back tương ứng với hoàn tác (undo): cất trạng thái hiện tại vào ngăn làm lại, lấy trạng thái ở đỉnh ngăn hoàn tác
- forward tương ứng với làm lại (redo): cất trạng thái hiện tại vào ngăn hoàn tác, lấy trạng thái ở đỉnh ngăn làm lại
- Trang đang xem tương ứng với nội dung hiện tại; ngăn quay lại tương ứng với ngăn hoàn tác; ngăn tiến tới tương ứng với ngăn làm lại

## 6. Bộ dữ liệu thử

- Quay lại khi chưa mở trang nào: tạo trình duyệt ở "Home", gọi `back()`. Mong đợi: "Home" (giữ nguyên, không lỗi). Sau khi sửa: "Home"
- Tiến tới khi chưa quay lại: Home, mở A, gọi `forward()`. Mong đợi: "A" (giữ nguyên). Sau khi sửa: "A"
- Quay lại hết rồi tiến tới hết: Home, mở A, B, C; bấm `back()` 4 lần rồi `forward()` 4 lần. Mong đợi: lần lượt B, A, Home, Home rồi A, B, C, C. Sau khi sửa: đúng như v
- Mở trang mới xen giữa: Home, mở A, B; `back()` ra A; mở X; `forward()`, `back()`, `back()`. Mong đợi: A, rồi X (giữ nguyên, không nhảy về B), rồi A, rồi Home. Sau khi sửa: đúng như v

## 7. Big-O

- visit: O(1) cho phần `append`, cộng `clear()` trên ngăn tiến tới tốn O(k) với k là số trang đang nằm trong ngăn đó, mỗi trang chỉ bị xóa một lần sau khi đã được cất vào, nên tính trung bình cả chuỗi thao tác vẫn O(1) mỗi lần visit (khấu hao), trường hợp xấu nhất một lần visit là O(k)
- back: O(1) (`pop` và `append` ở cuối list đều O(1))
- forward: O(1)
