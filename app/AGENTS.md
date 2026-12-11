# Quy ước dự án

Mọi quy ước dưới đây đều gắn với tiêu chí và cách kiểm chứng cụ thể trên mã nguồn, dữ liệu `server/data.db` hoặc thao tác thực tế trên trình duyệt/API.

## 1. Giao diện & trải nghiệm người dùng

- **Màu sắc và hình khối đồng nhất (`src/styles.css`)**:
  - Màu nhấn chính `--primary: #b3121b` (hover `#910e15`), nền `--bg: #f6f8fa`, chữ chính `--text: #1f2328`, chữ phụ `--muted: #59636e`, viền `--border: #e2e4e9`.
  - Mọi `button`, `input`, `select` bo góc `8px`; các khối card/form (`.room-card`, `.booking-card`, `form`, `.empty-state`) nền `#ffffff`, bo góc `12px`.
  - *Kiểm tra*: Inspect Element trên `http://localhost:5190` thấy nút chính (`.btn-primary`, `.nav-btn.active`) có nền `rgb(179, 18, 27)` và `border-radius: 8px`.
- **Hiển thị danh sách dạng thẻ và đúng định dạng ngày/giờ**:
  - Màn hình `Phòng họp` (`Rooms.jsx`) và `Lịch của tôi` (`MyBookings.jsx`) dùng thẻ (`.room-card`, `.booking-card`), không dùng `<table>`.
  - Ngày hiển thị dạng `"<Thứ>, DD/MM"` (ví dụ: `"Thứ Hai, 14/12"`); giờ hiển thị `"HH:MM–HH:MM"` dùng dấu gạch nối `–` (ví dụ: `"09:00–10:00"`).
  - *Kiểm tra*: Mở `Lịch của tôi`, kiểm tra DOM không có thẻ `<table>` và chuỗi thời gian khớp mẫu `"Thứ ..., dd/mm · HH:MM–HH:MM"`.
- **Trạng thái tải, rỗng và lỗi**:
  - Đang tải hiển thị `.status-text`; lỗi API hiển thị `.error-text`; danh sách rỗng hiển thị `.empty-state` kèm nút `Đặt phòng`.
  - *Kiểm tra*: Tắt server `5191` rồi tải lại trang `http://localhost:5190`, màn hình phải hiện thông báo lỗi `.error-text` thay vì trang trắng.
- **Xác nhận hủy trực tiếp trên thẻ**:
  - Không dùng `window.confirm()` hay `alert()`. Khi bấm `Hủy lịch` trên `.booking-card`, hiển thị 2 nút `Chắc chắn hủy` và `Giữ lại` ngay trên thẻ đó; khóa (`disabled`) cả 2 nút trong lúc đang gửi request.
  - *Kiểm tra*: Bấm `Hủy lịch` trên UI, xác nhận không có hộp thoại trình duyệt bật lên và 2 nút xác nhận xuất hiện ngay trên thẻ.

## 2. Dữ liệu & tính toàn vẹn (`server/db.js`, `server/index.js`)

- **Lưu trữ bền vững trong SQLite**:
  - Dữ liệu `rooms` và `bookings` lưu trong `server/data.db`, không giữ trạng thái chỉ trong bộ nhớ RAM.
  - *Kiểm tra*: Tạo hoặc hủy một lịch, khởi động lại `npm run server` và chạy `npm run show:bookings` xác nhận dữ liệu vẫn được giữ nguyên.
- **Kiểm tra dữ liệu đầu vào khi đặt phòng (`POST /api/bookings`)**:
  - Bắt buộc đủ 6 trường (`roomId`, `owner`, `title`, `date`, `startTime`, `endTime`) và `endTime > startTime`.
  - *Kiểm tra*: Gửi `POST /api/bookings` thiếu `title` hoặc đặt `endTime <= startTime` phải nhận HTTP `400` và số dòng trong `bookings` không tăng.
- **Chống đặt trùng khung giờ đang hiệu lực**:
  - Từ chối đặt nếu cùng `room_id`, cùng `date`, có lịch đang hiệu lực (`status = 'confirmed'`) giao khoảng thời gian (`start_time < endTime AND end_time > startTime`).
  - *Kiểm tra*: Gửi 2 request `POST /api/bookings` trùng phòng/ngày/giờ khi lịch thứ nhất chưa hủy; request thứ 2 phải nhận HTTP `409` và bảng `bookings` chỉ có 1 bản ghi cho khung giờ đó.

## 3. Chuẩn API & xử lý lỗi (`server/index.js`)

- **Định dạng và endpoint chuẩn REST**:
  - Mọi phản hồi API trả về JSON với header `content-type: application/json; charset=utf-8`.
  - `GET /api/rooms` → `200`, mảng danh sách phòng.
  - `GET /api/bookings` (hỗ trợ `?owner=<tên>`) → `200`, mảng lịch đang hiệu lực (`status = 'confirmed'`, không gồm lịch đã hủy) sắp xếp `date ASC, start_time ASC`, mỗi phần tử có đủ `id`, `roomId`, `roomName`, `owner`, `title`, `date`, `startTime`, `endTime`, `status`, `cancelledAt`.
  - `POST /api/bookings` → `201` `{ ok: true }` khi tạo lịch thành công.
  - *Kiểm tra*: Gọi các endpoint bằng `curl` hoặc DevTools Network, kiểm tra đúng HTTP status code, header `Content-Type` và đủ trường JSON.
- **Mã lỗi HTTP rõ ràng**:
  - `400`: Body JSON hỏng hoặc dữ liệu đầu vào không hợp lệ (`{ error: "Thông tin chưa hợp lệ" }`).
  - `404`: Route không tồn tại hoặc `id` lịch không có trong DB (`{ error: "Không tìm thấy" }`).
  - `409`: Xung đột lịch đặt phòng hoặc xung đột trạng thái thao tác (`{ error: "..." }`).
  - *Kiểm tra*: Gửi request JSON sai cú pháp (nhận `400`), truy cập `id = 999999` (nhận `404`), đặt trùng giờ (nhận `409`).

## 4. Chức năng hủy lịch đặt phòng

1. **Xử lý dữ liệu khi hủy lịch (Hủy mềm / Soft delete)**:
   - Bảng `bookings` có cột `status TEXT NOT NULL DEFAULT 'confirmed'` và `cancelled_at TEXT` (mặc định `NULL`).
   - Khi hủy lịch, cập nhật `status = 'cancelled'` và `cancelled_at` theo thời điểm ISO 8601 hiện tại (`UPDATE bookings SET status = 'cancelled', cancelled_at = ? WHERE id = ?`).
   - **Không** dùng `DELETE FROM bookings`; giữ nguyên toàn bộ `id`, `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`.
   - *Kiểm tra*:
     - Chạy `npm run show:bookings` trước và sau khi hủy một lịch để xác nhận bản ghi vẫn còn trong bảng `bookings` với các cột hiện có (`id`, `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`) được giữ nguyên (lưu ý: kết quả hiện tại của `npm run show:bookings` chỉ hiển thị các cột đang có trong DB, chưa hiển thị `status` và `cancelled_at`).
     - Kiểm tra hai trường `status = 'cancelled'` và `cancelled_at` khác `NULL` bằng cách truy vấn trực tiếp `server/data.db` (`PRAGMA table_info(bookings);` và `SELECT id, status, cancelled_at FROM bookings WHERE id = <id>;`) và đối chiếu JSON trả về từ API `PATCH /api/bookings/<id>/cancel` sau khi tính năng được triển khai.

2. **API sử dụng để hủy lịch**:
   - Sử dụng endpoint `PATCH /api/bookings/:id/cancel` (không dùng `DELETE` xóa cứng bản ghi).
   - Nếu `id` tồn tại và đang có `status = 'confirmed'`: cập nhật trạng thái sang `'cancelled'` và trả HTTP `200` với JSON `{ ok: true, id, status: "cancelled", cancelledAt }`.
   - Nếu `id` không tồn tại: trả HTTP `404` với `{ error: "Không tìm thấy" }`.
   - Nếu lịch đã ở trạng thái `'cancelled'` trước đó: trả HTTP `409` với `{ error: "Lịch đã được hủy trước đó" }` và không thay đổi `cancelled_at`.
   - *Kiểm tra*:
     - Bấm `Chắc chắn hủy` trên UI, kiểm tra tab Network thấy request `PATCH /api/bookings/<id>/cancel` trả HTTP `200`.
     - Gọi `PATCH /api/bookings/999999/cancel` nhận `404`; gọi lại `PATCH /api/bookings/<id>/cancel` lần thứ 2 trên lịch đã hủy nhận `409`.

3. **Hiển thị lịch đã hủy trong danh sách (`MyBookings.jsx`)**:
   - Lịch đã hủy (`status = 'cancelled'`) không xuất hiện trong danh sách `Lịch của tôi`, cả ngay sau khi bấm hủy lẫn sau khi tải lại trang.
   - Bản ghi lịch đã hủy vẫn phải tồn tại nguyên vẹn trong bảng `bookings` của `server/data.db` (không bị xóa khỏi database).
   - *Kiểm tra*:
     - Trên UI `Lịch của tôi`, hủy 1 lịch → thẻ lịch đó biến mất khỏi danh sách; nhấn F5 tải lại trang → lịch đã hủy vẫn không xuất hiện lại trên danh sách.
     - Chạy `npm run show:bookings` (hoặc truy vấn `server/data.db`) để xác nhận bản ghi của lịch vừa hủy vẫn tồn tại trong database.

4. **Khả năng đặt lại khung giờ của lịch đã hủy**:
   - Truy vấn kiểm tra trùng giờ trong `POST /api/bookings` chỉ xét các bản ghi có `status = 'confirmed'` (bỏ qua mọi bản ghi `status = 'cancelled'`).
   - Sau khi hủy một lịch ở phòng `R`, ngày `D`, khung giờ `T1–T2`, người dùng đặt lại phòng `R`, ngày `D`, khung giờ `T1–T2` (hoặc khung giờ giao với `T1–T2`) phải thành công và tạo một bản ghi mới (`status = 'confirmed'`), không ghi đè bản ghi `'cancelled'` cũ.
   - *Kiểm tra*:
     - Đặt trùng khung giờ khi lịch cũ đang `'confirmed'` → API trả `409`.
     - Hủy lịch cũ (`PATCH /api/bookings/<id>/cancel`) → API trả `200`.
     - Đặt lại đúng phòng/ngày/giờ đó (`POST /api/bookings`) → API trả `201` (`{ ok: true }`), giao diện hiện `"Đã đặt phòng"`.
     - Chạy `npm run show:bookings` để xác nhận có cả 2 dòng bản ghi (bản ghi cũ không bị ghi đè và bản ghi mới vừa tạo), và truy vấn trực tiếp `server/data.db` (`SELECT id, status, cancelled_at FROM bookings`) để xác nhận trạng thái tương ứng (`'cancelled'` và `'confirmed'`).

## 5. Cấu trúc mã nguồn & kiểm tra build

- **Phân tách trách nhiệm rõ ràng**:
  - Frontend (`src/`): tách theo từng màn hình (`main.jsx`, `Rooms.jsx`, `BookingForm.jsx`, `MyBookings.jsx`); mọi quy tắc CSS tập trung trong `src/styles.css`, không viết CSS inline (`style={...}`).
  - Backend (`server/`): `server/db.js` chỉ quản lý kết nối/schema/seed SQLite; `server/index.js` xử lý định tuyến HTTP và dùng hàm dùng chung `send`, `readJson`.
  - *Kiểm tra*: Chạy `npm run build` trong thư mục `ex02/app` kết thúc với exit code `0`, không có lỗi cú pháp hoặc import hỏng; kiểm tra `src/` không có thuộc tính `style={`.
