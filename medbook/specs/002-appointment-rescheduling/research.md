# Phase 0 Research: Đổi lịch khám (Appointment Rescheduling — F02)

**Branch**: `002-appointment-rescheduling` | **Date**: 2026-12-27  
**Input**: `specs/002-appointment-rescheduling/spec.md` (`RS-FR-001`…`RS-FR-016`, `RS-BR-01`…`RS-BR-14`, `RS-AC-1.1`…`RS-AC-4.5`), `.specify/memory/constitution.md` (v1.1.0), và kiến trúc hiện có (`src/db/migrate.js`, `src/services/appointmentService.js`, `src/routes/appointments.routes.js`, `src/services/offerService.js`, `src/repositories/*`, `context/boi-canh-chung/*`).

---

## 1. Mô hình dữ liệu đổi lịch: Update in-place `appointments.slot_id` + bảng lịch sử vs Tạo lịch hẹn mới

Bài toán cốt lõi của F02 là biểu diễn thao tác chuyển một lịch hẹn đang hoạt động (`booked` hoặc `confirmed`) từ khung giờ cũ `A` sang khung giờ mới `B`, đồng thời giới hạn tối đa **1 lần đổi/lịch hẹn** (`RS-BR-04`) và lưu vết kiểm toán bất biến (`RS-BR-10`).

### Phương án 1A — Update in-place trên `appointments` + bảng bất biến `appointment_reschedule_history` *(Được chọn)*

**Cách tiếp cận**:
- Giữ nguyên bản ghi `appointments` hiện tại (giữ nguyên khóa chính `appointments.id`).
- Mở rộng bảng `appointments` thêm một cột `reschedule_count integer not null default 0` kèm ràng buộc `CHECK (reschedule_count >= 0 AND reschedule_count <= 1)`.
- Khi đổi lịch thành công, cập nhật trực tiếp trên dòng `appointments`: `slot_id = newSlotId`, `status = 'booked'` (kể cả khi trước đó là `confirmed`, theo `RS-BR-02`), `type = nextType`, `reschedule_count = reschedule_count + 1`.
- Ghi thêm 1 dòng bất biến (append-only, không bao giờ `UPDATE`/`DELETE`) vào bảng mới `appointment_reschedule_history`, có `UNIQUE INDEX one_reschedule_per_appointment ON appointment_reschedule_history(appointment_id)` làm lớp phòng thủ cuối ở CSDL (Nguyên tắc V).

### Phương án 1B — Tạo lịch hẹn mới + chuyển lịch cũ sang `cancelled` (Cancel & Re-create)

**Cách tiếp cận**:
- Đánh dấu bản ghi `appointments` cũ thành `status = 'cancelled'` (hoặc thêm trạng thái mới `rescheduled` — nhưng thêm giá trị vào `appointments.status` sẽ phá vỡ `CHECK (status IN ('booked', 'confirmed', 'cancelled'))` hiện có và làm gãy giao diện/test cũ).
- Tạo một bản ghi `appointments` mới với `id` mới trỏ tới `newSlotId`, kèm cột liên kết `rescheduled_from_id` hoặc `root_appointment_id`.

### So sánh Trade-off

| Tiêu chí | Phương án 1A: Update in-place + Bảng lịch sử | Phương án 1B: Hủy lịch cũ + Tạo lịch mới |
| --- | --- | --- |
| **Định danh lịch hẹn (`RS-BR-09`)** | **Giữ nguyên `appointments.id`** xuyên suốt vòng đời đặt → đổi → xác nhận → hủy, khớp trực tiếp quyết định của `Human` (Q6, `RS-BR-09`). | Sinh `id` mới mỗi lần đổi; người dùng và nhân viên đối chiếu cùng một ca khám nhưng thấy 2 mã lịch hẹn khác nhau. |
| **Tương thích 16 endpoint cũ & bộ test hồi quy (Nguyên tắc I, G5)** | **An toàn tuyệt đối**: `appointmentSelect` trong `src/repositories/appointmentRepository.js` liệt kê tường minh các cột cũ (không dùng `SELECT *`), nên cột mới `reschedule_count DEFAULT 0` hoàn toàn vô hình với `HT-API-12..16`. Số lượng dòng trả về của `GET /api/my-appointments` và `GET /api/appointments` không bị phình. | `GET /api/my-appointments` và `GET /api/appointments` vốn trả **mọi** lịch kể cả `cancelled` (`HT-AC-05.1`, `HT-AC-07.2`). Mỗi lần đổi lịch sẽ để lại một bản ghi `cancelled` giả tạo (không phải hủy thật), gây nhiễu vận hành và dễ lệch logic đếm/hiển thị. |
| **Thực thi giới hạn 1 lần đổi (`RS-BR-04`, Nguyên tắc V)** | **Đơn giản & chặt ở mức DB**: chỉ cần kiểm tra `reschedule_count < 1` trên dòng `appointments` đã khóa `FOR UPDATE`, cộng thêm 2 chốt chặn cứng ở Postgres: `CHECK (reschedule_count BETWEEN 0 AND 1)` và `UNIQUE INDEX (appointment_id)` trên bảng lịch sử. | Phải truy vết chuỗi cha–con (`WITH RECURSIVE` hoặc mang `root_appointment_id` qua mọi luồng), phức tạp hơn nhiều khi khóa chống race condition trên cùng gốc lịch hẹn. |
| **Tương tác với Waitlist (`001-waitlist-management`, `RS-AC-3.3`, `RS-AC-3.4`)** | **Tương thích tự nhiên**: dòng `appointments` cập nhật `slot_id = newSlotId` và `status = 'booked'` ngay lập tức được `one_active_appointment_per_slot` bảo vệ và được `offerRepository.hasClashingAppointment` nhận diện tự động mà không cần sửa `acceptOffer`. | Tương đương về `one_active_appointment_per_slot`, nhưng sinh rác `cancelled` trên slot cũ làm khó phân biệt giữa "bệnh nhân hủy hẳn" và "bệnh nhân dời giờ". |
| **Truy vết kiểm toán (`RS-BR-10`)** | Dữ liệu trước/sau (`old_slot_id`, `new_slot_id`, `old_status`, `new_status`, `old_type`, `new_type`, `performed_by_user_id`, `reason`, `created_at`) nằm tập trung, rõ nghĩa trong bảng chuyên biệt `appointment_reschedule_history`. | Phải `JOIN` ngược chuỗi bản ghi `appointments` cũ–mới để suy ra trạng thái trước/sau, vẫn cần thêm cột lưu `reason` và `performed_by_user_id` trên bảng `appointments`. |
| **Đánh đổi / Nhược điểm** | Giá trị cũ trên bảng `appointments` bị ghi đè nên muốn biết lịch sử bắt buộc đọc qua `appointment_reschedule_history`; giao diện lấy `rescheduleCount` qua API mới của F02 để không sửa response `HT-API-13`/`14`. | Phá vỡ định danh lịch hẹn, làm bẩn danh sách lịch hủy, phức tạp hóa ràng buộc giới hạn số lần đổi. |

### Quyết định (Điểm 1)

- **Decision**: Chọn **Phương án 1A** — Cập nhật in-place `slot_id`, `status = 'booked'`, `type`, `reschedule_count = reschedule_count + 1` trên bảng `appointments`, kết hợp ghi 1 bản ghi bất biến vào bảng `appointment_reschedule_history` có `UNIQUE INDEX (appointment_id)`.
- **Rationale**: Tuân thủ chính xác quyết định nghiệp vụ `RS-BR-09` của `Human`, giữ nguyên 100% hợp đồng và dữ liệu trả về của 16 endpoint cũ (Nguyên tắc I), đồng thời cho phép dùng `UNIQUE INDEX` đơn giản ở tầng PostgreSQL làm lớp phòng thủ cuối cho giới hạn 1 lần đổi (Nguyên tắc V).
- **Alternatives considered**: Phương án 1B (tạo lịch mới + hủy lịch cũ) — bị loại vì đổi mã lịch hẹn trái `RS-BR-09`, sinh bản ghi `cancelled` giả trong danh sách lịch hẹn, và làm phức tạp việc khóa đồng thời cho giới hạn đổi 1 lần.

---

## 2. Chiến lược khóa đồng thời: Khóa `appointments` + 2 slot theo `ORDER BY id ASC FOR UPDATE` chống Deadlock

Giao dịch đổi lịch là giao dịch đầu tiên trong MedBook **cập nhật đồng thời trạng thái của hai khung giờ khác nhau** (`oldSlot: booked → available`, `newSlot: available → booked`) cùng với bản ghi `appointments`. Cần đối chiếu thứ tự khóa với toàn bộ các giao dịch hiện có trong codebase:

- `appointmentService.bookAppointment`: khóa `slots(target)` → `INSERT appointments`.
- `appointmentService.cancelAppointment` *(cố định, không được sửa)*: khóa `appointments(id)` → `UPDATE slots(oldSlot)` (khóa dòng ngầm định trên `slots`).
- `offerService.triggerForSlot`: khóa `slots(slotId)` → `INSERT appointment_offers`.
- `offerService.acceptOffer`: khóa `appointment_offers(offerId)` → khóa `slots(slotId)` → `INSERT appointments`.

### Phân tích các phương án khóa dòng

#### Phương án 2A — Khóa tuần tự theo vai trò nghiệp vụ (`appointments` → `oldSlot` → `newSlot`)
- **Rủi ro Deadlock (AB–BA)**: Giả sử giao dịch T1 thao tác trên cặp `(slot 2 → slot 5)` trong khi giao dịch T2 thao tác ngược lại trên cặp `(slot 5 → slot 2)` (hoặc bất kỳ luồng mở rộng/sửa chữa nào khóa 2 slot theo chiều ngược lại). T1 giữ khóa `slot 2` chờ `slot 5`, T2 giữ khóa `slot 5` chờ `slot 2` ⇒ PostgreSQL phát sinh lỗi deadlock `40P01` (lộ lỗi 500 nếu không xử lý retry).

#### Phương án 2B — Khóa 2 slot trước (`ORDER BY id ASC`), khóa `appointments` sau
- **Rủi ro Deadlock với `cancelAppointment` và dữ liệu cũ**:
  1. Trước khi đọc và khóa `appointments(id) FOR UPDATE`, hệ thống chưa có giá trị `oldSlotId` đã được bảo vệ khỏi thay đổi đồng thời.
  2. Quan trọng hơn: `cancelAppointment` (thuộc 16 endpoint cũ, không được phép sửa) khóa theo thứ tự **`appointments(id)` → `slots(oldSlotId)`**. Nếu `rescheduleAppointment` khóa `slots(oldSlotId)` trước rồi mới khóa `appointments(id)`, thì khi bệnh nhân bấm Đổi lịch đúng lúc nhân viên bấm Hủy cùng lịch hẹn đó, hai giao dịch sẽ khóa ngược chiều trên cặp `(appointments(id), slots(oldSlotId))` ⇒ **Deadlock thật**!

#### Phương án 2C — Thứ tự khóa phân cấp toàn cục: `appointments(id) FOR UPDATE` → 2 dòng `slots` theo `ORDER BY s.id ASC FOR UPDATE OF s` *(Được chọn)*

**Cách tiếp cận**:
1. Mở giao dịch `BEGIN` trên một dedicated client (`getClient()`).
2. **Bước khóa 1**: Khóa dòng lịch hẹn trước:
   ```sql
   SELECT id, patient_id, slot_id, status, type, reschedule_count
   FROM appointments
   WHERE id = $1
   FOR UPDATE
   ```
   Kiểm tra ngay quyền sở hữu (`403`), trạng thái khác `cancelled` (`409`), `reschedule_count < 1` (`409`), và `newSlotId <> slot_id` (`400`) trước khi chạm vào bảng `slots`.
3. **Bước khóa 2**: Khóa cả hai khung giờ (`oldSlotId` và `newSlotId`) trong **một câu lệnh duy nhất có thứ tự khóa xác định `ORDER BY s.id ASC` và chỉ khóa bảng `slots` (`FOR UPDATE OF s`)**:
   ```sql
   SELECT
     s.id,
     s.doctor_id AS "doctorId",
     s.status,
     d.specialization_id AS "specializationId",
     to_char(s.date, 'YYYY-MM-DD') AS date,
     to_char(s.start_time, 'HH24:MI') AS "startTime",
     to_char(s.start_time, 'HH24:MI:SS') AS "startTimeExact",
     to_char(s.end_time, 'HH24:MI') AS "endTime"
   FROM slots s
   JOIN doctors d ON d.id = s.doctor_id
   WHERE s.id IN ($1, $2)
   ORDER BY s.id ASC
   FOR UPDATE OF s
   ```

**Chứng minh tính không Deadlock (Deadlock-freedom) và hiệu quả kỹ thuật**:
- **Với 2 yêu cầu đổi cùng 1 lịch hẹn (`RS-AC-2.2`)**: Cả hai xếp hàng ngay tại Bước khóa 1 (`appointments(id) FOR UPDATE`). Giao dịch thứ hai chưa kịp khóa bất kỳ slot nào; khi giao dịch thứ nhất `COMMIT` (`reschedule_count = 1`), PostgreSQL `READ COMMITTED` nạp lại bản ghi `appointments` mới nhất cho giao dịch thứ hai, thấy `reschedule_count === 1` và từ chối ngay với `409` mà không giữ khóa thừa trên slot đích.
- **Với `cancelAppointment` trên cùng lịch hẹn**: Cả `cancelAppointment` lẫn `rescheduleAppointment` đều tuân thủ thứ tự phân cấp `appointments(id)` → `slots(...)` ⇒ không bao giờ tạo chu trình chờ khóa.
- **Với 2 giao dịch đổi lịch chạm cùng cặp slot `{A, B}` theo chiều ngược nhau**: Sau khi khóa hai dòng `appointments` rời nhau (`appt1 ≠ appt2`), cả hai đều yêu cầu khóa `min(A, B)` trước rồi mới tới `max(A, B)` (trong PostgreSQL executor, nút `LockRows` nằm phía trên nút `Sort`, nên các tuple được khóa tuần tự đúng theo `ORDER BY s.id ASC`) ⇒ triệt tiêu hoàn toàn chu trình AB–BA.
- **Với 2 giao dịch tranh cùng 1 slot đích `B` (`reschedule(A→B)` vs `reschedule(C→B)` / `bookAppointment(B)` / `triggerForSlot(B)`, `RS-AC-1.6` & `RS-AC-3.3`)**: Vì `A ≠ C` (mỗi lịch hoạt động giữ một slot riêng nhờ `one_active_appointment_per_slot`), tài nguyên khóa chung duy nhất trên bảng `slots` giữa hai giao dịch chỉ là `slot B` (1 tài nguyên chung không thể tạo chu trình chờ 2 chiều). Giao dịch đến sau chờ `slot B`, khi mở khóa sẽ thấy `B.status === 'booked'` (hoặc tồn tại `appointment_offers` `pending` trên `B`, theo quyết định `Human` 2026-12-28) và trả `409`, hoàn tác sạch sẽ mà không giải phóng nhầm slot cũ `A`/`C`.
- **Ghi chú quyết định `Human` (2026-12-28)**: Không bổ sung advisory lock cấp bệnh nhân (`pg_advisory_xact_lock`) vì giả định vận hành 1 người dùng chỉ gửi 1 yêu cầu appointment tại một thời điểm.
- **Vì sao dùng `FOR UPDATE OF s` thay vì `FOR UPDATE` trần**: Khi `JOIN doctors d`, nếu viết `FOR UPDATE` không chỉ định bảng, PostgreSQL sẽ khóa luôn cả dòng `doctors` tương ứng — làm tuần tự hóa oan các yêu cầu đặt/đổi lịch khác của cùng bác sĩ ở khung giờ khác. `FOR UPDATE OF s` chỉ khóa đúng 2 dòng trong bảng `slots`, giảm tranh chấp khóa ở mức tối thiểu.

### Quyết định (Điểm 2)

- **Decision**: Chọn **Phương án 2C** — Khóa phân cấp `appointments(id) FOR UPDATE` trước, sau đó khóa đồng thời 2 khung giờ bằng `WHERE s.id IN ($1, $2) ORDER BY s.id ASC FOR UPDATE OF s`.
- **Rationale**: Loại bỏ hoàn toàn nguy cơ deadlock AB–BA giữa hai slot, đồng thời giữ tương thích thứ tự khóa `appointments → slots` với `cancelAppointment` hiện có (vốn không được sửa theo Nguyên tắc I), chỉ tốn 1 round-trip SQL để khóa và lấy đủ thông tin chuyên khoa/thời gian của cả 2 slot, và không khóa lan sang bảng `doctors`.
- **Alternatives considered**:
  - Phương án 2A (khóa `oldSlot` rồi `newSlot` không sắp thứ tự): loại vì có nguy cơ deadlock AB–BA (`40P01`).
  - Phương án 2B (khóa `slots` trước `appointments`): loại vì nghịch thứ tự khóa với `cancelAppointment` và chưa biết `oldSlotId` an toàn trước khi khóa `appointments`.
  - Khóa mức bảng (`LOCK TABLE slots IN EXCLUSIVE MODE`): loại vì chặn toàn bộ hệ thống đặt lịch ngay cả giữa các bác sĩ/chuyên khoa không liên quan.

---

## 3. Cơ chế Inject Clock & Chuẩn hóa Múi giờ `Asia/Ho_Chi_Minh` (UTC+7) cho Cutoff

Theo `HT-GAP-23` (`context/boi-canh-chung/08-khoang-trong.md`) và `RS-BR-08` (`spec.md`), container Node.js và PostgreSQL chạy ở múi giờ `UTC`, trong khi cột `slots.date` (`DATE`) và `slots.start_time`/`end_time` (`TIME` không kèm múi giờ) biểu diễn giờ khám địa phương theo **`Asia/Ho_Chi_Minh` (UTC+7)**. Hệ thống phải thực thi chính xác 3 quy tắc thời gian kể cả trong **khung nhạy cảm `00:00–07:00` giờ địa phương** (khi ngày UTC lệch 1 ngày so với ngày Việt Nam — `SC-004`):
1. **Cutoff 12 giờ (`RS-BR-08`a)**: `oldSlotStart - now >= 12 giờ`.
2. **Chặn khung giờ đích ở quá khứ (`RS-BR-08`b)**: `newSlotStart > now` (từ chối nếu `<= now`).
3. **Đồng bộ lead time 30 phút của Waitlist (`RS-BR-11`, `FR-009`)**: khi hook `offerService.triggerForSlot(oldSlotId)` chạy sau commit.

### Phân tích các phương án Clock & Timezone

| Tiêu chí | Phương án 3A: Dùng thẳng `now()` / `localtimestamp` trong SQL | Phương án 3B: Thêm thư viện thời gian (`luxon` / `dayjs`) | Phương án 3C: Module `src/utils/clock.js` thuần Node.js + quy đổi chuẩn `+07:00` / `AT TIME ZONE 'Asia/Ho_Chi_Minh'` *(Được chọn)* |
| --- | --- | --- | --- |
| **Tuân thủ Nguyên tắc II (Không thêm dependency runtime)** | Đạt (0 dependency). | **Vi phạm trực tiếp Nguyên tắc II** (bị loại ngay). | **Đạt** (0 dependency; chỉ dùng `Date` chuẩn của Node.js 20 và biểu thức `AT TIME ZONE` có sẵn của PostgreSQL 16). |
| **Độ chính xác múi giờ `Asia/Ho_Chi_Minh` (`HT-GAP-23`, `SC-004`)** | Dễ sai lệch 7 giờ nếu dùng `localtimestamp` hoặc `current_date` (như `HT-GAP-23` đã chứng minh). | Chính xác. | **Chính xác tuyệt đối**: Việt Nam dùng múi giờ cố định `UTC+07:00` quanh năm (không có DST). Mọi cặp `(date, time)` của slot đều ánh xạ đơn trị sang `timestamptz` bằng `new Date(`${date}T${time}:00+07:00`)` ở JS hoặc `((date + start_time) AT TIME ZONE 'Asia/Ho_Chi_Minh')` ở Postgres, hoàn toàn độc lập với biến môi trường `TZ` của OS hay `TimeZone` của Postgres. |
| **Khả năng kiểm thử tất định (Deterministic testing) ở biên 12h00 vs 11h59 & khung `00:00–07:00` UTC+7** | **Kém / Flaky**: phụ thuộc đồng hồ thật lúc chạy test; không thể giả lập khung `00:00–07:00` UTC+7 nếu chạy CI vào buổi chiều mà không sửa giờ hệ thống hoặc tạo dữ liệu lệch ngày giả tạo. | Tốt nhưng vi phạm Nguyên tắc II. | **Xuất sắc**: cho phép đóng băng đồng hồ ở bất kỳ thời điểm nào (ví dụ `2026-12-28T02:30:00+07:00`, tức `2026-12-27T19:30:00Z`) để kiểm thử chính xác tới từng giây cho cả service test lẫn HTTP integration test. |
| **An toàn bảo mật** | Không mở bề mặt mới. | — | **Không mở header hay tham số thời gian trên HTTP API**; clock chỉ inject qua tham số hàm nội bộ hoặc test helper trong cùng process Node. |

### Thiết kế chi tiết Phương án 3C (`src/utils/clock.js` & Đồng bộ `offerRepository.startsWithin`)

1. **Module `src/utils/clock.js` (thuần Node.js, không dependency)**:
   - Hằng số múi giờ chuẩn: `CLINIC_TZ = "Asia/Ho_Chi_Minh"`, `CLINIC_OFFSET = "+07:00"`.
   - Nguồn thời gian mặc định: `now()` trả `new Date()` (hoặc giá trị từ provider đã inject trong test qua `setNow(fnOrDate)` và khôi phục bằng `reset()`).
   - Hàm quy đổi tường minh:
     - `slotStartToInstant(dateStr, timeStr)`: chuyển `("YYYY-MM-DD", "HH:MM")` hoặc `("YYYY-MM-DD", "HH:MM:SS")` (hỗ trợ cả phần lẻ giây nếu có) thành `Date` qua chuỗi ISO có offset cố định `` `${dateStr}T${normalizedTime}+07:00` `` (thêm `:00` chỉ khi thiếu giây) — giữ nguyên độ chính xác giây/mili-giây (`RS-BR-08`) và kết quả `getTime()` (epoch ms) không phụ thuộc múi giờ của máy chạy Node.
     - `clinicToday(nowDate = now())`: trả ngày `"YYYY-MM-DD"` theo `Asia/Ho_Chi_Minh` (cộng `+7h` vào epoch UTC rồi đọc `getUTCFullYear/Month/Date`), dùng để lọc khung giờ gợi ý từ ngày hôm nay theo đúng giờ Việt Nam kể cả trong khoảng `00:00–07:00` sáng.
   - **Hai cơ chế inject bổ trợ nhau**:
     - *Injection tường minh qua tham số service*: `rescheduleService.rescheduleAppointment({ ..., now = clock.now() })`, `rescheduleService.listRescheduleOptions({ ..., now = clock.now() })` — giữ hàm service thuần khiết, dễ kiểm thử đơn vị.
     - *Process-level clock override cho HTTP integration test*: trong `tests/reschedule.test.js`, gọi `clock.setNow(() => new Date("2026-12-28T02:30:00+07:00"))` và luôn gắn `test.afterEach(() => clock.reset())`, cho phép kiểm thử toàn bộ stack HTTP (`fetch` → route → service → repository → hook Waitlist) tại đúng mốc `02:30` sáng giờ Việt Nam mà không cần thêm bất kỳ query/header giả nào vào API thật.

2. **Kiểm tra và đồng bộ `offerRepository.startsWithin` (`spec.md` Assumptions, `HT-GAP-23`, `RS-BR-11`)**:
   - **Hiện trạng đã kiểm tra**: `src/repositories/offerRepository.js` (dòng 125–131) đang tính:
     `SELECT (date + start_time) - localtimestamp < ($2 * interval '1 minute') AS "tooSoon" FROM slots WHERE id = $1`.
     Khi container Postgres chạy `UTC`, `localtimestamp` là giờ UTC (lệch 7 giờ so với giờ phòng khám `UTC+7`), và không nhận được đồng hồ inject `clock.now()` khi test F02 giả lập mốc thời gian cố định.
   - **Giải pháp đồng bộ an toàn**:
     Cập nhật `offerRepository.startsWithin(client, slotId, minutes, now = clock.now())` sang so sánh hai mốc `timestamptz` chuẩn:
     ```sql
     SELECT (((date + start_time) AT TIME ZONE 'Asia/Ho_Chi_Minh') - $3::timestamptz)
            < ($2 * interval '1 minute') AS "tooSoon"
     FROM slots
     WHERE id = $1
     ```
     (với `$3 = now.toISOString()`).
   - **Kiểm chứng không ảnh hưởng `tests/waitlist.test.js`**:
     - Các slot mẫu dùng trong `tests/waitlist.test.js` (`slot 3`: `current_date + 1 day, 09:00`; `slot 5`: `10:30`; `slot 8`: `15:30`) luôn cách `(now() AT TIME ZONE 'Asia/Ho_Chi_Minh')` từ `+2 giờ 01 phút` đến `+32 giờ 30 phút` ở mọi thời điểm trong ngày (`>= 30 phút` ⇒ `tooSoon = false`).
     - Riêng ca `AC-2.6` trong `tests/waitlist.test.js` tạo slot bằng `(localtimestamp + 10 minutes)` (theo UTC); khi đối chiếu với giờ `UTC+7` thì khoảng cách là `-6 giờ 50 phút < 30 phút` ⇒ `tooSoon` vẫn bằng `true` ở mọi giây trong ngày.
     - Như vậy `tests/waitlist.test.js` giữ xanh 100% không cần sửa bất kỳ dòng test nào, đồng thời F02 và Waitlist dùng chung một chuẩn thời gian `Asia/Ho_Chi_Minh` (UTC+7) nhất quán!

### Quyết định (Điểm 3)

- **Decision**: Chọn **Phương án 3C** — Xây dựng `src/utils/clock.js` thuần Node.js (0 dependency) hỗ trợ inject `now` ở cả mức tham số service lẫn mức module cho integration test, quy đổi mọi mốc giờ slot theo `Asia/Ho_Chi_Minh` (`+07:00`), và đồng bộ `offerRepository.startsWithin` dùng cùng `clock.now()` + `AT TIME ZONE 'Asia/Ho_Chi_Minh'`.
- **Rationale**: Giải quyết triệt để `HT-GAP-23` cho phạm vi F02 (`SC-004`), giữ vững Nguyên tắc II (không thêm thư viện), đảm bảo kiểm thử biên `11h59m` vs `12h00m` và khung `00:00–07:00` UTC+7 tất định 100%, không tạo lỗ hổng chỉnh giờ qua HTTP.
- **Alternatives considered**: Phương án 3A (dùng `now()`/`localtimestamp` trực tiếp trong SQL — flaky, lệch múi giờ và không inject được khi test HTTP) và Phương án 3B (thư viện `luxon`/`dayjs` — vi phạm Nguyên tắc II).

---

## 4. Các quyết định kiến trúc bổ sung (Tuân thủ Nguyên tắc I, III & G1–G8)

1. **Hook `offerService.triggerForSlot(oldSlotId)` đặt ở tầng Route sau commit trong `try/catch` riêng (`RS-BR-11`, Nguyên tắc III, G5)**:
   - **Decision**: `rescheduleService.rescheduleAppointment` chỉ gọi xuống các repository (`appointmentRepository`, `slotRepository`, `rescheduleRepository`) và trả về `{ appointment, oldSlotId }` sau khi `await client.query("commit")`. Tại `src/routes/reschedules.routes.js`, sau khi lệnh gọi `rescheduleService` hoàn tất, route gọi `await offerService.triggerForSlot(result.oldSlotId)` bên trong một khối `try { ... } catch (error) { console.error(error); }` độc lập trước khi trả `res.json({ data: result.appointment })`.
   - **Rationale**: Giữ nghiêm Nguyên tắc III (*"Service KHÔNG được gọi service khác"*), đồng bộ hoàn toàn với idiom đã thiết lập ở `POST /api/appointments/:id/cancel` (`src/routes/appointments.routes.js:52–57`) và `PUT /api/slots/:id` (`src/routes/doctors.routes.js:76–82`), đồng thời đảm bảo lỗi bất ngờ của Offer Engine không bao giờ làm hỏng hay đảo ngược kết quả đổi lịch đã commit (`RS-AC-3.2`).

2. **Tách API trạng thái lượt đổi & gợi ý khung giờ khỏi 16 endpoint cũ (Nguyên tắc I, G5)**:
   - **Decision**: Không thêm bất kỳ trường mới nào vào response của `GET /api/my-appointments` (`HT-API-13`) hay `GET /api/appointments` (`HT-API-14`). Thay vào đó, F02 cung cấp các endpoint mới độc lập trong `src/routes/reschedules.routes.js`:
     - `POST /api/appointments/:id/reschedule` (thực hiện đổi lịch),
     - `GET /api/appointments/:id/reschedule-history` (xem lịch sử & số lượt đổi của 1 lịch hẹn),
     - `GET /api/appointments/:id/reschedule-options` (gợi ý khung giờ trống cùng chuyên khoa, ở tương lai theo `UTC+7`, không chồng giờ),
     - `GET /api/reschedule-summaries` (lấy tóm tắt `0/1` hoặc `1/1` và trạng thái đủ điều kiện đổi cho danh sách lịch hẹn hiện tại trong 1 request, tránh N+1 từ giao diện).
   - **Rationale**: Bảo vệ tuyệt đối hợp đồng của 16 endpoint cũ và toàn bộ bộ test `tests/api.test.js` + `tests/regression/appointment-lists.test.js`.

3. **Rào chắn lỗi tiếng Việt & kiểm tra số nguyên chặt chẽ trên route F02 (`RS-BR-14`, `HT-GAP-06`, `HT-GAP-07`, `HT-GAP-09`, `HT-GAP-11`)**:
   - **Decision**:
     - Kiểm tra tham số ID (`:id`, `newSlotId`) bằng biểu thức số nguyên dương chặt (`/^[1-9]\d*$/` hoặc `Number.isInteger(n) && n > 0`) thay vì `parseInt` lỏng lẻo (`"1abc"` bị từ chối với `400`).
     - Không dùng `{ id: req.params.id, ...req.body }`; trích xuất tường minh từng trường hợp lệ từ `req.body`.
     - Đặt error-handling middleware cục bộ ở cuối `reschedules.routes.js`: mọi lỗi có `error.statusCode` (400/401/403/404/409) là thông báo tiếng Việt chủ động thì trả `{ error: error.message }`; mọi lỗi chưa gắn `statusCode` (ví dụ lỗi kết nối hoặc ràng buộc DB bất ngờ) được log `console.error` và dịch sang `500 { error: "Lỗi máy chủ, vui lòng thử lại sau" }` (hoặc `23505` → `409`), tuyệt đối không lộ câu lệnh SQL hay tên bảng/ràng buộc PostgreSQL, đồng thời không ảnh hưởng cách xử lý lỗi hiện có của 16 endpoint cũ.

4. **Tham chiếu liên tính năng không sửa `001-waitlist-management` (Quyết định `Human` 2026-12-28)**:
   - **Decision**: Không chỉnh sửa `specs/001-waitlist-management/spec.md`; đặc tả việc đổi lịch giải phóng khung giờ cũ (`booked → available`) kích hoạt đề xuất danh sách chờ tại `RS-BR-11` trong `specs/002-appointment-rescheduling/spec.md`, chỉ tham chiếu tới `FR-006` của `001-waitlist-management`.
