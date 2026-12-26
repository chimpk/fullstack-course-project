# R0.8 — Research Quality Gates (Tiêu chí kiểm soát chất lượng)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-QG-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html`, yêu cầu R0 |

---

## 1. Checklist Quality Gate cho từng tài liệu

Trước khi chuyển tài liệu từ `Draft` sang `In Review` hoặc `Approved`, cả Owner và Reviewer phải kiểm tra 10 tiêu chí:

- [ ] **Mục đích rõ ràng:** Nêu rõ tài liệu này trả lời câu hỏi gì / giải quyết vấn đề gì.
- [ ] **Có phạm vi:** Ghi rõ phần bao gồm và không bao gồm.
- [ ] **Có nguồn tham khảo:** Nguồn chính thức, URL, phiên bản, ngày truy cập (nếu là nghiên cứu).
- [ ] **Có bằng chứng:** Tách biệt Fact / Inference / Proposal; không bịa số liệu hay kết quả.
- [ ] **Kết luận phù hợp:** Kết luận bám sát bằng chứng, không vượt quá dữ liệu hiện có.
- [ ] **Có người chịu trách nhiệm (Owner):** Ghi rõ trong metadata header.
- [ ] **Có người kiểm duyệt (Reviewer):** Thành viên còn lại đã kiểm tra và xác nhận.
- [ ] **Không trùng lặp nội dung:** Không copy-paste dài dòng cùng 1 sự thật ở nhiều file (ưu tiên link chéo).
- [ ] **Không mâu thuẫn với tài liệu đã duyệt:** Nếu có mâu thuẫn mới, phải mở Issue hoặc ghi nhận rõ.
- [ ] **Truy vết được:** Liên kết tới Issue, yêu cầu (FR/NFR), ADR hoặc test case liên quan.

## 2. Gate chuyển giai đoạn R1–R7 (tham chiếu `yumo-research-3w.html`)

| Giai đoạn | Điều kiện đạt tối thiểu |
| :--- | :--- |
| R1 → R2 | Cả hai tạo được Issue/branch/MR/review; mỗi chức năng có mã và mức MoSCoW; có danh sách ngoài phạm vi và giới hạn; hai bên đồng thuận |
| R2 → R3/R4 | Biết học gì/tránh gì/khác biệt gì; có lý do chọn/loại công nghệ; đã kiểm tra giấy phép; điểm thiếu bằng chứng được đánh dấu |
| R3 → R4/R5 | 100% Must Have có đặc tả và tiêu chí nghiệm thu; không còn mâu thuẫn nghiệp vụ nghiêm trọng; đã xác định các ngoại lệ quan trọng |
| R4 → R5/R6 | Thống nhất ranh giới module, giao tiếp, lưu trữ; A dựng được UI bằng mock data mà không phải đoán cấu trúc |
| R5 → R6 | Mỗi Must Have cần giao diện đều có màn hình/luồng; thống nhất màu và component; luồng khớp Use Case & API |
| R6 → R7 | PoC-1 (Realtime) và PoC-2 (Auth) đạt (hoặc có phương án thay thế được cả hai duyệt); sơ đồ khớp API và database |
| R7 → Phase 1 | Phạm vi đã khóa; Must Have truy vết đủ API/event–UI–test; stack & kiến trúc có ADR `Accepted`; PoC bắt buộc có kết quả thật; không còn lỗi kiểm toán nghiêm trọng; setup guide & roadmap dùng được |
