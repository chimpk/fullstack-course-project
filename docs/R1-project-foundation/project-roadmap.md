# Yumo — Project Roadmap (Lộ trình phát triển)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R1-ROAD-01` |
| Trạng thái | `Reviewed` *(đã review & chốt — Trần Ngọc Tấn chỉnh sửa dựa trên bản gốc của Nguyễn Văn Tài)* |
| Phiên bản | `1.2.0` |
| Ngày tạo | `2026-12-27` |
| Owner | Chung *(Trần Ngọc Tấn & Nguyễn Văn Tài)* |
| Reviewer | Chung *(kiểm chéo theo [governance.md](../R0-foundation/governance.md))* |
| Nguồn tham chiếu | [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx), [team-info.md](../R0-foundation/team-info.md), [governance.md](../R0-foundation/governance.md), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [feature-catalog.md](./feature-catalog.md), [project-scope.md](./project-scope.md) |

---

## 1. Mục đích

Tài liệu này quản lý **trình tự phát triển sản phẩm**, **điều kiện chuyển tiếp (Quality Gate)**, **chỉ tiêu cần định lượng**, **điểm cần PoC**, **phương án giảm phạm vi** và **mốc thời gian hành chính**. Không thay thế Sprint Plan chi tiết của giai đoạn R7.

---

## 2. Phân biệt và ánh xạ 3 hệ thống phân loại

Yumo dùng đồng thời 3 trục phân loại để tránh nhầm lẫn giữa yêu cầu môn học và tầm nhìn sản phẩm:

- **Trục A — Cấp độ chức năng môn học (`Do an cuoi ky Full-Stack.docx`):** `Level 1` · `Level 2` · `Level 3` · `Level 4`.
- **Trục B — Tầng phạm vi sản phẩm (`yumo-cau-hinh-tham-khao.html`):** `Core` · `Extended` · `Advanced` · `Experimental`.
- **Trục C — Mốc phát triển sản phẩm (`yumo-research-3w.html`):** `M1` (MVP môn học) · `M2` (Bản Fullstack hoàn thiện) · `M3` (Bản mở rộng tốt nghiệp) · `M4` (Hướng nghiên cứu tương lai).

| Mốc phát triển (Trục C) | Cấp độ môn học (Trục A) | Tầng sản phẩm (Trục B) | Mức ưu tiên v1.0 |
| :--- | :--- | :--- | :--- |
| **M1 — MVP môn học** | Level 1 + Level 2 | `Core` (phần nền) | `Must` *(lõi)* |
| **M2 — Bản Fullstack hoàn thiện** | Level 3 + Level 4 *(+ tối ưu Rubric)* | `Core` (đầy đủ) | `Must` / `Should` |
| **M3 — Bản mở rộng tốt nghiệp** | Vượt khung đề bài môn học | `Extended` + `Advanced` | `Should` / `Could` |
| **M4 — Hướng nghiên cứu tương lai** | Ngoài khung đề bài môn học | `Experimental` | `Could` / `Won't` |

---

## 3. Chi tiết từng mốc phát triển

### 3.1. M1 — MVP môn học (Core Level 1–2)
| Hạng mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Dựng luồng giao tiếp real-time đầy đủ từ xác thực, kết bạn, chat 1-1/nhóm đến gửi ảnh/file và hiện diện. |
| **Giá trị đạt được** | Đạt tối thiểu **30% tiêu chí Chức năng** và nền tảng để mở rộng WebRTC/Scaling. |
| **Chức năng chính** | `AUTH-01..04`, `USER-01..02`, `CONTACT-01..04`, `CONV-01..05`, `MSG-01..06`, `MSG-09`, `GROUP-01..05`, `MEDIA-01..03`, `MEDIA-07`, `RTC-01..05`, `PRIV-01`, `PRIV-03`, `PRIV-05`, `INFRA-01`. |
| **Module liên quan** | `AUTH`, `USER`, `CONTACT`, `CONV`, `MSG`, `GROUP`, `MEDIA`, `RTC`, `PRIVACY`, `INFRA`. |
| **Phụ thuộc** | Hoàn tất thiết kế schema/API (R4), giao diện cơ bản (R5) và PoC Auth/Realtime (R6). |
| **Điều kiện bắt đầu** | R7 khóa phạm vi; khung repo và môi trường dev chạy được. |
| **Điều kiện hoàn thành** | Đăng ký/đăng nhập JWT hoạt động; kết bạn & chat 1-1/nhóm không reload; tải lại lịch sử được; gửi & preview ảnh/file; Presence & Typing chính xác; Backend chặn request thiếu quyền. |
| **Minh chứng dự kiến** | Test luồng end-to-end 2 tài khoản, ảnh giao diện, log API/DB, kiểm tra quyền nhóm (chỉ trưởng nhóm giải tán). |
| **Rủi ro chính** | Thiết kế mô hình dữ liệu tin nhắn sai gây khó đồng bộ ở M2–M3; lưu file chưa kiểm soát dung lượng/bảo mật. |
| **Có thể trì hoãn** | `NOTI-01..02` nâng cao, `USER-03..04`, `CONTACT-05..06` (dời sang M2). |

### 3.2. M2 — Bản Fullstack hoàn thiện (Core Level 3–4 + Rubric)
| Hạng mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Hoàn thiện WebRTC 1-1, kiến trúc mở rộng ngang với Redis/Nginx/Docker Compose và toàn bộ deliverables nộp môn học. |
| **Giá trị đạt được** | Phủ đủ **20 tiêu chí bảng đánh giá** và sẵn sàng demo nghiệm thu. |
| **Chức năng chính** | `CALL-01..02`, `CALL-04..07`, `NOTI-04`, `RTC-06..07`, `MSG-12` (Markdown), `INFRA-02..04`, `INFRA-06`; *(tùy tiến độ: `INFRA-05` Queue optional, `INFRA-07` CI/backup, `SEARCH-02..05`, `CALL-03`, `SETTINGS-01/03/04`)*. |
| **Module liên quan** | `CALL`, `RTC`, `MSG`, `INFRA`, `NOTI`, `SEARCH`, `SETTINGS`, `PRIVACY`. |
| **Phụ thuộc** | M1 ổn định; PoC-1 (WebSocket + Redis Adapter) và PoC-2 (Auth) đạt. |
| **Điều kiện bắt đầu** | Đạt **Gate 2 → 3** (mục 6). |
| **Điều kiện hoàn thành** | Gọi video 1-1 hoạt động (mic/cam/kết thúc/ringing); `docker-compose up` chạy trơn tru 1 lệnh; **log chứng minh ≥2 Backend container xử lý tin nhắn**; Redis cache hoạt động; đủ Báo cáo, Video, `readme.txt`, `Nhom_X.xlsx`. |
| **Minh chứng dự kiến** | Ảnh chụp log ≥2 container, kết quả test tải cơ bản kèm cấu hình máy, video demo HD, kiểm tra chạy lại trên máy sạch. |
| **Rủi ro chính** | WebRTC lỗi qua NAT/firewall; Nginx chưa cấu hình WebSocket upgrade đúng; container nặng hoặc thiếu biến môi trường mẫu. |
| **Có thể trì hoãn** | `INFRA-05` (Message Queue optional), `MEDIA-08` (nén/chuyển mã nền), `ADMIN-04`, `AUTH-07` (Google Login). |

### 3.3. M3 — Bản mở rộng tốt nghiệp (`Extended` + `Advanced`)
| Hạng mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Tạo khác biệt kỹ thuật sâu cho đồ án tốt nghiệp: trải nghiệm *Local-first*, đồng bộ đa thiết bị, *Drive Backup*, *Device Drop* và tính năng nâng cao được duyệt. |
| **Giá trị đạt được** | Hoàn thiện định hướng sản phẩm và giá trị nghiên cứu phân tán/bảo mật của Yumo. |
| **Chức năng chính** | `INFRA-08` (*Local-first DB*), `MSG-07..08`, `DEVICE-01..09`, `MEDIA-05..06`, `MEDIA-10` (*Device Drop*), `PRIV-07` (*E2EE*), `CALL-08..09` (gọi nhóm), `MEDIA-04` (video), `SETTINGS-02/05`, `NOTI-05..06`, `ADMIN-01..03`. |
| **Module liên quan** | `INFRA`, `DEVICE`, `MEDIA`, `MSG`, `PRIVACY`, `CALL`, `SETTINGS`, `NOTI`, `ADMIN`. |
| **Phụ thuộc** | M2 hoàn thành và ổn định; ADR riêng cho *Local-first*, *E2EE* và kiến trúc gọi nhóm. |
| **Điều kiện bắt đầu** | Đã nộp đồ án môn học hoặc được nhóm mở phạm vi chính thức. |
| **Điều kiện hoàn thành** | PoC thực tế đạt cho *Local-first*, *Drive Backup*, *Device Drop*, và (nếu chọn) SFU gọi nhóm. |
| **Minh chứng dự kiến** | Kịch bản offline/reconnect, đồng bộ đa thiết bị, sao lưu/khôi phục Drive, truyền tệp P2P, đo tải gọi nhóm thực tế. |
| **Rủi ro chính** | Giới hạn dung lượng/xóa kho OPFS của trình duyệt; độ phức tạp E2EE & tìm kiếm cục bộ; chi phí vận hành TURN/SFU. |
| **Có thể trì hoãn** | `CALL-09` (video nhóm quy mô lớn), `PRIV-07` (E2EE toàn diện), bản Desktop Tauri. |

### 3.4. M4 — Hướng nghiên cứu tương lai (`Experimental`)
| Hạng mục | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Khảo sát mở rộng dài hạn không ảnh hưởng tiến độ chính. |
| **Giá trị đạt được** | Đánh giá khả thi các tính năng thông minh và mở rộng hệ sinh thái. |
| **Chức năng chính** | `AI-01` (AI Local), `AI-02` (Plugin), `AI-03` (Automation), `AI-04` (Mini Apps), cùng các mục `Won't` như `GROUP-08` (Community), `CALL-10` (ghi hình/chia sẻ màn hình). |
| **Module liên quan** | `AI`, `GROUP`, `CALL`, `SETTINGS`, `ADMIN`. |
| **Phụ thuộc** | M3 ổn định và có câu hỏi nghiên cứu rõ ràng, đánh giá quyền riêng tư/giấy phép. |
| **Điều kiện bắt đầu** | Nhóm thống nhất đề tài con qua Issue/ADR. |
| **Điều kiện hoàn thành** | Báo cáo khả thi hoặc prototype thử nghiệm độc lập. |
| **Minh chứng dự kiến** | Tài liệu đánh giá tính khả thi, giới hạn và bảo mật. |
| **Rủi ro chính** | Phân tán nguồn lực, rủi ro quyền riêng tư khi gửi nội dung hội thoại cho mô hình AI. |
| **Có thể trì hoãn** | Toàn bộ M4 có thể trì hoãn không ảnh hưởng kết quả môn học. |

---

## 4. Nguyên tắc xuyên suốt 4 cấp độ

1. **Thiết kế khóa định danh ngay từ M1:** mỗi tin nhắn có `Message ID` duy nhất để hỗ trợ retry, chống trùng và đồng bộ về sau.
2. **Phân tách vai trò dữ liệu rõ ràng:** xác định ranh giới giữa MongoDB (CSDL chính / Message Logs), Redis (cache & Pub/Sub), và (khi mở rộng) Local DB.
3. **Không coi Redis Pub/Sub là kho lưu bền vững:** Pub/Sub chỉ phát tán sự kiện giữa Backend instance.
4. **Kiểm tra quyền ở Backend:** không chỉ dựa vào ẩn/hiện nút trên giao diện.
5. **Tách cấu hình môi trường và secret:** dùng `.env.example` an toàn; không commit khóa/token.
6. **Ghi log có kiểm soát:** không ghi mật khẩu, token hoặc nội dung tin nhắn riêng tư.
7. **Kiểm thử & bảo mật liên tục:** không dồn toàn bộ sang cuối kỳ.

---

## 5. Ma trận liên kết Module × Level (Môn học)

| Module | Level 1 (Chat cơ bản) | Level 2 (Nhóm & Media) | Level 3 (WebRTC) | Level 4 (Hiệu năng & Tải) |
| :--- | :--- | :--- | :--- | :--- |
| `AUTH` | Đăng ký, đăng nhập JWT | Kiểm tra phiên | Xác thực signaling | Bảo vệ API dưới tải cao |
| `USER` | Hồ sơ cơ bản | Avatar / hiển thị | Thông tin người gọi | Cache Redis |
| `CONTACT` | Tìm email/tên, kết bạn | Chọn bạn tạo nhóm | Kiểm tra quyền gọi | Cache Redis |
| `CONV` | Hội thoại 1-1 | Hội thoại nhóm | Gắn ngữ cảnh cuộc gọi | Xuyên nhiều Backend |
| `MSG` | Văn bản 1-1, lịch sử, Sent/Seen | Văn bản nhóm, Markdown (`M2`) | Sự kiện cuộc gọi | Chống trùng, tối ưu index |
| `GROUP` | — | Tạo/thêm/xóa/rời/giải tán | *(Gọi nhóm ở M3)* | Kiểm thử nhiều nhóm |
| `MEDIA` | — | Ảnh, file, preview | — | *(Nén bất đồng bộ optional)* |
| `RTC` | WebSocket cơ bản | Presence, Typing | Signaling WebRTC | Redis Adapter / Pub/Sub |
| `SEARCH` | Tìm user (`CONTACT-01`) | *(Tìm hội thoại/nhóm ở M2)* | — | Tối ưu index / cache |
| `CALL` | — | — | Video 1-1, mic/cam/ringing | — |
| `PRIVACY` | AuthZ cơ bản | Quyền trưởng nhóm, upload | Quyền gọi | Chống XSS/lạm dụng |
| `NOTI` | Thông báo in-app | Sự kiện nhóm | Cuộc gọi đến (`NOTI-04`) | Kiểm thử tải |
| `INFRA` | DB chính (MongoDB) | Lưu trữ tệp cục bộ | STUN (cơ bản) | Nginx LB, Docker Compose, Log |
| `SETTINGS`/`DEVICE`/`ADMIN`/`AI` | — | Cơ bản nếu cần | — | `ADMIN-04` (nếu cần); còn lại M3–M4 |

---

## 6. Quality Gates giữa các cấp độ

| Gate | Điều kiện chuyển tiếp tối thiểu |
| :--- | :--- |
| **Gate 1 → 2** | Auth JWT, danh bạ/kết bạn, chat 1-1 real-time, tải lại lịch sử và trạng thái Sent/Seen hoạt động ổn định; Backend từ chối request không hợp lệ. |
| **Gate 2 → 3** | Group chat đúng quyền trưởng nhóm, gửi ảnh/file + preview, Presence & Typing hoạt động thời gian thực. |
| **Gate 3 → 4** | Signaling và gọi video 1-1 P2P hoạt động; bật/tắt mic/cam, kết thúc và ringing popup xử lý đúng; xử lý từ chối/mất kết nối. |
| **Gate 4 → Nộp bài** | `docker-compose up` chạy 1 lệnh; Nginx LB + Redis Adapter + Cache hoạt động; có log ≥2 Backend container; hoàn tất đủ deliverables & kiểm tra không dính thư mục rác. |

---

## 7. Chỉ tiêu cần định lượng & điểm cần PoC (đầu vào R3 / R6)

- **Chỉ tiêu chưa chốt số cứng (cần định lượng ở R3/R6):** độ trễ P50/P95/P99 của API & gửi tin, throughput, tỷ lệ lỗi tối đa khi test tải, thời gian reconnect, kích thước tối đa tệp đính kèm, TTL cache / tin tạm, số kết nối đồng thời đạt được trên phần cứng nhóm, số luồng media đồng thời (nếu mở rộng gọi nhóm).
- **Điểm cần PoC (R6):**
  - `PoC-1 (Realtime & Scaling)`: Socket.IO + Redis Adapter qua Nginx với ≥2 Backend container, reconnect & chống trùng.
  - `PoC-2 (Auth)`: JWT, phân quyền, quản lý phiên/thu hồi.
  - `PoC-3 (Upload/Media)`: tải tệp, preview an toàn, kiểm soát kích thước/định dạng.
  - *(Tùy chọn cho M3)* `PoC-4`: WebRTC qua NAT khác mạng (STUN/TURN), `SQLite WASM/OPFS`, *Device Drop* P2P.

---

## 8. Phương án giảm phạm vi nếu trễ tiến độ

Theo [governance.md](../R0-foundation/governance.md), thứ tự cắt/trì hoãn ưu tiên từ ít ảnh hưởng điểm số nhất:
1. Toàn bộ `M4` (*Experimental*) → 2. Tính năng `Advanced` & `Extended` (`M3`) → 3. `INFRA-05` (Message Queue optional), `MEDIA-08`, `ADMIN-04`, `AUTH-07` → 4. Tính năng `Should` phụ của `USER`/`CONTACT`/`SEARCH`/`SETTINGS`.
- **Không cắt:** Core Level 1–2, WebRTC 1-1 (Level 3), Nginx + Redis Adapter + Cache + Docker Compose (Level 4), bảo mật cơ bản và các deliverables bắt buộc.

---

## 9. Mốc thời gian hành chính & sản phẩm bàn giao

| Mốc | Thời hạn | Ghi chú |
| :--- | :--- | :--- |
| Kế hoạch Research (R0–R7) | 21 ngày (`2026-12-28` → `2027-01-17`) | Theo [governance.md](../R0-foundation/governance.md) |
| Hạn tạo / gia nhập nhóm trên ELIT | Hết `30/12/2026` | `31/12/2026` GV phân bổ nếu chưa có nhóm |
| Hạn đăng ký đề tài | Hết `31/12/2026` | Qua ELIT |
| Hạn nộp link GitLab Khoa | Hết `09/01/2027` | Trễ tối đa `12/01/2027` (bị trừ điểm) |
| Hạn hoàn thành bài cuối kỳ | `12/03/2027 23:59` | |
| Khóa link Git | `13/03/2027` | Sau mốc này mọi thay đổi có thể bị trừ điểm / `0đ` |

Danh sách **6 sản phẩm bàn giao bắt buộc** và **các quy định điểm trừ** (push Git 14/28 ngày, nộp trễ, thư mục rác, video demo) được quản lý tập trung tại [project-scope.md](./project-scope.md#6-sản-phẩm-bàn-giao-confirmed).

---

## 10. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `1.2.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài — đã review)* | Tích hợp 3 trục phân loại (Level / Tầng / Mốc) kèm bảng ánh xạ; mô tả đủ 10 trường cho `M1`–`M4`; khôi phục nguyên tắc xuyên suốt, ma trận Module × Level, Quality Gates, chỉ tiêu cần định lượng, danh sách PoC và phương án giảm phạm vi. |
| `1.1.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài)* | Điều chỉnh bám sát 4 level của Đề tài 2 và mốc thời gian `team-info.md`. |
| `1.0.0` | `2026-12-27` | Nguyễn Văn Tài | Bản lộ trình ban đầu (commit `aec8f36`). |
