# thiet-bi-api của nhóm chị Linh

## Lệnh
- Chạy API: `npm start`
- Kiểm đầy đủ (chạy test và kiểm tên, phải qua trước khi báo xong): `npm run check`
- Chỉ chạy test: `npm test`
- Kiểm tên riêng: `node scripts/kiem_ten.js`

## Cấu trúc thư mục
- `src/server.js`: bảng `routes`; route cố định đặt trước route có `:code`
- `src/routes/devices.js`: hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả phản hồi `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: đọc/ghi dữ liệu `readDevices`, `writeDevices`
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/kiem_ten.js`: script kiểm quy ước đặt tên tệp, route và hàm
- `test/`: chứa `test/devices.test.js`, `test/text.test.js`, dùng `startServer` trong `test/start_server.js`

## Quy ước code
- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới (ví dụ `device_store.js`, `devices.test.js`)
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang (ví dụ `/devices/:code/borrow`), không viết hoa
- Tên hàm xử lý route bắt đầu bằng `on` + việc (ví dụ `onListDevices`, `onGetDevice`)
- Chuẩn hóa mã, xếp mã dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết hàm mới
- Trả kết quả qua `reply` (`{ ok: true, data }`) và lỗi qua `replyError` (`{ ok: false, code, message }`)

## Không được làm
- Không sửa tay hay chạy thử làm ghi vào `data/devices.json` (vì là sổ mượn thật; test dùng `startServer` chép ra thư mục tạm)
- Không sửa `scripts/kiem_ten.js` cho qua lỗi (sai tên thì sửa lại mã theo đúng quy ước)
- Không cài thêm gói npm (dự án dùng Node thuần `node:http`)
- Không tự chạy `git commit` thay người giao việc (để Nam đọc diff rồi tự commit)
