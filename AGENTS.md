# AGENTS.md — Quy tắc dành cho AI trong dự án Yumo

Tài liệu này tóm tắt các quy tắc bắt buộc khi sử dụng AI hỗ trợ dự án **Yumo** (chi tiết đầy đủ tại [`docs/R0-foundation/ai-rules.md`](./docs/R0-foundation/ai-rules.md)).

## 1. Trạng thái hiện tại
- Giai đoạn: **R0 — Research Foundation & Repository Scaffolding** (chưa phải phát triển sản phẩm).
- Các file trong `docs/R1-project-foundation/` đến `docs/R7-development-planning/` đang là file rỗng chờ nghiên cứu đúng giai đoạn.
- Không tự ý chuyển sang giai đoạn R1–R7 hoặc khởi tạo mã nguồn ứng dụng khi chưa được nhóm xác nhận.

## 2. Nguồn sự thật duy nhất (Single Source of Truth)
- Luôn đọc tài liệu trong `docs/` và `docs/references/` trước khi đề xuất hoặc chỉnh sửa.
- Phân biệt rõ: **Đã xác nhận (Confirmed)** · **Đề xuất (Proposed)** · **Chưa xác minh (`[unverified]`)**.
- Khi hai tài liệu mâu thuẫn, ghi nhận mâu thuẫn và đề xuất cách xử lý; **không tự ý chọn một phương án**.

## 3. Các điều cấm tuyệt đối
1. Không để hai AI nghiên cứu độc lập rồi ghép kết quả mà không đối chiếu, kiểm tra.
2. Không tự ý thay đổi tech stack hoặc mở rộng phạm vi dự án.
3. Không tạo API, database schema hoặc business rule trái với tài liệu đã duyệt.
4. Không tự nhận đã chạy test, PoC, audit hoặc benchmark khi chưa thực sự chạy.
5. Không bịa nguồn tham khảo, URL, phiên bản hoặc trích dẫn.
6. Không ghi nhận đề xuất của AI thành quyết định chính thức (`Accepted`).
7. Không ghi đè hoặc xóa lịch sử/tài liệu hiện có của thành viên khác khi chưa được xác nhận.
8. Không commit secrets, mật khẩu, API key hoặc token vào repository.

## 4. Quy trình làm việc bắt buộc
- Mọi thay đổi tài liệu quan trọng hoặc ADR phải mở nhánh riêng và qua MR để thành viên còn lại review.
- Kiểm tra `git status -sb` trước khi thao tác và giữ nguyên các thay đổi ngoài phạm vi.
- Tham chiếu quy chuẩn tài liệu tại [`docs/R0-foundation/documentation-standard.md`](./docs/R0-foundation/documentation-standard.md) và Quality Gate tại [`docs/R0-foundation/quality-gates.md`](./docs/R0-foundation/quality-gates.md).
