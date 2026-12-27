# Yumo — Project Roadmap

> **Phiên bản:** 1.0  
> **Ngày cập nhật:** 27/12/2026  
> **Trạng thái:** Lộ trình phát triển đề xuất để nhóm xem xét  
> **Loại tài liệu:** Product Roadmap  
> **Tài liệu liên quan:** [project-vision.md](project-vision.md), [project-scope.md](project-scope.md), [feature-catalog.md](feature-catalog.md), [glossary.md](glossary.md)

---

## 1. Mục đích

Roadmap chia quá trình xây dựng Yumo thành 4 cấp độ tăng dần về độ phức tạp, từ nền tảng chat 1-1 đến hệ thống có khả năng mở rộng và chịu tải.

Đây là lộ trình phát triển sản phẩm, **không phải lịch thời gian hoặc bảng phân công nhân sự**. Nhóm sẽ xác định thời lượng, thứ tự công việc chi tiết và người phụ trách sau khi thống nhất tài liệu.

## 2. Tổng quan 4 cấp độ

| Cấp độ | Tên | Mục tiêu chính | Kết quả mong đợi |
|---|---|---|---|
| 1 | Nền tảng Chat cơ bản | Thiết lập kết nối thời gian thực 1-1 | Có thể đăng ký/đăng nhập, kết bạn và chat văn bản 1-1, lưu và mở lại lịch sử trên thiết bị. |
| 2 | Nhóm & Đa phương tiện | Mở rộng tương tác người dùng | Có group chat, gửi ảnh/file, Presence và Typing Indicator. |
| 3 | Gọi điện Audio/Video — WebRTC | Tích hợp truyền tải stream media | Có signaling và gọi thoại/video 1-1; phát triển tiếp phòng thoại nhóm. |
| 4 | Tối ưu hiệu năng & Chịu tải | Hỗ trợ nhiều Backend instance và kiểm thử tải | Có Docker Compose, Nginx Load Balancing, Redis Adapter/Pub/Sub, cache và kiểm thử mục tiêu 1.000 người online. |

---

## 3. Nguyên tắc xuyên suốt cả 4 cấp độ

Một số yêu cầu không nên đợi tới cấp độ cuối mới nghĩ đến:

1. **Phân tách Central Database và Local Database từ đầu.** Central Database quản lý tài khoản và metadata; lịch sử tin nhắn được lưu lâu dài trên thiết bị.
2. **Định danh tin nhắn duy nhất ngay từ Cấp độ 1.** Mỗi tin nhắn nên có ID để sau này hỗ trợ retry, đồng bộ và chống trùng.
3. **Định nghĩa trạng thái tin nhắn rõ ràng.** Phân biệt Sent, Delivered và Read/Seen.
4. **Thiết kế quyền truy cập ở Backend.** Không dựa riêng vào việc ẩn/hiện nút trên giao diện.
5. **Tách cấu hình môi trường và secret.** Không commit mật khẩu, JWT secret, token Google hoặc thông tin nhạy cảm lên GitLab.
6. **Ghi log có kiểm soát.** Có log lỗi và sự kiện cần thiết, tránh ghi nội dung riêng tư của tin nhắn.
7. **Bảo mật và kiểm thử liên tục.** Không đợi Cấp độ 4 mới kiểm tra bảo mật hoặc khả năng phục hồi.
8. **Không coi Redis Pub/Sub là kho tin nhắn offline.** Pub/Sub hỗ trợ phát tán sự kiện giữa các Backend instance; tin nhắn chờ nhận cần lưu tạm bền vững ở một nơi khác.

## 4. Cấp độ 1 — Nền tảng Chat cơ bản

> **Mục tiêu:** Thiết lập kết nối thời gian thực 1-1.

### 4.1. Authentication — Đăng ký và đăng nhập

- Đăng ký tài khoản.
- Đăng nhập.
- Xác thực bằng JWT.
- Đăng xuất và kiểm tra phiên đăng nhập.
- Backend xác thực JWT trên các API/chức năng được bảo vệ.

**Đầu ra:** Người dùng có thể tạo tài khoản, đăng nhập và truy cập các chức năng yêu cầu xác thực.

### 4.2. Danh bạ và kết bạn

- Tìm kiếm người dùng qua email hoặc tên.
- Gửi lời mời kết bạn.
- Chấp nhận hoặc từ chối lời mời.
- Hiển thị danh sách bạn bè.

**Đầu ra:** Hai tài khoản có thể thiết lập quan hệ bạn bè và bắt đầu hội thoại riêng theo quyền đã định nghĩa.

### 4.3. Chat 1-1 (Private Chat)

- Gửi/nhận tin nhắn văn bản tức thời (Real-time), không cần reload trang.
- Lưu lịch sử chat vào Database và tải lại khi mở hội thoại.
- Hiển thị trạng thái tin nhắn như Đã gửi và Đã xem; thiết kế nên phân biệt thêm trạng thái Đã nhận.
- Mỗi tin nhắn có ID duy nhất.
- Có xử lý lỗi gửi và hiển thị trạng thái gửi phù hợp.

**Làm rõ về Database:** yêu cầu “lưu lịch sử chat vào CSDL” trong Roadmap được triển khai theo định hướng Local-first đã thống nhất: lịch sử lưu lâu dài vào **Local Database trên thiết bị người dùng**. Central Database không lưu lâu dài nội dung chat. Backend có thể giữ bản tin đã mã hóa trong kho/hàng đợi tạm thời nếu người nhận chưa online.

### 4.4. Hạ tầng tối thiểu và cấu trúc code

- Tạo repository trên GitLab của Khoa.
- Tổ chức rõ thư mục Frontend/Client và Backend/Server.
- Có Central Database để lưu tài khoản và metadata cơ bản.
- Có Local Database để lưu lịch sử chat.
- Có cấu trúc API và kết nối thời gian thực.
- Chạy được môi trường phát triển theo hướng dẫn thống nhất.

### 4.5. Điều kiện hoàn thành Cấp độ 1

- Người dùng A và B đăng ký/đăng nhập thành công.
- A tìm B bằng email/tên và gửi lời mời kết bạn.
- B chấp nhận lời mời.
- A và B nhắn tin hai chiều theo thời gian thực, không cần reload.
- Sau khi đóng/mở lại hội thoại, lịch sử đã lưu trên thiết bị vẫn hiển thị.
- Trạng thái tin nhắn được thể hiện theo định nghĩa thống nhất.
- Backend từ chối request không hợp lệ/không có JWT phù hợp.

---

## 5. Cấp độ 2 — Nhóm & Đa phương tiện

> **Mục tiêu:** Mở rộng tương tác người dùng.

### 5.1. Group Chat

- Tạo nhóm chat.
- Thêm thành viên.
- Xóa thành viên theo quyền.
- Rời nhóm.
- Giải tán nhóm chỉ bởi trưởng nhóm.
- Hiển thị thông tin và danh sách thành viên.
- Giới hạn tối đa 20 thành viên, tính cả trưởng nhóm.
- Nhắn tin văn bản trong nhóm.

**Quy tắc:** Không cho phép thêm thành viên thứ 21. Quyền trưởng nhóm/quản trị viên phải được kiểm tra ở Backend.

### 5.2. Multimedia Messaging

- Gửi hình ảnh trong khung chat.
- Preview hình ảnh trước khi gửi.
- Gửi file đính kèm.
- Mở/tải tệp theo quyền truy cập.
- Bổ sung hỗ trợ video theo phạm vi MEDIA và khả năng hạ tầng.
- Lưu media trên thiết bị người dùng.
- Cho phép người dùng chọn kết nối Google Drive để sao lưu dữ liệu/media của mình.

**Làm rõ về truyền media:** Google Drive của người gửi không tự động cấp quyền cho người nhận xem file. Nhóm phải thiết kế cơ chế delivery riêng, chẳng hạn truyền trực tiếp hoặc lưu trung gian có thời hạn. Việc backup cá nhân lên Drive và việc gửi media cho người nhận là hai luồng khác nhau.

### 5.3. Presence System

- Hiển thị trạng thái Online/Offline của bạn bè theo thời gian thực.
- Hiển thị “User is typing...” khi người dùng đang soạn tin.
- Cập nhật trạng thái khi người dùng kết nối/ngắt kết nối.
- Có quy tắc timeout/heartbeat phù hợp để tránh trạng thái online sai khi thiết bị mất mạng đột ngột.

### 5.4. Thông báo cơ bản

- Thông báo tin nhắn mới.
- Thông báo lời mời kết bạn và sự kiện nhóm.
- Thiết kế cấu trúc để sau đó bổ sung thông báo cuộc gọi và lời mời phòng thoại.

### 5.5. Điều kiện hoàn thành Cấp độ 2

- Người dùng có thể tạo nhóm và quản lý thành viên theo quyền.
- Hệ thống từ chối thêm thành viên vượt giới hạn 20.
- Thành viên gửi/nhận tin nhắn trong nhóm.
- Có thể gửi ảnh, xem trước ảnh và gửi file.
- Presence Online/Offline được cập nhật theo thời gian thực.
- Typing Indicator hiển thị khi người dùng nhập và tự biến mất khi dừng/timeout.
- Media được lưu cục bộ và có luồng sao lưu Google Drive theo thiết kế nếu phần tích hợp đã được triển khai.

---

## 6. Cấp độ 3 — Gọi điện Audio/Video bằng WebRTC

> **Mục tiêu:** Tích hợp truyền tải stream media.

### 6.1. Signaling Server

- Xây dựng cơ chế bắt tay (handshake) để hai trình duyệt/thiết bị trao đổi thông tin kết nối.
- Trao đổi signaling message cần thiết để thiết lập WebRTC session.
- Xử lý trạng thái cuộc gọi: gọi đi, đang đổ chuông, đã chấp nhận, từ chối, kết thúc hoặc lỗi.
- Kiểm tra quyền gọi và người nhận trước khi phát signaling.

**Lưu ý:** Signaling Server điều phối thông tin thiết lập kết nối; nó không mặc nhiên là thành phần truyền luồng âm thanh/video.

### 6.2. Gọi video 1-1 (Peer-to-Peer)

- Gọi video giữa hai người dùng.
- Hỗ trợ gọi thoại 1-1.
- Bật/tắt micro.
- Bật/tắt camera.
- Kết thúc cuộc gọi.
- Hiển thị popup/giao diện khi có cuộc gọi đến (Ringing popup).
- Xử lý người nhận từ chối, không trả lời hoặc mất kết nối.

### 6.3. Mở rộng phòng thoại nhóm

Sau khi gọi 1-1 hoạt động ổn định, tiếp tục triển khai phần CALL đã được xếp Must Have:

- Tạo/tham gia phòng thoại nhóm.
- Hiển thị thành viên trong phòng.
- Nút kêu gọi/thông báo các thành viên tham gia.
- Cho phép người dùng tự quyết định chấp nhận tham gia.
- Áp dụng giới hạn nhóm tối đa 20 thành viên.

### 6.4. Mở rộng video nhóm

- Phát triển gọi video nhóm trong phạm vi sản phẩm.
- Nhóm có tối đa 20 thành viên, nhưng số người thực sự gửi/nhận media đồng thời cần được xác định bằng kiểm thử.
- Có thể cần một kiến trúc media server/relay phù hợp nếu Peer-to-Peer mesh không đáp ứng được hiệu năng. Công nghệ cụ thể chưa được chốt trong v1.0.

### 6.5. Điều kiện hoàn thành Cấp độ 3

- Hai người dùng có thể thiết lập signaling và gọi video 1-1.
- Có thể bật/tắt micro, camera và kết thúc cuộc gọi.
- Người nhận thấy giao diện cuộc gọi đến và có thể chấp nhận/từ chối.
- Cuộc gọi được xử lý khi người nhận không trả lời hoặc mất kết nối.
- Phòng thoại nhóm được triển khai theo phạm vi đã chốt; có lời mời/kêu gọi thành viên.
- Gọi video nhóm được kiểm thử trong giới hạn media mà môi trường đồ án đáp ứng.

---

## 7. Cấp độ 4 — Tối ưu hiệu năng & Chịu tải (High Performance & Scalability)

> **Mục tiêu:** Đảm bảo hệ thống có thể mở rộng và tiếp tục phục vụ khi có nhiều kết nối hoặc một Backend instance gặp sự cố. Mục tiêu kiểm thử là 1.000 người dùng online đồng thời.

### 7.1. Scaling WebSocket với Redis Adapter

**Vấn đề:** Khi chạy nhiều Backend instance để chịu tải, User A có thể kết nối tới Server 1 trong khi User B kết nối tới Server 2. Nếu các instance không có cơ chế chia sẻ sự kiện, tin nhắn hoặc sự kiện realtime có thể không đến đúng người nhận.

**Hướng giải quyết:**

- Sử dụng Redis Pub/Sub và adapter phù hợp với thư viện WebSocket/realtime đã chọn.
- Nếu sử dụng Socket.IO, đánh giá Socket.IO Redis Adapter.
- Đảm bảo sự kiện giữa các Backend instance được phát tán tới đúng room/user/device.
- Không giữ trạng thái cần dùng chung chỉ trong bộ nhớ riêng của một Backend instance.

**Phân biệt quan trọng:** Redis Pub/Sub/Adapter chủ yếu hỗ trợ phát tán sự kiện giữa các instance; nó không phải kho lưu tin nhắn offline bền vững. Tin nhắn chờ thiết bị offline phải được lưu trong durable store/queue riêng, có TTL và ACK.

### 7.2. Load Balancing với Nginx

- Sử dụng Nginx trong Docker làm Reverse Proxy.
- Phân phối HTTP request tới các Backend container/instance.
- Cấu hình hỗ trợ WebSocket upgrade/connection.
- Kiểm tra tình trạng Backend và ngừng điều phối request mới tới instance lỗi theo cấu hình phù hợp.
- Có thể chạy nhiều Backend instance song song.

### 7.3. Caching với Redis

- Sử dụng Redis cache cho dữ liệu truy xuất thường xuyên, ví dụ User Profile hoặc danh sách bạn bè.
- Xác định TTL và quy tắc invalidation khi dữ liệu thay đổi.
- Không sử dụng cache như nguồn dữ liệu bền vững duy nhất.
- Tách mục đích cache khỏi Pub/Sub và khỏi durable message delivery.

### 7.4. Message Queue nâng cao — Optional

Có thể sử dụng RabbitMQ hoặc Kafka cho các tác vụ bất đồng bộ nặng, ví dụ:

- Nén/chuyển mã hình ảnh hoặc video.
- Xử lý log hoặc tác vụ hậu xử lý.
- Tác vụ nền không cần chặn phản hồi API chính.

Phần này là nâng cao/Optional trong roadmap nếu đủ thời gian và nguồn lực.

**Không nhầm lẫn:** Cơ chế lưu tạm tin nhắn offline là yêu cầu sản phẩm cốt lõi, không phải phần Optional. Nhóm phải có một giải pháp lưu bền vững cho tin nhắn chờ nhận. RabbitMQ/Kafka có thể là một lựa chọn công nghệ, nhưng không bắt buộc phải dùng hai công nghệ này nếu một phương án khác đáp ứng yêu cầu.

### 7.5. Docker và Docker Compose

File `docker-compose.yml` cần định nghĩa các service chính theo định hướng hiện tại:

- Frontend.
- Backend (có thể chạy nhiều instance/replicas).
- MongoDB.
- Redis.
- Nginx.

Các dịch vụ Optional như RabbitMQ/Kafka hoặc Monitoring stack được bổ sung nếu nhóm lựa chọn.

**Yêu cầu:** Có thể khởi chạy các thành phần chính bằng một lệnh, ví dụ:

```bash
docker compose up -d --build
```

Cần có cấu hình volume cho dữ liệu cần lưu bền vững, biến môi trường, health check, cấu hình Nginx và hướng dẫn scale Backend phù hợp với môi trường chạy.

### 7.6. Kiểm thử tải và chịu lỗi

Các kịch bản tối thiểu:

1. 1.000 tài khoản online, mỗi tài khoản một thiết bị.
2. 1.000 tài khoản online với tối đa 3 thiết bị/tài khoản (xấp xỉ 3.000 kết nối thiết bị).
3. Nhiều nhóm hoạt động đồng thời, mỗi nhóm tối đa 20 thành viên.
4. Nhắn tin khi các tài khoản kết nối tới các Backend instance khác nhau.
5. Dừng một Backend instance khi hệ thống đang hoạt động và quan sát khả năng chuyển tiếp.
6. Thiết bị offline kết nối lại và nhận tin nhắn chờ còn hạn.
7. Quan sát CPU, RAM, network, request rate, WebSocket connections, error rate và queue depth/age.

### 7.7. Điều kiện hoàn thành Cấp độ 4

- Các thành phần chính chạy được bằng Docker Compose.
- Nginx phân phối request tới nhiều Backend instance.
- WebSocket event hoạt động xuyên nhiều Backend instance nhờ Redis Adapter/Pub/Sub.
- Cache hoạt động theo TTL/invalidation đã thiết kế.
- Hệ thống vẫn tiếp tục nhận request mới khi một Backend instance bị dừng, trong phạm vi kiểm thử.
- Tin nhắn offline được giữ trong durable temporary store/queue và đồng bộ lại theo ACK/TTL.
- Có monitoring/log phục vụ kiểm tra.
- Có báo cáo tải cho mục tiêu 1.000 người dùng online đồng thời, nêu rõ cấu hình, số kết nối thực tế, kịch bản và giới hạn.

---

## 8. Sản phẩm bàn giao (Deliverables)

### 8.1. Source Code

- Lưu source code trên GitLab của Khoa.
- Tách cấu trúc thư mục rõ ràng, tối thiểu có các thành phần như client, server, nginx và tài liệu.

Ví dụ cấu trúc:

```text
Yumo/
├── client/                 # Frontend
├── server/                 # Backend API / WebSocket / signaling
├── nginx/                  # Reverse proxy / Load Balancer config
├── docker/                 # Dockerfile và cấu hình bổ sung
├── docs/                   # 5 tài liệu dự án và tài liệu kỹ thuật
├── docker-compose.yml
└── README.md
```

### 8.2. Docker Configuration

`docker-compose.yml` định nghĩa tối thiểu:

- Backend.
- Frontend.
- MongoDB.
- Redis.
- Nginx.

Yêu cầu:

- Các thành phần cần đóng gói có Dockerfile phù hợp.
- Có thể scale Backend instance.
- Nginx hỗ trợ Reverse Proxy, Load Balancing và WebSocket.
- Có volume cho dữ liệu cần lưu.
- Có file mẫu biến môi trường; không commit secret thật.
- Hệ thống khởi chạy được chỉ bằng một lệnh theo hướng dẫn README.

### 8.3. Tài liệu và bằng chứng kiểm thử

- `project-vision.md`
- `project-scope.md`
- `feature-catalog.md`
- `glossary.md`
- `project-roadmap.md`
- README hướng dẫn cài đặt và chạy.
- Sơ đồ kiến trúc và luồng dữ liệu.
- API/Database design khi hoàn thiện.
- Báo cáo kiểm thử chức năng, realtime, WebRTC, tải và chịu lỗi.
- Video/demo nghiệm thu.

---

## 9. Ma trận liên kết Roadmap với Module

| Module | Cấp độ 1 | Cấp độ 2 | Cấp độ 3 | Cấp độ 4 |
|---|---|---|---|---|
| AUTH | Đăng ký/đăng nhập JWT | Hoàn thiện phiên | Kiểm tra quyền khi gọi | Chịu tải và bảo vệ API |
| USER | Hồ sơ cơ bản | Presence/avatar/media | Thông tin người gọi | Cache khi cần |
| CONTACT | Tìm kiếm/kết bạn | Quan hệ nhóm | Kiểm tra quyền gọi | Cache danh sách nếu cần |
| CONV | Chat 1-1 | Chat nhóm | Hội thoại cuộc gọi | Hoạt động qua nhiều Backend |
| MSG | Văn bản 1-1, Local DB | Tin nhắn nhóm/media reference | Sự kiện cuộc gọi | Offline queue, retry, ACK, đồng bộ instance |
| GROUP | — | Tạo/quản lý nhóm ≤20 | Phòng thoại nhóm | Kiểm thử nhiều nhóm đồng thời |
| MEDIA | — | Ảnh/file/preview | Media trong cuộc gọi nếu có | Xử lý nền Optional, backup/transfer |
| RTC | WebSocket chat | Presence/typing | Signaling | Redis Adapter/Pub/Sub |
| SEARCH | Tìm user cơ bản | Tìm nhóm/hội thoại | — | Tối ưu/cache nếu cần |
| CALL | — | Chuẩn bị lời mời/thông báo | WebRTC 1-1, phòng thoại | Mở rộng nhóm và kiểm thử hiệu năng |
| PRIVACY | Auth/permission nền tảng | Quyền nhóm/media | Quyền cuộc gọi | Rà soát bảo mật và kiểm thử |
| ADMIN | — | Chức năng cơ bản nếu cần | — | Monitoring/quản trị vận hành |
| AI | — | — | — | Could Have nếu đủ thời gian |
| SETTINGS | Tối thiểu | Cài đặt cơ bản | Âm thanh/camera nếu cần | Hoàn thiện |
| DEVICE | Chuẩn bị định danh thiết bị | Tối đa 3 thiết bị và đồng bộ | Kiểm tra phiên cuộc gọi | Test reconnect/failover |
| NOTI | Trạng thái cơ bản | Thông báo chat/nhóm | Cuộc gọi đến/kêu gọi phòng | Kiểm thử khi tải cao |

Ma trận cho thấy việc thiết kế kiến trúc và dữ liệu cần bắt đầu từ Cấp độ 1, dù một số tính năng chỉ hoàn thiện ở cấp độ sau.

## 10. Cổng kiểm tra giữa các cấp độ

Trước khi chuyển sang cấp độ tiếp theo, nhóm nên thực hiện các hoạt động sau:

| Cổng | Điều kiện chuyển tiếp |
|---|---|
| Gate 1 → 2 | Đăng nhập, danh bạ, chat 1-1 và lưu lịch sử local hoạt động ổn định; có test cơ bản. |
| Gate 2 → 3 | Group chat, media cơ bản, Presence và Typing hoạt động; quyền nhóm/giới hạn 20 được kiểm tra. |
| Gate 3 → 4 | Signaling và gọi 1-1 hoạt động; xử lý luồng lỗi cuộc gọi; có tài liệu kiến trúc và log. |
| Gate 4 → Graduation | Docker Compose, Nginx, nhiều Backend, Redis adapter, monitoring, kiểm thử chịu lỗi/tải và đủ bằng chứng nghiệm thu. |

## 11. Những chỉ tiêu cần định lượng thêm

Roadmap đặt ra mục tiêu sản phẩm và hạ tầng, nhưng các ngưỡng sau cần được nhóm chốt khi có môi trường kiểm thử:

- Độ trễ P50/P95/P99 của API và gửi/nhận tin nhắn.
- Số tin nhắn/giây có thể xử lý.
- Tỷ lệ lỗi tối đa trong bài test tải.
- Thời gian phát hiện Backend instance lỗi.
- Thời gian client reconnect và đồng bộ lại.
- Thời hạn lưu tạm tin nhắn offline (TTL).
- Kích thước tối đa của ảnh/video/file.
- Số người truyền media đồng thời trong phòng thoại/video nhóm.
- Cấu hình phần cứng/máy chủ dùng cho bài test 1.000 người online.

Không nên tuyên bố đạt 1.000 người dùng đồng thời hoặc High Availability chỉ dựa trên việc Docker Compose khởi chạy thành công; cần có kết quả kiểm thử và số liệu minh chứng.

---

**Kết thúc — Project Roadmap v1.0**
