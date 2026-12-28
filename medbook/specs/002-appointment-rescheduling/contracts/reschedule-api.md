# Contract: Đổi lịch khám & Lịch sử đổi lịch (F02)

**Trạng thái**: Toàn bộ là endpoint **mới**, chỉ thêm vào — **tuyệt đối không sửa** request, response hay mã lỗi của bất kỳ endpoint nào trong 16 endpoint gốc (`HT-API-01`…`HT-API-16`) cũng như các endpoint của tính năng Danh sách chờ (`001-waitlist-management`) (Nguyên tắc I, G5, `RS-BR-13`).

**Router mới**: `src/routes/reschedules.routes.js`, mount tại `app.use("/api", rescheduleRoutes)` trong `server.js`.

## Quy ước chung

- **Xác thực**: Yêu cầu header `X-Demo-User-Id: <mã người dùng>` (`demoAuth`), giữ nguyên cơ chế xác thực demo hiện có (`401`: `Thiếu tài khoản demo` · `Tài khoản demo không hợp lệ` · `Không tìm thấy tài khoản demo`, theo `05-api.md`).
- **Phân quyền sở hữu**: Mọi kiểm tra quyền sở hữu dữ liệu (`patient` chỉ thao tác/xem trên lịch hẹn của chính mình; `staff` thao tác/xem trên mọi lịch hẹn) nằm ở **tầng service** (`rescheduleService`), trả `403 { "error": "Không đủ quyền" }` khi vi phạm (Nguyên tắc III, G3).
- **Định dạng phản hồi**:
  - Thành công: `{ "data": ... }` (`200 OK`).
  - Lỗi: `{ "error": "<thông báo tiếng Việt ngắn gọn>" }` — **không bao giờ** lộ câu lệnh SQL, tên bảng, tên ràng buộc hay stack trace (`RS-BR-14`, `HT-GAP-06`).
  - *Lưu ý kỹ thuật*: `express.json()` được gắn toàn cục ở `server.js`, nên riêng lỗi JSON sai cú pháp vẫn đi qua error handler toàn cục (giữ nguyên để không sửa hợp đồng 16 endpoint cũ).
- **Múi giờ chuẩn**: Mọi phép kiểm tra cutoff `12 giờ`, chặn khung giờ đích quá khứ, lọc khung giờ gợi ý từ tương lai và định dạng thời điểm đổi `rescheduledAt` (`YYYY-MM-DD HH:MM`) đều tính theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)** (`RS-BR-08`).

---

## 1. `POST /api/appointments/:id/reschedule` — **patient** (chủ sở hữu) hoặc **staff**

Đổi một lịch hẹn đang hoạt động (`booked` hoặc `confirmed`) sang khung giờ mới còn trống trong cùng chuyên khoa, cập nhật trực tiếp trên cùng bản ghi lịch hẹn, đưa trạng thái về `booked`, giải phóng khung giờ cũ về `available`, lưu 1 bản ghi lịch sử bất biến, và kích hoạt `offerService.triggerForSlot(oldSlotId)` ở tầng route sau khi giao dịch đã `COMMIT` (`RS-FR-001`…`RS-FR-011`).

### Tham số đường dẫn & Body

- Path param `:id`: số nguyên dương `INT4` chặt chẽ (`1 <= n <= 2147483647`) — mã lịch hẹn cần đổi. (Không cho phép chuỗi lai như `"1abc"` hoặc số vượt biên `INT4`.)
- JSON Body:

```json
{
  "newSlotId": 8,
  "type": "online",
  "reason": "Bận công tác buổi sáng"
}
```

| Trường | Kiểu | Bắt buộc | Quy tắc kiểm tra |
| --- | --- | :---: | --- |
| `newSlotId` | integer dương | **Có** | Thiếu/`null`/`""` ⇒ `400 Thiếu newSlotId`; không phải số nguyên dương ⇒ `400 Mã khung giờ không hợp lệ`; trùng `slotId` hiện tại ⇒ `400 Khung giờ mới phải khác khung giờ hiện tại` |
| `type` | `"in_person"` \| `"online"` | Không | Nếu bỏ qua (`undefined`/`null`) ⇒ giữ nguyên `type` hiện tại của lịch hẹn. Nếu truyền giá trị khác `"in_person"` và `"online"` ⇒ `400 Hình thức khám không hợp lệ` (không đổi âm thầm — `RS-BR-09`, `RS-AC-1.8`) |
| `reason` | string (`<= 500` ký tự) | Không | Nếu truyền không phải chuỗi hoặc sau `trim()` dài quá `500` ký tự ⇒ `400 Lý do đổi lịch không hợp lệ`. Chuỗi rỗng/chỉ khoảng trắng được chuẩn hóa thành `null` |

*(Lưu ý chống `HT-GAP-07`: mọi trường `id` hoặc `appointmentId` gửi kèm trong `req.body` đều bị bỏ qua; định danh lịch hẹn chỉ lấy từ `req.params.id`.)*

### Thành công (`200 OK`)

Trả về đối tượng lịch hẹn đã cập nhật (giữ nguyên `id`, `slotId` mới, `status: "booked"`, kèm thông tin lượt đổi và bản ghi lịch sử vừa tạo):

```json
{
  "data": {
    "id": 2,
    "patientId": 2,
    "patientName": "Trần Hà Linh",
    "patientPhone": "0901 000 002",
    "slotId": 8,
    "status": "booked",
    "type": "online",
    "createdAt": "2026-12-27 08:00",
    "doctorId": 4,
    "doctorName": "BS. Hoàng Anh Tuấn",
    "specialization": "Tim mạch",
    "room": "A-204",
    "date": "2026-12-28",
    "startTime": "15:30",
    "endTime": "16:00",
    "rescheduleCount": 1,
    "maxReschedules": 1,
    "remainingReschedules": 0,
    "lastReschedule": {
      "id": 1,
      "appointmentId": 2,
      "oldSlotId": 7,
      "newSlotId": 8,
      "oldStatus": "confirmed",
      "newStatus": "booked",
      "oldType": "online",
      "newType": "online",
      "performedByUserId": 3,
      "performedByName": "Trần Hà Linh",
      "performedByRole": "patient",
      "reason": "Bận công tác buổi sáng",
      "rescheduledAt": "2026-12-27 16:48"
    }
  }
}
```

### Bảng mã lỗi

| HTTP | Khi nào | Thông báo (`error`) | Truy vết |
| :---: | --- | --- | --- |
| `400` | `:id` không phải số nguyên dương | `Mã lịch hẹn không hợp lệ` | `RS-AC-1.8`, `RS-BR-14` |
| `400` | Thiếu `newSlotId` | `Thiếu newSlotId` | `RS-AC-1.8` |
| `400` | `newSlotId` không phải số nguyên dương | `Mã khung giờ không hợp lệ` | `RS-AC-1.8`, `RS-BR-14` |
| `400` | `newSlotId` trùng đúng `slotId` hiện tại của lịch hẹn | `Khung giờ mới phải khác khung giờ hiện tại` | `RS-AC-1.3`, `RS-BR-03` |
| `400` | `type` được gửi nhưng khác `"in_person"` và `"online"` | `Hình thức khám không hợp lệ` | `RS-AC-1.8`, `RS-BR-09` |
| `400` | `reason` không phải chuỗi hoặc dài quá 500 ký tự | `Lý do đổi lịch không hợp lệ` | `RS-AC-1.8`, `RS-BR-14` |
| `401` | Thiếu / sai / không tìm thấy `X-Demo-User-Id` | `Thiếu tài khoản demo` · `Tài khoản demo không hợp lệ` · `Không tìm thấy tài khoản demo` | `HT-BR-02` |
| `403` | Vai trò `patient` gọi trên lịch hẹn của bệnh nhân khác | `Không đủ quyền` | `RS-AC-1.4`, `RS-BR-01`, `G3` |
| `404` | Không tìm thấy lịch hẹn `:id` | `Không tìm thấy lịch hẹn` | `RS-BR-01` |
| `404` | Không tìm thấy khung giờ đích `newSlotId` | `Không tìm thấy khung giờ` | `RS-AC-1.2`, `RS-BR-03` |
| `409` | Lịch hẹn đang ở trạng thái `cancelled` | `Không thể đổi lịch hẹn đã hủy` | `RS-AC-1.5`, `RS-BR-02` |
| `409` | Lịch hẹn đã đổi đủ giới hạn 1 lần (`reschedule_count >= 1`) | `Lịch hẹn đã hết lượt đổi` | `RS-AC-2.1`, `RS-AC-2.2`, `RS-BR-04` |
| `409` | Giờ bắt đầu của khung giờ cũ còn dưới 12 giờ (`oldSlotStart - now < 12 giờ`, tính đến giây/mili-giây theo `UTC+7`) | `Chỉ được đổi lịch trước giờ khám ít nhất 12 giờ` | `RS-AC-2.3`, `RS-BR-08` |
| `409` | Khung giờ đích thuộc chuyên khoa khác với khung giờ hiện tại | `Chỉ được đổi sang khung giờ trong cùng chuyên khoa` | `RS-AC-2.6`, `RS-BR-07` |
| `409` | Khung giờ đích có giờ bắt đầu `<= hiện tại` (`newSlotStart <= now`, tính đến giây/mili-giây theo `UTC+7`) | `Không thể đổi sang khung giờ đã qua` | `RS-AC-2.4`, `RS-BR-08` |
| `409` | Khung giờ đích không còn ở trạng thái `available` (đã có lịch đặt hoặc bị nhân viên chặn giờ) | `Khung giờ không còn trống` | `RS-AC-1.2`, `RS-AC-1.6`, `RS-BR-03` |
| `409` | Khung giờ đích đang có đề xuất danh sách chờ ở trạng thái `pending` | `Khung giờ đang được giữ cho danh sách chờ` | `RS-AC-3.3`, `RS-BR-03` |
| `409` | Khung giờ đích chồng khoảng thời gian với lịch hoạt động khác của cùng bệnh nhân | `Khung giờ mới trùng thời gian với lịch hẹn khác` | `RS-AC-2.5`, `RS-BR-06` |
| `500` | Lỗi hệ thống bất ngờ ngoài dự kiến | `Lỗi máy chủ, vui lòng thử lại sau` | `RS-BR-14` |

---

## 2. `GET /api/appointments/:id/reschedule-history` — **patient** (chủ sở hữu) hoặc **staff**

Xem lịch sử đổi lịch và thông tin số lượt đổi đã dùng/còn lại của một lịch hẹn cụ thể (`RS-FR-012`, `RS-BR-12`, `RS-AC-4.1`…`RS-AC-4.4`).

### Thành công (`200 OK`)

```json
{
  "data": {
    "appointmentId": 2,
    "rescheduleCount": 1,
    "maxReschedules": 1,
    "remainingReschedules": 0,
    "canReschedule": false,
    "ineligibleReason": "Lịch hẹn đã hết lượt đổi",
    "items": [
      {
        "id": 1,
        "appointmentId": 2,
        "oldSlot": {
          "id": 7,
          "doctorId": 4,
          "doctorName": "BS. Hoàng Anh Tuấn",
          "specialization": "Tim mạch",
          "room": "A-204",
          "date": "2026-12-28",
          "startTime": "15:00",
          "endTime": "15:30"
        },
        "newSlot": {
          "id": 8,
          "doctorId": 4,
          "doctorName": "BS. Hoàng Anh Tuấn",
          "specialization": "Tim mạch",
          "room": "A-204",
          "date": "2026-12-28",
          "startTime": "15:30",
          "endTime": "16:00"
        },
        "oldStatus": "confirmed",
        "newStatus": "booked",
        "oldType": "online",
        "newType": "online",
        "performedBy": {
          "userId": 3,
          "name": "Trần Hà Linh",
          "role": "patient"
        },
        "reason": "Bận công tác buổi sáng",
        "rescheduledAt": "2026-12-27 16:48"
      }
    ]
  }
}
```

*(Khi lịch hẹn chưa từng đổi, `rescheduleCount: 0`, `remainingReschedules: 1`, `items: []`. Quy tắc ưu tiên và wording thống nhất của `ineligibleReason` dùng chung cho §2, §3 và §4: (1) `status === 'cancelled'` ⇒ `"Lịch hẹn đã bị hủy"`; (2) `reschedule_count >= 1` ⇒ `"Lịch hẹn đã hết lượt đổi"`; (3) `oldSlotStart - now < 12 giờ` theo `UTC+7` ⇒ `"Chỉ được đổi lịch trước giờ khám ít nhất 12 giờ"`; ngược lại `canReschedule: true`, `ineligibleReason: null`.)*

### Bảng mã lỗi

| HTTP | Khi nào | Thông báo (`error`) | Truy vết |
| :---: | --- | --- | --- |
| `400` | `:id` không phải số nguyên dương | `Mã lịch hẹn không hợp lệ` | `RS-BR-14` |
| `401` | Thiếu / sai / không tìm thấy `X-Demo-User-Id` | `Thiếu tài khoản demo` · `Tài khoản demo không hợp lệ` · `Không tìm thấy tài khoản demo` | `HT-BR-02` |
| `403` | Vai trò `patient` gọi trên lịch hẹn của bệnh nhân khác | `Không đủ quyền` | `RS-AC-4.3`, `RS-BR-12`, `G3` |
| `404` | Không tìm thấy lịch hẹn `:id` | `Không tìm thấy lịch hẹn` | `RS-BR-12` |
| `500` | Lỗi hệ thống bất ngờ ngoài dự kiến | `Lỗi máy chủ, vui lòng thử lại sau` | `RS-BR-14` |

---

## 3. `GET /api/appointments/:id/reschedule-options` — **patient** (chủ sở hữu) hoặc **staff**

Trả về danh sách các khung giờ còn trống hợp lệ để gợi ý cho hộp thoại/panel đổi lịch trên giao diện (`RS-FR-013`, `RS-AC-4.5`): chỉ lấy các slot `status = 'available'`, **không có đề xuất danh sách chờ ở trạng thái `pending`**, thuộc **cùng chuyên khoa** với slot hiện tại của lịch hẹn `:id`, khác `slotId` hiện tại, có thời điểm bắt đầu **ở tương lai** so với `clock.now()` theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)**, và **không chồng khoảng thời gian** với bất kỳ lịch `booked`/`confirmed` nào khác của bệnh nhân sở hữu lịch hẹn đó.

- Khi `canReschedule === false`, trả `slots: []` kèm `ineligibleReason` theo đúng thứ tự ưu tiên ở §2.
- Thứ tự sắp xếp `slots`: `ORDER BY s.date ASC, s.start_time ASC, d.name ASC`.
- Query param tùy chọn: `?date=YYYY-MM-DD` (kiểm tra ngày lịch hợp lệ qua `Date.UTC` round-trip, loại ngày không tồn tại như `2026-02-31`; sai ⇒ `400 Ngày lọc không hợp lệ`).

### Thành công (`200 OK`)

```json
{
  "data": {
    "appointmentId": 2,
    "specializationId": 1,
    "specialization": "Tim mạch",
    "currentSlotId": 7,
    "currentType": "online",
    "rescheduleCount": 0,
    "maxReschedules": 1,
    "remainingReschedules": 1,
    "canReschedule": true,
    "ineligibleReason": null,
    "slots": [
      {
        "id": 8,
        "doctorId": 4,
        "doctorName": "BS. Hoàng Anh Tuấn",
        "title": "Tư vấn Tim mạch",
        "room": "A-204",
        "specializationId": 1,
        "specialization": "Tim mạch",
        "date": "2026-12-28",
        "startTime": "15:30",
        "endTime": "16:00",
        "status": "available"
      }
    ]
  }
}
```

### Bảng mã lỗi

| HTTP | Khi nào | Thông báo (`error`) | Truy vết |
| :---: | --- | --- | --- |
| `400` | `:id` không phải số nguyên dương, hoặc `date` sai định dạng `YYYY-MM-DD` | `Mã lịch hẹn không hợp lệ` / `Ngày lọc không hợp lệ` | `RS-BR-14` |
| `401` | Thiếu / sai / không tìm thấy `X-Demo-User-Id` | `Thiếu tài khoản demo` · `Tài khoản demo không hợp lệ` · `Không tìm thấy tài khoản demo` | `HT-BR-02` |
| `403` | Vai trò `patient` gọi trên lịch hẹn của bệnh nhân khác | `Không đủ quyền` | `RS-BR-01`, `G3` |
| `404` | Không tìm thấy lịch hẹn `:id` | `Không tìm thấy lịch hẹn` | `RS-BR-01` |
| `500` | Lỗi hệ thống bất ngờ ngoài dự kiến | `Lỗi máy chủ, vui lòng thử lại sau` | `RS-BR-14` |

---

## 4. `GET /api/reschedule-summaries` — **patient** hoặc **staff**

Trả về danh sách tóm tắt lượt đổi (`0/1` hoặc `1/1`) và trạng thái có thể đổi (`canReschedule`, `ineligibleReason`) cho các lịch hẹn hiện hành trong một lượt gọi duy nhất, giúp giao diện hiển thị ngay huy hiệu lượt đổi và nút *Đổi lịch* / *Lịch sử đổi* bên cạnh từng lịch hẹn mà **không phải sửa đổi bất kỳ trường nào của `GET /api/my-appointments` (`HT-API-13`) hay `GET /api/appointments` (`HT-API-14`)** (Nguyên tắc I, G5, `spec.md` Assumptions).

- Với `patient`: chỉ trả tóm tắt của các lịch hẹn thuộc chính `req.user.patientId`.
- Với `staff`: trả tóm tắt của mọi lịch hẹn.
- Query param tùy chọn `?date=YYYY-MM-DD` được validate **thống nhất cho cả `patient` và `staff`** (kiểm tra ngày lịch hợp lệ qua `Date.UTC` round-trip; sai ⇒ `400 Ngày lọc không hợp lệ`).

### Thành công (`200 OK`)

```json
{
  "data": [
    {
      "appointmentId": 2,
      "rescheduleCount": 1,
      "maxReschedules": 1,
      "remainingReschedules": 0,
      "canReschedule": false,
      "ineligibleReason": "Lịch hẹn đã hết lượt đổi"
    },
    {
      "appointmentId": 5,
      "rescheduleCount": 0,
      "maxReschedules": 1,
      "remainingReschedules": 1,
      "canReschedule": true,
      "ineligibleReason": null
    }
  ]
}
```

### Bảng mã lỗi

| HTTP | Khi nào | Thông báo (`error`) | Truy vết |
| :---: | --- | --- | --- |
| `400` | `date` (với `staff`) sai định dạng `YYYY-MM-DD` | `Ngày lọc không hợp lệ` | `RS-BR-14` |
| `401` | Thiếu / sai / không tìm thấy `X-Demo-User-Id` | `Thiếu tài khoản demo` · `Tài khoản demo không hợp lệ` · `Không tìm thấy tài khoản demo` | `HT-BR-02` |
| `500` | Lỗi hệ thống bất ngờ ngoài dự kiến | `Lỗi máy chủ, vui lòng thử lại sau` | `RS-BR-14` |

---

## 5. Bảng tổng hợp Endpoint mới của F02

| Method | Đường dẫn | Ai gọi được | Kiểm tra quyền sở hữu ở Service | Ghi chú |
| :---: | --- | --- | :---: | --- |
| `POST` | `/api/appointments/:id/reschedule` | `patient`, `staff` | Có (`patient` sai chủ ⇒ `403`) | Giao dịch nguyên tử + hook `offerService.triggerForSlot(oldSlotId)` ở route sau commit |
| `GET` | `/api/appointments/:id/reschedule-history` | `patient`, `staff` | Có (`patient` sai chủ ⇒ `403`) | Lịch sử đổi lịch bất biến + bộ đếm lượt đổi |
| `GET` | `/api/appointments/:id/reschedule-options` | `patient`, `staff` | Có (`patient` sai chủ ⇒ `403`) | Khung giờ trống cùng chuyên khoa, tương lai theo `UTC+7`, không chồng giờ |
| `GET` | `/api/reschedule-summaries` | `patient`, `staff` | Lọc theo `patientId` ở service cho `patient` | Tóm tắt `0/1` / `1/1` cho danh sách lịch hẹn mà không đụng `HT-API-13`/`14` |
