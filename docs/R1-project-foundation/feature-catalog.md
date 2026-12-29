# Yumo — Feature Catalog & MoSCoW (Danh mục chức năng)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R1-FEAT-01` |
| Trạng thái | `Reviewed` *(đã review & chốt — Trần Ngọc Tấn chỉnh sửa dựa trên bản gốc của Nguyễn Văn Tài)* |
| Phiên bản | `1.2.1` |
| Ngày tạo | `2026-12-27` |
| Owner | Chung *(Trần Ngọc Tấn & Nguyễn Văn Tài)* |
| Reviewer | Chung *(kiểm chéo theo [governance.md](../R0-foundation/governance.md))* |
| Nguồn tham chiếu | [`Do an cuoi ky Full-Stack.docx`](../../rubric/Do%20an%20cuoi%20ky%20Full-Stack.docx), [`Bang danh gia DA Full-Stack.xlsx`](../../Bang%20danh%20gia%20DA%20Full-Stack.xlsx), [yumo-research-3w.html](../references/yumo-research-3w.html), [yumo-cau-hinh-tham-khao.html](../references/yumo-cau-hinh-tham-khao.html), [project-scope.md](./project-scope.md), [project-roadmap.md](./project-roadmap.md) |

---

## 1. Quy ước phân loại 3 chiều

Để không trộn lẫn nguồn gốc yêu cầu, mức ưu tiên và trạng thái xác nhận, mỗi chức năng được gắn đủ 3 chiều:

- **MoSCoW** *(áp dụng cho **bản nộp môn học v1.0** — gồm `M1` và `M2`)*:
  - `Must`: bắt buộc cho bản nộp môn học (`Core` / yêu cầu vận hành tối thiểu). Không mặc định đồng nghĩa là do giảng viên yêu cầu trực tiếp.
  - `Should`: quan trọng, nên có nếu tiến độ thuận lợi (phần mở rộng gần như *Local-first*, tìm kiếm, cài đặt, thông báo).
  - `Could`: làm khi dư thời gian hoặc dành cho định hướng tốt nghiệp / nghiên cứu (`M3`, `M4`).
  - `Won't`: chủ động loại khỏi phạm vi v1.0.
- **Mốc phát triển** (xem định nghĩa tại [project-roadmap.md](./project-roadmap.md)): `M1` (MVP môn học) · `M2` (Fullstack hoàn thiện) · `M3` (Mở rộng tốt nghiệp) · `M4` (Nghiên cứu tương lai).
- **Nguồn gốc (`Origin`):** `Assignment` (đề bài) · `Rubric` (bảng chấm) · `Derived` (suy ra để vận hành đầy đủ) · `Product` (định hướng Yumo) · `Reference` (tài liệu tham khảo) · `Research` (cần nghiên cứu/kiểm chứng).
- **Trạng thái (`Status`):** `Confirmed` · `Proposed` · `[unverified]` · `Open Question`.

> Tài liệu này giữ nguyên **toàn bộ 111 mã ID** của bản `1.0.0` (commit `aec8f36`) mà không đổi nghĩa hay tái sử dụng ID, đồng thời bổ sung **14 mã mới** (`MSG-12`, `MEDIA-10`, `AI-01`..`AI-04`, `INFRA-01`..`INFRA-08`) — tổng cộng **125 mã chức năng/năng lực**. Không viết chi tiết Use Case, API, schema hay test case thuộc R3–R7.

---

## 2. Tổng hợp cấp module (16 module + 1 nhóm năng lực `INFRA`)

*Lý do bổ sung nhóm năng lực `INFRA`:* Đề bài Đề tài 2 chấm trực tiếp Docker Compose, Nginx Load Balancing, Redis Pub/Sub/Cache và Message Queue (Optional). Gom vào `INFRA` giúp truy vết rõ với Level 4 và tiêu chí rubric #7–#8, #15–#17 mà không lẫn thành chức năng giao diện người dùng.

| Module | Tên module | Số ID | Ưu tiên cấp module (v1.0) | Tầng chủ đạo | Liên kết đề bài / Rubric |
| :--- | :--- |---:| :--- | :--- | :--- |
| `AUTH` | Xác thực và tài khoản | 7 | `Must` | Core (L1) | Đề bài L1, Rubric #1 |
| `USER` | Hồ sơ người dùng | 5 | `Must` *(cơ bản)* | Core (L1) | Derived, Redis Cache L4 |
| `CONTACT` | Bạn bè và danh bạ | 7 | `Must` | Core (L1) | Đề bài L1, Rubric #2 |
| `CONV` | Cuộc trò chuyện | 6 | `Must` | Core (L1–L2) | Đề bài L1–L2, Rubric #3 |
| `MSG` | Tin nhắn | 12 | `Must` | Core (L1–L2) | Đề bài L1–L2, Rubric #3, #4, #13 |
| `GROUP` | Nhóm trò chuyện | 8 | `Must` | Core (L2) | Đề bài L2, Rubric #5 |
| `MEDIA` | Ảnh, video và tệp | 10 | `Must` *(ảnh/file + preview)* | Core (L2) / Extended | Đề bài L2, Rubric #5, #14 |
| `RTC` | Giao tiếp thời gian thực | 7 | `Must` | Core (L1–L4) | Đề bài L1–L4, Rubric #6, #9 |
| `SEARCH` | Tìm kiếm | 6 | `Must` | Core / Extended | Đề bài L1 (user), Extended |
| `CALL` | Gọi thoại và video | 10 | `Must` *(10/10 ID)* | Core (L3) / Advanced | Đề bài L3, Rubric #14 |
| `PRIVACY` | Quyền riêng tư & bảo mật *(prefix `PRIV`)* | 7 | `Must` *(phân quyền Backend)* | Core / Advanced | Derived, Security |
| `ADMIN` | Quản trị hệ thống | 5 | `Must` | Ngoài yêu cầu chính | Không yêu cầu trong Đề tài 2 |
| `AI` | Tính năng AI & thử nghiệm | 4 | `Could` | Experimental | `yumo-cau-hinh-tham-khao.html` |
| `SETTINGS` | Cài đặt | 6 | `Must` | Core *(cơ bản)* / Extended | Derived |
| `DEVICE` | Quản lý thiết bị & đồng bộ | 10 | `Must` | Extended | *Local-first*, đa thiết bị |
| `NOTI` | Thông báo | 7 | `Must` | Core *(in-app)* / Extended | Derived, Web Push |
| `INFRA` | Hạ tầng, lưu trữ, scaling & vận hành | 8 | `Must` *(kể cả queue)* | Core (L4) | Đề bài L4, Rubric #7–#8, #15–#17, #19 |
| **Tổng** | **16 module + `INFRA`** | **125** | — | — | — |

### 2.1. Tổng hợp phân bổ MoSCoW cấp chức năng (v1.0)

| Mức MoSCoW | Số lượng | Tỷ lệ | Ý nghĩa chính |
| :--- |---:|---:| :--- |
| `Must` | 107 | 85,6% | Đề xuất hiện tại *(gồm cả `AUTH-07` với lưu ý Google là `Could`, và 25 ID đang ở mốc `M3`/`M4`)* |
| `Should` | 0 | 0,0% | Hiện không còn ID nào ở mức `Should` sau đợt điều chỉnh đề xuất |
| `Could` | 7 | 5,6% | `CONTACT-07`, `MSG-11`, `MEDIA-10`, `PRIV-07`, `AI-01`, `DEVICE-05`, `NOTI-05` |
| `Won't` | 11 | 8,8% | Chủ động loại khỏi phạm vi v1.0 |
| **Tổng** | **125** | **100,0%** | Kiểm tra khớp từng dòng với các bảng mục 3 |

> [!NOTE]
> **Tổng kết MoSCoW (`v1.2.1` — đã review & chốt):** `107 Must` (85,6%) · `0 Should` (0,0%) · `7 Could` (5,6%) · `11 Won't` (8,8%).
> - `AUTH-07` thuộc nhóm `Must` (riêng tùy chọn đăng nhập Google là `Could`).
> - `ADMIN-01..04` và `INFRA-05` (*Message Queue*) được chốt ở mức `Must`.
> - 25 ID `Must` giữ mốc triển khai ở `M3`/`M4` (`M1`–`M4` thể hiện thứ tự bàn giao): `CONV-06`, `MSG-07`, `MSG-08`, `MSG-10`, `GROUP-07`, `MEDIA-04`, `MEDIA-05`, `MEDIA-06`, `CALL-08`, `CALL-09`, `CALL-10`, `ADMIN-01`, `ADMIN-02`, `ADMIN-03`, `SETTINGS-02`, `SETTINGS-05`, `DEVICE-02`, `DEVICE-03`, `DEVICE-04`, `DEVICE-06`, `DEVICE-07`, `DEVICE-08`, `DEVICE-09`, `NOTI-06`, `INFRA-08`.

---

## 3. Danh mục chi tiết theo module

### 3.1. AUTH — Xác thực và tài khoản (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `AUTH-01` | Đăng ký tài khoản | `Must` | M1 | `Assignment` | `Confirmed` |
| `AUTH-02` | Đăng nhập bằng thông tin tài khoản | `Must` | M1 | `Assignment` | `Confirmed` |
| `AUTH-03` | Cấp và xác thực JWT cho API/socket được bảo vệ | `Must` | M1 | `Assignment` | `Confirmed` |
| `AUTH-04` | Đăng xuất và thu hồi phiên phù hợp | `Must` | M1 | `Derived` | `Proposed` |
| `AUTH-05` | Quản lý phiên và thiết bị đăng nhập | `Must` | M2 | `Product` | `Proposed` |
| `AUTH-06` | Đổi mật khẩu / khôi phục tài khoản *(email/SMTP)* | `Must` | M2 | `Derived` | `Open Question` |
| `AUTH-07` | Xác minh email (hoặc đăng nhập Google) *(Rubric #1)* | `Must` (Google `Could`) | M2 | `Rubric` | `Open Question` |

### 3.2. USER — Hồ sơ người dùng (`Must` cơ bản)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `USER-01` | Xem hồ sơ người dùng | `Must` | M1 | `Derived` | `Proposed` |
| `USER-02` | Cập nhật tên hiển thị và thông tin giới thiệu cơ bản | `Must` | M1 | `Derived` | `Proposed` |
| `USER-03` | Thêm / thay đổi ảnh đại diện | `Must` | M2 | `Product` | `Proposed` |
| `USER-04` | Hiển thị trạng thái hoạt động theo quyền riêng tư | `Must` | M2 | `Product` | `Proposed` |
| `USER-05` | Tùy biến hồ sơ nâng cao | `Won't` | M4 | `Product` | `Proposed` |

### 3.3. CONTACT — Bạn bè và danh bạ (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `CONTACT-01` | Tìm kiếm người dùng theo email hoặc tên | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONTACT-02` | Gửi lời mời kết bạn | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONTACT-03` | Chấp nhận / từ chối lời mời kết bạn | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONTACT-04` | Xem danh sách bạn bè | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONTACT-05` | Xóa bạn | `Must` | M2 | `Derived` | `Proposed` |
| `CONTACT-06` | Chặn / bỏ chặn người dùng | `Must` | M2 | `Derived` | `Proposed` |
| `CONTACT-07` | Gợi ý bạn bè tự động / thông minh | `Could` | M4 | `Product` | `Proposed` |

### 3.4. CONV — Cuộc trò chuyện (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `CONV-01` | Mở hội thoại riêng 1-1 | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONV-02` | Hiển thị danh sách hội thoại | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONV-03` | Mở lại hội thoại và tải lịch sử đã lưu | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONV-04` | Mở hội thoại nhóm mà người dùng là thành viên | `Must` | M1 | `Assignment` | `Confirmed` |
| `CONV-05` | Xem thông tin và danh sách thành viên nhóm | `Must` | M1 | `Derived` | `Proposed` |
| `CONV-06` | Ghim / lưu trữ / tắt tiếng hội thoại | `Must` | M3 | `Product` | `Proposed` |

### 3.5. MSG — Tin nhắn (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `MSG-01` | Gửi/nhận tin nhắn văn bản 1-1 theo thời gian thực | `Must` | M1 | `Assignment` | `Confirmed` |
| `MSG-02` | Gửi/nhận tin nhắn văn bản trong nhóm | `Must` | M1 | `Assignment` | `Confirmed` |
| `MSG-03` | Lưu lịch sử tin nhắn bền vững *(chốt MongoDB vs Hybrid ở R4)* | `Must` | M1 | `Assignment` | `Open Question` |
| `MSG-04` | Tải lại lịch sử khi mở lại hội thoại | `Must` | M1 | `Assignment` | `Confirmed` |
| `MSG-05` | Hiển thị trạng thái **Đã gửi** (*Sent*) | `Must` | M1 | `Assignment` | `Confirmed` |
| `MSG-06` | Hiển thị trạng thái **Đã xem** (*Seen*) *(mở rộng thêm Đã nhận/Delivered)* | `Must` | M1 | `Assignment` | `Confirmed` |
| `MSG-07` | Đồng bộ tin nhắn giữa nhiều thiết bị của cùng tài khoản | `Must` | M3 | `Product` | `Proposed` |
| `MSG-08` | Giữ tạm tin nhắn cho thiết bị offline và giao lại khi kết nối lại | `Must` | M3 | `Product` | `Proposed` |
| `MSG-09` | ID tin nhắn duy nhất, retry và chống trùng (*idempotency*) | `Must` | M1 | `Derived` | `Proposed` |
| `MSG-10` | Chỉnh sửa, thu hồi, trả lời, thả cảm xúc | `Must` | M3 | `Product` | `Proposed` |
| `MSG-11` | Tin nhắn hẹn giờ / hiệu ứng nâng cao | `Could` | M4 | `Product` | `Proposed` |
| `MSG-12` | Hiển thị định dạng chuẩn **Markdown** (code block, in đậm, danh sách) *(mới)* | `Must` | M2 | `Rubric` | `Proposed` |

### 3.6. GROUP — Nhóm trò chuyện (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `GROUP-01` | Tạo nhóm trò chuyện | `Must` | M1 | `Assignment` | `Confirmed` |
| `GROUP-02` | Thêm thành viên vào nhóm | `Must` | M1 | `Assignment` | `Confirmed` |
| `GROUP-03` | Xóa thành viên theo quyền | `Must` | M1 | `Assignment` | `Confirmed` |
| `GROUP-04` | Rời nhóm | `Must` | M1 | `Assignment` | `Confirmed` |
| `GROUP-05` | Giải tán nhóm (**chỉ trưởng nhóm**) | `Must` | M1 | `Assignment` | `Confirmed` |
| `GROUP-06` | Quản lý vai trò trưởng nhóm / quản trị viên cơ bản | `Must` | M2 | `Derived` | `Proposed` |
| `GROUP-07` | Giới hạn số thành viên mỗi nhóm *(giá trị đề xuất: 20)* | `Must` | M3 | `Product` | `[unverified]` |
| `GROUP-08` | Cộng đồng / phòng công khai quy mô lớn (*Community*) | `Won't` | M3 | `Reference` | `Proposed` |

### 3.7. MEDIA — Ảnh, video và tệp (`Must` cơ bản)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `MEDIA-01` | Chọn và gửi hình ảnh trong khung chat | `Must` | M1 | `Assignment` | `Confirmed` |
| `MEDIA-02` | Xem trước (*preview*) hình ảnh trước khi gửi | `Must` | M1 | `Assignment` | `Confirmed` |
| `MEDIA-03` | Gửi tệp đính kèm trong hội thoại | `Must` | M1 | `Assignment` | `Confirmed` |
| `MEDIA-04` | Gửi video trong hội thoại | `Must` | M3 | `Product` | `Proposed` |
| `MEDIA-05` | Lưu media cục bộ trên thiết bị người dùng | `Must` | M3 | `Product` | `Proposed` |
| `MEDIA-06` | Sao lưu tùy chọn lên Google Drive cá nhân (*Drive Backup*) | `Must` | M3 | `Reference` | `Proposed` |
| `MEDIA-07` | Cơ chế truyền media cho người nhận *(tách biệt với Drive Backup)* | `Must` | M1 | `Derived` | `Open Question` |
| `MEDIA-08` | Nén / chuyển mã media bất đồng bộ qua hàng đợi | `Must` | M2 | `Assignment` | `Proposed` |
| `MEDIA-09` | Kho media tập trung lâu dài phía Yumo *(đối chiếu với Local-first)* | `Won't` | M3 | `Research` | `Open Question` |
| `MEDIA-10` | **Device Drop** — ghép thiết bị & truyền tệp trực tiếp P2P *(mới)* | `Could` | M3 | `Reference` | `Proposed` |

### 3.8. RTC — Giao tiếp thời gian thực (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `RTC-01` | Kết nối WebSocket / Socket.IO hai chiều | `Must` | M1 | `Assignment` | `Confirmed` |
| `RTC-02` | Gửi/nhận sự kiện tin nhắn tức thời, không reload trang | `Must` | M1 | `Assignment` | `Confirmed` |
| `RTC-03` | Trạng thái hiện diện **Online / Offline** (*Presence*) | `Must` | M1 | `Assignment` | `Confirmed` |
| `RTC-04` | Chỉ báo *"User is typing..."* | `Must` | M1 | `Assignment` | `Confirmed` |
| `RTC-05` | Tự động kết nối lại (*reconnect*) khi mất mạng | `Must` | M1 | `Derived` | `Proposed` |
| `RTC-06` | Đồng bộ sự kiện xuyên nhiều Backend instance qua **Redis Adapter/Pub/Sub** | `Must` | M2 | `Assignment` | `Confirmed` |
| `RTC-07` | Tối ưu cache profile/danh sách bạn bè phục vụ luồng realtime | `Must` | M2 | `Assignment` | `Confirmed` |

### 3.9. SEARCH — Tìm kiếm (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `SEARCH-01` | Tìm người dùng theo tên/email *(liên kết `CONTACT-01`)* | `Must` | M1 | `Assignment` | `Confirmed` |
| `SEARCH-02` | Tìm trong danh sách bạn bè | `Must` | M2 | `Derived` | `Proposed` |
| `SEARCH-03` | Tìm nhóm mà người dùng có quyền truy cập | `Must` | M2 | `Derived` | `Proposed` |
| `SEARCH-04` | Tìm hội thoại theo tên/từ khóa | `Must` | M2 | `Derived` | `Proposed` |
| `SEARCH-05` | Tìm nội dung tin nhắn (MongoDB text index / SQLite FTS5) | `Must` | M2 | `Reference` | `Proposed` |
| `SEARCH-06` | Tìm toàn bộ lịch sử trên server khi dữ liệu chỉ lưu cục bộ | `Won't` | M3 | `Research` | `Proposed` |

### 3.10. CALL — Gọi thoại và video (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `CALL-01` | Signaling / handshake thiết lập kết nối WebRTC | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-02` | Gọi video 1-1 (WebRTC Peer-to-Peer) | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-03` | Gọi thoại 1-1 (Audio Call) | `Must` | M2 | `Derived` | `Proposed` |
| `CALL-04` | Bật / tắt micro trong cuộc gọi | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-05` | Bật / tắt camera trong cuộc gọi video | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-06` | Kết thúc cuộc gọi và giải phóng tài nguyên | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-07` | Giao diện cuộc gọi đến (**Ringing popup**), chấp nhận / từ chối | `Must` | M2 | `Assignment` | `Confirmed` |
| `CALL-08` | Phòng thoại nhóm và thông báo/kêu gọi thành viên | `Must` | M3 | `Reference` | `Proposed` |
| `CALL-09` | Gọi video nhóm (đánh giá P2P vs SFU/LiveKit/mediasoup) | `Must` | M3 | `Reference` | `Research` |
| `CALL-10` | Chia sẻ màn hình | `Must` | M4 | `Product` | `Proposed` |

### 3.11. PRIVACY — Quyền riêng tư & bảo mật (`Must` phân quyền, prefix `PRIV`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `PRIV-01` | Xác thực quyền truy cập ở Backend trên mọi API/socket | `Must` | M1 | `Derived` | `Proposed` |
| `PRIV-02` | Áp dụng quy tắc chặn người dùng khi liên hệ | `Must` | M2 | `Derived` | `Proposed` |
| `PRIV-03` | Kiểm tra quyền xem hội thoại, gửi tin, quản lý nhóm và gọi | `Must` | M1 | `Derived` | `Proposed` |
| `PRIV-04` | Bảo vệ kết nối truyền tải (HTTPS/WSS khi triển khai thực tế) | `Must` | M2 | `Derived` | `Proposed` |
| `PRIV-05` | Bảo vệ dữ liệu nhạy cảm, validate đầu vào, chống XSS (kể cả Markdown) | `Must` | M1 | `Derived` | `Proposed` |
| `PRIV-06` | Thu hồi phiên / thiết bị đang đăng nhập | `Must` | M2 | `Derived` | `Proposed` |
| `PRIV-07` | **E2EE** cho *Secret Chat* (định hướng nâng cao) | `Could` | M3 | `Reference` | `Research` |

### 3.12. ADMIN — Quản trị hệ thống (`Must`)

*Lưu ý:* Đề bài Đề tài 2 **không** yêu cầu trang Admin; chỉ triển khai ở mức rất gọn nếu phục vụ theo dõi vận hành.

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `ADMIN-01` | Trang / chức năng quản trị cơ bản | `Must` | M3 | `Product` | `Proposed` |
| `ADMIN-02` | Xem và quản lý người dùng | `Must` | M3 | `Product` | `Proposed` |
| `ADMIN-03` | Xử lý báo cáo vi phạm cơ bản | `Must` | M3 | `Product` | `Proposed` |
| `ADMIN-04` | Xem tình trạng hoạt động hệ thống | `Must` | M2 | `Derived` | `Proposed` |
| `ADMIN-05` | Phân tích quản trị nâng cao và dashboard BI | `Won't` | M4 | `Product` | `Proposed` |

### 3.13. AI — Tính năng AI & thử nghiệm (`Could`)

*Các ID `AI-01`..`AI-04` được đánh số mới từ nhóm Experimental của `yumo-cau-hinh-tham-khao.html`.*

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `AI-01` | **AI Local** — tóm tắt hội thoại chạy cục bộ *(mới)* | `Could` | M4 | `Reference` | `Open Question` |
| `AI-02` | **Plugin** — mở rộng theo quyền khai báo *(mới)* | `Won't` | M4 | `Reference` | `Proposed` |
| `AI-03` | **Automation** — quy tắc tự động xử lý tệp *(mới)* | `Won't` | M4 | `Reference` | `Proposed` |
| `AI-04` | **Mini Apps** — việc cần làm, bình chọn nhanh *(mới)* | `Won't` | M4 | `Reference` | `Proposed` |

### 3.14. SETTINGS — Cài đặt (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `SETTINGS-01` | Cài đặt tài khoản cơ bản | `Must` | M2 | `Derived` | `Proposed` |
| `SETTINGS-02` | Cài đặt giao diện cơ bản (ví dụ sáng/tối) | `Must` | M3 | `Product` | `Proposed` |
| `SETTINGS-03` | Cài đặt âm thanh / thông báo | `Must` | M2 | `Derived` | `Proposed` |
| `SETTINGS-04` | Truy cập thiết lập quyền riêng tư | `Must` | M2 | `Derived` | `Proposed` |
| `SETTINGS-05` | Truy cập và quản lý thiết bị đã đăng nhập | `Must` | M3 | `Product` | `Proposed` |
| `SETTINGS-06` | Chủ đề nâng cao và tùy biến sâu | `Won't` | M4 | `Product` | `Proposed` |

### 3.15. DEVICE — Quản lý thiết bị & đồng bộ (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `DEVICE-01` | Liên kết định danh thiết bị (*Device ID*) với tài khoản | `Must` | M2 | `Product` | `Proposed` |
| `DEVICE-02` | Giới hạn số thiết bị đồng thời/tài khoản *(đề xuất: 3)* | `Must` | M3 | `Product` | `[unverified]` |
| `DEVICE-03` | Hiển thị / quản lý danh sách thiết bị đang đăng nhập | `Must` | M3 | `Product` | `Proposed` |
| `DEVICE-04` | Đồng bộ tin nhắn tới các thiết bị hợp lệ cùng tài khoản | `Must` | M3 | `Product` | `Proposed` |
| `DEVICE-05` | Theo dõi ACK / cursor đồng bộ riêng theo thiết bị | `Could` | M3 | `Derived` | `Research` |
| `DEVICE-06` | Đồng bộ lại tin còn hạn khi thiết bị offline quay lại | `Must` | M3 | `Product` | `Proposed` |
| `DEVICE-07` | Khôi phục lịch sử trên thiết bị mới *(cơ chế khóa/PIN là Open Question)* | `Must` | M3 | `Product` | `Open Question` |
| `DEVICE-08` | Thiết bị chính xác nhận truyền dữ liệu sang thiết bị mới | `Must` | M3 | `Product` | `Open Question` |
| `DEVICE-09` | Quy trình thu hồi thiết bị cũ khi vượt giới hạn đồng thời | `Must` | M3 | `Derived` | `Open Question` |
| `DEVICE-10` | Khôi phục tự động không cần khóa/xác nhận/backup | `Won't` | M3 | `Product` | `Proposed` |

### 3.16. NOTI — Thông báo (`Must`)

| ID | Chức năng | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `NOTI-01` | Thông báo tin nhắn mới (in-app) | `Must` | M1 | `Derived` | `Proposed` |
| `NOTI-02` | Thông báo lời mời kết bạn | `Must` | M1 | `Derived` | `Proposed` |
| `NOTI-03` | Thông báo sự kiện nhóm | `Must` | M2 | `Derived` | `Proposed` |
| `NOTI-04` | Thông báo cuộc gọi đến | `Must` | M2 | `Assignment` | `Confirmed` |
| `NOTI-05` | Thông báo / kêu gọi thành viên tham gia phòng thoại nhóm | `Could` | M3 | `Product` | `Proposed` |
| `NOTI-06` | Tùy chỉnh bật/tắt thông báo cơ bản *(và Web Push VAPID)* | `Must` | M3 | `Reference` | `Proposed` |
| `NOTI-07` | Lịch thông báo và quy tắc nâng cao | `Won't` | M4 | `Product` | `Proposed` |

### 3.17. INFRA — Hạ tầng, lưu trữ, scaling & vận hành (`Must` — nhóm năng lực mới)

| ID | Năng lực kỹ thuật | MoSCoW | Mốc | Nguồn gốc | Trạng thái |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `INFRA-01` | Schema CSDL chính (User, Contact, Group, Message Logs — MongoDB) *(Rubric #7–#8)* | `Must` | M1 | `Assignment` | `Confirmed` |
| `INFRA-02` | Reverse Proxy & **Load Balancing** với Nginx (hỗ trợ HTTP & WebSocket) | `Must` | M2 | `Assignment` | `Confirmed` |
| `INFRA-03` | **Redis Caching** (User Profile, danh sách bạn bè) có TTL/invalidation | `Must` | M2 | `Assignment` | `Confirmed` |
| `INFRA-04` | **Docker & Docker Compose** đầy đủ FE, BE (replicas), MongoDB, Redis, Nginx (1 lệnh) | `Must` | M2 | `Assignment` | `Confirmed` |
| `INFRA-05` | **Message Queue** bất đồng bộ *(RabbitMQ / Kafka / BullMQ — Optional L4)* | `Must` | M2 | `Assignment` | `Proposed` |
| `INFRA-06` | Ghi log có kiểm soát (không log secret/nội dung riêng tư) & **Health Check** | `Must` | M2 | `Rubric` | `Proposed` |
| `INFRA-07` | CI/CD tự động kiểm tra chất lượng & backup CSDL định kỳ | `Must` | M2 | `Reference` | `Proposed` |
| `INFRA-08` | Lớp **Local-first DB** (`SQLite WASM/OPFS` / `Tauri SQLite`) + outbox | `Must` | M3 | `Reference` | `Proposed` |

---

## 4. Ma trận phụ thuộc giữa các module

| Module | Phụ thuộc chính |
| :--- | :--- |
| `AUTH` | `INFRA-01` (DB), `PRIVACY` |
| `USER` | `AUTH`, `MEDIA` (avatar), `INFRA-03` (cache) |
| `CONTACT` | `AUTH`, `USER`, `PRIVACY`, `NOTI` |
| `CONV` | `AUTH`, `CONTACT`, `GROUP`, `MSG` |
| `MSG` | `AUTH`, `CONV`, `RTC`, `INFRA-01` (hoặc `INFRA-08`), `PRIVACY` |
| `GROUP` | `AUTH`, `USER`, `CONTACT`, `CONV`, `NOTI` |
| `MEDIA` | `CONV`, `MSG`, `PRIVACY`, `INFRA` (lưu trữ / `Device Drop`) |
| `RTC` | `AUTH`, `MSG`, `INFRA-02` (Nginx WS), `INFRA-03` (Redis Adapter/Cache) |
| `SEARCH` | `USER`, `CONTACT`, `GROUP`, `MSG` (MongoDB index / SQLite FTS5) |
| `CALL` | `AUTH`, `RTC` (signaling), `NOTI`, `PRIVACY`; *(STUN/TURN/SFU ở M3)* |
| `PRIVACY` | `AUTH`, `CONTACT`, `GROUP`, `CONV`, `DEVICE` |
| `ADMIN` | `AUTH`, `PRIVACY`, `INFRA-06` (logging/health) |
| `AI` | `MSG`, `PRIVACY` *(xử lý cục bộ nếu có Secret Chat)* |
| `SETTINGS` | `AUTH`, `USER`, `NOTI`, `PRIVACY`, `DEVICE` |
| `DEVICE` | `AUTH`, `MSG`, `INFRA-08` (*Local DB*), `MEDIA` (*Drive Backup*) |
| `NOTI` | `AUTH`, `CONTACT`, `GROUP`, `CALL`, `RTC` |
| `INFRA` | Nền tảng hỗ trợ cho tất cả module |

---

## 5. Bảng ánh xạ ID giữa các phiên bản R1

| Phiên bản nguồn | Phạm vi ánh xạ | Kết quả trong `v1.2.0` |
| :--- | :--- | :--- |
| `1.0.0` (`aec8f36`) | **111 ID** (`AUTH-01..07`, `USER-01..05`, `CONTACT-01..07`, `CONV-01..06`, `MSG-01..11`, `GROUP-01..08`, `MEDIA-01..09`, `RTC-01..07`, `SEARCH-01..06`, `CALL-01..10`, `PRIV-01..07`, `ADMIN-01..05`, `SETTINGS-01..06`, `DEVICE-01..10`, `NOTI-01..07`) | **Giữ nguyên đủ 111 ID**, không tái sử dụng hoặc đổi nghĩa; cập nhật lại `MoSCoW`, `Mốc`, `Nguồn gốc`, `Trạng thái` cho từng dòng. |
| `1.1.0` (nháp rút gọn) | `INFRA-01` (Nginx LB) · `INFRA-02` (Redis Cache) · `INFRA-03` (Queue Optional) | Ánh xạ sang `INFRA-02` · `INFRA-03` · `INFRA-05` để dành `INFRA-01` cho Schema CSDL chính. |
| `1.1.0` (nháp rút gọn) | `EXT-01` (*Local-first*) · `EXT-02` (*Drive Backup*) · `EXT-03` (*Device Drop*) | Ánh xạ sang `INFRA-08` · `MEDIA-06` · `MEDIA-10`. |
| `1.1.0` (nháp rút gọn) | `ADV-01..05` · `EXP-01..04` | Ánh xạ về đúng module: `ADV-02` → `PRIV-07`, `ADV-03` → `CALL-09`, `ADV-04` → `GROUP-08`, `ADV-05` → `AUTH-07`/`NOTI-06`; `EXP-01..04` → `AI-01..04` *(Tauri Desktop là nền tảng client, quản lý ở R2/R4)*. |
| Mới bổ sung | `MSG-12`, `INFRA-04`, `INFRA-06`, `INFRA-07` | Thêm mới để truy vết trực tiếp Rubric #13 (Markdown), Docker Compose, Health/Log và CI/Backup. |

---

## 6. Quy tắc bổ sung & thay đổi chức năng

- Không tái sử dụng ID đã bỏ hoặc đã gắn nghĩa khác.
- Khi thay đổi `MoSCoW` hoặc chuyển mốc (`M1`↔`M2`↔`M3`↔`M4`), phải mở Issue `type::scope-change`, được hai thành viên đồng thuận và cập nhật đồng bộ bảng tổng hợp mục 2.1.
- Các yêu cầu ngoài phạm vi (`Won't` trong bảng trên) đồng bộ với danh sách Out of Scope tại [project-scope.md](./project-scope.md#22-out-of-scope-bản-nộp-môn-học-v10).

---

## 7. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `1.2.1` | `2026-12-29` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài — đã review & chốt)* | Chốt nâng các chức năng mục tiêu sang `Must`/`Could`; đồng bộ bảng tổng hợp mục 2, mục 2.1 (`107 Must / 0 Should / 7 Could / 11 Won't`), tiêu đề mục 3.10 và ghi chú đối chiếu mốc `M3`/`M4`. |
| `1.2.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài — đã review)* | Khôi phục đầy đủ 111 ID từ `1.0.0`, bổ sung 14 ID mới (tổng 125 ID), thêm phân loại 3 chiều (`MoSCoW · Mốc · Nguồn gốc · Trạng thái`), ma trận phụ thuộc và bảng ánh xạ ID đầy đủ. |
| `1.1.0` | `2026-12-28` | Trần Ngọc Tấn *(sửa từ bản gốc của Nguyễn Văn Tài)* | Bản rút gọn 42 ID theo tầng `Core/Extended/Advanced/Experimental`. |
| `1.0.0` | `2026-12-27` | Nguyễn Văn Tài | Danh mục 111 chức năng ban đầu (commit `aec8f36`). |
