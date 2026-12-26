# R0.1 — Project Governance (Quản trị dự án)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-GOV-01` |
| Trạng thái | `In Review` (Trần Ngọc Tấn đã chốt phía mình, chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html`, `docs/references/yumo-cau-hinh-tham-khao.html`, `README.md` |

> **Lưu ý:** Tài liệu này thiết lập **nền tảng quản trị Research (R0)** cho nhóm 2 thành viên (**Yumo**). R0 do **Trần Ngọc Tấn** thực hiện toàn bộ và đang ở trạng thái **`In Review`** chờ **Nguyễn Văn Tài** kiểm duyệt.

---

## 1. Bối cảnh và mô hình quản trị

- **Dự án:** Yumo — ứng dụng nhắn tin và giao tiếp trực tuyến.
- **Quy mô:** 2 thành viên (`A` và `B`), định hướng từ đồ án Fullstack Web Development lên đồ án tốt nghiệp ngành CNTT (chuyên ngành Phát triển phần mềm).
- **Lộ trình Research 21 ngày (giữ nguyên từ `yumo-research-3w.html`):**
  - Lịch đề xuất: `2026-12-28` đến `2027-01-17` (~122 giờ công toàn nhóm).
  - **R0 là giai đoạn chuẩn bị bổ sung**, không lấy thời gian từ R1–R7.
- **Mô hình:** Quản trị gọn nhẹ theo cặp (**Pair Governance**): mỗi đầu mục có đúng **1 Owner** (người soạn thảo/tổng hợp chính) và **1 Reviewer** (người kiểm duyệt chéo còn lại).

## 2. Phân công Owner và Reviewer (theo kế hoạch 21 ngày)

Giữ nguyên phân công trong `yumo-research-3w.html`:

- **Thành viên A — Product, Analysis & Frontend:** khảo sát sản phẩm, phân tích nghiệp vụ, đặc tả yêu cầu, User Stories, Use Case, Business Rules, UI/UX, Design System, Frontend Architecture, User Flow, Accessibility, kiểm thử giao diện và nghiệp vụ.
- **Thành viên B — System, Backend & Infrastructure:** nghiên cứu công nghệ, Backend Architecture, Database, API, WebSocket, Realtime, Authentication, Security, File Storage, Deployment, Performance, kiểm thử kỹ thuật.

| Hạng mục | Owner (Chính) | Reviewer |
| :--- | :--- | :--- |
| Project Vision | A | B |
| Project Scope | Chung (1 người tổng hợp mỗi Issue) | Chung |
| Competitor Analysis | A | B |
| Requirements, Business Rules | A | B |
| Technology Research | B | A |
| System Architecture | Chung | Chung |
| Frontend Design, UI/UX | A | B |
| Backend Design, Database, API | B | A |
| Realtime, Security | B | A |
| UML nghiệp vụ | A | B |
| UML kỹ thuật | B | A |
| Testing Strategy, PoC | Chung | Chung |
| Documentation Audit | Kiểm chéo (A kiểm B, B kiểm A) | Kiểm chéo |

> **Trạng thái xác nhận:** Đã chốt phân công (xem [team-info.md](./team-info.md)): **Trần Ngọc Tấn** (`52400158`) phụ trách **Product, Analysis & Frontend** (A); **Nguyễn Văn Tài** (`52400157`) phụ trách **System, Backend & Infrastructure** (B). Giảng viên hướng dẫn: **Th.S Vũ Đình Hồng**.

## 3. Đồng bộ kế hoạch 21 ngày (R1–R7)

| ID | Giai đoạn | Ngày | Phụ trách | Giờ A / B |
| :--- | :--- | :--- | :--- | :--- |
| R1 | Khởi tạo và phạm vi | 1–2 | Cả hai | 5 / 5 |
| R2 | Khảo sát và công nghệ | 3–6 | A, B | 8 / 10 |
| R3 | Phân tích yêu cầu | 4–8 | A | 13 / 5 |
| R4 | Kiến trúc, DB, API, Realtime, Bảo mật | 8–13 | B | 9 / 21 |
| R5 | UI/UX và thương hiệu | 8–14 | A | 15 / 3 |
| R6 | PoC và UML | 12–17 | Cả hai | 7 / 11 |
| R7 | Kế hoạch, kiểm thử, nghiệm thu | 18–21 | Cả hai | 5 / 5 |

*Tổng dự kiến: 62 giờ (A) + 60 giờ (B) = 122 giờ (giữ nguyên từ nguồn `yumo-research-3w.html`).*

## 4. Quy trình ra quyết định

1. **Quyết định nhỏ (không đổi phạm vi, stack, API contract, schema):** Owner đề xuất trong Issue/MR; Reviewer duyệt là chốt.
2. **Quyết định lớn (chọn công nghệ, đổi kiến trúc, đổi phạm vi Must Have, đổi API/DB contract, đổi thương hiệu):** Bắt buộc lập **ADR** theo `decision-management.md` và cần **cả hai thành viên đồng thuận**.
3. **Quyết định phụ thuộc PoC:** Giữ trạng thái `Proposed` cho tới khi có kết quả PoC thực tế từ R6.

## 5. Cơ chế xử lý bất đồng

1. Dừng tranh luận cảm tính; mỗi bên viết ngắn gọn: phương án, bằng chứng/nguồn, ưu–nhược điểm, tác động tới thời gian 21 ngày và yêu cầu môn học.
2. Kiểm tra lại tiêu chí ưu tiên: **yêu cầu môn học → phạm vi đã khóa → chi phí 0 đồng/khả thi → độ đơn giản cho 2 người**.
3. Nếu vẫn bất đồng sau 1 buổi trao đổi: làm **time-boxed spike/PoC** (nếu là vấn đề kỹ thuật) hoặc tạm chốt phương án **ít rủi ro hơn / dễ đổi lại hơn** và ghi nhận rủi ro vào `risk-register.md` (R7).
4. Mọi quyết định cuối cùng đều phải được ghi vào ADR hoặc Issue để truy vết.

## 6. Quy trình phê duyệt tài liệu

`Draft` → Owner tự rà soát theo Quality Gate (`quality-gates.md`) → Mở MR → Reviewer kiểm duyệt (đối chiếu nguồn, mâu thuẫn, phạm vi) → Sửa comment (nếu có) → Reviewer Approve & Merge vào nhánh chính → Chuyển trạng thái sang `Approved`.

## 7. Quy trình thay đổi phạm vi (Scope Change)

1. Mở Issue nhãn `scope-change` nêu: lý do, hạng mục thêm/bớt/đổi mức MoSCoW, tác động tới giờ công/timeline và các tài liệu bị ảnh hưởng.
2. Đối chiếu với quy tắc cắt giảm khi trễ tiến độ (từ `yumo-research-3w.html`):
   - **Có thể cắt lần lượt:** prototype màn phụ → khảo sát mã nguồn mở → sơ đồ phụ → đặc tả Should/Could.
   - **Không cắt:** phạm vi, đặc tả Must Have, API contract, bảo mật, PoC-1 và PoC-2.
3. Chỉ áp dụng thay đổi sau khi cả hai thành viên xác nhận và cập nhật lại `project-scope.md` (R1) / ADR liên quan.

## 8. Quy trình kiểm toán chéo (Cross-Audit)

- **Chiều kiểm toán:** A kiểm phần B phụ trách; B kiểm phần A phụ trách.
- **Tần suất:** Kiểm nhanh khi review từng MR; kiểm toán toàn diện tại **R7** (kết quả ghi vào `docs/R7-development-planning/audit.md`).
- **Nội dung kiểm tra:** tính đầy đủ theo Quality Gate, liên kết/truy vết, phát hiện mâu thuẫn giữa các tài liệu, kiểm tra xem có kết luận nào thiếu bằng chứng hoặc bịa nguồn không.

## 9. Các điểm đã chốt phía Trần Ngọc Tấn (chờ Nguyễn Văn Tài review)

| STT | Chủ đề | Đề xuất / Phương án chốt (phía Tấn) | Ghi chú đối chiếu nguồn |
| :--- | :--- | :--- | :--- |
| 1 | Nền tảng Git | **GitHub** (`chimpk/fullstack-course-project`) làm việc chính; **GitLab Khoa** (`https://gitlab.duthu.net/`) để nộp bài & theo dõi push định kỳ | Đã chuyển template sang `.github/`; xem quy định nộp bài trong [team-info.md](./team-info.md) |
| 2 | Màu thương hiệu | **Gold `#FFAE0C` / Dark `#111111` / White `#FFFFFF` / Cream `#FFF6E3`** | Khớp `yumo-research-3w.html` và bộ logo `assets/branding/`; khác tông Indigo Violet minh họa trong `yumo-cau-hinh-tham-khao.html` |
| 3 | Tech stack | Chưa chốt — coi `yumo-cau-hinh-tham-khao.html` là **input đề xuất cho R2**, đánh giá theo trọng số và PoC trước khi chốt | Đồng nhất với `yumo-research-3w.html` |
| 4 | Cấu trúc `docs/` | Giữ cấu trúc **`docs/R0-foundation/` → `docs/R7-development-planning/`** (file rỗng R1–R7 chờ nghiên cứu) | Khác dạng phẳng trong `yumo-research-3w.html` |
| 5 | Giấy phép (`LICENSE`) | **Không tạo `LICENSE`** (không cần cho đồ án môn học hiện tại) | Ghi nhận rõ trong `README.md` / `CONTRIBUTING.md` |
