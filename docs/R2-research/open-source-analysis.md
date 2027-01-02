# Yumo — Phân tích dự án mã nguồn mở (Open-Source Analysis: Rocket.Chat & Zulip)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R2-OSS-01` |
| Trạng thái | `Draft` *(chuẩn hóa theo chuẩn R0 từ bản nháp đầu vào — chờ Nguyễn Văn Tài xác nhận & mở PR sang `In Review`, Trần Ngọc Tấn kiểm duyệt chéo)* |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2027-01-02` |
| Cập nhật gần nhất | `2027-01-02` |
| Owner | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Reviewer | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Nguồn tham chiếu | [research-methodology.md](../R0-foundation/research-methodology.md), [documentation-standard.md](../R0-foundation/documentation-standard.md), [quality-gates.md](../R0-foundation/quality-gates.md), [ai-rules.md](../R0-foundation/ai-rules.md), [project-scope.md](../R1-project-foundation/project-scope.md), [feature-catalog.md](../R1-project-foundation/feature-catalog.md), [research-references.md](./research-references.md), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) |

> **Phạm vi phân công & nguyên tắc:** Tài liệu này thuộc **R2 Phần B** (Nguyễn Văn Tài phụ trách). Các đề xuất kiến trúc, mã minh họa, JSON schema và sơ đồ trong tài liệu đều ở trạng thái **`Proposal`**, chưa phải quyết định kiến trúc cuối cùng (`Accepted` chỉ được đặt qua ADR sau khi cả hai thành viên đồng thuận). Không thay thế `technology-evaluation.md` (R2), `license-audit.md` (R2), `architecture.md` (R4) hoặc `plan.md` / `sprint-plan.md` (R7).

---

## 1. Câu hỏi nghiên cứu (Research Question)

Khảo sát hai hệ thống chat mã nguồn mở đại diện cho hai hướng tiếp cận khác nhau — **Rocket.Chat** và **Zulip** — cùng nhóm thư viện bổ trợ liên quan (realtime, UI chat, xử lý/lưu trữ tệp) nhằm trả lời các câu hỏi sau cho **Yumo**:

1. Rocket.Chat và Zulip tổ chức kiến trúc, dữ liệu hội thoại, luồng phân phối sự kiện realtime, lưu trữ tệp, tìm kiếm và gọi video như thế nào?
2. Những mẫu thiết kế nào nên học (`Adopt` / `Adapt`) và những thành phần phức tạp nào cần tránh (`Avoid`) với quy mô nhóm 2 sinh viên, ngân sách **0 đồng** và thời hạn môn học?
3. Trong nhóm thư viện bổ trợ (`Socket.IO` vs `ws`, `ChatScope`, `Multer` vs `AWS S3 SDK` vs `Cloudinary`), lựa chọn nào phù hợp làm đầu vào cho đánh giá công nghệ (R2), thiết kế kiến trúc/API (R4), UI/UX (R5) và kiểm chứng PoC (R6)?
4. Có rủi ro giấy phép (license), tình trạng bảo trì hoặc xung đột nào với tài liệu R1 cần đánh dấu trước khi chuyển sang R4/R6?

---

## 2. Mục tiêu nghiên cứu (Objective)

- Phân tích đúng **2 dự án mã nguồn mở**: **Rocket.Chat** (mô hình phòng chat cộng tác đa tính năng) và **Zulip** (mô hình hội thoại theo chủ đề *Stream + Topic* và *Event Queue*).
- Đánh giá hai dự án theo đủ **9 tiêu chí khảo sát mã nguồn mở** quy định tại [yumo-research-3w.html](../references/yumo-research-3w.html).
- So sánh các thư viện bổ trợ ứng viên ở mức khảo sát để hỗ trợ `technology-evaluation.md` và `ADR` tương lai.
- Truy vết trực tiếp phát hiện nghiên cứu tới **Feature ID** trong [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`), ghi nhận rõ điểm chênh với tài liệu đã có và danh sách cần kiểm chứng bằng PoC ở R6.
- Chuẩn hóa toàn bộ nguồn bằng chứng theo mã `E-OSS-*` để sẵn sàng đồng bộ vào mục **Phần B** của [research-references.md](./research-references.md).

---

## 3. Phạm vi nghiên cứu (Scope)

- **Bao gồm:**
  - Khảo sát kiến trúc tổng thể, mô hình dữ liệu, cơ chế realtime, lưu trữ tệp, tìm kiếm, gọi video và giấy phép sơ bộ của **Rocket.Chat** và **Zulip**.
  - So sánh thư viện bổ trợ: `Socket.IO` vs `ws`, `@chatscope/chat-ui-kit-react`, `Multer` vs `AWS S3 SDK v3` vs `Cloudinary`.
  - Ghi nhận rủi ro giấy phép/bảo trì sơ bộ đối với các thành phần hạ tầng hay được nhắc kèm (`MinIO`, `Redis`).
  - Đề xuất đầu vào cho R4/ADR, những điểm *không nên sao chép*, sơ đồ kiến trúc khái niệm và danh sách cần kiểm chứng PoC ở R6.
- **Không bao gồm:**
  - Chấm điểm công nghệ theo trọng số 8 tiêu chí (thuộc `technology-evaluation.md`).
  - Kiểm toán đầy đủ *transitive dependencies* và kết luận pháp lý về giấy phép (thuộc `license-audit.md`).
  - Nghiên cứu khả thi tổng thể hạ tầng 0 đồng/quota (thuộc `feasibility-study.md`).
  - Chốt ADR kiến trúc, schema DB chính thức, API contract, event contract (thuộc R4).
  - Lập kế hoạch tiến độ/sprint theo tuần và phân công phát triển (thuộc R7).
  - Khảo sát sâu các sản phẩm đóng như Zalo, Messenger, Telegram (đã thực hiện tại [competitor-analysis.md](./competitor-analysis.md)).

---

## 4. Phương pháp nghiên cứu và tiêu chí đánh giá (Methodology)

### 4.1. Nguồn dữ liệu và phân loại thông tin

- **Ưu tiên nguồn bậc 1:** Tài liệu chính thức (*official docs*), repository GitHub gốc, file `LICENSE` chính thức và trang pháp lý của nhà phát triển.
- **Phân biệt bắt buộc 3 loại thông tin** theo [research-methodology.md](../R0-foundation/research-methodology.md):
  - **`Fact`:** Sự kiện xác minh trực tiếp từ nguồn chính thức (ghi rõ URL, phiên bản/mốc nếu có, ngày truy cập `2027-01-02`).
  - **`Inference`:** Diễn giải/nhận định kỹ thuật suy ra từ `Fact`; ghi rõ khi suy luận.
  - **`Proposal`:** Thiết kế minh họa, schema ví dụ, code mẫu hoặc gợi ý đề xuất cho Yumo — **chưa phải** bản sao mã nguồn gốc và **chưa phải** quyết định đã chốt.
- Các thông tin chưa trực tiếp kiểm tra trong mã nguồn/môi trường chạy thật được gắn nhãn **`[unverified]`** hoặc chuyển sang danh sách PoC R6.

### 4.2. Bộ 9 tiêu chí khảo sát mã nguồn mở

Áp dụng đúng 9 tiêu chí từ [yumo-research-3w.html](../references/yumo-research-3w.html) (mục *Giải pháp kỹ thuật — B*):

1. `Functional` — Mức độ bao phủ bài toán nhắn tin, nhóm, tệp, tìm kiếm, gọi video.
2. `UI/UX` — Mô hình tổ chức trải nghiệm hội thoại.
3. `Architecture` — Cách phân tách tầng/module/dịch vụ (khi có nguồn xác minh).
4. `Performance` — Cơ chế hỗ trợ chịu tải, tách blocking/non-blocking, offload tệp.
5. `Security` — Xác thực, kiểm soát quyền room/file, bảo mật URL tệp.
6. `Maintainability` — Độ phức tạp cấu trúc repo/dịch vụ, tình trạng bảo trì cộng đồng.
7. `License` — Giấy phép mã nguồn chính và ngoại lệ Enterprise/phiên bản.
8. `Complexity` — Rào cản học tập và vận hành đối với nhóm 2 sinh viên.
9. `Applicability` — Mức độ áp dụng được cho Yumo (môn học Level 1–4 và mở rộng).

---

## 5. Bằng chứng và nguồn tham khảo (Evidence)

Tất cả mã `E-OSS-*` dưới đây được định dạng theo mẫu `[Tên nguồn](URL) — Phiên bản: <ver> — Truy cập: YYYY-MM-DD` (có thể đồng bộ sang mục 3 của [research-references.md](./research-references.md) sau khi Owner rà soát).

### 5.1. Nguồn Rocket.Chat & Zulip

| Evidence ID | Đối tượng | Nguồn tham khảo & Phiên bản | Ngày truy cập | Phân loại | Dữ kiện chính được chứng minh | Feature ID liên quan |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `E-OSS-RC-01` | Rocket.Chat | [Rocket.Chat GitHub](https://github.com/RocketChat/Rocket.Chat) — Phiên bản: nhánh `develop` `[unverified commit]` | `2027-01-02` | `Fact` | Monorepo Node.js/TypeScript/Meteor/React, MongoDB, chứa thư mục cộng đồng và `ee/` riêng | `CONV-01..05`, `MSG-01..04`, `GROUP-01..06` |
| `E-OSS-RC-02` | Rocket.Chat | [Rocket.Chat Documentation](https://docs.rocket.chat/) — Phiên bản: latest | `2027-01-02` | `Fact` | Kiến trúc tổng thể tách lõi server, MongoDB (khuyến nghị Replica Set khi mở rộng) và các dịch vụ mở rộng (`DDPStreamer`, `Presence`, `Authorization`, `Apps-Engine`) | `RTC-01..06`, `INFRA-01..04` |
| `E-OSS-RC-03` | Rocket.Chat | [File Storage Guide](https://docs.rocket.chat/docs/file-storage) & [Choose a Storage Type](https://docs.rocket.chat/docs/choose-a-storage-type) — Phiên bản: latest | `2027-01-02` | `Fact` | Hỗ trợ GridFS (không khuyến nghị production), FileSystem, WebDAV, Amazon S3/S3-compatible (khuyến nghị production), GCS; hỗ trợ bảo vệ tải tệp bằng xác thực/JWT | `MEDIA-01..03`, `MEDIA-07`, `PRIV-01` |
| `E-OSS-RC-04` | Rocket.Chat | [LICENSE (`develop`)](https://github.com/RocketChat/Rocket.Chat/blob/develop/LICENSE) & [Terms of Use](https://docs.rocket.chat/docs/terms-of-use) — Phiên bản: latest | `2027-01-02` | `Fact` | Community Edition dùng **MIT**; thư mục/tính năng Enterprise (`ee/`) áp dụng điều khoản license riêng | Toàn bộ (`license-audit.md`) |
| `E-OSS-ZU-01` | Zulip | [Zulip GitHub](https://github.com/zulip/zulip) — Phiên bản: nhánh `main` `[unverified commit]` | `2027-01-02` | `Fact` | Nền tảng Python/Django, Tornado, PostgreSQL, RabbitMQ, Memcached, Nginx | `CONV-01..04`, `GROUP-01..06` |
| `E-OSS-ZU-02` | Zulip | [Architecture Overview](https://zulip.readthedocs.io/en/latest/overview/architecture-overview.html) — Phiên bản: latest | `2027-01-02` | `Fact` | Tách biệt Django (HTTP/nghiệp vụ) khỏi Tornado (giữ kết nối realtime lâu dài) qua RabbitMQ | `RTC-01..06`, `INFRA-05` |
| `E-OSS-ZU-03` | Zulip | [Events System](https://zulip.readthedocs.io/en/latest/subsystems/events-system.html) — Phiên bản: latest | `2027-01-02` | `Fact` | Cơ chế *Event Queue* (`queue_id`, `last_event_id`) qua HTTP long polling trên Tornado, kèm heartbeat, TTL/garbage collection và đồng bộ lại trạng thái khi mất queue | `RTC-05`, `MSG-08`, `MSG-09`, `DEVICE-05` |
| `E-OSS-ZU-04` | Zulip | [Search for Messages](https://zulip.com/help/search-for-messages) & [API Get Messages](https://zulip.com/api/get-messages) — Phiên bản: latest | `2027-01-02` | `Fact` | PostgreSQL Full-Text Search (lập chỉ mục nền), bộ lọc `channel`/`topic`/`sender`/DM, tùy chọn PGroonga đa ngôn ngữ; trường API `subject` đại diện topic | `SEARCH-04`, `SEARCH-05` |
| `E-OSS-ZU-05` | Zulip | [Zulip LICENSE (`main`)](https://github.com/zulip/zulip/blob/main/LICENSE) — Phiên bản: latest | `2027-01-02` | `Fact` | Toàn bộ mã nguồn dưới giấy phép **Apache-2.0** | Toàn bộ (`license-audit.md`) |

### 5.2. Nguồn thư viện bổ trợ, lưu trữ, gọi video và giấy phép hạ tầng

| Evidence ID | Thành phần | Nguồn tham khảo & Phiên bản | Ngày truy cập | Phân loại | Dữ kiện chính được chứng minh | Feature ID liên quan |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `E-OSS-LIB-01` | Socket.IO | [Socket.IO Docs v4](https://socket.io/docs/v4/) · [Delivery Guarantees](https://socket.io/docs/v4/delivery-guarantees/) · [Redis Adapter](https://socket.io/docs/v4/redis-adapter/) · [Using Multiple Nodes](https://socket.io/docs/v4/using-multiple-nodes/) — Phiên bản: v4.x | `2027-01-02` | `Fact` | Mặc định `at-most-once`, đảm bảo thứ tự trên từng kết nối; hỗ trợ room, ACK, retry, reconnect, fallback polling; Redis Adapter (Pub/Sub *fire-and-forget*) và Redis Streams Adapter; license **MIT** | `RTC-01..06`, `MSG-01..02`, `MSG-09` |
| `E-OSS-LIB-02` | `ws` | [`ws` GitHub](https://github.com/websockets/ws) — Phiên bản: latest | `2027-01-02` | `Fact` | Triển khai WebSocket thuần cho Node.js (nhẹ, không kèm room/reconnect/ACK sẵn); license **MIT** | `RTC-01` |
| `E-OSS-LIB-03` | ChatScope UI | [ChatScope UI Kit](https://chatscope.io/chat-ui-kit/) & [GitHub](https://github.com/chatscope/chat-ui-kit-react) — Phiên bản: `@chatscope/chat-ui-kit-react` `2.1.1` | `2027-01-02` | `Fact` | Thư viện component UI chat cho React (chỉ giải quyết UI, không bao gồm backend/realtime); license **MIT** | `CONV-02`, `MSG-01`, `RTC-04` |
| `E-OSS-LIB-04` | Multer | [Multer GitHub](https://github.com/expressjs/multer) — Phiên bản: latest | `2027-01-02` | `Fact` | Middleware Express xử lý `multipart/form-data` (lưu tạm RAM/disk, không phải kho lưu trữ bền vững); license **MIT** | `MEDIA-01`, `MEDIA-03` |
| `E-OSS-LIB-05` | AWS S3 SDK & Presigned URL | [AWS SDK JS v3 S3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_s3_code_examples.html) · [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) — Phiên bản: v3 | `2027-01-02` | `Fact` | Giao tiếp S3/S3-compatible và cấp URL tạm để client upload/download trực tiếp khỏi server ứng dụng | `MEDIA-03`, `MEDIA-07` |
| `E-OSS-LIB-06` | Cloudinary | [Cloudinary Upload Docs](https://cloudinary.com/documentation/upload_images) — Phiên bản: latest | `2027-01-02` | `Fact` | Dịch vụ quản lý/tối ưu/chuyển đổi ảnh và video qua CDN | `MEDIA-01`, `MEDIA-04`, `MEDIA-08` |
| `E-OSS-LIB-07` | MongoDB GridFS | [MongoDB GridFS Manual](https://www.mongodb.com/docs/manual/core/gridfs/) — Phiên bản: latest | `2027-01-02` | `Fact` | Chia file thành các chunk (mặc định 255 KiB) trong `fs.files` và `fs.chunks` để vượt giới hạn 16 MiB/document | `MEDIA-03`, `INFRA-01` |
| `E-OSS-LIB-08` | MinIO | [MinIO GitHub (`minio/minio`)](https://github.com/minio/minio) — Phiên bản: archived | `2027-01-02` | `Fact` | Giấy phép **GNU AGPLv3**; ngừng phát hành binary/image cộng đồng từ 10/2025, đưa vào *maintenance mode* 12/2025, chính thức **archive (read-only) ngày 25/04/2026** | `MEDIA-07`, `INFRA-04` |
| `E-OSS-LIB-09` | Redis | [Redis Licensing Overview](https://redis.io/legal/licenses/) — Phiên bản: `<=7.2` / `7.4–7.8` / `>=8.0` | `2027-01-02` | `Fact` | `<=7.2`: **BSD-3-Clause**; `7.4–7.8`: **RSALv2 / SSPLv1** (*source-available*); `>=8.0`: **RSALv2 / SSPLv1 / AGPLv3** | `RTC-06`, `RTC-07`, `INFRA-03` |
| `E-OSS-LIB-10` | WebRTC & Jitsi | [WebRTC Getting Started](https://webrtc.org/getting-started/overview) · [Jitsi Architecture](https://jitsi.github.io/handbook/docs/architecture/) · [Jitsi Meet](https://jitsi.org/jitsi-meet/) — Phiên bản: latest | `2027-01-02` | `Fact` | WebRTC P2P cần signaling (SDP/ICE) + STUN/TURN; Jitsi Meet dùng mô hình **SFU** (*Jitsi Videobridge*) cho gọi nhóm | `CALL-01..09` |

---

## 6. Kết quả khảo sát (Findings)

### 6.1. Dự án thứ nhất: Rocket.Chat

Rocket.Chat đại diện cho mô hình nhắn tin cộng tác gần với Messenger, Slack hoặc Zalo: tin nhắn trực tiếp (DM), phòng chat, nhóm, chia sẻ tệp và tích hợp cuộc gọi.

#### 6.1.1. Công nghệ và kiến trúc tổng thể (`Fact` — `E-OSS-RC-01`, `E-OSS-RC-02`)

> **Lưu ý kiến trúc:** Rocket.Chat **không phải** một ứng dụng Node.js + MongoDB tối giản. Mã nguồn hiện tại có cấu trúc monorepo nhiều package; khi mở rộng doanh nghiệp, hệ thống tách các khối nặng thành dịch vụ độc lập (`DDPStreamer`, `Presence`, `Authorization`, `Apps-Engine`).

```mermaid
flowchart TB
    C["Client: Web / Desktop / Mobile (React)"] -->|HTTP REST / WebSocket DDP| S["Rocket.Chat Server (Node.js / Meteor)"]
    S --> DB[("MongoDB: Users / Rooms / Messages")]
    S --> FS[("File Storage: GridFS / FileSystem / S3")]
    S --> RT["Realtime Layer: DDP / Reactivity"]
    S --> EXT["External Services: Video / Push / Integrations"]
```

*Sơ đồ khái quát phục vụ nghiên cứu, không phải sơ đồ triển khai đầy đủ của Rocket.Chat.*

| Thành phần | Công nghệ / vai trò |
| :--- | :--- |
| Backend | Node.js, JavaScript/TypeScript, Meteor |
| Frontend | React |
| Database | MongoDB *(khuyến nghị Replica Set khi chạy production)* |
| Giao tiếp | REST API và WebSocket |
| Giao thức realtime | DDP (*Distributed Data Protocol*) |
| Lưu file | GridFS, FileSystem, WebDAV, GCS, S3-compatible storage |
| Mở rộng | Các package, dịch vụ tách rời (*DDPStreamer, Presence...*) và tích hợp bên ngoài |

#### 6.1.2. Cách tổ chức dữ liệu chat (`Proposal` — mô hình minh họa cho Yumo)

> **Quan trọng:** Các JSON dưới đây là **schema minh họa đề xuất (`Proposal`)** rút gọn để tham khảo ý tưởng từ mô hình phòng/tin nhắn của Rocket.Chat — **không phải** bản sao schema thực tế trong cơ sở dữ liệu Rocket.Chat.

```json
// Users (minh họa)
{
  "_id": "user_001",
  "username": "tai",
  "name": "Tai Nguyen",
  "status": "online",
  "createdAt": "2027-01-02T08:00:00Z"
}
```

```json
// Rooms / Conversations (minh họa)
{
  "_id": "room_001",
  "name": "Yumo Development",
  "type": "group",
  "createdBy": "user_001",
  "members": ["user_001", "user_002", "user_003"],
  "createdAt": "2027-01-02T08:00:00Z"
}
```

```json
// Messages (minh họa)
{
  "_id": "message_001",
  "roomId": "room_001",
  "senderId": "user_001",
  "content": "Xin chào mọi người!",
  "type": "text",
  "attachments": [],
  "createdAt": "2027-01-02T08:05:00Z",
  "updatedAt": null
}
```

```json
// Files / Attachments metadata (minh họa)
{
  "_id": "file_001",
  "messageId": "message_001",
  "name": "architecture.pdf",
  "mimeType": "application/pdf",
  "size": 204800,
  "storageKey": "uploads/file_001",
  "url": "/files/file_001"
}
```

**Bài học dữ liệu rút ra (`Inference`):**
- Tin nhắn bắt buộc gắn với một `room`/`conversation` và một `senderId` hợp lệ.
- Tách metadata tệp khỏi dữ liệu nhị phân (không nhúng binary vào document tin nhắn).
- Lưu mốc thời gian tạo/cập nhật và định danh ổn định để phục vụ sửa, thu hồi, ghim, reaction và đồng bộ.
- Khi số thành viên/quyền phức tạp hơn (như `GROUP-06`, `CONV-05`), cân nhắc tách collection/bảng `ConversationMember` thay vì nhúng mảng `members` vô hạn.

#### 6.1.3. Realtime: WebSocket và DDP (`Fact` — `E-OSS-RC-02`)

Rocket.Chat dùng **DDP (Distributed Data Protocol)** chạy trên kết nối WebSocket (tích hợp từ Meteor). **Không đồng nhất DDP với WebSocket:** WebSocket là tầng truyền dẫn hai chiều, còn DDP là giao thức tầng ứng dụng chuẩn hóa thông điệp.

```mermaid
sequenceDiagram
    participant A as Client người gửi
    participant S as Rocket.Chat Server
    participant DB as MongoDB
    participant R as Realtime subscribers
    participant B as Client người nhận

    A->>S: Gửi message qua DDP/WebSocket
    S->>S: Xác thực phiên và quyền truy cập room
    S->>DB: Lưu message
    DB-->>S: Xác nhận lưu
    S->>R: Phát thay đổi dữ liệu
    R-->>B: Thông báo message mới
    B->>B: Cập nhật giao diện
```

| Khái niệm DDP/Meteor | Nhiệm vụ |
| :--- | :--- |
| WebSocket | Duy trì kết nối hai chiều |
| DDP | Chuẩn hóa thông điệp trao đổi client–server |
| Subscription | Đăng ký nhận luồng dữ liệu cần thiết |
| Publication | Cung cấp dữ liệu có kiểm soát cho subscription |
| Reactivity | Tự động phản ánh thay đổi dữ liệu lên client |
| Authentication | Xác thực phiên kết nối và quyền truy cập |

**Bài học cho Yumo (`Inference`):** Không phát (*broadcast*) mọi sự kiện cho toàn hệ thống. Chỉ phát đến các client có quyền truy cập đúng hội thoại (phòng 1 không nhận tin của phòng 2).

#### 6.1.4. Lưu trữ file: GridFS và S3 (`Fact` — `E-OSS-RC-03`, `E-OSS-LIB-07`, `E-OSS-LIB-08`)

Rocket.Chat hỗ trợ nhiều backend lưu trữ (GridFS, FileSystem, WebDAV, GCS, S3-compatible) kèm tùy chọn bảo vệ tệp bằng xác thực người dùng hoặc chữ ký **JWT** (`E-OSS-RC-03`):

- **Hướng 1 — GridFS (MongoDB):** Chia file thành chunk (mặc định `255 KiB`) trong `fs.files` và `fs.chunks` để lưu file vượt giới hạn `16 MiB` mỗi document (`E-OSS-LIB-07`). Tiện khi thử nghiệm nhỏ cùng MongoDB, nhưng tài liệu Rocket.Chat khuyến nghị **không dùng GridFS cho production** vì tăng tải DB, phình dung lượng backup và khó mở rộng.
- **Hướng 2 — Object Storage (S3 / S3-compatible):** Database chỉ lưu metadata và `objectKey`; object storage giữ dữ liệu nhị phân. Khi dùng *presigned URL* (`E-OSS-LIB-05`), client upload/download trực tiếp với kho đối tượng, giảm tải băng thông qua backend.

```mermaid
flowchart TD
    A["Client chọn file"] --> B["Backend xác thực người dùng và quyền"]
    B --> C["Tạo presigned URL hoặc thông tin upload"]
    C --> D["Client upload lên S3-compatible storage"]
    D --> E["Backend lưu metadata trong Database"]
    E --> F["Tạo tin nhắn chứa attachment"]
    F --> G["Thông báo thành viên qua realtime"]
```

> **Lưu ý quan trọng về MinIO (`Fact` — `E-OSS-LIB-08`):** Repository chính thức `minio/minio` (license **GNU AGPLv3**) đã ngừng phát hành binary/image cộng đồng từ 10/2025, chuyển sang *maintenance mode* 12/2025 và **chính thức bị archive (read-only) ngày 25/04/2026**. Không mặc định chốt MinIO làm dependency; nên thiết kế lớp storage theo chuẩn S3 (*provider-agnostic*) và ở `technology-evaluation.md` / PoC R6 khảo sát thêm giải pháp S3-compatible còn được duy trì (ví dụ *SeaweedFS*, *Garage* hoặc *RustFS* `[unverified — chưa khảo sát sâu trong tài liệu này]`).

#### 6.1.5. Gọi video: WebRTC 1-1 P2P và Jitsi/SFU (`Fact` — `E-OSS-LIB-10`)

Cần tách biệt rõ hai mô hình theo phạm vi R1 ([project-scope.md](../R1-project-foundation/project-scope.md)):

- **WebRTC 1-1 P2P (`CALL-01..07` — MVP môn học Level 3, `Must`):** Hai client tự trao đổi SDP Offer/Answer và ICE Candidates qua signaling server (có thể dùng Socket.IO sẵn có). Media truyền trực tiếp P2P khi có thể; `STUN` hỗ trợ khám phá địa chỉ công khai qua NAT; `TURN` (ví dụ `coturn` hoặc dịch vụ có hạn mức `[unverified quota]`) làm relay khi NAT/firewall chặn P2P. **Lưu ý:** STUN công cộng (như Google STUN) **không** thay thế TURN.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Signaling Server (Socket.IO)
    participant B as Client B
    participant T as STUN / TURN

    A->>S: call invite
    S-->>B: call incoming
    A->>S: call offer (SDP)
    S-->>B: call offer (SDP)
    B->>S: call answer (SDP)
    S-->>A: call answer (SDP)
    A->>S: call ice-candidate
    S-->>B: call ice-candidate
    B->>S: call ice-candidate
    S-->>A: call ice-candidate
    A->>T: ICE connectivity checks
    B->>T: ICE connectivity checks
    A<<-->>B: WebRTC media P2P (hoặc relay qua TURN)
```

- **Jitsi Meet / SFU (`CALL-08..09` — mở rộng sau MVP / `M3`):** Client gửi luồng media lên *Jitsi Videobridge (SFU)* để chuyển tiếp chọn lọc thay vì nối P2P *mesh* giữa mọi cặp người dùng. Không tự xây SFU hoàn chỉnh trong phạm vi môn học.

```mermaid
flowchart TB
    A["Client A (WebRTC)"] <--> SFU["Jitsi Videobridge (SFU)"]
    B["Client B (WebRTC)"] <--> SFU
    C["Client C (WebRTC)"] <--> SFU
```

---

### 6.2. Dự án thứ hai: Zulip

Zulip đại diện cho mô hình giao tiếp theo luồng chủ đề (*topic-oriented*), nổi bật về cách phân loại hội thoại, hàng đợi sự kiện đáng tin cậy và tìm kiếm toàn văn.

#### 6.2.1. Công nghệ và kiến trúc tổng thể (`Fact` — `E-OSS-ZU-01`, `E-OSS-ZU-02`)

| Thành phần | Công nghệ / vai trò |
| :--- | :--- |
| Backend chính | Python + Django (HTTP REST API, nghiệp vụ) |
| Realtime | Tornado (kết nối long-polling bất đồng bộ lâu dài) |
| Database | PostgreSQL |
| Queue / broker | RabbitMQ |
| Cache | Memcached *(và hỗ trợ Redis trong một số tác vụ phụ)* |
| Reverse proxy | Nginx |
| Khác | Background workers và dịch vụ hỗ trợ |

Điểm đáng học là **tách biệt xử lý nghiệp vụ đồng bộ (Django) khỏi việc giữ các kết nối realtime lâu dài (Tornado)** qua hàng đợi RabbitMQ, tránh để tác vụ nặng/blocking làm nghẽn phân phối sự kiện.

```mermaid
flowchart TB
    C["Web / Mobile Client"]
    N["Nginx Reverse Proxy"]
    D["Django (REST API / Business Logic)"]
    T["Tornado (Long Polling / Event Delivery)"]
    DB[("PostgreSQL")]
    Q["RabbitMQ"]
    M[("Memcached")]

    C --> N
    N --> D
    N <--> T
    D --> DB
    D --> Q
    Q --> T
    T --> C
    D --> M
```

*Sơ đồ đã giản lược; Zulip còn có background workers và các thành phần hỗ trợ khác.*

#### 6.2.2. Mô hình Stream + Topic (`Fact` — `E-OSS-ZU-04`)

- **Stream (Channel):** Xác định **ai** nhận được tin nhắn (phạm vi người dùng đăng ký).
- **Topic (`subject` trong API):** Xác định **chủ đề** đang thảo luận bên trong Stream. Điểm đáng chú ý là Topic không bắt buộc phải là bảng/collection độc lập — trong API Zulip, `subject` là trường dữ liệu tương thích ngược biểu diễn tên topic của tin nhắn.

```text
Development (Stream)
├── Topic: Backend API       -> Message 1, Message 2, Message 3
├── Topic: Frontend UI       -> Message 4, Message 5
└── Topic: Docker Deployment -> Message 6, Message 7
```

```json
// Minh họa dữ liệu gần với cấu trúc API Zulip (không phải schema DB đầy đủ)
{
  "id": 1001,
  "type": "stream",
  "stream_id": 20,
  "subject": "Backend API",
  "sender_id": 5,
  "content": "API đăng nhập đã hoàn thành"
}
```

**Bài học cho Yumo (`Inference`):** Có thể cân nhắc *Topic* như tùy chọn bật/tắt trong nhóm chat ở giai đoạn mở rộng (`M3`/`M4`), nhưng **không** nên bắt buộc mọi nhóm dùng Topic vì người dùng phổ thông quen dòng hội thoại liên tục kiểu Messenger/Zalo.

#### 6.2.3. Hệ thống realtime: Event Queue (`Fact` — `E-OSS-ZU-03`)

Khác với định kiến "realtime = WebSocket", Zulip sử dụng **HTTP Long Polling kết hợp Tornado và RabbitMQ**:

1. Client đăng ký nhận sự kiện → server cấp `queue_id` và `last_event_id`.
2. Client gửi yêu cầu long-poll; Tornado giữ kết nối mở cho tới khi có sự kiện mới hoặc hết hạn heartbeat.
3. Khi nhận sự kiện, client cập nhật `last_event_id` và gửi request tiếp theo.
4. Nếu mất kết nối quá lâu khiến queue hết hạn (bị thu gom), client đăng ký lại và nạp lại trạng thái chuẩn (*initial state snapshot*) để không bị lệch.

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Tornado
    participant Q as RabbitMQ
    participant P as Producer / Django

    C->>T: Register event queue
    T-->>C: queue_id + last_event_id
    C->>T: Long-poll request
    P->>Q: Publish event
    Q-->>T: Event notification
    T-->>C: Return events
    C->>T: Long-poll tiếp với last_event_id mới
```

| Event ID | Nội dung minh họa | Trạng thái |
|---:| :--- | :--- |
| 1 | Có tin nhắn mới | Đã nhận |
| 2 | User A đang nhập | Đã nhận |
| 3 | Tin nhắn được sửa | Chưa nhận |
| 4 | Có tin nhắn mới | Chưa nhận |

*(Khi client gửi lại `last_event_id = 2`, server biết 2 sự kiện đầu đã được nhận và trả các sự kiện tiếp theo.)*

**Bài học cho Yumo (`Inference`):** Không cần sao chép toàn bộ Event Queue của Zulip, nhưng bắt buộc giải quyết 3 câu hỏi gốc: (1) *Khi mất mạng đã lỡ những sự kiện nào?*, (2) *Kết nối lại thì đồng bộ lại từ đâu?*, (3) *Làm sao tránh nhận/lưu trùng tin?*

#### 6.2.4. Hệ thống Search (`Fact` — `E-OSS-ZU-04`)

- Dùng **PostgreSQL Full-Text Search** tích hợp sẵn, cập nhật chỉ mục tìm kiếm bằng tiến trình nền để không chặn luồng gửi tin.
- Hỗ trợ bộ lọc theo ngữ cảnh (minh họa cú pháp kiểu Zulip — cần đối chiếu phiên bản cụ thể): `channel:development`, `channel:development topic:"Backend API"`, `from:tai`, `"docker deployment"`.
- Tùy chọn **PGroonga** cho tìm kiếm đa ngôn ngữ tốt hơn (hữu ích nếu cần CJK/ngôn ngữ ngoài tiếng Anh).

**Bài học cho Yumo (`Inference`):** Không tải toàn bộ tin nhắn về trình duyệt để lọc bằng JavaScript. Bắt đầu bằng index DB (`conversationId`, `createdAt`, `senderId`) và tính năng search sẵn có của DBMS đã chọn (MongoDB text index hoặc SQLite FTS5 nếu có *Local-first*); chưa cần dựng cụm search engine riêng (như Elasticsearch/Meilisearch).

---

### 6.3. So sánh Rocket.Chat và Zulip

#### 6.3.1. Bảng so sánh kiến trúc và công nghệ

| Tiêu chí | Rocket.Chat | Zulip |
| :--- | :--- | :--- |
| Backend | Node.js / TypeScript / Meteor | Python / Django |
| Database | MongoDB | PostgreSQL |
| Realtime | WebSocket / DDP | HTTP Long Polling / Tornado |
| Event distribution | Reactivity / Streaming (`DDPStreamer`) | RabbitMQ / Event Queue |
| Mô hình hội thoại | Room / Channel / DM | Stream / Topic / DM |
| Lưu file | GridFS / FileSystem / WebDAV / GCS / S3 | Local / Cloud Storage (tùy cấu hình) |
| Tìm kiếm | Hệ thống tìm kiếm của Rocket.Chat | PostgreSQL FTS / tùy chọn PGroonga |
| Video | WebRTC / tích hợp Jitsi | Không phải trọng tâm kiến trúc chat |
| License tham khảo | **MIT** (Community Edition); Enterprise (`ee/`) riêng | **Apache-2.0** |
| Điểm nổi bật | Hệ thống chat cộng tác đa tính năng | Phân loại hội thoại & đồng bộ sự kiện chặt chẽ |

#### 6.3.2. Đánh giá theo 9 tiêu chí khảo sát mã nguồn mở (`yumo-research-3w.html`)

| Tiêu chí R2 | Rocket.Chat | Zulip | Ghi chú áp dụng cho Yumo |
| :--- | :--- | :--- | :--- |
| **1. Functional** | Bao phủ rộng (DM, nhóm, tệp, tích hợp gọi video) | Mạnh về hội thoại có cấu trúc, lọc & tìm kiếm; yếu về gọi video lõi | Kết hợp ý tưởng: giao tiếp kiểu Rocket.Chat + tư duy lọc/sync kiểu Zulip |
| **2. UI/UX** | Gần với Zalo/Messenger/Slack (quen thuộc người dùng phổ thông) | Đòi hỏi làm quen mô hình *Stream + Topic* | Yumo giữ UI dòng hội thoại liên tục; *Topic* chỉ nên là tùy chọn |
| **3. Architecture** | Monorepo Meteor nhiều package, tách microservices ở mức lớn | Tách rõ Django (nghiệp vụ) vs Tornado (kết nối lâu) qua RabbitMQ | Học nguyên tắc phân tách trách nhiệm; không copy độ phức tạp của cả hai |
| **4. Performance** | Hỗ trợ offload file S3, MongoDB Replica Set; GridFS kém khi tải lớn | Long-polling không chặn worker Django; index search chạy nền | Offload media, xử lý nặng bất đồng bộ, dùng DB index |
| **5. Security** | Kiểm tra quyền room & bảo vệ file URL bằng xác thực/JWT | Phân tách quyền theo stream/private message rõ ràng | Luôn kiểm tra quyền ở Backend cho HTTP, Socket và tệp |
| **6. Maintainability** | Phức tạp do Meteor + monorepo + tách bản Community/Enterprise | Kiến trúc rõ ràng, đồng nhất Apache-2.0 | Nhóm 2 người ưu tiên Modular Monolith ít dịch vụ |
| **7. License** | MIT (Community) + Enterprise riêng (`ee/`) | Apache-2.0 | Chỉ tham khảo ý tưởng, kiểm tra kỹ nếu tái sử dụng mã nguồn |
| **8. Complexity** | Cao nếu clone/sao chép toàn bộ | Cao nếu clone/sao chép toàn bộ Event Queue | Không dùng trực tiếp làm codebase nền; chỉ rút ra pattern |
| **9. Applicability** | Cao cho `CONV`, `MSG`, `GROUP`, `MEDIA`, `CALL` | Cao cho `RTC` (reconnect/cursor), `SEARCH`, tùy chọn `Topic` | Áp dụng chọn lọc qua ADR ở R4 |

#### 6.3.3. Ghi chú license sơ bộ cho các thành phần liên quan

> **Ghi chú:** Đây chỉ là nhận diện sơ bộ từ nguồn chính thức, **không phải kết luận pháp lý**. Kiểm toán đầy đủ *version*, file `LICENSE`/`NOTICE` và *transitive dependencies* được tổng hợp riêng tại `docs/R2-research/license-audit.md`.

| Thành phần | License / trạng thái bảo trì cần lưu ý | Nguồn |
| :--- | :--- | :--- |
| Rocket.Chat Community Edition | **MIT** cho Community; phần Enterprise (`ee/`) dùng license riêng | `E-OSS-RC-04` |
| Zulip | **Apache-2.0** | `E-OSS-ZU-05` |
| Socket.IO / `@socket.io/redis-adapter` | **MIT** | `E-OSS-LIB-01` |
| `ws` / `multer` / `@chatscope/chat-ui-kit-react` | **MIT** | `E-OSS-LIB-02`, `03`, `04` |
| MinIO Community (`minio/minio`) | **GNU AGPLv3**; ngừng release binary 10/2025, **archive read-only 25/04/2026** (không còn duy trì) | `E-OSS-LIB-08` |
| Redis | `<=7.2`: **BSD-3-Clause**; `7.4–7.8`: **RSALv2 / SSPLv1** (*source-available*); `>=8.0`: **RSALv2 / SSPLv1 / AGPLv3** | `E-OSS-LIB-09` |

---

### 6.4. So sánh thư viện bổ trợ ứng viên cho Yumo

#### 6.4.1. Realtime: Socket.IO vs WebSocket thuần (`ws`)

| Tiêu chí | Socket.IO (`E-OSS-LIB-01`) | `ws` thuần (`E-OSS-LIB-02`) |
| :--- | :--- | :--- |
| Giao thức | Giao thức Socket.IO *(không tương thích WebSocket client trần)* | WebSocket chuẩn (RFC 6455) |
| Tự động reconnect | Có sẵn ở client | Tự xây dựng |
| Room & Broadcast | Có sẵn | Tự xây dựng |
| ACK & Retry | Có sẵn (cần cấu hình `retries`/`ackTimeout`) | Tự xây dựng |
| Heartbeat | Có sẵn | Tự quản lý ping/pong |
| Mở rộng nhiều node | Có `@socket.io/redis-adapter` (Pub/Sub) & `@socket.io/redis-streams-adapter` (Streams) | Tự thiết kế cơ chế đồng bộ |
| License | MIT | MIT |
| Độ phức tạp ban đầu | Thấp hơn | Cao hơn |

- **Lưu ý đảm bảo giao nhận (`Fact` — `E-OSS-LIB-01`):** Mặc định Socket.IO chỉ là **`at-most-once`** (nhưng giữ thứ tự trên từng kết nối). Muốn `at-least-once` cần cấu hình ACK + retry ở client kèm chống trùng ở server (`clientMessageId`). Với `@socket.io/redis-adapter` thường, Redis Pub/Sub là *fire-and-forget* (mất sự kiện nếu 1 backend đang ngắt kết nối); cần cân nhắc `@socket.io/redis-streams-adapter` nếu muốn bền vững hơn ở tầng adapter.
- **Ví dụ minh họa (`Proposal` — chưa kèm auth/DB/ACK/validation đầy đủ):**

```javascript
// Server minh họa — KHÔNG cho client tự join room khi chưa kiểm tra membership
import { Server } from "socket.io";

const io = new Server(httpServer, {
  cors: { origin: "http://localhost:3000", credentials: true }
});

io.on("connection", (socket) => {
  socket.on("conversation:join", async ({ conversationId }) => {
    // 1. Xác thực phiên & kiểm tra quyền thành viên trước khi join
    socket.join(`conversation:${conversationId}`);
  });

  socket.on("message:send", async (message) => {
    // 1. Kiểm tra quyền gửi & validate
    // 2. Lưu message vào DB (chống trùng theo clientMessageId)
    // 3. Phát tới đúng room sau khi lưu thành công + trả ACK
    io.to(`conversation:${message.conversationId}`).emit("message:new", message);
  });
});
```

```javascript
// Client minh họa
import { io } from "socket.io-client";

const socket = io("http://localhost:4000", { autoConnect: true, reconnection: true });
socket.on("message:new", (message) => {
  console.log("New message:", message);
});
```

**Nhận định đề xuất (`Proposal`):** Với thời hạn môn học ~10 tuần, đề xuất ưu tiên **Socket.IO** để tập trung vào nghiệp vụ, đồng bộ và WebRTC signaling thay vì tự viết lại reconnect/room/ACK.

#### 6.4.2. Thư viện UI chat: ChatScope Chat UI Kit React (`E-OSS-LIB-03`)

- `@chatscope/chat-ui-kit-react` (`2.1.1`, **MIT**) cung cấp sẵn các khối UI chat React (`MainContainer`, `Sidebar`, `ConversationHeader`, `MessageList`, `Message`, `MessageInput`, `Avatar`, `TypingIndicator`).
- **Giới hạn:** Chỉ giải quyết tầng giao diện, **không** bao gồm DB/realtime/state sync.
- **Lưu ý cho R5 (Frontend — Trần Ngọc Tấn):** Đánh giá khả năng tùy biến style để khớp Design System riêng của Yumo (bảng màu thương hiệu Gold `#FFAE0C` / Dark `#111111` / Cream `#FFF6E3` theo [governance.md](../R0-foundation/governance.md)), responsive `3 cột → 1 cột` và WCAG AA trước khi chốt dùng thư viện hay tự dựng component.

```jsx
// Ví dụ minh họa tối thiểu (Proposal)
import { MainContainer, ChatContainer, MessageList, Message, MessageInput } from "@chatscope/chat-ui-kit-react";

function ChatWindow() {
  return (
    <div style={{ height: "600px" }}>
      <MainContainer>
        <ChatContainer>
          <MessageList>
            <Message model={{ message: "Xin chào!", sender: "Tai", direction: "incoming" }} />
          </MessageList>
          <MessageInput placeholder="Nhập tin nhắn..." />
        </ChatContainer>
      </MainContainer>
    </div>
  );
}
```

#### 6.4.3. Xử lý và lưu trữ tệp: Multer vs AWS S3 SDK vs Cloudinary

Ba công cụ **không hoàn toàn thay thế nhau**:

| Công cụ | Vai trò thực tế | Khi nào dùng | Nguồn |
| :--- | :--- | :--- | :--- |
| **Multer** | Middleware Express nhận `multipart/form-data` (lưu tạm RAM/disk) | Khi backend trực tiếp nhận tệp upload trước khi kiểm tra/chuyển tiếp | `E-OSS-LIB-04` |
| **AWS S3 SDK v3** | Giao tiếp object storage chuẩn S3 & cấp *presigned URL* | Lưu tệp ngoài DB, độc lập nhà cung cấp (S3 hoặc S3-compatible) | `E-OSS-LIB-05` |
| **Cloudinary** | Dịch vụ cloud xử lý ảnh/video/CDN | Khi cần resize/thumbnail/chuyển mã tự động *(kiểm tra hạn mức free tier & điều khoản `[unverified]`)* | `E-OSS-LIB-06` |

```mermaid
sequenceDiagram
    participant C as React Client
    participant B as Node.js Backend
    participant S as S3-compatible Storage
    participant DB as Database
    participant R as Socket.IO
    participant O as Other Chat Members

    C->>B: 1. Request upload
    B->>B: 2. Verify permission & metadata
    B-->>C: 3. Return presigned URL
    C->>S: 4. Upload directly
    S-->>C: Upload success
    C->>B: 5. Confirm upload / create attachment
    B->>DB: Save file metadata & message
    B->>R: 6. Emit message event
    R-->>O: Notify other members
```

**Nhận định đề xuất (`Proposal`):** Thiết kế *storage interface* tương thích S3 để không khóa chặt nhà cung cấp; dùng Multer nếu cần backend nhận trực tiếp cho quy mô nhỏ/local disk. Không mặc định chốt MinIO do đã archive (`E-OSS-LIB-08`).

---

### 6.5. Đối chiếu Feature Catalog R1 & ghi nhận mâu thuẫn / chênh lệch tài liệu

#### 6.5.1. Truy vết nhanh sang Feature ID R1

| Chủ đề khảo sát R2 Phần B | Feature ID liên quan ([feature-catalog.md](../R1-project-foundation/feature-catalog.md)) | Giá trị áp dụng chính |
| :--- | :--- | :--- |
| Mô hình Room / DM / Message | `CONV-01..05`, `MSG-01..04`, `GROUP-01..06` | Tham khảo cấu trúc phân tách `User / Conversation / Member / Message / Attachment` |
| Topic tùy chọn | `GROUP-07..08` *(tham khảo mở rộng)* | Ý tưởng *Stream + Topic* của Zulip (không bắt buộc cho v1.0) |
| Realtime, Room, Broadcast, Reconnect | `RTC-01..06`, `MSG-05..09`, `DEVICE-04..06` | Chọn ứng viên `Socket.IO` + `Redis Adapter`; học `cursor`/`last_event_id` & chống trùng `clientMessageId` |
| Upload, Storage, Metadata | `MEDIA-01..04`, `MEDIA-07..08` | Tách metadata khỏi binary; lớp storage S3-compatible hoặc local disk (tránh GridFS cho tải lớn) |
| Tìm kiếm phía server | `SEARCH-01..05` | Index DB & FTS phía server/local thay vì lọc JS toàn bộ lịch sử trên trình duyệt |
| Gọi video 1-1 & mở rộng nhóm | `CALL-01..09`, `NOTI-04` | WebRTC 1-1 P2P qua Socket.IO signaling + STUN/TURN (MVP); Jitsi/SFU chỉ cho mở rộng `M3` |
| Hạ tầng, mở rộng, queue & bảo mật | `INFRA-01..06`, `PRIV-01`, `PRIV-03`, `PRIV-05` | Modular Monolith, Nginx, Redis Adapter/Cache, JWT/AuthZ trước khi join room hoặc tải tệp |

#### 6.5.2. Mâu thuẫn & chênh lệch cần nhóm thống nhất (theo [quality-gates.md](../R0-foundation/quality-gates.md))

| STT | Điểm chênh / Xung đột | Nguồn A | Nguồn B | Hướng xử lý đề xuất (không tự ý chốt) |
|---:| :--- | :--- | :--- | :--- |
| 1 | **Hệ quản trị CSDL chính** | Đề bài `.docx` & R1 (`INFRA-01`, `MSG-03`): nêu **MongoDB (NoSQL)** cho Message Logs | Tài liệu này so sánh song song **MongoDB** (Rocket.Chat) vs **PostgreSQL** (Zulip) | Giữ dạng đầu vào tham khảo; chốt chính thức tại `technology-evaluation.md` và **ADR R4** (bao gồm bài toán MongoDB thuần vs Hybrid Local-first). |
| 2 | **Quy ước đặt tên event realtime** | [yumo-research-3w.html](../references/yumo-research-3w.html) dùng dấu chấm (`message.send`, `message.created`, `message.ack`) | Bản nháp này gợi ý dấu hai chấm (`message:send`, `message:new`, `message:ack`) | Chốt **1 quy ước duy nhất** trong `docs/R4-architecture/api/events.md`. |
| 3 | **Vai trò Object Storage vs `MEDIA-09` (`Won't`)** | R1 [feature-catalog.md](../R1-project-foundation/feature-catalog.md): `MEDIA-09` (kho media tập trung lâu dài phía Yumo) là **`Won't`**; sao lưu là `MEDIA-06` (*Drive Backup*) | Bản nháp gợi ý S3-compatible làm kho lưu trữ tệp chính | Phân định rõ ở R4: storage server phục vụ **truyền nhận tệp cho người nhận (`MEDIA-07`) / lưu tạm TTL**, tách khỏi sao lưu dài hạn Google Drive (`MEDIA-06`) và *Device Drop* (`MEDIA-10`). |
| 4 | **Thư viện UI `ChatScope` vs Design System riêng** | [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html): Design System riêng; [governance.md](../R0-foundation/governance.md): tông Gold `#FFAE0C` | Mục 6.4.2 gợi ý dùng `@chatscope/chat-ui-kit-react` | Thành viên A (R5) kiểm tra khả năng tùy biến theme/WCAG AA của ChatScope so với tự dựng component bằng Tailwind/CSS. |

---

## 7. Giới hạn nghiên cứu (Limitations)

1. **Chưa clone, build hoặc benchmark mã nguồn thực tế:** Nghiên cứu dựa trên tài liệu chính thức và trang repository; không có số liệu benchmark hiệu năng của Rocket.Chat hay Zulip, và **không** lấy số liệu bên thứ ba làm kết quả của Yumo.
2. **Kiến trúc đóng/nội bộ chi tiết:** Các sơ đồ và JSON minh họa là mô hình khái quát (`Proposal`), không phản ánh toàn bộ collection/bảng/package thực tế của hai dự án.
3. **Chưa kiểm toán đầy đủ dependencies & quota dịch vụ ngoài:** Chưa rà soát *transitive dependencies* (thuộc `license-audit.md`) và chưa kiểm chứng hạn mức free tier thực tế của Cloudinary / TURN hosted (Metered.ca) / S3-compatible thay thế MinIO (`SeaweedFS`, `Garage`, `RustFS`).
4. **Chưa thực nghiệm mạng thật:** Rủi ro NAT đối xứng cho WebRTC, CORS cho presigned URL và sticky session qua Nginx chưa thể xác minh chỉ bằng đọc tài liệu — bắt buộc chuyển sang PoC R6.

---

## 8. Kết luận (Conclusion)

Rocket.Chat và Zulip cung cấp hai góc nhìn bổ sung rõ rệt cho Yumo:
- **Rocket.Chat** phù hợp để học cách xây dựng ứng dụng chat cộng tác đa chức năng (DM/nhóm, tệp tách khỏi DB qua object storage, bảo vệ URL tệp, phân biệt signaling WebRTC với SFU).
- **Zulip** phù hợp để học cách phân tách trách nhiệm (nghiệp vụ vs kết nối realtime lâu dài), quản lý luồng sự kiện (`queue_id` / `last_event_id` / phục hồi trạng thái), mô hình *Topic* và tìm kiếm bằng index DB phía server.

Đối với phạm vi môn học R1, **Yumo giữ nguyên yêu cầu tự triển khai WebRTC 1-1 P2P** với signaling qua kênh realtime và cấu hình STUN/TURN; Jitsi/SFU chỉ là hướng mở rộng cho gọi nhóm (`M3`). Với thời hạn ~10 tuần và 2 thành viên, việc học *pattern* chọn lọc kết hợp **Modular Monolith** và thư viện **Socket.IO** (đề xuất) là khả thi hơn nhiều so với sao chép nguyên kiến trúc của Rocket.Chat hoặc Zulip. Mọi quyết định cuối cùng về stack, database, storage và topology vẫn phải đi qua `technology-evaluation.md`, `license-audit.md`, **ADR (R4)** và **PoC (R6)**.

---

## 9. Đề xuất chuyển tiếp (Recommendation)

### 9.1. Đầu vào gợi ý cho R4 và ADR (`Proposal`)

1. **Mô hình dữ liệu khái niệm (xem xét trong `database.md`):** Tách rõ `User`, `Conversation` (DM/group), `ConversationMember` (vai trò, thời điểm tham gia, trạng thái đọc), `Message`, `Attachment` (metadata + `storageKey`), và tùy chọn `Topic` (chỉ khi cần mở rộng). Quyết định MongoDB vs PostgreSQL và khóa/index/phân trang chốt bằng ADR R4.
2. **Quy ước Event Naming (chốt trong `api/events.md`):** Thống nhất **1 chuẩn** (`domain.action` theo `yumo-research-3w.html` hoặc `domain:action` theo bản nháp này) cho các nhóm sự kiện: `message`, `typing`, `presence`, `call` (`invite`, `offer`, `answer`, `ice-candidate`, `end`, `reject`). Luôn kèm xác thực, quyền room, ACK và xử lý lỗi.
3. **Reconnect và đồng bộ (`sync-strategy.md`):** DB là nguồn dữ liệu chuẩn; mỗi tin nhắn có ID ổn định + `clientMessageId` chống trùng; client giữ cursor và sau reconnect gọi API lấy tin mới hơn cursor rồi gộp loại trùng; xác thực lại membership trước khi join lại room.
4. **Mở rộng nhiều backend (`architecture.md`):** Phân phối broadcast qua Redis Adapter (hoặc đánh giá Redis Streams Adapter); cân nhắc sticky session ở Nginx nếu giữ HTTP long-polling fallback.

### 9.2. Những thành phần không nên sao chép & gợi ý Modular Monolith

| Không nên sao chép | Lý do |
| :--- | :--- |
| Toàn bộ Meteor/DDP của Rocket.Chat | Quá nhiều thành phần và rào cản học tập cao so với nhu cầu |
| Monorepo và hệ thống package phức tạp | Khó quản lý với nhóm 2 người |
| Microservices phân chia quá chi tiết | Tăng độ khó Docker Compose, mạng và debug |
| Apps Engine của Rocket.Chat | Ngoài phạm vi MVP (`AI-02` Plugin là `Won't`) |
| Federation / Matrix | Ngoài phạm vi đề tài |
| Event Queue hoàn chỉnh của Zulip | Khó triển khai & kiểm thử trong thời hạn môn học |
| Initial state sync phức tạp của Zulip | Có thể khởi đầu bằng REST API + cursor đơn giản |
| PostgreSQL FTS + PGroonga ngay từ đầu | Chưa cần search đa ngôn ngữ phức tạp ở MVP |
| Tự xây dựng SFU gọi nhóm | Khối lượng công việc quá lớn |
| GridFS cho toàn bộ tệp lớn | Tăng tải DB và backup; ưu tiên storage tách riêng |

```text
yumo-backend/ (cấu trúc Modular Monolith gợi ý — Proposal cho R4)
├── modules/
│   ├── auth/
│   ├── users/
│   ├── conversations/
│   ├── messages/
│   ├── attachments/
│   ├── notifications/
│   └── calls/
├── realtime/
│   ├── socket.js
│   └── events.js
├── database/
├── middleware/
└── app.js
```

### 9.3. Sơ đồ kiến trúc khái niệm cho R4 (`Proposal`)

#### Luồng gọi 1-1 MVP (WebRTC P2P)

```mermaid
flowchart LR
    A["Client A (React + WebRTC)"] <-->|SDP / ICE via Socket.IO| S["Node.js Signaling (Socket.IO)"]
    S <-->|SDP / ICE via Socket.IO| B["Client B (React + WebRTC)"]
    A <-->|Media P2P khi có thể| B
    A -->|ICE / TURN relay khi cần| T["STUN / TURN"]
    T -->|TURN relay| B
    B -->|ICE / TURN relay khi cần| T
    T -->|TURN relay| A
    S --- D[("Database: user / call metadata")]
```

#### Các thành phần hạ tầng khái niệm để ADR R4 xem xét

```mermaid
flowchart TB
    C["React Client"] <--> N["Nginx / Reverse Proxy"]
    N <--> B1["Node.js Backend 1 (REST + Socket.IO)"]
    N -.->|Khi scale nhiều instance| B2["Node.js Backend 2"]
    B1 <--> DB[("Database")]
    B2 <--> DB
    B1 <--> FS[("S3-compatible Object Storage")]
    B2 <--> FS
    B1 -.->|Khi scale nhiều instance| R[("Redis Adapter / Pub-Sub")]
    B2 -.->|Khi scale nhiều instance| R
```

*(Sơ đồ không mặc định chốt MongoDB hay PostgreSQL, MinIO hay storage thay thế, hay WebSocket-only vs long-polling fallback.)*

### 9.4. Danh sách 6 điểm chuyển sang kiểm chứng PoC ở R6

| # | Hạng mục PoC (R6) | Rủi ro cần kiểm chứng | Mục tiêu & bằng chứng cần thu thập |
|---:| :--- | :--- | :--- |
| 1 | **WebRTC 1-1 qua mạng khác NAT** | P2P thất bại sau NAT đối xứng/firewall chặt | Thử gọi 1-1 giữa 2 mạng khác nhau (ví dụ Wi-Fi và 4G) với STUN; bổ sung TURN (`coturn` hoặc dịch vụ có quota) và xác nhận relay hoạt động |
| 2 | **Socket.IO + Redis Adapter + Nginx** | Broadcast lỡ sang backend khác; long-polling lỗi khi thiếu sticky session | Chạy ≥2 container backend sau Nginx; Client A ở BE1, Client B ở BE2; kiểm tra broadcast 2 chiều, sticky session và reconnect khi restart 1 container |
| 3 | **S3 Presigned URL / CORS & storage thay thế** | Trình duyệt chặn upload do sai CORS/header ký; MinIO Community đã archive | Upload trực tiếp ảnh/PDF từ FE lên S3-compatible storage qua presigned URL; kiểm tra CORS/quyền/download; so sánh ít nhất 1 lựa chọn còn bảo trì |
| 4 | **Reconnect và chống trùng tin** | Gửi lặp hoặc sót tin khi rớt mạng ngắn / ACK đến muộn | Ngắt mạng client, gửi tin từ client còn lại, bật mạng lại và đồng bộ theo cursor; xác nhận không mất tin và không trùng theo `clientMessageId` |
| 5 | **Signaling khi có nhiều backend** | Offer/Answer/ICE lạc instance khi 2 peer ở 2 backend | Đặt 2 client ở 2 backend; gửi `invite`, `offer`, `answer`, `ice-candidate` qua Redis Adapter; kiểm tra bắt tay & kết thúc cuộc gọi nhất quán |
| 6 | **License & transitive dependencies** | License đổi theo version, thư mục `ee/` hoặc gói phụ thuộc | Đối chiếu đúng version, `LICENSE`/`NOTICE` và cây dependency trong `license-audit.md` |

> **Ranh giới R7:** Tài liệu này không ấn định lịch theo tuần hay sprint. Thứ tự triển khai, milestone và buffer kiểm thử sẽ được lập trong `docs/R7-development-planning/development-roadmap.md` và `sprint-plan.md`.

---

## 10. Checklist Quality Gate (`R0-QG-01`)

- [x] Mục đích rõ ràng (mục 1–2).
- [x] Có phạm vi bao gồm & không bao gồm (mục 3).
- [x] Có nguồn tham khảo chính thức, URL, phiên bản/mốc và ngày truy cập `2027-01-02` (mục 5).
- [x] Phân tách rõ `Fact` / `Inference` / `Proposal` và đánh dấu `[unverified]` cho điểm chưa kiểm chứng.
- [x] Kết luận bám sát bằng chứng, không vượt dữ liệu (mục 7–8).
- [x] Có Owner & Reviewer rõ trong metadata header.
- [x] Giảm trùng lặp, dẫn link chéo sang `license-audit.md`, `technology-evaluation.md`, R4, R6, R7.
- [x] Đã ghi nhận các điểm mâu thuẫn/chênh lệch với R0/R1 thay vì tự ý chốt (mục 6.5.2).
- [x] Truy vết tới Feature ID R1 và danh sách PoC R6 (mục 6.5.1, 9.4).
- [ ] **Chờ Owner xác nhận & Reviewer kiểm duyệt chéo** (sau đó mới đồng bộ nguồn `E-OSS-*` sang [research-references.md](./research-references.md) và chuyển trạng thái sang `In Review` → `Approved`).

---

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.2.0` | `2027-01-02` | Nguyễn Văn Tài *(chuẩn hóa cấu trúc theo R0 với hỗ trợ AI)* | Chuyển thành tài liệu tuân thủ `R0-DOC-01` (1 thẻ H1, metadata header, link tương đối, trích dẫn kèm ngày truy cập), `R0-RES-01` (9 mục bắt buộc, đánh giá 9 tiêu chí OSS, mã nguồn `E-OSS-*`), bổ sung bảng truy vết R1, bảng 4 điểm mâu thuẫn cần thống nhất và checklist Quality Gate; xác minh thực tế license Redis/Rocket.Chat/Zulip/Socket.IO/`ws`/`multer`/ChatScope và trạng thái archive của MinIO (`25/04/2026`). |
| `0.1.0` | `2027-01-02` | Nguyễn Văn Tài | Bản nháp phân tích Rocket.Chat, Zulip và thư viện bổ trợ đầu vào. |
