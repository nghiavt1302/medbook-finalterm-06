# Implementation Plan: Đổi lịch khám (Appointment Rescheduling — F02)

**Branch**: `002-appointment-rescheduling` | **Date**: 2026-12-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-appointment-rescheduling/spec.md`

## Summary

Bổ sung chức năng **F02 — Đổi lịch khám (Appointment Rescheduling)** cho phép bệnh nhân (với lịch hẹn của chính mình) và nhân viên `staff` (đổi hộ mọi lịch hẹn) dời lịch khám đang hoạt động (`booked` hoặc `confirmed`) sang một khung giờ còn trống trong cùng chuyên khoa bằng một thao tác nguyên tử trên cả API và giao diện, giới hạn tối đa **1 lần đổi/lịch hẹn**, kiểm tra cutoff **12 giờ** và chặn slot quá khứ theo múi giờ chuẩn **`Asia/Ho_Chi_Minh` (UTC+7)**, chặn chồng khoảng thời gian với lịch hoạt động khác, giải phóng khung giờ cũ để tự động kích hoạt Danh sách chờ (`001-waitlist-management`), và lưu lịch sử kiểm toán bất biến.

Giải pháp kỹ thuật (đã phân tích đánh đổi tại [`research.md`](./research.md)):
1. **Update in-place + Bảng lịch sử bất biến** (`research.md` §1): mở rộng idempotent cột `appointments.reschedule_count` (`DEFAULT 0`, `CHECK 0..1`) và cập nhật trực tiếp `slot_id`, `status = 'booked'`, `type`, `reschedule_count` trên cùng bản ghi lịch hẹn (giữ nguyên mã lịch hẹn `appointments.id` và không đụng tới `appointmentSelect` của 16 endpoint cũ), kết hợp bảng append-only `appointment_reschedule_history` có `UNIQUE INDEX one_reschedule_per_appointment(appointment_id)` làm lớp phòng thủ cuối ở PostgreSQL.
2. **Khóa phân cấp chống Deadlock** (`research.md` §2): trong một giao dịch `BEGIN…COMMIT`, khóa dòng `appointments WHERE id = $1 FOR UPDATE` trước (giữ tương thích thứ tự khóa với `cancelAppointment` hiện có), sau đó khóa đồng thời cả hai khung giờ cũ và mới bằng `WHERE s.id IN ($1, $2) ORDER BY s.id ASC FOR UPDATE OF s` để triệt tiêu hoàn toàn chu trình AB–BA và không khóa lan sang bảng `doctors`.
3. **Injectable Clock & Chuẩn hóa `Asia/Ho_Chi_Minh` (UTC+7)** (`research.md` §3): xây dựng module thuần Node.js `src/utils/clock.js` (0 dependency) quy đổi mọi mốc giờ slot qua offset cố định `+07:00` / `AT TIME ZONE 'Asia/Ho_Chi_Minh'`, hỗ trợ inject `now` cho cả service test và HTTP integration test (đặc biệt ở biên `11h59m` vs `12h00m` và khung nhạy cảm `00:00–07:00` UTC+7), đồng thời đồng bộ `offerRepository.startsWithin` dùng cùng nguồn `clock.now()`.
4. **Hook `offerService` đặt ở tầng Route sau commit** (`research.md` §4): tại `src/routes/reschedules.routes.js`, sau khi `rescheduleService.rescheduleAppointment` đã `COMMIT`, gọi `await offerService.triggerForSlot(result.oldSlotId)` bên trong `try/catch` riêng để tuân thủ nghiêm Nguyên tắc III (*service không gọi service khác*) và đảm bảo lỗi của Offer Engine không bao giờ làm hỏng phản hồi đổi lịch.

## Technical Context

**Language/Version**: JavaScript, Node.js 20, CommonJS (`require`/`module.exports`) ở backend; ES Modules thuần ở frontend (`public/js/`).

**Primary Dependencies**: `express` ^4.19.2, `pg` ^8.12.0 — **tuyệt đối không thêm dependency runtime mới** (Nguyên tắc II).

**Storage**: PostgreSQL 16 (cùng schema hiện có qua `src/db/pool.js`). Mở rộng idempotent trong `src/db/migrate.js`: thêm cột `appointments.reschedule_count` (`DEFAULT 0`, `CHECK 0..1`), bảng mới `appointment_reschedule_history`, và chỉ mục duy nhất `one_reschedule_per_appointment`.

**Testing**: `node:test` + `node:assert/strict` (built-in Node 20) qua `scripts/run-tests.js` (`--test-concurrency=1`) cho API/integration tests và `@playwright/test` *(devDependency có sẵn)* cho E2E UI tests; luôn chạy trên `DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"`.

**Target Platform**: Container `node:20-alpine` + `postgres:16-alpine` khởi chạy bằng một lệnh `docker compose up --build` (cổng mặc định `4300`).

**Project Type**: Ứng dụng web nguyên khối phân lớp (`src/routes` → `src/services` → `src/repositories`) kèm giao diện tĩnh thuần (`public/`, không bước build).

**Performance Goals**: Quy mô bản demo dạy học (không đặt SLA tải lớn theo `context/boi-canh-chung/07-phi-chuc-nang-va-cau-hinh.md` §6); giao dịch đổi lịch chỉ giữ khóa dòng trong thời gian ngắn (3–4 câu lệnh SQL tham số hóa trên kết nối cục bộ, không gọi I/O ngoài trong transaction).

**Constraints**:
- Giữ nguyên tuyệt đối request, response, mã lỗi của **16 endpoint gốc** (`HT-API-01`…`HT-API-16`); không sửa `tests/api.test.js` (14 test gốc) và không sửa `tests/regression/*`.
- Không thêm dependency runtime ngoài `express` và `pg`.
- Mọi kiểm tra quyền sở hữu dữ liệu nằm ở tầng service (`403 Không đủ quyền`).
- Mọi thông báo lỗi của F02 bằng tiếng Việt ngắn gọn, không lộ SQL hay tên bảng/ràng buộc PostgreSQL.
- Mọi phép so sánh thời gian của F02 (cutoff 12 giờ, slot đích quá khứ, lọc gợi ý tương lai, đồng bộ lead time 30 phút Waitlist) quy chiếu thống nhất theo `Asia/Ho_Chi_Minh` (UTC+7).

**Scale/Scope**: 1 cột mở rộng + 1 bảng lịch sử + 1 unique index mới trong `migrate.js`, 1 tiện ích clock (`src/utils/clock.js`), 1 repository mới (`rescheduleRepository.js`), 1 service mới (`rescheduleService.js`), 1 router mới (`reschedules.routes.js` với 4 endpoint mới), 1 điểm đồng bộ nhỏ ở `offerRepository.js`/`offerService.js`, cập nhật giao diện bệnh nhân & nhân viên (`public/`), và bộ kiểm thử tích hợp/đồng thời/E2E mới.

*Không còn bất kỳ mục `NEEDS CLARIFICATION` nào — mọi quy tắc nghiệp vụ `RS-BR-01`…`RS-BR-14` đã được chốt rõ nguồn quyết định trong `spec.md` và mọi lựa chọn kỹ thuật đã được giải quyết trong `research.md`.*

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### 1. Đối chiếu 8 Nguyên tắc cốt lõi & Ràng buộc bổ sung (Trước Phase 0)

| Nguyên tắc / Ràng buộc | Đánh giá | Cơ chế tuân thủ trong thiết kế F02 |
| --- | :---: | --- |
| **I. Không phá hợp đồng đang chạy** | **PASS** | Không sửa bất kỳ route/service/SQL nào của 16 endpoint gốc (`HT-API-01`…`HT-API-16`). `appointmentSelect` liệt kê cột tường minh nên cột mới `reschedule_count DEFAULT 0` không xuất hiện trong response cũ. 14 test `tests/api.test.js` và bộ `tests/regression/` giữ nguyên 100%. |
| **II. Không thêm dependency runtime** | **PASS** | Chỉ dùng `express` và `pg`. Xử lý múi giờ `Asia/Ho_Chi_Minh` (UTC+7) và cơ chế inject clock dùng hoàn toàn `Date` chuẩn của Node.js 20 và `AT TIME ZONE` của PostgreSQL 16 (`src/utils/clock.js`). |
| **III. Kiến trúc phân lớp, không nhảy tầng** | **PASS** | `reschedules.routes.js` chỉ nhận/trả HTTP rồi gọi service; `rescheduleService.js` chứa toàn bộ luật nghiệp vụ, kiểm tra quyền sở hữu và quản lý transaction, chỉ gọi xuống repository (`rescheduleRepository`, `slotRepository`, `appointmentRepository`) — **không gọi `appointmentService` hay `offerService`**. Hook `offerService.triggerForSlot(oldSlotId)` đặt tại **route** sau khi transaction đã commit. |
| **IV. SQL thuần, tham số hóa, không ORM** | **PASS** | Toàn bộ truy vấn trong `rescheduleRepository.js` viết bằng SQL thuần tham số hóa (`$1, $2, …`), không nối chuỗi dữ liệu người dùng, không dùng ORM/query builder. |
| **V. Đổi trạng thái đồng thời phải an toàn** | **PASS** | Giao dịch `BEGIN…COMMIT` khóa dòng `appointments FOR UPDATE` rồi khóa 2 dòng `slots` theo `ORDER BY s.id ASC FOR UPDATE OF s`. Hai unique index ở PostgreSQL (`one_active_appointment_per_slot` có sẵn + `one_reschedule_per_appointment` mới) cùng `CHECK (reschedule_count BETWEEN 0 AND 1)` làm lớp phòng thủ cuối. |
| **VI. Không quy tắc nghiệp vụ nào thiếu mã và nguồn quyết định** | **PASS** | Toàn bộ 14 quy tắc `RS-BR-01`…`RS-BR-14` có mã ổn định, nguồn quyết định tường minh (`Human 2026-12-27` / Hiến pháp / `HT-BR-*`) và thành phần chịu trách nhiệm duy nhất (xem `spec.md` & `data-model.md` §5); không còn mục mở nào bị tự suy diễn. |
| **VII. Tài liệu trước, code sau** | **PASS** | `spec.md` đã qua `/speckit-clarify`; `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` hoàn tất trước khi sinh task/code. Theo quyết định `Human` (2026-12-28), không sửa `specs/001-waitlist-management/spec.md` — hành vi kích hoạt danh sách chờ khi đổi lịch được đặc tả tại `RS-BR-11` của `002-appointment-rescheduling/spec.md` và tham chiếu tới `FR-006`. |
| **VIII. Kiểm thử từ tiêu chí chấp nhận, không từ code** | **PASS** *(chuyển tiếp sang `/speckit-tasks`)* | Mọi kịch bản `RS-AC-1.1`…`RS-AC-4.5` sẽ có test tự động gắn mã `[RS-AC-x.y]` trong tiêu đề; bắt buộc có kiểm thử đồng thời cho cả 2 unique index chạm tới (`RS-AC-1.6` trên `one_active_appointment_per_slot` và `RS-AC-2.2` trên `one_reschedule_per_appointment`). |
| **Ràng buộc kỹ thuật bổ sung** *(stack, quyền sở hữu ở service, lỗi tiếng Việt, migrate/seed idempotent)* | **PASS** | Giữ nguyên stack cố định; kiểm tra quyền sở hữu cho cả 4 endpoint F02 ở `rescheduleService`; error middleware cục bộ của `reschedules.routes.js` đảm bảo thông báo tiếng Việt ngắn gọn không lộ SQL; `migrate.js` dùng `IF NOT EXISTS` / khối `DO $$` idempotent, không đụng `seed.js`, không ghi đè dữ liệu người dùng. |

### 2. Đối chiếu Governance cho mã do AI sinh (3 Hard Gates + 5 mục kiểm `G1, G2, G3, G5, G8`)

| Cổng / Mục kiểm | Yêu cầu của Constitution v1.1.0 | Thiết kế đáp ứng & Cách kiểm chứng Yes/No |
| --- | --- | --- |
| **Hard Gate 1 — Analyze** | `/speckit-analyze` không còn finding `CRITICAL`/`HIGH` trước khi `/speckit-implement` | Toàn bộ mã `RS-FR-*`, `RS-BR-*`, `RS-AC-*` được giữ đồng bộ xuyên suốt `spec.md` ↔ `plan.md` ↔ `data-model.md` ↔ `contracts/reschedule-api.md` để sẵn sàng qua `/speckit-tasks` và `/speckit-analyze`. |
| **Hard Gate 2 — Test** | `npm test` và `npm run lint` xanh, và `tests/api.test.js` (14 test cũ) không bị sửa | Chạy với `DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"`; kiểm chứng `git diff tests/api.test.js tests/regression/` rỗng. |
| **Hard Gate 3 — Pre-merge** | Checklist trước merge đạt 100% "Yes" | Kiểm tra đủ 5 mục `G1, G2, G3, G5, G8` dưới đây sau khi hiện thực. |
| **`G1`** *(Traceability AC → Test)* | Mọi tiêu chí chấp nhận có ít nhất một test trỏ về (`RS-AC-x.y`) | Mỗi ca trong số **25 tiêu chí** (`RS-AC-1.1`…`1.9`, `2.1`…`2.6`, `3.1`…`3.5`, `4.1`…`4.5`) có ít nhất một test gắn nhãn `[RS-AC-x.y]` trong `tests/reschedule.test.js` (và `tests/e2e/reschedule.spec.js` cho `RS-AC-4.4`, `RS-AC-4.5`). |
| **`G2`** *(Business Rules & Nguồn)* | Mọi business rule có mã ổn định và nguồn quyết định; chỗ thiếu gắn `[CẦN XÁC NHẬN]` | 14 quy tắc `RS-BR-01`…`RS-BR-14` đều đã được chốt nguồn quyết định trong `spec.md` và ánh xạ 1–1 sang tầng thực thi trong `data-model.md` §5; 0 quy tắc thiếu mã/nguồn. |
| **`G3`** *(Ownership ở Service + Test 403)* | Mọi kiểm tra quyền sở hữu nằm ở tầng service và có test trả `403` | `rescheduleService` kiểm tra `user.role === 'patient' && appt.patient_id !== user.patientId` cho cả đổi lịch (`RS-AC-1.4`), xem lịch sử (`RS-AC-4.3`) và xem khung giờ gợi ý; mỗi luồng có test tích hợp xác nhận trả đúng `403 Không đủ quyền`. |
| **`G5`** *(Hook an toàn & Không đổi response cũ)* | Hook vào endpoint cũ có test chứng minh response cũ không đổi; hook `offerService` đặt ở route sau commit trong `try/catch` | (1) F02 **không móc thêm hook vào 16 endpoint cũ** và không sửa response `HT-API-13`/`14` (`tests/api.test.js` + `tests/regression/` chứng minh 16 endpoint cũ giữ nguyên 100%). (2) Trên endpoint đổi lịch mới `POST /api/appointments/:id/reschedule`, hook `await offerService.triggerForSlot(result.oldSlotId)` đặt ở `src/routes/reschedules.routes.js` **sau commit** bên trong `try { ... } catch (error) { console.error(error); }`, kèm ca kiểm thử mock `offerService.triggerForSlot` ném lỗi để chứng minh response đổi lịch vẫn trả `200` nguyên vẹn (`RS-AC-3.2`). |
| **`G8`** *(Tài liệu trước code & Re-analyze)* | Tài liệu được sửa trước code; analyze chạy lại sau implement | Tài liệu F02 (`spec.md`, `plan.md`, `data-model.md`, `contracts/`) được cập nhật trước khi viết code (không sửa `specs/001-waitlist-management/spec.md`, chỉ tham chiếu `FR-006` từ `RS-BR-11`); sau `/speckit-implement` chạy lại `/speckit-analyze` để xác nhận không lệch tài liệu–code. |

### 3. Đánh giá lại sau Phase 1 (Post-Design Re-check)

Sau khi hoàn thiện [`research.md`](./research.md), [`data-model.md`](./data-model.md), [`contracts/reschedule-api.md`](./contracts/reschedule-api.md) và [`quickstart.md`](./quickstart.md):
- Lược đồ dữ liệu trong `data-model.md` chỉ thêm 1 cột có `DEFAULT 0` trên `appointments` và 1 bảng lịch sử độc lập `appointment_reschedule_history` có `UNIQUE INDEX one_reschedule_per_appointment`, không thay đổi bất kỳ cột hay ràng buộc hiện có nào.
- Hợp đồng API trong `contracts/reschedule-api.md` chỉ thêm 4 đường dẫn mới, không trùng với bất kỳ endpoint nào trong 16 endpoint gốc hay 8 endpoint của Waitlist; thông tin tóm tắt lượt đổi cho giao diện được tách sang `GET /api/reschedule-summaries` để giữ bất biến tuyệt đối cho `GET /api/my-appointments` và `GET /api/appointments`.
- Mọi kiểm tra quyền sở hữu, khóa dòng chống deadlock theo `ORDER BY s.id ASC FOR UPDATE OF s`, quy đổi múi giờ `Asia/Ho_Chi_Minh` (UTC+7) qua `clock.js`, và vị trí hook `offerService.triggerForSlot` tại route sau commit đều tuân thủ trọn vẹn Nguyên tắc I–VIII và `G1, G2, G3, G5, G8`.

**Kết luận**: Constitution Check **PASS 100%** ở cả hai mốc Trước Phase 0 và Sau Phase 1. Không phát sinh vi phạm nào cần đưa vào Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/002-appointment-rescheduling/
├── plan.md                      # Kế hoạch hiện thực tổng thể (file này)
├── research.md                  # Phase 0 — Phân tích trade-off 3 điểm kiến trúc chính & đồng bộ Waitlist
├── data-model.md                # Phase 1 — Mở rộng appointments, bảng appointment_reschedule_history, RS-BR-01..14
├── quickstart.md                # Phase 1 — Hướng dẫn kiểm chứng đầu-cuối & chạy bộ test trên medbook_test
├── contracts/
│   └── reschedule-api.md        # Phase 1 — Hợp đồng chi tiết 4 endpoint mới của F02
├── checklists/
│   └── requirements.md          # Checklist chất lượng đặc tả (đã có từ /speckit-specify)
└── tasks.md                     # Phase 2 (/speckit-tasks — chưa tạo ở bước /speckit-plan)
```

*(Ghi chú liên tính năng theo quyết định `Human` 2026-12-28: **không chỉnh sửa** `specs/001-waitlist-management/spec.md`; `RS-BR-11` trong `002-appointment-rescheduling/spec.md` tham chiếu tới `FR-006` cho sự kiện đổi lịch giải phóng khung giờ cũ.)*

### Source Code (repository root)

Giữ nguyên cấu trúc dự án đơn nguyên khối phân lớp hiện có (`src/routes` → `src/services` → `src/repositories`) và giao diện tĩnh thuần (`public/js/`):

```text
src/
├── db/
│   ├── migrate.js               # SỬA (additive, idempotent) — thêm cột appointments.reschedule_count + CHECK 0..1,
│   │                            #   bảng appointment_reschedule_history + UNIQUE INDEX one_reschedule_per_appointment
│   ├── pool.js                  # KHÔNG ĐỔI
│   └── seed.js                  # KHÔNG ĐỔI (TRUNCATE ... CASCADE khi reset tự bao gồm bảng mới;
│                                #   lưu ý lỗi nền HT-GAP-01/02 khi restart với reset:false là ngoài phạm vi F02)
├── middleware/
│   ├── demoAuth.js              # KHÔNG ĐỔI
│   └── requireRole.js           # KHÔNG ĐỔI
├── utils/
│   ├── validate.js              # KHÔNG ĐỔI (giữ hành vi cũ cho luồng cũ)
│   └── clock.js                 # MỚI — nguồn thời gian có thể inject + helper quy đổi Asia/Ho_Chi_Minh (+07:00)
├── repositories/
│   ├── rescheduleRepository.js  # MỚI — SQL tham số hóa cho đổi lịch: khóa appointments FOR UPDATE,
│   │                            #   khóa 2 slot ORDER BY s.id ASC FOR UPDATE OF s, kiểm tra chồng giờ,
│   │                            #   cập nhật in-place, ghi/đọc appointment_reschedule_history, lọc slot gợi ý
│   ├── offerRepository.js       # SỬA (bounded) — đồng bộ startsWithin dùng clock.now() + AT TIME ZONE 'Asia/Ho_Chi_Minh'
│   └── (appointmentRepository.js, slotRepository.js, doctorRepository.js, waitlistRepository.js — KHÔNG ĐỔI)
├── services/
│   ├── rescheduleService.js     # MỚI — thực thi RS-BR-01..10, RS-BR-12, RS-BR-14; quản lý giao dịch nguyên tử;
│   │                            #   kiểm quyền sở hữu (403); KHÔNG gọi appointmentService hay offerService
│   ├── offerService.js          # SỬA (bounded, tùy chọn truyền clock.now() xuống startsWithin; giữ nguyên chữ ký cũ)
│   └── (appointmentService.js, slotService.js, authService.js, waitlistService.js — KHÔNG ĐỔI)
├── routes/
│   ├── reschedules.routes.js    # MỚI — 4 endpoint F02; tại POST /appointments/:id/reschedule gọi
│   │                            #   offerService.triggerForSlot(result.oldSlotId) sau commit trong try/catch riêng;
│   │                            #   kèm error handler cục bộ trả tiếng Việt không lộ SQL (RS-BR-14)
│   └── (appointments.routes.js, doctors.routes.js, auth.routes.js, waitlist.routes.js, offers.routes.js — KHÔNG ĐỔI)
└── errors.js                    # KHÔNG ĐỔI

public/
├── index.html                   # SỬA (additive) — thêm container modal/panel đổi lịch & xem lịch sử đổi lịch
├── styles.css                   # SỬA (additive) — style cho huy hiệu lượt đổi (0/1, 1/1), form đổi lịch & dòng lịch sử
└── js/
    ├── main.js                  # SỬA (bounded) — gắn sự kiện đóng/mở hộp thoại đổi lịch & nạp tóm tắt lượt đổi
    └── views/
        ├── reschedule.js        # MỚI — logic UI mở form đổi lịch (gợi ý slot cùng chuyên khoa, chọn type, nhập lý do)
        │                        #   và hiển thị lịch sử đổi lịch cho cả patient và staff
        ├── patient.js           # SỬA (bounded) — hiển thị huy hiệu 0/1 | 1/1, nút "Đổi lịch" và "Lịch sử đổi" ở Lịch của tôi
        └── staff.js             # SỬA (bounded) — hiển thị huy hiệu 0/1 | 1/1, nút "Đổi lịch" và "Lịch sử đổi" ở Lịch hẹn

server.js                        # SỬA (1 dòng mount) — app.use("/api", rescheduleRoutes)

tests/
├── api.test.js                  # TUYỆT ĐỐI KHÔNG ĐỔI (14 test gốc)
├── regression/                  # TUYỆT ĐỐI KHÔNG ĐỔI (bộ hồi quy 16 endpoint gốc + manifest.json)
├── waitlist.test.js             # KHÔNG ĐỔI (giữ xanh 100%)
├── reschedule.test.js           # MỚI — kiểm thử tích hợp & đồng thời phủ toàn bộ RS-AC-1.1..4.5, G1, G3, G5
└── e2e/
    └── reschedule.spec.js       # MỚI — kiểm thử giao diện E2E cho luồng đổi lịch & xem lịch sử (patient + staff)
```

**Structure Decision**: Duy trì kiến trúc đơn khối phân lớp 3 tầng (`routes` → `services` → `repositories`) hiện có của MedBook. Toàn bộ nghiệp vụ đổi lịch được cô lập trong bộ ba `reschedules.routes.js` → `rescheduleService.js` → `rescheduleRepository.js` cùng tiện ích `clock.js`, không chạm vào `appointmentService.js`, `appointments.routes.js` hay `appointmentRepository.js`, nhờ đó triệt tiêu rủi ro hồi quy lên 16 endpoint gốc trong khi vẫn phối hợp mượt mà với `offerService` qua hook sau commit tại tầng route.

## Complexity Tracking

*Không có bất kỳ vi phạm Constitution Check nào cần biện minh. Mọi đánh đổi thiết kế trong khuôn khổ Hiến pháp (update in-place vs tạo lịch mới, khóa phân cấp `appointments` + 2 dòng `slots` theo `ORDER BY s.id ASC FOR UPDATE OF s`, và module `clock.js` thuần Node.js chuẩn `UTC+7`) đã được phân tích và ghi nhận đầy đủ tại [`research.md`](./research.md).*
