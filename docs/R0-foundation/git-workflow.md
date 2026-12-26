# R0.5 — Git Workflow (GitHub làm việc chính · GitLab Khoa nộp bài)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-GIT-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html`, [team-info.md](./team-info.md), `README.md` |

---

## 1. Phân vai nền tảng Git

| Nền tảng | Địa chỉ | Mục đích |
| :--- | :--- | :--- |
| **GitHub** (làm việc chính) | [chimpk/fullstack-course-project](https://github.com/chimpk/fullstack-course-project) | Cộng tác hằng ngày, quản lý Issues, Pull Request (PR), review chéo, Single Source of Truth |
| **GitLab Khoa** (nộp bài) | [Yumo / finalTerm](https://gitlab.duthu.net/yumo/finalterm) | Nộp link cho GV chấm điểm & theo dõi tần suất push (đăng nhập bằng ELIT) |

> **Quy định bắt buộc từ GV (xem chi tiết tại [team-info.md](./team-info.md)):**
> - Tạo **1 nhánh khác nhánh mặc định** trên GitLab Khoa để cả hai thành viên cùng push bài lên đó.
> - **Không push liên tục 14 ngày (2 tuần):** trừ **1 điểm**/lần (tính theo cá nhân).
> - **Không push liên tục 28 ngày (4 tuần):** **cấm thi cuối kỳ** (tính theo cá nhân).
> - Hạn nộp link GitLab: `09/01/2027` (trễ tối đa `12/01/2027`, bị trừ điểm nộp trễ). Khóa link git: `13/03/2027`.

## 2. Chiến lược nhánh (tối giản — không spam nhánh)

Chỉ giữ **3 nhánh cố định** cho cả nhóm 2 người:

| Nhánh | Mục đích | Quyền push / merge |
| :--- | :--- | :--- |
| `main` | Bản chính thức đã duyệt — **chỉ nhận bản tài liệu đã gộp chuẩn** theo [publish-to-main.md](./publish-to-main.md) và code ổn định; không merge thẳng cả nhánh `Research` | Protected: **chỉ Trần Ngọc Tấn (`@chimpk`)** (`.github/CODEOWNERS`) |
| `Research` | Nhánh nghiên cứu **cô lập khỏi `main`** (toàn bộ `R0`–`R7`, tài liệu gốc, nháp) | Cả hai thành viên cùng làm việc |
| `dev` | *(Tạo từ R6/Phase 1)* Nhánh tích hợp code & PoC chung trước khi đưa vào `main` | Cả hai thành viên cùng làm việc |

- Chỉ tạo nhánh phụ khi **thật sự sợ đụng conflict** (làm song song trên cùng 1 file) và **xóa ngay sau khi merge**.
- Không đẻ hàng loạt nhánh nhỏ theo từng commit/tài liệu lẻ.

## 3. Quy ước Commit (Conventional Commits)

```text
<type>(<scope>): <mô tả ngắn gọn>
```

- `type`: `docs`, `research`, `feat`, `fix`, `refactor`, `test`, `chore`, `style`.
- `scope` (tùy chọn): `r0`, `r1`, `r2`, `r3`, `r4`, `r5`, `r6`, `r7`, `adr`, `api`, `ui`, `poc`, `repo`.
- Ví dụ:
  - `docs(r0): finalize governance and team info for review`
  - `docs(adr): propose ADR-001 tech stack selection`
  - `feat(poc): add realtime reconnect test script`

## 4. Pull Request (PR)

- Mỗi PR tập trung 1 chủ đề nhỏ, dễ review.
- Gắn link Issue liên quan (ví dụ: `Closes #12`).
- Dùng mẫu tại [`.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md).
- **Quy tắc duyệt:** 1 thành viên tạo PR → thành viên còn lại Review & Approve → Merge (ưu tiên Squash hoặc Rebase để lịch sử gọn).
- Không tự merge PR tài liệu quan trọng hoặc ADR khi chưa có review của người còn lại.

## 5. Issue Templates, Labels & Milestones

- **Issue Templates** (tại `.github/ISSUE_TEMPLATE/`):
  - `research.md` — nhiệm vụ nghiên cứu.
  - `documentation.md` — soạn/cập nhật tài liệu.
  - `decision.md` — đề xuất quyết định/ADR.
  - `task.md` — công việc chung/kỹ thuật/PoC.
- **Labels đề xuất:**
  - Theo giai đoạn: `phase::R0`, `phase::R1` .. `phase::R7`.
  - Theo loại: `type::research`, `type::docs`, `type::decision`, `type::poc`, `type::scope-change`.
  - Theo ưu tiên: `priority::must`, `priority::should`, `priority::could`, `priority::wont`.
  - Theo trạng thái: `status::draft`, `status::in-review`, `status::blocked`, `status::approved`.
  - Theo phụ trách: `owner::tan`, `owner::tai`, `owner::both`.
- **Milestones đề xuất:** `R0 — Foundation`, `R1 — Project Foundation`, `R2 — Research`, `R3 — Requirements`, `R4 — Architecture`, `R5 — UI/UX`, `R6 — Validation & PoC`, `R7 — Development Planning`.

## 6. Review Guideline

- **Documentation Review:** Kiểm tra độ chính xác nguồn, mâu thuẫn với tài liệu khác, phạm vi, trạng thái tài liệu và Quality Gate.
- **Code/PoC Review (R6 & Phase 1):** Kiểm tra tính đúng đắn, xử lý lỗi, bảo mật cơ bản, và kết quả chạy thực tế (không chấp nhận claim "đã test" mà không có output).
- Phản hồi review phải cụ thể, xây dựng và nêu rõ là *bắt buộc sửa (blocker)* hay *gợi ý (nit)*.
