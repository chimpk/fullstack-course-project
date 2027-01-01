# Yumo — Phân tích sản phẩm tham khảo (Competitor Analysis)

| Thuộc tính | Giá trị |
| :--- | :--- |
| Mã tài liệu | `R2-COMP-01` |
| Trạng thái | `In Review` *(chờ reviewer phê duyệt)* |
| Phiên bản | `0.2.0` |
| Ngày tạo | `2026-12-30` |
| Cập nhật gần nhất | `2027-01-01` |
| Owner | Trần Ngọc Tấn *(A — Product, Analysis & Frontend)* |
| Reviewer | Nguyễn Văn Tài *(B — System, Backend & Infrastructure)* |
| Nguồn tham chiếu | [research-methodology.md](../R0-foundation/research-methodology.md), [documentation-standard.md](../R0-foundation/documentation-standard.md), [quality-gates.md](../R0-foundation/quality-gates.md), [project-vision.md](../R1-project-foundation/project-vision.md), [project-scope.md](../R1-project-foundation/project-scope.md), [project-roadmap.md](../R1-project-foundation/project-roadmap.md), [feature-catalog.md](../R1-project-foundation/feature-catalog.md), [research-references.md](./research-references.md) |

> **Phạm vi phân công:** Tài liệu này thuộc **R2 Phần A** (Trần Ngọc Tấn phụ trách). Bốn tài liệu thuộc Phần B của Nguyễn Văn Tài (`open-source-analysis.md`, `technology-evaluation.md`, `feasibility-study.md`, `license-audit.md`) được giữ nguyên để đảm bảo phân tách trách nhiệm. Trạng thái `Approved` chỉ được cập nhật sau khi reviewer hoàn tất kiểm duyệt.

---

## 1. Câu hỏi nghiên cứu (Research Question)

Khảo sát ba sản phẩm chính (**Zalo, Messenger, Telegram**) và ba sản phẩm bổ sung theo câu hỏi chuyên biệt (**WhatsApp, Signal, Discord**) nhằm giải quyết các vấn đề trọng tâm cho các nhóm chức năng hướng người dùng (`AUTH`, `USER`, `CONTACT`, `CONV`, `MSG`, `GROUP`, `MEDIA`, `RTC`, `SEARCH`, `CALL`, `PRIVACY`, `SETTINGS`, `DEVICE`, `NOTI`):

1. Hành vi, quy tắc nghiệp vụ, giới hạn và các trường hợp ngoại lệ được sáu sản phẩm trên công bố chính thức khác nhau như thế nào?
2. Những khác biệt giữa **Web / Desktop / Mobile**, quyền riêng tư, thông báo và quản lý đa thiết bị nào ảnh hưởng trực tiếp tới thiết kế của Yumo?
3. Với nguồn lực hai sinh viên và ngân sách 0 đồng, Yumo nên áp dụng (`Adopt`), điều chỉnh (`Adapt`), tránh (`Avoid`) hay trì hoãn (`Defer`) những quyết định nào, và cần chuyển tiếp giả định kỹ thuật nào sang **R3/R4/R5/R6**?

---

## 2. Mục tiêu nghiên cứu (Objective)

- Tổng hợp và đối chiếu **47 nguồn bằng chứng (`E-*`)**, gồm 44 tài liệu chính thức của sáu sản phẩm và 3 lượt khảo sát giao diện Desktop (**Zalo `26.12.20.4000`**, **Discord `1.0.9275`**, **Telegram `7.6 x64`**).
- Truy xuất đầy đủ **125/125 Feature ID** theo [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`), phân tách rõ *mức xác minh* và *mức độ bao phủ chức năng (`Evidence Coverage`)*.
- Đề xuất **7 luồng người dùng cốt lõi (Core User Flows)** làm đầu vào cho giai đoạn đặc tả yêu cầu (R3), thiết kế kiến trúc (R4) và thiết kế giao diện (R5).
- Bảo đảm tuân thủ ranh giới nghiên cứu: không thay đổi phạm vi R1, không chốt kiến trúc/ADR và không làm thay nội dung Phần B.

---

## 3. Phạm vi nghiên cứu (Scope)

- **Bao gồm (Phần A):** Khảo sát sản phẩm, trải nghiệm người dùng, luồng nghiệp vụ, quy tắc nghiệp vụ cấp người dùng, trạng thái giao diện, ngoại lệ, ma trận so sánh ngang sáu sản phẩm và ma trận truy xuất 125 Feature ID.
- **Không bao gồm (Phần B):** Khảo sát mã nguồn mở, đánh giá công nghệ ứng viên, nghiên cứu khả thi kỹ thuật và kiểm toán giấy phép thư viện.
- **Đề xuất ngoài R1 (không tự đưa vào backlog):** Rich Link Preview (thẻ xem trước liên kết), phím tắt `↑` sửa tin nhắn cuối, nút khóa ứng dụng trên thanh tiêu đề, tab trò chuyện văn bản nhúng trong phòng thoại.

---

## 4. Phương pháp nghiên cứu và thống kê kiểm đếm

### 4.1. Quy ước mức độ xác minh và độ bao phủ bằng chứng

Mỗi Feature ID được đánh giá độc lập theo hai trục:

- **Mức xác minh:** `Fact` (công bố trong tài liệu chính thức) · `Observable UX` (quan sát trực tiếp trên giao diện thực tế) · `Inference` (suy luận sản phẩm/UX có căn cứ) · `Not Applicable` (hạng mục nội bộ/hạ tầng hoặc `Won't` không đối chiếu với ứng dụng đóng) · `Unknown` (chưa đủ dữ kiện xác minh).
- **Mức độ bao phủ (`Evidence Coverage`, chấm ở cấp toàn bộ Feature ID):**

| Mức Coverage | Tiêu chuẩn áp dụng |
| :--- | :--- |
| `Direct` | Nguồn chứng minh trực tiếp hành vi cốt lõi của Feature ID. |
| `Partial` | Nguồn chỉ chứng minh một phần chức năng hoặc áp dụng ở bối cảnh khác. |
| `Analogous` | Cơ chế tương tự nhưng khác mục tiêu hoặc kiến trúc kỹ thuật. |
| `None` | Không có bằng chứng bao phủ hành vi cốt lõi (kể cả khi ảnh tĩnh có một thành phần giao diện phụ). |

### 4.2. Tổng hợp số liệu phiên bản `0.2.0`

| Hạng mục | Kết quả | Ghi chú |
| :--- | :--- | :--- |
| Tổng số Feature ID (duy nhất) | `125` | Khớp [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`) |
| Phân bổ `MoSCoW` | `107 Must` · `0 Should` · `7 Could` · `11 Won't` | Gồm `106 Must` và `AUTH-07` (`Must`, riêng Google `Could`) |
| Phân bổ `Milestone` | `M1`: `43` · `M2`: `39` · `M3`: `32` · `M4`: `11` | Tổng = `125` |
| Phân bổ `Mức xác minh` | `Fact`: `66` · `Observable UX`: `10` · `Inference`: `17` · `Not Applicable`: `29` · `Unknown`: `3` · `Unverified`: `0` | Tổng = `125` |
| Phân bổ `Evidence Coverage` | `Direct`: `51` · `Partial`: `25` · `Analogous`: `4` · `None`: `45` | Tổng = `125` |
| Tổng số mã bằng chứng `E-*` | `47` | Khớp hai chiều với [research-references.md](./research-references.md) |

### 4.3. Thống kê `Evidence Coverage` theo từng mức MoSCoW

| Mức MoSCoW | Tổng ID | `Direct` | `Partial` | `Analogous` | `None` |
| :--- |---:|---:|---:|---:|---:|
| `Must` | 107 | 46 | 23 | 2 | 36 |
| `Could` | 7 | 2 | 0 | 1 | 4 |
| `Won't` | 11 | 3 | 2 | 1 | 5 |
| **Tổng** | **125** | **51** | **25** | **4** | **45** |

### 4.4. Phân loại 45 Feature ID có `Evidence Coverage = None`

| Nhóm phân loại | Số lượng | Danh sách ID |
| :--- |---:|---|
| Nội bộ / Hạ tầng / `Won't` (`Not Applicable`) | 29 | `AUTH-03`, `MSG-09`, `MEDIA-07`, `MEDIA-08`, `RTC-01`, `RTC-06`, `RTC-07`, `CALL-01`, `PRIV-01`, `PRIV-04`, `ADMIN-01`, `ADMIN-02`, `ADMIN-03`, `ADMIN-04`, `ADMIN-05`, `AI-02`, `AI-03`, `AI-04`, `DEVICE-01`, `DEVICE-05`, `NOTI-07`, `INFRA-01`, `INFRA-02`, `INFRA-03`, `INFRA-04`, `INFRA-05`, `INFRA-06`, `INFRA-07`, `INFRA-08` |
| UX / Sản phẩm chưa có bằng chứng bao phủ hành vi cốt lõi | 16 | AUTH-06 (`Inference`), CONTACT-07 (`Unknown`), CONV-01 (`Inference`), CONV-03 (`Inference`), MSG-01 (`Inference`), MSG-02 (`Inference`), MSG-04 (`Inference`), GROUP-02 (`Inference`), GROUP-04 (`Inference`), GROUP-05 (`Inference`), RTC-02 (`Inference`), RTC-03 (`Inference`), RTC-05 (`Inference`), AI-01 (`Unknown`), DEVICE-09 (`Unknown`), NOTI-05 (`Inference`) |

### 4.5. Ghi nhận điều chỉnh phân loại so với bản nháp đầu (`v0.1.0`)

Trong quá trình rà soát chất lượng trước khi trình duyệt, bốn Feature ID được chuyển khỏi nhóm `Not Applicable` do tìm được nguồn chính thức phù hợp:

| Feature ID | Lý do điều chỉnh | Nguồn bằng chứng |
| :--- | :--- | :--- |
| `MEDIA-05` | Signal công bố lưu dữ liệu mặc định trên thiết bị (`Fact` / `Partial`). | `E-SIG-03` |
| `MEDIA-10` | Signal có cơ chế chuyển dữ liệu trực tiếp giữa hai thiết bị (`Fact` / `Analogous`). | `E-SIG-03` |
| `NOTI-06` | Tách phần tùy chỉnh thông báo/mute (có bằng chứng) khỏi phần Web Push VAPID (nội bộ). | `E-WA-05`, `E-WA-06` |
| `SETTINGS-06` | Telegram có *Custom Cloud Themes*, hỗ trợ giải thích lý do giữ `Won't` (`Fact` / `Direct`). | `E-TG-06` |

Đồng thời, các nhận định dễ gây suy diễn quá mức ở bản nháp đã được thu hẹp theo đúng phạm vi nguồn gốc: tách riêng bằng chứng dung lượng kho với giới hạn từng tệp trên Zalo; phân biệt rõ các mốc thời hạn thiết bị của Signal và WhatsApp; không dùng ảnh tĩnh một màn hình để suy luận hành vi thời gian thực; và không đánh đồng quyền quản trị server của Discord với quyền quản trị toàn hệ thống của Yumo.

---

## 5. Phân biệt năm khái niệm kỹ thuật dễ nhầm lẫn

| Khái niệm | Bản chất | Ví dụ tham chiếu | Không đánh đồng với |
| :--- | :--- | :--- | :--- |
| **Backup (Sao lưu)** | Đóng gói và lưu lịch sử để khôi phục khi mất hoặc đổi thiết bị | Zalo Drive 120 ngày (`E-ZALO-01`), Signal *Secure Backups* (`E-SIG-02/03`), Labyrinth 1.1 (`E-MSG-01/03`) | Hàng đợi giao tin offline hoặc Local-first DB |
| **Message Delivery (Giao tin)** | Chuyển tin nhắn từ người gửi tới máy chủ hoặc người nhận | Telegram 1 tick (`E-TG-01`), Signal `Sent` (`E-SIG-06`) | Sao lưu lên kho mã hóa |
| **Offline Queue (Hàng đợi tạm có TTL)** | Giữ tạm tin nhắn chờ giao và loại bỏ khi vượt ngưỡng thời gian | Signal Desktop 30 ngày (`E-SIG-04`) | Cơ chế sao lưu Labyrinth 1.1 (`Analogous`) |
| **Device Sync (Đồng bộ thiết bị)** | Duy trì nhất quán lịch sử giữa nhiều thiết bị hợp lệ đang hoạt động | Telegram *Cloud Chats* (`E-TG-01`), Zalo *My Documents* (`E-ZALO-10`) | *Secret Chat* E2EE 1-1 |
| **Device Authorization (Ủy quyền thiết bị)** | Liên kết bằng mã QR, xác thực thiết bị chính, thu hồi hoặc hết hạn | Signal 5 thiết bị / 30 ngày máy chính / 45 ngày máy phụ (`E-SIG-01`); WhatsApp 4 thiết bị / 14 ngày máy chính / 30 ngày máy phụ (`E-WA-03/04`) | Cấu trúc `Device ID` nội bộ hoặc quy trình vượt giới hạn (`DEVICE-09`) |

---

## 6. Kết quả nghiên cứu (Findings)

### 6.1. Ma trận so sánh ngang sáu sản phẩm

| Nhóm R1 | Zalo | Messenger | Telegram | WhatsApp | Signal | Discord |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `AUTH` / `DEVICE` | 2FA & khóa `Ctrl+L` (`E-ZALO-UX01`); *My Documents* đa thiết bị (`E-ZALO-10`) | Labyrinth *key bundle* (`E-MSG-02`) | *Active Sessions*, `Terminate all other sessions`, 5 mốc tự hủy (`E-TG-UX01`); *Cloud Chats* / *Secret Chat* (`E-TG-01`) | 4 thiết bị liên kết; máy chính 14 ngày (`E-WA-04`); máy phụ 30 ngày (`E-WA-03`); Web có thể hỏi passkey | 5 thiết bị liên kết; máy chính 30 ngày; máy phụ 45 ngày; xác thực sinh trắc học/mã khóa máy (`E-SIG-01`) | Đăng ký/đăng nhập email + mật khẩu, QR, xác minh email 7 ngày / SMS 6 số (`E-DC-05..07`); *Thiết Bị Đã Đăng Nhập* (`E-DC-UX01`) |
| `CONTACT` / `USER` | SĐT/QR, danh bạ (`E-ZALO-05`), hạn chế tìm (`E-ZALO-06`), chặn 3 mức (`E-ZALO-07`), toggle trạng thái truy cập (`E-ZALO-UX01`) | `Inference` | Username (`t.me`) / SĐT (`E-TG-01`); `Bio` (`70`), *Last Seen* đối xứng (`E-TG-UX01`) | `Unknown` | `Unknown` | `Friends` 4 tab (`All/Online/Pending/Blocked`), thêm bạn theo *username* (`E-DC-08`); trạng thái `Vô hình` (`E-DC-UX01`) |
| `CONV` / `MSG` | Danh sách, badge, pin, mute, menu hội thoại, toggle *Đã xem* (`E-ZALO-UX01`) | `Inference` | 1/2 tick (`E-TG-01`), hẹn giờ/nhắc lịch (`E-TG-06`), *Saved Messages 2.0* (`E-TG-03`), `Archive` & *Chat Folders* (`E-TG-UX01`) | Sửa văn bản trong 15 phút (`E-WA-01/02`), tắt tiếng `8h / 1w / Always` (`E-WA-05`) | Hàng đợi Desktop hủy sau ≥30 ngày (`E-SIG-04`); chỉ báo đang nhập đối xứng (`E-SIG-05`); 4 trạng thái `Sending/Sent/Delivered/Read` (`E-SIG-06`) | Nhiều cú pháp Markdown (`E-DC-01`) + preview khi nhập (`E-DC-UX01`); 6 mốc mute (`E-DC-UX01`) |
| `GROUP` / `ADMIN` | Cộng đồng tối đa 1.000 (`E-ZALO-04`); modal tạo `0/100`, chú thích `Chỉ dành cho trưởng nhóm` (`E-ZALO-UX01`) | `Unknown` | *New Group* 2 bước, validate đỏ, bộ đếm `1/200000` (`E-TG-UX01`) | `Unknown` | `Unknown` | Phân cấp vai trò (`E-DC-02`) tách quyền kênh `X / / / Check` (`E-DC-03`); Group DM `1/10` (`E-DC-UX01`) |
| `MEDIA` / Backup | Drive ảnh 120d (`E-ZALO-01`), text (`E-ZALO-02`), *My Documents* `100 MB/1 GB` & kho `500 MB` (`E-ZALO-03`), zCloud `10/100/500 GB/1 TB` (`E-ZALO-11`), *Quản lý dữ liệu* (`E-ZALO-UX01`) | Labyrinth 1.1 (`E-MSG-01/03`) | `2 GB / 4 GB` (`E-TG-02/05`), *Unlimited Cloud* (`E-TG-04`), preview album (`E-TG-08`), cache `2 GB/1 GB/1 tháng`, auto-dl `8 MB`, autoplay `50 MB` (`E-TG-UX01`) | `Unknown` | Mặc định lưu trên thiết bị (`E-SIG-03`); *Secure Backups* khóa 64 ký tự, free text + 45d media, `\$1.99/tháng` tới `100 GB` (`E-SIG-02`) | `Unknown` |
| `CALL` | Gọi thoại/video và chia sẻ màn hình trên Zalo PC (`E-ZALO-09`); tùy chọn thiếu mic/loa & thông báo cuộc gọi theo PC (`E-ZALO-UX01`) | `Inference` | *Group Call* / *Video Chat* / *Live Stream* (`E-TG-01`); `Accept calls on this device` (`E-TG-UX01`) | Gọi video 1-1 Web & Android, mute, bật/tắt cam, `red phone`, không tự động bắt máy (`E-WA-07/08`) | `Unknown` | Chat văn bản nhúng mở độc lập trong kênh thoại, preview 3 tin (`E-DC-04`, `E-DC-UX01`) |
| `PRIVACY` / E2EE | Trung tâm *Quyền riêng tư* (`E-ZALO-08`), chặn 3 mức (`E-ZALO-07`), toggle *Đã xem* (`E-ZALO-UX01`) | Mã khôi phục 40 ký tự (`E-MSG-02`) | *Secret Chat* 1-1 (`E-TG-01`); *Last Seen* đối xứng (`E-TG-UX01`) | E2EE độc lập trên thiết bị liên kết (`E-WA-03`) | Khóa 64 ký tự (`E-SIG-02`), không hỗ trợ gộp backup | Kiểm soát quyền theo kênh (`E-DC-03`) |
| `SEARCH` | SĐT/QR, kiểm soát nguồn tìm (`E-ZALO-05/06`); lọc theo người gửi/ngày (`E-ZALO-UX01`) | `Unknown` | *Message Search Filters* (`E-TG-07`), *Saved Messages 2.0* (`E-TG-03`), 10 tab & `Search by date` (`E-TG-UX01`) | `Unknown` | `Unknown` | *Quick Switcher* `Ctrl+K` với prefix `@/#/!/*/$` & phạm vi tìm DM (`E-DC-UX01`) |
| `SETTINGS` / `NOTI` | 10 mục *Cài đặt*, Sáng/Tối/Hệ thống, *Thông báo* (`E-ZALO-08`, `E-ZALO-UX01`) | `Unknown` | 4 theme (`E-TG-06`, `E-TG-UX01`), 16 mốc mute + `Mute forever`, `Include muted chats in unread count` (`E-TG-UX01`) | Tắt tiếng `8h / 1w / Always` (`E-WA-05`), tùy chọn thông báo Web (`E-WA-06`) | *Linked Devices* (`E-SIG-01`) | Badge đỏ/xám (`E-DC-04`); 6 mốc mute, *Trợ Năng* & phím tắt (`E-DC-UX01`) |

### 6.2. Phân tích cạnh tranh và các giả định kỹ thuật chuyển tiếp

- **Định hướng kiến trúc ứng viên:** Mô hình *Hybrid (`MongoDB` + `Local-first`)* hiện chỉ là phương án ứng viên chờ lập ADR ở giai đoạn R4, chưa phải quyết định kiến trúc đã được phê duyệt.
- **Nên học (`Adopt`):** Cơ chế chặn 3 mức (Zalo), quy tắc `1/2` tick phân biệt rõ trạng thái gửi và đọc (Telegram), menu xem trước và sắp xếp media trước khi gửi (Telegram), tách quy tắc sửa văn bản 15 phút khỏi thu hồi tin nhắn (WhatsApp), luồng gọi video 1-1 và không tự động bắt máy (WhatsApp), liên kết thiết bị bằng QR kèm xác thực máy chính (Signal/WhatsApp).
- **Nên điều chỉnh (`Adapt`):** Giới hạn 3 thiết bị mỗi tài khoản thay vì 4–5 thiết bị liên kết; phân quyền 3 vai trò nhóm thay vì ma trận ghi đè quyền kênh nhiều bước của Discord; tập con cú pháp Markdown an toàn; giới hạn dung lượng tệp phù hợp hạ tầng 0 đồng.
- **Nên tránh (`Avoid`):** Nhầm lẫn giữa *My Documents* và hội thoại thông thường; nhầm giữa mã hóa bản sao lưu và E2EE *Secret Chat*; đánh đồng quản trị server của Discord với quyền quản trị hệ thống của Yumo; mở rộng cộng đồng quy mô lớn (`GROUP-08`) hoặc bảng điều khiển phân tích nâng cao (`ADMIN-05`).
- **Bài học từ khảo sát giao diện Desktop (`E-ZALO-UX01`, `E-DC-UX01`, `E-TG-UX01`):** Khi thu hẹp cửa sổ, Zalo (`561×681`) ẩn cả hai sidebar để ưu tiên khung chat kèm nút quay lại và nút cuộn xuống, trong khi Discord (`960×600`) giữ thanh máy chủ/kênh để chuyển ngữ cảnh nhanh. Nên tách độc lập 5 cờ hội thoại (`Pinned`, `Favorite`, `Muted`, `Unread`, `Hidden`), tách `Xóa chỉ ở phía tôi` khỏi `Thu hồi`, tách `Đang xem phòng thoại` khỏi `Đang tham gia thoại`, tách `Local storage` / `Sync (Đt→PC)` / `Backup (PC→Đt)`, và (từ Telegram `E-TG-UX01`) tách `Cache` / `Auto-download` / `Autoplay` / `Upload limit`, quy tắc *Last Seen* đối xứng, *Archive* (`Always keep archived`), và `Include muted chats in unread count`.
- **Giả định kỹ thuật cần kiểm chứng tại R4/R6:**

| Hạng mục | Rủi ro hoặc giả định chưa được chứng minh | Giai đoạn kiểm chứng |
| :--- | :--- | :--- |
| `Local-first` + `MongoDB` | Cần xác định nguồn sự thật chuẩn và quy tắc giải quyết xung đột khi đồng bộ. | R4 (ADR) / R6 |
| Google Drive Backup | Không mặc nhiên miễn phí vô hạn (phụ thuộc quota API, OAuth và dung lượng Drive người dùng). | R4 / R6 |
| WebRTC P2P | Có thể cần máy chủ `TURN` relay trong môi trường mạng có NAT hạn chế. | R4 / R6 |
| Gọi video nhóm | Chưa xác định giới hạn người tham gia và tài nguyên máy chủ `SFU`. | R4 / R6 (`M3`) |
| *Device Drop* | Cần phân biệt truyền trực tiếp P2P với truyền qua relay. | R6 (`M3`) |
| SQLite WASM / OPFS | Có nguy cơ giới hạn dung lượng hoặc bị trình duyệt xóa dữ liệu trang web. | R6 |
| Docker Compose một lệnh | Triển khai nhanh không đồng nghĩa với hệ thống sẵn sàng vận hành thương mại. | R4 / R7 |
| SMTP miễn phí | Cần xác minh hạn mức gửi thư hằng ngày và khả năng vào hộp thư đến. | R4 |
| HTTPS / WebRTC | Áp dụng theo ngữ cảnh bảo mật (*secure context*), ngoại lệ `localhost` khi phát triển. | R4 |
| Accessibility (WCAG AA) | Tỷ lệ tương phản `4.5:1` cho văn bản thường và `3:1` cho văn bản lớn. | R5 |

### 6.3. Ma trận truy xuất đầy đủ 125/125 Feature ID

| Feature ID | Tên chức năng | MoSCoW / Mốc | Sản phẩm tham khảo | Hành vi / ghi chú | Evidence ID | Mức xác minh | Evidence Coverage | Ưu/nhược & lưu ý | Đề xuất | Chuyển tiếp | Khoảng trống còn lại |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `AUTH-01` | Đăng ký tài khoản | `Must` / `M1` | Discord | Desktop/Browser: chọn `Register` → nhập email, username, mật khẩu, ngày sinh → CAPTCHA nếu có (`E-DC-05`); Mobile hỗ trợ SĐT hoặc email + ngày sinh; đăng ký qua invite link chuyển hướng về đăng nhập; báo lỗi *"Email is already registered"* (mỗi email gắn 1 tài khoản tại một thời điểm). | E-DC-05 | `Fact` | `Direct` | Chứng minh trực tiếp luồng đăng ký email/mật khẩu và kiểm tra trùng email. | **Adopt** | R3 (validation/BR), R4 (Auth), R5 | Không nêu chính sách độ mạnh mật khẩu cụ thể. |
| `AUTH-02` | Đăng nhập bằng thông tin tài khoản | `Must` / `M1` | Discord, WhatsApp, Signal | Discord hỗ trợ đăng nhập bằng **email hoặc SĐT đã xác minh + mật khẩu**, hoặc **QR code** từ app di động kèm cảnh báo không duyệt QR lạ (`E-DC-06`). WhatsApp Web có thể yêu cầu **passkey** khi liên kết (`E-WA-04`); Signal liên kết bằng QR (`E-SIG-01`). | E-DC-06, E-WA-04, E-SIG-01 | `Fact` | `Direct` | Chứng minh trực tiếp đăng nhập email/mật khẩu lẫn phương án QR/passkey; M1 ưu tiên email/mật khẩu. | **Adopt** | R3, R4 (JWT), R5 | Chưa nêu chi tiết thời hạn session/JWT (thuộc R4). |
| `AUTH-03` | Cấp và xác thực JWT cho API/socket được bảo vệ | `Must` / `M1` | Not Applicable | JWT/Socket auth là kiến trúc nội bộ, app đóng không công bố. | — | `Not Applicable` | `None` | Thuộc R4 (B) & PoC-2. | **Adopt** | R4 (B), R6 (PoC-2) | Không đối chiếu app đóng; chờ `technology-evaluation.md` (B). |
| `AUTH-04` | Đăng xuất và thu hồi phiên phù hợp | `Must` / `M1` | Signal, WhatsApp | Hủy liên kết thiết bị trên Signal (`E-SIG-01`) / ngắt thiết bị trên WhatsApp (`E-WA-03`) làm chấm dứt phiên trên thiết bị phụ đó. Telegram (`E-TG-UX01`) tách `Log out` khỏi `Terminate all other sessions` (giữ phiên hiện tại). | E-SIG-01, E-WA-03, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Minh bạch; `E-SIG-01`/`E-WA-03` chỉ bao quát unlink thiết bị phụ, chưa bao quát mọi kiểu logout. | **Adopt** | R3 (logout offline), R4 (revoke), R5 | Chốt xóa hay giữ Local DB khi logout. |
| `AUTH-05` | Quản lý phiên và thiết bị đăng nhập | `Must` / `M2` | Signal, WhatsApp, Discord, Telegram | Signal: tối đa **5 thiết bị liên kết**; cảnh báo máy chính 30d; tự hủy máy phụ 45d (`E-SIG-01`). WhatsApp: tối đa **4 thiết bị liên kết**; máy chính login mỗi **14d** (`E-WA-04`); máy phụ tự ngắt sau **30d** không hoạt động (`E-WA-03`). Discord (`E-DC-UX01`): *Thiết Bị Đã Đăng Nhập* liệt kê và thu hồi từng phiên / toàn bộ. Telegram (`E-TG-UX01`): *Active Sessions* có 5 mốc tự hủy phiên không hoạt động (`1w / 1m / 3m / 6m / 12m`), tách biệt với `Delete my account if away`. | E-SIG-01, E-WA-03, E-WA-04, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Bằng chứng đầy đủ trên cả tài liệu chính thức và giao diện Desktop. | **Adopt** | R3 (BR thiết bị), R4 (session), R5 | Không có — đã đối chiếu Signal, WhatsApp, Discord và Telegram. |
| `AUTH-06` | Đổi mật khẩu / khôi phục tài khoản *(email/SMTP)* | `Must` / `M2` | Zalo, Messenger | Cần phân biệt đổi/khôi phục mật khẩu đăng nhập với khóa sao lưu E2EE (Labyrinth `E-MSG-02` là backup key, không phải password reset). | — | `Inference` | `None` | Tránh người dùng nhầm reset mật khẩu = mất lịch sử. | **Adapt** | R3 (BR/error), R4 (SMTP 0đ), R5 | Chưa có nguồn reset mật khẩu email/SMTP miễn phí (kiểm chứng ở R4). |
| `AUTH-07` | Xác minh email (hoặc đăng nhập Google) *(Rubric #1)* | `Must` (Google `Could`) / `M2` | Discord, WhatsApp | Discord khuyến nghị xác minh email để giữ tài khoản (`Verify Email`, nút `Resend` trên banner xanh; chưa xác minh vẫn chat được nhưng một số server bắt buộc xác minh và username bị gắn 5 chữ số ngẫu nhiên sau **7 ngày**) cùng xác minh SĐT qua mã **SMS 6 chữ số** + mật khẩu tài khoản (`E-DC-07`). WhatsApp Web có thể yêu cầu **passkey** khi liên kết (`E-WA-04`). Riêng Google OAuth (`Could`) chưa có nguồn riêng. | E-DC-07, E-WA-04 | `Fact` | `Partial` | Bao phủ trực tiếp luồng xác minh email; đăng nhập Google (`Could`) cần kiểm chứng riêng. | **Adapt** | R3, R4 (SMTP / Google OAuth optional) | Chưa kiểm chứng cấu hình Google OAuth trên local/LAN. |
| `USER-01` | Xem hồ sơ người dùng | `Must` / `M1` | Zalo Desktop, Telegram Desktop | Zalo (`E-ZALO-UX01`): mở *Thông tin tài khoản* dạng modal (avatar, giới tính, ngày sinh, điện thoại, `Cập nhật`); menu liên hệ có `Xem thông tin`. Telegram (`E-TG-UX01`): `My Account` dạng panel nhiều cấp kèm QR code, `Name`, `Bio`, `Add username`. | E-ZALO-UX01, E-TG-UX01 | `Observable UX` | `Partial` | Tách rõ chế độ xem nhanh và màn thông tin chi tiết. | **Adopt** | R3, R5 (profile modal) | Chưa mở chi tiết hồ sơ người khác. |
| `USER-02` | Cập nhật tên hiển thị và thông tin giới thiệu cơ bản | `Must` / `M1` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): tách biểu tượng chỉnh sửa và nút `Cập nhật` trong modal *Thông tin tài khoản*. Telegram (`E-TG-UX01`): `Edit Info` gồm `Name`, `Bio` (bộ đếm **`70`**), `Add username`. | E-ZALO-UX01, E-TG-UX01 | `Observable UX` | `Direct` | Xác nhận bố cục control; chưa thực thi lưu thay đổi. | **Adopt** | R3 (validation), R4 (API), R5 | Chưa kiểm tra validate độ dài/XSS (cần R3/R6). |
| `USER-03` | Thêm / thay đổi ảnh đại diện | `Must` / `M2` | Telegram | Telegram Premium FAQ (`E-TG-05`) xác nhận có *Animated Profile Pictures* (nâng cao hơn avatar tĩnh cơ bản). | E-TG-05, E-ZALO-UX01, E-TG-UX01 | `Fact` | `Partial` | Chứng minh tính năng hồ sơ có avatar; avatar động không cần cho Yumo v1.0. | **Adopt** | R3 (size limit), R4 (storage), R5 | Chốt dung lượng tối đa avatar tĩnh ở R3. |
| `USER-04` | Hiển thị trạng thái hoạt động theo quyền riêng tư | `Must` / `M2` | Zalo, Discord, Telegram | Zalo có trung tâm *Quyền riêng tư* (`E-ZALO-08`) và toggle `Hiển thị trạng thái truy cập` (`E-ZALO-UX01`). Discord hiển thị tab `Online` (`E-DC-08`) và trạng thái `Vô hình` (`E-DC-UX01`). Telegram (`E-TG-UX01`) xác nhận trực tiếp **quy tắc đối xứng** trên *Last Seen & Online* kèm mức gần đúng (`Recently / Within a week / Within a month`) và ngoại lệ Premium. | E-ZALO-08, E-DC-08, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Đủ cơ sở đối chiếu quy tắc ẩn trạng thái; Telegram đã nêu rõ cơ chế đối xứng. | **Adapt** | R3 (BR visibility), R4 (presence), R5 | Chưa kiểm thử đối xứng thực tế bằng 2 tài khoản. |
| `USER-05` | Tùy biến hồ sơ nâng cao | `Won't` / `M4` | Not Applicable | Tùy biến hồ sơ nâng cao (`Animated Profile Pictures`, `Profile Badges` — `E-TG-05`) — đã chốt `Won't` trong R1. | E-TG-05 | `Fact` | `Partial` | Hỗ trợ lý do giữ `Won't` để tránh phình phạm vi v1.0. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `CONTACT-01` | Tìm kiếm người dùng theo email hoặc tên | `Must` / `M1` | Zalo, Telegram | Zalo thêm bạn bằng **SĐT hoặc mã QR** (`E-ZALO-05`) và quản lý nguồn tìm kiếm (`E-ZALO-06`). Telegram dùng **username (`t.me/...`) / SĐT** có cài đặt quyền riêng tư SĐT (`E-TG-01`). | E-ZALO-05, E-ZALO-06, E-TG-01 | `Fact` | `Direct` | Phân biệt rõ **định danh duy nhất (email/username/SĐT)** với **display name**. | **Adapt** | R3 (unique identifier & rate limit), R4, R5 | Chốt Yumo tìm theo email, username hay cả hai. |
| `CONTACT-02` | Gửi lời mời kết bạn | `Must` / `M1` | Zalo, Discord | Zalo mô tả điều kiện gửi/nhận lời mời và lý do không kết bạn được (`E-ZALO-06`). Discord cho gửi lời mời theo **username** (báo lỗi nếu sai, hợp lệ vào `Pending`) hoặc từ hồ sơ người dùng (`E-DC-08`). | E-ZALO-06, E-DC-08, E-DC-UX01 | `Fact` | `Direct` | Phân biệt kết bạn 2 chiều (Zalo/Discord) với nhắn thẳng theo username (Telegram). | **Adopt** | R3 (BR trùng/bị chặn/hạn chế), R4, R5 | Xử lý edge case 2 người gửi lời mời cho nhau cùng lúc. |
| `CONTACT-03` | Chấp nhận / từ chối lời mời kết bạn | `Must` / `M1` | Discord | Discord tách rõ thao tác theo nền tảng (`E-DC-08`): Desktop trong `Friends > Pending` (dấu kiểm chấp nhận / `x` từ chối); Mobile trong tab `Notifications` (`Accept` / `Ignore`); có mục phụ *View spam requests*. | E-DC-08 | `Fact` | `Direct` | Chứng minh trực tiếp luồng phản hồi lời mời kết bạn và khác biệt Desktop vs Mobile. | **Adopt** | R3 (state machine), R4, R5 | Đặc tả đầy đủ trạng thái Pending/Accepted/Rejected ở R3. |
| `CONTACT-04` | Xem danh sách bạn bè | `Must` / `M1` | Zalo, Discord | Zalo hướng dẫn quản lý danh bạ điện thoại/PC (`E-ZALO-05`). Discord tổ chức tab `Friends` thành 4 mục: `All`, `Online`, `Pending`, `Blocked` (`E-DC-08`). | E-ZALO-05, E-DC-08, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Cấu trúc 4 tab của Discord rõ ràng hơn mô hình đồng bộ danh bạ SIM cho ứng dụng web. | **Adopt** | R3, R4 (cache candidate), R5 | Cần thiết kế empty state khi chưa có bạn bè. |
| `CONTACT-05` | Xóa bạn | `Must` / `M2` | Zalo | Zalo có hướng dẫn **xóa bạn hoặc chặn liên hệ** trong quản lý danh bạ (`E-ZALO-05`). | E-ZALO-05 | `Fact` | `Partial` | Chưa nêu rõ giữ/xóa lịch sử hội thoại cũ sau khi hủy kết bạn. | **Adapt** | R3 (BR sau hủy kết bạn) | Chốt quyền nhắn tin & lịch sử sau khi xóa bạn. |
| `CONTACT-06` | Chặn / bỏ chặn người dùng | `Must` / `M2` | Zalo | Zalo hỗ trợ **3 mức chặn tin nhắn**: chặn tất cả người lạ, chặn 1 người lạ, chặn bạn bè (`E-ZALO-07`, `E-ZALO-05`). | E-ZALO-07, E-ZALO-05, E-DC-UX01 | `Fact` | `Direct` | Phù hợp với nhu cầu bảo vệ riêng tư cơ bản của người dùng. | **Adopt** | R3 (BR chặn trong nhóm chung), R4, R5 | Chốt ẩn/hiện tin người bị chặn trong nhóm chung. |
| `CONTACT-07` | Gợi ý bạn bè tự động / thông minh | `Could` / `M4` | Not Applicable | Gợi ý bạn bè tự động/thông minh (`Could`, M4). | — | `Unknown` | `None` | Đòi hỏi dữ liệu hành vi lớn, dễ nhạy cảm riêng tư. | **Defer** | M4 (`Could`) | Chưa khảo sát nguồn chính thức vì ưu tiên `Could`/M4. |
| `CONV-01` | Mở hội thoại riêng 1-1 | `Must` / `M1` | Zalo, Messenger, Telegram | Mở hội thoại riêng 1-1; tránh tạo trùng 2 phòng giữa cùng 1 cặp user. | — | `Inference` | `None` | Luồng cơ bản nhất; ràng buộc unique pair ở Backend. | **Adopt** | R3 (unique pair), R4, R5 | Cần đặc tả trường hợp mở chat từ kết quả tìm kiếm vs danh bạ. |
| `CONV-02` | Hiển thị danh sách hội thoại | `Must` / `M1` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): mỗi dòng gồm avatar/avatar nhóm ghép, tên, preview tin cuối, prefix người gửi, thời gian, biểu tượng ghim/tắt thông báo, badge số/chấm chưa đọc; chia tab `Ưu tiên` / `Khác` và `Phân loại`. | E-ZALO-UX01, E-TG-UX01 | `Observable UX` | `Direct` | Đủ thành phần cho cột trái Yumo; lưu ý mật độ thông tin khi thu hẹp. | **Adopt** | R3 (sort/unread), R4, R5 | Chưa kiểm tra hiệu năng danh sách rất dài. |
| `CONV-03` | Mở lại hội thoại và tải lịch sử đã lưu | `Must` / `M1` | Zalo, Messenger, Telegram | Mở lại hội thoại và tải lịch sử đã lưu theo phân trang; chưa có nguồn/screenshot riêng trong bộ `E-*`. | — | `Inference` | `None` | Divider ngày giúp dễ đọc; pagination kiểm nghiệm riêng. | **Adopt** | R3 (cursor pagination), R4, R5 | Chưa có quan sát thao tác cuộn tải tin cũ. |
| `CONV-04` | Mở hội thoại nhóm mà người dùng là thành viên | `Must` / `M1` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): khung chat nhóm có header (tên, số thành viên, gọi video, tìm kiếm, bật/tắt thông tin), thanh tin ghim và sidebar phải độc lập; thu hẹp `561×681` giữ lại khung chat kèm nút quay lại. | E-ZALO-UX01 | `Observable UX` | `Direct` | Tham khảo tốt cho bố cục responsive ưu tiên khung chat. | **Adopt** | R3 (RBAC), R4, R5 | Chưa xác minh breakpoint trung gian. |
| `CONV-05` | Xem thông tin và danh sách thành viên nhóm | `Must` / `M1` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): sidebar `Thông tin nhóm` có mục `Thành viên nhóm` → mở panel `Thành viên` (nút `Thêm thành viên`, tổng số, nhãn `Trưởng nhóm`, điều hướng mũi tên quay lại). | E-ZALO-UX01 | `Observable UX` | `Direct` | Luồng điều hướng trong cùng panel rất gọn. | **Adopt** | R5 (right sidebar responsive), R3 | Chưa kiểm tra hiển thị với nhóm quy mô lớn. |
| `CONV-06` | Ghim / lưu trữ / tắt tiếng hội thoại | `Must` / `M3` | WhatsApp, Zalo Desktop, Discord Desktop, Telegram Desktop | WhatsApp hỗ trợ **mute** `8 hours / 1 week / Always` (`E-WA-05`). Zalo (`E-ZALO-UX01`) tách `Bỏ ghim`, `Chuyển sang mục Khác`, `Phân loại`, `Tắt thông báo`, `Ẩn trò chuyện`. Discord (`E-DC-UX01`) có **6 mốc mute** (`15m / 1h / 3h / 8h / 24h / Cho đến khi bật lại`). Telegram (`E-TG-UX01`) có `Pin`, `Archive` (*Always keep archived*), *Chat Folders* (`Include/Exclude 0/100`), `Include muted chats in unread count` và **16 mốc mute + `Mute forever`**. | E-WA-05, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Đã xác minh nhãn và tùy chọn UI cho cả Pin, Archive và Mute trên nhiều ứng dụng. | **Adapt** | R3 (limit ghim/archive/mute), R4, R5 | Chưa thực thi kiểm chứng hành vi nhận tin mới khi đang *Archive* hoặc *Mute*. |
| `MSG-01` | Gửi/nhận tin nhắn văn bản 1-1 theo thời gian thực | `Must` / `M1` | Zalo, Messenger, Telegram | Gửi/nhận tin 1-1 thời gian thực; ảnh tĩnh không chứng minh realtime. | — | `Inference` | `None` | Đề xuất Yumo: optimistic UI + retry khi rớt mạng. | **Adopt** | R3, R4 (socket/DB), R5, R6 (PoC-1) | Chưa thực nghiệm quay video gửi/nhận realtime. |
| `MSG-02` | Gửi/nhận tin nhắn văn bản trong nhóm | `Must` / `M1` | Zalo, Messenger, Telegram | Gửi/nhận tin văn bản trong nhóm. | — | `Inference` | `None` | Gom nhóm tin liên tiếp cùng người gửi. | **Adopt** | R3, R4 (room broadcast), R5, R6 (PoC-1) | Chưa có nguồn/screenshot nhóm thực tế. |
| `MSG-03` | Lưu lịch sử tin nhắn bền vững *(chốt MongoDB vs Hybrid ở R4)* | `Must` / `M1` | Zalo, Messenger, Telegram | Zalo tách backup ảnh Drive (quét **120 ngày gần nhất**, `E-ZALO-01`), backup text (`E-ZALO-02`), *zCloud* (`E-ZALO-03`, `E-ZALO-11`); Messenger **Labyrinth 1.1** (`E-MSG-01/02/03`); Telegram *Cloud chat* (`E-TG-01`). *Lưu ý: bằng chứng sản phẩm **không** chứng minh kiến trúc backend của Yumo.* | E-ZALO-01, E-ZALO-02, E-ZALO-03, E-ZALO-11, E-MSG-01, E-MSG-02, E-MSG-03, E-TG-01 | `Fact` | `Partial` | Xác minh mô hình sản phẩm; kiến trúc Yumo (MongoDB vs Hybrid) **chờ ADR ở R4**. | **Adapt** | R4 (B: ADR MongoDB vs Hybrid) | Chờ ADR ở R4. |
| `MSG-04` | Tải lại lịch sử khi mở lại hội thoại | `Must` / `M1` | Zalo, Messenger, Telegram | Tải lại lịch sử khi mở lại hội thoại. | — | `Inference` | `None` | Tránh màn hình trắng bằng skeleton loading. | **Adopt** | R3 (loading/offline), R4, R5 | Cần quan sát thực tế tốc độ tải & giữ vị trí cuộn. |
| `MSG-05` | Hiển thị trạng thái **Đã gửi** (*Sent*) | `Must` / `M1` | Signal, Telegram | Signal định nghĩa 4 trạng thái tách biệt (`E-SIG-06`): `Sending` (đang gửi), `Sent` (tới máy chủ Signal), `Delivered` (tới thiết bị người nhận), `Read` (cả hai bật *read receipts*). Telegram dùng **1 tick** = lên cloud/notify (`E-TG-01`). | E-SIG-06, E-TG-01 | `Fact` | `Direct` | Phân tách rõ trạng thái `Sending`, `Server ACK` (`Sent`), `Delivered` và `Read`. | **Adopt** | R3 (định nghĩa Sent), R4 (ACK), R5 (pill UI) | Không có — đã đối chiếu cả Signal và Telegram. |
| `MSG-06` | Hiển thị trạng thái **Đã xem** (*Seen*) *(mở rộng thêm Đã nhận/Delivered)* | `Must` / `M1` | Signal, Telegram | Signal (`E-SIG-06`) tách `Delivered` khỏi `Read` (chỉ hiện khi **cả hai bên** bật *read receipts*); tin chưa giao trước cảnh báo *safety number change* **sẽ không giao**. Telegram (`E-TG-01`) chỉ dùng **2 tick** (*đã đọc*, xem giờ đọc ở 1-1/nhóm nhỏ), không có 2 tick xám *Delivered*. Bổ sung UX Zalo (`E-ZALO-UX01`): có toggle quyền riêng tư `Hiện trạng thái "Đã xem"`. | E-SIG-06, E-TG-01, E-ZALO-UX01 | `Fact` | `Direct` | Đủ dữ kiện đối chiếu mô hình 2 mức (Telegram) với mô hình 4 mức (Signal). | **Adapt** | R3 (chốt 2 mức hay 3–4 mức), R4, R5 | Cân nhắc có bổ sung tùy chọn tắt *read receipts* đối xứng hay không. |
| `MSG-07` | Đồng bộ tin nhắn giữa nhiều thiết bị của cùng tài khoản | `Must` / `M3` | Telegram, Zalo | Telegram đồng bộ *cloud chats* đa thiết bị (*Secret Chat* không sync — `E-TG-01`). Zalo *My Documents* truy cập lại trên nhiều thiết bị khi đăng nhập (`E-ZALO-10`). | E-TG-01, E-ZALO-10 | `Fact` | `Direct` | Liền mạch đa thiết bị cho hội thoại thường. | **Adapt** | R4 (sync protocol), R6 (PoC-1) | Xử lý xung đột khi gửi từ 2 thiết bị cùng lúc. |
| `MSG-08` | Giữ tạm tin nhắn cho thiết bị offline và giao lại khi kết nối lại | `Must` / `M3` | Signal, Messenger (Labyrinth 1.1) | **Signal Desktop (`E-SIG-04`)**: nếu không hoạt động **≥30 ngày**, tin chờ giao bị **dropped**, không nhận lại được và xem như thiết bị mới. *(Labyrinth 1.1 `E-MSG-01` chỉ là `Analogous` cho backup, **không** phải message delivery.)* | E-SIG-04, E-MSG-01 | `Fact` | `Partial` | Không nên cam kết giữ tin offline vô hạn; phải có TTL rõ ràng. | **Adapt** | R4 (outbox/TTL queue), R6 (PoC-1) | Chốt TTL lưu tạm tin offline ở R4. |
| `MSG-09` | ID tin nhắn duy nhất, retry và chống trùng (*idempotency*) | `Must` / `M1` | Not Applicable | ID tin nhắn duy nhất, retry và *idempotency* là thiết kế backend/sync nội bộ. | — | `Not Applicable` | `None` | Chống nhân đôi tin khi mất ACK. | **Adopt** | R4 (B: clientMessageId), R6 (PoC-1) | Không đối chiếu app đóng; kiểm thử ở PoC-1. |
| `MSG-10` | Chỉnh sửa, thu hồi, trả lời, thả cảm xúc | `Must` / `M3` | WhatsApp | WhatsApp cho **sửa tin văn bản trong 15 phút** (nhãn *edited*, **không sửa media** — `E-WA-01/02`, verified đối chiếu ngày `2026-12-31`). **Tách riêng** khỏi thu hồi/xóa. | E-WA-01, E-WA-02 | `Fact` | `Partial` | Chỉ chứng minh phần **sửa text**; thu hồi/reply/reaction cần nguồn riêng. | **Adapt** | R3 (tách BR sửa vs thu hồi vs xóa vs reaction), R4, R5 | Chưa có bài gốc riêng cho *Delete for Everyone* / reactions. |
| `MSG-11` | Tin nhắn hẹn giờ / hiệu ứng nâng cao | `Could` / `M4` | Telegram, Discord Desktop | Telegram blog (`E-TG-06`) xác nhận **Scheduled Messages & Reminders** (*Saved Messages*). Discord (`E-DC-UX01`) hiển thị mục `Lên lịch tin nhắn` tách riêng khỏi nhắc nhở trong menu đính kèm/ngữ cảnh. | E-TG-06, E-DC-UX01 | `Fact` | `Direct` | Hữu ích nhưng cần job scheduler bền vững; đã là `Could`/M4. | **Defer** | M4 (`Could`) | Không làm trong v1.0. |
| `MSG-12` | Hiển thị định dạng chuẩn **Markdown** (code block, in đậm, danh sách) *(mới)* | `Must` / `M2` | Discord | Discord hỗ trợ **nhiều cú pháp Markdown** (`E-DC-01`, đối chiếu ngày `2026-12-31`). Bổ sung UX Discord (`E-DC-UX01`): có tùy chọn xem trước **cú pháp Markdown** khi nhập trong *Hiển thị → Khung Trò Chuyện*. | E-DC-01, E-DC-UX01 | `Fact` | `Direct` | Đáp ứng Rubric #13; phải sanitize chống XSS. | **Adapt** | R3 (tập con cú pháp), R4 (XSS sanitize), R5 (toolbar định dạng) | Chốt tập con an toàn (bold/italic/code/list/quote/link) ở R3. |
| `GROUP-01` | Tạo nhóm trò chuyện | `Must` / `M1` | Zalo Desktop, Discord Desktop, Telegram Desktop | Zalo (`E-ZALO-UX01`): modal `Tạo nhóm` có ô tên, tìm tên/SĐT, bộ lọc, bộ đếm `0/100`, đóng bằng `Esc`. Discord (`E-DC-UX01`): modal Group DM (`Ctrl+Shift+T`), bộ đếm **`1/10`**. Telegram (`E-TG-UX01`): 2 bước (`Group name` validate đỏ khi trống, giữ tên khi `Esc` → `Add Members` **`1/200000`**). | E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Observable UX` | `Direct` | Nên có bộ đếm thành viên và validation tên trống ngay trong modal tạo nhóm. | **Adopt** | R3 (validation), R4, R5 | Chưa bấm tạo để xác nhận số tối thiểu kích hoạt nút. |
| `GROUP-02` | Thêm thành viên vào nhóm | `Must` / `M1` | Zalo, Messenger, Telegram | Thêm thành viên theo quyền; ghi sự kiện hệ thống. | — | `Inference` | `None` | Kiểm tra quyền & trạng thái bị chặn. | **Adopt** | R3 (BR thêm người), R4, R5 | Chưa có nguồn riêng về link/QR mời nhóm. |
| `GROUP-03` | Xóa thành viên theo quyền | `Must` / `M1` | Discord | Discord quy định verbatim: *"cannot ban, kick, or change nicknames of users with equal or higher roles, even if they have those permissions"* (`E-DC-02`, đối chiếu ngày `2026-12-31`). | E-DC-02 | `Fact` | `Direct` | Chứng minh trực tiếp nguyên tắc bảo vệ khi xóa/kick theo thứ bậc vai trò. | **Adopt** | R3 (Permission Matrix), R4 (RBAC), R5 | Không có — đã xác minh verbatim. |
| `GROUP-04` | Rời nhóm | `Must` / `M1` | Zalo, Messenger, Telegram | Rời nhóm; nếu trưởng nhóm rời cần chuyển quyền tránh nhóm mất chủ. | — | `Inference` | `None` | Edge case quan trọng cần đặc tả ở R3. | **Adopt** | R3 (BR trưởng nhóm rời), R4, R5 | Chốt cơ chế chuyển quyền trưởng nhóm. |
| `GROUP-05` | Giải tán nhóm (**chỉ trưởng nhóm**) | `Must` / `M1` | Zalo | Giải tán nhóm (**chỉ trưởng nhóm**); nên có xác nhận 2 bước. | — | `Inference` | `None` | Thao tác phá hủy không hoàn tác nếu xóa cứng. | **Adopt** | R3 (BR/confirm), R4 (soft vs hard delete), R5 | Chốt xóa mềm hay xóa cứng lịch sử nhóm. |
| `GROUP-06` | Quản lý vai trò trưởng nhóm / quản trị viên cơ bản | `Must` / `M2` | Discord | Discord phân tách rõ **thứ tự vị trí vai trò** (`E-DC-02`) với **thuật toán quyền kênh 3 mức** `X` / `/` / `Check` (`E-DC-03`, đối chiếu ngày `2026-12-31`). Bổ sung UX Zalo (`E-ZALO-UX01`): panel *Quản lý nhóm* có chú thích `Chỉ dành cho trưởng nhóm` ở các mục giới hạn quyền. | E-DC-02, E-DC-03, E-ZALO-UX01 | `Fact` | `Direct` | Học nguyên tắc phân cấp; **không** sao chép ma trận override kênh phức tạp cho nhóm nhỏ. | **Adapt** | R3 (3 vai trò: Trưởng nhóm/QTV/Thành viên), R4, R5 | Không có — đã xác minh verbatim. |
| `GROUP-07` | Giới hạn số thành viên mỗi nhóm *(giá trị đề xuất: 20)* | `Must` / `M3` | Zalo | Zalo **Cộng đồng hỗ trợ tối đa 1.000 thành viên** (`E-ZALO-04`). Bổ sung UX: bộ đếm tạo nhóm hiển thị `0/100` trên Zalo (`E-ZALO-UX01`) và **`1/10`** trên Discord Group DM (`E-DC-UX01`, gợi ý tính cả người tạo). Telegram (`E-TG-UX01`): bộ đếm `1/200000` ở bước `Add Members`. | E-ZALO-04, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Chỉ xác nhận quy mô Cộng đồng Zalo; đề xuất 20 người của Yumo cần test tải R6. | **Adapt** | R3 (BR), R6 (load test) | Kiểm chứng hiệu năng 20 người ở R6. |
| `GROUP-08` | Cộng đồng / phòng công khai quy mô lớn (*Community*) | `Won't` / `M3` | Zalo | Zalo Cộng đồng tối đa 1.000 thành viên (`E-ZALO-04`). | E-ZALO-04 | `Fact` | `Partial` | Ngoài quy mô 2 sinh viên; đã chốt `Won't`. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `MEDIA-01` | Chọn và gửi hình ảnh trong khung chat | `Must` / `M1` | Telegram | Telegram New Attachment Menu (`E-TG-08`, đối chiếu trực tiếp) hỗ trợ **chọn nhiều ảnh/video, sắp xếp lại hoặc bỏ chọn trước khi gửi**. | E-TG-08 | `Fact` | `Direct` | Luồng chọn và sắp xếp ảnh rõ ràng trước khi gửi. | **Adopt** | R3 (mime/size), R4 (upload), R5 (progress/badge) | Chốt giới hạn số ảnh/lần gửi ở R3. |
| `MEDIA-02` | Xem trước (*preview*) hình ảnh trước khi gửi | `Must` / `M1` | Telegram | Telegram (`E-TG-08`, đối chiếu trực tiếp): *"tap '… selected' at the top of the panel to **preview** how the album will look in the chat when it’s sent – and rearrange or remove selected media."* | E-TG-08 | `Fact` | `Direct` | Bắt buộc theo đề bài & Rubric #14; giảm gửi nhầm. | **Adopt** | R5 (preview modal/zoom/Esc), R3 | Chưa có bài gốc riêng cho lightbox phóng to sau khi gửi. |
| `MEDIA-03` | Gửi tệp đính kèm trong hội thoại | `Must` / `M1` | Zalo, Telegram | Zalo *My Documents*: **`100 MB/file`** (không zCloud) / **`1 GB/file`** (có zCloud) (`E-ZALO-03`, `E-ZALO-10`) — **phân biệt với dung lượng kho và giới hạn tuyệt đối chat thường**. Telegram: **`2 GB/file`** free / **`4 GB/file`** Premium (`E-TG-02`, `E-TG-05`). | E-ZALO-03, E-ZALO-10, E-TG-02, E-TG-05 | `Fact` | `Partial` | Xác minh verbatim cả Zalo *My Documents* và Telegram. | **Adapt** | R3 (giới hạn upload 0đ), R4 (disk/MinIO), R5 | Giới hạn tệp chat thường Messenger chưa có bài gốc. |
| `MEDIA-04` | Gửi video trong hội thoại | `Must` / `M3` | Telegram | Gửi video theo giới hạn dung lượng tương ứng (`E-TG-02`, `E-TG-05`). | E-TG-02, E-TG-05 | `Inference` | `Partial` | Tốn băng thông/ổ đĩa nếu không nén/giới hạn. | **Adapt** | R3 (limit), R4 (storage/transcode), R5 | Chốt giới hạn MB và định dạng MP4/WebM. |
| `MEDIA-05` | Lưu media cục bộ trên thiết bị người dùng | `Must` / `M3` | Signal | Mặc định Signal lưu tin nhắn/ảnh/file **trên thiết bị**, không lưu trên server (`E-SIG-03`, trừ khi người dùng bật *Secure Backups* tùy chọn — `E-SIG-02`). Bổ sung UX Zalo (`E-ZALO-UX01`): mục *Quản lý dữ liệu* hiển thị vị trí lưu, dung lượng media/cache và tách rõ với *Đồng bộ* (Đt→PC) và *Sao lưu* (PC→Đt). Telegram (`E-TG-UX01`): *Manage Local Storage* (`2 GB` tổng, `1 GB` media, `1 tháng`), tải tự động `8 MB`, tự phát `50 MB` — tách khỏi giới hạn upload. | E-SIG-03, E-ZALO-UX01, E-TG-UX01 | `Fact` | `Direct` | Khác nền tảng Web (OPFS có thể bị trình duyệt xóa); cần PoC ở R6. | **Adapt** | R4 (B: Local DB/OPFS), R6 (PoC) | Chốt quota & khôi phục dữ liệu trên trình duyệt. |
| `MEDIA-06` | Sao lưu tùy chọn lên Google Drive cá nhân (*Drive Backup*) | `Must` / `M3` | Zalo, Signal | **Zalo** sao lưu **ảnh lên Google Drive** (phạm vi quét **120 ngày gần nhất**, `E-ZALO-01` — `Direct`). **Signal** *Secure Backups* (`E-SIG-02`, `Analogous` — lưu trên hạ tầng Signal, free text + 45d media, trả phí `$1.99/tháng` tới `100 GB`, loại trừ *view-once* & tin tự hủy 24h). | E-ZALO-01, E-SIG-02 | `Fact` | `Direct` | Drive Backup **không** miễn phí vô hạn (quota OAuth & dung lượng Drive user). | **Adapt** | R3 (phạm vi backup), R4 (OAuth/quota/mã hóa), R5 | Phân biệt rõ với backup text (`E-ZALO-02`) & *zCloud* (`E-ZALO-11`). |
| `MEDIA-07` | Cơ chế truyền media cho người nhận *(tách biệt với Drive Backup)* | `Must` / `M1` | Not Applicable | Cơ chế truyền media tạm cho người nhận (tách khỏi Drive Backup) là thiết kế backend. | — | `Not Applicable` | `None` | Thuộc R4 (B). | **Adapt** | R4 (B: storage ADR) | Không đối chiếu app đóng; chốt ở R4. |
| `MEDIA-08` | Nén / chuyển mã media bất đồng bộ qua hàng đợi | `Must` / `M2` | Not Applicable | Nén/chuyển mã media bất đồng bộ qua queue là tác vụ nền backend. | — | `Not Applicable` | `None` | Thuộc R4 (B). | **Adapt** | R4 (B: queue worker) | Không đối chiếu app đóng; chốt ở R4. |
| `MEDIA-09` | Kho media tập trung lâu dài phía Yumo *(đối chiếu với Local-first)* | `Won't` / `M3` | Telegram, Zalo | Telegram **Unlimited Cloud Storage** (`E-TG-04` — tách khỏi giới hạn upload `2 GB/4 GB`, *không đồng nghĩa lưu vĩnh viễn mọi trường hợp*). Zalo **zCloud** có các gói **`10 GB, 100 GB, 500 GB, 1 TB`** và **phải duy trì đăng ký** để tiếp tục truy cập/lưu trữ (`E-ZALO-11`), khác *My Documents* **`500 MB`** (`E-ZALO-03`). | E-TG-04, E-ZALO-03, E-ZALO-11 | `Fact` | `Direct` | Kho cloud tập trung lâu dài tốn chi phí; đã chốt `Won't`. | **Avoid** | — (`Won't`) | Không có — đã xác minh verbatim các gói zCloud. |
| `MEDIA-10` | **Device Drop** — ghép thiết bị & truyền tệp trực tiếp P2P *(mới)* | `Could` / `M3` | Signal | Signal hỗ trợ chuyển trực tiếp thiết bị→thiết bị (Android↔Android Wi-Fi + mã 7 số; iOS *move, not copy*, `E-SIG-03`). Khác *Device Drop* gửi file lẻ P2P. | E-SIG-03 | `Fact` | `Analogous` | Gợi ý luồng ghép nối & mã xác nhận; Web cần server signaling. | **Defer** | R6 (PoC P2P/relay), M3 (`Could`) | Chưa kiểm chứng LAN/NAT traversal trên trình duyệt. |
| `RTC-01` | Kết nối WebSocket / Socket.IO hai chiều | `Must` / `M1` | Not Applicable | WebSocket/Socket.IO hai chiều là hạ tầng nội bộ. | — | `Not Applicable` | `None` | Thuộc R4 (B) & PoC-1. | **Adopt** | R4 (B), R6 (PoC-1) | Không đối chiếu app đóng. |
| `RTC-02` | Gửi/nhận sự kiện tin nhắn tức thời, không reload trang | `Must` / `M1` | Zalo, Messenger, Telegram | Nhận tin tức thời không reload trang; ảnh tĩnh không chứng minh realtime. | — | `Inference` | `None` | Đáp ứng tiêu chí UX #12. | **Adopt** | R4 (B), R5, R6 (PoC-1) | Kiểm chứng thực tế ở PoC-1. |
| `RTC-03` | Trạng thái hiện diện **Online / Offline** (*Presence*) | `Must` / `M1` | Zalo, Messenger, Telegram | Trạng thái Online/Offline (*Presence*) kèm timeout/heartbeat. | — | `Inference` | `None` | Tránh trạng thái ảo khi mất mạng đột ngột. | **Adopt** | R3 (timeout), R4 (Redis presence), R5 | Chốt timeout heartbeat ở R3/R4. |
| `RTC-04` | Chỉ báo *"User is typing..."* | `Must` / `M1` | Signal | Signal cung cấp chỉ báo dấu chấm động tùy chọn (`Signal Settings > Privacy > Typing Indicators`, `E-SIG-05`); quy tắc **đối xứng**: tắt thì ẩn cả chiều gửi lẫn chiều nhận, **cả hai bên** phải bật; gửi qua Signal Protocol kèm *sealed sender* khi có thể. | E-SIG-05 | `Fact` | `Direct` | Chứng minh trực tiếp cơ chế chỉ báo đang nhập và quy tắc quyền riêng tư đối xứng. | **Adopt** | R3 (debounce/privacy toggle), R4, R5 | Không nêu giá trị debounce/timeout nội bộ (chốt ở R3/R4). |
| `RTC-05` | Tự động kết nối lại (*reconnect*) khi mất mạng | `Must` / `M1` | WhatsApp, Signal, Telegram | Tự động reconnect khi đổi/mất mạng kèm banner trạng thái. | — | `Inference` | `None` | Đề xuất UX Yumo. | **Adopt** | R3 (offline banner), R4 (backoff), R5 | Kiểm thử reconnect khi ngắt mạng ở PoC-1. |
| `RTC-06` | Đồng bộ sự kiện xuyên nhiều Backend instance qua **Redis Adapter/Pub/Sub** | `Must` / `M2` | Not Applicable | Redis Adapter/Pub/Sub đồng bộ xuyên nhiều Backend instance. | — | `Not Applicable` | `None` | Level 4; thuộc phần B. | **Adopt** | R4 (B), R6 (PoC-1) | Chờ log ≥2 container ở R6. |
| `RTC-07` | Tối ưu cache profile/danh sách bạn bè phục vụ luồng realtime | `Must` / `M2` | Not Applicable | Redis Caching cho profile/danh sách bạn bè. | — | `Not Applicable` | `None` | Level 4; thuộc phần B. | **Adopt** | R4 (B) | Không đối chiếu app đóng. |
| `SEARCH-01` | Tìm người dùng theo tên/email *(liên kết `CONTACT-01`)* | `Must` / `M1` | Telegram, Zalo | Telegram phân biệt tìm theo **username (`t.me/...`) / SĐT** với display name (`E-TG-01`). Zalo tìm bạn bằng SĐT/QR (`E-ZALO-05`) và cho tắt nguồn tìm kiếm (`E-ZALO-06`). | E-TG-01, E-ZALO-05, E-ZALO-06 | `Fact` | `Direct` | Thống nhất với `CONTACT-01`. | **Adapt** | R3, R4, R5 | Chốt có chống dò email/SĐT bằng rate limit ở R4. |
| `SEARCH-02` | Tìm trong danh sách bạn bè | `Must` / `M2` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): tab `Danh sách bạn bè` có ô `Tìm bạn`, sắp xếp `Tên (A-Z)` / `Tên (Z-A)` và bộ lọc `Tất cả`. | E-ZALO-UX01 | `Observable UX` | `Partial` | Xác nhận control lọc/sắp xếp rõ ràng. | **Adopt** | R3, R4, R5 | Chưa nhập từ khóa để xem highlight/empty state. |
| `SEARCH-03` | Tìm nhóm mà người dùng có quyền truy cập | `Must` / `M2` | Zalo Desktop | Zalo Desktop (`E-ZALO-UX01`): tab `Danh sách nhóm và cộng đồng` có ô `Tìm kiếm...`, sắp xếp `Hoạt động (mới → cũ)` và bộ lọc `Tất cả`. | E-ZALO-UX01 | `Observable UX` | `Partial` | Tách danh sách nhóm độc lập khỏi bạn bè. | **Adopt** | R3 (RBAC filter), R4, R5 | Chưa kiểm tra truy vấn và lọc RBAC backend. |
| `SEARCH-04` | Tìm hội thoại theo tên/từ khóa | `Must` / `M2` | Zalo Desktop, Discord Desktop | Zalo (`E-ZALO-UX01`): ô tìm kiếm cố định phía trên danh sách, nút `Đóng`, mục `Tìm gần đây`. Discord (`E-DC-UX01`): *Quick Switcher* (`Ctrl+K`) hỗ trợ prefix **`@` / `#` / `!` / `*` / `$`**. Telegram (`E-TG-UX01`): **10 tab tìm kiếm** (`Chats/Channels/Apps/Posts/Photos/Videos/Links/Files/Music/Voice`) + empty state. | E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Observable UX` | `Direct` | Học tìm kiếm đơn giản của Zalo cho M2; prefix nâng cao là đề xuất tùy chọn. | **Adopt** | R5 (search bar / `Ctrl+K`), R3 | Chưa kiểm chứng highlight kết quả sau truy vấn. |
| `SEARCH-05` | Tìm nội dung tin nhắn (MongoDB text index / SQLite FTS5) | `Must` / `M2` | Telegram | Telegram bổ sung **Message Search Filters** (`E-TG-07`) và *Saved Messages 2.0* (*View as Chats*, tags — `E-TG-03`). Bổ sung UX: Zalo (`E-ZALO-UX01`) lọc trong hội thoại theo người gửi/ngày + empty state hướng dẫn; Discord (`E-DC-UX01`) có tùy chọn phạm vi tìm trong DM hiện tại hoặc toàn bộ DM. Telegram (`E-TG-UX01`): có `Search by date` trong hội thoại. | E-TG-07, E-TG-03, E-TG-01, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Hỗ trợ lọc kết quả theo loại/nguồn; Yumo cần chọn MongoDB index vs SQLite FTS5. | **Adapt** | R4 (index/FTS5), R5 | Lưu ý tiếng Việt có dấu trong text index. |
| `SEARCH-06` | Tìm toàn bộ lịch sử trên server khi dữ liệu chỉ lưu cục bộ | `Won't` / `M3` | Telegram | *Suy luận từ `E-TG-01`:* *Secret Chat* là E2EE theo thiết bị nên server không đọc/tìm kiếm nội dung. | E-TG-01 | `Inference` | `Analogous` | Đã chốt `Won't` tìm trên server khi dữ liệu chỉ lưu cục bộ. | **Avoid** | — (`Won't`) | Ghi chú UX rõ để người dùng không kỳ vọng sai. |
| `CALL-01` | Signaling / handshake thiết lập kết nối WebRTC | `Must` / `M2` | Not Applicable | Signaling/handshake WebRTC là kỹ thuật nội bộ. | — | `Not Applicable` | `None` | Thuộc R4 (B) & R6. | **Adopt** | R4 (B), R6 | Không đối chiếu app đóng. |
| `CALL-02` | Gọi video 1-1 (WebRTC Peer-to-Peer) | `Must` / `M2` | WhatsApp, Zalo PC | WhatsApp Web (`E-WA-07`) & Android (`E-WA-08`, đối chiếu ngày `2026-12-31`): mở chat 1-1 → chọn `Video Call` (`Call`). Zalo PC gọi từ thanh tiêu đề góc phải (`E-ZALO-09`). | E-WA-07, E-WA-08, E-ZALO-09 | `Fact` | `Direct` | Yêu cầu lõi Level 3; WebRTC P2P có thể cần **TURN relay**. | **Adopt** | R3 (error states), R4 (B: STUN/TURN), R5, R6 | Kiểm thử 2 mạng khác nhau ở R6. |
| `CALL-03` | Gọi thoại 1-1 (Audio Call) | `Must` / `M2` | Zalo PC | Zalo PC hướng dẫn **Gọi thoại** trực tiếp từ thanh tiêu đề góc phải (`E-ZALO-09`). | E-ZALO-09 | `Fact` | `Partial` | Tiết kiệm băng thông và riêng tư hơn video. | **Adopt** | R3, R4 (B), R5 | — |
| `CALL-04` | Bật / tắt micro trong cuộc gọi | `Must` / `M2` | WhatsApp Web | WhatsApp Web (`E-WA-07`, đối chiếu ngày `2026-12-31`): *"mute or unmute your microphone by clicking [Microphone]"*. | E-WA-07 | `Fact` | `Direct` | Đồng bộ trạng thái mute cho đối phương. | **Adopt** | R5, R3 | Chưa có bài riêng mô tả trạng thái mất quyền micro. |
| `CALL-05` | Bật / tắt camera trong cuộc gọi video | `Must` / `M2` | WhatsApp Web/Android | WhatsApp Web (`E-WA-07`): *"turn your camera off or on by clicking [Video Call]"*. Android (`E-WA-08`): `[Camera Off]` / `[Video Call]` & `[Camera Flip]` (cam trước mặc định). | E-WA-07, E-WA-08 | `Fact` | `Direct` | Linh hoạt chuyển audio↔video không rớt cuộc gọi. | **Adopt** | R5, R4 (WebRTC track) | Kiểm thử chuyển audio↔video ở R6. |
| `CALL-06` | Kết thúc cuộc gọi và giải phóng tài nguyên | `Must` / `M2` | WhatsApp Web | WhatsApp Web (`E-WA-07`, đối chiếu ngày `2026-12-31`): *"To end a call, click [red phone]"*. *(Việc giải phóng track nội bộ là yêu cầu kỹ thuật R4/R6.)* | E-WA-07 | `Fact` | `Partial` | UX nút kết thúc rõ ràng; xử lý đóng tab đột ngột đặc tả ở R3/R4. | **Adopt** | R3 (edge case), R4, R5 | Kiểm thử đóng tab đột ngột khi đang gọi. |
| `CALL-07` | Giao diện cuộc gọi đến (**Ringing popup**), chấp nhận / từ chối | `Must` / `M2` | WhatsApp Web/Android | WhatsApp Web (`E-WA-07`, đối chiếu trình duyệt): notification với `Accept call`, `Decline [red phone]`, `More` (cài mic/cam), ***"There is no auto-answer for video calls."*** Android (`E-WA-08`): màn hình khóa (vuốt trả lời/từ chối/trả lời nhanh) vs popup mở khóa. Khảo sát trực tiếp Zalo (`E-ZALO-UX01`): có tùy chọn tắt thông báo cuộc gọi đến riêng trên PC (điện thoại vẫn nhận) và checkbox **không nhận cuộc gọi khi thiếu micro/loa**. | E-WA-07, E-WA-08, E-ZALO-UX01 | `Fact` | `Direct` | Khác biệt rõ giữa Web/Desktop vs Mobile; đáp ứng Rubric #14. | **Adopt** | R3 (state machine), R5 | Chốt timeout đổ chuông (30–45s) ở R3. |
| `CALL-08` | Phòng thoại nhóm và thông báo/kêu gọi thành viên | `Must` / `M3` | Discord | Discord có **tab chat văn bản nhúng trong kênh thoại** (`E-DC-04`, đối chiếu ngày `2026-12-31`: preview tối đa 3 tin, badge đỏ/xám) — **không** chứng minh cơ chế kêu gọi thành viên. Khảo sát trực tiếp Discord (`E-DC-UX01`): kênh thoại trống hiện nút `Tham Gia Thoại` và nút `Hiện Trò Chuyện` mở panel chat văn bản **độc lập** (không tự tham gia thoại / xin quyền mic). | E-DC-04, E-DC-UX01 | `Fact` | `Partial` | Chồng lấn R1: `CALL-08` là `Must` nhưng phần thông báo mời gọi `NOTI-05` là `Could`. | **Adapt** | R3 (làm rõ `CALL-08` vs `NOTI-05`), R4 (B: SFU), M3 | Chốt ranh giới `CALL-08` vs `NOTI-05` ở R3. |
| `CALL-09` | Gọi video nhóm (đánh giá P2P vs SFU/LiveKit/mediasoup) | `Must` / `M3` | Telegram | Telegram phân biệt rõ **Group Call**, **Video Chat** (liên tục trong nhóm — `E-TG-01`) và **Live Stream** (phát sóng khán giả lớn). | E-TG-01 | `Fact` | `Direct` | Chưa xác định giới hạn người & tài nguyên SFU cho Yumo. | **Adapt** | R4 (B: SFU evaluation), R6, M3 | Đánh giá giới hạn số người gọi video đồng thời ở R6. |
| `CALL-10` | Chia sẻ màn hình | `Must` / `M4` | Zalo PC | Zalo PC hỗ trợ **chia sẻ màn hình trong cuộc gọi video** (`E-ZALO-09`, đối chiếu trực tiếp). | E-ZALO-09 | `Fact` | `Direct` | Lưu ý khác biệt nền tảng: tính năng này hướng dẫn trên **Zalo PC**; trình duyệt web cần xử lý từ chối quyền. | **Adapt** | R3 (permission denied), R4, R5, M4 | Kiểm thử tương thích trình duyệt desktop vs mobile. |
| `PRIV-01` | Xác thực quyền truy cập ở Backend trên mọi API/socket | `Must` / `M1` | Not Applicable | Xác thực quyền Backend trên mọi API/socket. | — | `Not Applicable` | `None` | Thuộc R4 (B). | **Adopt** | R4 (B: authz) | Không đối chiếu app đóng. |
| `PRIV-02` | Áp dụng quy tắc chặn người dùng khi liên hệ | `Must` / `M2` | Zalo | Zalo hỗ trợ chặn tin nhắn 3 mức (tất cả người lạ / 1 người lạ / bạn bè — `E-ZALO-07`). | E-ZALO-07 | `Fact` | `Direct` | Áp dụng nhất quán cho cả HTTP API lẫn Socket. | **Adopt** | R3 (BR chặn), R4 (B) | Không có — đã xác minh verbatim. |
| `PRIV-03` | Kiểm tra quyền xem hội thoại, gửi tin, quản lý nhóm và gọi | `Must` / `M1` | Discord | Discord kiểm tra quyền theo thứ bậc vai trò (`E-DC-02`) và quyền kênh 3 mức `X`/`/`/`Check` (`E-DC-03`, đối chiếu ngày `2026-12-31`). | E-DC-02, E-DC-03 | `Inference` | `Analogous` | Chỉ suy nguyên tắc RBAC chặt ở server; không gộp với Admin toàn hệ thống. | **Adopt** | R3 (Permission Matrix), R4 (B) | Chuyển hóa thành Permission Matrix riêng của Yumo ở R3. |
| `PRIV-04` | Bảo vệ kết nối truyền tải (HTTPS/WSS khi triển khai thực tế) | `Must` / `M2` | Not Applicable | HTTPS/WSS theo **secure context** (`localhost` có ngoại lệ khi dev; domain thật cần HTTPS/WSS). | — | `Not Applicable` | `None` | Thuộc R4 (B). | **Adopt** | R4 (B: TLS/deploy) | Không đối chiếu app đóng. |
| `PRIV-05` | Bảo vệ dữ liệu nhạy cảm, validate đầu vào, chống XSS (kể cả Markdown) | `Must` / `M1` | Discord | Validate đầu vào & chống XSS kể cả khi render Markdown (`E-DC-01`). | E-DC-01 | `Inference` | `Analogous` | Rủi ro XSS tăng nếu render HTML/Markdown trực tiếp. | **Adopt** | R4 (B: security), R6 | Kiểm thử XSS ở R6. |
| `PRIV-06` | Thu hồi phiên / thiết bị đang đăng nhập | `Must` / `M2` | Signal, WhatsApp | Hủy liên kết thiết bị chủ động hoặc tự ngắt sau **45d** (Signal `E-SIG-01`) / **30d** (WhatsApp `E-WA-03`) không hoạt động. Telegram (`E-TG-UX01`): thu hồi từng phiên, `Terminate all other sessions` và `Terminate old sessions` (5 mốc). | E-SIG-01, E-WA-03, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Cần thiết khi mất máy/đăng nhập máy công cộng. | **Adopt** | R3, R4 (B: revoke), R5 | Không có — đã xác minh cả hai. |
| `PRIV-07` | **E2EE** cho *Secret Chat* (định hướng nâng cao) | `Could` / `M3` | Telegram | Telegram *Secret Chat* (`E-TG-01`) là **E2EE 1-1 theo thiết bị** (*mã hóa backup ≠ E2EE Secret Chat*). | E-TG-01 | `Fact` | `Direct` | Định hướng nâng cao (`Could`, M3); không tự chế giao thức mật mã. | **Defer** | R4 (B: security), M3 | Chốt thư viện chuẩn hoặc giữ ngoài v1.0. |
| `ADMIN-01` | Trang / chức năng quản trị cơ bản | `Must` / `M3` | Not Applicable | Quản trị *server* Discord **KHÔNG** tương đương quản trị *toàn hệ thống* Yumo. Đề bài Đề tài 2 không yêu cầu Admin. | — | `Not Applicable` | `None` | Giữ thật gọn để không chiếm nguồn lực Core L1–L4. | **Adapt** | R3 (phạm vi tối giản), R5, M3 | Không đối chiếu moderation cấp server Discord. |
| `ADMIN-02` | Xem và quản lý người dùng | `Must` / `M3` | Not Applicable | Xem danh sách/trạng thái user toàn hệ thống. | — | `Not Applicable` | `None` | Kiểm tra role Admin ở Backend; không lộ chat riêng. | **Adapt** | R3 (RBAC admin), R4 (B), M3 | Không đối chiếu app đóng. |
| `ADMIN-03` | Xử lý báo cáo vi phạm cơ bản | `Must` / `M3` | Not Applicable | Xử lý báo cáo vi phạm toàn hệ thống (giữ tối giản). | — | `Not Applicable` | `None` | Quy định rõ bằng chứng gửi kèm báo cáo. | **Adapt** | R3 (BR report), R5, M3 | Không đối chiếu app đóng. |
| `ADMIN-04` | Xem tình trạng hoạt động hệ thống | `Must` / `M2` | Not Applicable | Xem tình trạng hoạt động hệ thống (tái sử dụng `INFRA-06`). | — | `Not Applicable` | `None` | Phục vụ vận hành cơ bản. | **Adapt** | R4 (B: health check), M2 | Không đối chiếu app đóng. |
| `ADMIN-05` | Phân tích quản trị nâng cao và dashboard BI | `Won't` / `M4` | Not Applicable | Dashboard BI nâng cao — đã chốt `Won't`. | — | `Not Applicable` | `None` | Ngoài yêu cầu. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `AI-01` | **AI Local** — tóm tắt hội thoại chạy cục bộ *(mới)* | `Could` / `M4` | Not Applicable | *AI Local* (`Could`, M4). | — | `Unknown` | `None` | Ngoài trọng tâm R2 phần A. | **Defer** | M4 (`Could`) | Chưa nghiên cứu vì ưu tiên M4/`Could`. |
| `AI-02` | **Plugin** — mở rộng theo quyền khai báo *(mới)* | `Won't` / `M4` | Not Applicable | *Plugin* — đã chốt `Won't`. | — | `Not Applicable` | `None` | Tăng bề mặt tấn công. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `AI-03` | **Automation** — quy tắc tự động xử lý tệp *(mới)* | `Won't` / `M4` | Not Applicable | *Automation* — đã chốt `Won't`. | — | `Not Applicable` | `None` | Ngoài phạm vi. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `AI-04` | **Mini Apps** — việc cần làm, bình chọn nhanh *(mới)* | `Won't` / `M4` | Not Applicable | *Mini Apps* — đã chốt `Won't`. | — | `Not Applicable` | `None` | Ngoài phạm vi. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `SETTINGS-01` | Cài đặt tài khoản cơ bản | `Must` / `M2` | Zalo Desktop, Discord Desktop | Zalo (`E-ZALO-UX01`): 10 mục gọn (*Chung, Tài khoản & bảo mật, Quyền riêng tư, Đồng bộ & sao lưu, Quản lý dữ liệu, Giao diện, Thông báo, Tin nhắn, Cuộc gọi, Tiện ích*). Discord (`E-DC-UX01`): phân tầng nhiều nhóm cài đặt. | E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Observable UX` | `Direct` | IA gọn kiểu Zalo phù hợp Yumo hơn mô hình nhiều tầng của Discord. | **Adopt** | R5 (IA settings) | Không có — đã duyệt đầy đủ danh mục chính. |
| `SETTINGS-02` | Cài đặt giao diện cơ bản (ví dụ sáng/tối) | `Must` / `M3` | Telegram | Telegram blog (`E-TG-06`) xác nhận **Custom Cloud Themes** (đổi giao diện/chủ đề). Telegram (`E-TG-UX01`): 4 theme (`Classic/Day/Tinted/Night`), `Auto-night: System`, `Plain/Bubbles`, `Default interface scale`. | E-TG-06, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Yumo chỉ làm Sáng/Tối (WCAG AA: **4.5:1** text thường / **3:1** text lớn). | **Adopt** | R5 (tokens & WCAG AA) | Chốt màu thương hiệu Gold `#FFAE0C` vs Violet ở R5. |
| `SETTINGS-03` | Cài đặt âm thanh / thông báo | `Must` / `M2` | WhatsApp | WhatsApp Web (`E-WA-06`) có *Incoming sounds*, *Outgoing sounds*, *Message notifications*, *Show previews*, *Show reaction notifications*, *Background sync*. | E-WA-06, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Lưu ý *'Your device settings override WhatsApp settings.'*. | **Adopt** | R3, R5 | Không có — đã xác minh đối chiếu ngày `2026-12-31`. |
| `SETTINGS-04` | Truy cập thiết lập quyền riêng tư | `Must` / `M2` | Zalo | Zalo có trung tâm **Quyền riêng tư** (`E-ZALO-08`) và quản lý nguồn tìm kiếm/kết bạn (`E-ZALO-06`). | E-ZALO-08, E-ZALO-06, E-ZALO-UX01, E-DC-UX01 | `Fact` | `Direct` | Gom rõ ràng giúp người dùng dễ kiểm soát. | **Adopt** | R5, R3 | Không có — đã xác minh verbatim. |
| `SETTINGS-05` | Truy cập và quản lý thiết bị đã đăng nhập | `Must` / `M3` | Signal, WhatsApp | Truy cập & quản lý danh sách thiết bị liên kết (`E-SIG-01`, `E-WA-03`, `E-WA-04`). | E-SIG-01, E-WA-03, E-WA-04, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Đồng bộ `AUTH-05` / `DEVICE-03`. | **Adopt** | R5 (linked devices UI) | Không có — đã xác minh cả hai. |
| `SETTINGS-06` | Chủ đề nâng cao và tùy biến sâu | `Won't` / `M4` | Telegram | Chủ đề nâng cao *Custom Cloud Themes* (`E-TG-06`) — đã chốt `Won't` cho Yumo. | E-TG-06 | `Fact` | `Direct` | Hỗ trợ lý do giữ `Won't` để tránh tốn công UI. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `DEVICE-01` | Liên kết định danh thiết bị (*Device ID*) với tài khoản | `Must` / `M2` | Not Applicable | Cấu trúc `Device ID` nội bộ thuộc R4 (B). | — | `Not Applicable` | `None` | Không suy từ UX liên kết thiết bị. | **Adopt** | R4 (B: device schema) | Không đối chiếu app đóng. |
| `DEVICE-02` | Giới hạn số thiết bị đồng thời/tài khoản *(đề xuất: 3)* | `Must` / `M3` | Signal, WhatsApp | Signal: **5 thiết bị liên kết** *ngoài máy chính* (`E-SIG-01`). WhatsApp: **4 thiết bị liên kết** *ngoài máy chính* (`E-WA-03`, `E-WA-04`). | E-SIG-01, E-WA-03, E-WA-04 | `Fact` | `Direct` | Đề xuất **3 thiết bị/tài khoản** (cần chốt rõ có tính máy chính hay không). | **Adapt** | R3 (chốt đơn vị đếm), R4 | Kiểm chứng UX khi đăng nhập máy thứ 4. |
| `DEVICE-03` | Hiển thị / quản lý danh sách thiết bị đang đăng nhập | `Must` / `M3` | Signal, WhatsApp | Hiển thị/quản lý danh sách thiết bị liên kết (`E-SIG-01`, `E-WA-03`). Khảo sát trực tiếp Discord (`E-DC-UX01`): trang *Thiết Bị Đã Đăng Nhập* liệt kê từng phiên kèm nút `Đăng xuất khỏi thiết bị` và `Đăng xuất khỏi tất cả các thiết bị đã biết`. Telegram (`E-TG-UX01`): tách rõ `This device` (có `Rename`) khỏi `Active Devices` (tên, app/version, vị trí, hoạt động gần nhất, nút `×`). | E-SIG-01, E-WA-03, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Phát hiện thiết bị lạ & thu hồi chủ động. | **Adopt** | R5 (device list UI), R4 | Không có — đã xác minh cả hai. |
| `DEVICE-04` | Đồng bộ tin nhắn tới các thiết bị hợp lệ cùng tài khoản | `Must` / `M3` | Telegram, Zalo | Telegram đồng bộ *cloud chats* (*Secret Chat* không sync — `E-TG-01`); Zalo *My Documents* truy cập đa thiết bị (`E-ZALO-10`). | E-TG-01, E-ZALO-10 | `Fact` | `Direct` | Cốt lõi trải nghiệm đa thiết bị. | **Adapt** | R4 (sync protocol), R6 (PoC-1) | Xử lý xung đột đồng bộ 2 thiết bị. |
| `DEVICE-05` | Theo dõi ACK / cursor đồng bộ riêng theo thiết bị | `Could` / `M3` | Not Applicable | ACK/cursor đồng bộ riêng theo thiết bị (`Could`). | — | `Not Applicable` | `None` | Thuộc R4 (B). | **Defer** | R4 (B), M3 (`Could`) | Không đối chiếu app đóng. |
| `DEVICE-06` | Đồng bộ lại tin còn hạn khi thiết bị offline quay lại | `Must` / `M3` | Signal, Messenger (Labyrinth 1.1) | **Signal Desktop (`E-SIG-04`)** có hàng đợi tin chờ giao; nếu không hoạt động **≥30 ngày**, tin chờ bị **dropped**, không nhận lại được và xem như thiết bị mới. *(Labyrinth 1.1 `E-MSG-01` chỉ là `Analogous` backup.)* | E-SIG-04, E-MSG-01 | `Fact` | `Partial` | Không diễn giải thành bảo đảm giao lại mọi tin khi reconnect. | **Adapt** | R4 (outbox/TTL), R6 | Chốt TTL & hành vi rơi tin ở R4. |
| `DEVICE-07` | Khôi phục lịch sử trên thiết bị mới *(cơ chế khóa/PIN là Open Question)* | `Must` / `M3` | Messenger, Signal | **Hai cơ chế tách biệt:** (1) **Labyrinth (`E-MSG-02`)** dùng mã **40 ký tự** mở *virtual device key bundle*; (2) **Signal *Secure Backups* (`E-SIG-02`, `E-SIG-03`)** dùng khóa **64 ký tự** mã hóa backup. | E-MSG-02, E-SIG-02, E-SIG-03 | `Fact` | `Direct` | Tránh dùng PIN 6 số đơn lẻ làm khóa mã hóa duy nhất. | **Adapt** | R3 (warning UX), R4 (Security/key) | Chốt phương án khóa khôi phục ở R4. |
| `DEVICE-08` | Thiết bị chính xác nhận truyền dữ liệu sang thiết bị mới | `Must` / `M3` | Signal, WhatsApp | Signal (`E-SIG-01`): QR + xác thực **biometrics/mã khóa máy** (không phải Signal PIN) + chọn `Transfer Message History`/`Don't Transfer` (chỉ ở registration). WhatsApp (`E-WA-04`): QR từ máy chính (web có thể hỏi **passkey**). | E-SIG-01, E-WA-04 | `Fact` | `Direct` | Luồng xác thực thiết bị được mô tả rõ ràng trong tài liệu chính thức. | **Adapt** | R3 (fallback mất máy chính), R4, R5 | Không có — đã xác minh cả Signal & WhatsApp. |
| `DEVICE-09` | Quy trình thu hồi thiết bị cũ khi vượt giới hạn đồng thời | `Must` / `M3` | Not Applicable | Hết hạn do không hoạt động (Signal: 30d cảnh báo máy chính, 30d drop queue Desktop, 45d unlink máy phụ; WhatsApp: 14d login máy chính, 30d ngắt máy phụ) **khác** với **thu hồi máy cũ khi vượt giới hạn đồng thời**. | — | `Unknown` | `None` | Chưa có bài chính thức mô tả UX tự động thu hồi khi vượt giới hạn 4–5 máy. | **Adapt** | R3 (UX chặn mới vs gỡ máy cũ), R4 | Cần tự thiết kế UX khi đăng nhập máy thứ 4 ở R3. |
| `DEVICE-10` | Khôi phục tự động không cần khóa/xác nhận/backup | `Won't` / `M3` | Signal | Signal (`E-SIG-02`, `E-SIG-03`): không có máy cũ & không có backup (hoặc mất khóa 64 ký tự) → **không thể khôi phục**. | E-SIG-02, E-SIG-03 | `Fact` | `Direct` | Đã chốt `Won't` khôi phục không khóa để trung thực về bảo mật. | **Avoid** | — (`Won't`) | Không có — đã xác minh verbatim. |
| `NOTI-01` | Thông báo tin nhắn mới (in-app) | `Must` / `M1` | WhatsApp | WhatsApp Web (`E-WA-06`): *Message notifications*, *Show previews*, *Incoming/Outgoing sounds*, *Show reaction notifications* (*device settings override app settings*). | E-WA-06, E-TG-UX01 | `Fact` | `Direct` | Tập tùy chọn thông báo phù hợp để tham khảo cho thông báo trong ứng dụng. | **Adopt** | R3, R5 | Không có — đã xác minh đối chiếu ngày `2026-12-31`. |
| `NOTI-02` | Thông báo lời mời kết bạn | `Must` / `M1` | Discord | Discord Mobile hiển thị lời mời kết bạn chờ duyệt ngay trong tab `Notifications` kèm nút `Accept` / `Ignore` (`E-DC-08`). Chưa bao phủ cơ chế toast/badge thời gian thực hay push notification. | E-DC-08 | `Fact` | `Partial` | Chứng minh phần danh sách thông báo lời mời trên mobile; giảm thao tác điều hướng. | **Adopt** | R3, R5 | Thiết kế toast/badge thời gian thực ở R5. |
| `NOTI-03` | Thông báo sự kiện nhóm | `Must` / `M2` | Discord, Zalo | Thông báo sự kiện nhóm; Discord phân biệt badge đỏ (**mentions**) vs xám (**unread**) (`E-DC-04`). | E-DC-04 | `Fact` | `Partial` | Học cách phân biệt @mention với tin thường. | **Adopt** | R3 (system message), R4, R5 | — |
| `NOTI-04` | Thông báo cuộc gọi đến | `Must` / `M2` | WhatsApp Web/Android | WhatsApp Web (`E-WA-07`): hiện notification cuộc gọi đến kèm `Accept call` / `Decline` / `More`. Android (`E-WA-08`): khác nhau giữa màn hình khóa và mở khóa. Khảo sát trực tiếp Zalo (`E-ZALO-UX01`) & Discord (`E-DC-UX01`): cấu hình thông báo/chuông đến tách riêng khỏi âm thanh tin nhắn. Telegram (`E-TG-UX01`): có tùy chọn `Accept calls on this device` tương đồng Zalo. | E-WA-07, E-WA-08, E-ZALO-UX01, E-DC-UX01, E-TG-UX01 | `Fact` | `Direct` | Khớp trực tiếp `CALL-07`; không tự động bắt máy. | **Adopt** | R3, R5 | Chốt hành vi âm báo khi tab chạy nền ở R5. |
| `NOTI-05` | Thông báo / kêu gọi thành viên tham gia phòng thoại nhóm | `Could` / `M3` | Telegram, Discord | Thông báo mời tham gia phòng thoại nhóm (`Could`). | — | `Inference` | `None` | Dễ gây spam nếu nhóm đông. | **Defer** | M3 (`Could`) | Chốt ranh giới với `CALL-08` ở R3. |
| `NOTI-06` | Tùy chỉnh bật/tắt thông báo cơ bản *(và Web Push VAPID)* | `Must` / `M3` | WhatsApp | WhatsApp cho **Mute `8 hours` / `1 week` / `Always`** (group mute đồng bộ Phone→Web/Desktop; cài đặt khác độc lập — `E-WA-05`) & bật/tắt chi tiết trên Web (`E-WA-06`). **Riêng Web Push VAPID** là chuẩn web nội bộ (không suy từ WhatsApp). Bổ sung UX Discord (`E-DC-UX01`): **6 mốc mute** (`15 phút / 1 giờ / 3 giờ / 8 giờ / 24 giờ / Cho đến khi bật lại`). Telegram (`E-TG-UX01`): **16 mốc mute + `Mute forever`**, tách `Include muted chats in unread count` & `Count unread messages`. | E-WA-05, E-WA-06, E-DC-UX01, E-TG-UX01 | `Fact` | `Partial` | Chứng minh trực tiếp phần tùy chỉnh bật/tắt & mute; VAPID thuộc R4 (B). | **Adapt** | R3 (mute UI), R4 (B: VAPID), R5 | Kiểm chứng Web Push trên HTTPS ở R4/R6. |
| `NOTI-07` | Lịch thông báo và quy tắc nâng cao | `Won't` / `M4` | Not Applicable | Lịch thông báo nâng cao — đã chốt `Won't`. | — | `Not Applicable` | `None` | Ngoài phạm vi. | **Avoid** | — (`Won't`) | Không làm ở v1.0. |
| `INFRA-01` | Schema CSDL chính (User, Contact, Group, Message Logs — MongoDB) *(Rubric #7–#8)* | `Must` / `M1` | Not Applicable | Schema CSDL chính (MongoDB). | — | `Not Applicable` | `None` | Thuộc phần B (R4). | **Adopt** | R4 (B) | Không đối chiếu app đóng. |
| `INFRA-02` | Reverse Proxy & **Load Balancing** với Nginx (hỗ trợ HTTP & WebSocket) | `Must` / `M2` | Not Applicable | Nginx Reverse Proxy & Load Balancing (HTTP + WebSocket). | — | `Not Applicable` | `None` | Level 4; thuộc phần B. | **Adopt** | R4 (B) | Không đối chiếu app đóng. |
| `INFRA-03` | **Redis Caching** (User Profile, danh sách bạn bè) có TTL/invalidation | `Must` / `M2` | Not Applicable | Redis Caching (TTL/invalidation). | — | `Not Applicable` | `None` | Level 4; thuộc phần B. | **Adopt** | R4 (B) | Không đối chiếu app đóng. |
| `INFRA-04` | **Docker & Docker Compose** đầy đủ FE, BE (replicas), MongoDB, Redis, Nginx (1 lệnh) | `Must` / `M2` | Not Applicable | Docker & Docker Compose 1 lệnh *(1 lệnh khởi chạy ≠ production-ready)*. | — | `Not Applicable` | `None` | Rubric #15–#17; thuộc phần B. | **Adopt** | R4 (B), R7 | Không đối chiếu app đóng. |
| `INFRA-05` | **Message Queue** bất đồng bộ *(RabbitMQ / Kafka / BullMQ — Optional L4)* | `Must` / `M2` | Not Applicable | Message Queue bất đồng bộ (`Must` trong R1). | — | `Not Applicable` | `None` | Thuộc phần B. | **Adopt** | R4 (B) | Chờ `technology-evaluation.md` (B). |
| `INFRA-06` | Ghi log có kiểm soát (không log secret/nội dung riêng tư) & **Health Check** | `Must` / `M2` | Not Applicable | Logging có kiểm soát & Health Check. | — | `Not Applicable` | `None` | Rubric #19; thuộc phần B. | **Adopt** | R4 (B) | Không đối chiếu app đóng. |
| `INFRA-07` | CI/CD tự động kiểm tra chất lượng & backup CSDL định kỳ | `Must` / `M2` | Not Applicable | CI/CD & backup CSDL định kỳ. | — | `Not Applicable` | `None` | Thuộc phần B. | **Adopt** | R4 (B), R7 | Không đối chiếu app đóng. |
| `INFRA-08` | Lớp **Local-first DB** (`SQLite WASM/OPFS` / `Tauri SQLite`) + outbox | `Must` / `M3` | Not Applicable | Lớp *Local-first DB* (`SQLite WASM/OPFS` / `Tauri SQLite`) + outbox là **kiến trúc ứng viên** chờ ADR R4. | — | `Not Applicable` | `None` | Cần PoC quota/mất dữ liệu trình duyệt. | **Adapt** | R4 (B: ADR Hybrid), R6 (PoC) | Không đối chiếu app đóng. |

### 6.4. Các luồng người dùng cốt lõi (Core User Flows — `Proposal`)

> **Phân loại:** Đề xuất thiết kế phục vụ chuyển tiếp sang R3/R5 dựa trên [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`), không phải bằng chứng mô tả kiến trúc nội bộ của các sản phẩm đối thủ. Các luồng đã tách rõ **Server ACK vs Đã đọc**, **Gửi media vs Sao lưu/Khôi phục**, và **Gọi 1-1 vs Quản lý thiết bị**.

#### Flow A — Xác thực, khôi phục mật khẩu và quản lý phiên (`AUTH-01..06`, `PRIV-06`)
```mermaid
flowchart LR
    A["Đăng ký / Đăng nhập"] --> B{"Hợp lệ?"}
    B -->|Không| C["Báo lỗi / Khôi phục mật khẩu"]
    C --> A
    B -->|Có| D["Cấp JWT & mở phiên"]
    D --> E["Danh sách phiên"]
    E --> F["Đăng xuất / Thu hồi phiên"]
```

#### Flow B — Tìm kiếm, kết bạn, xóa bạn và chặn (`CONTACT-01..06`, `SEARCH-01`, `PRIV-02`)
```mermaid
flowchart LR
    A["Tìm theo định danh"] --> B["Gửi lời mời"]
    B --> C{"Phản hồi"}
    C -->|Chấp nhận| D["Thành bạn bè"]
    C -->|Từ chối| E["Kết thúc"]
    D --> F["Xóa bạn / Chặn 3 mức"]
```

#### Flow C — Trò chuyện 1-1 thời gian thực, trạng thái gửi/đọc, thử lại và sửa văn bản (`CONV-01..03`, `MSG-01/03..10/12`, `RTC-02..05`)
```mermaid
flowchart LR
    A["Soạn tin / Markdown"] --> B["Đang gửi (optimistic)"]
    B -->|Server ACK| C["Đã gửi (1 tick)"]
    C -->|Người nhận mở hội thoại| D["Đã đọc (2 tick)"]
    B -->|Lỗi mạng| E["Gửi lỗi -> Retry (idempotent)"]
    E --> B
    C --> F["Sửa text (riêng) / Thu hồi (riêng)"]
```

#### Flow D — Nhóm trò chuyện và phân quyền ba vai trò (`GROUP-01..07`, `CONV-04..05`, `NOTI-03`)
```mermaid
flowchart LR
    A["Tạo nhóm"] --> B["Thêm thành viên"]
    B --> C["Chat & phân vai trò (3 cấp)"]
    C --> D{"Rời / Giải tán"}
    D -->|Trưởng nhóm rời| E["Chuyển quyền trước"]
    D -->|Giải tán - Chỉ trưởng nhóm| F["Xác nhận 2 bước"]
```

#### Flow E — Gửi tệp đa phương tiện, xem trước, sao lưu và khôi phục (`MEDIA-01..07`)
```mermaid
flowchart LR
    A["Chọn ảnh / tệp"] --> B{"Hợp lệ loại & size?"}
    B -->|Không| C["Chặn sớm & báo lỗi"]
    B -->|Có| D["Preview trước khi gửi"]
    D --> E["Upload + Progress"]
    E --> F["Hiển thị / Lightbox"]
    F -.-> G["Backup tùy chọn (tách riêng Drive)"]
    G -.-> H["Restore khi đổi / mất máy"]
```

#### Flow F — Cuộc gọi 1-1 WebRTC và giải phóng tài nguyên (`CALL-01..07`, `NOTI-04`)
```mermaid
flowchart LR
    A["Gọi thoại / video"] --> B["Signaling / Ringing"]
    B -->|Chấp nhận| C["WebRTC (Mic/Cam)"]
    B -->|Bận / Từ chối / Timeout| D["Nhỡ / Kết thúc"]
    C -->|Đóng tab / Kết thúc| E["Giải phóng track"]
```

#### Flow G — Liên kết, xác thực, đồng bộ, thu hồi và vượt giới hạn thiết bị (`DEVICE-01..09`)
```mermaid
flowchart LR
    A["Thiết bị mới hiện QR"] --> B["Máy chính xác thực & quét QR"]
    B --> C{"Vượt giới hạn?"}
    C -->|Không| D["Đồng bộ & tạo phiên"]
    C -->|Có| E["Chặn mới / Chọn gỡ máy cũ (chờ R3)"]
    D --> F["Thu hồi chủ động / Hết hạn"]
```

---

### 6.5. Tổng hợp khảo sát giao diện Desktop (Zalo, Discord, Telegram)

Tổng hợp các quan sát thực tế từ **Zalo Desktop `26.12.20.4000`** (`E-ZALO-UX01`), **Discord Desktop `1.0.9275`** (`E-DC-UX01`) và **Telegram Desktop `7.6 x64`** (`E-TG-UX01`) để phục vụ trực tiếp cho R3 (đặc tả quy tắc) và R5 (thiết kế UI/UX).

#### 6.5.1. Bố cục và Responsive

| Tiêu chí | Zalo (`E-ZALO-UX01`) | Discord (`E-DC-UX01`) | Telegram (`E-TG-UX01`) |
| :--- | :--- | :--- | :--- |
| Kích thước rộng | `1920×1200` (thanh icon dọc + 3 cột) | `1920×1200` (server + kênh + nội dung) | `1094×626` (3 cột: list + chat + Info) |
| Kích thước vừa | Chưa đo breakpoint trung gian | `960×600` (giữ thanh server & kênh) | `802×626` (2 cột + empty state phải) |
| Kích thước hẹp | `561×681` (1 khung chat + nút quay lại + nút cuộn xuống) | Chưa xác minh bố cục 1 cột | `500×626` (1 cột danh sách hội thoại) |
| Điều hướng chính | Thanh icon dọc + badge | Thanh server dọc + `Resize Sidebar` | Nút Hamburger + kéo đổi rộng cột |
| Gợi ý cho Yumo | Ưu tiên khung chat kèm nút quay lại khi hẹp | Giữ chuyển ngữ cảnh khi cửa sổ vừa | Dùng chung mô hình list / chat / info panel |

#### 6.5.2. Vòng đời phiên, Quyền riêng tư, Mute và Archive

| Tiêu chí | Zalo (`E-ZALO-UX01`) | Discord (`E-DC-UX01`) | Telegram (`E-TG-UX01`) |
| :--- | :--- | :--- | :--- |
| Quản lý phiên đăng nhập | *Bảo mật 2 lớp*, khóa `Ctrl+L` | *Thiết Bị Đã Đăng Nhập* (từng phiên / tất cả) | `This device` (`Rename`) + `Active Devices` + `Terminate all other sessions` |
| Tự hủy phiên không hoạt động | Chưa thấy trong mục đã mở | Chưa thấy | **5 mốc:** `1w / 1m / 3m / 6m / 12m` *(tách khỏi xóa tài khoản)* |
| Quyền riêng tư trạng thái | Toggle `Hiển thị trạng thái truy cập` & `Hiện trạng thái "Đã xem"` | Trạng thái `Vô hình` | **Quy tắc đối xứng** + mức gần đúng (`Recently / Within a week / Within a month`) |
| Thời lượng Mute | Có control `Tắt thông báo` *(chưa xác minh mốc)* | **6 mốc:** `15m / 1h / 3h / 8h / 24h / Cho đến khi bật lại` | **16 mốc** (`15m, 30m, 1h, 2h, 3h, 4h, 8h, 12h, 1–3d, 1–2w, 1–3m`) + `Mute forever` |
| Tổ chức & Archive | `Ưu tiên / Khác`, `Phân loại`, `Ẩn trò chuyện` | `Pin`, `Favorite`, `Đóng trò chuyện` | `Archive` (*Always keep archived*), *Chat Folders* (`Include/Exclude 0/100`), `Include muted chats in unread count` |

#### 6.5.3. Modal Tạo nhóm và Quản lý thành viên

| Tiêu chí | Zalo (`E-ZALO-UX01`) | Discord (`E-DC-UX01`) | Telegram (`E-TG-UX01`) |
| :--- | :--- | :--- | :--- |
| Số bước tạo nhóm | 1 modal (tên + tìm + chọn) | 1 modal Group DM (`Ctrl+Shift+T`) | **2 bước** (`Group name` → `Add Members`) |
| Bộ đếm ban đầu | `0/100` | `1/10` *(gợi ý tính cả người tạo)* | `1/200000` *(gợi ý tính cả người tạo)* |
| Validation tên trống | Chưa kiểm tra | Không có ô tên ở bước đầu | Nhãn & gạch dưới **chuyển đỏ**, giữ tên khi `Esc` quay lại |
| Phân quyền nhóm | Chú thích `Chỉ dành cho trưởng nhóm` | Chưa mở quản lý Group DM | Chưa mở quản lý nhóm hiện hữu |
| Đóng bằng `Esc` | Có | Có | Có (`Esc` lùi từng bước) |

#### 6.5.4. Phím tắt tiêu biểu và Trợ năng (Accessibility)

| Hạng mục | Zalo (`E-ZALO-UX01`) | Discord (`E-DC-UX01`) | Telegram (`E-TG-UX01`) |
| :--- | :--- | :--- | :--- |
| Phím tắt chính | `Ctrl+L` (khóa), `Ctrl+Shift+X` (định dạng), `Esc`, nhấp đúp trả lời | `Ctrl+/` (danh sách), `Ctrl+K` (Quick Switcher), `Ctrl+F`, `Ctrl+Shift+T`, `E/R/F/P` trên tin | `Ctrl+J` (danh bạ), `Ctrl+0` (Saved Messages), `Ctrl+F`, `Ctrl+L`, `Ctrl+1..9`, `Esc`, `Enter / Ctrl+Enter` |
| Theme / Hệ thống | Sáng / Tối / Hệ Thống | Dark / Light / System + tùy biến màu | `Classic / Day / Tinted / Night` + `Auto-night: System` |
| Trợ năng nâng cao | Mô tả `Description` cơ bản | Tương phản cao, giảm chuyển động, mật độ hiển thị, đọc tin nhắn | `Default interface scale`, `Battery and Animations` (tắt hiệu ứng khi tiết kiệm pin) |

#### 6.5.5. Empty / Error / Disabled states và Tách bốn ngưỡng Media

| Ngữ cảnh | Quan sát thực tế | Ứng dụng & mã nguồn |
| :--- | :--- | :--- |
| Chưa chọn hội thoại | `Select a chat to start messaging` | Telegram (`E-TG-UX01`) |
| Tìm trong hội thoại trống | `Hãy nhập từ khóa để bắt đầu tìm kiếm tin nhắn và file trong trò chuyện.` | Zalo (`E-ZALO-UX01`) |
| Phòng thoại trống | `Hiện tại không có ai trong kênh thoại` + nút `Tham Gia Thoại` tách khỏi `Hiện Trò Chuyện` | Discord (`E-DC-UX01`) |
| Thêm bạn khi ô nhập rỗng | Nút `Gửi Yêu Cầu Kết Bạn` ở trạng thái `disabled` | Discord (`E-DC-UX01`) |
| Giới hạn quyền / gói | `Chỉ dành cho trưởng nhóm` (Zalo); icon khóa Premium (Telegram) | `E-ZALO-UX01`, `E-TG-UX01` |
| Thiếu mic / loa khi gọi | Checkbox `Không nhận cuộc gọi trên thiết bị này khi thiếu micro/loa` | Zalo (`E-ZALO-UX01`) |
| Tách 4 ngưỡng Media | **Cache:** `2 GB` tổng, `1 GB` media, `1 tháng` · **Tải tự động:** `8 MB` (TG) / `<30 MB` (Zalo) · **Tự phát:** `50 MB` (TG) · **Upload:** `2 GB / 4 GB` (`E-TG-02/05`) | `E-TG-UX01`, `E-ZALO-UX01`, `E-TG-02` |

---

### 6.6. Điểm khác biệt dự kiến của Yumo (`Proposal` / `Open Question`)

Tổng hợp các hướng khác biệt đã đề xuất trong phạm vi R1 (giữ nguyên trạng thái `Proposal` hoặc `Open Question` chờ ADR ở R4, không tự chốt thay kiến trúc):

| Khía cạnh | Hướng tiếp cận dự kiến của Yumo | Trạng thái |
| :--- | :--- | :--- |
| Đa thiết bị | Giới hạn đề xuất **3 thiết bị/tài khoản** (khác 4–5 máy liên kết của WhatsApp/Signal) kèm quy trình xử lý khi vượt giới hạn (`DEVICE-09`). | `Open Question` (R3) |
| Đồng bộ dữ liệu | Hướng ứng viên *Hybrid (`MongoDB` + `Local-first`)* — phân tách nguồn sự thật chuẩn, hàng đợi giao tin có TTL và xử lý xung đột. | `Proposal` (chờ ADR R4) |
| Sao lưu & khôi phục | Sao lưu tùy chọn lên Google Drive cá nhân (tách khỏi truyền media chat), yêu cầu khóa khôi phục mạnh thay cho PIN 6 số đơn lẻ. | `Proposal` (R4/R6) |
| Phân quyền nhóm | Mô hình **3 vai trò** (*Trưởng nhóm / QTV / Thành viên*) kèm giải thích giới hạn quyền trực tiếp trên UI, gọn hơn ma trận kênh Discord. | `Proposal` (R3) |
| Tin nhắn & trạng thái | Tách rõ `Sending / Sent (Server ACK) / Delivered / Read`, tách `Sửa text` khỏi `Thu hồi` và `Xóa phía mình`, hỗ trợ tập con Markdown an toàn. | `Proposal` (R3/R4) |
| Trải nghiệm Web/Desktop | Một giao diện dùng chung responsive từ 3 cột về 1 cột kèm trạng thái loading/empty/error/offline rõ ràng và tuân thủ WCAG AA. | `Proposal` (R5) |
| Đánh đổi ngân sách 0 đồng | Giới hạn dung lượng upload, quy mô nhóm đề xuất 20 người, không vận hành kho cloud vô hạn phía Yumo (`MEDIA-09`), tự host Docker Compose. | `Proposal` (R4/R6) |

---

## 7. Giới hạn nghiên cứu (Limitations)

1. **Độ sâu nguồn Messenger:** Hiện mới có 3 nguồn về *Labyrinth* và sao lưu mã hóa (`E-MSG-01..03`); chưa có nguồn chính thức hoặc khảo sát giao diện trực tiếp cho luồng trò chuyện, tương tác và gọi trên Messenger.
2. **Các mục `None` còn lại (16 hạng mục UX/sản phẩm):** Chủ yếu là hành vi cơ bản, runtime/realtime hoặc quy tắc đặc thù của Yumo chưa có tài liệu FAQ công khai chi tiết; các hạng mục này được ghi rõ hướng xử lý ở giai đoạn R3/R5/R6.
3. **Ranh giới phân công:** Nội dung kỹ thuật, mã nguồn mở, lựa chọn công nghệ và giấy phép thuộc Phần B của Nguyễn Văn Tài.

---

## 8. Kết luận (Conclusion)

Phiên bản `0.2.0` của tài liệu phân tích sản phẩm tham khảo đã hoàn tất truy xuất toàn bộ **125/125 Feature ID** theo [feature-catalog.md](../R1-project-foundation/feature-catalog.md) (`v1.2.1`) trên cơ sở **47 nguồn bằng chứng** (`Direct`: 51, `Partial`: 25, `Analogous`: 4, `None`: 45; không còn mục `Unverified`, tuy vẫn còn `3 Unknown`, `17 Inference` và `45 None` đã giải trình rõ). Tài liệu phân tách rõ hành vi đã xác minh với đề xuất thiết kế, đồng thời chỉ rõ các giả định kỹ thuật cần kiểm chứng tại R4/R6. Tài liệu hiện ở trạng thái **`In Review`** để thành viên B kiểm duyệt chéo trước khi xem xét chuyển sang `Approved` và khóa giai đoạn R2 Phần A.

---

## 9. Đề xuất chuyển tiếp (Recommendation)

1. **Cho R3 (Phân tích yêu cầu — Owner: A):** Đặc tả tách biệt sửa văn bản và thu hồi tin nhắn; phân tách *Server ACK* và *Đã đọc*; quy định rõ định danh tìm kiếm, chặn 3 mức trong nhóm chung, 3 vai trò nhóm, chuyển quyền trưởng nhóm, đơn vị đếm 3 thiết bị và quy trình vượt giới hạn (`DEVICE-09`); làm rõ ranh giới `CALL-08` và `NOTI-05`; chốt tập con cú pháp Markdown an toàn (`MSG-12`).
2. **Cho R4 (Kiến trúc & Bảo mật — Owner: B):** Lập ADR lựa chọn *Server-centric MongoDB* hoặc *Hybrid*; thiết kế hàng đợi giao tin offline có TTL riêng (`MSG-08`, `DEVICE-06`); chọn cơ chế khóa khôi phục mạnh thay cho PIN 6 chữ số đơn lẻ; xử lý làm sạch đầu vào chống XSS cho Markdown; đánh giá *TURN*, *SFU*, *SMTP*, quota *Google Drive*, *VAPID* và *secure context*.
3. **Cho R5 (UI/UX — Owner: A):** Hoàn thiện các trạng thái loading, empty, error, offline; tuân thủ độ tương phản WCAG AA (`4.5:1` / `3:1`); thiết kế phím tắt và bố cục đáp ứng 3 cột về 1 cột trên thiết bị di động.

---

## 10. Lịch sử phiên bản

| Phiên bản | Ngày | Tác giả | Tóm tắt thay đổi |
| :--- | :--- | :--- | :--- |
| `0.2.0` | `2027-01-01` | Trần Ngọc Tấn | Bản hợp nhất chính thức R2 Phần A (`In Review`): hoàn tất truy xuất 125/125 Feature ID với 47 nguồn `E-*` (44 tài liệu chính thức + 3 khảo sát giao diện Desktop Zalo/Discord/Telegram), đồng bộ §6.1–§6.6, bổ sung bảng tổng hợp Desktop UX và chuẩn hóa trạng thái theo R0. |
| `0.1.0` | `2026-12-30` | Trần Ngọc Tấn | Bản nháp khởi tạo phân tích sản phẩm tham khảo (Zalo, Messenger, Telegram, WhatsApp, Signal, Discord). |
