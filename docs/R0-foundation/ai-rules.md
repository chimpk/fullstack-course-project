# R0.4 — AI Collaboration Rules (Quy tắc sử dụng AI)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-AI-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | Yêu cầu R0, `docs/references/yumo-research-3w.html`, `AGENTS.md` |

---

## 1. Mục tiêu

Đảm bảo cả hai thành viên (và các công cụ AI hỗ trợ) làm việc trên **một nguồn sự thật duy nhất (Single Source of Truth)** trong repository, không tạo nội dung mâu thuẫn, bịa đặt hoặc lệch phạm vi.

## 2. Quy tắc bắt buộc

1. **Không để hai AI nghiên cứu độc lập rồi ghép mù:** Khi hai thành viên dùng AI khác nhau, mọi đầu ra phải được đối chiếu với cùng bộ tài liệu trong repository và review chéo qua MR trước khi hợp nhất.
2. **Cùng nguồn tài liệu chính thức:** AI chỉ được tham chiếu các tài liệu đã duyệt/chính thức trong `docs/` và `docs/references/` (không dựa vào bản nháp rời ngoài repo).
3. **Không tự ý thay đổi tech stack:** Mọi đề xuất đổi công nghệ phải đi qua R2 (Technology Evaluation) và ADR (`decision-management.md`).
4. **Không tự ý mở rộng phạm vi:** Không tự thêm module, tính năng hoặc chuyển mức MoSCoW khi chưa có `scope-change` được cả hai thành viên duyệt.
5. **Không tạo API, database schema hoặc business rule trái tài liệu đã duyệt:** Nếu phát hiện xung đột, phải báo cáo để nhóm xử lý thay vì tự sửa ngầm.
6. **Không tự nhận đã chạy test khi chưa thực sự chạy:** Mọi claim về kiểm thử, PoC, audit hoặc benchmark phải kèm lệnh/môi trường/kết quả quan sát thực tế.
7. **Không bịa nguồn tham khảo:** URL, phiên bản, tên RFC, trích dẫn phải được kiểm chứng thật; nếu chưa kiểm chứng phải gắn nhãn `[unverified]` hoặc ghi rõ "chưa xác minh".
8. **Không ghi nhận đề xuất của AI thành quyết định chính thức:** Kết quả do AI tạo luôn ở trạng thái **Draft / Proposed** cho tới khi con người kiểm tra và phê duyệt.
9. **Bắt buộc review mọi thay đổi tài liệu quan trọng:** Không commit/merge trực tiếp kết quả AI vào nhánh bảo vệ (`main`).

## 3. Trách nhiệm của thành viên khi dùng AI

- Đọc lại toàn bộ nội dung AI sinh ra trước khi mở MR.
- Kiểm tra chéo ít nhất các điểm: nguồn tham khảo, số liệu, mâu thuẫn với tài liệu khác, và việc tuân thủ phạm vi.
- Người mở MR chịu trách nhiệm về nội dung mình nộp — không đổ lỗi cho AI.

## 4. Liên kết

- Quy tắc ngắn gọn dành cho AI agent được đồng bộ tại [AGENTS.md](../../AGENTS.md) ở thư mục gốc repository.
- Nguồn sự thật duy nhất (SSOT): repository Git được nhóm chốt (xem lưu ý GitHub vs GitLab trong `git-workflow.md`).
