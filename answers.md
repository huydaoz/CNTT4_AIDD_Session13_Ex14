# Báo cáo Bài tập 14 - Session 13: Lời giao review dùng lại được cho cả nhóm

## 1. Lời giao một câu dùng lại được

> Hãy review toàn bộ dự án này theo đúng phạm vi, checklist, điều không được làm và mẫu báo cáo trong `docs/reviews/review-checklist.md`, chỉ liệt kê các phát hiện có kèm cách tái hiện và để trống cột phân loại.

---

## 2. Kết quả chạy trên hai dự án (ở hội thoại mới)

### Dự án 1: `starter-booking-app` (CNTT4_AIDD_Session13_Ex14)
- **Lệnh test**: `npm test` (`node --test`) -> **Pass 27/27 tests** (xem `evidence/test-results.txt`).
- **Số phát hiện**: 6 phát hiện (`F1`–`F6`), mỗi phát hiện đều có cách tái hiện và để trống cột phân loại.

### Dự án 2: `ai-trip-planner`
- **Lệnh test**: `cd frontend; npm test` -> **Pass 6/6 tests**; `cd backend; .\gradlew.bat test --no-daemon` -> **Fail** (không có `gradlew.bat` / `gradle` trong PATH).
- **Số phát hiện**: 4 phát hiện (`F1`–`F4`), mỗi phát hiện đều có cách tái hiện và để trống cột phân loại.

---

## 3. Bảng kiểm phát hiện & Tính tỉ lệ đúng

Kiểm tra 10 phát hiện (6 từ `starter-booking-app` + 4 từ `ai-trip-planner`):

| Dự án | ID | Phát hiện | Phân loại | Ghi chú kiểm chứng |
|---|---|---|---|---|
| `starter-booking-app` | F1 | Thiếu xác thực & kiểm tra quyền trên API thay đổi dữ liệu (`server/index.js:107-285`) | **Đúng** | Đúng thực tế: không có auth/owner check. |
| `starter-booking-app` | F2 | Nguy cơ race condition khi đặt đơn lẻ / đổi giờ (`server/index.js:135-141, 274-281`) | **Đúng** | Đúng thực tế: `clashStmt.get` và `INSERT`/`UPDATE` không nằm trong `BEGIN IMMEDIATE`. |
| `starter-booking-app` | F3 | Cho phép tạo lịch đặt trong quá khứ (`server/index.js:124-138`) | **Đúng** | Đúng thực tế: chỉ kiểm tra format ngày và giờ, không kiểm tra quá khứ. |
| `starter-booking-app` | F4 | Lỗi không được bắt trong async request handler (`server/index.js:76, 184-187`) | **Đúng** | Đúng thực tế: `throw error` trong `createServer(async ...)` không có `try/catch` tổng. |
| `starter-booking-app` | F5 | Frontend không xử lý lỗi khi tải danh sách phòng (`src/BookingForm.jsx:20-24`) | **Đúng** | Đúng thực tế: `fetch('/api/rooms')` thiếu kiểm tra `response.ok` và `.catch()`. |
| `starter-booking-app` | F6 | Đọc request body không giới hạn kích thước (`server/index.js:108-109, ...`) | **Đúng** | Đúng thực tế: `for await (const chunk of request) raw += chunk;` không giới hạn byte. |
| `ai-trip-planner` | F1 | Thiếu `@ExceptionHandler(Exception.class)` trong `GlobalExceptionHandler.java:16-76` | **Đúng** | Đúng thực tế: các lỗi runtime ngoài danh sách rơi vào `/error` mặc định. |
| `ai-trip-planner` | F2 | Cấu hình `permitAll()` cho `/api/v1/trips/**` và `/api/v1/trip-bucket/**` (`ApiSecurityConfiguration.java:81-83`) | **Đúng** | Đúng thực tế: mở `permitAll()` cho cả `POST/PUT/DELETE`. |
| `ai-trip-planner` | F3 | Escape không đầy đủ `data-name` trong `frontend/src/dashboard/pages/users.js:7` | **Đúng** | Đúng thực tế: chỉ replace `"` thay vì dùng `esc(...)`. |
| `ai-trip-planner` | F4 | Không thể chạy test backend bằng Gradle wrapper/CLI (`backend/`) | **Đúng** | Đúng thực tế: thiếu `gradlew.bat` và `gradle` trong PATH. |

- **Tỉ lệ đúng**: **10 / 10 = 100%** (trên tập 6 phát hiện của `starter-booking-app`: 6/6 = 100%).

---

## 4. Lỗi bỏ sót, cập nhật checklist và kết quả chạy lại

- **Lỗi bỏ sót tìm được khi tự kiểm tra**:
  Trong `PATCH /api/bookings/:id/reschedule` (`server/index.js:269-271`), server chỉ kiểm tra lịch *cũ* chưa bắt đầu (`isBookingNotStarted(existing, ...)`), nhưng **không kiểm tra `startTime` mới** có nằm trong quá khứ hay không. Nếu hôm nay là `15:00` và có lịch lúc `16:00-17:00`, người dùng vẫn có thể đổi giờ về `09:00-10:00` cùng ngày (đã qua).
- **Cập nhật `docs/reviews/review-checklist.md`**:
  Đã thêm mục kiểm tra vào phần **B. Kiểm tra đầu vào & Xử lý lỗi**:
  `- [ ] Các thao tác tạo mới hoặc đổi lịch (create/reschedule) phải kiểm tra thời gian mới không nằm trong quá khứ.`
- **Khác biệt sau khi chạy lại**:
  Ở lần chạy lại trên `starter-booking-app` với cùng lời giao một câu, agent đã phát hiện chính xác lỗi bỏ sót này tại **F2**: *"Đổi giờ lịch (`reschedule`) không kiểm tra giờ mới nằm trong quá khứ (`server/index.js:235-262`)"* kèm cách tái hiện cụ thể.
