# Tasks: Đổi lịch khám (Appointment Rescheduling — F02)

**Input**: Design documents from `/specs/002-appointment-rescheduling/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/reschedule-api.md](./contracts/reschedule-api.md), [quickstart.md](./quickstart.md)

**Governance**: `.specify/memory/constitution.md` (v1.1.0 — Nguyên tắc I–VIII, Hard Gate 1–3, `G1, G2, G3, G5, G8`) và `AGENTS.md`.

**Environment Note**: Mọi lệnh kiểm thử/migrate **BẮT BUỘC** đặt:
```bash
export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"
```

**Organization**: Task được nhóm theo User Story (`US1`–`US4`) để triển khai và kiểm thử độc lập; tách riêng các task chuyên biệt cho Behavior/403 tests (`G1, G3`), Concurrency tests (đổi cùng slot, bấm đúp, chống deadlock A↔B), test hook Waitlist (`G5`), E2E F02, `/speckit-converge`, chạy lại `/speckit-analyze` (`G8`), và `checklists/pre-merge.md`.

## Format: `- [ ] [TaskID] [P?] [Story?] Description with RS-FR/RS-BR/RS-AC and file path`

- **[P]**: Chạy song song được (khác file, không phụ thuộc task chưa hoàn tất).
- **[Story]**: Nhãn User Story (`[US1]`…`[US4]`) — chỉ gắn ở các Phase User Story.
- **Không sửa**: 16 endpoint gốc, `src/repositories/appointmentRepository.js` (`appointmentSelect`), `src/db/seed.js`, `tests/api.test.js`, `tests/regression/`, `package.json` (`dependencies`), và `specs/001-waitlist-management/spec.md`.

---

## Phase 1: Setup (Kiểm tra nền & rào chắn bảo toàn)

**Purpose**: Xác nhận DB test `medbook_test`, bộ kiểm thử nền xanh và khóa phạm vi các file không được phép sửa trước khi triển khai F02.

- [ ] T001 Verify baseline environment with `DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"`, run `npm run lint`, `npm run test:legacy`, and `npm run test:regression`, and confirm zero baseline edits in `package.json`, `tests/api.test.js`, and `tests/regression/` (`RS-FR-015`, `RS-BR-13`, `RS-AC-3.5`)
- [ ] T002 [P] Inspect `src/db/seed.js` and `src/repositories/appointmentRepository.js` to confirm `appointmentSelect` lists explicit columns only (no `SELECT *`) and `seed.js` requires no edits when `appointments.reschedule_count` and `appointment_reschedule_history` are added (`RS-FR-015`, `RS-FR-016`, `RS-BR-13`)

**Checkpoint**: Nền hiện trạng xanh 100%, không đụng chạm 16 endpoint cũ và bộ test hồi quy.

---

## Phase 2: Foundational (Hạ tầng dùng chung — Chặn mọi User Story)

**Purpose**: Lược đồ DB mở rộng idempotent, tiện ích đồng hồ/múi giờ `UTC+7`, các hàm SQL khóa dòng nền tảng và khung router kèm error handler tiếng Việt cục bộ.

**⚠️ CRITICAL**: Không bắt đầu `US1`–`US4` cho tới khi hoàn tất Phase 2.

- [ ] T003 Update `src/db/migrate.js` idempotently (`IF NOT EXISTS` and `DO $$` checking `pg_constraint`) to add `appointments.reschedule_count` (`appointments_reschedule_count_check`), table `appointment_reschedule_history` (`id`, `appointment_id`, `old_slot_id`, `new_slot_id`, `old_status`, `new_status`, `old_type`, `new_type`, `performed_by_user_id`, `performed_by_role`, `reason`, `created_at`), and `UNIQUE INDEX one_reschedule_per_appointment` per `data-model.md` §1–§2; run `npm run db:migrate` twice on `medbook_test` to confirm idempotency (`RS-FR-005`, `RS-FR-006`, `RS-FR-007`, `RS-FR-011`, `RS-FR-016`, `RS-BR-04`, `RS-BR-05`, `RS-BR-10`)
- [ ] T004 [P] Create `src/utils/clock.js` (0 runtime deps, pure Node.js 20) exporting `CLINIC_TZ = "Asia/Ho_Chi_Minh"`, `CLINIC_OFFSET = "+07:00"`, `now()`, `setNow(fnOrDate)`, `reset()`, `slotStartToInstant(dateStr, timeStr)` (accepting both `HH:MM` and `HH:MM:SS(.sss)` so second/ms precision is never truncated), `clinicToday(nowDate)`, and `formatClinicDateTime(date)` (`YYYY-MM-DD HH:MM` UTC+7) per `research.md` §3 (`RS-FR-008`, `RS-BR-08`, `RS-AC-2.3`, `RS-AC-2.4`)
- [ ] T005 [P] Create `src/repositories/rescheduleRepository.js` (parameterized SQL `$1, $2, …` only, zero ORM) with core primitives: `lockAppointmentForUpdate` (reading `appointments.id`, `appointments.patient_id`, `appointments.slot_id`, `appointments.status`, `appointments.type`, `appointments.reschedule_count` per `data-model.md` §1), `lockSlotsInOrderForUpdate` (`WHERE s.id IN ($1, $2) ORDER BY s.id ASC FOR UPDATE OF s` joined with `doctors` for `specializationId`, selecting both `to_char(s.start_time, 'HH24:MI') AS "startTime"` and `to_char(s.start_time, 'HH24:MI:SS') AS "startTimeExact"` per `research.md` §2), `hasPendingOfferForSlot(client, slotId)` (checks `appointment_offers WHERE slot_id = $1 AND status = 'pending'` per `RS-BR-03` / `Human` 2026-12-28), `hasOverlappingAppointment` (`new.start_time < other.end_time AND new.end_time > other.start_time`, same date, excluding `a.id <> appointmentId`), `updateAppointmentReschedule` (in-place update of `appointments.slot_id`, `appointments.status`, `appointments.type`, `appointments.reschedule_count` per `data-model.md` §1), `insertHistory` (append-only insert into `appointment_reschedule_history` citing `appointment_id`, `old_slot_id`, `new_slot_id`, `old_status`, `new_status`, `old_type`, `new_type`, `performed_by_user_id`, `performed_by_role`, `reason`, `created_at` per `data-model.md` §2), and `findAppointmentView` (`RS-FR-005`, `RS-FR-006`, `RS-FR-008`, `RS-FR-009`, `RS-FR-011`, `RS-BR-03`, `RS-BR-04`, `RS-BR-05`, `RS-BR-06`, `RS-BR-09`, `RS-BR-10`)
- [ ] T006 Create `src/routes/reschedules.routes.js` skeleton with strict positive `INT4` parser (`/^[1-9]\d*$/` and `1 <= n <= 2147483647`), strict calendar `YYYY-MM-DD` date validator (`Date.UTC` round-trip rejecting impossible dates like `2026-02-31`), plain-object `req.body` guard, `demoAuth` middleware, and local error-handling middleware returning short Vietnamese `{ error }`, mapping `23505` / `23514` → `409`, and masking unexpected errors as `500 { error: "Lỗi máy chủ, vui lòng thử lại sau" }` (`RS-FR-014`, `RS-BR-14`, `RS-AC-1.8`)
- [ ] T007 Mount `reschedules.routes.js` in `server.js` via single additive line `app.use("/api", rescheduleRoutes)` without modifying existing route mounts or global error handling (`RS-FR-015`, `RS-BR-13`) — depends on T006

**Checkpoint**: Lược đồ DB, `clock.js`, repository lõi và router đã sẵn sàng cho `US1`–`US4`.

---

## Phase 3: User Story 1 - Bệnh nhân và nhân viên đổi lịch hẹn sang khung giờ còn trống (Priority: P1) 🎯 MVP

**Goal**: Cho phép bệnh nhân (lịch của mình) và `staff` (mọi lịch) đổi lịch hẹn `booked`/`confirmed` sang khung giờ trống khác trong một giao dịch nguyên tử in-place, đưa trạng thái về `booked`, giải phóng slot cũ và lưu 1 bản ghi lịch sử bất biến.

**Independent Test**: Gọi `POST /api/appointments/:id/reschedule` với lịch hợp lệ (chủ sở hữu và `staff`), xác minh giữ nguyên `appointments.id`, `slotId` mới, `status = "booked"`, `oldSlot = "available"`, `newSlot = "booked"`, `rescheduleCount = 1`, `items.length = 1`; bệnh nhân khác bị `403 Không đủ quyền`; đầu vào sai bị `400` không đổi dữ liệu.

- [ ] T008 [US1] Create `src/services/rescheduleService.js` implementing `validateRescheduleInput` (strict positive `INT4` `appointmentId`/`newSlotId` `1..2147483647`, ignore any `id`/`appointmentId` in body, strict `type` in `in_person`/`online` or keep current, optional `reason` trimmed per `data-model.md` §2 `appointment_reschedule_history.reason`) and transactional `rescheduleAppointment({ appointmentId, user, newSlotId, type, reason, now = clock.now() })` enforcing hierarchical locks (`appointments` → 2 `slots` `ORDER BY s.id ASC FOR UPDATE OF s`), ownership check (`user.role === 'patient' && appt.patient_id !== user.patientId` → `403 Không đủ quyền`), `cancelled` block (`409`), `newSlotId === oldSlotId` (`400`), missing `newSlot` (`404`), `newSlot.status !== 'available'` (`409 Khung giờ không còn trống`), `confirmed` → `booked` reset, in-place update (`appointments.slot_id`, `appointments.status`, `appointments.type`, `appointments.reschedule_count` per `data-model.md` §1), `slotRepository.updateStatus` (`oldSlot → 'available'`, `newSlot → 'booked'`), `insertHistory`, and `ROLLBACK` on failure (`23505` / `23514` → `409`); **MUST NOT call `appointmentService` or `offerService`** (Principle III); return `{ appointment, oldSlotId }` (`RS-FR-001`…`RS-FR-005`, `RS-FR-009`, `RS-FR-011`, `RS-FR-014`, `RS-BR-01`…`RS-BR-03`, `RS-BR-05`, `RS-BR-09`, `RS-BR-10`, `RS-BR-14`, `RS-AC-1.1`…`RS-AC-1.5`, `RS-AC-1.7`…`RS-AC-1.9`) — depends on T003, T004, T005
- [ ] T009 [US1] Implement `POST /api/appointments/:id/reschedule` in `src/routes/reschedules.routes.js` per `contracts/reschedule-api.md` §1 (explicitly extract `{ newSlotId, type, reason }` from `req.body`, invoke `rescheduleService.rescheduleAppointment`, return `200 { data: result.appointment }`) (`RS-FR-001`, `RS-FR-014`, `RS-BR-01`, `RS-BR-14`, `RS-AC-1.1`…`RS-AC-1.9`) — depends on T006, T007, T008
- [ ] T010 [US1] **Behavior/403 tests (`G1, G3`) — US1**: Create `tests/reschedule.test.js` with tests tagged `[RS-AC-1.1]`, `[RS-AC-1.2]` (missing slot `404` & `booked`/blocked `409 Khung giờ không còn trống`), `[RS-AC-1.3]` (same slot `400`), `[RS-AC-1.4]` (patient B → `403 Không đủ quyền`, zero side effects), `[RS-AC-1.5]` (`cancelled` → `409`), `[RS-AC-1.7]` (`confirmed` → `booked`, history captures `oldStatus: "confirmed"`, `newStatus: "booked"`), `[RS-AC-1.8]` (missing/invalid `newSlotId`, `"1abc"`, invalid `type` not silently changed, `reason` > 500 chars, no SQL leak), `[RS-AC-1.9]` (`staff` reschedules for patient A, history records `performedBy.role: "staff"`, `rescheduleCount: 1`), and **1 simulated unexpected DB error test** proving the `500` error handler masks SQL/table names behind `{ error: "Lỗi máy chủ, vui lòng thử lại sau" }` (`RS-BR-14`); seed fixture slots `>= 12h` ahead in same specialty so tests remain green after Phase 4 (`RS-FR-001`…`RS-FR-005`, `RS-FR-009`, `RS-FR-014`, `RS-BR-01`…`RS-BR-03`, `RS-BR-09`, `RS-BR-14`) — depends on T009

**Checkpoint**: `US1` (MVP) hoạt động độc lập và đã có test behavior + `403` (`G1, G3`).

---

## Phase 4: User Story 2 - Kiểm soát điều kiện hợp lệ và giới hạn số lần đổi lịch (Priority: P1)

**Goal**: Áp đặt đủ 4 chốt chặn nghiệp vụ trong giao dịch: giới hạn 1 lần đổi (chung `patient`/`staff`), cutoff `>= 12 giờ` và chặn slot đích `<= now` theo `Asia/Ho_Chi_Minh` (UTC+7, chính xác đến ms), cùng chuyên khoa, và chặn chồng khoảng giờ với lịch hoạt động khác.

**Independent Test**: Dùng `clock.setNow(...)` (kể cả mốc nhạy cảm `02:30` sáng UTC+7) thử từng trường hợp vi phạm ⇒ tất cả trả `409` đúng thông báo tiếng Việt, giữ nguyên slot cũ, `rescheduleCount = 0` và không sinh lịch sử.

- [ ] T011 [US2] Add `US2` rule enforcement in `rescheduleAppointment` in `src/services/rescheduleService.js` following `data-model.md` §6 order: check `appointments.reschedule_count >= 1` (per `data-model.md` §1) → `409 Lịch hẹn đã hết lượt đổi`; check `oldSlotStart - now < 12 * 3600 * 1000` (exact ms using `startTimeExact` `HH24:MI:SS` via `clock.slotStartToInstant`, UTC+7) → `409 Chỉ được đổi lịch trước giờ khám ít nhất 12 giờ`; check `newSlot.specializationId !== oldSlot.specializationId` → `409 Chỉ được đổi sang khung giờ trong cùng chuyên khoa` (allow different doctor in same specialty); check `newSlotStart <= now` (exact ms using `startTimeExact` `HH24:MI:SS`, UTC+7) → `409 Không thể đổi sang khung giờ đã qua`; check `rescheduleRepository.hasPendingOfferForSlot(client, newSlotId)` → `409 Khung giờ đang được giữ cho danh sách chờ` (`Human` 2026-12-28); check `rescheduleRepository.hasOverlappingAppointment` → `409 Khung giờ mới trùng thời gian với lịch hẹn khác` (`RS-FR-004`, `RS-FR-007`, `RS-FR-008`, `RS-BR-03`, `RS-BR-04`, `RS-BR-06`, `RS-BR-07`, `RS-BR-08`, `RS-AC-2.1`, `RS-AC-2.3`…`RS-AC-2.6`, `RS-AC-3.3`) — depends on T008
- [ ] T012 [US2] **Behavior/403 & Boundary tests (`G1`) — US2**: Extend `tests/reschedule.test.js` using `clock.setNow(...)` + `test.afterEach(() => clock.reset())` with tests tagged `[RS-AC-2.1]` (2nd reschedule by `patient` or `staff` → `409`), `[RS-AC-2.3]` (`11h59m59s` → `409` vs `12h00m00s` → `200`, including sensitive window `2026-12-28T02:30:00+07:00` AND non-zero seconds slot `14:30:45` at `now = 2026-12-28T02:30:45+07:00` → `200`), `[RS-AC-2.4]` (`newSlotStart === now` and past → `409` vs future → `200` across `00:00–07:00` UTC+7, including `newSlot = 14:30:45` at `now = 14:30:10+07:00` → `200`), `[RS-AC-2.5]` (overlapping active appointment → `409`, edge-touching `old.end_time == new.start_time` allowed, excludes self appointment), and `[RS-AC-2.6]` (different specialty → `409`, same specialty + different doctor → `200`) (`RS-FR-004`, `RS-FR-007`, `RS-FR-008`, `RS-BR-04`, `RS-BR-06`…`RS-BR-08`) — depends on T010, T011

**Checkpoint**: `US1` và `US2` hoàn tất; toàn bộ luật kiểm soát đầu vào, sở hữu và thời gian `UTC+7` đã được khóa chặt.

---

## Phase 5: User Story 3 - Giải phóng khung giờ cũ và phối hợp an toàn với danh sách chờ (Priority: P2)

**Goal**: Đồng bộ chuẩn thời gian `Asia/Ho_Chi_Minh` cho `offerRepository.startsWithin`, gắn hook `offerService.triggerForSlot(oldSlotId)` tại tầng route sau commit trong `try/catch` riêng để lỗi Waitlist không làm hỏng kết quả đổi lịch, và bảo toàn hợp đồng 16 endpoint cũ.

**Independent Test**: Đổi lịch thành công khi có ứng viên Waitlist phù hợp ⇒ tự động tạo đề xuất `pending` cho `oldSlot`; mock `offerService.triggerForSlot` ném lỗi ⇒ API đổi lịch vẫn trả `200`; đổi lịch sang slot đang có offer `pending` ⇒ bị từ chối `409 Khung giờ đang được giữ cho danh sách chờ`.

- [ ] T013 [P] [US3] Update `startsWithin(client, slotId, minutes, now = clock.now())` in `src/repositories/offerRepository.js` to compare `(((date + start_time) AT TIME ZONE 'Asia/Ho_Chi_Minh') - $3::timestamptz) < ($2 * interval '1 minute')` and pass `clock.now()` optionally from `triggerForSlot` in `src/services/offerService.js` while keeping the `triggerForSlot(slotId)` signature intact (`RS-FR-008`, `RS-FR-010`, `RS-BR-08`, `RS-BR-11`, `RS-AC-3.2`) — depends on T004
- [ ] T014 [US3] Add post-commit Waitlist hook in `src/routes/reschedules.routes.js` immediately after `await rescheduleService.rescheduleAppointment(...)` returns: `try { await offerService.triggerForSlot(result.oldSlotId); } catch (error) { console.error(error); }` before sending `res.json({ data: result.appointment })` (Principle III, `RS-FR-010`, `RS-BR-11`, `RS-AC-3.2`, `G5`) — depends on T009, T013
- [ ] T015 [US3] **Test hook Waitlist (`G5`) — US3**: Extend `tests/reschedule.test.js` with tests tagged `[RS-AC-3.1]` (released `oldSlot` returns to `available` and can be booked by another patient), `[RS-AC-3.2]` (auto-creates `pending` Waitlist offer for `oldSlot` with 15-min TTL when eligible, **AND** mocking `offerService.triggerForSlot` to throw still returns `200` with committed reschedule data and zero rollback), `[RS-AC-3.3]` (rescheduling into `newSlot` holding a `pending` offer is **rejected** with `409 Khung giờ đang được giữ cho danh sách chờ`, leaving the `pending` offer intact and old slot still `booked`, per `Human` 2026-12-28), `[RS-AC-3.4]` (patient holding `pending` offer for slot C reschedules another appointment to clashing slot D; accepting offer C later triggers clash protection/`superseded`), and `[RS-AC-3.5]` (verify `GET /api/my-appointments` and `GET /api/appointments` omit `reschedule_count` and keep exact legacy payload) (`RS-FR-010`, `RS-FR-015`, `RS-BR-03`, `RS-BR-11`, `RS-BR-13`) — depends on T012, T014

**Checkpoint**: Phối hợp đổi lịch ↔ Waitlist an toàn sau commit, đã kiểm chứng `G5` và không phá hợp đồng cũ.

---

## Phase 6: User Story 4 - Lưu và xem lịch sử đổi lịch trên API và giao diện (Priority: P3)

**Goal**: Cung cấp 3 endpoint đọc mới (`reschedule-history`, `reschedule-options`, `reschedule-summaries`) có kiểm quyền sở hữu ở service, cùng giao diện đổi lịch & xem lịch sử cho cả `patient` và `staff` mà không sửa response của `HT-API-13`/`14`.

**Independent Test**: Sau khi đổi lịch (có lý do), gọi API lịch sử/gợi ý/tóm tắt với chủ sở hữu (`200`), `staff` (`200`) và bệnh nhân khác (`403`); thao tác đầy đủ trên UI **Lịch của tôi** (`patient`) và **Lịch hẹn** (`staff`).

- [ ] T016 [US4] Add read queries in `src/repositories/rescheduleRepository.js`: `findHistoryByAppointmentId` (joining `slots`, `doctors`, `specializations`, `users` for `oldSlot`, `newSlot`, `performedBy`, plus `appointment_reschedule_history.old_status`, `new_status`, `old_type`, `new_type`, `reason`, `created_at` per `data-model.md` §2), `findRescheduleOptions` (`available`, **no `pending` Waitlist offer** per `Human` 2026-12-28, same specialty, `<> currentSlotId`, future via `((s.date + s.start_time) AT TIME ZONE 'Asia/Ho_Chi_Minh') > $n::timestamptz` using injected `nowDate` from `clock.now()`, non-overlapping with other `booked`/`confirmed` appointments of `patientId`, optional `date`, sorted `ORDER BY s.date ASC, s.start_time ASC, d.name ASC`), and `findRescheduleSummaries` (`patientId` filter for `patient`, optional `date`) (`RS-FR-012`, `RS-FR-013`, `RS-BR-03`, `RS-BR-08`, `RS-BR-10`, `RS-BR-12`, `RS-AC-4.1`, `RS-AC-4.5`) — depends on T005
- [ ] T017 [US4] Implement `getRescheduleHistory`, `listRescheduleOptions`, and `listRescheduleSummaries` in `src/services/rescheduleService.js` enforcing service-layer ownership (`patient` on another patient's appointment → `403 Không đủ quyền`), passing `now = clock.now()` into `findRescheduleOptions`, returning `slots: []` when `!canReschedule`, and computing `canReschedule` / `ineligibleReason` in exact priority order (`cancelled` → `"Lịch hẹn đã bị hủy"`, `appointments.reschedule_count >= 1` per `data-model.md` §1 → `"Lịch hẹn đã hết lượt đổi"`, `< 12h` cutoff UTC+7 using `startTimeExact` → `"Chỉ được đổi lịch trước giờ khám ít nhất 12 giờ"`) (`RS-FR-002`, `RS-FR-012`, `RS-FR-013`, `RS-BR-01`, `RS-BR-08`, `RS-BR-12`, `RS-AC-4.1`…`RS-AC-4.5`) — depends on T011, T016
- [ ] T018 [US4] Wire `GET /api/appointments/:id/reschedule-history`, `GET /api/appointments/:id/reschedule-options`, and `GET /api/reschedule-summaries` (validating `?date=YYYY-MM-DD` uniformly for **both** `patient` and `staff`) in `src/routes/reschedules.routes.js` per `contracts/reschedule-api.md` §2–§4 (`RS-FR-012`, `RS-FR-013`, `RS-FR-014`, `RS-BR-12`, `RS-BR-14`) — depends on T014, T017
- [ ] T019 [P] [US4] Add modal/panel containers for reschedule form and history viewer in `public/index.html` and additive styles for `0/1` / `1/1` badges, slot option items, and history entries in `public/styles.css` (`RS-FR-013`, `RS-AC-4.4`, `RS-AC-4.5`)
- [ ] T020 [P] [US4] Create `public/js/views/reschedule.js` (vanilla ES module) calling `/api/appointments/:id/reschedule-options`, `/api/appointments/:id/reschedule`, `/api/appointments/:id/reschedule-history`, and `/api/reschedule-summaries` to render future same-specialty available slots, `type` selector (`in_person`/`online`), optional `reason` textarea (`<= 500`), Vietnamese success/error messages, and full history details (`RS-FR-013`, `RS-FR-014`, `RS-BR-10`, `RS-BR-12`, `RS-BR-14`, `RS-AC-4.1`, `RS-AC-4.4`, `RS-AC-4.5`)
- [ ] T021 [US4] Update `public/js/views/patient.js`, `public/js/views/staff.js`, and `public/js/main.js` (bounded additive edits preserving existing DOM hooks) to load `/api/reschedule-summaries`, display `0/1` / `1/1` badge + **Đổi lịch** (enabled when `canReschedule`) + **Lịch sử đổi** buttons on both **Lịch của tôi** and **Lịch hẹn**, and refresh views after reschedule completes (`RS-FR-013`, `RS-AC-4.4`, `RS-AC-4.5`) — depends on T018, T019, T020
- [ ] T022 [US4] **Behavior/403 tests (`G1, G3`) — US4**: Extend `tests/reschedule.test.js` with tests tagged `[RS-AC-4.1]` (history payload includes `oldSlot`, `newSlot`, statuses, types, `performedBy`, `rescheduledAt`, `reason`; unrescheduled appointment returns `items: []`), `[RS-AC-4.2]` (rejected reschedules add zero history rows and keep `rescheduleCount: 0`), `[RS-AC-4.3]` (patient B → `403 Không đủ quyền` on `GET .../reschedule-history` and `GET .../reschedule-options`; `GET /api/reschedule-summaries` isolates patient A's rows only), and `staff` receives `200` on any appointment's history/options/summaries (`RS-FR-012`, `RS-BR-10`, `RS-BR-12`) — depends on T015, T018

**Checkpoint**: Cả 4 User Story (`US1`–`US4`) hoàn tất trên API lẫn UI, đủ `G1`, `G3`, `G5`.

---

## Phase 7: Kiểm thử Đồng thời & E2E F02 (Concurrency & UI Verification)

**Purpose**: Chứng minh an toàn đồng thời bảo vệ cả hai unique index (`one_active_appointment_per_slot`, `one_reschedule_per_appointment`), không deadlock `A↔B`, và xác thực luồng giao diện đầu-cuối cho cả `patient` và `staff`.

- [ ] T023 **Concurrency tests (đổi cùng slot, bấm đúp, chống deadlock A↔B)**: Extend `tests/reschedule.test.js` using `Promise.all` covering 3 dedicated concurrent cases: (1) `[RS-AC-1.6]` **đổi cùng slot** — two concurrent `reschedule` requests (and `reschedule` vs `POST /api/appointments` booking) targeting the same available slot B ⇒ exactly 1 succeeds (`200`/`201`), 1 fails (`409 Khung giờ không còn trống`), loser's old slot remains `booked` (`one_active_appointment_per_slot`); (2) `[RS-AC-2.2]` **bấm đúp đổi cùng lịch hẹn** — two concurrent `reschedule` requests for the same `appointmentId` targeting two distinct available slots (including simultaneous `patient` + `staff`) ⇒ exactly 1 succeeds (`reschedule_count = 1`, 1 history row), 1 fails (`409`), `one_reschedule_per_appointment`; (3) **chống deadlock A↔B** — two concurrent `reschedule` requests targeting reversed pairs (`appt1: slot A → slot B` vs `appt2: slot B → slot A`) serialize via `ORDER BY s.id ASC FOR UPDATE OF s` and both return clean `409` with zero PostgreSQL `40P01` deadlock / `500`, plus concurrent `reschedule` vs `POST /api/appointments/:id/cancel` on the same `appointmentId` yields 1 × `200` and 1 × `409` with zero `40P01`/`500` (`RS-FR-006`, `RS-BR-03`, `RS-BR-04`, `RS-BR-05`) — depends on T022
- [ ] T024 [P] **E2E F02**: Create `tests/e2e/reschedule.spec.js` (no `.only`/`.skip`/`.todo`/`.fixme` per `scripts/check-traceability.js`) covering `[RS-AC-4.4]` (staff views history for any appointment and reschedules on behalf of patient, badge updates `0/1 → 1/1`, status resets to `booked`) and `[RS-AC-4.5]` (patient opens **Lịch của tôi**, verifies badge `0/1`, modal suggests only future same-specialty available slots, selects new `type` + optional `reason`, submits, verifies Vietnamese success message, updated slot + `booked` status + `1/1` badge, opens history modal to confirm details, and verifies short Vietnamese error on invalid/failed action) (`RS-FR-013`, `RS-BR-01`, `RS-BR-12`, `RS-BR-14`) — depends on T021

**Checkpoint**: Bộ test đơn vị/tích hợp/behavior/403/hook Waitlist/concurrency/E2E F02 đầy đủ 100% (`25/25 RS-AC-*`).

---

## Phase 8: Polish, Convergence, Re-Analyze & Pre-Merge Gate (`Hard Gate 1–3`, `G8`)

**Purpose**: Đóng toàn bộ 3 Hard Gate trong Constitution v1.1.0 trước khi merge vào `main`.

- [ ] T025 Run full verification suite on `DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"`: `npm run lint`, `npm run db:migrate` (twice), `npm run test:legacy` (14/14), `npm run test:regression`, `npm test`, `npm run test:trace`, and `npm run test:e2e`; verify `git diff tests/api.test.js tests/regression/ package.json` is empty (`RS-FR-015`, `RS-FR-016`, `RS-BR-13`, `RS-AC-3.5`, Hard Gate 2) — depends on T023, T024
- [ ] T026 Validate end-to-end flows §1–§5 in `specs/002-appointment-rescheduling/quickstart.md` against the running server (record any unavailable environment tool such as Docker explicitly) (`RS-FR-001`…`RS-FR-016`, `SC-001`…`SC-006`) — depends on T025
- [ ] T027 Run `/speckit-converge` comparing implemented code/tests against `specs/002-appointment-rescheduling/spec.md`, `plan.md`, `data-model.md`, `contracts/reschedule-api.md`, and `tasks.md`; append any remaining unbuilt gap as new tasks in `specs/002-appointment-rescheduling/tasks.md` (`G8`, Principle VII) — depends on T025, T026
- [ ] T028 Re-run `/speckit-analyze` (`G8`) across `specs/002-appointment-rescheduling/spec.md`, `plan.md`, `data-model.md`, `contracts/reschedule-api.md`, `tasks.md`, and implemented source/test files; confirm **0 CRITICAL/HIGH findings** and full `RS-FR`/`RS-BR`/`RS-AC` traceability (`G1`, `G2`, `G3`, `G5`, `G8`) — depends on T027
- [ ] T029 Create and complete `specs/002-appointment-rescheduling/checklists/pre-merge.md` (modeled on `specs/001-waitlist-management/checklists/pre-merge.md`) recording exact command outputs and Yes/No evidence for **Hard Gate 1–3** and **`G1, G2, G3, G5, G8`** (100% Yes required before merge; explicitly list any unverified item) (`RS-BR-13`, Hard Gate 3) — depends on T028

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — starts immediately.
- **Phase 2 (Foundational)**: Depends on Phase 1 — BLOCKS all user stories (`US1`–`US4`).
- **Phase 3 (`US1`, P1 — MVP)**: Depends on Phase 2 (`T003`–`T007`).
- **Phase 4 (`US2`, P1)**: Depends on `T008` (service) and `T010` (shared `tests/reschedule.test.js`).
- **Phase 5 (`US3`, P2)**: `T013` can run in parallel immediately after `T004`; `T014` depends on `T009` + `T013`; `T015` depends on `T012` + `T014`.
- **Phase 6 (`US4`, P3)**: `T016` depends on `T005`; `T017` depends on `T011` + `T016`; `T018` depends on `T014` + `T017`; `T019` and `T020` can run in parallel anytime after Phase 2; `T021` depends on `T018`–`T020`; `T022` depends on `T015` + `T018`.
- **Phase 7 (Concurrency & E2E)**: `T023` depends on `T022` (same test file `tests/reschedule.test.js`); `T024` (`tests/e2e/reschedule.spec.js`) runs in parallel with `T023` after `T021`.
- **Phase 8 (Polish & Merge Gate)**: Sequential `T025 → T026 → T027 → T028 → T029`.

### Parallel Opportunities

- **Phase 1**: `T002 [P]` alongside `T001`.
- **Phase 2**: `T004 [P]` (`src/utils/clock.js`) and `T005 [P]` (`src/repositories/rescheduleRepository.js`) in parallel with `T003` (`src/db/migrate.js`) and `T006` (`src/routes/reschedules.routes.js`).
- **Phase 5**: `T013 [P]` (`offerRepository.js` / `offerService.js`) in parallel with `US1`/`US2` once `T004` completes.
- **Phase 6**: `T019 [P]` (`public/index.html` + `public/styles.css`) and `T020 [P]` (`public/js/views/reschedule.js`) in parallel with backend `US4` tasks (`T016`–`T018`).
- **Phase 7**: `T024 [P]` (`tests/e2e/reschedule.spec.js`) in parallel with `T023` (`tests/reschedule.test.js`) once `T021` completes.

*(Các task cùng sửa `tests/reschedule.test.js` (`T010`, `T012`, `T015`, `T022`, `T023`) và cùng sửa `src/routes/reschedules.routes.js` (`T006`, `T009`, `T014`, `T018`) được xếp tuần tự và **không** gắn `[P]` để tránh xung đột ghi đè.)*

### Parallel Example (after `T004` finishes)

```bash
Task T003: Update idempotent schema in src/db/migrate.js
Task T005: Create parameterized SQL primitives in src/repositories/rescheduleRepository.js
Task T013: Sync startsWithin UTC+7 in src/repositories/offerRepository.js & src/services/offerService.js
Task T019: Add modal/panel containers & styles in public/index.html & public/styles.css
Task T020: Create ES module UI view in public/js/views/reschedule.js
```

---

## Traceability Summary (`RS-FR` / `RS-BR` / `RS-AC`)

| Nhóm | Phạm vi | Task triển khai & kiểm thử |
| --- | --- | --- |
| **`RS-AC-1.1`…`1.9`** | `US1` (9 tiêu chí) | `T008`, `T009`, `T010` (`1.1–1.5, 1.7–1.9`), `T023` (`1.6`) |
| **`RS-AC-2.1`…`2.6`** | `US2` (6 tiêu chí) | `T004`, `T011`, `T012` (`2.1, 2.3–2.6`), `T023` (`2.2`) |
| **`RS-AC-3.1`…`3.5`** | `US3` (5 tiêu chí) | `T001`, `T002`, `T007`, `T013`, `T014`, `T015` (`3.1–3.5`), `T025` (`3.5`) |
| **`RS-AC-4.1`…`4.5`** | `US4` (5 tiêu chí) | `T016`–`T021`, `T022` (`4.1–4.3`), `T024` (`4.4–4.5`) |
| **`RS-BR-01`…`14`** | 14 quy tắc đã chốt | `T003`–`T029` (100% có nguồn `Human`/`Hiến pháp`/`HT-BR-*`) |
| **`RS-FR-001`…`016`** | 16 yêu cầu chức năng | `T001`–`T029` (100% phủ đủ) |
| **Dedicated Gates** | `G1, G3` / Concurrency / `G5` / E2E / Converge / `G8` / Pre-merge | `T010`+`T012`+`T022` (`G1, G3`), `T023` (Concurrency + deadlock A↔B), `T015` (Waitlist hook `G5`), `T024` (E2E F02), `T027` (`/speckit-converge`), `T028` (`/speckit-analyze`, `G8`), `T029` (`checklists/pre-merge.md`) |

---

## Implementation Strategy

### MVP First (`US1` + `US2`)

1. Hoàn tất Phase 1 (Setup) và Phase 2 (Foundational: `T003`–`T007`).
2. Triển khai Phase 3 (`US1`, `T008`–`T010`) để có luồng đổi lịch nguyên tử đầu tiên kèm test Behavior/403 (`G1, G3`).
3. Triển khai Phase 4 (`US2`, `T011`–`T012`) để khóa đủ cutoff `12 giờ`, `UTC+7`, chuyên khoa, chồng giờ và giới hạn `1 lần`.
4. **Dừng kiểm chứng**: `npm test` (trên `medbook_test`) xác nhận lõi P1 xanh hoàn toàn trước khi mở rộng `US3`/`US4`.

### Incremental Delivery

- Thêm Phase 5 (`US3`, `T013`–`T015`) — đồng bộ Waitlist `UTC+7` & hook sau commit (`G5`).
- Thêm Phase 6 (`US4`, `T016`–`T022`) — API lịch sử/gợi ý/tóm tắt và giao diện `patient`/`staff`.
- Chốt Phase 7 (`T023`–`T024`) — kiểm thử đồng thời (cùng slot, bấm đúp, chống deadlock A↔B) và E2E F02.
- Đóng Phase 8 (`T025`–`T029`) — full test/lint, quickstart, `/speckit-converge`, re-run `/speckit-analyze` (`G8`), và `checklists/pre-merge.md` (Hard Gate 1–3).
