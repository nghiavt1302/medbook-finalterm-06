# Phase 1 Data Model: Đổi lịch khám (Appointment Rescheduling — F02)

**Nguồn**: `specs/002-appointment-rescheduling/spec.md` (Key Entities, `RS-FR-001`…`RS-FR-016`, `RS-BR-01`…`RS-BR-14`), `research.md` §1–§3, và cấu trúc dữ liệu hiện có tại `src/db/migrate.js` + `context/boi-canh-chung/04-du-lieu.md`.

Toàn bộ thay đổi lược đồ là **bổ sung thuần túy (additive) và chạy lại được nhiều lần (idempotent)** trong `src/db/migrate.js`, không sửa hay ghi đè dữ liệu người dùng, không động tới `src/db/seed.js` (`RS-FR-016`, `HT-GAP-01`, `HT-GAP-02`).

---

## 1. Mở rộng bảng `appointments` (In-place Reschedule Counter)

Bảng `appointments` hiện có giữ nguyên toàn bộ các cột cũ (`id`, `patient_id`, `slot_id`, `status`, `type`, `created_at`) và chỉ bổ sung **1 cột đếm số lần đổi**:

| Cột | Kiểu | Null | Mặc định | Ghi chú |
| --- | --- | :---: | --- | --- |
| `id` | serial | ✗ | PK | Giữ nguyên mã lịch hẹn khi đổi lịch (`RS-BR-09`) |
| `patient_id` | integer | ✗ | — | FK → `patients(id)` *(đã có)* |
| `slot_id` | integer | ✗ | — | FK → `slots(id)` — được cập nhật sang `new_slot_id` khi đổi lịch (`RS-BR-09`) |
| `status` | varchar(20) | ✗ | `'booked'` | CHECK `in ('booked', 'confirmed', 'cancelled')` *(đã có)*; sau đổi lịch luôn chuyển/giữ ở `'booked'` (`RS-BR-02`) |
| `type` | varchar(20) | ✗ | `'in_person'` | CHECK `in ('in_person', 'online')` *(đã có)*; giữ nguyên hoặc cập nhật khi đổi lịch (`RS-BR-09`) |
| `created_at` | timestamptz | ✗ | `now()` | *(đã có, không đổi khi đổi lịch)* |
| **`reschedule_count`** *(MỚI)* | integer | ✗ | `0` | Số lần lịch hẹn đã được đổi (tính chung cả bệnh nhân và nhân viên `staff`); ràng buộc `CHECK (reschedule_count >= 0 AND reschedule_count <= 1)` (`RS-BR-04`) |

> **Bảo toàn hợp đồng 16 endpoint cũ (Nguyên tắc I, G5):** Hàm `appointmentSelect` trong `src/repositories/appointmentRepository.js` chỉ liệt kê tường minh các cột cũ (`a.id`, `a.patient_id`, `a.slot_id`, `a.status`, `a.type`, `a.created_at`...) mà không dùng `SELECT *`. Do đó, việc thêm cột `reschedule_count DEFAULT 0` không làm thay đổi bất kỳ trường nào trong JSON response của `HT-API-12`…`HT-API-16`.

**Ràng buộc ở mức cơ sở dữ liệu trên `appointments`**:
- `one_active_appointment_per_slot` *(đã có)*: `UNIQUE INDEX ON appointments(slot_id) WHERE status IN ('booked', 'confirmed')` — lớp phòng thủ cuối đảm bảo khung giờ đích không bao giờ có quá một lịch hẹn đang hoạt động (`RS-BR-03`, `HT-BR-07`).
- `appointments_reschedule_count_check` *(mới, tạo idempotent qua khối `DO $$` kiểm tra `pg_constraint`)*: `CHECK (reschedule_count >= 0 AND reschedule_count <= 1)` — ngăn bộ đếm vượt quá `1` hoặc âm ở mọi đường ghi.

---

## 2. Bảng mới `appointment_reschedule_history` — Lịch sử đổi lịch bất biến

Mỗi bản ghi đại diện cho đúng **một lần đổi lịch thành công** (`RS-FR-011`, `RS-BR-10`). Bảng này theo mô hình **append-only** (chỉ `INSERT` trong giao dịch đổi lịch thành công; không có bất kỳ câu lệnh `UPDATE` hay `DELETE` nào trong ứng dụng).

| Cột | Kiểu | Null | Ghi chú |
| --- | --- | :---: | --- |
| `id` | serial | ✗ | PK |
| `appointment_id` | integer | ✗ | FK → `appointments(id)` — lịch hẹn được đổi |
| `old_slot_id` | integer | ✗ | FK → `slots(id)` — khung giờ trước khi đổi |
| `new_slot_id` | integer | ✗ | FK → `slots(id)` — khung giờ sau khi đổi; `CHECK (old_slot_id <> new_slot_id)` |
| `old_status` | varchar(20) | ✗ | CHECK `in ('booked', 'confirmed')` — trạng thái trước khi đổi (`RS-AC-1.7`, `RS-AC-4.1`) |
| `new_status` | varchar(20) | ✗ | CHECK `= 'booked'` — trạng thái ngay sau khi đổi (`RS-BR-02`) |
| `old_type` | varchar(20) | ✗ | CHECK `in ('in_person', 'online')` — hình thức khám trước khi đổi |
| `new_type` | varchar(20) | ✗ | CHECK `in ('in_person', 'online')` — hình thức khám sau khi đổi |
| `performed_by_user_id` | integer | ✗ | FK → `users(id)` — tài khoản thực hiện đổi lịch (bệnh nhân hoặc `staff`) |
| `performed_by_role` | varchar(20) | ✗ | CHECK `in ('patient', 'staff')` — snapshot vai trò người thực hiện tại thời điểm đổi |
| `reason` | varchar(500) | ✓ | Lý do đổi lịch do người dùng nhập (không bắt buộc; chuỗi rỗng chuẩn hóa về `null`) (`RS-BR-10`) |
| `created_at` | timestamptz | ✗ | Mặc định `now()` (hoặc mốc `clock.now()` truyền từ service) — thời điểm hoàn tất đổi lịch |

**Unique Index phòng thủ cuối (Nguyên tắc V & VIII)**:

```text
create unique index if not exists one_reschedule_per_appointment
  on appointment_reschedule_history (appointment_id);
```

*Vì quy tắc `RS-BR-04` giới hạn tối đa **1 lần đổi cho mỗi lịch hẹn** (tính chung cả bệnh nhân và `staff`), `one_reschedule_per_appointment` đóng vai trò chỉ mục duy nhất (unique index) ở tầng PostgreSQL bảo vệ trực tiếp ràng buộc sống còn này: ngay cả nếu có lỗi logic ở tầng trên cố ghi lần đổi thứ hai cho cùng `appointment_id`, PostgreSQL sẽ chặn bằng lỗi `23505` và giao dịch bị hoàn tác toàn bộ.*

---

## 3. Sơ đồ quan hệ dữ liệu (ER Diagram)

```mermaid
erDiagram
    PATIENTS ||--o{ APPOINTMENTS : "sở hữu"
    SLOTS ||--o{ APPOINTMENTS : "khung giờ hiện tại (slot_id)"
    APPOINTMENTS ||--o| APPOINTMENT_RESCHEDULE_HISTORY : "tối đa 1 lần đổi (unique appointment_id)"
    SLOTS ||--o{ APPOINTMENT_RESCHEDULE_HISTORY : "old_slot_id (giải phóng về available)"
    SLOTS ||--o{ APPOINTMENT_RESCHEDULE_HISTORY : "new_slot_id (chiếm sang booked)"
    USERS ||--o{ APPOINTMENT_RESCHEDULE_HISTORY : "performed_by_user_id (patient / staff)"
    DOCTORS ||--o{ SLOTS : "lịch làm việc"
    SPECIALIZATIONS ||--o{ DOCTORS : "chuyên khoa"
    SLOTS ||--o{ APPOINTMENT_OFFERS : "Waitlist đề xuất cho old_slot_id sau commit"
```

---

## 4. Vòng đời trạng thái Lịch hẹn & Khung giờ khi có F02

### Trạng thái Lịch hẹn (`appointments.status` & `reschedule_count`)

```mermaid
stateDiagram-v2
    [*] --> booked_0 : Đặt lịch trực tiếp / Đồng ý đề xuất Waitlist (count = 0)
    booked_0 --> confirmed_0 : Staff xác nhận (count = 0)
    booked_0 --> booked_1 : Đổi lịch hợp lệ (patient / staff) [count 0 → 1]
    confirmed_0 --> booked_1 : Đổi lịch hợp lệ (patient / staff) [confirmed → booked, count 0 → 1]
    booked_1 --> confirmed_1 : Staff xác nhận lại sau đổi (count = 1)
    booked_0 --> cancelled : Hủy lịch
    confirmed_0 --> cancelled : Hủy lịch
    booked_1 --> cancelled : Hủy lịch
    confirmed_1 --> cancelled : Hủy lịch
    cancelled --> [*] : Trạng thái cuối (không thể đổi / xác nhận / hủy lại)
```

- Ở các trạng thái có `count = 1` (`booked_1`, `confirmed_1`), mọi yêu cầu đổi lịch tiếp theo đều bị từ chối với `409` (`RS-BR-04`, `RS-AC-2.1`).
- Ở trạng thái `confirmed_0`, khi đổi lịch thành công, trạng thái lịch hẹn **luôn quay về `booked`** (`booked_1`) để nhân viên xác nhận lại cho khung giờ/bác sĩ mới (`RS-BR-02`, `RS-AC-1.7`).

### Trạng thái hai Khung giờ trong giao dịch đổi lịch (`slots.status`)

- `old_slot`: `booked` → `available` (và sau khi `COMMIT`, tầng route kích hoạt `offerService.triggerForSlot(oldSlotId)` trong `try/catch`).
- `new_slot`: `available` → `booked` (**chỉ khi** không tồn tại bản ghi `appointment_offers` ở trạng thái `pending` cho `new_slot`; nếu đang có đề xuất `pending`, giao dịch đổi lịch bị từ chối với `409 Khung giờ đang được giữ cho danh sách chờ` và đề xuất `pending` của ứng viên Waitlist được giữ nguyên — quyết định `Human` 2026-12-28, `RS-AC-3.3`).

---

## 5. Ánh xạ Quy tắc nghiệp vụ (`RS-BR-01`…`RS-BR-14`) sang Cơ chế thực thi

| Mã | Quy tắc | Thực thi ở Service / Route | Phòng thủ ở CSDL | Nguồn quyết định |
| --- | --- | --- | --- | --- |
| `RS-BR-01` | Quyền đổi lịch & sở hữu (`patient` chỉ lịch của mình ⇒ `403`; `staff` mọi lịch) | `rescheduleService.rescheduleAppointment` kiểm tra `user.role === 'patient' && appt.patient_id !== user.patientId` | FK `appointments.patient_id`, `performed_by_user_id` | Yêu cầu F02; `HT-BR-03`, `09`; `Human` (2026-12-27) |
| `RS-BR-02` | Chặn lịch `cancelled`; cho phép `booked`/`confirmed`, sau đổi về `booked` | Kiểm tra `appt.status === 'cancelled'` ⇒ `409`; gán `status = 'booked'` khi cập nhật | `CHECK (old_status IN ('booked','confirmed'))`, `CHECK (new_status = 'booked')` | `HT-BR-09`; `HT-GAP-19`; `Human` (2026-12-27) |
| `RS-BR-03` | Khung giờ đích tồn tại (`404`), khác slot cũ (`400`), đang `available` (`409`), không có offer `pending` (`409`) | Kiểm tra sau khi khóa dòng cả 2 slot (gồm kiểm tra `appointment_offers.status = 'pending'`) | `CHECK (old_slot_id <> new_slot_id)` + `UNIQUE INDEX one_active_appointment_per_slot` + `one_pending_offer_per_slot` | Yêu cầu F02; `HT-BR-05`, `07`, `08`; `Human` (2026-12-28) |
| `RS-BR-04` | Tối đa **1 lần đổi/lịch hẹn** (chung cho `patient` và `staff`) | Kiểm tra `appt.reschedule_count >= 1` ⇒ `409` trên dòng đã khóa `FOR UPDATE` | `CHECK (reschedule_count BETWEEN 0 AND 1)` + `UNIQUE INDEX one_reschedule_per_appointment` | Yêu cầu F02; `Human` (2026-12-27) |
| `RS-BR-05` | Nguyên tử & chống deadlock đồng thời | Giao dịch `BEGIN…COMMIT`: khóa `appointments FOR UPDATE` → khóa 2 slot `ORDER BY s.id ASC FOR UPDATE OF s` | ACID Transaction + Row-level Locks + 2 Unique Indexes | Hiến pháp Nguyên tắc V; `HT-GAP-10` |
| `RS-BR-06` | Chặn chồng khoảng giờ với lịch hoạt động khác của cùng bệnh nhân | Truy vấn kiểm tra `new.start_time < other.end_time AND new.end_time > other.start_time` cùng ngày, loại trừ `a.id <> appt.id` | Thực thi trong cùng transaction khi đã giữ khóa `appointments` của ca đang đổi | `HT-GAP-03`, `05`; `Human` (2026-12-27) |
| `RS-BR-07` | Cùng chuyên khoa (cho phép đổi bác sĩ khác trong cùng chuyên khoa) | So sánh `newSlot.specializationId !== oldSlot.specializationId` ⇒ `409` | FK `slots.doctor_id → doctors.specialization_id` | Yêu cầu F02; `Human` (2026-12-27) |
| `RS-BR-08` | Cutoff `>= 12h` cho slot cũ, chặn slot đích `<= now`, chuẩn `Asia/Ho_Chi_Minh` (UTC+7) | Tính qua `src/utils/clock.js` (`+07:00`, có thể inject `now` khi test) | Đồng bộ `AT TIME ZONE 'Asia/Ho_Chi_Minh'` cho truy vấn gợi ý & `startsWithin` | `HT-GAP-04`, `23`; `Human` (2026-12-27) |
| `RS-BR-09` | Update in-place `slot_id`; giữ hoặc đổi `type` (`in_person`/`online`), sai báo `400` | Validate nghiêm ngặt `type` trước khi mở transaction; cập nhật trên cùng `appointments.id` | `CHECK (type IN ('in_person', 'online'))` | `HT-GAP-09`; `Human` (2026-12-27) |
| `RS-BR-10` | Ghi lịch sử bất biến kèm `reason` không bắt buộc khi thành công | `INSERT INTO appointment_reschedule_history` ngay trước `COMMIT`; lỗi thì `ROLLBACK` không để lại lịch sử | FK + `NOT NULL` + `CHECK` trên `appointment_reschedule_history` | Yêu cầu F02; `Human` (2026-12-27) |
| `RS-BR-11` | Kích hoạt Waitlist cho khung giờ cũ sau commit | Tại `reschedules.routes.js`: `try { await offerService.triggerForSlot(oldSlotId); } catch (e) { console.error(e); }` | `one_pending_offer_per_slot`, `one_pending_offer_per_patient` *(đã có)* | `001-waitlist-management` `FR-006`, `009`; `Human` (2026-12-27) |
| `RS-BR-12` | Quyền xem lịch sử (`patient` chỉ lịch của mình ⇒ `403`; `staff` mọi lịch) | `rescheduleService.getRescheduleHistory` kiểm tra sở hữu tại tầng service trước khi trả dữ liệu | — | Yêu cầu F02; `HT-BR-03`, `11`; `Human` (2026-12-27) |
| `RS-BR-13` | Không phá hợp đồng 16 endpoint cũ & 14 test gốc | Chỉ thêm bảng/cột mặc định + file route/service/repository mới; không sửa `appointmentSelect` | `DEFAULT 0` trên `reschedule_count` | Hiến pháp Nguyên tắc I |
| `RS-BR-14` | Thông báo lỗi tiếng Việt ngắn gọn, không lộ SQL | Validate số nguyên chặt + error handler cục bộ tại `reschedules.routes.js` ẩn lỗi DB thô | — | Hiến pháp Ràng buộc bổ sung; `HT-GAP-06`, `22` |

---

## 6. Trình tự Giao dịch Đổi lịch (Tham chiếu cho `/speckit-tasks`)

1. **Validate đầu vào ngoài DB**: kiểm tra `appointmentId` (số nguyên dương), `newSlotId` (bắt buộc, số nguyên dương), `type` (nếu có phải thuộc `in_person` | `online`), `reason` (nếu có phải là chuỗi `<= 500` ký tự sau `trim`). Sai ⇒ trả `400` ngay, không mượn connection.
2. **`BEGIN`** trên dedicated client (`getClient()`).
3. **Khóa lịch hẹn**: đọc `appointments` theo `appointmentId` với `FOR UPDATE`. Không có ⇒ `404`; `patient` không phải chủ sở hữu ⇒ `403`; `status === 'cancelled'` ⇒ `409`; `reschedule_count >= 1` ⇒ `409`; `newSlotId === slot_id` ⇒ `400`.
4. **Khóa đồng thời 2 khung giờ**: đọc `slots s JOIN doctors d` với `WHERE s.id IN (oldSlotId, newSlotId) ORDER BY s.id ASC FOR UPDATE OF s`. Thiếu `newSlot` ⇒ `404`.
5. **Kiểm tra thời gian, chuyên khoa & đề xuất Waitlist theo `clock.now()` (`UTC+7`, đọc `HH24:MI:SS` để so sánh chính xác đến giây/mili-giây)**:
   - `oldSlotStart - now < 12 giờ` ⇒ `409` (`>= 12 giờ` được phép).
   - `newSlot.specializationId !== oldSlot.specializationId` ⇒ `409`.
   - `newSlotStart <= now` ⇒ `409` (`> now` được phép).
   - `newSlot.status !== 'available'` ⇒ `409` (*"Khung giờ không còn trống"*).
   - Tồn tại `appointment_offers` có `slot_id = newSlotId AND status = 'pending'` ⇒ `409` (*"Khung giờ đang được giữ cho danh sách chờ"*).
6. **Kiểm tra chồng khoảng giờ**: tìm lịch `booked`/`confirmed` khác (`a.id <> appointmentId`) của cùng `patient_id` trong cùng `newSlot.date` thỏa `newSlot.startTime < s.end_time AND newSlot.endTime > s.start_time`. Có ⇒ `409`.
7. **Ghi nguyên tử**:
   - Giải phóng slot cũ: `slots(oldSlotId).status = 'available'`.
   - Chiếm slot mới: `slots(newSlotId).status = 'booked'`.
   - Cập nhật lịch hẹn: `slot_id = newSlotId`, `status = 'booked'`, `type = nextType`, `reschedule_count = reschedule_count + 1`.
   - Ghi lịch sử: `INSERT INTO appointment_reschedule_history (...)`.
8. **`COMMIT`** và giải phóng client (`finally { client.release(); }`; nếu có lỗi bất kỳ ⇒ `ROLLBACK`, dịch `23505`/`23514` sang `409` tiếng Việt).
9. **Sau commit (ở tầng Route)**: gọi `offerService.triggerForSlot(oldSlotId)` trong `try/catch` độc lập, rồi trả kết quả HTTP `200`.
