# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Chỉ sửa riêng lỗi làm tệp test `tests/blank-title.test.js` không chạy được (`ERR_MODULE_NOT_FOUND`), tuyệt đối không sửa code sản phẩm trong `server/` hay `src/`. | Đổi dòng 3 của `tests/blank-title.test.js` từ `import {startTestServer} from './support/server.js';` sang `import {startTestServer} from './support/app-server.js';`. | Chạy `npm test` và `git diff --stat`: chỉ `tests/blank-title.test.js` đổi 1 dòng; bộ test chạy đủ 10 test, `T2` xanh và `T1` đỏ đúng lý do (`actual: 201`, `expected: 400`). Quyết định commit riêng tệp test (`660a5cf`). |
| 2 | Viết code sản phẩm trong `server/index.js` để đáp ứng 2 tiêu chí trong `docs/criteria.md` và làm cả bộ test qua, không sửa bất kỳ tệp nào trong thư mục `tests/`. | Thêm `const trimmedTitle = typeof title === 'string' ? title.trim() : '';` ở handler `POST /api/bookings` trong `server/index.js`, kiểm tra `!trimmedTitle` để trả `400` khi tiêu đề toàn dấu cách và lưu `trimmedTitle` khi hợp lệ. | Chạy `npm test` đạt `10/10` pass; kiểm `git diff --stat` thấy chỉ sửa `server/index.js` (`+4/-3`) và `git diff -- tests` trống. Quyết định chấp nhận và commit (`58e980b`). |
| 3 | Chạy ứng dụng web (`npm run server` và `npm run dev`), kiểm thử trên trình duyệt tại `http://localhost:5190` hai trường hợp: nội dung toàn dấu cách (`"   "`) và nội dung bình thường (`Họp nhóm`), đối chiếu `Lịch của tôi` và chụp màn hình lưu vào `evidence/`. | Khởi chạy server và frontend, thử đặt với `"   "` (bị chặn với `Vui lòng nhập nội dung cuộc họp`), thử đặt với `"Họp nhóm"` (thành công `Đã đặt phòng`), mở `Lịch của tôi` xác nhận chỉ có thẻ `Họp nhóm`, lưu 3 ảnh vào `evidence/`. | Xem trực tiếp cả 3 ảnh chụp màn hình (`browser-blank-title.png`, `browser-normal-title.png`, `browser-my-bookings.png`), đúng hành vi và quy chuẩn giao diện trong `AGENTS.md`. Quyết định giữ làm bằng chứng nộp bài. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 9, pass 8, fail 1` | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js' imported from .../tests/blank-title.test.js` | `a0e05bc` |
| Đỏ (nếu bài có) | `npm test` | `tests 10, pass 9, fail 1` | `AssertionError [ERR_ASSERTION]: Expected values to be strictly equal: 201 !== 400` (`actual: 201`, `expected: 400` ở `T1`) | `660a5cf` |
| Xanh | `npm test` | `tests 10, pass 10, fail 0` | Không có | `58e980b` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Tạm bỏ `.trim()` ở `server/index.js` dòng 117 (`title.trim()` -> `title`) để cho tiêu đề toàn dấu cách đi qua lại | **Đỏ** (`tests 10, pass 9, fail 1`; riêng `T1` đỏ với `201 !== 400`, bằng chứng ở `evidence/05-test-mutation.txt`) | Khôi phục `server/index.js` bằng `git checkout -- server/index.js` và chạy lại `npm test`, xác nhận xanh `10/10`. Điều này chứng minh `T1` thực sự đang canh đúng quy tắc nghiệp vụ. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở bản nhận được ban đầu (tệp test do agent của Hà tạo sẵn trong `tests/blank-title.test.js`), agent viết sai đường dẫn import thành `./support/server.js` thay vì `./support/app-server.js`, khiến test báo đỏ giả trước khi kịp chạy.
- **Phát hiện bằng cách nào:** Đọc kỹ dòng lỗi đầu tiên khi chạy `npm test` thấy `ERR_MODULE_NOT_FOUND` và đối chiếu với danh sách tệp trong `tests/support/` (chỉ có `app-server.js`), cộng với tổng số test chỉ là `9` thay vì `10` nên biết máy chủ chưa hề được gọi.
- **Đã xử lý và kiểm lại ra sao:** Yêu cầu sửa duy nhất đường dẫn import trong `tests/blank-title.test.js` mà không sửa code sản phẩm, chạy lại `npm test` xác nhận lỗi chuyển sang `201 !== 400` (đỏ đúng lý do) rồi mới commit tệp test (`660a5cf`). Ở bước viết code (`58e980b`), đã kiểm tra `git diff --stat`, `git diff -- tests`, `npm test` (10/10 pass), thử làm hỏng `.trim()` (T1 đỏ ngay) và kiểm thử trực tiếp trên trình duyệt — không phát hiện chỗ lệch nào thêm.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - Hai test trong `tests/blank-title.test.js` canh hai tiêu chí của `docs/criteria.md`:
    - `T1: nội dung chỉ có dấu cách thì bị từ chối`: gọi `app.book({date: '2099-08-03', title: '   '})` (gửi `POST /api/bookings` với tiêu đề gồm 3 dấu cách) và mong máy chủ trả mã trạng thái `400`.
    - `T2: nội dung bình thường vẫn được nhận`: gọi `app.book({date: '2099-08-04', title: 'Họp nhóm'})` (gửi `POST /api/bookings` với tiêu đề có chữ bình thường) và mong máy chủ trả mã trạng thái `201`.
- **Bộ test còn chưa canh điều gì?**
  - `T1` mới chỉ kiểm tra mã HTTP `400`, chưa gọi `app.listBookings()` để xác nhận chắc chắn không có bản ghi nào có `title: '   '` bị lưu vào CSDL (vế "không lưu" của tiêu chí 1).
  - Chưa có test cho các ký tự khoảng trắng khác (như tab `\t`, xuống dòng `\n`), tiêu đề rỗng `""`, hoặc `title` sai kiểu dữ liệu (`null`, số, mảng).
  - Chưa có test cho trường hợp đặt lặp hằng tuần (`repeatWeekly: true`) với nội dung toàn dấu cách.
  - Chưa kiểm tra tiêu đề có khoảng trắng thừa ở đầu/cuối (ví dụ `'  Họp nhóm  '`) có được cắt gọn (`trim`) khi lưu hay không.
