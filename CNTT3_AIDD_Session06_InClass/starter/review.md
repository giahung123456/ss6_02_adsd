# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Chưa đạt (mã thoát 1): test 11/11 qua nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `_` (và tách tệp riêng thay vì đặt trong `src/routes/devices.js`) | Tin nhắn 6, 8 | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Đặt tên tệp test `test/checkList.test.js` viết hoa giữa chừng thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối bằng dấu `-` (ví dụ `/devices/check-list`) | Tin nhắn 7 | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`) và đọc `git diff` tại `src/server.js` |
| Đặt tên hàm xử lý route là `getCheckList` (không bắt đầu bằng `on`) và khai báo từ `src/routes/checkList.js` thay vì `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) và đọc `src/server.js`, `src/routes/checkList.js` |
| Viết mới hàm `cleanCode` (trong `src/routes/checkList.js`) trùng chức năng chuẩn hóa mã thiết bị với hàm đã có `normalizeCode` (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật đường dẫn và tên hàm ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, đối chiếu với `src/lib/text.js` và `git show 671b810` |
| Viết mới hàm `codeOrder` (trong `src/routes/checkList.js`) trùng chức năng xếp thứ tự mã (`LT-2` trước `LT-10`) với hàm đã có `compareCode` (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật đường dẫn ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, đối chiếu với `src/lib/text.js` và `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11 nhưng lệnh kiểm đầy đủ `npm run check` chưa đạt do 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). Ngoài ra, agent tự viết lại `cleanCode` và `codeOrder` trùng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`, nên cần trả lại để sửa đúng quy ước nhóm trước khi nhận.
