# Đặc tả tính năng: Đổi lịch khám (Appointment Rescheduling — F02)

**Feature Branch**: `002-appointment-rescheduling`

**Created**: 2026-12-27

**Status**: Draft

**Input**: User description: "Bổ sung chức năng F02 — Đổi lịch khám (Appointment Rescheduling) cho MedBook: cho phép bệnh nhân đổi lịch hẹn sang khung giờ còn trống, kiểm tra điều kiện hợp lệ và giới hạn số lần đổi, giải phóng khung giờ cũ và lưu lịch sử đổi lịch (gồm API và giao diện)."

**Tài liệu tham chiếu bối cảnh hiện trạng**:
- Hiến pháp dự án: `.specify/memory/constitution.md` (v1.1.0, Nguyên tắc I–VIII & 3 Hard Gates).
- Quy tắc nghiệp vụ hiện có: `context/boi-canh-chung/02-quy-tac-nghiep-vu.md` (`HT-BR-01` → `HT-BR-16`).
- Khoảng trống, lỗi và rủi ro đã biết: `context/boi-canh-chung/08-khoang-trong.md` (`HT-GAP-03`, `04`, `06`, `09`, `10`, `12`, `18`, `19`, `21`, `22`, `23`).
- Giao diện với tính năng danh sách chờ đã có: `specs/001-waitlist-management/spec.md` (`FR-006`, `FR-008`, `FR-009`, `FR-013`, `FR-023`).

> **Quy ước mã truy vết**: `RS-FR-*` (yêu cầu chức năng), `RS-BR-*` (quy tắc nghiệp vụ kèm nguồn quyết định), `RS-AC-*` (tiêu chí chấp nhận dạng Given–When–Then). Mọi điểm chưa đủ căn cứ để chốt được gắn `[CẦN XÁC NHẬN]` theo Nguyên tắc VI — không tự suy diễn thành quy tắc đã duyệt.

## Clarifications

### Chưa xác nhận — cần phản hồi trước `/speckit-plan`

Các câu hỏi nghiệp vụ còn mở được gắn nhãn `[CẦN XÁC NHẬN]` tại đúng quy tắc `RS-BR-*` liên quan và tổng hợp thành bảng ở mục **Tổng hợp các điểm `[CẦN XÁC NHẬN]`** cuối tài liệu.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Bệnh nhân đổi lịch hẹn sang khung giờ còn trống (Priority: P1)

Một bệnh nhân đang có lịch hẹn hợp lệ nhưng bận vào giờ đã đặt. Thay vì phải hủy lịch rồi tự đặt lại từ đầu, bệnh nhân chọn lịch hẹn của mình trên giao diện, xem các khung giờ còn trống, chọn một khung giờ mới phù hợp và xác nhận đổi lịch. Hệ thống kiểm tra hợp lệ, cập nhật lịch hẹn sang khung giờ mới, giải phóng khung giờ cũ và ghi nhận lịch sử đổi lịch.

**Why this priority**: Đây là giá trị cốt lõi của F02 — mang lại trải nghiệm đổi lịch an toàn trong một thao tác thay vì buộc bệnh nhân tự hủy trước rồi đặt sau (rủi ro mất khung giờ nếu đặt sau thất bại).

**Independent Test**: Có thể kiểm thử độc lập bằng cách đăng nhập vai trò bệnh nhân đã có một lịch hẹn đang hoạt động, chọn một khung giờ trống hợp lệ khác, gửi yêu cầu đổi lịch (qua API hoặc giao diện), rồi xác minh lịch hẹn đã gắn với khung giờ mới, khung giờ mới không còn trống, khung giờ cũ trở về còn trống và đã có 1 bản ghi lịch sử đổi lịch.

**Acceptance Scenarios**:

1. **`RS-AC-1.1`** — **Given** bệnh nhân đang sở hữu một lịch hẹn ở trạng thái chờ xác nhận (`booked`) và còn lượt đổi lịch, cùng một khung giờ đích khác đang còn trống và hợp lệ, **When** bệnh nhân thực hiện đổi lịch sang khung giờ đích đó (qua API hoặc giao diện), **Then** hệ thống hoàn tất đổi lịch trong một thao tác nguyên tử: lịch hẹn trỏ sang khung giờ đích, khung giờ đích chuyển sang đã đặt, khung giờ cũ chuyển về còn trống, số lần đổi của lịch hẹn tăng thêm 1 và hệ thống ghi nhận 1 bản ghi lịch sử đổi lịch.
2. **`RS-AC-1.2`** — **Given** bệnh nhân đang sở hữu một lịch hẹn hợp lệ, **When** bệnh nhân gửi yêu cầu đổi sang một khung giờ không tồn tại hoặc đã ở trạng thái đã đặt, **Then** hệ thống từ chối yêu cầu với thông báo tiếng Việt ngắn gọn, giữ nguyên khung giờ cũ ở trạng thái đã đặt, không tăng số lần đổi và không ghi lịch sử đổi lịch.
3. **`RS-AC-1.3`** — **Given** bệnh nhân đang sở hữu một lịch hẹn gắn với khung giờ X, **When** bệnh nhân gửi yêu cầu đổi lịch sang đúng khung giờ X hiện tại, **Then** hệ thống từ chối yêu cầu, không tăng số lần đổi và không ghi lịch sử đổi lịch.
4. **`RS-AC-1.4`** — **Given** lịch hẹn thuộc về bệnh nhân A, **When** bệnh nhân B (không phải chủ sở hữu) gửi yêu cầu đổi lịch hẹn đó, **Then** hệ thống từ chối vì không đủ quyền (mã 403), không thay đổi bất kỳ khung giờ hay dữ liệu lịch sử nào.
5. **`RS-AC-1.5`** — **Given** lịch hẹn đang ở trạng thái đã hủy (`cancelled`), **When** bệnh nhân gửi yêu cầu đổi lịch, **Then** hệ thống từ chối vì lịch đã hủy là trạng thái cuối (`HT-BR-09`), không thay đổi khung giờ và không ghi lịch sử.
6. **`RS-AC-1.6`** — **Given** một khung giờ đích đang còn trống và có hai yêu cầu đặt/đổi đồng thời (từ hai bệnh nhân khác nhau, hoặc một yêu cầu đổi lịch và một yêu cầu đặt mới) nhắm tới đúng khung giờ đích đó, **When** cả hai yêu cầu được xử lý gần như cùng lúc, **Then** đúng một yêu cầu thành công chiếm được khung giờ đích; yêu cầu còn lại bị từ chối vì xung đột trạng thái, và lịch hẹn của người thất bại vẫn giữ nguyên khung giờ cũ mà không bị giải phóng nhầm.
7. **`RS-AC-1.7`** — **Given** lịch hẹn đang ở trạng thái đã xác nhận (`confirmed`), **When** bệnh nhân gửi yêu cầu đổi lịch, **Then** hệ thống áp dụng quy định `[CẦN XÁC NHẬN]` tại `RS-BR-02` (cho phép hay từ chối; nếu cho phép thì giữ `confirmed` hay quay về `booked` chờ nhân viên xác nhận lại).
8. **`RS-AC-1.8`** — **Given** bệnh nhân gửi yêu cầu đổi lịch với thiếu thông tin bắt buộc (ví dụ thiếu khung giờ đích) hoặc dữ liệu định danh không hợp lệ, **When** hệ thống tiếp nhận, **Then** hệ thống trả thông báo lỗi tiếng Việt rõ ràng, không lộ thông tin kỹ thuật nội bộ (`HT-GAP-06`, `HT-GAP-22`), và không thay đổi trạng thái dữ liệu.

---

### User Story 2 - Kiểm soát điều kiện hợp lệ và giới hạn số lần đổi lịch (Priority: P1)

Hệ thống bảo vệ lịch khám và tài nguyên bác sĩ bằng cách kiểm tra đầy đủ các điều kiện nghiệp vụ trước khi cho phép đổi lịch, bao gồm giới hạn số lần đổi tối đa, trạng thái lịch hẹn, thời điểm bắt đầu và quy tắc tránh trùng lịch.

**Why this priority**: Yêu cầu gốc nêu rõ phải *"kiểm tra điều kiện hợp lệ và giới hạn số lần đổi"*; nếu thiếu tầng kiểm soát này, bệnh nhân có thể đổi lịch vô hạn hoặc tạo lịch khám sai quy định.

**Independent Test**: Có thể kiểm thử độc lập bằng cách đưa một lịch hẹn tới sát ngưỡng giới hạn số lần đổi hoặc vi phạm từng điều kiện hợp lệ (trùng giờ, quá sát giờ, ngoài phạm vi chuyên khoa/bác sĩ, khung giờ quá khứ), xác minh hệ thống chặn đúng điều kiện và không làm thay đổi dữ liệu.

**Acceptance Scenarios**:

1. **`RS-AC-2.1`** — **Given** một lịch hẹn đã đạt đến giới hạn số lần đổi tối đa (giá trị `N` `[CẦN XÁC NHẬN]` tại `RS-BR-04`), **When** bệnh nhân tiếp tục gửi yêu cầu đổi lịch sang một khung giờ trống khác, **Then** hệ thống từ chối yêu cầu với thông báo đã hết lượt đổi lịch, giữ nguyên lịch hẹn, khung giờ cũ và khung giờ đích.
2. **`RS-AC-2.2`** — **Given** một lịch hẹn đang ở lần đổi hợp lệ cuối cùng (đã đổi `N - 1` lần), **When** bệnh nhân gửi hai yêu cầu đổi lịch đồng thời cho cùng lịch hẹn đó sang hai khung giờ trống khác nhau, **Then** đúng một yêu cầu thành công (số lần đổi đạt `N`), yêu cầu còn lại bị từ chối vì vượt giới hạn hoặc xung đột trạng thái, và không bao giờ ghi nhận số lần đổi vượt quá `N`.
3. **`RS-AC-2.3`** — **Given** giờ bắt đầu của lịch hẹn cũ đã quá sát thời điểm hiện tại (nhỏ hơn ngưỡng tối thiểu `[CẦN XÁC NHẬN]` tại `RS-BR-08`), **When** bệnh nhân yêu cầu đổi lịch, **Then** hệ thống từ chối yêu cầu theo đúng ngưỡng thời gian và quy ước múi giờ đã chốt.
4. **`RS-AC-2.4`** — **Given** khung giờ đích có ngày/giờ bắt đầu ở quá khứ theo quy ước múi giờ chuẩn (`HT-GAP-04`, `HT-GAP-23`), **When** bệnh nhân gửi yêu cầu đổi lịch sang khung giờ đó, **Then** hệ thống xử lý theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-08`.
5. **`RS-AC-2.5`** — **Given** bệnh nhân đang có một lịch hẹn hoạt động khác trùng ngày và giờ với khung giờ đích (`HT-GAP-03`), **When** bệnh nhân gửi yêu cầu đổi lịch sang khung giờ đích đó, **Then** hệ thống xử lý theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-06` (chặn trùng giờ hay cho phép).
6. **`RS-AC-2.6`** — **Given** khung giờ đích thuộc bác sĩ hoặc chuyên khoa khác với lịch hẹn hiện tại, **When** bệnh nhân gửi yêu cầu đổi lịch, **Then** hệ thống xử lý theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-07`.

---

### User Story 3 - Giải phóng khung giờ cũ và phối hợp an toàn với danh sách chờ (Priority: P2)

Khi bệnh nhân đổi lịch thành công, khung giờ cũ phải được giải phóng ngay để không bị bỏ trống lãng phí và phối hợp nhất quán với luồng danh sách chờ hiện có mà không làm gián đoạn phản hồi đổi lịch của bệnh nhân.

**Why this priority**: Đảm bảo nhất quán dữ liệu giữa đặt lịch, đổi lịch và danh sách chờ (`001-waitlist-management`), đồng thời giữ nguyên hành vi của các luồng cũ.

**Independent Test**: Có thể kiểm thử độc lập bằng cách thực hiện đổi lịch thành công rồi kiểm tra (a) khung giờ cũ xuất hiện lại trong danh sách khung giờ còn trống và đặt lại được, (b) nếu kích hoạt danh sách chờ được bật thì ứng viên phù hợp nhận đề xuất, và (c) khi khung giờ đích đang có đề xuất danh sách chờ đang mở thì đề xuất đó bị vô hiệu hóa khi ứng viên đồng ý.

**Acceptance Scenarios**:

1. **`RS-AC-3.1`** — **Given** bệnh nhân đã đổi lịch thành công từ khung giờ cũ A sang khung giờ mới B, **When** một bệnh nhân khác xem danh sách khung giờ còn trống (từ hôm nay trở đi, theo `HT-BR-12`) hoặc thực hiện đặt khung giờ A, **Then** khung giờ A ở trạng thái còn trống và có thể được đặt lại bình thường.
2. **`RS-AC-3.2`** — **Given** đổi lịch thành công giải phóng khung giờ cũ A (có giờ bắt đầu còn đủ xa theo ngưỡng lead time 30 phút của `001-waitlist-management` `FR-009`), **When** có bệnh nhân phù hợp đang chờ trong danh sách chờ, **Then** việc tự động gửi đề xuất danh sách chờ cho khung giờ A được thực hiện theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-11`; nếu bước xét danh sách chờ gặp lỗi bất ngờ, kết quả đổi lịch của bệnh nhân vẫn thành công và không bị đảo ngược.
3. **`RS-AC-3.3`** — **Given** khung giờ đích B đang còn trống nhưng có một đề xuất danh sách chờ đang chờ phản hồi cho bệnh nhân W, **When** bệnh nhân A đổi lịch thành công sang khung giờ B trước khi W phản hồi, **Then** đổi lịch của A vẫn thành công chiếm khung giờ B; khi W sau đó bấm đồng ý đề xuất, hệ thống phát hiện khung giờ B không còn trống, đánh dấu đề xuất của W là không còn hiệu lực và không tạo lịch hẹn trùng (phù hợp `001-waitlist-management` `FR-013`).
4. **`RS-AC-3.4`** — **Given** bệnh nhân A đang giữ một đề xuất danh sách chờ chưa phản hồi cho khung giờ C, **When** bệnh nhân A đổi một lịch hẹn khác sang khung giờ D trùng ngày giờ với khung giờ C, **Then** khi A bấm đồng ý đề xuất khung giờ C sau đó, hệ thống kiểm tra lại xung đột lịch (phù hợp `001-waitlist-management` `FR-008`), từ chối tạo lịch hẹn thứ hai trùng giờ và chuyển đề xuất khung giờ C cho ứng viên kế tiếp.
5. **`RS-AC-3.5`** — **Given** toàn bộ 16 endpoint hiện có của MedBook và 14 kịch bản kiểm thử gốc, **When** tính năng đổi lịch được bổ sung, **Then** request, response, mã lỗi và hành vi của các chức năng hiện có (xem bác sĩ, xem slot, đặt lịch, hủy lịch, xác nhận lịch, quản lý slot) không thay đổi (`RS-BR-13`).

---

### User Story 4 - Lưu và xem lịch sử đổi lịch trên API và giao diện (Priority: P3)

Mọi lần đổi lịch thành công đều để lại dấu vết kiểm toán rõ ràng để bệnh nhân tự theo dõi các thay đổi của lịch hẹn mình và (nếu được phép) nhân viên đối chiếu khi hỗ trợ. Giao diện lịch hẹn của bệnh nhân hiển thị thao tác đổi lịch, số lượt đổi còn lại và lịch sử các lần đổi.

**Why this priority**: Hoàn thiện yêu cầu *"lưu lịch sử đổi lịch (gồm API và giao diện)"* để minh bạch vận hành, nhưng có thể kiểm chứng sau khi luồng đổi lịch cốt lõi đã chạy đúng.

**Independent Test**: Có thể kiểm thử độc lập sau khi đổi một lịch hẹn thành công ít nhất một lần: gọi API xem lịch sử và mở màn hình lịch hẹn của bệnh nhân để xác nhận thông tin khung giờ cũ, khung giờ mới, thời điểm đổi và số lần đổi hiển thị đúng.

**Acceptance Scenarios**:

1. **`RS-AC-4.1`** — **Given** một lịch hẹn vừa được đổi thành công từ khung giờ A sang khung giờ B (rồi sau đó từ B sang C), **When** chủ sở hữu xem lịch sử đổi lịch của lịch hẹn đó qua API hoặc giao diện, **Then** hệ thống hiển thị đủ cả 2 bản ghi theo thứ tự rõ ràng (mỗi bản ghi có khung giờ cũ, khung giờ mới, thời điểm đổi, người thực hiện và lý do đổi nếu tính năng cho phép nhập lý do).
2. **`RS-AC-4.2`** — **Given** một yêu cầu đổi lịch bị từ chối vì bất kỳ lý do nào (không đủ quyền, hết lượt đổi, khung giờ đã đặt, lỗi kiểm tra điều kiện), **When** xem lại lịch sử đổi lịch, **Then** không có bản ghi lịch sử nào được thêm cho lần thất bại đó và số lần đổi không tăng.
3. **`RS-AC-4.3`** — **Given** lịch sử đổi lịch thuộc về lịch hẹn của bệnh nhân A, **When** bệnh nhân B gửi yêu cầu xem lịch sử đó, **Then** hệ thống từ chối vì không đủ quyền (mã 403).
4. **`RS-AC-4.4`** — **Given** nhân viên (staff) yêu cầu xem lịch sử đổi lịch của một lịch hẹn bất kỳ, **When** hệ thống xử lý yêu cầu, **Then** hệ thống áp dụng quyền xem theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-12`.
5. **`RS-AC-4.5`** — **Given** bệnh nhân mở màn hình danh sách lịch hẹn của mình trên giao diện, **When** bệnh nhân thao tác đổi lịch một lịch hẹn hợp lệ, **Then** giao diện cho phép chọn khung giờ trống, hiển thị rõ số lượt đổi đã dùng/còn lại, thông báo kết quả (thành công hoặc thông báo lỗi tiếng Việt dễ hiểu khi bị từ chối), cập nhật ngay thông tin khung giờ mới trên danh sách lịch hẹn và hiển thị được lịch sử đổi lịch.

---

### Edge Cases

- Khung giờ đích bị nhân viên chặn giờ hoặc bị bệnh nhân khác đặt ngay trong khoảnh khắc giữa lúc bệnh nhân xem danh sách trống và lúc bấm xác nhận đổi lịch → từ chối đổi lịch, giữ nguyên khung giờ cũ cho bệnh nhân (`RS-AC-1.2`, `RS-AC-1.6`).
- Nhân viên mở lại hoặc sửa khung giờ đồng thời với lúc bệnh nhân đổi lịch liên quan đến khung giờ đó (lưu ý `HT-GAP-10`: `PUT /api/slots/:id` hiện chưa bọc giao dịch) → luồng đổi lịch mới phải luôn khóa dòng cả hai khung giờ trong giao dịch để tránh lệch trạng thái.
- Hai yêu cầu đổi cùng một lịch hẹn gửi gần như đồng thời (bấm đúp hoặc mở hai tab) sang hai khung giờ khác nhau → chỉ một yêu cầu thành công, không giải phóng sai khung giờ và không vượt giới hạn số lần đổi (`RS-AC-2.2`).
- Bệnh nhân có lịch hẹn cũ là lịch đã được tạo qua danh sách chờ → đổi lịch vẫn phải áp dụng cùng quy tắc như lịch đặt trực tiếp (chờ xác nhận nếu có ngoại lệ khác).
- Bệnh nhân đổi lịch sang khung giờ mới nhưng dữ liệu `slots` hiện hữu có hai khung giờ chồng nhau của cùng một bác sĩ (`HT-GAP-05`) → cần lưu ý khi kiểm tra trùng giờ ở `RS-BR-06` (so trùng điểm bắt đầu hay so chồng khoảng thời gian).
- Bệnh nhân gửi mã lịch hẹn hoặc mã khung giờ đích sai định dạng (ví dụ chữ thay vì số) → trả lỗi 400 tiếng Việt, không lộ lỗi cơ sở dữ liệu (`HT-GAP-06`, `HT-GAP-22`).
- Hệ thống chạy ở múi giờ UTC trong khi giờ khám được hiểu theo giờ địa phương (`HT-GAP-23`) → mọi so sánh cutoff, quá khứ và thời gian dẫn trước 30 phút của danh sách chờ phải dùng cùng một quy ước múi giờ đã thống nhất.

## Requirements *(mandatory)*

### Functional Requirements

- **`RS-FR-001`**: Hệ thống MUST cung cấp API mới và thao tác trên giao diện cho phép bệnh nhân đã đăng nhập đổi một lịch hẹn của chính mình sang một khung giờ khám khác còn trống (`RS-BR-01`, `RS-BR-03`).
- **`RS-FR-002`**: Hệ thống MUST kiểm tra quyền sở hữu ở tầng nghiệp vụ (service): bệnh nhân chỉ đổi được lịch hẹn của chính mình; mọi yêu cầu đổi lịch của người khác phải bị từ chối với mã 403 (`RS-BR-01`, `HT-GAP-12`).
- **`RS-FR-003`**: Hệ thống MUST kiểm tra trạng thái lịch hẹn trước khi đổi: từ chối lịch đã hủy (`RS-BR-02`, `HT-BR-09`), và xử lý lịch đã xác nhận theo quy định `[CẦN XÁC NHẬN]` tại `RS-BR-02` (`HT-GAP-19`).
- **`RS-FR-004`**: Hệ thống MUST kiểm tra khung giờ đích tồn tại, khác khung giờ hiện tại và đang ở trạng thái còn trống (`RS-BR-03`, `HT-BR-05`).
- **`RS-FR-005`**: Hệ thống MUST thực hiện việc giải phóng khung giờ cũ, chiếm khung giờ mới, cập nhật lịch hẹn, tăng bộ đếm số lần đổi và ghi bản ghi lịch sử đổi lịch trong **cùng một thao tác toàn vẹn (nguyên tử)**; nếu bất kỳ bước nào thất bại thì toàn bộ thay đổi phải được hoàn tác (`RS-BR-05`, `RS-BR-10`).
- **`RS-FR-006`**: Hệ thống MUST bảo đảm an toàn đồng thời khi nhiều yêu cầu đổi/đặt cùng tác động lên một khung giờ đích hoặc cùng một lịch hẹn, sao cho một khung giờ không bao giờ có quá một lịch hẹn đang hoạt động (`HT-BR-07`, `HT-BR-08`) và một lịch hẹn không bao giờ vượt giới hạn số lần đổi (`RS-BR-04`, `RS-BR-05`).
- **`RS-FR-007`**: Hệ thống MUST kiểm tra và thực thi giới hạn số lần đổi lịch theo quy tắc `RS-BR-04` (`[CẦN XÁC NHẬN]` giá trị tối đa và cách tính).
- **`RS-FR-008`**: Hệ thống MUST kiểm tra điều kiện trùng giờ với lịch hẹn khác của cùng bệnh nhân (`HT-GAP-03`), phạm vi chuyên khoa/bác sĩ đích (`RS-BR-07`), thời hạn tối thiểu trước giờ khám cũ và khung giờ quá khứ theo quy ước múi giờ thống nhất (`HT-GAP-04`, `HT-GAP-23`, `RS-BR-08`) ngay khi các mục `[CẦN XÁC NHẬN]` tương ứng được chốt.
- **`RS-FR-009`**: Hệ thống MUST giữ nguyên hoặc cho phép cập nhật hình thức khám (`in_person`/`online`) theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-09`, và MUST từ chối giá trị hình thức khám không hợp lệ thay vì đổi âm thầm (`HT-GAP-09`).
- **`RS-FR-010`**: Khi đổi lịch thành công, hệ thống MUST giải phóng khung giờ cũ về trạng thái còn trống để có thể đặt lại, đồng thời xử lý việc kích hoạt danh sách chờ theo quyết định `[CẦN XÁC NHẬN]` tại `RS-BR-11` mà không làm đổi kết quả đổi lịch nếu bước kích hoạt gặp lỗi.
- **`RS-FR-011`**: Hệ thống MUST lưu một bản ghi lịch sử cho mỗi lần đổi lịch thành công (không ghi cho lần thất bại), tối thiểu gồm: lịch hẹn liên quan, khung giờ cũ, khung giờ mới, thời điểm đổi, người thực hiện, và trường lý do/trạng thái trước-sau nếu được chốt tại `RS-BR-10`.
- **`RS-FR-012`**: Hệ thống MUST cung cấp API mới để xem lịch sử đổi lịch của một lịch hẹn, có kiểm tra quyền sở hữu ở tầng nghiệp vụ (bệnh nhân chỉ xem lịch của mình; quyền của nhân viên theo `[CẦN XÁC NHẬN]` tại `RS-BR-12`).
- **`RS-FR-013`**: Giao diện bệnh nhân MUST bổ sung thao tác đổi lịch ngay từ danh sách lịch hẹn của mình, cho phép chọn khung giờ trống, hiển thị rõ số lượt đổi đã dùng/còn lại (khi chốt `RS-BR-04`), hiển thị lịch sử đổi lịch và phản hồi thành công/lỗi rõ ràng bằng tiếng Việt.
- **`RS-FR-014`**: Mọi thông báo lỗi của các API mới thuộc F02 MUST bằng tiếng Việt, ngắn gọn và không lộ câu lệnh SQL, tên bảng hay dấu vết kỹ thuật (`RS-BR-14`, `HT-GAP-06`, `HT-GAP-22`).
- **`RS-FR-015`**: Hệ thống MUST giữ nguyên hoàn toàn hợp đồng (request, response, mã lỗi) và hành vi của 16 endpoint hiện có cùng tính năng danh sách chờ đang chạy (`RS-BR-13`, Hiến pháp Nguyên tắc I, `001-waitlist-management` `FR-023`).
- **`RS-FR-016`**: Nếu cần bổ sung cấu trúc dữ liệu mới hoặc dữ liệu mẫu phục vụ kiểm thử, việc khởi tạo phải chạy lại nhiều lần không lỗi và tuyệt đối không ghi đè dữ liệu người dùng (`HT-GAP-01`, `HT-GAP-02`).

### Business Rules & Nguồn quyết định (`RS-BR-*`)

| Mã | Quy tắc nghiệp vụ | Nguồn quyết định | Trạng thái | Thành phần chịu trách nhiệm |
| --- | --- | --- | --- | --- |
| **`RS-BR-01`** | **Quyền đổi lịch và sở hữu:** Bệnh nhân chỉ được đổi lịch hẹn của chính mình; sai chủ sở hữu bị từ chối (403). Vai trò nhân viên (staff) có được đổi lịch hộ bệnh nhân không? | Yêu cầu F02; `HT-BR-03`, `HT-BR-09` (`02`); `HT-GAP-12` (`08`) | `[CẦN XÁC NHẬN]` phần quyền staff đổi hộ | Tầng service (đổi lịch) |
| **`RS-BR-02`** | **Trạng thái lịch được phép đổi:** Lịch `cancelled` là trạng thái cuối, không đổi được. Lịch `confirmed` có được bệnh nhân đổi không; nếu có thì sau đổi giữ `confirmed` hay quay về `booked` chờ staff xác nhận lại? | `HT-BR-09` (`02`); `HT-GAP-19` (`08`) | `[CẦN XÁC NHẬN]` đối với `confirmed` | Tầng service (đổi lịch) |
| **`RS-BR-03`** | **Khung giờ đích hợp lệ:** Khung giờ đích phải tồn tại, khác khung giờ hiện tại và đang `available`; tại một thời điểm mỗi khung giờ chỉ có tối đa một lịch hẹn hoạt động. | Yêu cầu F02; `HT-BR-05`, `HT-BR-07`, `HT-BR-08` (`02`) | Đã có căn cứ từ hiện trạng | Tầng service (đổi lịch) + ràng buộc duy nhất ở CSDL |
| **`RS-BR-04`** | **Giới hạn số lần đổi lịch:** Mỗi lịch hẹn có giới hạn tối đa `N` lần đổi. Cần chốt: `N` là bao nhiêu (vd. 1, 2 hay 3), đếm theo từng lịch hẹn hay theo bệnh nhân/tháng, và lần staff đổi hộ (nếu có) có tính vào `N` không. | Yêu cầu F02 | `[CẦN XÁC NHẬN]` | Tầng service (đổi lịch) + ràng buộc dữ liệu |
| **`RS-BR-05`** | **Tính nguyên tử & an toàn đồng thời:** Giải phóng khung giờ cũ, chiếm khung giờ mới, cập nhật lịch hẹn, tăng bộ đếm và ghi lịch sử phải nằm trong một giao dịch có khóa dòng cả hai khung giờ và lịch hẹn; lỗi ở bất kỳ bước nào sẽ hoàn tác toàn bộ. | Hiến pháp Nguyên tắc V; `HT-BR-07` (`02`); `HT-GAP-10` (`08`) | Đã chốt bởi Hiến pháp | Tầng service (đổi lịch) |
| **`RS-BR-06`** | **Trùng giờ với lịch hẹn khác của bệnh nhân:** Có chặn đổi sang khung giờ trùng ngày giờ (hoặc chồng khoảng giờ, lưu ý `HT-GAP-05`) với một lịch hẹn hoạt động khác của chính bệnh nhân không? | `HT-GAP-03`, `HT-GAP-05` (`08`); đối chiếu `FR-008` của `001-waitlist-management` | `[CẦN XÁC NHẬN]` | Tầng service (đổi lịch) |
| **`RS-BR-07`** | **Phạm vi chuyên khoa / bác sĩ của khung giờ đích:** Bệnh nhân chỉ được đổi sang khung giờ của cùng bác sĩ, cùng chuyên khoa, hay bất kỳ khung giờ còn trống nào? | Yêu cầu F02 (chưa nêu phạm vi) | `[CẦN XÁC NHẬN]` | Tầng service (đổi lịch) |
| **`RS-BR-08`** | **Thời gian tối thiểu (cutoff), quá khứ và múi giờ:** Phải đổi trước giờ khám cũ tối thiểu bao lâu? Có chặn đổi sang khung giờ quá khứ không? Múi giờ chuẩn để diễn giải ngày/giờ khám (vd. `Asia/Ho_Chi_Minh`) là gì? | `HT-GAP-04`, `HT-GAP-23` (`08`) | `[CẦN XÁC NHẬN]` | Tầng service (đổi lịch) + quy ước thời gian dùng chung |
| **`RS-BR-09`** | **Mô hình đổi lịch và hình thức khám (`type`):** Đổi lịch bằng cách cập nhật khung giờ trên cùng bản ghi lịch hẹn (giữ nguyên mã lịch hẹn) hay đánh dấu hủy bản ghi cũ và tạo bản ghi mới? Có cho đổi `type` (`in_person`/`online`) khi đổi lịch không (nếu nhận giá trị khác thì phải báo 400 thay vì đổi âm thầm như `HT-GAP-09`)? | `HT-GAP-09` (`08`); yêu cầu lưu lịch sử | `[CẦN XÁC NHẬN]` | Tầng service (đổi lịch) |
| **`RS-BR-10`** | **Lưu lịch sử đổi lịch:** Chỉ ghi bản ghi lịch sử khi đổi thành công (bất biến, không xóa/sửa), tối thiểu gồm: lịch hẹn, khung giờ cũ, khung giờ mới, thời điểm, người thực hiện. Cần chốt có bắt buộc/cho phép nhập **lý do đổi** không. | Yêu cầu F02 | `[CẦN XÁC NHẬN]` phần trường lý do | Tầng service (đổi lịch) + repository lịch sử |
| **`RS-BR-11`** | **Kích hoạt danh sách chờ khi giải phóng khung giờ cũ:** Đổi lịch làm khung giờ cũ chuyển `booked → available` có tự động kích hoạt xét đề xuất danh sách chờ (sau khi lưu thành công, tuân thủ lead time 30 phút ở `FR-009` và không đổi kết quả đổi lịch nếu lỗi) không? | `001-waitlist-management/spec.md` (`FR-006`, `FR-009`, `FR-023`) | `[CẦN XÁC NHẬN]` | Tầng route (hook sau commit, giữ Nguyên tắc III) |
| **`RS-BR-12`** | **Quyền xem lịch sử đổi lịch:** Bệnh nhân chỉ xem được lịch sử của lịch hẹn thuộc chính mình (người khác bị 403). Nhân viên (staff) có được xem lịch sử đổi lịch của mọi lịch hẹn (và lọc trên giao diện staff) không? | Yêu cầu F02; `HT-BR-03`, `HT-BR-11` (`02`) | `[CẦN XÁC NHẬN]` phần quyền/giao diện staff | Tầng service (lịch sử đổi lịch) |
| **`RS-BR-13`** | **Không phá hợp đồng hiện có:** Giữ nguyên request, response, mã lỗi của 16 endpoint gốc, 14 test `tests/api.test.js` và hành vi hiện tại của tính năng danh sách chờ. | Hiến pháp Nguyên tắc I; `FR-023` của Waitlist | Đã chốt bởi Hiến pháp | Toàn bộ phạm vi F02 |
| **`RS-BR-14`** | **Thông báo lỗi tiếng Việt an toàn:** Các endpoint mới của F02 chỉ trả thông báo lỗi tiếng Việt ngắn gọn, không lộ lỗi cơ sở dữ liệu, tên bảng hay dấu vết kỹ thuật. | Hiến pháp (Ràng buộc kỹ thuật bổ sung); `HT-GAP-06`, `HT-GAP-22` (`08`) | Đã chốt bởi Hiến pháp | Middleware/handler xử lý lỗi của route F02 |

### Key Entities

- **Lịch hẹn (`appointment`)**: thực thể đã có sẵn; F02 cần bổ sung khả năng theo dõi số lần đã đổi lịch (tùy quyết định ở `RS-BR-04` và `RS-BR-09`).
- **Khung giờ khám (`slot`)**: thực thể đã có sẵn; tham chiếu khung giờ cũ (được giải phóng) và khung giờ mới (được chiếm) trong giao dịch đổi lịch.
- **Bản ghi lịch sử đổi lịch (`appointment_reschedule_history`)**: thực thể mới đại diện cho một lần đổi lịch thành công. Gồm: lịch hẹn liên quan, khung giờ cũ, khung giờ mới, thời điểm đổi, người thực hiện, (và tùy quyết định `RS-BR-10`: lý do đổi, trạng thái hoặc hình thức khám trước/sau).
- **Danh sách chờ & Đề xuất slot**: các thực thể đã có từ `001-waitlist-management`; F02 không định nghĩa lại, chỉ tương tác qua việc giải phóng khung giờ cũ hoặc chiếm khung giờ mới.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **`SC-001`**: Bệnh nhân có thể hoàn tất việc đổi lịch hẹn sang một khung giờ còn trống trong một thao tác duy nhất trên giao diện (không phải tự hủy trước rồi đặt lại sau).
- **`SC-002`**: 100% trường hợp đổi lịch thành công đều giải phóng khung giờ cũ về trạng thái còn trống, chiếm khung giờ mới và tạo đúng 1 bản ghi lịch sử đổi lịch; 100% trường hợp thất bại không làm mất khung giờ cũ, không tăng lượt đổi và không sinh bản ghi lịch sử rác.
- **`SC-003`**: 100% kiểm thử đồng thời vào cùng một khung giờ đích hoặc vượt ngưỡng lượt đổi tối đa chỉ cho phép đúng một yêu cầu hợp lệ thành công — không tạo hai lịch hẹn hoạt động cho cùng một khung giờ và không vượt giới hạn `N`.
- **`SC-004`**: 100% tiêu chí chấp nhận `RS-AC-*` đã được chốt đều có ít nhất một ca kiểm thử tự động trỏ trực tiếp về mã tiêu chí (Nguyên tắc VIII, G1), bao gồm ca kiểm thử quyền sở hữu trả về 403 (G3).
- **`SC-005`**: Toàn bộ 16 endpoint hiện có và 14 kịch bản kiểm thử gốc của MedBook (cũng như các kịch bản của danh sách chờ) vẫn hoạt động nguyên vẹn và xanh 100% (G2, G5).
- **`SC-006`**: Mọi quy tắc `[CẦN XÁC NHẬN]` trong bảng `RS-BR-*` được chủ nghiệp vụ xác nhận hoặc giữ trạng thái theo dõi rõ ràng trước khi chuyển sang bước thiết kế chi tiết và viết code (Nguyên tắc VI, VII).

## Assumptions

- Hệ thống tiếp tục sử dụng cơ chế xác thực demo hiện có (`HT-BR-01`, `HT-BR-02`), trong đó mọi kiểm tra quyền sở hữu dữ liệu thực hiện ở tầng service (Nguyên tắc III, Hiến pháp Ràng buộc bổ sung).
- Các chức năng tạo/sửa bác sĩ, quản lý hồ sơ bệnh nhân nâng cao, hay gửi thông báo ra ngoài (email/SMS) nằm **ngoài phạm vi** F02.
- Nếu quyết định ở `RS-BR-11` chọn tự động kích hoạt danh sách chờ khi đổi lịch giải phóng khung giờ cũ, tài liệu `specs/001-waitlist-management/spec.md` (`FR-006`) sẽ được cập nhật đồng bộ trước khi viết code theo Nguyên tắc VII (*Tài liệu trước, code sau*).
- Không thêm bất kỳ dependency runtime nào ngoài `express` và `pg` (Nguyên tắc II).

## Tổng hợp các điểm `[CẦN XÁC NHẬN]`

| # | Mã liên quan | Thiếu thông tin gì | Vì sao quan trọng | Ai nên trả lời |
| ---: | --- | --- | --- | --- |
| 1 | `RS-BR-04` | Giá trị giới hạn `N` lần đổi tối đa, phạm vi đếm (mỗi lịch hẹn hay theo bệnh nhân/tháng), và có tính lần staff đổi hộ không | Quyết định trực tiếp luật chặn, bộ đếm và thông điệp hiển thị số lượt còn lại trên giao diện | Chủ nghiệp vụ / Product Owner |
| 2 | `RS-BR-02` (`HT-GAP-19`) | Lịch đã xác nhận (`confirmed`) có được đổi không; nếu có thì giữ `confirmed` hay quay về `booked` | Tránh xung đột với luồng xác nhận của nhân viên (`HT-BR-10`) và thay đổi trạng thái sau đổi | Chủ nghiệp vụ / Quản lý phòng khám |
| 3 | `RS-BR-09` (`HT-GAP-09`) | Cập nhật `slot_id` tại chỗ (giữ nguyên mã lịch hẹn) hay hủy cũ tạo mới; có cho đổi `type` (`in_person`/`online`) không | Quyết định mô hình bảng lịch sử, cách liên kết bộ đếm số lần đổi và tác động lên lịch sử hiển thị | Chủ nghiệp vụ & Tech Lead |
| 4 | `RS-BR-06` (`HT-GAP-03`, `05`) | Có chặn bệnh nhân đổi sang khung giờ trùng giờ (hoặc chồng khoảng giờ) với lịch hẹn khác của chính mình không | Quyết định luật hợp lệ mới mà hệ thống gốc chưa có | Chủ nghiệp vụ / Product Owner |
| 5 | `RS-BR-07` | Phạm vi khung giờ đích: cùng bác sĩ, cùng chuyên khoa, hay bất kỳ khung giờ trống nào | Ảnh hưởng bộ lọc khung giờ trên giao diện và điều kiện kiểm tra ở API | Chủ nghiệp vụ / Product Owner |
| 6 | `RS-BR-08` (`HT-GAP-04`, `23`) | Cutoff tối thiểu trước giờ khám cũ, có chặn khung giờ đích ở quá khứ không, và múi giờ chuẩn của dữ liệu (vd. `Asia/Ho_Chi_Minh`) | Quyết định độ chính xác của mọi phép so thời gian và đồng bộ với lead time 30 phút của danh sách chờ | Chủ nghiệp vụ & Tech Lead |
| 7 | `RS-BR-11` | Khi đổi lịch giải phóng khung giờ cũ, có tự động kích hoạt đề xuất danh sách chờ (`001-waitlist-management`) không | Ảnh hưởng liên thông giữa F02 và F01 (Waitlist), và có cần cập nhật lại `001-waitlist-management/spec.md` `FR-006` | Chủ nghiệp vụ / Product Owner |
| 8 | `RS-BR-01`, `RS-BR-12` | Nhân viên (staff) có được đổi lịch hộ bệnh nhân và có được xem lịch sử đổi lịch (API + giao diện staff) không | Quyết định phạm vi endpoint, phân quyền và màn hình staff | Chủ nghiệp vụ / Product Owner |
| 9 | `RS-BR-10` | Khi đổi lịch có cho phép hoặc bắt buộc nhập **lý do đổi** không | Quyết định trường dữ liệu của API, bảng lịch sử và biểu mẫu giao diện | Chủ nghiệp vụ / Product Owner |
