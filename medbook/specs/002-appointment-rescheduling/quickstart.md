# Quickstart: Đổi lịch khám (Appointment Rescheduling — F02)

Hướng dẫn kiểm chứng đầu-cuối cho tính năng **F02 — Đổi lịch khám**, sử dụng nguyên ngăn xếp hiện có của MedBook (`Node.js 20`, `Express 4`, `PostgreSQL 16`, giao diện thuần ES Module) mà không thêm bất kỳ dependency runtime hay bước build mới nào.

---

## 0. Điều kiện tiên quyết & Thiết lập môi trường

### Khởi chạy toàn bộ ứng dụng để thao tác qua HTTP / Trình duyệt

```bash
docker compose up --build
```

Ứng dụng lắng nghe tại `http://localhost:4300`. Các tài khoản demo có sẵn (mật khẩu chung `demo123`, dùng mã `id` cho header `X-Demo-User-Id`):
- `X-Demo-User-Id: 1` — Bệnh nhân **Nguyễn Minh An** (`an@medbook.local`, `patientId = 1`)
- `X-Demo-User-Id: 3` — Bệnh nhân **Trần Hà Linh** (`linh@medbook.local`, `patientId = 2`)
- `X-Demo-User-Id: 4` — Bệnh nhân **Lê Quang Huy** (`huy@medbook.local`, `patientId = 3`)
- `X-Demo-User-Id: 2` — Nhân viên **Điều phối viên Mai** (`mai.staff@medbook.local`, vai trò `staff`)

> **Lưu ý lỗi nền `src/db/seed.js` (`HT-GAP-01`/`02`, ngoài phạm vi F02)**: `RS-FR-016` áp dụng cho migration/seed mới của F02 (`src/db/migrate.js`). File `src/db/seed.js` cũ vẫn giữ nguyên; nếu khởi động lại server với `reset: false` sau khi đã đổi lịch seed `id = 1` hoặc `2`, `seed.js` có thể ghi đè `appointments(1, 2)` gây xung đột `23505`.

> **Quy tắc bắt buộc khi chạy bộ kiểm thử tự động (`AGENTS.md` Quy tắc 4 & `HT-GAP-14`)**:  
> Luôn trỏ `DATABASE_URL` sang cơ sở dữ liệu kiểm thử `medbook_test` để không xóa dữ liệu của cơ sở dữ liệu `medbook` đang chạy:
> ```bash
> export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"
> ```

---

## 1. Kịch bản 1 — Bệnh nhân đổi lịch hợp lệ & Xem lịch sử (`US1` + `US4`)

1. **Tạo một khung giờ Tim mạch cách hiện tại trên 12 giờ** (ví dụ ngày mai `10:00–10:30` cho bác sĩ 1) và một khung giờ Tim mạch đích khác (ngày kia `14:00–14:30` cho bác sĩ 4 — cùng chuyên khoa Tim mạch, khác bác sĩ):
   - Nhân viên (`X-Demo-User-Id: 2`) gọi `POST /api/slots` hai lần để tạo hai khung giờ `slotA` và `slotB`:
   ```bash
   curl -s -X POST http://localhost:4300/api/slots \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 2" \
     -d '{"doctorId":1,"date":"<NGAY_MAI>","startTime":"10:00","endTime":"10:30"}'

   curl -s -X POST http://localhost:4300/api/slots \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 2" \
     -d '{"doctorId":4,"date":"<NGAY_KIA>","startTime":"14:00","endTime":"14:30"}'
   ```
2. **Bệnh nhân An đặt lịch vào `slotA`**:
   ```bash
   curl -s -X POST http://localhost:4300/api/appointments \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 1" \
     -d '{"slotId":<slotA>,"type":"in_person"}'
   ```
   ⇒ nhận `201` với `appointmentId`.
3. **Xem khung giờ gợi ý đổi lịch**:
   ```bash
   curl -s http://localhost:4300/api/appointments/<appointmentId>/reschedule-options \
     -H "X-Demo-User-Id: 1"
   ```
   ⇒ xác nhận `200`, `canReschedule: true`, `remainingReschedules: 1`, danh sách `slots` chứa `slotB` (cùng chuyên khoa Tim mạch) và không chứa slot của chuyên khoa khác.
4. **Thực hiện đổi lịch sang `slotB` kèm đổi hình thức sang `online` và nhập lý do**:
   ```bash
   curl -s -X POST http://localhost:4300/api/appointments/<appointmentId>/reschedule \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 1" \
     -d '{"newSlotId":<slotB>,"type":"online","reason":"Bận họp sáng mai"}'
   ```
   - **Kết quả kỳ vọng (`RS-AC-1.1`, `RS-AC-2.6`)**:
     - HTTP `200`, `data.id === <appointmentId>` (giữ nguyên mã lịch hẹn), `data.slotId === <slotB>`, `data.status === "booked"`, `data.type === "online"`, `data.rescheduleCount === 1`, `data.remainingReschedules === 0`.
     - `slotA` quay về `available` (xác nhận qua `GET /api/slots/available`), `slotB` chuyển sang `booked`.
5. **Xem lịch sử đổi lịch & kiểm tra quyền sở hữu (`RS-AC-4.1`, `RS-AC-4.3`)**:
   ```bash
   # Chủ sở hữu (An) hoặc nhân viên (Mai) → 200
   curl -s http://localhost:4300/api/appointments/<appointmentId>/reschedule-history \
     -H "X-Demo-User-Id: 1"

   # Bệnh nhân khác (Linh) → 403 {"error":"Không đủ quyền"}
   curl -s -i http://localhost:4300/api/appointments/<appointmentId>/reschedule-history \
     -H "X-Demo-User-Id: 3"
   ```
   - Với An (`X-Demo-User-Id: 1`) hoặc nhân viên Mai (`X-Demo-User-Id: 2`): HTTP `200`, `items.length === 1`, ghi đầy đủ `oldSlot` (`slotA`), `newSlot` (`slotB`), `oldStatus: "booked"`, `newStatus: "booked"`, `oldType: "in_person"`, `newType: "online"`, `performedBy.role: "patient"`, `reason: "Bận họp sáng mai"`.
   - Với bệnh nhân Linh (`X-Demo-User-Id: 3`): gọi cùng endpoint (hoặc gọi `POST .../reschedule`) ⇒ HTTP **`403`** `{"error": "Không đủ quyền"}`.

---

## 2. Kịch bản 2 — Nhân viên đổi hộ lịch `confirmed` → về `booked` & Giới hạn 1 lần (`US1` + `US2`)

1. Bệnh nhân Linh đặt một khung giờ hợp lệ (`> 12 giờ` tới); nhân viên Mai xác nhận lịch hẹn đó qua `POST /api/appointments/<id>/confirm` (`status` thành `"confirmed"`).
2. **Nhân viên Mai đổi lịch hộ Linh** sang một khung giờ trống khác cùng chuyên khoa:
   ```bash
   curl -s -X POST http://localhost:4300/api/appointments/<id>/reschedule \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 2" \
     -d '{"newSlotId":<slotNew>,"reason":"Bệnh nhân gọi điện xin dời giờ"}'
   ```
   - **Kết quả kỳ vọng (`RS-AC-1.7`, `RS-AC-1.9`)**: HTTP `200`, `data.status === "booked"` (quay về chờ xác nhận lại), `data.rescheduleCount === 1`, bản ghi lịch sử lưu `oldStatus: "confirmed"`, `newStatus: "booked"`, `performedBy.role: "staff"`.
3. **Thử đổi lần thứ 2** (bởi Linh hoặc bởi Mai):
   ```bash
   curl -s -i -X POST http://localhost:4300/api/appointments/<id>/reschedule \
     -H "Content-Type: application/json" -H "X-Demo-User-Id: 3" \
     -d '{"newSlotId":<slotAnother>}'
   ```
   ⇒ HTTP **`409`** `{"error": "Lịch hẹn đã hết lượt đổi"}` (`RS-AC-2.1`); dữ liệu slot và lịch sử không thay đổi (`RS-AC-4.2`).

---

## 3. Kịch bản 3 — Kiểm chứng các ràng buộc từ chối (`US2`)

Trên một lịch hẹn hợp lệ chưa từng đổi (`rescheduleCount = 0`), lần lượt kiểm chứng các trường hợp bị chặn (mọi trường hợp đều giữ nguyên khung giờ cũ ở `booked`, `rescheduleCount = 0`, `items = []`):
- **Dưới cutoff 12 giờ (`RS-AC-2.3`)**: lịch hẹn có khung giờ cũ bắt đầu sau `< 12 giờ` tính theo `Asia/Ho_Chi_Minh` (UTC+7) ⇒ `409 Chỉ được đổi lịch trước giờ khám ít nhất 12 giờ`.
- **Khung giờ đích ở quá khứ (`RS-AC-2.4`)**: `newSlotId` có `ngày + giờ bắt đầu <= hiện tại` theo `UTC+7` ⇒ `409 Không thể đổi sang khung giờ đã qua`.
- **Khác chuyên khoa (`RS-AC-2.6`)**: lịch hẹn đang ở Tim mạch nhưng `newSlotId` thuộc Da liễu ⇒ `409 Chỉ được đổi sang khung giờ trong cùng chuyên khoa`.
- **Chồng khoảng giờ (`RS-AC-2.5`)**: bệnh nhân đang có một lịch hẹn hoạt động khác cùng ngày có khoảng giờ giao với `newSlotId` ⇒ `409 Khung giờ mới trùng thời gian với lịch hẹn khác`.
- **Khung giờ đích đang giữ đề xuất danh sách chờ (`RS-AC-3.3`)**: `newSlotId` có `status = 'available'` nhưng đang có `appointment_offers` ở trạng thái `pending` ⇒ `409 Khung giờ đang được giữ cho danh sách chờ`, giữ nguyên đề xuất `pending` và không đổi lịch.
- **Đầu vào không hợp lệ (`RS-AC-1.8`)**: thiếu `newSlotId`, gửi `newSlotId: "abc"`, hoặc gửi `type: "vip"` ⇒ `400` kèm thông báo tiếng Việt ngắn gọn, không đổi âm thầm `type`, không lộ lỗi PostgreSQL.

---

## 4. Kịch bản 4 — Giải phóng khung giờ cũ kích hoạt Danh sách chờ (`US3`)

1. Nhân viên Mai thêm bệnh nhân Huy (`patientId: 3`) vào danh sách chờ chuyên khoa Tim mạch với mức ưu tiên `urgent` (`POST /api/waitlist`).
2. Bệnh nhân An đang có một lịch hẹn Tim mạch ở khung giờ `slotOld` (cách hiện tại `>= 12 giờ`, tức luôn thỏa lead time `>= 30 phút` của `FR-009`).
3. An thực hiện đổi lịch sang `slotNew` (`POST /api/appointments/<id>/reschedule`).
4. **Kết quả kỳ vọng (`RS-AC-3.2`)**:
   - Đổi lịch của An trả `200`, `slotNew` thành `booked`, `slotOld` về `available`.
   - Gọi `GET /api/my-offers` với tài khoản Huy (`X-Demo-User-Id: 4`) ⇒ tự động xuất hiện 1 đề xuất `status: "pending"` cho đúng `slotOld` với thời hạn phản hồi 15 phút.

---

## 5. Kịch bản 5 — Xác nhận trên Giao diện (`RS-AC-4.5`, `RS-AC-4.4`)

1. Mở `http://localhost:4300`, đăng nhập tài khoản bệnh nhân (`an@medbook.local`) và kiểm tra mục **Lịch của tôi**:
   - Mỗi lịch hẹn hiển thị huy hiệu lượt đổi (`0/1` hoặc `1/1`).
   - Bấm **Đổi lịch** trên lịch hẹn hợp lệ ⇒ hộp thoại chỉ liệt kê khung giờ trống cùng chuyên khoa ở tương lai, cho phép chọn giữ/đổi hình thức khám và nhập lý do (tùy chọn).
   - Sau khi xác nhận ⇒ hiện thông báo thành công tiếng Việt, lịch hẹn cập nhật sang khung giờ mới với trạng thái chờ xác nhận (`booked`), lượt đổi thành `1/1` và bấm **Lịch sử đổi** xem được chi tiết trước/sau.
2. Đăng nhập tài khoản nhân viên (`mai.staff@medbook.local`) và kiểm tra mục **Lịch hẹn**:
   - Nhân viên xem được lịch sử đổi lịch của mọi lịch hẹn và thực hiện được thao tác đổi lịch hộ cho các lịch hẹn còn đủ điều kiện.

---

## 6. Cổng kiểm thử tự động & Không hồi quy (Gate 2 / G1 / G5)

Chạy toàn bộ các lệnh kiểm chứng trên cơ sở dữ liệu `medbook_test`:

```bash
export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"

npm run lint
npm run db:migrate
npm run test:legacy
npm run test:regression
npm test
npm run test:trace
```

**Tiêu chí đạt**:
- `npm run lint`: 0 lỗi, 0 cảnh báo vi phạm quy tắc ESLint của dự án.
- `npm run test:legacy`: **14/14 test gốc** trong `tests/api.test.js` xanh 100% mà không sửa file.
- `npm run test:regression` & `npm run test:trace`: toàn bộ bộ test hồi quy 16 endpoint cũ xanh 100% và đạt cổng truy vết.
- `npm test`: toàn bộ test cũ + test `waitlist.test.js` + bộ test mới của F02 (`tests/reschedule.test.js`, bao phủ 100% `RS-AC-1.1`…`RS-AC-4.5`, test đồng thời `RS-AC-1.6` & `RS-AC-2.2`, test quyền sở hữu `403`, test hook Waitlist lỗi không làm hỏng kết quả đổi lịch) chạy xanh 100%.

## Tham khảo thiết kế

- Phân tích đánh đổi kiến trúc (Update in-place, Khóa chống deadlock, Clock/Timezone UTC+7): [`research.md`](./research.md)
- Lược đồ dữ liệu, ràng buộc DB và ánh xạ `RS-BR-01`…`RS-BR-14`: [`data-model.md`](./data-model.md)
- Đặc tả chi tiết 4 endpoint mới của F02: [`contracts/reschedule-api.md`](./contracts/reschedule-api.md)
