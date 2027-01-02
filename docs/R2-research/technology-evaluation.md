# Yumo — Đánh giá công nghệ (Technology Evaluation)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R2-TECH-01` |
| Trạng thái | `Draft` *(chuẩn hóa theo chuẩn R0 từ bản nháp đầu vào — chờ Nguyễn Văn Tài xác nhận & mở PR sang `In Review`, Trần Ngọc Tấn kiểm duyệt chéo)* |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2027-01-02` |
| Cập nhật gần nhất | `2027-01-02` |
| Owner | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Reviewer | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Nguồn tham chiếu | [research-methodology.md](../R0-foundation/research-methodology.md), [documentation-standard.md](../R0-foundation/documentation-standard.md), [decision-management.md](../R0-foundation/decision-management.md), [quality-gates.md](../R0-foundation/quality-gates.md), [project-vision.md](../R1-project-foundation/project-vision.md), [project-scope.md](../R1-project-foundation/project-scope.md), [feature-catalog.md](../R1-project-foundation/feature-catalog.md), [open-source-analysis.md](./open-source-analysis.md), [research-references.md](./research-references.md), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [yumo-research-3w.html](../references/yumo-research-3w.html) |

> **Phạm vi & nguyên tắc:** Tài liệu này thuộc **R2 Phần B** (Nguyễn Văn Tài phụ trách), dùng để chấm điểm và so sánh các công nghệ ứng viên trước khi lập ADR trong [`docs/decisions/`](../decisions/README.md) và thiết kế chi tiết tại R4. **Điểm số là đánh giá kỹ thuật có điều kiện theo bối cảnh nhóm, không phải benchmark hiệu năng tuyệt đối**, và **không** thay thế `architecture.md` (R4), `security.md` (R4), `license-audit.md` (R2), `feasibility-study.md` (R2), kết quả PoC (R6) hay `development-roadmap.md` / `sprint-plan.md` (R7).

---

## 1. Câu hỏi nghiên cứu (Research Question)

Với bối cảnh nhóm 2 thành viên, mục tiêu chi phí **0 đồng / không nhập thẻ** và các yêu cầu Level 1–4 của Đề tài 2 (*Real-time Chat & Video Call Platform*), đâu là tổ hợp công nghệ cân bằng nhất cho **Yumo** ở từng lớp cốt lõi — và điểm nào cần xác nhận thêm với giảng viên, kiểm toán giấy phép (`license-audit.md`) hoặc kiểm chứng bằng PoC (R6) trước khi khóa ADR?

---

## 2. Mục tiêu nghiên cứu (Objective)

- Chấm điểm có hệ thống **2–3 ứng viên mỗi lớp** cho **6 lớp công nghệ**: (1) Backend/API, (2) Realtime & Signaling, (3) Database chính (+ phân tách vai trò Redis, SQLite), (4) Video Call WebRTC 1-1, (5) Deploy & Infrastructure, (6) Lưu trữ tệp.
- Đối chiếu kết quả chấm điểm với **ràng buộc đề bài/rubric** trong R1 ([project-scope.md](../R1-project-foundation/project-scope.md), [feature-catalog.md](../R1-project-foundation/feature-catalog.md) `v1.2.1`) và phát hiện từ [open-source-analysis.md](./open-source-analysis.md).
- Gắn mã **ADR dự kiến (`Proposed`)** cho từng kết luận để nối thẳng sang [`docs/decisions/`](../decisions/README.md) và chuyển tiếp danh sách rủi ro sang PoC R6.

---

## 3. Phạm vi nghiên cứu (Scope)

- **Bao gồm (6 lớp được chấm điểm):**
  1. Backend / API (`Express.js + TypeScript`, `FastAPI`, `NestJS`).
  2. Realtime và Signaling (`Socket.IO`, `ws` thuần).
  3. Database chính (`PostgreSQL`, `MySQL/MariaDB`, `MongoDB`) và phân tích vai trò không chấm chung của `Redis` & `SQLite`.
  4. Video Call — WebRTC 1-1 (`WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN`, `Jitsi Meet / SFU`, `LiveKit / SFU`).
  5. Deploy và Hạ tầng (`Docker Compose + Nginx`, `EC2 thủ công + PM2/systemd + Nginx`, `AWS ECS/Fargate + ALB`).
  6. Lưu trữ tệp (`Local disk + Docker volume`, `AWS S3`, `MinIO Community`).
- **Không bao gồm (tách sang tài liệu khác):**
  - **Lớp Auth / Security (`AUTH`, `PRIVACY`, E2EE Secret Chat, Passkey/TOTP):** **Không đưa vào ma trận chấm điểm R2** tại tài liệu này. Đánh giá tính khả thi, khóa khôi phục, *secure context* và mô hình đe dọa được tách sang [feasibility-study.md](./feasibility-study.md) (R2) và `docs/R4-architecture/security.md` (R4).
  - **Kiểm toán giấy phép đầy đủ & transitive dependencies:** tách sang [license-audit.md](./license-audit.md) (R2).
  - **So sánh mã nguồn mở Rocket.Chat / Zulip:** đã thực hiện tại [open-source-analysis.md](./open-source-analysis.md) (R2).
  - **Frontend framework (`React + TypeScript + Vite + PWA`):** giữ theo cấu hình tham khảo đầu vào (chưa đặt đối thủ chấm điểm trong phạm vi tài liệu này; nếu cần đánh giá UI component như `ChatScope` vs tự dựng Tailwind/CSS sẽ chốt ở R5).
  - **Lịch triển khai & sprint:** thuộc `docs/R7-development-planning/development-roadmap.md` và `sprint-plan.md`.

---

## 4. Phương pháp nghiên cứu và quy ước chấm điểm (Methodology)

### 4.1. Bối cảnh đầu vào của nhóm

| Đầu vào | Nội dung | Ảnh hưởng đến đánh giá |
| :--- | :--- | :--- |
| Quy mô nhóm | 2 thành viên (`A`: Trần Ngọc Tấn · `B`: Nguyễn Văn Tài) | Ưu tiên ít công nghệ, dễ chia việc, dễ debug và tích hợp. |
| Ngân sách | Mục tiêu **0 đồng, không nhập thẻ** | Ưu tiên chạy local/self-host; không mặc định dùng dịch vụ cloud tính phí. |
| Kinh nghiệm hiện có | Python/FastAPI, Node.js/JavaScript, Docker Compose, Nginx, MariaDB, SQL Server, Firebase, AWS EC2 | Căn cứ chấm tiêu chí *Khả năng triển khai của nhóm* (20%). |
| Frontend tham khảo | React, TypeScript, Vite, PWA | Backend TypeScript có lợi thế dùng chung ngôn ngữ và kiểu dữ liệu. |
| Backend tham khảo | Express.js, TypeScript, Socket.IO | Ứng viên xuất phát, vẫn so sánh khách quan với FastAPI/NestJS. |
| Database tham khảo | MongoDB, Redis, SQLite | Phân biệt rõ vai trò: primary DB, cache/Pub-Sub, và local-first phía client/Desktop. |
| Infrastructure tham khảo | Docker Compose, Nginx, BullMQ | Nhóm đã quen Docker Compose/Nginx; lưu ý chênh lệch ưu tiên `INFRA-05` (BullMQ) ở mục 6.7.2. |
| File storage tham khảo | Ổ đĩa cục bộ hoặc MinIO | Cần đối chiếu trạng thái bảo trì/archive, license MinIO và đồng bộ với [open-source-analysis.md](./open-source-analysis.md). |
| Video nâng cao | WebRTC, `coturn`, LiveKit hoặc mediasoup cho gọi nhóm | Không được để phương án gọi nhóm thay thế yêu cầu WebRTC 1-1 Level 3 của môn học. |

### 4.2. Ràng buộc cứng (*hard constraint*) từ đề bài & Rubric trong R1

Trong repository **đã có** đề bài [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx) và bảng chấm [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx), được đối chiếu tại [project-scope.md](../R1-project-foundation/project-scope.md) (`v0.3.0`) và [project-vision.md](../R1-project-foundation/project-vision.md) (`v1.2.0`):

| Hạng mục | Quy định ghi nhận trong R1 (`Confirmed`) | Ảnh hưởng tới đánh giá |
| :--- | :--- | :--- |
| Ngôn ngữ / Backend | Đề bài gợi ý Node.js/ExpressJS + Socket.IO; chưa ghi cấm framework khác | **Cần xác nhận giảng viên** trước khi khóa `ADR-001` nếu muốn đổi sang FastAPI. |
| CSDL chính (`INFRA-01`, `MSG-03`) | Đề bài (`.docx`) nêu **MongoDB (NoSQL)** cho Message Logs; bảng chấm (`.xlsx` #7) ghi **"SQL/MongoDB"** | **Điểm chênh cần xác nhận giảng viên** trước khi khóa `ADR-003` (PostgreSQL `92` vs MongoDB `72`). |
| Realtime & Scaling (`RTC-06`, `INFRA-02..04`) | **Bắt buộc Level 4:** Socket.IO/WebSocket, **Redis Pub/Sub/Adapter**, **Redis Cache**, **Nginx LB**, **Docker Compose 1 lệnh** | Redis là **bắt buộc ở Level 4** (không chỉ "nếu muốn"), chỉ có thể tạm chưa bật ở M1 (single instance). |
| Video Call (`CALL-01..07`) | **Bắt buộc Level 3:** tự triển khai signaling & gọi video **WebRTC 1-1 P2P** | Không thay thế bằng Jitsi/LiveKit. |
| Message Queue (`INFRA-05`) | Đề bài ghi **Optional** ở Level 4; nhưng [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`) đang đặt **`Must` (`M2`)** | Ghi nhận chênh lệch ở mục 6.7.2 để nhóm đồng bộ trước khi chốt phạm vi BullMQ. |
| Cloud / Triển khai | Yêu cầu chạy bằng `docker-compose up` 1 lệnh; không bắt buộc AWS/ECS | Docker Compose self-host hoàn toàn phù hợp. |

> Nếu giảng viên xác nhận một công nghệ cụ thể là bắt buộc (*hard constraint*), ràng buộc đó sẽ **ưu tiên hơn điểm tổng** trong tài liệu này.

### 4.3. Thang điểm và bảng trọng số bắt buộc (`R0-RES-01`)

Mỗi tiêu chí được chấm từ **1 đến 5**: `1` (*Rất không phù hợp / rủi ro cao*), `2` (*Chưa phù hợp / tốn nhiều công khắc phục*), `3` (*Chấp nhận được / có đánh đổi*), `4` (*Phù hợp / rủi ro quản lý được*), `5` (*Rất phù hợp*).

- **Độ phức tạp (15%):** điểm `5` = **đơn giản hơn**, ít công sức học/triển khai/vận hành hơn.
- **Chi phí (5%):** điểm `5` = **rẻ hơn / tự host 0 đồng**; điểm `1` = phụ thuộc dịch vụ trả phí.

Công thức tính điểm tổng (làm tròn số nguyên):

$$\text{Điểm tổng (/100)} = \sum_{i=1}^{8}\left(\frac{\text{Điểm tiêu chí}_i}{5} \times \text{Trọng số}_i\right)$$

| STT | Tiêu chí | Trọng số |
|---:| :--- |---:|
| 1 | Phù hợp yêu cầu | **25%** |
| 2 | Khả năng triển khai của nhóm | **20%** |
| 3 | Độ phức tạp *(điểm cao = dễ triển khai hơn)* | **15%** |
| 4 | Hiệu năng | **10%** |
| 5 | Khả năng bảo trì | **10%** |
| 6 | Tài liệu và hệ sinh thái | **10%** |
| 7 | Chi phí *(điểm cao = rẻ hơn)* | **5%** |
| 8 | Khả năng triển khai (deploy) | **5%** |
| — | **Tổng** | **100%** |

*Ghi chú:* Một ứng viên không đáp ứng yêu cầu `Must Have` (hoặc *hard constraint*) không được chọn chỉ vì điểm tổng cao.

---

## 5. Bằng chứng và nguồn tham khảo (Evidence)

Các mã `E-TECH-*` dùng để đồng bộ sang mục **Phần B** của [research-references.md](./research-references.md) sau khi Owner rà soát. **Lưu ý:** các liên kết dễ biến động theo thời gian (`MinIO Community repository`, `AWS S3 — Pricing`) được ghi ngày truy cập `2027-01-02` và **cần kiểm tra/đối chiếu lại trước khi khóa bản xuất bản lên `main`** (theo [publish-to-main.md](../R0-foundation/publish-to-main.md)).

| Evidence ID | Nhóm | Nguồn tham khảo & Phiên bản | Ngày truy cập | Phân loại | Dữ kiện chính / Ghi chú |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `E-TECH-BE-01` | Backend | [Express.js](https://expressjs.com/) · [Express Installation](https://expressjs.com/en/starter/installing/) — Phiên bản: latest | `2027-01-02` | `Fact` | Framework Node.js tối giản; dùng chung TS/runtime với Socket.IO |
| `E-TECH-BE-02` | Backend | [FastAPI Features](https://fastapi.tiangolo.com/features/) — Phiên bản: latest | `2027-01-02` | `Fact` | OpenAPI tự động, Pydantic validation, dependency injection |
| `E-TECH-BE-03` | Backend | [NestJS First Steps](https://docs.nestjs.com/first-steps) — Phiên bản: latest | `2027-01-02` | `Fact` | Kiến trúc module/DI TypeScript-first trên Express/Fastify |
| `E-TECH-BE-04` | Backend | [Node.js Release Schedule](https://nodejs.org/en/about/previous-releases) — Phiên bản: LTS schedule | `2027-01-02` | `Fact` | Phân biệt nhánh LTS ổn định vs Current/Alpha |
| `E-TECH-RT-01` | Realtime | [Socket.IO Docs v4](https://socket.io/docs/v4/) · [Delivery Guarantees](https://socket.io/docs/v4/delivery-guarantees/) · [Redis Adapter](https://socket.io/docs/v4/redis-adapter/) · [Redis Streams Adapter](https://socket.io/docs/v4/redis-streams-adapter/) — Phiên bản: v4.x | `2027-01-02` | `Fact` | Mặc định `at-most-once`; **Redis Pub/Sub Adapter không hỗ trợ Connection State Recovery**; Redis Streams Adapter có hỗ trợ |
| `E-TECH-RT-02` | Realtime | [`ws` GitHub](https://github.com/websockets/ws) — Phiên bản: latest | `2027-01-02` | `Fact` | WebSocket thuần Node.js (license MIT), không có sẵn room/reconnect/ACK |
| `E-TECH-DB-01` | Database | [PostgreSQL Full Text Search](https://www.postgresql.org/docs/current/textsearch.html) — Phiên bản: current | `2027-01-02` | `Fact` | Quan hệ, ACID, JSON/JSONB và FTS tích hợp sẵn |
| `E-TECH-DB-02` | Database | [MySQL Documentation](https://dev.mysql.com/doc/) — Phiên bản: latest | `2027-01-02` | `Fact` | Tài liệu InnoDB, transaction & indexing cho MySQL *(lưu ý khác biệt với MariaDB)* |
| `E-TECH-DB-03` | Database | [MongoDB Text Search](https://www.mongodb.com/docs/manual/text-search/) — Phiên bản: latest | `2027-01-02` | `Fact` | Document model & text index/search; khớp mô tả Message Logs trong `.docx` |
| `E-TECH-DB-04` | Cache | [Redis Licensing Overview](https://redis.io/legal/licenses/) — Phiên bản: `<=7.2` / `7.4–7.8` / `>=8.0` | `2027-01-02` | `Fact` | `<=7.2`: BSD-3-Clause; `7.4–7.8`: RSALv2/SSPLv1; `>=8.0`: RSALv2/SSPLv1/AGPLv3 *(đồng bộ `E-OSS-LIB-09`)* |
| `E-TECH-VID-01` | Video | [WebRTC Peer Connections](https://webrtc.org/getting-started/peer-connections) — Phiên bản: latest | `2027-01-02` | `Fact` | Chuẩn P2P cần tự triển khai signaling (SDP/ICE) |
| `E-TECH-VID-02` | Video | [coturn GitHub](https://github.com/coturn/coturn) — Phiên bản: latest | `2027-01-02` | `Fact` | Máy chủ TURN/STUN mã nguồn mở tự host |
| `E-TECH-VID-03` | Video | [Jitsi Meet GitHub](https://github.com/jitsi/jitsi-meet) · [LiveKit Docs](https://docs.livekit.io/) — Phiên bản: latest | `2027-01-02` | `Fact` | Nền tảng SFU phục vụ gọi nhóm mở rộng (không thay WebRTC 1-1 MVP) |
| `E-TECH-DEP-01` | Deploy | [Docker Compose Docs](https://docs.docker.com/compose/) · [NGINX HTTP Load Balancing](https://nginx.org/en/docs/http/load_balancing.html) — Phiên bản: latest | `2027-01-02` | `Fact` | Điều phối multi-container khai báo; cấu hình reverse proxy & LB (`ip_hash`, WS upgrade) |
| `E-TECH-STO-01` | Storage | [AWS S3 Pricing](https://aws.amazon.com/s3/pricing/) — Phiên bản: live pricing | `2027-01-02` | `Fact` | Giá lưu trữ/request/transfer phụ thuộc region & mức dùng — **cần kiểm tra lại trước khi xuất bản lên `main`** |
| `E-TECH-STO-02` | Storage | [MinIO Community (`minio/minio`)](https://github.com/minio/minio) — Phiên bản: archived | `2027-01-02` | `Fact` | AGPLv3; archive read-only ngày `2026-04-25`, ngừng duy trì — **cần kiểm tra lại trạng thái/fork thay thế trước khi xuất bản lên `main`** |

---

## 6. Kết quả đánh giá theo từng lớp (Findings)

### 6.1. Backend / API (`INFRA-01`, `INFRA-06`, `AUTH`, `CONV`, `MSG`, `GROUP`)

#### Bảng chấm điểm

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Express.js + TypeScript** | 5 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | **89** |
| **FastAPI (Python)** | 4 | 5 | 4 | 4 | 4 | 4 | 5 | 5 | **86** |
| **NestJS (TypeScript)** | 4 | 3 | 3 | 4 | 5 | 4 | 5 | 4 | **76** |

#### Giải thích điểm số & nhận định

- **Express.js + TypeScript (`89/100` — ưu tiên đề xuất):**
  - *Ưu điểm:* Đồng bộ ngôn ngữ với React + TS (dùng chung type/interface cho API & event); tích hợp trực tiếp Socket.IO cùng runtime Node.js; nhóm có nền JS/Node; tối giản, hợp Modular Monolith; dễ đóng gói Docker sau Nginx.
  - *Đánh đổi:* Ít áp đặt cấu trúc — phải tự thống nhất module, validation, error handling, logging và kiểm tra type definitions của middleware.
- **FastAPI (`86/100` — dự phòng sát điểm):**
  - *Ưu điểm:* Nhóm đã có kinh nghiệm Python/FastAPI; OpenAPI tự sinh, Pydantic validation, DI gọn; hợp nếu mở rộng xử lý Python/AI sau này.
  - *Đánh đổi:* Tách ngôn ngữ FE (TS) / BE (Python); cần duy trì contract qua OpenAPI/codegen; cần kiểm tra tương thích `python-socketio` với client Socket.IO v4 nếu giữ Socket.IO `[unverified]`.
- **NestJS (`76/100`):**
  - *Ưu điểm:* TypeScript-first, kiến trúc module/DI rõ ràng khi dự án lớn.
  - *Đánh đổi:* Chi phí học decorator/DI/convention cao so với nhóm 2 người và thời hạn môn học.

**Đề xuất cho `ADR-001` (`Proposed`):** **Express.js + TypeScript** (`strict: true`, Node.js nhánh LTS, Modular Monolith gồm `auth`, `users`, `conversations`, `messages`, `attachments`, `notifications`, `calls`). Giữ FastAPI làm phương án dự phòng nếu giảng viên/nhóm ưu tiên Python.

---

### 6.2. Realtime và Signaling (`RTC-01..06`, `MSG-01..02`, `MSG-09`, `CALL-01`)

#### Bảng chấm điểm

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Socket.IO** | 5 | 5 | 5 | 4 | 4 | 5 | 5 | 4 | **95** |
| **`ws` thuần** | 4 | 3 | 2 | 5 | 3 | 4 | 5 | 4 | **71** |

#### Giải thích điểm số & điểm cần hiểu đúng

- **Socket.IO (`95/100` — ưu tiên đề xuất):** Có sẵn rooms, ACK, automatic reconnection, fallback HTTP long-polling và adapter mở rộng nhiều node; khớp với [open-source-analysis.md](./open-source-analysis.md).
  - *Lưu ý kỹ thuật (`Fact` — `E-TECH-RT-01`):*
    1. Socket.IO **không phải** WebSocket thuần (client WebSocket native không kết nối thẳng được).
    2. Mặc định bảo đảm thứ tự trên kết nối nhưng giao nhận là **`at-most-once`** — reconnect không tự bù mọi tin đã lỡ.
    3. Classic **Redis Adapter** (`@socket.io/redis-adapter`) dùng Pub/Sub *fire-and-forget* và **không hỗ trợ Connection State Recovery** (`@socket.io/redis-streams-adapter` mới hỗ trợ). Do đó vẫn cần đồng bộ từ DB bằng cursor/`clientMessageId`.
    4. Dùng HTTP long-polling qua nhiều backend cần **sticky session** ở Nginx; WebSocket-only có yêu cầu khác và cần kiểm thử theo transport thực tế.
- **`ws` thuần (`71/100`):** Nhẹ, chuẩn RFC 6455, nhưng buộc nhóm tự xây toàn bộ rooms, ACK, heartbeat, reconnect, retry và multi-instance fan-out.

**Quy ước event tham chiếu (chờ chốt ở `docs/R4-architecture/api/events.md` — xem mục 6.7.2):** các nhóm sự kiện `conversation` (`join`/`leave`), `message` (`send`/`new`/`ack`/`read`), `typing` (`start`/`stop`), `presence`, và `call` (`invite`/`offer`/`answer`/`ice-candidate`/`hangup`). **Nguyên tắc bảo mật:** luôn xác thực socket và membership ở server; không tin `conversationId`/`senderId` do client tự gửi.

**Đề xuất cho `ADR-002` (`Proposed`):** **Socket.IO** cho cả chat realtime lẫn WebRTC signaling.

---

### 6.3. Database chính và thành phần hỗ trợ (`INFRA-01`, `INFRA-03`, `INFRA-08`, `MSG-03`, `SEARCH-05`)

#### Phân tách vai trò dữ liệu (không chấm chung một bảng)

- **Database chính:** lưu tài khoản, quan hệ bạn bè, hội thoại, thành viên/vai trò, lịch sử tin nhắn, metadata tệp và trạng thái đọc.
- **Redis (`INFRA-03`, `RTC-06..07`):** cache, presence có TTL, Pub/Sub cho Socket.IO Adapter, và (nếu chọn) queue BullMQ — **không** thay thế database chính.
- **SQLite phía client (`INFRA-08`):** phục vụ *Local-first* / offline cache (`SQLite WASM/OPFS` trên PWA có rủi ro quota/bị trình duyệt xóa; `SQLite` file trên Desktop Tauri bền vững hơn) — **không** dùng làm database server dùng chung cho nhiều backend.

#### Bảng chấm điểm Database chính

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **PostgreSQL** | 5 | 4 | 4 | 5 | 5 | 5 | 5 | 4 | **92** |
| **MySQL/MariaDB** | 4 | 5 | 5 | 4 | 4 | 5 | 5 | 5 | **91** |
| **MongoDB** | 4 | 3 | 3 | 4 | 3 | 4 | 5 | 4 | **72** |

#### Giải thích điểm số & xung đột với đề bài

- **PostgreSQL (`92/100`):** Khớp tốt quan hệ có cấu trúc (`user`, `friend`, `conversation`, `member`, `role`, `permission`), ACID transaction, có JSON/JSONB cho payload linh hoạt và tích hợp sẵn Full-Text Search. Nhóm có nền tảng SQL (MariaDB/SQL Server) giúp giảm chi phí học.
- **MySQL/MariaDB (`91/100`):** Chỉ kém PostgreSQL `1` điểm; lợi thế nhóm đã có kinh nghiệm MariaDB, dễ deploy. Lưu ý không mặc định MariaDB và MySQL giống nhau 100% ở mọi tính năng JSON/FTS/transaction.
- **MongoDB (`72/100`):** Linh hoạt cho message append-heavy đa loại (`text`, `image`, `file`, `system`, reaction), có text index; **nhưng** quan hệ thành viên/quyền vẫn cần thiết kế tránh embed mảng lớn và nhóm chưa nêu kinh nghiệm nổi bật với MongoDB.
  - **Cảnh báo ràng buộc (`Hard Constraint`):** Đề bài `.docx` ghi *"MongoDB (NoSQL)"* cho Message Logs, trong khi rubric `.xlsx` (#7) ghi *"SQL/MongoDB"*. Do đó **không được chốt PostgreSQL thay MongoDB trước khi xác nhận với giảng viên**.

#### Ghi chú Redis (Level 4 bắt buộc — `RTC-06..07`, `INFRA-03`)

- Ở mốc **M1 (1 backend)** có thể chưa kích hoạt Redis Adapter; nhưng ở **M2 / Level 4**, đề bài **bắt buộc** Redis Pub/Sub/Adapter và Redis Caching (tối ưu profile/danh sách bạn bè).
- **License (`E-TECH-DB-04`):** Redis `<=7.2` dùng **BSD-3-Clause**; `7.4–7.8` dùng **RSALv2/SSPLv1**; `>=8.0` dùng **RSALv2/SSPLv1/AGPLv3** (*chốt chính xác phiên bản trong [license-audit.md](./license-audit.md)*).

**Đề xuất cho `ADR-003` (`Proposed`):** Về mặt kỹ thuật thuần túy theo ma trận điểm, **PostgreSQL** đạt cao nhất (`92/100`), **MySQL/MariaDB** bám sát (`91/100`). Tuy nhiên, vì đề bài `.docx` nêu **MongoDB**, `ADR-003` phải giữ **`Proposed`** cho tới khi xác nhận với giảng viên (có chấp nhận SQL theo rubric `.xlsx` không) và hoàn tất PoC query phân trang/quyền + bài toán *Hybrid Local-first*.

---

### 6.4. Video Call — WebRTC 1-1 (`CALL-01..09`, `NOTI-04`)

Theo R1 ([project-scope.md](../R1-project-foundation/project-scope.md)), **WebRTC 1-1 Video Call là `Must Have` — Cấp độ 3**. MVP phải chứng minh tự triển khai signaling (SDP Offer/Answer, ICE Candidates), `RTCPeerConnection` và STUN/TURN. **Jitsi Meet hoặc LiveKit không được dùng để thay thế yêu cầu này.**

#### Bảng chấm điểm (tiêu chí *Phù hợp yêu cầu* chấm theo Must Have 1-1 tự làm signaling)

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN** | 5 | 3 | 2 | 5 | 3 | 5 | 4 | 3 | **76** |
| **Jitsi Meet / SFU** | 2 | 4 | 4 | 4 | 4 | 4 | 2 | 3 | **67** |
| **LiveKit / SFU** | 2 | 3 | 3 | 5 | 4 | 4 | 2 | 3 | **62** |

#### Sơ đồ signaling cơ bản & rủi ro NAT/TURN

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Yumo Signaling (Socket.IO)
    participant B as Client B
    A->>S: call invite
    S->>B: call incoming
    B->>S: call accept
    S->>A: call accepted
    A->>S: call offer (SDP)
    S->>B: call offer (SDP)
    B->>S: call answer (SDP)
    S->>A: call answer (SDP)
    A->>S: call ice-candidate
    S->>B: call ice-candidate
    B->>S: call ice-candidate
    S->>A: call ice-candidate
    Note over A,B: RTCPeerConnection thiết lập media path (P2P hoặc TURN)
```

- **Rủi ro chính:** NAT đối xứng, CGNAT, firewall doanh nghiệp hoặc chặn UDP có thể buộc dùng **TURN relay**. Public STUN **không** thay thế TURN và không có SLA production. `coturn` tự host cần mở port UDP/TCP và quản lý credential; dịch vụ TURN managed (như Metered.ca) phải xác minh quota/giá trước khi giả định 0 đồng `[unverified quota]`.
- **Mở rộng (`CALL-08..09` — mốc `M3`):** Jitsi/LiveKit/mediasoup chỉ dùng cho gọi nhóm sau khi hoàn tất MVP.

**Đề xuất cho `ADR-004` (`Proposed`):** **WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN** (tự host `coturn` hoặc dịch vụ đã xác minh quota) cho MVP; đánh giá Jitsi/LiveKit/SFU cho `M3`.

---

### 6.5. Deploy và Infrastructure (`INFRA-02`, `INFRA-04`, `INFRA-06`)

#### Bảng chấm điểm

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Docker Compose + Nginx** | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | **93** |
| **EC2 thủ công + PM2/systemd + Nginx** | 3 | 4 | 3 | 4 | 3 | 4 | 2 | 3 | **67** |
| **AWS ECS/Fargate + ALB** | 3 | 2 | 2 | 4 | 4 | 5 | 1 | 3 | **59** |

#### Nhận định & mô hình scale Level 4

- **Docker Compose + Nginx (`93/100` — ưu tiên đề xuất):** Khớp hoàn toàn yêu cầu `docker-compose up` 1 lệnh (`INFRA-04`), tận dụng kinh nghiệm nhóm, chạy 0 đồng trên máy cá nhân/LAN. *Giới hạn:* 1 host là điểm lỗi đơn (*single point of failure*), cần healthcheck, backup volume và log có kiểm soát.
- **EC2 thủ công (`67/100`):** Dễ lệch môi trường giữa máy dev và server, chi phí không mặc định 0 đồng.
- **AWS ECS/Fargate + ALB (`59/100`):** Quá nặng về mạng/IAM/chi phí so với MVP 2 người không nhập thẻ.

```mermaid
flowchart TD
    C["React PWA / Browser"] --> N["Nginx Reverse Proxy"]
    N --> B1["Backend 1 (Express + Socket.IO)"]
    N --> B2["Backend 2 (Express + Socket.IO)"]
    B1 <--> R["Redis Pub/Sub / Adapter (Level 4)"]
    B2 <--> R
    B1 --> DB[("Primary Database")]
    B2 --> DB
```

*Lưu ý:* Không expose Redis/DB ra Internet; kiểm thử `ip_hash` / sticky session khi có HTTP long-polling và hành vi reconnect khi 1 container bị dừng.

**Đề xuất cho `ADR-005` (`Proposed`):** **Docker Compose + Nginx** trên 1 host (khởi đầu 1 backend, mở rộng ≥2 backend kèm Redis Adapter để chứng minh Level 4).

---

### 6.6. Lưu trữ tệp — lớp bổ sung (`MEDIA-01..03`, `MEDIA-07`, `MEDIA-09`)

> **Đối chiếu chéo với [open-source-analysis.md](./open-source-analysis.md):** Trong [open-source-analysis.md](./open-source-analysis.md) (mục `6.1.4` & `6.4.3`), khảo sát nhấn mạnh mẫu thiết kế **tách metadata khỏi dữ liệu nhị phân** và ưu tiên **lớp abstraction chuẩn S3** khi mở rộng nhiều backend (kèm ghi chú dùng `Multer` + lưu cục bộ cho quy mô nhỏ, và **không mặc định chốt MinIO** do đã archive). Kết luận dưới đây **nhất quán** với lộ trình đó: chọn **Local disk + Docker volume cho MVP 1 host** (khớp `85/100` và 0 đồng), đồng thời giữ interface `storageProvider`/`storageKey` để có thể nâng cấp sang S3-compatible storage còn được duy trì khi scale nhiều backend.

#### Bảng chấm điểm

| Ứng viên | Phù hợp (25) | Nhóm (20) | Đơn giản (15) | Hiệu năng (10) | Bảo trì (10) | Tài liệu (10) | Chi phí (5) | Deploy (5) | **Tổng /100** |
| :--- |---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Local disk + Docker volume** | 4 | 5 | 5 | 3 | 3 | 4 | 5 | 5 | **85** |
| **AWS S3** | 4 | 3 | 4 | 5 | 5 | 5 | 2 | 3 | **79** |
| **MinIO Community** | 4 | 3 | 3 | 4 | 2 | 4 | 5 | 4 | **70** |

#### Giải thích & lưu ý

- **Local disk + Docker volume (`85/100` — ưu tiên MVP):** Đơn giản, 0 đồng, đủ cho 1 host (`MEDIA-07`). Bắt buộc mount Docker volume (không ghi vào container layer tạm) và tách metadata file trong DB. Khi chạy ≥2 backend trên cùng 1 host Docker Compose, có thể mount chung volume để kiểm chứng Level 4; nếu tách nhiều host thì cần chuyển sang object storage dùng chung.
- **AWS S3 (`79/100`):** Hỗ trợ *presigned URL* offload băng thông, nhưng chi phí storage/request/transfer phụ thuộc region & mức dùng (`E-TECH-STO-01`) — không mặc định đạt ràng buộc 0 đồng / không nhập thẻ.
- **MinIO Community (`70/100`):** S3-compatible và tự host được, nhưng `minio/minio` đã **archive read-only ngày `2026-04-25`** (`E-TECH-STO-02`), ngừng duy trì bảo mật và dùng **GNU AGPLv3**. Không chọn làm dependency mặc định trước khi đánh giá lại trong [license-audit.md](./license-audit.md) và khảo sát giải pháp thay thế còn bảo trì (ví dụ *SeaweedFS*, *Garage*, *RustFS* `[unverified — chưa chấm điểm trong tài liệu này]`).

**Đề xuất cho `ADR-006` (`Proposed`):** **Local disk + Docker volume** kèm abstraction `storageProvider`/`storageKey` cho MVP; đánh giá S3-compatible storage còn bảo trì khi scale nhiều host.

---

### 6.7. Đối chiếu Feature Catalog R1 & các điểm chênh cần thống nhất

#### 6.7.1. Phân loại các hạng mục chưa đưa vào MVP (đối chiếu `feature-catalog.md` `v1.2.1`)

Khác với giả định chung trong bản nháp ban đầu, [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`) phân tầng các hạng mục mở rộng như sau — nên **trì hoãn theo thứ tự mốc** (`M3`/`M4`) để bảo vệ chất lượng Core Level 1–4 ở `M1`/`M2`:

| Hạng mục | Phân loại trong R1 (`v1.2.1`) | Ghi chú đánh giá |
| :--- | :--- | :--- |
| **Tauri + Rust Desktop** | Nền tảng client mở rộng (`M3`) | Ngoài phạm vi MVP web/PWA môn học |
| **Gọi nhóm / SFU (`CALL-08..09`)** | `Must` ở mốc **`M3`** | Không chặn nộp môn học (`M1`/`M2`); giữ Jitsi/LiveKit/mediasoup cho mở rộng |
| **Drive Backup (`MEDIA-06`), Local-first (`INFRA-08`)** | `Must` ở mốc **`M3`** | Nghiên cứu khả thi riêng trong [feasibility-study.md](./feasibility-study.md) |
| **E2EE Secret Chat (`PRIV-07`), Device Drop (`MEDIA-10`), AI Local (`AI-01`)** | `Could` (`M3` / `M4`) | Riêng Auth/Security/E2EE/Passkey **không chấm điểm ở tài liệu này** (tách sang `feasibility-study.md` và `docs/R4-architecture/security.md`) |
| **Plugin / Automation / Mini Apps (`AI-02..04`)** | `Won't` (`M4`) | Ngoài phạm vi v1.0 |

#### 6.7.2. Mâu thuẫn & điểm chênh cần nhóm chốt trước khi khóa ADR

| STT | Vấn đề | Nguồn A | Nguồn B | Hướng xử lý đề xuất |
|---:| :--- | :--- | :--- | :--- |
| 1 | **Primary DB: MongoDB vs SQL** | Đề bài `.docx` & R1 (`INFRA-01`, `MSG-03`): nêu **MongoDB** | Điểm kỹ thuật mục 6.3: **PostgreSQL (`92`)**, **MariaDB (`91`)**, MongoDB (`72`); rubric `.xlsx` #7 ghi *"SQL/MongoDB"* | **Hỏi xác nhận giảng viên** trước khi duyệt `ADR-003`. |
| 2 | **Message Queue / BullMQ (`INFRA-05`)** | Đề bài `.docx`: *Optional* ở Level 4; bản nháp này đề nghị trì hoãn nếu chưa cần | R1 [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`): `INFRA-05` đang đặt **`Must` (`M2`)** | Thống nhất lại mức ưu tiên `INFRA-05` qua Issue `type::scope-change` (nếu đổi) hoặc lên kế hoạch BullMQ tối giản ở `M2`. |
| 3 | **Quy ước event realtime** | [yumo-research-3w.html](../references/yumo-research-3w.html): dấu chấm (`message.send`) | Mục 6.2 & [open-source-analysis.md](./open-source-analysis.md): dấu hai chấm (`message:send`) | Chốt **1 chuẩn duy nhất** trong `docs/R4-architecture/api/events.md`. |
| 4 | **Vai trò storage server vs `MEDIA-09` (`Won't`)** | R1: `MEDIA-09` (kho media dài hạn phía Yumo) là **`Won't`** | Mục 6.6: dùng Docker volume cho chia sẻ file | Ghi rõ Docker volume phục vụ **`MEDIA-07`** (truyền nhận tệp/lưu tạm theo chính sách), tách khỏi `MEDIA-06` (*Drive Backup*). |

---

## 7. Giới hạn nghiên cứu (Limitations)

1. **Điểm số mang tính tương đối:** Phản ánh bối cảnh nhóm 2 người, kinh nghiệm đã kê khai và mục tiêu 0 đồng — **không** phải benchmark tốc độ hay độ trễ thực tế.
2. **Chưa đo thực nghiệm:** Chưa chạy kiểm thử tải Express vs FastAPI, query PostgreSQL vs MariaDB vs MongoDB, WebRTC qua NAT thật hay CORS/sticky session qua Nginx (chuyển sang PoC R6).
3. **Thông tin giá/trạng thái thay đổi theo thời gian:** Chính sách giá AWS S3, quota dịch vụ TURN bên thứ ba (`[unverified quota]`) và các fork thay thế MinIO cần kiểm tra lại trước khi triển khai/xuất bản lên `main`.
4. **Chưa bao phủ lớp bảo mật & giấy phép chi tiết:** Tách sang [feasibility-study.md](./feasibility-study.md), [license-audit.md](./license-audit.md) và `docs/R4-architecture/security.md`.

---

## 8. Kết luận (Conclusion)

| Lớp | Phương án điểm cao nhất | Điểm | ADR dự kiến (`Proposed`) | Kết luận |
| :--- | :--- |---:| :--- | :--- |
| **Backend / API** | Express.js + TypeScript | **89** | `ADR-001-backend-framework` | Ưu tiên nhờ đồng bộ FE/TS + Socket.IO; FastAPI (`86`) là dự phòng sát điểm. |
| **Realtime & Signaling** | Socket.IO | **95** | `ADR-002-realtime-protocol` | Chọn cho chat & signaling; vẫn phải tự xây đồng bộ cursor/idempotency. |
| **Database chính** | PostgreSQL | **92** | `ADR-003-primary-database` | Cao điểm nhất về kỹ thuật; MariaDB (`91`) sát điểm; **phải xác nhận MongoDB vs SQL với GV**. |
| **Video Call MVP** | WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN | **76** | `ADR-004-video-call-architecture` | Bắt buộc theo `CALL` Level 3; không thay bằng SFU. |
| **Deploy & Hạ tầng** | Docker Compose + Nginx | **93** | `ADR-005-deployment-infra` | Phù hợp nhất với kỹ năng, 1 lệnh `up` và mục tiêu self-host 0 đồng. |
| **File Storage** | Local disk + Docker volume | **85** | `ADR-006-file-storage-strategy` | Đủ cho MVP 1 host; giữ abstraction `storageProvider`/`storageKey` để mở rộng sau. |

*Thành phần bổ trợ (không chấm chung):* **Redis** bắt buộc từ Level 4/M2 cho Pub/Sub Adapter & Cache (`RTC-06..07`, `INFRA-03`); **SQLite** chỉ dùng cho lớp *Local-first* phía client (`INFRA-08`, `M3`); **Auth/Security** tách sang [feasibility-study.md](./feasibility-study.md) và `docs/R4-architecture/security.md`.

### Sơ đồ stack đề xuất tổng hợp (`Proposal` — chưa phải ADR `Accepted`)

```mermaid
flowchart TD
    U["React + TypeScript + Vite PWA"] <-->|HTTPS + Socket.IO| N["Nginx Reverse Proxy"]
    N --> E["Express + TypeScript (BE 1)"]
    N -.->|Level 4 / multi-instance| E2["Express + TypeScript (BE 2)"]
    E --> P[("Primary DB (ADR-003: Proposed)")]
    E2 --> P
    E -.->|Level 4: Pub/Sub, Cache, Presence| R[("Redis")]
    E2 -.->|Level 4| R
    E --> F[("Local Docker Volume (MVP)")]
    E <-->|Signaling: SDP / ICE| W["WebRTC 1-1 P2P"]
    W <-->|Media P2P hoặc TURN relay| PEER["Peer 1 <-> Peer 2"]
    T["STUN / TURN (coturn hoặc dịch vụ đã xác minh)"] --- W
```

---

## 9. Đề xuất chuyển tiếp (Recommendation)

### 9.1. Danh sách ADR dự kiến lập tại `docs/decisions/` (tất cả ở trạng thái `Proposed`)

> Hiện [docs/decisions/README.md](../decisions/README.md) chưa có file ADR nào. Nhóm **chỉ** tạo và chuyển `Accepted` sau khi xác nhận *hard constraint* và hoàn tất PoC liên quan ở R6 (theo [decision-management.md](../R0-foundation/decision-management.md)):

1. `ADR-001-backend-framework.md` — Express.js + TypeScript (dự phòng: FastAPI).
2. `ADR-002-realtime-protocol.md` — Socket.IO + Redis Adapter (so sánh Pub/Sub vs Streams Adapter).
3. `ADR-003-primary-database.md` — PostgreSQL vs MySQL/MariaDB vs MongoDB *(+ phương án Hybrid Local-first `INFRA-08`)*.
4. `ADR-004-video-call-architecture.md` — WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN (mở rộng SFU ở `M3`).
5. `ADR-005-deployment-infra.md` — Docker Compose + Nginx (1 host, ≥2 replicas ở Level 4).
6. `ADR-006-file-storage-strategy.md` — Local disk + Docker volume cho MVP, abstraction S3-compatible cho mở rộng (đối chiếu [open-source-analysis.md](./open-source-analysis.md) & [license-audit.md](./license-audit.md)).

### 9.2. Điều kiện xác nhận trước khi khóa stack

- [ ] Xác nhận với giảng viên: bắt buộc **MongoDB** hay chấp nhận **PostgreSQL/MariaDB** (rubric #7 ghi *"SQL/MongoDB"*).
- [ ] Xác nhận `INFRA-05` (*Message Queue / BullMQ*): giữ `Must` ở `M2` theo `feature-catalog.md` hay chuyển về *Optional* như `.docx`.
- [ ] Chốt quy ước đặt tên event (`domain.action` vs `domain:action`) cho `docs/R4-architecture/api/events.md`.
- [ ] Xác định môi trường demo thực tế (máy nhóm / LAN / máy trường) và vị trí đặt TURN server đảm bảo 0 đồng.
- [ ] Hoàn tất kiểm tra version/license Redis, MinIO và các gói phụ thuộc trong [license-audit.md](./license-audit.md).
- [ ] **Kiểm tra lại URL `MinIO Community repository` và `AWS S3 — Pricing` trước khi khóa bản xuất bản lên `main`.**

### 9.3. Kế hoạch kiểm chứng PoC chuyển sang R6 (`docs/R6-validation/`)

| Ưu tiên | Hạng mục PoC | Rủi ro | PoC cần chạy & tiêu chí đạt sơ bộ |
| :---: | :--- | :--- | :--- |
| **P0** | WebRTC 1-1 qua NAT/Firewall + `coturn` | P2P thất bại sau NAT đối xứng; TURN sai port/credential | Gọi giữa 2 mạng khác nhau (Wi-Fi/4G); test STUN rồi `coturn` relay; log candidate pair & băng thông |
| **P0** | Socket.IO message flow, ACK, reconnect & auth room | User join room trái phép; mất/trùng tin khi reconnect | Thử join trái quyền (bị chặn); ngắt mạng rồi gửi lại cùng `clientMessageId` (không duplicate, đồng bộ đủ bằng cursor) |
| **P1** | Database (PostgreSQL vs MariaDB vs MongoDB) | Truy vấn phân trang/membership/search chậm hoặc phức tạp | Seed dữ liệu mẫu; đo kế hoạch truy vấn cho list hội thoại, phân trang lịch sử, quyền nhóm & search |
| **P1** | Docker Compose + Nginx (1 → 2 backend) | Lệch config WS upgrade/sticky session; recreate mất dữ liệu | Chạy `docker-compose up` 1 lệnh; kiểm tra volume bền vững khi recreate container |
| **P1** | File upload (Local volume → presigned URL) | Mất file khi restart; lỗi CORS/expiry trên S3-compatible | Upload/tải ảnh & PDF từ local volume trước; presigned URL là bước mở rộng sau |
| **P2** | Socket.IO Redis Adapter + Nginx (`Level 4`) | Broadcast lạc instance; CSR không hoạt động trên Pub/Sub adapter | Client A ở BE1 gửi tin Client B ở BE2; kiểm chứng broadcast 2 chiều, sticky session & fallback reconnect |
| **P2** | Ràng buộc 0 đồng / không nhập thẻ | Dịch vụ ngoài (TURN/S3/EC2) phát sinh phí | Chạy thử toàn bộ luồng demo self-host trên máy nhóm không cần nhập thẻ |

---

## 10. Checklist Quality Gate (`R0-QG-01`)

- [x] Mục đích rõ ràng (mục 1–2).
- [x] Có phạm vi bao gồm & không bao gồm (đã giải thích lý do tách Auth/Security ở mục 3).
- [x] Có nguồn tham khảo chính thức kèm URL, phiên bản/mốc và ngày truy cập `2027-01-02` (mục 5).
- [x] Công thức & toàn bộ 6 bảng chấm điểm (16 ứng viên) đã kiểm tra khớp toán học.
- [x] Đã đối chiếu chéo với [open-source-analysis.md](./open-source-analysis.md) về File Storage & Socket.IO CSR.
- [x] Đã sửa thông tin ràng buộc môn học theo đúng `.docx` & `.xlsx` trong repo và ghi nhận 4 điểm chênh R1 (mục 4.2, 6.7.2).
- [x] Có mã ADR dự kiến (`ADR-001`..`ADR-006`, trạng thái `Proposed`) nối sang `docs/decisions/`.
- [x] Có Owner & Reviewer rõ trong metadata header.
- [ ] **Chờ Owner xác nhận, đối chiếu lại `MinIO`/`AWS S3 Pricing` trước khi publish `main`, đồng bộ `E-TECH-*` sang [research-references.md](./research-references.md) và Reviewer kiểm duyệt chéo.**

---

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.2.0` | `2027-01-02` | Nguyễn Văn Tài *(chuẩn hóa theo R0 & nhận xét review với hỗ trợ AI)* | Chuẩn hóa theo `R0-DOC-01` (metadata header, 1 H1, link tương đối, LF/UTF-8), `R0-RES-01` (9 mục bắt buộc, mã `E-TECH-*` kèm ngày truy cập `2027-01-02`); bổ sung đối chiếu File Storage với `open-source-analysis.md`, ghi chú tách lớp Auth/Security, mã `ADR-001..006` dự kiến (`Proposed`), hiệu chỉnh mục ràng buộc môn học theo `.docx`/`.xlsx` trong R1 và đồng bộ ghi nhận `INFRA-05`/Redis Level 4/`M3` với `feature-catalog.md` `v1.2.1`. |
| `0.1.0` | `2027-01-02` | Nguyễn Văn Tài | Bản nháp chấm điểm công nghệ 6 lớp đầu vào. |
