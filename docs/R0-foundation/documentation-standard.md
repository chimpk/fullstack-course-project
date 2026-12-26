# R0.6 — Documentation Standard (Chuẩn tài liệu)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-DOC-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html`, yêu cầu R0 |

---

## 1. Định dạng & Quy tắc đặt tên

- **Định dạng chính:** Markdown (`.md`), mã hóa UTF-8 (không BOM), xuống dòng LF.
- **Tên file & thư mục:** `kebab-case`, chữ thường, không dấu tiếng Việt, không khoảng trắng.
  - Đúng: `project-scope.md`, `business-rules.md`, `ADR-001-tech-stack.md` (riêng ADR dùng tiền tố `ADR-NNN-` in hoa).
  - Sai: `Phạm vi dự án.md`, `ProjectScope v2 final.md`.
- **File ngoại lệ theo chuẩn cộng đồng:** `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `LICENSE`.

## 2. Metadata Header bắt buộc

Mỗi tài liệu nghiên cứu/thiết kế bắt đầu bằng bảng metadata:

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `<PHASE>-<GROUP>-<NN>` (ví dụ: `R3-SRS-01`) |
| Trạng thái | `Draft` / `In Review` / `Approved` / `Deprecated` |
| Phiên bản | SemVer đơn giản (`0.1.0` khi nháp, `1.0.0` khi duyệt chính thức) |
| Ngày tạo | `YYYY-MM-DD` |
| Owner | Thành viên A / Thành viên B / Chung |
| Reviewer | Thành viên còn lại |
| Nguồn tham chiếu | Link tương đối trong repo hoặc URL đã kiểm chứng |

## 3. Trạng thái tài liệu (Document Status)

| Trạng thái | Ý nghĩa |
| :--- | :--- |
| `Draft` | Đang soạn thảo, chưa đủ điều kiện làm căn cứ chốt |
| `In Review` | Đã mở MR, đang chờ thành viên còn lại kiểm duyệt |
| `Approved` | Đã được kiểm duyệt và merge vào nhánh chính |
| `Deprecated` | Đã lỗi thời/bị thay thế; giữ lại để truy vết và dẫn link tới tài liệu mới |

## 4. Heading Hierarchy & Table Convention

- Mỗi file chỉ có đúng **1 thẻ H1 (`#`)** làm tiêu đề chính.
- Phân cấp tuần tự `##` → `###` → `####`, không nhảy cấp.
- Dùng bảng Markdown (`| :--- | :--- |`) cho dữ liệu có cấu trúc (ma trận, so sánh, metadata, checklist có tiêu chí). Không nhồi đoạn văn dài vào 1 ô bảng.

## 5. Sơ đồ (Mermaid, PlantUML, Draw.io)

- **Mermaid:** ưu tiên nhúng trực tiếp trong Markdown cho flowchart, sequence, state, ERD đơn giản để dễ diff trên Git.
- **PlantUML:** dùng cho sơ đồ UML kỹ thuật chi tiết khi Mermaid hạn chế; lưu file `.puml` trong `docs/R6-validation/diagrams/`.
- **Draw.io:** dùng cho sơ đồ kiến trúc/triển khai tổng quan cần bố cục tùy chỉnh; lưu nguồn `.drawio` kèm bản xuất `.svg` hoặc `.png` trong `docs/R6-validation/diagrams/`.
- Mọi sơ đồ phải khớp API contract và database schema hiện hành.

## 6. Trích dẫn (Citation) & Tham khảo (Reference)

- Trích dẫn nguồn theo mẫu thống nhất: `[Tên tài liệu/nguồn](URL) — Phiên bản: <ver> — Truy cập: YYYY-MM-DD`.
- Tổng hợp nguồn nghiên cứu R2 tại `docs/R2-research/research-references.md`.
- Nếu thông tin chưa có nguồn xác minh, gắn nhãn `[unverified]` thay vì đoán.

## 7. Cross-reference & Version History

- Dùng đường dẫn tương đối trong repo (ví dụ: `[decision-management.md](./decision-management.md)`) để không gãy link khi đổi host Git.
- Với tài liệu quan trọng (`Approved`), thêm mục **Lịch sử phiên bản** ở cuối file khi có thay đổi đáng kể (Phiên bản · Ngày · Tác giả · Tóm tắt thay đổi).
