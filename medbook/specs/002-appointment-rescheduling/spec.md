# Đặc tả tính năng: Đổi lịch khám (Appointment Rescheduling — F02)

**Feature Branch**: `002-appointment-rescheduling`

**Created**: 2026-12-27

**Status**: Clarified (sẵn sàng cho `/speckit-plan`)

**Input**: User description: "Bổ sung chức năng F02 — Đổi lịch khám (Appointment Rescheduling) cho MedBook: cho phép bệnh nhân đổi lịch hẹn sang khung giờ còn trống, kiểm tra điều kiện hợp lệ và giới hạn số lần đổi, giải phóng khung giờ cũ và lưu lịch sử đổi lịch (gồm API và giao diện)."

**Tài liệu tham chiếu bối cảnh hiện trạng**:
- Hiến pháp dự án: `.specify/memory/constitution.md` (v1.1.0, Nguyên tắc I–VIII & 3 Hard Gates).
- Quy tắc nghiệp vụ hiện có: `context/boi-canh-chung/02-quy-tac-nghiep-vu.md` (`HT-BR-01` → `HT-BR-16`).
- Khoảng trống, lỗi và rủi ro đã biết: `context/boi-canh-chung/08-khoang-trong.md` (`HT-GAP-03`, `04`, `05`, `06`, `09`, `10`, `12`, `18`, `19`, `21`, `22`, `23`).
- Giao diện với tính năng danh sách chờ đã có: `specs/001-waitlist-management/spec.md` (`FR-006`, `FR-008`, `FR-009`, `FR-013`, `FR-023`).

> **Quy ước mã truy vết**: `RS-FR-*` (yêu cầu chức năng), `RS-BR-*` (quy tắc nghiệp vụ kèm nguồn quyết định), `RS-AC-*` (tiêu chí chấp nhận dạng Given–When–Then). Tất cả quyết định mở đã được chốt bởi `Human` ngày `2026-12-27` (Nguyên tắc VI). Các mã trạng thái HTTP cụ thể được chú thích trong tài liệu mô tả API [`contracts/reschedule-api.md`](./contracts/reschedule-api.md), không ghi lặp trong đặc tả nghiệp vụ này.

## Clarifications

### Session 2026-12-27 *(Nguồn quyết định: `Human`)*

- **Q1 (`RS-BR-04`):** Mỗi lịch hẹn được phép đổi tối đa bao nhiêu lần và tính theo phạm vi nào? → **A:** Tối đa **1 lần** cho mỗi lịch hẹn, tính chung cho cả bệnh nhân tự đổi và nhân viên (`staff`) đổi hộ.
- **Q2 (`RS-BR-08`, `HT-GAP-04`, `HT-GAP-23`):** Ngưỡng tối thiểu trước giờ khám cũ (cutoff), quy tắc slot quá khứ và múi giờ chuẩn là gì? → **A:** Phải đổi trước giờ bắt đầu của khung giờ cũ tối thiểu **12 giờ** (tính chính xác đến giây/mili-giây: `< 12 giờ` bị từ chối, `>= 12 giờ` được phép); **chặn khung giờ đích ở quá khứ** (`newSlotStart <= now` bị từ chối, `newSlotStart > now` được phép); chuẩn múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)**.
- **Q3 (`RS-BR-02`, `HT-GAP-19`):** Bệnh nhân có được đổi lịch ở trạng thái đã xác nhận (`confirmed`) không, và trạng thái sau khi đổi là gì? → **A:** **Được phép đổi**; sau khi đổi, trạng thái lịch hẹn **quay về `booked`** để nhân viên xác nhận lại.
- **Q4 (`RS-BR-07`):** Khung giờ đích khi đổi lịch phải nằm trong phạm vi bác sĩ/chuyên khoa nào? → **A:** **Chỉ trong cùng chuyên khoa** (được đổi sang bác sĩ khác trong cùng chuyên khoa).
- **Q5 (`RS-BR-06`, `HT-GAP-03`, `HT-GAP-05`):** Nếu khung giờ đích trùng giờ với một lịch hẹn hoạt động khác của chính bệnh nhân thì xử lý sao? → **A:** **Chặn đổi lịch** nếu khung giờ đích **chồng khoảng thời gian** (`start < other.end` và `end > other.start`, cùng ngày) với bất kỳ lịch `booked`/`confirmed` khác của chính bệnh nhân.
- **Q6 (`RS-BR-09`, `HT-GAP-09`):** Mô hình đổi lịch và việc đổi hình thức khám (`in_person`/`online`) xử lý thế nào? → **A:** **Cập nhật `slot_id` trên cùng bản ghi lịch hẹn** (giữ nguyên mã lịch hẹn); cho phép giữ nguyên hoặc đổi hình thức khám `type`, giá trị ngoài `in_person`/`online` phải bị **từ chối do đầu vào không hợp lệ** (không đổi âm thầm).
- **Q7 (`RS-BR-10`):** Có cần nhập lý do đổi để lưu vào lịch sử không? → **A:** **Cho phép nhập lý do đổi (không bắt buộc)** và lưu vào bản ghi lịch sử đổi lịch.
- **Q8 (`RS-BR-01`, `RS-BR-12`):** Phân quyền vai trò nhân viên (`staff`) cho đổi lịch và xem lịch sử thế nào? → **A:** **Cả bệnh nhân** (chỉ lịch của chính mình; sai chủ sở hữu bị **từ chối do không đủ quyền**) **và nhân viên (`staff`)** (mọi lịch hẹn) đều được **đổi lịch** (lần `staff` đổi hộ tính chung vào giới hạn **1 lần/lịch**) và **xem lịch sử đổi lịch** (API và giao diện).
- **Q9 (`RS-BR-11`):** Khi đổi lịch giải phóng khung giờ cũ (`booked → available`), có tự động kích hoạt danh sách chờ (`Waitlist`) không? → **A:** **Có** — sau khi đổi lịch commit thành công, tự động kích hoạt đề xuất danh sách chờ cho khung giờ cũ (tuân thủ lead time 30 phút của `FR-009`; lỗi ở bước danh sách chờ không làm hỏng kết quả đổi lịch).

### Session 2026-12-28 *(Nguồn quyết định: `Human`)*

- **Q10 (`RS-BR-03`, `RS-FR-004`, `RS-FR-013`, `RS-AC-3.3`):** Có được đổi lịch sang một khung giờ đang có đề xuất danh sách chờ ở trạng thái `pending` không? → **A:** **Không** — từ chối đổi lịch sang khung giờ đang có đề xuất `pending` trong danh sách chờ (kể cả khi `slots.status` vẫn là `available`), đồng thời loại trừ các khung giờ này khỏi danh sách gợi ý đổi lịch.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Bệnh nhân và nhân viên đổi lịch hẹn sang khung giờ còn trống (Priority: P1)

Một bệnh nhân đang có lịch hẹn hợp lệ nhưng bận vào giờ đã đặt (hoặc nhân viên hỗ trợ đổi lịch hộ bệnh nhân). Thay vì phải hủy lịch rồi tự đặt lại từ đầu, người dùng chọn lịch hẹn, xem các khung giờ còn trống cùng chuyên khoa, chọn một khung giờ mới hợp lệ (có thể giữ hoặc đổi hình thức khám, có thể nhập lý do không bắt buộc) và xác nhận đổi lịch. Hệ thống kiểm tra điều kiện, cập nhật ngay trên cùng bản ghi lịch hẹn, đưa trạng thái về `booked`, giải phóng khung giờ cũ và ghi nhận lịch sử đổi lịch.

**Why this priority**: Đây là giá trị cốt lõi của F02 — mang lại trải nghiệm đổi lịch an toàn trong một thao tác nguyên tử thay vì buộc bệnh nhân tự hủy trước rồi đặt sau (rủi ro mất khung giờ nếu đặt sau thất bại).

**Independent Test**: Có thể kiểm thử độc lập bằng cách đăng nhập vai trò bệnh nhân (hoặc `staff`) với một lịch hẹn đang hoạt động chưa từng đổi và cách giờ khám ít nhất 12 giờ, chọn một khung giờ trống khác cùng chuyên khoa ở tương lai, gửi yêu cầu đổi lịch (qua API hoặc giao diện), rồi xác minh cùng mã lịch hẹn đó đã trỏ sang khung giờ mới với trạng thái `booked`, khung giờ mới sang `booked`, khung giờ cũ về `available`, số lần đổi tăng lên `1` và có đúng `1` bản ghi lịch sử đổi lịch.

**Acceptance Scenarios**:

1. **`RS-AC-1.1`** — **Given** bệnh nhân đang sở hữu một lịch hẹn ở trạng thái `booked` chưa từng đổi (số lần đổi = 0), giờ khám cũ còn ít nhất 12 giờ (theo `UTC+7`), cùng một khung giờ đích khác còn trống, ở tương lai, cùng chuyên khoa và không chồng giờ với lịch hoạt động khác, **When** bệnh nhân thực hiện đổi lịch sang khung giờ đích đó (qua API hoặc giao diện), **Then** hệ thống hoàn tất trong một thao tác nguyên tử: giữ nguyên mã lịch hẹn, trỏ sang khung giờ đích, giữ trạng thái `booked`, chuyển khung giờ đích sang `booked`, giải phóng khung giờ cũ về `available`, tăng số lần đổi lên `1` và ghi nhận `1` bản ghi lịch sử đổi lịch.
2. **`RS-AC-1.2`** — **Given** một lịch hẹn hợp lệ, **When** người dùng gửi yêu cầu đổi sang một khung giờ không tồn tại hoặc đã ở trạng thái `booked` (đã có lịch đặt hoặc bị nhân viên chặn giờ), **Then** hệ thống từ chối yêu cầu với thông báo tiếng Việt ngắn gọn (với khung giờ không còn `available`: *"Khung giờ không còn trống"*), giữ nguyên khung giờ cũ ở trạng thái `booked`, không tăng số lần đổi và không ghi lịch sử đổi lịch.
3. **`RS-AC-1.3`** — **Given** một lịch hẹn gắn với khung giờ X, **When** người dùng gửi yêu cầu đổi lịch sang đúng khung giờ X hiện tại, **Then** hệ thống từ chối yêu cầu với thông báo tiếng Việt rõ ràng, không tăng số lần đổi và không ghi lịch sử đổi lịch.
4. **`RS-AC-1.4`** — **Given** lịch hẹn thuộc về bệnh nhân A, **When** bệnh nhân B (không phải chủ sở hữu) gửi yêu cầu đổi lịch hẹn đó, **Then** hệ thống từ chối vì không đủ quyền, không thay đổi bất kỳ khung giờ hay dữ liệu lịch sử nào.
5. **`RS-AC-1.5`** — **Given** lịch hẹn đang ở trạng thái đã hủy (`cancelled`), **When** bệnh nhân hoặc nhân viên gửi yêu cầu đổi lịch, **Then** hệ thống từ chối vì lịch đã hủy là trạng thái cuối (`HT-BR-09`), không thay đổi khung giờ và không ghi lịch sử.
6. **`RS-AC-1.6`** — **Given** một khung giờ đích đang còn trống và có hai yêu cầu đặt/đổi đồng thời (từ hai bệnh nhân khác nhau, hoặc một yêu cầu đổi lịch và một yêu cầu đặt mới) nhắm tới đúng khung giờ đích đó, **When** cả hai yêu cầu được xử lý gần như cùng lúc, **Then** đúng một yêu cầu thành công chiếm được khung giờ đích; yêu cầu còn lại bị từ chối vì xung đột trạng thái (*"Khung giờ không còn trống"*), và lịch hẹn của người thất bại vẫn giữ nguyên khung giờ cũ mà không bị giải phóng nhầm.
7. **`RS-AC-1.7`** — **Given** một lịch hẹn hợp lệ đang ở trạng thái đã xác nhận (`confirmed`) và còn lượt đổi, đủ cutoff 12 giờ, **When** bệnh nhân hoặc nhân viên đổi lịch sang khung giờ đích hợp lệ, **Then** hệ thống cho phép đổi và **đưa trạng thái lịch hẹn quay về `booked`** để nhân viên xác nhận lại; lịch sử lưu rõ trạng thái trước (`confirmed`) và sau (`booked`).
8. **`RS-AC-1.8`** — **Given** người dùng gửi yêu cầu đổi lịch thiếu trường bắt buộc (như `newSlotId`), sai định dạng ID, hoặc gửi hình thức khám `type` nằm ngoài `in_person`/`online`, **When** hệ thống tiếp nhận, **Then** hệ thống từ chối do đầu vào không hợp lệ kèm thông báo lỗi tiếng Việt ngắn gọn, không đổi âm thầm `type` (`HT-GAP-09`), không lộ thông tin kỹ thuật nội bộ (`HT-GAP-06`, `HT-GAP-22`) và không thay đổi dữ liệu.
9. **`RS-AC-1.9`** — **Given** nhân viên (`staff`) đã đăng nhập và một lịch hẹn hợp lệ của bệnh nhân A (chưa từng đổi, đủ điều kiện `RS-BR-02` → `RS-BR-08`), **When** nhân viên thực hiện đổi lịch hộ bệnh nhân A sang khung giờ đích hợp lệ, **Then** việc đổi lịch thành công, lịch sử ghi nhận người thực hiện là nhân viên đó và số lần đổi của lịch hẹn tăng lên `1` (tính chung vào giới hạn tối đa 1 lần/lịch hẹn).

---

### User Story 2 - Kiểm soát điều kiện hợp lệ và giới hạn số lần đổi lịch (Priority: P1)

Hệ thống bảo vệ lịch khám và tài nguyên bác sĩ bằng cách kiểm tra đầy đủ các điều kiện nghiệp vụ trước khi cho phép đổi lịch: giới hạn tối đa 1 lần/lịch hẹn, cutoff 12 giờ theo `Asia/Ho_Chi_Minh`, chặn khung giờ đích quá khứ, đúng chuyên khoa và chặn chồng khoảng giờ với lịch hoạt động khác của bệnh nhân.

**Why this priority**: Yêu cầu gốc nêu rõ phải *"kiểm tra điều kiện hợp lệ và giới hạn số lần đổi"*; nếu thiếu tầng kiểm soát này, bệnh nhân hoặc nhân viên có thể đổi lịch quá giới hạn, đổi sát giờ khám hoặc gây trùng lịch.

**Independent Test**: Có thể kiểm thử độc lập bằng cách thử đổi lịch khi đã đổi 1 lần, khi cách giờ khám cũ dưới 12 giờ (theo `UTC+7`), khi slot đích ở quá khứ, khi slot đích khác chuyên khoa hoặc khi chồng khoảng giờ với lịch hẹn khác — xác minh mỗi điều kiện bị chặn đúng thông báo và không làm thay đổi dữ liệu.

**Acceptance Scenarios**:

1. **`RS-AC-2.1`** — **Given** một lịch hẹn đã được đổi thành công **1 lần** trước đó (bởi chính bệnh nhân hoặc bởi nhân viên), **When** bệnh nhân hoặc nhân viên tiếp tục gửi yêu cầu đổi lịch hẹn đó sang một khung giờ trống khác, **Then** hệ thống từ chối yêu cầu với thông báo đã hết lượt đổi lịch, giữ nguyên lịch hẹn, khung giờ cũ và khung giờ đích.
2. **`RS-AC-2.2`** — **Given** một lịch hẹn chưa từng đổi (số lần đổi = 0), **When** hai yêu cầu đổi lịch đồng thời cho cùng lịch hẹn đó nhắm tới hai khung giờ trống khác nhau, **Then** đúng một yêu cầu thành công (số lần đổi = `1`), yêu cầu còn lại bị từ chối vì đã vượt giới hạn hoặc xung đột trạng thái, và số lần đổi không bao giờ vượt quá `1`.
3. **`RS-AC-2.3`** — **Given** giờ bắt đầu của khung giờ cũ được so sánh với thời điểm hiện tại theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)** (so sánh chính xác đến giây/mili-giây, không làm tròn phút):
   - Khi còn **dưới 12 giờ** (`oldSlotStart - now < 12 giờ`, ví dụ còn `11 giờ 59 phút 59 giây`), **When** bệnh nhân hoặc nhân viên yêu cầu đổi lịch, **Then** hệ thống từ chối yêu cầu với thông báo quá sát giờ khám không thể đổi lịch.
   - Khi còn **đúng hoặc trên 12 giờ** (`oldSlotStart - now >= 12 giờ`, ví dụ đúng `12 giờ 00 phút 00 giây`), nếu thỏa các điều kiện còn lại thì yêu cầu **được phép**.
4. **`RS-AC-2.4`** — **Given** khung giờ đích được so sánh với thời điểm hiện tại theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)** (so sánh chính xác đến giây/mili-giây) (`HT-GAP-04`, `HT-GAP-23`), **When** khung giờ đích có `ngày + giờ bắt đầu <= thời điểm hiện tại` (gồm cả trường hợp **bằng đúng hiện tại** lẫn **đã qua**), **Then** hệ thống từ chối yêu cầu và không thay đổi dữ liệu; chỉ khi `ngày + giờ bắt đầu > thời điểm hiện tại` thì mới thỏa điều kiện thời gian khung giờ đích.
5. **`RS-AC-2.5`** — **Given** bệnh nhân đang có một lịch hẹn hoạt động (`booked`/`confirmed`) khác (không phải chính lịch đang đổi) có khoảng giờ `[other.start_time, other.end_time)` **chồng lấn** với khung giờ đích `[new.start_time, new.end_time)` trong cùng ngày (`new.start_time < other.end_time` và `new.end_time > other.start_time`), **When** người dùng gửi yêu cầu đổi lịch sang khung giờ đích đó (`HT-GAP-03`), **Then** hệ thống từ chối yêu cầu với thông báo trùng giờ với lịch hẹn khác và không thay đổi dữ liệu.
6. **`RS-AC-2.6`** — **Given** khung giờ đích còn trống nhưng thuộc **khác chuyên khoa** so với khung giờ hiện tại, **When** người dùng gửi yêu cầu đổi lịch, **Then** hệ thống từ chối yêu cầu với thông báo chỉ được đổi trong cùng chuyên khoa; ngược lại, nếu **cùng chuyên khoa nhưng khác bác sĩ**, yêu cầu đổi lịch vẫn hợp lệ và thành công nếu đủ các điều kiện khác.

---

### User Story 3 - Giải phóng khung giờ cũ và phối hợp an toàn với danh sách chờ (Priority: P2)

Khi đổi lịch thành công, khung giờ cũ phải được giải phóng ngay về trạng thái còn trống và tự động kích hoạt luồng danh sách chờ (`001-waitlist-management`) sau khi lưu thành công, đồng thời xử lý nhất quán khi khung giờ đích đang có đề xuất chờ phản hồi.

**Why this priority**: Đảm bảo không lãng phí khung giờ vừa trống và giữ nhất quán dữ liệu giữa đặt lịch, đổi lịch và danh sách chờ mà không phá vỡ bất kỳ luồng cũ nào.

**Independent Test**: Có thể kiểm thử độc lập bằng cách thực hiện đổi lịch thành công rồi kiểm tra: (a) khung giờ cũ xuất hiện lại trong danh sách còn trống và đặt lại được, (b) ứng viên phù hợp trong danh sách chờ nhận được đề xuất cho khung giờ cũ (nếu còn `>= 30` phút theo `UTC+7`), và (c) yêu cầu đổi lịch sang khung giờ đích đang có đề xuất `pending` bị từ chối và không làm mất đề xuất của ứng viên.

**Acceptance Scenarios**:

1. **`RS-AC-3.1`** — **Given** đổi lịch thành công từ khung giờ cũ A sang khung giờ mới B và không có đề xuất danh sách chờ nào chặn đặt trực tiếp, **When** một bệnh nhân khác xem danh sách khung giờ còn trống (từ hôm nay trở đi, theo `HT-BR-12`) hoặc thực hiện đặt khung giờ A, **Then** khung giờ A ở trạng thái `available` và có thể được đặt lại bình thường.
2. **`RS-AC-3.2`** — **Given** đổi lịch thành công giải phóng khung giờ cũ A (có giờ bắt đầu còn `>= 30` phút kể từ hiện tại theo `FR-009` và múi giờ `Asia/Ho_Chi_Minh`) và có bệnh nhân phù hợp đang chờ trong danh sách chờ, **When** giao dịch đổi lịch hoàn tất (commit), **Then** hệ thống **tự động kích hoạt** việc xét và gửi đề xuất danh sách chờ cho khung giờ A; nếu bước xét danh sách chờ phát sinh lỗi bất ngờ, kết quả đổi lịch của người dùng vẫn thành công và không bị đảo ngược.
3. **`RS-AC-3.3`** — **Given** khung giờ đích B đang `available` nhưng đang có một đề xuất danh sách chờ ở trạng thái chờ phản hồi (`pending`) cho bệnh nhân W, **When** bệnh nhân A (hoặc nhân viên đổi hộ A) gửi yêu cầu đổi lịch sang khung giờ B, **Then** hệ thống **từ chối** yêu cầu đổi lịch vì khung giờ đang được giữ cho danh sách chờ, giữ nguyên khung giờ cũ của A, giữ nguyên đề xuất `pending` của W, không tăng số lần đổi và không ghi lịch sử.
4. **`RS-AC-3.4`** — **Given** bệnh nhân A đang giữ một đề xuất danh sách chờ chưa phản hồi cho khung giờ C, **When** bệnh nhân A đổi một lịch hẹn khác sang khung giờ D trùng ngày giờ với khung giờ C, **Then** khi A bấm đồng ý đề xuất khung giờ C sau đó, hệ thống kiểm tra lại xung đột lịch (phù hợp `001-waitlist-management` `FR-008`), từ chối tạo lịch hẹn thứ hai trùng giờ và chuyển đề xuất khung giờ C cho ứng viên kế tiếp.
5. **`RS-AC-3.5`** — **Given** toàn bộ 16 endpoint hiện có của MedBook và 14 kịch bản kiểm thử gốc, **When** tính năng đổi lịch được bổ sung, **Then** request, response, mã lỗi và hành vi của các chức năng hiện có (xem bác sĩ, xem slot, đặt lịch, hủy lịch, xác nhận lịch, quản lý slot) không thay đổi (`RS-BR-13`).

---

### User Story 4 - Lưu và xem lịch sử đổi lịch trên API và giao diện (Priority: P3)

Mỗi lần đổi lịch thành công đều lưu dấu vết kiểm toán bất biến (gồm khung giờ cũ/mới, trạng thái trước/sau, hình thức khám trước/sau, thời điểm, người thực hiện và lý do đổi nếu có). Cả bệnh nhân (với lịch của mình) và nhân viên (`staff`, với mọi lịch) đều xem được lịch sử đổi lịch qua API và giao diện.

**Why this priority**: Hoàn thiện yêu cầu *"lưu lịch sử đổi lịch (gồm API và giao diện)"* để minh bạch vận hành và hỗ trợ đối chiếu.

**Independent Test**: Có thể kiểm thử độc lập sau khi đổi một lịch hẹn thành công (có kèm lý do đổi không bắt buộc): gọi API xem lịch sử và mở màn hình bệnh nhân lẫn nhân viên để xác nhận mọi thông tin hiển thị đúng và quyền sở hữu được thực thi (từ chối bệnh nhân khác).

**Acceptance Scenarios**:

1. **`RS-AC-4.1`** — **Given** một lịch hẹn vừa được đổi thành công từ khung giờ A sang khung giờ B (kèm lý do đổi nếu có nhập), **When** chủ sở hữu hoặc nhân viên xem lịch sử đổi lịch của lịch hẹn đó qua API hoặc giao diện, **Then** hệ thống hiển thị bản ghi gồm: mã lịch hẹn, khung giờ cũ (bác sĩ, ngày, giờ), khung giờ mới (bác sĩ, ngày, giờ), trạng thái trước → sau, hình thức khám trước → sau, người thực hiện (vai trò/tên), thời điểm đổi và lý do đổi (nếu có).
2. **`RS-AC-4.2`** — **Given** một yêu cầu đổi lịch bị từ chối vì bất kỳ lý do nào (không đủ quyền, hết lượt đổi, dưới cutoff 12 giờ, khung giờ quá khứ, khác chuyên khoa, trùng giờ, khung giờ không còn trống, lỗi kiểm tra đầu vào), **When** xem lại lịch sử đổi lịch, **Then** không có bản ghi lịch sử nào được thêm và số lần đổi vẫn giữ nguyên.
3. **`RS-AC-4.3`** — **Given** lịch sử đổi lịch thuộc về lịch hẹn của bệnh nhân A, **When** bệnh nhân B gửi yêu cầu xem lịch sử đó, **Then** hệ thống từ chối vì không đủ quyền.
4. **`RS-AC-4.4`** — **Given** nhân viên (`staff`) đã đăng nhập, **When** nhân viên mở màn hình quản lý lịch hẹn hoặc gọi API xem lịch sử đổi lịch của một lịch hẹn bất kỳ, **Then** nhân viên xem được đầy đủ lịch sử đổi lịch và có thể thao tác đổi lịch hộ bệnh nhân nếu lịch hẹn còn đủ điều kiện.
5. **`RS-AC-4.5`** — **Given** bệnh nhân mở màn hình danh sách lịch hẹn của mình trên giao diện, **When** bệnh nhân thao tác đổi lịch một lịch hẹn hợp lệ, **Then** giao diện chỉ gợi ý khung giờ trống phù hợp (từ tương lai, cùng chuyên khoa), cho phép chọn giữ/đổi hình thức khám và nhập lý do không bắt buộc, hiển thị rõ số lượt đổi đã dùng/còn lại (`0/1` hoặc `1/1`), thông báo kết quả (thành công hoặc lỗi tiếng Việt ngắn gọn), cập nhật ngay khung giờ mới + trạng thái `booked` và xem được lịch sử đổi lịch.

---

### Edge Cases

- Khung giờ đích bị nhân viên chặn giờ hoặc bị bệnh nhân khác đặt ngay trong khoảnh khắc giữa lúc xem danh sách trống và lúc bấm xác nhận đổi lịch → từ chối đổi lịch (*"Khung giờ không còn trống"*), giữ nguyên khung giờ cũ cho bệnh nhân (`RS-AC-1.2`, `RS-AC-1.6`).
- Nhân viên mở lại hoặc sửa khung giờ đồng thời với lúc đổi lịch liên quan đến khung giờ đó (lưu ý `HT-GAP-10`: `PUT /api/slots/:id` hiện chưa bọc giao dịch) → giao dịch đổi lịch phải luôn khóa dòng cả hai khung giờ (theo thứ tự ID tăng dần để tránh deadlock) và khóa dòng lịch hẹn.
- Hai yêu cầu đổi cùng một lịch hẹn gửi gần như đồng thời (bấm đúp hoặc mở hai tab, hoặc bệnh nhân và nhân viên cùng bấm đổi) sang hai khung giờ khác nhau → chỉ một yêu cầu thành công, không giải phóng sai khung giờ và không vượt giới hạn `1` lần (`RS-AC-2.2`).
- Bệnh nhân có lịch hẹn được tạo qua danh sách chờ → khi đổi lịch vẫn áp dụng đầy đủ quy tắc giống hệt lịch đặt trực tiếp (tối đa 1 lần, cutoff 12 giờ, cùng chuyên khoa, không chồng giờ, sau đổi về `booked`).
- Khung giờ cũ và khung giờ đích giao nhau ngay tại biên (`old.end_time == new.start_time` hoặc ngược lại) → **không** tính là chồng khoảng giờ; điều kiện chồng giờ là `new.start_time < other.end_time` AND `new.end_time > other.start_time`. Ngoài ra, khi kiểm tra chồng giờ phải **loại trừ chính lịch hẹn đang đổi** để không tự xung đột với khung giờ cũ của chính nó.
- Dữ liệu `slots` hiện hữu có hai khung giờ chồng nhau của cùng một bác sĩ (`HT-GAP-05`) → điều kiện chồng khoảng giờ (`RS-BR-06`) vẫn phát hiện chính xác trùng lấn thực tế.
- Bệnh nhân gửi mã lịch hẹn, mã khung giờ đích sai định dạng hoặc `type` ngoài `in_person`/`online` → từ chối do đầu vào không hợp lệ kèm thông báo tiếng Việt ngắn gọn, không lộ lỗi cơ sở dữ liệu (`HT-GAP-06`, `HT-GAP-09`, `HT-GAP-22`).
- PostgreSQL và ứng dụng chạy ở múi giờ UTC trong khi dữ liệu giờ khám hiểu theo `Asia/Ho_Chi_Minh` (`HT-GAP-23`) → mọi so sánh cutoff `12 giờ`, kiểm tra slot đích quá khứ và lead time `30 phút` khi kích hoạt Waitlist phải quy đổi thống nhất theo `Asia/Ho_Chi_Minh` (UTC+7).

## Requirements *(mandatory)*

### Functional Requirements

- **`RS-FR-001`**: Hệ thống MUST cung cấp API mới và giao diện cho phép **bệnh nhân** (với lịch hẹn của chính mình) và **nhân viên (`staff`)** (với mọi lịch hẹn) đổi lịch sang một khung giờ khám khác còn trống (`RS-BR-01`, `RS-BR-03`).
- **`RS-FR-002`**: Hệ thống MUST kiểm tra quyền sở hữu ở tầng nghiệp vụ (service): bệnh nhân chỉ đổi được lịch hẹn của chính mình; mọi yêu cầu của bệnh nhân tác động lên lịch hẹn của người khác phải bị từ chối vì không đủ quyền (`RS-BR-01`, `HT-GAP-12`).
- **`RS-FR-003`**: Hệ thống MUST kiểm tra trạng thái lịch hẹn trước khi đổi: từ chối lịch `cancelled` (`HT-BR-09`); cho phép đổi lịch `booked` và `confirmed`, và sau khi đổi thành công MUST đưa trạng thái lịch hẹn về `booked` (`RS-BR-02`, `HT-GAP-19`).
- **`RS-FR-004`**: Hệ thống MUST kiểm tra khung giờ đích tồn tại, khác khung giờ hiện tại, đang ở trạng thái `available`, **không có đề xuất danh sách chờ đang ở trạng thái `pending`**, và thuộc **cùng chuyên khoa** với khung giờ hiện tại (`RS-BR-03`, `RS-BR-07`, `HT-BR-05`).
- **`RS-FR-005`**: Hệ thống MUST thực hiện việc giải phóng khung giờ cũ, chiếm khung giờ mới, cập nhật `slot_id`/`status`/`type`/bộ đếm số lần đổi trên **cùng bản ghi lịch hẹn** (giữ nguyên mã lịch hẹn) và ghi bản ghi lịch sử đổi lịch trong **cùng một thao tác toàn vẹn (nguyên tử)**; bất kỳ lỗi nào xảy ra phải hoàn tác toàn bộ (`RS-BR-05`, `RS-BR-09`, `RS-BR-10`).
- **`RS-FR-006`**: Hệ thống MUST bảo đảm an toàn đồng thời khi nhiều yêu cầu đổi/đặt cùng tác động lên một khung giờ đích hoặc cùng một lịch hẹn, sao cho một khung giờ không bao giờ có quá một lịch hẹn đang hoạt động (`HT-BR-07`, `HT-BR-08`) và một lịch hẹn không bao giờ vượt giới hạn **1 lần** đổi (`RS-BR-04`, `RS-BR-05`).
- **`RS-FR-007`**: Hệ thống MUST kiểm tra và thực thi giới hạn tối đa **1 lần đổi cho mỗi lịch hẹn**, tính chung cho cả bệnh nhân tự đổi và nhân viên (`staff`) đổi hộ (`RS-BR-04`).
- **`RS-FR-008`**: Hệ thống MUST kiểm tra đầy đủ theo múi giờ chuẩn **`Asia/Ho_Chi_Minh` (UTC+7)** với độ chính xác đến **giây/mili-giây** (không làm tròn theo phút): (a) giờ bắt đầu của khung giờ cũ phải còn **tối thiểu 12 giờ** (`oldSlotStart - now >= 12 giờ`; `< 12 giờ` bị từ chối); (b) khung giờ đích phải ở **tương lai** (`newSlotStart > now`; `<= now` bị từ chối); và (c) khung giờ đích không **chồng khoảng thời gian** (`new.start_time < other.end_time` và `new.end_time > other.start_time`, cùng ngày) với bất kỳ lịch hẹn `booked`/`confirmed` nào khác của chính bệnh nhân đó (`RS-BR-06`, `RS-BR-08`, `HT-GAP-03`, `HT-GAP-04`, `HT-GAP-05`, `HT-GAP-23`).
- **`RS-FR-009`**: Hệ thống MUST cho phép giữ nguyên hoặc đổi hình thức khám (`in_person`/`online`) khi đổi lịch; mọi giá trị `type` không hợp lệ MUST bị từ chối do đầu vào không hợp lệ thay vì đổi âm thầm (`RS-BR-09`, `HT-GAP-09`).
- **`RS-FR-010`**: Khi đổi lịch commit thành công, hệ thống MUST giải phóng khung giờ cũ về `available` và **tự động kích hoạt** đề xuất danh sách chờ (`Waitlist`) cho khung giờ cũ (tham chiếu `FR-006` và lead time 30 phút của `FR-009` phía `001-waitlist-management`), đặt hook ở tầng route sau commit để lỗi của Waitlist không làm hỏng phản hồi đổi lịch (`RS-BR-11`, Nguyên tắc III).
- **`RS-FR-011`**: Hệ thống MUST lưu đúng một bản ghi lịch sử bất biến cho mỗi lần đổi lịch thành công (không ghi cho lần thất bại), gồm: lịch hẹn liên quan, khung giờ cũ, khung giờ mới, trạng thái trước/sau, hình thức khám trước/sau, thời điểm đổi, người thực hiện, và **lý do đổi** (không bắt buộc) (`RS-BR-10`).
- **`RS-FR-012`**: Hệ thống MUST cung cấp API mới để xem lịch sử đổi lịch của một lịch hẹn, có kiểm tra quyền ở tầng nghiệp vụ: bệnh nhân chỉ xem lịch sử của lịch hẹn thuộc mình (từ chối người khác do không đủ quyền); nhân viên (`staff`) xem được lịch sử của mọi lịch hẹn (`RS-BR-12`).
- **`RS-FR-013`**: Giao diện bệnh nhân MUST bổ sung thao tác đổi lịch ngay từ danh sách lịch hẹn của mình (lọc gợi ý slot trống cùng chuyên khoa ở tương lai và không có đề xuất `pending`, chọn giữ/đổi `type`, ô nhập lý do không bắt buộc), hiển thị số lượt đổi đã dùng/còn lại (`0/1` hoặc `1/1`), cập nhật khung giờ mới + trạng thái `booked`, hiển thị lịch sử đổi lịch và thông báo kết quả bằng tiếng Việt. Giao diện nhân viên (`staff`) MUST bổ sung thao tác đổi lịch hộ và xem lịch sử đổi lịch cho các lịch hẹn (`RS-BR-01`, `RS-BR-12`).
- **`RS-FR-014`**: Mọi thông báo lỗi của các API mới thuộc F02 MUST bằng tiếng Việt, ngắn gọn và không lộ câu lệnh SQL, tên bảng hay dấu vết kỹ thuật (`RS-BR-14`, `HT-GAP-06`, `HT-GAP-22`).
- **`RS-FR-015`**: Hệ thống MUST giữ nguyên hoàn toàn hợp đồng (request, response, mã lỗi) và hành vi của 16 endpoint hiện có cùng luồng danh sách chờ đang chạy (`RS-BR-13`, Hiến pháp Nguyên tắc I, `001-waitlist-management` `FR-023`).
- **`RS-FR-016`**: Việc khởi tạo bảng/cột/ràng buộc mới và nạp dữ liệu mẫu mới của F02 (nếu có) MUST chạy lại nhiều lần không lỗi và tuyệt đối không ghi đè dữ liệu người dùng (`HT-GAP-01`, `HT-GAP-02` trên `src/db/seed.js` hiện hữu là lỗi nền đã biết, ngoài phạm vi F02).

### Business Rules & Nguồn quyết định (`RS-BR-*`)

| Mã | Quy tắc nghiệp vụ | Nguồn quyết định | Trạng thái | Thành phần chịu trách nhiệm |
| --- | --- | --- | --- | --- |
| **`RS-BR-01`** | **Quyền đổi lịch và sở hữu:** Bệnh nhân chỉ được đổi lịch hẹn của chính mình (sai chủ sở hữu bị từ chối do không đủ quyền). Nhân viên (`staff`) được đổi lịch hộ mọi lịch hẹn (tính chung vào giới hạn 1 lần/lịch). | Yêu cầu F02; `HT-BR-03`, `HT-BR-09` (`02`); `HT-GAP-12` (`08`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) |
| **`RS-BR-02`** | **Trạng thái lịch được phép đổi:** Lịch `cancelled` là trạng thái cuối, không đổi được. Lịch `booked` và `confirmed` đều được đổi; sau khi đổi thành công trạng thái luôn chuyển/giữ ở **`booked`** (chờ nhân viên xác nhận lại). | `HT-BR-09` (`02`); `HT-GAP-19` (`08`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) |
| **`RS-BR-03`** | **Khung giờ đích hợp lệ:** Khung giờ đích phải tồn tại, khác khung giờ hiện tại, đang `available` (nếu không còn trống thì báo *"Khung giờ không còn trống"*), và **không đang có đề xuất danh sách chờ ở trạng thái `pending`** (*"Khung giờ đang được giữ cho danh sách chờ"*); tại một thời điểm mỗi khung giờ chỉ có tối đa một lịch hẹn hoạt động. | Yêu cầu F02; `HT-BR-05`, `HT-BR-07`, `HT-BR-08` (`02`); **`Human` (2026-12-28)** | Đã chốt | Tầng service (đổi lịch) + unique index DB |
| **`RS-BR-04`** | **Giới hạn số lần đổi lịch:** Tối đa **1 lần** cho mỗi lịch hẹn, tính chung cả lần bệnh nhân tự đổi và nhân viên (`staff`) đổi hộ. | Yêu cầu F02; **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) + ràng buộc `check` trên DB |
| **`RS-BR-05`** | **Tính nguyên tử & an toàn đồng thời:** Giải phóng khung giờ cũ, chiếm khung giờ mới, cập nhật lịch hẹn, tăng bộ đếm và ghi lịch sử phải nằm trong một giao dịch có khóa dòng lịch hẹn và cả hai khung giờ (thứ tự cố định để tránh deadlock); lỗi ở bất kỳ bước nào sẽ hoàn tác toàn bộ. | Hiến pháp Nguyên tắc V; `HT-BR-07` (`02`); `HT-GAP-10` (`08`) | Đã chốt bởi Hiến pháp | Tầng service (đổi lịch) |
| **`RS-BR-06`** | **Chặn chồng khoảng giờ:** Từ chối đổi lịch nếu khung giờ đích chồng khoảng thời gian (`new.start_time < other.end_time` và `new.end_time > other.start_time`, cùng ngày) với bất kỳ lịch `booked`/`confirmed` nào khác của chính bệnh nhân (loại trừ chính lịch đang đổi). | `HT-GAP-03`, `HT-GAP-05` (`08`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) |
| **`RS-BR-07`** | **Phạm vi chuyên khoa/bác sĩ:** Khung giờ đích phải thuộc **cùng chuyên khoa** với khung giờ hiện tại; được phép đổi sang bác sĩ khác trong cùng chuyên khoa. | Yêu cầu F02; **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) |
| **`RS-BR-08`** | **Cutoff, slot quá khứ và múi giờ:** So sánh chính xác đến **giây/mili-giây** (không làm tròn theo phút) theo múi giờ chuẩn **`Asia/Ho_Chi_Minh` (UTC+7)**: (a) phải đổi trước giờ bắt đầu khung giờ cũ tối thiểu **12 giờ** (`oldSlotStart - now >= 12 giờ`; `< 12 giờ` bị từ chối); (b) chặn khung giờ đích ở quá khứ (`newSlotStart <= now` bị từ chối; `newSlotStart > now` được phép). | `HT-GAP-04`, `HT-GAP-23` (`08`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) + helper thời gian UTC+7 |
| **`RS-BR-09`** | **Mô hình đổi lịch và hình thức khám:** Cập nhật `slot_id` trên **cùng bản ghi lịch hẹn** (giữ nguyên mã lịch hẹn). Cho phép giữ nguyên hoặc đổi `type` (`in_person`/`online`); giá trị khác bị từ chối do đầu vào không hợp lệ (không đổi âm thầm như `HT-GAP-09`). | `HT-GAP-09` (`08`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) |
| **`RS-BR-10`** | **Lưu lịch sử đổi lịch:** Chỉ ghi bản ghi lịch sử bất biến khi đổi thành công (không xóa/sửa), gồm: lịch hẹn, khung giờ cũ, khung giờ mới, trạng thái trước/sau, hình thức khám trước/sau, thời điểm, người thực hiện và **lý do đổi** (không bắt buộc). | Yêu cầu F02; **`Human` (2026-12-27)** | Đã chốt | Tầng service (đổi lịch) + repository lịch sử |
| **`RS-BR-11`** | **Kích hoạt danh sách chờ:** Sau khi giao dịch đổi lịch commit thành công (`booked → available` ở khung giờ cũ), tự động kích hoạt đề xuất danh sách chờ cho khung giờ cũ (tham chiếu `FR-006` và tuân thủ lead time 30 phút `FR-009` của `001-waitlist-management`). Lỗi của bước kích hoạt không được làm đổi kết quả đổi lịch. | Tham chiếu `001-waitlist-management/spec.md` (`FR-006`, `FR-009`, `FR-023`); **`Human` (2026-12-27)** | Đã chốt | Tầng route (hook sau commit, giữ Nguyên tắc III) |
| **`RS-BR-12`** | **Quyền xem lịch sử đổi lịch:** Bệnh nhân chỉ xem được lịch sử của lịch hẹn thuộc chính mình (người khác bị từ chối do không đủ quyền). Nhân viên (`staff`) xem được lịch sử của mọi lịch hẹn trên API và giao diện. | Yêu cầu F02; `HT-BR-03`, `HT-BR-11` (`02`); **`Human` (2026-12-27)** | Đã chốt | Tầng service (lịch sử đổi lịch) |
| **`RS-BR-13`** | **Không phá hợp đồng hiện có:** Giữ nguyên request, response, mã lỗi của 16 endpoint gốc, 14 test `tests/api.test.js` và hành vi hiện tại của tính năng danh sách chờ. | Hiến pháp Nguyên tắc I; `FR-023` của Waitlist | Đã chốt bởi Hiến pháp | Toàn bộ phạm vi F02 |
| **`RS-BR-14`** | **Thông báo lỗi tiếng Việt an toàn:** Các endpoint mới của F02 chỉ trả thông báo lỗi tiếng Việt ngắn gọn, không lộ lỗi cơ sở dữ liệu, tên bảng hay dấu vết kỹ thuật. | Hiến pháp (Ràng buộc kỹ thuật bổ sung); `HT-GAP-06`, `HT-GAP-22` (`08`) | Đã chốt bởi Hiến pháp | Middleware/handler xử lý lỗi của route F02 |

### Key Entities

- **Lịch hẹn (`appointment`)**: thực thể đã có sẵn; F02 bổ sung bộ đếm số lần đổi (`reschedule_count`, mặc định `0`, ràng buộc giá trị trong `[0, 1]`). Việc đổi lịch cập nhật trực tiếp `slot_id`, `status` (`booked`), `type` và `reschedule_count` trên cùng bản ghi.
- **Khung giờ khám (`slot`)**: thực thể đã có sẵn; tham chiếu khung giờ cũ (được giải phóng về `available`) và khung giờ mới (được chiếm sang `booked`) trong giao dịch đổi lịch.
- **Bản ghi lịch sử đổi lịch (`appointment_reschedule_history`)**: thực thể mới bất biến đại diện cho một lần đổi lịch thành công. Gồm: lịch hẹn liên quan, khung giờ cũ, khung giờ mới, trạng thái trước/sau, hình thức khám trước/sau, người thực hiện, thời điểm đổi và lý do đổi (tùy chọn).
- **Danh sách chờ & Đề xuất slot**: các thực thể đã có từ `001-waitlist-management`; F02 không định nghĩa lại, chỉ tương tác qua hook sau commit cho khung giờ cũ (`RS-BR-11`), từ chối đổi lịch vào khung giờ đích đang có đề xuất `pending` (`RS-AC-3.3`, `Human` 2026-12-28), và kiểm tra lại xung đột khi ứng viên đồng ý đề xuất (`RS-AC-3.4`).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **`SC-001`**: Bệnh nhân và nhân viên có thể hoàn tất việc đổi lịch hẹn sang khung giờ còn trống cùng chuyên khoa trong một thao tác duy nhất trên giao diện (không phải tự hủy trước rồi đặt lại sau).
- **`SC-002`**: 100% trường hợp đổi lịch thành công đều giữ nguyên mã lịch hẹn, đưa trạng thái về `booked`, giải phóng khung giờ cũ về `available`, chiếm khung giờ mới sang `booked`, tăng bộ đếm số lần đổi lên `1` và tạo đúng `1` bản ghi lịch sử đổi lịch; 100% trường hợp thất bại không làm mất khung giờ cũ, không tăng lượt đổi và không sinh bản ghi lịch sử rác.
- **`SC-003`**: 100% kiểm thử đồng thời vào cùng một khung giờ đích hoặc cùng một lịch hẹn chỉ cho phép đúng một yêu cầu hợp lệ thành công — không tạo hai lịch hẹn hoạt động cho cùng một khung giờ và không vượt giới hạn `1` lần đổi.
- **`SC-004`**: 100% các mốc kiểm tra thời gian (cutoff 12 giờ, chặn khung giờ đích ở quá khứ, đồng bộ với lead time 30 phút của danh sách chờ) hoạt động đúng theo múi giờ `Asia/Ho_Chi_Minh` (UTC+7) kể cả trong khung `00:00–07:00` giờ địa phương (khắc phục `HT-GAP-23` trong phạm vi F02).
- **`SC-005`**: 100% tiêu chí chấp nhận `RS-AC-*` có ít nhất một ca kiểm thử tự động trỏ trực tiếp về mã tiêu chí (Nguyên tắc VIII, G1), bao gồm ca kiểm thử quyền sở hữu từ chối truy cập trái phép cho cả đổi lịch và xem lịch sử (G3; mã lỗi HTTP chi tiết xem tại `contracts/reschedule-api.md`).
- **`SC-006`**: Toàn bộ 16 endpoint hiện có và 14 kịch bản kiểm thử gốc của MedBook (cũng như các kịch bản của danh sách chờ) vẫn hoạt động nguyên vẹn và xanh 100% (G2, G5).

## Assumptions

- Hệ thống tiếp tục sử dụng cơ chế xác thực demo hiện có (`HT-BR-01`, `HT-BR-02`), trong đó mọi kiểm tra quyền sở hữu dữ liệu thực hiện ở tầng service (Nguyên tắc III, Hiến pháp Ràng buộc bổ sung).
- **Không chỉnh sửa** `specs/001-waitlist-management/spec.md`; việc đổi lịch kích hoạt đề xuất danh sách chờ được đặc tả trực tiếp tại `RS-BR-11` của tài liệu này và tham chiếu tới `FR-006` của `001-waitlist-management` (quyết định `Human` 2026-12-28). Trong `/speckit-plan` cần kiểm tra cách tính `startsWithin` của `offerRepository.js` để đảm bảo nhất quán múi giờ `Asia/Ho_Chi_Minh` (UTC+7) khi hook từ F02 chạy (`HT-GAP-23`). Lưu ý thêm: (a) do cutoff `RS-BR-08` là **12 giờ**, mọi khung giờ cũ sau đổi hợp lệ đều còn `>= 12 giờ` (lớn hơn ngưỡng `30 phút` của `FR-009` trong luồng thông thường); (b) `RS-BR-06` kiểm tra chồng khoảng thời gian (`new.start_time < other.end_time && new.end_time > other.start_time`), chặt hơn mô tả trùng giờ ở `FR-008` phía `001-waitlist-management`.
- Các chức năng tạo/sửa bác sĩ, quản lý hồ sơ bệnh nhân nâng cao, hay gửi thông báo ra ngoài (email/SMS) nằm **ngoài phạm vi** F02.
- Không thêm bất kỳ dependency runtime nào ngoài `express` và `pg` (Nguyên tắc II).
- Việc bổ sung `HT-API-13` response không thay đổi (Nguyên tắc I, G5) — thông tin số lượt đổi còn lại và lịch sử đổi lịch trên giao diện sẽ lấy qua endpoint mới của F02 (sẽ chốt chi tiết hợp đồng trong `/speckit-plan`).
