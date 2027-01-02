# Yumo — Nghiên cứu khả thi kỹ thuật (Feasibility Study)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R2-FEAS-01` |
| Trạng thái | `Draft` *(chuẩn hóa theo chuẩn R0 & góp ý review — chờ Nguyễn Văn Tài xác nhận & đính kèm link PR/commit gửi Trần Ngọc Tấn kiểm duyệt chéo)* |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2027-01-02` |
| Cập nhật gần nhất | `2027-01-02` |
| Owner | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Reviewer | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Link PR / Commit gửi duyệt | *`TBD` — đính kèm khi mở PR từ nhánh `Research`* |
| Nguồn tham chiếu | [research-methodology.md](../R0-foundation/research-methodology.md), [documentation-standard.md](../R0-foundation/documentation-standard.md), [quality-gates.md](../R0-foundation/quality-gates.md), [project-scope.md](../R1-project-foundation/project-scope.md), [feature-catalog.md](../R1-project-foundation/feature-catalog.md), [open-source-analysis.md](./open-source-analysis.md), [technology-evaluation.md](./technology-evaluation.md), [research-references.md](./research-references.md), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) |

> **Phạm vi & nguyên tắc:** Tài liệu này thuộc **R2 Phần B**, đánh giá tính khả thi của 4 giả định kỹ thuật cốt lõi trong [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) và cung cấp đầu vào cho R4/ADR cũng như kế hoạch PoC R6 (`docs/R6-validation/`). Mọi mục chưa có bằng chứng chạy thực tế đều được đánh dấu **`Pending PoC (R6)`** — không coi giả thuyết hay thông số free tier là cam kết cố định.

---

## 1. Câu hỏi nghiên cứu (Research Question)

Bốn nghi vấn kỹ thuật lớn nhất từ cấu hình tham khảo của **Yumo** có khả thi trong ràng buộc nhóm 2 thành viên và chi phí **0 đồng / không nhập thẻ** hay không:

1. Lưu dữ liệu phía client: **OPFS** trên Web/PWA hay **Tauri** trên Desktop?
2. **Dò thiết bị LAN** và kết nối **WebRTC P2P** qua NAT/Firewall khác mạng có khả thi không?
3. Có thể triển khai **0 đồng** mà vẫn có **HTTPS hợp lệ cho Passkey / WebAuthn** không?
4. Có thể **tìm kiếm nội dung tin nhắn** khi bật mã hóa đầu cuối (**E2EE**) hay không?

---

## 2. Mục tiêu nghiên cứu (Objective)

- Tách bạch rõ **khả thi kỹ thuật** với **phù hợp phạm vi MVP môn học** theo [project-scope.md](../R1-project-foundation/project-scope.md) và [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`).
- Xác định giới hạn thực tế của trình duyệt, NAT/TURN, chính sách free tier (Render, Railway, Cloudflare) tại mốc `2027-01-02` và xung đột giữa E2EE với tìm kiếm phía server.
- Đóng gói danh sách kịch bản kiểm chứng **`Pending PoC (R6)`** có **người phụ trách rõ (Tấn / Tài)**, liên kết **ADR dự kiến** và **tiêu chí đạt tối thiểu**.

---

## 3. Phạm vi nghiên cứu (Scope)

- **Bao gồm:**
  - Phân tích khả thi cho 4 nghi vấn kỹ thuật nêu tại mục 1 (liên quan `INFRA-08`, `MEDIA-05`, `MEDIA-10`, `CALL-01..07`, `AUTH-02/05`, `PRIV-04/07`, `SEARCH-05..06`, `DEVICE-04..06`).
  - Đối chiếu chính sách free tier/hạ tầng phục vụ demo HTTPS & WebSocket (`Cloudflare Tunnel`, `Render Free`, `Railway Free`, `Nginx + Let's Encrypt`).
  - Tổng hợp đầu vào cho R4/ADR và bảng PoC R6 kèm phân công phụ trách.
- **Không bao gồm:**
  - Chấm điểm so sánh công nghệ theo trọng số (xem [technology-evaluation.md](./technology-evaluation.md)).
  - Khảo sát Rocket.Chat / Zulip (xem [open-source-analysis.md](./open-source-analysis.md)).
  - Kiểm toán giấy phép chi tiết & transitive dependencies (xem [license-audit.md](./license-audit.md)).
  - Thiết kế chi tiết mô hình đe dọa / API / schema / mật mã học (thuộc `docs/R4-architecture/`).
  - Thực thi PoC thực tế (thuộc `docs/R6-validation/` — tất cả đang ở trạng thái **`Pending PoC (R6)`**).

---

## 4. Phương pháp nghiên cứu và nguyên tắc đánh giá (Methodology)

### 4.1. Bối cảnh lấy từ cấu hình tham khảo

- **Web:** React, TypeScript, Vite, PWA (*dự kiến dùng SQLite WASM/OPFS*).
- **Desktop:** Tauri + Rust, bản cài riêng (*dự kiến dùng SQLite trên đĩa*).
- **Backend & lưu trữ:** Express.js + TypeScript + Socket.IO; MongoDB, Redis, SQLite; Docker Compose, Nginx, BullMQ; file lưu ổ đĩa cục bộ hoặc object storage S3-compatible.
- **Tính năng mở rộng:** *Local-first*, *Drive Backup*, *Device Drop*, *Passkey/TOTP*, *E2EE Secret Chat*.

### 4.2. Nguyên tắc đánh giá

- Phân tách rõ **`Fact`** (từ tài liệu chính thức), **`Inference`** (diễn giải kỹ thuật) và **`Proposal`** (đề xuất cho Yumo).
- Không coi dịch vụ miễn phí là có uptime, dung lượng hoặc băng thông vô hạn; luôn gắn **ngày kiểm tra `2027-01-02`** và nhắc kiểm tra lại ngay trước ngày demo.
- Không coi STUN là phương án thay thế TURN; không coi OPFS là ổ đĩa người dùng quản lý trực tiếp; không đưa Tauri, E2EE hay gọi nhóm SFU vào MVP môn học khi R1 xếp ở `M3`/`Could`/`Won't`.
- Các điểm chưa có bằng chứng chạy trong môi trường Yumo được gắn **`Pending PoC (R6)`**.

---

## 5. Bằng chứng và nguồn tham khảo (Evidence)

Các mã `E-FEAS-*` dùng để đồng bộ sang mục **Phần B** của [research-references.md](./research-references.md) sau khi Owner rà soát. **Lưu ý:** các nguồn giá/chính sách miễn phí (`E-FEAS-HOST-02..05`) được kiểm tra ngày `2027-01-02` và **phải xác minh lại ngay trước ngày demo / trước khi xuất bản lên `main`**.

| Evidence ID | Nhóm | Nguồn tham khảo & Phiên bản | Ngày truy cập | Phân loại | Dữ kiện chính / Ghi chú |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `E-FEAS-FS-01` | OPFS & Storage | [MDN — OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system) · [Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API) · [Quotas & Eviction](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) · [persist()](https://developer.mozilla.org/en-US/docs/Web/API/StorageManager/persist) — Phiên bản: Web API (live) | `2027-01-02` | `Fact` | OPFS chỉ hoạt động trong *secure context*, tách biệt theo origin, chịu quota/eviction; `persist()` có thể bị trình duyệt từ chối |
| `E-FEAS-FS-02` | SQLite WASM | [SQLite WASM — Persistence](https://sqlite.org/wasm/doc/tip/persistence.md) — Phiên bản: tip | `2027-01-02` | `Fact` | OPFS sync access handle chạy trong Web Worker; hỗ trợ lưu cục bộ phía trình duyệt |
| `E-FEAS-FS-03` | Tauri | [Tauri — File System Plugin](https://tauri.app/plugin/file-system/) — Phiên bản: v2 | `2027-01-02` | `Fact` | Truy cập file theo *capability* và *path scope* giới hạn mặc định; cần runtime Rust & packaging riêng |
| `E-FEAS-RTC-01` | WebRTC / NAT | [WebRTC Peer Connections](https://webrtc.org/getting-started/peer-connections) · [MDN WebRTC Protocols](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols) · [RFC 8835](https://www.rfc-editor.org/rfc/rfc8835.html) · [Twilio STUN/TURN](https://www.twilio.com/en-us/stun-turn) — Phiên bản: current | `2027-01-02` | `Fact` | WebRTC không quy định signaling; STUN khám phá địa chỉ công khai, TURN relay khi NAT/firewall chặn P2P |
| `E-FEAS-AUTH-01` | Auth / WebAuthn | [MDN — WebAuthn API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API) · [Secure Contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) — Phiên bản: Web API (live) | `2027-01-02` | `Fact` | Bắt buộc *secure context* (HTTPS hoặc `localhost` khi dev); credential gắn với `origin` và `RP ID` |
| `E-FEAS-HOST-01` | TLS | [Let's Encrypt — FAQ](https://letsencrypt.org/docs/faq/) · [Challenge Types](https://letsencrypt.org/docs/challenge-types/) — Phiên bản: live | `2027-01-02` | `Fact` | Chứng chỉ TLS miễn phí; HTTP-01 cần mở port 80, DNS-01 không cần mở port 80 |
| `E-FEAS-HOST-02` | Cloudflare | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) · [Tunnels FAQ](https://developers.cloudflare.com/cloudflare-one/faq/cloudflare-tunnels-faq/) · [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) · [Connector Selection](https://developers.cloudflare.com/cloudflare-wan/choose-a-connector/) — Phiên bản: live | `2027-01-02` | `Fact` | Hỗ trợ WebSocket; Quick Tunnel giới hạn **200 concurrent in-flight requests**, hostname ngẫu nhiên, không có uptime SLA, không thay TURN/UDP VoIP — **xác minh lại trước ngày demo** |
| `E-FEAS-HOST-03` | Render | [Render — Free Tier Docs](https://render.com/docs/free) — Phiên bản: live | `2027-01-02` | `Fact` | Spin down sau **15 phút** không có inbound traffic, cold start ~1 phút, **750 instance giờ/tháng**, filesystem ephemeral, free Postgres **1 GB** hết hạn sau **30 ngày** (+14 ngày grace) — **xác minh lại trước ngày demo** |
| `E-FEAS-HOST-04` | Railway | [Railway — Free Plan](https://docs.railway.com/pricing/free-plan) — Phiên bản: live | `2027-01-02` | `Fact` | Free plan **\$5/tháng** usage credit (không cần thẻ), sleep sau **5–10 phút** không có outbound activity, tối đa 1 project / 3 service / 1 vCPU / 0.5 GB RAM / 0.5 GB volume; dừng khi hết credit — **xác minh lại trước ngày demo** |

### Nguồn nội bộ repository (đối chiếu chéo)

- [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html) — cấu hình tham khảo, *Local-first*, *Drive Backup*, *Device Drop* và các điểm cần kiểm chứng sớm.
- [open-source-analysis.md](./open-source-analysis.md) — khảo sát Rocket.Chat & Zulip; khẳng định rõ **module `CALL` MVP phải tự triển khai WebRTC 1-1 P2P, không thay bằng Jitsi/SFU** (mục `6.1.5` & `8`).
- [technology-evaluation.md](./technology-evaluation.md) — bảng chấm điểm 6 lớp; thống nhất hoãn Tauri/SFU/E2EE, chọn Local disk + Docker volume cho MVP và tách Auth/Security sang tài liệu này và `docs/R4-architecture/security.md`.

---

## 6. Kết quả phân tích khả thi (Findings)

### 6.1. Nghi vấn 1 — Lưu file phía client: OPFS (Web/PWA) vs Tauri (Desktop) (`INFRA-08`, `MEDIA-05`)

#### Phân tích kỹ thuật (`Fact` — `E-FEAS-FS-01..03`)

- **OPFS (Origin Private File System):** vùng lưu trữ riêng của một origin trong trình duyệt (chỉ hoạt động trong *secure context*). Tốt cho SQLite WASM (chạy trong Web Worker), cache, file tạm và outbox. **Giới hạn:** không hiện trong File Explorer như Documents/Downloads; chịu quota/eviction; `navigator.storage.persist()` có thể bị từ chối; gắn chặt với `origin` (đổi domain/subdomain không tự chuyển dữ liệu); **không thay thế backup**.
- **Tauri + Rust (Desktop):** truy cập filesystem qua *capability* và *path scope* khai báo trước; kiểm soát tốt hơn đường dẫn cục bộ và tránh browser eviction. **Chi phí:** thêm toolchain Rust, plugin, quyền OS, quy trình build/package và phải duy trì 2 target (Web + Desktop); bản thân Tauri cũng **không** tự giải quyết đồng bộ/xung đột/backup.

| Tiêu chí | OPFS — Web/PWA | Tauri — Desktop |
| :--- | :--- | :--- |
| Cài đặt | Không cần cài app; truy cập qua trình duyệt/PWA | Cần build và cài ứng dụng |
| Lưu dữ liệu nội bộ | Tốt cho cache, SQLite WASM, outbox và file nội bộ | Tốt cho SQLite và file hệ thống |
| Hiển thị trong File Explorer | Không (vùng riêng của origin) | Có thể, tùy đường dẫn và quyền |
| Dung lượng | Theo quota/chính sách trình duyệt | Theo ổ đĩa và giới hạn OS |
| Rủi ro mất dữ liệu | Có thể bị xóa do người dùng hoặc browser eviction | Ít phụ thuộc browser eviction; vẫn có thể mất do lỗi đĩa/gỡ app |
| Độ phức tạp nhóm 2 người | Thấp hơn (giữ React/TS) | Cao hơn (thêm Rust, permissions, packaging) |
| Phù hợp MVP môn học | **Cao** | Thấp nếu không bắt buộc desktop |
| Phù hợp mở rộng `M3` | Trung bình | **Cao** |

**Đề xuất (`Proposal` — `Pending PoC (R6)`):** Bỏ Tauri khỏi MVP môn học; tập trung **Web/PWA trước** (giữ backend/database là nguồn sự thật chính thức, OPFS/IndexedDB dùng làm cache + outbox với `clientMessageId` và trạng thái rõ `pending`/`sent`/`failed`/`synced`). Tauri chuyển sang mở rộng `M3`/tốt nghiệp.

---

### 6.2. Nghi vấn 2 — Dò LAN và WebRTC P2P qua NAT/Firewall (`CALL-01..07`, `MEDIA-10`)

#### Tách 2 bài toán (`Fact` — `E-FEAS-RTC-01`)

- **Dò LAN (`MEDIA-10` — `Could`, `M3`):** trình duyệt web **không** được phép tự quét mạng nội bộ để dò mọi thiết bị. Với Web/PWA, *Device Drop* cần server ghép nối bằng mã/link/QR do người dùng cho phép.
- **WebRTC 1-1 P2P (`CALL-01..07` — `Must`, Level 3):** cần kênh signaling (Socket.IO) để trao đổi `invite`, SDP `offer`/`answer`, ICE `candidate` *(lưu ý quy ước dấu chấm `.` vs dấu hai chấm `:` đang chờ chốt ở `docs/R4-architecture/api/events.md`)*. Media đi trực tiếp P2P khi thành công (không đi qua Socket.IO).

#### STUN, TURN và giới hạn của Cloudflare Tunnel

- **STUN** chỉ giúp khám phá địa chỉ/port public phía sau NAT — **không thay thế TURN** khi gặp symmetric NAT, CGNAT hoặc firewall chặn UDP.
- **TURN** (`coturn` tự host hoặc dịch vụ quản lý như Twilio/Metered — `[unverified quota]` nếu chưa kiểm tra gói hiện hành) làm relay media và tốn băng thông hơn đáng kể; hỗ trợ TCP/TLS nếu UDP bị chặn.
- **Cloudflare Tunnel** (`E-FEAS-HOST-02`) phù hợp expose Web/PWA, REST API và Socket.IO signaling (hỗ trợ WebSocket), **không** dùng thay TURN server hay chuyển tiếp luồng UDP/VoIP nặng.

**Đề xuất (`Proposal` — `Pending PoC (R6)`):** Giữ đúng phạm vi `CALL` Cấp độ 3 — **WebRTC 1-1 P2P + Socket.IO signaling + STUN/TURN fallback**; không làm tự dò LAN trong MVP Web/PWA; gọi nhóm SFU (Jitsi/LiveKit/mediasoup) để `M3`.

---

### 6.3. Nghi vấn 3 — Deploy 0 đồng và HTTPS cho Passkey / WebAuthn (`AUTH-02/05`, `PRIV-04`)

#### Điều kiện WebAuthn/Passkey, Fallback & Domain/Origin (`Fact` — `E-FEAS-AUTH-01`)

- **Secure context:** triển khai thật bắt buộc **HTTPS** với chứng chỉ tin cậy (`localhost`/loopback chỉ là ngoại lệ khi dev cục bộ).
- **RP ID & Origin:** WebAuthn gắn credential với `origin` và `RP ID`; đổi domain/subdomain làm credential đã đăng ký không dùng được.
- **Lưu ý Fallback (`Proposal`):** Passkey là tùy chọn nâng cao (`M3`/Advanced) — **không** thay thế hoàn toàn đăng nhập email/mật khẩu JWT (`AUTH-02`). Khi thiết bị/trình duyệt người dùng không hỗ trợ Passkey, hoặc mất authenticator, phải có luồng fallback an toàn.
- **Lưu ý Domain / Origin & Cross-Origin:** Ưu tiên đặt **Frontend và Backend/API cùng một `origin`** phía sau **Nginx** hoặc **Named Cloudflare Tunnel** (ví dụ `/api`, `/socket.io`). Nếu bắt buộc tách subdomain/cross-origin (ví dụ `app.domain` và `api.domain`), phải cấu hình đồng bộ **`SameSite`**, **`Secure`**, **`CORS`**, cookie domain và **`RP ID`** (đặt ở root domain hợp lệ) để tránh lỗi phiên JWT, Socket.IO handshake và WebAuthn registration/authentication.

#### Đánh giá các phương án hosting *(số liệu kiểm tra ngày `2027-01-02` — phải xác minh lại ngay trước ngày demo)*

| Phương án | HTTPS / hostname | WebSocket | Giới hạn lưu trữ & uptime (tại `2027-01-02`) | Đánh giá cho Yumo |
| :--- | :--- | :--- | :--- | :--- |
| **Cloudflare Tunnel (Named Tunnel)** | Hostname ổn định trên domain quản lý bởi Cloudflare (có Free plan) | Hỗ trợ WebSocket | Không cần public IP/inbound port; uptime phụ thuộc máy chạy `cloudflared` và mạng Internet | **Tốt cho demo signaling/API** nếu có domain; không thay TURN |
| **Cloudflare Quick Tunnel** | URL `trycloudflare.com` ngẫu nhiên, đổi mỗi lần chạy | Hỗ trợ nhưng giới hạn | Tối đa **200 concurrent in-flight requests**, không có uptime guarantee, không hỗ trợ UDP/VoIP | Chỉ dùng preview/PoC; **không** dùng làm RP ID cho Passkey |
| **Render Free Web Service** | TLS managed & custom domain | Hỗ trợ WebSocket | Spin down sau **15 phút** không có inbound traffic; cold start ~1 phút; **750 giờ/tháng**; filesystem ephemeral; free Postgres **1 GB** hết hạn sau **30 ngày** (+14 ngày grace) | Chỉ phù hợp preview; **không** hợp chat realtime liên tục/lưu local file |
| **Railway Free** | Domain `*.up.railway.app` | Có thể chạy; giữ kết nối liên tục tốn credit | **\$5/tháng** usage credit (không thẻ); sleep sau **5–10 phút** không outbound; 1 project / 3 service / 1 vCPU / 0.5 GB RAM / 0.5 GB volume; dừng khi hết credit | Chỉ hợp demo ngắn; **không** cam kết always-on 0 đồng |
| **Nginx + Let's Encrypt** (VPS/EC2/máy nhóm) | TLS miễn phí; cần domain & cấu hình renew (HTTP-01 cần port 80; hoặc DNS-01) | Hỗ trợ đầy đủ khi cấu hình Upgrade/Connection đúng | Máy chủ, điện, mạng, IP, domain vẫn có thể tốn chi phí | **Kiểm soát tốt nhất**, nhưng *"cert miễn phí"* ≠ *"hạ tầng miễn phí"* |

**Đề xuất (`Proposal` — `Pending PoC (R6)`):** Dùng `localhost` khi dev; khi demo từ xa ưu tiên **hostname ổn định + HTTPS** (*Named Cloudflare Tunnel* nếu có domain, hoặc *Nginx + Let's Encrypt* trên máy chủ riêng). Không tuyên bố hệ thống chạy 24/7 ở mức 0 đồng nếu chưa xác minh quota/uptime.

---

### 6.4. Nghi vấn 4 — Tìm kiếm trong hệ thống E2EE (`PRIV-07`, `SEARCH-05..06`)

Trong E2EE thực sự, server chỉ lưu ciphertext nên **không thể** chạy full-text search nội dung plaintext, tóm tắt AI phía server hay quét tệp đính kèm phía server *(cần lưu ý E2EE không tự ẩn toàn bộ metadata như người gửi, thời điểm, kích thước)*.

| Phương án | Mô tả | Ưu điểm | Giới hạn |
| :--- | :--- | :--- | :--- |
| **A — Client-side local search** | Client giải mã rồi đánh chỉ mục cục bộ (IndexedDB / SQLite local) | Server không đọc plaintext; tìm offline được trong lịch sử đã tải | Không tìm được tin chưa tải lên máy; mất index nếu browser evict/xóa site data; phải xóa index khi logout/thu hồi thiết bị |
| **B — Hoãn E2EE khỏi MVP** | Dùng HTTPS/TLS, AuthN/AuthZ và kiểm soát truy cập backend *(nói rõ không phải E2EE)* | Search phía server (`SEARCH-05`), đồng bộ đa thiết bị và kiểm thử đơn giản hơn | Server có thể xử lý plaintext theo quyền ứng dụng |
| **C — Searchable Encryption** | Nghiên cứu tìm kiếm mật mã trên ciphertext | Lý thuyết giảm lộ plaintext | Rất phức tạp, có thể lộ access pattern; **không** khuyến nghị tự chế cho đồ án môn học |

**Đề xuất (`Proposal`):** Trong [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`), `PRIV-07` (*E2EE Secret Chat*) đang ở mức **`Could` (`M3`)**, còn `SEARCH-06` (*tìm toàn bộ lịch sử trên server khi chỉ lưu cục bộ*) là **`Won't`**. Vì vậy **khuyến nghị hoãn E2EE sang mở rộng `M3`**; ở MVP chỉ dùng TLS/HTTPS + AuthZ và search phía server. Nếu sau này nhóm chốt đưa E2EE vào phạm vi, phải áp dụng **Phương án A** và ghi rõ giới hạn trên UI.

---

### 6.5. Bảng tổng hợp kết luận 4 nghi vấn

| Nghi vấn | Kết luận kỹ thuật | Đề xuất cho MVP môn học | Trạng thái |
| :--- | :--- | :--- | :--- |
| **OPFS vs Tauri** | OPFS đủ cho local cache/outbox; Tauri phù hợp desktop/file trực tiếp | **Web/PWA trước; hoãn Tauri** (`M3`) | `Pending PoC (R6)` |
| **LAN / WebRTC NAT** | P2P khả thi nhưng STUN đơn lẻ không đủ; cần TURN fallback | **WebRTC 1-1 + Socket.IO signaling + STUN/TURN**; không tự dò LAN | `Pending PoC (R6)` |
| **Deploy 0 đồng + Passkey** | HTTPS miễn phí khả thi; realtime always-on 0 đồng không được đảm bảo | Hostname ổn định + HTTPS (ưu tiên cùng origin); giữ login JWT fallback | `Pending PoC (R6)` |
| **E2EE Search** | Server không thể FTS plaintext khi chỉ lưu ciphertext | **Hoãn E2EE** (`PRIV-07` là `Could`/`M3`); nếu làm thì chỉ local search | `Pending PoC (R6)` *(nếu kích hoạt)* |

---

## 7. Giới hạn nghiên cứu (Limitations)

1. **Chưa có số liệu thực nghiệm trong môi trường Yumo:** Toàn bộ 4 nghi vấn chưa được chạy thử nghiệm PoC trên mạng trường/4G, trình duyệt mục tiêu hoặc hostname public thật.
2. **Chính sách nhà cung cấp thay đổi liên tục:** Số liệu free tier của **Render, Railway, Cloudflare** (và hạn mức TURN dịch vụ như Metered/Twilio) chỉ có giá trị tham chiếu tại **`2027-01-02`** — bắt buộc đối chiếu lại ngay trước ngày demo.
3. **Không bao phủ thiết kế bảo mật chi tiết:** Threat model, lưu khóa E2EE, CSRF/XSS và thuật toán băm mật khẩu thuộc `docs/R4-architecture/security.md`.
4. **Hồ sơ bằng chứng:** Không đánh giá *"đã khả thi thực tế"* chỉ từ một lần chạy thành công trên cùng Wi-Fi hoặc `localhost`.

---

## 8. Kết luận (Conclusion)

Cả bốn nghi vấn kỹ thuật đều có hướng xử lý khả thi, nhưng **không nên đưa toàn bộ công nghệ tham khảo vào MVP môn học**:

- **OPFS** đáp ứng cache/outbox cho Web/PWA (hoãn **Tauri** sang `M3`).
- **WebRTC 1-1 P2P** đáp ứng `CALL` Level 3 khi tự làm signaling Socket.IO và có **TURN fallback** (không thay bằng Jitsi/SFU, không làm LAN auto-scan).
- **HTTPS miễn phí** khả thi cho Passkey nhưng **uptime/resource 0 đồng liên tục không được đảm bảo**; ưu tiên cùng origin qua Nginx/Named Cloudflare Tunnel và luôn có fallback mật khẩu JWT.
- **E2EE** mâu thuẫn với FTS phía server; phù hợp hoãn sang `M3` (`Could`), hoặc chỉ tìm kiếm cục bộ trên dữ liệu đã tải.

---

## 9. Đề xuất chuyển tiếp (Recommendation)

### 9.1. Đầu vào chuyển sang R4 & ADR dự kiến (`docs/decisions/`)

Các mục dưới đây đều ở trạng thái **`Proposed`**, cần đối chiếu phạm vi R1 và kết quả PoC R6 trước khi chuyển `Accepted`:

1. **Client platform & Local data (`ADR-007-client-local-first.md` — dự kiến):** Web/PWA làm nền tảng MVP; backend/DB là nguồn sự thật đã đồng bộ; OPFS/IndexedDB chỉ giữ cache/outbox; hoãn Tauri sang `M3`.
2. **CALL (`ADR-004-video-call-architecture.md` — dự kiến):** WebRTC 1-1 P2P tự triển khai signaling qua Socket.IO + STUN/TURN; không thay bằng Jitsi/LiveKit/SFU.
3. **Deploy (`ADR-005-deployment-infra.md` — dự kiến):** ưu tiên hostname ổn định, HTTPS, **cùng origin** qua Nginx hoặc Named Cloudflare Tunnel; không cam kết 0 đồng always-on khi chưa xác minh quota.
4. **Auth / Security / E2EE (`ADR-008-auth-security-e2ee.md` — dự kiến, bổ sung cho `docs/R4-architecture/security.md`):** giữ fallback email/mật khẩu JWT khi không có Passkey; cấu hình đồng nhất `SameSite`/CORS/`RP ID` nếu tách subdomain; hoãn `PRIV-07` (E2EE) sang `M3` hoặc ghi rõ giới hạn local search.

### 9.2. Bảng kịch bản PoC bắt buộc chuyển sang R6 (`docs/R6-validation/`)

*Tất cả kịch bản hiện ở trạng thái **`Pending PoC (R6)`**. Các mã `ADR-*` là mã dự kiến (`Proposed`); mã Issue sẽ được tạo và gắn link khi mở milestone R6.*

| ID | Hạng mục PoC | Phụ trách chính | ADR / Feature / Issue | Rủi ro chính | Tiêu chí đạt tối thiểu | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `POC-FS-01` | OPFS + SQLite WASM | **Tấn** *(A — FE)* | `ADR-007` · `INFRA-08`, `MEDIA-05` · *Issue TBD* | Quota, eviction, Worker, khôi phục | Lưu/đọc được sau đóng mở tab trên Chrome/Edge/Firefox; ghi `estimate()`/`persist()`; xử lý khi bị từ chối | `Pending PoC (R6)` |
| `POC-FS-02` | Outbox offline & chống trùng | **Tấn** *(UI outbox)* · **Tài** *(API idempotency)* | `ADR-002`, `ADR-007` · `MSG-09`, `RTC-05` · *Issue TBD* | Tin gửi lại bị trùng hoặc mất | Ngắt mạng, gửi nhiều tin, bật lại; server chỉ tạo 1 bản ghi cho mỗi `clientMessageId` | `Pending PoC (R6)` |
| `POC-CALL-01` | WebRTC 1-1 signaling & LAN pairing | **Tài** *(BE signaling)* · **Tấn** *(FE WebRTC)* | `ADR-004` · `CALL-01..07` · *Issue TBD* | Offer/Answer/ICE lạc phiên hoặc thiếu quyền | Gọi được cùng mạng & khác mạng (Wi-Fi ↔ 4G); kiểm tra quyền & timeout; ghép LAN qua mã/QR nếu test `MEDIA-10` | `Pending PoC (R6)` |
| `POC-CALL-02` | STUN / TURN relay | **Tài** *(B — Infra)* | `ADR-004` · `CALL-01..02` · *Issue TBD* | NAT đối xứng / firewall chặn UDP | Tối thiểu 1 test `iceTransportPolicy: "relay"` thành công; ghi relay candidate, độ trễ & băng thông | `Pending PoC (R6)` |
| `POC-DEP-01` | HTTPS + Passkey (WebAuthn UX & fallback) | **Tấn** *(WebAuthn UX/FE)* · **Tài** *(BE verify)* | `ADR-008` · `AUTH-02/05`, `PRIV-04` · *Issue TBD* | Lệch origin/`RP ID`/CORS/`SameSite`, thiếu Passkey | Đăng ký & xác thực thành công trên hostname HTTPS public (không tính `localhost`); có fallback mật khẩu JWT | `Pending PoC (R6)` |
| `POC-DEP-02` | Nginx / Cloudflare Tunnel + Socket.IO | **Tài** *(B — Infra)* | `ADR-005`, `ADR-002` · `INFRA-02`, `RTC-01/06` · *Issue TBD* | WS upgrade lỗi, reconnect, sleep/cold start | Socket.IO ổn định xuyên phiên demo; ghi lại hành vi khi restart/sleep & kiểm tra không mất DB/file | `Pending PoC (R6)` |
| `POC-E2EE-01` | Crypto/key model & local search *(chỉ khi `PRIV-07` vào scope)* | **Tài** *(crypto/key model)* · **Tấn** *(local index UI)* | `ADR-008` · `PRIV-07`, `SEARCH-05..06` · *Issue TBD* | Mất chỉ mục, thiếu lịch sử ở máy mới | Server chỉ lưu ciphertext; máy đã tải lịch sử tìm offline được; mô tả rõ giới hạn dữ liệu chưa tải | `Pending PoC (R6)` |

#### Hồ sơ bắt buộc lưu sau mỗi PoC

- Commit Git, phiên bản thư viện và cấu hình môi trường thực tế.
- Thiết bị, trình duyệt, hệ điều hành và loại mạng (Wi-Fi / 4G / campus).
- Bước tái hiện, log thực tế, ảnh chụp màn hình và trạng thái Đạt / Không đạt kèm giới hạn.
- Kết luận cập nhật lại ADR (`Accepted` / `Rejected` / phương án thay thế).

### 9.3. Nhắc rà soát trước ngày demo & trước khi publish `main`

- [ ] Kiểm tra lại hạn mức & chính sách free tier hiện hành của **Render, Railway, Cloudflare** ngay trước ngày demo (không dùng số liệu `2027-01-02` làm cam kết cố định).
- [ ] Đối chiếu lại toàn bộ tên file/liên kết trong `docs/R2-research/` (đã xác nhận khớp: `competitor-analysis.md`, `open-source-analysis.md`, `technology-evaluation.md`, `feasibility-study.md`, `license-audit.md`, `research-references.md`).
- [ ] Xác nhận cả `open-source-analysis.md` và `technology-evaluation.md` thống nhất giữ nguyên yêu cầu WebRTC 1-1 P2P (không thay bằng Jitsi/SFU) và chiến lược Local disk volume MVP → S3-compatible abstraction.

---

## 10. Checklist Quality Gate (`R0-QG-01`)

- [x] Mục đích rõ ràng (mục 1–2).
- [x] Có phạm vi bao gồm & không bao gồm (mục 3).
- [x] Có nguồn tham khảo chính thức kèm URL, phiên bản/mốc và ngày truy cập `2027-01-02` (mục 5).
- [x] Đã phân tách `Fact` / `Inference` / `Proposal` và đánh dấu **`Pending PoC (R6)`** cho mọi mục chưa có bằng chứng chạy thật.
- [x] Đã bổ sung lưu ý **fallback mật khẩu JWT** & **cùng origin / `SameSite` / `CORS` / `RP ID`** (mục `6.3`).
- [x] Đã gắn **phụ trách chính (Tấn / Tài)** và **mã ADR dự kiến / Feature ID / Issue** cho toàn bộ 7 PoC (mục `9.2`).
- [x] Đã rà soát chéo tên file và tính nhất quán `CALL`/storage với [open-source-analysis.md](./open-source-analysis.md) và [technology-evaluation.md](./technology-evaluation.md).
- [ ] **Chờ Owner xác nhận, đính kèm link PR/commit gửi Trần Ngọc Tấn kiểm duyệt chéo, đồng bộ `E-FEAS-*` sang [research-references.md](./research-references.md) và kiểm tra lại chính sách Render/Railway/Cloudflare trước ngày demo.**

---

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.2.0` | `2027-01-02` | Nguyễn Văn Tài *(chuẩn hóa theo R0 & góp ý review với hỗ trợ AI)* | Chuẩn hóa theo `R0-DOC-01` (metadata header, 1 H1, link tương đối, LF/UTF-8), `R0-RES-01` (9 mục bắt buộc, mã `E-FEAS-*` kèm ngày truy cập `2027-01-02`); bổ sung phụ trách chính (Tấn/Tài) + ADR dự kiến + `Pending PoC (R6)` cho bảng PoC; xác minh lại free tier Render/Railway/Cloudflare Quick Tunnels (`200` in-flight reqs, `15m`/`30d`, `\$5`/credit); bổ sung lưu ý Passkey fallback & same-origin/`SameSite`/`CORS`/`RP ID`. |
| `0.1.0` | `2027-01-02` | Nguyễn Văn Tài | Bản nháp nghiên cứu khả thi 4 nghi vấn kỹ thuật đầu vào. |
