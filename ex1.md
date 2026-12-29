# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: ...
Lớp: CNTT3

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Khi `foldText` không hạ chữ thường, không bỏ dấu, không đổi `Đ` thành `d`, hoặc chuỗi rỗng `''` không trả về `''`. |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` đóng lời gọi `assert.equal(...)` ở test 1 (`'Đặt phòng họp tầng 3'`). | Khi `foldText` không đổi chữ `Đ` (hoa) hoặc `đ` (thường ở giữa câu) thành `d`, hoặc không hạ chữ thường/bỏ dấu. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn require từ `'../data/task.json'` thành `'../data/tasks.json'`. | Khi `foldText` không bỏ dấu, không hạ chữ thường (tên việc #1) hoặc không đổi `Đ` thành `d` (tên việc #4) trên dữ liệu thật. |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (gọi `cleanTitle` có sẵn thay vì `foldText`) | Đổi require sang `foldText` từ `'../src/utils/text'`; gọi `foldText` ở cả hai test với kết quả mong đợi viết tay `'dang nhap'` và `''`. | Khi `foldText` không bỏ khoảng trắng thừa đầu/cuối hoặc không gộp khoảng trắng giữa, không bỏ dấu/đổi `đ` thành `d`, hoặc chuỗi chỉ khoảng trắng không trả về `''`. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` ở test 1 bằng `assert.equal(foldText('Sửa lỗi đăng nhập'), 'sua loi dang nhap')`; thay `assert.ok(...)` ở test 2 bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan')`. | Khi `foldText` không bỏ dấu tiếng Việt, không đổi `đ` thành `d` (test 1), hoặc không chuyển chữ hoa có dấu thành chữ thường không dấu (test 2). |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì trước đó nó chỉ đỏ do thiếu tệp `../src/utils/text`, còn thân test chưa hề kiểm giá trị trả về (test 1 chỉ `console.log` không có `assert`, test 2 chỉ dùng `assert.ok` nên sẽ xanh với mọi chuỗi khác rỗng dù `foldText` làm sai).

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
