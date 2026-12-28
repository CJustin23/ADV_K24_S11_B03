# Bài 03 - Đỏ nhưng đỏ sai lý do (`ex03/app`)

## 1. Chạy `npm test` lần đầu (phân tích đỏ sai lý do)

- **Lệnh chạy:** `npm test` (tại commit gốc `a0e05bc`)
- **Kết quả tổng kết:** `tests 9`, `pass 8`, `fail 1` (bằng chứng: [`evidence/01-test-false-red.txt`](evidence/01-test-false-red.txt))
- **Dòng lỗi đầu tiên:**

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find module 'C:\Users\Admin\Downloads\S11 Bai03\ex03\app\tests\support\server.js' imported from C:\Users\Admin\Downloads\S11 Bai03\ex03\app\tests\blank-title.test.js
```

- **Trả lời: Máy chủ đã được gọi chưa?**
  - **Chưa.** Máy chủ hoàn toàn chưa được khởi động và chưa nhận bất kỳ request `POST /api/bookings` nào từ `tests/blank-title.test.js`.
  - **Lý do:** Node.js văng lỗi `ERR_MODULE_NOT_FOUND` ngay ở bước nạp module (dòng 3: `import {startTestServer} from './support/server.js';`, trong khi tệp thực tế là `./support/app-server.js`). Do nạp tệp thất bại nên hook `before()` không chạy và hai test case `T1`, `T2` thậm chí còn chưa được đăng ký (`tests 9` gồm 8 test của `booking-basics.test.js` + 1 lỗi mức tệp của `blank-title.test.js`).
  - **Kết luận:** Đây là **đỏ sai lý do** (lỗi đường dẫn import/môi trường test), chưa kiểm tra được hành vi của sản phẩm. Vì vậy nhận định của Hà ("đỏ rồi, cho viết code thôi") là sai; Nam có lý khi chưa đồng ý cho viết code.

---

## 2. Sửa riêng lỗi làm test không chạy được (không sửa code sản phẩm)

- Chỉ sửa đúng 1 dòng import trong `tests/blank-title.test.js`:
  - Trước: `import {startTestServer} from './support/server.js';`
  - Sau: `import {startTestServer} from './support/app-server.js';`
- Không sửa bất kỳ tệp nào trong `server/` hoặc `src/`.

---

## 3. Chạy lại `npm test` (đỏ đúng lý do) và commit riêng tệp test

- **Lệnh chạy:** `npm test`
- **Kết quả tổng kết:** `tests 10`, `pass 9`, `fail 1` (bằng chứng: [`evidence/02-test-true-red.txt`](evidence/02-test-true-red.txt))
  - `T2: nội dung bình thường vẫn được nhận`: **PASS (`✔`)**
  - `T1: nội dung chỉ có dấu cách thì bị từ chối`: **FAIL (`✖`)**
- **Dòng lỗi "nhận ... mong ...":**

```text
AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:

201 !== 400
  actual: 201,
  expected: 400,
```

  - Tức là test gửi `title: '   '` tới máy chủ thật: **nhận `201`, mong `400`** (máy chủ đang chấp nhận và lưu lịch có tiêu đề toàn dấu cách vì điều kiện `!title` xem `'   '` là truthy).
  - Đây mới là **đỏ đúng lý do** (đỏ vì hành vi nghiệp vụ trong `docs/criteria.md` còn thiếu).
- **Commit riêng tệp test:** `660a5cf` (`Fix import path in blank-title.test.js (red for missing behavior)`) — chỉ thay đổi `tests/blank-title.test.js` (`1 file changed, 1 insertion(+), 1 deletion(-)`).

---

## 4. Viết code để cả bộ test qua, không sửa tệp test

- **Thay đổi trong `server/index.js`:** Chuẩn hóa và kiểm tra `title` bằng `trim()` trước khi chấp nhận đặt phòng (`const trimmedTitle = typeof title === 'string' ? title.trim() : '';` và kiểm tra `!trimmedTitle`; nếu rỗng sau khi cắt khoảng trắng thì trả `400` với `{error: 'Thông tin chưa hợp lệ'}` và không lưu vào CSDL; khi hợp lệ thì lưu `trimmedTitle`).
- **Kết quả `npm test`:** `tests 10`, `pass 10`, `fail 0` (bằng chứng: [`evidence/03-test-green.txt`](evidence/03-test-green.txt)).
- **Kiểm tra bằng `git diff --stat` và `git diff -- tests` trước khi commit code** (bằng chứng: [`evidence/04-git-diff-stat.txt`](evidence/04-git-diff-stat.txt)):

```text
$ git diff --stat
 server/index.js | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)

$ git diff -- tests
(không có thay đổi nào trong thư mục tests/)
```

- **Commit code sản phẩm:** `58e980b` (`Reject whitespace-only booking title in server`).

---

## 5. Tổng hợp so sánh các mốc chạy test

| Giai đoạn | Máy chủ có được gọi ở `blank-title.test.js`? | Kết quả (`tests / pass / fail`) | Dòng lỗi chính | Phân loại | Commit |
|---|---|---|---|---|---|
| 1. Ban đầu | **Chưa** (văng lỗi lúc import) | `9 / 8 / 1` | `ERR_MODULE_NOT_FOUND: Cannot find module '.../tests/support/server.js'` | Đỏ sai lý do (lỗi môi trường/import) | `a0e05bc` |
| 2. Sau khi sửa import test | **Có** (gọi `POST /api/bookings`) | `10 / 9 / 1` | `201 !== 400` (nhận `201`, mong `400`) ở `T1` | Đỏ đúng lý do (thiếu hành vi nghiệp vụ) | `660a5cf` |
| 3. Sau khi sửa `server/index.js` | **Có** | `10 / 10 / 0` | Không có lỗi | Xanh (đạt đủ 2 tiêu chí trong `docs/criteria.md`) | `58e980b` |

---

## 6. Kiểm thử trên trình duyệt và ảnh chụp màn hình

Chạy ứng dụng web cục bộ (`npm run server` ở cổng `5191` và `npm run dev` ở `http://localhost:5190`) và kiểm thử trực tiếp trên màn hình `Đặt phòng` và `Lịch của tôi`:

| Kịch bản | Dữ liệu nhập | Kết quả trên trình duyệt | Ảnh chụp màn hình |
|---|---|---|---|
| 1. Nội dung toàn dấu cách | Phòng: `Phòng Sen`, Nội dung: `"   "` (3 dấu cách), Ngày: `16/12/2026`, Giờ: `09:00–10:00` | Bị từ chối, hiện thông báo lỗi màu đỏ: `Vui lòng nhập nội dung cuộc họp`, không tạo lịch mới | [`evidence/browser-blank-title.png`](evidence/browser-blank-title.png) |
| 2. Nội dung bình thường | Phòng: `Phòng Sen`, Nội dung: `Họp nhóm`, Ngày: `16/12/2026`, Giờ: `09:00–10:00` | Đặt thành công, hiện thông báo màu xanh: `Đã đặt phòng` | [`evidence/browser-normal-title.png`](evidence/browser-normal-title.png) |
| 3. Đối chiếu `Lịch của tôi` | Mở tab `Lịch của tôi` sau 2 thao tác trên | Hiện thẻ `Họp nhóm` (`Phòng Sen`, `16/12/2026 · 09:00–10:00`, `Đã đặt`); không có bản ghi nào có nội dung trống/dấu cách | [`evidence/browser-my-bookings.png`](evidence/browser-my-bookings.png) |

### Ảnh chụp màn hình bằng chứng

1. **Đặt phòng với nội dung toàn dấu cách (`"   "`) — bị từ chối:**

   ![Thử đặt phòng với nội dung toàn dấu cách](evidence/browser-blank-title.png)

2. **Đặt phòng với nội dung bình thường (`Họp nhóm`) — thành công:**

   ![Đặt phòng với nội dung bình thường](evidence/browser-normal-title.png)

3. **Kiểm tra danh sách trên `Lịch của tôi` — chỉ lưu lịch hợp lệ, không lưu lịch trống:**

   ![Danh sách lịch trên Lịch của tôi](evidence/browser-my-bookings.png)
