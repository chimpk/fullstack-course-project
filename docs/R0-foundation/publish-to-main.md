# R0.9 — Quy trình cô lập nhánh `Research` & Xuất bản lên `main`

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-PUB-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.1.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | [git-workflow.md](./git-workflow.md), `docs/references/yumo-research-3w.html` (mục IV) |

---

## 1. Nguyên tắc cô lập nhánh

- **Nhánh `Research` là nhánh nghiên cứu độc lập (cô lập khỏi `main`):**
  - Chứa toàn bộ cây `docs/R0-foundation/` → `docs/R7-development-planning/`, tài liệu tham chiếu gốc (`docs/references/`), file nháp, ghi chú trung gian, và quy trình nội bộ.
  - **Không merge trực tiếp toàn bộ nhánh `Research` vào `main`.**
  - Lịch sử commit thử nghiệm/nháp/R0–R7 ở lại `Research`.
- **Nhánh `main` chỉ nhận bản xuất bản chuẩn, gọn, đã được cả hai duyệt (`Approved`):**
  - Không có file rỗng.
  - Không có file nháp trung gian hoặc tài liệu quy trình nghiên cứu nội bộ dư thừa.
  - Đủ cấu trúc gọn đẹp để giảng viên chấm điểm và nhóm bắt đầu code Phase 1.

---

## 2. Cấu trúc chuẩn đưa lên `main` (sau khi hoàn thành R1–R7)

Đồng bộ theo mục IV của `docs/references/yumo-research-3w.html`:

```text
Yumo/
├── README.md                    # Tổng quan dự án, thành viên, GVHD, hướng dẫn chạy
├── AGENTS.md                    # Quy tắc ngắn gọn cho AI khi code Phase 1
├── CONTRIBUTING.md              # Hướng dẫn đóng góp & review rút gọn
├── CHANGELOG.md                 # Lịch sử phiên bản chính thức
├── .gitignore
├── .editorconfig
├── .github/                     # Mẫu Issue & Pull Request
├── assets/branding/             # Logo Yumo (chỉ giữ bản SVG/PNG chính nếu muốn gọn)
├── docs/
│   ├── overview.md              # Gộp R1 + thông tin nhóm
│   ├── plan.md                  # Gộp R1 roadmap + R7 sprint/roadmap Phase 1
│   ├── research.md              # Gộp R2 (đã lọc bỏ phần dư thừa)
│   ├── requirements.md          # Gộp R3
│   ├── architecture.md          # Gộp R4 kiến trúc + sync + storage + deployment
│   ├── database.md              # Từ R4 database
│   ├── api/
│   │   ├── openapi.yaml         # Từ R4
│   │   └── events.md            # Từ R4
│   ├── security.md              # Từ R4
│   ├── ui-ux.md                 # Gộp R5
│   ├── testing.md               # Gộp R7 testing + test cases + traceability
│   ├── decisions/               # Chỉ giữ ADR trạng thái Accepted / Superseded quan trọng
│   ├── diagrams/                # Sơ đồ cuối khớp API & DB (từ R6)
│   └── audit.md                 # Tóm tắt kết quả kiểm toán R7 & rủi ro chính
└── prototypes/                  # (Tùy chọn) Chỉ giữ PoC cốt lõi cần tham chiếu, hoặc bỏ nếu chỉ để trên Research
```

---

## 3. Bảng gộp & lọc bỏ file từ `Research` → `main`

| Nguồn trên nhánh `Research` | Đích trên nhánh `main` | Hành động |
| :--- | :--- | :--- |
| `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `AGENTS.md`, `.gitignore`, `.editorconfig`, `.github/` | Giữ nguyên ở root | **Chép & rút gọn** nội dung chỉ nói về R0/nháp |
| `assets/branding/` | `assets/branding/` | **Giữ lại** (có thể lọc bỏ bản `clear-*` nếu không dùng) |
| `docs/R0-foundation/team-info.md` + `docs/R1-project-foundation/{project-vision,project-scope,feature-catalog,glossary}.md` | `docs/overview.md` | **Gộp** thành 1 tài liệu tổng quan dự án |
| `docs/R1-project-foundation/project-roadmap.md` + `docs/R7-development-planning/{development-roadmap,sprint-plan}.md` | `docs/plan.md` | **Gộp** thành 1 kế hoạch tổng thể |
| `docs/R2-research/{competitor-analysis,open-source-analysis,technology-evaluation,feasibility-study,license-audit,research-references}.md` | `docs/research.md` | **Gộp** (bỏ phần khảo sát trùng lặp, giữ kết luận có bằng chứng & nguồn) |
| `docs/R3-requirements/{requirements,srs,user-stories,use-cases,business-rules,non-functional-requirements,permission-matrix}.md` | `docs/requirements.md` | **Gộp** (1 nguồn SRS/nghiệp vụ duy nhất) |
| `docs/R4-architecture/{architecture,sync-strategy,storage-strategy,deployment}.md` | `docs/architecture.md` | **Gộp** |
| `docs/R4-architecture/database.md` | `docs/database.md` | **Chép thẳng** |
| `docs/R4-architecture/api/{openapi.yaml,events.md}` | `docs/api/{openapi.yaml,events.md}` | **Chép thẳng** |
| `docs/R4-architecture/security.md` | `docs/security.md` | **Chép thẳng** |
| `docs/R5-ui-ux/{brand-guidelines,design-system,screen-inventory,user-flows,accessibility,figma-reference}.md` | `docs/ui-ux.md` | **Gộp** |
| `docs/R6-validation/diagrams/*` | `docs/diagrams/*` | **Chỉ giữ sơ đồ cuối** khớp code/API/DB |
| `docs/R6-validation/{poc-plan,poc-results,technical-validation}.md` | Tóm tắt vào `docs/architecture.md` hoặc `docs/testing.md` | **Lược bỏ file plan trung gian**, chỉ giữ kết quả thật & giới hạn |
| `docs/R7-development-planning/{testing,test-cases,traceability-matrix}.md` | `docs/testing.md` | **Gộp** |
| `docs/R7-development-planning/{audit,risk-register}.md` | `docs/audit.md` | **Gộp** |
| `docs/decisions/ADR-*.md` | `docs/decisions/` | **Chỉ giữ ADR `Accepted`** (và `Superseded` có giá trị truy vết); bỏ nháp `Proposed` chưa chốt |
| `docs/R0-foundation/{governance,research-methodology,collaboration,ai-rules,git-workflow,documentation-standard,decision-management,quality-gates,publish-to-main}.md` | *(Không đưa lên `main`)* | **Bỏ lại trên `Research`** (quy trình nội bộ giai đoạn nghiên cứu; phần cần cho code đã tóm tắt trong `CONTRIBUTING.md` & `AGENTS.md`) |
| `docs/references/*.html`, file rỗng chưa dùng, `docs/README.md` kiểu R0–R7 | *(Không đưa lên `main`)* | **Bỏ lại trên `Research`** |
| `rubric/`, `Bang danh gia DA Full-Stack.xlsx` | *(Theo quy định nộp bài)* | **Không đưa lên `main` nếu chỉ là tài liệu đề bài nội bộ** (kiểm tra trước khi xuất bản) |

---

## 4. Checklist trước khi xuất bản lên `main`

- [ ] Toàn bộ nội dung R1–R7 đạt Quality Gate (`quality-gates.md`) và được **cả Trần Ngọc Tấn và Nguyễn Văn Tài** duyệt.
- [ ] Không còn file rỗng (0 byte) trong `docs/` trên `main`.
- [ ] Không còn trạng thái `Draft` hoặc `TBD` ở các mục Must Have trên `main`.
- [ ] Tất cả đường dẫn tương đối (`./...`, `../...`) sau khi gộp đều hoạt động, **0** link hỏng.
- [ ] Đã kiểm tra không có secrets, mật khẩu, API key, file `.tmp`/`.bak`.
- [ ] Nhánh `Research` vẫn được giữ nguyên (hoặc gắn tag lưu trữ `archive/research-complete`) để truy vết lại nguồn gốc khi cần.

## 5. Cách xuất bản sạch (không trộn lịch sử nháp của `Research` vào `main`)

1. Checkout từ `main` và tạo nhánh xuất bản mới: `git checkout main && git checkout -b docs/publish-research-v1`.
2. Gộp và chép đúng các file theo bảng mục 3 từ nhánh `Research` (ví dụ: `git checkout Research -- <đường-dẫn>` cho file chép thẳng, tự gộp nội dung cho các file tổng hợp).
3. Kiểm tra lại toàn bộ link tương đối, cấu trúc thư mục và checklist mục 4.
4. Commit theo Conventional Commits: `docs: publish consolidated Yumo research documentation (R1–R7)`.
5. Mở **Pull Request** trên GitHub vào `main` → thành viên còn lại review & approve → Merge.
6. Khi cần đồng bộ lên nhánh nộp bài **GitLab Khoa** (`gitlab.duthu.net`), push bản sạch này lên nhánh nộp bài theo quy định GV.

> **Lưu ý về trạng thái "nhánh mồ côi" (orphan branch):** Hiện tại nhánh `Research` được tách từ `main` (`0c5ab5f`). Nếu muốn `Research` hoàn toàn không chung gốc lịch sử với `main` trên Git, nhóm phải thống nhất trước rồi mới dùng `git checkout --orphan` và đẩy nhánh mới (tránh force-push làm mất lịch sử của thành viên còn lại).
