# Yumo — Glossary

> **Phiên bản:** 1.0  
> **Ngày cập nhật:** 27/12/2026  
> **Trạng thái:** Thuật ngữ nền để nhóm thống nhất cách sử dụng  
> **Loại tài liệu:** Glossary  
> **Tài liệu liên quan:** [project-vision.md](project-vision.md), [project-scope.md](project-scope.md), [feature-catalog.md](feature-catalog.md), [project-roadmap.md](project-roadmap.md)

---

## 1. Mục đích

Glossary thống nhất cách hiểu và cách sử dụng các thuật ngữ xuất hiện trong tài liệu, trao đổi nhóm, source code, API, sơ đồ kiến trúc và báo cáo tốt nghiệp Yumo.

Khi viết tài liệu hoặc đặt tên trong code, nhóm nên ưu tiên sử dụng cùng một thuật ngữ cho cùng một khái niệm. Một thuật ngữ không nên được dùng cho nhiều ý nghĩa khác nhau.

## 2. Thuật ngữ sản phẩm và quản lý dự án

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| Yumo | Tên sản phẩm | Ứng dụng giao tiếp trực tuyến của đồ án. |
| Project Vision | Tầm nhìn dự án | Mô tả vấn đề, đối tượng, mục đích, điểm khác biệt và giá trị học thuật. |
| Project Scope | Phạm vi dự án | Xác định công việc nằm trong/ngoài dự án, giới hạn và sản phẩm bàn giao. |
| PRD (Product Requirements Document) | Tài liệu yêu cầu sản phẩm | Tài liệu tổng hợp yêu cầu và hành vi sản phẩm. |
| Feature Catalog | Danh mục tính năng | Danh sách module và chức năng, kèm mức ưu tiên. |
| Glossary | Bảng thuật ngữ | Từ điển thuật ngữ dùng chung của dự án. |
| Roadmap | Lộ trình phát triển | Các mốc phát triển sản phẩm theo thứ tự. |
| MVP (Minimum Viable Product) | Sản phẩm khả dụng tối thiểu | Phiên bản có đủ chức năng cơ bản để người dùng thử và nhóm kiểm chứng giả định cốt lõi. |
| MoSCoW | Phương pháp ưu tiên phạm vi | Must Have, Should Have, Could Have, Won't Have. |
| Must Have | Bắt buộc | Module/chức năng cốt lõi trong phạm vi được nhóm cam kết. |
| Should Have | Nên có | Quan trọng nhưng có thể xếp sau phần bắt buộc. |
| Could Have | Có thể có | Phần mở rộng nếu đủ thời gian/nguồn lực. |
| Won't Have | Không thực hiện trong phiên bản hiện tại | Nội dung chủ động loại khỏi phiên bản/phạm vi đang xét. |
| Deliverable | Sản phẩm bàn giao | Source code, Docker config, tài liệu, báo cáo và bằng chứng kiểm thử. |
| Acceptance Criteria | Tiêu chí nghiệm thu | Điều kiện cụ thể để xác định yêu cầu đã hoàn thành. |
| Out of Scope | Ngoài phạm vi | Nội dung không thuộc cam kết bàn giao của phiên bản hiện tại. |
| Full-stack Development | Phát triển Full-stack | Xây dựng cả Frontend, Backend và các thành phần dữ liệu/vận hành liên quan. |

## 3. Thuật ngữ người dùng và giao tiếp

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| User | Người dùng | Tài khoản sử dụng Yumo. |
| Profile | Hồ sơ người dùng | Tên hiển thị, avatar, giới thiệu và thông tin được phép công khai. |
| Contact | Danh bạ | Danh sách quan hệ liên hệ/bạn bè. |
| Friend Request | Lời mời kết bạn | Yêu cầu thiết lập quan hệ bạn bè. |
| Private Chat / 1-1 Chat | Trò chuyện cá nhân | Hội thoại giữa hai người dùng. |
| Group Chat | Trò chuyện nhóm | Hội thoại chung của các thành viên trong một nhóm; tối đa 20 thành viên, tính cả trưởng nhóm. |
| Conversation | Cuộc trò chuyện / Hội thoại | Không gian chứa trao đổi giữa hai người hoặc một nhóm. |
| Message | Tin nhắn | Nội dung hoặc sự kiện được gửi trong hội thoại. |
| Multimedia Message | Tin nhắn đa phương tiện | Tin nhắn có ảnh, video hoặc tệp đính kèm. |
| Attachment | Tệp đính kèm | File được gửi trong hội thoại. |
| Preview | Xem trước | Hiển thị nội dung ảnh/tệp trước khi người dùng gửi hoặc mở. |
| Presence | Trạng thái hiện diện | Trạng thái Online/Offline hoặc trạng thái kết nối của người dùng. |
| Online | Đang trực tuyến | Ứng dụng có kết nối hợp lệ theo quy tắc Presence. |
| Offline | Ngoại tuyến | Thiết bị/người dùng không có kết nối hoạt động. |
| Typing Indicator | Chỉ báo đang soạn tin | Hiển thị thông tin người dùng đang nhập nội dung trong hội thoại. |
| Sent | Đã gửi | Thiết bị gửi/Backend đã thực hiện bước gửi theo định nghĩa trạng thái của hệ thống. |
| Delivered | Đã nhận | Thiết bị đích đã nhận và lưu tin nhắn thành công, được xác nhận bằng ACK. |
| Read / Seen | Đã đọc/đã xem | Người nhận đã mở/xem tin nhắn theo quy tắc cập nhật trạng thái của ứng dụng. |
| Ringing | Đang đổ chuông | Trạng thái cuộc gọi đang mời người nhận tham gia. |
| Voice Room | Phòng thoại | Không gian thoại nhóm để thành viên tham gia âm thanh. |
| Call Invite / Mention All | Lời mời/kêu gọi tham gia | Thông báo tới thành viên về phòng thoại; không tự bật micro/camera. |

## 4. Thuật ngữ kiến trúc và lưu trữ dữ liệu

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| Frontend / Client | Ứng dụng phía người dùng | Giao diện và logic chạy trên thiết bị người dùng. |
| Backend / Server | Hệ thống phía máy chủ | Xử lý API, xác thực, nghiệp vụ, định tuyến và sự kiện. |
| API (Application Programming Interface) | Giao diện lập trình ứng dụng | Quy ước để client và service trao đổi dữ liệu. |
| Central Database | Cơ sở dữ liệu trung tâm | Lưu tài khoản, hồ sơ cơ bản, bạn bè, nhóm, thành viên, thiết bị và metadata cần thiết. Không phải nơi lưu lâu dài toàn bộ nội dung chat trong kiến trúc hiện tại. |
| Local Database | Cơ sở dữ liệu cục bộ | Database trên thiết bị người dùng, lưu lâu dài lịch sử tin nhắn và dữ liệu hội thoại cục bộ. |
| Local-first | Ưu tiên lưu trữ cục bộ | Thiết bị là nơi lưu lâu dài nội dung hội thoại; hệ thống trung tâm hỗ trợ quản lý và đồng bộ khi cần. |
| Metadata | Siêu dữ liệu | Dữ liệu mô tả/quản lý đối tượng, ví dụ ID nhóm, thành viên, thời gian tạo; không nhất thiết là nội dung tin nhắn. |
| Message Queue | Hàng đợi tin nhắn | Thành phần tiếp nhận/giữ thông điệp chờ xử lý hoặc chuyển tiếp. |
| Durable Queue / Durable Store | Hàng đợi/kho lưu tạm bền vững | Nơi lưu bản tin chờ có khả năng tồn tại qua restart theo mức bảo đảm đã thiết kế. Yumo cần nó cho tin nhắn offline. |
| Temporary Message Relay | Chuyển tiếp tin nhắn tạm thời | Server giữ bản tin đã mã hóa đến khi thiết bị nhận ACK hoặc bản tin hết TTL. |
| TTL (Time To Live) | Thời gian tồn tại | Thời hạn bản tin được giữ trong hàng đợi/kho tạm trước khi hết hạn. |
| ACK (Acknowledgement) | Xác nhận | Tín hiệu xác nhận thiết bị nhận đã lưu tin nhắn thành công. |
| Message ID | Định danh tin nhắn | ID duy nhất để tránh tạo bản sao và hỗ trợ đồng bộ. |
| Sequence / Cursor | Số thứ tự / Mốc đồng bộ | Mốc dùng để thiết bị yêu cầu các tin nhắn/sự kiện sau lần đồng bộ gần nhất. |
| Idempotency | Tính lặp an toàn | Gửi lại cùng một yêu cầu/sự kiện không tạo thêm kết quả trùng ngoài ý muốn. |
| Retry | Thử lại | Gửi hoặc xử lý lại sau lỗi tạm thời. |
| Sync / Synchronization | Đồng bộ | Đưa dữ liệu/trạng thái giữa thiết bị và hệ thống về trạng thái nhất quán theo quy tắc. |
| Multi-device | Đa thiết bị | Một tài khoản sử dụng tối đa 3 thiết bị đăng nhập đồng thời. |
| Primary Device | Thiết bị chính | Thiết bị xác nhận và truyền dữ liệu khi khôi phục lịch sử sang thiết bị mới. |
| Device ID | Định danh thiết bị | Mã duy nhất dùng để nhận diện từng thiết bị đã liên kết với tài khoản. |
| Backup | Sao lưu | Tạo bản sao dữ liệu để có thể khôi phục khi cần. |
| Restore / Recovery | Khôi phục | Đưa dữ liệu từ thiết bị chính hoặc bản sao lưu sang thiết bị mới. |
| Google Drive API | Giao diện lập trình Google Drive | API để ứng dụng tích hợp Drive theo quyền người dùng cấp; trong Yumo dùng cho sao lưu tùy chọn. |
| Cache | Bộ nhớ đệm | Lưu tạm dữ liệu truy xuất thường xuyên để giảm thời gian đọc/tải cho Database chính. |
| MongoDB | Hệ quản trị cơ sở dữ liệu tài liệu | Công nghệ đang được nhóm định hướng dùng làm Central Database; cần xác nhận trong thiết kế kỹ thuật. |
| Redis | Kho dữ liệu trong bộ nhớ | Yumo dự kiến dùng cho Pub/Sub/Adapter và cache/trạng thái theo thiết kế. |

## 5. Thuật ngữ thời gian thực và truyền thông

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| Real-time | Thời gian thực | Dữ liệu/sự kiện được truyền và cập nhật ngay khi phát sinh, không cần tải lại trang. |
| WebSocket | Giao thức kết nối hai chiều | Dùng để trao đổi sự kiện liên tục giữa client và Backend. |
| WebSocket Scaling | Mở rộng WebSocket | Cho phép nhiều Backend instance cùng xử lý kết nối thời gian thực. |
| Redis Pub/Sub | Cơ chế xuất bản/đăng ký của Redis | Phát tán sự kiện giữa các Backend instance. Không phải kho lưu tin offline bền vững. |
| Redis Adapter | Bộ chuyển tiếp/Adapter Redis | Adapter của thư viện realtime (ví dụ Socket.IO) dùng Redis để truyền sự kiện giữa các instance. Phải phù hợp với thư viện được chọn. |
| Signaling Server | Máy chủ báo hiệu | Điều phối thông tin cần thiết để hai đầu thiết lập kết nối WebRTC; không nhất thiết truyền media. |
| Handshake | Bắt tay kết nối | Quá trình trao đổi thông tin để thiết lập một kết nối hoặc phiên giao tiếp. |
| WebRTC | Web Real-Time Communication | Công nghệ truyền âm thanh/video/dữ liệu thời gian thực giữa các thiết bị. |
| Peer-to-Peer (P2P) | Ngang hàng | Hai thiết bị trao đổi media trực tiếp khi điều kiện mạng cho phép. |
| ICE | Interactive Connectivity Establishment | Cơ chế tìm đường kết nối phù hợp giữa các peer trong WebRTC. |
| STUN | Session Traversal Utilities for NAT | Hỗ trợ peer xác định địa chỉ/kết nối qua NAT. |
| TURN | Traversal Using Relays around NAT | Relay media khi kết nối trực tiếp không khả thi. Việc triển khai cần được đánh giá theo hạ tầng. |
| Media Stream | Luồng media | Dữ liệu âm thanh hoặc video truyền trong cuộc gọi. |
| Mute / Unmute | Tắt/bật micro | Điều khiển việc gửi âm thanh của người tham gia. |
| Camera Toggle | Bật/tắt camera | Điều khiển việc gửi hình ảnh video. |

## 6. Thuật ngữ hạ tầng và vận hành

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| Docker | Công nghệ container | Đóng gói ứng dụng và môi trường chạy trong container. |
| Container | Vùng chạy ứng dụng cô lập | Đơn vị triển khai của Frontend, Backend hoặc dịch vụ phụ trợ. |
| Dockerfile | Tệp mô tả cách build image | Dùng để đóng gói một thành phần thành Docker image. |
| Docker Compose | Công cụ điều phối nhiều container | Mô tả và khởi chạy nhiều services của Yumo qua một cấu hình. |
| Service | Dịch vụ | Thành phần được định nghĩa trong Docker Compose, ví dụ Backend, MongoDB, Redis. |
| Replica / Instance | Bản chạy / thực thể chạy | Một bản Backend đang hoạt động. |
| Nginx | Web server/reverse proxy | Yumo dự kiến dùng làm Reverse Proxy và Load Balancer. |
| Reverse Proxy | Proxy ngược | Nhận request từ client rồi chuyển tiếp đến service phía sau. |
| Load Balancing | Cân bằng tải | Phân phối request hoặc kết nối đến nhiều Backend instance. |
| Health Check | Kiểm tra sức khỏe dịch vụ | Kiểm tra instance còn hoạt động để quyết định có tiếp tục gửi request tới nó hay không. |
| High Availability (HA) | Tính sẵn sàng cao | Khả năng duy trì dịch vụ khi một thành phần gặp lỗi. |
| Fault Tolerance | Khả năng chịu lỗi | Khả năng tiếp tục hoạt động hoặc phục hồi có kiểm soát khi xảy ra lỗi. |
| Scalability | Khả năng mở rộng | Khả năng tăng năng lực đáp ứng khi lượng người dùng/tải tăng. |
| Horizontal Scaling | Mở rộng ngang | Tăng số instance chạy song song. |
| Monitoring | Giám sát | Theo dõi trạng thái, tải và tình trạng hệ thống. |
| Logging | Ghi nhật ký | Ghi sự kiện và lỗi để vận hành/gỡ lỗi. |
| Pub/Sub | Publish/Subscribe | Mô hình một thành phần phát sự kiện, thành phần khác đăng ký nhận sự kiện. |
| RabbitMQ | Message broker | Công nghệ có thể dùng cho hàng đợi/tác vụ bất đồng bộ; chưa bắt buộc trong baseline. |
| Kafka | Event streaming platform | Công nghệ có thể xem xét cho luồng sự kiện/tác vụ bất đồng bộ; chưa bắt buộc trong baseline. |
| Asynchronous Processing | Xử lý bất đồng bộ | Tác vụ được xử lý ngoài luồng request chính để giảm thời gian phản hồi. |
| Performance Test | Kiểm thử hiệu năng | Đo thời gian phản hồi, throughput và tài nguyên khi có tải. |
| Load Test | Kiểm thử tải | Kiểm tra hệ thống dưới mức tải dự kiến, ví dụ 1.000 người online. |
| Stress Test | Kiểm thử sức chịu đựng | Tăng tải vượt ngưỡng để xác định điểm giới hạn và cách hệ thống suy giảm. |
| Throughput | Thông lượng | Số request/sự kiện được xử lý trong một đơn vị thời gian. |
| Latency | Độ trễ | Thời gian từ lúc gửi yêu cầu/sự kiện tới khi nhận phản hồi/kết quả. |

## 7. Thuật ngữ bảo mật

| Thuật ngữ | Tiếng Việt / Giải thích | Cách hiểu trong Yumo |
|---|---|---|
| Authentication | Xác thực | Kiểm tra người dùng/thiết bị có đúng danh tính đã khai báo hay không. |
| Authorization | Phân quyền | Kiểm tra người dùng có quyền thực hiện hành động hay truy cập dữ liệu hay không. |
| JWT (JSON Web Token) | Token xác thực | Token mang thông tin xác thực/claims, được Backend kiểm tra trước khi cho phép request. |
| OAuth | Giao thức ủy quyền | Cơ chế người dùng cấp quyền cho Yumo truy cập dịch vụ như Google Drive. |
| PIN | Mã số cá nhân | PIN sao lưu 6 chữ số trong quy trình khôi phục thiết bị; không phải khóa mã hóa duy nhất. |
| Encryption | Mã hóa | Biến dữ liệu thành dạng không đọc được nếu không có khóa phù hợp. |
| Encryption in Transit | Mã hóa khi truyền | Bảo vệ dữ liệu trên đường truyền mạng. |
| Encryption at Rest | Mã hóa khi lưu | Bảo vệ dữ liệu khi được lưu trong thiết bị/kho lưu trữ. |
| E2EE (End-to-End Encryption) | Mã hóa đầu cuối | Chỉ các đầu cuối có khóa thích hợp mới giải mã được nội dung; khác với chỉ mã hóa HTTPS hoặc hàng đợi. |
| Secret | Bí mật xác thực | Mật khẩu, token, khóa hoặc thông tin không được commit lên Git. |
| Least Privilege | Đặc quyền tối thiểu | Chỉ cấp quyền cần thiết cho người dùng/service. |

## 8. Quy ước dùng thuật ngữ trong tài liệu và code

1. Dùng **người dùng** cho User; dùng **thiết bị** cho Device; không gọi hai khái niệm này thay thế nhau.
2. Dùng **hội thoại** cho Conversation; dùng **nhóm** cho Group; một nhóm có thể có một hội thoại nhóm.
3. Dùng **đã gửi** (Sent), **đã nhận** (Delivered) và **đã xem** (Read/Seen) như ba trạng thái khác nhau.
4. Dùng **ACK** cho xác nhận thiết bị đã lưu tin nhắn thành công; không dùng ACK để chỉ việc socket đã nhận dữ liệu vào RAM.
5. Dùng **Central Database** cho dữ liệu hệ thống và **Local Database** cho lịch sử hội thoại lưu trên thiết bị.
6. Dùng **Temporary Message Relay/Queue** cho tin nhắn chờ nhận; không gọi nó là kho lịch sử chat lâu dài.
7. Dùng **Redis Pub/Sub/Adapter** cho truyền sự kiện giữa Backend instance; không coi nó là durable offline queue.
8. Dùng **người dùng online đồng thời** cho mục tiêu 1.000 người; dùng **kết nối thiết bị** khi nói số lượng phiên/kết nối cụ thể.
9. Dùng **thành viên nhóm** cho số người thuộc nhóm; dùng **người tham gia media đồng thời** cho số luồng thoại/video trong cuộc gọi.
10. Viết hoa mã module thống nhất: AUTH, USER, CONTACT, CONV, MSG, GROUP, MEDIA, RTC, SEARCH, CALL, PRIVACY, ADMIN, AI, SETTINGS, DEVICE, NOTI.

---

**Kết thúc — Glossary v1.0**
