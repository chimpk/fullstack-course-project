# R0.7 — Decision Management (Quản lý quyết định & ADR)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-ADR-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html`, yêu cầu R0 |

---

## 1. Khi nào cần lập ADR?

Lập Architecture Decision Record (ADR) cho mọi quyết định có tác động lâu dài:

- Lựa chọn hoặc thay đổi tech stack (Frontend, Backend, Database, Realtime, Cache, Storage, Auth, CI/CD).
- Lựa chọn mô hình kiến trúc (Monolith / Modular Monolith / Microservices).
- Chốt chiến lược đồng bộ, lưu trữ, bảo mật, E2EE.
- Chốt phạm vi thương hiệu/màu sắc chủ đạo (ví dụ `#FFAE0C` vs Indigo Violet).
- Thay đổi API contract hoặc database schema sau khi đã chốt.

## 2. Quy tắc đặt tên & vị trí lưu trữ

- Vị trí: `docs/decisions/`
- Quy tắc tên file: `ADR-NNN-<slug-kebab-case>.md` (ví dụ: `ADR-001-tech-stack.md`).
- Đánh số tăng dần `001`, `002`, `003`... Không tái sử dụng số đã dùng (kể cả khi `Rejected`).

## 3. Vòng đời trạng thái

| Trạng thái | Ý nghĩa |
| :--- | :--- |
| `Proposed` | Đang đề xuất, chờ nghiên cứu/PoC hoặc chờ nhóm review |
| `Accepted` | **Đã được cả hai thành viên phê duyệt** (không AI/cá nhân nào tự đặt) |
| `Rejected` | Đã bác bỏ; ghi rõ lý do để không bàn lại vô ích |
| `Superseded` | Đã bị thay thế bởi ADR mới; bắt buộc gắn link tới `ADR-NNN` mới |

## 4. Mẫu ADR chuẩn

```markdown
# ADR-NNN: <Tiêu đề ngắn gọn>

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã ADR | `ADR-NNN` |
| Trạng thái | `Proposed` |
| Ngày đề xuất | `YYYY-MM-DD` |
| Tác giả (Owner) | Thành viên A / B |
| Reviewer | Thành viên còn lại |
| Liên kết | Issue/MR/PoC liên quan |

## Context (Bối cảnh)
<Hoàn cảnh, ràng buộc môn học, nguồn lực nhóm 2 người, chi phí 0 đồng...>

## Problem (Vấn đề cần giải quyết)
<Câu hỏi kỹ thuật hoặc nghiệp vụ cụ thể cần chốt.>

## Alternatives (Các phương án xem xét)
1. **Phương án A:** ...
2. **Phương án B:** ...
3. **Phương án C (nếu có):** ...

## Evaluation Criteria (Tiêu chí đánh giá)
<Tham chiếu bảng trọng số R2 hoặc tiêu chí riêng phù hợp vấn đề.>

## Decision (Quyết định)
<Chưa chốt khi ở trạng thái Proposed. Khi Accepted, ghi rõ phương án được chọn.>

## Consequences (Hệ quả)
- **Tích cực:** ...
- **Đánh đổi / Rủi ro:** ...

## Evidence (Bằng chứng)
<Nguồn chính thức, URL, ngày truy cập, kết quả PoC thực tế (nếu có).>

## Reviewer Notes (Ý kiến kiểm duyệt)
<Xác nhận của thành viên còn lại và ngày duyệt.>
```

## 5. Ràng buộc quan trọng

- **Không đánh dấu `Accepted` nếu chưa được cả hai thành viên phê duyệt.**
- Quyết định phụ thuộc PoC phải giữ `Proposed` cho tới khi có kết quả PoC thật ở R6.
- Các đề xuất do AI đưa ra chỉ được xem là `Proposed`.
