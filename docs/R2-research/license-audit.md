# Yumo — Kiểm toán giấy phép phần mềm (License Audit)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R2-LIC-01` |
| Trạng thái | `Draft` *(chuẩn hóa theo chuẩn R0 & góp ý review — chờ Nguyễn Văn Tài xác nhận & đính kèm link PR/commit gửi Trần Ngọc Tấn kiểm duyệt chéo)* |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2027-01-02` |
| Cập nhật gần nhất | `2027-01-02` |
| Owner | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Reviewer | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Link PR / Commit gửi duyệt | *`TBD` — đính kèm khi mở PR từ nhánh `Research`* |
| Nguồn tham chiếu | [governance.md](../R0-foundation/governance.md), [research-methodology.md](../R0-foundation/research-methodology.md), [documentation-standard.md](../R0-foundation/documentation-standard.md), [quality-gates.md](../R0-foundation/quality-gates.md), [open-source-analysis.md](./open-source-analysis.md), [technology-evaluation.md](./technology-evaluation.md), [feasibility-study.md](./feasibility-study.md), [research-references.md](./research-references.md), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) |

> **Lưu ý pháp lý & phạm vi:** Đây là **kiểm kê kỹ thuật sơ bộ**, **không phải ý kiến tư vấn pháp lý**, và chưa đọc `package.json`, lockfile (`package-lock.json` / `pnpm-lock.yaml` / `Cargo.lock`) hay Docker image digest thực tế (vì repo đang ở giai đoạn Research, chưa khởi tạo mã nguồn ứng dụng). Mọi kết luận phải được audit lại ở **Vòng 2** ngay khi có lockfile và `docker-compose.yml` đầu tiên ở R4/R6.

---

## 1. Câu hỏi nghiên cứu (Research Question)

1. Các công nghệ nền tảng, thư viện bổ trợ và ứng viên thay thế đang được xem xét cho **Yumo** sử dụng giấy phép (*license*) nào và có ràng buộc copyleft / *source-available* / bảo trì nào cần lưu ý cho đồ án lẫn khả năng thương mại hóa về sau?
2. Hạng mục nào chỉ là chuẩn/API web hoặc dịch vụ *hosted* (không thể gán license OSS chung), cần tách sang kiểm tra *Terms of Service* hoặc chốt package cụ thể?
3. Nhóm cần thực hiện quy trình tuân thủ nào (pin version, SBOM, `THIRD_PARTY_NOTICES.md`, thời điểm trigger Audit Vòng 2) trước khi nộp đồ án (`12/03/2027`)?

---

## 2. Mục tiêu nghiên cứu (Objective)

- Kiểm kê license của **3 nhóm thành phần**: (1) Stack dự kiến & nền tảng, (2) WebRTC / media / upload, (3) Test, CI & ứng viên thay thế (bao gồm `Valkey` và các gói ứng viên JS/TS chưa chốt lockfile).
- Tách bạch rõ các chuẩn/API/dịch vụ chưa thể gán license OSS chung.
- Phân tích sâu **3 rủi ro trọng yếu**: `MongoDB` (`SSPL-1.0`), `Redis` (đổi license theo phiên bản), và `MinIO` (`AGPL-3.0-only` + repo archive).
- Đồng bộ khuyến nghị đầu vào cho R4/ADR với [technology-evaluation.md](./technology-evaluation.md) (**PostgreSQL** đứng đầu lớp DB chính; **Express.js + TypeScript** cho Backend) và quy định không tạo `LICENSE` cho đồ án hiện tại trong [governance.md](../R0-foundation/governance.md).

---

## 3. Phạm vi nghiên cứu (Scope)

- **Bao gồm:** Kiểm kê license sơ bộ theo tài liệu/repository chính thức của các thành phần trong [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [open-source-analysis.md](./open-source-analysis.md), [technology-evaluation.md](./technology-evaluation.md) và [feasibility-study.md](./feasibility-study.md).
- **Không bao gồm:** Audit *transitive dependencies* từ lockfile/container image thực tế (thuộc **Audit Vòng 2 ở R4/R6**); đánh giá điều khoản dịch vụ chi tiết (ToS) của từng nhà cung cấp cloud/SaaS; tư vấn pháp lý chính thức.

---

## 4. Phương pháp nghiên cứu và quy ước đặt tên license (Methodology)

- **Ưu tiên nguồn bậc 1:** Trang `LICENSE` / legal chính thức của từng dự án tại ngày truy cập **`2027-01-02`**.
- **Chuẩn hóa cách viết tên license theo SPDX xuyên suốt tài liệu:**
  - `SSPL-1.0` *(còn gọi là SSPLv1)* — *source-available*, không phải OSI Open Source.
  - `AGPL-3.0-only` / `AGPL-3.0` — copyleft mạnh có điều khoản tương tác mạng.
  - `GPL-2.0-only` / `GPL-2.0` — copyleft.
  - `RSALv2` — *Redis Source Available License v2*, không phải OSI Open Source.
  - `BSD-3-Clause`, `BSD-2-Clause`, `Apache-2.0`, `MIT`, `ISC`, `PostgreSQL` — *permissive*.
- Cột **Thương mại hóa sau này?** chỉ đánh giá quyền sử dụng phần mềm theo giấy phép OSS/source-available; **không** thay thế việc rà soát ToS cloud, nhãn hiệu (*trademark*), bằng sáng chế hay quy định bảo vệ dữ liệu.
- Lưu ý đối với liên kết GitHub (`blob/master` vs `blob/main`): các nhánh đã kiểm tra (`expressjs/express` dùng `master`, `socketio/socket.io` dùng `main`, `coturn/coturn` dùng `master`) vẫn cần **rà soát lại trước khi xuất bản lên `main`**.

---

## 5. Bằng chứng và nguồn tham khảo (Evidence)

Các mã `E-LIC-*` dùng để đồng bộ sang mục **Phần B** của [research-references.md](./research-references.md).

### 5.1. Database, Cache và Storage

| Evidence ID | Đối tượng | Nguồn tham khảo & Phiên bản | Ngày truy cập | License / Trạng thái chính |
| :--- | :--- | :--- | :---: | :--- |
| `E-LIC-DB-01` | PostgreSQL | [PostgreSQL License](https://www.postgresql.org/about/licence/) — Phiên bản: current | `2027-01-02` | `PostgreSQL` (*permissive*, BSD/MIT-like) |
| `E-LIC-DB-02` | MongoDB | [Community Edition Licensing](https://www.mongodb.com/legal/licensing/community-edition) · [SSPL FAQ](https://www.mongodb.com/legal/licensing/server-side-public-license/faq) · [SSPL-1.0 text](https://www.mongodb.com/legal/licensing/server-side-public-license) — Phiên bản: sau `2018-10-16` | `2027-01-02` | `SSPL-1.0` (*driver Node.js: `Apache-2.0`*) |
| `E-LIC-DB-03` | MariaDB | [MariaDB Licensing FAQ](https://mariadb.com/docs/general-resources/community/community/faq/licensing-questions/licensing-faq) · [Server GitHub](https://github.com/MariaDB/server) — Phiên bản: latest | `2027-01-02` | `GPL-2.0-only` |
| `E-LIC-DB-04` | MySQL | [MySQL 8.4 Reference Manual — GPL License](https://dev.mysql.com/doc/refman/8.4/en/gpl-license.html) — Phiên bản: `8.4` | `2027-01-02` | `GPL-2.0` (*dual licensing* với bản thương mại Oracle; *Universal FOSS Exception* cho client libs) |
| `E-LIC-DB-05` | Redis | [Redis Licensing Overview](https://redis.io/legal/licenses/) — Phiên bản: `<=7.2` / `7.4–7.8` / `>=8.0` | `2027-01-02` | `BSD-3-Clause` (`<=7.2`) · `RSALv2 OR SSPL-1.0` (`7.4–7.8`) · `RSALv2 OR SSPL-1.0 OR AGPL-3.0` (`>=8.0`) |
| `E-LIC-DB-06` | Valkey | [Valkey GitHub](https://github.com/valkey-io/valkey) — Phiên bản: latest | `2027-01-02` | `BSD-3-Clause` |
| `E-LIC-DB-07` | SQLite | [SQLite Copyright](https://www.sqlite.org/copyright.html) — Phiên bản: current | `2027-01-02` | `Public Domain` |
| `E-LIC-STO-01` | MinIO | [MinIO GitHub (`minio/minio`)](https://github.com/minio/minio) — Phiên bản: archived | `2027-01-02` | `AGPL-3.0` — **archived read-only `2026-04-25`**, kiểm tra lại trước khi xuất bản `main` |

### 5.2. Frontend, Backend, Hạ tầng, Video & Testing

| Evidence ID | Nhóm | Nguồn tham khảo *(xác minh lại nhánh `master`/`main` trước khi lên `main`)* | Ngày truy cập | License chính |
| :--- | :--- | :--- | :---: | :--- |
| `E-LIC-APP-01` | Frontend / Build | [React LICENSE (`main`)](https://github.com/facebook/react/blob/main/LICENSE) · [TypeScript LICENSE (`main`)](https://github.com/microsoft/TypeScript/blob/main/LICENSE) · [Vite LICENSE (`main`)](https://github.com/vitejs/vite/blob/main/LICENSE) | `2027-01-02` | `MIT` (React, Vite) · `Apache-2.0` (TypeScript) |
| `E-LIC-APP-02` | Backend / Realtime | [Express LICENSE (`master`)](https://github.com/expressjs/express/blob/master/LICENSE) · [Socket.IO LICENSE (`main`)](https://github.com/socketio/socket.io/blob/main/LICENSE) · [`ws` LICENSE (`master`)](https://github.com/websockets/ws/blob/master/LICENSE) · [BullMQ](https://bullmq.io/about/) | `2027-01-02` | `MIT` |
| `E-LIC-APP-03` | Thay thế BE / DB Client / Validate | [FastAPI (`master`)](https://github.com/fastapi/fastapi/blob/master/LICENSE) · [NestJS (`master`)](https://github.com/nestjs/nest/blob/master/LICENSE) · [ioredis (`main`)](https://github.com/redis/ioredis/blob/main/LICENSE) · [`pg` npm](https://www.npmjs.com/package/pg) · [`zod` GitHub](https://github.com/colinhacks/zod) · [`prisma` GitHub](https://github.com/prisma/prisma) · [`typeorm` npm](https://www.npmjs.com/package/typeorm) · [`joi` npm](https://www.npmjs.com/package/joi) | `2027-01-02` | `MIT` (FastAPI, NestJS, ioredis, `pg`, `zod`, `typeorm`) · `Apache-2.0` (`prisma`) · `BSD-3-Clause` (`joi`) |
| `E-LIC-INF-01` | Hạ tầng / Desktop / CI | [Docker Compose (`main`)](https://github.com/docker/compose/blob/main/LICENSE) · [NGINX](https://nginx.org/en/) · [Tauri Architecture](https://tauri.app/concept/architecture/) · [GitLab Runner (`main`)](https://gitlab.com/gitlab-org/gitlab-runner/-/blob/main/LICENSE) | `2027-01-02` | `Apache-2.0` (Compose) · `BSD-2-Clause` (NGINX) · `MIT OR Apache-2.0` (Tauri/Rust) · `MIT` (Runner) |
| `E-LIC-MED-01` | Video / Upload | [coturn (`master`)](https://github.com/coturn/coturn/blob/master/LICENSE) · [Jitsi Meet (`master`)](https://github.com/jitsi/jitsi-meet/blob/master/LICENSE) · [LiveKit (`main`)](https://github.com/livekit/livekit/blob/main/LICENSE) · [mediasoup](https://mediasoup.org/license/) · [Multer (`main`)](https://github.com/expressjs/multer/blob/main/LICENSE) · [AWS SDK JS v3 (`main`)](https://github.com/aws/aws-sdk-js-v3/blob/main/LICENSE) | `2027-01-02` | `BSD-3-Clause` (coturn) · `Apache-2.0` (Jitsi, LiveKit, AWS SDK) · `ISC` (mediasoup) · `MIT` (Multer) |
| `E-LIC-TST-01` | Testing | [Vitest (`main`)](https://github.com/vitest-dev/vitest/blob/main/LICENSE) · [Playwright (`main`)](https://github.com/microsoft/playwright/blob/main/LICENSE) | `2027-01-02` | `MIT` (Vitest) · `Apache-2.0` (Playwright) |

---

## 6. Kết quả kiểm toán (Findings)

### 6.1. Tóm tắt nhanh

1. Phần lớn framework và thư viện ứng dụng dự kiến (React, Vite, Express, Socket.IO, BullMQ, Vitest, Multer) dùng `MIT`; `TypeScript`, `Docker Compose`, `Playwright`, `AWS SDK JS v3` dùng `Apache-2.0` — thuận lợi cho đồ án và thương mại hóa nếu giữ đúng notice bắt buộc.
2. **PostgreSQL (`PostgreSQL License` — permissive)** là lựa chọn ít vướng *copyleft*/`SSPL-1.0` nhất và khớp điểm cao nhất (`92/100`) tại [technology-evaluation.md](./technology-evaluation.md); **MongoDB Community Server** dùng **`SSPL-1.0`** (*source-available*, không phải OSI Open Source), còn driver MongoDB là `Apache-2.0`.
3. **Redis thay đổi license theo phiên bản** (`<=7.2.x`: `BSD-3-Clause`; `7.4–7.8`: `RSALv2 OR SSPL-1.0`; `>=8.0`: `RSALv2 OR SSPL-1.0 OR AGPL-3.0`) — bắt buộc pin phiên bản. **Valkey (`BSD-3-Clause`)** là ứng viên permissive thay thế cần kiểm tra tương thích.
4. **MinIO Server (`AGPL-3.0`)** đã bị **archive read-only ngày `2026-04-25`** — không khuyến nghị chọn mới cho Yumo.
5. Các chuẩn/API web (`WebRTC`, `WebAuthn`, `PWA`, `OPFS`, `IndexedDB`, `JWT`, `TOTP`, `VAPID`) **không phải** package OSS độc lập; chỉ audit được sau khi chốt implementation/library cụ thể.

### 6.2. Bảng audit — stack dự kiến và thành phần nền tảng

| Thư viện / dự án | Vai trò trong Yumo | License (SPDX) | Dùng cho đồ án? | Thương mại hóa sau này? | Nghĩa vụ chính |
| :--- | :--- | :--- | :---: | :---: | :--- |
| React | UI web | `MIT` | Có | Có | Giữ copyright notice và nội dung license. |
| TypeScript | Ngôn ngữ / compiler | `Apache-2.0` | Có | Có | Giữ `LICENSE`, copyright, `NOTICE` (nếu có); đánh dấu sửa đổi; tuân thủ điều khoản patent. |
| Vite | Build tool frontend | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| PWA / Service Worker / OPFS / IndexedDB | Web platform API | *Không phải package OSS* | Có | Có | Kiểm tra riêng license thư viện polyfill/plugin nếu thêm. |
| Tauri *(mở rộng `M3`)* | Desktop wrapper | `MIT OR Apache-2.0` | Có | Có | Tuân thủ 1 trong 2 license; audit riêng plugins/crates phụ thuộc. |
| Rust toolchain *(nếu dùng Tauri)* | Ngôn ngữ / compiler | `MIT OR Apache-2.0` | Có | Có | Giữ notice thành phần phân phối; audit riêng crates. |
| Express.js | Backend HTTP API | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| Socket.IO | Realtime + WebRTC signaling | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| `ws` *(ứng viên thay Socket.IO)* | WebSocket thuần Node.js | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| PostgreSQL *(ưu tiên tại `technology-evaluation.md`)* | Database chính đề xuất | `PostgreSQL` | Có | Có | Permissive (BSD/MIT-like); giữ copyright notice, đoạn cấp phép và disclaimer. |
| MongoDB Community Server *(nêu trong `.docx` & HTML tham khảo)* | Database chính thay thế | `SSPL-1.0` | Có (có điều kiện) | Có (cần hiểu giới hạn) | Không phải OSI Open Source. Giữ `LICENSE`/copyright; xem Section 13 nếu cung cấp DB-as-a-Service. |
| MongoDB Node.js Driver | Kết nối backend ↔ MongoDB | `Apache-2.0` | Có | Có | Tách biệt khỏi license Server; giữ `LICENSE`/`NOTICE`. |
| Redis `<=7.2.x` | Cache / Pub-Sub / Adapter | `BSD-3-Clause` | Có | Có | Giữ copyright, điều kiện và disclaimer; lưu ý vòng đời bảo mật nhánh cũ. |
| Redis `7.4–7.8` | Cache / Pub-Sub / Adapter | `RSALv2 OR SSPL-1.0` | Có (có điều kiện) | Có (hạn chế) | *Source-available*, hạn chế cung cấp managed Redis service. |
| Redis `>=8.0` | Cache / Pub-Sub / Adapter | `RSALv2 OR SSPL-1.0 OR AGPL-3.0` | Có (chọn rõ 1) | Có (theo license đã chọn) | Ghi rõ license chọn trong hồ sơ triển khai (`AGPL-3.0` là OSI nhưng có copyleft mạng). |
| SQLite | Lưu cục bộ / FTS5 (`M3`) | `Public Domain` | Có | Có | Core là public domain; extension/build bổ sung có thể có license riêng. |
| Docker Compose | Orchestration local/deploy | `Apache-2.0` | Có | Có | Phân biệt source Compose với điều khoản sản phẩm Docker Desktop. |
| NGINX Open Source | Reverse proxy / LB | `BSD-2-Clause` | Có | Có | Không dùng tên tác giả làm endorsement; phân biệt với NGINX Plus. |
| BullMQ *(nếu bật `INFRA-05`)* | Background jobs / queue | `MIT` | Có | Có | BullMQ Pro/Dashboard thương mại có license riêng. |
| MinIO Server | S3-compatible object storage | `AGPL-3.0` | Có (cần đánh giá) | Có (điều kiện copyleft) | **Archived `2026-04-25`, read-only, ngừng duy trì** — không khuyến nghị chọn mới. |
| Local disk storage | Lưu file trên ổ đĩa / Docker volume | *Mã do nhóm tự viết* | Có | Có | Không có license bên thứ ba nếu hoàn toàn do nhóm viết. |

### 6.3. Bảng audit — WebRTC, media và upload file

| Thư viện / dự án | Vai trò | License (SPDX) | Dùng cho đồ án? | Thương mại hóa sau này? | Nghĩa vụ & lưu ý chính |
| :--- | :--- | :--- | :---: | :---: | :--- |
| WebRTC API (trình duyệt) | Media P2P 1-1 (`Must`, L3) | *Chuẩn/API web* | Có | Có | Không có LICENSE package; nếu nhúng binary/SDK WebRTC riêng thì audit riêng. |
| `coturn` | TURN/STUN server tự host | `BSD-3-Clause` *(kiểm tra `LICENSE` của release cụ thể)* | Có | Có | Giữ copyright & 3 điều kiện; khi self-host **bắt buộc kiểm tra cơ chế STUN/TURN credentials & relay policy** (chống open-relay/lạm dụng băng thông). |
| LiveKit Server *(mở rộng `M3`)* | SFU / media server | `Apache-2.0` | Có | Có | Audit riêng SDK/plugin; không thay WebRTC 1-1 MVP. |
| Jitsi Meet *(mở rộng `M3`)* | Hệ thống hội nghị SFU | `Apache-2.0` | Có | Có | Audit từng thành phần Jitsi khác trong deployment; không thay WebRTC 1-1 MVP. |
| `mediasoup` *(mở rộng `M3`)* | SFU WebRTC | `ISC` | Có | Có | Giữ copyright notice và nội dung license. |
| Multer | Multipart upload middleware | `MIT` | Có | Có | Kiểm tra transitive dependencies trong lockfile ở Audit Vòng 2. |
| AWS SDK for JS v3 | S3 client / presigned URL | `Apache-2.0` | Có | Có | SDK OSS không đồng nghĩa dịch vụ AWS miễn phí. |

### 6.4. Bảng audit — test, CI, ứng viên thay thế & gói chưa chốt lockfile

| Thư viện / dự án | Vai trò | License (SPDX) | Dùng cho đồ án? | Thương mại hóa sau này? | Nghĩa vụ & lưu ý chính |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Valkey** *(ứng viên thay Redis)* | Cache / key-value / Pub-Sub | `BSD-3-Clause` | Có | Có | Giữ copyright, điều kiện và disclaimer; **cần PoC tương thích** với `@socket.io/redis-adapter`, client & BullMQ trước khi thay Redis. |
| Vitest | Unit test JS/TS | `MIT` | Có | Có | Kiểm kê cả dependency được bundle trong lockfile. |
| Playwright | E2E / browser automation | `Apache-2.0` | Có | Có | Browser binaries tải kèm có license riêng, cần kiểm tra theo version. |
| `cargo test` / Rust harness | Test Rust/Tauri | `MIT OR Apache-2.0` | Có (nếu Tauri) | Có | Thuộc Rust toolchain, không phải package độc lập. |
| GitLab Runner | Self-hosted CI runner | `MIT` | Có | Có | Tách biệt với điều khoản GitLab SaaS/tiers. |
| FastAPI *(BE dự phòng)* | Python API framework | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| NestJS *(BE thay thế)* | Node.js framework | `MIT` | Có | Có | Giữ copyright notice và MIT license. |
| MariaDB Server *(DB thay thế)* | SQL database | `GPL-2.0-only` | Có | Có (theo nghĩa vụ GPL) | Tuân thủ cung cấp license/source khi phân phối server/bản sửa đổi; driver tách riêng. |
| MySQL Community Server *(DB thay thế)* | SQL database | `GPL-2.0` (*dual licensing*) | Có | Có (GPL hoặc thương mại Oracle) | Kiểm tra riêng *Universal FOSS Exception* của connector/client lib. |
| `ioredis` | Node.js Redis client | `MIT` | Có | Có | License client không thay đổi license của Redis server. |

#### Thư viện ứng viên JS/TS có thể bổ sung khi khởi tạo mã nguồn *(chưa chốt lockfile — `[unverified version]`)*

| Package ứng viên | Vai trò dự kiến | License (SPDX) | Ghi chú |
| :--- | :--- | :--- | :--- |
| `pg` | Driver PostgreSQL cho Node.js | `MIT` | Cần pin version & rà transitive dependencies ở Audit Vòng 2. |
| `prisma` / `@prisma/client` | ORM / migration | `Apache-2.0` | Chỉ audit đầy đủ khi chốt dùng thay vì SQL thuần. |
| `typeorm` | ORM thay thế | `MIT` | Chưa chốt trong stack; chỉ audit khi đưa vào `package.json`. |
| `zod` | Schema validation TypeScript | `MIT` | Ứng viên chính cho validation Express + TS. |
| `joi` | Schema validation thay thế | `BSD-3-Clause` | Giữ copyright notice & disclaimer nếu chọn. |

### 6.5. Hạng mục chưa thể gán license OSS chung

| Hạng mục | Trạng thái | Việc cần làm trước khi phát hành |
| :--- | :--- | :--- |
| JWT | Chuẩn/RFC, không phải package | Chốt package cụ thể (vd `jose`) và audit version/lockfile. |
| Passkey / WebAuthn | Web API, không phải package | Chốt thư viện client/server và audit license + dependency. |
| TOTP | RFC 6238, không phải package | Chốt thư viện OTP và audit dependency + cách lưu secret. |
| Secret Chat / E2EE | Kiến trúc (`PRIV-07`, `Could`, `M3`) | Không tự viết primitive mật mã; chọn thư viện chuẩn & audit license/native deps. |
| Web Push / VAPID | Chuẩn web, không phải package | Chốt package Web Push/VAPID và audit license. |
| SMTP miễn phí | Dịch vụ hosted | Đọc ToS, giới hạn gửi, retention, privacy; audit SDK email riêng. |
| Google Drive Backup / API | Dịch vụ & API Google | Đọc Google API Terms/Drive policies; audit SDK gọi API. |
| Google STUN public / TURN hosted | Dịch vụ mạng hosted | Đọc ToS, quota, availability; không coi STUN thay thế TURN. |
| Design System riêng / Outbox / Message ID | Mã do nhóm tự viết | Ghi rõ attribution nếu nhúng icon/font/component ngoài (vd `ChatScope` `MIT`). |
| AI Local / Plugin / Automation / Mini Apps | Experimental (`M4`) | Chỉ audit khi chọn model/runtime; lưu ý license *model weights* khác *runtime*. |
| Render / Railway / Cloudflare Tunnel / AWS EC2 | Dịch vụ cloud/freemium | Rà soát ToS, acceptable-use, quota & thương mại; tách khỏi OSS license. |

### 6.6. Ba điểm rủi ro trọng yếu (`MongoDB`, `Redis`, `MinIO`)

- **MongoDB (`SSPL-1.0`):** Áp dụng cho bản Community sau `16/10/2018` (trước đó `AGPL-3.0`); driver chính thức là `Apache-2.0`. MongoDB FAQ nêu ứng dụng SaaS thông thường dùng MongoDB làm DB không tự động phải mở source ứng dụng, nhưng **rủi ro tăng nếu sửa MongoDB server hoặc cung cấp DB-as-a-Service** (Section 13). Không được ghi MongoDB là MIT/Apache/OSI Open Source.
- **Redis (pin phiên bản bắt buộc):** `<=7.2.x` (`BSD-3-Clause`, nhưng nhánh cũ dần hết hỗ trợ); `7.4–7.8` (`RSALv2 OR SSPL-1.0`); `>=8.0` (`RSALv2 OR SSPL-1.0 OR AGPL-3.0`, gồm cả các thành phần tích hợp như RediSearch/RedisJSON/RedisTimeSeries/RedisBloom). **Khuyến nghị:** pin rõ version + license chọn, hoặc PoC **Valkey (`BSD-3-Clause`)** kiểm tra tương thích với adapter/BullMQ.
- **MinIO (`AGPL-3.0` + archived `2026-04-25`):** Ngừng bảo trì cộng đồng và có nghĩa vụ *copyleft* qua mạng cho bản sửa đổi. **Không khuyến nghị chọn mới**; nếu vẫn thử nghiệm ở PoC thì phải pin image/version, lưu `LICENSE` và có biên bản rủi ro rõ ràng.

---

## 7. Giới hạn nghiên cứu (Limitations)

1. **Chưa có lockfile / SBOM thực tế:** Chưa kiểm kê `package-lock.json` / `pnpm-lock.yaml`, `Cargo.lock`, `Dockerfile` hoặc image digest vì chưa bước sang code Phase 1.
2. **Không phải tư vấn pháp lý:** Các ghi chú `SSPL-1.0`, `AGPL-3.0`, `GPL-2.0` mang tính nhận diện rủi ro kỹ thuật.
3. **Biến động theo thời gian:** License có thể đổi giữa major version/edition (tiêu biểu như Redis và MinIO); mọi nâng cấp phải rà soát lại.
4. **Ràng buộc URL:** Một số link `blob/master` vs `blob/main` cần kiểm tra lại khi khóa bản xuất bản lên `main`.

---

## 8. Kết luận (Conclusion)

- Trong giai đoạn đồ án, các thư viện **`MIT` / `Apache-2.0` / `BSD-2-Clause` / `BSD-3-Clause` / `ISC` / `PostgreSQL`** là lựa chọn dễ tuân thủ nhất.
- Ba điểm bắt buộc theo dõi kỹ nếu sử dụng: **`MongoDB` (`SSPL-1.0`)**, **`Redis` (đổi license theo version)**, và **`MinIO` (`AGPL-3.0` + đã archive `2026-04-25`)**.
- Về license của chính **Yumo**: theo quyết định đã ghi nhận tại [governance.md](../R0-foundation/governance.md) (mục `9`, dòng `5`), **nhóm không tạo file `LICENSE` cho giai đoạn đồ án môn học hiện tại**; nếu sau này mở mã nguồn hoặc thương mại hóa sẽ lập ADR quyết định riêng.

---

## 9. Đề xuất chuyển tiếp (Recommendation)

### 9.1. Khuyến nghị đầu vào cho R4 / ADR (đồng bộ [technology-evaluation.md](./technology-evaluation.md))

| Lớp / ADR dự kiến (`Proposed`) | Đầu vào kiểm toán license |
| :--- | :--- |
| **Database chính (`ADR-003`)** | **Ưu tiên `PostgreSQL` (`PostgreSQL License` — permissive, ít vướng copyleft/SSPL)** nếu GV xác nhận theo rubric `.xlsx` #7. Đối chiếu: **`MongoDB` (`SSPL-1.0`)** *(có nêu trong `.docx`)* hợp làm DB ứng dụng nhưng không cung cấp DB-as-a-Service; **`MariaDB` / `MySQL` (`GPL-2.0-only` / `GPL-2.0`)** cần tuân thủ GPL khi phân phối server/bản sửa đổi. |
| **Backend (`ADR-001`)** | **Express.js (`MIT`) + TypeScript (`Apache-2.0`)** — permissive, giữ notice bắt buộc. |
| **Realtime (`ADR-002`)** | **Socket.IO (`MIT`)** — permissive, giữ notice bắt buộc. |
| **Redis / Cache (Level 4)** | Không ghi chung *"Redis"*. Pin rõ version + lựa chọn license; đưa **`Valkey` (`BSD-3-Clause`)** vào PoC đối chiếu tương thích adapter/BullMQ. |
| **File Storage (`ADR-006`)** | **Local disk + Docker volume** (mã nhóm) cho MVP; tránh mặc định **MinIO** do `AGPL-3.0` và repo đã archive. |
| **Video Call (`ADR-004`)** | WebRTC API trình duyệt (không có license OSS riêng); **`coturn` (`BSD-3-Clause`, kiểm tra tag release)** + cấu hình **STUN/TURN credentials & relay policy** chặt khi self-host; SFU mở rộng (`Jitsi`/`LiveKit` `Apache-2.0`, `mediasoup` `ISC`). |
| **Deploy (`ADR-005`)** | **Docker Compose (`Apache-2.0`) + NGINX Open Source (`BSD-2-Clause`)** — lưu notices. |
| **Desktop mở rộng (`M3`)** | **Tauri / Rust (`MIT OR Apache-2.0`)** — ngoài MVP; kiểm kê crates khi đưa vào build. |

### 9.2. Quy trình tuân thủ tối thiểu & Mốc trigger Audit Vòng 2

> **Mốc trigger Audit Vòng 2 (bắt buộc):** Thực hiện **ngay khi xuất hiện `package-lock.json` / `pnpm-lock.yaml` và file `docker-compose.yml` đầu tiên ở giai đoạn R4/R6** — **không** chờ đến sát hạn nộp đồ án **`12/03/2027`**.

1. **Pin version:** commit lockfile (`package-lock.json`/`pnpm-lock.yaml`, `Cargo.lock` nếu có) và pin Docker image tag/digest.
2. **Inventory transitive dependencies:** quét toàn bộ dependency trực tiếp & bắc cầu (FE, BE, crates, browser binaries Playwright, container images).
3. **Tạo SBOM:** xuất định dạng SPDX hoặc CycloneDX từ lockfile/image.
4. **Lưu notices:** tạo `THIRD_PARTY_NOTICES.md` (hoặc `licenses/`) giữ copyright, license text và `NOTICE` của `Apache-2.0`.
5. **Tách OSS license khỏi ToS:** rà soát riêng ToS của Render, Railway, Cloudflare Tunnel, Google Drive, SMTP, AWS, TURN hosted.
6. **Ghi nhận license chính Yumo:** hiện **không tạo `LICENSE`** theo [governance.md](../R0-foundation/governance.md); xem xét lại nếu phát hành công khai/thương mại hóa sau môn học.

---

## 10. Checklist Quality Gate (`R0-QG-01`)

- [x] Mục đích & phạm vi rõ ràng (mục 1–3).
- [x] Đã chuẩn hóa tên license theo SPDX (`SSPL-1.0`, `AGPL-3.0`, `GPL-2.0`, `BSD-3-Clause`...) toàn tài liệu.
- [x] Có nguồn tham khảo chính thức kèm ngày truy cập `2027-01-02` và sửa link MySQL `8.4` (`E-LIC-DB-04`).
- [x] Đã đồng bộ mục `9.1` với [technology-evaluation.md](./technology-evaluation.md) (PostgreSQL dòng đầu; Express `MIT` + TypeScript `Apache-2.0`).
- [x] Đã bổ sung dòng **Valkey (`BSD-3-Clause`)** và bảng thư viện ứng viên chưa chốt lockfile (`pg`, `prisma`, `typeorm`, `zod`, `joi`).
- [x] Đã bổ sung lưu ý **STUN/TURN credentials & relay policy** cho `coturn`, **mốc trigger Audit Vòng 2** (khi có lockfile/`docker-compose.yml` đầu tiên), và đồng bộ chính sách không tạo `LICENSE` theo [governance.md](../R0-foundation/governance.md).
- [ ] **Chờ Owner xác nhận, đính kèm link PR/commit gửi Trần Ngọc Tấn kiểm duyệt chéo, rà soát lại các link GitHub `master`/`main` trước khi lên `main`, đồng bộ `E-LIC-*` sang [research-references.md](./research-references.md), và thực thi Audit Vòng 2 khi có lockfile/`docker-compose.yml`.**

---

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.2.0` | `2027-01-02` | Nguyễn Văn Tài *(chuẩn hóa theo R0 & góp ý review với hỗ trợ AI)* | Chuẩn hóa theo `R0-DOC-01` (metadata header, 1 H1, LF/UTF-8, SPDX license naming thống nhất), `R0-RES-01` (9 mục bắt buộc, mã `E-LIC-*` kèm ngày truy cập `2027-01-02`); đưa PostgreSQL lên đầu mục R4/ADR đồng bộ `technology-evaluation.md`, thêm dòng `Valkey` + bảng `pg`/`prisma`/`typeorm`/`zod`/`joi`, sửa Express `MIT` + TypeScript `Apache-2.0`, sửa link MySQL `8.4`, thêm lưu ý credentials/relay policy cho `coturn`, thêm mốc trigger Audit Vòng 2 và đồng bộ `governance.md` §9 #5 (không tạo `LICENSE` giai đoạn đồ án). |
| `0.1.0` | `2027-01-02` | Nguyễn Văn Tài | Bản nháp kiểm toán license sơ bộ đầu vào. |
