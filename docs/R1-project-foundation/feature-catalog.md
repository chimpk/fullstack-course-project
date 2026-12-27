# Yumo — Feature Catalog & MoSCoW

> **Phiên bản:** 1.0  
> **Ngày cập nhật:** 27/12/2026  
> **Trạng thái:** Danh mục phạm vi đã tổng hợp theo lựa chọn của nhóm  
> **Loại tài liệu:** Feature Catalog / MoSCoW  
> **Tài liệu liên quan:** [project-vision.md](project-vision.md), [project-scope.md](project-scope.md), [glossary.md](glossary.md), [project-roadmap.md](project-roadmap.md)

---

## 1. Mục đích

Tài liệu này liệt kê 16 module ứng viên của Yumo, mức ưu tiên MoSCoW đã được nhóm lựa chọn, các chức năng chính trong mỗi module và các nội dung chưa nằm trong cam kết v1.0.

MoSCoW được chọn ở **cấp module**. Việc một module ở mức Must Have không có nghĩa tất cả tính năng nâng cao của module phải hoàn thành ngay ở MVP. Các chức năng sẽ được triển khai theo thứ tự trong [project-roadmap.md](project-roadmap.md).

## 2. Kết quả MoSCoW đã chốt

| STT | ID | Module | Mức độ | Ghi chú |
|---:|---|---|---|---|
| 1 | AUTH | Xác thực và tài khoản | **Must Have** | JWT, đăng ký/đăng nhập và quản lý phiên. |
| 2 | USER | Hồ sơ người dùng | **Must Have** | Hồ sơ và thông tin hiển thị cơ bản. |
| 3 | CONTACT | Bạn bè và danh bạ | **Must Have** | Tìm kiếm, lời mời và quan hệ bạn bè. |
| 4 | CONV | Cuộc trò chuyện | **Must Have** | Hội thoại cá nhân và nhóm. |
| 5 | MSG | Tin nhắn | **Must Have** | Real-time, trạng thái, lưu Local DB và đồng bộ. |
| 6 | GROUP | Nhóm trò chuyện | **Must Have** | Tạo, thêm/xóa thành viên, rời/giải tán nhóm. |
| 7 | MEDIA | Ảnh, video và tệp | **Must Have** | Gửi media, preview, lưu local và backup Drive tùy chọn. |
| 8 | RTC | Giao tiếp thời gian thực | **Must Have** | WebSocket, Presence, Typing và sự kiện real-time. |
| 9 | SEARCH | Tìm kiếm | **Must Have** | Tìm user, nhóm, hội thoại và nội dung hiện có trên thiết bị. |
| 10 | CALL | Gọi thoại và video | **Must Have** | WebRTC 1-1, phòng thoại và video nhóm theo lộ trình. |
| 11 | PRIVACY | Quyền riêng tư | **Must Have** | Phân quyền, chặn và bảo vệ dữ liệu. |
| 12 | ADMIN | Quản trị hệ thống | **Must Have** | Quản lý cơ bản và theo dõi hoạt động. |
| 13 | AI | Tính năng AI | **Could Have** | Use case chưa xác định; không chặn hoàn thành phiên bản cốt lõi. |
| 14 | SETTINGS | Cài đặt | **Must Have** | Cài đặt tài khoản, giao diện và thông báo cơ bản. |
| 15 | DEVICE | Quản lý thiết bị | **Must Have** | Tối đa 3 thiết bị, đồng bộ và khôi phục. |
| 16 | NOTI | Thông báo | **Must Have** | Thông báo tin nhắn, lời mời, nhóm và cuộc gọi. |

### 2.1. Phân bổ

- Must Have: **15 module (93,75%)**.
- Should Have: **0 module**.
- Could Have: **1 module (6,25%)**.
- Won't Have: **0 module**.

Không có module nào được nhóm xếp Won't Have. Tuy nhiên, một số chức năng cụ thể được xác định là ngoài phạm vi hoặc chưa cam kết trong v1.0 ở Mục 5.

## 3. Chi tiết module và chức năng

### 3.1. AUTH — Xác thực và tài khoản

**MoSCoW: Must Have**

**Mục tiêu:** Xác thực danh tính người dùng và bảo vệ các chức năng cần đăng nhập.

| ID | Chức năng | Mức triển khai |
|---|---|---|
| AUTH-01 | Đăng ký tài khoản | Must |
| AUTH-02 | Đăng nhập bằng thông tin tài khoản | Must |
| AUTH-03 | Cấp và xác thực JWT cho request được bảo vệ | Must |
| AUTH-04 | Đăng xuất/thu hồi phiên phù hợp | Must |
| AUTH-05 | Quản lý phiên và thiết bị đăng nhập | Must |
| AUTH-06 | Đổi mật khẩu/khôi phục tài khoản | Cơ bản trong phạm vi; phương thức cụ thể cần chốt |
| AUTH-07 | Xác minh email hoặc số điện thoại | Chưa chốt phương thức |

**Điều kiện/ghi chú:** JWT cần được xác thực ở Backend; frontend không tự quyết định quyền truy cập. Một tài khoản chỉ được có tối đa 3 thiết bị đăng nhập đồng thời.

### 3.2. USER — Hồ sơ người dùng

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| USER-01 | Xem hồ sơ người dùng | Must |
| USER-02 | Cập nhật tên hiển thị và thông tin giới thiệu cơ bản | Must |
| USER-03 | Thêm/thay đổi ảnh đại diện | Must |
| USER-04 | Hiển thị trạng thái hoạt động theo thiết lập quyền riêng tư | Must |
| USER-05 | Tùy biến hồ sơ nâng cao | Chưa cam kết |

**Lưu ý:** Không đưa thông tin xác thực hoặc dữ liệu nhạy cảm vào phần hồ sơ hiển thị công khai.

### 3.3. CONTACT — Bạn bè và danh bạ

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| CONTACT-01 | Tìm kiếm người dùng theo email hoặc tên | Must |
| CONTACT-02 | Gửi lời mời kết bạn | Must |
| CONTACT-03 | Chấp nhận/từ chối lời mời | Must |
| CONTACT-04 | Xem danh sách bạn bè | Must |
| CONTACT-05 | Xóa bạn | Must |
| CONTACT-06 | Chặn/bỏ chặn người dùng | Must |
| CONTACT-07 | Gợi ý bạn bè tự động/thông minh | Ngoài cam kết v1.0 |

### 3.4. CONV — Cuộc trò chuyện

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| CONV-01 | Mở hội thoại riêng 1-1 | Must |
| CONV-02 | Hiển thị danh sách hội thoại | Must |
| CONV-03 | Mở lại hội thoại và tải lịch sử có trên thiết bị | Must |
| CONV-04 | Mở hội thoại nhóm mà người dùng là thành viên | Must |
| CONV-05 | Xem thông tin và thành viên nhóm | Must |
| CONV-06 | Ghim/lưu trữ/tắt tiếng hội thoại | Tính năng giao diện tùy mức hoàn thiện |

**Nguyên tắc lưu trữ:** Central Database chỉ lưu metadata cần thiết để quản lý/định tuyến hội thoại; nội dung lịch sử lưu lâu dài trên Local Database của thiết bị.

### 3.5. MSG — Tin nhắn

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| MSG-01 | Gửi/nhận tin nhắn văn bản 1-1 theo thời gian thực | Must |
| MSG-02 | Gửi/nhận tin nhắn văn bản trong nhóm | Must |
| MSG-03 | Lưu lịch sử tin nhắn vào Local Database | Must |
| MSG-04 | Tải lại lịch sử khi mở lại hội thoại | Must |
| MSG-05 | Hiển thị trạng thái đã gửi | Must |
| MSG-06 | Hiển thị trạng thái đã nhận/đã xem | Must |
| MSG-07 | Đồng bộ tin nhắn giữa tối đa 3 thiết bị | Must |
| MSG-08 | Giữ tạm tin nhắn đã mã hóa khi thiết bị nhận offline | Must |
| MSG-09 | ID tin nhắn duy nhất, retry và chống trùng | Must |
| MSG-10 | Chỉnh sửa, thu hồi, trả lời, thả cảm xúc | Mức cơ bản theo quy tắc nghiệp vụ; chi tiết cần chốt |
| MSG-11 | Tin nhắn hẹn giờ/hiệu ứng nâng cao | Ngoài cam kết v1.0 |

**Quy tắc ACK:** Thiết bị nhận chỉ ACK sau khi đã lưu thành công tin nhắn vào Local Database. ACK của từng thiết bị cần được theo dõi riêng.

### 3.6. GROUP — Nhóm trò chuyện

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| GROUP-01 | Tạo nhóm | Must |
| GROUP-02 | Thêm thành viên | Must |
| GROUP-03 | Xóa thành viên theo quyền | Must |
| GROUP-04 | Rời nhóm | Must |
| GROUP-05 | Giải tán nhóm bởi trưởng nhóm | Must |
| GROUP-06 | Quản lý vai trò trưởng nhóm/quản trị viên cơ bản | Must |
| GROUP-07 | Giới hạn tối đa 20 thành viên, tính cả trưởng nhóm | Must |
| GROUP-08 | Cộng đồng/phòng công khai có quy mô vượt 20 người | Ngoài phạm vi v1.0 |

**Điều kiện nghiệm thu:** Nhóm đang có đủ 20 thành viên phải từ chối yêu cầu thêm thành viên thứ 21. Chỉ trưởng nhóm được giải tán nhóm theo yêu cầu hiện tại.

### 3.7. MEDIA — Ảnh, video và tệp

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| MEDIA-01 | Chọn và gửi hình ảnh trong chat | Must |
| MEDIA-02 | Preview hình ảnh trước khi gửi | Must |
| MEDIA-03 | Gửi file đính kèm | Must |
| MEDIA-04 | Gửi video | Must trong phạm vi MEDIA; triển khai theo khả năng hạ tầng |
| MEDIA-05 | Lưu media trên thiết bị người dùng | Must |
| MEDIA-06 | Người dùng tùy chọn kết nối Google để backup lên Drive | Must theo phạm vi đã chọn; chi tiết tích hợp cần đặc tả |
| MEDIA-07 | Truyền media cho người nhận bằng cơ chế được thiết kế riêng | Must; kiến trúc delivery cần chốt |
| MEDIA-08 | Nén/chuyển mã media bất đồng bộ nâng cao | Optional/không phải điều kiện MVP |
| MEDIA-09 | Kho media tập trung lâu dài của Yumo | Không thuộc kiến trúc Local-first hiện tại |

**Lưu ý:** Firebase Storage không phải Google Drive. Yumo đang định hướng tích hợp Google Drive API cho sao lưu do người dùng chủ động cấp quyền. Drive của người gửi không tự động cho người nhận quyền truy cập file.

### 3.8. RTC — Giao tiếp thời gian thực

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| RTC-01 | WebSocket kết nối thời gian thực | Must |
| RTC-02 | Gửi/nhận sự kiện tin nhắn mà không reload trang | Must |
| RTC-03 | Presence Online/Offline | Must |
| RTC-04 | Trạng thái “đang soạn tin...” | Must |
| RTC-05 | Reconnect khi mất kết nối | Must |
| RTC-06 | Đồng bộ sự kiện giữa Backend instance | Must ở Mốc 4 qua Redis Adapter/Pub/Sub phù hợp |
| RTC-07 | Redis cache user profile/danh sách bạn bè | Mức tối ưu trong Mốc 4 |

**Ghi chú:** Redis Pub/Sub/Adapter dùng để phát tán sự kiện giữa instance; không thay thế durable temporary store/queue cho tin nhắn người nhận offline.

### 3.9. SEARCH — Tìm kiếm

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| SEARCH-01 | Tìm người dùng theo tên/email | Must |
| SEARCH-02 | Tìm bạn bè | Must |
| SEARCH-03 | Tìm nhóm mà người dùng có quyền truy cập | Must |
| SEARCH-04 | Tìm hội thoại | Must |
| SEARCH-05 | Tìm nội dung tin nhắn có trên Local Database | Must |
| SEARCH-06 | Tìm toàn bộ lịch sử trên mọi thiết bị khi dữ liệu không tồn tại cục bộ | Ngoài cam kết hiện tại, trừ khi có phương án đồng bộ/backup riêng |

### 3.10. CALL — Gọi thoại và video

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| CALL-01 | Signaling/handshake để thiết lập kết nối | Must |
| CALL-02 | Gọi video 1-1 bằng WebRTC | Must, ưu tiên triển khai trước |
| CALL-03 | Gọi thoại 1-1 | Must |
| CALL-04 | Bật/tắt micro | Must |
| CALL-05 | Bật/tắt camera | Must với video call |
| CALL-06 | Kết thúc cuộc gọi | Must |
| CALL-07 | Popup/giao diện cuộc gọi đến (ringing) | Must |
| CALL-08 | Phòng thoại nhóm và nút kêu gọi thành viên | Must trong phạm vi sản phẩm |
| CALL-09 | Gọi video nhóm, mục tiêu nhóm không quá 20 thành viên | Must ở mức mục tiêu tốt nghiệp; phải kiểm thử tải media riêng |
| CALL-10 | Chia sẻ màn hình/ghi hình cuộc gọi | Ngoài phạm vi v1.0 |

**Lộ trình:** Hoàn thiện cuộc gọi 1-1 trước; sau đó phát triển phòng thoại nhóm và mở rộng video nhóm. Giới hạn nhóm 20 thành viên không tự động chứng minh 20 luồng media đồng thời có chất lượng tốt; cần có kết quả kiểm thử.

### 3.11. PRIVACY — Quyền riêng tư

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| PRIV-01 | Xác thực quyền truy cập ở Backend | Must |
| PRIV-02 | Chặn người dùng và áp dụng quy tắc liên hệ | Must |
| PRIV-03 | Kiểm tra quyền xem/nhắn tin/tham gia nhóm và cuộc gọi | Must |
| PRIV-04 | Bảo vệ kết nối truyền tải | Must |
| PRIV-05 | Bảo vệ dữ liệu tạm thời và thông tin nhạy cảm | Must |
| PRIV-06 | Thu hồi phiên/thiết bị | Must |
| PRIV-07 | E2EE toàn diện cho mọi loại dữ liệu | Chưa được chốt; không mặc định xem là đã triển khai |

### 3.12. ADMIN — Quản trị hệ thống

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| ADMIN-01 | Trang/chức năng quản trị cơ bản | Must |
| ADMIN-02 | Xem và quản lý người dùng | Must |
| ADMIN-03 | Xử lý báo cáo/vi phạm ở mức đồ án | Must |
| ADMIN-04 | Xem tình trạng hoạt động hệ thống | Must |
| ADMIN-05 | Phân tích quản trị nâng cao và dashboard BI | Ngoài cam kết v1.0 |

### 3.13. AI — Tính năng AI

**MoSCoW: Could Have**

- Chưa xác định use case cụ thể.
- Không phải điều kiện hoàn thành MVP hoặc phiên bản cốt lõi.
- Có thể xem xét trợ lý, tóm tắt hội thoại hoặc hỗ trợ soạn trả lời sau khi nhóm thống nhất.
- Trước khi triển khai phải xác định dữ liệu được gửi tới mô hình, cách xin phép người dùng, bảo mật, chi phí và giới hạn.

### 3.14. SETTINGS — Cài đặt

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| SETTINGS-01 | Cài đặt tài khoản cơ bản | Must |
| SETTINGS-02 | Cài đặt giao diện cơ bản | Must |
| SETTINGS-03 | Cài đặt âm thanh/thông báo | Must |
| SETTINGS-04 | Truy cập thiết lập quyền riêng tư | Must |
| SETTINGS-05 | Truy cập/quản lý thiết bị | Must |
| SETTINGS-06 | Chủ đề nâng cao và tùy biến sâu | Ngoài cam kết v1.0 |

### 3.15. DEVICE — Quản lý thiết bị

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| DEVICE-01 | Liên kết thiết bị với tài khoản | Must |
| DEVICE-02 | Giới hạn 3 thiết bị đăng nhập đồng thời | Must |
| DEVICE-03 | Hiển thị/quản lý thiết bị đang đăng nhập | Must |
| DEVICE-04 | Đồng bộ tin nhắn đến các thiết bị của cùng tài khoản | Must |
| DEVICE-05 | Theo dõi ACK/cursor riêng cho mỗi thiết bị | Must |
| DEVICE-06 | Cho phép thiết bị offline đồng bộ lại tin còn hạn | Must |
| DEVICE-07 | Đăng nhập thiết bị mới và khôi phục qua PIN 6 số | Must |
| DEVICE-08 | Thiết bị chính xác nhận và truyền dữ liệu sang thiết bị mới | Must |
| DEVICE-09 | Thu hồi thiết bị cũ khi thêm thiết bị thứ tư | Quy trình cần chốt; tài khoản không được vượt quá 3 thiết bị đồng thời |
| DEVICE-10 | Khôi phục tự động vô điều kiện khi không có PIN/không có thiết bị chính/bản sao lưu | Không thuộc phạm vi |

**Lưu ý bảo mật:** PIN 6 số không nên là khóa mã hóa duy nhất. Quy trình cần giới hạn lần nhập sai, xác nhận thiết bị chính và truyền dữ liệu qua kênh an toàn.

### 3.16. NOTI — Thông báo

**MoSCoW: Must Have**

| ID | Chức năng | Mức triển khai |
|---|---|---|
| NOTI-01 | Thông báo tin nhắn mới | Must |
| NOTI-02 | Thông báo lời mời kết bạn | Must |
| NOTI-03 | Thông báo sự kiện nhóm | Must |
| NOTI-04 | Thông báo cuộc gọi đến | Must |
| NOTI-05 | Thông báo/kêu gọi thành viên tham gia phòng thoại | Must |
| NOTI-06 | Tùy chỉnh thông báo cơ bản | Must |
| NOTI-07 | Lịch thông báo và quy tắc thông báo nâng cao | Ngoài cam kết v1.0 |

## 4. Phụ thuộc chính giữa các module

| Module | Phụ thuộc quan trọng |
|---|---|
| AUTH | Central Database, USER, DEVICE, PRIVACY |
| USER | AUTH, MEDIA (avatar), SETTINGS |
| CONTACT | AUTH, USER, PRIVACY, NOTI |
| CONV | AUTH, CONTACT/GROUP, MSG |
| MSG | AUTH, CONV, RTC, DEVICE, durable temporary store, PRIVACY |
| GROUP | AUTH, USER, CONTACT, CONV, NOTI |
| MEDIA | CONV, MSG, Local Storage, Google Drive tùy chọn, cơ chế media delivery |
| RTC | AUTH, MSG, Redis Adapter khi chạy nhiều Backend instance |
| SEARCH | USER, CONTACT, GROUP, Local Database |
| CALL | AUTH, RTC signaling, NOTI, quyền nhóm; WebRTC/media infrastructure |
| PRIVACY | AUTH, CONTACT, GROUP, CONV, DEVICE |
| ADMIN | AUTH, PRIVACY, monitoring/logging |
| AI | Dữ liệu được phép truy cập, PRIVACY; chỉ thực hiện khi được duyệt |
| SETTINGS | AUTH, USER, NOTI, DEVICE, PRIVACY |
| DEVICE | AUTH, MSG, Local Database, durable temporary store, Google Drive tùy chọn |
| NOTI | AUTH, CONTACT, GROUP, CALL, RTC |

## 5. Danh sách ngoài phạm vi v1.0

### 5.1. Ngoài phạm vi theo giới hạn sản phẩm

1. Nhóm có hơn 20 thành viên.
2. Một tài khoản đăng nhập đồng thời trên hơn 3 thiết bị.
3. Một phòng gọi chứa 1.000 người cùng truyền media.
4. Lưu toàn bộ lịch sử tin nhắn lâu dài trong Central Database.
5. Tự động khôi phục lịch sử cũ trên thiết bị mới mà không có PIN/không có xác nhận/không có bản sao lưu.
6. Cam kết khôi phục lịch sử đã mất trên thiết bị cũ khi không có thiết bị nguồn và không có backup.

### 5.2. Chức năng chưa cam kết bàn giao

1. AI bắt buộc hoặc một use case AI cụ thể.
2. Chia sẻ màn hình trong cuộc gọi.
3. Ghi âm/ghi hình cuộc gọi.
4. Cộng đồng công khai quy mô lớn.
5. Tìm kiếm toàn bộ lịch sử trên server khi dữ liệu chỉ tồn tại cục bộ và chưa được đồng bộ.
6. Các tính năng thương mại như thanh toán, quảng cáo, gói thuê bao hoặc SLA thương mại.
7. Tùy biến giao diện nâng cao, hiệu ứng chat phức tạp và phân tích quản trị chuyên sâu.

### 5.3. Các vấn đề chưa quyết định — không tự động xem là Won't Have

- Có triển khai E2EE toàn diện hay không.
- Dùng công nghệ nào cho Local Database trên từng nền tảng.
- Cơ chế durable message queue/store và TTL cụ thể.
- Cách truyền media đến người nhận.
- Số người truyền/nhận media đồng thời trong phòng gọi nhóm.
- Cách thêm thiết bị thứ tư sau khi thu hồi một thiết bị cũ.
- Nền tảng client và thư viện cụ thể.

## 6. Quy tắc thay đổi danh mục

- Mọi thay đổi MoSCoW phải được nhóm thống nhất và ghi nhận phiên bản.
- Không tự ý chuyển một chức năng Must Have thành ngoài phạm vi chỉ vì khó; cần phân tích tác động và quyết định chính thức.
- Nếu thêm chức năng, phải xác định module, mức ưu tiên, phụ thuộc, tiêu chí nghiệm thu và mốc phát triển.
- Nếu thay đổi quy tắc lưu trữ, phải đánh giá tác động tới offline messaging, multi-device, search, backup và privacy.

---

**Kết thúc — Feature Catalog & MoSCoW v1.0**
