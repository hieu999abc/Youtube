# YTB Premium — Đặng Trung Hiếu (`v1.8.6`)

> Tiện ích mở rộng Chrome / Edge / Cốc Cốc / Brave (**Manifest V3**) giúp tối ưu trải nghiệm xem **YouTube** (`youtube.com`) và **YouTube Music** (`music.youtube.com`): lọc quảng cáo thuần tầng dữ liệu JSON, **Ambilight Pro** đồng bộ ánh sáng theo từng khung hình video theo thời gian thực, **Background Studio** (Vũ trụ, Thiên nhiên, 4 Mùa & 6 Khung Ngày Lễ), **Focus Mode**, dịch phụ đề tự động và bộ công cụ tiện ích nhanh trong giao diện Popup Glassmorphism 5 chủ đề.

---

## Tải xuống bản phát hành mới nhất

| Phiên bản | Tải nhanh (1-click) | Trang phát hành | Trình duyệt hỗ trợ | Dung lượng |
| :--- | :--- | :--- | :--- | :--- |
| **v1.8.6** | [**Tải ngay `ytb-premium-release-v1.8.6.zip`**](https://github.com/hieu999abc/Youtube/releases/latest/download/ytb-premium-release-v1.8.6.zip) | [GitHub Release `v1.8.6`](https://github.com/hieu999abc/Youtube/releases/latest) | Chrome, Edge, Cốc Cốc, Brave, Opera (Chromium MV3) | ~214 KB |

- **Tải dự phòng trực tiếp từ kho:** nhấn vào [`ytb-premium-release-v1.8.6.zip`](./ytb-premium-release-v1.8.6.zip) → chọn **Download raw file**.
- **SHA-256 (`ytb-premium-release-v1.8.6.zip`):** `1912dfce05db267174c1c8f64605ea66cee6e19cd63d6d08891f68475a30525f`

> **Lưu ý:** Gói `.zip` đã được đóng gói phẳng (`manifest.json` nằm ngay ở thư mục gốc sau khi giải nén), chỉ chứa bản phát hành tối ưu và hoạt động **100% offline** (không cần thư viện ngoài, không gửi dữ liệu ra máy chủ bên thứ ba).

---

## Tính năng nổi bật

### 1. Lọc quảng cáo thuần tầng dữ liệu JSON (An toàn & ổn định)
- Lọc trực tiếp dữ liệu InnerTube JSON trên cả `youtube.com` và `music.youtube.com` (trang chủ, tìm kiếm, xem video, danh sách kết hợp Mix/Radio, Shorts).
- **Không can thiệp thẻ `<video>`** (không tự mute, không tua `currentTime`, không ép tốc độ `16x`, không giả lập click Skip).
- **Không chặn request mạng quảng cáo** (`pagead`, `doubleclick`...) và **không ẩn CSS container mồi** (`#player-ads`...) để hạn chế tối đa cảnh báo trình chặn quảng cáo của YouTube.
- Tắt thông báo *"Bạn đang gặp sự cố gây gián đoạn?"* (SABR snackbar) mà vẫn giữ nguyên toàn bộ thông báo hợp lệ của YouTube (*Đã sao chép liên kết*, *Đã lưu vào danh sách phát*...).
- Giữ logo **Premium VN** chuẩn tỉ lệ desktop (có công tắc bật/tắt).

### 2. Ambilight Pro — Đồng bộ ánh sáng theo từng khung hình video (Real-time)
- Hắt ánh sáng nền toàn trang YouTube trực tiếp theo từng khung hình video bằng GPU canvas siêu nhẹ (~30fps, chỉ đọc khung hình, tuyệt đối không chỉnh sửa trình phát `#movie_player`).
- **Tự động nhuộm màu giao diện (Adaptive UI Accent)**: đồng bộ sắc màu chủ đạo lên viền thanh tìm kiếm, chip lọc đang chọn, thanh cuộn, danh sách phát và viền thẻ video khi rê chuột.
- **Hạt ánh sáng phản hồi theo video (Reactive Particles)** & **Chế độ Rạp chiếu phim (Cinema Focus)**: làm dịu phần phụ khi video đang chạy, rê chuột vào hoặc tạm dừng sẽ sáng rõ trở lại ngay lập tức.
- **Phím tắt `G`**: bật/tắt nhanh Ambilight Pro ở bất kỳ trang YouTube nào (tự bỏ qua khi đang gõ chữ trong ô tìm kiếm hoặc bình luận).
- **Tự ngủ thông minh (Smart Sleep)**: tự dừng vòng lặp khi tạm dừng video, chuyển tab khác hoặc vào chế độ toàn màn hình để tiết kiệm GPU/pin.

### 3. Background Studio — Đổi không gian & Khung Ngày Lễ 100% Offline
Hơn **18 chủ đề** độ phân giải vector sắc nét (`1920×1080` SVG) kèm hiệu ứng động nhẹ 60fps:
- **Vũ trụ & Thiên nhiên**: Vũ trụ Tinh vân, Trái Đất từ quỹ đạo, Đêm trăng & Cực quang, Rừng thông sương sớm, Núi non hoàng hôn, Đại dương sâu, Rừng trúc thanh tĩnh.
- **4 Mùa sống động**: Mùa Xuân *(hoa đào nở & cánh hoa bay)*, Mùa Hè *(tia nắng vàng & hạt sáng)*, Mùa Thu *(luồng gió & lá phong rơi)*, Mùa Đông *(bông tuyết 6 cánh)*.
- **6 Khung Ngày Lễ**: Tết Nguyên Đán *(đèn lồng đung đưa & pháo hoa)*, Giáng Sinh *(dây thông, đèn ấm & tuyết rơi)*, Halloween, Valentine, Trung Thu, Tết Thiếu Nhi.
- **Ảnh nền cá nhân**: tải ảnh riêng từ máy (JPG/PNG/WebP), tự tối ưu dung lượng cục bộ.
- **Tương thích hoàn hảo cả YouTube Light Mode lẫn Dark Mode**: tự đồng bộ bảng màu chữ/icon sáng nét trên Header, Thanh tìm kiếm & Gợi ý tìm kiếm, Sidebar, Menu Thông báo, Menu Tài khoản, Mô tả, Bình luận, **Trò chuyện trực tiếp (Live Chat + Tóm tắt cuộc trò chuyện + tin nhắn ghim)**, Danh sách phát, Hộp thoại Chia sẻ và Miniplayer. Khi tắt nền về **Mặc định**, giao diện trở về nguyên bản ngay lập tức không cần tải lại trang.

### 4. Tập trung, Tiện ích nhanh & Giao diện Popup Glassmorphism
- **Focus Mode**: công tắc ẩn riêng lẻ phần Bình luận, cột Video đề xuất, kệ Shorts, nút Tạo/Upload, tab Samples (YouTube Music), nút phụ dưới video và tắt xem trước khi rê chuột vào thumbnail.
- **Theater Mode mặc định**: tự mở trình phát ở chế độ rạp phim khi vào trang `/watch`.
- **Phụ đề dịch tự động (`@Enhance`)**: tự chọn và dịch phụ đề sang tiếng Việt, Anh, Nhật, Hàn, Trung, Đức, Pháp, Nga...
- **Công cụ nhanh ngay trong Popup**:
  - **Sao chép link tại mốc thời gian hiện tại** (`youtu.be/<id>?t=<giây>`).
  - **Chụp ảnh khung hình (Screenshot PNG)** từ video đang xem khi người dùng chủ động bấm nút.
  - **Hẹn giờ ngủ (Sleep Timer)**: `15p` / `30p` / `60p` tự tạm dừng video khi hết giờ, có đếm ngược trực tiếp.
- **Giao diện Popup 3 tab** (`Chính` | `Tiện ích` | `Giao diện`) hiệu ứng kính mờ **5 chủ đề** (*Aurora, Xuân, Hạ, Thu, Đông*), công tắc giảm hiệu ứng tiết kiệm pin, thống kê lượt lọc **Hôm nay / Tổng cộng** và **Xuất / Nhập cấu hình JSON**.

---

## Hướng dẫn cài đặt (Chrome / Edge / Cốc Cốc / Brave)

### Bước 1: Tải và giải nén
1. Nhấn trực tiếp vào link tải nhanh: [**`ytb-premium-release-v1.8.6.zip`**](https://github.com/hieu999abc/Youtube/releases/latest/download/ytb-premium-release-v1.8.6.zip) để tải ngay về máy *(hoặc mở tệp [`ytb-premium-release-v1.8.6.zip`](./ytb-premium-release-v1.8.6.zip) ở danh sách tệp phía trên rồi nhấn **Download raw file**)*.
2. Giải nén tệp `.zip` ra một thư mục cố định trên máy (ví dụ: `D:\Extensions\ytb-premium-v1.8.6`).
   > **Quan trọng:** Không xóa hoặc di chuyển thư mục này sau khi cài, vì trình duyệt đọc trực tiếp tiện ích từ thư mục đó.

### Bước 2: Nạp tiện ích vào trình duyệt
1. Mở trình duyệt và nhập địa chỉ sau vào thanh URL rồi nhấn **Enter**:
   - **Chrome / Cốc Cốc**: `chrome://extensions`
   - **Microsoft Edge**: `edge://extensions`
   - **Brave**: `brave://extensions`
2. Bật công tắc **Chế độ dành cho nhà phát triển (Developer mode)** ở góc trên bên phải (hoặc cột trái trên Edge).
3. Nhấn nút **Tải tiện ích đã giải nén (Load unpacked)**.
4. Chọn đúng thư mục vừa giải nén (bên trong có chứa tệp `manifest.json`).

### Bước 3: Sử dụng
1. Ghim biểu tượng **YTB Premium** lên thanh công cụ trình duyệt để mở Popup tùy chỉnh nhanh.
2. Mở hoặc bấm **F5** tải lại tab `youtube.com` / `music.youtube.com` là hoàn tất.

---

## Hướng dẫn cập nhật từ phiên bản cũ

1. Vào `chrome://extensions` và nhấn **Xóa (Remove)** ở phiên bản cũ (ví dụ `v1.3.0` – `v1.8.5`).
2. Giải nén file **`ytb-premium-release-v1.8.6.zip`** vào thư mục mới và chọn **Tải tiện ích đã giải nén (Load unpacked)** như hướng dẫn trên.
3. Nhấn **F5** tải lại tất cả các tab YouTube đang mở.

---

## Lưu ý để hoạt động ổn định nhất

- **Tắt các trình chặn quảng cáo khác riêng trên `youtube.com`** (uBlock Origin, AdBlock, Brave Shields, tiện ích chặn quảng cáo tích hợp của Cốc Cốc/Opera...) để tránh xung đột gây chậm hoặc hiện cảnh báo YouTube.
- Nếu trước đó tài khoản/trình duyệt từng bị cảnh báo do tiện ích chặn quảng cáo cũ, hãy xóa dữ liệu trang riêng của `youtube.com` *(nhấn biểu tượng ổ khóa/cài đặt cạnh thanh địa chỉ → Cookie và dữ liệu trang web → Xóa)* rồi tải lại trang.
- Ở một số video hoặc danh sách phát Mix có chèn quảng cáo đầu video trên luồng SABR, máy chủ YouTube có thể giữ luồng khoảng 4–8 giây đầu trước khi phát video chính (không hiện quảng cáo và không hiện cảnh báo gián đoạn).

---

## Quyền hạn & Riêng tư

- Tiện ích chỉ sử dụng **2 quyền tối thiểu** của Manifest V3:
  - `storage`: lưu tùy chọn giao diện, cấu hình, hẹn giờ ngủ và ảnh nền tùy chỉnh cục bộ trên trình duyệt của bạn.
  - `activeTab`: chỉ tương tác với tab YouTube đang mở khi bạn chủ động bấm nút trong Popup (chụp ảnh khung hình, sao chép link mốc thời gian, tải lại tab).
- **Không thu thập dữ liệu người dùng, không kết nối máy chủ ngoài, 100% hoạt động cục bộ.**

---

## Nhật ký cập nhật gần đây

- **`v1.8.6`**: Đồng bộ kính tối và độ tương phản chuẩn cho toàn bộ khung **Trò chuyện trực tiếp (Live Chat `iframe#chatframe`)** trên livestream — sửa dứt điểm lỗi chữ tin nhắn trắng trên nền trắng, banner "Chế độ chỉ dành cho người đăng ký", hộp "Tóm tắt cuộc trò chuyện", huy hiệu chủ kênh ghim và thanh nhập chat; tự hoàn nguyên nguyên bản khi tắt nền không cần F5.
- **`v1.8.5`**: Tắt triệt để thông báo *"Bạn đang gặp sự cố gây gián đoạn?"* (SABR UMP Part 67) qua cờ `ytcfg` mà vẫn giữ nguyên các thông báo hợp lệ của YouTube.
- **`v1.8.4`**: Đồng bộ tự động bảng token màu tối sống của YouTube khi bật nền tùy chỉnh trên Light Mode (sửa rõ nét 100% Menu Thông báo, Menu Tài khoản, Mô tả, Bình luận, nút Thích, nút Đăng ký, Chia sẻ, Tìm kiếm) và hoàn nguyên nguyên bản tức thì khi tắt nền không cần F5.
- **`v1.8.3`**: Tinh chỉnh độ tương phản thanh tìm kiếm, hộp gợi ý tìm kiếm (bỏ dải mờ trắng đáy), Header, Sidebar và Miniplayer trên Light Mode.
- **`v1.8.2`**: Nâng cấp vòng lặp Ambilight Pro 30fps GPU tự hồi phục, tách khỏi cài đặt giảm chuyển động hệ điều hành Windows để không bao giờ đứng hình sau cảnh đầu.
- **`v1.8.0 – v1.8.1`**: Ra mắt **Ambilight Pro** thời gian thực kèm phím tắt `G`, Danh sách phát kính mờ và khung đọc Mô tả / Bình luận chuẩn tương phản.
- **`v1.7.5`**: Khắc phục triệt để lỗi phát `282054944` trên desktop YouTube 2026.

---

*Bản phát hành cá nhân hóa — **Đặng Trung Hiếu***
