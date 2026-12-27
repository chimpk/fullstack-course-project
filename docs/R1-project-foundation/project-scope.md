# Yumo — Project Scope (Phạm vi dự án)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R1-SCOPE-01` |
| Trạng thái | `Draft` *(Trần Ngọc Tấn biên soạn/chỉnh sửa trong đợt rà soát từ bộ R1 của Nguyễn Văn Tài — cần họp nhóm chốt)* |
| Phiên bản | `0.3.0` |
| Ngày tạo | `2026-12-28` |
| Owner | Chung *(Trần Ngọc Tấn & Nguyễn Văn Tài)* |
| Reviewer | Chung *(kiểm chéo theo [governance.md](../R0-foundation/governance.md))* |
| Nguồn tham chiếu | [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx), [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx), [team-info.md](../R0-foundation/team-info.md), [governance.md](../R0-foundation/governance.md), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) |

---

## 1. Mục đích và phạm vi áp dụng

Tài liệu này là **nguồn quản lý duy nhất (SSOT)** cho ranh giới **trong/ngoài phạm vi**, **ràng buộc**, **giả định**, **thông số kỹ thuật đề xuất**, **đối chiếu 20 tiêu chí rubric**, **sản phẩm bàn giao**, **mâu thuẫn giữa các nguồn** và **quy tắc kiểm soát thay đổi phạm vi** của dự án **Yumo**.

> Phân biệt 3 chiều: **Nguồn gốc** (`Assignment` / `Rubric` / `Derived` / `Product` / `Reference` / `Research`), **Ưu tiên** (`MoSCoW`), và **Trạng thái xác nhận** (`Confirmed` / `Proposed` / `[unverified]` / `Open Question`). Chi tiết danh mục chức năng nằm tại [feature-catalog.md](./feature-catalog.md).

---

## 2. Phân định phạm vi theo nguồn gốc và mốc

### 2.1. In Scope (v1.0 — Đồ án cuối kỳ Fullstack)

| Nhóm phạm vi | Nguồn gốc | Nội dung tóm tắt | Trạng thái |
| :--- | :--- | :--- | :--- |
| **Bắt buộc theo đề bài (Level 1–4)** | `Assignment` | Auth JWT, danh bạ/kết bạn, chat 1-1 real-time + lưu lịch sử CSDL + trạng thái Đã gửi/Đã xem, group chat (chỉ trưởng nhóm giải tán), gửi ảnh/file + preview, Presence Online/Offline + Typing, Signaling + gọi video 1-1 WebRTC P2P (mic/cam/kết thúc/ringing), Redis Pub/Sub/Adapter, Nginx Load Balancing, Redis Cache, Docker Compose chạy 1 lệnh. | `Confirmed` |
| **Tối ưu kết quả theo Rubric** | `Rubric` | Hỗ trợ định dạng **Markdown** cơ bản (tiêu chí #13), code backend module hóa (#10), giao diện hiện đại không lag giật (#11–#12), file `readme.txt` và sơ đồ báo cáo chất lượng (#18–#19). | `Confirmed` *(theo bảng chấm)* |
| **Yêu cầu suy ra để vận hành đầy đủ** | `Derived` | Phân quyền ở Backend, kiểm soát phiên/đăng xuất, định danh tin nhắn chống trùng, xử lý lỗi gửi/reconnect, validate tệp tải lên, hồ sơ người dùng cơ bản, quản lý trạng thái lỗi cuộc gọi. | `Proposed` |
| **Mở rộng ưu tiên (nếu đủ thời gian)** | `Product` / `Reference` | *Local-first* (kết hợp MongoDB), đồng bộ đa thiết bị, *Drive Backup*, *Device Drop*, tìm kiếm cục bộ, cài đặt & thông báo nâng cao. | `Proposed` |

### 2.2. Out of Scope (bản nộp môn học v1.0)
1. Các yêu cầu riêng của **Đề tài 1 (Course Assistant Chatbot RAG)** như ChromaDB/Faiss/Pinecone, ingestion pipeline RAG, quiz generator, quản lý GV/SV/môn học.
2. Các tính năng thương mại: thanh toán, quảng cáo, gói thuê bao, SLA thương mại.
3. Ghi âm/ghi hình cuộc gọi, chia sẻ màn hình nâng cao.
4. Cộng đồng công khai quy mô lớn vượt giới hạn đồ án.
5. Tự động khôi phục lịch sử đã mất khi không có thiết bị nguồn và không có bản sao lưu.
6. Lưu video demo trực tiếp trong repository Git (bắt buộc upload YouTube/Google Drive và gắn link).
7. Cam kết *1.000 người cùng tham gia một phòng gọi media đồng thời*.

### 2.3. Phạm vi theo 4 mốc phát triển
Chi tiết điều kiện chuyển mốc nằm tại [project-roadmap.md](./project-roadmap.md):
- **M1 — MVP môn học:** Core Level 1–2 ổn định (Auth, danh bạ, chat 1-1 & nhóm, media cơ bản + preview, Presence/Typing, lịch sử CSDL).
- **M2 — Bản Fullstack hoàn thiện:** Core Level 3–4 (WebRTC 1-1, Redis Adapter, Nginx LB, Redis Cache, Docker Compose 1 lệnh, hoàn thiện 20 tiêu chí rubric).
- **M3 — Bản mở rộng tốt nghiệp:** *Extended* (*Local-first*, đồng bộ đa thiết bị, *Drive Backup*, *Device Drop*) + phần *Advanced* được duyệt (Desktop Tauri, E2EE, gọi nhóm).
- **M4 — Hướng nghiên cứu tương lai:** *Experimental* (AI Local, Plugin, Automation, Mini Apps) và tối ưu hóa phân tán nâng cao.

---

## 3. Ràng buộc và giả định chính

### 3.1. Ràng buộc học thuật, thời gian và nhân lực (`Confirmed`)
| Loại | Nội dung | Nguồn |
| :--- | :--- | :--- |
| Nhân lực | Nhóm **2 thành viên**: Trần Ngọc Tấn (`A`) & Nguyễn Văn Tài (`B`) | [team-info.md](../R0-foundation/team-info.md) |
| Chi phí & Hạ tầng | **0 đồng / không nhập thẻ**; ưu tiên tự chạy bằng Docker trên máy cá nhân / LAN | [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) |
| Kế hoạch Research | 21 ngày (`2026-12-28` → `2027-01-17`), ~122 giờ (A: 62h, B: 60h) | [governance.md](../R0-foundation/governance.md) |
| Mốc ELIT & GitLab | Tạo nhóm `30/12/2026` · Đăng ký đề tài `31/12/2026` · Nộp link GitLab `09/01/2027` (trễ tối đa `12/01/2027`) | [team-info.md](../R0-foundation/team-info.md) |
| Hạn nộp & Khóa Git | Hoàn thành `12/03/2027 23:59` · Khóa link Git `13/03/2027` | [team-info.md](../R0-foundation/team-info.md) |
| Push Git (cá nhân) | Nghỉ liên tục **14 ngày** trừ `1đ/lần`; nghỉ liên tục **28 ngày** **cấm báo cáo cuối kỳ** | Đề bài & [team-info.md](../R0-foundation/team-info.md) |
| Nộp trễ & đạo văn | Trễ `<3 ngày` trừ `1đ/ngày` (`<1 phút` tính 1 ngày); `≥3 ngày` = `0đ`; share code / đạo văn = `0đ` toàn nhóm | Đề bài |
| Thư mục rác | Nộp kèm `packages`, `obj`, `bin`, `out`, `build`, file video demo → `-1đ` | Đề bài |

### 3.2. Giả định & phụ thuộc
- Hai thành viên duy trì nhịp làm việc qua GitHub (chính) và đồng bộ push định kỳ lên GitLab Khoa (nộp bài).
- Công nghệ cụ thể (`React/TS/Vite`, `ExpressJS/Socket.IO`, `MongoDB`, `Redis`, `BullMQ`, `Tauri`, `coturn/LiveKit/mediasoup`) là **đầu vào đề xuất cho R2**, chưa phải ADR `Accepted`.
- Khả năng chạy kiểm thử tải lớn phụ thuộc cấu hình máy cá nhân / LAN của nhóm; mọi số liệu kiểm thử phải kèm thông số phần cứng thực tế.

---

## 4. Các thông số kỹ thuật đề xuất cần kiểm chứng

Các thông số dưới đây xuất hiện trong định hướng sản phẩm nhưng **không phải giới hạn cứng do đề bài quy định**. Nhóm giữ dưới dạng `Proposed` / `[unverified]` để đánh giá ở R2–R6 thay vì xóa bỏ hoặc coi là cam kết bắt buộc:

| Thông số đề xuất | Mục đích | Cơ sở đề xuất | Rủi ro | Cách kiểm chứng | Giai đoạn chốt | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nhóm tối đa **20 thành viên** | Chặn phình to nhóm và giới hạn fan-out sự kiện/media khi thử nghiệm | Đề xuất kỹ thuật ban đầu trong R1 `1.0.0` | Có thể quá chặt nếu GV test nhóm lớn; không giải quyết tự động tải video | Test tải nhiều nhóm + đánh giá kiến trúc gọi nhóm | R3 (BR) / R6 (PoC) | `Proposed` `[unverified]` |
| Tối đa **3 thiết bị / tài khoản** | Kiểm soát số kết nối WebSocket, session JWT và chi phí đồng bộ | Đề xuất sản phẩm ban đầu trong R1 `1.0.0` | Phức tạp hóa UX khi đăng nhập thiết bị thứ 4 (phải thu hồi thiết bị cũ) | Test quản lý phiên JWT + đồng bộ đa thiết bị | R3 (BR) / R4 (Auth) | `Proposed` `[unverified]` |
| Mục tiêu **1.000 người dùng online** | Cụ thể hóa cụm *"hàng ngàn user kết nối cùng lúc"* trong đề bài | Suy diễn từ mô tả Level 4 của đề bài | Máy cá nhân có thể nghẽn CPU/RAM/file descriptors trước 1.000 kết nối | Load test (k6/Artillery/Socket client) ghi cấu hình máy | R3 (NFR) / R6 (PoC) | `Proposed` `[unverified]` |
| **3.000 kết nối thiết bị** đồng thời | Kịch bản stress test khi 1.000 user đều dùng đủ 3 thiết bị | Tính từ `1.000 × 3` | Rất nặng cho hạ tầng 0 đồng; có thể chỉ đạt một phần | Stress test tăng dần để tìm ngưỡng thực tế | R6 / M3 | `Proposed` `[unverified]` |
| **PIN sao lưu 6 chữ số** | Hỗ trợ xác nhận khôi phục lịch sử khi đổi thiết bị mới | Đề xuất UX ban đầu trong R1 `1.0.0` | **Yếu nếu dùng làm khóa mã hóa duy nhất** (dễ brute-force) | Threat model ở R4 + rate limiting + xác nhận thiết bị chính | R4 (Security) | `Open Question` |
| Giới hạn **kích thước ảnh/video/file** | Ngăn quá tải băng thông, ổ đĩa và DoS qua upload | Yêu cầu vận hành suy ra (`Derived`) | Chưa có con số chuẩn; quá nhỏ giảm UX, quá lớn đầy đĩa | Đánh giá phương án lưu trữ (disk/MinIO) ở R2–R4 | R3 (NFR) / R4 | `Open Question` |
| **Số người tham gia media đồng thời** trong gọi nhóm | Phân biệt số thành viên nhóm với số luồng video/audio thực tế | P2P mesh suy giảm nhanh theo số peer | Không nên cam kết 20 luồng video nếu chưa đo | PoC WebRTC P2P vs SFU (nếu làm M3) | R6 / M3 | `Open Question` |
| **TTL dữ liệu tạm** (relay tin offline / cache) | Giải phóng bộ nhớ và hàng đợi mà không mất tin chưa giao quá sớm | Yêu cầu vận hành suy ra (`Derived`) | TTL ngắn gây mất tin offline; TTL dài tăng dung lượng | Chốt theo dung lượng kho tạm & kịch bản demo | R4 (Sync/Cache) | `Open Question` |
| Quy tắc **đồng bộ & khôi phục** (ACK, cursor, idempotency, retry) | Đảm bảo không mất/trùng tin khi reconnect hoặc đa thiết bị | Yêu cầu kỹ thuật phân tán (`Derived`) | Tăng độ phức tạp triển khai cho M1 | PoC-1 Realtime & reconnect | R4 / R6 (PoC-1) | `Proposed` |

---

## 5. Đối chiếu 20 tiêu chí Rubric (Đề tài 2)

Nguồn: [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx) (Sheet `Bang danh gia`, mỗi tiêu chí tối đa `0,5đ`, tổng `10,0đ`). Các phần chỉ dành riêng cho Đề tài 1 (RAG/Vector DB/LangChain) đã được lọc bỏ.

| # | Nhóm | Nội dung áp dụng cho **Đề tài 2 (Yumo)** | Module / Deliverable | Mốc dự kiến | Khoảng trống / cần nghiên cứu |
|---:| :--- | :--- | :--- | :---: | :--- |
| 1 | Chức năng | Xác thực người dùng: Đăng nhập, đăng ký (JWT / Google) | `AUTH` | M1 | Chốt có thêm đăng nhập Google hay chỉ JWT cơ bản |
| 2 | Chức năng | User quản lý danh bạ / kết bạn | `CONTACT` | M1 | — |
| 3 | Chức năng | Nền tảng chat: khung chat cơ bản, gửi/nhận văn bản | `CONV`, `MSG` | M1 | — |
| 4 | Chức năng | Lịch sử hội thoại: lưu vào CSDL và load lại khi mở phiên | `MSG`, `INFRA` | M1 | **Cần chốt hướng MongoDB vs Hybrid Local-first** (xem [project-vision.md](./project-vision.md)) |
| 5 | Chức năng | Gửi file/ảnh trong chat nhóm | `GROUP`, `MEDIA` | M1 | Chốt nơi lưu tệp (disk cục bộ vs MinIO) & giới hạn dung lượng |
| 6 | Chức năng | Hiển thị trạng thái Online / Typing | `RTC` | M1 | Quy tắc heartbeat/timeout tránh trạng thái ảo |
| 7 | Kỹ thuật | Thiết kế CSDL chính: schema User/History hợp lý (SQL/MongoDB) | `INFRA` | M1–M2 | Thiết kế schema chi tiết ở R4 |
| 8 | Kỹ thuật | Lưu trữ chuyên biệt: Cache / Message Log tối ưu | `INFRA` | M2 | Chiến lược index MongoDB + Redis cache TTL/invalidation |
| 9 | Kỹ thuật | Backend API & Real-time: Socket.io / WebSocket ổn định | `RTC`, `MSG` | M1–M2 | Đánh giá kết nối & reconnect qua PoC-1 ở R6 |
| 10 | Kỹ thuật | Cấu trúc mã nguồn backend chuẩn, module hóa rõ ràng | Toàn bộ Backend | M1–M2 | Chốt mô hình Modular Monolith ở R4 |
| 11 | FE & UX | Thiết kế UI chat trực quan, hiện đại | Toàn bộ UI | M1–M2 | Chốt Design System & màu thương hiệu ở R5 |
| 12 | FE & UX | Trải nghiệm UX mượt, phản hồi nhanh, không lag giật | Toàn bộ UI | M1–M2 | Đánh giá phân trang/virtual list khi nhiều tin nhắn |
| 13 | FE & UX | **Hiển thị định dạng chuẩn Markdown** (code block, in đậm, danh sách) | `MSG` (`MSG-12`) | M2 | Rubric dùng chung cho cả 2 đề — cần tích hợp an toàn (chống XSS) |
| 14 | FE & UX | Giao diện nhận cuộc gọi / Preview ảnh | `CALL`, `MEDIA` | M1–M2 | Preview ảnh ở M1; Ringing popup ở M2 |
| 15 | Docker | Đóng gói container (Frontend, Backend, DB) | `INFRA` | M2 | Tối ưu image gọn, không lọt secret |
| 16 | Docker | `docker-compose.yml` định nghĩa đầy đủ service | `INFRA` | M2 | Đủ FE, BE (hỗ trợ replicas), MongoDB, Redis, Nginx |
| 17 | Docker | Dựng toàn bộ hệ thống trơn tru bằng **1 lệnh `docker-compose up`** | `INFRA` | M2 | Test trên máy sạch trước ngày nộp |
| 18 | Báo cáo | Sơ đồ luồng **Socket / WebRTC** rõ ràng, chuẩn kỹ thuật | Báo cáo | M2 | Khớp API/events thực tế (kiểm chứng R6) |
| 19 | Báo cáo | Giải thích kỹ thuật (phân tích hiệu năng L4) & `readme.txt` đầy đủ | Báo cáo, `readme.txt` | M2 | Có ảnh log chứng minh ≥2 backend container xử lý tin nhắn |
| 20 | Video | Video demo **HD**, **<20 phút / ≤20 phút**, demo web trực tiếp, mọi thành viên trình bày, link sống **>60 / ≥60 ngày** | Video demo | M2 | Xem mục 7 về sai khác nhỏ giữa DOCX và XLSX |

---

## 6. Sản phẩm bàn giao bắt buộc (`Confirmed`)

1. **Source code** trên nhánh nộp bài tại GitLab Khoa (tách rõ thư mục `client/`, `server/`, `nginx/`...).
2. **`docker-compose.yml`**: Frontend, Backend (nhiều replicas cho Level 4), MongoDB, Redis, Nginx — chạy lên bằng **1 lệnh**.
3. **Báo cáo (Report):** sơ đồ luồng Socket & WebRTC, giải thích cấu hình Nginx & Redis Pub/Sub kèm **ảnh chụp log ≥2 backend container khác nhau xử lý tin nhắn**, ERD/Schema (đặc biệt message log).
4. **Video demo:** độ phân giải tối thiểu **HD**, demo trực tiếp trên web, **mọi thành viên đều phải trình bày** (không trình bày: `-1đ`). Upload YouTube/Google Drive (xem trực tiếp), **không** commit file video vào repo.
5. **`readme.txt`:** các bước chạy chi tiết bằng lệnh copy-paste, tài khoản demo (username/password giả), **link video demo**.
6. **`Nhom_X.xlsx`** (`X` là mã nhóm trên ELIT): theo mẫu [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx) (điền ô màu vàng + sheet `Bảng phân công`).

---

## 7. Mâu thuẫn và sai khác giữa các nguồn tài liệu

| Chủ đề | Nguồn A | Nguồn B | Đánh giá & Đề xuất xử lý |
| :--- | :--- | :--- | :--- |
| Thời lượng video demo | DOCX (tr. 7): *"dài **tối đa 20 phút**"* (`≤20p`) | XLSX (tiêu chí #20): ***"<20p"*** | **Nên nhắm 15–18 phút** để thỏa mãn cả hai. |
| Thời gian tồn tại link video | DOCX (tr. 7): *"ít nhất 60 ngày"* (`≥60 ngày`) | XLSX (tiêu chí #20): ***">60 ngày"*** | **Giữ công khai/truy cập được ≥90 ngày** (ví dụ YouTube unlisted). |
| Mức ưu tiên `CALL` | `yumo-research-3w.html`: *"Đề xuất để CALL và AI ở mức **Won't Have** cho phiên bản đầu"* | DOCX (Đề tài 2): **1-on-1 Video Call là Level 3** (nằm trong 20% Backend) | **Ưu tiên DOCX:** giữ `CALL` 1-1 là `Must Have` ở **M2**; gọi nhóm là `Could Have` ở **M3**. |
| Mức ưu tiên `AI` | `yumo-research-3w.html`: *Won't Have cho bản đầu* | `yumo-cau-hinh-tham-khao.html`: *AI Local (Experimental)* | Thống nhất đặt `AI` là **`Could Have` (M4 — Experimental)**, không chặn nộp môn học. |
| Lưu trữ tin nhắn | DOCX: *MongoDB (Message Logs)* | `yumo-cau-hinh-tham-khao.html`: *Local-first + MongoDB* | Phân tích tại [project-vision.md](./project-vision.md#8-định-hướng-lưu-trữ-dữ-liệu-phân-tích-ở-mức-r1); chốt bằng ADR ở R4. |
| Nền tảng Git | `yumo-research-3w.html`: *GitLab* | [git-workflow.md](../R0-foundation/git-workflow.md): *GitHub chính + GitLab Khoa nộp bài* | Đã thống nhất phía A, **chờ B review xác nhận** ở R0. |
| Màu thương hiệu | [governance.md](../R0-foundation/governance.md): *Gold `#FFAE0C`* | `yumo-cau-hinh-tham-khao.html`: *Indigo Violet* (mockup) | Cần chốt bằng ADR ở R5. |
| Số lượng thành viên mẫu Excel | XLSX: có cột `TV1`–`TV4` | [team-info.md](../R0-foundation/team-info.md): ELIT tối đa 3 người; Yumo có **2 thành viên** | Chỉ điền `TV1`, `TV2` và để trống `TV3`, `TV4`. |

---

## 8. Điều kiện cắt/trì hoãn & kiểm soát thay đổi phạm vi

### 8.1. Thứ tự trì hoãn khi trễ tiến độ (theo [governance.md](../R0-foundation/governance.md))
1. *Experimental* (`AI`, Plugin, Automation, Mini Apps) → 2. *Advanced* (gọi nhóm, E2EE, Tauri, Community) → 3. *Extended* (*Device Drop*, *Drive Backup*, *Local-first* đầy đủ) → 4. Tính năng `Should Have`/`Could Have` của các module Core.
- **Không cắt:** Core Level 1–2, yêu cầu tối thiểu Level 3 (gọi 1-1), yêu cầu Level 4 (Nginx + Redis Adapter + Cache + Docker Compose), API contract, bảo mật cơ bản, deliverables bắt buộc.

### 8.2. Quy trình thay đổi phạm vi (`scope-change`)
1. Mở Issue gắn nhãn `type::scope-change`, nêu rõ lý do, mã chức năng ảnh hưởng, tác động thời gian và tài liệu cần cập nhật.
2. Hai thành viên thảo luận và đồng thuận (lập ADR nếu thay đổi lớn).
3. Cập nhật đồng bộ [project-scope.md](./project-scope.md), [feature-catalog.md](./feature-catalog.md) và [project-roadmap.md](./project-roadmap.md).

---

## 9. Vấn đề còn mở cần nhóm quyết định

1. Có áp dụng giới hạn cứng nào cho thành viên nhóm (20?), số thiết bị (3?) và mục tiêu tải kiểm thử (1.000 online?) hay không.
2. Chốt hướng lưu trữ tin nhắn: Server-centric MongoDB hay Hybrid MongoDB + Local-first.
3. Chốt mức độ triển khai *Local-first*, *Drive Backup*, *Device Drop* trong học kỳ hiện tại vs đồ án tốt nghiệp.
4. Có thêm đăng nhập Google (tiêu chí #1) bên cạnh JWT cơ bản hay không.
5. Có xác nhận lại toàn bộ bảng sai khác ở mục 7 với giảng viên nếu cần (ví dụ phạm vi *Markdown* ở tiêu chí #13).

---

## 10. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.3.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bộ R1 của Nguyễn Văn Tài — cần họp chốt)* | Hoàn thiện thành tài liệu Scope chính thức (`Draft`): bổ sung phân định nguồn gốc/mốc, đánh giá lại 9 thông số kỹ thuật đề xuất, bảng đối chiếu đầy đủ 20 tiêu chí rubric và bảng mâu thuẫn giữa DOCX/XLSX/HTML/R0. |
| `0.2.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bộ R1 của Nguyễn Văn Tài)* | Đối chiếu đề bài `.docx` và rubric `.xlsx`, bổ sung deliverables và điểm trừ chính thức. |
| `0.1.0` | `2026-12-28` | Trần Ngọc Tấn | Bản nháp đầu tiên (file cũ 0 byte). |
