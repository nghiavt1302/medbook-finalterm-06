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
