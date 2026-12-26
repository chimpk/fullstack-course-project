# R0.2 — Research Methodology (Phương pháp nghiên cứu)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R0-RES-01` |
| Trạng thái | `In Review` (chờ Nguyễn Văn Tài review) |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-26` |
| Owner | Trần Ngọc Tấn |
| Reviewer | Nguyễn Văn Tài |
| Nguồn tham chiếu | `docs/references/yumo-research-3w.html` |

---

## 1. Nguyên tắc cốt lõi

- **Không viết kết luận khi chưa có bằng chứng.**
- Phân biệt rõ 3 loại thông tin trong mọi tài liệu:
  1. **Fact (Sự thật đã xác minh):** có nguồn chính thức, URL, phiên bản, ngày truy cập hoặc kết quả chạy thực tế.
  2. **Inference (Suy luận):** diễn giải từ dữ kiện; phải ghi rõ là suy luận.
  3. **Proposal / Target (Đề xuất / Mục tiêu dự kiến):** chưa được kiểm chứng hoặc chưa được nhóm duyệt.
- Không bịa kết quả khảo sát, số liệu benchmark, test result hoặc nguồn tham khảo.
- Không lấy benchmark của bên thứ ba làm kết quả của Yumo.

## 2. Cấu trúc bắt buộc cho mỗi nghiên cứu

Mỗi tài liệu/chủ đề nghiên cứu trong R1–R7 phải trình bày đầy đủ 9 mục:

1. **Research Question** — Câu hỏi nghiên cứu cần trả lời.
2. **Objective** — Mục tiêu cụ thể cần đạt.
3. **Scope** — Phạm vi bao gồm và không bao gồm.
4. **Methodology** — Cách thu thập và đánh giá thông tin.
5. **Evidence** — Bằng chứng (URL, phiên bản, ngày truy cập, ảnh chụp, log, mã nguồn PoC).
6. **Findings** — Kết quả quan sát/tổng hợp từ bằng chứng.
7. **Limitations** — Giới hạn của phương pháp, nguồn dữ liệu hoặc môi trường thử nghiệm.
8. **Conclusion** — Kết luận rút ra trực tiếp từ Findings (không vượt quá bằng chứng).
9. **Recommendation** — Đề xuất hành động hoặc phương án cho nhóm xem xét.

## 3. Các loại hình nghiên cứu áp dụng trong Yumo

| Loại hình | Giai đoạn chính | Owner đề xuất | Phương pháp áp dụng |
| :--- | :--- | :--- | :--- |
| Product Research | R1, R2 | A | Xác định bài toán, đối tượng người dùng, giá trị học thuật, tiêu chí thành công |
| Competitor Analysis | R2 | A | Khảo sát Zalo, Messenger, Telegram (chỉ xem Discord/WhatsApp/Signal khi có câu hỏi cụ thể); không đoán kiến trúc app đóng |
| Technical Research | R2, R4 | B | Đọc tài liệu chính thức và tối đa 2 dự án mã nguồn mở (ví dụ Rocket.Chat, Zulip); kiểm tra giới hạn nền tảng |
| Technology Evaluation | R2 | B | So sánh tối đa 2–3 ứng viên mỗi nhóm theo bảng trọng số (mục 4 bên dưới) |
| Architecture Research | R4 | Chung (B tổng hợp) | So sánh Monolith, Modular Monolith, Microservices; vẽ ranh giới module và luồng dữ liệu |
| Requirements Engineering | R3 | A | Đặc tả FR (Must Have đầy đủ, Should/Could dạng User Story), NFR có điều kiện đo, ngoại lệ, Permission Matrix |
| Security Research | R4 | B | Phân tích mối đe dọa cơ bản (auth, session/token, RBAC hội thoại, rate limit, upload, XSS/CSRF/injection, E2EE nếu trong phạm vi) |
| Proof of Concept (PoC) | R6 | Chung | Thực nghiệm có kiểm soát (PoC-1 Realtime, PoC-2 Auth, PoC-3 Upload nếu MEDIA là Must Have); ghi môi trường, bước chạy, kết quả thật, giới hạn |
| Documentation Audit | R7 (và từng MR) | Kiểm chéo | A kiểm phần B, B kiểm phần A theo `quality-gates.md` |

## 4. Khung chấm điểm Technology Evaluation (giữ nguyên từ `yumo-research-3w.html`)

| Tiêu chí | Trọng số |
| :--- | :--- |
| Phù hợp yêu cầu dự án | 25% |
| Khả năng triển khai của nhóm | 20% |
| Độ phức tạp | 15% |
| Hiệu năng | 10% |
| Khả năng bảo trì | 10% |
| Tài liệu và hệ sinh thái | 10% |
| Chi phí | 5% |
| Khả năng triển khai (deploy) | 5% |

## 5. Quy tắc nguồn tham khảo

- Ưu tiên nguồn bậc 1: tài liệu chính thức (official docs), RFC/chuẩn kỹ thuật, mã nguồn gốc trên repo chính thức.
- Nguồn bậc 2 (bài viết kỹ thuật uy tín): dùng để tham khảo góc nhìn, không làm căn cứ duy nhất cho quyết định kiến trúc.
- Ghi rõ: **Tên nguồn · URL · Phiên bản (nếu có) · Ngày truy cập**.
- Kiểm tra giấy phép (license) trước khi sử dụng lại bất kỳ mã nguồn/thư viện nào.
