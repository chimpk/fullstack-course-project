# R0.3 — Collaboration Guide (Phối hợp & Bàn giao)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-COL-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html` |

---

## 1. Nguyên tắc phối hợp nhóm 2 người

- **Bất đồng bộ mặc định (Async-first):** Mọi thảo luận kỹ thuật, câu hỏi, quyết định đều ghi lại trên Issue/MR để truy vết, không chỉ trao đổi qua tin nhắn rời rạc.
- **Một đầu mối tổng hợp:** Với công việc chung (Scope, Architecture, PoC, Audit), mỗi Issue chỉ định rõ 1 người tổng hợp bản cuối.
- **Cập nhật tiến độ ngắn gọn:** Đồng bộ định kỳ (đề xuất 2–3 lần/tuần hoặc cuối mỗi mốc giai đoạn) gồm 3 ý: *Đã xong gì · Đang vướng gì · Bước tiếp theo là gì*.

## 2. Quy trình bàn giao công việc (Handoff)

Khi A bàn giao đầu vào cho B (hoặc ngược lại) — ví dụ R3 → R4, R4 → R5, R5 → R6:

1. **Hoàn tất tài liệu nguồn:** Đạt Quality Gate (`quality-gates.md`), không để câu hỏi chặn ở trạng thái mơ hồ.
2. **Mở/gắn nhãn bàn giao:** Cập nhật Issue/MR liên quan và gắn link tài liệu đích.
3. **Checklist bàn giao tối thiểu:**
   - [ ] Mục tiêu và phạm vi đầu ra rõ ràng.
   - [ ] Các giả định và mục **chưa xác minh** đã được đánh dấu.
   - [ ] Các câu hỏi mở cần người nhận trả lời được liệt kê cụ thể.
   - [ ] Không còn mâu thuẫn đã biết chưa ghi nhận.
4. **Xác nhận tiếp nhận:** Người nhận kiểm tra nhanh và comment xác nhận đã đủ đầu vào (hoặc phản hồi ngay phần thiếu).

## 3. Điểm đồng bộ song song quan trọng (theo kế hoạch 21 ngày)

- **R2 (ngày 3–6) ↔ R3 (ngày 4–8):** R2 xác nhận tính khả thi và giới hạn nền tảng để R3 không đặc tả yêu cầu bất khả thi.
- **R4 (ngày 8–13) ↔ R5 (ngày 8–14):** Hợp đồng API/Event (R4) phải đủ rõ để A thiết kế UI và mock data (R5) mà không đoán cấu trúc.
- **R6 (ngày 12–17):** Kết quả PoC thực tế cập nhật ngược lại các ADR từ R2/R4 (`Accepted` hoặc `Rejected`).
- **R7 (ngày 18–21):** Hai bên kiểm toán chéo toàn bộ trước khi quyết định vào Phase 1.

## 4. Quy tắc làm việc với file & xung đột

- Không sửa trực tiếp file mà thành viên khác đang là Owner khi chưa báo trước qua Issue/MR.
- Chia nhánh nhỏ theo từng tài liệu/chủ đề để tránh merge conflict trên Markdown.
- Không xóa hoặc ghi đè lịch sử thay đổi của thành viên khác.
