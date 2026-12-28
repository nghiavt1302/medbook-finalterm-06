# Specification Quality Checklist: Đổi lịch khám (F02)

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-27
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] Focused on user value and business needs
- [x] Written in Vietnamese following `specs/001-waitlist-management/spec.md` style
- [x] All mandatory sections completed (User Scenarios, Edge Cases, Requirements, Key Entities, Success Criteria, Assumptions)
- [x] Traceability IDs defined consistently (`RS-FR-*`, `RS-BR-*`, `RS-AC-*`)
- [ ] Zero implementation details leak into specification *(ghi chú: có nhắc tên bảng/endpoint hiện trạng từ `context/boi-canh-chung/` và Hiến pháp Nguyên tắc I/II/III để giữ truy vết chính xác; không thiết kế chi tiết endpoint mới hay schema DDL cho F02)*

## Requirement Completeness

- [x] No `[CẦN XÁC NHẬN]` markers remain *(9 nhóm câu hỏi nghiệp vụ được cố ý gắn `[CẦN XÁC NHẬN]` theo yêu cầu người dùng & Hiến pháp Nguyên tắc VI — bắt buộc giải quyết qua `/speckit-clarify` trước khi `/speckit-plan`)*
- [x] Every requirement without `[CẦN XÁC NHẬN]` is testable and unambiguous
- [x] Success criteria are measurable (`SC-001` → `SC-006`)
- [x] Success criteria are technology-agnostic
- [x] Acceptance scenarios defined in Given–When–Then (`RS-AC-1.1` → `RS-AC-4.5`)
- [x] Edge cases identified (đồng thời, race với Waitlist, `HT-GAP-05/06/10/22/23`, dữ liệu sai định dạng)
- [x] Scope is clearly bounded (kèm Assumptions loại trừ email/SMS, quản lý hồ sơ bệnh nhân/bác sĩ)
- [x] Dependencies and references to `context/boi-canh-chung/02`, `08` and `001-waitlist-management/spec.md` identified

## Feature Readiness

- [x] Functional requirements map to business rules (`RS-BR-*`) and acceptance criteria (`RS-AC-*`)
- [x] User scenarios cover primary flows (đổi lịch, giới hạn/điều kiện, giải phóng slot & Waitlist, lịch sử & UI)
- [x] Feature preserves existing contract (16 endpoints, 14 legacy tests, Waitlist behavior)

## Notes

- Các mục chưa tích liên quan trực tiếp đến 9 nhóm `[CẦN XÁC NHẬN]` (tuân thủ Nguyên tắc VI: không tự suy diễn quy tắc nghiệp vụ khi thiếu thông tin). Chạy `/speckit-clarify` để chốt toàn bộ trước khi chuyển sang `/speckit-plan`.
- Cần rà soát lại hai tài liệu nền khi các mục được chốt: `specs/001-waitlist-management/spec.md` (`FR-006`) nếu `RS-BR-11` chọn kích hoạt danh sách chờ khi đổi lịch.


---

# Requirements Quality Checklist (Bổ sung): `RS-BR-*`, `RS-AC-*`, Điều kiện biên & Đối chiếu `HT-BR-01..16`

**Purpose**: Kiểm tra chất lượng, độ rõ ràng, tính nhất quán, tính kiểm thử được và độ phủ điều kiện biên của yêu cầu F02 (`RS-BR-01..14`, `RS-AC-1.1..4.5`, cutoff, lần đổi cuối, đồng thời, Waitlist) và đối chiếu không xung đột với `HT-BR-01..16` — **không kiểm tra code/implementation**.
**Created**: 2026-12-28
**Feature**: [spec.md](../spec.md) · **Plan**: [plan.md](../plan.md) · **Data Model**: [data-model.md](../data-model.md) · **Contract**: [reschedule-api.md](../contracts/reschedule-api.md)
**Depth/Audience**: Standard — người rà soát (reviewer) trước `/speckit-tasks` và `/speckit-implement`

> **Quy ước sở hữu checkbox**: Checklist này là tài liệu rà soát chất lượng yêu cầu do reviewer sở hữu. `[x]` có nghĩa là reviewer xác nhận tiêu chí chất lượng yêu cầu đã đạt (KHÔNG có nghĩa đã hoàn thành code/test). Toàn bộ mục mới sinh (`CHK001`–`CHK040`) được để trống `[ ]`; `/speckit-implement` chỉ đọc trạng thái chứ không tự đánh dấu. Phần checklist ở phía trên file phản ánh bản nháp `/speckit-specify` trước `/speckit-clarify` (ngày `2026-12-27`, khi còn 9 nhóm `[CẦN XÁC NHẬN]`); các mục `CHK001`–`CHK040` dưới đây rà soát phiên bản đặc tả đã làm rõ (`Status: Clarified`).

## 1. Độ rõ ràng và tính kiểm thử được của `RS-BR-01` → `RS-BR-14`

- [ ] CHK001 Toàn bộ 14 quy tắc `RS-BR-01`…`RS-BR-14` đều có mã ổn định, nguồn quyết định tường minh (`Human` + ngày / Hiến pháp / `HT-BR-*`) và một thành phần chịu trách nhiệm duy nhất, không còn mục `[CẦN XÁC NHẬN]` ngầm định hay quy tắc thiếu nguồn? [Completeness, Spec `RS-BR-01..14`, Constitution VI, G2]
- [ ] CHK002 Ranh giới phân quyền giữa `patient` và `staff` trong `RS-BR-01` và `RS-BR-12` (kể cả hai endpoint hỗ trợ `reschedule-options` và `reschedule-summaries` ở hợp đồng API) có được nêu rõ yêu cầu kiểm tra quyền sở hữu ở tầng service và trả `403` khi `patient` truy cập lịch hẹn người khác? [Clarity, Spec `RS-BR-01`/`12`, Contract §1–§4, G3]
- [ ] CHK003 Thứ tự ưu tiên kiểm tra khi một yêu cầu vi phạm đồng thời nhiều quy tắc (ví dụ: không tồn tại `404` vs sai chủ sở hữu `403` vs `cancelled` `409` vs hết lượt `409` vs dưới cutoff `409`) có được quy định rõ trong `spec.md` hay mới chỉ nằm ở `data-model.md` §6, và có rủi ro lộ sự tồn tại mã lịch hẹn của bệnh nhân khác khi kiểm `404` trước `403`? [Gap, Ambiguity, Spec `RS-BR-01..08` vs `data-model.md` §6]
- [ ] CHK004 Định nghĩa "thao tác nguyên tử" trong `RS-BR-05` có liệt kê đủ các thành phần bắt buộc phải cùng thành công hoặc cùng hoàn tác (giải phóng slot cũ, chiếm slot mới, cập nhật `slot_id`/`status`/`type`/`reschedule_count`, ghi 1 bản ghi lịch sử) để kiểm chứng khách quan không? [Measurability, Spec `RS-BR-05`, `RS-FR-005`]
- [ ] CHK005 `RS-BR-09` có định nghĩa rõ hành vi khi người dùng bỏ qua trường `type` (gửi `undefined`/`null`) so với khi gửi giá trị ngoài `in_person`/`online`, và có rõ yêu cầu bỏ qua trường `id`/`appointmentId` gửi kèm trong body (`HT-GAP-07`) ngay trong đặc tả/hợp đồng? [Clarity, Spec `RS-BR-09`, Contract §1, `HT-GAP-07`]
- [ ] CHK006 Quy tắc về trường lý do đổi `reason` trong `RS-BR-10` có nêu rõ giới hạn độ dài (`<= 500` ký tự), kiểm tra kiểu dữ liệu chuỗi, và quy tắc chuẩn hóa chuỗi rỗng/chỉ khoảng trắng thành `null` ở cả `spec.md` lẫn `contracts/reschedule-api.md`? [Gap, Consistency, Spec `RS-BR-10` vs Contract §1]
- [ ] CHK007 Tính "bất biến (append-only)" của bản ghi lịch sử trong `RS-BR-10` có được làm rõ là loại trừ mọi thao tác sửa/xóa lịch sử khỏi phạm vi API lẫn nghiệp vụ, và liệt kê đủ trường bắt buộc của bản ghi lịch sử để đối chiếu kiểm thử? [Clarity, Spec `RS-BR-10`, `data-model.md` §2]
- [ ] CHK008 Thông báo lỗi trong `RS-BR-14` có tiêu chí đo được cụ thể (tiếng Việt ngắn gọn, không chứa SQL, tên bảng, tên ràng buộc hay stack trace) và có nêu rõ ngoại lệ kỹ thuật đã chấp nhận đối với lỗi cú pháp JSON từ middleware toàn cục (`HT-GAP-22`)? [Measurability, Spec `RS-BR-14`, Contract Quy ước chung, `HT-GAP-22`]
- [ ] CHK009 `RS-BR-03` và `RS-BR-07` có phân định rõ trường hợp slot đích không tồn tại (`404`), slot đích trùng slot hiện tại (`400`), slot đích không còn `available` (`409`), và slot đích khác chuyên khoa (`409`) mà không chồng chéo? [Clarity, Spec `RS-BR-03`/`07`, Contract §1]
- [ ] CHK010 `RS-BR-13` có chỉ rõ danh sách cụ thể những gì không được thay đổi (16 endpoint gốc `HT-API-01..16`, 14 test `tests/api.test.js`, bộ `tests/regression/`, và hành vi hiện tại của `001-waitlist-management`) để nghiệm thu khách quan Yes/No? [Measurability, Spec `RS-BR-13`, `SC-006`, Constitution I]

## 2. Độ rõ ràng và tính kiểm thử được của `RS-AC-1.1` → `RS-AC-4.5`

- [ ] CHK011 Toàn bộ 25 kịch bản `RS-AC-1.1..1.9`, `2.1..2.6`, `3.1..3.5`, `4.1..4.5` có đầy đủ cấu trúc Given–When–Then với trạng thái đầu vào và kết quả quan sát được độc lập (phục vụ gắn nhãn `[RS-AC-x.y]` theo `G1`)? [Completeness, Spec User Stories 1–4, `G1`]
- [ ] CHK012 Mã HTTP trong `spec.md` có nhất quán với `contracts/reschedule-api.md` ở mọi kịch bản từ chối (cụ thể: `RS-AC-1.3` ghi `400/409` trong khi Contract chốt `400`; `RS-AC-2.3` ghi `409/400` trong khi Contract chốt `409`; `RS-AC-1.5`, `RS-AC-2.4`, `RS-AC-2.6` chưa nêu mã HTTP trong `spec.md` trong khi Contract chốt `409`)? [Consistency, Ambiguity, Spec `RS-AC-1.3`/`1.5`/`2.3`/`2.4`/`2.6` vs Contract §1]
- [ ] CHK013 `RS-AC-1.8` có liệt kê đủ mọi lớp đầu vào không hợp lệ cần kiểm thử (thiếu `newSlotId`, `:id` hoặc `newSlotId` không phải số nguyên dương như `"1abc"`/`0`/`-1`, `type` sai, `reason` không phải chuỗi hoặc quá 500 ký tự, `?date=` sai định dạng `YYYY-MM-DD`)? [Coverage, Spec `RS-AC-1.8`, Contract §1–§4]
- [ ] CHK014 `RS-AC-4.1` có quy định rõ định dạng và múi giờ của "thời điểm đổi" (`rescheduledAt` dạng `YYYY-MM-DD HH:MM` theo `Asia/Ho_Chi_Minh`) và cấu trúc thông tin "người thực hiện" (`userId`, `name`, `role`) để phân biệt khách quan ca bệnh nhân tự đổi với ca `staff` đổi hộ? [Clarity, Spec `RS-AC-4.1`, Contract §2]
- [ ] CHK015 `RS-AC-4.4` và `RS-AC-4.5` có mô tả đầy đủ trạng thái giao diện cho mọi nhánh đặc biệt (không có slot gợi ý phù hợp/empty state, lịch đã hết lượt `1/1`, lịch dưới cutoff `12 giờ`, lịch đã hủy `cancelled`, và lỗi từ API hiển thị tiếng Việt ngắn gọn)? [Gap, Coverage, Spec `RS-AC-4.4`/`4.5`]
- [ ] CHK016 `RS-AC-1.9` (nhân viên đổi hộ lịch hẹn) và `RS-AC-1.7` (đổi lịch đang `confirmed`) có chỉ rõ kỳ vọng trạng thái cuối (`booked`), người thực hiện (`staff`), và sự gia tăng bộ đếm (`0 → 1`) dùng chung với `patient` để tránh hiểu sai thành hai bộ đếm riêng? [Clarity, Spec `RS-AC-1.7`/`1.9`]
- [ ] CHK017 Các tiêu chí đo lường cấp tính năng `SC-001`…`SC-006` có hoàn toàn độc lập với chi tiết cài đặt và liên kết rõ tới tập `RS-AC-*` tương ứng để kiểm chứng được 100% Yes/No trước merge? [Measurability, Spec `SC-001..006`]

## 3. Điều kiện biên: Cutoff 12 giờ, Múi giờ, Slot quá khứ & Chồng giờ

- [ ] CHK018 Biên chính xác của cutoff `12 giờ` trong `RS-BR-08` và `RS-AC-2.3` (`11 giờ 59 phút 59 giây` bị từ chối vs đúng `12 giờ 00 phút 00 giây` được chấp nhận) và độ chính xác phép so sánh (theo phút hay giây/mili-giây) có được nêu tường minh, không mơ hồ? [Ambiguity, Edge Case, Spec `RS-BR-08`/`RS-AC-2.3`, `data-model.md` §6]
- [ ] CHK019 Biên chính xác của khung giờ đích ở quá khứ (`newSlotStart == now` bị chặn, `newSlotStart < now` bị chặn, `newSlotStart > now` được phép) có nhất quán giữa `RS-BR-08`, `RS-AC-2.4` và truy vấn gợi ý `reschedule-options`? [Consistency, Edge Case, Spec `RS-BR-08`/`RS-AC-2.4`, Contract §3]
- [ ] CHK020 Quy tắc múi giờ chuẩn `Asia/Ho_Chi_Minh` (`UTC+7`) có bao phủ rõ ràng khung nhạy cảm `00:00–07:00` giờ địa phương (khi ngày UTC lệch 1 ngày so với ngày Việt Nam, `HT-GAP-23`) cho cả 3 phép tính: cutoff 12 giờ, lọc/chặn slot đích tương lai, và đồng bộ lead time 30 phút của Waitlist (`SC-004`)? [Coverage, Spec `RS-BR-08`/`SC-004`, `research.md` §3, `HT-GAP-23`]
- [ ] CHK021 Quy tắc chặn chồng khoảng thời gian (`RS-BR-06`, `RS-AC-2.5`) có nêu rõ biên chạm nhau (`old.end_time == new.start_time` hoặc `new.end_time == other.start_time` **không** tính là chồng), loại trừ chính lịch đang đổi, và có quy định hành vi khi dữ liệu `slots` tồn tại bất thường (`end_time <= start_time` theo `HT-GAP-05`)? [Edge Case, Gap, Spec `RS-BR-06`/Edge Cases, `HT-GAP-05`]
- [ ] CHK022 Điều kiện cùng chuyên khoa (`RS-BR-07`, `RS-AC-2.6`) có bao quát đầy đủ cả ba trường hợp biên: cùng bác sĩ cùng chuyên khoa (hợp lệ), khác bác sĩ cùng chuyên khoa (hợp lệ), và khác bác sĩ khác chuyên khoa (bị chặn)? [Coverage, Spec `RS-BR-07`/`RS-AC-2.6`]

## 4. Điều kiện biên: Lần đổi cuối (Giới hạn 1 lần/lịch hẹn)

- [ ] CHK023 Giới hạn `1 lần` trong `RS-BR-04` có nêu rõ phạm vi là *trên từng bản ghi lịch hẹn* (không giới hạn tổng số lần đổi theo bệnh nhân/ngày/chuyên khoa) và áp dụng giống hệt cho cả lịch đặt trực tiếp lẫn lịch được tạo từ danh sách chờ (`Waitlist`)? [Clarity, Spec `RS-BR-04`/Edge Cases]
- [ ] CHK024 Trạng thái vòng đời *sau* lần đổi cuối (`reschedule_count = 1`) có được quy định đầy đủ và nhất quán giữa `spec.md` và `data-model.md` §4 (vẫn cho phép `staff` xác nhận lại `booked_1 → confirmed_1`, vẫn cho phép hủy `booked_1/confirmed_1 → cancelled`, lịch sử vẫn bất biến và không thể đổi lần 2)? [Completeness, Spec `RS-BR-04`, `data-model.md` §4]
- [ ] CHK025 Yêu cầu đảm bảo mọi lần đổi thất bại đều không làm tăng bộ đếm lượt đổi (`0 → 0`) và yêu cầu lớp phòng thủ cuối ở CSDL (`CHECK 0..1` + `UNIQUE INDEX one_reschedule_per_appointment`) có được phản ánh nhất quán giữa `RS-AC-4.2`, `RS-BR-04`, `RS-BR-05` và `data-model.md` §1–§2? [Consistency, Spec `RS-BR-04`/`05`/`RS-AC-4.2`, `data-model.md` §1–§2]

## 5. Điều kiện biên: Đồng thời & Chống Deadlock

- [ ] CHK026 Kịch bản hai yêu cầu đổi **cùng một lịch hẹn** (bấm đúp, hai tab, hoặc `patient` + `staff` cùng lúc) sang hai khung giờ đích khác nhau có quy định kết quả đo được rõ ràng (đúng 1 thành công, 1 nhận `409`, `reschedule_count = 1`, không giải phóng sai slot cũ và không chiếm oan slot đích còn lại)? [Measurability, Spec `RS-AC-2.2`, `RS-BR-05`]
- [ ] CHK027 Kịch bản tranh chấp **cùng một khung giờ đích** giữa các luồng khác nhau (`reschedule` vs `reschedule`, `reschedule` vs `bookAppointment`, `reschedule` vs `acceptOffer`) có quy định rõ rằng yêu cầu thua cuộc giữ nguyên khung giờ cũ ở trạng thái `booked` và không sinh bản ghi lịch sử? [Coverage, Spec `RS-AC-1.6`/`3.3`, `RS-BR-05`]
- [ ] CHK028 Các tình huống có nguy cơ deadlock gồm đổi lịch ngược cặp slot `(A → B)` vs `(B → A)` và đổi lịch đồng thời với hủy cùng một lịch hẹn (`cancelAppointment`) có yêu cầu thứ tự khóa dòng xác định (phân cấp `appointments` rồi `slots` theo `id` tăng dần) rõ ràng ở tài liệu thiết kế? [Coverage, Spec Edge Cases, `research.md` §2, `data-model.md` §6]
- [ ] CHK029 Rủi ro đồng thời từ `PUT /api/slots/:id` không bọc giao dịch (`HT-GAP-10`) có được nêu rõ ranh giới phạm vi (không sửa endpoint cũ `HT-API-10` theo Nguyên tắc I) và cam kết bất biến phía giao dịch đổi lịch (luôn khóa cả 2 slot trong giao dịch)? [Boundary, Consistency, Spec Edge Cases, `HT-GAP-10`, Constitution I]

## 6. Điều kiện biên & Phối hợp với Waitlist (`001-waitlist-management`)

- [ ] CHK030 Khoảng lệch giữa `RS-BR-11` (đổi lịch kích hoạt đề xuất Waitlist cho slot cũ) và `001-waitlist-management/spec.md` `FR-006` (hiện mới chỉ liệt kê *hủy lịch* và *staff mở lại slot*) có được ghi nhận rõ là hạng mục cập nhật tài liệu bắt buộc trước khi viết code theo Nguyên tắc VII và G8? [Conflict, Spec Assumptions, `plan.md` G8, Waitlist `FR-006`]
- [ ] CHK031 Mối tương tác giữa cutoff **12 giờ** (`RS-BR-08`) và lead time **30 phút** (`FR-009`) có được làm rõ để tránh giả định kiểm thử sai (mọi slot cũ vừa được giải phóng qua luồng đổi lịch hợp lệ đều còn `>= 12 giờ`, nên nhánh `< 30 phút` của `FR-009` không thể đạt được qua thao tác đổi lịch thông thường trừ khi ngưỡng cutoff thay đổi)? [Consistency, Ambiguity, Spec `RS-BR-08`/`RS-AC-3.2` vs Waitlist `FR-009`]
- [ ] CHK032 Yêu cầu xử lý lỗi khi bước kích hoạt Waitlist sau commit (`RS-BR-11`, `RS-AC-3.2`) thất bại bất ngờ có xác định đủ: vẫn trả thành công `200` cho người đổi lịch, không đảo ngược giao dịch đã commit, và có ghi rõ việc thử lại/đối soát sau lỗi nằm trong hay ngoài phạm vi F02? [Gap, Clarity, Spec `RS-BR-11`/`RS-AC-3.2`]
- [ ] CHK033 Hành vi của `RS-AC-3.3` khi slot đích `B` đang có đề xuất Waitlist chờ phản hồi (`pending`) cho bệnh nhân `W` có làm rõ thời điểm đề xuất chuyển sang `superseded` (khi `W` bấm đồng ý sau đó, **không** phải ngay lúc đổi lịch), và việc `W` còn nhìn thấy đề xuất trước lúc bấm đồng ý có được chấp nhận tường minh? [Clarity, Edge Case, Spec `RS-AC-3.3`, Waitlist `FR-013`]
- [ ] CHK034 Sự khác biệt giữa định nghĩa trùng giờ của F02 (`RS-BR-06`: chồng khoảng thời gian `new.start < other.end && new.end > other.start` cùng ngày) và `001-waitlist-management` `FR-008` ("trùng đúng ngày và giờ với slot đó") có được rà soát để đảm bảo không xung đột khi thực thi `RS-AC-3.4` (nhất là khi dữ liệu slot chồng lệch giờ theo `HT-GAP-05`)? [Conflict, Consistency, Spec `RS-BR-06`/`RS-AC-3.4` vs Waitlist `FR-008`]

## 7. Đối chiếu không xung đột với `HT-BR-01` → `HT-BR-16`

- [ ] CHK035 **`HT-BR-01`, `HT-BR-02`, `HT-BR-04` (Đăng nhập, header xác thực & bảo mật mật khẩu)**: Đặc tả và hợp đồng F02 có giữ nguyên cơ chế xác thực demo (không sửa luồng `401`), không lộ mật khẩu trong `performedBy`/response mới, và phân định rõ ranh giới `HT-GAP-11` (chỉ kiểm tra số nguyên chặt cho `:id`/`newSlotId` của F02, không đổi hành vi `parseInt` trên header của 16 endpoint cũ)? [Consistency, Spec Assumptions, Contract Quy ước chung, `HT-BR-01`/`02`/`04`, `HT-GAP-11`]
- [ ] CHK036 **`HT-BR-03` (Phân quyền theo vai trò)**: Việc bổ sung quyền `staff` đổi lịch hộ (`RS-BR-01`) và xem lịch sử (`RS-BR-12`) có được xác định là phần *mở rộng thuần túy*, giữ nguyên lệnh cấm `staff` tự đặt lịch mới hoặc gọi `GET /api/my-appointments`? [Consistency, Spec `RS-BR-01`/`12`/`13`, `HT-BR-03`]
- [ ] CHK037 **`HT-BR-05`, `HT-BR-06`, `HT-BR-07`, `HT-BR-08` (Đặt lịch & ràng buộc slot)**: Yêu cầu trả lỗi `400` khi `type` không hợp lệ ở F02 (`RS-BR-09`) có nêu rõ không áp ngược lại làm thay đổi hành vi đổi âm thầm của endpoint đặt lịch cũ (`HT-BR-06`, `HT-GAP-09`), và cả đặt lịch lẫn đổi lịch cùng bảo vệ bất biến `one_active_appointment_per_slot`? [Consistency, Spec `RS-BR-03`/`09`/`13`, `HT-BR-05..08`, `HT-GAP-09`]
- [ ] CHK038 **`HT-BR-09`, `HT-BR-10` (Hủy & xác nhận lịch)**: Quy tắc lịch `cancelled` là trạng thái cuối (`HT-BR-09`) và xác nhận chỉ từ `booked → confirmed` (`HT-BR-10`) có hoàn toàn nhất quán với `RS-BR-02` (sau đổi luôn về `booked` để xác nhận lại), đồng thời không sửa hành vi `409` khi xác nhận lịch không tồn tại (`HT-GAP-08`) của endpoint cũ? [Consistency, Spec `RS-BR-02`/`13`, `HT-BR-09`/`10`, `HT-GAP-08`]
- [ ] CHK039 **`HT-BR-11`, `HT-BR-12`, `HT-BR-13` (Xem lịch, slot còn trống & tìm bác sĩ)**: Việc tách `GET /api/reschedule-summaries` có giữ nguyên phạm vi hiển thị và cấu trúc response của `HT-API-13`/`14` (`HT-BR-11`), làm rõ khác biệt có chủ ý giữa mốc lọc ngày UTC ở `HT-BR-12` và mốc tương lai `UTC+7` ở `reschedule-options` (`HT-GAP-23`), và giữ nhất quán số `availableSlots` của `HT-BR-13` sau đổi lịch? [Consistency, Spec `RS-BR-08`/`13`/`RS-AC-3.1`, Contract §3–§4, `HT-BR-11..13`]
- [ ] CHK040 **`HT-BR-14`, `HT-BR-15`, `HT-BR-16` (Quản lý & chặn slot của `staff`)**: Quan hệ sau đổi lịch với quản lý slot có rõ ràng (slot mới không mở lại được theo `HT-BR-15` vì đang có lịch hoạt động; slot cũ có thể mở lại/chặn giờ vì đã trống), và thông báo `"Khung giờ đã được đặt"` khi đổi sang slot bị `staff` chặn giờ (`HT-BR-16`) có rõ ràng hay cần phân biệt wording với slot đã có bệnh nhân đặt? [Ambiguity, Consistency, Spec `RS-BR-03`/`RS-AC-1.2`, Contract §1, `HT-BR-14..16`]

## Notes (Bổ sung — 2026-12-28)

- **Các quyết định đã nhận từ `Human` (2026-12-28) — chờ reviewer tự tích `[x]`**:
  - `CHK012` — **Đã xử lý**: Đã bỏ toàn bộ mã trạng thái HTTP tường minh khỏi `spec.md`; mã HTTP được chú thích tập trung tại `contracts/reschedule-api.md`.
  - `CHK003`, `CHK006` — **Đã chốt (không cần sửa `spec.md`)**: Thứ tự ưu tiên kiểm tra và quy tắc validate `reason` (`<= 500`, `trim`, chuỗi rỗng → `null`) giữ ở `data-model.md` §6 và `contracts/reschedule-api.md`.
  - `CHK018`, `CHK019` — **Đã xử lý**: Đã ghi rõ biên và độ chính xác đến **giây/mili-giây** (không làm tròn theo phút) theo `Asia/Ho_Chi_Minh` (`UTC+7`) trong `spec.md` (`Q2`, `RS-AC-2.3`, `RS-AC-2.4`, `RS-FR-008`, `RS-BR-08`), `data-model.md` §6 và `contracts/reschedule-api.md`: `oldSlotStart - now < 12 giờ` bị từ chối / `>= 12 giờ` được phép; `newSlotStart <= now` bị từ chối / `> now` được phép.
  - `CHK030`, `CHK031`, `CHK034` — **Đã xử lý**: **Không sửa** `specs/001-waitlist-management/spec.md`; đã bỏ yêu cầu sửa tài liệu `001-waitlist` trong `spec.md`, `plan.md`, `research.md`, chỉ tham chiếu `FR-006` từ `RS-BR-11` của `002-appointment-rescheduling/spec.md` và ghi chú tương tác cutoff `12 giờ` vs lead time `30 phút` (`FR-009`) cùng khác biệt trùng giờ `RS-BR-06` vs `FR-008` tại mục Assumptions.
  - `CHK040` — **Đã xử lý**: Đổi thông báo lỗi khung giờ không còn `available` (bao gồm cả slot đã đặt lẫn slot bị `staff` chặn giờ) thành **`"Khung giờ không còn trống"`** trong `spec.md` (`RS-AC-1.2`, `RS-AC-1.6`, `RS-BR-03`, Edge Cases), `contracts/reschedule-api.md`, `data-model.md` §6 và `research.md`.
- **Tài liệu đã đối chiếu**: `.specify/memory/constitution.md` (v1.1.0), `context/boi-canh-chung/02-quy-tac-nghiep-vu.md` (`HT-BR-01..16`), `context/boi-canh-chung/08-khoang-trong.md`, `specs/001-waitlist-management/spec.md` (`FR-006/008/009/013/015/016/017/023`), `specs/002-appointment-rescheduling/{spec,plan,data-model,research}.md`, `specs/002-appointment-rescheduling/contracts/reschedule-api.md`.
- **Không xung đột nền tảng với `HT-BR-01..16`**: Không phát hiện xung đột trực tiếp nào phá vỡ 16 quy tắc hiện trạng; mọi khác biệt (như `type` nghiêm ngặt `400` ở `RS-BR-09` so với `HT-BR-06`, múi giờ `UTC+7` ở `RS-BR-08` so với `HT-BR-12`, mở rộng quyền `staff` đổi lịch hộ ở `RS-BR-01` so với `HT-BR-03`) đều được cô lập ở endpoint mới của F02.
