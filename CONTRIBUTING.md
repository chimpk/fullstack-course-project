# Contributing to Yumo (Hướng dẫn đóng góp)

Dự án **Yumo** được thực hiện bởi nhóm 2 thành viên (**Trần Ngọc Tấn** & **Nguyễn Văn Tài**). Các quy định chi tiết nằm trong `docs/R0-foundation/`:

- Thông tin nhóm & quy định môn học: [team-info.md](./docs/R0-foundation/team-info.md)
- Quản trị dự án & phân công: [governance.md](./docs/R0-foundation/governance.md)
- Phương pháp nghiên cứu: [research-methodology.md](./docs/R0-foundation/research-methodology.md)
- Phối hợp & bàn giao: [collaboration.md](./docs/R0-foundation/collaboration.md)
- Quy tắc sử dụng AI: [ai-rules.md](./docs/R0-foundation/ai-rules.md)
- Quy trình Git (GitHub & GitLab Khoa): [git-workflow.md](./docs/R0-foundation/git-workflow.md)
- Chuẩn tài liệu: [documentation-standard.md](./docs/R0-foundation/documentation-standard.md)
- Quy trình ADR: [decision-management.md](./docs/R0-foundation/decision-management.md)
- Quality Gates: [quality-gates.md](./docs/R0-foundation/quality-gates.md)

## Quy trình nhanh

1. Tạo Issue trên **GitHub** từ mẫu trong `.github/ISSUE_TEMPLATE/`.
2. Tạo nhánh ngắn: `research/<topic>`, `docs/<topic>`, `feat/<topic>`, hoặc `fix/<topic>`.
3. Commit theo Conventional Commits: `<type>(<scope>): <mô tả>`.
4. Tự kiểm tra theo Quality Gate trước khi mở Pull Request (mẫu tại `.github/PULL_REQUEST_TEMPLATE.md`).
5. Thành viên còn lại review và approve trước khi merge.
6. Đồng bộ và **push bài thường xuyên lên nhánh nộp bài GitLab Khoa** ([Yumo / finalTerm](https://gitlab.duthu.net/yumo/finalterm)) để tuân thủ quy định 14 ngày / 28 ngày của giảng viên.
