# Quy ước dự án device-api

## Lệnh
- `npm start`: chạy API ở cổng mặc định 3000 (http://localhost:3000/devices).
- `npm run check`: chạy kiểm đầy đủ gồm bộ test và kiểm quy ước tên.
- `npm test`: chạy riêng bộ test.
- `node scripts/check_names.js`: chạy riêng kiểm quy ước tên tệp, đường dẫn route và hàm xử lý.

## Cấu trúc thư mục
- `src/server.js`: máy chủ `node:http` và bảng `routes` (route cố định đặt trước route có `:code`).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/lib/text.js`: hàm xử lý chữ dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm trả JSON thống nhất `reply`, `replyError` và `readBody`.
- `src/store/device_store.js`: đọc và ghi kho thiết bị (`readDevices`, `writeDevices`).
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý.
- `test/start_server.js`: chép `data/devices.json` ra thư mục tạm (`DEVICE_DATA`) và mở API cổng trống cho `test/devices.test.js`, `test/text.test.js`.

## Quy ước code
- Tên tệp trong `src/` và `test/` dùng chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow`, không viết hoa giữa chừng.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Khi chuẩn hóa mã, xếp mã (`LT-2` trước `LT-10`) hoặc so tên người phải gọi hàm có sẵn `normalizeCode`, `compareCode`, `sameName` ở `src/lib/text.js`, không viết lại hàm mới.
- Mọi route trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay `data/devices.json` hay gửi `POST` vào API đang chạy để thử (đây là sổ mượn thật của nhóm; test đã tự chép ra bản sao tạm qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` để vượt qua kiểm tra (đây là luật đặt tên chung của nhóm; báo sai thì phải sửa tên trong mã).
- Không cài thêm gói npm bằng `npm install` (dự án dùng Node thuần `node:http`, không dùng thư viện ngoài).
- Không tự chạy `git commit` hay `git add` (Nam đọc diff kiểm tra xong mới commit).
