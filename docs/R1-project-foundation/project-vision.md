# Yumo — Project Vision (Tầm nhìn dự án)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R1-VIS-01` |
| Trạng thái | `Reviewed` *(đã review & chốt — Trần Ngọc Tấn chỉnh sửa dựa trên bản gốc của Nguyễn Văn Tài)* |
| Phiên bản | `1.2.0` |
| Ngày tạo | `2026-12-27` |
| Owner | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Reviewer | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Nguồn tham chiếu | [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx), [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [governance.md](../R0-foundation/governance.md), [team-info.md](../R0-foundation/team-info.md) |

---

## 1. Yumo là gì?

**Yumo** là nền tảng nhắn tin và gọi điện trực tuyến thời gian thực dành cho người dùng Việt và phổ thông, kết hợp trải nghiệm giao tiếp cá nhân/nhóm trực quan (tham khảo Zalo Web, Messenger, Discord, Telegram) với bài toán kỹ thuật về **mở rộng (scalability), chịu tải và kiểm soát dữ liệu phía người dùng**.

Dự án phục vụ đồng thời hai mục tiêu nối tiếp:
- **Trước mắt (Môn học):** hoàn thành đồ án cuối kỳ môn **Fullstack Web Development** (Đề tài 2 — *Real-time Chat & Video Call Platform*).
- **Dài hạn (Định hướng tốt nghiệp):** phát triển thành sản phẩm có chiều sâu kỹ thuật về phân tán, đồng bộ đa thiết bị, lưu trữ *Local-first*, sao lưu cá nhân và quyền riêng tư.

> Tài liệu này chỉ quản lý **tầm nhìn, bài toán, giá trị và định hướng chiến lược**. Ranh giới phạm vi và ràng buộc nằm tại [project-scope.md](./project-scope.md); danh mục chức năng và MoSCoW nằm tại [feature-catalog.md](./feature-catalog.md); trình tự triển khai nằm tại [project-roadmap.md](./project-roadmap.md).

---

## 2. Bài toán cần giải quyết

### 2.1. Bài toán người dùng
Người dùng phổ thông, nhóm học tập và nhóm làm việc nhỏ cần một không gian giao tiếp thống nhất để:
- Tìm kiếm người dùng, kết nối bạn bè và nhắn tin 1-1 theo thời gian thực.
- Tổ chức nhóm trò chuyện, chia sẻ hình ảnh/tệp đính kèm có xem trước (*preview*).
- Theo dõi trạng thái hiện diện (*Online/Offline*), chỉ báo đang soạn tin (*typing*) và trạng thái gửi/nhận/xem rõ ràng.
- Thực hiện cuộc gọi thoại/video cá nhân và (dài hạn) phòng thoại/video nhóm.
- **Định hướng mở rộng:** giữ quyền kiểm soát dữ liệu tốt hơn thông qua trải nghiệm *Local-first*, đồng bộ đa thiết bị, sao lưu tùy chọn lên Google Drive và truyền tệp trực tiếp giữa các thiết bị (*Device Drop*).

### 2.2. Bài toán kỹ thuật & nghiên cứu
Bên cạnh chức năng giao tiếp, dự án tập trung giải quyết các câu hỏi kỹ thuật có giá trị học thuật:
1. Làm sao để nhiều Backend instance cùng xử lý kết nối thời gian thực mà tin nhắn vẫn đến đúng người nhận?
2. Làm sao để cân bằng tải HTTP/WebSocket, giảm tải truy vấn cơ sở dữ liệu bằng bộ nhớ đệm (*cache*) và duy trì khả năng phục vụ khi một Backend instance gặp sự cố?
3. Làm sao để kết hợp yêu cầu lưu **Message Logs** trên máy chủ (theo đề bài) với trải nghiệm **Local-first** và đồng bộ đa thiết bị mà không mất/trùng tin nhắn?
4. Làm sao để thiết kế cơ chế gọi P2P WebRTC ổn định và đánh giá giới hạn thực tế khi mở rộng sang gọi nhóm?
5. Làm sao để bảo vệ dữ liệu người dùng, phân quyền ở Backend và hỗ trợ sao lưu/khôi phục minh bạch?

---

## 3. Người dùng mục tiêu và bối cảnh sử dụng

| Nhóm người dùng | Bối cảnh sử dụng chính | Nhu cầu ưu tiên |
| :--- | :--- | :--- |
| Bạn bè, cá nhân | Tìm kiếm, kết bạn, nhắn tin và gọi thoại/video 1-1 | Giao diện dễ dùng, phản hồi nhanh, trạng thái gửi/xem rõ ràng |
| Sinh viên, nhóm học tập | Tạo nhóm, trao đổi nội dung, gửi ảnh và tài liệu | Quản lý thành viên theo quyền, xem trước tệp, tìm kiếm thuận tiện |
| Nhóm làm việc nhỏ | Phối hợp từ xa trên nhiều thiết bị (web/laptop/điện thoại) | Đồng bộ ổn định, hoạt động mượt khi chuyển mạng hoặc tạm offline |
| Người dùng quan tâm dữ liệu cá nhân *(dài hạn)* | Tự sao lưu lịch sử/media và chuyển tệp giữa thiết bị riêng | Minh bạch nơi lưu trữ, kiểm soát quyền chia sẻ, sao lưu tùy chọn |

---

## 4. Giá trị mang lại và điểm khác biệt dự kiến

### 4.1. Giá trị cốt lõi (theo Đề tài 2)
- Giao tiếp tức thời, không cần tải lại trang, phản hồi mượt.
- Tích hợp trọn luồng từ chat văn bản, nhóm, đa phương tiện đến gọi video 1-1 WebRTC.
- Kiến trúc sẵn sàng mở rộng ngang (*horizontal scaling*) bằng Docker Compose, Nginx, Redis Pub/Sub/Adapter và Redis Cache.

### 4.2. Định hướng khác biệt dự kiến (theo `yumo-cau-hinh-tham-khao.html` — `Proposed`)
1. **Local-first:** ghi dữ liệu cục bộ trước để hiển thị ngay, sau đó đồng bộ khi có mạng.
2. **Cross-device synchronization:** đồng bộ tin nhắn và trạng thái giữa nhiều thiết bị hợp lệ của cùng tài khoản (giới hạn số thiết bị là thông số đề xuất chưa chốt — xem [project-scope.md](./project-scope.md)).
3. **Drive Backup:** đóng gói, mã hóa và sao lưu dữ liệu tùy chọn lên Google Drive cá nhân do người dùng chủ động cấp quyền (tách biệt với luồng gửi media cho người nhận).
4. **Device Drop:** ghép thiết bị, bắt tay qua server và truyền tệp trực tiếp P2P.
5. **Privacy & quyền kiểm soát dữ liệu:** phân quyền nghiêm ngặt ở Backend, thu hồi phiên/thiết bị và hướng nghiên cứu mã hóa đầu cuối (*E2EE*) cho *Secret Chat*.

---

## 5. Phân tầng định hướng sản phẩm

| Tầng | Vai trò | Nhóm năng lực tiêu biểu | Trạng thái |
| :--- | :--- | :--- | :--- |
| **Core** | Đáp ứng đầy đủ Level 1–4 của Đề tài 2 | Auth (JWT), danh bạ, chat 1-1, nhóm, ảnh/tệp + preview, Presence/Typing, WebRTC 1-1, Redis Pub/Sub/Adapter, Nginx LB, Redis Cache, Docker Compose | `Confirmed` *(theo đề bài)* |
| **Extended** | Điểm khác biệt chủ lực của Yumo | *Local-first*, đồng bộ đa thiết bị, *Drive Backup*, *Device Drop* | `Proposed` *(cần cân đối thời gian)* |
| **Advanced** | Mở rộng chiều sâu kỹ thuật cho tốt nghiệp | Desktop (Tauri), E2EE (*Secret Chat*), gọi thoại/video nhóm, Community, Passkey/TOTP | `Proposed` *(sau Core)* |
| **Experimental** | Hướng nghiên cứu tương lai | AI Local, Plugin, Automation, Mini Apps | `Open Question` |

---

## 6. Giá trị học thuật

Dự án hướng đến thực hành và chứng minh 10 năng lực cốt lõi của kỹ sư phần mềm Full-stack:

| STT | Năng lực học thuật | Nội dung thực hành / chứng minh | Giai đoạn trọng tâm |
|---:| :--- | :--- | :--- |
| 1 | Full-stack Development | Xây dựng giao diện, Backend API, xác thực và quản lý dữ liệu | Môn học |
| 2 | Real-time System | WebSocket/Socket.IO, Presence, Typing, sự kiện tức thời | Môn học |
| 3 | Distributed System | Nhiều Backend instance phối hợp qua dịch vụ dùng chung | Môn học |
| 4 | Load Balancing | Nginx phân phối HTTP & WebSocket tới nhiều Backend container | Môn học |
| 5 | High Availability | Phát hiện và ngừng điều phối request mới tới instance lỗi; đánh giá điểm lỗi đơn | Môn học / Tốt nghiệp |
| 6 | Database Architecture | Kết hợp CSDL máy chủ (MongoDB), Redis cache và (mở rộng) Local DB / đồng bộ | Môn học / Tốt nghiệp |
| 7 | Docker & DevOps | Container hóa, `docker-compose.yml` chạy bằng 1 lệnh, CI/CD | Môn học |
| 8 | Security | JWT, phân quyền Backend, bảo vệ tệp/phiên, định hướng E2EE & khôi phục | Môn học / Tốt nghiệp |
| 9 | Scalability & Performance | Kiểm thử chịu tải có số liệu thực tế và phân tích nút thắt cổ chai | Môn học / Tốt nghiệp |
| 10 | System Monitoring | Theo dõi log, sức khỏe dịch vụ, số kết nối và trạng thái hàng đợi | Môn học / Tốt nghiệp |

---

## 7. Mục tiêu ngắn hạn, trung hạn và dài hạn

| Tầm nhìn | Khoảng thời gian | Mục tiêu chính |
| :--- | :--- | :--- |
| **Ngắn hạn (Môn học)** | Học kỳ 2, 2026–2027 (hạn `12/03/2027`) | Hoàn thiện Core Level 1–4 ổn định, đáp ứng 20 tiêu chí đánh giá và đầy đủ deliverables bắt buộc. |
| **Trung hạn (Sau môn học)** | Sau `03/2027` | Hoàn thiện và kiểm chứng 3 tính năng chủ lực (*Local-first*, *Drive Backup*, *Device Drop*), đồng bộ đa thiết bị và kiểm thử tải bài bản. |
| **Dài hạn (Tốt nghiệp)** | Định hướng đồ án tốt nghiệp | Đánh giá/bổ sung gọi nhóm (SFU nếu cần), E2EE cho *Secret Chat*, Desktop Tauri, độ tin cậy cao và nghiên cứu các hướng *Experimental*. |

---

## 8. Định hướng lưu trữ dữ liệu (Phân tích ở mức R1)

Đề bài yêu cầu *"Lưu trữ tin nhắn (Message Logs): MongoDB (NoSQL)"* và *"Lưu lịch sử chat vào CSDL"*, trong khi định hướng sản phẩm có *Local-first*. **Hai khái niệm này không loại trừ nhau.** Quyết định kiến trúc chính thức sẽ được lập bằng ADR ở R4; ở R1 chỉ phân tích 3 hướng để làm đầu vào cho R2–R4:

| Phương án | Mô tả cấp cao | Đáp ứng đề bài & Rubric | Trải nghiệm & Đa thiết bị | Bảo mật & Độ phức tạp | Rủi ro chính |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Server-centric (MongoDB)** | MongoDB là nguồn sự thật duy nhất lưu tài khoản, quan hệ và toàn bộ Message Logs; client đọc qua API/Socket. | **Cao** — khớp nguyên văn đề bài & tiêu chí #4, #7, #8. | Dễ mở lịch sử trên thiết bị mới; phụ thuộc mạng khi xem tin chưa cache. | Độ phức tạp **thấp**, phù hợp nhóm 2 người trong học kỳ. | Chưa thể hiện được điểm khác biệt *Local-first*. |
| **2. Hybrid: MongoDB + Local-first** | MongoDB vẫn lưu bền vững Message Logs; thiết bị duy trì bản sao Local DB + outbox để hiển thị tức thì, hỗ trợ offline và đồng bộ. | **Cao** — vừa đáp ứng đề bài vừa giữ được *Local-first*. | **Tốt nhất:** mở lịch sử nhanh, hỗ trợ offline & đồng bộ đa thiết bị thuận lợi. | Độ phức tạp **trung bình** (cần cơ chế ID, cursor, chống trùng và xung đột). | Phải thiết kế rõ nguồn sự thật khi xung đột; cần PoC ở R6. |
| **3. Local-first thuần (Server chỉ relay tạm)** | Local DB là kho lâu dài duy nhất; server chỉ giữ tạm bản tin đã mã hóa tới khi nhận ACK/hết hạn TTL. | **Rủi ro cao** — có thể bị đánh giá chưa đáp ứng yêu cầu *"lưu Message Logs vào MongoDB"*. | Quyền riêng tư dữ liệu trên server cao; khôi phục thiết bị mới phức tạp. | Độ phức tạp **cao** (ACK theo thiết bị, relay bền vững, khôi phục & mất dữ liệu). | Lệch kỳ vọng giảng viên nếu không được chấp thuận trước bằng văn bản. |

**Hướng ưu tiên nghiên cứu (Proposed — chưa phải ADR):** Ưu tiên khảo sát **Phương án 2 (Hybrid: MongoDB + Local-first)** theo lộ trình tăng dần — hoàn thiện lưu trữ chuẩn trên MongoDB ở Core Level 1, sau đó bổ sung lớp Local DB + outbox ở tầng *Extended* nếu đủ thời gian và PoC đạt.

---

## 9. Tiêu chí thành công

### 9.1. Tiêu chí thành công trong môn học (`Confirmed` — theo đề bài)
| Hạng mục đánh giá | Tỷ trọng | Kỳ vọng |
| :--- | :---: | :--- |
| Chức năng | `30%` | Hoàn thiện ổn định đến hết Level 2 |
| Kỹ thuật Backend | `20%` | Code module hóa, WebRTC (Level 3), Scaling/Redis (Level 4) |
| Frontend & UX | `20%` | Giao diện chat hiện đại, phản hồi nhanh, không giật lag |
| Docker & Triển khai | `15%` | Container chuẩn, `docker-compose.yml` đầy đủ, chạy bằng 1 lệnh |
| Báo cáo & Video | `15%` | Sơ đồ Socket/WebRTC, ảnh log ≥2 container, ERD/Schema, video demo đạt chuẩn |

### 9.2. Tiêu chí thành công dài hạn của sản phẩm (`Proposed` — cần định lượng ở R3/R6)
1. **System Capacity:** kiểm thử được khả năng đáp ứng tải cao trong môi trường có ghi rõ cấu hình và giới hạn.
2. **High Availability:** khi dừng một Backend instance, Nginx chuyển hướng request mới sang instance còn hoạt động.
3. **Message Reliability:** không mất tin nhắn đã xác nhận tiếp nhận bền vững trong các kịch bản lỗi nằm trong phạm vi thiết kế.
4. **Multi-device Sync:** đồng bộ tin nhắn nhất quán giữa nhiều thiết bị hợp lệ của cùng một tài khoản.
5. **Offline Messaging:** thiết bị tạm offline nhận lại tin nhắn khi kết nối lại theo cơ chế đồng bộ đã chọn.
6. **Communication Quality:** gọi 1-1 ổn định; gọi nhóm (nếu triển khai) có số liệu giới hạn luồng media thực tế.
7. **Security & Privacy:** ngăn truy cập trái phép ở Backend; bảo vệ phiên, dữ liệu truyền tải và bản sao lưu.
8. **Data Recovery:** khôi phục lịch sử/media minh bạch từ thiết bị nguồn hoặc bản sao lưu hợp lệ.
9. **Observability:** có log và theo dõi trạng thái dịch vụ để chẩn đoán lỗi.

---

## 10. Giả định, ràng buộc và câu hỏi mở

- **Giả định:** Hai thành viên làm việc toàn diện theo mô hình Pair Governance (`R0-GOV-01`); kết quả PoC ở R6 là căn cứ chốt các quyết định kỹ thuật có rủi ro.
- **Ràng buộc:** 2 thành viên, định hướng chi phí **0 đồng / không nhập thẻ**, thời hạn môn học tới `12/03/2027` (khóa Git `13/03/2027`).
- **Câu hỏi mở cần chốt ở R2–R4:**
  - Chốt phương án lưu trữ (1, 2 hay 3 ở mục 8) và lập ADR.
  - Xác định nền tảng client cuối cùng (Web/PWA là chính hay kèm Desktop Tauri).
  - Xác định các giới hạn sản phẩm/kỹ thuật (xem danh sách thông số đề xuất tại [project-scope.md](./project-scope.md)).
  - Chốt màu thương hiệu chính (`#FFAE0C` Gold vs tông Indigo Violet minh họa).
  - Xác định có đưa `Device Drop` và *Drive Backup* vào phạm vi nộp môn học hay để sau.

---

## 11. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `1.2.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài — đã review)* | Hợp nhất chiều sâu sản phẩm & năng lực học thuật của bản `1.0.0` với cấu trúc nguồn gốc chính xác của bản `1.1.0`; bổ sung phân tích 3 phương án MongoDB vs Local-first. |
| `1.1.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài)* | Điều chỉnh bám sát đề bài `.docx` và rubric `.xlsx`, tách 4 tầng `Core/Extended/Advanced/Experimental`. |
| `1.0.0` | `2026-12-27` | Nguyễn Văn Tài | Bản nền tầm nhìn ban đầu (commit `aec8f36`). |
