# Yêu cầu cho lệnh `rename`

Họ tên: Cao Chí Thiện
Lớp: HN-KS24-CNTT2

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một công việc đã tồn tại.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal qua lệnh `node todo.js <lệnh> [tham số]`. Tệp chạy chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done` theo hợp đồng `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`, mỗi việc có `id` (số nguyên tăng dần từ 1, không đổi và không dùng lại), `title` (tên việc) và `done` (`false` là chưa xong `[ ]`, `true` là đã xong `[x]`). Trong `todo.js`, hàm `add(args)` ghép các phần tử sau tên lệnh bằng `args.join(' ').trim()`, còn khi lệnh không làm được thì app gọi `fail(message)` để in một dòng ra stderr, thoát với mã 1 và giữ nguyên dữ liệu.
Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi cấu trúc lưu trữ của `todos.json`. Lệnh `rename <số> <tên mới>` chỉ đổi `title` của đúng việc được chỉ định, giữ nguyên `id`, trạng thái `done` và các việc khác; tên mới có thể gồm nhiều từ kể cả khi không bọc dấu nháy; khi lỗi thì không làm thay đổi dữ liệu. Ba lệnh cũ (`add`, `list`, `done`) phải giữ nguyên hành vi và định dạng đầu ra như trước. Không tự ý thêm tính năng ngoài lệnh `rename`.
Tiêu chí hoàn thành:
- Đổi tên thành công: có việc #1 "Đặt phòng họp" đã xong (`[x]`), chạy `node todo.js rename 1 "Đặt phòng họp lớn"` in đúng `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`, rồi chạy `node todo.js list` hiển thị `#1 [x] Đặt phòng họp lớn` (giữ nguyên số và trạng thái xong).
- Tên mới nhiều từ không cần dấu nháy và không đụng việc khác: có việc #1 "A" và #2 "B", chạy `node todo.js rename 2 Gửi lịch demo`, rồi chạy `node todo.js list` hiển thị `#1 [ ] A` và `#2 [ ] Gửi lịch demo`.
- Số việc không hợp lệ: chạy `node todo.js rename abc "Tên mới"` in một dòng nêu rõ lý do số việc không hợp lệ ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Số việc không tồn tại: chạy `node todo.js rename 99 "Tên mới"` (khi không có việc #99) in một dòng nêu rõ lý do không tìm thấy công việc ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu tên mới: chạy `node todo.js rename 1` in một dòng nêu rõ lý do thiếu tên mới ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Tên mới rỗng: chạy `node todo.js rename 1 "   "` in một dòng nêu rõ lý do tên mới không được rỗng ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Các lệnh cũ: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js done 1` và `node todo.js list` vẫn hoạt động và in kết quả đúng như định dạng trong `HOP_DONG.md`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
