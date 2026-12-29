# Yumo — Glossary (Bảng thuật ngữ)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R1-GLOS-01` |
| Trạng thái | `Reviewed` *(đã review & chốt — Trần Ngọc Tấn chỉnh sửa dựa trên bản gốc của Nguyễn Văn Tài)* |
| Phiên bản | `1.2.0` |
| Ngày tạo | `2026-12-27` |
| Owner | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Reviewer | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Nguồn tham chiếu | [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [project-scope.md](./project-scope.md), [feature-catalog.md](./feature-catalog.md) |

---

## 1. Mục đích

Thống nhất cách hiểu và cách dùng thuật ngữ trong tài liệu, API, mã nguồn, sơ đồ kiến trúc và báo cáo của **Yumo**. Các định nghĩa dưới đây mô tả **ý nghĩa kỹ thuật chung**; những quy ước riêng đang ở trạng thái đề xuất của Yumo được ghi rõ trong cột *Ghi chú áp dụng*.

---

## 2. Sản phẩm và quản lý dự án

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Yumo** | Tên sản phẩm | Ứng dụng nhắn tin và gọi điện trực tuyến thời gian thực của nhóm. | Đề tài 2 môn Fullstack Web Development; định hướng phát triển lên tốt nghiệp. |
| **Core / Extended / Advanced / Experimental** | 4 tầng phạm vi sản phẩm | Phân tầng chức năng từ bắt buộc môn học (*Core*), tính năng chủ lực mở rộng (*Extended*), nâng cao (*Advanced*) đến thử nghiệm (*Experimental*). | Xem ánh xạ với Level 1–4 và M1–M4 tại [project-roadmap.md](./project-roadmap.md). |
| **MoSCoW** | Phương pháp ưu tiên | Phân loại mức ưu tiên gồm `Must Have`, `Should Have`, `Could Have`, `Won't Have`. | Trong R1, MoSCoW áp dụng cho **bản nộp môn học v1.0**; ghi chú riêng nếu khác ở tốt nghiệp. |
| **Deliverable** | Sản phẩm bàn giao | Các đầu ra bắt buộc khi nộp đồ án (source code, Docker Compose, báo cáo, video, `readme.txt`, `Nhom_X.xlsx`). | Quy định chi tiết tại [project-scope.md](./project-scope.md#6-sản-phẩm-bàn-giao-confirmed). |
| **Acceptance Criteria** | Tiêu chí nghiệm thu | Điều kiện cụ thể, có thể kiểm chứng để xác định một yêu cầu/mốc đã đạt. | Đặc tả chi tiết cho từng FR ở R3. |
| **Out of Scope** | Ngoài phạm vi | Hạng mục chủ động không đưa vào cam kết của phiên bản hiện tại. | Không đồng nghĩa với "ý tưởng tồi"; có thể xem xét ở mốc sau. |
| **ADR** | Bản ghi quyết định kiến trúc | Tài liệu ngắn lưu bối cảnh, phương án, quyết định và hệ quả cho một quyết định lớn. | Lưu tại `docs/decisions/ADR-NNN-*.md`; chỉ đặt `Accepted` khi cả 2 thành viên duyệt. |
| **MVP** | Sản phẩm khả dụng tối thiểu | Phiên bản nhỏ nhất chạy được để kiểm chứng các luồng cốt lõi. | Tương ứng mốc **M1** trong [project-roadmap.md](./project-roadmap.md). |

---

## 3. Người dùng và giao tiếp

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **User** | Người dùng | Tài khoản định danh trong hệ thống. | Phân biệt với **Device** (một User có thể có nhiều Device). |
| **Profile** | Hồ sơ người dùng | Thông tin hiển thị cơ bản (tên hiển thị, avatar, giới thiệu). | Không chứa mật khẩu/token; ứng viên tốt cho Redis cache. |
| **Contact / Friend Request** | Danh bạ / Lời mời kết bạn | Quan hệ liên hệ giữa người dùng và yêu cầu thiết lập bạn bè. | Core L1: tìm theo email/tên, gửi và chấp nhận lời mời. |
| **Conversation** | Cuộc trò chuyện / Hội thoại | Không gian trao đổi chứa chuỗi tin nhắn (1-1 hoặc nhóm). | Một nhóm gắn với một hội thoại nhóm tương ứng. |
| **Group Chat** | Trò chuyện nhóm | Hội thoại gồm nhiều thành viên với vai trò trưởng nhóm. | Core L2: chỉ trưởng nhóm được giải tán; giới hạn số thành viên là `Proposed`. |
| **Multimedia Message / Attachment** | Tin nhắn đa phương tiện / Tệp đính kèm | Tin nhắn chứa hình ảnh, video hoặc tệp tài liệu. | Core L2 yêu cầu gửi ảnh/tệp và preview ảnh trước khi gửi. |
| **Preview** | Xem trước | Hiển thị nội dung thu nhỏ của ảnh/tệp trước khi gửi hoặc khi mở xem. | Tránh gửi nhầm tệp và cải thiện UX. |
| **Presence** | Trạng thái hiện diện | Thông tin tổng hợp về khả năng hoạt động/kết nối của người dùng. | Core L2; phụ thuộc heartbeat/timeout và có thể bị ẩn theo cài đặt riêng tư. |
| **Online / Offline** | Trực tuyến / Ngoại tuyến | Trạng thái có hoặc không có phiên kết nối hoạt động với máy chủ. | Xem mục 12 để phân biệt với *Presence*. |
| **Typing Indicator** | Chỉ báo đang soạn tin | Thông báo thời gian thực cho biết người đối diện đang nhập nội dung. | Core L2 (*"User is typing..."*); tự tắt sau khi dừng nhập/timeout. |
| **Device Drop** | Truyền tệp P2P giữa thiết bị | Ghép nối hai thiết bị, bắt tay qua server rồi truyền tệp trực tiếp ngang hàng. | Thuộc tầng **Extended** (`yumo-cau-hinh-tham-khao.html`). |

---

## 4. Tin nhắn và trạng thái tin nhắn

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Message** | Tin nhắn | Đơn vị nội dung hoặc sự kiện được gửi trong hội thoại. | Cần có định danh duy nhất ngay từ M1. |
| **Message ID** | Định danh tin nhắn | Mã duy nhất gắn cho mỗi tin nhắn (thường do client tạo kèm server ID nếu cần). | Dùng để tham chiếu, sắp xếp, đồng bộ và chống trùng. |
| **Idempotency** | Tính lặp an toàn | Tính chất đảm bảo việc gửi lại cùng một yêu cầu không tạo bản ghi trùng lặp. | Đạt được nhờ kiểm tra khóa duy nhất (như `Message ID`) ở Backend/DB. |
| **Sending / Sent / Delivered / Seen / Failed** | Chuỗi trạng thái tin nhắn | Đang gửi → Đã gửi → Đã nhận → Đã xem (hoặc Lỗi). | Core L1 tối thiểu yêu cầu **Đã gửi** và **Đã xem**. |
| **ACK (Acknowledgement)** | Xác nhận tiếp nhận kỹ thuật | Tín hiệu xác nhận hệ thống/thiết bị đích đã tiếp nhận (hoặc đã lưu) bản tin thành công. | Khác với *Read Receipt* (xác nhận con người đã mở xem). |
| **Read Receipt** | Xác nhận đã đọc | Tín hiệu phát sinh khi người nhận mở/xem hội thoại tới vị trí tin nhắn. | Tương ứng trạng thái *Seen*. |

---

## 5. Dữ liệu và lưu trữ

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Central Database** | CSDL trung tâm | Cơ sở dữ liệu phía máy chủ (đề bài gợi ý **MongoDB**). | Quản lý tài khoản, quan hệ, nhóm, metadata và (theo đề bài) Message Logs. |
| **Message Log** | Nhật ký / Lịch sử tin nhắn | Tập bản ghi tin nhắn bền vững phục vụ tải lại lịch sử hội thoại. | Đề bài nêu dùng MongoDB (NoSQL) cho Message Logs. |
| **Temporary Message Relay / Queue** | Kho/hàng đợi chuyển tiếp tạm | Nơi giữ tạm bản tin chờ chuyển tới thiết bị chưa nhận, sau đó xóa/đánh dấu xong theo ACK hoặc TTL. | Chỉ dùng nếu nhóm chọn mô hình relay/offline queue ở R4. |
| **Local Storage** | Lưu trữ cục bộ (khái niệm chung) | Vùng lưu dữ liệu trên thiết bị người dùng (có thể là file, cache trình duyệt, `localStorage`, OPFS...). | Không nhất thiết có cấu trúc truy vấn như CSDL. |
| **Local Database** | CSDL cục bộ | Hệ quản trị CSDL có cấu trúc chạy ngay trên thiết bị (ví dụ `SQLite`, `SQLite WASM/OPFS`, `IndexedDB`). | Dùng cho định hướng *Local-first* (Extended). |
| **Persistent Storage** | Lưu trữ bền vững | Dữ liệu được giữ lại qua restart tiến trình/dịch vụ (khác RAM/cache tạm). | MongoDB, ổ đĩa tệp, Local DB; không phải Redis Pub/Sub. |
| **Cache** | Bộ nhớ đệm | Dữ liệu tạm lưu trên bộ nhớ nhanh (như **Redis**) để giảm độ trễ và tải cho DB chính. | Phải có TTL và quy tắc làm mới/vô hiệu (*invalidation*). |
| **TTL (Time To Live)** | Thời gian tồn tại | Khoảng thời gian tối đa một mục cache hoặc bản tin tạm được giữ trước khi hết hạn. | Giá trị cụ thể là `Open Question` chốt ở R4. |

---

## 6. Đồng bộ và đa thiết bị

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Local-first** | Ưu tiên cục bộ | Kiến trúc ghi/đọc dữ liệu trên thiết bị trước để phản hồi tức thì, sau đó đồng bộ với server/peer khi có mạng. | Đang cân nhắc phương án **Hybrid với MongoDB** (xem [project-vision.md](./project-vision.md#8-định-hướng-lưu-trữ-dữ-liệu-phân-tích-ở-mức-r1)). |
| **Offline-first** | Ưu tiên ngoại tuyến | Thiết kế đảm bảo ứng dụng vẫn hoạt động hữu ích khi mất mạng và tự đồng bộ khi có mạng lại. | Chồng lấp gần với *Local-first* nhưng nhấn mạnh khả năng chịu mất mạng. |
| **Outbox** | Hàng đợi gửi đi cục bộ | Danh sách tin nhắn/tác vụ đã tạo ở client nhưng chưa được server xác nhận. | Hỗ trợ thử lại (*retry*) an toàn khi mạng chập chờn. |
| **Cursor / Sequence** | Mốc đồng bộ / Số thứ tự | Giá trị đánh dấu vị trí cuối thiết bị đã đồng bộ để chỉ lấy phần phát sinh sau đó. | Giảm băng thông và tránh bỏ sót tin. |
| **Retry** | Thử lại | Cơ chế gửi/xử lý lại khi gặp lỗi tạm thời (nên kết hợp giới hạn lượt & giãn cách). | Luôn đi kèm `Idempotency` để tránh tạo bản sao. |
| **Multi-device** | Đa thiết bị | Một tài khoản hoạt động trên nhiều thiết bị cùng lúc và nhận dữ liệu đồng bộ. | Giới hạn 3 thiết bị/tài khoản đang ở trạng thái `Proposed`. |
| **Device ID** | Định danh thiết bị | Mã duy nhất phân biệt từng thiết bị đã đăng nhập/liên kết với tài khoản. | Cần cho thu hồi phiên và theo dõi trạng thái đồng bộ. |
| **Synchronization** | Đồng bộ | Quá trình đưa dữ liệu giữa các bản sao (server ↔ các thiết bị) về trạng thái nhất quán. | Khác với *Backup* và *Restore*. |
| **Backup / Restore** | Sao lưu / Khôi phục | Tạo bản sao đóng gói tại một thời điểm (*Backup*) và nạp lại bản sao đó lên thiết bị mới/sau sự cố (*Restore*). | Trong Yumo: hướng *Drive Backup* (Extended). |
| **Primary Device** | Thiết bị chính | Thiết bị tin cậy được chọn để xác nhận hoặc chuyển dữ liệu sang thiết bị mới. | Vai trò cụ thể & cơ chế xác nhận chốt ở R4 (`Open Question`). |

---

## 7. Realtime

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Real-time** | Thời gian thực | Sự kiện được truyền và cập nhật gần như tức thì giữa các bên, không cần tải lại trang. | Độ trễ mục tiêu cụ thể sẽ định lượng ở R3 (NFR). |
| **WebSocket** | Giao thức kết nối hai chiều | Giao thức TCP bền vững cho phép client và server đẩy dữ liệu cho nhau bất cứ lúc nào. | Nền tảng cho chat, presence, typing và signaling. |
| **Socket.IO** | Thư viện realtime | Thư viện xây trên WebSocket (kèm fallback, room, ack, reconnect). | Được đề bài gợi ý cho Node.js/ExpressJS. |
| **Redis Pub/Sub** | Cơ chế xuất bản/đăng ký | Kênh truyền thông điệp tức thời giữa nhiều tiến trình qua Redis. | **Không** lưu bền vững cho client offline. |
| **Redis Adapter** | Bộ chuyển tiếp Redis | Thành phần kết nối thư viện realtime (ví dụ Socket.IO) với Redis Pub/Sub để phát tán sự kiện xuyên Backend instance. | Bắt buộc cho **Level 4** khi chạy nhiều container Backend. |

---

## 8. WebRTC

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **WebRTC** | Truyền thông thời gian thực trên Web | Tập chuẩn cho phép truyền audio, video và dữ liệu trực tiếp giữa trình duyệt/thiết bị. | Core **Level 3** (gọi video 1-1). |
| **Signaling / Signaling Server** | Báo hiệu / Máy chủ báo hiệu | Quá trình & máy chủ trao đổi metadata (SDP, ICE candidate) để hai bên bắt tay thiết lập phiên WebRTC. | Không mặc nhiên truyền luồng audio/video. |
| **P2P (Peer-to-Peer)** | Ngang hàng | Hai thiết bị trao đổi media trực tiếp với nhau. | Phù hợp gọi 1-1 và *Device Drop*. |
| **ICE** | Interactive Connectivity Establishment | Cơ chế thu thập và chọn đường kết nối mạng tối ưu giữa hai peer. | Gồm host, srflx (qua STUN) và relay (qua TURN). |
| **STUN** | Session Traversal Utilities for NAT | Máy chủ giúp peer biết địa chỉ IP/cổng công khai phía sau NAT. | Nhẹ, không relay lưu lượng media. |
| **TURN** | Traversal Using Relays around NAT | Máy chủ chuyển tiếp lưu lượng media khi P2P trực tiếp bị chặn bởi NAT/firewall. | Tốn băng thông hơn (ví dụ `coturn` nếu cần). |
| **SFU** | Selective Forwarding Unit | Máy chủ media nhận luồng từ mỗi người và chuyển tiếp chọn lọc cho những người còn lại. | Xem xét ở **M3** nếu P2P mesh không đủ cho gọi nhóm (LiveKit, mediasoup). |

---

## 9. Hạ tầng và khả năng mở rộng

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Docker / Container / Compose** | Công nghệ container & điều phối | Đóng gói ứng dụng thành image cô lập và khởi chạy nhiều service đồng bộ bằng `docker-compose.yml`. | Yêu cầu bắt buộc của đề bài (1 lệnh khởi chạy). |
| **Reverse Proxy / Load Balancer** | Proxy ngược / Cân bằng tải | Thành phần đứng trước Backend để nhận request/WebSocket và phân phối tới nhiều instance (đề xuất **Nginx**). | Yêu cầu bắt buộc của **Level 4**. |
| **Replica / Instance** | Bản chạy / Thực thể dịch vụ | Một tiến trình/container Backend đang phục vụ song song. | Báo cáo L4 cần ảnh log ≥2 container xử lý tin nhắn. |
| **Horizontal Scaling** | Mở rộng ngang | Tăng năng lực đáp ứng bằng cách chạy thêm nhiều instance thay vì chỉ nâng cấu hình 1 máy. | Trọng tâm học thuật của Đề tài 2. |
| **Message Queue** | Hàng đợi thông điệp | Hệ thống trung gian xử lý tác vụ bất đồng bộ nặng (ví dụ RabbitMQ, Kafka, BullMQ). | **Optional** trong Level 4 của đề bài. |
| **High Availability (HA)** | Tính sẵn sàng cao | Khả năng tiếp tục phục vụ khi một thành phần (như 1 Backend instance) gặp lỗi. | Cần lưu ý các điểm lỗi đơn (DB, Redis, 1 node Nginx). |

---

## 10. Bảo mật và quyền riêng tư

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Authentication (AuthN)** | Xác thực | Xác minh danh tính người dùng/thiết bị (là ai). | Core L1: đăng ký/đăng nhập JWT. |
| **Authorization (AuthZ)** | Phân quyền | Kiểm tra quyền truy cập tài nguyên/hành động (được làm gì). | Luôn kiểm tra ở Backend (ví dụ chỉ trưởng nhóm được giải tán). |
| **JWT** | JSON Web Token | Token mang thông tin xác thực có chữ ký số. | Không lưu secret ký JWT trong code/Git. |
| **OAuth 2.0** | Giao thức ủy quyền | Cho phép ứng dụng truy cập tài nguyên bên thứ ba (như Google Drive) theo phạm vi người dùng cấp. | Dùng nếu triển khai Google Login hoặc *Drive Backup*. |
| **Encryption** | Mã hóa | Chuyển dữ liệu thành dạng không đọc được nếu thiếu khóa hợp lệ (khi truyền: TLS/HTTPS; khi lưu: encryption at rest). | Khác với *E2EE*. |
| **E2EE** | Mã hóa đầu cuối | Chỉ các thiết bị đầu cuối có khóa giải mã đọc được nội dung; máy chủ trung gian không giải mã được. | Định hướng **Advanced** (*Secret Chat*); ảnh hưởng trực tiếp tới tìm kiếm/AI phía server. |
| **Passkey / TOTP** | Khóa truy cập / OTP theo thời gian | Các cơ chế xác thực mạnh/2FA tham khảo. | Thuộc tầng **Advanced** (`yumo-cau-hinh-tham-khao.html`). |
| **Secret** | Thông tin bí mật | Mật khẩu, khóa ký JWT, API key, OAuth client secret. | Tuyệt đối không commit vào Git. |

---

## 11. Kiểm thử và vận hành

| Thuật ngữ | Tên tiếng Việt | Định nghĩa | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Concurrent Users** | Người dùng đồng thời | Số **tài khoản** khác nhau đang trực tuyến cùng lúc. | Phân biệt với *Concurrent Connections*. |
| **Concurrent Connections** | Kết nối đồng thời | Tổng số phiên/socket đang mở tới máy chủ (1 user mở 2 tab/thiết bị = 2 kết nối). | Quan trọng khi đo tải WebSocket. |
| **Load Test / Stress Test** | Kiểm thử tải / Sức chịu đựng | Đo hiệu năng ở mức tải mục tiêu (*Load*) hoặc đẩy vượt ngưỡng để tìm điểm gãy (*Stress*). | Phải ghi kèm cấu hình máy đo. |
| **Throughput / Latency** | Thông lượng / Độ trễ | Số tác vụ xử lý mỗi giây (*Throughput*) và thời gian phản hồi (*Latency*, thường đo P50/P95/P99). | Ngưỡng mục tiêu định lượng ở R3/R6. |
| **Health Check** | Kiểm tra sức khỏe dịch vụ | Endpoint/cơ chế kiểm tra container/instance còn sẵn sàng nhận request không. | Hỗ trợ Docker Compose & Nginx failover. |
| **Monitoring / Logging** | Giám sát / Ghi nhật ký | Theo dõi chỉ số vận hành và ghi nhận sự kiện/lỗi (không log nội dung riêng tư/secret). | Phục vụ chẩn đoán lỗi và minh chứng Level 4. |

---

## 12. Phân biệt các khái niệm dễ nhầm lẫn

| Cặp / Nhóm khái niệm | Điểm khác biệt cốt lõi |
| :--- | :--- |
| **Message ID** vs **Idempotency** | *Message ID* là **công cụ định danh**; *Idempotency* là **tính chất hành vi** (gửi lặp không tạo bản sao) đạt được bằng cách kiểm tra khóa đó. |
| **Sent** vs **Delivered** vs **Seen** | *Sent*: đã gửi lên hệ thống; *Delivered*: đã đến thiết bị nhận; *Seen*: người nhận đã mở/xem. |
| **ACK** vs **Read Receipt** | *ACK* là xác nhận **kỹ thuật** (máy đã nhận/lưu); *Read Receipt* là xác nhận **hành vi người dùng** (người đã đọc). |
| **Online/Offline** vs **Presence** | *Online/Offline* là trạng thái kết nối mạng; *Presence* là thông tin hiển thị tổng hợp (có thể kèm "vừa truy cập", "đang soạn tin", hoặc bị ẩn theo quyền riêng tư). |
| **Local-first** vs **Offline-first** | *Offline-first* nhấn mạnh dùng được khi mất mạng; *Local-first* còn nhấn mạnh quyền sở hữu/truy cập tức thì từ bản sao cục bộ và cộng tác/đồng bộ đa thiết bị. |
| **Local Storage** vs **Local Database** | *Local Storage* là khái niệm chung (gồm cả `localStorage`, file, cache); *Local Database* là CSDL có cấu trúc & truy vấn (`SQLite`, `IndexedDB`). |
| **Message Log** vs **Temporary Message Relay** | *Message Log* là lịch sử **lâu dài** (theo đề bài: MongoDB); *Temporary Relay* chỉ giữ bản tin **tạm thời** cho đến khi thiết bị nhận xong hoặc hết TTL. |
| **Backup** vs **Restore** vs **Synchronization** | *Backup*: chụp/đóng gói bản sao; *Restore*: nạp lại bản sao đó; *Synchronization*: giữ nhiều bản sao đang hoạt động nhất quán liên tục. |
| **Cache** vs **Persistent Storage** | *Cache* tối ưu tốc độ đọc và **có thể mất/xây lại được**; *Persistent Storage* là nơi lưu bền vững dữ liệu gốc. |
| **Authentication** vs **Authorization** | *Authentication*: xác minh bạn là **ai**; *Authorization*: kiểm tra bạn **được phép làm gì**. |
| **Encryption** vs **E2EE** | *Encryption* (như HTTPS/TLS) bảo vệ dữ liệu trên đường truyền tới server (server vẫn đọc được); *E2EE* chỉ cho phép đầu cuối giải mã (server không đọc được). |
| **WebSocket** vs **WebRTC** | *WebSocket* là kênh client–server TCP cho sự kiện/tin nhắn/signaling; *WebRTC* là giao thức ngang hàng (ưu tiên UDP) cho audio/video/tệp P2P. |
| **Signaling** vs **STUN** vs **TURN** vs **P2P** vs **SFU** | *Signaling* giúp bắt tay; *STUN* tìm địa chỉ công khai; *TURN* relay khi bị chặn NAT; *P2P* nối thẳng 2 đầu; *SFU* chuyển tiếp media cho nhiều người. |
| **Concurrent Users** vs **Concurrent Connections** | 1 *User* mở nhiều tab/thiết bị tạo ra nhiều *Connections*; luôn tách rõ hai số này khi báo cáo tải. |

---

## 13. Quy ước đặt tên trong tài liệu & mã nguồn
- Viết hoa mã module thống nhất: `AUTH`, `USER`, `CONTACT`, `CONV`, `MSG`, `GROUP`, `MEDIA`, `RTC`, `SEARCH`, `CALL`, `PRIVACY` (tiền tố ID chức năng: `PRIV-`), `ADMIN`, `AI`, `SETTINGS`, `DEVICE`, `NOTI`, `INFRA`.
- Phân biệt rõ **User** ≠ **Device**, **Conversation** ≠ **Group**, **Redis Pub/Sub** ≠ **Message Queue / DB**.

---

## 14. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `1.2.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài — đã review)* | Hợp nhất đầy đủ 10 nhóm thuật ngữ theo chuẩn 4 cột (`Thuật ngữ · Tên tiếng Việt · Định nghĩa · Ghi chú áp dụng`); bổ sung bảng phân biệt 14 cặp/nhóm khái niệm dễ nhầm; tách rõ định nghĩa kỹ thuật chung khỏi giả định thiết kế riêng. |
| `1.1.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài)* | Chuẩn hóa thuật ngữ bám sát đề bài gốc, gỡ gắn cứng số liệu chưa xác minh. |
| `1.0.0` | `2026-12-27` | Nguyễn Văn Tài | Bảng thuật ngữ ban đầu (commit `aec8f36`). |
