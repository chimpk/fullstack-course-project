# Yumo

**Ứng dụng nhắn tin và giao tiếp trực tuyến**
Đồ án môn học **Fullstack Web Development** · Học kỳ 2, năm học **2026–2027** · **Nhóm 1** (lớp học phần)
Khoa Công nghệ Thông tin · Đại học Tôn Đức Thắng (Ton Duc Thang University)

![Phase](<https://img.shields.io/badge/Phase-R0%20%26%20R1%20Reviewed-22C55E?style=flat-square>)
![Version](https://img.shields.io/badge/Version-0.0.0-111111?style=flat-square)
![Course](<https://img.shields.io/badge/TDTU-Fullstack%202026--2027-64748B?style=flat-square>)

---

## Tổng quan

**Yumo** là dự án nhóm 2 thành viên định hướng từ đồ án cuối kỳ môn **Fullstack Web Development** phát triển lên đồ án tốt nghiệp ngành CNTT (chuyên ngành Phát triển phần mềm).

Hiện dự án đã hoàn tất rà soát **R0 — Foundation & Scaffolding** và **R1 — Khởi tạo & phạm vi** (trạng thái **`Reviewed`**, chuẩn bị bước sang **R2 — Khảo sát & công nghệ**; chưa khởi tạo mã nguồn ứng dụng).

| Thông tin                             | Chi tiết                                                                                                                                                              |
| :------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tên dự án / Tên nhóm              | **Yumo**                                                                                                                                                         |
| Học kỳ / Năm học                   | Học kỳ 2, 2026–2027                                                                                                                                                 |
| Lớp / Nhóm học phần                | Nhóm 1                                                                                                                                                                |
| Giảng viên hướng dẫn              | **ThS.NCS. Vũ Đình Hồng** ([vudinhhong@tdtu.edu.vn](mailto:vudinhhong@tdtu.edu.vn))                                                                           |
| Repo làm việc chính (GitHub)        | [chimpk/fullstack-course-project](https://github.com/chimpk/fullstack-course-project)                                                                                   |
| Repo nộp bài (GitLab Khoa)           | [Yumo / finalTerm](https://gitlab.duthu.net/yumo/finalterm)                                                                                                             |
| Kế hoạch Research (Google Docs)      | [Kế hoạch chi tiết Research (R0–R7)](https://docs.google.com/document/d/1CN3oSmv81fQiVefmO-XnCmqzL_avoqF_rTL371uqSE0/edit)                                          |
| Phân chia công việc (Google Sheets) | [YUMO — Phân chia công việc](https://docs.google.com/spreadsheets/d/1jxLwg7GKGZctQDDaGos_dlo0bZ0q5_XhO1Mo3jqvP5M/edit)                                              |
| Figma Design                           | [Yumo Figma Workspace](https://www.figma.com/design/caWoQCx9eSncuEVKImJUIN/Untitled?node-id=0-1&t=svyDGjzDr9DPkG7J-1) *(có mật khẩu — liên hệ nhóm qua Email)* |
| Kênh liên lạc chính                | Email                                                                                                                                                                  |

Chi tiết thành viên, cơ cấu điểm và các mốc thời gian nộp bài xem tại [`docs/R0-foundation/team-info.md`](./docs/R0-foundation/team-info.md).

## Thành viên nhóm

| Họ và tên      | MSSV         | Email                            | Vai trò (theo R0)               |
| :---------------- | :----------- | :------------------------------- | :------------------------------- |
| Trần Ngọc Tấn  | `52400158` | `52400158@student.tdtu.edu.vn` | Product, Analysis & Frontend     |
| Nguyễn Văn Tài | `52400157` | `52400157@student.tdtu.edu.vn` | System, Backend & Infrastructure |

## Cấu trúc Repository

```text
.
├── .github/                  # Mẫu Issue & Pull Request (GitHub)
├── assets/branding/          # Bộ logo Yumo (25 SVG + 25 PNG)
├── docs/
│   ├── R0-foundation/        # Quản trị Research, quy trình Git, AI rules, chuẩn tài liệu, team info
│   ├── R1-project-foundation/# Tầm nhìn, phạm vi, lộ trình, danh mục 125 chức năng, glossary
│   ├── R2-research/          # File rỗng chờ nghiên cứu R2
│   ├── R3-requirements/      # File rỗng chờ nghiên cứu R3
│   ├── R4-architecture/      # File rỗng chờ nghiên cứu R4
│   ├── R5-ui-ux/             # File rỗng chờ nghiên cứu R5
│   ├── R6-validation/        # File rỗng chờ PoC & UML (R6)
│   ├── R7-development-planning/ # File rỗng chờ kế hoạch & audit (R7)
│   ├── decisions/            # Architecture Decision Records (ADR)
│   └── references/           # Bản lưu tài liệu định hướng gốc
├── prototypes/               # Nơi chứa PoC (R6)
├── rubric/                   # Đề bài môn học
├── AGENTS.md                 # Quy tắc ngắn gọn cho AI hỗ trợ
├── CONTRIBUTING.md           # Hướng dẫn đóng góp & review
└── CHANGELOG.md              # Lịch sử thay đổi
```

## Lộ trình Research (R0–R7)

- [X] **R0 — Foundation & Scaffolding** *(Reviewed)*
- [X] **R1 — Khởi tạo & phạm vi** *(Reviewed — ngày 1–2)*
- [ ] **R2 — Khảo sát & công nghệ** (ngày 3–6)
- [ ] **R3 — Phân tích yêu cầu** (ngày 4–8)
- [ ] **R4 — Kiến trúc, DB, API, Realtime, Bảo mật** (ngày 8–13)
- [ ] **R5 — UI/UX & thương hiệu** (ngày 8–14)
- [ ] **R6 — PoC & UML** (ngày 12–17)
- [ ] **R7 — Kế hoạch phát triển, kiểm thử, nghiệm thu** (ngày 18–21)

## Tài liệu chính

- Mục lục tài liệu: [`docs/README.md`](./docs/README.md)
- Thông tin nhóm & quy định môn học: [`docs/R0-foundation/team-info.md`](./docs/R0-foundation/team-info.md)
- Quy trình Git (GitHub + GitLab Khoa): [`docs/R0-foundation/git-workflow.md`](./docs/R0-foundation/git-workflow.md)
- Hướng dẫn đóng góp: [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- Quy tắc sử dụng AI: [`AGENTS.md`](./AGENTS.md)
