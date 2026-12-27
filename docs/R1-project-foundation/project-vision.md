# Yumo — Project Vision

> **Phiên bản:** 1.0  
> **Ngày cập nhật:** 27/12/2026  
> **Trạng thái:** Bản nền để nhóm xem xét và thống nhất  
> **Loại tài liệu:** Project Vision  
> **Tài liệu liên quan:** [project-scope.md](project-scope.md), [feature-catalog.md](feature-catalog.md), [glossary.md](glossary.md), [project-roadmap.md](project-roadmap.md)

---

## 1. Tầm nhìn sản phẩm

**Yumo là ứng dụng giao tiếp trực tuyến giúp người dùng nhắn tin, gọi thoại, gọi video và tổ chức các cuộc trò chuyện nhóm trong một trải nghiệm dễ sử dụng, đồng thời là đồ án thực hành xây dựng một sản phẩm Full-stack có kiến trúc triển khai và vận hành phân tán.**

Yumo tham khảo trải nghiệm giao tiếp cá nhân trực quan của Instagram/Messenger và mô hình nhóm, phòng thoại của Discord. Các sản phẩm này chỉ là nguồn tham khảo về cách tổ chức trải nghiệm; Yumo không đặt mục tiêu sao chép nguyên trạng giao diện, thương hiệu hoặc toàn bộ chức năng của các ứng dụng đó.

## 2. Bài toán cần giải quyết

Yumo hướng đến nhu cầu giao tiếp từ xa trong một ứng dụng thống nhất. Người dùng cần có khả năng:

- Tìm kiếm người dùng và kết nối với nhau.
- Nhắn tin cá nhân theo thời gian thực.
- Tạo nhóm để học tập, làm việc hoặc trò chuyện.
- Gửi ảnh, video và tệp trong hội thoại.
- Gọi thoại/gọi video cá nhân và sử dụng phòng thoại nhóm.
- Kêu gọi/thông báo cho thành viên nhóm tham gia phòng thoại khi cần.
- Tiếp tục nhận tin nhắn khi thiết bị bị offline rồi kết nối lại.
- Sử dụng cùng một tài khoản trên tối đa 3 thiết bị và đồng bộ tin nhắn giữa các thiết bị đó.

Bài toán kỹ thuật đi kèm là làm thế nào để ứng dụng tiếp tục phục vụ khi lượng kết nối tăng, nhiều Backend instance cùng hoạt động hoặc một Backend instance gặp sự cố.

## 3. Đối tượng người dùng

Yumo hướng đến **người dùng phổ thông**, không giới hạn vào một ngành nghề hoặc nhóm tuổi cụ thể trong phạm vi đồ án.

Những nhóm sử dụng tiêu biểu:

- Bạn bè và người thân cần trò chuyện từ xa.
- Sinh viên và nhóm học tập cần trao đổi nội dung, chia sẻ tệp và gọi nhóm.
- Nhóm làm việc nhỏ cần một không gian hội thoại chung.
- Người dùng cá nhân muốn nhắn tin và gọi điện trên nhiều thiết bị.

### Nhu cầu ưu tiên

1. Giao diện dễ hiểu, dễ làm quen.
2. Các thao tác thường dùng cần rõ ràng và nhanh.
3. Tin nhắn được gửi/nhận ổn định, không cần tải lại trang.
4. Trạng thái kết nối, gửi, nhận và đã xem được thể hiện dễ hiểu.
5. Ứng dụng hoạt động phù hợp trên các thiết bị mà nhóm lựa chọn triển khai.

## 4. Bối cảnh sử dụng chính

| Bối cảnh | Nhu cầu của người dùng |
|---|---|
| Trò chuyện cá nhân | Tìm người dùng, kết bạn, mở hội thoại và nhắn tin 1-1. |
| Học tập/làm việc nhóm | Tạo nhóm, thêm thành viên, trao đổi tin nhắn và tệp. |
| Trò chuyện từ xa | Gọi thoại hoặc video cá nhân. |
| Họp/thảo luận nhóm | Mở phòng thoại, gửi thông báo/kêu gọi thành viên tham gia. |
| Dùng nhiều thiết bị | Nhắn tin trên điện thoại và nhận được nội dung đồng bộ trên laptop/tablet. |
| Thiết bị tạm offline | Thiết bị kết nối lại và nhận các tin nhắn còn trong thời hạn lưu tạm. |
| Đổi thiết bị | Người dùng có thể khôi phục lịch sử từ thiết bị chính; nếu không khôi phục thì thiết bị mới không có lịch sử cũ. |

## 5. Điểm khác biệt và định hướng

### 5.1. Trải nghiệm người dùng

- Giao diện dễ dùng, dễ làm quen nhanh.
- Tập trung vào các thao tác cốt lõi: nhắn tin, tạo nhóm, gửi media và bắt đầu cuộc gọi.
- Hướng đến trải nghiệm mượt mà trong giới hạn hạ tầng đồ án.

### 5.2. Quy mô và khả năng chịu tải

- Mục tiêu kiểm thử **1.000 người dùng online đồng thời**.
- Mỗi tài khoản được đăng nhập tối đa **3 thiết bị đồng thời**.
- Nếu 1.000 tài khoản cùng sử dụng đủ 3 thiết bị, hệ thống có thể phải quản lý khoảng **3.000 kết nối thiết bị**.
- Khi một Backend instance gặp sự cố, Load Balancer cần ngừng điều phối yêu cầu mới tới instance lỗi và chuyển sang instance còn hoạt động.

### 5.3. Giao tiếp nhóm

- Mỗi nhóm có tối đa **20 thành viên**, tính cả trưởng nhóm.
- Hỗ trợ trò chuyện nhóm và phòng thoại nhóm.
- Có chức năng thông báo/kêu gọi thành viên tham gia phòng thoại; lời mời không tự động bật micro/camera hoặc ép người dùng tham gia.

### 5.4. Kiến trúc Local-first

Yumo định hướng lưu trữ kết hợp:

- **Central Database:** quản lý tài khoản, hồ sơ cơ bản, quan hệ bạn bè, nhóm, thành viên, thiết bị và metadata cần thiết để vận hành.
- **Local Database:** lưu lâu dài lịch sử tin nhắn trên thiết bị người dùng.
- **Temporary Message Relay/Queue:** giữ tạm bản tin đã mã hóa để chuyển tiếp tới thiết bị chưa nhận; xóa/đánh dấu hoàn tất theo ACK và thời hạn được quy định.
- **Media:** ưu tiên lưu trên thiết bị; người dùng có thể tự chọn sao lưu lên Google Drive.

Backend không được xem là kho lưu lịch sử hội thoại lâu dài trong thiết kế hiện tại.

### 5.5. Định hướng AI

AI thuộc nhóm **Could Have**. Nhóm chưa xác định use case cụ thể; AI không phải điều kiện nghiệm thu của phiên bản cốt lõi. Chỉ bổ sung khi nhóm thống nhất mục tiêu, dữ liệu được phép sử dụng, chi phí và rủi ro quyền riêng tư.

## 6. Giá trị học thuật

Yumo được xây dựng trước hết như đồ án tốt nghiệp và môi trường thực hành quy trình phát triển sản phẩm Full-stack, không đặt mục tiêu thương mại hóa ngay trong phạm vi 1.0.

Nhóm muốn nghiên cứu, thực hành và chứng minh 10 năng lực sau:

| STT | Giá trị học thuật | Nội dung cần thực hành/chứng minh |
|---:|---|---|
| 1 | Full-stack Development | Xây dựng giao diện, Backend, API, xác thực và dữ liệu. |
| 2 | Real-time System | WebSocket, sự kiện thời gian thực, nhắn tin và gọi thoại/video. |
| 3 | Distributed System | Nhiều Backend instance và dịch vụ dùng chung phối hợp. |
| 4 | Load Balancing | Phân phối request/kết nối tới nhiều Backend instance. |
| 5 | High Availability | Phát hiện và xử lý khi một Backend instance gặp lỗi; đánh giá điểm lỗi đơn ở dịch vụ phụ thuộc. |
| 6 | Database Architecture | Kết hợp Central Database, Local Database, hàng đợi tin nhắn tạm và đồng bộ đa thiết bị. |
| 7 | Docker & DevOps | Container hóa, cấu hình môi trường, triển khai bằng Docker Compose. |
| 8 | Security | Xác thực, phân quyền, bảo vệ dữ liệu, quản lý thiết bị và quy trình khôi phục. |
| 9 | Scalability & Performance | Thiết kế và kiểm thử mục tiêu 1.000 người dùng online đồng thời. |
| 10 | System Monitoring | Theo dõi trạng thái dịch vụ, tải, lỗi, kết nối và hàng đợi. |

## 7. Tiêu chí đánh giá thành công

Nhóm đã chọn 9 tiêu chí đánh giá thành công ban đầu:

| STT | Tiêu chí | Mục tiêu kiểm chứng |
|---:|---|---|
| 1 | System Capacity | Kiểm thử với mục tiêu 1.000 người dùng online đồng thời trong môi trường được mô tả rõ. |
| 2 | High Availability | Khi một Backend instance ngừng hoạt động, hệ thống phát hiện và chuyển request mới sang instance còn hoạt động. |
| 3 | Message Reliability | Không mất tin nhắn đã được hệ thống xác nhận tiếp nhận bền vững trong các kịch bản lỗi nằm trong phạm vi bảo vệ đã thiết kế. |
| 4 | Multi-device | Một tài khoản sử dụng tối đa 3 thiết bị và tin nhắn được đồng bộ tới các thiết bị hợp lệ. |
| 5 | Offline Messaging | Thiết bị offline nhận lại tin nhắn sau khi kết nối lại nếu tin nhắn còn trong thời hạn lưu tạm. |
| 6 | Communication | Gọi cá nhân và sử dụng phòng thoại/video nhóm trong giới hạn sản phẩm; quy mô truyền media phải được kiểm thử. |
| 7 | Security | Người không có quyền không thể truy cập dữ liệu hoặc chức năng của người khác. |
| 8 | Data Recovery | Khôi phục dữ liệu sang thiết bị mới bằng quy trình xác nhận từ thiết bị chính và PIN sao lưu; nêu rõ giới hạn khi không có bản sao lưu. |
| 9 | Monitoring | Theo dõi trạng thái dịch vụ, tải hệ thống và phát hiện Backend instance gặp lỗi. |

### Bằng chứng nghiệm thu dự kiến

- Báo cáo kiểm thử tải, cấu hình máy, số kết nối và kết quả đo.
- Video/log mô tả Backend instance bị dừng và request mới được xử lý bởi instance khác.
- Kịch bản tin nhắn offline và đồng bộ sau khi online.
- Kịch bản đồng bộ tin nhắn trên điện thoại, laptop và tablet.
- Kịch bản từ chối thiết bị đăng nhập thứ tư khi chưa thu hồi thiết bị cũ.
- Kịch bản tạo nhóm 20 thành viên và từ chối thành viên thứ 21.
- Kịch bản gọi cá nhân và phòng thoại/video nhóm.
- Kịch bản khôi phục dữ liệu từ thiết bị chính sang thiết bị mới.
- Dashboard/log monitoring thể hiện trạng thái dịch vụ.

## 8. Các giới hạn sản phẩm đã thống nhất

| Hạng mục | Giới hạn/mục tiêu |
|---|---:|
| Người dùng online đồng thời | 1.000 |
| Thành viên tối đa trong một nhóm | 20, bao gồm trưởng nhóm |
| Thiết bị đăng nhập tối đa trên một tài khoản | 3 |
| Gọi cá nhân | 1-1, thoại và video |
| Phòng thoại/video nhóm | Theo nhóm tối đa 20 thành viên; số người truyền media đồng thời phải được kiểm thử riêng |

**1.000 người dùng online đồng thời là mục tiêu kiểm thử, không phải giới hạn tổng số tài khoản đăng ký.** Đây cũng không phải cam kết 1.000 người cùng tham gia một phòng gọi.

## 9. Nguyên tắc lưu trữ và đồng bộ

1. Tin nhắn được lưu lâu dài trên Local Database của từng thiết bị.
2. Khi gửi tin, thiết bị lưu bản tin cục bộ trước khi chuyển đến Backend theo thiết kế đồng bộ.
3. Backend kiểm tra quyền và chuyển tiếp bản tin đã mã hóa.
4. Thiết bị nhận lưu thành công vào Local Database rồi mới gửi ACK.
5. Thiết bị offline có bản tin chờ riêng theo thiết bị; bản tin được giữ trong hàng đợi tới khi nhận ACK hoặc hết hạn.
6. Mỗi tin nhắn cần ID duy nhất; đồng bộ cần cursor/sequence và cơ chế chống trùng.
7. Khi đăng nhập thiết bị mới, người dùng có thể nhập PIN sao lưu 6 chữ số và phải được thiết bị chính xác nhận trước khi truyền dữ liệu.
8. Nếu không thực hiện khôi phục, thiết bị mới đăng nhập nhưng không có lịch sử cũ.
9. Media được lưu trên thiết bị; Google Drive là lựa chọn sao lưu do người dùng chủ động cấp quyền.
10. Google Drive của người gửi không tự động cấp quyền xem file cho người nhận; cơ chế gửi media cần được thiết kế riêng.

## 10. Các giả định và điểm còn mở

Các vấn đề sau chưa được xem là quyết định công nghệ cuối cùng:

- Nền tảng client cụ thể (Web, Android, iOS, Desktop hay kết hợp).
- Cơ chế xác thực email, số điện thoại hoặc cả hai.
- Công nghệ Central Database và Local Database cuối cùng.
- Thư viện WebSocket và cách cấu hình Redis Adapter.
- Lựa chọn Message Queue và thời hạn lưu tạm.
- Cơ chế truyền media cho người nhận.
- Mức độ triển khai mã hóa đầu cuối (E2EE).
- Cơ chế thêm thiết bị thứ tư khi tài khoản đã đạt giới hạn 3 thiết bị.
- Số người thực sự truyền media đồng thời trong cuộc gọi nhóm.
- Ngưỡng độ trễ, throughput, tỷ lệ lỗi và thời gian phục hồi cụ thể.
- Use case AI nếu nhóm quyết định phát triển.

Các quyết định trên sẽ được chốt ở giai đoạn thiết kế kỹ thuật. Không được coi một công nghệ đề xuất trong tài liệu là lựa chọn cuối cùng nếu nhóm chưa thống nhất.

## 11. Tuyên bố tầm nhìn

Yumo hướng đến một ứng dụng giao tiếp dễ sử dụng, hỗ trợ nhắn tin và gọi điện cá nhân/nhóm, đồng bộ tối đa 3 thiết bị trên mỗi tài khoản và giới hạn 20 thành viên mỗi nhóm. Điểm trọng tâm của đồ án là kết hợp trải nghiệm giao tiếp thời gian thực với kiến trúc Local-first, Backend có khả năng mở rộng, Load Balancing, Docker, giám sát và kiểm thử chịu tải ở mục tiêu 1.000 người dùng online đồng thời.

---

**Kết thúc — Project Vision v1.0**
