# Quy tắc bắt buộc cho AI Agent (MedBook — Nhóm 06)

1. **Hiến pháp:** Luôn đọc `.specify/memory/constitution.md` (các nguyên tắc I–IX, 3 Hard Gates và G1/G2/G3/G5/G8) trước mọi thao tác spec/plan/code/test.
2. **Spec cũ là Read-Only 100%:** TUYỆT ĐỐI không chỉnh sửa bất kỳ file nào trong các thư mục `specs/<id-cũ>-*` trước đây (VD: `specs/001-waitlist-management/`). Mọi yêu cầu/mở rộng liên tính năng chỉ viết trong spec của tính năng đang làm và tham chiếu một chiều sang spec cũ.
3. **Không tự bịa Business Rules:** Khi thiếu thông tin nghiệp vụ phải dừng lại gắn `[CẦN XÁC NHẬN]` và hỏi con người chốt.
4. **Không phá hệ thống cũ:** Không sửa 16 endpoint gốc, không sửa `tests/api.test.js` và `tests/regression/`, không thêm dependency runtime ngoài `express` và `pg`.
5. **DB test bắt buộc:** Luôn đặt `export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"` trước khi chạy bất kỳ lệnh test nào.
6. **Tự động ghi Nhật ký tương tác AI (`doc/ai-interaction-log.md`):**
   - Sau **mỗi lượt chat có ra quyết định hoặc thực hiện hành động thực tế** (tạo/sửa tài liệu, chốt BR, rà soát/review xác nhận OK hoặc phát hiện vấn đề, xử lý finding, viết/sửa code hoặc test, chạy kiểm thử), BẮT BUỘC tự động nối thêm **1 dòng mới** (mỗi dòng = 1 vấn đề/quyết định/hành động cụ thể) vào bảng `doc/ai-interaction-log.md` với mã tăng dần `LOG-001`, `LOG-002`...
   - Các lượt chat chỉ hỏi đáp giải thích chung không tạo quyết định hay thay đổi gì thì KHÔNG cần ghi.
   - Ghi rõ người thực hiện (hỏi nếu chưa rõ vai trò BA/Tester/Dev 1/Dev 2), sai sót AI bị phát hiện (nếu có), quyết định/kiểm chứng của con người và bằng chứng (file/ID/lệnh test). TUYỆT ĐỐI không ghi API key, token, mật khẩu hay dữ liệu nhạy cảm vào log.
