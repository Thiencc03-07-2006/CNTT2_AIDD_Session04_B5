# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Cao Chí Thiện
- Lớp: HN-KS24-CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (duyệt trước khi sửa tệp và chạy lệnh terminal)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | `9/9 tình huống đạt.` (không có tình huống hỏng; trước khi commit cuối đã kiểm tra hình thức `node kiem_khung.js YEU_CAU.md 5 7` đạt 12/12). |
| Diff | `git status --short`, `git diff --stat`, `git diff` | Agent đã đụng đúng 1 tệp: `todo.js` (`1 file changed, 18 insertions(+), 2 deletions(-)`). Chỉ thêm hàm `rename(args)`, đăng ký vào `commands` và cập nhật `Cách dùng`, không có tệp thừa hay code debug. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list`, `node todo.js rename abc "X"` | `rename 2` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` hiện `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`; `rename abc "X"` in `Số việc không hợp lệ: "abc".` ra stderr, thoát mã `1`, `todos.json` giữ nguyên. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Hai tệp khác nhau đúng như mong đợi ở dòng `#2` (PowerShell `>` lưu UTF-16LE nên `git diff --no-index` báo `Binary files ... differ`; đối chiếu trực tiếp nội dung hai tệp thấy `#1 [x] Đặt phòng họp` giữ nguyên, chỉ `#2 [ ] Gửi lịch demo` đổi thành `#2 [ ] Gửi lịch demo cho khách`). |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong hàm `rename(args)` và xử lý 4 trường hợp lỗi | Giữ | Đạt `9/9` trong `node kiem_tra.js`; chạy thật đổi đúng tên `#2`, giữ nguyên `#1` và trạng thái; `rename abc "X"` thoát mã `1` và không đổi `todos.json`. |
| Ba lệnh cũ (`add`, `list`, `done`) và phạm vi tệp sửa (`todo.js`) | Giữ | `git diff` không đụng các hàm cũ; `git status --short` chỉ có `M todo.js`, không có tệp thừa hay dòng debug. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không

## 4. Kết quả `git log --oneline`

```text
<commit mới nhất> Thêm lệnh rename
1055c6f Yêu cầu: lệnh rename
5c5d9f3 Điểm xuất phát
```
