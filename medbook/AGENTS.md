# Quy tắc an toàn cho AI Agent (MedBook)

1. Luôn đọc `.specify/memory/constitution.md` (8 nguyên tắc + 3 Hard Gates + G1/G2/G3/G5/G8) trước mọi thao tác spec/plan/code/test.
2. Không tự quyết Business Rules khi thiếu thông tin — bắt buộc gắn `[CẦN XÁC NHẬN]`.
3. Tuyệt đối không sửa 16 endpoint cũ, không sửa `tests/api.test.js` và `tests/regression/`, không thêm dependency runtime ngoài `express` và `pg`.
4. Luôn đặt `export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"` trước khi chạy test (không chạy test trên DB `medbook` mặc định).
