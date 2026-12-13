# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `thiet-bi-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` |
| `npm run check` | `Kiểm tên: 4 chỗ sai.` (mã thoát 1, chưa đạt quy ước đặt tên) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` và `test/checkList.test.js` | Tên tệp phải viết thường nối bằng dấu gạch dưới, không viết camelCase (tin nhắn 6, 11) | Chạy `npm run check`: báo `Sai tên tệp: src/routes/checkList.js`, `test/checkList.test.js` |
| `GET /devices/checkList` | Đường dẫn route phải viết chữ thường nối bằng dấu gạch ngang, không viết hoa (tin nhắn 7, 11) | Chạy `npm run check`: báo `Sai đường dẫn route: GET /devices/checkList`; đọc `src/server.js` dòng 9 |
| `getCheckList` | Tên hàm xử lý route phải bắt đầu bằng `on` + việc (tin nhắn 8, 11) | Chạy `npm run check`: báo `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` dòng 18 |
| `cleanCode` trùng với `normalizeCode`, `codeOrder` trùng với `compareCode` | Phải dùng hàm có sẵn trong `src/lib/text.js` (`normalizeCode`, `compareCode`), không viết hàm mới trùng chức năng (tin nhắn 4, 10) | Đọc `src/routes/checkList.js` dòng 5–15 và `src/lib/text.js` dòng 4–14 |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` báo 11/11 qua nhưng `npm run check` báo 4 lỗi đặt tên (tên tệp, đường dẫn route, tên hàm xử lý) và agent viết lại 2 hàm `cleanCode`, `codeOrder` trùng chức năng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
