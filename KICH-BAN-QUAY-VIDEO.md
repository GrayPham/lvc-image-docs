# Kịch bản quay video hướng dẫn LVC Image Gen

25 video cho trang [imagedocs.lvcmedia.vn](https://imagedocs.lvcmedia.vn). Mỗi video gắn với một **mã** trong `src/data/videos.ts`.

**Yêu cầu chung: video phải giải thích TỪNG nút, từng ô, từng lựa chọn** — nó làm gì, khi nào dùng, mặc định là gì, bẫy nào hay gặp — và **bấm thử cho thấy tác dụng**, rồi mới làm một ví dụ trọn vẹn. Không dừng ở mức "bấm vậy là chạy được". Chữ trên nút trong kịch bản lấy đúng từ mã nguồn bản 1.1.68.

Quay xong, dán link YouTube vào bảng theo dõi ở cuối file (hoặc ô Link YouTube trên trang artifact) rồi gửi lại. Link sẽ được nhúng đúng chỗ trên web.

---

## 0. Đọc trước khi quay

### 0.1 Quay trên bản 1.1.68

Quay mọi video trên **bản 1.1.68**. Trang web đã viết theo chữ của 1.1.68. Bản 1.1.62 → 1.1.68 đổi những chữ sau (quay bản cũ là lệch web):

| Chỗ | Bản 1.1.62 | Bản 1.1.68 (khớp web) |
| --- | --- | --- |
| Ô **🖼️ Model** (tab Tạo Image) và **🖼️ Model Ảnh** (tab Thay Thế) | Banana 2 | **Banana 2.1** (vẫn là lựa chọn đầu tiên, mặc định) |
| Danh sách model tab Phụ đề/âm thanh → Video | Banana2 | **Banana 2.1** |
| Ô proxy ở khung ⚙️ Cài đặt, tab Tạo Image | 🌐 Sử dụng Proxy | **🌐 Lấy proxy ngẫu nhiên từ kho**, bên cạnh có chữ đếm `(N proxy)` / `(a/b sẵn sàng)` / `(kho trống)` và nút **Kho proxy…** |
| Tab Cài Đặt, thẻ ④ | Nhãn *Proxy dùng chung cho bể trình duyệt* + ô dán danh sách proxy | Nhãn **Kho proxy dùng chung** + nút **Mở kho proxy…** (ô dán cũ đã ẩn; proxy cũ tự chuyển vào kho) |
| Tab Muse AI, rê chuột cột Proxy | *(chuột phải → 🛡 Sửa proxy… để đổi)* | *(chuột phải → 🛡 Đổi proxy… để đổi)* |
| Tab Muse AI, sau khi đóng cửa sổ mở bằng nút ▶ | Nhật ký *🦊 Đã đóng Firefox … bấm 🔄 để cập nhật*, trạng thái **không** đổi | Nhật ký *🔄 Kiểm tra phiên Muse sau khi đóng cửa sổ…*, rồi trạng thái **tự đổi** (vd. ✅ Hoạt động) |
| Khung 📋 Log tab Tạo Image khi bật 🧽 Gỡ logo | *⚠️ Lượt này chỉ có N ảnh nên chưa đủ mẫu… ẢNH VẪN CÒN LOGO* | Không còn câu này. Thay bằng *🧽 Đã gỡ logo khỏi N ảnh (kiểm từng ảnh)* hoặc *✅ Không thấy logo trên N ảnh — không đụng vào ảnh nào* |
| Hộp **🎉 Có gì mới?** | *v1.1.62 - Không Còn Chrome Thừa Khi Chạy Hàng Đợi, Cài Đặt Lưu Chắc Hơn* | *v1.1.68 - Gỡ Logo Gemini Bắt Được Cả Ngôi Sao Lệch Góc* |
| Ô số ảnh vẽ cùng lúc ở trang chi tiết Phụ đề/âm thanh → Video, thẻ 3 | Luồng | **Luồng / tài khoản** |

So với 1.1.62, bản 1.1.68 còn có thêm các ô, nút mới (giải thích trong kịch bản từng video): ô **📐 Dọc/ngang tự theo video nguồn (Shorts → dọc, video thường → ngang)**, hàng **✂️ Chỉ lấy một đoạn**, ô **🌐 Lấy proxy ngẫu nhiên từ kho**, khối **📦 Đóng gói để đăng**, ô **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy**, nút **🎨 Trích từ video** (hộp Thêm nhanh và hộp Cài đặt cho kịch bản đã chọn).

Bản 1.1.67 → 1.1.68 chỉ sửa cách gỡ logo bên trong (ngôi sao lệch góc trên ảnh ngang giờ được gỡ). Chữ trên giao diện không đổi, trừ tiêu đề hộp **🎉 Có gì mới?**: *v1.1.68 - Gỡ Logo Gemini Bắt Được Cả Ngôi Sao Lệch Góc*.

Riêng bản 1.1.66 → 1.1.67 sửa hai nút và đổi chữ gợi ý ở các chỗ sau. Quay trên 1.1.66 là lệch web đúng ở các chỗ này:

| Chỗ | Bản 1.1.66 | Bản 1.1.67 (khớp web) |
| --- | --- | --- |
| Tab Kịch Bản → Video, trang **1. Nhân vật/cảnh**, nút **🎨 Tạo ảnh** (và chuột phải → *🎨 Vẽ (lại) ảnh…*) | Bấm không có gì xảy ra | Vẽ ảnh tham chiếu bình thường |
| Hộp **Cài đặt cho kịch bản đã chọn** (hàng đợi Phụ đề/âm thanh → Video), nút **🎨 Trích từ video** | Bấm không có tác dụng | Bấm là mở hộp chọn file video / ảnh mẫu. Tooltip riêng: *…lưu vào kho phong cách và chọn luôn cho các kịch bản đã chọn. Bấm là mở hộp chọn file.* |
| Tooltip ô **🧽 Gỡ logo Gemini ở góc ảnh** (tab Tạo Image, Kịch Bản → Video, Phụ đề/âm thanh → Video) | *…Cần ít nhất 4 ảnh…* | *Tool kiểm TỪNG ảnh: ảnh có ngôi sao thì gỡ, kể cả khi chỉ tạo (lại) 1-2 ảnh; ảnh không có logo (ảnh Flow / Banana 2.1) giữ nguyên.* — rê chuột cho hiện được |
| Câu báo, dòng cảnh báo, tooltip Upscale / Giữ nhân vật / Giữ bối cảnh ở tab Kịch Bản → Video và Phụ đề/âm thanh → Video | *Banana2 / BananaPro / BananaLite* | *Banana 2.1 / BananaPro / BananaLite* |
| Tooltip ô **🖼️ Model** (tab Tạo Image) và **🖼️ Model Ảnh** (tab Thay Thế) | Có dòng *• Banana: Phiên bản cũ, KHÔNG hỗ trợ upscale* | Không còn dòng này |
| Tooltip ô **🔍 Tự động Upscale** (tab Tạo Image) | *• Hỗ trợ model Banana 2 và Banana Pro* | *• Hỗ trợ model Banana 2.1, Banana Pro và Banana Lite* |
| Ô **Kết quả** khi Google trả `PUBLIC_ERROR_UNUSUAL_ACTIVITY` | *Hỏng mã xác minh — bấm chạy lại task lỗi* | *Google chặn mã xác minh/IP — chạy lại task lỗi*; rê chuột đọc đủ câu (mã xác minh hỏng hoặc IP máy / proxy bị soi, đổi proxy hoặc bật Kho proxy, nghỉ 2 → 5 → 10 phút) |
| Tooltip ô **📦 Đóng gói để đăng** | *…bên trong chỉ có đúng MỘT tệp <tiêu đề>.mp4…* | *…bên trong có <tiêu đề>.mp4, thumbnail.jpg và metadata.md (tiêu đề, mô tả, hashtag, tag, bình luận ghim) — mở là đăng.* |
| Tooltip ô **🌐 Lấy proxy ngẫu nhiên từ kho** | *…Tài khoản đã gán proxy riêng vẫn giữ proxy của nó.* | *…Tài khoản đã gán proxy riêng dùng proxy của nó trước; proxy đó bị Google báo bất thường thì tài khoản chuyển sang proxy trong kho tới hết lượt chạy (proxy đã gán không bị xoá).* |
| Hộp **🎉 Có gì mới?** | *v1.1.66 - Sửa Lỗi Tab Muse Và Phân Cảnh Gemini* | *v1.1.67 - Sửa Nút Vẽ Ảnh Nhân Vật Tab Kịch Bản, Chữ Gợi Ý Đúng Bản Mới* |

Video **3 · Cập nhật tool** cần một bản **cũ** để quay cảnh tool báo có bản mới. Giải nén gói `release/LVC_Image_Gen_v1.1.67` (có sẵn trong repo, đủ `lvc_image_update.exe` và `data\certifi\cacert.pem`) ra một thư mục riêng, mở lên là tool mời cập nhật lên 1.1.68. **Chỉ quay được sau khi bản 1.1.68 đã phát hành lên máy chủ cập nhật** — trước đó nút Cập nhật của 1.1.67 sẽ báo *✅ Đã cập nhật*.

### 0.2 Những thứ không được lộ trong video

YouTube công khai thì ai cũng xem được, và tua chậm từng khung hình. Trước khi quay:

- [ ] Dùng **tài khoản demo** (Google, Muse, ChatGPT) tạo riêng để quay, không dùng tài khoản đang chạy thật.
- [ ] Tab **Tài Khoản → ⚙️ Cài đặt**: **tắt** *Hiện mật khẩu trong bảng*, tắt các cột Cookie, 2FA, Mail khôi phục.
- [ ] Không mở hộp **Chi tiết tài khoản** (nhấp đúp dòng): hộp này hiện mật khẩu và mã 2FA.
- [ ] License key, khoá API, khoá MCP, cookie, trang session ChatGPT: **làm mờ khi dựng**, hoặc quay xong thì huỷ / tạo khoá mới.
- [ ] Ẩn thanh dấu trang, tab khác của trình duyệt, khay thông báo Windows (Zalo, Telegram…).
- [ ] Không quay thư mục `data\`, `profiles\`, `profiles_firefox\`, `ytdlp_cookie_pool\` hay file `app_data.json`, `proxy_pool.json` ở chế độ mở nội dung (không mở bằng trình soạn thảo, không bật khung xem trước của Explorer).
- [ ] **Proxy**: chỉ dùng proxy **mua riêng để quay**, quay xong huỷ hoặc đổi mật khẩu. Ô dán của hộp **🌐 Kho proxy** hiện **rõ mật khẩu** → làm mờ cả ô mỗi khi có chữ. Cột **Proxy** trong bảng kho chỉ hiện `ip:port (user)` nhưng vẫn lộ IP và user → làm mờ cả cột.
- [ ] **IP**: làm mờ cột **IP ra** của hộp Kho proxy, phần IP trong các dòng Nhật ký `🌐 … đi qua proxy kho …`, `IP … → đổi sang …`, `🌐 Kho proxy: …` (dòng nào không có IP thì để), câu *proxy … đi được — IP ra ngoài: …*. IP máy thật của bạn cũng không để lộ.
- [ ] **Cookie YouTube**: không mở tệp trong thư mục `ytdlp_cookie_pool`. Thư mục mở bằng **📂 Mở thư mục** (hộp Kho cookie YouTube) chỉ quay lướt tên tệp; tên tệp là tên hồ sơ, là email thật thì làm mờ.
- [ ] **Email**: dù là tài khoản demo vẫn làm mờ cột **Email**, cột **Tài khoản (hồ sơ)** của hộp Kho cookie YouTube và tên tài khoản trong Nhật ký.
- [ ] **Đường dẫn và gói đăng**: thư mục xuất của khối Đóng gói để đăng và file `metadata.md` có thể lộ tên người dùng Windows (đường dẫn) và link nguồn (dòng `Source:`) → làm mờ.
- [ ] Proxy đọc trong lời đọc và chữ dựng trên màn hình chỉ dùng dạng giả `1.2.3.4:8080`, `1.2.3.4:8080:user:pass`.

### 0.3 Thiết lập quay chung

| Mục | Đề xuất |
| --- | --- |
| Độ phân giải | 1920×1080, 30 fps. Phần mềm: OBS Studio (miễn phí). |
| Cửa sổ tool | Phóng to toàn màn hình. Windows để Scale 125% cho chữ đủ to. |
| Chuột | Bật hiệu ứng vòng tròn khi bấm (OBS plugin hoặc PowerToys → Mouse Highlighter). |
| Giọng đọc | Thu riêng hoặc thu cùng lúc, micro cài áo là đủ. Đọc chậm, dừng một nhịp sau mỗi lần bấm. |
| Độ dài | Theo từng kịch bản, 5–28 phút. Video nào cũng **chia chương**: dán dòng *Mốc chương* của kịch bản vào mô tả YouTube (sửa lại giờ thật sau khi dựng) để khách tua tới đúng nút cần xem. |
| Chế độ YouTube | **Công khai** hoặc **Không công khai** đều nhúng được. **Riêng tư** thì không. |
| Tên video | `LVC Image Gen – <tiêu đề trong bảng>`, ví dụ *LVC Image Gen – Cài đặt tool lần đầu*. |
| Mô tả YouTube | Một câu nói video làm gì + link trang hướng dẫn tương ứng trên web + mốc thời gian các bước. |

### 0.4 Khung chung của mọi video

Mọi video đi theo đúng một nhịp, khách xem quen sẽ biết chỗ cần tua tới:

1. **Mở (5–10 giây)**: cho xem **kết quả cuối** trước (ảnh, video đã làm xong), đọc một câu "Video này hướng dẫn…".
2. **Chuẩn bị (10–20 giây)**: cần có gì trước khi làm.
3. **Giải thích từng nút, theo vùng giao diện**: đi từ trên xuống, trái sang phải. Mỗi nút/ô: chỉ chuột vào → nói nó làm gì, khi nào dùng, mặc định → **bấm thử** để khách thấy kết quả → nói bẫy hay gặp (nếu có). Combo thì mở ra đọc hết các lựa chọn.
4. **Làm thật từ đầu đến cuối**: một ví dụ hoàn chỉnh, tua nhanh đoạn chờ, zoom vào chỗ báo thành công.
5. **Lỗi hay gặp**: câu báo lỗi đúng như tool hiện, và cách xử lý.
6. **Kết (5 giây)**: "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media."

Lời đọc trong các kịch bản dưới đây là **gợi ý**. Đọc theo giọng tự nhiên của bạn, chỉ cần giữ đúng chữ trên nút.

### 0.5 Tài nguyên dùng chung, chuẩn bị một lần

| Thứ | Dùng cho video |
| --- | --- |
| Thư mục cài sạch `LVC_Image_Gen_v1.1.68.rar` (lấy ở `release/LVC_Image_Gen_v1.1.68.rar`) | V1 |
| Một thư mục giải nén từ gói `release/LVC_Image_Gen_v1.1.66` | V3 |
| 2–3 tài khoản Google demo có mật khẩu + khoá 2FA | V6, V7, V8, V9 |
| File danh sách 3 tài khoản demo cho thêm hàng loạt | V9 |
| 1 tài khoản Muse AI demo, 1 tài khoản ChatGPT demo | V10, V11 |
| Tệp `muse_hang_loat.txt` có dòng dạng `email\|mật khẩu\|mã mời\|cookie` | V10 |
| 10 prompt tiếng Anh ngắn cùng một chủ đề, có nhắc tên nhân vật | V12 |
| 2–3 ảnh nhân vật đặt tên theo nhân vật (`Mimi.png`, `Bao.png`) | V12, V17 |
| Thư mục 8–10 ảnh có cùng một nhân vật, và 1 ảnh nhân vật mới | V13 |
| 1–2 proxy demo **trong Kho proxy** (thêm qua Cài Đặt → **Mở kho proxy…**) | V12, V13 |
| File `.srt` ngắn 1–2 phút, và một link YouTube ngắn (video của LVC) | V4, V14 |
| `video_dai.mp4`: một video của LVC dài khoảng 10 phút (để quay hàng ✂️ Chỉ lấy một đoạn) | V14 |
| Thư mục 3 video ngắn | V15 |
| Hai dạng link của cùng một video YouTube (`watch?v=…` và `youtu.be/…`) + một link Shorts | V15, V25 |
| Thư mục rỗng `D:\LVC_Demo\DangBai\` (thư mục xuất) + kênh YouTube demo mở sẵn YouTube Studio | V25 |
| Một câu ý tưởng truyện | V16 |
| Thư mục ảnh `001.png`, `002.png`… + file tiếng + file `.srt` | V18 |
| CapCut đã cài và đã tạo ít nhất một dự án | V14, V18 |
| 4 proxy mua riêng để quay (2 dạng `ip:port`, 2 dạng `ip:port:user:pass`), quay xong huỷ hoặc đổi mật khẩu | V23 (dùng lại cho V19, V20, V24) |
| Claude Desktop hoặc Cursor đã cài | V22 |

---

## 1. Lộ trình quay

Quay theo **đợt**. Video nào xong thì đăng và gửi link luôn để web có video dần, không đợi đủ 25 cái.

Tổng thời lượng sau dựng khoảng **4,5–5 giờ** (25 video, 5–28 phút mỗi video). Mỗi video nên dành một buổi quay riêng: quay theo chương, chương nào hỏng quay lại chương đó.

### Đợt 1: khách mới cần ngay (8 video)

Quay theo đúng thứ tự dưới đây, liền một buổi: máy sạch → cài → đăng nhập → có tài khoản → làm ra sản phẩm.

| Thứ tự quay | Kịch bản | Mã | Video |
| --- | --- | --- | --- |
| 1 | V1 | `install` | Cài đặt tool lần đầu |
| 2 | V2 | `license-login` | Đăng nhập và kích hoạt bản quyền |
| 3 | V7 | `accounts-google-auto` | Thêm tài khoản Google tự động |
| 4 | V12 | `create-image` | Tạo ảnh hàng loạt |
| 5 | V14 | `video-from-subtitle` | Làm video từ phụ đề, âm thanh hoặc link |
| 6 | V25 | `publish-package` | Video đóng gói sẵn để đăng: thumbnail, tiêu đề, mô tả |
| 7 | V4 | `quick-start` | Làm video đầu tiên trong 10 phút |
| 8 | V5 | `intro` | Giới thiệu LVC Image Gen (dựng **cuối cùng** từ cảnh đẹp của các video khác) |

### Đợt 2: tài khoản và làm video nâng cao (10 video)

| Thứ tự quay | Kịch bản | Mã | Video |
| --- | --- | --- | --- |
| 9 | V6 | `accounts-overview` | Quản lý tài khoản: bật, tắt, kiểm tra |
| 10 | V23 | `proxy-pool` | Kho proxy: mỗi tài khoản một IP, chạy không bị chặn |
| 11 | V8 | `accounts-google-manual` | Thêm tài khoản Google thủ công |
| 12 | V9 | `accounts-google-bulk` | Thêm tài khoản Google hàng loạt |
| 13 | V10 | `accounts-muse` | Thêm tài khoản Muse AI |
| 14 | V11 | `accounts-chatgpt` | Thêm tài khoản ChatGPT |
| 15 | V17 | `cast-page` | Nhân vật & bối cảnh: giữ nhân vật nhất quán |
| 16 | V24 | `youtube-cookie-pool` | Kho cookie YouTube: hết lỗi Sign in to confirm you're not a bot |
| 17 | V15 | `video-queue` | Hàng đợi: làm nhiều video qua đêm |
| 18 | V16 | `video-from-script` | Làm video từ ý tưởng hoặc truyện |

Video giới thiệu (V5) dùng cảnh của V15, V16, V17 và V23 (Kho proxy). Nếu muốn có V5 ngay ở đợt 1, dựng tạm từ cảnh của đợt 1, sang đợt 2 thì dựng lại.

### Đợt 3: công cụ và hỗ trợ (7 video)

| Thứ tự quay | Kịch bản | Mã | Video |
| --- | --- | --- | --- |
| 19 | V13 | `replace-character` | Thay thế nhân vật trong ảnh |
| 20 | V18 | `auto-cap` | Auto Cap: ghép dự án CapCut |
| 21 | V19 | `settings` | Tab Cài Đặt |
| 22 | V20 | `troubleshooting` | Tự xử lý các lỗi thường gặp |
| 23 | V21 | `api-server` | Bật API Server và gọi API |
| 24 | V22 | `ai-assistant` | Cho Claude, Cursor điều khiển tool |
| 25 | V3 | `update` | Cập nhật tool: mở bản 1.1.67 cũ, quay cảnh nó mời lên 1.1.68 |

---

## 2. Kịch bản từng video

Ký hiệu trong bảng: **Màn hình** là thứ đang quay và bấm vào, **Lời đọc** là câu nói gợi ý. Mỗi kịch bản chia chương theo vùng giao diện.

---

### V1 · `install` · Cài đặt tool lần đầu

- **Trang web**: Bắt đầu → Cài đặt tool
- **Độ dài**: khoảng 7–8 phút (chia 8 chương)
- **Chuẩn bị**:
  - Máy Windows 10/11 64-bit **sạch**: chưa từng chạy LVC Image Gen, chưa có thư mục `%LOCALAPPDATA%\LVC_Image_Gen`. Ổ `D:` trống chỗ.
  - File `LVC_Image_Gen_v1.1.68.rar` (bộ cài đầy đủ) nằm trong thư mục **Tải về**. Biết sẵn mật khẩu giải nén (nếu gói có đặt mật khẩu) — **không** đọc mật khẩu thành tiếng, không quay ô gõ mật khẩu.
  - Google Chrome đã cài sẵn (để quay câu "máy cần Chrome").
  - Một bản sao thứ hai của thư mục tool đã giải nén ở `D:\LVC_Demo_Loi\` để quay chương lỗi (đổi tên file trong bản sao này, không đụng bản chính).
  - Tài khoản tool demo và license key demo cho đoạn cuối (chỉ quay tới cửa sổ đăng nhập, không gõ).
  - **Bảo mật**: không mở thư mục `data\`, `profiles\`, `profiles_firefox\` hay file `app_data.json` ở chế độ xem nội dung. Đường dẫn có tên người dùng Windows (ví dụ `C:\Users\<tên>\…`) thì làm mờ khi dựng. Ẩn khay thông báo Windows.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Máy cần có · 01:15 Giải nén đúng cách · 02:20 Các file trong bộ cài · 04:20 Chạy lần đầu và thư mục tool tự tạo · 05:25 Mở hai bản cùng lúc · 06:10 Làm thật từ đầu đến cuối · 07:10 Lỗi hay gặp · 07:55 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ **LVC Image Gen - Đăng Nhập** vừa hiện ra trên máy sạch, góc dưới header ghi **Phiên bản 1.1.68**. | "Đây là cửa sổ đăng nhập của LVC Image Gen, hiện ra trên một máy vừa cài xong. Video này đi qua từng bước để bạn có được màn hình này, và giải thích từng file trong bộ cài." |

#### Chương 1 · Máy cần có

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cài đặt Windows → Hệ thống → Giới thiệu, khoanh dòng *64-bit operating system*. | "Máy cần Windows 10 trở lên, bản 64-bit. Xem ở Cài đặt, Hệ thống, Giới thiệu." |
| 2 | Biểu tượng mạng ở thanh tác vụ, đang có Internet. | "Cần mạng Internet. Mỗi lần mở, tool kiểm tra bản quyền với máy chủ. Mất mạng là không vào được tool." |
| 3 | File Explorer → This PC, chỉ dung lượng trống ổ C. | "Ổ C nên còn trống vài GB. Mỗi phiên bản tool tự bung khoảng bảy trăm MB vào ổ C để mở cho nhanh, và tự dọn bản cũ sau khi cập nhật." |
| 4 | Biểu tượng Google Chrome trên màn hình. | "Nếu tài khoản Google của bạn chạy bằng Chrome thì máy cần Google Chrome. Tool tự tải phần điều khiển Chrome khớp phiên bản. Không có Chrome thì dùng Firefox đi kèm tool." |
| 5 | Trình quản lý thiết bị → Display adapters (có hoặc không có NVIDIA). | "Card NVIDIA không bắt buộc. Có card thì bước tách sub nhanh hơn, không có thì tool tách bằng CPU." |

#### Chương 2 · Giải nén đúng cách

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thư mục Tải về, chỉ file `LVC_Image_Gen_v1.1.68.rar`. | "Đây là bộ cài đầy đủ, một file rar duy nhất." |
| 2 | Chuột phải file → *Extract files…* → chọn `D:\`. Nếu WinRAR hỏi mật khẩu, **cắt cảnh** lúc gõ. | "Chuột phải, chọn giải nén, chọn một chỗ cố định, ví dụ ổ D. Nếu WinRAR hỏi mật khẩu, nhập mật khẩu LVC Media gửi kèm." |
| 3 | Thanh tiến độ WinRAR (tua nhanh), xong mở `D:\LVC_Image_Gen_v1.1.68`. | "Giải nén cả thư mục, đừng chỉ kéo riêng file exe ra." |
| 4 | Mở lại file `.rar` trong WinRAR, nhấp đúp `LVC Image Gen.exe` **bên trong** cửa sổ WinRAR; khi dựng chèn dấu gạch chéo đỏ. Đóng ngay, không chạy tiếp. | "Sai lầm hay gặp: chạy tool thẳng trong cửa sổ WinRAR, hoặc chép riêng file exe ra màn hình. Tool tìm ffmpeg, Firefox, extension ở ngay cạnh file exe, nên chạy chỗ khác là thiếu hết." |
| 5 | Chuột phải `LVC Image Gen.exe` → *Send to → Desktop (create shortcut)*. Lối tắt hiện ra ngoài màn hình. | "Muốn mở nhanh từ màn hình, tạo lối tắt bằng Send to, Desktop. Lối tắt thì được, chép file exe thì không." |
| 6 | (Sau chương 4, khi tool đang mở) chuột phải biểu tượng tool trên thanh tác vụ → *Pin to taskbar*. | "Ghim tool lên thanh tác vụ cũng được. Từ bản 1.1.64, mở từ biểu tượng ghim thì tool tự chuyển sang đúng file trong thư mục cài, nên nút Cập nhật không còn báo không tìm thấy file cập nhật." |

#### Chương 3 · Các file trong bộ cài

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột lên `LVC Image Gen.exe`. | "LVC Image Gen chấm exe là chương trình chính. Nhấp đúp file này để mở tool." |
| 2 | Rê chuột lên `lvc_image_update.exe`. | "lvc image update là trình cập nhật. Nó tự chạy khi bạn đồng ý lên bản mới. Thiếu file này thì cập nhật báo không tìm thấy file cập nhật." |
| 3 | Rê chuột lên `ffmpeg.exe`, `ffprobe.exe`. | "ffmpeg và ffprobe là hai file bắt buộc: tách tiếng khỏi video, đo thời lượng, ghép ảnh thành video." |
| 4 | Rê chuột lên `yt-dlp.exe`. | "yt-dlp dùng để tải video từ link YouTube, TikTok. Thiếu nó thì ô dán link bị khoá." |
| 5 | Rê chuột lên `transcribe_worker.exe`. | "transcribe worker chạy bước tách sub, tức nghe tiếng ra phụ đề, trong một tiến trình riêng để tool chính không bị văng. Thiếu file này thì tool báo bản này chưa có phần tách sub. Các bước khác vẫn chạy." |
| 6 | Mở thư mục `cuda`, chuột phải → Properties cho thấy khoảng 560 MB. Đóng lại, **không xoá** khi quay. | "Thư mục cuda khoảng năm trăm sáu mươi MB, chỉ dùng cho card NVIDIA. Máy không có card NVIDIA thì xoá đi cho nhẹ, tool tự chuyển sang CPU." |
| 7 | Mở `data\` → chỉ hai thư mục `certifi` và `firefox-portable` (bộ cài mới chỉ có hai thư mục này). | "Trong data có certifi, là bộ chứng chỉ để cập nhật an toàn, bắt buộc phải có. Và firefox portable, là Firefox đi kèm cho tài khoản chạy bằng Firefox." |
| 8 | Rê chuột lên `.camoufox_runtime`. | "Thư mục chấm camoufox runtime là trình duyệt riêng cho tài khoản Muse AI. Thiếu nó thì lần đầu dùng Muse, tool phải tải khoảng bốn trăm bảy mươi MB." |
| 9 | Mở `extension\`, chỉ `Lvc_image_helper.xpi`, `chrome\`, `CACH_CAI.txt`. | "Thư mục extension là tiện ích LVC Image Helper cho Chrome và Firefox. Bình thường tool tự cài. File cách cài hướng dẫn cài bằng tay khi cần." |
| 10 | Rê chuột lên `browser133`, `HUONG_DAN.txt`, `logo.ico`. | "Các mục còn lại đi kèm bộ cài, cứ để nguyên." |

#### Chương 4 · Chạy lần đầu và thư mục tool tự tạo

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhấp đúp `LVC Image Gen.exe`. Màn hình xanh **LVC Image Gen — Đang khởi động...** hiện ra (giữ nguyên, không tua). | "Nhấp đúp để chạy. Màn hình xanh này là tool đang khởi động. Lần đầu lâu hơn vì tool bung chương trình vào ổ C." |
| 2 | Cửa sổ **LVC Image Gen - Đăng Nhập** hiện ra. | "Cửa sổ đăng nhập hiện ra là cài xong." |
| 3 | Quay lại thư mục tool, bấm F5, khoanh các mục mới: `data`, `profiles`, `output`, `logs`, `app_debug.log`. **Không mở** chúng. | "Tool tự tạo thêm các thư mục: data chứa phiên đăng nhập tool và license key đã lưu; profiles và profiles firefox chứa phiên đăng nhập Google của từng tài khoản; output chứa dự án và video; logs và app debug là nhật ký để gửi hỗ trợ. Khi bạn dùng kho proxy hay kho cookie YouTube, tool tạo thêm file proxy pool chấm json và thư mục ytdlp cookie pool." |
| 4 | Khung chữ đỏ dựng thêm: *Không chia sẻ data, profiles, profiles_firefox, app_data.json, proxy_pool.json, ytdlp_cookie_pool*. | "Những mục này chứa mật khẩu, phiên đăng nhập và mật khẩu proxy của bạn. Khi gửi tool cho người khác, xoá chúng trước." |
| 5 | Dán `%LOCALAPPDATA%\LVC_Image_Gen` vào thanh địa chỉ File Explorer, thấy thư mục `1.1.68`. | "Còn đây là chỗ tool bung chương trình trên ổ C. Mỗi phiên bản một thư mục, tool tự dọn bản cũ." |

#### Chương 5 · Mở hai bản cùng lúc

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Đang có cửa sổ đăng nhập mở, nhấp đúp `LVC Image Gen.exe` lần nữa. Hộp **LVC Image Gen đang mở rồi** hiện ra. Zoom vào câu *Mở thêm một bản nữa thì HAI BẢN GHI ĐÈ LÊN NHAU*. | "Lỡ mở tool lần thứ hai, hộp này hiện ra. Hai bản chạy cùng lúc sẽ ghi đè hàng đợi và cài đặt của nhau." |
| 2 | Chỉ nút **Close**, bấm. Hộp đóng, không có bản thứ hai. | "Nút Close là không mở thêm. Gần như lúc nào cũng chọn nút này, rồi chuyển sang cửa sổ đang mở." |
| 3 | Mở lại hộp lần nữa, rê chuột lên nút **Ignore** (không bấm). | "Nút Ignore chính là nút Vẫn mở mà câu trong hộp nhắc tới. Chỉ bấm khi bản kia đã treo cứng, không bấm được gì nữa." |
| 4 | Bấm Close. Mở Task Manager (Ctrl+Shift+Esc), chỉ dòng **LVC Image Gen**. | "Không thấy cửa sổ nào mà vẫn bị báo đang mở, thì mở Task Manager, chọn LVC Image Gen, End task, rồi mở lại tool." |

#### Chương 6 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tắt tool. Xoá thư mục `D:\LVC_Image_Gen_v1.1.68` vừa quay. Bắt đầu lại từ file `.rar` (một mạch, tua nhanh phần chờ). | "Giờ làm lại một lượt liền mạch." |
| 2 | Chuột phải `.rar` → giải nén ra `D:\` → mở thư mục → nhấp đúp `LVC Image Gen.exe`. | "Giải nén cả thư mục ra ổ D, mở thư mục, chạy LVC Image Gen chấm exe." |
| 3 | Màn hình xanh → cửa sổ **LVC Image Gen - Đăng Nhập**. | "Cửa sổ đăng nhập hiện ra. Vậy là xong phần cài." |

#### Chương 7 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bản sao `D:\LVC_Demo_Loi\`: đã đổi tên `ffmpeg.exe` thành `ffmpeg_.exe`. Mở tool bản sao, vào **🎞️ Phụ đề/âm thanh → Video**, chọn một file video, bấm **Bắt đầu**. Hộp **Thiếu ffmpeg** hiện *Cần ffmpeg để tách tiếng khỏi video.* | "Lỗi một: báo Thiếu ffmpeg. Thường do phần mềm diệt virus xoá, hoặc chạy exe ở chỗ khác. Đặt ffmpeg và ffprobe cạnh file exe, rồi mở lại tool." |
| 2 | Đổi tên lại cho đúng. Đổi tên `yt-dlp.exe` → mở lại tab, dòng *⚠️ Chưa có yt-dlp…* hiện, ô link bị khoá. | "Lỗi hai: ô dán link bị khoá, báo chưa có yt-dlp. Vào Cài Đặt, mục Tải video từ link, bấm Cập nhật để tool tự tải về." |
| 3 | Trang web Cài đặt tool, mục *Mở hai bản tool cùng lúc*. | "Lỗi ba: báo LVC Image Gen đang mở rồi. Chọn Close và chuyển sang cửa sổ đang mở." |
| 4 | Màn kết: logo và địa chỉ web. | "Bước tiếp theo là đăng nhập bản quyền, có ở video tiếp theo. Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V2 · `license-login` · Đăng nhập và kích hoạt bản quyền

- **Trang web**: Bắt đầu → Đăng nhập bản quyền
- **Độ dài**: khoảng 8–9 phút (chia 9 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68 vừa cài theo V1, **chưa đăng nhập lần nào** (không có phiên đã lưu).
  - Tài khoản tool demo (ví dụ `ten.demo`) và **license key demo** còn hạn, chép sẵn vào Notepad để dán. Không dùng key của khách.
  - Máy có mạng; chuẩn bị cách tắt mạng nhanh (rút cáp/tắt Wi-Fi) cho chương lỗi.
  - **Bảo mật**: làm mờ khi dựng **license key** (ô License Key, dòng *📋 Mã license* trong hộp thành công, Notepad), **tên đăng nhập tool**, dòng **Tên máy** và **Device ID** trong khung *Thông Tin Thiết Bị*, tên tài khoản ở thanh bên trái và thanh xanh dưới đáy. Mật khẩu hiện thành chấm nên không cần làm mờ, nhưng đừng quay bàn phím khi gõ.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Phần đầu cửa sổ · 00:35 Bước 1 Đăng nhập tài khoản · 02:00 Bước 2 Kích hoạt bản quyền · 03:30 Hộp Kích hoạt thành công · 04:00 Theo dõi hạn dùng · 04:45 Lần sau mở tool · 05:20 Đăng xuất · 06:15 Làm thật từ đầu đến cuối · 07:15 Lỗi hay gặp · 08:30 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ chính đã vào, zoom thanh xanh dưới đáy: **📋 Hết hạn: … (còn N ngày)** (tên tài khoản làm mờ). | "Sau video này, bạn vào được cửa sổ chính, và biết bản quyền còn bao nhiêu ngày. Mình đi qua từng ô, từng nút của cửa sổ đăng nhập." |

#### Chương 1 · Phần đầu cửa sổ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ **LVC Image Gen - Đăng Nhập**, chỉ tiêu đề **LVC Image Gen**, dòng *Công Cụ Tạo Ảnh AI Chuyên Nghiệp*. | "Lần đầu mở tool, cửa sổ đăng nhập hiện ra. Có hai bước: đăng nhập tài khoản tool, rồi kích hoạt license." |
| 2 | Zoom dòng **Phiên bản 1.1.68**. | "Dòng nhỏ này là phiên bản đang chạy. Khi nhờ hỗ trợ, gửi kèm số này." |

#### Chương 2 · Bước 1: Đăng Nhập Tài Khoản

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ tiêu đề **Bước 1: Đăng Nhập Tài Khoản**, khung **Thông Tin Tài Khoản**. | "Bước một, đăng nhập tài khoản tool." |
| 2 | Bấm **Đăng Nhập** khi cả hai ô còn trống. Dòng đỏ *❌ Vui lòng nhập đầy đủ thông tin đăng nhập!* hiện dưới nút. | "Để trống mà bấm Đăng Nhập, dòng đỏ này nhắc bạn điền đủ. Dòng trạng thái dưới nút luôn nói tool đang làm gì, nhớ đọc nó." |
| 3 | Bấm vào ô **Tên đăng nhập**, gõ tên demo (làm mờ). | "Ô Tên đăng nhập: tên tài khoản tool do LVC Media cấp. Lưu ý đây không phải email Google." |
| 4 | Bấm vào ô **Mật khẩu**, gõ mật khẩu, chữ hiện thành chấm. | "Ô Mật khẩu: mật khẩu tài khoản tool, hiện thành dấu chấm." |
| 5 | Zoom ô tích **Ghi nhớ thông tin đăng nhập** đang tích sẵn. Bỏ tích rồi tích lại. | "Ghi nhớ thông tin đăng nhập, mặc định đã tích: tool lưu tên và mật khẩu trên máy, đã mã hoá, để lần sau tự vào. Bỏ tích thì tool xoá thông tin đã lưu và lần nào cũng phải gõ lại. Máy dùng chung thì nên bỏ tích." |
| 6 | Rê chuột lên nút **Thoát** (không bấm), chèn ảnh hộp *Bạn có chắc muốn thoát khỏi ứng dụng?* | "Nút Thoát tắt tool, có hỏi lại cho chắc." |
| 7 | Đặt con trỏ trong ô Mật khẩu, nhấn **Enter**. Thanh chạy hiện, dòng *Đang xác thực tài khoản...*, rồi *✅ Đăng nhập thành công!*, tự sang Bước 2. | "Nhấn Enter trong ô mật khẩu cũng như bấm Đăng Nhập. Thanh chạy hiện ra, báo đăng nhập thành công, và tool tự chuyển sang bước hai." |

#### Chương 3 · Bước 2: Kích Hoạt Bản Quyền

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ tiêu đề **Bước 2: Kích Hoạt Bản Quyền** và dòng **👤 Tài khoản: …** (làm mờ tên). | "Bước hai, kích hoạt bản quyền. Dòng này cho biết bạn đang ở tài khoản nào, kiểm tra cho đúng." |
| 2 | Khung **Thông Tin Thiết Bị**: chỉ *Hệ điều hành*, *Tên máy*, *Device ID* (làm mờ hai dòng sau). | "Khung Thông Tin Thiết Bị chỉ để xem. Device ID là mã nhận dạng máy này, máy chủ dùng nó để đếm số máy đang dùng key." |
| 3 | Bấm **◀ Quay lại**, về Bước 1. Bấm **Đăng Nhập** lại để sang Bước 2. | "Nút Quay lại đưa bạn về bước một, dùng khi muốn đổi tài khoản tool." |
| 4 | Ô **License Key** trống, bấm **Kích Hoạt**. Dòng đỏ *❌ Vui lòng nhập mã bản quyền!* | "Chưa dán key mà bấm Kích Hoạt thì tool nhắc nhập mã bản quyền." |
| 5 | Chép key từ Notepad, dán vào ô **License Key** bằng Ctrl+V (làm mờ). | "Dán license key vào ô này, dạng bốn nhóm ký tự cách nhau dấu gạch." |
| 6 | Zoom ô **Ghi nhớ mã license** đang tích. | "Ghi nhớ mã license, mặc định đã tích: tool lưu key trên máy, lần sau tự kích hoạt, không phải dán lại." |
| 7 | Bấm **Kích Hoạt**. Thanh chạy, dòng *Đang kiểm tra license...*, rồi *✅ Kích hoạt bản quyền thành công!* | "Bấm Kích Hoạt. Tool gửi key lên máy chủ kiểm tra." |

#### Chương 4 · Hộp Kích Hoạt Thành Công

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp **Kích Hoạt Thành Công**, zoom từng dòng: *📋 Mã license* (làm mờ), *📅 Hết hạn*, *💻 Giới hạn thiết bị*. | "Hộp này báo mã license, ngày hết hạn kèm số ngày còn lại, và số máy được dùng chung key." |
| 2 | Bấm **OK**. Cửa sổ chính mở, hộp **🎉 Có gì mới?** hiện, bấm **👍 Bắt đầu sử dụng**. | "Bấm OK là vào tool. Hộp Có gì mới hiện mỗi lần mở tool, bấm Bắt đầu sử dụng để đóng." |

#### Chương 5 · Theo dõi hạn dùng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Zoom thanh xanh dưới đáy: **👤 tên** (mờ), **📋 Hết hạn: dd/mm/yyyy (còn N ngày)**. | "Thanh xanh dưới đáy luôn hiện ngày hết hạn và số ngày còn lại. Key vĩnh viễn thì ghi License không giới hạn." |
| 2 | Zoom thanh bên trái, dòng **License: Hợp lệ**. | "Thanh bên trái ghi License hợp lệ khi bản quyền đang dùng được." |
| 3 | Chèn ảnh tĩnh hộp **Cảnh Báo** *Bản quyền sắp hết hạn! Còn N ngày.* (dựng bằng chữ nếu không có key sắp hết hạn). | "Còn dưới bảy ngày, mỗi lần mở tool sẽ nhắc gia hạn. Tool còn tự kiểm tra lại mỗi giờ: hết hạn giữa chừng thì báo License Hết Hạn và đóng." |

#### Chương 6 · Lần sau mở tool

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Đóng tool (nút X → **Yes**). Mở lại. Chỉ thấy màn hình xanh rồi vào thẳng cửa sổ chính. | "Đóng tool rồi mở lại. Vì đã ghi nhớ, tool tự đăng nhập và tự kiểm tra key, bạn vào thẳng cửa sổ chính." |
| 2 | Chèn chữ: *Mất mạng / chưa ghi nhớ mật khẩu → hiện lại cửa sổ đăng nhập sau ~5 giây*. | "Nếu tự đăng nhập không được, ví dụ mất mạng, khoảng năm giây sau cửa sổ đăng nhập hiện lại, tên và mật khẩu điền sẵn. Bấm Đăng Nhập là key đã nhớ tự kích hoạt." |
| 3 | Chèn ảnh dòng đỏ *⏰ License đã hết hạn vào…* ở Bước 2 (ảnh dựng hoặc chụp từ máy test có key hết hạn). | "Key hết hạn thì tool đưa thẳng tới bước hai, điền sẵn key cũ. Chép key đó gửi LVC Media để gia hạn, rồi bấm Kích Hoạt." |

#### Chương 7 · Đăng xuất

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ nút đỏ **🚪 Đăng xuất** ở thanh xanh, rê chuột hiện tooltip *Đăng xuất tài khoản và quay lại màn hình đăng nhập*. | "Muốn đổi tài khoản tool, bấm Đăng xuất ở thanh dưới đáy." |
| 2 | Bấm. Hộp **Xác nhận đăng xuất**: *Bạn có chắc muốn đăng xuất? Ứng dụng sẽ khởi động lại…* Bấm **No**. | "Tool hỏi lại cho chắc. Bấm No là không làm gì." |
| 3 | Bấm lại, chọn **Yes**. Tool đóng, tự mở lại cửa sổ đăng nhập **trống**. | "Bấm Yes: tool xoá phiên đăng nhập, tên, mật khẩu và cả license key đã nhớ, rồi tự mở lại. Ô nào cũng trống, nên hãy chuẩn bị sẵn key trước khi đăng xuất. Đăng xuất không xoá tài khoản tạo ảnh hay video của bạn." |

#### Chương 8 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Từ cửa sổ đăng nhập trống: gõ tên, mật khẩu, để tích ghi nhớ, Enter. | "Làm lại một lượt liền mạch: nhập tên, mật khẩu, Enter." |
| 2 | Dán key (mờ), để tích ghi nhớ, Enter. Hộp thành công → **OK** → **👍 Bắt đầu sử dụng**. | "Dán key, Enter, OK. Đã vào tool." |
| 3 | Zoom thanh dưới đáy, ngày hết hạn. | "Kiểm tra ngày hết hạn ở thanh dưới đáy là xong." |

#### Chương 9 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Đăng xuất, gõ sai mật khẩu, bấm **Đăng Nhập**. Dòng đỏ *❌ Đăng nhập thất bại: …* | "Gõ sai mật khẩu, tool báo Đăng nhập thất bại kèm lý do. Kiểm tra lại chữ hoa và dấu cách." |
| 2 | Tắt mạng, bấm **Đăng Nhập** lại. Dòng đỏ có chữ `HTTPSConnectionPool` hoặc `Max retries`. | "Lý do có chữ HTTPS Connection Pool, Max retries hay timed out là lỗi mạng. Kiểm tra Internet, tắt VPN, cho phép tool trong phần mềm diệt virus." |
| 3 | Bật mạng, đăng nhập đúng, ở Bước 2 dán key sai một ký tự, bấm **Kích Hoạt**. Dòng *❌ Kích hoạt thất bại: …* | "Key sai, hết hạn hoặc đã dùng hết số máy thì báo Kích hoạt thất bại. Kiểm tra key, vẫn lỗi thì gửi dòng lý do cho bên hỗ trợ." |
| 4 | Chèn chữ *Kích hoạt thất bại: Please login first* → bấm **◀ Quay lại** → **Đăng Nhập** → **Kích Hoạt**. | "Gặp Please login first thì bấm Quay lại, đăng nhập lại, rồi kích hoạt." |
| 5 | Màn kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V3 · `update` · Cập nhật tool

- **Trang web**: Bắt đầu → Cập nhật tool
- **Độ dài**: khoảng 9–10 phút (chia 8 chương)
- **Chuẩn bị**:
  - Giải nén **gói bản cũ 1.1.67** (`release/LVC_Image_Gen_v1.1.67`, bộ cài đầy đủ, có `lvc_image_update.exe` và `data\certifi\cacert.pem`) ra thư mục riêng `D:\LVC_Demo_Update\`. Mở một lần, đăng nhập và kích hoạt bằng tài khoản + key demo (quay phần này rồi cắt bỏ) để lần quay chính tool tự đăng nhập. Mở lên là tool 1.1.66 mời cập nhật lên **1.1.67**.
  - Chỉ quay khi bản 1.1.68 **đã phát hành** lên máy chủ cập nhật. Thử trước: bấm 🔄 Cập nhật ở bản 1.1.67 phải ra hộp **🎉 Có phiên bản mới!**.
  - Không bật hàng đợi hay việc gì đang chạy trong bản 1.1.66 này (kể cả hàng đợi Phụ đề → Video).
  - Một gói `LVC_Image_Gen_v1.1.68.rar` để quay phần **chép đè**, và một thư mục tool 1.1.68 khác để chép đè lên (có thể dùng lại `D:\LVC_Demo_Update\` sau khi đã cập nhật).
  - Mạng ổn định; chuẩn bị cách tắt mạng nhanh để quay hộp **Lỗi kết nối**.
  - **Bảo mật**: làm mờ tên tài khoản tool ở thanh bên trái và thanh dưới đáy; đường dẫn có tên người dùng Windows. Nếu phải đăng nhập lại sau cập nhật thì làm mờ **license key**.
  - Từ 1.1.62 số phiên bản ở góc dưới đã bấm được, nên bản 1.1.66 cũng bấm được — quay ở bản nào cũng đúng.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Tool tự báo bản mới · 01:30 Nút Cập nhật · 02:15 Hộp Xác nhận thoát · 03:00 Cửa sổ đang cập nhật · 04:00 Hộp Có gì mới và số phiên bản · 05:15 Chép đè bộ cài đầy đủ · 06:45 Làm thật từ đầu đến cuối · 08:00 Lỗi hay gặp · 09:45 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp **🎉 Có gì mới?** của bản 1.1.68, tiêu đề *v1.1.68 - Gỡ Logo Gemini Bắt Được Cả Ngôi Sao Lệch Góc*. Góc dưới thanh bên trái ghi **v1.1.68**. | "Đây là tool vừa tự cập nhật từ bản 1.1.66 lên 1.1.68. Video này chỉ từng hộp, từng nút khi cập nhật, và cách chép đè bộ cài khi tự cập nhật lỗi." |

#### Chương 1 · Tool tự báo bản mới

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở `LVC Image Gen.exe` trong `D:\LVC_Demo_Update\`. Màn hình xanh → cửa sổ chính, góc dưới ghi **v1.1.66**. | "Mở bản cũ 1.1.66. Góc dưới thanh bên trái ghi số phiên bản đang chạy." |
| 2 | Hộp **🎉 Có gì mới?** của 1.1.66 (*v1.1.66 - Sửa Lỗi Tab Muse Và Phân Cảnh Gemini*) hiện ra trước. Chỉ nó. | "Hộp Có gì mới hiện mỗi lần mở tool." |
| 3 | Khoảng 2 giây sau, hộp **🎉 Có phiên bản mới!** hiện chồng lên. Zoom *Phiên bản hiện tại: v1.1.67*, *Phiên bản mới: v1.1.68*, dòng *Ứng dụng sẽ tự động đóng và cập nhật.* | "Khoảng hai giây sau khi mở, tool tự hỏi máy chủ. Có bản mới thì hộp này hiện ra, ghi bản đang dùng và bản mới. Hai hộp có thể chồng nhau, trả lời hộp nằm trên trước." |
| 4 | Chỉ nút **Yes** (nút mặc định, viền xanh) và **No**. Bấm **No**. Hộp đóng. Đóng tiếp hộp Có gì mới. | "Yes là cập nhật ngay. No là để sau, tool vẫn chạy bình thường, lần mở sau sẽ hỏi lại. Mình bấm No trước để xem nút Cập nhật." |

#### Chương 2 · Nút Cập nhật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột lên **🔄 Cập nhật** ở góc dưới thanh bên trái, tooltip *Kiểm tra cập nhật*. | "Nút Cập nhật ở góc dưới thanh bên trái kiểm tra bản mới ngay lập tức." |
| 2 | Bấm **« Thu gọn**: thanh bên trái chỉ còn biểu tượng, nút thành 🔄. Bấm **»** mở lại. | "Thu gọn thanh bên trái thì nút chỉ còn biểu tượng vòng tròn, vẫn bấm được." |
| 3 | Bấm **🔄 Cập nhật**. Hộp **🎉 Có phiên bản mới!** hiện lại. | "Bấm nút, có bản mới thì hộp hỏi cập nhật hiện lại. Khác với lần tự kiểm lúc mở tool, bấm nút thì luôn có câu trả lời, kể cả khi bạn đã ở bản mới nhất." |

#### Chương 3 · Hộp Xác nhận thoát

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Yes** trong hộp Có phiên bản mới. Hộp **Xác nhận thoát** *Bạn có chắc muốn đóng ứng dụng?* hiện ra. | "Bấm Yes, tool mở trình cập nhật rồi xin đóng lại." |
| 2 | Zoom nút **Yes** và **No**, khung chữ dựng: *Đang cập nhật → luôn bấm Yes*. | "Ở hộp này luôn bấm Yes. Trình cập nhật đã chạy rồi; bấm No thì nó vẫn cập nhật, xong lại mở thêm một bản tool và bị báo đang mở rồi. Lưu ý: đóng tool là dừng mọi việc đang chạy, nên cập nhật lúc tool đang rảnh." |
| 3 | Bấm **Yes**. Cửa sổ chính đóng. | "Bấm Yes, tool đóng lại." |

#### Chương 4 · Cửa sổ đang cập nhật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ **LVC Image Update - Đang cập nhật...**, chỉ tiêu đề **🔄 Đang cập nhật LVC Image Gen**, dòng **Phiên bản mới: v1.1.68**. | "Cửa sổ cập nhật hiện ra, ghi phiên bản đang được cài. Cửa sổ này luôn nổi trên cùng và không có nút tắt, để không ai tắt nhầm giữa chừng." |
| 2 | Zoom dòng trạng thái chạy: *Đang tải LVC Image Gen.exe… x MB/y MB*, thanh tiến độ xanh (tua nhanh). | "Dòng này báo đang tải file nào, được bao nhiêu MB. Mạng chập thì tool tự thử lại tối đa bốn lần, tải tiếp từ chỗ đang dở." |
| 3 | Dòng chuyển *Đang kiểm tra…* → *Đang cài đặt files mới...* → *Đang dọn dẹp...* → *Hoàn thành!* → *✅ Cập nhật lên v1.1.68 thành công!* | "Tải xong, tool kiểm tra file có nguyên vẹn không, cài, dọn dẹp, rồi báo thành công." |
| 4 | Cửa sổ tự đóng, 2 giây sau tool tự mở lại: màn hình xanh (lần đầu bản mới hơi lâu) → cửa sổ chính. | "Hai giây sau tool tự mở lại. Lần đầu mở bản mới hơi lâu vì tool bung bản mới vào ổ C, từ lần sau sẽ nhanh." |

#### Chương 5 · Hộp Có gì mới và số phiên bản

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp **🎉 Có gì mới?** của 1.1.68: chỉ tiêu đề xanh *v1.1.68 - Gỡ Logo Gemini Bắt Được Cả Ngôi Sao Lệch Góc*, từng dòng gạch đầu dòng, dòng *💡 Bấm số phiên bản ở góc dưới để xem lại bất cứ lúc nào*. | "Hộp Có gì mới liệt kê các điểm mới của bản này, mỗi dòng là một thứ bạn làm được." |
| 2 | Bấm **👍 Bắt đầu sử dụng**. Hộp đóng. | "Bấm Bắt đầu sử dụng để đóng." |
| 3 | Zoom góc dưới thanh bên trái: **v1.1.68**. Bấm vào. Hộp Có gì mới mở lại, nút giờ là **👍 Đã hiểu**. Bấm Đã hiểu. | "Muốn xem lại lúc nào cũng được: bấm vào số phiên bản ở góc dưới thanh bên trái." |
| 4 | Rê chuột lên **🔖 v1.1.68** ở góc phải thanh xanh dưới đáy, tooltip *Phiên bản hiện tại: 1.1.68* và *Bấm để xem phiên bản này có gì mới*. Bấm, hộp mở, **👍 Đã hiểu**. | "Số phiên bản ở thanh xanh dưới đáy cũng bấm được. Nó luôn hiện, kể cả khi thanh bên trái đang thu gọn." |
| 5 | Bấm **🔄 Cập nhật**. Hộp **✅ Đã cập nhật** *Bạn đang sử dụng phiên bản mới nhất*. | "Giờ bấm Cập nhật thì tool báo bạn đang dùng bản mới nhất." |

#### Chương 6 · Chép đè bộ cài đầy đủ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web Cập nhật tool, thẻ **Chép đè bộ cài đầy đủ**. | "Cách thứ hai là chép đè bộ cài đầy đủ. Dùng khi tự cập nhật lỗi nhiều lần, hoặc bản của bạn thiếu file đi kèm như Firefox hay ffmpeg. Tự cập nhật chỉ thay file chương trình, không bù file đi kèm còn thiếu." |
| 2 | Giải nén `LVC_Image_Gen_v1.1.68.rar` ra thư mục tạm. | "Giải nén bộ cài mới ra một thư mục tạm." |
| 3 | Đóng tool (X → **Yes**). Mở Task Manager, chỉ không còn dòng **LVC Image Gen**. | "Tắt hẳn tool, rồi mở Task Manager kiểm tra không còn dòng LVC Image Gen nào." |
| 4 | Chọn hết nội dung thư mục tạm (Ctrl+A), Ctrl+C, mở thư mục tool, Ctrl+V. Hộp Windows → **Replace the files in the destination**. | "Chép toàn bộ nội dung, dán đè lên thư mục tool cũ, chọn Replace." |
| 5 | Chỉ `output`, `data`, `profiles` vẫn còn nguyên (không mở). Mở lại `LVC Image Gen.exe`, tool tự đăng nhập. | "Bộ cài không chứa tài khoản, cookie hay dự án, nên chép đè không mất dữ liệu. Mở lại tool là xong." |

#### Chương 7 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | (Nếu còn bản 1.1.66 thứ hai) Mở bản cũ → hộp **🎉 Có phiên bản mới!** → **Yes** → **Xác nhận thoát** → **Yes** → cửa sổ cập nhật (tua nhanh) → tool tự mở lại → **👍 Bắt đầu sử dụng**. Nếu không còn bản cũ thứ hai, dựng lại bằng các cảnh đã quay, cắt liền mạch. | "Tóm lại một lượt: thấy hộp có bản mới, bấm Yes, Yes, chờ cửa sổ cập nhật chạy xong, tool tự mở lại." |
| 2 | Zoom góc dưới: **v1.1.68**. | "Kiểm tra số phiên bản ở góc dưới đã đổi là xong." |

#### Chương 8 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tắt mạng, bấm **🔄 Cập nhật**. Hộp **Lỗi kết nối** *Không thể kết nối đến server cập nhật. Vui lòng kiểm tra kết nối internet.* Bật mạng lại. | "Lỗi một: Lỗi kết nối. Không vào được máy chủ cập nhật. Kiểm tra mạng, tắt VPN rồi bấm Cập nhật lại." |
| 2 | Ảnh dựng cửa sổ cập nhật thanh đỏ, dòng *❌ Lỗi tải file … sau 4 lần thử…* và nút **Đóng**. | "Lỗi hai: tải file thất bại sau bốn lần thử. Mạng chập liên tục. Bấm Đóng, thử lại sau ít phút, hoặc chép đè bộ cài đầy đủ." |
| 3 | Ảnh dựng *File … bị lỗi (hash không khớp)* và *Không thể xóa file cũ…* | "File bị lỗi hash không khớp là file tải về hỏng, cập nhật lại. Không thể xóa file cũ là tool cũ còn chạy, tắt hẳn rồi thử lại." |
| 4 | Ảnh dựng hộp **Lỗi** *Không tìm thấy file cập nhật…* với đường dẫn **cạnh thư mục cài** (vd. `D:\LVC_Image_Gen_v1.1.68\lvc_image_update.exe`). | "Báo không tìm thấy file cập nhật mà đường dẫn nằm trong thư mục cài là thiếu file lvc image update, thường do phần mềm diệt virus xoá. Chép đè bộ cài đầy đủ, và thêm thư mục tool vào danh sách loại trừ của phần mềm diệt virus." |
| 5 | Ảnh dựng cùng hộp **Lỗi** nhưng đường dẫn nằm trong `…AppData\Local\LVC_Image_Gen\1.1.61\lvc_image_update.exe` (khoanh đỏ chữ `AppData\Local`). Cắt sang thanh tác vụ có biểu tượng tool đang ghim. | "Còn nếu đường dẫn nằm trong AppData Local, là bạn đã mở tool từ biểu tượng ghim trên thanh tác vụ ở bản 1.1.63 trở về trước. Tắt tool, mở file LVC Image Gen chấm exe trong thư mục cài rồi bấm Cập nhật lại. Từ bản 1.1.64 lỗi này đã được sửa: mở từ biểu tượng ghim, tool tự chuyển sang đúng file trong thư mục cài. Nên bỏ ghim biểu tượng cũ và ghim lại." |
| 6 | Màn kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V4 · `quick-start` · Làm video đầu tiên trong 10 phút

- **Trang web**: Bắt đầu → Làm video đầu tiên
- **Độ dài**: khoảng 10–12 phút (chia 7 chương, tua nhanh các đoạn chờ)
- **Chuẩn bị**:
  - Tool 1.1.68 đã đăng nhập bản quyền. Tab **👤 Tài Khoản → 🎬 Google Flow** **chưa** có tài khoản nào (để quay bước thêm), và một tài khoản Google demo `ten.demo@gmail.com` có mật khẩu (và khoá 2FA nếu có) sẵn trong Notepad.
  - Bộ nghe chữ đã tải sẵn từ trước (chạy *Chỉ tách sub* một lần trên máy quay), để không phải chờ ~485 MB.
  - Một link YouTube ngắn 1–2 phút (video của LVC Media) và một file `D:\LVC_Demo\mau.srt` ngắn.
  - Màn **🎞️ Phụ đề/âm thanh → Video** có một dự án trống. Mọi ô để mặc định.
  - **Bảo mật**: làm mờ **email, mật khẩu, khoá 2FA** của tài khoản demo (hộp thêm tài khoản, cột email trong bảng, khung Nhật ký, cửa sổ trình duyệt đăng nhập Google), tên tài khoản tool ở thanh bên trái/dưới đáy. Không mở hộp chi tiết tài khoản. Không mở tab Cài Đặt.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Khung cửa sổ chính · 01:00 Thêm tài khoản Google · 03:00 Chọn nguồn · 04:30 Phong cách, tỉ lệ, tài khoản · 06:20 Chế độ chạy và Bắt đầu · 07:50 Làm thật từ đầu đến cuối · 10:20 Lỗi hay gặp · 11:20 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chiếu 10 giây video thành phẩm làm từ link YouTube. | "Đây là video làm bằng LVC Image Gen từ một link YouTube, chỉ mất khoảng mười phút. Video này đi con đường ngắn nhất để bạn có video đầu tiên." |

#### Chương 1 · Khung cửa sổ chính

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ chính, khoanh thanh bên trái, vùng giữa, thanh xanh dưới đáy. | "Cửa sổ chính có ba phần: thanh bên trái để chọn mục, vùng giữa là nội dung, thanh xanh dưới đáy hiện hạn bản quyền." |
| 2 | Chỉ **👤 Tài Khoản** và **🎞️ Phụ đề/âm thanh → Video** trên thanh bên trái. | "Hôm nay chỉ dùng hai mục: Tài Khoản và Phụ đề, âm thanh ra Video." |

#### Chương 2 · Thêm tài khoản Google

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **👤 Tài Khoản**, thẻ **🎬 Google Flow** đang mở, bảng trống. | "Tool cần ít nhất một tài khoản Google để vẽ ảnh. Vào Tài Khoản, thẻ Google Flow." |
| 2 | Bấm **🤖 Thêm Tài Khoản Tự Động**. Hộp cùng tên mở ra: ô **🧭 Trình duyệt**, **📧 Email**, **🔑 Password**, **🔐 Khoá 2FA**. Dán email, mật khẩu, khoá 2FA (làm mờ). | "Bấm Thêm Tài Khoản Tự Động. Chọn trình duyệt, dán email, mật khẩu, và khoá hai lớp nếu có." |
| 3 | Bấm **OK**. Cửa sổ trình duyệt mở, tool tự gõ đăng nhập (tua nhanh, làm mờ). | "Tool tự mở trình duyệt và đăng nhập. Gặp captcha, mã xác minh hay quét QR thì tool chờ bạn làm ngay trên cửa sổ đó." |
| 4 | Bảng có dòng mới, zoom cột **Trạng thái** chuyển **✅ Hoạt động**, công tắc **Dùng** bật. | "Chờ cột Trạng thái báo Hoạt động, và công tắc Dùng đang bật. Tool chỉ đem tài khoản đang bật đi vẽ. Chi tiết về tài khoản có ở video riêng." |

#### Chương 3 · Chọn nguồn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🎞️ Phụ đề/âm thanh → Video**. Màn hàng đợi: tiêu đề *Phụ đề/âm thanh → Video*. Chỉ nút **Mở dự án đang làm →**, bấm. | "Mở mục Phụ đề, âm thanh ra Video. Màn đầu là hàng đợi. Bấm Mở dự án đang làm để vào trang chi tiết." |
| 2 | Chỉ nút **←  Hàng đợi** ở trên cùng (không bấm). | "Nút Hàng đợi ở đây đưa bạn về màn trước." |
| 3 | Mục **1 · Nguồn đầu vào**: bấm **Chọn file…**, hộp chọn file mở, chỉ các loại nhận được, bấm Cancel. | "Mục một, nguồn đầu vào. Chọn file nhận phụ đề srt, vtt, file âm thanh hoặc video trên máy." |
| 4 | Dán link YouTube vào ô *…hoặc dán link video vào đây*, bấm **Tải về**. Thanh tiến độ, tên file hiện ra (tua nhanh). | "Hoặc dán link video vào ô này rồi bấm Tải về. Ô link chỉ dùng được khi có file yt-dlp cạnh tool." |

#### Chương 4 · Phong cách, tỉ lệ, tài khoản

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mục **2 · Phân cảnh**, mở ô **Phong cách**, lướt danh sách, chọn một phong cách. | "Mục hai, chọn phong cách ảnh: hoạt hình, ảnh thực, và nhiều kiểu khác. Đổi phong cách sau khi đã vẽ thì phải vẽ lại ảnh, nên chọn từ đầu." |
| 2 | Mục **3 · Tạo ảnh**, ô **Tỉ lệ ảnh**: chọn *Dọc 9:16 · TikTok*, cuộn xuống thẻ 4 cho thấy **Khung hình** tự đổi sang *Dọc · TikTok 720p*. Đổi lại *Ngang 16:9 · YouTube*. | "Mục ba, tỉ lệ ảnh. Ngang cho YouTube, dọc cho TikTok hay Shorts. Ô Khung hình của video tự đổi theo cùng hướng." |
| 3 | Chỉ ô **📐 Dọc/ngang tự theo video nguồn (Shorts → dọc, video thường → ngang)** đang tích. | "Nguồn là video thì cứ để ô này bật: link Shorts tự ra video dọc, video thường ra video ngang, không cần chọn tay. Nguồn là phụ đề hay âm thanh thì tool dùng tỉ lệ bạn chọn." |
| 4 | Zoom danh sách tài khoản trong mục 3, tài khoản demo đã được tích (làm mờ email). Bấm **Làm mới**. | "Danh sách tài khoản ở đây: tài khoản đang bật Dùng được tích sẵn. Không thấy tài khoản thì bấm Làm mới." |
| 5 | Lướt qua các ô còn lại, không đổi. | "Các ô khác để mặc định cho lần đầu." |

#### Chương 5 · Chế độ chạy và Bắt đầu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Chế độ chạy**, rê qua nhóm *── Chạy tới hết ──* và *── Chỉ một bước ──*, chọn *Từ phụ đề ra video · chạy cả 4 bước*. | "Ô Chế độ chạy: chọn Từ phụ đề ra video, chạy cả bốn bước. Các chế độ khác dùng khi muốn làm lại một bước, có ở video chi tiết." |
| 2 | Chỉ nút **Bắt đầu** và **Dừng**. | "Bắt đầu chạy theo chế độ đã chọn. Dừng để ngừng giữa chừng." |
| 3 | Chỉ dải bốn bước phía trên và nút **▶ Xem video** (đang ẩn hoặc chưa có video). | "Dải này sáng lần lượt bốn bước: tách sub, phân cảnh, tạo ảnh, xuất video. Xong thì nút Xem video hiện ra." |

#### Chương 6 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Bắt đầu**. Bước tách sub sáng, khung **Log** chạy chữ (tua nhanh). | "Bấm Bắt đầu. Tool tách lời thoại thành phụ đề." |
| 2 | Bước phân cảnh sáng, bảng cảnh hiện (tua nhanh). | "Tiếp theo AI chia cảnh khớp với lời thoại và viết prompt cho từng cảnh." |
| 3 | Bước tạo ảnh, ảnh hiện dần từng cảnh (tua nhanh, dừng 2 giây cho thấy vài ảnh). | "Tool vẽ ảnh cho từng cảnh bằng tài khoản Google đã chọn." |
| 4 | Bước xuất video, thanh tiến độ, nút **▶ Xem video** hiện. Bấm. Video mở bằng trình phát mặc định. | "Cuối cùng xuất video. Bấm Xem video, video mở bằng trình phát của máy. Vậy là bạn có video đầu tiên." |

#### Chương 7 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bỏ tích tài khoản ở mục 3, chọn chế độ *Chỉ tạo lại ảnh*, bấm **Bắt đầu**. Hộp **Chưa có tài khoản dùng được**. Tích lại. | "Lỗi một: Chưa có tài khoản dùng được. Tích chọn tài khoản ở mục ba. Chưa đăng nhập thì vào Tài Khoản đăng nhập, rồi bấm Làm mới." |
| 2 | Ảnh dựng hộp **Thiếu ffmpeg**. | "Lỗi hai: Thiếu ffmpeg. Chép đè bộ cài đầy đủ để có lại file ffmpeg." |
| 3 | Ảnh dựng hộp **Không tạo được ảnh** *Không tạo được ảnh nào (0/N)…*, chỉ khung **Log**. | "Lỗi ba: không tạo được ảnh nào. Đọc khung Log để biết lỗi cụ thể, rồi tra trên trang Lỗi thường gặp." |
| 4 | Trang web Làm video đầu tiên, bốn thẻ *Làm tiếp gì?* (thêm thẻ *Đóng gói video sẵn để đăng: thumbnail, tiêu đề, mô tả*). | "Tiếp theo, xem cách giữ nhân vật giống nhau ở mọi cảnh, cách xếp hàng đợi để làm nhiều video qua đêm, và cách để tool gói sẵn video kèm thumbnail, tiêu đề, mô tả để đăng. Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V5 · `intro` · Giới thiệu LVC Image Gen

- **Trang web**: Trang chủ
- **Độ dài**: khoảng 4–5 phút (chia 5 chương)
- **Chuẩn bị**:
  - Quay riêng phần **tham quan cửa sổ chính** (chương 2–4) trên tool **1.1.68** đã đăng nhập, mục **👤 Tài Khoản** đang mở, tài khoản demo đã có.
  - Phần giới thiệu tính năng (chương 1) **dựng sau cùng** từ cảnh đẹp nhất của V4, V12, V14, V15, V16, V17 và video Kho proxy, kèm nhạc nền.
  - **Bảo mật**: làm mờ tên tài khoản tool (thanh bên trái, thanh dưới đáy), email tài khoản Google trong bảng, mọi khoá API ở các tab API Server / Trợ lý AI / Cài Đặt nếu lướt qua.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Tool làm được gì · 01:40 Các mục trên thanh bên trái · 03:10 Phần dưới thanh bên trái và thanh dưới đáy · 03:55 Mỗi lần mở và đóng tool · 04:55 Bắt đầu từ đâu (ước lượng)

#### Chương 1 · Tool làm được gì

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Logo LVC Image Gen. | "LVC Image Gen: tạo ảnh AI hàng loạt và biến phụ đề, âm thanh, ý tưởng thành video, tất cả trong một tool." |
| 2 | Bảng Tạo Image chạy hàng chục ảnh (cảnh từ V12). | "Dán hàng trăm prompt, tool chia việc cho nhiều tài khoản Google Flow, Muse AI, ChatGPT và tự lưu ảnh." |
| 3 | Dải bước tách sub → xuất video của tab Phụ đề/âm thanh → Video (từ V14). | "Đưa vào phụ đề, âm thanh, video hay một link YouTube: tool tách lời, vẽ ảnh từng cảnh và xuất video." |
| 4 | Thư mục gói đăng của một video (từ V14): file video, ảnh thumbnail có chữ tiêu đề, file `metadata.md` mở ra thấy tiêu đề, mô tả, hashtag. | "Mỗi video được đóng gói sẵn để đăng: video, ảnh thumbnail có chữ tiêu đề nổi bật, và file metadata gồm tiêu đề, mô tả, hashtag." |
| 5 | Màn hàng đợi Phụ đề → Video với nhiều dòng (từ V15), tua nhanh các dòng chuyển xong. | "Hàng đợi chạy qua đêm: dán nhiều link một lần, tool bỏ qua link trùng, tự chạy lại dòng lỗi, máy tắt ngang thì mở lại tự chạy tiếp." |
| 6 | Hàng **🌐 Lấy proxy ngẫu nhiên từ kho** và nút **Kho proxy…** (từ video Kho proxy; làm mờ địa chỉ proxy). | "Kho proxy: mỗi tài khoản lấy ngẫu nhiên một IP trong kho, IP bị chặn thì tự đổi. Kèm kho cookie YouTube để tải link bớt bị chặn." |
| 7 | Gõ một câu ý tưởng, ra video (từ V16). | "Chỉ cần một câu ý tưởng: AI viết lời dẫn, lập nhân vật, vẽ ảnh và xuất video." |
| 8 | Bảng nhân vật, rồi ba cảnh có cùng nhân vật (từ V17). | "Nhân vật giữ nguyên khuôn mặt, hình dáng ở mọi cảnh." |

#### Chương 2 · Các mục trên thanh bên trái

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cửa sổ chính, tiêu đề **LVC Image Gen Tool v1.1.68**, khoanh ba phần. | "Cửa sổ chính có thanh bên trái để chọn mục, vùng giữa là nội dung, và thanh xanh dưới đáy." |
| 2 | Bấm **👤 Tài Khoản**: ba thẻ **🎬 Google Flow**, **🎭 Muse AI**, **💬 ChatGPT**. | "Tài Khoản: thêm, kiểm tra, bật tắt tài khoản tạo ảnh, chia ba thẻ Google Flow, Muse AI và ChatGPT. Mục này mở sẵn khi vào tool." |
| 3 | Bấm **🔥 Tạo Image**. | "Tạo Image: tạo ảnh hàng loạt từ danh sách prompt." |
| 4 | Bấm **🔄 Thay Thế**. | "Thay Thế: thay nhân vật trong một loạt ảnh có sẵn." |
| 5 | Bấm **📖 Kịch Bản → Video**. | "Kịch Bản ra Video: từ một câu ý tưởng hay một câu chuyện, AI viết, vẽ và xuất video." |
| 6 | Bấm **🎞️ Phụ đề/âm thanh → Video**. | "Phụ đề, âm thanh ra Video: từ phụ đề, âm thanh, video hay link, có hàng đợi để chạy qua đêm." |
| 7 | Bấm **✂️ Auto Cap**. | "Auto Cap: ghép ảnh, tiếng, phụ đề thành dự án CapCut." |
| 8 | Bấm **🔌 API Server** (làm mờ khoá nếu có). | "API Server: cho phần mềm khác gọi tool tạo ảnh qua API." |
| 9 | Bấm **🧩 Trợ lý AI**. | "Trợ lý AI: cho Claude hay Cursor điều khiển tool." |
| 10 | Bấm **⚙️ Cài Đặt** (làm mờ khoá API). | "Cài Đặt: các cài đặt chung như khoá API, tải video, cách lấy mã xác minh. Mỗi mục đều có video riêng." |
| 11 | Ghi chú: lần đầu bấm một mục có thể chờ một chút. | "Lần đầu bấm vào một mục, tool mới dựng mục đó, nên có thể chờ một chút." |

#### Chương 3 · Phần dưới thanh bên trái và thanh dưới đáy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **💬 Hỗ trợ** ở thanh bên trái: trình duyệt mở Fanpage LVC Media. Đóng trình duyệt. | "Nút Hỗ trợ mở Fanpage LVC Media để nhắn hỗ trợ." |
| 2 | Bấm **🔄 Cập nhật**: hộp **✅ Đã cập nhật**. Bấm OK. | "Nút Cập nhật kiểm tra bản mới ngay." |
| 3 | Bấm **v1.1.68**: hộp **🎉 Có gì mới?** → **👍 Đã hiểu**. | "Bấm số phiên bản để xem lại bản này có gì mới." |
| 4 | Chỉ tên tài khoản (mờ) và **License: Hợp lệ**. | "Dưới đó là tài khoản tool đang đăng nhập và tình trạng bản quyền." |
| 5 | Bấm **« Thu gọn**: thanh chỉ còn biểu tượng, rê chuột lên một biểu tượng thấy tên mục. Bấm **»** mở lại. | "Thu gọn để thanh bên trái chỉ còn biểu tượng, nhường chỗ cho vùng giữa. Rê chuột lên biểu tượng để thấy tên mục." |
| 6 | Zoom thanh xanh dưới đáy lần lượt: **👤 tên** (mờ), **📋 Hết hạn: … (còn N ngày)**, **💬 Hỗ trợ**, **🚪 Đăng xuất** (không bấm), **🔖 v1.1.68**. | "Thanh xanh dưới đáy: tên tài khoản, ngày hết hạn bản quyền, nút Hỗ trợ, nút Đăng xuất, và số phiên bản cũng bấm được để xem có gì mới." |

#### Chương 4 · Mỗi lần mở và đóng tool

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Đóng tool: nút X → hộp **Xác nhận thoát** *Bạn có chắc muốn đóng ứng dụng?* → **Yes**. | "Đóng tool bằng nút X, tool hỏi lại. Bấm Yes là tool lưu trạng thái, dừng mọi việc đang chạy và đóng trình duyệt. Đang chạy hàng đợi qua đêm thì đừng đóng." |
| 2 | Mở lại: màn hình xanh → cửa sổ chính → hộp **🎉 Có gì mới?** → **👍 Bắt đầu sử dụng**. | "Mở lại: tool tự đăng nhập, kiểm tra bản quyền, hiện hộp Có gì mới, rồi tự kiểm tra bản cập nhật." |
| 3 | Chữ dựng trên màn hình: *Máy tắt ngang giữa lúc chạy hàng đợi Phụ đề → Video → mở lại tool tự hẹn chạy tiếp*. (Không cần quay thật cảnh mất điện.) | "Nếu máy hay tool bị tắt ngang trong lúc hàng đợi Phụ đề ra Video đang chạy, lần mở sau tool tự hẹn chạy tiếp hàng đợi đó. Chi tiết có ở video Hàng đợi." |

#### Chương 5 · Bắt đầu từ đâu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang chủ imagedocs.lvcmedia.vn, bốn thẻ *Bắt đầu từ đâu?* | "Người mới bắt đầu theo thứ tự: cài đặt, đăng nhập bản quyền, thêm tài khoản, rồi làm video đầu tiên. Gặp lỗi thì xem trang Lỗi thường gặp." |
| 2 | Màn kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V6 · `accounts-overview` · Quản lý tài khoản: bật, tắt, kiểm tra

- **Trang web**: Tài khoản → Tổng quan tài khoản (và phần "Giải thích từng nút" của trang Tài khoản Google Flow)
- **Độ dài**: khoảng 17–19 phút (chia 13 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68. Tab **👤 Tài Khoản → 🎬 Google Flow** có sẵn **5 tài khoản demo** (`ten.demo1@gmail.com` … `ten.demo5@gmail.com`): 3 tài khoản ✅ Hoạt động có credit (2 Firefox Portable, 1 Chrome), 1 tài khoản đã tắt, 1 tài khoản báo ⚠️ Hết hạn hoặc 🔒 Cần đăng nhập. Gán sẵn 2 tài khoản vào nhóm `Nhom A`, 1 tài khoản có proxy test `1.2.3.4:8080` (proxy demo, chạy thử được càng tốt).
  - Một tệp `D:\LVC_Demo\emails.txt` chứa 2 email demo, mỗi dòng một email (để quay đoạn dán lọc).
  - Muốn quay đoạn **Quét Thư Mục**: chép sẵn một thư mục hồ sơ lạ vào thư mục `profiles` của tool (ví dụ hồ sơ của một tài khoản demo đã xoá khỏi bảng). Không có thì chỉ quay câu báo “khớp nhau”.
  - Khung Nhật ký trống, thu gọn.
  - **Bảo mật**: làm mờ email trong cột Email, cột Proxy (phần user:pass), đường dẫn hồ sơ có tên người dùng Windows. **Không bật** cột Mật khẩu, không mở hộp **👤 Chi tiết tài khoản** và hộp **✏️ Chỉnh Sửa Tài Khoản** trong video này (hai hộp hiện mật khẩu và khoá 2FA); nếu lỡ quay thì làm mờ toàn bộ hộp. Không mở tab Cài Đặt có license key; nếu lỡ lộ `LVC-XXXX-XXXX` thì làm mờ. Tệp cookie xuất ra không mở trên màn hình.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Ba tab con và bố cục · 01:30 Ô tích và công tắc Dùng · 03:00 Hàng Thực Tác Nhanh · 04:00 Hàng Quản Lý · 05:40 Thanh lọc · 07:00 Các cột của bảng · 09:00 Cột Hành động · 10:00 Menu chuột phải · 13:00 Cài đặt, Quét Thư Mục, Profiles Đã Lưu · 15:00 Proxy riêng và Kho proxy · 16:00 Nhật ký và thanh trạng thái · 16:40 Làm thật từ đầu đến cuối · 17:50 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **🎬 Google Flow**, bảng 5 tài khoản, 3 dòng **✅ Hoạt động** có số ở cột **Credits**, con đếm **🔌 Tài khoản đang dùng — 3 / 5** (email làm mờ). | "Đây là bảng tài khoản đã sắp gọn: tài khoản nào đang dùng, còn bao nhiêu credit, tài khoản nào cần đăng nhập lại, nhìn một cái là biết." |
| 2 | Lướt nhanh menu chuột phải đang mở. | "Video này giải thích từng nút của bảng tài khoản, dùng chung cho cả ba tab Google Flow, Muse AI và ChatGPT." |

#### Chương 1 · Ba tab con và bố cục

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **👤 Tài Khoản**. Ba tab con hiện ra: **🎬 Google Flow**, **🎭 Muse AI**, **💬 ChatGPT**. | "Tool tạo ảnh bằng tài khoản của chính bạn. Mục Tài Khoản có ba tab: Google Flow cho các model Banana và Gemini viết kịch bản, Muse AI cho model Muse, ChatGPT cho GPT Image và ChatGPT viết kịch bản." |
| 2 | Bấm qua lại ba tab, dừng ở **🎬 Google Flow**. | "Ba tab xếp giống nhau, học một tab là dùng được cả ba." |
| 3 | Khoanh lần lượt từ trên xuống: tiêu đề **⚙ Quản Lý Tài Khoản & Token** → hàng **⚡ Thực Tác Nhanh** → hàng **⚙️ Quản Lý** → thanh lọc → bảng → dải xanh tổng kết → dải **Nhật ký**. | "Từ trên xuống: hàng nút thêm tài khoản, hàng nút quản lý, thanh lọc, bảng tài khoản, dải tổng kết và nhật ký ở cuối." |
| 4 | Chỉ con đếm **🔌 Tài khoản đang dùng — 3 / 5** bên phải dải tiêu đề. Rê chuột cho tooltip hiện. | "Con số bên phải là số tài khoản đang bật trên tổng số tài khoản. Nó đếm công tắc Dùng, không đếm số dòng bạn tích." |

#### Chương 2 · Ô tích và công tắc Dùng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm vào ô **✓** dòng 1. Dấu tích hiện, dòng bôi xanh. Con đếm vẫn **3 / 5**. | "Chỗ hay nhầm nhất: ô tích đầu dòng chỉ để chọn dòng cho việc sắp làm. Tích vào, con đếm không đổi, tài khoản không được bật." |
| 2 | Bấm ô **✓** dòng 3. Cả dòng 1 và 3 cùng được tích. | "Bấm vào ô tích của dòng khác để chọn thêm, các dòng đã chọn vẫn giữ nguyên." |
| 3 | Bấm vào ô Email dòng 2 (không giữ Ctrl). Chỉ còn dòng 2 được tích. | "Ở tab Google Flow, bấm vào giữa một dòng là chọn đúng dòng đó và bỏ các dòng khác. Muốn chọn nhiều dòng thì giữ Ctrl hoặc Shift khi bấm." |
| 4 | Giữ <kbd>Ctrl</kbd> bấm dòng 4, dòng 5. Ba dòng được tích. | "Giữ Ctrl để chọn rời từng dòng." |
| 5 | Chỉ cột **Dùng**, bấm công tắc dòng 4 từ **● Tắt** sang **● Bật**. Dòng hết mờ, con đếm thành **4 / 5**, Nhật ký ghi “✅ Đã bật tài khoản …”. | "Muốn tài khoản được dùng khi tạo ảnh, phải bấm công tắc ở cột Dùng. Bấm là lưu ngay, không cần nút lưu nào." |
| 6 | Bấm lại công tắc dòng 4 về **● Tắt**. Cả hàng mờ xám, con đếm về **3 / 5**. | "Tắt thì cả hàng mờ đi, mẻ tạo ảnh sẽ bỏ qua tài khoản này." |

#### Chương 3 · Hàng ⚡ Thực Tác Nhanh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ **🤖 Thêm Tài Khoản Tự Động**. | "Nút xanh: thêm tài khoản tự động, tool tự gõ email, mật khẩu và mã 2FA. Có video riêng." |
| 2 | Chỉ **➕ Thêm Tài Khoản Thủ Công**. | "Nút cam: thêm thủ công, tool mở trang đăng nhập để bạn tự đăng nhập. Có video riêng." |
| 3 | Chỉ **📋 Thêm Hàng Loạt**, rê chuột cho tooltip hiện. | "Thêm hàng loạt: dán cả danh sách, mỗi dòng một tài khoản. Cũng có video riêng." |
| 4 | Chỉ **🔎 Quét Thư Mục**, **📁 Profiles Đã Lưu**. | "Hai nút tím để dò thư mục hồ sơ trên máy. Lát nữa xem kỹ." |
| 5 | Bấm một nút bất kỳ rồi Cancel, quay cận chữ nút đổi thành ⏳ trong giây lát. | "Bấm nút nào thì nút đó đổi thành đồng hồ cát một lúc, nghĩa là tool đã nhận lệnh. Đừng bấm liên tục." |

#### Chương 4 · Hàng ⚙️ Quản Lý

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bỏ tích hết (bấm một dòng rồi bấm lại ô ✓ của nó). Bấm **💰 Kiểm Tra Credit Đã Chọn**. Hộp *“Chưa tích dòng nào — kiểm tra credit cả 5 tài khoản?”* hiện, nút **No** đang sáng. | "Nút nào có chữ Đã Chọn thì chỉ làm với dòng đã chọn. Chưa chọn dòng nào, tool hỏi có làm cả bảng không, mặc định là Không." |
| 2 | Bấm **No**. Tích 2 dòng Hoạt động, bấm lại **💰 Kiểm Tra Credit Đã Chọn**. Nút thành **⏳ Đang kiểm tra...**, cột **Đang chạy** hai dòng hiện **🕒 Chờ kiểm credit** rồi **⏳ Kiểm credit…**, dòng nền vàng. | "Tích đúng mấy dòng cần kiểm rồi bấm. Tool kiểm tối đa ba tài khoản cùng lúc. Cột Đang chạy cho biết dòng nào đang làm gì." |
| 3 | Kết quả: cột **Credits** cập nhật, Nhật ký ghi “✅ Hoàn tất kiểm tra credit!”. | "Xong, số credit mới hiện ở cột Credits. Tài khoản hết credit hay hết phiên sẽ tự tắt và ghi lý do ở cột Trạng thái." |
| 4 | Tích 1 dòng, bấm **▶ Mở Đã Chọn**. Cột **Đang chạy** đổi **▶ đang chạy**, nền dòng xanh nhạt, cửa sổ trình duyệt mở (thu nhỏ khi dựng). | "Mở Đã Chọn mở trình duyệt cho các dòng đã chọn. Dòng có trình duyệt đang mở thì nền xanh nhạt." |
| 5 | Bấm **■ Đóng Đã Chọn**. Cửa sổ đóng, cột về **—**. | "Đóng Đã Chọn chỉ đóng cửa sổ của các dòng đã chọn." |
| 6 | Chỉ **🚫 Đóng Trình Duyệt**, bấm. Hộp *“Đóng mọi trình duyệt do tool bật?”* hiện. Bấm **No**. | "Nút đỏ đóng mọi trình duyệt do tool mở, kể cả cửa sổ lấy mã xác minh. Chrome cá nhân của bạn không bị đụng tới. Tool luôn hỏi trước." |
| 7 | Chỉ **🗑️ Xoá Đã Chọn**, rê chuột cho tooltip hiện. Bỏ tích hết, bấm nút. Hộp *“Chưa tích dòng nào… Nút này cố ý không nhận dòng bôi đen — xoá là không hoàn tác được.”* hiện. Bấm OK. | "Xoá Đã Chọn xoá sạch tài khoản cùng thư mục hồ sơ, không lấy lại được. Chưa tích dòng nào thì tool từ chối luôn, không hỏi. Video này không xoá thật." |

#### Chương 5 · Thanh lọc

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Gõ `demo1` vào ô **🔍 Tìm theo email / nhóm / ghi chú**. Bảng còn 1 dòng, bên phải hiện **Hiện 1 / 5 — đang lọc**. | "Ô tìm lọc theo email, nhóm hoặc ghi chú, gõ đến đâu lọc đến đó. Có lọc thì bên phải báo đang hiện mấy trên tổng số." |
| 2 | Bấm ✕ trong ô tìm. Mở `emails.txt`, chép 2 dòng, dán vào ô tìm. Ô đổi thành *“📋 Đang lọc theo 2 email đã dán — gõ gì vào đây để bỏ”*, bảng còn 2 dòng. | "Mẹo hay: dán cả một cột email chép từ Excel, tool lọc đúng các tài khoản đó." |
| 3 | Gõ một chữ vào ô tìm để bỏ chế độ dán, rồi xoá. Mở **Tất cả nhóm** → chọn `Nhom A`. | "Ô nhóm lọc theo nhóm bạn đã gán. Có cả mục chưa có nhóm." |
| 4 | Mở **Tất cả trạng thái**, lướt các mục, chọn **✅ Hoạt động tốt**. Bảng còn dòng thoả cả hai. | "Các ô lọc cộng dồn: chọn nhóm A và Hoạt động thì chỉ còn tài khoản thoả cả hai." |
| 5 | Chỉ **Tất cả loại TK**, **Cả hai trình duyệt** (mở cho thấy **🌐 Chỉ Chrome**, **🦊 Chỉ Firefox Portable**), **Đang dùng & đã tắt** (mở cho thấy **🔌 Chỉ tài khoản đang dùng**, **⛔ Chỉ tài khoản đã tắt**). Trả hết về mục đầu. | "Lọc thêm theo loại tài khoản, theo trình duyệt, và theo công tắc Dùng. Bộ lọc không được nhớ: mở lại tool là bảng hiện đủ." |

#### Chương 6 · Các cột của bảng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ cột **#**, **Email**. | "Cột số thứ tự và email. Email in đậm cho dễ dò." |
| 2 | Chỉ cột **Loại TK**: viên Ultra tím, Pro xanh, Free xám. | "Loại tài khoản: Ultra, Pro hay Free. Tool tự điền khi kiểm credit, hoặc bạn tự đánh dấu ở menu chuột phải." |
| 3 | Chỉ cột **Nhóm**, **Trình duyệt** (🦊 FF Portable, 🌐 Chrome). | "Nhóm bạn gán, và trình duyệt của từng tài khoản." |
| 4 | Chỉ cột **Đang chạy**: **—** và **▶ đang chạy**. Chỉ dòng chữ *⟳ cột "Đang chạy" tự làm mới 2 giây/lần* ở dải dưới. | "Cột Đang chạy: gạch ngang là trình duyệt đang đóng, đang chạy là đang mở. Cột này tự làm mới hai giây một lần, không cần bấm gì." |
| 5 | Chỉ cột **Credits**, **Proxy** (proxy làm mờ). Rê chuột ô Proxy trống: *“Nhấp đúp để đặt proxy riêng cho tài khoản này”*. | "Credit còn lại ở lần kiểm gần nhất, và proxy riêng. Nhấp đúp ô proxy để sửa." |
| 6 | Chỉ cột **Trạng thái**, rê chuột lên dòng **⚠️ Hết hạn** cho tooltip lý do hiện. | "Cột Trạng thái cho biết tài khoản dùng được không. Rê chuột lên để đọc lý do. Bảng ý nghĩa từng trạng thái có trên trang web." |
| 7 | Chỉ cột **Ghi chú**. | "Ghi chú của bạn." |
| 8 | Chỉ ba màu nền: dòng xám (đã tắt), dòng xanh nhạt (đang mở), dòng vàng (đang làm việc, quay lại cảnh kiểm credit). | "Màu nền: xám là đã tắt, xanh nhạt là trình duyệt đang mở, vàng là đang có việc chạy." |

#### Chương 7 · Cột Hành động

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột nút **▶** xanh dòng 1, tooltip hiện. Bấm. Cửa sổ mở, nút thành **■** đỏ, cột Đang chạy đổi. | "Nút play mở trình duyệt với hồ sơ của tài khoản. Mở rồi thì nút thành ô vuông đỏ." |
| 2 | Bấm **■**. Cửa sổ đóng, nút về **▶**. | "Bấm ô vuông để dừng." |
| 3 | Rê chuột **🔄** cho tooltip hiện, bấm. Ba nút của dòng thành **⏳**, cột Đang chạy ghi **⏳ Reload cookie (Flow + Gemini)…** rồi tự kiểm credit. | "Nút mũi tên xoay nạp lại cookie Flow và Gemini từ hồ sơ, rồi tự kiểm credit luôn trong một lượt. Dùng khi tài khoản báo hết hạn." |
| 4 | Bấm **🔍** dòng 2. Cột Credits và Trạng thái cập nhật. | "Nút kính lúp kiểm credit riêng dòng này." |
| 5 | Trong lúc dòng đang ⏳, bấm thử nút của dòng đó: không phản ứng, tooltip *“Đang … — đợi xong rồi bấm lại.”*. | "Dòng đang chạy thì ba nút khoá lại. Đợi xong rồi bấm." |

#### Chương 8 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải dòng 1. Menu mở. Khoanh nhóm đầu: **▶ Mở profile**, **🔄 Reload cookie (Flow + Gemini)**, **🧩 Tạo profile**, **🗑 Xoá acc**, **📂 Mở thư mục profile**. | "Chuột phải một dòng để mở menu. Nhóm đầu: mở hồ sơ, nạp lại cookie, tạo hồ sơ, xoá tài khoản, mở thư mục hồ sơ." |
| 2 | Rê chuột **🗑 Xoá acc** đang mờ (chưa tích), tooltip *“Xoá tài khoản chỉ nhận dòng ĐÃ TÍCH…”*. | "Mục mờ là chưa làm được. Rê chuột lên để đọc lý do. Xoá acc chỉ nhận dòng đã tích." |
| 3 | Bấm **📂 Mở thư mục profile**. Explorer mở thư mục hồ sơ (làm mờ đường dẫn). | "Mở thư mục hồ sơ của tài khoản trong Explorer." |
| 4 | Chuột phải lại → **🔍 Kiểm tra ▸**, lướt **Sống/chết**, **Credit**, **Loại tài khoản**, **Phiên đăng nhập**, **Proxy**. Bấm **Proxy** trên dòng có proxy. Nhật ký ghi IP ra ngoài. | "Nhóm Kiểm tra: sống chết, credit, loại tài khoản, phiên đăng nhập, và proxy. Kiểm proxy không mở trình duyệt, IP ra ngoài ghi ở nhật ký. Proxy hỏng thì trạng thái báo Proxy lỗi." |
| 5 | **📋 Copy ▸**, lướt các mục: Email, Mật khẩu, Mail khôi phục, **Mã 2FA (6 số, đang hiện)**, **mail\|pass\|2fa**, Proxy, Đường dẫn profile, **⚙️ Tuỳ chọn trường…**. Bấm **Email**. Nhật ký: *“📋 Đã chép 1 dòng vào clipboard.”* | "Nhóm Copy chép nhanh email, mật khẩu, mã 2FA đang hiện, hoặc cả bộ mail gạch pass gạch 2fa. Chọn nhiều dòng thì mỗi tài khoản một dòng." |
| 6 | Bấm **⚙️ Tuỳ chọn trường…**. Hộp **Copy tuỳ chọn trường** mở: chỉ danh sách trường, nút **↑ ↓**, **Dấu phân cách**, **Xem trước (tài khoản đầu tiên)** (làm mờ phần xem trước), nút **Chép 1 tài khoản**. Bấm **Huỷ**. | "Tuỳ chọn trường cho bạn tự chọn trường, thứ tự và dấu phân cách, có xem trước. Tool nhớ lựa chọn cho lần sau." |
| 7 | Lướt nhóm đăng nhập: **👤 Đăng nhập thủ công**, **🔐 Đăng nhập tự động (mail\|pass\|2fa)**. | "Hai cách đăng nhập lại: tự tay, hoặc để tool tự gõ bằng mật khẩu và khoá 2FA đã lưu." |
| 8 | Lướt nhóm cookie: **🔄 Reload cookie Flow**, **🔄 Tải lại cookie Gemini**, **📤 Xuất cookie ra tệp…**, **📥 Nhập cookie từ tệp…**, **💰 Kiểm tra Credit**. | "Nạp lại riêng cookie Flow hoặc Gemini, xuất cookie ra tệp để cất, nhập lại từ tệp. Tệp cookie là chìa khoá đăng nhập, không gửi cho người lạ." |
| 9 | Mở **✏️ Sửa ▸**: Email…, Mật khẩu…, Mail khôi phục…, Khoá xác minh 2 bước (2FA)…, Ghi chú…, **🗂 Mở hộp chỉnh sửa đầy đủ…**. Bấm **Ghi chú…**, gõ `test`, OK. Cột Ghi chú đổi. | "Sửa từng trường. Chọn nhiều dòng thì cùng một giá trị ghi cho tất cả, tiện cho ghi chú." |
| 10 | **🏷 Đánh dấu loại TK ▸** Ultra / Pro / Thường/Free / ✖ Xoá dấu. Chọn **Pro**. | "Tự đánh dấu loại tài khoản. Đánh dấu tay thì lần kiểm credit sau không ghi đè." |
| 11 | **📁 Chuyển vào nhóm ▸** → **＋ Nhóm mới…**, gõ `Nhom B`, OK. | "Gán nhóm, tạo nhóm mới, hoặc bỏ khỏi nhóm. Nhóm dùng để lọc." |
| 12 | Bấm **🔑 Đổi proxy…**. Hộp **🌐 Proxy riêng cho tài khoản** mở với hướng dẫn. Bấm Cancel. | "Đổi proxy cho tài khoản. Proxy mới có tác dụng từ lần mở trình duyệt sau. Không muốn gán tay từng tài khoản thì dùng Kho proxy, lát nữa mình nói." |
| 13 | Mở **🔄 Đổi user agent ▸** và **🔁 Chuyển trình duyệt ▸**, chỉ mục **🦊 Sang Firefox (mang cookie theo)** mờ trên tài khoản Firefox, rê chuột đọc lý do. Trên tài khoản Chrome, bấm **🌐 → 🦊 Sang Firefox (mang cookie theo)**, tua nhanh: cột **Trình duyệt** đổi thành **🦊 FF Portable** ngay khi xong. | "Đổi user agent, và chuyển tài khoản giữa Chrome với Firefox, mang theo phiên đăng nhập. Chuyển xong, cột Trình duyệt đổi ngay, không phải bấm làm mới. Mục nào không hợp thì mờ kèm lý do." |
| 14 | Chỉ **🔌 Bật dùng tài khoản**, **⛔ Tắt tài khoản**. | "Bật hoặc tắt nhiều tài khoản một lượt." |
| 15 | Mở **🧹 Dọn dẹp trình duyệt ▸**: **🧹 Xoá cache trình duyệt** sáng; ba mục **· sắp có** mờ. | "Xoá cache giữ nguyên đăng nhập, dùng khi hồ sơ phình to. Mục ghi sắp có là chưa có trong bản này." |
| 16 | Chỉ mục cuối **🗑 Xoá thư mục profile**. | "Xoá thư mục hồ sơ chỉ xoá hồ sơ trên máy, tài khoản vẫn ở lại, mở lại phải đăng nhập lại." |
| 17 | Tích 3 dòng, chuột phải vào một dòng trong số đó: nhãn ghi **(3 tài khoản)**, mục một-dòng ghi **(chỉ dòng đang trỏ)**. Đóng menu. Chuột phải vào dòng ngoài nhóm: nhãn không còn số. | "Chọn nhiều dòng rồi chuột phải vào một dòng trong nhóm, menu làm cho cả nhóm và ghi số tài khoản. Chuột phải dòng ngoài nhóm thì chỉ làm dòng đó." |

#### Chương 9 · Cài đặt, Quét Thư Mục, Profiles Đã Lưu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **⚙️ Cài đặt** ở thanh lọc. Hộp **⚙️ Cài đặt tab Tài khoản** mở. Chỉ nhóm **Trình duyệt**: ô **🌐 Chrome**, tích **Dùng Chrome có sẵn trên máy (mặc định)**, ô **🦊 Firefox Portable**, tích **Dùng bản đi kèm tool (mặc định)**, dòng **✅ Dùng được Firefox: …** (làm mờ đường dẫn). | "Hộp Cài đặt: đường dẫn Chrome và Firefox. Để mặc định là tool tự tìm Chrome và dùng Firefox đi kèm. Dòng xanh này báo Firefox dùng được." |
| 2 | Chỉ **Mặc định cho tài khoản mới** (🦊 Firefox Portable). | "Trình duyệt chọn sẵn khi thêm tài khoản mới. Không đổi trình duyệt của tài khoản đang có." |
| 3 | Chỉ **Số trình duyệt mở cùng lúc** = 5 cửa sổ, đọc dòng ghi chú. | "Số cửa sổ mở cùng lúc khi mở hay đăng nhập nhiều tài khoản. Mặc định năm, máy yếu thì để thấp." |
| 4 | Chỉ ô **Hiện mật khẩu trong bảng** (đang bật) và lưới **Cột hiển thị**: bốn ô mờ khoá, các ô nền vàng. Tích **Thêm lúc** rồi **Lưu**. Bảng có thêm cột **Thêm lúc**, Nhật ký ghi “✅ Đã lưu Cài đặt tab Tài khoản”. | "Chọn cột muốn hiện. Bốn cột ô tích, Email, Dùng, Trạng thái luôn hiện. Ô nền vàng là cột mặc định ẩn. Lưu xong bảng đổi ngay." |
| 5 | Mở lại Cài đặt, bỏ tích **Thêm lúc**, **Lưu**. | "Cài đặt được nhớ qua lần mở tool. Lưu ý: không bật cột Mật khẩu khi đang quay màn hình." |
| 6 | Bấm **🔎 Quét Thư Mục**. Nhật ký “🔍 Đang quét thư mục hồ sơ...”. Hộp **Quét thư mục hồ sơ** mở (hoặc thông báo “khớp nhau”). Chỉ **📁 Thư mục có trên đĩa mà chưa có tài khoản**, **⚠ Tài khoản không còn thư mục hồ sơ — chỉ ĐÁNH DẤU** và dòng chữ đỏ, nút **Tích hết** / **Bỏ tích hết**. | "Quét Thư Mục so thư mục hồ sơ trên đĩa với danh sách. Thư mục lạ thì mời bạn thêm vào. Tài khoản mất thư mục thì chỉ đánh dấu ở ghi chú, không bao giờ xoá." |
| 7 | Bấm **Áp dụng**. Hộp tổng kết hiện. Tài khoản mới vào bảng. | "Áp dụng là thêm và đánh dấu theo các dòng đã tích." |
| 8 | Bấm **📁 Profiles Đã Lưu**. Hộp mở: tiêu đề **📋 Danh Sách Profiles — 🦊 Firefox: … · 🌐 Chrome: …**, ô **Hiện**, danh sách (làm mờ đường dẫn). Đổi ô **Hiện** sang **🦊 Chỉ Firefox Portable**. Chọn một hồ sơ Firefox: nút đổi thành **🦊 Mở Firefox**, **🍪 Lưu phiên đăng nhập**; chọn hồ sơ Chrome: **🌐 Mở Chrome**, **🔐 Lấy Token**. | "Profiles Đã Lưu liệt kê mọi hồ sơ Chrome và Firefox trên máy. Chữ nút đổi theo loại hồ sơ: mở trình duyệt, hoặc lưu phiên đăng nhập trong hồ sơ vào tài khoản." |
| 9 | Chỉ **🗑️ Xóa Profile** (không bấm), bấm **❌ Đóng**. | "Xoá Profile xoá sạch hồ sơ, kèm cả tài khoản nếu có. Không hoàn tác được." |

#### Chương 9b · Proxy riêng và Kho proxy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ cột **Proxy**: một dòng có proxy (làm mờ), các dòng khác **—**. | "Mỗi tài khoản có thể có proxy riêng. Gạch ngang là đi thẳng bằng mạng của máy." |
| 2 | Chọn 2 dòng, chuột phải → **🔑 Đổi proxy cho 2 tài khoản…**, chỉ ô dán mỗi dòng một proxy, bấm Cancel. | "Đổi cho nhiều tài khoản một lượt: mỗi dòng một proxy, khớp theo thứ tự tài khoản trong hộp." |
| 3 | Sang tab **🔥 Tạo Image**, thẻ **⚙️ Cài đặt**, chỉ hàng **🌐 Lấy proxy ngẫu nhiên từ kho** và nút **Kho proxy…**. | "Có nhiều tài khoản mà không muốn gán tay từng cái thì dùng Kho proxy: dán danh sách một lần, tích ô này, tool tự bốc mỗi tài khoản một IP." |
| 4 | Chú thích chữ: *Proxy riêng luôn được ưu tiên · Kho chỉ cấp IP cho tài khoản chưa có proxy riêng · Kho chỉ dùng cho tài khoản Google Flow*. | "Proxy riêng luôn được ưu tiên. Kho chỉ cấp IP cho tài khoản chưa có proxy riêng, và chỉ dùng cho tài khoản Google Flow. Cách dùng kho có video riêng." |
| 5 | Chú thích chữ: *Google báo “hoạt động bất thường” → đổi IP → tài khoản nghỉ 2 → 5 → 10 phút → gửi thử 1 ảnh*. | "Bị Google báo hoạt động bất thường, tool tự đổi IP, vẫn bị thì cho tài khoản nghỉ hai, năm, rồi mười phút và gửi thử một ảnh. Trạng thái nghỉ chỉ hiện ở nhật ký tab đang chạy, không hiện ở cột Trạng thái và không tắt công tắc Dùng." |

#### Chương 10 · Nhật ký và thanh trạng thái

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ dải xanh **📊 Tổng: 5 \| 🔌 Đang dùng: 3 / 5 \| ✅ Đã đăng nhập \| ▶ Đang chạy: 0 / 5 luồng \| 💰 Credits \| 📁 Profiles \| 🦊 Firefox · 🌐 Chrome**. | "Dải tổng kết: tổng số tài khoản, số đang dùng, số đã đăng nhập, số đang chạy trên trần, tổng credit, số hồ sơ và số tài khoản mỗi trình duyệt." |
| 2 | Chỉ dải **▸ Nhật ký — N dòng, không có lỗi**, dòng chữ mới nhất bên cạnh. Bấm dải, khung mở. | "Nhật ký ở cuối tab, thường thu gọn. Bấm vào để mở." |
| 3 | Chỉ nút **Chép toàn bộ**, **Xoá**. | "Chép toàn bộ để gửi cho bên hỗ trợ khi cần. Xoá để làm sạch nhật ký." |
| 4 | Quay lại cảnh có lỗi (ví dụ kiểm proxy hỏng): dải chuyển đỏ **[1 lỗi] — tự mở vì có lỗi mới**. | "Có lỗi mới thì nhật ký tự mở và báo số lỗi, để bạn không bỏ sót." |
| 5 | Chỉ chữ bên phải dải **▶ Đang chạy 1 / 2 việc** rồi **✔ 2 việc đã xong**. | "Bên phải dải báo đang chạy mấy việc và kết quả khi xong." |

#### Chương 11 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Lọc **Tất cả trạng thái** → **⚠️ Token hết hạn** (hoặc dòng Cần đăng nhập). | "Làm một vòng quản lý thường ngày. Lọc ra tài khoản có vấn đề." |
| 2 | Bấm **🔄** ở dòng đó. Dòng vàng, ⏳, rồi trạng thái thành **✅ Hoạt động**, Credits có số. | "Bấm nạp lại cookie. Tool lấy cookie mới rồi tự kiểm credit." |
| 3 | (Nếu vẫn hỏng) chuột phải → **🔐 Đăng nhập tự động (mail\|pass\|2fa)**, tua nhanh, trạng thái về Hoạt động. | "Vẫn hỏng thì cho tool đăng nhập lại tự động." |
| 4 | Bật công tắc **Dùng** dòng đó. Trả bộ lọc về **Tất cả trạng thái**. | "Bật lại công tắc Dùng." |
| 5 | Bấm vào dòng 1, giữ Shift bấm dòng 5 để chọn cả bảng, bấm **💰 Kiểm Tra Credit Đã Chọn**, tua nhanh. Con đếm và dải tổng kết cập nhật. | "Trước mỗi mẻ tạo ảnh lớn, chọn hết rồi kiểm credit. Tài khoản hết credit tự tắt, bạn chỉ việc chạy mẻ." |

#### Chương 12 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp *“Chưa tích dòng nào — kiểm tra credit cả N tài khoản?”*. | "Gặp câu hỏi chưa tích dòng nào: bấm Không, tích dòng cần làm rồi bấm lại. Muốn làm cả bảng thì bấm Có." |
| 2 | Trạng thái **⛔ Hết credit · đã tắt**, rê chuột đọc tooltip. | "Tài khoản tự tắt kèm chữ hết credit hay hết phiên: xử lý xong nhớ bật lại công tắc Dùng." |
| 3 | Trạng thái **❓ Chưa tạo profile**, chuột phải → **🧩 Tạo profile**. | "Báo chưa tạo profile: chuột phải, chọn Tạo profile trước khi mở trình duyệt." |
| 4 | Nhật ký dòng *“⏭ … đang bận (…). Đợi xong rồi bấm lại — tool đã nhận lệnh trước đó.”* | "Nhật ký báo đang bận: tool đã nhận lệnh trước, đừng bấm thêm." |
| 5 | Trạng thái **🌐 Proxy lỗi**. | "Báo Proxy lỗi: đổi proxy rồi kiểm tra lại proxy." |
| 6 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V7 · `accounts-google-auto` · Thêm tài khoản Google tự động

- **Trang web**: Tài khoản → Google Flow → tab Tự động (và mục "Hộp 🤖 Thêm Tài Khoản Tự Động")
- **Độ dài**: khoảng 7–8 phút (chia 6 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68, tab **🎬 Google Flow** có 1–2 tài khoản sẵn để bảng không trống.
  - 1 tài khoản Google demo `ten.demo@gmail.com` có mật khẩu và **khoá 2FA** (chuỗi `ABCD EFGH IJKL MNOP`, lấy lúc bật xác minh 2 bước). Nên đăng nhập thử trước một lần trên máy quay để Google ít hỏi xác minh.
  - Một proxy demo `1.2.3.4:8080` (không bắt buộc).
  - Cài đặt tab Tài khoản: **Mặc định cho tài khoản mới** = 🦊 Firefox Portable.
  - **Bảo mật**: làm mờ email, **mật khẩu** (dù ô đang che, khi bấm 👁️ là lộ), **khoá 2FA**, proxy user:pass, và mọi trang Google có email/số điện thoại. Không mở hộp **👤 Chi tiết tài khoản** (hiện mật khẩu và mã 2FA); nếu cần cho thấy thì làm mờ cả hộp. Không quay tab Cài Đặt có license key; lỡ lộ `LVC-XXXX-XXXX` thì làm mờ.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Mở hộp thêm tự động · 00:40 Từng ô trong hộp · 03:00 Làm thật từ đầu đến cuối · 05:30 Sau khi đăng nhập · 06:20 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bảng có dòng mới **✅ Hoạt động**, cột **Credits** có số, công tắc **● Bật** (email làm mờ). | "Chỉ cần email, mật khẩu và khoá 2FA, tool tự đăng nhập, tự lấy cookie và tự kiểm credit." |

#### Chương 1 · Mở hộp thêm tự động

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **👤 Tài Khoản → 🎬 Google Flow**, chỉ nút xanh **🤖 Thêm Tài Khoản Tự Động**. | "Vào Tài Khoản, tab Google Flow, bấm Thêm Tài Khoản Tự Động." |
| 2 | Bấm. Hộp **🤖 Thêm Tài Khoản Tự Động** mở. | "Hộp thêm tài khoản tự động hiện ra." |

#### Chương 2 · Từng ô trong hộp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ khung lời dặn nền xanh, đọc chữ. | "Khung xanh trên cùng nói trước tool sẽ làm gì." |
| 2 | Mở ô **🧭 Trình duyệt**: 🦊 Firefox Portable / 🌐 Chrome. Chọn Chrome: khung lời dặn đổi chữ. Chọn lại Firefox Portable. | "Chọn trình duyệt. Firefox Portable đi kèm tool, gặp bước xác minh thì cửa sổ đứng chờ bạn làm tay. Chrome thì gặp bước lạ là dừng và báo. Khuyên để Firefox Portable." |
| 3 | Gõ email vào **📧 Email** (làm mờ). | "Điền email Google." |
| 4 | Gõ mật khẩu vào **🔑 Password**. Bấm **👁️**: chữ hiện, nút thành **🔒** (làm mờ ô). Bấm lại để che. | "Điền mật khẩu. Nút con mắt để xem lại chữ vừa gõ, bấm lần nữa để che." |
| 5 | Chỉ ô **🔐 Khoá 2FA**, đọc chữ gợi ý *“(Tuỳ chọn) khoá 2FA — chuỗi chữ A–Z và số 2–7”*. Chèn chú thích: `ABCD EFGH …` đúng, mã `123456` sai. Dán khoá (làm mờ). | "Khoá 2FA là chuỗi bí mật Google đưa lúc bạn bật xác minh hai bước, chỉ có chữ và số từ hai đến bảy. Không phải mã sáu số trên điện thoại. Có khoá này thì tool tự sinh mã mỗi lần đăng nhập." |
| 6 | Gõ `123456` vào ô 2FA, bấm OK. Hộp *“Khoá 2FA sai dạng”* hiện. Bấm OK, dán lại khoá đúng. | "Dán nhầm mã sáu số thì tool báo khoá sai dạng ngay." |
| 7 | Chỉ ô **🌐 Proxy**, bấm nút **?**: hộp hướng dẫn proxy hiện, đọc lướt, đóng. Gõ `1.2.3.4:8080` (hoặc để trống). | "Proxy riêng cho tài khoản, không bắt buộc. Nút chấm hỏi giải thích cách ghi. Để trống là đi thẳng mạng của máy." |
| 8 | Chỉ nút **OK** / **Cancel**. Xoá email, bấm OK: *“Vui lòng nhập email!”*. Gõ lại email. | "Thiếu email hay mật khẩu thì tool nhắc ngay." |

#### Chương 3 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **OK**. Hộp đóng, bảng có dòng mới, cột **Đang chạy** ghi **⏳ Đăng nhập tự động (mail\|pass\|2fa)…**, nền vàng. Nhật ký: “🦊 Bắt đầu đăng nhập tự động bằng Firefox: …”. | "Bấm OK. Tool lưu tài khoản rồi bắt đầu đăng nhập. Cột Đang chạy cho biết đang làm gì." |
| 2 | Cửa sổ Firefox tự gõ email, mật khẩu, mã 2FA (tua nhanh, làm mờ). | "Tool tự gõ email, mật khẩu và mã hai bước." |
| 3 | (Nếu có) Google hỏi captcha hoặc bấm “Có” trên điện thoại: cửa sổ đứng chờ. Làm tay trên điện thoại. | "Nếu Google đòi xác minh thêm như captcha hay bấm Có trên điện thoại, cửa sổ đứng chờ bạn làm ngay trên đó, tối đa mười phút. Làm xong, tool tự đi tiếp." |
| 4 | Cửa sổ đóng. Cột Đang chạy lần lượt **⏳ Reload cookie (Flow + Gemini)…** rồi **⏳ Kiểm credit…**. Nhật ký: “🔄 Đăng nhập xong — tự lấy cookie Flow + Gemini rồi kiểm credit.” | "Đăng nhập xong, tool tự lấy cookie Flow và Gemini, rồi tự kiểm credit. Bạn không phải bấm gì thêm." |
| 5 | Trạng thái **✅ Hoạt động**, Credits có số. Nhật ký: “✅ …: phiên hợp lệ — còn … credit.” | "Trạng thái Hoạt động, có số credit, là xong." |
| 6 | Bấm công tắc **Dùng** cho **● Bật** (nếu đang tắt), con đếm tăng. | "Kiểm tra công tắc Dùng đang bật để tài khoản được dùng khi tạo ảnh." |

#### Chương 4 · Sau khi đăng nhập

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột ô **Loại TK** (Pro/Ultra/Free). | "Cột Loại tài khoản tự điền gói của tài khoản." |
| 2 | Chuột phải → **📋 Copy ▸ Mã 2FA (6 số, đang hiện)**, Nhật ký báo đã chép. | "Cần mã hai bước để đăng nhập ở chỗ khác thì chuột phải, Copy, Mã 2FA đang hiện. Mã đổi mỗi ba mươi giây, dán ngay." |
| 3 | Chỉ menu chuột phải **🔐 Đăng nhập tự động (mail\|pass\|2fa)**. | "Sau này tài khoản hết phiên, chỉ cần chuột phải chọn Đăng nhập tự động, tool làm lại y như vừa rồi." |

#### Chương 5 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trạng thái **🔑 Sai mật khẩu** (dựng cảnh hoặc chèn ảnh), rê chuột đọc lý do. | "Báo Sai mật khẩu: chuột phải, Sửa, Mật khẩu, nhập lại rồi đăng nhập tự động lại." |
| 2 | Trạng thái **🔑 Sai mã 2FA**. | "Báo Sai mã 2FA: kiểm tra lại khoá 2FA, và đồng hồ máy tính phải đúng giờ." |
| 3 | Trạng thái **📱 Cần quét QR** / **✋ Cần xác minh**. | "Báo cần quét QR hay cần xác minh: bấm nút play mở hồ sơ, làm theo Google, đóng cửa sổ rồi bấm nút nạp lại." |
| 4 | Trạng thái **📧 Cần OTP**. | "Cần OTP nghĩa là Google gửi mã về mail khôi phục." |
| 5 | Trạng thái **⛔ Google tạm chặn**. | "Google tạm chặn: cho tài khoản nghỉ, dùng tài khoản khác." |
| 6 | Hộp *“… đã có trong bảng và đang chạy Chrome…”*. | "Email đã có trong bảng ở trình duyệt khác thì tool không thêm trùng. Muốn đổi trình duyệt, chuột phải chọn Chuyển trình duyệt." |
| 7 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V8 · `accounts-google-manual` · Thêm tài khoản Google thủ công

- **Trang web**: Tài khoản → Google Flow → tab Thủ công (và mục "Hộp ➕ Thêm Tài Khoản Thủ Công", "Hộp 👤 Chi tiết tài khoản", "Hộp ✏️ Chỉnh Sửa Tài Khoản")
- **Độ dài**: khoảng 8–9 phút (chia 7 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68. 2 tài khoản Google demo `ten.demo3@gmail.com` (quay phần Firefox) và `ten.demo4@gmail.com` (quay phần Chrome). Chrome đã cài trên máy.
  - **Bảo mật**: làm mờ email, mật khẩu, mọi trang Google có email/số điện thoại. Chương về **hộp Chi tiết** và **hộp Chỉnh Sửa**: hai hộp này **hiện mật khẩu và khoá 2FA rõ chữ** — dùng tài khoản demo vứt đi, và **làm mờ toàn bộ vùng giá trị** (khối CHÉP NHANH, MÃ 2FA, TOÀN BỘ THÔNG TIN, các ô của hộp Chỉnh Sửa) khi dựng. Nếu không chắc làm mờ được, bỏ chương 4–5 và chèn ảnh chụp đã che từ trang web. Không quay tab Cài Đặt có license key.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Hộp thêm thủ công · 01:30 Làm thật với Firefox Portable · 03:30 Làm thật với Chrome · 05:00 Hộp Chi tiết · 06:30 Hộp Chỉnh Sửa · 07:30 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hai dòng mới **✅ Hoạt động**, một 🦊 FF Portable, một 🌐 Chrome. | "Tự đăng nhập trên trình duyệt, tool lo phần lưu phiên. Không cần đưa mật khẩu cho tool." |

#### Chương 1 · Hộp thêm thủ công

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm nút cam **➕ Thêm Tài Khoản Thủ Công**. Hộp mở, khung lời dặn nền cam. | "Bấm Thêm Tài Khoản Thủ Công. Khung cam nói trước tool sẽ làm gì." |
| 2 | Mở **🧭 Trình duyệt**, đổi qua lại, khung lời dặn đổi chữ. | "Chọn trình duyệt. Firefox: đăng nhập xong đóng cửa sổ là tool tự lưu. Chrome: đóng cửa sổ rồi phải bấm nạp lại cookie." |
| 3 | Chỉ **📧 Email** (bắt buộc), **🔑 Password** với chữ mờ *(Tuỳ chọn - để lưu lại)*, nút **👁️**. | "Email bắt buộc. Mật khẩu không bắt buộc, điền vào để lưu lại cho lần sau." |
| 4 | Chỉ **🌐 Proxy** và nút **?**. | "Proxy nên điền ngay từ đầu, để lần đăng nhập đầu tiên đã đi đúng proxy." |

#### Chương 2 · Làm thật với Firefox Portable

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chọn 🦊 Firefox Portable, gõ email (làm mờ), bấm **OK**. Nhật ký: “🦊 Tạo hồ sơ Firefox thủ công cho: …”. Dòng mới, cột Đang chạy **⏳ Đăng nhập thủ công…**. | "Chọn Firefox, điền email, bấm OK." |
| 2 | Firefox mở trang đăng nhập Google. Đăng nhập tay (tua nhanh, làm mờ). | "Tool mở trang đăng nhập Google trong hồ sơ mới. Bạn đăng nhập như bình thường, kể cả quét QR hay nhập mã." |
| 3 | Vào được trang Google, **đóng cửa sổ Firefox**. | "Đăng nhập xong thì đóng cửa sổ. Tool chờ bạn tối đa mười lăm phút." |
| 4 | Cột Đang chạy chuyển **⏳ Reload cookie (Flow + Gemini)…** rồi **⏳ Kiểm credit…**; trạng thái **✅ Hoạt động**. | "Đóng cửa sổ là tool tự lưu phiên, tự lấy cookie Flow, Gemini và tự kiểm credit." |

#### Chương 3 · Làm thật với Chrome

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **➕ Thêm Tài Khoản Thủ Công** → chọn 🌐 Chrome, email thứ hai, **OK**. Nhật ký: “➕ Tạo profile thủ công cho: …”, rồi “✅ Profile đã mở. Hãy đăng nhập Google trong trình duyệt.” | "Với Chrome cũng vậy: chọn Chrome, điền email, OK." |
| 2 | Chrome mở, đăng nhập tay (tua nhanh, làm mờ), đóng cửa sổ. | "Đăng nhập trong cửa sổ Chrome rồi đóng lại." |
| 3 | Chuột phải dòng đó → **🔄 Reload cookie (Flow + Gemini)**. Cột Đang chạy ⏳, rồi bấm **🔍** để kiểm credit. Trạng thái **✅ Hoạt động**. | "Với Chrome, đóng cửa sổ xong phải chuột phải, chọn Reload cookie để tool lấy phiên. Rồi kiểm credit." |
| 4 | Bật công tắc **Dùng** cả hai dòng. | "Nhớ bật công tắc Dùng." |

#### Chương 4 · Hộp Chi tiết (làm mờ toàn bộ giá trị)

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **Nhấp đúp** dòng Firefox. Hộp **👤 Chi tiết tài khoản** mở (làm mờ mọi giá trị). | "Nhấp đúp vào dòng để mở hộp Chi tiết. Lưu ý: hộp này hiện mật khẩu và mã 2FA, đừng mở khi đang chia sẻ màn hình." |
| 2 | Chỉ đầu hộp: email, loại TK, **Bật**, trạng thái, đang chạy / đã đóng. Chỉ **dòng a / b** và hai nút **◀ ▶**, bấm **▶**: hộp chuyển sang dòng dưới. Bấm **◀** quay lại. | "Đầu hộp tóm tắt tài khoản. Hai nút mũi tên chuyển sang dòng trên, dòng dưới trong bảng, chỉ đi qua dòng đang hiện." |
| 3 | Khối **CHÉP NHANH — ĐỂ ĐĂNG NHẬP TAY**: bấm **📋 email \| mật khẩu \| 2fa**, nút đổi **✓ Đã chép**. Chỉ **Chỉ email**, **Chỉ mật khẩu**, **Mail khôi phục**. | "Khối chép nhanh để đăng nhập tay: một nút chép cả email, mật khẩu và mã 2FA đang hiện, ngăn bằng gạch đứng. Hoặc chép từng thứ. Chép xong nút báo đã chép." |
| 4 | Khối **MÃ 2FA — TÍNH NGAY TẠI ĐÂY**: mã 6 số, đếm ngược, thanh thời gian; đợi tới dưới 5 giây cho chữ chuyển đỏ. | "Mã 2FA tính ngay trong hộp, đổi mỗi ba mươi giây. Chữ chuyển đỏ là sắp hết hạn, đợi mã mới rồi hãy chép." |
| 5 | Khối **TOÀN BỘ THÔNG TIN**: lướt các dòng, bấm nút **🔒/👁** cạnh Mật khẩu để che/hiện. Chỉ nút 📋 dòng Cookie. | "Toàn bộ thông tin, mỗi dòng một nút chép. Mật khẩu và khoá 2FA có nút con mắt để che hoặc hiện. Nút chép dòng Cookie chép cả bộ cookie dạng JSON." |
| 6 | Chỉ chân hộp **▶ Mở profile**, **👤 Đăng nhập thủ công**, **✏️ Sửa**, **Đóng**. Kéo hộp sang bên, bấm vào bảng: vẫn bấm được. | "Chân hộp: mở hồ sơ, đăng nhập thủ công, sửa, đóng. Hộp này không khoá tool, bạn vẫn bấm được bảng và cửa sổ trình duyệt." |

#### Chương 5 · Hộp Chỉnh Sửa (làm mờ toàn bộ giá trị)

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trong hộp Chi tiết bấm **✏️ Sửa**. Hộp **✏️ Chỉnh Sửa Tài Khoản** mở (làm mờ các ô). | "Nút Sửa mở hộp Chỉnh Sửa. Hộp này cũng hiện mật khẩu rõ chữ." |
| 2 | Chỉ lần lượt **📧 Email**, **🔑 Mật khẩu**, **📨 Mail khôi phục**, **🔢 Khoá 2FA**, **🔐 Token**, **🌐 Proxy**, mỗi ô có nút 📋. | "Sửa từng trường, mỗi ô có nút chép." |
| 3 | Bấm **📋 Chép mail \| pass \| 2fa**, nút đổi **✓ Đã chép**. | "Nút này chép email, mật khẩu và khoá 2FA một lần." |
| 4 | Gõ proxy sai `abc` → **OK**: hộp *“Proxy sai dạng”*. Sửa lại, **Cancel**. | "Gõ proxy sai dạng thì tool báo và giữ hộp mở, không mất dữ liệu cũ." |

#### Chương 6 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhật ký *“Chưa đăng nhập xong…”* hoặc trạng thái **❌ Lỗi** sau 15 phút. | "Để cửa sổ mở quá lâu mà chưa đăng nhập thì tool thôi chờ. Chuột phải, Đăng nhập thủ công để làm lại." |
| 2 | Trạng thái **🔒 Cần đăng nhập** trên dòng Chrome. | "Dòng Chrome báo cần đăng nhập: có thể bạn chưa bấm Reload cookie sau khi đóng cửa sổ." |
| 3 | Trạng thái **⚠️ Hết hạn**. | "Báo Hết hạn: bấm nút nạp lại ở cột Hành động." |
| 4 | Hộp Chi tiết dòng *“Không mở được mật khẩu đã lưu — dữ liệu này được khoá theo máy…”* (chèn ảnh). | "Chép tool sang máy khác thì mật khẩu cũ không mở được. Bấm Sửa và nhập lại trên máy mới." |
| 5 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V9 · `accounts-google-bulk` · Thêm tài khoản Google hàng loạt

- **Trang web**: Tài khoản → Google Flow → tab Hàng loạt (và mục "Hộp Thêm hàng loạt tài khoản", "Hộp Copy tuỳ chọn trường")
- **Độ dài**: khoảng 9–10 phút (chia 7 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68.
  - Tệp `D:\LVC_Demo\tai_khoan_demo.xlsx` (hoặc `.txt`) với **3 tài khoản demo**, cột: email | mật khẩu | mail khôi phục | khoá 2FA | proxy. Một dòng chỉ có email (để thấy tài khoản không tự đăng nhập). Thêm sẵn 2 dòng lỗi để quay báo lỗi: một dòng email sai `ten.demo@gmail` và một dòng trùng email đã có trong bảng.
  - Một tệp thứ hai đảo thứ tự cột (proxy trước, email sau) để quay đoạn tool tự nhận cột.
  - **Bảo mật**: làm mờ **toàn bộ danh sách dán** (ô dán, bảng xem trước, khung lỗi đỏ/vàng có nguyên văn dòng), email trong bảng, hộp tổng kết. Không mở hộp Chi tiết. Không quay tab Cài Đặt có license key.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Mở hộp hàng loạt · 00:40 Từng ô trong hộp · 04:00 Làm thật từ đầu đến cuối · 06:30 Kiểm credit cả mẻ · 07:30 Chép danh sách ra · 08:30 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bảng có thêm 3 dòng mới **✅ Hoạt động**, có credit (làm mờ email). | "Dán cả danh sách một lần, tool tự nhận cột, tự thêm và tự đăng nhập từng tài khoản." |

#### Chương 1 · Mở hộp hàng loạt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột **📋 Thêm Hàng Loạt** cho tooltip hiện, bấm. Hộp **Thêm hàng loạt tài khoản** mở. | "Bấm Thêm Hàng Loạt." |
| 2 | Đọc lướt dòng hướng dẫn trên cùng. | "Mỗi dòng một tài khoản: email, mật khẩu, 2FA, cookie, proxy, token, thứ tự nào cũng được. Chỉ email là bắt buộc." |

#### Chương 2 · Từng ô trong hộp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **🧭 Trình duyệt cho cả mẻ**, chọn 🦊 Firefox Portable. | "Chọn trình duyệt cho cả mẻ. Mọi tài khoản dán vào dùng trình duyệt này." |
| 2 | Chỉ ô dán trống với chữ mẫu mờ. Dòng tổng kết ghi **Chưa dán gì.**, nút **Thêm** mờ. | "Ô dán có sẵn ví dụ mờ. Chưa dán gì thì nút Thêm còn mờ." |
| 3 | Chép 5 dòng từ Excel, dán (làm mờ). Dòng *“Nhận ra 5 dòng, 5 cột, phân cách bằng Tab — đoán sai cột nào thì đổi ở ô chọn”* hiện. | "Dán vào. Chép thẳng từ Excel cũng được, tool nhận ra các cột cách nhau bằng Tab." |
| 4 | Chỉ ô **Phân cách**: Tự nhận / dấu "\|" / Tab / dấu ":". | "Ô Phân cách để Tự nhận là đủ. Chỉ chọn tay khi tool đoán sai." |
| 5 | Chỉ bảng xem trước: hàng đầu là ô chọn loại cột (Email, Mật khẩu, Email khôi phục, 2FA, Proxy…), bên dưới 5 dòng đầu. | "Bảng xem trước: hàng đầu cho biết tool hiểu mỗi cột là gì, bên dưới là vài dòng đầu." |
| 6 | Đổi một cột sang **Mật khẩu** trùng với cột khác: dòng tổng kết đỏ *“Hai cột cùng là "Mật khẩu" — đổi một cột sang loại khác.”*, nút Thêm mờ. Đổi lại đúng. | "Hai cột cùng một loại thì tool báo đỏ và không cho thêm. Đổi lại cho đúng." |
| 7 | Mở ô chọn của một cột, lướt cả danh sách: Email, Tài khoản / UID, Mật khẩu, Email khôi phục, 2FA, Cookie, Proxy, Token, Ghi chú, **Bỏ qua cột này**. | "Có cả cookie, token, ghi chú. Cột không cần thì chọn Bỏ qua cột này." |
| 8 | Chỉ dòng tổng kết **3 dòng dùng được · 2 dòng bị bỏ qua** và khung vàng *“Mấy dòng này sẽ KHÔNG được thêm:”* với *dòng 4: email sai dạng*, *dòng 5: email trùng với tài khoản đã có*. | "Dòng nào lỗi, tool nói rõ số dòng và lý do ngay trong hộp, không lặng lẽ bỏ qua." |
| 9 | Bấm **Proxy ghi thế nào?**, đọc lướt, đóng. Chỉ dòng chữ xám nói chỗ lưu (mật khẩu và 2FA mã hoá). | "Nút này nhắc cách ghi proxy. Mật khẩu và 2FA được mã hoá khi lưu." |
| 10 | Chỉ nút **Huỷ** và **Thêm 3 tài khoản**. | "Nút Thêm ghi rõ sẽ thêm bao nhiêu tài khoản." |

#### Chương 3 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Huỷ**, mở lại, dán tệp thứ hai (cột đảo thứ tự). Bảng xem trước vẫn nhận đúng cột. | "Thử với tệp có cột đảo lộn: tool vẫn tự nhận đúng email, mật khẩu, proxy." |
| 2 | Bấm **Thêm 3 tài khoản**. Nhật ký: “➕ Thêm hàng loạt: 3 tài khoản (Firefox Portable)...”, “➕ Đã thêm …”. Hộp **Thêm hàng loạt** báo *“Đã thêm 3 tài khoản. Tool đang tự đăng nhập 2 tài khoản vừa thêm…”*. | "Bấm Thêm. Tool thêm xong rồi tự đăng nhập các tài khoản có mật khẩu." |
| 3 | Nhật ký: *“ℹ️ 1 tài khoản vừa thêm chưa có mật khẩu nên không tự đăng nhập…”*. | "Tài khoản không có mật khẩu thì tool không tự đăng nhập, bạn đăng nhập thủ công sau." |
| 4 | Tua nhanh: các dòng lần lượt ⏳ Đăng nhập tự động, captcha hiện thì bấm “Tôi không phải là rô-bốt”. | "Tool đăng nhập lần lượt, số cửa sổ cùng lúc theo Cài đặt. Gặp captcha thì cửa sổ hiện lên, bạn bấm giúp ô tôi không phải rô-bốt, tool làm tiếp." |
| 5 | Hộp **Đăng nhập sau khi thêm hàng loạt**: *“2 tài khoản đã vào được. 0 tài khoản cần bạn làm tiếp…”* (hoặc danh sách cần làm tiếp). Nhật ký dòng *“📋 Đăng nhập sau khi thêm hàng loạt: …”*. | "Hết lượt, tool tổng kết tài khoản nào vào được, tài khoản nào cần bạn quét mã hay xác minh, kèm cách làm." |
| 6 | Dòng không có mật khẩu: chuột phải → **👤 Đăng nhập thủ công**, tua nhanh. | "Dòng chưa có mật khẩu thì chuột phải, Đăng nhập thủ công." |

#### Chương 4 · Kiểm credit cả mẻ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm dòng mới đầu, giữ Shift bấm dòng mới cuối. Bấm **💰 Kiểm Tra Credit Đã Chọn**. Tua nhanh, Credits có số. | "Chọn cả mẻ vừa thêm rồi kiểm credit. Tài khoản hết credit hay hết phiên tự tắt và ghi lý do." |
| 2 | Bật công tắc **Dùng** cho các dòng đang tắt, hoặc chuột phải → **🔌 Bật dùng tài khoản (3 tài khoản)**. | "Bật dùng cả mẻ bằng chuột phải cho nhanh." |
| 3 | Chuột phải → **📁 Chuyển vào nhóm ▸ ＋ Nhóm mới…**, gõ `Me 21-11`. | "Mẹo: gán cả mẻ vào một nhóm để sau này lọc ra cho dễ." |

#### Chương 5 · Chép danh sách ra

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Giữ nguyên 3 dòng đã chọn, chuột phải → **📋 Copy ▸ ⚙️ Tuỳ chọn trường… (3 tài khoản)**. Hộp **Copy tuỳ chọn trường** mở. | "Muốn xuất ngược danh sách ra Excel thì dùng Copy tuỳ chọn trường." |
| 2 | Tích **Email**, **Proxy**, bỏ tích **Mật khẩu**, **Khoá 2FA**. Kéo **Proxy** lên đầu, hoặc bấm **↑**. | "Tích trường cần chép, kéo hoặc bấm mũi tên để đổi thứ tự." |
| 3 | Ô **Dấu phân cách** → **Tab (dán vào Excel)**. Dòng **Xem trước** đổi (làm mờ). Thử **Tự gõ…**, gõ `----`. Trả về Tab. | "Chọn dấu phân cách. Chọn Tab để dán thẳng vào Excel. Có ô Tự gõ nếu cần dấu riêng. Dòng xem trước cho thấy kết quả." |
| 4 | Bấm **Chép 3 tài khoản**. Nhật ký *“📋 Đã chép 3 dòng (…) vào clipboard.”*. Dán vào Excel (làm mờ). | "Bấm Chép, mỗi tài khoản một dòng. Tool nhớ lựa chọn cho lần sau." |

#### Chương 6 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Khung vàng *“dòng 3: thiếu email”*. | "Thiếu email: mỗi dòng phải có email. Kiểm tra lại cột email có bị chọn thành loại khác không." |
| 2 | *“email trùng với tài khoản đã có”* / *“email trùng với dòng 2 ở trên”*. | "Email trùng: tài khoản đã có trong bảng hoặc lặp lại trong danh sách, tool bỏ qua dòng đó." |
| 3 | *“proxy sai dạng: … — cần ip:port, user:pass@ip:port hoặc ip:port:user:pass”*. | "Proxy sai dạng: sửa lại theo đúng mẫu." |
| 4 | *“mã 2FA sai dạng: … — chỉ gồm chữ A–Z và số 2–7…”*. | "Mã 2FA sai dạng: bạn dán nhầm mã sáu số. Cần khoá bí mật." |
| 5 | *“cookie không đọc được — cần chuỗi "SID=…; HSID=…" hoặc JSON xuất từ Cookie-Editor”*. | "Cookie không đọc được: dán đúng chuỗi cookie hoặc JSON xuất từ Cookie-Editor." |
| 6 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V10 · `accounts-muse` · Thêm tài khoản Muse AI

- **Trang web**: Tài khoản → Muse AI
- **Độ dài**: khoảng 11–12 phút (chia 9 chương)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. 2 tài khoản Muse AI demo: `ten.muse1@gmail.com` (đăng nhập tay, có mật khẩu và mã mời demo `MAMOI-DEMO`), `ten.muse2@gmail.com` đã đăng nhập sẵn trên một trình duyệt khác để lấy cookie `hatch_sess` (xuất bằng Cookie-Editor ra `D:\LVC_Demo\muse2_cookie.json`). Thêm tài khoản thứ ba `ten.muse3@gmail.com` có mật khẩu để quay đăng nhập qua nút ▶.
  - Tệp `D:\LVC_Demo\muse_hang_loat.txt` có 2 dòng, cột ngăn bằng `|`:
    - dòng 1: `ten.muse3@gmail.com|<mật khẩu>|<mã mời>` (không cookie);
    - dòng 2: `<email>|<mật khẩu>|<mã mời>|<cookie hatch_sess=…>` (cookie demo, có thể là cookie đã hết hạn để quay đường báo lỗi).
  - Proxy demo `1.2.3.4:8080` (không bắt buộc).
  - **Bảo mật**: cookie `hatch_sess` là chìa khoá đăng nhập — **làm mờ toàn bộ ô dán cookie, tệp cookie, mục Copy ▸ Cookie và dòng Cookie trong hộp Chi tiết**. Làm mờ email, mật khẩu, mã mời, proxy user:pass. Hộp **Chi tiết** che mật khẩu sẵn — **không bấm 👁** khi quay. Khung **🔐 Thông tin đăng nhập** hiện cạnh Firefox có email: làm mờ. Không quay tab Cài Đặt có license key.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Bố cục tab Muse · 00:50 Hàng Thao Tác Nhanh · 01:20 Hộp thêm tài khoản · 03:30 Làm thật: đăng nhập tay · 05:10 Làm thật: dán cookie · 06:10 Thêm hàng loạt · 07:30 Quản Lý, lọc, bảng · 09:30 Menu chuột phải · 11:30 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **🎭 Muse AI**, 2 dòng **✅ Hoạt động**, con đếm **🔌 Đang dùng — 2 / 2** màu xanh. | "Hai tài khoản Muse đã sẵn sàng tạo ảnh. Video này đi qua từng nút của tab Muse AI." |

#### Chương 1 · Bố cục tab Muse

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **👤 Tài Khoản → 🎭 Muse AI**. Khoanh tiêu đề **🎭 Quản Lý Tài Khoản Muse AI**, hàng **⚡ Thao Tác Nhanh**, **⚙️ Quản Lý**, thanh lọc, bảng, dải tổng kết, Nhật ký. | "Tài khoản Muse dùng cho model Muse ở các tab tạo ảnh. Bố cục giống tab Google Flow." |
| 2 | Chỉ con đếm **🔌 Đang dùng — 0 / 0** màu đỏ (bảng trống). | "Con đếm đỏ là chưa bật tài khoản nào, cam là bật một phần, xanh là bật hết." |

#### Chương 2 · Hàng ⚡ Thao Tác Nhanh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột **🌐 Thêm Tài Khoản (Đăng Nhập Tay)**, tooltip hiện. | "Thêm bằng đăng nhập tay: tool mở Firefox, bạn tự đăng nhập muse.ai." |
| 2 | Rê chuột **🍪 Thêm Bằng Cookie**. | "Thêm bằng cookie: dán cookie muse.ai có sẵn." |
| 3 | Rê chuột **📄 Thêm Hàng Loạt**. | "Thêm hàng loạt: dán cả danh sách." |

#### Chương 3 · Hộp thêm tài khoản

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🌐 Thêm Tài Khoản (Đăng Nhập Tay)**. Hộp **🎭 Thêm Tài Khoản Muse AI** mở. | "Hộp thêm tài khoản Muse." |
| 2 | Chỉ **📧 Email**, đọc chữ mờ. | "Email đăng nhập muse.ai. Email cũng là tên tài khoản trong bảng." |
| 3 | Chỉ **🔑 Mật khẩu** (*Không bắt buộc — lưu MÃ HOÁ…*) và **🎟 Mã mời**. | "Mật khẩu và mã mời không bắt buộc. Lưu lại để sau này chép khi đăng nhập tay. Mật khẩu được mã hoá." |
| 4 | Chỉ **🌐 Proxy**, rê chuột tooltip. Gõ `abc`, bấm nút xác nhận: *“⚠️ Proxy sai dạng”*. Xoá. | "Proxy dạng ip:port hoặc ip:port:user:pass. Cả Firefox lẫn lệnh tạo ảnh đều đi qua proxy này. Gõ sai dạng thì tool báo." |
| 5 | Chỉ khung **Cách thêm** với ba lựa chọn. Bấm lần lượt: **🌐 Đăng nhập thủ công (mở trình duyệt)** → ô cookie mờ, nút thành **🌐 Thêm & Mở Firefox**; **🍪 Dán cookie** → ô cookie sáng, nút **🍪 Thêm & Nạp Cookie**; **📄 Thêm hàng loạt từ file cookie (mỗi dòng 1 tài khoản)** → ô Email mờ, nút **📂 Chọn file cookie…** hiện, nút **📄 Thêm Hàng Loạt**. | "Ba cách thêm. Chọn cách nào thì nút xác nhận đổi chữ theo cách đó. Cách hàng loạt từ file cookie: mỗi dòng một cookie, hoặc email gạch cookie, hoặc email gạch cookie gạch proxy." |
| 6 | Chỉ nút **❌ Hủy**. Quay về **🌐 Đăng nhập thủ công**. | "Nút Hủy để đóng hộp." |

#### Chương 4 · Làm thật: đăng nhập tay

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Điền email, mật khẩu, mã mời (làm mờ). Bấm **🌐 Thêm & Mở Firefox**. Nhật ký: “➕ Đã thêm '…' (…) — mở Firefox để đăng nhập…”. | "Điền email, mật khẩu, bấm Thêm và Mở Firefox." |
| 2 | Firefox mở trang muse.ai, cạnh đó là khung **🔐 Thông tin đăng nhập** với nút **Chép** (làm mờ). Bấm **Chép** email, dán vào trang. | "Tool mở Firefox, kèm khung nhỏ có email và mật khẩu đã lưu. Bấm Chép rồi dán vào trang. Tool không tự điền." |
| 3 | Đăng nhập, nhập OTP (tua nhanh) tới khi **vào hẳn trang Muse**. **Tay rời chuột**, chờ. Nhật ký *🔎 Đã thấy phiên đăng nhập mới trong hồ sơ — đóng cửa sổ Firefox…* rồi *🔐 Đang hỏi Muse xác nhận phiên vừa đăng nhập…*. Cửa sổ và khung nhỏ tự đóng. Trạng thái **✅ Hoạt động**, cột **Profile** hiện **📁 …**. | "Đăng nhập trong vòng năm phút, tới khi vào hẳn trang Muse. Rồi đừng tự đóng cửa sổ, cứ chờ: tool tự nhận phiên mới, tự đóng cửa sổ và xác nhận với Muse." |
| 4 | Bấm công tắc **Dùng** → **● Bật** (nếu đang tắt). | "Bật công tắc Dùng." |

#### Chương 5 · Làm thật: dán cookie

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🍪 Thêm Bằng Cookie**. Điền email thứ hai. Mở `muse2_cookie.json`, chép, dán vào ô cookie (**làm mờ**). | "Thêm bằng cookie: điền email, dán cookie muse.ai. Nhận chuỗi tên bằng giá trị, JSON của Cookie-Editor, hoặc tệp cookies.txt." |
| 2 | Bấm **🍪 Thêm & Nạp Cookie**. Trạng thái **⏳ Đang nạp cookie…** rồi **✅ Hoạt động**. | "Tool nạp cookie vào hồ sơ rồi tự kiểm tra." |
| 3 | (Chèn) hộp *“Thiếu cookie đăng nhập … Vẫn nạp?”*. | "Cookie phải có hatch_sess. Thiếu nó tool hỏi lại, vì nhiều khả năng không đăng nhập được." |

#### Chương 6 · Thêm hàng loạt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **📄 Thêm Hàng Loạt**. Hộp **Thêm hàng loạt tài khoản Muse** mở. Dán nội dung `muse_hang_loat.txt` (làm mờ). | "Thêm hàng loạt: dán danh sách, mỗi dòng một tài khoản, các cột ngăn bằng gạch đứng." |
| 2 | Zoom đầu các cột trong bảng xem trước: cột 1 **Email**, cột 2 **Mật khẩu**, cột 3 **Mã mời**, cột 4 **Cookie**. | "Email, cookie và proxy để cột nào cũng được, tool tự nhận. Còn mật khẩu và mã mời trông giống nhau, nên tool gán theo thứ tự: cột chữ đầu là mật khẩu, cột sau là mã mời. Dạng email, mật khẩu, mã mời, cookie là đọc đúng." |
| 3 | Mở ô chọn loại cột: Email, Mật khẩu, Mã mời, Cookie, Proxy, Ghi chú, Bỏ qua cột này. | "File của bạn để mã mời trước mật khẩu thì chọn lại loại cột ở đầu cột." |
| 4 | Bấm **Thêm 2 tài khoản**. Dòng có cookie: ⏳ nạp và kiểm; dòng không cookie: **⚠️ Chưa đăng nhập**, Nhật ký “🔒 '…': đã lưu, chờ đăng nhập tay.”. Thanh tiến độ chạy. | "Dòng có cookie, tool nạp và kiểm lần lượt. Dòng không có cookie vẫn được tạo, ghi chưa đăng nhập." |
| 5 | Chuột phải dòng `ten.muse3` → **📋 Copy ▸ Mật khẩu** rồi **Mã mời**, dán vào Notepad (làm mờ) cho thấy đúng giá trị. | "Kiểm nhanh: chép mật khẩu và mã mời ra, đúng như trong file." |

#### Chương 7 · Quản Lý, lọc và bảng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tích 2 dòng, bấm **🔄 Kiểm Tra Đã Chọn**. Thanh tiến độ **Đang kiểm tra 1 / 2**. | "Kiểm Tra Đã Chọn mở Firefox ẩn lấy cookie mới, hỏi Muse còn dùng được không, tối đa ba tài khoản cùng lúc." |
| 2 | Bấm **⛔ Tắt Đã Chọn** rồi **🔌 Bật Đã Chọn**. Con đếm đổi màu đỏ → xanh. | "Bật, tắt nhiều tài khoản một lượt." |
| 3 | Chỉ **🗑 Xoá Đã Chọn**, rê chuột tooltip (không bấm thật). | "Xoá Đã Chọn bỏ tài khoản khỏi danh sách nhưng giữ thư mục hồ sơ trên máy. Chưa chọn gì thì tool từ chối." |
| 4 | Chỉ **🚫 Đóng Trình Duyệt**, rê chuột tooltip. | "Đóng mọi Firefox của tài khoản Muse. Không đụng trình duyệt của Google Flow." |
| 5 | Thanh lọc: gõ email vào **🔍 Tìm theo email / proxy**, mở **Tất cả trạng thái**, **Đang dùng & đã tắt**, **Có & không proxy**. Chỉ chữ đếm **3 tài khoản** / **Hiện 1 / 3 — đang lọc**. | "Thanh lọc: tìm theo email hay proxy, lọc theo trạng thái, công tắc Dùng, có hay không có proxy." |
| 6 | Chỉ từng cột: **Email**, **Hành động**, **Dùng**, **Profile**, **Proxy**, **Thêm lúc**, **Kiểm tra lúc**, **Trạng thái**. Rê chuột ô Proxy thấy *(chuột phải → 🛡 Đổi proxy… để đổi)*, rê chuột ô Trạng thái. | "Các cột: email, ba nút hành động, công tắc Dùng, thư mục hồ sơ, proxy, giờ thêm, giờ kiểm, và trạng thái." |
| 7 | Dòng `ten.muse3` đang **⚠️ Chưa đăng nhập**. Bấm **▶**: Nhật ký *🌐 '…': mở Firefox (…) — thao tác tay, đóng cửa sổ khi xong.* Firefox mở, đăng nhập muse.ai (làm mờ, tua nhanh), vào hẳn trang Muse rồi **tự đóng** cửa sổ. | "Nút play mở Firefox để bạn thao tác tay. Ở đây mình dùng nó để đăng nhập tài khoản còn chưa đăng nhập: đăng nhập xong thì tự đóng cửa sổ." |
| 8 | Zoom Nhật ký: *🔄 Kiểm tra phiên Muse sau khi đóng cửa sổ…* → *✅ '…': đã đăng nhập Muse — cập nhật Hoạt động.* Ô Trạng thái dòng đó đổi sang **✅ Hoạt động**. | "Đóng cửa sổ xong, tool tự kiểm phiên và cập nhật bảng. Không phải bấm thêm nút làm mới. Nếu bạn chỉ mở ra xem mà chưa đăng nhập, trạng thái giữ nguyên, nhật ký nhắc đăng nhập rồi đóng lại hoặc bấm nút làm mới." |
| 9 | Bấm **🔄** rồi **🔍** ở một dòng (giống nhau). | "Hai nút nạp lại và kiểm tra ở tab này làm cùng một việc: lấy cookie mới rồi kiểm." |
| 10 | Chỉ dải **📊 Tổng \| ✅ Hoạt động \| 🔑 Đang dùng \| 📁 Profiles**. | "Dải tổng kết dưới bảng." |

#### Chương 8 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải dòng 1. Chỉ **▶ Mở trình duyệt**, **🗑 Xoá tài khoản**, **📂 Mở thư mục profile**. | "Nhóm đầu: mở trình duyệt, xoá tài khoản, mở thư mục hồ sơ." |
| 2 | Chỉ **🔄 Nạp lại + kiểm tra**, **🔍 Kiểm tra ▸ Sống/chết / Proxy**. Bấm **Proxy**. | "Nạp lại và kiểm tra, hoặc kiểm riêng proxy, không cần mở Firefox." |
| 3 | **📋 Copy ▸** lướt: Email, Mật khẩu, Mã mời, mail\|pass, Cookie, Proxy, Đường dẫn profile. Bấm **Email**. | "Copy nhanh email, mật khẩu, mã mời, cookie, proxy. Cookie là chìa khoá đăng nhập, cẩn thận khi chép." |
| 4 | Bấm **🔐 Xem thông tin đăng nhập**. Hộp **Chi tiết · …** mở (mật khẩu đang che, **không bấm 👁**; làm mờ giá trị). Chỉ nút 📋 từng dòng. Đóng. | "Xem thông tin đăng nhập mở hộp Chi tiết, mỗi dòng một nút chép. Mật khẩu che sẵn. Nhấp đúp vào dòng cũng mở hộp này." |
| 5 | Bấm **✏️ Sửa thông tin đăng nhập…**. Hộp **✏️ Thông tin đăng nhập** mở: Email, Mật khẩu (để trống là giữ), Mã mời, Ghi chú. Gõ ghi chú, **💾 Lưu**. | "Sửa email, mã mời, ghi chú. Ô mật khẩu để trống là giữ mật khẩu cũ." |
| 6 | Chỉ **🔐 Đăng nhập lại / làm mới**, **🍪 Dán cookie mới** (bấm: hộp **🍪 Dán Cookie Mới — …** chỉ có ô cookie, nút **🍪 Nạp Cookie**; Hủy). | "Đăng nhập lại: còn phiên thì chỉ cập nhật, hết phiên thì mở Firefox cho bạn đăng nhập. Dán cookie mới cho đúng tài khoản này." |
| 7 | Chỉ **📤 Xuất cookie ra tệp…**, **📥 Nhập cookie từ tệp…**. | "Xuất cookie ra tệp để cất, nhập lại từ tệp khi cần." |
| 8 | Bấm **🛡 Đổi proxy…**. Hộp **🛡 Proxy — …**, nút **💾 Lưu Proxy**. Hủy. | "Đổi proxy. Đổi xong bấm nạp lại để kiểm tra qua IP mới." |
| 9 | Chỉ **🔌 Bật dùng tài khoản**, **⛔ Tắt tài khoản**, **🧹 Dọn dẹp trình duyệt ▸ 🧹 Xoá cache trình duyệt**, **☑ Tích tất cả dòng đang hiện**, **☐ Bỏ tích tất cả**, **🗑 Xoá thư mục profile**. | "Bật tắt, xoá cache giữ đăng nhập, tích nhanh cả bảng, và cuối cùng là xoá thư mục hồ sơ: tài khoản vẫn ở lại, mở lại thì đăng nhập lại." |

#### Chương 9 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp *“Tài khoản '…' đang bận … Firefox chỉ cho 1 thao tác trên 1 profile cùng lúc.”* | "Báo tài khoản đang bận: mỗi hồ sơ chỉ làm một việc một lúc. Đợi xong hoặc đóng cửa sổ Firefox của nó." |
| 2 | Trạng thái **🔒 Cần đăng nhập**, rê chuột tooltip. | "Cần đăng nhập: phiên Muse đã hết. Bấm nút play đăng nhập trên cửa sổ rồi đóng lại, hoặc chuột phải, Đăng nhập lại, hoặc dán cookie mới." |
| 3 | Trạng thái **❌ Cookie không hợp lệ**. | "Cookie không hợp lệ: dán cookie khác, hoặc đăng nhập tay." |
| 4 | Hộp *“Tài khoản '…' chưa có profile Firefox.”* | "Chưa có profile: bấm nút nạp lại để đăng nhập, hoặc dán cookie." |
| 5 | Nhật ký *⚠️ Hồ sơ chỉ có phiên Muse CŨ, chưa thấy phiên mới — có thể cửa sổ đã đóng trước khi Muse lưu phiên…* (quay bằng cách tự đóng cửa sổ đăng nhập tay quá sớm). | "Báo hồ sơ chỉ có phiên cũ: bạn đóng cửa sổ trước khi Muse kịp lưu phiên. Đăng nhập lại, tới khi vào hẳn trang Muse rồi chờ tool tự đóng cửa sổ." |
| 6 | Ảnh dựng chữ *'charmap' codec can't encode character …* (không tái hiện được trên 1.1.68). | "Bản cũ trước 1.1.66 có thể báo lỗi charmap codec khi kiểm tra hoặc tạo ảnh, trên máy có tên người dùng Windows có dấu như Thảo, Hải, hoặc cài tool vào thư mục có dấu. Lỗi này đã sửa ở 1.1.66, chỉ cần cập nhật." |
| 7 | Ảnh dựng chữ *No module named 'websockets.asyncio'*. | "Báo No module named websockets asyncio là lỗi của bản 1.1.62 trở về trước. Cập nhật rồi bấm nút làm mới ở dòng đó để đăng nhập lại." |
| 8 | Chú thích trên màn hình: Muse không upscale được, tối đa 6 ảnh tham chiếu mỗi lượt, số ảnh cùng lúc không vượt số tài khoản Muse đang bật. | "Lưu ý: Muse không upscale được, mỗi lượt gửi kèm tối đa sáu ảnh tham chiếu, và số ảnh chạy cùng lúc không vượt quá số tài khoản Muse đang bật." |
| 9 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V11 · `accounts-chatgpt` · Thêm tài khoản ChatGPT

- **Trang web**: Tài khoản → ChatGPT
- **Độ dài**: khoảng 11–12 phút (chia 9 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68. 2 tài khoản ChatGPT demo: `ten.gpt1@gmail.com` **đang đăng nhập** trên một trình duyệt riêng (để lấy trang session), `ten.gpt2@gmail.com` có email, mật khẩu, khoá 2FA demo để quay đăng nhập tay.
  - Tệp `D:\LVC_Demo\gpt_hang_loat.txt`: 2 dòng `email|mật khẩu|2FA` (không token) để quay hàng loạt.
  - **Cảnh báo**: trang `chatgpt.com/api/auth/session` hiện **email và token đăng nhập**. **Làm mờ toàn bộ nội dung trang và ô 🍪 Cookie / token**, hộp *Token cho …*. Quay xong nên đăng xuất ChatGPT trên tài khoản demo để token cũ hết hiệu lực.
  - **Bảo mật khác**: làm mờ email, mật khẩu, khoá 2FA, proxy. Hộp **Chi tiết** che mật khẩu sẵn — **không bấm 👁** và làm mờ dòng **Mã 2FA**. Khung **🔐 Thông tin đăng nhập** cạnh Firefox: làm mờ. Không quay tab Cài Đặt có license key.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Bố cục tab ChatGPT · 00:50 Hàng Thao Tác Nhanh và hộp thêm · 02:30 Làm thật: trang session · 04:00 Làm thật: đăng nhập tay · 05:30 Thêm hàng loạt · 06:20 Quản Lý và số luồng · 07:30 Bảng và cột Hạn mức · 08:30 Menu chuột phải · 10:30 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **💬 ChatGPT**, dòng **✅ Hoạt động**, cột **Nguồn** **♾️ refresh**, cột **Hạn mức** có số ảnh màu xanh. | "Tài khoản ChatGPT đã sẵn sàng, phiên tự gia hạn, không phải dán lại." |

#### Chương 1 · Bố cục tab ChatGPT

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **👤 Tài Khoản → 💬 ChatGPT**. Khoanh tiêu đề **💬 Quản Lý Tài Khoản ChatGPT**, hai hàng nút, thanh lọc, bảng, dải tổng kết, Nhật ký. | "Tài khoản ChatGPT dùng cho model GPT Image và cho ChatGPT viết kịch bản. Tab này chạy bằng token, không cần mở trình duyệt mỗi lần tạo ảnh." |
| 2 | Chỉ con đếm **🔌 Đang dùng — 0 / 0**. | "Con đếm số tài khoản đang bật." |

#### Chương 2 · Hàng ⚡ Thao Tác Nhanh và hộp thêm

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột **🔑 Thêm 1 Tài Khoản**, **🌐 Đăng Nhập Tay**, **📋 Thêm Hàng Loạt**, tooltip lần lượt. | "Ba cách thêm: bằng token hay cookie, đăng nhập tay, và hàng loạt." |
| 2 | Bấm **🔑 Thêm 1 Tài Khoản**. Hộp **💬 Thêm tài khoản ChatGPT** mở, con trỏ ở ô **🍪 Cookie / token**. Đọc dòng ghi chú trên cùng. | "Hộp thêm tài khoản. Có cookie hay token thì tool đăng nhập bằng nó trước, không có thì mở Firefox cho bạn đăng nhập tay." |
| 3 | Chỉ lần lượt **📧 Email / tài khoản**, **🏷 Tên gợi nhớ** (*để trống = dùng luôn email làm tên*), **🔑 Mật khẩu**, **🔢 2FA**, **🍪 Cookie / token**, **🌐 Proxy**. | "Email hoặc tên tài khoản. Tên gợi nhớ để trống thì lấy email. Mật khẩu và 2FA không bắt buộc, lưu mã hoá. Ô Cookie token tự nhận loại. Proxy dạng ip:port hoặc ip:port:user:pass." |
| 4 | Bấm **➕ Thêm** khi để trống hết: dòng đỏ **⚠ …** hiện. | "Thiếu thông tin thì tool báo ngay bằng dòng chữ đỏ." |
| 5 | Chỉ nút **Huỷ**. | "Nút Huỷ để đóng." |

#### Chương 3 · Làm thật: trang session

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trình duyệt riêng: mở `https://chatgpt.com/api/auth/session` (**làm mờ nội dung**). | "Trên trình duyệt đang đăng nhập ChatGPT, mở trang này." |
| 2 | Bấm <kbd>Ctrl</kbd>+<kbd>A</kbd>, <kbd>Ctrl</kbd>+<kbd>C</kbd>. | "Ctrl A rồi Ctrl C để chép cả trang." |
| 3 | Tool: **🔑 Thêm 1 Tài Khoản**, điền email (làm mờ), dán vào **🍪 Cookie / token** (làm mờ). Bấm **➕ Thêm**. | "Trong tool, điền email, dán vào ô Cookie token, bấm Thêm." |
| 4 | Dòng mới **⏳ Đang chạy...** rồi **✅ Hoạt động**, cột **Nguồn** **♾️ refresh** hoặc **🍪 session**, **Hạn mức** có số. Nhật ký “➕ Thêm 1 tài khoản ChatGPT — 1 có cookie/token sẽ thử đăng nhập tự động…”. | "Tool đăng nhập bằng token và đọc hạn mức ngay. Cột Nguồn có dấu vô cực là phiên tự gia hạn, không bao giờ phải dán lại." |
| 5 | Bật công tắc **Dùng**. | "Bật công tắc Dùng." |

#### Chương 4 · Làm thật: đăng nhập tay

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🌐 Đăng Nhập Tay**. Điền email, mật khẩu, 2FA (làm mờ), để trống Cookie / token. **➕ Thêm**. | "Chỉ có email mật khẩu thì bấm Đăng Nhập Tay, điền thông tin, để trống ô cookie." |
| 2 | Firefox mở chatgpt.com, cạnh đó khung **🔐 Thông tin đăng nhập** (làm mờ) với các nút **Chép** và dòng Mã 2FA tự đổi. Bấm **Chép** email, dán; **Chép** mật khẩu, dán; **Chép** mã 2FA, dán. | "Tool mở Firefox kèm khung thông tin đăng nhập. Bấm Chép rồi dán vào trang. Tool không bao giờ tự điền mật khẩu." |
| 3 | Đăng nhập xong. Cửa sổ và khung tự đóng. Trạng thái **✅ Hoạt động**, Nguồn **🌐 profile** hoặc **⏳ token**. | "Đăng nhập trong vòng năm phút. Tool tự nhận, tự đóng và đọc hạn mức." |
| 4 | Chỉ nút **▶** ở dòng đó. | "Sau này cần đăng nhập lại tài khoản đã có, bấm nút play ở dòng đó, đừng bấm Đăng Nhập Tay vì nút ấy thêm tài khoản mới." |

#### Chương 5 · Thêm hàng loạt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **📋 Thêm Hàng Loạt**. Hộp **Thêm hàng loạt tài khoản ChatGPT**. Dán `gpt_hang_loat.txt` (làm mờ). Bảng xem trước, ô chọn loại cột. | "Thêm hàng loạt giống tab Google Flow: dán, xem trước, sửa loại cột nếu cần." |
| 2 | Bấm **Thêm 2 tài khoản**. Hộp tổng kết **Thêm tài khoản ChatGPT**: *✅ Đăng nhập được ngay: 0 · 🔒 Chờ đăng nhập tay: 2 → bấm ▶ ở dòng đó…*. | "Không có cookie hay token thì tài khoản chờ đăng nhập tay. Bấm nút play ở từng dòng, email mật khẩu hiện sẵn để chép." |

#### Chương 6 · Quản Lý và số luồng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tích 2 dòng, bấm **🔄 Kiểm Tra Đã Chọn**. Nhật ký “🔄 Kiểm tra 2 tài khoản (không tốn lượt tạo ảnh nào) — tối đa 3 tài khoản một lúc...”. | "Kiểm Tra Đã Chọn lấy token mới và đọc hạn mức. Không tốn lượt tạo ảnh nào." |
| 2 | Bấm **☑ Tích Tất Cả**, rồi **☐ Bỏ Tích**. | "Tích tất cả và bỏ tích, chỉ tác động dòng đang hiện." |
| 3 | Chỉ **🗑 Xóa Đã Chọn**, rê chuột tooltip (không bấm). | "Xoá Đã Chọn xoá tài khoản kèm hồ sơ Firefox. Chưa chọn gì thì tool từ chối." |
| 4 | Ô **🧵 Luồng/tài khoản** = 1, chữ **= 2 ảnh cùng lúc**. Tăng lên 2: chữ thành **= 4 ảnh cùng lúc**. Rê chuột tooltip. Trả về 1. | "Luồng trên mỗi tài khoản: mỗi tài khoản vẽ mấy ảnh cùng lúc. Tổng bằng số tài khoản đang bật nhân số luồng. Mặc định một, tối đa bốn, áp cho Tạo Image, Phụ đề ra Video và Kịch Bản ra Video. Đặt cao dễ bị ChatGPT siết nhịp." |

#### Chương 7 · Bảng và cột Hạn mức

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ cột **Tên**, rê chuột: tooltip Email, Đã lưu, Lỗi gần nhất (làm mờ). | "Cột Tên, rê chuột để xem đã lưu những gì." |
| 2 | Chỉ cột **Nguồn**: ♾️ refresh, 🍪 session, 🍪 cookie, ⏳ token, 🌐 profile. | "Cột Nguồn: dấu vô cực là bền lâu nhất, đồng hồ cát là token chỉ sống khoảng mười ngày." |
| 3 | Chỉ cột **Hạn mức**, rê chuột đọc tooltip. | "Hạn mức là mức trần ảnh trong hai mươi bốn giờ ChatGPT công bố, không phải đồng hồ đếm ngược. Đỏ là hết, cam là sắp hết." |
| 4 | Chỉ **Proxy**, **Thêm lúc**, **Kiểm tra lúc**, **Trạng thái**. | "Proxy, giờ thêm, giờ kiểm, trạng thái." |
| 5 | Chỉ ba nút cột **Hành động**: **▶** (đăng nhập tay), **🔄**, **🔍** (giống nhau). | "Nút play mở Firefox đăng nhập tay. Nạp lại và kiểm tra ở tab này cùng là lấy token mới rồi đọc hạn mức." |
| 6 | Thanh lọc: **🔍 Tìm theo tên / proxy / gói**, **Tất cả trạng thái**, **Tất cả nguồn**, **Đang dùng & đã tắt**. | "Thanh lọc theo tên, trạng thái, nguồn và công tắc Dùng." |
| 7 | Dải **📊 Tổng \| ✅ Dùng được \| ✓ Đang bật \| 🖼️ Trần/ngày của các TK đang bật: … ảnh**. | "Dải tổng kết cộng hạn mức của các tài khoản đang bật." |

#### Chương 8 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải dòng 1. Chỉ **▶ Mở trình duyệt (đăng nhập tay)**, **🗑 Xoá tài khoản**, **📂 Mở thư mục profile**. | "Nhóm đầu: mở trình duyệt đăng nhập tay, xoá tài khoản, mở thư mục hồ sơ." |
| 2 | Chỉ **🔄 Nạp lại + kiểm tra**, mở **🔍 Kiểm tra ▸**: **Sống/chết · hạn mức · gói**, **Phiên đăng nhập**, **Proxy**. | "Kiểm tra sống chết, hạn mức và gói trong một lượt, hoặc chỉ kiểm phiên, hoặc kiểm proxy." |
| 3 | **📋 Copy ▸**: Email, Mật khẩu, mail\|pass\|2fa, Tên tài khoản, Proxy, Đường dẫn profile. | "Copy nhanh. Ở tab này mục mail pass 2fa chép khoá 2FA đã lưu." |
| 4 | Bấm **🔐 Xem thông tin đăng nhập**: hộp **Chi tiết · …** (mật khẩu che, làm mờ Mã 2FA), đóng. Bấm **✏️ Sửa thông tin đăng nhập…**: hộp **✏️ Sửa thông tin đăng nhập — …**, nút **💾 Lưu**, Huỷ. | "Xem thông tin đăng nhập, có mã 2FA tự đổi để chép. Sửa thông tin: ô nào để trống là giữ giá trị cũ." |
| 5 | Bấm **🔑 Dán token mới**: hộp **Token cho …** với hướng dẫn ba cách dán. Huỷ. | "Dán token mới khi access token hết hạn: dán cả trang session, bản xuất Cookie-Editor, hoặc riêng từng token." |
| 6 | Chỉ **📤 Xuất cookie ra tệp…**, **📥 Nhập cookie từ tệp…**, **🛡 Đổi proxy…** (bấm: ô *Proxy cho …*, Huỷ). | "Xuất, nhập cookie, và đổi proxy." |
| 7 | Chỉ **🔌 Bật dùng tài khoản**, **⛔ Tắt tài khoản**, **🧹 Dọn dẹp trình duyệt ▸ 🧹 Xoá cache trình duyệt**, **☑ Tích tất cả dòng đang hiện**, **☐ Bỏ tích tất cả**, **🗑 Xoá thư mục profile**. | "Bật tắt, xoá cache, tích nhanh. Xoá thư mục profile chỉ xoá hồ sơ Firefox, cookie token lưu trong tool vẫn còn." |

#### Chương 9 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhật ký *“Không tìm thấy token nào trong thứ bạn dán…”*. | "Không tìm thấy token: chép lại cả trang session rồi dán." |
| 2 | Nhật ký *“Access token này đã hết hạn (nó chỉ sống ~10 ngày)…”*. | "Access token hết hạn: dán trang session mới để có refresh token." |
| 3 | Trạng thái **🔒 Cần đăng nhập**, rê chuột tooltip. | "Cần đăng nhập: bấm nút play để đăng nhập tay, hoặc dán token mới." |
| 4 | Trạng thái **📭 Hết lượt hôm nay**. | "Hết lượt hôm nay: đợi hồi lượt hoặc dùng tài khoản khác." |
| 5 | Trạng thái **🚫 Bị chặn**. | "Bị chặn thường do Cloudflare: đổi proxy hoặc đăng nhập tay một lần." |
| 6 | Chú thích: tài khoản hết phiên giữa lúc tạo ảnh bị tự tắt. | "Tài khoản hết phiên giữa lúc tạo ảnh sẽ bị tự tắt. Đăng nhập lại xong nhớ bật lại công tắc Dùng." |
| 7 | Ảnh dựng chữ *'charmap' codec can't encode character …* (không tái hiện được trên 1.1.68). | "Bản cũ trước 1.1.66 có thể báo lỗi charmap codec khi kiểm tra, đăng nhập hay tạo ảnh, trên máy có tên người dùng Windows có dấu hoặc cài tool vào thư mục có dấu. Cùng lỗi với tab Muse, đã sửa ở 1.1.66, chỉ cần cập nhật." |
| 8 | Màn hình kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V12 · `create-image` · Tạo ảnh hàng loạt

- **Trang web**: Tạo ảnh → Tạo Image
- **Độ dài**: khoảng 18–20 phút (chia 13 chương, khách tua theo mốc)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. Ít nhất **2 tài khoản Google demo** (ví dụ `ten.demo@gmail.com`, `ten.demo2@gmail.com`) đã đăng nhập và **đang bật** ở tab **Tài Khoản → 🎬 Google Flow**. Nếu muốn quay đoạn đổi model: 1 tài khoản Muse AI và 1 tài khoản ChatGPT demo đã bật (không bắt buộc).
  - Kho proxy có 1–2 proxy demo (thêm qua Cài Đặt → **Mở kho proxy…**) để chữ đếm cạnh ô proxy hiện `(N proxy)`. Khi dựng **làm mờ** địa chỉ proxy nếu hộp Kho proxy lộ ra.
  - Thư mục `D:\LVC_Demo\` có sẵn:
    - `prompts_10.txt`: 10 prompt tiếng Anh ngắn, mỗi dòng một prompt, cùng chủ đề "Mimi và Bao đi chơi", ví dụ *Mimi the orange cat drinking coffee in a cozy cafe*, *Bao the black dog reading a book with Mimi*… (có 6–8 prompt nhắc tên Mimi hoặc Bao).
    - `kich_ban_shot.txt`: một kịch bản 4 cảnh, mỗi cảnh mở đầu bằng dòng `SHOT 1`, `SHOT 2`… và dài 2–3 dòng.
    - `scenes.json`: file JSON 3 cảnh có khoá `image_prompt`.
    - Ảnh nhân vật `Mimi.png`, `Bao.png` (tự chụp hoặc tự tạo), và 1 ảnh phong cách `phong_cach.png`.
    - Thư mục trống `D:\LVC_Demo\Anh\` để lưu ảnh.
  - Trước khi quay: tab Tạo Image chỉ còn **một tác vụ trống** (*Tác vụ 1*), cài đặt mặc định (Portrait (9:16), Ảnh/prompt 2, Luồng 3, **Banana 2.1**, không tích Upscale/Gỡ logo/**Lấy proxy ngẫu nhiên từ kho**, Định dạng Tự động). Khung Log trống. Kho nhân vật có sẵn 1–2 nhân vật mẫu để có cái mà mở.
  - Làm sẵn một tác vụ phụ đã chạy xong (tên *Mẻ mẫu*) để quay cảnh mở đầu và menu Xem ảnh / Mở thư mục; đóng nó trước đoạn "Làm thật".
  - **Bảo mật**: làm mờ khi dựng mọi cảnh lộ **email tài khoản** (tab Tài Khoản, khung Log dòng `👥 ĐA TÀI KHOẢN: … — tên tài khoản`, hộp **🔍 Chi tiết tác vụ**, file xuất **💾 JSON**), đường dẫn có tên người dùng Windows, và mọi cookie. Không mở tab Cài Đặt có license key; nếu lỡ lộ `LVC-XXXX-XXXX` thì làm mờ.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Chuẩn bị và bố cục · 01:10 Dải tác vụ · 03:10 Cài đặt hàng đợi · 04:40 Thanh nút tác vụ · 05:50 Quản lý Prompts · 08:20 Ảnh tham chiếu và nhân vật · 10:40 Cài đặt · 12:50 Tải xuống · 13:20 Bảng kết quả · 14:40 Menu chuột phải · 16:40 Log · 17:00 Làm thật từ đầu đến cuối · 19:10 Lỗi hay gặp · 20:20 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thư mục `D:\LVC_Demo\Anh\` mở dạng ảnh lớn, 20 ảnh Mimi và Bao giữ đúng mặt. Lướt nhanh, mở một ảnh toàn màn hình. | "Hai mươi ảnh này tạo một lần từ mười prompt, nhân vật giữ đúng mặt từ đầu tới cuối." |
| 2 | Cắt sang tab **🔥 Tạo Image**, bảng đầy dấu **✅ Hoàn thành**, cột **Kết quả** có ảnh nhỏ. | "Video này đi qua từng nút của tab Tạo Image, rồi làm thật một lượt từ đầu đến cuối." |

#### Chương 1 · Chuẩn bị và bố cục tab

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **Tài Khoản → 🎬 Google Flow**, hai tài khoản đang bật (email làm mờ). | "Trước hết cần ít nhất một tài khoản Google đang bật ở tab Tài Khoản. Càng nhiều tài khoản, tool chia việc càng nhanh." |
| 2 | Thanh bên trái, bấm **🔥 Tạo Image**. Tab hiện ra. | "Mở tab Tạo Image." |
| 3 | Khoanh lần lượt: dải tác vụ trên cùng → thanh nút → cột trái (Ảnh tham chiếu, Cài đặt, Tải xuống) → cột phải (Bảng, Log). | "Từ trên xuống: dải tác vụ, thanh nút của tác vụ, cột trái là ảnh tham chiếu, cài đặt và tải xuống, cột phải là bảng kết quả và nhật ký." |
| 4 | Kéo thanh chia giữa hai cột sang phải rồi trả về. | "Kéo thanh chia này nếu muốn cột nào rộng hơn." |

#### Chương 2 · Dải tác vụ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **Tác vụ 1**, vòng tròn tiến độ và số `0/0`. | "Mỗi ô ở đây là một tác vụ, tức một mẻ ảnh riêng, có prompt, ảnh tham chiếu, cài đặt và kết quả riêng. Vòng tròn là tiến độ, con số là bao nhiêu prompt đã có ảnh." |
| 2 | Bấm **＋**. Ô **Tác vụ 2** trống hiện ra, bảng trống. | "Nút cộng thêm một tác vụ mới. Tối đa ba mươi tác vụ." |
| 3 | Bấm đúp ô **Tác vụ 2** → hộp **Đổi tên tác vụ**, gõ `Mimi va Bao` → OK. | "Bấm đúp để đổi tên cho dễ nhớ." |
| 4 | Chuột phải ô **Mẻ mẫu** (đã xong) → menu có **🖼️ Xem ảnh**, **📂 Mở thư mục**, **✏️ Đổi tên**, **📄 Nhân bản**, **🗑️ Đóng tác vụ**. | "Chuột phải một tác vụ để xem thêm. Hai mục Xem ảnh và Mở thư mục chỉ hiện khi tác vụ đã xong hết." |
| 5 | Bấm **🖼️ Xem ảnh** → cửa sổ **Xem ảnh kết quả**. Đóng. Chuột phải lại → **📂 Mở thư mục** → Explorer mở. | "Xem ảnh mở ngay ảnh đầu tiên. Mở thư mục đưa bạn tới chỗ lưu ảnh của riêng tác vụ đó." |
| 6 | Chuột phải **Mẻ mẫu** → **📄 Nhân bản** → ô **Mẻ mẫu (bản sao)** hiện, bảng có đủ prompt ở trạng thái Chờ. | "Nhân bản chép prompt, ảnh tham chiếu và cài đặt sang tác vụ mới, không chép kết quả. Hợp khi muốn chạy lại cùng bộ prompt bằng model khác." |
| 7 | Bấm **✕** trên ô bản sao → hộp hỏi *Đóng … prompt trong tác vụ này sẽ mất* → Yes. | "Dấu nhân đóng tác vụ. Prompt mất khỏi tool, nhưng ảnh đã tạo vẫn nằm trong thư mục." |
| 8 | Chỉ nút **⏸**, rê chuột hiện tooltip *Tạm dừng hàng đợi…*. Bấm → nút thành **▶**, Log ghi *⏸️ Đã tạm dừng hàng đợi*. Bấm lại về **⏸**. | "Nút này tạm dừng hàng đợi. Khác nút Dừng: tác vụ đang chạy vẫn chạy nốt, chỉ là xong thì không tự sang tác vụ kế. Dùng khi muốn sửa các tác vụ phía sau." |

#### Chương 3 · Hộp Cài đặt hàng đợi

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **⚙  Cài đặt** trên dải tác vụ → hộp **⚙️ Cài đặt hàng đợi** mở. | "Nút Cài đặt trên dải tác vụ mở cài đặt hàng đợi." |
| 2 | Chỉ ô **Số luồng tối đa mỗi tài khoản** = 3. | "Số luồng tối đa mỗi tài khoản, mặc định ba. Một tài khoản không bao giờ nhận quá số ảnh này cùng lúc, để khỏi bị Google siết tốc độ." |
| 3 | Chỉ ô **Nghỉ giữa hai tác vụ (giây)** = 30. | "Nghỉ giữa hai tác vụ, mặc định ba mươi giây, cho giống người dùng thật." |
| 4 | Chỉ ô tích **Tự chuyển sang tác vụ tiếp theo khi tác vụ hiện tại xong**. | "Ô này bật thì xong tác vụ này tool tự sang tác vụ kế. Tắt đi thì giống bấm tạm dừng hàng đợi." |
| 5 | Chỉ lần lượt **Khi một dòng lỗi**, **Khi mọi tài khoản hết credit**, **Thông báo khi cả hàng đợi chạy xong**, **Mở lại app thì chạy tiếp hàng đợi còn dở**. Chú thích chữ: "Bản 1.1.68: mới lưu, chưa áp khi chạy". | "Bốn ô này tới bản 1.1.68 vẫn mới lưu lựa chọn, tool chưa áp khi chạy. Dòng lỗi vẫn giữ dấu đỏ để bạn tự chạy lại, mình chỉ cách ở phần sau." |
| 6 | Chỉ danh sách **Tác vụ đang có**, chọn một dòng, bấm **↓ Xuống** → dòng đổi chỗ. | "Đây là danh sách tác vụ. Hàng đợi chạy đúng thứ tự từ trên xuống. Chọn một dòng rồi bấm Lên hoặc Xuống để đổi thứ tự." |
| 7 | Bấm **Lưu cài đặt** → Log ghi *⚙️ Đã lưu cài đặt hàng đợi*. | "Bấm Lưu cài đặt." |

#### Chương 4 · Thanh nút của tác vụ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ dòng đếm `0 prompts × 2 = 0 ảnh · Mimi va Bao`. | "Dòng này đếm số prompt nhân số ảnh mỗi prompt ra tổng số ảnh, kèm tên tác vụ đang mở." |
| 2 | Chỉ nút **➕ Thêm Prompts**. | "Thêm Prompts mở hộp nhập prompt. Prompt mới luôn nối vào cuối bảng, không thay prompt cũ." |
| 3 | Chỉ nút **▶ Bắt đầu**. Chú thích các nhãn: *🕒 Xếp hàng*, *🕒 Xếp hàng thứ N*, *⏳ Đang xử lý...*. | "Bắt đầu chạy các dòng đang chờ. Nếu có tác vụ khác đang chạy, nút đổi thành Xếp hàng, tới lượt tool tự chạy." |
| 4 | Chỉ nút **⏹️ Dừng** (đang mờ). Chú thích *✖ Bỏ xếp hàng*. | "Dừng chỉ sáng khi đang chạy. Nếu tác vụ này đang xếp hàng, nút đổi thành Bỏ xếp hàng." |
| 5 | Chỉ nút **🗑️**, rê chuột hiện *Xóa tất cả*. | "Thùng rác xoá sạch prompt, kết quả và nhật ký của tác vụ này. Ảnh trên máy không bị xoá. Muốn giữ prompt để chạy lại thì dùng nút Đặt lại trạng thái dưới bảng." |

#### Chương 5 · Hộp Quản lý Prompts

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **➕ Thêm Prompts** → hộp **📝 Quản lý Prompts - LVC Image Gen**. | "Bấm Thêm Prompts." |
| 2 | Bấm ô **Chế độ thêm prompt**, xổ 4 dòng. | "Có bốn chế độ: thêm hàng loạt mỗi dòng một prompt, tách theo mốc, thêm một prompt, và dán JSON." |
| 3 | Chọn **➕ Thêm hàng loạt — mỗi dòng một prompt**. Bấm **📂 Import từ file** → chọn `prompts_10.txt` → hộp *Đã import prompts!*. Ô **Nhập prompt** đầy chữ, danh sách **Sẽ tạo ra** hiện 10 mục, nhãn `10 prompts`. | "Chế độ mặc định: mỗi dòng một prompt. Nút Import từ file nạp sẵn file txt. Cột Sẽ tạo ra bên phải cho xem trước đúng mười prompt." |
| 4 | Chỉ dòng báo chữ nhỏ *✅ Bạn đã nhập 10 prompt(s). Sẽ tạo 10 dòng mới.* | "Dòng chữ nhỏ này luôn báo tool hiểu được bao nhiêu. Đọc nó trước khi bấm OK." |
| 5 | Bấm mục 3 trong **Sẽ tạo ra** → ô sửa mục có chữ. Sửa một từ, bấm **💾 Lưu mục này** → mục 3 đổi chữ. | "Bấm một mục để sửa riêng mục đó, rồi bấm Lưu mục này." |
| 6 | Bấm **↩️ Hoàn tác mục này** → mục 3 trở lại như cũ. | "Hoàn tác mục này trả lại đúng chữ gốc." |
| 7 | Bấm **▶** và **◀** → mục đang chọn nhảy tới mục 4 rồi về 3. | "Hai mũi tên đi tới, đi lui giữa các mục." |
| 8 | Bấm **🚫 Bỏ mục này** → mục 3 bị gạch, nhãn thành `9 prompts`. Bấm lại → về `10 prompts`. | "Bỏ mục này để không tạo prompt đó. Bấm lại để lấy về." |
| 9 | Gõ vào ô **Prompt cố định**: `Pixar 3D style, warm lighting`. Chỉ ô **Ghép vào** = **Đầu mỗi prompt**. Dòng báo thêm *Phần cố định ghép vào đầu mỗi prompt*. | "Prompt cố định ghép một đoạn chữ vào mọi prompt, thường là phong cách chung. Ghép vào đầu thì cả lô đồng bộ hơn, ghép vào cuối thì hành động từng cảnh rõ hơn." |
| 10 | Chọn chế độ **📑 Tách theo mốc**. Hiện thêm ô **Mốc** và **Bỏ dòng mốc**. Bấm **🗑️ Xóa tất cả** → Yes (ô trống). Import `kich_ban_shot.txt`. Dòng báo *✅ Cắt được 4 cảnh (tự nhận ra: SHOT 1, SHOT 2…)*. | "Kịch bản nhiều cảnh, mỗi cảnh nhiều dòng thì chọn Tách theo mốc. Nút Xóa tất cả chỉ xoá chữ trong hộp này, không đụng bảng. Ô Mốc để Tự nhận, tool tự tìm kiểu đánh số." |
| 11 | Xổ ô **Mốc**: Tự nhận, Mỗi dòng một prompt, Dòng trống ngăn cách, Ký tự gạch đứng, SHOT, SCENE / Cảnh, P1, 1., ✏️ Tự đặt mốc…. Chọn **✏️ Tự đặt mốc…** → ô gõ hiện ra, gõ `Phân cảnh`. Dòng báo đỏ *❌ Không thấy dòng nào mở đầu bằng "Phân cảnh" kèm SỐ*. Chọn lại **Tự nhận**. | "Kịch bản dùng chữ khác như Phân cảnh thì chọn Tự đặt mốc rồi gõ chữ đó. Tool vẫn đòi có số ngay sau." |
| 12 | Tích **Bỏ dòng mốc** → danh sách **Sẽ tạo ra** mất dòng `SHOT 1`. Bỏ tích. | "Bỏ dòng mốc thì chữ SHOT 1 không vào prompt. Mặc định giữ, vì dòng mốc hay có thông tin có ích như góc máy." |
| 13 | Chọn **📝 Thêm 1 prompt**. Nhãn thành `1 prompt`, dòng báo *Bạn đã nhập 1 prompt chi tiết*. | "Thêm một prompt: cả khối chữ là một prompt." |
| 14 | Chọn **🧩 Dán JSON**, Import `scenes.json`. Dòng báo *✅ Đọc được 3 đối tượng → sẽ tạo 3 dòng prompt*. | "Dán JSON: mỗi đối tượng thành một prompt. Dán thẳng file scenes.json của tab Phụ đề âm thanh ra Video là chạy." |
| 15 | Bấm **Cancel**. | "Phần này mình chỉ minh hoạ nên bấm Cancel. Lát nữa làm thật mình sẽ thêm lại." |

#### Chương 6 · Ảnh tham chiếu và nhân vật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ khung **🖼️ Ảnh tham chiếu — Reference (Tối đa 10)**. | "Ảnh tham chiếu giúp ảnh tạo ra giữ đúng mặt nhân vật, sản phẩm hay phong cách. Khung này là ảnh chung cho cả tác vụ." |
| 2 | Bấm **📁** dưới ô **#1** → chọn `phong_cach.png` → ô viền xanh, Log ghi *✅ Đã chọn ảnh chính #1*. | "Bấm thư mục dưới mỗi ô để chọn ảnh." |
| 3 | Bấm **❌** dưới ô #1 → ô về *Chưa chọn*. Chọn lại ảnh. | "Dấu nhân bỏ ảnh khỏi ô." |
| 4 | Bấm **➕ Thêm** → ô #4 hiện, nút đổi thành *➕ Thêm nhân vật (còn 6)*. | "Thêm để có thêm ô, tối đa mười." |
| 5 | Chỉ ô tích **🔄 Tự động áp dụng** (đang bật). | "Tự động áp dụng bật sẵn: khi bấm Bắt đầu, ảnh chung được gán cho prompt nào chưa có ảnh riêng." |
| 6 | Chỉ nút **✨ Áp dụng tất cả** (đang mờ vì chưa có prompt). | "Áp dụng tất cả gán ngay ảnh chung cho mọi prompt, và ghi đè cả ảnh riêng. Nút chỉ sáng khi đã có ảnh và có prompt." |
| 7 | Bấm **👥 Thêm nhân vật hàng loạt** khi bảng trống → hộp lỗi *Chưa có prompt nào! Vui lòng thêm prompt trước.* | "Thêm nhân vật hàng loạt cần có prompt trước, vì nó gán ảnh vào prompt có tên nhân vật." |
| 8 | Bấm **📚 Gán từ kho** → hộp **📚 Kho nhân vật — Chọn để gán vào Prompt**, dòng đầu *👥 Tổng · ☑️ Đang chọn · 🖼️ Có ảnh*. Nút **✅ Áp dụng gán nhân vật** đang mờ. | "Gán từ kho mở kho nhân vật dùng chung với tab Câu chuyện. Kho mở được cả khi chưa có prompt để bạn xây kho trước, chỉ nút Áp dụng là khoá." |
| 9 | Bấm **📦 Thêm hàng loạt** → chọn `Mimi.png`, `Bao.png` → bảng **📦 Thêm nhân vật hàng loạt vào kho**, mỗi ảnh có ô tích, **Tên nhân vật**, **Mô tả nhân vật**. | "Thêm hàng loạt: chọn nhiều ảnh, tên và mô tả lấy sẵn theo tên file." |
| 10 | Sửa tên một dòng thành `Mi` → ô tô cam, dòng đầu thêm *1 tên quá ngắn (dễ gán nhầm)*. Sửa lại `Mimi`. | "Tên quá ngắn bị tô cam. Tool dò tên bằng cách tìm chuỗi con, nên tên ngắn dễ dính nhầm vào chữ khác. Đặt tên từ ba ký tự trở lên, riêng biệt." |
| 11 | Chỉ **☑️ Chọn tất cả** / **⬜ Bỏ chọn** trong bảng. Bấm **📦 Thêm vào kho** → hộp *✅ Đã thêm 2/2 nhân vật vào kho*. | "Bấm Thêm vào kho. Tên trùng thì tool tự thêm số." |
| 12 | Trên thẻ Mimi, bấm **✏️** → hộp **✏️ Sửa nhân vật — Mimi**, ô **Tên nhân vật**, ô **Mô tả** ghi *(không gửi lên AI)*. Bấm **💾 Lưu**. | "Nút bút chì sửa tên và mô tả. Mô tả chỉ là ghi chú cho bạn, không gửi lên AI." |
| 13 | Chỉ **🗑️** trên thẻ (không bấm), **➕ Thêm nhân vật**, ô tích trên thẻ. | "Thùng rác xoá nhân vật khỏi kho. Thêm nhân vật thêm từng ảnh một. Ô tích chọn nhân vật nào sẽ được gán." |
| 14 | Bấm **Hủy**. | "Bấm Hủy vẫn lưu kho, chỉ là chưa gán. Phần gán mình làm ở đoạn làm thật." |

#### Chương 7 · Khung Cài đặt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Xổ ô **📐 Tỷ lệ**: *Portrait (9:16)*, *Landscape (16:9)*, *Square (1:1)*. | "Tỷ lệ: dọc chín mười sáu cho video ngắn, ngang mười sáu chín cho YouTube, hoặc vuông." |
| 2 | Đổi **🎨 Ảnh/prompt** từ 2 lên 3 → dòng đếm trên thanh nút đổi theo. Trả về 2. | "Ảnh trên prompt: mỗi prompt tạo từ một đến bốn ảnh. Dòng đếm phía trên đổi theo." |
| 3 | Chỉ ô **⚡ Luồng** = 3. | "Luồng là tổng số ảnh vẽ cùng lúc ở tab này, không nhân theo số tài khoản, và không vượt quá số tài khoản nhân với số luồng tối đa mỗi tài khoản. Bị báo bắn quá nhiều cùng lúc thì giảm ô này. Lưu ý: ô Luồng trên tài khoản nhân theo số tài khoản là của tab Phụ đề ra Video, không phải ô này." |
| 4 | Xổ ô **🖼️ Model**: Banana 2.1, Banana Pro, Banana Lite, ImageGen4 (không ref), 🎭 Muse AI, 💬 GPT Image (ChatGPT). Rê chuột hiện tooltip. | "Model: Banana 2.1 là mặc định. Ba bản Banana chạy bằng tài khoản Google, nhận ảnh tham chiếu và upscale được. ImageGen4 không nhận ảnh tham chiếu." |
| 5 | Chọn **🎭 Muse AI** → hai ô **🔍 Tự động Upscale** và **🧽 Gỡ logo Gemini ở góc ảnh** mờ đi. Rê chuột hiện *Không dùng được với Muse AI*. | "Muse AI dùng tài khoản Muse riêng, chậm hơn, không upscale, không gỡ logo nên hai ô này mờ đi." |
| 6 | Chọn **💬 GPT Image (ChatGPT)**. Trở lại **Banana 2.1** → hai ô sáng lại. | "GPT Image dùng tài khoản ChatGPT, khoảng bảy mươi giây một ảnh. Số ảnh chạy cùng lúc theo ô Luồng trên tài khoản ở tab ChatGPT. Đổi về Banana là hai ô kia dùng lại được." |
| 7 | Chỉ ô **🌐 Lấy proxy ngẫu nhiên từ kho**, rê chuột hiện tooltip. Chỉ chữ đếm bên cạnh `(2 proxy)`. | "Ô này tắt thì mỗi tài khoản đi qua proxy riêng gán ở tab Tài Khoản, chưa gán thì đi bằng IP máy. Bật lên thì tài khoản chưa có proxy riêng được bốc ngẫu nhiên một proxy trong kho. IP nào bị Google báo hoạt động bất thường thì tạm nghỉ, tài khoản tự đổi sang proxy khác. Tài khoản đã có proxy riêng thì dùng proxy đó trước; proxy riêng bị Google báo bất thường thì tài khoản chuyển sang proxy trong kho tới hết lượt, proxy đã gán không bị xoá. Chữ bên cạnh đếm số proxy trong kho; chữ đỏ nghĩa là đã bật mà kho không còn proxy dùng được." |
| 8 | Bấm **Kho proxy…** → hộp **🌐 Kho proxy** mở (làm mờ địa chỉ). Đóng ngay. | "Nút Kho proxy mở kho dùng chung để dán, xoá, kiểm tra proxy. Cách dùng kho có ở video riêng." |
| 9 | Tích **🔍 Tự động Upscale** → hai nút **2K** / **4K** sáng, **4K** đang chọn. | "Tự động Upscale phóng ảnh lên 2K hoặc 4K ngay khi tạo xong. Upscale lỗi thì vẫn giữ ảnh gốc. Ảnh sẽ lâu xong hơn." |
| 10 | Chỉ ô **🧽 Gỡ logo Gemini ở góc ảnh**, rê chuột cho tooltip hiện (*Tool kiểm TỪNG ảnh: ảnh có ngôi sao thì gỡ, kể cả khi chỉ tạo 1-2 ảnh…*). | "Gỡ logo Gemini kiểm từng ảnh sau khi tải về: ảnh có ngôi sao Gemini ở góc thì gỡ, kể cả chỉ có một ảnh; ảnh không có logo thì giữ nguyên. Ảnh Banana 2.1 hiện thường không có logo nên tích ô này cũng không sao. Tool ghi đè lên file gốc." |
| 11 | Xổ ô **🖼️ Định dạng**: *Tự động (như bản gốc)*, PNG, JPG, WEBP. | "Định dạng: Tự động giữ nguyên bản gốc, không mất chất lượng. JPG nhẹ hợp ghép video. WEBP nhẹ nhất nhưng vài phần mềm cũ không mở được." |
| 12 | Bỏ tích Upscale (giữ cài đặt mặc định cho đoạn làm thật). | "Phần làm thật mình để mặc định." |

#### Chương 8 · Khung Tải xuống

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô tích **Tự động tải về** (bật). | "Tự động tải về bật thì ảnh về máy ngay khi xong. Tắt thì phải bấm Tải tất cả sau, và không gỡ logo được." |
| 2 | Rê chuột lên ô đường dẫn → tooltip hiện đủ đường dẫn (làm mờ tên người dùng). | "Ô này là thư mục lưu ảnh, mặc định GeminiImages trong Downloads." |
| 3 | Bấm **📁** → chọn `D:\LVC_Demo\Anh\` → ô đổi, Log ghi *📁 Thư mục lưu: …*. | "Bấm thư mục để chọn chỗ lưu khác. Mỗi tác vụ nhớ thư mục riêng." |

#### Chương 9 · Bảng kết quả và thanh dưới bảng

Quay trên tác vụ **Mẻ mẫu** (đã có cả dòng ✅ và ❌).

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm ô **Mẻ mẫu**. Chỉ lần lượt các cột **#**, **Prompt**, **Số lượng**, **Model**, **Ảnh Reference**, **Trạng thái**, **Tiến độ**, **Kết quả**. | "Mỗi dòng là một prompt. Các cột: số thứ tự, prompt, số ảnh, model, ảnh tham chiếu, trạng thái, tiến độ và ảnh kết quả." |
| 2 | Bấm một ảnh nhỏ ở cột **Kết quả** → cửa sổ **Xem ảnh kết quả**. Đóng. | "Bấm ảnh nhỏ để xem to." |
| 3 | Rê chuột lên ô **Trạng thái** của dòng ❌ → tooltip lý do đầy đủ và cách sửa. Thanh **Tiến độ** đỏ. | "Dòng lỗi có thanh tiến độ đỏ. Rê chuột lên ô Trạng thái để đọc đủ lý do và cách sửa." |
| 4 | Xổ **🔍 Lọc trạng thái**, chọn **❌ Lỗi** → bảng chỉ còn dòng lỗi, nút xuất đổi thành *📤 Xuất N prompt (đang lọc)*. Chọn lại **Tất cả**. | "Lọc trạng thái để xem riêng dòng thành công, lỗi, đang chạy hay đang chờ." |
| 5 | Chỉ nút **🔄 Chạy lại 1 task lỗi** → bấm → hộp hỏi → Yes → dòng lỗi về **⏳ Chờ...**, hộp *Đã đặt lại trạng thái…*. | "Tool không tự chạy lại dòng lỗi. Bấm Chạy lại task lỗi, dòng lỗi về Chờ. Rồi bấm Bắt đầu mới thật sự chạy." |
| 6 | Chỉ **⬇️ Tải tất cả**, bấm → hộp *Tất cả ảnh đã được tải!*. | "Tải tất cả tải những ảnh chưa có trên máy, dùng khi đã tắt Tự động tải về." |
| 7 | Chỉ **💾 JSON** (không mở file). Chú thích: "File có email tài khoản — không gửi người lạ". | "Nút JSON xuất kết quả kỹ thuật. File này có email tài khoản, đừng gửi cho người lạ." |
| 8 | Bấm **📤 Xuất 10 prompt** → hộp lưu file, xổ ô kiểu: *Text*, *JSON*, *CSV*. Lưu `.csv` → hộp *Đã xuất 10 prompt*. | "Xuất prompt ghi prompt các dòng đang hiện ra file txt, json, hoặc csv mở bằng Excel." |
| 9 | Bấm **📁 Mở** → Explorer mở thư mục ảnh. | "Mở là vào thẳng thư mục ảnh." |
| 10 | Bấm **♻️ Đặt lại trạng thái** → hộp hỏi *Đặt lại trạng thái … dòng về Chờ?* → No. | "Đặt lại trạng thái bỏ mọi kết quả, đưa cả bảng về Chờ nhưng giữ prompt. Dùng khi muốn chạy lại cả bộ." |

#### Chương 10 · Menu chuột phải trong bảng

Vẫn ở **Mẻ mẫu**.

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chọn 1 dòng, chuột phải → menu hiện đầy đủ. Lướt chậm từ trên xuống. | "Chuột phải trên bảng có rất nhiều việc. Mình đi lần lượt." |
| 2 | **✏️ Sửa prompt đã chọn** → hộp Quản lý Prompts ở chế độ *Thêm 1 prompt* có sẵn chữ. Sửa một từ → OK → ô Prompt đổi. | "Sửa prompt đã chọn mở lại hộp nhập prompt với chữ đang có." |
| 3 | Chuột phải → **🖼️ Sửa Prompt + Reference** → hộp **🖼️ Chỉnh sửa Prompt + Ảnh Reference Riêng**: ô **📝 Prompt**, nút **📁 Chọn hàng loạt**, 10 ô ảnh có **📁** / **❌**. Bấm Cancel. | "Sửa Prompt cộng Reference sửa chữ và ảnh tham chiếu riêng của đúng dòng đó, tối đa mười ảnh." |
| 4 | Chuột phải → **📋 Copy prompt đã chọn** → hộp *Đã chép 1 prompt vào clipboard*. | "Copy prompt chép prompt đầy đủ để dán sang chỗ khác." |
| 5 | Chỉ **📤 Xuất prompt đã chọn ra file**. | "Xuất prompt đã chọn giống nút xuất, nhưng chỉ các dòng đang chọn." |
| 6 | Chọn 3 dòng (Shift), chuột phải → **🖼️ Sửa Prompt + Reference hàng loạt (3 dòng)** → hộp **🖼️ Sửa hàng loạt (3 prompts)**. Tích **Thay đổi ảnh reference** → hai nút **📁 Chọn ảnh reference...**, **🗑️ Xóa tất cả ảnh** sáng. Bấm **❌ Hủy**. | "Chọn nhiều dòng thì có Sửa hàng loạt: đặt cùng một prompt hoặc cùng bộ ảnh tham chiếu cho cả loạt." |
| 7 | Chuột phải → **🖼️ Áp dụng 1 ảnh Reference cho 3 dòng** → cột **Ảnh Reference** của 3 dòng hiện ảnh. Rồi **🗑️ Xóa Reference của các dòng đã chọn** → về *Không có*. | "Áp dụng ảnh Reference lấy ảnh chung bên trái gán cho các dòng chọn. Xóa Reference bỏ ảnh, dòng đó tạo ảnh chỉ từ chữ." |
| 8 | Chuột phải → **📷 Gán ảnh lần lượt cho 3 dòng đã chọn** → chọn 3 ảnh → mỗi dòng một ảnh. | "Gán ảnh lần lượt: ảnh một vào dòng một, ảnh hai vào dòng hai. Bấm chuột phải khi chưa chọn dòng nào thì có mục gán cho tất cả prompt." |
| 9 | Chuột phải → **📦 Gom nhóm 3 dòng** → hộp **📦 Gom nhóm — Chuỗi ảnh tuần tự** → OK. Cột **#** thành `📦1-…`, nền đổi màu, **Số lượng** thành `1 ảnh (📦)`. | "Gom nhóm: các prompt trong nhóm chạy lần lượt, ảnh trước làm tham chiếu cho ảnh sau, mỗi prompt một ảnh. Một prompt lỗi thì dừng cả nhóm. Chỉ gom được các dòng liền nhau." |
| 10 | Chuột phải → **📦 Bỏ gom nhóm** → về bình thường. | "Bỏ gom nhóm tách ra." |
| 11 | Chuột phải → chỉ **🔄 Chạy lại 3 dòng đã chọn**. Chọn cả dòng ✅ và ❌ → chuột phải → có thêm **🔄 Chạy lại dòng lỗi đã chọn**. | "Chạy lại dòng đã chọn đưa mọi dòng chọn về Chờ, kể cả dòng đã xong. Khi vùng chọn lẫn cả dòng lỗi, có thêm mục chỉ chạy lại dòng lỗi. Sau đó vẫn phải bấm Bắt đầu." |
| 12 | Chọn dòng ✅, chuột phải → **🔍 Upscale (2 ảnh)** → **🔍 Upscale 4K**. Ô trạng thái *🔍 Upscale 4K...*, Log chạy. Tua nhanh. | "Upscale phóng ảnh đã có lên 2K hoặc 4K, file mới nằm cạnh ảnh gốc. Mục 1K chỉ tải lại bản gốc từ server." |
| 13 | Chỉ **🗑️ Xóa dòng đã chọn**, **♻️ Đặt lại trạng thái (giữ prompt)**, **🗑️ Xóa tất cả (cả prompt)**. | "Xóa dòng đã chọn bỏ dòng khỏi bảng, không xoá file ảnh. Hai mục cuối giống nút Đặt lại trạng thái và nút thùng rác." |
| 14 | Chuột phải → **🔍 Xem chi tiết** → hộp **🔍 Chi tiết tác vụ** nền đen (**làm mờ email**). Bấm **📋 Copy to Clipboard**, **Đóng**. | "Xem chi tiết cho toàn bộ thông tin của dòng, dùng khi cần gửi hỗ trợ. Khối này có email tài khoản, che đi trước khi đăng lên mạng." |

#### Chương 11 · Khung Log

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **▼ Mở rộng** → khung Log cao lên. Bấm **▲ Thu nhỏ**. (Làm mờ dòng tên tài khoản.) | "Khung Log ghi lại từng bước. Mở rộng để đọc, thu nhỏ để nhường chỗ cho bảng. Cần hỗ trợ thì chụp khung này gửi kèm." |

#### Chương 12 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải **Mẻ mẫu** → **🗑️ Đóng tác vụ** → Yes. Bấm ô **Mimi va Bao**. | "Giờ làm thật. Mình dùng tác vụ Mimi và Bao." |
| 2 | **➕ Thêm Prompts** → chế độ **➕ Thêm hàng loạt** → **📂 Import từ file** `prompts_10.txt`. **Prompt cố định**: `Pixar 3D style, warm lighting`, Ghép vào **Đầu mỗi prompt** → **OK**. Bảng hiện 10 dòng **⏳ Chờ...**, dòng đếm `10 prompts × 2 = 20 ảnh`. | "Thêm mười prompt, kèm prompt cố định để cả lô cùng phong cách. Bấm OK, bảng có mười dòng." |
| 3 | **👥 Thêm nhân vật hàng loạt** → chọn `Mimi.png`, `Bao.png` → hộp **👥 Xác nhận tên nhân vật**, tên *Mimi*, *Bao* → **✅ Áp dụng** → hộp *Đã gán cho 7/10 prompts*. Cột **Ảnh Reference** hiện ảnh. | "Thêm nhân vật hàng loạt, tool lấy tên từ tên file và gán ảnh vào các prompt có tên Mimi hoặc Bao." |
| 4 | Khung Cài đặt: Portrait (9:16), Ảnh/prompt 2, Luồng 3, Banana 2.1, **tích 🧽 Gỡ logo Gemini ở góc ảnh**. Khung Tải xuống: `D:\LVC_Demo\Anh\`. | "Kiểm tra cài đặt và thư mục lưu. Lần này mình tích gỡ logo để xem tool kiểm từng ảnh." |
| 5 | Bấm **▶ Bắt đầu** → nút thành **⏳ Đang xử lý...**, **⏹️ Dừng** sáng. Log in *🚀 … BẮT ĐẦU TẠO 20 ẢNH* (làm mờ dòng tài khoản). Thanh tiến độ tổng chạy, ô tác vụ có vòng xanh. Tua nhanh. | "Bấm Bắt đầu. Tool chia việc cho các tài khoản đang bật, ảnh về tới đâu hiện tới đó." |
| 6 | Trong lúc chạy: bấm **＋** tạo **Tác vụ 3**, thêm 3 prompt, bấm nút → nút ghi **🕒 Xếp hàng** → bấm → thành **🕒 Xếp hàng thứ 1**, ô tác vụ có `🕒 1`. | "Đang chạy mà muốn chuẩn bị mẻ khác, cứ thêm tác vụ và bấm Xếp hàng. Xong mẻ này, tool nghỉ ba mươi giây rồi tự chạy mẻ kế." |
| 7 | Quay lại **Mimi va Bao**, các dòng thành **✅ Hoàn thành**, cột **Kết quả** đầy ảnh. Mở rộng Log, zoom *🧽 Đang gỡ logo Gemini trên 20 ảnh...* rồi *✅ Không thấy logo trên 20 ảnh — không đụng vào ảnh nào* (hoặc *🧽 Đã gỡ logo khỏi N ảnh (kiểm từng ảnh)* nếu tài khoản có đóng logo). Nếu có dòng ❌: **🔄 Chạy lại tất cả task lỗi** → Yes → **▶ Bắt đầu**. | "Xong. Log báo kết quả gỡ logo: ảnh nào có logo thì gỡ, không có thì giữ nguyên. Dòng nào lỗi thì bấm Chạy lại task lỗi rồi bấm Bắt đầu." |
| 8 | Bấm **📁 Mở** → thư mục `D:\LVC_Demo\Anh\` với 20 ảnh. | "Bấm Mở để vào thư mục ảnh. Vậy là xong một mẻ." |

#### Chương 13 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tác vụ trống, bấm **▶ Bắt đầu** → hộp **Thiếu thông tin**: *Vui lòng nhập prompts!* | "Bấm Bắt đầu khi bảng trống, tool báo Vui lòng nhập prompts. Thêm prompt trước." |
| 2 | Bảng toàn ✅, bấm **▶ Bắt đầu** → hộp *Tất cả các ảnh đã được tạo thành công! Không có ảnh nào cần tạo thêm.* | "Bảng đã xong hết thì không còn gì để tạo. Muốn tạo lại thì Đặt lại trạng thái trước." |
| 3 | Rê chuột ô Trạng thái dòng lỗi *Bắn quá nhiều cùng lúc — giảm Luồng, chờ 5 phút*. | "Bắn quá nhiều cùng lúc: giảm ô Luồng, chờ năm phút rồi chạy lại." |
| 4 | Dòng lỗi *Dính người nổi tiếng — bỏ tên riêng* / *Nội dung vi phạm chính sách — sửa lời tả*. | "Lỗi về nội dung thì phải sửa prompt. Chạy lại y nguyên sẽ bị chặn tiếp." |
| 5 | Dòng lỗi *Hết lượt hôm nay của model — đổi tài khoản*. | "Hết lượt hôm nay của model: đổi tài khoản, đổi model, hoặc chờ sang ngày mới." |
| 6 | Dòng lỗi *Tài khoản hết phiên — đăng nhập lại* → tab **Tài Khoản**, chuột phải tài khoản → **🔄 Reload cookie (Flow + Gemini)** (làm mờ email). | "Tài khoản hết phiên: vào tab Tài Khoản, chuột phải tài khoản, chọn Reload cookie." |
| 7 | Dòng lỗi *Google chặn mã xác minh/IP — chạy lại task lỗi*. Rê chuột cho câu đầy đủ hiện. | "Google chặn mã xác minh hoặc IP: mã xác minh hỏng, hoặc IP của máy hay proxy đang bị Google soi. Không phải lỗi prompt, thường chỉ cần chạy lại. Nhiều tài khoản cùng dính thì đổi proxy hoặc bật Kho proxy, tool tự đổi IP và cho tài khoản nghỉ hai, năm, rồi mười phút. Cả loạt đều dính thì giảm Luồng." |
| 8 | Chọn Model **🎭 Muse AI** khi chưa có tài khoản Muse, bấm chạy → hộp **Chưa có tài khoản Muse**. | "Chọn Muse AI mà chưa có tài khoản Muse thì tool báo ngay. Thêm tài khoản ở Tài Khoản, mục Muse AI." |
| 9 | Log có dòng *🧽 Đã gỡ logo khỏi N ảnh (kiểm từng ảnh) · K ảnh không gỡ được* (ảnh dựng nếu không gặp thật). | "Báo có ảnh không gỡ được logo: file ảnh hỏng hoặc đang mở ở phần mềm khác. Đóng phần mềm đó, tạo lại ảnh. Còn ảnh bị in ngôi sao tối ở góc khi chạy bản cũ trước 1.1.66 thì không sửa ngược được, tạo lại ảnh đó." |
| 10 | Chọn 2 dòng cách nhau, chuột phải → **📦 Gom nhóm 2 dòng** → hộp *Chỉ gom nhóm các dòng LIÊN TIẾP nhau!* | "Gom nhóm chỉ được các dòng liền nhau." |

#### Kết

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thư mục 20 ảnh, logo LVC Media. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V13 · `replace-character` · Thay thế nhân vật trong ảnh

- **Trang web**: Tạo ảnh → Thay Thế nhân vật
- **Độ dài**: khoảng 13–14 phút (chia chương)
- **Chuẩn bị**:
  - Thư mục `D:\demo-thay-the\anh-goc\` có 8 ảnh khổ ngang 16:9 cùng một nhân vật (ví dụ cô gái áo đỏ), tên `01.png` … `08.png`. Trong thư mục này tạo thêm một thư mục con `cu\` có vài ảnh (để chứng minh tool không quét thư mục con).
  - Một ảnh lẻ `D:\demo-thay-the\09-co-nguoi-phu.png`: có cô gái áo đỏ và một người đứng phía sau bên trái (dùng để demo chế độ xoá).
  - Một ảnh nhân vật mới, nền trắng, rõ mặt, tên file có nghĩa: `D:\demo-thay-the\co gai ao xanh.png`. Một file tên ngắn `ab.png` (cùng ảnh) để demo câu mẫu khi tên file quá ngắn.
  - Kho nhân vật (tab Tạo Image) đã có sẵn ít nhất 1 nhân vật, ví dụ *Ông lão*.
  - 2–3 tài khoản Google Flow đang **bật** ở tab Tài Khoản, ví dụ `ten.demo@gmail.com`.
  - Kho proxy có 1–2 proxy mẫu **đang bật** (thêm qua Cài Đặt → **Mở kho proxy…**, hoặc nút **Kho proxy…** ở tab Tạo Image). Ô dán proxy cũ ở tab Cài Đặt không còn.
  - Trước khi quay: vào tab Thay Thế bấm **🗑️ Xóa tất cả** cho bảng trống; đặt **Tỷ lệ** 16:9, **Model Ảnh** Banana 2.1, **Số lần retry** 30.
  - Khi dựng: **làm mờ** email tài khoản trong khung Log, địa chỉ proxy, và mọi mã/khoá nếu lọt vào khung hình.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Bố cục tab · 00:40 Bước 1 Import ảnh · 01:45 Bước 2 Chọn ảnh thay thế · 03:15 Bước 3 Yêu cầu thay thế · 04:15 Cài đặt · 05:45 Chạy và dừng · 06:45 Bảng kết quả · 08:00 Thống kê, lọc, nút dưới bảng · 09:00 Menu chuột phải · 10:30 Log tác vụ · 11:00 Làm thật từ đầu đến cuối · 12:45 Lỗi hay gặp (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chia đôi màn hình: bên trái 4 ảnh gốc cô gái áo đỏ, bên phải 4 ảnh kết quả cô gái áo xanh, cùng bối cảnh. Lướt nhanh. | "Tám ảnh, cùng một bối cảnh, nhân vật đã được thay hết bằng một nhân vật mới. Video này hướng dẫn từng nút của tab Thay Thế để bạn làm được như vậy." |

#### Chương 1 · Bố cục tab

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 2 | Thanh bên trái, bấm **🔄 Thay Thế**. Tab mở ra, tiêu đề *🔄 Thay Thế Nhân Vật*. | "Ở thanh bên trái, bấm Thay Thế." |
| 3 | Khoanh vùng cột trái (Bước 1, 2, 3, Cài đặt, hai nút dưới cùng), rồi cột phải (bảng), rồi dải **📋 Log tác vụ ▼** dưới đáy. | "Cột trái là ba bước và phần cài đặt, hai nút chạy nằm dưới cùng. Cột phải là bảng kết quả. Dưới đáy là khung log." |
| 4 | Lướt chuột qua tab **Tài Khoản**, thấy 2–3 tài khoản Google Flow đang bật (email đã làm mờ). | "Trước khi làm, cần ít nhất một tài khoản Google Flow đang bật ở tab Tài Khoản. Tool sẽ chia ảnh lần lượt cho các tài khoản." |

#### Chương 2 · Bước 1: Import ảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 5 | Chỉ dòng chữ xám *Chưa có ảnh nào* dưới hai nút. | "Dòng chữ này cho biết đang có bao nhiêu ảnh. Hiện chưa có ảnh nào." |
| 6 | Bấm **📂 Chọn ảnh (Thư mục)**, chọn `D:\demo-thay-the\anh-goc\`. Hiện thanh *Đang import* rồi hộp *Đã thêm 8 ảnh vào danh sách!*. Bảng có 8 dòng, chữ dưới nút thành *Đã chọn 8 ảnh* màu xanh. | "Bấm Chọn ảnh Thư mục, chọn cả thư mục ảnh. Tool lấy mọi ảnh png, jpg, jpeg, webp, mỗi ảnh thành một dòng. Lưu ý: ảnh trong thư mục con không được lấy. Thư mục này có thư mục con, nhưng chỉ tám ảnh bên ngoài được thêm." |
| 7 | Bấm lại **📂 Chọn ảnh (Thư mục)**, chọn đúng thư mục cũ. Hộp *Tất cả các ảnh đã được thêm vào danh sách!*. | "Chọn lại thư mục cũ thì tool báo các ảnh đã có. Ảnh trùng luôn bị bỏ qua, không bị nhân đôi." |
| 8 | Bấm **📁 Chọn ảnh (File)**, chọn `09-co-nguoi-phu.png`. Bảng thêm dòng thứ 9, chữ thành *Đã chọn 9 ảnh*. | "Nút Chọn ảnh File dùng khi chỉ cần vài ảnh lẻ, giữ Ctrl để chọn nhiều. Ảnh mới được thêm nối vào cuối bảng, ảnh cũ vẫn giữ." |

#### Chương 3 · Bước 2: Chọn ảnh thay thế

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 9 | Chỉ khung viền nét đứt *Chưa chọn*. Chỉ cột **Dùng ảnh thay thế** đang bỏ tích, cột **Prompt** trống. | "Bước hai là chọn ảnh nhân vật mới, gọi là ảnh mẫu. Cả loạt ảnh sẽ dùng chung một ảnh mẫu này." |
| 10 | Bấm **🖼️ Chọn ảnh thay thế**. Hộp thoại mở ở thẻ **📚 Kho**, thấy nhân vật *Ông lão*. Bấm một lần vào ông lão (được tô chọn). | "Thẻ Kho là kho nhân vật dùng chung với tab Tạo Image. Bấm một lần để chọn, nhấp đúp để chọn và đóng hộp luôn." |
| 11 | Chuyển sang thẻ **📤 Upload**, bấm **📤 Chọn ảnh**, chọn `co gai ao xanh.png`. Khung xem trước hiện ảnh, viền xanh. | "Ảnh chưa có trong kho thì vào thẻ Upload, bấm Chọn ảnh lấy từ máy. Ảnh mẫu nên rõ mặt, rõ trang phục, nền đơn giản, AI sẽ chép giống hơn." |
| 12 | Chỉ vào hai thẻ. Chú thích chữ trên màn hình: "Thẻ 🤖 AI chỉ hiện ở một số máy". | "Tool lấy ảnh ở thẻ bạn thao tác sau cùng, ở đây là ảnh vừa upload. Một số máy có thêm thẻ AI để vẽ ảnh mẫu bằng mô tả. Không thấy thẻ đó thì dùng Kho hoặc Upload là đủ." |
| 13 | Bấm **✅ Chọn**. Hộp đóng. Khung xem trước cột trái hiện cô gái áo xanh viền xanh, dưới ghi `co gai ao xanh.png`. Ô Bước 3 tự có câu *Thay thế nhân vật trong ảnh bằng Co Gai Ao Xanh*. Cột **Prompt** của 9 dòng có cùng câu, cột **Dùng ảnh thay thế** tự tích hết. | "Bấm Chọn. Ảnh mẫu hiện ở đây. Vì ô yêu cầu đang trống, tool tự điền câu thay thế nhân vật bằng tên file, và chép câu đó vào cột Prompt của mọi dòng. Ô Dùng ảnh thay thế cũng tự tích hết. Đặt tên file ảnh mẫu có nghĩa thì câu tự điền dùng được luôn." |
| 14 | (Cảnh phụ, có thể cắt) Xoá chữ ô Bước 3, mở lại hộp, Upload `ab.png`, **✅ Chọn**. Câu tự điền thành *…bằng nhân vật có trong ảnh được upload*. Sau đó chọn lại `co gai ao xanh.png`. | "Tên file ngắn quá, dưới ba ký tự, thì câu tự điền là: thay bằng nhân vật có trong ảnh được upload." |
| 15 | Bấm **🖼️ Chọn ảnh thay thế**, rồi **❌ Hủy**. Ảnh mẫu cũ vẫn giữ. | "Mở hộp rồi bấm Hủy thì ảnh mẫu cũ vẫn giữ nguyên. Chưa chọn ảnh nào mà bấm Chọn, tool sẽ nhắc: Vui lòng chọn ảnh thay thế." |

#### Chương 4 · Bước 3: Yêu cầu thay thế

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 16 | Chỉ ô **Mô tả yêu cầu thay thế**. | "Bước ba là câu yêu cầu gửi cho AI. Viết tiếng Việt hay tiếng Anh đều được. Nói rõ ai trong ảnh gốc cần thay. Phần giữ nguyên nền, ánh sáng, góc máy tool tự dặn thêm, bạn không cần viết." |
| 17 | Sửa câu thành *Thay cô gái áo đỏ bằng cô gái trong ảnh mẫu, giữ nguyên tư thế*. Zoom cột **Prompt**: vẫn là câu cũ *…Co Gai Ao Xanh*. | "Đây là cái bẫy quan trọng nhất. Mình vừa sửa câu ở đây, nhưng nhìn cột Prompt trong bảng: vẫn là câu cũ. Sửa ô này sau khi đã chọn ảnh mẫu thì bảng không tự đổi theo." |
| 18 | Bấm **📋 Áp dụng prompt cho tất cả dòng**. Hộp xác nhận ghi số dòng, câu prompt, dòng *Sẽ ghi đè tất cả prompt riêng*. Bấm **Yes** → hộp *Đã áp dụng prompt cho 9 dòng!*. Cột **Prompt** đổi hết sang câu mới. | "Vì vậy mỗi lần sửa ô này, bấm Áp dụng prompt cho tất cả dòng, chọn Yes. Giờ cả chín dòng đã nhận câu mới. Lưu ý nút này ghi đè cả prompt riêng của từng dòng." |
| 19 | Xoá trắng ô, bấm **📋 Áp dụng prompt cho tất cả dòng** → cảnh báo *Vui lòng nhập prompt trước!*. Bấm Ctrl+Z dán lại câu. | "Ô trống mà bấm thì tool nhắc nhập prompt trước." |

#### Chương 5 · Cài đặt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 20 | Mở ô **📐 Tỷ lệ**: *16:9 (Ngang - Youtube)*, *9:16 (Dọc - Tiktok/Shorts)*, *1:1 (Vuông - Instagram)*. Giữ 16:9. | "Tỷ lệ là khổ ảnh kết quả. Chọn giống khổ ảnh gốc. Ảnh gốc ngang mà chọn dọc thì AI phải dựng lại khung hình, bố cục dễ lệch. Ảnh mẫu của mình là 16:9 nên giữ nguyên." |
| 21 | Mở ô **🖼️ Model Ảnh**: *Banana 2.1*, *Banana Pro*, *Banana Lite*, *ImageGen4 (Imagen 3.5)*. Rê chuột cho hiện chú thích. Gạch chéo đỏ lên dòng ImageGen4 khi dựng. | "Model vẽ. Banana 2.1 là mặc định, cân bằng. Banana Pro đẹp hơn nhưng chậm. Banana Lite nhanh, nhẹ. Đừng chọn ImageGen4 ở tab này: model đó không nhận ảnh đầu vào, nó sẽ vẽ ảnh mới hoàn toàn, bỏ qua cả ảnh gốc lẫn ảnh mẫu." |
| 22 | Ô **⚙️ Số luồng**, bấm mũi tên lên xuống (1–10), chỉ chữ *concurrent*. Để 3. | "Số luồng là số ảnh làm cùng lúc, từ một đến mười, mặc định ba. Có nhiều tài khoản thì tăng lên. Ít tài khoản mà để cao, Google dễ chặn tạm, báo lỗi bốn hai chín." |
| 23 | Ô **🔄 Số lần retry**, chỉ chữ *lần*. Kéo về 0, gạch đỏ khi dựng, rồi trả về 30. | "Số lần retry là số lần tự thử lại khi lỗi, mỗi lần cách nhau mười lăm giây, mặc định ba mươi. Tuyệt đối đừng đặt bằng không: đặt không là tool không thử lần nào, dòng báo lỗi ngay. Lỗi do tài khoản như hết lượt hay hết phiên thì tool tự đổi sang tài khoản khác." |
| 24 | Tích **Sử dụng Proxy**. Bên cạnh hiện *(2 proxy)* màu xanh (làm mờ nếu lộ địa chỉ). Mở khung Log thấy dòng *🌐 Proxy đã được BẬT - sẽ sử dụng proxy từ tab Cài Đặt*. Bỏ tích lại. | "Ô Sử dụng Proxy gửi yêu cầu qua các proxy đang bật trong kho proxy dùng chung. Kho mở ở tab Cài Đặt, nút Mở kho proxy, hoặc nút Kho proxy ở tab Tạo Image. Bên cạnh hiện số proxy đang bật, chữ đỏ Chưa cấu hình là kho chưa có proxy nào bật. Chỉ bật khi mạng của bạn bị chặn. Bình thường để tắt." |

#### Chương 6 · Chạy và dừng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 25 | Chỉ hai nút dưới cùng cột trái: **🚀 Bắt đầu thay thế** (xanh lá, sáng), **⏹️ Dừng tác vụ** (xám). | "Hai nút chạy nằm dưới cùng cột trái. Bắt đầu thay thế sáng khi bảng có ảnh. Dừng tác vụ chỉ sáng khi đang chạy." |
| 26 | Bấm **🚀 Bắt đầu thay thế**. Khung xanh hiện *🚀 Bắt đầu xử lý 9 ảnh...*, thanh tiến độ chung hiện. Cột **Trạng thái** chuyển *⏳ Đang xử lý...*, cột **Tiến độ** của 3 dòng đầu chạy 10%, 30%… | "Bấm Bắt đầu. Tool chạy mọi dòng đang chờ, ba dòng một lúc theo số luồng. Khung xanh và thanh tiến độ cho biết đã xong bao nhiêu." |
| 27 | Sau khoảng 2 dòng ✅, bấm **⏹️ Dừng tác vụ**. Các dòng còn lại chuyển *⏸️ Đang dừng...* rồi *⏸️ Đã hủy*. Khung xanh *⏸️ Đã dừng N tác vụ*. | "Muốn dừng giữa chừng, bấm Dừng tác vụ. Có thể mất vài giây. Ảnh đã xong vẫn giữ, các dòng chưa xong chuyển thành Đã hủy." |
| 28 | Bấm lại **🚀 Bắt đầu thay thế** → hộp *Không có tác vụ nào đang chờ xử lý. Đặt lại trạng thái các dòng cần chạy lại trước.* | "Bấm Bắt đầu lại thì tool báo không có tác vụ nào đang chờ. Vì tool chỉ chạy dòng đang Chờ. Dòng đã xong, đã lỗi hay đã hủy phải đặt lại trạng thái trước. Phần đặt lại có ở chương menu chuột phải." |

#### Chương 7 · Bảng kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 29 | Chỉ cột **Ảnh gốc**, **Ảnh sau thay thế** (dòng ✅ có ảnh, dòng khác ghi *Chưa xử lý*). | "Mỗi dòng là một ảnh. Cột đầu là ảnh gốc, cột hai là ảnh kết quả. Chưa có thì ghi Chưa xử lý." |
| 30 | Rê chuột lên ô **Prompt** cho hiện chú thích đủ câu. Nhấp đúp vào ô, gõ thêm chữ; gạch đỏ khi dựng, bấm Esc. | "Cột Prompt là câu yêu cầu riêng của dòng, rê chuột để đọc đủ. Lưu ý: đừng nhấp đúp sửa thẳng trong ô. Chữ trong ô đổi nhưng tool vẫn chạy câu cũ. Muốn sửa, dùng chuột phải, Sửa prompt." |
| 31 | Bỏ tích ô **Dùng ảnh thay thế** ở dòng 9 (ảnh có người phụ). | "Cột Dùng ảnh thay thế. Có tích là thay nhân vật bằng ảnh mẫu. Bỏ tích là chế độ xoá: AI xoá người hay vật được nói trong prompt rồi lấp nền cho liền." |
| 32 | Chỉ cột **Trạng thái**: *✅ Thành công*, *⏸️ Đã hủy*. Bật chú thích trên màn hình bảng nghĩa các trạng thái. | "Cột Trạng thái: Chờ là sẵn sàng, Đang xử lý là đang chạy, Thành công là xong, dấu chéo đỏ là lỗi, Đã hủy là bị dừng." |
| 33 | Zoom cột **Tiến độ**: thanh %, ô ✅ xanh. (Nếu có cảnh quay lỗi: số `429` đỏ.) | "Cột Tiến độ: mười phần trăm là đang tải ảnh gốc lên, bốn mươi là tải ảnh mẫu, sáu mươi là đang vẽ, chín mươi là tải ảnh về, dấu tích là xong. Hiện số đỏ như bốn hai chín là mã lỗi Google, tool vẫn đang tự thử lại." |
| 34 | Bấm **👁️ Xem** ở dòng ✅. Cửa sổ ảnh lớn, dưới ghi tên file `001_01_replaced.jpg`, bấm **✅ Đóng**. | "Cột Hành động có nút Xem, sáng khi dòng đã có ảnh. Bấm để xem ảnh cỡ lớn." |

#### Chương 8 · Thống kê, lọc và các nút dưới bảng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 35 | Chỉ dòng **📊 Thống kê: Tổng: 9 \| ✅ Thành công: 2 \| …**. | "Dòng thống kê đếm cả bảng: tổng, thành công, đang xử lý, chờ, lỗi." |
| 36 | Mở ô **🔍 Lọc trạng thái**, chọn *✅ Thành công*: bảng chỉ còn 2 dòng. Chọn lại *Tất cả*. | "Ô Lọc trạng thái chỉ hiện dòng theo trạng thái. Bảng dài thì lọc Lỗi để tìm nhanh. Lọc chỉ ẩn dòng, không xoá. Xem xong nhớ chọn lại Tất cả." |
| 37 | Chỉ nút **🔄 Chạy lại tất cả task lỗi** đang xám. | "Nút Chạy lại tất cả task lỗi chỉ sáng khi có dòng lỗi, lúc đó chữ trên nút ghi rõ số dòng lỗi. Bấm nút này chỉ đặt các dòng lỗi về Chờ, chưa chạy ngay. Phải bấm Bắt đầu thay thế sau đó." |
| 38 | Rê chuột lên **📁 Mở thư mục** cho hiện đường dẫn, bấm. Explorer mở thư mục `session_<ngày>_<giờ>`, thấy `log.txt` và file `001_01_replaced.jpg`. | "Mở thư mục mở thư mục ảnh của lượt chạy gần nhất. Mỗi lần bấm Bắt đầu, tool tạo một thư mục session mới, có file log. Ảnh kết quả có số thứ tự dòng và đuôi replaced." |
| 39 | Chỉ **🗑️ Xóa tất cả** (không bấm Yes). Bấm vào, thấy hộp *Xóa tất cả 9 task? … không thể hoàn tác!*, bấm **No**. | "Xóa tất cả gỡ mọi dòng khỏi bảng, có hỏi trước. Chỉ xoá khỏi bảng, ảnh trên máy vẫn còn. Mình bấm No để giữ lại." |

#### Chương 9 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 40 | Chọn dòng 3 đến 5 (Shift + bấm), chuột phải. Menu hiện đủ mục. | "Chọn một hoặc nhiều dòng rồi bấm chuột phải. Menu chỉ hiện mục hợp với các dòng đã chọn." |
| 41 | Bấm *✏️ Sửa prompt cho 3 dòng đã chọn*. Hộp **✏️ Chỉnh sửa Prompt** mở, ô đã điền sẵn 3 câu hiện tại, chế độ **Đặt lần lượt** đang chọn. | "Sửa prompt mở hộp chỉnh sửa. Ô đã điền sẵn prompt hiện tại của các dòng, mỗi dòng một câu." |
| 42 | Ở **Đặt lần lượt**, sửa câu thứ hai thành *Thay cô gái áo đỏ bằng cô gái trong ảnh mẫu, đang cười*. Chỉ dòng chữ nhỏ *Bạn đã nhập 3 prompt(s)*. Bấm **OK** → *Đã đặt prompt cho 3 dòng!*. Cột Prompt dòng 4 đổi. | "Chế độ Đặt lần lượt: câu thứ nhất cho dòng thứ nhất, câu thứ hai cho dòng thứ hai, cứ thế. Gõ ít câu hơn số dòng thì tool hỏi lại, các dòng cuối giữ câu cũ." |
| 43 | Mở lại hộp, chọn **Đặt cho tất cả (cùng một prompt)**, xoá hết, gõ một câu. Chỉ dòng chữ *Prompt này sẽ được áp dụng cho tất cả 3 dòng đã chọn.* Bấm **Cancel**. | "Chế độ Đặt cho tất cả: cả ô là một prompt, gán cho mọi dòng đã chọn. Nhớ xoá các câu điền sẵn trước khi gõ. Cancel để bỏ." |
| 44 | Chuột phải dòng 9 → *☑️ Bật dùng ảnh thay thế* (vì đang tắt), ô tích bật. Chuột phải lần nữa → *🔲 Tắt dùng ảnh thay thế*. | "Bật, Tắt dùng ảnh thay thế làm giống ô tích trong bảng, nhưng cho nhiều dòng một lúc. Chọn lẫn dòng bật và tắt thì menu hiện cả hai." |
| 45 | Chuột phải dòng 1 → *👁️ Xem ảnh gốc* (cửa sổ ảnh gốc, ✅ Đóng) → *👁️ Xem ảnh sau thay thế*. | "Xem ảnh gốc và Xem ảnh sau thay thế mở ảnh cỡ lớn để so." |
| 46 | Chọn các dòng *⏸️ Đã hủy*, chuột phải → *🔄 Đặt lại trạng thái N dòng đã chọn* → **Yes** → hộp *Đã đặt lại trạng thái…*. Các dòng về *⏳ Chờ*. | "Đặt lại trạng thái đưa dòng về Chờ để chạy lại, dùng cho dòng đã hủy, dòng lỗi, hay dòng đã xong mà muốn vẽ lại. Khi chọn nhiều dòng sẽ có hai mục: đặt lại cả nhóm, hoặc chỉ dòng vừa bấm chuột phải." |
| 47 | Chuột phải dòng ✅ → **🔍 Upscale (1 ảnh)** → *🔍 Upscale 2K*. Trạng thái *🔍 Upscale 2K...* rồi *✅ Upscale 2K OK*. Mở thư mục thấy `01_upscale_2K.jpg`. | "Upscale phóng to ảnh kết quả lên 1K, 2K hoặc 4K, lưu cạnh ảnh kết quả. Mục này chỉ có với ảnh vừa tạo trong lần mở tool này. Tắt tool mở lại là mất. Nếu upscale lỗi, dòng bị tính là lỗi, nên cẩn thận khi bấm chạy lại tất cả task lỗi." |
| 48 | Chuột phải → chỉ *🗑️ Xóa dòng đã chọn* và *🗑️ Xóa tất cả* (không bấm). | "Hai mục cuối là xoá dòng đã chọn và xoá tất cả. Cả hai chỉ gỡ khỏi bảng, không xoá file." |

#### Chương 10 · Log tác vụ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 49 | Bấm **📋 Log tác vụ ▼**, khung đen mở, mũi tên thành ▲. Lướt các dòng *🔄 Using account…* (làm mờ email), *🎨 Generating…*. | "Khung Log ghi từng bước của từng dòng: tài khoản đang dùng, lần thử lại, đổi tài khoản, lỗi. Chữ đỏ là lỗi, cam là cảnh báo, xanh lá là xong. Khi quay màn hình gửi người khác, nhớ che email trong log." |
| 50 | Bấm **🗑️ Xóa log**, khung trống. Bấm **📋 Log tác vụ ▲** để đóng. | "Xóa log chỉ xoá chữ trong khung, không ảnh hưởng ảnh hay bảng. Bấm lại tiêu đề để thu gọn." |

#### Chương 11 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 51 | **🗑️ Xóa tất cả** → Yes. Bảng trống. Xoá trắng ô Bước 3. | "Giờ làm lại một lượt hoàn chỉnh từ đầu." |
| 52 | **📂 Chọn ảnh (Thư mục)** → `anh-goc`, 8 dòng. **📁 Chọn ảnh (File)** → `09-co-nguoi-phu.png`. | "Nạp tám ảnh từ thư mục, thêm ảnh thứ chín." |
| 53 | **🖼️ Chọn ảnh thay thế** → **📤 Upload** → `co gai ao xanh.png` → **✅ Chọn**. | "Chọn ảnh mẫu cô gái áo xanh." |
| 54 | Sửa ô Bước 3: *Thay cô gái áo đỏ bằng cô gái trong ảnh mẫu, giữ nguyên tư thế* → **📋 Áp dụng prompt cho tất cả dòng** → Yes. Zoom cột Prompt đã đổi. | "Sửa câu yêu cầu, rồi bấm Áp dụng cho tất cả dòng. Nhìn cột Prompt cho chắc." |
| 55 | Dòng 9: bỏ tích **Dùng ảnh thay thế**, chuột phải → *✏️ Sửa prompt cho dòng đã chọn* → gõ *Xoá người đứng phía sau bên trái* → OK. | "Ảnh thứ chín mình muốn xoá người đứng phía sau. Bỏ tích Dùng ảnh thay thế và đặt prompt riêng cho dòng này." |
| 56 | Cài đặt: 16:9, Banana 2.1, 3 luồng, retry 30, Proxy tắt. Bấm **🚀 Bắt đầu thay thế** (tua nhanh khi dựng). | "Kiểm tra cài đặt rồi bấm Bắt đầu thay thế." |
| 57 | Hộp **✅ Hoàn thành**: *Thành công: 9, Lỗi: 0*, đường dẫn thư mục. Bấm OK. | "Xong, tool báo số ảnh thành công, số lỗi và nơi lưu ảnh." |
| 58 | **📁 Mở thư mục**, so `001_01_replaced.jpg` với `01.png`, và ảnh 9 đã mất người phía sau. | "Mở thư mục: nhân vật đã được thay, bối cảnh giữ nguyên. Ảnh thứ chín đã xoá người phía sau, nền được lấp liền." |
| 59 | (Nếu có dòng ❌) Bấm **🔄 Chạy lại 1 task lỗi** → Yes → **🚀 Bắt đầu thay thế**. Mở thư mục lùi lên `character_replacement`, thấy 2 thư mục session. | "Có dòng lỗi thì bấm Chạy lại task lỗi, rồi Bắt đầu. Lượt chạy lại là thư mục session mới, ảnh lượt trước vẫn ở thư mục cũ. Lúc đó nút Xem của dòng cũ có thể báo không tìm thấy ảnh, cứ mở thư mục cũ mà xem." |
| 60 | Tắt tool, mở lại, vào **🔄 Thay Thế**: bảng, ảnh mẫu, câu Bước 3 vẫn còn; ô Tỷ lệ, Model về mặc định. | "Tắt tool mở lại, tab vẫn nhớ danh sách ảnh, ảnh mẫu, câu yêu cầu, prompt riêng, số luồng và kết quả. Riêng tỷ lệ, model, số lần retry và proxy trở về mặc định, nhớ kiểm tra lại." |

#### Chương 12 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 61 | Hộp *Không có tác vụ nào đang chờ xử lý.* | "Báo không có tác vụ nào đang chờ: mọi dòng đã xong, lỗi hoặc hủy. Đặt lại trạng thái dòng cần chạy rồi bấm Bắt đầu." |
| 62 | Hộp *Có 3 task đang chạy. Vui lòng đợi hoàn thành!* | "Báo có task đang chạy: lượt trước chưa xong. Đợi, hoặc bấm Dừng tác vụ." |
| 63 | Dòng *❌ Không có ảnh thay thế* và *❌ Không có prompt*. | "Không có ảnh thay thế: dòng đang tích Dùng ảnh thay thế mà chưa chọn ảnh mẫu. Không có prompt: dòng chưa có câu yêu cầu. Sửa xong là dòng tự về Chờ." |
| 64 | Dòng *❌ Failed to generate replacement after 30 attempts*, cột Tiến độ số đỏ `429`. | "Báo thử ba mươi lần vẫn lỗi: thường do tài khoản hết lượt, hết phiên, hoặc prompt bị Google chặn. Số đỏ bốn hai chín là bị chặn tạm vì gửi quá nhanh, hãy giảm số luồng hoặc thêm tài khoản. Bốn lẻ một, bốn lẻ ba là phiên tài khoản có vấn đề, kiểm tra ở tab Tài Khoản." |
| 65 | Log *⚠️ Không còn tài khoản nào khác để đổi* (làm mờ email). | "Log báo không còn tài khoản nào khác để đổi: chỉ còn một tài khoản chạy được. Bật thêm tài khoản." |
| 66 | Dòng *❌ File không tồn tại: 03.png*. | "File không tồn tại: ảnh gốc đã bị xoá hoặc chuyển chỗ. Xoá dòng đó và nạp lại ảnh." |
| 67 | Màn kết, logo LVC. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V14 · `video-from-subtitle` · Làm video từ phụ đề, âm thanh hoặc link

- **Trang web**: Làm video → Phụ đề/âm thanh → Video
- **Độ dài**: khoảng 25–28 phút (chia 14 chương, khách tua theo mốc)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. Ít nhất **2 tài khoản Google demo** đã đăng nhập, có dấu ✓. CapCut đã cài.
  - Thư mục `D:\LVC_Demo\PhuDe\` có sẵn:
    - `truyen_mimi.srt`: phụ đề tiếng Việt khoảng 60–90 giây, kể chuyện chú mèo Mimi (15–20 câu). Dùng cho phần "Làm thật" để chạy nhanh.
    - `truyen_mimi.mp3`: bản đọc cùng nội dung, khoảng 1 phút (để quay tách sub).
    - `nhac_nen.mp3`: nhạc nền không lời 30 giây.
    - `anh_rieng\`: 5 ảnh `01.png` … `05.png` (để quay nhóm Ảnh tham chiếu và nút Dùng folder ảnh có sẵn).
    - Một link YouTube ngắn công khai (dưới 2 phút) dán sẵn trong Notepad, và một file `cookies.txt` demo (chỉ để chỉ nút, không mở nội dung).
    - `video_dai.mp4`: một video của LVC dài khoảng 10 phút (để quay hàng **✂️ Chỉ lấy một đoạn**).
  - Một dự án đã chạy xong sẵn (tên thư mục ngày giờ, khoảng 15 cảnh có ảnh, đã có video) để quay chương mở đầu, bảng cảnh, menu chuột phải và các nút Xuất/Nhập dự án.
  - Lưu sẵn một **Mẫu cài đặt** tên `Kênh Mimi` (phong cách 3D Pixar Animation, Mỗi cảnh 4 giây, Khung hình Dọc · TikTok 1080p).
  - Trước khi quay: cài đặt về mặc định (Mỗi cảnh 5 giây, Gemini 3.8 Flash, **Banana 2.1**, Ngang 16:9, **📐 Dọc/ngang tự theo video nguồn** bật, **Luồng / tài khoản 3**, Upscale Không, hai ô Giữ nhân vật / bối cảnh tắt, **🌐 Lấy proxy ngẫu nhiên từ kho** tắt, **✂️ Chỉ lấy một đoạn** tắt, Khung hình Ngang · YouTube 720p, 30 fps, Zoom 80% / trôi 85%, Xuất ra Video MP4, Gắn phụ đề tắt). Khung Log trống. Khối **📦 Đóng gói để đăng** ở màn hàng đợi **tắt** (có video riêng V25).
  - **Bảo mật**: làm mờ khi dựng mọi cảnh lộ **email tài khoản** (danh sách Tài khoản xoay, tooltip tài khoản, Log), **nội dung cookie** và đường dẫn có tên người dùng Windows (dòng *Lưu tại*, *Thư mục CapCut*, tooltip đường dẫn). Không mở tab Cài Đặt có license key hay API key OpenRouter; nếu lỡ lộ `LVC-XXXX-XXXX` hoặc khoá API thì làm mờ.
  - **Bảo mật thêm**: hộp **Kho proxy…** hiện địa chỉ, tài khoản, mật khẩu proxy → làm mờ hoặc mở khi kho trống.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:25 Bố cục trang · 01:30 Dải hàng đợi · 02:30 Nguồn đầu vào, tải link và cắt đoạn · 06:00 Mẫu cài đặt · 07:00 Cài đặt nhận dạng · 08:40 Phân cảnh · 11:30 Tạo ảnh · 15:20 Video và CapCut · 17:40 Chế độ chạy · 19:40 Nút dưới Bắt đầu · 21:00 Khung kết quả và bảng cảnh · 23:10 Làm thật từ đầu đến cuối · 25:40 Lỗi hay gặp · 27:30 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Phát 8 giây video thành phẩm của dự án mẫu: ảnh Mimi zoom chậm, có nhạc nền, giọng đọc. | "Video này làm từ đúng một file phụ đề. Tool tự chia cảnh, vẽ ảnh cho từng câu và ghép thành video có hiệu ứng zoom." |
| 2 | Cắt sang trang chi tiết, bảng cảnh đầy ảnh nhỏ, cột Trạng thái toàn chữ **Xong** xanh. | "Video này đi qua từng nút của trang Phụ đề, âm thanh ra Video, rồi làm thật một video từ đầu đến cuối." |

#### Chương 1 · Bố cục trang

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **🎞️ Phụ đề/âm thanh → Video**. Màn **Hàng đợi** hiện ra. | "Mở mục Phụ đề, âm thanh ra Video. Màn đầu tiên là hàng đợi, dùng khi làm nhiều video, có video hướng dẫn riêng." |
| 2 | Bấm **Mở dự án đang làm →**. Trang chi tiết hiện ra. | "Bấm Mở dự án đang làm để vào trang chi tiết của một video." |
| 3 | Khoanh cột trái (4 thẻ), rồi khoanh khung bên phải. | "Bên trái là bốn thẻ cài đặt theo bốn bước: nguồn, phân cảnh, tạo ảnh, video. Bên phải là kết quả: nhân vật, bảng cảnh và log." |
| 4 | Chỉ dải bước *1. Tách sub › 2. Phân cảnh › 3. Tạo ảnh › 4. Render video*. | "Mọi video đi qua bốn bước này. Dải bước sáng dần lên khi tool chạy tới đâu." |

#### Chương 2 · Dải hàng đợi trên cùng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ nút **← Hàng đợi**. | "Nút Hàng đợi đưa bạn ra màn danh sách. Nếu video này nằm trong hàng đợi, cài đặt vừa sửa được tự ghi vào dòng đó." |
| 2 | Chỉ dòng chữ *Dự án đang mở · …*. | "Dòng này cho biết bạn đang sửa dự án nào. Mở từ hàng đợi thì nó ghi Kịch bản mấy trên mấy." |
| 3 | Chỉ nút **＋ Đưa vào hàng đợi** (chưa bấm). | "Nút Đưa vào hàng đợi đẩy dự án đang mở vào hàng đợi, giữ nguyên cài đặt trên màn hình. Đã chia cảnh thì hàng đợi chạy tiếp từ chỗ dở." |
| 4 | Chỉ **‹ Trước** và **Sau ›** đang mờ. | "Hai nút Trước, Sau để nhảy giữa các kịch bản trong hàng đợi. Ở đây đang mờ vì dự án này chưa nằm trong hàng đợi." |

#### Chương 3 · Thẻ 1 · Nguồn đầu vào, tải link và cắt đoạn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Chọn file…**, chọn `truyen_mimi.mp3`. Dòng dưới nút đổi thành *Âm thanh: truyen_mimi.mp3 (… MB)*, log ghi thời lượng. | "Bấm Chọn file để chọn phụ đề, âm thanh hoặc video. Dòng bên dưới báo loại file và dung lượng." |
| 2 | Chỉ bảng bên phải đang trống, dòng trạng thái *Bấm "1. Tách sub" để nhận dạng thoại*. | "Với âm thanh hay video, tool cần nghe để viết phụ đề ở bước một." |
| 3 | Bấm **Chọn file…** lần nữa, chọn `truyen_mimi.srt`. Bảng hiện từng câu, cột Prompt ghi *(chưa phân cảnh)*, Trạng thái *Sub gốc*. | "Còn chọn file phụ đề thì tool đọc ngay, bỏ qua bước tách sub. Lưu ý: nguồn chỉ là phụ đề thì video ra sẽ không có tiếng." |
| 4 | Chỉ dòng ước lượng ở thẻ 2: *… câu thoại · …s → khoảng … cảnh / … ảnh*. | "Có phụ đề rồi, tool ước lượng luôn sẽ ra bao nhiêu cảnh, bao nhiêu ảnh." |
| 5 | Dán link YouTube vào ô *…hoặc dán link video vào đây*. | "Muốn lấy từ mạng thì dán link YouTube, TikTok hay Facebook vào ô này." |
| 6 | Bấm **Tải về**. Thanh tiến độ chạy, log *⬇️ Tải từ link…*; xong, dòng nguồn đổi thành *Video: ….* | "Bấm Tải về, hoặc nhấn Enter. Tải xong tool tự nhận file như khi chọn tay." |
| 7 | Chỉ nút **Cookie** và dòng *yt-dlp … · chưa nạp cookie*. Bấm Cookie, hộp chọn file mở ra (che tên file thật), bấm Hủy. | "Video cần đăng nhập, video riêng tư, hoặc trang hỏi không phải robot: bấm Cookie, chọn file cookies.txt. Với YouTube, tool còn tự lấy cookie từ chính tài khoản Google trong tool khi bị chặn, ô đó ở màn hàng đợi và đang bật sẵn. Cookie là thông tin đăng nhập, đừng chia sẻ cho ai." |
| 8 | Chú thích chữ trên màn hình: *Thiếu yt-dlp.exe → ô link bị khoá*. | "Nếu dòng này báo chưa có yt-dlp thì máy thiếu file yt-dlp.exe cạnh app, ô link sẽ bị khoá." |
| 9 | Chỉ dòng *Sẵn sàng* màu xanh ở cuối thẻ. | "Dòng cuối thẻ báo Sẵn sàng là đủ thư viện. Nếu ghi Còn thiếu, hãy sửa trước khi chạy." |
| 10 | Bấm **Chọn file…**, chọn `video_dai.mp4` (10 phút). Chỉ hàng **✂️ Chỉ lấy một đoạn  Từ [00:00:00] đến [00:00:00]**, hai ô giờ đang mờ. | "Video dài mà chỉ cần một đoạn thì dùng hàng Chỉ lấy một đoạn. Hàng này luôn hiện, không nằm trong khối thu gọn." |
| 11 | Tích **✂️ Chỉ lấy một đoạn**: hai ô sáng lên. Gõ **Từ** `00:01:00`, **đến** `00:03:00`. Rê chuột lên ô tích cho tooltip hiện. | "Tích ô, gõ mốc từ phút một tới phút ba. Tool cắt ngay lúc tách tiếng, nên phụ đề, cảnh, ảnh và video ra đều chỉ của đoạn đó, mốc thời gian tính lại từ không. Ô đến để không giờ là lấy tới hết." |
| 12 | Chọn lại `truyen_mimi.srt`. Đặt **Từ** `00:00:50`, **đến** `00:00:20`. Chế độ chạy *Chỉ tách sub*, bấm **Bắt đầu**. Hộp **Đoạn cắt sai**: *Đoạn cắt sai: mốc "đến" (00:00:20) phải sau mốc "từ" (00:00:50).* Bấm OK. | "Gõ mốc đến trước mốc từ thì tool báo Đoạn cắt sai ngay, khỏi đợi chạy." |
| 13 | Sửa **Từ** `00:00:20`, **đến** `00:00:50`, bấm **Bắt đầu** lại. Log *ℹ️ Nguồn đã là file sub — bỏ qua bước tách sub* rồi *✂️ Chỉ lấy đoạn từ 00:00:20 tới 00:00:50: …/… câu thoại*. Bảng chỉ còn các câu trong đoạn, mốc bắt đầu từ 00:00:00. | "Với file phụ đề, tool giữ các câu nằm trong đoạn và ghi một file phụ đề mới vào thư mục dự án. Lưu ý: đổi đoạn cắt sau khi đã tách sub thì phải chạy lại từ bước tách sub." |
| 14 | Bỏ tích **✂️ Chỉ lấy một đoạn**, chọn lại `truyen_mimi.srt` để dùng cho các chương sau. Chế độ chạy về *Từ phụ đề ra video · chạy cả 4 bước*. | "Mình bỏ cắt đoạn và chọn lại file phụ đề để làm tiếp. Ô này cũng được nhớ theo từng dòng hàng đợi và theo mẫu cài đặt." |

#### Chương 4 · Mẫu cài đặt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm ô **Mẫu cài đặt**, danh sách có *— Không dùng mẫu —*, *Kênh Mimi*, *⚙ Tùy chỉnh…*. Chọn **Kênh Mimi**. Thẻ 2 đổi Mỗi cảnh thành 4 giây, phong cách 3D Pixar, khung hình Dọc · TikTok 1080p. Log *🎛️ Đã áp mẫu cài đặt "Kênh Mimi"*. | "Mẫu cài đặt gói cả bộ cài đặt của một kênh. Chọn mẫu là mọi ô đổi theo. Mẫu không giữ file nguồn hay link, nên đổi mẫu giữa chừng không mất video." |
| 2 | Bấm link **Quản lý**, menu hiện *Thêm mẫu từ cài đặt đang đặt*, *Sửa mẫu đang chọn*, *Xoá mẫu đang chọn*. | "Link Quản lý có ba việc: thêm mẫu từ cài đặt đang đặt, sửa mẫu đang chọn, và xoá mẫu." |
| 3 | Rê chuột lên *Sửa mẫu đang chọn* (không bấm). | "Lưu ý: Sửa là ghi đè mẫu bằng cài đặt đang hiện trên màn hình, không phải mở mẫu ra xem." |
| 4 | Chọn lại **— Không dùng mẫu —**. Các ô giữ nguyên. | "Chọn Không dùng mẫu thì các ô giữ nguyên như đang đặt." |

#### Chương 5 · Cài đặt nhận dạng chi tiết

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ dòng tóm tắt dưới **Cài đặt nhận dạng chi tiết ▾** (ví dụ *480p*). Chọn file `truyen_mimi.mp3` để tóm tắt hiện thêm *small · Tự động nhận diện · GPU*. | "Khối này đóng sẵn, nhưng dòng tóm tắt vẫn cho biết đang dùng gì." |
| 2 | Bấm **Cài đặt nhận dạng chi tiết ▾**, khối mở ra. | "Bấm để mở ra chỉnh tay." |
| 3 | Mở ô **Tải về**: *Chỉ tiếng · nhẹ nhất*, *480p · nhẹ*, *720p*, *1080p · nặng nhất*. | "Tải về là chất lượng khi tải từ link. Tool chỉ dùng phần tiếng, hình do AI vẽ lại, nên 480p hoặc Chỉ tiếng là đủ." |
| 4 | Chỉ ô **Tải xong thì phân tích phong cách video**. | "Tích ô này thì sau khi tải video từ link, AI xem vài khung hình rồi đề xuất phong cách ảnh giống video gốc. Tool hỏi bạn có dùng không. Tốn thêm một lượt Gemini, và không chạy khi chọn Chỉ tiếng." |
| 5 | Mở ô **Nhận dạng**: tiny … large-v3, kèm dung lượng. | "Nhận dạng là bộ nghe chữ. Bộ lớn nghe đúng hơn nhưng chậm hơn. Mặc định small là cân bằng. Lần đầu dùng bộ nào tool tự tải bộ đó." |
| 6 | Mở ô **Ngôn ngữ**, chọn *Tiếng Việt*. | "Chọn đúng ngôn ngữ lời thoại thì nhận dạng chính xác hơn để tự dò." |
| 7 | Chỉ ô **Chỉ dùng CPU (bật nếu GPU lỗi)** và dòng trạng thái GPU. | "Máy có card NVIDIA thì dòng này báo GPU sẵn sàng, tách sub nhanh hơn nhiều. Chỉ bật Chỉ dùng CPU khi tách sub bằng card bị lỗi." |
| 8 | Chú thích: link **Cài thư viện GPU** chỉ hiện khi có card NVIDIA mà thiếu thư viện. | "Nếu thấy link Cài thư viện GPU, bấm để tool tải khoảng hai gigabyte thư viện cho card đồ hoạ." |
| 9 | Bấm lại để đóng khối. Chọn lại `truyen_mimi.srt`. | "Đóng khối lại, mình quay về file phụ đề." |

#### Chương 6 · Thẻ 2 · Phân cảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tăng **Mỗi cảnh** từ 5 lên 8 giây, dòng ước lượng giảm số cảnh; đưa về 5. | "Mỗi cảnh là một ảnh dài bao nhiêu giây, từ hai tới ba mươi. Số nhỏ thì nhiều ảnh, chuyển cảnh dày, tốn nhiều lượt vẽ hơn. Thấy chưa, dòng ước lượng đổi theo." |
| 2 | Mở ô model kịch bản cạnh Mỗi cảnh: các dòng Gemini, ChatGPT, OpenRouter. | "Ô bên cạnh là AI chia cảnh và viết prompt. Gemini dùng tài khoản Google, ChatGPT dùng tài khoản ChatGPT ở tab Tài Khoản, OpenRouter dùng API key ở tab Cài Đặt." |
| 3 | Rê chuột lên *Gemini 3.1 Pro (chậm hơn, ít hỏng hơn)*. | "Video dài nên chọn Gemini 3.1 Pro hoặc ChatGPT, ít hỏng hơn bản Flash. Gemini 4 Argon cần tài khoản Pro hoặc Ultra." |
| 4 | Ảnh chụp log một lượt phân cảnh nhiều tài khoản: *🔀 Phần 3/8 hỏng trên … — chuyển sang tài khoản khác (1 tài khoản chưa thử phần này)* và *↩️ Tài khoản không nhận model đã chọn — gửi lại bằng model mặc định của tài khoản* (email làm mờ). | "Với Gemini, lời thoại được chia thành nhiều phần cho các tài khoản đang tích. Phần nào hỏng trên tài khoản này thì tự chuyển sang tài khoản khác. Tài khoản gói thường không có model đã chọn thì tool tự dùng model mặc định của tài khoản. Vì vậy tích nhiều tài khoản giúp cả bước phân cảnh." |
| 5 | Mở ô **Phong cách**, rê chuột lên *Studio Ghibli* để hiện mô tả. Cuộn tới *Người que - Explainer nền màu* và *Hoạt hình đầu tròn - Truyện tranh lịch sử*, rê chuột lên từng dòng. Chọn *3D Pixar Animation*. | "Phong cách là kiểu ảnh. Rê chuột lên từng mục để đọc mô tả. Bản mới có thêm hai phong cách: người que trên nền tô màu cho kênh giải thích, và hoạt hình đầu tròn kiểu truyện tranh lịch sử. Cập nhật xong là có trong kho, không phải bấm gì." |
| 6 | Bấm link **Quản lý** cạnh Phong cách. Hộp **Kho phong cách** mở: danh sách trái, form phải. | "Link Quản lý mở kho phong cách." |
| 7 | Chỉ lần lượt **Thêm mới**, **Xóa**, **Khôi phục mục mặc định**, **Trích xuất từ ảnh / video**, ô **Tên phong cách**, **Mô tả chi tiết**, **Lưu mục này**, **Xong**. | "Thêm mới để tạo phong cách riêng. Phần mô tả được ghép thẳng vào prompt ảnh nên viết tiếng Anh. Trích xuất từ ảnh hay video thì Gemini tự đọc phong cách của ảnh mẫu và điền giúp. Khôi phục mục mặc định đưa lại các mục gốc đã xoá. Xong thì bấm Xong." |
| 8 | Bấm **Xong**. Mở ô Phong cách, chỉ dòng cuối *⚙ Tùy chỉnh…*. | "Dòng Tùy chỉnh cuối danh sách cũng mở kho, nhưng mở sẵn form trống để thêm phong cách mới." |
| 9 | Mở ô **Prompt**: *Mặc định hệ thống*, *Kể chuyện cổ tích cho trẻ em*, *Video kiến thức / giảng bài*. | "Prompt là phần dặn thêm cho AI khi chia cảnh. Mặc định hệ thống là không thêm gì. Có sẵn mẫu cho truyện cổ tích và video kiến thức; Quản lý để viết mẫu riêng." |
| 10 | Chỉ ô **Ngôn ngữ prompt** đang là English. | "Ngôn ngữ prompt nên để English, model vẽ ảnh hiểu tiếng Anh tốt nhất." |
| 11 | Gõ vào ô **Bối cảnh**: *ngôi làng ven biển, mùa hè*. | "Bối cảnh để trống thì AI tự quyết. Ghi vào khi muốn mọi cảnh ở một nơi, một thời kỳ." |
| 12 | Gõ vào ô **Ghi chú cho AI**: *màu sắc tươi sáng, không cảnh đáng sợ*. | "Ghi chú cho AI là dặn thêm điều bạn muốn. Không bắt buộc." |

#### Chương 7 · Thẻ 3 · Tạo ảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Model ảnh**: Banana 2.1, BananaPro, BananaLite, ImageGen4, 🎭 Muse AI, 💬 GPT Image (ChatGPT). Giữ Banana 2.1. | "Model ảnh là thứ vẽ ra ảnh. Banana 2.1 là tên mới của Banana2, cùng một model. Muse AI và GPT Image dùng tài khoản riêng ở tab Tài Khoản." |
| 2 | Mở ô **Tỉ lệ ảnh**, chọn *Dọc 9:16 · TikTok*. Cuộn xuống thẻ 4: **Khung hình** đã tự sang *Dọc · TikTok 720p*. Đổi lại *Ngang 16:9 · YouTube*. | "Tỉ lệ ảnh và khung hình video giờ luôn đi cùng hướng: đổi ô này sang dọc thì khung video tự sang dọc, cùng độ nét. Không còn cảnh ảnh dọc nằm giữa video ngang." |
| 3 | Chỉ ô **📐 Dọc/ngang tự theo video nguồn (Shorts → dọc, video thường → ngang)** đang tích, rê chuột cho tooltip hiện. | "Ô này bật sẵn. Ngay trước khi vẽ ảnh, tool đo video nguồn: Shorts hay video đứng thì ra ảnh chín mười sáu và video dọc, video nằm thì ra ngang. Nguồn là phụ đề hay âm thanh thì dùng tỉ lệ bạn chọn. Dự án đã có ảnh thì không đổi nữa. Tắt khi muốn cố ý đổi hướng, ví dụ làm TikTok dọc từ video YouTube ngang." |
| 4 | Chỉ ô **Luồng / tài khoản** = 3, rê chuột cho tooltip hiện. Chữ chú thích *2 luồng × 3 tài khoản = 6 ảnh cùng lúc*. | "Luồng trên tài khoản là số ảnh chạy cùng lúc trên mỗi tài khoản. Tổng ảnh cùng lúc bằng số này nhân số tài khoản đang tích: hai luồng, ba tài khoản là sáu ảnh. Muốn nhanh hơn thì thêm tài khoản an toàn hơn là tăng số này." |
| 5 | Chọn **Upscale** = 2K. Dòng gợi ý *Ảnh sẽ được nâng lên 2K…* hiện ra. Đổi Model ảnh sang ImageGen4: dòng đổi thành cảnh báo *không hỗ trợ upscale*. Đổi lại Banana 2.1, Upscale về Không. | "Upscale phóng ảnh lên 2K hay 4K. Chỉ ba model Banana làm được, model khác tool báo và bỏ qua. Mỗi ảnh tốn thêm một lượt nên chậm hơn." |
| 6 | Tích **🧍 Giữ nhân vật cố định (bộ 9 góc)**. Dòng gợi ý hiện *Trước khi vẽ cảnh, tool vẽ thêm ảnh tham chiếu…*. | "Tích ô này, trước khi vẽ cảnh tool vẽ cho mỗi nhân vật một ảnh lưới chín góc, rồi đính vào mọi cảnh có nhân vật đó. Mặt và trang phục không đổi giữa các cảnh. Mỗi nhân vật tốn thêm một lượt." |
| 7 | Tích **🏞️ Giữ bối cảnh cố định (ảnh địa điểm)**. Ô **Số địa điểm** hiện ra, đang *Tự động*. | "Ô này vẽ mỗi địa điểm một ảnh nền rồi dùng lại cho mọi cảnh ở đó. Số địa điểm để Tự động thì tối đa tám nơi; đặt thấp nếu chỉ cần vài nơi chính." |
| 8 | Đổi Model ảnh sang ImageGen4: hai ô bị bỏ tích và khoá, dòng cảnh báo *Model "ImageGen4" không nhận ảnh tham chiếu…*. Đổi lại Banana 2.1, tích lại ô nhân vật. | "ImageGen4 không nhận ảnh tham chiếu nên hai ô này bị khoá. Banana, Muse và GPT Image thì dùng được." |
| 9 | Chỉ nút **🎭 Nhân vật & bối cảnh…  (chưa khai — tool tự lo)**. Bấm: khung phải chuyển sang trang **1. Nhân vật/cảnh**. Bấm **2. Phân cảnh & ảnh** để quay lại. | "Nút Nhân vật và bối cảnh mở trang một bên phải, nơi bạn khai nhân vật và gắn ảnh của riêng mình. Có video riêng về trang này." |
| 10 | Chỉ ô **Gỡ logo Gemini ở góc ảnh**, rê chuột cho tooltip hiện (*Tool kiểm TỪNG ảnh: ảnh có ngôi sao thì gỡ, kể cả khi chỉ tạo lại 1-2 ảnh…*). | "Gỡ logo Gemini xoá ngôi sao ở góc phải dưới sau khi vẽ. Bản mới kiểm từng ảnh: ảnh có ngôi sao thì gỡ, kể cả khi chỉ vẽ lại một, hai ảnh; ảnh không có logo thì giữ nguyên. Tool nhớ lựa chọn này cho lần sau." |
| 11 | Chỉ hàng **🌐 Lấy proxy ngẫu nhiên từ kho  (kho trống)** và nút **Kho proxy…**. Bấm **Kho proxy…**, hộp mở (kho trống hoặc làm mờ), đóng lại. | "Ô Lấy proxy từ kho: bật thì tài khoản chưa có proxy riêng được bốc ngẫu nhiên một IP trong kho, IP bị Google báo bất thường thì tự đổi. Ô này cũng có ở màn hàng đợi, bật một chỗ là chỗ kia bật theo. Kho proxy có video riêng." |
| 12 | Chỉ danh sách **Tài khoản xoay** (email đã làm mờ), một dòng ✓ và một dòng ✗ chữ đỏ. | "Tài khoản xoay là các tài khoản Google dùng để vẽ. Dấu tích là sẵn sàng, dấu chéo đỏ là chưa đăng nhập. Lựa chọn này dùng chung cho mọi kịch bản." |
| 13 | Bấm **Bỏ hết**: dòng tóm tắt chuyển sang cảnh báo. Bấm **Chọn hết**: dòng đổi xanh *N/M tài khoản sẵn sàng đang được xoay.* | "Chọn hết, Bỏ hết để tích nhanh. Dòng dưới cùng báo đang có mấy tài khoản sẵn sàng." |
| 14 | Bấm **Làm mới**. | "Vừa đăng nhập thêm tài khoản ở tab Tài Khoản thì bấm Làm mới để nạp lại." |
| 15 | Ảnh chụp log *🧩 Cảnh 7: ảnh bị vẽ thành nhiều ô truyện tranh xếp chồng — vẽ lại (1/2)* và *😴 …: "bất thường" … — CẢ tài khoản nghỉ 2 phút…* (email làm mờ). | "Hai việc tool tự lo: ảnh bị vẽ thành nhiều ô truyện tranh chồng nhau thì tự xoá và vẽ lại. Tài khoản bị Google báo bất thường thì cả tài khoản nghỉ hai phút, rồi năm, rồi mười phút, gửi thử một ảnh rồi mới chạy lại đủ luồng. Bạn không phải làm gì." |

#### Chương 8 · Thẻ 4 · Video và CapCut

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Khung hình**: Ngang · YouTube 720p/1080p/2K/4K, Dọc · TikTok 720p/1080p/2K. Chọn *Dọc · TikTok 1080p*: cuộn lên thẻ 3, **Tỉ lệ ảnh** đã tự sang Dọc. Đổi lại Ngang 720p. Chỉ ô fps. | "Khung hình là hướng và độ nét của video. 720p xuất nhanh nhất. Đổi hướng ở đây thì tỉ lệ ảnh ở thẻ ba tự đổi theo. Ô bên cạnh là số khung hình mỗi giây, mặc định 30." |
| 2 | Chỉ **Zoom mở cảnh** 80% và ô **trôi** 85%. Chèn 3 giây video mẫu: ảnh zoom và lia ngang mượt. | "Zoom mở cảnh: mỗi cảnh mở ra ở mức này rồi phóng dần lên một trăm phần trăm. Trôi là độ lia sang trái hoặc sang phải. Bản mới chỉ lia ngang và đã làm mượt, hết giật, hết rung. Để không là chỉ zoom." |
| 3 | Bấm **Chọn nhạc…**, chọn `nhac_nen.mp3`. Nút đổi thành tên file, link **Bỏ** hiện ra, ô âm lượng 25% sáng lên. | "Chọn nhạc nền. Nhạc tự lặp cho đủ dài và nhỏ dần ở cuối. Ô bên cạnh là âm lượng so với tiếng gốc, 25 phần trăm là vừa. Bấm Bỏ để gỡ nhạc." |
| 4 | Mở ô **Xuất ra**: *Video MP4*, *Bản nháp CapCut*, *Cả hai*. | "Xuất ra video MP4, bản nháp CapCut để sửa tiếp, hoặc cả hai." |
| 5 | Chỉ ô **Hoà tan (CapCut)** = 0. | "Hoà tan chỉ dùng cho bản nháp CapCut. Nên để không, vì CapCut có thể tự xếp lại cảnh làm lệch thời gian. Muốn hoà tan thì thêm trong CapCut." |
| 6 | Chỉ ô **Thư mục CapCut** (đường dẫn làm mờ), nút **Chọn…** và **Tự dò** (đang mờ). | "Thư mục CapCut tool tự dò. Cài CapCut ở chỗ khác thì bấm Chọn để chỉ đường; bấm Tự dò để quay lại tự dò." |
| 7 | Tích **Gắn phụ đề vào video**, ô cỡ chữ 24 px sáng lên. Bỏ tích. | "Gắn phụ đề thì chữ vẽ thẳng vào hình, chỉnh cỡ chữ bên cạnh. Đăng YouTube nên tắt, dùng file srt riêng." |
| 8 | Chỉ dòng **Lưu tại: …** (làm mờ) và link **Đổi**. | "Lưu tại là thư mục chứa mọi dự án. Bấm Đổi để chọn chỗ khác. Dự án đang mở vẫn ở chỗ cũ, chỉ lượt chạy mới vào chỗ mới." |

#### Chương 9 · Chế độ chạy và nút Bắt đầu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Chế độ chạy**, danh sách chia ba nhóm *── Chạy tới hết ──*, *── Chỉ một bước ──*, *── Ảnh tham chiếu ──*. | "Chế độ chạy quyết định chạy những bước nào. Nhớ một câu: có chữ ra hoặc tới là chạy tới hết; mở đầu bằng chữ Chỉ là làm đúng một bước rồi dừng." |
| 2 | Lướt nhóm *Chạy tới hết*, dừng ở từng dòng. | "Từ phụ đề ra video chạy cả bốn bước và tạo dự án mới. Từ phụ đề ra bản nháp CapCut thì luôn ra bản nháp. Tạo lại phân cảnh ra video là chia cảnh lại. Tạo lại từ ảnh tới video là vẽ lại toàn bộ ảnh. Tạo lại ảnh còn thiếu ra video chỉ vẽ cảnh chưa có ảnh." |
| 3 | Lướt nhóm *Chỉ một bước*. | "Nhóm Chỉ một bước: tách sub, tạo prompt phân cảnh, tạo lại ảnh, tạo lại ảnh còn thiếu, xuất video, hoặc bản nháp CapCut, rồi dừng. Chỉ tạo prompt phân cảnh rất có ích để đọc soát prompt trước khi tốn lượt vẽ." |
| 4 | Lướt nhóm *Ảnh tham chiếu*. | "Nhóm Ảnh tham chiếu dùng khi bạn có sẵn ảnh và không muốn AI vẽ. Nhóm này phải chọn ảnh bằng tay nên không chạy trong hàng đợi." |
| 5 | Chọn *Từ phụ đề ra video · chạy cả 4 bước*, rê chuột lên **Bắt đầu**: tooltip *Chạy liền mạch cả 4 bước…*. | "Rê chuột lên nút Bắt đầu để đọc nó sẽ làm gì với chế độ đang chọn." |
| 6 | Chỉ nút **Dừng** đang mờ. | "Nút Dừng sáng lên khi đang chạy. Bấm là dừng ngay, ảnh đã vẽ vẫn giữ lại. Lưu ý: nếu hàng đợi đang chạy, nút này dừng cả hàng đợi." |
| 7 | (Mở **bản sao** của dự án mẫu, không dùng dự án gốc) Chọn *Gắn ảnh tham chiếu vào prompt*, bấm **Bắt đầu**. Hộp **Lấy ảnh từ đâu?** hiện *📁 Cả folder*, *🖼️ Từng file*, *Hủy*. Bấm **🖼️ Từng file**, chọn 5 ảnh trong `anh_rieng\`. Hộp *Đã gán ảnh* báo *Đã gán 5/15 cảnh… Còn 10 cảnh chưa có ảnh*; 10 dòng cuối ghi *Thiếu ảnh*. | "Ví dụ chế độ Gắn ảnh tham chiếu vào prompt: tool hỏi lấy ảnh từ đâu. Ảnh chia theo thứ tự tên file, ảnh một cho cảnh một. Thiếu ảnh thì cảnh cuối để trống, chuột phải để gán tay, rồi chọn Chỉ xuất video." |
| 8 | Bấm OK. Chỉ nhanh: chọn **📁 Cả folder** thì không có hộp báo, log ghi *📁 Đã gán 5 ảnh từ folder* và *⚠️ Folder chỉ có 5 ảnh cho 15 cảnh*. Mở lại dự án mẫu gốc cho các chương sau. | "Chọn cả folder thì tool gán luôn và ghi kết quả vào log. Xong mình quay về dự án mẫu." |

#### Chương 10 · Hàng nút dưới Bắt đầu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | (Trên bản sao dự án mẫu) Bấm **Dùng folder ảnh có sẵn**, chọn chính thư mục dự án. Log *📁 Thư mục ngoài không có ảnh — dùng images/*. | "Dùng folder ảnh có sẵn gán ảnh trong một thư mục cho các cảnh theo thứ tự tên. Chọn đúng thư mục dự án thì tool tự lấy ảnh trong thư mục images. Dùng khi bạn đã tự sửa ảnh và chỉ muốn xuất lại video." |
| 2 | Bấm **Trích xuất nội dung**. Hộp *Đã xuất xong* nêu 2 file `… - loi thoai.txt` và `… - loi thoai kem thoi gian.txt`. Bấm Yes, thư mục mở ra. | "Trích xuất nội dung ghi lời thoại ra hai file chữ: một bản thuần chữ để dịch hay viết lại, một bản kèm mốc thời gian." |
| 3 | Chỉ **▶ Xem video**, bấm: video mở trong trình phát. | "Xem video chỉ hiện khi video đã có thật. Nếu vừa dựng bản nháp CapCut thì nút đổi thành Mở CapCut." |
| 4 | Bấm **Mở dự án**, thư mục dự án mở: `images`, `scenes.json`, `.srt`, video. | "Mở dự án mở thư mục chứa ảnh, phụ đề, file phân cảnh và video." |
| 5 | Chỉ **Xóa dự án** (không bấm thật). | "Xóa dự án xoá hẳn thư mục dự án sau khi hỏi lại. Không lấy lại được, nên cẩn thận." |
| 6 | Bấm **Xuất dự án**, hộp lưu file gợi ý tên `.lvcproj`, bấm Lưu. Hộp *Đã xuất* báo số tệp và dung lượng. | "Xuất dự án đóng gói cả dự án thành một file để mang sang máy khác." |
| 7 | Chỉ **Nhập dự án** (bấm, đọc hộp hỏi, bấm No). | "Nhập dự án nạp file đó ở máy kia, tool tự sửa đường dẫn. Việc đang mở trên màn hình sẽ bị thay, nên tool hỏi trước." |
| 8 | Bấm **Lưu mẫu cài đặt**, gõ tên `Kênh Mimi`. Hộp *Trùng tên mẫu* hiện, bấm Cancel. | "Lưu mẫu cài đặt lưu cả bộ cài đặt đang đặt thành mẫu. Trùng tên thì tool hỏi ghi đè hay đặt tên khác." |

#### Chương 11 · Khung kết quả và bảng cảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ hai nút trang **1. Nhân vật/cảnh** và **2. Phân cảnh & ảnh**, nhấn Ctrl+1 rồi Ctrl+2. | "Khung kết quả chia hai trang theo bước: trang một là nhân vật và bối cảnh, trang hai là bảng cảnh. Phím tắt Ctrl một, Ctrl hai." |
| 2 | Chỉ **📂 Mở dự án** và **▶ Xem video** ở hàng trên cùng. | "Hai nút này giống hai link bên trái, đặt ở đây cho nhanh tay." |
| 3 | Rê chuột lên chữ *3. Tạo ảnh* trên dải bước, tooltip *Bấm để chạy lẻ bước "Tạo ảnh" — chỉ bước này…* hiện ra (không bấm). | "Dải bước bấm được: bấm một bước là chạy riêng bước đó, không chạy tiếp bước sau. Cẩn thận, bấm Tạo ảnh là vẽ lại mọi cảnh, tốn lượt." |
| 4 | Lướt các cột: **#**, **Thời gian**, **Thoại**, **Prompt tạo ảnh**, **Ảnh**, **Trạng thái**, 🔍. Rê chuột lên một ô Trạng thái đỏ (nếu có). | "Bảng cảnh có thời gian, thoại, prompt, ảnh nhỏ và trạng thái. Cảnh lỗi ghi chữ đỏ, rê chuột để đọc lý do đầy đủ." |
| 5 | Nhấp đúp một dòng. Hộp **Cảnh N** mở: ảnh lớn, **Mở file ảnh**, **Mở thư mục**, **THOẠI**, **PROMPT TẠO ẢNH (sửa được)**, **Copy prompt**, **Lưu prompt**, **Đóng**. | "Nhấp đúp một cảnh để xem ảnh lớn và sửa prompt. Sửa xong bấm Lưu prompt." |
| 6 | Sửa vài chữ trong prompt, bấm **Lưu prompt**. Log *Đã sửa prompt cảnh N — chạy lại bước Tạo ảnh để áp dụng*. | "Sửa prompt chưa làm ảnh đổi. Muốn vẽ lại phải đặt lại trạng thái cảnh đó." |
| 7 | Chọn một dòng, nhấn **F2**, ô prompt mở sửa tại chỗ; nhấn Esc. | "Phím F2 sửa nhanh prompt ngay trong bảng." |
| 8 | Chuột phải một dòng: menu *Xem chi tiết cảnh N*, *Sửa prompt tại chỗ*, *🖼️ Chọn ảnh cho cảnh này…*, *Đặt lại trạng thái (1 cảnh)*, *Đặt lại trạng thái TẤT CẢ cảnh*. | "Chuột phải có các việc: xem chi tiết, sửa prompt, chọn ảnh của bạn cho cảnh, và đặt lại trạng thái." |
| 9 | Bấm *Đặt lại trạng thái (1 cảnh)*. Ô ảnh trống, Trạng thái *Chờ tạo ảnh*, ô Chế độ chạy tự nhảy sang *Tạo lại ảnh còn thiếu*. | "Đặt lại trạng thái tháo ảnh khỏi cảnh, file ảnh cũ không bị xoá. Tool tự chọn chế độ Tạo lại ảnh còn thiếu cho bạn." |
| 10 | Giữ Ctrl chọn 3 dòng, chuột phải: mục đổi thành *🖼️ Chọn ảnh cho 3 cảnh đang chọn…*. Bấm Esc. | "Chọn nhiều dòng thì gán được nhiều ảnh một lượt, theo thứ tự." |
| 11 | Chỉ khung **Log** và link **Xóa**. | "Khung Log ghi mọi việc tool làm. Log này cũng hiện ở màn hàng đợi." |

#### Chương 12 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Chọn file…**, chọn `truyen_mimi.srt`. | "Giờ làm thật một video. Chọn file phụ đề." |
| 2 | Chọn **Mẫu cài đặt** = *Kênh Mimi*. | "Chọn mẫu của kênh, mọi ô tự điền." |
| 3 | Thẻ 3: Model ảnh Banana 2.1, **Luồng / tài khoản** 3, tích **🧍 Giữ nhân vật cố định**, kiểm tra hai tài khoản ✓ đã tích. | "Kiểm tra model ảnh, tài khoản, và bật giữ nhân vật cố định. Hai tài khoản, mỗi tài khoản ba luồng là sáu ảnh cùng lúc." |
| 4 | Thẻ 4: **Chọn nhạc…** `nhac_nen.mp3`, Xuất ra *Video MP4*. | "Thêm nhạc nền, xuất video MP4." |
| 5 | Chế độ chạy *Từ phụ đề ra video · chạy cả 4 bước*, bấm **Bắt đầu**. Log *Bắt đầu — chế độ: …*, *📁 Dự án mới: …*. | "Chọn chạy cả bốn bước, bấm Bắt đầu. Tool tạo một thư mục dự án mới, không ghi đè lần trước." |
| 6 | Tua nhanh: dải bước sáng *2. Phân cảnh*, bảng đổ cảnh dần theo lô; dòng trạng thái *Phân cảnh …/… — đã có … cảnh*. | "Bước phân cảnh: các cảnh đổ vào bảng dần dần." |
| 7 | Tua nhanh: log *🖼️ Vẽ ảnh tham chiếu…*, trang 1 có ảnh nhân vật; rồi bảng cảnh hiện ảnh nhỏ từng dòng, Trạng thái **Xong**. | "Tool vẽ ảnh nhân vật trước, rồi vẽ từng cảnh. Ảnh hiện lên bảng ngay khi xong." |
| 8 | Tua nhanh: *4. Render video*, thanh tiến độ chạy. Hộp **Xong** *Đã xuất video.* | "Cuối cùng là ghép video." |
| 9 | Bấm **▶ Xem video** trong hộp, phát 5 giây video dọc có nhạc, ảnh lia ngang mượt. | "Xong. Bấm Xem video để xem thành phẩm." |
| 10 | Chuột phải một cảnh chưa ưng → *Đặt lại trạng thái*, đổi chế độ sang *Tạo lại ảnh còn thiếu ra video*, bấm **Bắt đầu** (tua nhanh). | "Không ưng một cảnh: đặt lại trạng thái, chọn Tạo lại ảnh còn thiếu ra video. Tool chỉ vẽ lại cảnh đó rồi xuất lại video." |
| 11 | Bấm **← Hàng đợi**, khoanh khối **📦 Đóng gói để đăng**. | "Muốn mỗi video ra sẵn một thư mục có thumbnail, tiêu đề, mô tả để đăng, bật khối Đóng gói để đăng ở màn hàng đợi. Có video riêng hướng dẫn." |

#### Chương 13 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bỏ tích hết tài khoản, chọn *Tạo lại ảnh còn thiếu*, bấm Bắt đầu. Hộp **Chưa có tài khoản dùng được**: *Không có tài khoản nào vừa được tích chọn vừa đăng nhập.* Tích lại. (Nếu máy quay còn token cũ trong Cài Đặt, hộp có thể không hiện: dùng ảnh chụp sẵn.) | "Lỗi hay gặp nhất: chưa có tài khoản dùng được. Tích tài khoản ở thẻ ba; tài khoản dấu chéo thì đăng nhập lại ở tab Tài Khoản rồi bấm Làm mới." |
| 2 | Chọn *Tạo lại ảnh còn thiếu* khi mọi cảnh đã có ảnh, bấm Bắt đầu. Hộp **Không có cảnh nào thiếu ảnh**. | "Báo không có cảnh nào thiếu ảnh nghĩa là mọi cảnh đã có ảnh. Muốn vẽ lại cảnh nào thì đặt lại trạng thái cảnh đó." |
| 3 | Dán chữ `abc` vào ô link, bấm Tải về. Hộp **Link không hợp lệ**: *Dán một link đầy đủ bắt đầu bằng http:// hoặc https://*. | "Link không hợp lệ: dán link đầy đủ, bắt đầu bằng http hoặc https." |
| 4 | Ảnh chụp hộp **Đoạn cắt sai** (chương 3). | "Đoạn cắt sai: mốc đến phải sau mốc từ, hoặc để không giờ là tới hết; mốc từ phải nằm trong độ dài nguồn." |
| 5 | Ảnh chụp sẵn hộp **Phân cảnh chưa đủ** với hai nút *Dừng lại để sửa*, *Vẫn tạo ảnh*. | "Phân cảnh chưa đủ là AI bỏ sót một đoạn. Bấm Dừng lại để sửa, thêm tài khoản Google hoặc đợi mười lăm tới ba mươi phút, rồi chạy lại Chỉ tạo prompt phân cảnh." |
| 6 | Ảnh chụp log *Không đọc được cảnh nào hợp lệ từ Gemini (đã thử 2/2 tài khoản: …). Xem các dòng ❌ phía trên để biết lý do…* (email làm mờ). | "Không đọc được cảnh nào từ Gemini: câu báo ghi rõ đã thử những tài khoản nào. Đọc các dòng dấu chéo phía trên, thường là tài khoản chưa đăng nhập Gemini. Mở tài khoản đó ở tab Tài Khoản, vào gemini kiểm tra rồi chạy lại." |
| 7 | Ảnh chụp sẵn hộp **Thiếu ffmpeg** và dòng *⚠️ Chưa có yt-dlp…*. | "Thiếu ffmpeg hay yt-dlp: đặt file đó cạnh LVC Image Gen chấm exe. Gói cài đầy đủ đã có sẵn." |
| 8 | Bảng cảnh có ô Trạng thái đỏ *Nội dung vi phạm chính sách — sửa lời tả* và *Bắn quá nhiều cùng lúc — giảm Luồng, chờ 5 phút*. | "Cột trạng thái báo lỗi ngắn gọn kèm cách sửa: vi phạm chính sách thì sửa prompt nhẹ nhàng hơn; bắn quá nhiều cùng lúc thì giảm Luồng trên tài khoản, chờ vài phút rồi chạy Tạo lại ảnh còn thiếu, hoặc bật Kho proxy." |
| 9 | Màn kết: logo LVC Media, địa chỉ imagedocs.lvcmedia.vn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V15 · `video-queue` · Hàng đợi: làm nhiều video qua đêm

- **Trang web**: Làm video → Hàng đợi kịch bản
- **Độ dài**: khoảng 18–20 phút (chia 12 chương)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. Ít nhất **2 tài khoản Google demo** đã đăng nhập, có dấu ✓ và được tích ở thẻ *3 · Tạo ảnh*.
  - Thư mục `D:\LVC_Demo\HangDoi\` có 3 file phụ đề ngắn (`tap01.srt`, `tap02.srt`, `tap03.srt`, mỗi file 30–45 giây) để chạy nhanh, và 1 file `tap04.mp3` ngắn. Một thư mục con `cu\` có 1 file `bo_qua.srt` (để thấy tool không vào thư mục con).
  - Một file video mẫu ngắn `mau_phong_cach.mp4` trong `D:\LVC_Demo\HangDoi\` (để quay nút **🎨 Trích từ video**), và một ảnh mẫu khác `D:\LVC_Demo\mau_phong_cach_2.jpg` (nằm ngoài thư mục HangDoi, để quay nút này ở hộp Cài đặt cho kịch bản đã chọn mà không trùng phong cách vừa lưu).
  - 2 link YouTube ngắn công khai dán sẵn trong Notepad, kèm một dòng chữ rác `abc` (để quay việc tool bỏ dòng không phải link).
  - Notepad có thêm: **cùng một video YouTube ở hai dạng link** (`https://www.youtube.com/watch?v=…` và `https://youtu.be/…`) để quay việc bỏ dòng trùng; một link **Shorts**.
  - Một **Mẫu cài đặt** đã lưu tên `Kênh Mimi`.
  - 1–2 dự án đã phân cảnh sẵn trong thư mục **Lưu tại** (để quay nút Nạp dự án có sẵn).
  - Hàng đợi trống, Nhật ký chung trống trước khi quay.
  - Thư mục rỗng `D:\LVC_Demo\DangBai\` (thư mục xuất).
  - Khối **📦 Đóng gói để đăng** tắt, ô **🌐 Lấy proxy ngẫu nhiên từ kho** tắt, ô **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** bật (mặc định).
  - Dựng sẵn một hàng đợi khác ở trạng thái "sáng hôm sau" (có dòng ✅ Xong, ❌ Lỗi, ⏸ Đã dừng) để quay chương mở đầu và chương Lỗi.
  - **Bảo mật**: làm mờ **email tài khoản** (log, danh sách tài khoản), **nội dung cookie** (hàng Cookie tải video, hộp Dán cookie), đường dẫn có tên người dùng Windows (tooltip cột Kịch bản, file `thong_so_du_an.txt`). Nếu lỡ lộ license key `LVC-XXXX-XXXX` hay khoá API thì làm mờ.
  - **Bảo mật thêm**: hộp **Kho proxy…** và **Kho cookie…** (địa chỉ proxy, email) → làm mờ.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Bố cục màn hàng đợi · 01:00 Khối Đóng gói và hàng Kho proxy / Kho cookie · 02:20 Hộp Thêm nhanh: nguồn · 04:50 Hộp Thêm nhanh: cài đặt cả mẻ · 07:40 Thẻ tiến độ và chạy · 09:00 Bảng và các nút · 10:50 Menu chuột phải · 12:50 Trang chi tiết từ hàng đợi · 14:00 Để máy chạy qua đêm · 16:20 Làm thật từ đầu đến cuối · 18:00 Lỗi hay gặp · 19:30 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hàng đợi "sáng hôm sau": số lớn *6 / 7*, thanh màu gần hết xanh, một đoạn đỏ. Bấm **▶ Video** ở một dòng, video phát 3 giây. | "Tối qua xếp bảy video vào hàng đợi, bấm chạy một lần, sáng ra sáu video đã xong." |
| 2 | Chỉ dòng ❌ Lỗi đỏ. | "Video nào lỗi được đánh dấu đỏ kèm lý do, tool vẫn chạy tiếp video sau. Video này chỉ cách làm từng bước." |

#### Chương 1 · Bố cục màn hàng đợi

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **🎞️ Phụ đề/âm thanh → Video**. Màn hàng đợi trống, dòng tóm tắt *Chưa có kịch bản nào. Bấm "Thêm nhanh"…*. | "Mở mục Phụ đề, âm thanh ra Video, màn đầu tiên là hàng đợi." |
| 2 | Khoanh ba nút đầu trang: **➕ Thêm nhanh**, **🔄 Nạp dự án có sẵn**, **Mở dự án đang làm →**. | "Trên cùng có ba nút: Thêm nhanh, Nạp dự án có sẵn, và Mở dự án đang làm để vào trang chi tiết." |
| 3 | Khoanh khối **📦 Đóng gói để đăng**, rồi khung hai hàng **🌐 Lấy proxy ngẫu nhiên từ kho** / **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy**. | "Ngay dưới là khối Đóng gói để đăng, và khung Kho proxy, Kho cookie YouTube. Chương sau nói ngắn về hai phần này." |
| 4 | Khoanh thẻ tiến độ, rồi thẻ **KỊCH BẢN**, rồi khung **NHẬT KÝ CHUNG**. | "Ở giữa là thẻ tiến độ, bảng kịch bản, và nhật ký chung ở dưới cùng." |

#### Chương 1b · Khối Đóng gói và hàng Kho proxy / Kho cookie

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **📦 Đóng gói để đăng**, dòng **Thư mục xuất:**, ô **Giới hạn video trong thư mục: tối đa 10 video**, ô **Thumbnail ở đầu video**, ô **Xoá file trung gian sau khi đóng gói**. | "Khối Đóng gói để đăng: bật thì mỗi video xuất xong được gói thành một thư mục trong thư mục xuất, có video, thumbnail và file tiêu đề, mô tả, tag. Ô Giới hạn giữ tối đa bao nhiêu video chờ đăng: đủ số thì hàng đợi tự chờ, lấy bớt đi là tự làm tiếp. Có video riêng giải thích từng ô." |
| 2 | Chỉ hàng **🌐 Lấy proxy ngẫu nhiên từ kho  (kho trống)** và nút **Kho proxy…**. | "Lấy proxy từ kho: bật thì mỗi tài khoản chưa có proxy riêng bốc một IP trong kho, IP bị Google báo bất thường thì tự đổi. Ô này là một với ô cùng tên ở trang chi tiết." |
| 3 | Chỉ hàng **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** (đang tích) và chữ *(N tài khoản có cookie YouTube)* / *(kho trống)*, nút **Kho cookie…**. | "Ô cookie YouTube bật sẵn: tải link YouTube bị hỏi không phải robot thì tool tự thử cookie trong kho, tự lấy cookie mới từ tài khoản Google trong tool, rồi thử qua proxy. Cứ để bật. Kho proxy và Kho cookie có video riêng." |

#### Chương 2 · Hộp Thêm nhanh: nguồn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **➕ Thêm nhanh**. Hộp *Thêm nhanh vào hàng đợi* mở, cột trái nguồn, cột phải **Áp cho cả mẻ**. | "Bấm Thêm nhanh. Bên trái chọn nguồn, bên phải là cài đặt chung cho cả mẻ." |
| 2 | Ô **Nguồn:** đang *Từ video có sẵn trên máy*. Bấm **Chọn video…**, chọn `tap01.srt` và `tap02.srt`. Danh sách hiện 2 dòng kèm đuôi và dung lượng. | "Chọn video để chọn từng file video, âm thanh hay phụ đề. Mỗi file là một kịch bản." |
| 3 | Bấm **Chọn cả thư mục…**, chọn `D:\LVC_Demo\HangDoi\`. Thêm `tap03.srt`, `tap04.mp3`, `mau_phong_cach.mp4`; file trùng không bị thêm lần hai; `bo_qua.srt` trong thư mục con không có. Chọn dòng `mau_phong_cach.mp4`, bấm **Bỏ dòng chọn** (sẽ dùng ở chương sau, nhưng không làm kịch bản). | "Chọn cả thư mục lấy mọi file nằm thẳng trong thư mục đó. File trùng bị bỏ qua, thư mục con không được quét." |
| 4 | Đổi **Nguồn:** sang *Từ link video*. Dán 2 link và dòng `abc` vào ô, bấm **Thêm link**. Hộp *Đã thêm 2 link* báo bỏ qua 1 dòng không phải link. | "Đổi sang Từ link video, dán link, mỗi dòng một link, bấm Thêm link. Dòng không phải link bị bỏ qua và tool báo gộp một lần." |
| 5 | Chỉ 2 dòng *🔗 … link · tải lúc chạy*. | "Link chưa được tải bây giờ. Tới lượt chạy hàng đợi mới tải về." |
| 6 | Chỉ hàng **🍪 Cookie tải video** *chưa nạp — YouTube hay đòi cookie…*; chỉ **Nạp file…**, **Dán cookie…**, **Xoá…** (không mở nội dung cookie). | "Video cần đăng nhập thì nạp cookie ngay tại đây: nạp file cookies.txt hoặc dán cookie theo từng nền tảng. Xoá để bỏ cookie. Cookie là thông tin đăng nhập, đừng chia sẻ." |
| 7 | Chọn một dòng link, bấm **Bỏ dòng chọn**. Chỉ **Bỏ hết** (không bấm). | "Bỏ dòng chọn để bỏ bớt, Bỏ hết để làm lại danh sách." |

#### Chương 3 · Hộp Thêm nhanh: cài đặt cả mẻ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ô **Mẫu cài đặt** đang *— Không dùng mẫu —*. Chọn *Kênh Mimi*: Phong cách, Khung hình, Mỗi cảnh đổi theo. | "Nên chọn mẫu cài đặt của kênh. Mẫu mang theo cả những ô không có trong hộp này như prompt, nhạc nền, phụ đề. Không chọn mẫu thì các ô đó lấy theo trang chi tiết lúc dòng chạy." |
| 2 | Chỉ nút **🎨 Trích từ video** cạnh ô **Phong cách**, rê chuột cho tooltip hiện. Bấm: hộp chọn file mở, chọn `mau_phong_cach.mp4`. Nút đổi thành *Đang đọc phong cách…*, dòng xem trước chạy chữ *🎨 …* (tua nhanh 20–60 giây). | "Nút Trích từ video: Gemini đọc phong cách hình ảnh của một video mẫu. Đang chọn một file video trong danh sách bên trái thì dùng file đó, không thì mở hộp chọn file. Mất chừng hai mươi tới sáu mươi giây." |
| 3 | Hộp **Phong cách trích xuất được** hiện tên đậm và mô tả. Bấm **Lưu và dùng cho mẻ này**. Ô Phong cách chọn mục mới; dòng xem trước *✅ Đã lưu phong cách "…" vào kho và chọn cho cả mẻ.* | "Đọc lại tên và mô tả. Bấm Lưu và dùng cho mẻ này để lưu vào kho phong cách và chọn luôn. Bấm Bỏ nếu không ưng. Trùng tên với phong cách có sẵn thì tool tự thêm số." |
| 4 | Lướt các ô **Model kịch bản**, **Model ảnh** (*Banana 2.1*), **Upscale**, **FPS**, **Mỗi cảnh**. | "Các ô còn lại chỉnh như ở trang chi tiết. Model kịch bản là AI chia cảnh, model ảnh là thứ vẽ." |
| 5 | Mở **Tỉ lệ ảnh**, chọn *Dọc 9:16*: ô **Khung hình** tự sang Dọc. Đổi lại Ngang. | "Tỉ lệ ảnh và khung hình luôn cùng hướng, đổi ô này thì ô kia đổi theo." |
| 6 | Chỉ ô **📐 Dọc/ngang tự theo video nguồn (Shorts → dọc, video thường → ngang)** đang tích. | "Mẻ trộn Shorts với video thường thì để ô này bật: mỗi dòng tự đo video nguồn của chính nó, Shorts ra dọc, video thường ra ngang. Hai ô tỉ lệ và khung hình phía trên chỉ còn dùng cho nguồn phụ đề hay âm thanh." |
| 7 | Mở **Chế độ chạy**, chọn *Từ phụ đề ra video · chạy cả 4 bước*. | "Chế độ chạy để mỗi kịch bản chạy tới đâu. Muốn ra video thì chọn chạy cả bốn bước." |
| 8 | Chỉ ô **Luồng** = 3. | "Luồng là số ảnh vẽ cùng lúc trên mỗi tài khoản, trong một kịch bản, không phải số video chạy cùng lúc. Tổng bằng số luồng nhân số tài khoản đang tích." |
| 9 | Chỉ hàng **✂️ Chỉ lấy một đoạn  Từ … đến …**. Tích, gõ **Từ** `00:00:10`, **đến** `00:00:30`; bỏ tích lại. | "Chỉ lấy một đoạn: mỗi file trong mẻ chỉ làm từ mốc từ tới mốc đến, cùng một đoạn cho cả mẻ. Hợp khi cả mẻ là video dài mà chỉ cần đoạn đầu. Mình bỏ tích để làm cả file." |
| 10 | Zoom hai ô **🧍 Giữ nhân vật cố định** và **🏞️ Giữ bối cảnh cố định** đã tích sẵn. | "Trong hộp này, hai ô giữ nhân vật và giữ bối cảnh được bật sẵn, vì cả mẻ chạy không ai canh. Mỗi nhân vật, mỗi địa điểm tốn thêm một lượt vẽ." |
| 11 | Đổi Model ảnh sang ImageGen4: hai ô bị bỏ tích, dòng cảnh báo đỏ. Đổi lại Banana 2.1, tích lại hai ô. | "ImageGen4 không nhận ảnh tham chiếu nên hai ô bị khoá." |
| 12 | Bấm **🎭 Nhân vật & bối cảnh…**: hộp khai mở với **+ Thêm nhân vật**, **+ Thêm bối cảnh**, **📂 Thêm một loạt ảnh…**, **💾 Lưu**. Bấm **❌ Hủy**. | "Nút Nhân vật và bối cảnh khai sẵn nhân vật dùng chung cho cả mẻ. Mỗi kịch bản nhận một bản riêng." |
| 13 | Chỉ dòng xem trước *Sẽ thêm 5 kịch bản (1 từ link, tải lúc chạy) — hàng đợi 0 → 5. Mỗi cảnh 4 giây.* | "Dòng này cho biết sắp thêm bao nhiêu kịch bản." |
| 14 | Bấm **Thêm 5 kịch bản**. Bảng có 5 dòng *⏳ Chờ*. Log *📋 Đã thêm 5 kịch bản — bấm "Chạy hàng đợi" để bắt đầu*. | "Bấm Thêm. Thêm xong hàng đợi chưa chạy, để bạn kịp soát lại." |
| 15 | Mở lại **➕ Thêm nhanh** → *Từ link video*, dán **hai dạng link của cùng một video** (`watch?v=…` và `youtu.be/…`) và link đã có trong hàng đợi, **Thêm link**, **Thêm … kịch bản**. Log *📋 Hàng đợi: bỏ qua … dòng trùng (đã có trong hàng đợi)*. | "Dán lại danh sách cũ cũng không sao: link đã có trong hàng đợi, kể cả dạng link khác của cùng video YouTube, bị bỏ qua, không chạy lại từ đầu." |

#### Chương 4 · Thẻ tiến độ và chạy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ số lớn *0 / 5* và bốn ô **Xong / Đang chạy / Lỗi / Chờ**. | "Số lớn là số kịch bản xong trên tổng số. Bốn ô đếm số dòng theo trạng thái." |
| 2 | Bấm **▶ Chạy hàng đợi**. Dòng 1 thành *▶️ Đang chạy*, nút Chạy mờ, nút **⏹ Dừng** sáng, **🔄 Nạp dự án có sẵn** mờ. Log *📋 BẮT ĐẦU HÀNG ĐỢI — 5 kịch bản đang chờ*. | "Bấm Chạy hàng đợi. Tool chạy lần lượt từng kịch bản, xong cái này mới sang cái sau." |
| 3 | Zoom ô Trạng thái *▶️ Đang chạy · Phân cảnh …%*, rồi *· Tạo ảnh …%*. | "Dòng đang chạy hiện bước và phần trăm của riêng bước đó. Sang bước mới tụt về không là bình thường." |
| 4 | Chỉ thanh màu (xanh dương đang chạy), sau một dòng xong thì đoạn xanh lá xuất hiện; dòng tóm tắt *kịch bản xong · còn ~… phút*. | "Thanh màu: xanh lá là xong, xanh dương đang chạy, đỏ là lỗi. Xong cái đầu tiên tool ước tính còn bao lâu theo tốc độ máy bạn." |
| 5 | Trong lúc chạy, bấm **➕ Thêm nhanh**, thêm `tap01.srt` nữa (bị bỏ vì trùng), thêm 1 file khác. Log *Đã thêm 1 kịch bản vào cuối hàng đợi — mẻ đang chạy sẽ làm tiếp mấy dòng này*. | "Đang chạy vẫn thêm được. Dòng mới xếp cuối và tự tới lượt." |

#### Chương 5 · Bảng và các nút

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ các cột **#**, **Kịch bản** (tên + dòng file nguồn / 🔗 link), **Phong cách**, **Cảnh / Ảnh** (*chưa phân cảnh*, *chưa tải*, *15 / 9*), **Trạng thái**, **Chi tiết**. | "Mỗi dòng có tên và file nguồn, phong cách, số cảnh trên số ảnh đã có, trạng thái, và ba nút ở cột Chi tiết." |
| 2 | Rê chuột lên ô **Phong cách**: tooltip *Cài đặt riêng của kịch bản này…*. | "Rê chuột lên ô phong cách để xem cài đặt riêng của dòng đó." |
| 3 | Bấm **📂 Dự án** ở một dòng đã chạy: thư mục mở, có file `thong_so_du_an.txt`; mở file đó (đường dẫn làm mờ). | "Nút Dự án mở thư mục dự án và ghi thêm file thông số dự án, liệt kê đủ cài đặt của kịch bản đó." |
| 4 | Bấm **▶ Video** ở dòng đã xong. | "Nút Video chỉ hiện khi đã có video, bấm là xem ngay." |
| 5 | Chỉ **Xem →** (sẽ bấm ở chương 7). | "Nút Xem mở dòng đó ở trang chi tiết. Nhấp đúp vào dòng cũng vậy." |
| 6 | Bấm **⏹ Dừng**. Dòng đang chạy thành *⏸ Đã dừng*, log *⏹ Đang dừng...*. | "Nút Dừng dừng ngay kịch bản đang chạy và cả hàng đợi, một lần bấm. Ảnh đã vẽ vẫn giữ, chạy lại là làm tiếp." |
| 7 | Chọn một dòng *⏳ Chờ*, bấm **↑** rồi **↓**. | "Hai nút mũi tên đổi thứ tự chạy. Đang chạy thì không đổi được." |
| 8 | Bấm **✎ Đổi tên**, gõ *Tập 1 - Mimi đi chợ*, OK. Cột Kịch bản đổi tên. | "Đổi tên chỉ đổi tên hiển thị trong hàng đợi, không đổi tên file. Để trống là quay về tên gốc." |
| 9 | Chỉ **↻ Chạy lại dòng lỗi** và **🧹 Dọn dòng xong** đang mờ / sáng tuỳ bảng. | "Chạy lại dòng lỗi đưa mọi dòng đỏ về Chờ. Dọn dòng xong bỏ các dòng đã xong khỏi danh sách, không xoá file. Hai nút mờ khi không có gì để làm." |
| 10 | Chọn dòng file thừa, bấm **✖ Bỏ dòng**. | "Bỏ dòng xoá dòng khỏi hàng đợi, không hỏi lại, nhưng không xoá file." |
| 11 | Bấm **🔄 Nạp dự án có sẵn**: thêm các dự án đã phân cảnh trong thư mục lưu. Log *📋 Hàng đợi: thêm … kịch bản*. | "Nạp dự án có sẵn quét thư mục lưu, đưa các dự án đã chia cảnh vào hàng đợi để chạy tiếp. Đang chạy thì nút này bị khoá." |

#### Chương 6 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải dòng *⏸ Đã dừng*: menu đầy đủ hiện ra. | "Chuột phải một dòng để có thêm nhiều việc." |
| 2 | Chỉ *▶ Chạy đã chọn*. Bấm: chỉ dòng đó chạy. | "Chạy đã chọn chỉ chạy đúng các dòng bạn chọn, các dòng chờ khác để yên." |
| 3 | Chuột phải dòng đang chạy → *⏹ Dừng đã chọn*. Dòng thành *⏸ Đã dừng*, log *dừng kịch bản đang chạy, chạy tiếp dòng sau*. | "Dừng đã chọn trên dòng đang chạy thì dừng riêng nó, hàng đợi chạy tiếp dòng sau. Trên dòng đang chờ thì chuyển sang Đã dừng để bỏ qua." |
| 4 | Mở submenu *↻ Đặt lại trạng thái*: *Về Chờ — giữ chế độ chạy của dòng*, *Làm lại từ đầu — bỏ dự án cũ, chạy từ file nguồn*, các dòng *Chạy lại: …*. | "Đặt lại trạng thái có ba kiểu: về Chờ giữ chế độ cũ; làm lại từ đầu bỏ dự án cũ, chạy lại từ file gốc; hoặc chạy lại bằng một chế độ cụ thể." |
| 5 | Chọn *Chạy lại: Tạo lại ảnh còn thiếu ra video*. Rê chuột lên ô Phong cách, tooltip *Chế độ chạy: Tạo lại ảnh còn thiếu ra video*. | "Ví dụ chạy lại bằng Tạo lại ảnh còn thiếu ra video để chỉ vẽ bù phần thiếu rồi xuất video." |
| 6 | Chỉ nhóm *👁 Xem chi tiết*, *📂 Mở thư mục dự án*, *🎬 Mở video đã xuất*, *📁 Mở thư mục chứa file nguồn*, *📋 Chép đường dẫn nguồn*, *✎ Đổi tên*. | "Nhóm giữa để xem chi tiết, mở thư mục dự án, mở video, mở chỗ chứa file gốc, chép đường dẫn, đổi tên. Mục nào mờ là dòng đó chưa có thứ để mở." |
| 7 | Bấm *☑ Chọn tất cả*, chuột phải lần nữa: mục có thêm *(5 kịch bản)*. Bấm *⚙ Cài đặt / chọn mẫu… (5 kịch bản)*. | "Chọn tất cả rồi mở Cài đặt, chọn mẫu để đổi cài đặt cho nhiều dòng một lúc." |
| 8 | (Bấm **⏹ Dừng** trước nếu hàng đợi đang chạy.) Hộp **Cài đặt cho 5 kịch bản**: ô Mẫu cài đặt, các ô như Thêm nhanh. Đổi Upscale sang 2K, bấm **Áp cho 5 kịch bản**. Log *đổi cài đặt cho 5 dòng*. | "Hộp này hiện cài đặt của dòng đầu tiên. Đổi ô nào là ô đó đè lên mọi dòng đã chọn; prompt, bối cảnh, ghi chú riêng từng dòng giữ nguyên. Dòng đang chạy không bị đổi." |
| 8b | Mở lại *⚙ Cài đặt / chọn mẫu… (5 kịch bản)*. Rê chuột lên **🎨 Trích từ video** cạnh ô Phong cách: tooltip *…lưu vào kho phong cách và chọn luôn cho các kịch bản đã chọn. Bấm là mở hộp chọn file.* Bấm: hộp chọn file mở, chọn `mau_phong_cach_2.jpg`. Nút đổi thành *Đang đọc phong cách…* (tua nhanh 20–60 giây). Hộp **Phong cách trích xuất được** → **Lưu và dùng cho mẻ này**: ô Phong cách đổi sang mục mới, dòng *✅ Đã lưu phong cách "…" vào kho và chọn cho cả mẻ.* Bấm **Áp cho 5 kịch bản**. | "Nút Trích từ video cũng có trong hộp này. Hộp không có danh sách file nên bấm là mở hộp chọn file luôn, chọn video hoặc ảnh mẫu. Lưu xong, phong cách mới được chọn sẵn trong hộp; bấm Áp là cả năm kịch bản dùng phong cách đó." |
| 9 | Chỉ *↑ Đưa lên trước*, *↓ Đưa xuống sau*, *✖ Bỏ khỏi hàng đợi* (mờ khi đang chạy). | "Cuối menu là đổi thứ tự và bỏ dòng, bị mờ khi hàng đợi đang chạy." |

#### Chương 7 · Trang chi tiết từ hàng đợi

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | (Hàng đợi đang dừng) Bấm **Xem →** dòng 2. Trang chi tiết mở, dải trên ghi *Kịch bản 2 / 5 · …*. | "Bấm Xem để mở trang chi tiết của dòng đó." |
| 2 | Bấm **Sau ›**, rồi **‹ Trước**. | "Hai nút Trước, Sau để chuyển nhanh giữa các kịch bản." |
| 3 | Đổi **Mỗi cảnh** sang 6 giây, bấm **← Hàng đợi**. Log *📋 Đã ghi cài đặt vừa sửa vào kịch bản "…"*. | "Sửa cài đặt ở đây, bấm quay lại hàng đợi, tool tự ghi vào dòng." |
| 4 | Chỉ hai trang **1. Nhân vật/cảnh** và **2. Phân cảnh & ảnh**. | "Khung kết quả chia hai trang theo bước như ở video trước: nhân vật và bảng cảnh." |
| 5 | Bấm **Xem →** một dòng link chưa tải: trang chi tiết có link điền sẵn trong ô link; log *🔗 Dòng này là link, chưa tải — hàng đợi tự tải khi tới lượt…*. | "Dòng link chưa tải thì chỉ thấy link điền sẵn. Hàng đợi tự tải khi tới lượt." |
| 6 | Chạy hàng đợi, rồi bấm **Xem →** một dòng **khác** dòng đang chạy: thư mục dự án dòng đó mở ra thay vì trang chi tiết; log *👁 Đang chạy nên chưa mở chi tiết…*. | "Lưu ý: đang chạy mà bấm Xem dòng khác, tool mở thư mục dự án của dòng đó để không làm hỏng lượt đang chạy. Bấm Xem đúng dòng đang chạy thì xem trực tiếp được." |
| 7 | Ở trang chi tiết của một dự án lẻ, chỉ nút **＋ Đưa vào hàng đợi**. | "Đang làm một dự án lẻ muốn đẩy vào hàng đợi thì bấm Đưa vào hàng đợi." |

#### Chương 8 · Để máy chạy qua đêm

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chữ trên màn hình: *Chạy lần lượt · Luồng = ảnh cùng lúc trên MỖI tài khoản trong 1 kịch bản*. | "Nhắc lại: hàng đợi chạy lần lượt từng video. Luồng là số ảnh cùng lúc trên mỗi tài khoản bên trong một video. Hai luồng, ba tài khoản là sáu ảnh cùng lúc." |
| 2 | Thẻ 3 trang chi tiết: tích 2–3 tài khoản ✓ (email làm mờ), chỉ ô **Luồng / tài khoản** và ô **🌐 Lấy proxy ngẫu nhiên từ kho**. | "Chạy qua đêm nên tích nhiều tài khoản: tài khoản này hết lượt thì tài khoản khác gánh tiếp. Muốn nhanh hơn thì thêm tài khoản, mỗi tài khoản một proxy, an toàn hơn tăng luồng." |
| 3 | Mở Cài đặt Windows → Hệ thống → Nguồn điện, chọn *Không bao giờ* cho chế độ ngủ. | "Quan trọng: chỉnh Windows không bao giờ ngủ. Tool không tự giữ máy thức. Tắt màn hình thì được, nhưng máy ngủ là hàng đợi đứng." |
| 4 | Thu nhỏ cửa sổ tool xuống thanh tác vụ. | "Để tool mở suốt đêm, thu nhỏ được, nhưng đừng tắt." |
| 5 | Chỉ cửa sổ trình duyệt lấy mã xác minh trên thanh tác vụ. | "Trong lúc chạy tool có thể mở một cửa sổ trình duyệt để lấy mã xác minh. Đừng tắt nó. Hàng đợi xong tool tự đóng." |
| 6 | Chỉ dòng lỗi đỏ và khung Nhật ký chung. | "Dòng nào lỗi, tool đánh đỏ kèm lý do, ghi nhật ký, rồi chạy tiếp. Trong lúc chạy không có hộp thoại nào bắt bạn bấm." |
| 7 | Ảnh chụp nhật ký cuối mẻ: *📋 ↻ Chạy lại: … (lần trước: …)* và *📋 Hàng đợi: tự chạy lại 1 dòng lỗi một lần*. | "Hết mẻ, tool tự chạy lại các dòng lỗi một lần. Chỉ những dòng chưa có ảnh nào, để không vẽ lại tốn lượt. Lỗi vặt ban đêm như mạng chập chờn thường qua ở lượt này." |
| 8 | Đang chạy hàng đợi, tắt hẳn tool (đóng cửa sổ). Mở lại tool. Dòng tóm tắt *▶ Hàng đợi còn dở từ lần trước — tự chạy tiếp sau 30 giây. Bấm Dừng để huỷ.* Chờ (tua nhanh), hàng đợi tự chạy. | "Lỡ mất điện hay tool bị tắt giữa đêm: mở lại tool, khoảng ba mươi giây sau hàng đợi tự chạy tiếp. Dòng đang chạy dở về Chờ và được làm lại." |
| 9 | Tắt và mở lại lần nữa, lần này bấm **⏹ Dừng** trong 30 giây. Log *📋 Hàng đợi: đã huỷ tự chạy tiếp*. | "Mở tool chỉ để xem thì bấm Dừng trong ba mươi giây đó để huỷ. Hàng đợi đã chạy xong, hoặc bạn đã bấm Dừng trước khi tắt, thì mở lại không tự chạy." |
| 10 | Chỉ khối **📦 Đóng gói để đăng**, ô **Giới hạn video trong thư mục**. | "Nạp cả trăm link qua đêm thì bật Đóng gói để đăng và đặt giới hạn. Đủ số video chờ đăng thì hàng đợi tự chờ, không đầy ổ. Xem video Đóng gói để đăng." |

#### Chương 9 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🧹 Dọn dòng xong**, chọn hết dòng còn lại, bấm **✖ Bỏ dòng**. Hàng đợi trống. | "Giờ làm thật một mẻ. Dọn hàng đợi cho sạch." |
| 2 | **➕ Thêm nhanh** → **Chọn cả thư mục…** `D:\LVC_Demo\HangDoi\`. | "Thêm nhanh, chọn cả thư mục phụ đề." |
| 3 | Mẫu cài đặt *Kênh Mimi*, Chế độ chạy *Từ phụ đề ra video · chạy cả 4 bước*, hai ô giữ nhân vật / bối cảnh để tích. | "Chọn mẫu của kênh và chế độ chạy cả bốn bước." |
| 4 | Bấm **Thêm 4 kịch bản**, rồi **▶ Chạy hàng đợi**. | "Thêm, rồi bấm Chạy hàng đợi." |
| 5 | Tua nhanh: từng dòng lần lượt *▶️ Đang chạy · Phân cảnh*, *Tạo ảnh …%*, *Render video*, rồi *✅ Xong*; số lớn tăng 1/4, 2/4… | "Tool làm lần lượt từng tập." |
| 6 | Kết thúc: log *📋 HÀNG ĐỢI XONG — 4 thành công · 0 lỗi*, dòng trạng thái *Hàng đợi xong — 4 thành công, 0 lỗi*. | "Xong cả mẻ, nhật ký báo số thành công và số lỗi." |
| 7 | Bấm **▶ Video** ở từng dòng, phát 2 giây mỗi video. | "Bấm Video ở từng dòng để xem." |

#### Chương 10 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hàng đợi "sáng hôm sau", rê chuột lên dòng *❌ Lỗi — không tải được video từ link*. | "Dòng link báo không tải được video: thường do YouTube đòi đăng nhập. Kiểm tra ô tự lấy cookie YouTube đang bật, bấm Kho cookie xem đã có tài khoản nào có cookie chưa. Vẫn lỗi thì nạp cookie ở Thêm nhanh hoặc trang chi tiết, rồi bấm Chạy lại dòng lỗi." |
| 2 | Bấm **↻ Chạy lại dòng lỗi**: dòng đỏ về *⏳ Chờ*. Chỉ dòng *⏸ Đã dừng* vẫn giữ nguyên. | "Chạy lại dòng lỗi chỉ đưa dòng đỏ về Chờ. Dòng Đã dừng thì chuột phải, Chạy đã chọn hoặc Đặt lại trạng thái." |
| 3 | Rê chuột lên dòng *❌ Lỗi — Không có tài khoản nào vừa được tích chọn vừa đăng nhập…*. | "Báo không có tài khoản: tích tài khoản ở thẻ ba trang chi tiết, đăng nhập lại tài khoản dấu chéo." |
| 4 | Dòng *❌ Lỗi — Chế độ "ảnh tham chiếu" phải mở hộp chọn ảnh…*. | "Chế độ ảnh tham chiếu không chạy trong hàng đợi. Chuột phải, Đặt lại trạng thái, chọn một chế độ khác." |
| 5 | Dòng *❌ Lỗi — không nạp được kịch bản (thiếu file hoặc scenes.json)*. | "Không nạp được kịch bản là file nguồn hoặc thư mục dự án đã bị xoá hay đổi tên. Kiểm tra lại file, hoặc bỏ dòng đó." |
| 6 | Bật **📦 Đóng gói để đăng** mà chưa chọn thư mục xuất, bấm **▶ Chạy hàng đợi**: hộp **Chưa chọn thư mục xuất**. Bỏ tích ô Đóng gói. | "Chưa chọn thư mục xuất: bấm Chọn ở khối Đóng gói rồi chạy lại, hoặc bỏ tích ô Đóng gói." |
| 7 | Ảnh chụp dòng tóm tắt *⏸ Thư mục xuất đã đủ giới hạn 10/10 video — chờ tool đăng bài lấy bớt rồi tự làm tiếp*. | "Hàng đợi đứng với chữ đã đủ giới hạn: không phải lỗi, lấy bớt video khỏi thư mục xuất là tự chạy tiếp." |
| 8 | Bấm **🔄 Nạp dự án có sẵn** khi không có dự án mới: log *📋 Hàng đợi: không thấy dự án mới nào*. | "Nạp dự án có sẵn chỉ nhận dự án đã chia cảnh và chưa có trong danh sách." |
| 9 | Màn kết: logo LVC Media, địa chỉ imagedocs.lvcmedia.vn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V16 · `video-from-script` · Làm video từ ý tưởng hoặc truyện

- **Trang web**: Làm video → Kịch Bản → Video
- **Độ dài**: khoảng 15–17 phút (chia 13 chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68, đã đăng nhập **2 tài khoản Google demo** (ví dụ `ten.demo@gmail.com`, `ten.demo2@gmail.com`) ở tab Tài Khoản. Một tài khoản ChatGPT demo (chỉ cần nếu quay cảnh chọn model ChatGPT).
  - Một câu ý tưởng ngắn, có 2 nhân vật rõ tên và 1–2 địa điểm, ví dụ: *“Chú chó Bao và cô mèo Mimi cùng cứu khu vườn của bà trong đêm trăng”*.
  - Một đoạn truyện có sẵn khoảng 150 từ (để quay chế độ *Đã có sẵn truyện*).
  - Một file nhạc nền ngắn (`nhac-nen.mp3`, khoảng 60 giây).
  - Một thư mục `anh-co-san` chứa 12 ảnh đặt tên `001.png` … `012.png` (quay nút *Dùng folder ảnh có sẵn*).
  - Một dự án đã chạy xong từ trước (để quay nhanh bảng phân cảnh có ảnh mà không phải chờ).
  - Đặt **Thời lượng 60 giây** cho lượt làm thật để video không quá lâu. Tua nhanh các đoạn chờ AI.
  - **Làm mờ khi dựng**: email tài khoản trong danh sách **Tài khoản xoay** (nếu không phải tài khoản demo), trang session ChatGPT ở tab Tài Khoản → 💬 ChatGPT (nếu quay), API key OpenRouter ở tab Cài Đặt (nếu quay), và tên người dùng Windows trong đường dẫn thư mục.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Chuẩn bị · 00:40 Bố cục màn hình · 01:20 Thẻ 1 Kịch bản · 03:00 Thẻ 2 Nhân vật · 04:30 Thẻ 3 Phân cảnh · 06:30 Kho phong cách · 07:30 Thẻ 4 Tạo ảnh · 08:50 Thẻ 5 Video · 10:10 Thanh chạy & chế độ chạy · 11:40 Bảng phân cảnh & chi tiết cảnh · 13:00 Làm thật từ đầu đến cuối · 15:30 Lỗi hay gặp (ước lượng)

#### Chương 1 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chiếu 8 giây video thành phẩm: ảnh zoom chậm, có phụ đề, nhạc nền; chú chó Bao giữ nguyên mặt qua 3 cảnh | "Video này làm từ đúng một câu ý tưởng. AI viết lời dẫn, lập nhân vật, vẽ ảnh, rồi tool ghép thành video có zoom, phụ đề và nhạc nền." |
| 2 | Tiêu đề chương hiện trên màn hình | "Trong video này, mình đi qua từng nút của tab Kịch Bản ra Video, rồi làm thật một video từ đầu đến cuối." |

#### Chương 2 · Chuẩn bị

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **Tài Khoản**, 2 tài khoản Google demo có dấu ✓ (email đã làm mờ nếu cần) | "Trước khi làm, bạn cần ít nhất một tài khoản Google đã đăng nhập ở tab Tài Khoản. Có hai, ba tài khoản thì tool chia việc và chạy nhanh hơn." |
| 2 | Chú thích chữ trên màn hình: *1 câu ý tưởng · file nhạc (không bắt buộc)* | "Bạn chuẩn bị thêm một câu ý tưởng. Có nhạc nền hoặc file lời đọc thì để sẵn, không có cũng được." |

#### Chương 3 · Bố cục màn hình

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **📖 Kịch Bản → Video** | "Ở thanh bên trái, bấm Kịch Bản ra Video." |
| 2 | Khoanh cột trái, rê chuột dọc 5 thẻ **1 · Kịch bản** tới **5 · Video** | "Cột trái là năm thẻ cài đặt, đánh số đúng theo năm bước tool sẽ chạy: lời dẫn, nhân vật, phân cảnh, tạo ảnh, video." |
| 3 | Khoanh thanh chạy dưới cùng cột trái | "Dưới cùng là thanh chạy: chọn chế độ chạy và bấm Bắt đầu." |
| 4 | Khoanh cột phải: thanh bước, thanh tiến độ, hai nút trang, khung Log | "Cột phải là kết quả: thanh năm bước, thanh tiến độ, hai trang Nhân vật cảnh và Phân cảnh và ảnh, cuối cùng là khung Log." |
| 5 | Chữ chú thích | "Lưu ý: các ô cài đặt trở về mặc định mỗi lần mở tool, chỉ nơi lưu và ô gỡ logo là được nhớ. Còn việc đang làm dở thì tool nhớ hết." |

#### Chương 4 · Thẻ 1 · Kịch bản

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Chế độ**, thấy 2 dòng *Từ ý tưởng (AI viết)* và *Đã có sẵn truyện* | "Ô Chế độ có hai lựa chọn. Từ ý tưởng: AI viết lời dẫn cho bạn. Đã có sẵn truyện: tool dùng nguyên văn truyện bạn dán." |
| 2 | Chọn *Đã có sẵn truyện*: ô ý tưởng biến mất, nhãn đổi thành *Lời dẫn — dán truyện của bạn vào đây*. Chọn lại *Từ ý tưởng (AI viết)*: ô ý tưởng hiện lại | "Chọn Đã có sẵn truyện thì ô ý tưởng ẩn đi, nhãn đổi thành dán truyện của bạn vào đây. Mình chọn lại Từ ý tưởng." |
| 3 | Gõ ý tưởng vào ô ý tưởng | "Gõ ý tưởng vào ô này. Một câu là đủ, có tên nhân vật càng tốt." |
| 4 | Chỉ vào ô **Lời dẫn** (đang trống) | "Ô Lời dẫn là nơi AI viết vào. Ở chế độ có sẵn truyện thì bạn dán truyện vào đây. Lời dẫn của từng cảnh cũng chính là phụ đề." |
| 5 | Ô **Thời lượng**: gõ 60 rồi gõ 600. Zoom dòng ước tính dưới thẻ, con số đổi theo | "Thời lượng là tổng độ dài video, tính bằng giây. Đổi con số thì dòng ước tính bên dưới đổi theo: cần bao nhiêu từ, khoảng mấy cảnh. Từ mười hai phút trở lên, AI viết theo từng chương cho đủ dài. Mình để lại sáu mươi giây." |
| 6 | Mở ô ngôn ngữ cạnh Thời lượng: Tiếng Việt, English, Español, 日本語. Chọn 日本語, dòng ước tính đổi chữ *từ* thành *ký tự*; chọn lại Tiếng Việt | "Ô bên cạnh là ngôn ngữ của lời dẫn. Chọn tiếng Nhật thì tool đếm theo ký tự thay vì theo từ. Ô này khác ô Ngôn ngữ prompt ở thẻ ba." |
| 7 | Mở ô **Lĩnh vực (giọng kể)**, lướt danh sách | "Lĩnh vực đổi giọng kể của lời dẫn: cổ tích, đời thường, tin tức, kiến thức, lịch sử, kinh dị, tình cảm, review…" |
| 8 | Chọn *Tin tức / Thời sự*: dòng nhắc phong cách đổi thành chữ cảnh báo màu cam | "Chú ý: lĩnh vực chỉ đổi giọng kể, không đổi kiểu ảnh. Chọn Tin tức mà phong cách ảnh đang là hoạt hình, tool hiện cảnh báo ngay dòng này và gợi ý đổi phong cách ở thẻ ba." |
| 9 | Chọn lại *Cổ tích / Thiếu nhi*, dòng trở về *Phong cách ảnh đang dùng: …* | "Mình chọn lại Cổ tích. Dòng này luôn nhắc phong cách ảnh đang dùng." |

#### Chương 5 · Thẻ 2 · Nhân vật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **Tạo ảnh nhân vật và dùng làm ảnh tham chiếu** (đang tích) | "Ô này bật sẵn. Tool tìm nhân vật trong lời dẫn, vẽ ảnh từng người, rồi đính ảnh đó vào mỗi cảnh có người ấy. Nhờ vậy nhân vật giữ nguyên mặt." |
| 2 | Bỏ tích: ô **Số nhân vật** mờ đi; rê chuột lên nút Bắt đầu, tooltip không còn bước Nhân vật. Tích lại | "Bỏ tích thì tool bỏ qua bước nhân vật, mỗi cảnh vẽ độc lập. Ô Số nhân vật cũng mờ đi. Mình bật lại." |
| 3 | Tích **Vẽ bộ 9 góc thay vì một ảnh chân dung**, rê chuột cho tooltip hiện. Chèn 2 giây ảnh lưới 9 góc mẫu | "Ô vẽ bộ chín góc: mỗi nhân vật được vẽ thành một ảnh lưới chín góc nhìn, trước, nghiêng, sau lưng, cận mặt. Vẫn chỉ tốn một lượt. Hợp với truyện có nhiều cảnh quay nghiêng." |
| 4 | Tích **Giữ bối cảnh cố định (vẽ ảnh nền cho từng địa điểm)**: ô **Số địa điểm** hiện ra, đang ghi *Tự động* | "Giữ bối cảnh cố định: AI liệt kê các địa điểm, mỗi nơi vẽ một ảnh nền không người, rồi đính vào mọi cảnh ở đó. Mỗi địa điểm tốn thêm một lượt. Tích vào thì hiện ô Số địa điểm, để Tự động là AI tự đếm, tối đa tám." |
| 5 | Bấm nút **🎭 Nhân vật & bối cảnh…  (chưa khai — tool tự lo)**: cột phải chuyển sang trang **1. Nhân vật/cảnh** | "Nút Nhân vật và bối cảnh mở trang khai nhân vật ở cột phải. Chữ trên nút cho biết bạn đã khai bao nhiêu. Trang này có video riêng, link ở mô tả." |
| 6 | Ô **Số nhân vật**: bấm mũi tên lên thành 3, rồi về *Tự động* | "Số nhân vật để Tự động là AI tự chốt, không cắt bớt ai. Đặt con số thì nhân vật thừa bị bỏ và log ghi rõ bỏ ai." |
| 7 | Zoom dòng *Chưa có nhân vật* | "Dòng này cho biết bao nhiêu nhân vật đã có ảnh tham chiếu." |

#### Chương 6 · Thẻ 3 · Phân cảnh (Gemini web)

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ô **Mỗi cảnh**: đổi 5 thành 8 giây, dòng ước tính ở thẻ 1 giảm số cảnh; đổi lại 5 | "Mỗi cảnh là độ dài mong muốn của một cảnh, từ hai tới ba mươi giây. Đổi số này thì số cảnh ước tính đổi theo." |
| 2 | Mở ô model cạnh Mỗi cảnh, lướt các dòng Gemini, ChatGPT, OpenRouter | "Ô bên cạnh chọn AI viết kịch bản. Ô này dùng cho cả bước viết lời dẫn, tìm nhân vật và chia cảnh." |
| 3 | Chỉ *Gemini 3.8 Flash* và *Gemini 3.1 Pro (chậm hơn, ít hỏng hơn)* | "Gemini 3.8 Flash nhanh, dùng cho hầu hết video. Kịch bản dài thì chọn 3.1 Pro, chậm hơn nhưng ít hỏng." |
| 4 | Ảnh chụp log phân cảnh: *🔀 Phần 2/4 hỏng trên … — chuyển sang tài khoản khác…* và *↩️ Tài khoản không nhận model đã chọn — gửi lại bằng model mặc định của tài khoản* (email làm mờ) | "Ở bước chia cảnh, phần nào hỏng trên tài khoản này thì tool tự chuyển sang tài khoản khác. Tài khoản gói thường không có model đã chọn thì tool tự dùng model mặc định của tài khoản đó." |
| 5 | Chỉ các dòng *ChatGPT · …*. Cắt sang tab Tài Khoản → 💬 ChatGPT một giây (**làm mờ toàn bộ trang session ChatGPT khi dựng**) | "Các dòng ChatGPT dùng tài khoản ở Tài Khoản, mục ChatGPT. Chọn Tự động theo gói là an toàn nhất." |
| 6 | Chỉ dòng *OpenRouter · …* | "Dòng OpenRouter dùng API key ở tab Cài Đặt, chỉ cho bước chia cảnh. Bước viết lời dẫn vẫn chạy bằng Gemini." |
| 7 | Chọn lại *Gemini 3.8 Flash* | "Mình để Gemini 3.8 Flash." |
| 8 | Mở ô **Phong cách (ảnh)**, rê chuột lên 2 dòng cho tooltip mô tả hiện ra, trong đó có *Người que - Explainer nền màu* hoặc *Hoạt hình đầu tròn - Truyện tranh lịch sử*. Chọn *3D Pixar Animation* | "Phong cách quyết định kiểu ảnh của mọi cảnh. Rê chuột lên từng dòng để xem mô tả. Bản mới có thêm người que nền màu và hoạt hình đầu tròn kiểu truyện tranh lịch sử. Mình chọn 3D Pixar." |
| 9 | Mở ô **Prompt**: *Mặc định hệ thống*, *Kể chuyện cổ tích cho trẻ em*, *Video kiến thức / giảng bài*. Chọn *Kể chuyện cổ tích cho trẻ em* | "Ô Prompt thêm hướng dẫn riêng cho AI khi chia cảnh. Mặc định hệ thống là không thêm gì. Truyện thiếu nhi thì chọn mẫu Kể chuyện cổ tích." |
| 10 | Mở ô **Ngôn ngữ prompt**, để *English* | "Ngôn ngữ prompt là ngôn ngữ câu tả ảnh gửi cho model vẽ. Nên để tiếng Anh." |
| 11 | Gõ vào ô **Bối cảnh**: *khu vườn làng quê Việt Nam* | "Ô Bối cảnh là câu bối cảnh chung, đi vào mọi prompt ảnh. Dùng khi ảnh hay ra sai nơi chốn. Để trống thì AI tự quyết." |
| 12 | Gõ vào ô **Ghi chú cho AI**: *kết thúc có hậu* | "Ghi chú cho AI là lời dặn thêm, dùng ở bước viết lời dẫn và chia cảnh. Không bắt buộc." |

#### Chương 7 · Kho phong cách

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Quản lý** cạnh Phong cách: hộp **Kho phong cách** mở | "Bấm Quản lý để mở kho phong cách." |
| 2 | Bấm một mục trong danh sách trái, form phải hiện **Tên phong cách** và **Mô tả chi tiết** | "Bấm một mục để xem. Mô tả chi tiết được ghép thẳng vào prompt vẽ, nên viết bằng tiếng Anh." |
| 3 | Bấm **Thêm mới**, gõ tên và mô tả; chữ *Có thay đổi chưa lưu* hiện ra; bấm **Lưu mục này** | "Thêm mới để tạo phong cách của bạn. Gõ xong bấm Lưu mục này." |
| 4 | Bấm **Trích xuất từ ảnh / video**, chọn một ảnh mẫu, chờ, form tự điền | "Có ảnh mẫu ưng ý, bấm Trích xuất từ ảnh hoặc video. Gemini đọc phong cách và tự điền tên, mô tả." |
| 5 | Chọn mục vừa tạo, bấm **Xóa**; rê chuột **Khôi phục mục mặc định** | "Nút Xóa xoá mục đang chọn. Lỡ xoá mục mặc định thì bấm Khôi phục mục mặc định, mục bạn tự tạo không bị đụng." |
| 6 | Bấm **Xong**: ô Phong cách ở thẻ 3 đứng ở mục vừa làm | "Bấm Xong, ô Phong cách tự chọn mục bạn vừa làm. Dòng Tùy chỉnh ở cuối ô chọn cũng mở đúng hộp này. Nút Quản lý cạnh ô Prompt mở kho prompt, cách dùng giống hệt." |

#### Chương 8 · Thẻ 4 · Tạo ảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Model ảnh**: Banana 2.1, BananaPro, BananaLite, ImageGen4, 🎭 Muse AI, 💬 GPT Image (ChatGPT) | "Model ảnh chọn ai vẽ. Banana 2.1 là mặc định, tên mới của Banana2. Muse AI và GPT Image dùng tài khoản riêng ở tab Tài Khoản." |
| 2 | Chọn *ImageGen4*: dòng cảnh báo hiện *"ImageGen4" không nhận ảnh tham chiếu nhân vật — đổi sang Banana 2.1 / BananaPro / BananaLite* | "Chọn ImageGen4 thì tool cảnh báo ngay: model này không nhận ảnh tham chiếu, nhân vật sẽ không giữ được mặt. Mình đổi lại Banana 2.1." |
| 3 | Mở ô **Tỉ lệ ảnh**: *Ngang 16:9 · YouTube*, *Dọc 9:16 · TikTok* | "Tỉ lệ ảnh: ngang cho YouTube, dọc cho TikTok. Nhớ chọn khớp với khung hình ở thẻ năm." |
| 4 | Ô **Luồng**: chỉ số 3 | "Luồng ở tab này là tổng số ảnh vẽ cùng lúc, không nhân theo số tài khoản. Ba là vừa. Để cao quá dễ bị Google siết." |
| 5 | Mở ô **Upscale**: Không, 2K, 4K | "Upscale nâng độ phân giải ảnh sau khi vẽ. Chỉ Banana 2.1, BananaPro, BananaLite làm được." |
| 6 | Tích **Gỡ logo Gemini ở góc ảnh**, rê chuột cho tooltip hiện (*Tool kiểm TỪNG ảnh: ảnh có ngôi sao thì gỡ, kể cả khi chỉ tạo lại 1-2 ảnh…*) | "Ô này gỡ ngôi sao Gemini ở góc ảnh. Bản mới kiểm từng ảnh: ảnh có logo thì gỡ, kể cả khi chỉ vẽ lại một ảnh; ảnh không có logo thì giữ nguyên. Tool nhớ lựa chọn này cho lần sau." |
| 7 | Danh sách **Tài khoản xoay**: dòng ✓ màu thường, dòng ✗ chữ đỏ (email làm mờ nếu không phải tài khoản demo) | "Tài khoản xoay là danh sách tài khoản Google. Dấu tích xanh là đã đăng nhập, dấu chéo đỏ là chưa. Tích ở đây cũng là tích ở tab Tài Khoản." |
| 8 | Bấm **Bỏ hết**: dòng tóm tắt đổi thành cảnh báo *Không tài khoản nào đang chọn đã đăng nhập → tạo ảnh sẽ lỗi.* | "Bỏ hết thì dòng dưới báo đỏ ngay: không tài khoản nào dùng được." |
| 9 | Bấm **Chọn hết**: dòng tóm tắt *2/2 tài khoản sẵn sàng đang được xoay.* | "Chọn hết thì tool báo số tài khoản sẵn sàng." |
| 10 | Bấm **Làm mới** | "Vừa đăng nhập thêm tài khoản ở tab Tài Khoản thì bấm Làm mới để danh sách cập nhật." |
| 11 | Ảnh chụp log *🧩 Cảnh N: ảnh bị vẽ thành nhiều ô truyện tranh xếp chồng — vẽ lại (1/2)* | "Ảnh bị model vẽ thành nhiều ô truyện tranh chồng nhau thì tool tự xoá và vẽ lại, tối đa hai lần." |

#### Chương 9 · Thẻ 5 · Video

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Khung hình**, rê chuột lên một dòng cho tooltip số pixel hiện | "Khung hình chọn hướng và độ nét video. 720p render nhanh nhất, 4K nét nhất nhưng lâu và nặng." |
| 2 | Mở ô fps: 24, 25, 30, 60 | "Ô bên cạnh là số khung hình mỗi giây. Ba mươi là đủ cho slideshow." |
| 3 | Chỉ **Zoom mở cảnh** 80 % và **trôi** 85 %. Chèn 3 giây so sánh: zoom 80% với zoom 60%, trôi 85% với trôi 0% | "Zoom mở cảnh là mức zoom lúc cảnh bắt đầu, rồi phóng dần tới một trăm phần trăm. Số càng nhỏ zoom càng mạnh. Trôi là khung hình lia sang trái hoặc sang phải. Bản mới chỉ lia ngang và đã làm mượt, hết giật. Để không là zoom thẳng vào giữa." |
| 4 | Ô âm lượng đang mờ. Bấm **Chọn nhạc…**, chọn `nhac-nen.mp3`: nút hiện tên file, nút **Bỏ** hiện ra, ô âm lượng sáng lên; log báo *Âm thanh: nhac-nen.mp3 (60s). Đặt thời lượng video ≈ 60s để khớp.* | "Bấm Chọn nhạc để thêm nhạc nền hoặc file lời đọc. Chọn xong, log báo độ dài file để bạn đặt thời lượng cho khớp. Nhạc tự lặp cho đủ video và nhỏ dần ở cuối." |
| 5 | Chỉ ô âm lượng 60 % | "Ô này chỉnh âm lượng, mặc định sáu mươi phần trăm." |
| 6 | Bấm **Bỏ**: nút về *Chọn nhạc…*, ô âm lượng mờ lại. Chọn lại file nhạc | "Nút Bỏ để bỏ file. Không có âm thanh thì video im lặng." |
| 7 | Tích **Gắn phụ đề vào video**: ô cỡ chữ sáng lên, đổi 24 thành 32 px | "Gắn phụ đề vào video thì chữ vẽ thẳng vào hình, người xem không tắt được. Tắt đi thì chỉ có file srt riêng. File srt luôn được xuất. Ô bên cạnh là cỡ chữ." |
| 8 | Zoom dòng **Lưu tại: …**, rê chuột cho đường dẫn đầy đủ hiện (làm mờ tên người dùng Windows) | "Dòng Lưu tại là thư mục gốc chứa mọi dự án." |
| 9 | Bấm **Đổi**, chọn thư mục khác, log báo *Nơi lưu mới: …* | "Bấm Đổi để chọn chỗ lưu khác. Tool nhớ lựa chọn này. Dự án đang mở vẫn ở chỗ cũ, chỉ lượt chạy mới vào thư mục mới." |

#### Chương 10 · Thanh chạy & chế độ chạy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở ô **Chế độ chạy**: hai cụm *── Chạy tới hết ──* và *── Chỉ một bước ──* | "Ô Chế độ chạy chia hai cụm. Mẹo nhớ: có chữ ra video là chạy tới hết. Mở đầu bằng chữ Chỉ là làm đúng một bước rồi dừng." |
| 2 | Lần lượt chỉ 5 dòng cụm *Chạy tới hết* | "Từ ý tưởng ra video chạy cả năm bước. Tạo lại nhân vật, tạo lại phân cảnh, tạo lại từ ảnh: chạy lại từ bước đó tới hết. Tạo lại ảnh còn thiếu ra video chỉ vẽ bù cảnh lỗi rồi xuất." |
| 3 | Lần lượt chỉ 6 dòng cụm *Chỉ một bước* | "Cụm Chỉ một bước: chỉ tạo lời dẫn, chỉ tạo nhân vật, chỉ tạo prompt phân cảnh, chỉ tạo lại ảnh, tạo lại ảnh còn thiếu, và chỉ xuất video." |
| 4 | Chọn *Chỉ tạo prompt phân cảnh*, rê chuột lên **Bắt đầu**: tooltip *Chỉ chạy bước "Phân cảnh", rồi dừng* | "Rê chuột lên nút Bắt đầu để xem tool sẽ chạy những bước nào." |
| 5 | Chỉ **Bắt đầu** và **Dừng** (Dừng đang mờ) | "Bắt đầu để chạy. Lúc chạy, nút Dừng sáng lên, bấm là dừng ngay. Ảnh vẽ xong vẫn được giữ." |
| 6 | Chỉ **Dùng folder ảnh có sẵn** (quay ở chương 11) | "Dùng folder ảnh có sẵn gán ảnh của bạn vào các cảnh, mình sẽ thử ở chương sau." |
| 7 | Bấm **Mở dự án**: Explorer mở thư mục Lưu tại | "Mở dự án mở thư mục dự án đang làm. Chưa có dự án thì mở thư mục Lưu tại." |
| 8 | Bấm **Xuất dự án** khi đã mở dự án cũ: hộp lưu file `.lvcproj`, lưu, hộp **Đã xuất** báo số tệp | "Xuất dự án đóng gói cả dự án thành một file đuôi lvcproj, để chép sang máy khác." |
| 9 | Bấm **Nhập dự án**: hộp hỏi *Việc đang dở trên màn hình sẽ bị thay…*, bấm Yes, chọn file `.lvcproj`, hộp **Đã nhập** báo số cảnh | "Nhập dự án mở file lvcproj. Việc trên màn hình bị thay, nhưng dự án cũ vẫn còn trên ổ đĩa." |
| 10 | Rê chuột lên **Xóa dự án** (chữ đỏ), bấm: hộp hỏi *…KHÔNG thể hoàn tác!*, bấm **No** | "Xóa dự án xoá cả thư mục dự án hiện tại. Không hoàn tác được, nên tool hỏi lại. Mình bấm No." |

#### Chương 11 · Bảng phân cảnh & chi tiết cảnh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở dự án đã chạy xong (Nhập dự án hoặc mở lại tool). Chỉ thanh bước *1. Lời dẫn › 2. Nhân vật › …*, nhãn trạng thái, thanh tiến độ | "Bên phải, thanh năm bước tô sáng bước đang chạy. Góc phải là nhãn trạng thái. Thanh tiến độ tính riêng từng bước." |
| 2 | Bấm nút trang **1. Nhân vật/cảnh (3)** rồi **2. Phân cảnh & ảnh (12)**; nhấn Ctrl+1, Ctrl+2 | "Hai nút trang, số trong ngoặc là số dòng. Phím tắt Ctrl một và Ctrl hai." |
| 3 | Rê chuột qua các cột **#**, **Thời gian**, **Lời dẫn**, **Prompt tạo ảnh**, **Ảnh**, **Trạng thái**, 🔍 | "Bảng phân cảnh: số cảnh, thời gian, lời dẫn, prompt tạo ảnh, ảnh nhỏ, trạng thái. Xanh là xong, đỏ là lỗi, rê chuột để đọc lỗi đầy đủ." |
| 4 | Bấm 🔍 ở cảnh 3: hộp **Cảnh 3 / 12** mở | "Bấm kính lúp, hoặc nhấp đúp bất kỳ ô nào, để mở chi tiết cảnh." |
| 5 | Trong hộp: chỉ dòng đầu, khung **ẢNH ĐÃ TẠO**, bấm **Mở file ảnh** (ảnh mở trong Photos), bấm **Mở thư mục** | "Hộp chi tiết có ảnh lớn. Mở file ảnh để xem bằng trình xem ảnh, Mở thư mục để tới thư mục ảnh." |
| 6 | Chỉ **THOẠI**, sửa trong **PROMPT TẠO ẢNH (sửa được)**, bấm **Copy prompt**, rồi **Lưu prompt**; log *Đã sửa prompt cảnh 3* | "Thoại là lời dẫn, chỉ đọc. Khung prompt sửa được. Copy prompt để chép ra ngoài. Lưu prompt để lưu, lần vẽ sau dùng prompt mới." |
| 7 | Chọn ô prompt cảnh 4, nhấn F2, sửa nhanh, Enter | "Muốn sửa nhanh ngay trên dòng thì chọn ô prompt và nhấn F2." |
| 8 | Chuột phải cảnh 3: menu *Xem chi tiết cảnh 3*, *Sửa prompt tại chỗ*, *Đặt lại trạng thái (1 cảnh)*, *Đặt lại trạng thái TẤT CẢ cảnh* | "Chuột phải để mở menu: xem chi tiết, sửa prompt tại chỗ, đặt lại trạng thái." |
| 9 | Bấm *Đặt lại trạng thái (1 cảnh)*: ảnh cảnh 3 biến mất, trạng thái *Chờ tạo ảnh*, ô Chế độ chạy tự nhảy sang *Tạo lại ảnh còn thiếu* | "Đặt lại trạng thái bỏ ảnh của cảnh đó, và tool tự chọn chế độ Tạo lại ảnh còn thiếu. Bấm Bắt đầu là chỉ vẽ lại đúng cảnh này." |
| 10 | Bấm **Bắt đầu**, tua nhanh, ảnh cảnh 3 mới hiện | "Ảnh mới đã thay vào, theo prompt vừa sửa." |
| 11 | Bấm **Dùng folder ảnh có sẵn**, chọn `anh-co-san`: cột Ảnh điền đủ 12 ảnh; log *Đã gán 12 ảnh* | "Có ảnh sẵn thì bấm Dùng folder ảnh có sẵn. Tool gán ảnh theo thứ tự tên file. Gán xong chọn Chỉ xuất video." |
| 12 | Chỉ khung **Log**, bấm **Xóa** ở đầu khung: log trắng | "Khung Log ghi mọi việc tool làm. Dòng dấu chéo đỏ là lỗi. Nút Xóa chỉ xoá chữ trong khung, không ảnh hưởng dự án." |

#### Chương 12 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thẻ 1: **Chế độ** *Từ ý tưởng (AI viết)*, gõ ý tưởng Bao và Mimi, **Thời lượng** 60, Tiếng Việt, *Cổ tích / Thiếu nhi* | "Giờ làm thật. Chọn Từ ý tưởng, gõ ý tưởng, sáu mươi giây, tiếng Việt, cổ tích." |
| 2 | Thẻ 2 để mặc định; thẻ 3: 5 giây, Gemini 3.8 Flash, *3D Pixar Animation*; thẻ 4: Banana 2.1, Ngang 16:9, tích 2 tài khoản; thẻ 5: Ngang · YouTube 1080p, chọn nhạc | "Thẻ hai để mặc định. Thẻ ba chọn 3D Pixar. Thẻ bốn Banana 2.1, khung ngang, tích tài khoản. Thẻ năm chọn 1080p và nhạc nền." |
| 3 | **Chế độ chạy** *Chỉ tạo lời dẫn*, bấm **Bắt đầu**. Log *Dự án mới: …*; tua nhanh; ô Lời dẫn điền đầy chữ; trạng thái *Lời dẫn 150 từ* | "Cách chắc tay: chạy Chỉ tạo lời dẫn trước. Tool tạo thư mục dự án mới, AI viết lời dẫn vào ô." |
| 4 | Sửa vài câu trong ô **Lời dẫn**; dòng ước tính đổi số từ | "Đọc lại và sửa cho ưng." |
| 5 | Đổi **Chế độ** sang *Đã có sẵn truyện*, Chế độ chạy *Từ ý tưởng ra video · chạy cả 5 bước* | "Quan trọng: sửa xong thì đổi sang Đã có sẵn truyện, rồi chọn chạy cả năm bước. Như vậy tool dùng đúng bản bạn sửa, không viết lại." |
| 6 | Bấm **Bắt đầu**. Log *Dùng lời dẫn có sẵn*; thanh bước nhảy *2. Nhân vật*, cột phải tự sang trang **1. Nhân vật/cảnh**, ảnh Bao và Mimi hiện dần (tua nhanh) | "Tool lấy lời dẫn trong ô, tìm nhân vật, vẽ ảnh Bao và Mimi. Cột phải tự sang trang nhân vật cho bạn xem." |
| 7 | Thanh bước *3. Phân cảnh*, cột phải về trang **2. Phân cảnh & ảnh**, bảng 12 cảnh hiện; log *Tiêu đề: …* | "Bước phân cảnh chia mười hai cảnh, mỗi cảnh có lời dẫn và prompt ảnh. Có hai tài khoản thì phần hỏng tự chuyển sang tài khoản kia." |
| 8 | Thanh bước *4. Tạo ảnh*, ảnh từng cảnh hiện dần, trạng thái xanh (tua nhanh) | "Bước tạo ảnh vẽ từng cảnh, có đính ảnh nhân vật làm tham chiếu." |
| 9 | Thanh bước *5. Video*, log *Render 12 cảnh → 1920x1080 @ 30fps…*; hộp **Xong** *Đã xuất video: …* | "Cuối cùng tool ghép video. Xong, hộp thông báo hiện đường dẫn video." |
| 10 | Bấm **Mở dự án**: thư mục có `…_slideshow.mp4`, file `.srt`, thư mục `images`, `characters`, file `scenes.json`. Mở video chạy 5 giây | "Bấm Mở dự án. Trong thư mục có video, file phụ đề, ảnh cảnh, ảnh nhân vật và file phân cảnh." |
| 11 | Đóng tool, mở lại, vào tab: log *Đã mở lại việc dở: 12 cảnh, 2 nhân vật* | "Tab này không có hàng đợi, nhưng tự lưu sau mỗi bước. Tắt tool mở lại, việc dở vẫn còn nguyên." |

#### Chương 13 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chế độ *Từ ý tưởng*, xoá ô ý tưởng, chạy cả 5 bước: hộp **Chưa có ý tưởng** *Nhập ý tưởng để AI viết lời dẫn.* | "Lỗi Chưa có ý tưởng: gõ ý tưởng vào ô ở thẻ một." |
| 2 | Chế độ *Đã có sẵn truyện*, ô Lời dẫn trống: hộp **Chưa có lời dẫn** | "Chưa có lời dẫn: ở chế độ có sẵn truyện, bạn phải dán truyện vào ô Lời dẫn." |
| 3 | Bỏ hết tài khoản, chạy *Chỉ tạo lại ảnh*: hộp **Chưa có tài khoản dùng được** | "Chưa có tài khoản dùng được: tích tài khoản ở thẻ bốn. Chưa đăng nhập thì vào tab Tài Khoản rồi bấm Làm mới." |
| 4 | Chữ trên màn hình: *Gemini không trả về nội dung sau khi thử N tài khoản…* | "Lỗi Gemini không trả về nội dung: tài khoản có thể đang bị Google siết. Chờ ít phút, tích thêm tài khoản, hoặc đổi sang Gemini 3.1 Pro." |
| 5 | Chữ trên màn hình: *Không đọc được cảnh nào hợp lệ từ Gemini (đã thử 2/2 tài khoản: …). Xem các dòng ❌ phía trên để biết lý do…* (email làm mờ) | "Không đọc được cảnh nào từ Gemini: câu báo liệt kê các tài khoản đã thử. Đọc các dòng dấu chéo trong log, thường là tài khoản chưa đăng nhập Gemini. Kiểm tra tài khoản đó rồi chạy lại Chỉ tạo prompt phân cảnh." |
| 6 | Chạy *Tạo lại ảnh còn thiếu* khi mọi cảnh đã có ảnh: hộp **Không có cảnh nào thiếu ảnh** | "Không có cảnh nào thiếu ảnh: muốn vẽ lại cảnh nào, chuột phải chọn Đặt lại trạng thái." |
| 7 | Chữ trên màn hình: hộp **Không tạo được ảnh** *Tất cả cảnh đều lỗi. Xem log để biết lý do.* | "Không tạo được ảnh: mọi cảnh đều lỗi. Đọc log, thường do tài khoản hết phiên hoặc hết lượt." |
| 8 | Chữ trên màn hình: log *Không tạo được ảnh nhân vật nào — các cảnh sẽ tạo không có ảnh tham chiếu* | "Nếu log báo không tạo được ảnh nhân vật nào, kiểm tra model ảnh. ImageGen4 không nhận ảnh tham chiếu." |
| 9 | Màn kết: logo + địa chỉ web | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V17 · `cast-page` · Nhân vật & bối cảnh: giữ nhân vật nhất quán

- **Trang web**: Làm video → Nhân vật & bối cảnh
- **Độ dài**: khoảng 11–13 phút (chia 12 chương)
- **Chuẩn bị**:
  - Tool bản **1.1.68**, đã đăng nhập ít nhất 1 tài khoản Google demo. Model ảnh để **Banana 2.1**, phong cách **3D Pixar Animation**, ô **Vẽ bộ 9 góc thay vì một ảnh chân dung** đang tích.
  - Tab Kịch Bản → Video đã có lời dẫn (chạy *Chỉ tạo lời dẫn* từ trước) với truyện có 3 nhân vật: hai con vật (**Bao** – chú chó, **Mimi** – cô mèo) và một người (**Bà Tư**), 2 địa điểm (*khu vườn*, *căn bếp*).
  - Ảnh `Mimi.png` (trùng tên nhân vật trong truyện), thêm 2 ảnh bối cảnh `khu vuon.png`, `can bep.png` để thử thêm nhiều ảnh.
  - Kho nhân vật trống lúc bắt đầu (để quay cảnh lưu vào kho rồi lấy ra).
  - Một dự án ở tab Phụ đề/âm thanh → Video đã tách sub (chỉ quay 1 cảnh cho thấy trang này cũng có ở đó).
  - **Làm mờ khi dựng**: email tài khoản (nếu không phải demo) và tên người dùng Windows trong đường dẫn thư mục ảnh.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Chuẩn bị · 00:40 Mở trang · 01:30 Phân tích nhân vật · 02:30 Bảng & thao tác chuột · 03:40 Hộp sửa một dòng · 04:50 Gắn ảnh của bạn · 06:00 Tạo ảnh, đặt lại, xoá · 07:20 Menu chuột phải · 08:10 Kho nhân vật · 09:30 Làm thật từ đầu đến cuối · 11:30 Lỗi hay gặp (ước lượng)

#### Chương 1 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | 3 cảnh liền nhau có cùng chú chó Bao, cùng mặt, cùng vòng cổ; rồi 2 cảnh cùng căn bếp | "Ba cảnh khác nhau, chú chó Bao vẫn đúng một khuôn mặt. Căn bếp cũng đúng là một căn bếp. Bí quyết nằm ở trang Nhân vật và bối cảnh." |

#### Chương 2 · Chuẩn bị

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab Kịch Bản → Video, ô Lời dẫn đã có truyện | "Bạn cần có nội dung trước. Ở tab Kịch Bản ra Video là lời dẫn. Ở tab Phụ đề ra Video là phụ đề đã tách." |
| 2 | Thư mục có `Mimi.png`, `khu vuon.png`, `can bep.png` | "Có ảnh nhân vật sẵn thì đặt tên file đúng tên nhân vật, tool sẽ tự khớp." |

#### Chương 3 · Mở trang

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cột phải, bấm nút trang **1. Nhân vật/cảnh**: trang mở, dòng tóm tắt *— chưa có ai. Bấm "✨ Phân tích nhân vật" hoặc "➕ Thêm".* | "Cách một: bấm nút trang Nhân vật cảnh ở trên cùng khung bên phải. Bảng đang trống." |
| 2 | Bấm **2. Phân cảnh & ảnh**, rồi nhấn Ctrl+1: quay về trang nhân vật | "Cách hai: nhấn Ctrl một. Ctrl hai để về bảng phân cảnh." |
| 3 | Thẻ **2 · Nhân vật** cột trái, bấm **🎭 Nhân vật & bối cảnh…  (chưa khai — tool tự lo)** | "Cách ba, ở tab Kịch Bản: nút Nhân vật và bối cảnh trong thẻ hai." |
| 4 | Cắt sang tab Phụ đề/âm thanh → Video, bấm **1. Nhân vật/cảnh**: cùng một trang | "Trang này có ở cả tab Phụ đề ra Video, cách dùng y hệt." |
| 5 | Quay về tab Kịch Bản. Rê chuột lần lượt qua 7 nút màu trên hàng nút | "Hàng nút gồm: Phân tích nhân vật, Tạo ảnh, Thêm, Kho nhân vật, Đặt lại, Xóa, và bên phải là Tạo kịch bản với nhân vật. Mình đi từng nút." |

#### Chương 4 · Phân tích nhân vật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **✨ Phân tích nhân vật**. Log *Phân tích nhân vật & bối cảnh…*; tua nhanh | "Bấm Phân tích nhân vật. AI đọc lời dẫn và lập dàn nhân vật, bối cảnh. Bước này không tốn lượt tạo ảnh." |
| 2 | Bảng hiện NV01 Bao, NV02 Mimi, NV03 Bà Tư, BC01 khu vườn, BC02 căn bếp; tóm tắt *— 3 nhân vật · 2 bối cảnh · 0/5 có ảnh*; nút trang thành **1. Nhân vật/cảnh (5)**; log *Dàn hiện có 3 nhân vật, 2 bối cảnh…* | "Xong, bảng có ba nhân vật và hai bối cảnh. Dòng tóm tắt và nút trang cập nhật số dòng." |
| 3 | Chữ chú thích | "AI dùng model viết kịch bản đang chọn, và giới hạn ở ô Số nhân vật, Số địa điểm của tab. Tối đa mười hai nhân vật, tám bối cảnh. Tên bạn đã đặt thì AI giữ nguyên." |

#### Chương 5 · Bảng & thao tác chuột

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột qua cột **ID** (NV01, BC01) | "Cột ID: NV là nhân vật, BC là bối cảnh." |
| 2 | Cột **Tên**, **Loại** (*🧍 Nhân vật*, *🏞️ Bối cảnh*) | "Tên là tên gọi trong kịch bản, AI sẽ gọi đúng tên này. Loại là nhân vật hay bối cảnh." |
| 3 | Cột **Mô tả (dùng để vẽ ảnh)**, rê chuột cho mô tả đầy đủ hiện | "Mô tả là thứ AI dùng để vẽ. Tả càng rõ, ảnh càng đúng." |
| 4 | Cột **Ảnh** đang *—*, cột **Trạng thái** *⏳ Chưa có ảnh* | "Cột Ảnh và Trạng thái cho biết dòng nào đã có ảnh." |
| 5 | Giữ Ctrl bấm 2 dòng: cả hai được chọn | "Giữ Ctrl hoặc Shift để chọn nhiều dòng." |

#### Chương 6 · Hộp sửa một dòng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhấp đúp dòng Bao: hộp **✏️ Sửa 🧍 Nhân vật** mở | "Nhấp đúp một dòng để mở hộp sửa." |
| 2 | Chỉ ô **Tên**, ô **Loại** | "Ô Tên và ô Loại. Đổi loại thì dòng chuyển sang nhóm kia." |
| 3 | Sửa **Mô tả**, gõ mở đầu *"Một chú chó lông vàng, vòng cổ đỏ…"* | "Nhân vật là con vật hay đồ vật thì mở đầu mô tả bằng việc nó là gì: một chú chó. Như vậy tool vẽ đúng chó, không biến thành người." |
| 4 | Chỉ khung xem trước *Chưa có ảnh (tool sẽ vẽ)*, nút **🖼️ Chọn ảnh…**, **Bỏ ảnh** | "Bên phải là khung ảnh. Chọn ảnh để gắn ảnh của bạn, Bỏ ảnh để tool tự vẽ." |
| 5 | Bấm **Lưu**: bảng cập nhật mô tả | "Bấm Lưu. Huỷ là đóng không lưu." |
| 6 | Nhấp đúp dòng Mimi, đổi tên thành *Bao*, bấm Lưu: hộp **Trùng tên**. Bấm OK, đổi lại *Mimi*, bấm Huỷ | "Đặt trùng tên với dòng khác cùng loại, tool báo Trùng tên." |

#### Chương 7 · Gắn ảnh của bạn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Kéo `Mimi.png` từ Explorer thả lên dòng Mimi: ảnh hiện, trạng thái *📌 Ảnh của bạn*; log *"Mimi" dùng ảnh Mimi.png* và *☑️ Đã bật …* | "Kéo thả một ảnh lên một dòng, dòng đó dùng ảnh ấy. Trạng thái là Ảnh của bạn: tool dùng thẳng, không vẽ lại, không tốn lượt. Tool cũng tự bật ô dùng ảnh tham chiếu." |
| 2 | Bấm vào ô **Ảnh** của Mimi: cửa sổ xem ảnh lớn; bấm vào ảnh để đóng | "Bấm vào ảnh nhỏ để xem to. Bấm vào đâu trong cửa sổ là đóng." |
| 3 | Bấm **➕ Thêm**: menu *🧍 Thêm nhân vật…*, *🏞️ Thêm bối cảnh…*, *🖼️ Thêm nhiều ảnh nhân vật…*, *🖼️ Thêm nhiều ảnh bối cảnh…* | "Nút Thêm có bốn mục." |
| 4 | Bấm *🖼️ Thêm nhiều ảnh bối cảnh…*, chọn `khu vuon.png` và `can bep.png`: log *Đã thêm 2 ảnh vào dàn…*; hai dòng BC01 khu vườn, BC02 căn bếp nhận ảnh, trạng thái *📌 Ảnh của bạn* | "Thêm nhiều ảnh: chọn nhiều file một lúc, tên lấy theo tên file. Tên file không dấu vẫn khớp được tên có dấu, nên ảnh gắn đúng vào dòng khu vườn và căn bếp. Tên chưa có trong bảng thì thành dòng mới." |
| 5 | Bấm *🧍 Thêm nhân vật…*: hộp **➕ Thêm nhân vật**; bấm **🖼️ Chọn ảnh…** khi ô Tên trống: tên tự điền theo file; bấm Huỷ | "Thêm nhân vật mở hộp thêm. Ô tên trống mà chọn ảnh thì tool lấy tên file điền vào." |
| 6 | Chữ chú thích: kéo nhiều ảnh lên một dòng = thêm dòng mới cùng loại; kéo ra vùng trống = nhân vật mới | "Kéo nhiều ảnh lên một dòng thì mỗi ảnh thành dòng mới cùng loại. Kéo ra vùng trống thì thành nhân vật mới." |

#### Chương 8 · Tạo ảnh, đặt lại, xoá

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải vùng trống → *🧍 Thêm nhân vật…*, gõ tên *Thử*, **Lưu**. Chọn dòng *Thử*, bấm **🗑️ Xóa**: hộp **Xoá khỏi dự án**, Yes; dòng biến mất; log *Đã xoá khỏi dàn: Thử* | "Chọn dòng rồi bấm Xóa để xoá khỏi dự án. Tool hỏi lại trước. Kho nhân vật không bị ảnh hưởng." |
| 2 | Bấm vùng trống bỏ chọn, bấm **🗑️ Xóa**: hộp **Chưa chọn dòng nào** | "Chưa chọn dòng mà bấm Xóa thì tool nhắc chọn trước." |
| 3 | Bỏ chọn mọi dòng, bấm **🎨 Tạo ảnh**: dòng Bao và Bà Tư chuyển *⚡ Đang tạo…* rồi *✅ Đã có ảnh* (tua nhanh); Mimi và hai bối cảnh giữ nguyên *📌 Ảnh của bạn* | "Không chọn dòng nào, Tạo ảnh vẽ mọi dòng còn thiếu. Mimi và hai bối cảnh đã có ảnh nên không vẽ lại. Mỗi ảnh tốn một lượt." |
| 4 | Bấm vào ảnh Bao: ảnh lưới 9 góc | "Vì ô vẽ bộ chín góc đang bật, Bao được vẽ thành lưới chín góc nhìn." |
| 5 | Bấm **🎨 Tạo ảnh** lần nữa khi mọi dòng đã có ảnh: hộp **Mọi dòng đã có ảnh** | "Mọi dòng có ảnh rồi thì tool báo. Muốn vẽ lại dòng nào, chọn dòng đó rồi bấm Tạo ảnh." |
| 6 | Chọn dòng Bà Tư, bấm **🔄 Đặt lại**: ảnh biến mất, trạng thái *⏳ Chưa có ảnh*; log *Đã bỏ ảnh của 1 dòng…* | "Đặt lại bỏ ảnh dòng đang chọn để vẽ lại. File trên ổ đĩa vẫn giữ. Không chọn dòng nào thì tool hỏi đặt lại toàn bộ." |
| 7 | Chọn dòng Mimi, bấm **🎨 Tạo ảnh**: hộp **Vẽ đè ảnh của bạn?**, bấm No | "Vẽ lại dòng đang dùng ảnh của bạn, tool hỏi trước để bạn không mất ảnh." |

#### Chương 9 · Menu chuột phải

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải dòng Bao: menu *✏️ Sửa…*, *🖼️ Chọn ảnh của bạn…*, *🔍 Xem ảnh*, *📂 Mở thư mục ảnh*, *🎨 Vẽ (lại) ảnh dòng này*, *🗃️ Lưu vào kho*, *🧹 Bỏ ảnh (để vẽ lại)*, *🗑️ Xóa* | "Chuột phải một dòng có đủ các việc: sửa, chọn ảnh của bạn, xem ảnh, mở thư mục ảnh, vẽ lại, lưu vào kho, bỏ ảnh, xoá." |
| 2 | Bấm *📂 Mở thư mục ảnh*: Explorer mở thư mục ảnh (làm mờ tên người dùng Windows) | "Mở thư mục ảnh để tới chỗ lưu ảnh nhân vật." |
| 3 | Chuột phải dòng Bà Tư, bấm *🎨 Vẽ (lại) ảnh dòng này*: trạng thái *⚡ Đang tạo…* rồi *✅ Đã có ảnh* | "Vẽ lại ảnh dòng này để vẽ riêng một dòng." |
| 4 | Chọn 2 dòng, chuột phải: menu *🎨 Vẽ (lại) ảnh 2 dòng đã chọn*, *🗃️ Lưu vào kho (2 dòng)*, *🧹 Bỏ ảnh (để vẽ lại)*, *🗑️ Xóa 2 dòng* | "Chọn nhiều dòng thì menu áp cho cả nhóm." |
| 5 | Chuột phải vùng trống dưới bảng: *🧍 Thêm nhân vật…*, *🏞️ Thêm bối cảnh…* | "Chuột phải vùng trống để thêm nhanh." |
| 6 | Chuột phải dòng Bao → *🗃️ Lưu vào kho*; log *Đã lưu vào kho: Bao* | "Ưng nhân vật nào thì Lưu vào kho để dùng lại ở dự án khác." |

#### Chương 10 · Kho nhân vật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🗃️ Kho nhân vật**: hộp **🗃️ Kho nhân vật & bối cảnh**, có dòng Bao, *1 / 1 mục trong kho* | "Bấm Kho nhân vật. Kho dùng chung mọi dự án, mọi tab." |
| 2 | Mở ô lọc *Tất cả / 🧍 Nhân vật / 🏞️ Bối cảnh*; gõ *Bao* vào ô **🔍 Tìm theo tên hoặc mô tả…** | "Lọc theo loại, hoặc gõ để tìm theo tên, mô tả." |
| 3 | Bấm **➕ Thêm vào kho…**: hộp **➕ Thêm vào kho**; Huỷ | "Thêm vào kho để thêm thẳng một mục mới." |
| 4 | Nhấp đúp dòng Bao: hộp **✏️ Sửa mục trong kho**; Huỷ | "Nhấp đúp để sửa mục trong kho." |
| 5 | Chỉ **🗑️ Xoá khỏi kho** (không bấm) | "Xoá khỏi kho xoá các mục đã tích, kể cả ảnh trong kho. Dự án đã dùng vẫn giữ nguyên." |
| 6 | Đóng hộp. Ở bảng dự án xoá dòng Bao. Mở lại kho, tích ô đầu dòng Bao, bấm **✅ Đưa vào dự án**: Bao về lại bảng với ảnh, trạng thái *📌 Ảnh của bạn*; log *Lấy từ kho: Bao* | "Dự án sau, mở kho, tích mục cần dùng và bấm Đưa vào dự án. Có ảnh sẵn nên không tốn lượt vẽ. Kho giữ bản sao ảnh, xoá dự án cũ vẫn không mất." |

#### Chương 11 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Dự án mới có lời dẫn. Trang **1. Nhân vật/cảnh**: **✨ Phân tích nhân vật** → bảng 3 nhân vật, 2 bối cảnh | "Làm trọn một lượt. Phân tích nhân vật." |
| 2 | Kho → tích Bao → **✅ Đưa vào dự án**; kéo `Mimi.png` lên dòng Mimi | "Lấy Bao từ kho, kéo ảnh Mimi vào." |
| 3 | Nhấp đúp Bà Tư, sửa mô tả rõ hơn, Lưu; bấm **🎨 Tạo ảnh**: chỉ Bà Tư và 2 bối cảnh được vẽ (tua nhanh) | "Sửa mô tả Bà Tư, bấm Tạo ảnh. Tool chỉ vẽ những dòng còn thiếu." |
| 4 | Bấm **▶ Tạo kịch bản với nhân vật**: cột phải sang trang **2. Phân cảnh & ảnh**, bảng cảnh hiện (tua nhanh) | "Bấm Tạo kịch bản với nhân vật. AI chia cảnh bằng đúng dàn này, gọi đúng tên. Ở tab Kịch Bản, nút này chỉ chạy bước phân cảnh rồi dừng." |
| 5 | Chọn **Chế độ chạy** *Tạo lại từ ảnh tới video*, bấm **Bắt đầu**; ảnh cảnh hiện dần, có Bao, Mimi đúng mặt (tua nhanh) | "Chọn Tạo lại từ ảnh tới video và bấm Bắt đầu để vẽ cảnh và xuất video." |
| 6 | Mở video, dừng ở 3 cảnh có Bao | "Bao, Mimi và căn bếp giữ nguyên ở mọi cảnh." |
| 7 | Chữ chú thích *Model ảnh phải nhận ảnh tham chiếu: Banana 2.1, BananaPro, BananaLite, Muse AI, GPT Image. ImageGen4 thì không.* | "Lưu ý: model ảnh phải nhận ảnh tham chiếu. ImageGen4 thì không nhận." |
| 8 | (Quay trên tab Phụ đề/âm thanh → Video) Chỉ ô **🌐 Lấy proxy ngẫu nhiên từ kho** ở thẻ 3 | "Ở tab Phụ đề, âm thanh ra Video, nếu bật ô Lấy proxy từ kho thì ảnh nhân vật và bối cảnh vẽ từ trang này cũng đi qua proxy như ảnh cảnh." |

#### Chương 12 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Dự án mới chưa có lời dẫn, bấm **✨ Phân tích nhân vật**: hộp **Chưa có nội dung** | "Chưa có nội dung: viết hoặc dán lời dẫn trước, ở tab Phụ đề thì tách sub trước. Hoặc tự thêm bằng nút Thêm." |
| 2 | Đổi **Model ảnh** sang ImageGen4, bấm **🎨 Tạo ảnh**: hộp **Model này không dùng được ảnh tham chiếu** (*…Đổi sang Banana 2.1 / BananaPro / BananaLite, Muse hoặc GPT Image rồi bấm lại.*) | "Model này không dùng được ảnh tham chiếu: đổi model ảnh sang Banana 2.1, BananaPro, BananaLite, Muse hoặc GPT Image rồi bấm lại." |
| 3 | Bỏ tích mọi tài khoản ở **Tài khoản xoay**, bấm **🎨 Tạo ảnh**: hộp **Chưa có tài khoản dùng được** | "Chưa có tài khoản dùng được: tích một tài khoản đã đăng nhập ở thẻ Tạo ảnh." |
| 4 | Chữ trên màn hình: hộp **Không phân tích được nhân vật** | "Không phân tích được nhân vật: AI trả về nội dung không đọc được. Bấm lại, hoặc đổi model viết kịch bản." |
| 5 | Chữ chú thích: *Bản 1.1.65–1.1.66: tab Kịch Bản → Video bấm 🎨 Tạo ảnh không có gì xảy ra → cập nhật lên 1.1.67*. | "Nếu bạn còn dùng bản một chấm một chấm sáu lăm hoặc sáu sáu, nút Tạo ảnh ở trang này của tab Kịch Bản bấm không chạy. Lỗi đã sửa ở bản một chấm một chấm sáu bảy, chỉ cần cập nhật." |
| 6 | Màn kết: logo + địa chỉ web | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V18 · `auto-cap` · Auto Cap: ghép dự án CapCut

- **Trang web**: Công cụ → Auto Cap
- **Độ dài**: khoảng 11–13 phút (chia chương)
- **Chuẩn bị**:
  - Bản LVC Image Gen 1.1.68. CapCut đã cài và đã mở ít nhất một dự án (để tool tự tìm thư mục draft).
  - Thư mục `D:\demo_autocap\canh\` gồm `001.png` … `010.png` và một clip có tiếng `005_clip.mp4` (~6 giây) — đặt tên theo thứ tự kịch bản.
  - Thư mục thứ hai `D:\demo_autocap\canh_ket\` gồm `011.png`, `012.png`.
  - File lời đọc `D:\demo_autocap\loi_doc.mp3` (~70 giây) và phụ đề cùng nội dung `loi_doc.srt`.
  - Thư mục `D:\demo_autocap\audio_tung_canh\` gồm `01.mp3` + `01.srt`, `02.mp3` + `02.srt` (để demo chế độ thư mục audio).
  - Thư mục nhạc `D:\demo_autocap\nhac\` có 2 bài `.mp3`; file `logo.png` nền trong suốt.
  - Một thư mục rỗng `D:\demo_autocap\rong\` và một clip dài ~90 giây `clip_dai.mp4` (để quay chương lỗi).
  - Nơi lưu MP4: `D:\demo_autocap\xuat\`.
  - Trang không có khoá hay mật khẩu nào, không cần làm mờ. Nếu đường dẫn hiện tên người dùng Windows thật, làm mờ phần đó.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Chuẩn bị file · 00:50 Khung Nguồn dữ liệu · 03:10 Khung Tùy chọn · 06:00 Khung Đầu ra · 07:20 Nút chạy & nhật ký · 08:00 Làm thật từ đầu đến cuối · 10:30 Lỗi hay gặp · 12:20 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | CapCut đang mở dự án `Demo_tap01`: timeline có ảnh zoom nhẹ, hoà tan, phụ đề trắng viền đen, nhạc nền, logo góc phải trên. Phát 5 giây. | "Từ một thư mục ảnh, một file lời đọc và một file phụ đề, Auto Cap dựng sẵn dự án CapCut như thế này chỉ trong vài giây. Hoặc xuất thẳng ra MP4 mà không cần mở CapCut." |

#### Chương 1 · Chuẩn bị file

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 2 | File Explorer mở `D:\demo_autocap\canh\`, khoanh tên `001.png`, `002.png`, `005_clip.mp4`. | "Đầu tiên là đặt tên file. Ảnh và clip trộn chung một dãy và sắp theo tên. Đặt 001, 002, 003 là ra đúng thứ tự kịch bản. Clip cũng xen vào đúng chỗ theo tên." |
| 3 | Chú thích chữ: "Ảnh: jpg jpeg png webp bmp · Video: mp4 mov mkv avi webm m4v · Tiếng: wav mp3 m4a aac flac ogg". | "Đây là các định dạng tool nhận. Lưu ý tool không đọc thư mục con, file phải nằm ngay trong thư mục bạn chọn." |
| 4 | Thanh bên trái tool, bấm **✂️ Auto Cap**. Trang hiện ba khung. | "Mở tool, bấm Auto Cap ở thanh bên trái. Trang có ba khung: Nguồn dữ liệu, Tùy chọn và Đầu ra. Mình đi lần lượt từng ô." |

#### Chương 2 · Khung 📁 Nguồn dữ liệu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 5 | Chỉ ô **Thư mục ảnh / video**, bấm <kbd>📂</kbd> → hộp chọn thư mục → chọn `canh`. Ô hiện đường dẫn. | "Ô Thư mục ảnh hoặc video. Bấm nút thư mục bên cạnh để chọn, hoặc dán đường dẫn vào cũng được. Ô này bắt buộc." |
| 6 | Bấm <kbd>➕ Thêm thư mục</kbd> → hiện dòng thứ hai → chọn `canh_ket`. | "Cảnh nằm ở nhiều thư mục thì bấm Thêm thư mục. Tool đi hết thư mục thứ nhất rồi mới sang thư mục thứ hai, nên thứ tự dòng là thứ tự cảnh." |
| 7 | Bấm <kbd>🗑</kbd> ở dòng thứ hai → dòng biến mất. Bấm <kbd>🗑</kbd> ở dòng còn lại → dòng không mất, chỉ trống. Chọn lại `canh`, rồi thêm lại `canh_ket`. | "Nút thùng rác bỏ một dòng. Dòng cuối cùng thì không mất hẳn, chỉ được làm trống, để lúc nào cũng còn chỗ chọn thư mục." |
| 8 | Chỉ dòng chữ xám dưới nút: "Ảnh và clip trộn chung một dãy, sắp theo tên…". | "Dòng nhắc này nói đúng điều vừa nãy: clip giữ nguyên độ dài gốc và không bị zoom." |
| 9 | Mở combo **Chia thời lượng theo**: hiện **Độ dài audio** và **Độ dài clip có sẵn**. Rê chuột cho tooltip hiện. | "Chia thời lượng theo. Chọn Độ dài audio thì video dài đúng bằng file tiếng, clip giữ độ dài gốc, ảnh chia nhau phần còn lại. Chọn Độ dài clip có sẵn thì video dài bằng tổng các clip cộng mỗi ảnh năm giây, dùng khi clip đã có sẵn lời thoại. Mặc định là Độ dài audio." |
| 10 | Chỉ ô **Dùng tiếng có sẵn trong clip** (đang tích). | "Dùng tiếng có sẵn trong clip: giữ tiếng gốc của clip, đặt đúng chỗ của nó. Bật thì phần hạ nhạc cũng nghe được khoảng lặng trong clip. Muốn clip câm thì bỏ tích." |
| 11 | Tích **Chọn cả thư mục audio** → nhãn đổi thành **Thư mục audio**, ô **File SRT** mờ đi và nhãn thành **File SRT (lấy .srt cùng tên)**. Chọn `audio_tung_canh`. Mở Explorer cho thấy `01.mp3` cạnh `01.srt`. | "Lời đọc chia nhiều file thì tích Chọn cả thư mục audio. Tool nối các file theo thứ tự tên. Mỗi file kèm một file srt cùng tên, tool tự dời phụ đề về đúng chỗ. Lúc này ô File SRT bị khoá vì phụ đề lấy theo từng file." |
| 12 | Bỏ tích **Chọn cả thư mục audio** → nhãn về **File tiếng**, ô trống. Bấm <kbd>📂</kbd> → chọn `loi_doc.mp3`. | "Quay lại một file tiếng. Chọn file lời đọc. Ô này để trống vẫn chạy được, khi đó mỗi ảnh dài năm giây." |
| 13 | Ô **File SRT**, bấm <kbd>📂</kbd> → chọn `loi_doc.srt`. | "File SRT là phụ đề, không bắt buộc. Có thì tool nạp thành chữ trắng viền đen ở phía dưới khung hình." |

#### Chương 3 · Khung ⚙️ Tùy chọn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 14 | Gõ `Demo_tap01` vào **Tên dự án \***. | "Tên dự án, bắt buộc. Đây là tên hiện trong CapCut. Tool tự bỏ dấu, bỏ emoji và cắt còn tối đa sáu mươi ký tự." |
| 15 | Chú thích đỏ: "Trùng tên = thay dự án cũ". | "Lưu ý: nếu đã có dự án cùng tên, dự án cũ sẽ bị thay bằng bản mới. Muốn giữ bản cũ thì đặt tên khác, ví dụ thêm số tập." |
| 16 | Mở combo **Độ phân giải**: 5 lựa chọn. Chọn lại **1920 × 1080 · Ngang**. | "Độ phân giải có ngang Full HD, dọc cho Shorts và TikTok, vuông, ngang 2K và 4K. Video luôn ba mươi khung hình một giây." |
| 17 | Chỉ **Chuyển động ảnh (Ken Burns)** (tích), rê chuột cho tooltip. | "Chuyển động ảnh: ảnh tĩnh tự zoom và lia nhẹ, đổi luân phiên bốn kiểu. Clip video thì không bị zoom." |
| 18 | Bỏ tích **Chuyển cảnh hoà tan** → ô **Dài** và **Kiểu** mờ đi. Tích lại → sáng lên. | "Chuyển cảnh hoà tan: hai cảnh hoà vào nhau thay vì cắt thẳng. Tắt đi thì hai ô bên dưới bị khoá." |
| 19 | Ô **Dài**: bấm mũi tên lên vài lần (1,0 → 1,3 giây) rồi trả về 1,0. | "Dài là thời gian mỗi lần hoà tan, từ 0,2 đến 5 giây, mặc định một giây." |
| 20 | Mở combo **Kiểu**: **2 track + alpha · an toàn** và **Transition của CapCut**. Rê chuột cho tooltip. | "Kiểu hoà tan. Hai track cộng alpha là cách an toàn: không dùng hiệu ứng nào của CapCut nên không bao giờ thiếu hiệu ứng, độ dài khớp tiếng tuyệt đối. Transition của CapCut thì gắn hiệu ứng có sẵn, mở CapCut đổi kiểu được, nhưng phụ thuộc máy bạn có hiệu ứng đó không. Không chắc thì để an toàn." |
| 21 | Chỉ dòng nhắc "Cách "2 track + alpha" đòi mỗi ảnh dài ít nhất gấp đôi…". | "Cách an toàn đòi mỗi ảnh dài ít nhất gấp đôi thời gian hoà tan. Sai thì tool báo rõ, không dựng ra bản hỏng." |
| 22 | Ô **Logo**, bấm <kbd>📂</kbd> → chọn `logo.png`. | "Logo: chọn một file ảnh, tool gắn ở góc phải trên suốt video. Nên dùng PNG nền trong suốt." |
| 23 | Ô **Thư mục nhạc nền**, bấm <kbd>📂</kbd> → chọn `nhac`. | "Thư mục nhạc nền: các bài nối theo thứ tự tên, lặp lại cho đủ độ dài video, đầu và cuối có fade hai giây." |
| 24 | Chỉ **Tự hạ nhạc khi có tiếng** (tích), rê chuột cho tooltip. | "Tự hạ nhạc khi có tiếng: tool dò khoảng lặng thật trong giọng đọc. Có lời thì nhạc nhỏ, im thì nhạc to lên, có dốc lên xuống cho mượt." |
| 25 | Chỉ ô **Nhạc khi có tiếng** = 0,15 và **Nhạc khi im** = 0,55. Bỏ tích **Tự hạ nhạc khi có tiếng** → ô **Nhạc khi im** mờ. Tích lại. | "Hai ô âm lượng, từ 0 là tắt đến 1 là to nhất. Nhạc khi có tiếng mặc định 0,15, nhạc khi im 0,55. Tắt tự hạ nhạc thì nhạc giữ một mức là ô thứ nhất." |

#### Chương 4 · Khung 🎞 Đầu ra

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 26 | Chỉ ô **Draft CapCut \*** đã có sẵn đường dẫn, và dòng **✅ Đã tự tìm thấy thư mục draft của CapCut.** | "Draft CapCut là thư mục bản nháp của CapCut. Tool tự dò, thấy dấu tích xanh là đúng. Chọn sai thư mục thì CapCut sẽ không thấy dự án." |
| 27 | Ảnh chụp sẵn trên máy chưa mở CapCut: dòng **⚠️ Chưa thấy thư mục draft…** | "Nếu thấy dòng cảnh báo vàng này, máy chưa cài CapCut hoặc chưa từng mở dự án nào. Mở CapCut, tạo thử một dự án trống rồi mở lại tool." |
| 28 | Ô **File MP4 xuất ra**, bấm <kbd>📂</kbd> → hộp lưu file → vào `xuat`, gõ `demo_tap01.mp4` → Save. | "File MP4 xuất ra: chọn chỗ lưu và đặt tên file. Chỉ cần khi bạn bấm Kết xuất MP4." |
| 29 | Mở combo **Chất lượng**: **Cao · chậm hơn**, **Vừa · cân bằng**, **Nhanh · file to hơn**. Để **Vừa**. | "Chất lượng chỉ ảnh hưởng file MP4. Cao thì chậm hơn, Nhanh thì file to hơn, mặc định là Vừa. Máy có card NVIDIA thì tool tự dùng card cho nhanh." |
| 30 | Chỉ **Nung phụ đề vào hình (khi xuất MP4)** (tích), rê chuột cho tooltip. | "Nung phụ đề vào hình: chữ in cứng vào video MP4, sau không sửa được. Muốn sửa phụ đề thì dùng đường dự án CapCut. Bỏ tích thì MP4 không có phụ đề." |

#### Chương 5 · Nút chạy và nhật ký

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 31 | Chỉ <kbd>⚡ Tạo dự án CapCut</kbd> và <kbd>🎞 Kết xuất MP4</kbd>, chữ **Sẵn sàng** bên phải, ô nhật ký "Nhật ký sẽ hiện ở đây…". | "Dưới cùng là hai nút chạy. Tạo dự án CapCut dựng bản nháp trong vài giây, mở ra sửa tiếp được. Kết xuất MP4 thì ra luôn file video, lâu hơn. Bên phải là chữ trạng thái, bên dưới là nhật ký từng bước." |
| 32 | Chú thích: "Tool nhớ cài đặt sau mỗi lần tạo dự án thành công". | "Mỗi lần tạo dự án thành công, tool nhớ hết các ô để lần sau mở lại là có sẵn. Riêng nơi lưu MP4, chất lượng và nung phụ đề thì không nhớ." |

#### Chương 6 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 33 | Lướt lại form đã điền: 2 thư mục, `loi_doc.mp3`, `loi_doc.srt`, tên `Demo_tap01`, logo, nhạc. | "Giờ chạy thật. Mình đã có hai thư mục cảnh, file lời đọc, phụ đề, logo và nhạc nền." |
| 34 | Bấm <kbd>⚡ Tạo dự án CapCut</kbd>. Chữ trạng thái **Đang dựng bản nháp…**, hai nút mờ. Nhật ký chạy: "🎞 13 nguồn…", "🔊 1 file tiếng…", "⏱️ timeline…", "🎵 nhạc nền…", "💬 đã nạp loi_doc.srt", "✅ tự kiểm…". | "Bấm Tạo dự án CapCut. Nhật ký cho biết có bao nhiêu ảnh và clip, độ dài timeline, nhạc nền và phụ đề." |
| 35 | Hộp **Đã tạo dự án CapCut** — "Dự án "Demo_tap01" đã sẵn sàng. Mở CapCut lên là thấy trong danh sách Projects." Chữ trạng thái **Xong · 70.0s**. Nhật ký có dòng "Kiểm tự động: 0 tham chiếu treo — bản nháp lành." | "Xong. Dòng không tham chiếu treo nghĩa là bản nháp lành, CapCut mở được." |
| 36 | Mở CapCut → **Projects** → thấy `Demo_tap01` → mở. Phát đoạn có clip `005_clip.mp4` và đoạn chuyển cảnh. | "Mở CapCut, dự án nằm ngay trong danh sách. Ảnh zoom nhẹ, hoà tan, clip giữ tiếng gốc, nhạc nhỏ khi có lời, logo ở góc. Mọi thứ sửa tiếp được bình thường." |
| 37 | Quay lại tool, bấm <kbd>🎞 Kết xuất MP4</kbd>. Trạng thái **Đang kết xuất MP4…**. Nhật ký: "🎚 lượt 1/2 — dựng dải tiếng…", "🎬 lượt 2/2 — encoder …", "💬 nung … dòng phụ đề vào hình". | "Giờ xuất thẳng MP4. Tool dựng phần tiếng trước rồi đến hình. Nhật ký ghi rõ đang dùng bộ mã hoá nào." |
| 38 | Hộp **Xuất MP4 xong** kèm đường dẫn. Nhật ký "✅ … MB · … giây". Mở file MP4 bằng trình xem video, phát 5 giây. | "Xong, file MP4 nằm đúng chỗ đã chọn, cùng độ dài và cùng nhịp với dự án CapCut." |
| 39 | Đóng tool, mở lại, vào **✂️ Auto Cap**: các ô vẫn còn. | "Mở lại tool, các ô vẫn giữ nguyên nhờ lần tạo dự án vừa rồi." |

#### Chương 7 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 40 | Xoá ô **Tên dự án**, bấm <kbd>⚡ Tạo dự án CapCut</kbd> → hộp **Còn thiếu**: "Chưa chạy được: • chưa đặt tên dự án". | "Thiếu ô bắt buộc thì tool báo Còn thiếu và liệt kê đúng chỗ thiếu, như chưa đặt tên dự án, chưa chọn thư mục, thư mục không tồn tại. Điền đủ rồi bấm lại." |
| 41 | Gõ lại tên. Xoá ô **File MP4 xuất ra**, bấm <kbd>🎞 Kết xuất MP4</kbd> → hộp **Chưa chọn nơi lưu**: "Chọn "File MP4 xuất ra" trước khi kết xuất." | "Bấm Kết xuất MP4 mà chưa chọn nơi lưu thì tool nhắc chọn trước." |
| 42 | Đổi thư mục ảnh sang `rong`, bấm tạo → hộp **Không dựng được**: "Không tìm thấy ảnh hoặc video nào trong các thư mục đã chọn." | "Thư mục không có file đúng định dạng, hoặc file nằm trong thư mục con, thì tool báo không tìm thấy ảnh hoặc video." |
| 43 | Thư mục ảnh có `clip_dai.mp4` (90 giây) + ảnh, file tiếng 70 giây, **Độ dài audio** → bấm tạo → "Các clip đã chiếm 90.00s, dài hơn cả … cần lấp — không còn chỗ cho … ảnh. Cách xử lý: chuyển «Chia thời lượng theo» sang «Độ dài clip có sẵn»…". Đổi combo, bấm lại → chạy được. | "Clip dài hơn file tiếng thì không còn chỗ cho ảnh. Làm đúng như tool gợi ý: đổi Chia thời lượng theo sang Độ dài clip có sẵn, hoặc dùng file tiếng dài hơn." |
| 44 | Đặt **Dài** = 5 giây với 12 ảnh và file tiếng ngắn → "Nguồn quá ngắn để hoà tan: «…» chỉ được …s nhưng hoà tan 5.00s cần tối thiểu 10.00s." Hạ **Dài** về 1 → chạy được. | "Ảnh ngắn hơn gấp đôi thời gian hoà tan thì tool báo nguồn quá ngắn. Giảm ô Dài, bớt ảnh, hoặc dùng file tiếng dài hơn." |
| 45 | Chú thích chữ: "Đường dẫn bản nháp quá dài so với giới hạn của Windows" và "Không tìm thấy ffmpeg". | "Hai lỗi hiếm hơn: đường dẫn bản nháp quá dài thì chọn thư mục Draft gần ổ đĩa hơn hoặc đặt tên ngắn lại. Không tìm thấy ffmpeg khi xuất MP4 thì cài CapCut, tool sẽ dùng ffmpeg của CapCut." |
| 46 | Chỉ dòng nhật ký mẫu "⚠️ 25 giây MỘT ảnh — quá dài…". | "Nhật ký báo một ảnh quá nhiều giây nghĩa là ảnh quá ít so với lời đọc, video gần như đứng hình. Thêm ảnh, khoảng năm giây một ảnh là đẹp." |
| 47 | Màn hình kết: logo LVC Media, địa chỉ trang hướng dẫn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V19 · `settings` · Tab Cài Đặt

- **Trang web**: Công cụ → Tab Cài Đặt
- **Độ dài**: khoảng 10–12 phút (chia chương)
- **Chuẩn bị**:
  - Bản LVC Image Gen 1.1.68, đã có ít nhất một tài khoản Chrome trong tab Tài Khoản. Chrome cài trên máy.
  - Một Gemini API key thử (`AIzaSy…`) và một OpenRouter API key thử (`sk-or-v1-…`) của tài khoản demo — **làm mờ khi dựng** (ô Gemini key hiện rõ chữ).
  - Một file `cookies_youtube.txt` xuất bằng Cookie-Editor từ tài khoản YouTube demo — **làm mờ** mọi cảnh lộ nội dung cookie.
  - Kho proxy có sẵn 2 proxy thử (thêm trước ở hộp **🌐 Kho proxy**) để số đếm ở ④ không phải **0 proxy**. Không cần quay hộp kho chi tiết (đã có V23); nếu mở hộp thì làm mờ cột **Proxy**, **IP ra**.
  - Một file text bất kỳ đổi tên `hong.txt` (để demo lỗi nạp cookie), một OpenRouter key sai `sk-or-v1-sai` (để demo lỗi).
  - Không bấm chọn thẻ Camoufox khi quay (lần đầu tải ~470 MB) — chỉ chỉ vào.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:15 Bố cục trang · 00:45 Thanh trên cùng · 02:10 ① Khoá API · 03:40 ② Tải video & cookie · 06:00 ③ Lấy mã xác minh · 07:30 ④ User-Agent & kho proxy · 08:50 ⑤ Tự lưu & nhật ký · 09:30 Làm thật từ đầu đến cuối · 10:40 Lỗi hay gặp · 11:40 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **⚙️ Cài Đặt** đã điền xong (ô key làm mờ), nhật ký hiện "💾 Đã tự lưu cài đặt". | "Đây là tab Cài Đặt sau khi cài xong: có khoá AI để viết kịch bản, công cụ tải video mới nhất, cookie YouTube, và tool tự lưu mọi thay đổi." |

#### Chương 1 · Bố cục trang

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 2 | Bấm **⚙️ Cài Đặt** cuối thanh bên trái. Khoanh: thanh trên cùng, cột trái ① ②, cột phải ③ ④ ⑤, nhật ký ở đáy. | "Mở Cài Đặt ở cuối thanh bên trái. Mọi cài đặt bày hết trên một trang: thanh trên cùng có ba nút, năm thẻ đánh số từ một đến năm chia hai cột, dưới đáy là nhật ký. Cửa sổ hẹp thì các thẻ xếp thành một cột." |
| 3 | Chỉ dòng phụ đề dưới tiêu đề "Mọi cài đặt bày hết trên trang này. Tài khoản, proxy riêng từng tài khoản đặt ở tab Tài khoản." | "Tài khoản và proxy riêng cho từng tài khoản không nằm ở đây, mà ở tab Tài Khoản." |

#### Chương 2 · Thanh trên cùng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 4 | Bấm <kbd>💾 Lưu cài đặt</kbd> → hộp **Thành công**: "✅ Đã lưu cài đặt thành công!". Nhật ký: "🔑 … Gemini API key(s) đã lưu". | "Nút Lưu cài đặt lưu ngay mọi ô và hiện hộp xác nhận. Bình thường bạn không cần bấm vì tool tự lưu, mình nói ở thẻ số năm." |
| 5 | Bấm <kbd>Kiểm tra kết nối</kbd> → nhật ký: "❌ Gemini Bearer Token: Chưa nhập", "✅ Gemini API Key: Format hợp lệ", "💡 Lưu ý: Đây chỉ là kiểm tra format…" → hộp **Kiểm tra hoàn tất**. | "Kiểm tra kết nối thật ra chỉ kiểm định dạng: key Gemini đầu tiên có bắt đầu bằng AIza không. Nó không gọi mạng. Dòng Bearer Token chưa nhập là ô cũ đã bỏ, bạn bỏ qua." |
| 6 | Rê chuột lên <kbd>Khôi phục mặc định</kbd> (KHÔNG bấm Yes): bấm → hộp **Xác nhận reset** "Bạn có chắc muốn reset tất cả cài đặt về mặc định? ⚠️ Tất cả API keys sẽ bị xóa! (Accounts sẽ được giữ lại)" → bấm **No**. | "Khôi phục mặc định xoá hết key Gemini, key OpenRouter và User-Agent, đưa mọi lựa chọn về mặc định. Tài khoản, cookie tải video và Kho proxy vẫn giữ. Nhớ chép key ra chỗ khác trước khi bấm Yes. Ở đây mình bấm No." |

#### Chương 3 · ① Khoá API

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 7 | Chỉ phụ đề thẻ "Cho bước viết kịch bản, phân cảnh, câu chuyện. Tạo ảnh không cần khoá — chạy bằng tài khoản." | "Thẻ một là khoá API, dùng cho bước viết kịch bản, phân cảnh và câu chuyện. Tạo ảnh thì không cần khoá, tool chạy bằng tài khoản." |
| 8 | Dán 2 key Gemini vào ô nhiều dòng (**làm mờ**). Góc phải hiện **2 key**. | "Ô Gemini API key: mỗi dòng một key. Key nào hết lượt thì tool tự xoay sang key khác. Góc phải đếm số key. Ô này hiện rõ chữ, nên đừng chụp màn hình gửi ai." |
| 9 | Dán OpenRouter key vào ô **OpenRouter API key · tuỳ chọn** — hiện dạng chấm (**vẫn làm mờ**). Chỉ dòng gợi ý dưới ô. | "OpenRouter API key là tuỳ chọn, ô hiện dạng chấm. Có key thì bước Phân cảnh ở tab Phụ đề âm thanh sang Video chọn được các model OpenRouter. Lấy key miễn phí ở openrouter.ai/keys. Để trống thì chỉ dùng Gemini web." |
| 10 | Bấm <kbd>Kiểm tra key</kbd> → "⏳ Đang kiểm tra...", "⏳ Đang lấy danh sách model..." → "✅ Key hợp lệ · đã dùng $0.0000… · N model free (mở lại app để thấy trong tab Phụ đề/âm thanh → Video)". | "Bấm Kiểm tra key. Tool hỏi OpenRouter, không tốn lượt nào, rồi tải luôn danh sách model miễn phí mới nhất. Muốn thấy model mới trong danh sách thì mở lại tool." |

#### Chương 4 · ② Tải video từ link

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 11 | Chỉ phụ đề thẻ và dòng **Công cụ tải (yt-dlp)** "Đang dùng yt-dlp …". | "Thẻ hai phục vụ ô dán link và hàng đợi của tab Phụ đề âm thanh sang Video. Dòng đầu cho biết bản yt-dlp đang dùng." |
| 12 | Bấm <kbd>Cập nhật</kbd> → "⏳ Đang hỏi bản mới nhất..." → "✅ Đang dùng bản mới nhất (…)" hoặc "✅ Đã cập nhật lên … (… MB) · …\yt-dlp.exe". | "Tải video báo lỗi 403 Forbidden thì gần như luôn do bản đã cũ. Bấm Cập nhật, tool tải bản mới nhất về cạnh tool. Cửa sổ có thể đứng vài giây." |
| 13 | Chỉ dòng **Cookie tải video**: "chưa nạp — YouTube hay đòi cookie (xác minh không phải bot)". Nút <kbd>Xoá…</kbd> đang mờ. | "Cookie tải video dùng cho các trang đòi đăng nhập, nhất là YouTube hay bắt xác minh không phải bot. Chưa có cookie thì nút Xoá mờ." |
| 14 | Bấm <kbd>Nạp file…</kbd> → chọn `cookies_youtube.txt` → dòng trạng thái "vừa nạp … cookie từ 1 file — ✓ đã nạp: YouTube …". Nhật ký "🍪 Đã nạp … cookie tải video". | "Nạp file chọn được một hay nhiều file cookies.txt hoặc JSON xuất từ extension như Cookie-Editor. Nạp xong lưu ngay, không cần bấm Lưu." |
| 15 | Bấm <kbd>Dán cookie…</kbd> → hộp **Dán cookie tải video**. Mở combo **Nền tảng**: Tự nhận theo nội dung, YouTube, TikTok, Douyin, Facebook, Instagram, X (Twitter), Bilibili, Vimeo. | "Có cookie dạng chữ thì bấm Dán cookie. Ô Nền tảng để Tự nhận là được nếu bạn dán cookies.txt hay JSON. Dán chuỗi tên bằng giá trị thì nên chọn đúng nền tảng." |
| 16 | Dán cookie TikTok mẫu (**làm mờ**), bấm <kbd>Lưu, dán tiếp</kbd> → "✓ Đã lưu … cookie TikTok." màu xanh, ô trống lại. Bấm <kbd>Đóng</kbd>. Dòng trạng thái thành "✓ đã nạp: YouTube … · TikTok …". | "Lưu, dán tiếp thì lưu xong làm trống ô để dán nền tảng khác. Lưu thì lưu rồi đóng. Đóng thì thoát không lưu. Nạp nền tảng mới không làm mất nền tảng cũ." |
| 17 | Bấm <kbd>Xoá…</kbd> → menu "Bỏ cookie TikTok (…)", "Bỏ hết cookie" → chọn TikTok → hộp "Bỏ cookie TikTok? Link cần đăng nhập sẽ tải lỗi cho tới khi nạp lại." → Yes. | "Nút Xoá cho bỏ cookie từng nền tảng hoặc bỏ hết. Bỏ rồi thì link cần đăng nhập sẽ tải lỗi cho tới khi nạp lại." |

#### Chương 5 · ③ Lấy mã xác minh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 18 | Chỉ phụ đề thẻ "Mỗi ảnh Flow cần một mã. Chọn trình duyệt tool dùng để lấy mã." | "Thẻ ba: mỗi ảnh tạo bằng Flow cần một mã xác minh. Ở đây chọn trình duyệt tool dùng để lấy mã." |
| 19 | Chỉ thẻ **Theo profile tài khoản** (viền xanh, nhãn **Khuyên dùng**), rê chuột cho tooltip. | "Theo profile tài khoản là mặc định và nên để nguyên. Tài khoản Chrome lấy mã bằng Chrome, tài khoản Firefox lấy mã bằng Firefox Portable, cùng phiên bản với trình duyệt của tài khoản. Muốn đổi trình duyệt cho một tài khoản thì sang tab Tài Khoản, chuột phải, chọn Chuyển trình duyệt." |
| 20 | Bấm thẻ **Chrome · hồ sơ khách** → viền xanh chuyển sang thẻ này; nhật ký sau chừng một giây "💾 Đã tự lưu cài đặt". Bấm lại thẻ **Theo profile tài khoản**. | "Chrome hồ sơ khách: mọi tài khoản đều lấy mã bằng Chrome, mỗi lượt một hồ sơ khách tạm, bị từ chối thì tự đổi hồ sơ rồi thử lại. Bấm vào đâu trên thẻ cũng chọn được, và tool tự lưu luôn." |
| 21 | Chỉ thẻ **Firefox riêng tư (Camoufox)** (không bấm). | "Firefox riêng tư Camoufox: mỗi lượt một vân tay khác, chạy nhiều ảnh liên tục đỡ bị chặn, nhưng lần đầu phải tải thêm khoảng bốn trăm bảy mươi MB. Chỉ đổi khi bên hỗ trợ hướng dẫn." |
| 22 | Chú thích ảnh chụp sẵn: khung vàng "… (đã ngừng hỗ trợ) … Chọn một trong ba thẻ trên để chuyển." | "Nếu bạn thấy khung vàng ghi đã ngừng hỗ trợ, máy đang còn cách lấy mã cũ. Bấm một trong ba thẻ để chuyển, khung vàng sẽ mất." |
| 23 | Chỉ ô **Dùng API mới của flow.google.com (batchexecute)** (tích), rê chuột cho tooltip. | "Ô Dùng API mới của Flow đang bật sẵn. Bốn tab tạo ảnh sẽ đi đường API mới của Google; đường mới hỏng thì tool tự lùi về đường cũ. Chỉ bỏ tích khi bên hỗ trợ yêu cầu." |

#### Chương 6 · ④ User-Agent & kho proxy dùng chung

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 24 | Chỉ ô **User-Agent gửi kèm API** đang trống, placeholder "Để trống = dùng UA đúng với trình duyệt của tài khoản". | "Thẻ bốn ít khi phải đổi. Ô User-Agent để trống là tool tự khai đúng với trình duyệt của tài khoản. Chỉ điền khi bên hỗ trợ yêu cầu." |
| 25 | Bấm <kbd>Lấy UA Chrome</kbd> → ô điền "Mozilla/5.0 … Chrome/…"; nhật ký "🔍 Đã quét Chrome UA: …". | "Lấy UA Chrome điền theo bản Chrome cài trên máy." |
| 26 | Bấm <kbd>Lấy UA Firefox</kbd> → ô đổi sang "… Firefox/…"; nhật ký "🦊 Đã quét Firefox UA: …". | "Lấy UA Firefox điền theo Firefox thường cài trên máy, không phải Firefox Portable của tool." |
| 27 | Bấm <kbd>Xoá</kbd> → ô trống lại. | "Xoá để quay về tự chọn. Khuyên để trống." |
| 28 | Chỉ dòng **Kho proxy dùng chung** và số đếm góc phải **2 proxy**. Chú thích chữ: *có proxy bị chặn → “2 proxy · 1 đang bị chặn”*. | "Phần dưới là Kho proxy dùng chung. Góc phải đếm số proxy trong kho, có proxy đang bị Google chặn thì ghi thêm." |
| 29 | Bấm <kbd>Mở kho proxy…</kbd>. Hộp **🌐 Kho proxy** mở (làm mờ cột Proxy, IP ra). Lướt nhanh ô dán, bảng, hàng nút. Bấm **Đóng**. | "Nút Mở kho proxy mở hộp kho: dán proxy, kiểm IP, bỏ cờ, bật tắt, xoá. Từng nút có trong video Kho proxy riêng." |
| 29b | Chỉ dòng gợi ý dưới nút: "Bật "Lấy proxy ngẫu nhiên từ kho" ở tab Tạo ảnh / Phụ đề → Video để tài khoản chưa có proxy riêng bốc IP trong kho. Proxy riêng từng tài khoản đặt ở tab Tài khoản (chuột phải → Đổi proxy)." Chuyển nhanh sang tab **🔥 Tạo Image**, chỉ ô **🌐 Lấy proxy ngẫu nhiên từ kho**. | "Ở đây chỉ quản lý danh sách. Muốn tài khoản dùng kho thì tích ô Lấy proxy ngẫu nhiên từ kho ở tab Tạo Image hoặc Phụ đề âm thanh ra Video. Proxy riêng từng tài khoản đặt ở tab Tài Khoản và luôn được ưu tiên." |
| 29c | Chú thích chữ: *Bản ≤ 1.1.64: ô “Proxy dùng chung cho bể trình duyệt” → tự chuyển vào Kho proxy*; nhật ký "🌐 Đã chuyển N proxy từ Cài đặt sang Kho proxy" (ảnh dựng nếu máy quay không có proxy cũ). | "Bản cũ có ô dán proxy ở đây. Lần đầu mở bản mới, tool tự chuyển danh sách cũ vào kho, bạn không phải dán lại. Ô Sử dụng Proxy ở tab Thay Thế giờ cũng lấy proxy đang bật trong kho." |

#### Chương 7 · ⑤ Tự lưu và nhật ký

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 30 | Chỉ **Tự động lưu khi thay đổi** (tích). Gõ thêm một ký tự vào ô **User-Agent gửi kèm API** rồi xoá → chờ ~1 giây → nhật ký "💾 Đã tự lưu cài đặt". | "Thẻ năm: Tự động lưu khi thay đổi, bật sẵn. Bạn sửa bất kỳ ô nào, gõ xong chừng 0,8 giây là tool tự lưu, nhật ký báo Đã tự lưu, không bật hộp nào làm phiền. Riêng Kho proxy thì lưu ngay trong hộp kho, không chờ tự lưu." |
| 31 | Bỏ tích ô → nhật ký "💾 Đã tự lưu cài đặt" ngay. Chú thích: "Tắt tự lưu → phải bấm 💾 Lưu cài đặt". Tích lại. | "Tắt ô này thì từ giờ phải tự bấm Lưu cài đặt, không thì tắt tool là mất phần vừa sửa. Khuyên để bật." |
| 32 | Chú thích: "Lưu chỉ ghi ô của trang Cài Đặt — không đụng cài đặt tab Tài Khoản". | "Khi lưu, tool chỉ ghi các ô của trang này, không làm mất cài đặt ở tab Tài Khoản như đường dẫn Chrome, Firefox hay nhóm tài khoản." |
| 33 | Bấm <kbd>Xoá nhật ký</kbd> → ô nhật ký trống. | "Nút Xoá nhật ký chỉ làm trống ô nhật ký, không ảnh hưởng cài đặt." |

#### Chương 8 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 34 | Máy mới cài tool: mở **⚙️ Cài Đặt** trống. Dán Gemini key (**làm mờ**) → chờ "💾 Đã tự lưu cài đặt". | "Giờ cài một máy mới từ đầu. Dán key Gemini, chờ tool tự lưu." |
| 35 | Dán OpenRouter key (**làm mờ**), bấm <kbd>Kiểm tra key</kbd> → "✅ Key hợp lệ…". | "Dán key OpenRouter nếu có, bấm Kiểm tra key thấy hợp lệ là được." |
| 36 | Bấm <kbd>Cập nhật</kbd> yt-dlp → "✅ …". Bấm <kbd>Nạp file…</kbd> → `cookies_youtube.txt` → "✓ đã nạp: YouTube …". | "Cập nhật công cụ tải, nạp cookie YouTube." |
| 37 | Thẻ ③ để **Theo profile tài khoản**, ô User-Agent ở ④ để trống. Đóng tool hẳn, mở lại, vào **⚙️ Cài Đặt**: key, cookie, lựa chọn, số đếm kho proxy vẫn còn (ô key **làm mờ**). | "Thẻ ba và ô User-Agent để mặc định. Đóng tool rồi mở lại: mọi thứ vẫn còn nguyên, không cần bấm Lưu lần nào." |

#### Chương 9 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 38 | Dán `sk-or-v1-sai` vào ô OpenRouter, bấm <kbd>Kiểm tra key</kbd> → "❌ Key không hợp lệ hoặc đã bị thu hồi". Dán lại key đúng. | "Key OpenRouter sai hoặc đã xoá thì báo không hợp lệ. Tạo key mới trên openrouter.ai rồi dán lại. Nếu báo Không kết nối được thì kiểm tra mạng hoặc VPN." |
| 39 | Bấm <kbd>Nạp file…</kbd> → chọn `hong.txt` → hộp **Có file không nạp được** "hong.txt: …". | "File không phải cookies.txt hay JSON cookie hợp lệ thì tool báo không nạp được. Xuất lại bằng Cookie-Editor." |
| 40 | Chú thích: tải video báo "403 Forbidden" → mũi tên tới nút <kbd>Cập nhật</kbd>. | "Tải video báo 403 thì bấm Cập nhật yt-dlp; với YouTube thì nạp thêm cookie." |
| 41 | Chú thích: hộp **Lỗi** "Không thể lưu settings: …". | "Nếu lưu báo Không thể lưu settings, thường do thư mục tool không cho ghi. Đặt tool ở thư mục bạn có quyền ghi, đừng để trong Program Files, rồi mở lại." |
| 41b | Chú thích: “Không thấy ô dán proxy ở ④?” → mũi tên tới <kbd>Mở kho proxy…</kbd>. | "Không thấy ô dán proxy ở thẻ bốn nữa: từ bản một chấm một chấm sáu lăm ô đó thay bằng Kho proxy. Bấm Mở kho proxy, proxy cũ đã được chuyển vào đó." |
| 41c | Ảnh dựng nhật ký "⚠️ Không chuyển được danh sách proxy cũ sang kho: …". | "Nếu nhật ký báo không chuyển được proxy cũ sang kho, thường do thư mục tool không cho ghi. Đặt tool ở thư mục có quyền ghi rồi mở lại, hoặc dán lại proxy bằng tay trong hộp kho." |
| 42 | Màn hình kết: logo LVC Media, địa chỉ trang hướng dẫn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V20 · `troubleshooting` · Tự xử lý các lỗi thường gặp

- **Trang web**: Hỗ trợ → Lỗi thường gặp
- **Độ dài**: khoảng 18–20 phút (chia 13 chương, mỗi nhóm lỗi một chương để khách tua)
- **Chuẩn bị**:
  - Máy test riêng, tool 1.1.68 đã đăng nhập. Một **bản sao** thư mục tool ở `D:\LVC_Demo_Loi\` để đổi tên file gây lỗi (không đụng bản chính).
  - Tài khoản Google demo: một tài khoản **✅ Hoạt động** (`ten.demo@gmail.com`), một tài khoản đã **hết phiên** (đăng xuất Google trong hồ sơ của nó từ trước, để cột Trạng thái báo *🔒 Cần đăng nhập* hoặc *⚠️ Hết hạn*).
  - Một proxy chết, ví dụ `1.2.3.4:9999`, và nếu có: một proxy thật nhưng **sai mật khẩu** để ra mã 407.
  - Tab **🔥 Tạo Image** với 3 prompt: một prompt bình thường, một prompt cố ý vi phạm nhẹ (ví dụ có tên một người nổi tiếng thật), một prompt tiếng Việt (nếu model đòi tiếng Anh).
  - Một video ngắn trên máy để quay lỗi thiếu ffmpeg.
  - Ảnh chụp (hoặc ảnh dựng đúng chữ) các câu: *Không tìm thấy file cập nhật: …AppData\Local\LVC_Image_Gen\1.1.61\lvc_image_update.exe* (làm mờ tên người dùng Windows), *Sign in to confirm you're not a bot*, Nhật ký dòng 😴 nghỉ, *Không đọc được cảnh nào hợp lệ từ Gemini (đã thử 2/2 tài khoản: …)*, *❌ Gói init bị từ chối: HTTP 400*, *'charmap' codec can't encode character …*, *No module named 'websockets.asyncio'*.
  - Kho proxy có 2 proxy (dùng lại bộ của V23) — làm mờ IP.
  - **Bảo mật**: làm mờ email, mật khẩu, khoá 2FA, **proxy** (IP, user, pass), cookie, tên tài khoản tool, **license key**, mọi đường dẫn có tên người dùng Windows. Khung Nhật ký thường in email: làm mờ khi dựng. Không mở thư mục `data\`, `profiles\`, `app_data.json`.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Đọc lỗi ở đâu · 01:30 Khởi động và bản quyền · 03:00 Cập nhật · 04:00 Thiếu file đi kèm và tải link · 06:30 Trình duyệt · 07:45 Trạng thái tài khoản Google · 09:30 Proxy và kho proxy · 11:00 Lỗi khi tạo ảnh, tài khoản tự nghỉ, mã xác minh · 13:30 Nội dung bị chặn · 14:30 Phân cảnh bằng Gemini · 15:30 ChatGPT và Muse AI · 16:45 Làm thật từ đầu đến cuối · 18:15 Lỗi lạ và gửi hỗ trợ · 19:15 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bảng Tạo Image có dòng đỏ *Dính người nổi tiếng — bỏ tên riêng*, cắt sang cùng dòng đã sửa prompt và ✅ ra ảnh. | "Đọc đúng câu tool báo là sửa được phần lớn lỗi trong một phút. Video này đi qua từng nhóm lỗi hay gặp, câu báo thật của tool, và cách xử lý." |

#### Chương 1 · Đọc lỗi ở đâu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang Lỗi thường gặp trên web, gõ *người nổi tiếng* vào ô **Tìm kiếm**, kết quả nhảy tới đúng dòng. | "Gặp lỗi, cách nhanh nhất là gõ vài chữ trong câu báo vào ô tìm kiếm của trang hướng dẫn, hoặc bấm Ctrl F." |
| 2 | Tool, bảng Tạo Image, rê chuột lên ô **Kết quả** đỏ: tooltip hiện mã `PUBLIC_ERROR_…` và câu hướng dẫn đầy đủ. | "Trong bảng, ô kết quả chỉ ghi câu ngắn: bị gì, làm gì. Rê chuột lên ô để xem mã lỗi và hướng dẫn đầy đủ." |
| 3 | Tab **👤 Tài Khoản**, khung **Nhật ký** tự mở có lỗi, chỉ nút **Chép toàn bộ**. | "Khung Nhật ký ghi từng bước tool làm. Ở tab Tài Khoản nó tự mở khi có lỗi mới, và nút Chép toàn bộ để gửi cho hỗ trợ." |

#### Chương 2 · Khởi động và bản quyền

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhấp đúp `LVC Image Gen.exe` khi tool đang mở. Hộp **LVC Image Gen đang mở rồi**. Bấm **Close**. | "Mở tool lần hai, hộp Đang mở rồi hiện ra. Bấm Close và chuyển sang cửa sổ đang mở. Nút Ignore là Vẫn mở, chỉ dùng khi bản kia đã treo cứng." |
| 2 | Đăng xuất (chuẩn bị sẵn key), gõ sai mật khẩu: dòng *❌ Đăng nhập thất bại: …* | "Đăng nhập thất bại: sai tên hoặc mật khẩu tool. Nếu lý do có chữ HTTPS Connection Pool hay timed out là lỗi mạng." |
| 3 | Ảnh dựng dòng *⏰ License đã hết hạn vào…* và hộp **Cảnh Báo** sắp hết hạn. | "License hết hạn thì tool đưa về bước kích hoạt, điền sẵn key cũ để bạn gửi LVC Media gia hạn." |
| 4 | Ảnh dựng hộp **Lỗi Auto-Login**. | "Lỗi Auto-Login hay gặp khi chép thư mục tool sang máy khác: phiên đăng nhập mã hoá theo máy. Bấm OK và đăng nhập lại." |
| 5 | Ảnh dựng hộp **Lỗi không mong muốn** nhắc `crash.log`. | "Gặp hộp Lỗi không mong muốn thì gửi file crash log và app debug log cạnh file exe cho bên hỗ trợ." |

#### Chương 3 · Cập nhật

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tắt mạng, bấm **🔄 Cập nhật**: hộp **Lỗi kết nối**. Bật mạng lại. | "Lỗi kết nối khi cập nhật: kiểm tra mạng rồi bấm Cập nhật lại." |
| 2 | Ảnh dựng hộp **Lỗi** *Không tìm thấy file cập nhật: …\AppData\Local\LVC_Image_Gen\1.1.61\lvc_image_update.exe* (làm mờ tên người dùng). Khoanh phần `AppData\Local\LVC_Image_Gen`. | "Không tìm thấy file cập nhật, mà đường dẫn nằm trong AppData: đây là lỗi khi mở tool từ biểu tượng ghim trên thanh tác vụ, đã sửa ở bản một chấm một chấm sáu tư." |
| 3 | Mở thư mục cài, nhấp đúp `LVC Image Gen.exe`, bấm **🔄 Cập nhật** → tool cập nhật bình thường. | "Cách sửa trên bản cũ: tắt tool, mở bằng file LVC Image Gen chấm exe trong thư mục cài, rồi bấm Cập nhật. Từ bản một chấm một chấm sáu tư, mở từ biểu tượng ghim cũng tự mở đúng bản." |
| 4 | Trang web Cập nhật tool, bảng *Lỗi khi cập nhật*. | "Tải lỗi sau bốn lần thử, file lỗi hash, không xoá được file cũ: thử lại, tắt hẳn tool, hoặc chép đè bộ cài đầy đủ. Chi tiết ở video Cập nhật tool." |

#### Chương 4 · Thiếu file đi kèm và tải link

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bản sao `D:\LVC_Demo_Loi\`, đổi tên `ffmpeg.exe`. Mở tool bản sao, tab Phụ đề/âm thanh → Video, chọn video, **Bắt đầu**: hộp **Thiếu ffmpeg** *Cần ffmpeg để tách tiếng khỏi video.* Đổi tên lại. | "Thiếu ffmpeg: tool cần ffmpeg để tách tiếng và xuất video. Đặt ffmpeg và ffprobe cạnh file exe, rồi mở lại tool." |
| 2 | Đổi tên `yt-dlp.exe`, mở lại tab: dòng *⚠️ Chưa có yt-dlp…*, ô link và nút **Tải về** bị khoá. | "Ô dán link bị khoá, báo chưa có yt-dlp." |
| 3 | **⚙️ Cài Đặt → ② Tải video từ link**, dòng **Công cụ tải (yt-dlp)** ghi *Chưa có yt-dlp — bấm Cập nhật để tải về (~17MB)*. Bấm **Cập nhật**, dòng chuyển *⏳ …* rồi *Đang dùng yt-dlp …*. Quay lại tab, ô link mở khoá. | "Cách sửa: vào Cài Đặt, mục Tải video từ link, bấm Cập nhật cạnh dòng yt-dlp. Tool tự tải về, ô link mở khoá ngay." |
| 3b | Ảnh chụp lỗi tải link *Sign in to confirm you're not a bot*. Sang trang hàng đợi tab **🎞️ Phụ đề/âm thanh → Video**, chỉ ô **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** (đã tích). | "YouTube báo Sign in to confirm you're not a bot: từ bản một chấm một chấm sáu lăm, để ô này được tích là tool tự lấy cookie YouTube từ tài khoản Gmail trong tool rồi tải lại." |
| 3c | Tab Tài Khoản, chỉ một tài khoản 🦊 FF Portable bật **Dùng**. | "Cần ít nhất một tài khoản Firefox đã đăng nhập và đang bật Dùng. Tài khoản Chrome không lấy tự động được. Vẫn lỗi thì thêm proxy vào kho hoặc nạp cookie tay ở Cài Đặt mục hai. Có video riêng về Kho cookie YouTube." |
| 4 | Trang web, mục *Tách sub báo lỗi HF_HUB_OFFLINE*. Mở cmd, gõ `setx HF_HUB_OFFLINE 0` và `setx TRANSFORMERS_OFFLINE 0`, thấy **SUCCESS**. | "Tách sub báo lỗi HF HUB OFFLINE: do phần mềm AI khác trên máy chặn. Mở cmd, gõ hai lệnh này, thấy SUCCESS thì tắt hẳn tool rồi mở lại." |
| 5 | Ảnh dựng hộp **Chưa tách được sub**. | "Báo Chưa tách được sub là bản cài thiếu phần tách sub. Chép đè bộ cài đầy đủ mới nhất." |

#### Chương 5 · Trình duyệt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ảnh dựng câu *Không tìm thấy Google Chrome trên máy…*. Rồi trong tool: chuột phải tài khoản → **🔁 Chuyển trình duyệt ▸** → chỉ **🦊 Sang Firefox (mang cookie theo)** (không bấm). | "Máy chưa có Chrome: cài Google Chrome, hoặc chuyển tài khoản sang Firefox đi kèm tool, cookie mang theo luôn." |
| 2 | Ảnh dựng khung Nhật ký *❌ Không tìm thấy ChromeDriver khớp Chrome!* với ba dòng gợi ý. | "Không tìm thấy ChromeDriver: kiểm tra mạng, xem phần mềm diệt virus có xoá chromedriver không, hoặc Chrome vừa lên bản quá mới thì chờ vài ngày. Cài lại Chrome không sửa được lỗi này." |
| 3 | Ảnh dựng câu *Bản tool này chưa có sẵn trình duyệt Firefox đi kèm…*, rồi trong tool bấm **⚙️ Cài đặt** ở tab Tài Khoản, chỉ ô đường dẫn Firefox. | "Thiếu Firefox đi kèm: chép đè bộ cài đầy đủ, hoặc chọn đường dẫn Firefox Portable trong Cài đặt của tab Tài Khoản." |
| 4 | Ảnh dựng câu *Firefox đã mở nhưng phần điều khiển của tool chưa nạp…* | "Firefox mở nhưng phần điều khiển chưa nạp: thường do Firefox vừa tự cập nhật hoặc diệt virus chặn. Mở lại tool rồi thử lại." |

#### Chương 6 · Trạng thái tài khoản Google

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **👤 Tài Khoản → 🎬 Google Flow**, zoom cột **Trạng thái** của tài khoản hết phiên: *🔒 Cần đăng nhập* hoặc *⚠️ Hết hạn*. Rê chuột xem lý do. | "Cột Trạng thái nói tài khoản đang ra sao. Rê chuột lên ô để xem lý do. Hết hạn có hai nghĩa: hết phiên hoặc hết credit, và tool tự tắt công tắc Dùng." |
| 2 | Chuột phải → **🔄 Reload cookie (Flow + Gemini)**. Nhật ký chạy (mờ email). Nếu vẫn hỏng: chuột phải → **🔐 Đăng nhập tự động (mail\|pass\|2fa)**, trình duyệt mở đăng nhập (tua nhanh), trạng thái về **✅ Hoạt động**. Bật lại công tắc **Dùng**. | "Cách sửa: chuột phải, Reload cookie. Không được thì Đăng nhập tự động. Xong nhớ bật lại công tắc Dùng." |
| 3 | Lướt bảng chú thích trạng thái trên web: *📱 Cần quét QR*, *📧 Cần OTP*, *🔑 Sai mật khẩu*, *⛔ Google tạm chặn*. | "Cần quét QR, cần OTP: làm theo yêu cầu trên cửa sổ trình duyệt đang mở, rồi Reload cookie. Sai mật khẩu, sai 2FA: chuột phải, Sửa, rồi đăng nhập lại." |
| 4 | Tab **🎞️ Phụ đề/âm thanh → Video** (dự án đã có phân cảnh), bỏ tích hết tài khoản ở mục **3 · Tạo ảnh**, chọn chế độ *Chỉ tạo lại ảnh*, bấm **Bắt đầu**: hộp **Chưa có tài khoản dùng được**. Tích lại. | "Chưa có tài khoản dùng được, hay Chưa chọn tài khoản nào để xoay: tích chọn tài khoản trong tab đang chạy, hoặc đăng nhập ở tab Tài Khoản rồi bấm Làm mới." |

#### Chương 7 · Proxy và kho proxy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chuột phải tài khoản demo → **🔑 Đổi proxy…**, gõ `1.2.3.4:9999` (mờ khi dựng nếu là proxy thật). | "Đặt thử một proxy chết để xem tool báo gì." |
| 2 | Chuột phải → **🔍 Kiểm tra ▸** → **Proxy**. Nhật ký: *Proxy lỗi — …: không nối được tới … — máy proxy đang tắt hoặc sai cổng…*. Trạng thái **🌐 Proxy lỗi**. | "Proxy lỗi kèm lý do: không nối được, máy proxy đang tắt hoặc sai cổng. Tool không lén chạy bằng IP máy, nên tài khoản dừng ở đây." |
| 3 | (Nếu có proxy sai mật khẩu) Kiểm tra lại: *… từ chối tên đăng nhập/mật khẩu (mã 407)*. | "Mã 407 là proxy từ chối tên hoặc mật khẩu: kiểm tra dạng ip, cổng, user, pass, hoặc proxy đã hết hạn." |
| 4 | **🔑 Đổi proxy…** về proxy đúng (hoặc xoá trống), **🔍 Kiểm tra ▸ Proxy** lại: *proxy … đi được — IP ra ngoài: …* (mờ IP). | "Đổi proxy đúng rồi kiểm tra lại. Thấy đi được là xong." |
| 5 | Tab **🔥 Tạo Image** → **Kho proxy…**. Hộp kho: một dòng **IP ra** trống, **Ghi chú** có lý do (làm mờ IP). | "Proxy trong Kho proxy thì kiểm bằng nút Kiểm IP trong hộp kho. Proxy hỏng có lý do ở cột Ghi chú, giống các lý do vừa xem. Xoá hoặc tắt proxy đó." |
| 6 | Ảnh dựng số đếm đỏ cạnh ô **🌐 Lấy proxy ngẫu nhiên từ kho**, và Nhật ký *⚠️ … kho proxy không còn IP sạch nào để đổi…* | "Số đếm đỏ hoặc nhật ký báo kho không còn IP sạch: thêm proxy, chờ hết giờ nghỉ, hoặc bấm Bỏ cờ trong hộp kho." |

#### Chương 8 · Lỗi khi tạo ảnh, tài khoản tự nghỉ, mã xác minh

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web, bảng *Lỗi khi tạo ảnh*, chỉ dòng *Google chặn mã xác minh/IP — chạy lại task lỗi* (`PUBLIC_ERROR_UNUSUAL_ACTIVITY`). | "Google chặn mã xác minh hoặc IP nghĩa là Google báo hoạt động bất thường: mã xác minh hỏng, hoặc IP của máy hay proxy, tài khoản đang bị soi vì gửi quá dồn. Không phải lỗi prompt. Từ bản một chấm một chấm sáu lăm, tool tự đổi IP nếu bật Kho proxy, chuyển ảnh sang tài khoản khác, hoặc cho tài khoản nghỉ. Nhiều tài khoản cùng dính thì đổi proxy hoặc bật Kho proxy. Ảnh vẫn lỗi khi hết lượt thì bấm Chạy lại tất cả task lỗi rồi Bắt đầu." |
| 1b | Ảnh chụp Nhật ký dòng *😴 demo: "bất thường" … — CẢ tài khoản nghỉ 2 phút (bậc 1/3: 2 → 5 → 10 phút). Hết giờ gửi thử 1 ảnh trước rồi mới mở lại đủ luồng.* | "Thấy dòng này là tài khoản đang tự nghỉ: hai phút, bị lại thì năm, rồi mười. Hết giờ tool gửi thử một ảnh, ra ảnh thì chạy lại đủ luồng. Bạn không cần làm gì." |
| 1c | Ảnh chụp dòng *⏳ demo đang nghỉ — luồng này chờ …s (không còn tài khoản nào khác rảnh để thay ca).* | "Dòng này nghĩa là mọi tài khoản khác đều bận, luồng đang chờ chứ tool không treo. Hay gặp thì giảm Luồng, thêm tài khoản, hoặc bật Kho proxy." |
| 2 | Tab Tạo Image, chỉ ô **⚡ Luồng:**, giảm từ 3 xuống 2. | "Cả loạt đều dính, hoặc báo Bắn quá nhiều cùng lúc, thì giảm Luồng và chờ vài phút." |
| 3 | Chỉ dòng *Hết lượt hôm nay của model — đổi tài khoản* trên web. | "Hết lượt hôm nay của model: đổi tài khoản, đổi model, hoặc chờ sang ngày. Tool tự cho tài khoản đó nghỉ sáu tiếng." |
| 4 | Chỉ dòng *Tài khoản hết phiên — đăng nhập lại* và *Google từ chối tài khoản*. | "Tài khoản hết phiên hay Google từ chối tài khoản: Reload cookie hoặc đăng nhập lại ở tab Tài Khoản." |
| 5 | **⚙️ Cài Đặt → ③ Lấy mã xác minh (token reCAPTCHA)**, chỉ thẻ **Theo profile tài khoản** (Khuyên dùng). | "Mã xác minh do trình duyệt lấy. Ở Cài Đặt, mục ba, để Theo profile tài khoản là cách khuyên dùng." |
| 6 | Lướt bảng *Lỗi lấy mã xác minh* trên web. | "Trình duyệt lấy mã không phản hồi: bấm Dừng, chờ ba mươi giây rồi chạy lại. Trang Google không nạp được phần xác minh: xem phần mềm diệt virus có quét HTTPS không." |

#### Chương 9 · Nội dung bị chặn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chạy prompt có tên người nổi tiếng: ô Kết quả *Dính người nổi tiếng — bỏ tên riêng*. | "Dính người nổi tiếng: bỏ tên người thật khỏi prompt." |
| 2 | Chọn dòng đó, chuột phải → **✏️ Sửa prompt đã chọn**, bỏ tên người thật. Bấm **🔄 Chạy lại tất cả task lỗi** rồi **▶ Bắt đầu**: ra ảnh ✅. | "Sửa prompt rồi chạy lại là ra ảnh. Nhóm lỗi nội dung không hại tài khoản, nhưng chạy lại y nguyên thì vẫn bị chặn." |
| 3 | Lướt bảng *Nội dung bị chặn* trên web: vi phạm chính sách, trẻ vị thành niên, ảnh tham chiếu, tiếng Anh. | "Vi phạm chính sách, dính trẻ vị thành niên: sửa lời tả nhẹ hơn. Ảnh tham chiếu bị chặn: đổi ảnh. Prompt phải tiếng Anh: đổi ngôn ngữ prompt sang English." |

#### Chương 9b · Phân cảnh bằng Gemini

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ảnh chụp lỗi *Không đọc được cảnh nào hợp lệ từ Gemini (đã thử 2/2 tài khoản: …). Xem các dòng ❌ phía trên để biết lý do; thường là tài khoản chưa đăng nhập Gemini…* (làm mờ email). | "Phân cảnh báo không đọc được cảnh nào từ Gemini: từ bản một chấm một chấm sáu sáu, phần nào hỏng trên một tài khoản thì tool tự chuyển sang tài khoản khác, và câu báo liệt kê những tài khoản đã thử." |
| 2 | Kéo lên các dòng ❌ trong Nhật ký. Sang tab Tài Khoản, bấm **▶** một tài khoản được liệt kê, mở gemini.google.com (làm mờ). | "Đọc các dòng chữ X đỏ phía trên. Mở từng tài khoản được liệt kê, vào gemini chấm google chấm com xem còn đăng nhập không. Hết phiên thì chuột phải, Tải lại cookie Gemini, hoặc đăng nhập lại." |
| 3 | Ảnh chụp *❌ Gói init bị từ chối: HTTP 400* rồi dòng *↩️ Tài khoản không nhận model đã chọn — gửi lại bằng model mặc định của tài khoản*. | "Báo HTTP bốn trăm với tài khoản Gemini gói thường: từ bản một chấm một chấm sáu sáu tool tự gửi lại bằng model mặc định của tài khoản. Bản cũ hơn thì cập nhật tool." |

#### Chương 10 · ChatGPT và Muse AI

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web bảng ChatGPT. | "ChatGPT báo Cloudflare chặn: đổi proxy hoặc đăng nhập tay một lần. Phiên hết bốn trăm lẻ một: đăng nhập lại. Bị tắt vì không lấy được token: đăng nhập lại rồi bật công tắc Dùng. Chặn tốc độ bốn trăm hai mươi chín: giảm luồng và chờ." |
| 2 | Trang web bảng Muse AI (bảng trạng thái). | "Muse AI báo Cần đăng nhập hay Cookie không hợp lệ: bấm nút vòng tròn để đăng nhập lại, hoặc dán cookie mới." |
| 3 | Ảnh chụp lỗi *'charmap' codec can't encode character …* ở tab Muse (làm mờ tên người dùng). | "Báo charmap codec can't encode ở Muse hoặc ChatGPT: gặp trên máy có tên người dùng Windows có dấu, như Thảo, Hải. Đã sửa ở bản một chấm một chấm sáu sáu, cập nhật tool rồi bấm nút vòng tròn ở tài khoản đó." |
| 4 | Ảnh chụp *No module named 'websockets.asyncio'*. | "Báo No module named websockets asyncio: đã sửa ở bản một chấm một chấm sáu ba. Cập nhật tool, rồi bấm nút vòng tròn để đăng nhập lại tài khoản Muse đó." |
| 5 | Trang web dòng **HTTP 401** sau khi đăng nhập tay, và Nhật ký *⚠️ Hồ sơ chỉ có phiên Muse CŨ, chưa thấy phiên mới…* | "Vừa đăng nhập tay xong mà báo bốn trăm lẻ một: hồ sơ còn phiên cũ. Cập nhật tool, và khi đăng nhập tay thì vào hẳn trang Muse rồi chờ tool tự đóng cửa sổ, đừng tự đóng sớm." |
| 6 | Tab Muse: bấm **▶** một tài khoản, (tua nhanh) đóng cửa sổ Firefox → cột Trạng thái tự thành **✅ Hoạt động**, Nhật ký *✅ '…': đã đăng nhập Muse — cập nhật Hoạt động.* | "Từ bản một chấm một chấm sáu sáu, mở Firefox bằng nút tam giác, đăng nhập rồi đóng cửa sổ là bảng tự cập nhật trạng thái, không phải bấm thêm nút vòng tròn." |

#### Chương 11 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab Tạo Image với 3 prompt, hai tài khoản (một hết phiên, một tốt), bấm **▶ Bắt đầu**. | "Giờ xử lý một lượt chạy thật có lỗi, từ đầu đến cuối." |
| 2 | Kết quả: một dòng *Dính người nổi tiếng — bỏ tên riêng*, Nhật ký có tài khoản hết phiên. | "Có hai lỗi: một prompt dính người nổi tiếng, một tài khoản hết phiên." |
| 3 | Sửa prompt. Sang Tài Khoản, Reload cookie/Đăng nhập tự động cho tài khoản hết phiên, bật **Dùng**. | "Sửa prompt, đăng nhập lại tài khoản hết phiên, bật lại Dùng." |
| 4 | Quay lại Tạo Image, bấm **🔄 Chạy lại tất cả task lỗi** rồi **▶ Bắt đầu**: tất cả ✅. | "Bấm Chạy lại tất cả task lỗi, rồi Bắt đầu. Tất cả đã ra ảnh." |

Nếu trong lượt chạy thật có dòng 😴 hoặc 🌐 đổi IP thì zoom vào và đọc thêm: "Đây là tài khoản tự nghỉ vì bị Google siết, tool tự chạy tiếp."

#### Chương 12 · Lỗi lạ và gửi hỗ trợ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ảnh dựng câu *Tool chưa có mô tả cho mã này — gửi log kèm file loi_tao_anh_da_tk.txt cho dev.* | "Gặp câu Tool chưa có mô tả cho mã này, hoặc lỗi bạn không hiểu, thì gửi cho bên hỗ trợ." |
| 2 | Khung Nhật ký → **Chép toàn bộ**, dán vào tin nhắn (mờ nội dung). | "Chép toàn bộ nhật ký của tab đang lỗi." |
| 3 | Thư mục tool: chọn `logs`, `app_debug.log`, `crash.log`, `loi_tao_anh_da_tk.txt` → chuột phải → nén zip. Khoanh `data`, `profiles`, `app_data.json` với dấu gạch đỏ. | "Nén thư mục logs và các file app debug, crash log, lỗi tạo ảnh. Tuyệt đối không gửi data, profiles hay file app data, vì chúng chứa mật khẩu và phiên đăng nhập của bạn." |
| 4 | Bấm **💬 Hỗ trợ** ở thanh bên trái, Fanpage mở ra. | "Gửi kèm ảnh chụp màn hình và số phiên bản qua Fanpage." |
| 5 | Màn kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V21 · `api-server` · Bật API Server và gọi API

- **Trang web**: Công cụ → API Server
- **Độ dài**: khoảng 11–13 phút (chia chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68, ít nhất 2 tài khoản Google demo (ví dụ `ten.demo@gmail.com`) đã đăng nhập và **đang tích** ở tab **Tài Khoản**. Nếu quay cảnh Tài Khoản thì làm mờ email.
  - Máy đã cài Python, đã chạy `pip install requests`. Một thư mục trống `D:\demo-api\` có sẵn file ảnh `mau.png` (ảnh một nhân vật bất kỳ, tự chụp hoặc tự tạo).
  - Mở sẵn **cmd** (Command Prompt, không phải PowerShell) và Notepad hoặc VS Code.
  - Trước khi quay: tab API Server ở trạng thái mới (ô khoá trống, cổng 5199, luồng 2, model `banana2`, tỉ lệ `1:1`, bỏ tích **Tự bật khi mở tool**). Thư mục `api_output` trống.
  - **Bảo mật**: mọi cảnh lộ khoá API (ô khoá sau khi bấm 👁, khung hướng dẫn, lệnh curl trong cmd, file Python) phải **làm mờ khi dựng**. Quay xong bấm <kbd>Tạo khoá mới</kbd> → **Yes** để khoá trong video hết hiệu lực.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Chuẩn bị · 01:00 Máy chủ · 02:30 Khoá API · 03:50 Mặc định · 05:00 Bật / tắt và trạng thái · 06:40 Cách gọi và nhật ký · 08:20 Làm thật từ đầu đến cuối · 10:40 Lỗi hay gặp · 12:20 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | cmd chạy `python tao_anh.py`, vài chục giây sau thư mục `D:\demo-api\` hiện `anh_0.png` (chú chó phi hành gia trên sao Hỏa). Mở ảnh toàn màn hình. | "Một dòng lệnh từ script của bạn, tool tạo ảnh 4K và trả về tận nơi. Đó là API Server." |
| 2 | Cắt nhanh sang tab **🔌 API Server**, dòng trạng thái **🟢 Đang chạy — sẵn sàng nhận lệnh**, nhật ký có dòng `✅ … · 1/1 ảnh`. | "Trong video này mình đi qua từng nút của tab API Server, rồi làm thật một lượt từ đầu đến cuối." |

#### Chương 1 · Chuẩn bị

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **👤 Tài Khoản**, hai tài khoản đang tích (email làm mờ). | "API dùng chính các tài khoản Google đang tích ở tab Tài Khoản. Mỗi ảnh tạo qua API là tiêu credit thật của bạn." |
| 2 | Tab Tài Khoản → **🎭 Muse AI** và **💬 ChatGPT** lướt qua. | "Muốn gọi model muse hay chatgpt thì cần thêm tài khoản ở hai mục này. Hai bên này có kho tài khoản riêng." |
| 3 | cmd gõ `pip install requests`, hiện *Successfully installed* hoặc *already satisfied*. | "Nếu bạn gọi bằng Python, cài sẵn thư viện requests." |
| 4 | Thanh bên trái, bấm **🔌 API Server**. Cả tab hiện ra, khoanh hai cột. | "Mở tab API Server. Bên trái là cấu hình và nút bật tắt. Bên phải là hướng dẫn cách gọi và nhật ký." |

#### Chương 2 · Vùng 1 · MÁY CHỦ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ vào thẻ **1 · MÁY CHỦ**. | "Vùng một là máy chủ, gồm ba ô." |
| 2 | Bấm ô **Nghe ở**, xổ ra hai lựa chọn *Chỉ máy này (127.0.0.1)* và *Mở ra mạng ngoài (0.0.0.0)*. Rê chuột hiện tooltip. | "Ô Nghe ở chọn ai được gọi vào. Chỉ máy này là an toàn nhất: chỉ chương trình trên chính máy bạn gọi được." |
| 3 | Chọn *Mở ra mạng ngoài (0.0.0.0)*. Hộp **Mở ra mạng ngoài** hiện lên. Phóng to câu cảnh báo. | "Chọn Mở ra mạng ngoài thì máy khác trong mạng, thậm chí cả Internet, gọi được vào. Tool cảnh báo ngay: lúc này khoá API là thứ duy nhất ngăn người lạ tiêu credit của bạn." |
| 4 | Bấm OK, chọn lại *Chỉ máy này (127.0.0.1)*. | "Chỉ dùng khi máy khác, ví dụ máy chạy n8n, cần gọi vào. Video này mình để Chỉ máy này." |
| 5 | Chỉ ô **Cổng** = 5199, rê chuột hiện tooltip *Tránh 5124…*. Lăn chuột trên ô, số không đổi. | "Ô Cổng mặc định 5199. Chỉ đổi khi cổng này bị chương trình khác chiếm. Tránh cổng 5124 vì đó là cầu nối của extension. Lăn chuột lên ô không đổi số, để khỏi đổi nhầm." |
| 6 | Chỉ ô **Luồng** = 2, rê chuột hiện tooltip *…429…*. | "Ô Luồng là số lệnh xử lý cùng lúc, từ một đến sáu, mặc định hai. Đặt cao quá Google sẽ siết và tài khoản bị cho nghỉ." |
| 7 | Chú thích chữ trên màn hình: "Lệnh cùng nhà cung cấp vẫn làm lần lượt". | "Lưu ý: các lệnh cùng dùng Google Flow vẫn được làm lần lượt cho khỏi lẫn model. Luồng giúp lệnh Flow và lệnh ChatGPT hay Muse chạy song song." |

#### Chương 3 · Vùng 2 · KHOÁ API

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **Khoá** đang trống với chữ mờ *Bấm "Tạo khoá mới"*. | "Vùng hai là khoá API. Ô đang trống, tool nhắc bấm Tạo khoá mới." |
| 2 | Bấm **Tạo khoá mới**. Ô điền chuỗi chấm, nhật ký bên phải hiện *🔑 Đã tạo khoá mới*. | "Bấm Tạo khoá mới. Tool sinh một khoá ngẫu nhiên, đủ dài, lưu luôn." |
| 3 | Bấm **👁**: khoá hiện chữ (bắt đầu `lvc_`). **LÀM MỜ** phần sau `lvc_`. Bấm 👁 lần nữa, khoá che lại. | "Nút con mắt để hiện hoặc che khoá. Xem xong nhớ che lại, nhất là khi chia sẻ màn hình." |
| 4 | Bấm **📋**. Nhật ký hiện *📋 Đã chép khoá API*. | "Nút kẹp giấy chép khoá để dán sang hệ thống của bạn." |
| 5 | Bấm **Tạo khoá mới** lần nữa. Hộp **Tạo khoá mới** hiện: *Khoá cũ sẽ NGỪNG dùng được ngay…*. Phóng to. | "Bấm Tạo khoá mới khi đã có khoá, tool hỏi lại: khoá cũ ngừng dùng ngay, hệ thống nào đang gọi bằng khoá cũ sẽ nhận lỗi bốn trăm lẻ một." |
| 6 | Bấm **No**, khoá giữ nguyên. | "Bấm No để giữ. Chỉ đổi khoá khi khoá bị lộ." |
| 7 | Chỉ dòng chữ cảnh báo dưới nút. | "Dòng dưới nhắc: ai có khoá là tạo được ảnh bằng tài khoản của bạn. Đừng dán khoá lên mã nguồn công khai." |
| 8 | Chú thích: "Có thể dán khoá cũ của hệ thống bạn vào ô — tool lưu ngay". | "Nếu hệ thống của bạn đã có sẵn khoá, dán thẳng vào ô cũng được. Tool lưu ngay khi bạn sửa." |

#### Chương 4 · Vùng 3 · MẶC ĐỊNH KHI LỆNH KHÔNG GHI RÕ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ thẻ **3 · MẶC ĐỊNH KHI LỆNH KHÔNG GHI RÕ**. | "Vùng ba là giá trị mặc định. Lệnh gửi vào không ghi model hay tỉ lệ thì tool lấy ở đây." |
| 2 | Bấm ô **Model**, xổ ra `banana2`, `bananapro`, `bananalite`, `imagen4`, `muse`, `chatgpt`. | "Ô Model có sáu lựa chọn. Bốn cái đầu chạy trên Google Flow. muse dùng tài khoản Muse AI, chatgpt dùng tài khoản ChatGPT." |
| 3 | Chú thích bảng nhỏ: upscale chỉ banana2 / bananapro / bananalite; imagen4 không nhận ảnh tham chiếu. | "Chỉ ba model banana upscale được hai K, bốn K. imagen4 không nhận ảnh tham chiếu." |
| 4 | Giữ `banana2`. | "Model mặc định còn quyết định tool chuẩn bị tài khoản nào ngay lúc bật. Nhà cung cấp khác chỉ được chuẩn bị khi có lệnh đầu tiên, nên lệnh đó sẽ chậm hơn." |
| 5 | Bấm ô **Tỉ lệ**: `1:1`, `9:16`, `16:9`. Giữ `1:1`. | "Ô Tỉ lệ có vuông, dọc và ngang. Chọn theo nơi bạn đăng ảnh." |
| 6 | Chỉ ô **Lưu ảnh** (đường dẫn `…\api_output`), thử click vào ô không gõ được. | "Ô Lưu ảnh là thư mục chứa ảnh API tạo ra, mặc định là api output cạnh tool. Ô này chỉ để xem." |
| 7 | Bấm **📁**, hộp **Thư mục lưu ảnh của API** mở. Chọn `D:\demo-api\output`, bấm **Select Folder**. Ô đổi đường dẫn. | "Muốn đổi thì bấm nút thư mục. Chọn xong tool lưu ngay." |
| 8 | Chú thích: "Ảnh tham chiếu gửi lên cũng nằm ở đây (ref_…png), không tự xoá". | "Ảnh tham chiếu người gọi gửi lên cũng lưu ở đây và không tự xoá. Thỉnh thoảng nhớ dọn." |

#### Chương 5 · Bật / tắt và trạng thái

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ dòng **Đang tắt** dưới nút. | "Dưới cùng là nút bật và dòng trạng thái. Lúc này đang tắt." |
| 2 | Bấm **▶  Bật máy chủ**. Nút đổi thành **■  Tắt máy chủ**. Dòng trạng thái **🟡 Đang chạy — chuẩn bị tài khoản (mở trình duyệt lấy cookie)…**. Nhật ký: `✅ API bật: http://127.0.0.1:5199/v1  (2 luồng)`, `🚀 Đang chuẩn bị 2 tài khoản Google Flow cho API…`. | "Bấm Bật máy chủ. Máy chủ mở ngay, còn tài khoản thì đang được chuẩn bị, trạng thái màu vàng. Bước này có thể mở trình duyệt lấy cookie, mất vài chục giây." |
| 3 | Chờ (tua nhanh) tới **🟢 Đang chạy — sẵn sàng nhận lệnh**. Nhật ký: `✅ Google Flow sẵn sàng nhận lệnh — 2 tài khoản`. | "Trạng thái xanh là sẵn sàng nhận lệnh." |
| 4 | Khoanh dòng thứ hai: `http://127.0.0.1:5199/v1 · đang chờ 0 · xong 0 · hỏng 0`. | "Dòng thứ hai là địa chỉ để gọi, và ba con số: lệnh đang chờ, đã xong, bị hỏng." |
| 5 | Rê chuột qua **Nghe ở**, **Cổng**, **Luồng**, **Khoá**, **Tạo khoá mới**, **Model**, **Tỉ lệ**: tất cả mờ. | "Khi máy chủ đang chạy, các ô này bị khoá. Muốn đổi thì tắt máy chủ trước." |
| 6 | Bấm **■  Tắt máy chủ**. Trạng thái về **Đang tắt**, nhật ký `🛑 API đã tắt`. Bấm **▶  Bật máy chủ** lại, chờ 🟢. | "Bấm Tắt máy chủ, mọi lệnh đang chờ sẽ bị huỷ. Tắt rồi bật lại cũng là cách áp dụng khoá mới, thư mục mới, hoặc tài khoản vừa tích thêm." |
| 7 | Chỉ ô **Tự bật khi mở tool**, rê chuột hiện tooltip. Tích vào. | "Ô Tự bật khi mở tool: mở tool là máy chủ chạy luôn, không cần vào tab này. Chỉ tích khi máy này đúng là máy chủ tạo ảnh của bạn." |
| 8 | Bỏ tích lại (giữ máy quay sạch). | "Tool nhớ khoá và mọi cài đặt sau khi tắt mở lại." |

#### Chương 6 · Cột phải · Cách gọi và Nhật ký

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cuộn khung hướng dẫn dưới chữ **Cách gọi**: dòng `Authorization: Bearer lvc_xxxxxx…` (**LÀM MỜ**), bảng **Đường dẫn**. | "Cột phải là bảng tra ngay trong tool. Đầu tiên là header khoá, tool chỉ hiện mười ký tự đầu. Mình vẫn làm mờ cho chắc." |
| 2 | Khoanh lần lượt 6 dòng đường dẫn: `GET /v1/health`, `GET /v1/models`, `POST /v1/images`, `GET /v1/images/<id>`, `…/file/<n>`, `DELETE /v1/images/<id>`. | "Sáu đường dẫn: health xem tình trạng, không cần khoá. models xem model dùng được. POST images để tạo ảnh. Hỏi tiến độ bằng id, tải từng file ảnh, và xoá việc khi xong." |
| 3 | Cuộn tới **Thân của POST /v1/images**, khoanh các trường `prompt`, `so_luong`, `model`, `ty_le`, `upscale`, `anh_tham_chieu`, `cho`. | "Lệnh tạo ảnh chỉ bắt buộc prompt. Số lượng từ một đến tám. Upscale bỏ trống, hai K hoặc bốn K. Ảnh tham chiếu tối đa ba. Cho bằng true là đợi xong mới trả." |
| 4 | Cuộn tới **Cần biết**. | "Mục Cần biết nhắc: mỗi ảnh mất hai mươi đến bốn mươi giây, đặt timeout ít nhất sáu trăm giây." |
| 5 | Bấm **Chép lệnh curl**. Nhật ký `📋 Đã chép lệnh curl`. Dán vào Notepad (**LÀM MỜ** khoá). | "Nút Chép lệnh curl chép sẵn một lệnh đầy đủ địa chỉ, khoá, model, tỉ lệ. Lệnh này viết cho cmd của Windows, dán vào PowerShell sẽ lỗi." |
| 6 | Bấm **Chép mã Python**. Nhật ký `📋 Đã chép mã Python`. Dán vào file mới `tao_anh.py` (**LÀM MỜ** khoá). Cuộn qua ba phần: text → ảnh, tải ảnh, ảnh → ảnh. | "Nút Chép mã Python chép đoạn mã mẫu ba phần: tạo ảnh từ chữ, tải ảnh về, và tạo ảnh từ ảnh mẫu tên mau chấm png." |
| 7 | Khoanh `"upscale": "4K"` trong mã. Chú thích: "Model imagen4 / muse / chatgpt → xoá dòng upscale". | "Lưu ý: mã mẫu luôn xin upscale bốn K. Nếu model mặc định là imagen4, muse hay chatgpt thì xoá phần upscale, không lệnh sẽ bị từ chối." |
| 8 | Chỉ khung **Nhật ký**: các dòng có giờ. | "Phía dưới là Nhật ký: bật tắt, chuẩn bị tài khoản, từng lệnh xong hay hỏng. Bên gọi báo lỗi thì xem ở đây trước." |
| 9 | Bấm **Xóa** cạnh chữ Nhật ký, khung trống. | "Nút Xóa chỉ xoá chữ hiển thị, máy chủ vẫn chạy bình thường." |

#### Chương 7 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trình duyệt mở `http://127.0.0.1:5199/v1/health`, JSON hiện `"dang_chay": true, "san_sang": true`. | "Thử trước bằng trình duyệt: mở địa chỉ health. Thấy san sang bằng true là máy chủ sẵn sàng. Đường này không cần khoá." |
| 2 | Lưu `tao_anh.py` trong `D:\demo-api\`. cmd: `cd /d D:\demo-api` rồi `python tao_anh.py`. | "Lưu đoạn mã Python vào thư mục có ảnh mẫu, rồi chạy." |
| 3 | Chuyển sang tab API Server: trạng thái `đang chờ 1`, nhật ký chạy. | "Bên tool, số lệnh đang chờ tăng lên một." |
| 4 | Tua nhanh. cmd in `xong`. Nhật ký `✅ <id> · 1/1 ảnh · …s`. Dòng trạng thái `xong 1`. | "Khoảng nửa phút sau, cmd in chữ xong, nhật ký ghi một trên một ảnh." |
| 5 | Mở `D:\demo-api\anh_0.png`, xem thuộc tính ảnh 4K. | "Ảnh đã tải về, đúng bốn K." |
| 6 | Tiếp tục: phần ảnh → ảnh chạy (tua), mở thư mục **Lưu ảnh** thấy ảnh mới và file `ref_…png`. | "Phần thứ hai gửi kèm ảnh mẫu, ra ảnh cùng nhân vật trong rừng tuyết. Ảnh mẫu được lưu trong thư mục Lưu ảnh." |
| 7 | cmd dán lệnh từ **Chép lệnh curl** (**LÀM MỜ** khoá), Enter, chờ JSON trả về với `"trang_thai": "xong"` và `url` ảnh. | "Không dùng Python? Dán lệnh curl vào cmd cũng ra kết quả, kèm đường dẫn tải ảnh." |
| 8 | Chú thích: "Máy khác gọi vào → Nghe ở = Mở ra mạng ngoài, thay 127.0.0.1 bằng IP máy này". | "Muốn máy khác gọi vào, tắt máy chủ, chọn Mở ra mạng ngoài, bật lại, và thay một hai bảy chấm không chấm không chấm một bằng IP nội bộ của máy này." |

#### Chương 8 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tắt máy chủ, xoá trắng ô **Khoá**, bấm **▶  Bật máy chủ**. Hộp **Không bật được**: *Chưa có khoá API. Bấm "Tạo khoá mới" trước khi bật.* | "Lỗi một: Chưa có khoá API. Bấm Tạo khoá mới rồi bật lại." |
| 2 | Mở bản tool thứ hai (hoặc chương trình khác chiếm 5199), bấm Bật. Hộp: *Cổng 5199 đang bị chương trình khác dùng. Đổi cổng khác.* | "Lỗi hai: cổng đang bị chương trình khác dùng. Thường do mở hai bản tool. Tắt bớt, hoặc đổi cổng." |
| 3 | Bỏ tích hết tài khoản ở tab Tài Khoản, bật máy chủ. Trạng thái **🔴 Đang chạy nhưng KHÔNG tạo được ảnh: Chưa tích tài khoản nào ở tab Tài Khoản — API không có tài khoản Google Flow để tạo ảnh.** | "Lỗi ba: trạng thái đỏ, chưa tích tài khoản nào. Tích tài khoản ở tab Tài Khoản rồi tắt bật lại máy chủ." |
| 4 | cmd chạy curl với khoá sai một ký tự. Kết quả `{"ok": false, "loi": "Thiếu hoặc sai khoá API.", …}`. | "Lỗi bốn: Thiếu hoặc sai khoá API, mã bốn trăm lẻ một. Kiểm tra lại khoá, nhất là sau khi bạn vừa tạo khoá mới." |
| 5 | Đổi model mặc định sang `chatgpt`, chép curl, chạy. Kết quả `Model "chatgpt" không upscale được.` | "Lỗi năm: model không upscale được. Xoá phần upscale trong lệnh, hoặc dùng banana." |
| 6 | Dán lệnh curl vào PowerShell, báo lỗi cú pháp. | "Lỗi sáu: dán lệnh curl vào PowerShell. Lệnh của tool dành cho cmd, mở cmd mà dán." |
| 7 | Nhật ký dòng `⚠️ <id>: upscale 4K hỏng (…) — giữ ảnh gốc`. | "Upscale hỏng thì tool vẫn trả ảnh gốc, lý do ghi trong nhật ký." |
| 8 | Màn hình kết, logo LVC Media. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V22 · `ai-assistant` · Cho Claude, Cursor điều khiển tool

- **Trang web**: Công cụ → Trợ lý AI (MCP)
- **Độ dài**: khoảng 10–12 phút (chia chương)
- **Chuẩn bị**:
  - Tool bản 1.1.68, ít nhất 1 tài khoản Google demo đã đăng nhập và đang tích ở tab **Tài Khoản**. Tab **Tạo Image** để trống bảng prompt.
  - **Cursor** đã cài (trợ lý dùng để quay chính). Máy có Claude Desktop và/hoặc Claude Code để quay cảnh nút **Cài** và **Chép lệnh Claude Code**. *Quay thử trước*: sau khi bấm Cài, mở trợ lý xem đã thấy `lvc-image-gen` với 14 tool chưa. Trợ lý nào không nhận thì không đưa vào cảnh "làm thật".
  - Một file `5-prompt.txt` có 5 prompt đánh số `1.` … `5.` (prompt tả cảnh đơn giản, không tên người thật).
  - Trước khi quay: tab Trợ lý AI ở trạng thái mới (ô khoá trống, cổng 5200, bỏ tích **Tự bật khi mở tool**), các dòng trợ lý đều **chưa cài** (bấm **Gỡ** nếu cần).
  - Khi xin trợ lý đổi cài đặt, chỉ xin đổi **tỉ lệ**, không xin đổi model (đang chờ chủ dự án xác nhận model `banana2` qua trợ lý).
  - **Bảo mật**: khoá kết nối lộ ở ô khoá (tool tự hiện khoá sau khi tạo), ở **toàn bộ khung hướng dẫn bên phải** (lệnh Claude Code và JSON hiện khoá đầy đủ), trong file cấu hình và cài đặt MCP của Cursor. **Làm mờ tất cả khi dựng**, rồi quay xong bấm **Tắt máy chủ** → **Tạo khoá mới** → **Cài lại** để khoá trong video hết hiệu lực.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Trợ lý AI là gì · 01:00 Máy chủ · 02:00 Khoá kết nối · 03:00 Bật / tắt và trạng thái · 04:20 Cài vào trợ lý · 06:00 Cách nối tay và nhật ký · 07:20 Làm thật từ đầu đến cuối · 09:40 Lỗi hay gặp · 11:00 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Màn hình chia đôi: trái là Cursor, gõ *"Thêm 5 prompt trong file này vào tab Tạo Image, tỉ lệ 16:9, rồi chạy"*. Phải là tab **Tạo Image** tự hiện 5 dòng, rồi cột trạng thái bắt đầu chạy. | "Bạn chỉ nói một câu trong khung chat, trợ lý AI tự thêm prompt, đổi tỉ lệ và bấm chạy trên chính tool của bạn." |

#### Chương 1 · Trợ lý AI là gì

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **🧩 Trợ lý AI**. Tiêu đề **Trợ lý AI điều khiển tool (MCP)** và dòng mô tả. | "Mở mục Trợ lý AI. Mục này cho Claude, Cursor hoặc Antigravity điều khiển tool ngay trong khung chat. Tên kỹ thuật là MCP." |
| 2 | Chú thích so sánh: API Server = lệnh vào, ảnh ra · Trợ lý AI = điều khiển các tab. | "Khác API Server: API Server là lệnh vào, ảnh ra. Trợ lý AI thì bấm đúng các nút trong tab, như bạn tự bấm. Hai thứ dùng cổng và khoá riêng." |
| 3 | Khoanh hai cột. | "Bên trái là cấu hình và phần cài vào trợ lý. Bên phải là cấu hình để dán tay, danh sách công cụ và nhật ký." |

#### Chương 2 · Vùng 1 · MÁY CHỦ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm ô **Nghe ở**: *Chỉ máy này (127.0.0.1)*, *Mọi máy trong mạng (0.0.0.0)*. | "Ô Nghe ở: trợ lý chạy trên cùng máy thì để Chỉ máy này." |
| 2 | Chọn *Mọi máy trong mạng (0.0.0.0)*, hộp **Mở ra mạng ngoài** hiện. Phóng to. Bấm OK, chọn lại *Chỉ máy này*. | "Chọn Mọi máy trong mạng thì tool cảnh báo: ai có khoá là điều khiển được tool và tiêu credit của bạn. Chỉ bật khi thật sự cần." |
| 3 | Chỉ ô **Cổng** = 5200. | "Ô Cổng mặc định năm nghìn hai trăm, khác cổng của API Server nên hai thứ chạy cùng lúc được. Chỉ đổi khi cổng bị chiếm." |

#### Chương 3 · Vùng 2 · KHOÁ KẾT NỐI

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ ô **Khoá** trống, chữ mờ *Bấm "Tạo khoá mới"*. | "Vùng hai là khoá kết nối, giống mật khẩu giữa trợ lý và tool." |
| 2 | Bấm **Tạo khoá mới**. Khoá tự hiện chữ, bắt đầu `lvcmcp_` (**LÀM MỜ**). Nhật ký: *🔑 Đã tạo khoá mới — bấm Cài lại ở các trợ lý đã cài*. | "Bấm Tạo khoá mới. Khoá hiện ra ngay để bạn thấy. Lưu ý: nút này không hỏi lại, bấm là khoá cũ bị thay." |
| 3 | Bấm **👁**, khoá che lại. | "Bấm con mắt để che khoá trước khi chia sẻ màn hình." |
| 4 | Bấm **📋**. Nhật ký *📋 Đã chép khoá kết nối*. | "Nút kẹp giấy chép khoá, dùng khi bạn tự cấu hình trợ lý." |
| 5 | Chỉ dòng chữ cam dưới nút. | "Dòng chữ cam nhắc: ai có khoá là điều khiển được tool của bạn. Giữ kín." |

#### Chương 4 · Bật / tắt và trạng thái

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **▶  Bật máy chủ**. Nút đổi **■  Tắt máy chủ**. Trạng thái **🟢 Đang chạy — http://127.0.0.1:5200/mcp** / *14 tool · đã gọi 0 · hỏng 0*. Nhật ký `✅ MCP bật: … · 14 tool`. | "Bấm Bật máy chủ. Trạng thái xanh, kèm địa chỉ và số công cụ: mười bốn công cụ." |
| 2 | Khoanh *đã gọi 0 · hỏng 0*. | "Đã gọi là số lần trợ lý dùng công cụ. Hỏng là số lần công cụ báo lỗi." |
| 3 | Rê qua **Nghe ở**, **Cổng**, **Khoá**, **Tạo khoá mới**: đều mờ. | "Khi đang chạy, các ô này bị khoá. Muốn đổi cổng hay khoá thì tắt máy chủ trước." |
| 4 | Tích **Tự bật khi mở tool**. | "Dùng trợ lý hằng ngày thì tích Tự bật khi mở tool. Tắt tool là trợ lý mất kết nối, nên ô này rất tiện." |

#### Chương 5 · Vùng 3 · CÀI VÀO TRỢ LÝ

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Khoanh 4 dòng: **Claude Desktop**, **Claude Code**, **Cursor**, **Antigravity**, đều *chưa cài* (xám), nút **Gỡ** mờ. | "Vùng ba có bốn trợ lý. Chữ xám chưa cài. Nút Gỡ chỉ bấm được khi đã cài." |
| 2 | Rê chuột lên dòng **Cursor**: tooltip *Cài xong bấm Reload Window trong Cursor.* và đường dẫn `…\.cursor\mcp.json`. | "Rê chuột lên một dòng để xem tool sẽ ghi vào file nào và cần làm gì sau khi cài." |
| 3 | Bấm **Cài** ở dòng **Cursor**. Hộp **Đã cài**: *Đã ghi cấu hình vào: …mcp.json … Mở lại trợ lý đó là dùng được ngay.* (đường dẫn có tên người dùng → **LÀM MỜ** nếu lộ tên thật). Bấm OK. Chữ đổi **đã cài** (xanh), nút **Gỡ** sáng. | "Bấm Cài cạnh Cursor. Tool tự ghi cấu hình, không phải gõ lệnh. Hộp báo đã ghi vào đâu, và nếu có file cũ thì có cả bản sao lưu." |
| 4 | Rê lên dòng **Antigravity**: tooltip *Đường dẫn cấu hình của bên này chưa chắc chắn — cài xong nhớ kiểm lại trong app đó.* | "Riêng Antigravity, đường dẫn cấu hình mỗi bản một khác. Không cài được thì dùng nút Chép JSON bên phải." |
| 5 | Chú thích bảng: Claude Desktop → khởi động lại · Claude Code → mở phiên mới · Cursor → Reload Window. | "Cài xong: Claude Desktop phải khởi động lại, Claude Code mở phiên mới, Cursor bấm Reload Window." |
| 6 | Bấm **Gỡ** ở dòng Cursor. Nhật ký `🗑️ Đã gỡ khỏi cursor`, chữ về **chưa cài**. Bấm **Cài** lại. | "Nút Gỡ xoá đúng mục của tool khỏi cấu hình trợ lý, các mục khác giữ nguyên. Nút này không hỏi lại. Mình cài lại để dùng tiếp." |
| 7 | Tắt máy chủ, bấm **Tạo khoá mới**: dòng Cursor đổi thành **cần cài lại** (cam), nút đổi chữ **Cài lại**. Bấm **Cài lại**, bật lại máy chủ. | "Đổi khoá thì dòng trợ lý chuyển sang cần cài lại màu cam. Bấm Cài lại là xong." |

#### Chương 6 · Cột phải · Cách nối vào trợ lý và Nhật ký

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Khung hướng dẫn: mục **Claude Code** (lệnh `claude mcp add …`) và **Cursor · Antigravity** (khối JSON). **LÀM MỜ** toàn bộ khoá. | "Bên phải là cấu hình để dán tay. Khung này hiện khoá đầy đủ, đừng chụp gửi ai." |
| 2 | Bấm **Chép lệnh Claude Code**. Nhật ký `📋 Đã chép lệnh Claude Code`. Dán vào cửa sổ lệnh, Enter, hiện thông báo đã thêm (**LÀM MỜ**). | "Dùng Claude Code thì bấm Chép lệnh Claude Code, dán vào cửa sổ lệnh rồi Enter." |
| 3 | Bấm **Chép JSON (Cursor · Antigravity)**. Nhật ký `📋 Đã chép cấu hình JSON`. Dán vào Notepad (**LÀM MỜ**). | "Nút Chép JSON cho Cursor, Antigravity hoặc trợ lý khác có mục MCP." |
| 4 | Cuộn tới bảng **14 tool trợ lý dùng được**. Khoanh `image_add_prompts`, `image_start`, `sub_to_slide_start`, `script_to_video_start`. | "Đây là mười bốn công cụ trợ lý dùng được: xem tình trạng, thêm và xoá prompt, đổi cài đặt, chạy và dừng ở ba tab Tạo Image, Phụ đề âm thanh ra Video, Kịch Bản ra Video." |
| 5 | Khoanh chữ **TIÊU CREDIT THẬT** trong mô tả `image_start`. | "Công cụ nào có chữ tiêu credit thật là tốn tiền thật. Trợ lý được dặn hỏi bạn trước khi gọi." |
| 6 | Cuộn tới **Cần biết**. | "Mục Cần biết nhắc: máy chủ phải đang bật, đổi khoá hay đổi cổng thì phải cài lại." |
| 7 | Chỉ khung **Nhật ký**, bấm **Xóa**. | "Nhật ký ghi mọi việc trợ lý làm trên tool. Nút Xóa chỉ xoá chữ hiển thị." |

#### Chương 7 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Cursor → bấm **Reload Window**. Mở Cursor Settings → MCP: thấy `lvc-image-gen` chấm xanh, 14 tools. | "Sang Cursor, Reload Window. Trong phần MCP đã thấy lvc image gen với mười bốn công cụ." |
| 2 | Chat Cursor: *"Tool đang thế nào?"*. Cursor gọi `lvc_status`, trả về phiên bản 1.1.68 và tài khoản đang bật (**LÀM MỜ** email). Tab Trợ lý AI: nhật ký `🔌 lvc_status ✓`, *đã gọi 1*. | "Hỏi thử: tool đang thế nào. Trợ lý gọi công cụ xem tình trạng, nhật ký bên tool ghi lại ngay." |
| 3 | Dán nội dung `5-prompt.txt` vào chat: *"Thêm 5 prompt này vào tab Tạo Image, đặt tỉ lệ 16:9"*. Cursor gọi `image_add_prompts` rồi `image_set_settings`. Cắt sang tool: tab **Tạo Image** hiện 5 dòng, tỉ lệ đổi sang 16:9. | "Giao việc thật: thêm năm prompt, đặt tỉ lệ mười sáu chín. Bên tool, bảng Tạo Image có ngay năm dòng, tỉ lệ đã đổi." |
| 4 | Chat: *"Chạy đi"*. Cursor hỏi xác nhận trước khi gọi `image_start` (khung **Run tool**). Khoanh. | "Bảo chạy. Lệnh này tiêu credit thật, nên trợ lý hỏi bạn trước. Bấm đồng ý." |
| 5 | Bấm chạy. Tab Tạo Image bắt đầu tạo ảnh. Nhật ký `🔌 image_start ✓`. | "Tool bắt đầu tạo ảnh, đúng như bạn tự bấm nút." |
| 6 | Tua nhanh. Chat: *"Xong chưa?"*. Cursor gọi `image_list_prompts`, báo 5/5 xong kèm đường dẫn ảnh. | "Hỏi tiến độ bất cứ lúc nào. Trợ lý đọc bảng và báo bao nhiêu ảnh đã xong, nằm ở đâu." |
| 7 | Chú thích: "Trợ lý điều khiển được cả tab chưa từng mở". | "Trợ lý còn điều khiển được cả tab bạn chưa từng mở, ví dụ Kịch Bản ra Video: điền ý tưởng rồi chạy từ bước bạn muốn." |

#### Chương 8 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tắt máy chủ, xoá trắng ô **Khoá**, bấm **▶  Bật máy chủ**. Hộp **Không bật được**: *Chưa có khoá MCP. Bấm "Tạo khoá mới" trước.* | "Lỗi một: Chưa có khoá MCP. Tạo khoá mới rồi bật lại." |
| 2 | Ô khoá vẫn trống, bấm **Cài** ở một dòng. Hộp **Chưa có khoá**: *Bấm "Tạo khoá mới" trước khi cài vào trợ lý.* | "Lỗi hai: bấm Cài khi chưa có khoá. Tạo khoá trước." |
| 3 | Bấm Bật khi cổng 5200 bị chiếm. Hộp: *Cổng 5200 đang bị chương trình khác dùng. Đổi cổng khác.* | "Lỗi ba: cổng bị chiếm. Đổi cổng, bật lại, rồi bấm Cài lại ở các trợ lý." |
| 4 | Tắt máy chủ trong tool, hỏi Cursor một câu: Cursor báo không kết nối được. | "Lỗi bốn: trợ lý báo không kết nối được. Kiểm tra máy chủ có đang xanh không, dòng trợ lý có đúng là đã cài, và đã khởi động lại trợ lý chưa." |
| 5 | Bật máy chủ, bảo Cursor *"chạy tạo ảnh"* khi bảng trống. Cursor đọc lỗi *Bảng chưa có prompt nào — gọi image_add_prompts trước.* Nhật ký `⚠️ image_start: …`, *hỏng 1*. | "Lỗi năm: bảng chưa có prompt. Bảo trợ lý thêm prompt trước. Lỗi kiểu này hiện trong nhật ký và số hỏng tăng lên." |
| 6 | Dòng trợ lý chữ **không đọc được** (đỏ), rê chuột thấy *Tệp cấu hình đang KHÔNG phải JSON hợp lệ…* | "Lỗi sáu: file cấu hình của trợ lý bị hỏng. Tool không ghi đè lên nó. Sửa hoặc xoá file đó rồi Cài lại, hoặc dùng nút Chép JSON để dán tay." |
| 7 | Màn hình kết, logo LVC Media. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V23 · `proxy-pool` · Kho proxy: mỗi tài khoản một IP, chạy không bị chặn

- **Trang web**: Tài khoản → Kho proxy & cookie YouTube (phần Kho proxy)
- **Độ dài**: khoảng 13–15 phút (chương 0–13)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. Tab **👤 Tài Khoản → 🎬 Google Flow** có **3 tài khoản demo** ✅ Hoạt động, bật **Dùng** (`ten.demo1@gmail.com` … `ten.demo3@gmail.com`). Tài khoản `demo3` gán sẵn **proxy riêng** (chuột phải → **🔑 Đổi proxy…**), hai tài khoản kia để trống proxy.
  - **4 proxy thật** mua để quay (2 dạng `ip:port`, 2 dạng `ip:port:user:pass`) chép sẵn vào Notepad. Thêm vào cuối danh sách: **một dòng trùng** (chép lại proxy thứ nhất), **một dòng rác** `abc`, **một proxy chết** `1.2.3.4:9999`.
  - Kho proxy **trống** lúc bắt đầu (nếu có sẵn thì mở kho → **Xoá hết** trước khi quay).
  - Tab **🔥 Tạo Image** có một tác vụ 10–20 prompt ngắn (dùng lại bộ prompt của V12).
  - Tab **🎞️ Phụ đề/âm thanh → Video** có ít nhất một dòng trong hàng đợi (để thấy khung kho proxy trên trang hàng đợi) và một dự án mở được trang chi tiết.
  - Cảnh “hoạt động bất thường” **không chủ động gây ra được**. Cách làm: chạy một mẻ lớn (40–60 ảnh, 3 luồng) trên 1 tài khoản không proxy từ trước, chụp lại Nhật ký khi có dòng 😴 / 🌐 đổi IP; nếu không gặp thì dựng **ảnh chụp Nhật ký** từ các câu trong bảng của chương 8 (đúng chữ, làm mờ email/IP).
  - **Bảo mật**: xem mục 0.2 — làm mờ ô dán, cột Proxy, cột IP ra, IP trong Nhật ký, email.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Kho proxy để làm gì · 01:10 Mở kho ở đâu · 02:00 Dán và thêm proxy · 03:30 Bảng và các cột · 04:30 Kiểm IP · 05:30 Bật/tắt, bỏ cờ, xoá · 07:00 Bật kho ở tab chạy · 08:30 Proxy riêng và kho · 09:30 Khi Google báo hoạt động bất thường · 11:30 Kho proxy ở tab Cài Đặt · 12:00 Làm thật từ đầu đến cuối · 13:30 Lỗi hay gặp · 14:30 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp **🌐 Kho proxy** có 4 dòng **✅ Sẵn sàng**, cột **IP ra** đủ số (làm mờ). Cắt sang Nhật ký tab Tạo Image: *🌐 Kho proxy: 4 proxy, 4 dùng được ngay* và ba dòng *🌐 … đi qua proxy kho …* (làm mờ IP, email). | "Ba tài khoản, mỗi tài khoản một IP riêng, tool tự chia — không phải gán proxy tay cho từng tài khoản. Video này hướng dẫn Kho proxy, từng nút một." |

#### Chương 1 · Kho proxy để làm gì

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web, mục *Kho proxy* (đoạn mở đầu). | "Chạy nhiều tài khoản trên cùng một IP máy, Google dễ báo hoạt động bất thường và chặn tạo ảnh. Mỗi tài khoản một IP riêng thì đỡ bị chặn hơn nhiều." |
| 2 | Vẽ sơ đồ dựng: 3 tài khoản → 3 IP khác nhau. | "Kho proxy là một danh sách proxy bạn dán sẵn. Khi chạy, tài khoản nào chưa có proxy riêng thì tool bốc ngẫu nhiên một IP trong kho. IP nào bị Google chặn thì tool tự đổi IP khác." |
| 3 | Chú thích chữ: *Tạo Image · Phụ đề/âm thanh → Video (ảnh cảnh, ảnh tham chiếu) · tải link bị chặn*. | "Kho proxy dùng cho tab Tạo Image và tab Phụ đề âm thanh ra Video. Tài khoản Muse và ChatGPT không dùng kho này." |

#### Chương 2 · Mở kho ở đâu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **🔥 Tạo Image**, khoanh thẻ **⚙️ Cài đặt**, chỉ hàng chữ tím **🌐 Lấy proxy ngẫu nhiên từ kho** · **(kho trống)** · nút **Kho proxy…**. | "Chỗ thứ nhất: tab Tạo Image, thẻ Cài đặt. Hàng này có ba phần: ô tích, số đếm, và nút Kho proxy." |
| 2 | Bấm **🎞️ Phụ đề/âm thanh → Video**, trang hàng đợi. Khoanh khung ngay trên bảng hàng đợi: hàng **🌐 Lấy proxy ngẫu nhiên từ kho** và hàng **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** bên dưới. | "Chỗ thứ hai: tab Phụ đề âm thanh ra Video, ngay trên bảng hàng đợi. Hàng cookie YouTube bên dưới có video riêng." |
| 3 | Mở trang chi tiết một dự án, kéo tới thẻ **3 · Tạo ảnh**, chỉ hàng kho proxy dưới ô **Gỡ logo Gemini ở góc ảnh**. | "Trong trang chi tiết dự án cũng có hàng này, ở thẻ ba, Tạo ảnh." |
| 4 | Bấm **⚙️ Cài Đặt**, thẻ **④ User-Agent & proxy dùng chung**, chỉ **Kho proxy dùng chung** · **0 proxy** · nút **Mở kho proxy…**. | "Chỗ thứ ba: tab Cài Đặt, thẻ số bốn. Ở đây chỉ có nút mở kho, không có ô bật. Mở ở chỗ nào cũng là cùng một kho." |

#### Chương 3 · Dán và thêm proxy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Quay lại tab Tạo Image, bấm **Kho proxy…**. Hộp **🌐 Kho proxy** mở. Khoanh khung vàng, đọc chậm. | "Hộp Kho proxy bày hết trên một màn. Khung vàng nhắc: mỗi dòng một proxy, ip cổng hoặc ip cổng user mật khẩu, mật khẩu có ký tự đặc biệt vẫn được. IP bị Google báo bất thường thì nghỉ năm phút, bị lại trong một giờ thì ba mươi phút." |
| 2 | Chỉ ô dán dưới **1. Dán proxy để thêm vào kho** (chữ mờ gợi ý). Dán danh sách đã chuẩn bị (**làm mờ cả ô**): 4 proxy + dòng trùng + `abc` + `1.2.3.4:9999`. | "Dán danh sách vào ô này, mỗi dòng một proxy. Ô này hiện rõ mật khẩu proxy, nên cẩn thận khi chia sẻ màn hình." |
| 3 | Bấm **➕ Thêm vào kho**. Hộp báo: *Đã thêm 5 proxy* · *1 dòng trùng (bỏ qua)* · *1 dòng sai dạng — cần ip:port hoặc ip:port:user:pass*. Bấm OK. Ô dán tự trống. | "Bấm Thêm vào kho. Tool báo thêm được năm proxy, một dòng trùng bị bỏ qua, một dòng sai dạng. Proxy đã có trong kho không bao giờ bị thêm hai lần. Thêm xong ô dán tự trống." |
| 4 | Chú thích chữ: `1.2.3.4:8080` · `1.2.3.4:8080:user:pass` · `user:pass@1.2.3.4:8080` · `socks5://1.2.3.4:1080`. | "Bốn dạng này đều nhận, có hay không có http ở đầu đều được. Dòng trống hoặc bắt đầu bằng dấu thăng bị bỏ qua." |

#### Chương 4 · Bảng và các cột

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chỉ chữ đếm bên phải **2. Proxy trong kho**: *5 proxy · 5 sẵn sàng · 0 đang bị chặn*. | "Dòng đếm: tổng số proxy, bao nhiêu sẵn sàng, bao nhiêu đang bị chặn." |
| 2 | Chỉ cột **Proxy** (làm mờ). | "Cột Proxy hiện ip cổng và tên user trong ngoặc. Mật khẩu không bao giờ hiện trong bảng." |
| 3 | Chỉ cột **Trạng thái**: **✅ Sẵn sàng**. Chú thích chữ hai trạng thái còn lại: **⛔ Bị chặn, nghỉ tới HH:MM**, **⏸ Đã tắt**. | "Trạng thái có ba kiểu: sẵn sàng; bị chặn và nghỉ tới mấy giờ; hoặc đã tắt. Proxy bị chặn tự về sẵn sàng khi hết giờ nghỉ." |
| 4 | Chỉ cột **IP ra** (đang trống), cột **Ghi chú**. | "IP ra là IP mà trang web nhìn thấy khi đi qua proxy này. Ghi chú là lý do lần hỏng gần nhất. Hai cột này đang trống vì chưa kiểm." |
| 5 | Bấm một dòng, giữ Ctrl bấm dòng khác. | "Bấm để chọn dòng, giữ Ctrl hoặc Shift để chọn nhiều dòng." |

#### Chương 5 · Kiểm IP

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm vào chỗ trống để bỏ chọn hết. Bấm **🔎 Kiểm IP (dòng chọn / tất cả)**. Nút thành **🔎 Đang kiểm 5 proxy…** và bị khoá. | "Không chọn dòng nào thì kiểm tất cả. Tool thử từng proxy, không mở trình duyệt. Trong lúc kiểm, nút khoá lại." |
| 2 | Cột **IP ra** lần lượt có số (làm mờ). Dòng `1.2.3.4:9999`: **IP ra** trống, **Ghi chú** có lý do (ví dụ *không nối được tới … — máy proxy đang tắt hoặc sai cổng*). Rê chuột đọc ghi chú. | "Proxy chạy được thì có IP ra. Proxy chết thì IP ra trống, Ghi chú nói lý do: không nối được, sai cổng, sai mật khẩu. Rê chuột để đọc đủ câu." |
| 3 | Chữ đếm thêm *· kiểm xong 4/5 chạy được*. | "Kiểm xong, dòng đếm báo bao nhiêu proxy chạy được." |
| 4 | Chọn đúng một dòng, bấm lại **🔎 Kiểm IP**. Chỉ dòng đó được kiểm. | "Chọn dòng nào thì chỉ kiểm dòng đó. Lưu ý: kiểm IP không bỏ cờ chặn, việc đó là nút Bỏ cờ." |

#### Chương 6 · Bật/tắt, bỏ cờ, xoá

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Chọn 1 proxy sống, bấm **⏯ Bật / tắt dòng chọn**. Trạng thái thành **⏸ Đã tắt**, chữ đếm thành *5 proxy · 3 sẵn sàng…* (tuỳ số). Bấm lại → về **✅ Sẵn sàng**. | "Bật tắt dòng chọn: proxy tắt vẫn nằm trong kho nhưng tool không bốc. Tiện để tạm cất proxy sắp hết hạn mà không phải xoá. Bấm lần nữa là bật lại." |
| 2 | (Nếu có ảnh dựng dòng **⛔ Bị chặn, nghỉ tới …**) chỉ dòng đó, bấm **♻️ Bỏ cờ (dòng chọn / tất cả)** → về **✅ Sẵn sàng**, Ghi chú trống. Không có thì chỉ nút và chú thích chữ. | "Bỏ cờ xoá dấu bị chặn để dùng lại ngay. Không chọn dòng thì bỏ cờ tất cả, tool không hỏi lại. Dùng khi chắc IP đã ổn, hoặc kho cạn mà cần chạy tiếp." |
| 3 | Bỏ chọn hết, bấm **🗑 Xoá dòng chọn** → hộp *Chọn dòng cần xoá trước.* Bấm OK. Chọn dòng `1.2.3.4:9999`, bấm **🗑 Xoá dòng chọn** → dòng biến mất ngay. | "Xoá dòng chọn: chưa chọn thì tool nhắc. Đã chọn thì xoá ngay, không hỏi lại, nên chọn cho đúng." |
| 4 | Bấm **Xoá hết** → hộp *Xoá TOÀN BỘ proxy trong kho?* → bấm **No**. | "Xoá hết thì tool hỏi trước. Bấm Yes là mất cả kho, không lấy lại được. Ở đây mình bấm No." |
| 5 | Bấm **Đóng**. Hàng ở tab Tạo Image đổi số đếm thành **(4 proxy)**. | "Đóng hộp. Mọi thay đổi trong hộp đã lưu ngay khi bấm, không có nút Lưu. Số đếm ngoài tab cập nhật theo." |

#### Chương 7 · Bật kho ở tab chạy

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **🔥 Tạo Image**, rê chuột lên ô **🌐 Lấy proxy ngẫu nhiên từ kho** cho tooltip hiện, đọc lướt. | "Mở kho chỉ là quản lý danh sách. Muốn tài khoản dùng kho thì phải tích ô này ở tab đang chạy. Mặc định ô đang tắt." |
| 2 | Tích ô. Số đếm vẫn **(4 proxy)** màu xám. | "Tích vào là lưu ngay. Tab Tạo Image nhớ lựa chọn này cho lần sau." |
| 3 | Chú thích chữ: *(kho trống)* · *(4 proxy)* · *(3/4 sẵn sàng)*; ảnh dựng số đếm **đỏ** khi ô bật mà kho không còn proxy dùng được. | "Số đếm báo kho trống, có bao nhiêu proxy, hoặc mấy trên mấy sẵn sàng khi có proxy đang bị chặn. Chữ chuyển đỏ là ô đang bật mà kho không còn proxy nào dùng được." |
| 4 | Sang tab **🎞️ Phụ đề/âm thanh → Video**, trang hàng đợi: tích ô **🌐 Lấy proxy ngẫu nhiên từ kho**. Mở trang chi tiết dự án, thẻ **3 · Tạo ảnh**: ô cũng đã tích. Bỏ tích ở đây → quay lại trang hàng đợi: ô cũng bỏ tích. Tích lại. | "Ở tab Phụ đề âm thanh ra Video, hai ô ở trang hàng đợi và trang chi tiết là một: tích chỗ này thì chỗ kia theo. Ô này dùng cho cả ảnh cảnh và ảnh tham chiếu ở trang Nhân vật và bối cảnh." |

#### Chương 8 · Proxy riêng và kho

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **👤 Tài Khoản → 🎬 Google Flow**, chỉ cột **Proxy**: `demo3` có proxy (làm mờ), `demo1`, `demo2` ghi **—**. | "Proxy riêng đặt ở tab Tài Khoản luôn được ưu tiên. Kho chỉ cấp IP cho tài khoản chưa có proxy riêng." |
| 2 | Bảng dựng 2×2 từ trang web (*Tài khoản nào đi proxy nào*). | "Ô kho tắt: tài khoản có proxy riêng đi proxy riêng, chưa có thì đi IP máy. Ô kho bật: có proxy riêng vẫn đi proxy riêng; chưa có thì được bốc một proxy trong kho, ưu tiên proxy chưa ai giữ, và giữ IP đó suốt lượt chạy." |
| 3 | Chú thích chữ. | "Riêng khi Google báo bất thường trên proxy riêng mà ô kho đang bật, tool chuyển tài khoản đó sang một proxy trong kho cho tới hết lượt. Proxy riêng đã lưu không bị đổi." |

#### Chương 9 · Khi Google báo hoạt động bất thường

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web, mục *Khi Google báo “hoạt động bất thường”*. | "Google trả mã unusual activity khi một IP hay một tài khoản gửi quá dồn. Từ bản một chấm một chấm sáu lăm, tool tự xử lý, bạn không phải dừng mẻ." |
| 2 | Ảnh chụp Nhật ký dòng *🌐 demo1: IP … không dùng được (…) → đổi sang …* (làm mờ IP). | "Lần đầu bị chặn, có bật kho thì tool đổi IP một lần rồi gửi lại ngay. IP cũ bị gắn cờ nghỉ năm phút. Không bật kho thì ảnh đó chuyển sang tài khoản khác." |
| 3 | Ảnh chụp Nhật ký dòng *😴 demo1: "bất thường" vẫn bị chặn sau khi đổi IP — CẢ tài khoản nghỉ 2 phút (bậc 1/3: 2 → 5 → 10 phút). Hết giờ gửi thử 1 ảnh trước rồi mới mở lại đủ luồng.* | "IP mới vẫn bị thì lỗi nằm ở tài khoản, không phải IP. Cả tài khoản nghỉ hai phút. Bị lại thì năm phút, rồi mười phút. Chạy trơn quá mười lăm phút thì lần sau quay về hai phút." |
| 4 | Ảnh chụp dòng *⏳ demo1 đang nghỉ — luồng này chờ …s (không còn tài khoản nào khác rảnh để thay ca).* | "Trong lúc nghỉ, ảnh của tài khoản đó chuyển sang tài khoản đang rảnh. Không còn ai rảnh thì luồng ngồi chờ, tool không treo." |
| 5 | Ảnh chụp dòng *⏳ demo1: đang gửi thử 1 ảnh sau khi nghỉ…* rồi *✅ demo1: ảnh gửi thử sau khi nghỉ đã ra — mở lại đủ luồng.* | "Hết giờ nghỉ, tool gửi thử đúng một ảnh. Ra ảnh thì mở lại đủ luồng. Vẫn bị thì nghỉ tiếp bậc sau." |
| 6 | Ảnh chụp dòng *🛑 demo1: đã đổi 2 IP trong 5 phút vẫn bị chặn — lỗi nằm ở tài khoản…* | "Một tài khoản đổi hai IP trong năm phút mà vẫn bị thì tool thôi đổi IP và cho nghỉ luôn, để một tài khoản bị siết không làm cả kho bị gắn cờ." |
| 7 | Mở hộp Kho proxy (ảnh dựng nếu cần): một dòng **⛔ Bị chặn, nghỉ tới 15:42**, Ghi chú có lý do. | "Proxy bị gắn cờ hiện ở đây, kèm giờ hết nghỉ. Phần cho tài khoản nghỉ vẫn chạy cả khi bạn không bật kho." |

#### Chương 10 · Kho proxy ở tab Cài Đặt

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **⚙️ Cài Đặt → ④**, chỉ **Kho proxy dùng chung** · **4 proxy**, nút **Mở kho proxy…**, đọc dòng gợi ý dưới nút. | "Ở Cài Đặt, thẻ bốn có nút Mở kho proxy, mở đúng hộp vừa xem. Số đếm bên phải, có proxy bị chặn thì ghi thêm số đang bị chặn." |
| 2 | Chú thích chữ: *Bản 1.1.64 trở về trước: ô “Proxy dùng chung cho bể trình duyệt” → tự chuyển vào kho*. Chỉ Nhật ký Cài Đặt dòng *🌐 Đã chuyển N proxy từ Cài đặt sang Kho proxy* (nếu máy quay có proxy cũ; không có thì ảnh dựng). | "Bản cũ có ô dán proxy ở đây. Lần đầu mở bản mới, tool tự chuyển danh sách đó vào kho, bạn không phải dán lại." |

#### Chương 11 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **🔥 Tạo Image**, ô **🌐 Lấy proxy ngẫu nhiên từ kho** đã tích, số đếm **(4 proxy)**. Bộ 10–20 prompt, 3 tài khoản. Bấm **▶ Bắt đầu**. | "Giờ chạy thật. Kho có bốn proxy, ba tài khoản, ô kho đã bật. Bấm Bắt đầu." |
| 2 | Nhật ký: *🌐 Kho proxy: 4 proxy, 4 dùng được ngay*, *🌐 demo1 đi qua proxy kho …*, *🌐 demo2 đi qua proxy kho …* (làm mờ IP). `demo3` không có dòng này. | "Đầu lượt, nhật ký báo kho có bao nhiêu proxy. Hai tài khoản chưa có proxy riêng được cấp hai IP khác nhau. Tài khoản ba có proxy riêng nên đi proxy của nó." |
| 3 | Tua nhanh, ảnh ra đủ ✅. | "Tool chạy như bình thường, mỗi tài khoản một IP." |
| 4 | Mở lại hộp Kho proxy: mọi dòng vẫn **✅ Sẵn sàng**. | "Chạy xong mở kho xem: không proxy nào bị chặn." |

#### Chương 12 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Hộp báo *… dòng sai dạng — cần ip:port hoặc ip:port:user:pass*. | "Báo dòng sai dạng: thường thiếu cổng hoặc gõ thừa chữ. Sửa rồi thêm lại." |
| 2 | Cột **IP ra** trống, **Ghi chú** có lý do. | "Kiểm IP ra trống: proxy chết, sai cổng, sai mật khẩu hoặc hết hạn. Xoá hoặc tắt proxy đó." |
| 3 | Số đếm đỏ cạnh ô kho; Nhật ký *⚠️ … kho proxy không còn IP sạch nào để đổi — thêm proxy vào kho hoặc bấm "Bỏ cờ" ở hộp Kho proxy*. | "Số đếm đỏ, hoặc nhật ký báo kho không còn IP sạch: thêm proxy, chờ hết giờ nghỉ, hoặc bấm Bỏ cờ." |
| 4 | Nhật ký *⚠️ Đã bật "Lấy proxy ngẫu nhiên từ kho" nhưng kho proxy trống — …* | "Bật ô mà kho trống thì tài khoản chạy bằng IP máy. Mở kho và dán proxy." |
| 5 | Nhật ký dòng 😴 xuất hiện nhiều lần. | "Tài khoản hay phải nghỉ: giảm ô Luồng, thêm tài khoản để chia tải, và cho mỗi tài khoản một IP." |

#### Chương 13 · Kết

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Màn kết: logo LVC Media, địa chỉ trang hướng dẫn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn, mục Kho proxy và cookie YouTube. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V24 · `youtube-cookie-pool` · Kho cookie YouTube: hết lỗi Sign in to confirm you're not a bot

- **Trang web**: Tài khoản → Kho proxy & cookie YouTube (phần Kho cookie YouTube)
- **Độ dài**: khoảng 7–9 phút (chương 0–8)
- **Chuẩn bị**:
  - Tool bản **1.1.68**. Tab **👤 Tài Khoản → 🎬 Google Flow** có **2 tài khoản Firefox demo** (🦊 FF Portable) đã đăng nhập, bật **Dùng**; **1 tài khoản Chrome demo** bật **Dùng** (để quay cảnh bị bỏ qua). Tài khoản demo nên là **tài khoản phụ** đã từng vào YouTube.
  - Kho cookie YouTube **trống** lúc đầu: mở **Kho cookie…**, chọn hết, **🗑 Xoá dòng chọn**.
  - **⚙️ Cài Đặt → ② Tải video từ link**: **bỏ hết** cookie YouTube đã nạp (nút **Xoá…** → **Bỏ cookie YouTube**) để cảnh bị chặn hiện ra.
  - Một link YouTube ngắn của LVC. Lỗi *“Sign in to confirm you're not a bot”* **không chủ động gây ra được** trên mọi máy: dễ gặp nhất khi tải từ VPS/máy chủ hoặc tải nhiều link liên tục. Không gặp thì dựng ảnh chụp Nhật ký đúng chữ ở chương 3.
  - Kho proxy có 2–3 proxy (dùng lại bộ của V23), để thấy bước 3.
  - **Bảo mật**: không mở tệp cookie; làm mờ cột **Tài khoản (hồ sơ)** nếu là email, tên tài khoản trong Nhật ký, IP proxy. Xem mục 0.2.
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:20 Vì sao YouTube chặn · 01:00 Hàng tự lấy cookie trên trang hàng đợi · 02:00 Tool thử những gì khi bị chặn · 03:30 Hộp Kho cookie YouTube · 05:00 Chỉ tài khoản Firefox · 05:40 Làm thật từ đầu đến cuối · 07:00 Lỗi hay gặp · 08:00 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhật ký tab **🎞️ Phụ đề/âm thanh → Video**: dòng bị chặn, rồi *🍪 YouTube chặn tải — tự lấy cookie YouTube mới từ 2 tài khoản trong tool…*, rồi video tải xong (thanh tiến độ 100%, *Tải xong*). | "YouTube chặn tải, tool tự lấy cookie từ chính tài khoản Gmail trong tool rồi tải lại, bạn không phải làm gì. Video này giải thích Kho cookie YouTube." |

#### Chương 1 · Vì sao YouTube chặn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ảnh chụp lỗi *Sign in to confirm you're not a bot*. | "Tải link YouTube hay bị chặn bằng câu Sign in to confirm you're not a bot: YouTube đòi đăng nhập để chứng minh không phải robot." |
| 2 | Tab **👤 Tài Khoản → 🎬 Google Flow**, chỉ 2 tài khoản 🦊 FF Portable. | "Tài khoản Google trong tool đều là Gmail, nên vào được YouTube. Tool lấy cookie YouTube của chính các tài khoản này, mỗi tài khoản một tệp, rồi tải lại bằng cookie đó." |
| 3 | Chú thích chữ: *Nên dùng tài khoản phụ*. | "Nên dùng tài khoản phụ, vì YouTube có thể soi tài khoản tải quá nhiều." |

#### Chương 2 · Hàng tự lấy cookie trên trang hàng đợi

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Tab **🎞️ Phụ đề/âm thanh → Video**, trang hàng đợi, khoanh hàng **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** dưới hàng kho proxy. | "Trên trang hàng đợi, ngay dưới hàng kho proxy, là hàng cookie YouTube." |
| 2 | Chỉ ô tích (đang tích). Rê chuột cho tooltip hiện, đọc lướt ba bước. | "Ô này mặc định đã tích, thường không phải đụng tới. Bấm là lưu ngay." |
| 3 | Chỉ số đếm **(kho trống)**. Chú thích chữ: *(2 tài khoản có cookie YouTube)*. | "Số đếm cho biết bao nhiêu tài khoản đã có cookie YouTube dùng được. Giờ đang trống." |
| 4 | Rê chuột lên nút **Kho cookie…**. | "Nút Kho cookie mở hộp xem và xoá cookie. Tooltip ghi xem, lấy, xoá, nhưng việc lấy là tool tự làm khi tải bị chặn, trong hộp không có nút lấy." |

#### Chương 3 · Tool thử những gì khi bị chặn

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Trang web, mục *Tool thử những gì khi bị chặn*, khoanh bước 1. | "Bị chặn, tool thử lần lượt và dừng ngay khi tải được. Bước một: cookie có sẵn, tức cookie bạn tự nạp ở Cài Đặt mục hai, rồi các tệp trong kho. Bước này luôn chạy, kể cả khi bỏ tích ô." |
| 2 | Khoanh bước 2. Nhật ký: *🍪 YouTube chặn tải — tự lấy cookie YouTube mới từ 3 tài khoản trong tool…*, *🍪 demo1: chưa có cookie YouTube — mở hồ sơ vào youtube.com (ngoài màn hình)…*, *✅ demo1: N cookie YouTube*. | "Bước hai, khi ô được tích: tool mở hồ sơ Firefox của các tài khoản đang bật Dùng, vào youtube.com cho Google tự đăng nhập, lưu cookie vào kho rồi tải lại. Cửa sổ mở ngoài màn hình nên không che việc bạn đang làm. Cookie vừa lấy chưa tới ba mươi phút thì dùng lại, không mở hồ sơ nữa." |
| 3 | Khoanh bước 3. Nhật ký: *🌐 Vẫn bị chặn — thử tải qua proxy trong kho…*, *🔁 Thử lại: cookie YouTube của … + qua proxy kho*. | "Bước ba: vẫn bị chặn và Kho proxy có proxy thì thử tải qua tối đa ba proxy trong kho, kể cả khi ô lấy proxy từ kho đang tắt." |
| 4 | Chú thích chữ. | "Lỗi không liên quan tới cookie, như video đã bị xoá hay link sai, thì tool dừng ngay, không thử tiếp." |

#### Chương 4 · Hộp Kho cookie YouTube

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **Kho cookie…**. Hộp **🍪 Kho cookie YouTube** mở. Khoanh khung vàng. | "Hộp Kho cookie YouTube. Khung vàng nhắc lại cách tool làm, và chỉ hồ sơ Firefox mới lấy tự động được." |
| 2 | Chỉ chữ đếm *2 tệp cookie · 2 tài khoản đã đăng nhập YouTube*. | "Dòng đếm: bao nhiêu tệp cookie, bao nhiêu tài khoản đã đăng nhập YouTube." |
| 3 | Chỉ lần lượt cột **Tài khoản (hồ sơ)** (làm mờ nếu là email), **Đăng nhập YouTube** (**✅ Có**), **Số cookie**, **Lấy lúc** (*3 phút trước*). | "Mỗi dòng một tài khoản, ghi theo tên hồ sơ. Cột Đăng nhập YouTube: Có là dùng được để tải; Chưa là chỉ có cookie khách, YouTube vẫn chặn, tệp đó không được dùng. Rồi số cookie, và lấy lúc nào." |
| 4 | Chọn một dòng, bấm **🗑 Xoá dòng chọn** → dòng biến mất ngay. | "Xoá dòng chọn xoá tệp cookie của tài khoản đó, xoá ngay không hỏi lại. Lần tải bị chặn sau, tool tự lấy lại." |
| 5 | Bấm **📂 Mở thư mục**. Explorer mở thư mục `ytdlp_cookie_pool` (chỉ quay lướt, **không** mở tệp, làm mờ tên tệp nếu là email). Đóng Explorer. | "Mở thư mục cho thấy nơi tool cất cookie, cạnh tool. Trong đó là cookie đăng nhập, không gửi cho ai." |
| 6 | Bấm **Đóng**. Số đếm ngoài trang hàng đợi cập nhật. | "Đóng hộp, số đếm ngoài trang hàng đợi cập nhật theo." |

#### Chương 5 · Chỉ tài khoản Firefox

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhật ký dòng *⚠️ demo-chrome: hồ sơ Chrome — Chrome mã hoá cookie nên chưa lấy tự động được; chuyển tài khoản sang Firefox hoặc nạp cookie tay*. | "Tài khoản Chrome bị bỏ qua, vì Chrome mã hoá cookie trên máy." |
| 2 | Tab Tài Khoản, chuột phải tài khoản Chrome → **🔁 Chuyển trình duyệt ▸ 🦊 Sang Firefox (mang cookie theo)** (chỉ, không bấm). | "Muốn dùng tài khoản đó thì chuyển sang Firefox, mang theo phiên đăng nhập. Hoặc tự nạp cookie YouTube ở Cài Đặt mục hai." |

#### Chương 6 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Kho cookie trống. Trang hàng đợi, ô 🍪 đã tích. Thêm dòng link YouTube vào hàng đợi (hoặc dán link ở trang chi tiết, bấm **Tải về**). | "Giờ làm thật. Kho cookie đang trống, ô tự lấy cookie đã tích. Dán link YouTube." |
| 2 | Nhật ký: bị chặn → *🍪 YouTube chặn tải — tự lấy cookie YouTube mới…* → các dòng ✅ của từng tài khoản → *🔁 Thử lại: cookie YouTube của …* → tải xong. | "Bị chặn, tool tự lấy cookie từ tài khoản, thử lại và tải xong." |
| 3 | Mở **Kho cookie…**: 2 dòng **✅ Có**, *Lấy lúc* vài phút trước. | "Mở kho thấy hai tài khoản đã có cookie. Lần tải sau, tool dùng luôn các tệp này trước." |

#### Chương 7 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Nhật ký *… cửa sổ Firefox của tài khoản đang mở — đóng nó (■) rồi lấy lại*. | "Tài khoản đang mở trình duyệt thì tool không mở hồ sơ được. Bấm nút vuông ở tab Tài Khoản rồi tải lại." |
| 2 | Nhật ký *… YouTube chưa đăng nhập trong hồ sơ này…*; trong hộp kho một dòng **⛔ Chưa**. | "Hồ sơ đã bị đăng xuất: đăng nhập lại tài khoản ở tab Tài Khoản, lần tải sau tool tự lấy lại." |
| 3 | Ảnh chụp lỗi vẫn còn sau khi thử hết. | "Thử hết vẫn bị chặn: thêm proxy vào Kho proxy, hoặc nạp cookie YouTube tay ở Cài Đặt mục hai." |

#### Chương 8 · Kết

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Màn kết. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn, mục Kho proxy và cookie YouTube. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

### V25 · `publish-package` · Video đóng gói sẵn để đăng: thumbnail, tiêu đề, mô tả

- **Trang web**: Làm video → Phụ đề/âm thanh → Video, mục *Đóng gói để đăng* (và Làm video → Hàng đợi kịch bản, mục *Khối Đóng gói để đăng*)
- **Độ dài**: khoảng 13–15 phút (chia 11 chương, tua nhanh đoạn chờ AI và render)
- **Chuẩn bị**:
  - Tool bản 1.1.68. Ít nhất **2 tài khoản Google demo** đã đăng nhập, có dấu ✓ và được tích ở thẻ *3 · Tạo ảnh*.
  - Thư mục **rỗng** `D:\LVC_Demo\DangBai\` làm thư mục xuất.
  - Thư mục `D:\LVC_Demo\HangDoi\` có 3 file phụ đề ngắn tiếng Việt (`tap01.srt`, `tap02.srt`, `tap03.srt`, mỗi file 30–45 giây) để chạy nhanh.
  - 2 link YouTube ngắn của LVC Media trong Notepad: **một Shorts** (dọc) và **một video ngang** dưới 2 phút.
  - Một **Mẫu cài đặt** `Kênh Mimi` đã lưu (phong cách 3D Pixar Animation, Mỗi cảnh 4 giây, Xuất ra *Video MP4*).
  - Một kênh YouTube demo mở sẵn trang **YouTube Studio → Tải video lên** (để quay chỗ dán tiêu đề, mô tả, tag, thumbnail). Không đăng công khai thật.
  - Khối **📦 Đóng gói để đăng** đang **tắt**, thư mục xuất chưa chọn (để quay từ đầu). Hàng đợi trống.
  - **Bảo mật**: làm mờ email tài khoản (log, danh sách tài khoản), tên người dùng Windows trong đường dẫn (dòng *Thư mục xuất*, tooltip, thanh địa chỉ Explorer, dòng `Source:` trong `metadata.md` nếu là link riêng tư), thông tin kênh YouTube demo (tên kênh, email góc phải YouTube Studio).
- **Mốc chương (dán vào mô tả YouTube)**: 00:00 Kết quả · 00:30 Bật ở đâu · 01:20 Từng ô trong khối · 03:40 Thiếu thư mục xuất · 04:20 Tool làm gì khi đóng gói · 06:20 Thư mục ra trông thế nào · 07:20 metadata.md và cách đăng · 09:30 Giữ tối đa N video chờ đăng · 11:00 Xoá file trung gian và làm lại · 12:00 Làm thật từ đầu đến cuối · 13:40 Lỗi hay gặp · 14:40 Kết (ước lượng)

#### Chương 0 · Kết quả

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Explorer mở `D:\LVC_Demo\DangBai\`: 3 thư mục con đặt tên theo tiêu đề tiếng Việt. Mở một thư mục: đúng 3 tệp `<tiêu đề>.mp4`, `thumbnail.jpg`, `metadata.md`. | "Mỗi video làm xong, tool gói sẵn thành một thư mục như thế này: video, ảnh thumbnail và file chữ có tiêu đề, mô tả, tag. Bạn chỉ việc lấy đi đăng." |
| 2 | Mở `thumbnail.jpg`: nhân vật lớn một bên, chữ hook to viền đậm. Phát 3 giây đầu video: thumbnail đứng 1 giây rồi vào video. | "Thumbnail được vẽ theo đúng câu chuyện và phong cách của video, có chữ to gây tò mò. Thumbnail cũng được gắn vào đầu video." |
| 3 | Mở `metadata.md` trong Notepad, lướt nhanh. | "Video này hướng dẫn bật đóng gói, giải thích từng ô, và cách dùng từng phần khi đăng lên YouTube." |

#### Chương 1 · Bật ở đâu

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Thanh bên trái, bấm **🎞️ Phụ đề/âm thanh → Video**. Màn **Hàng đợi**. Khoanh khối **📦 Đóng gói để đăng** ngay dưới hàng nút **➕ Thêm nhanh** / **🔄 Nạp dự án có sẵn** / **Mở dự án đang làm →**. | "Khối Đóng gói để đăng nằm ở màn hàng đợi của mục Phụ đề, âm thanh ra Video, ngay dưới hàng nút trên cùng." |
| 2 | Bấm **Mở dự án đang làm →**, lướt cột trái trang chi tiết (không có khối này). Bấm **← Hàng đợi** quay ra. | "Trang chi tiết không có khối này. Nhưng bật ở hàng đợi là áp cho mọi video của mục: cả video chạy trong hàng đợi, lẫn video bạn bấm Bắt đầu ở trang chi tiết." |
| 3 | Chỉ khung có hai hàng **🌐 Lấy proxy ngẫu nhiên từ kho** và **🍪 Tải link bị chặn thì tự lấy cookie YouTube + proxy** ngay dưới khối. | "Ngay dưới là hàng Kho proxy và Kho cookie YouTube, có video riêng. Video này chỉ nói khối Đóng gói." |

#### Chương 2 · Từng ô trong khối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Rê chuột lên ô **📦 Đóng gói để đăng** cho tooltip hiện: bốn việc tool làm, dòng cuối *…bên trong có <tiêu đề>.mp4, thumbnail.jpg và metadata.md (tiêu đề, mô tả, hashtag, tag, bình luận ghim) — mở là đăng.* Tích ô. | "Ô Đóng gói để đăng bật cả bước đóng gói. Rê chuột để đọc tool sẽ làm gì: viết tiêu đề, mô tả, tag, vẽ thumbnail, và tạo một thư mục có video, ảnh thumbnail và file metadata. Mặc định tắt. Tool nhớ lựa chọn này cho lần sau." |
| 2 | Chỉ dòng **Thư mục xuất:** đang ghi *(chưa chọn)*, nút **Mở** đang mờ. | "Thư mục xuất là nơi chứa các video chờ đăng. Chưa chọn thì nút Mở mờ đi." |
| 3 | (Để dành chương 3 — chưa bấm Chọn.) Chỉ nút **Chọn…**. | "Nút Chọn để chọn thư mục. Nên dùng một thư mục riêng, chỉ chứa video chờ đăng. Nếu bạn có tool đăng bài tự động, chọn đúng thư mục mà tool đó quét." |
| 4 | Ô **Giới hạn video trong thư mục: tối đa** đang **10** **video**. Hạ về 0: ô hiện chữ *không giới hạn*. Đặt lại 10. | "Giới hạn video trong thư mục: đủ số này thì hàng đợi tự dừng chờ, bạn lấy bớt video đi là tự làm tiếp. Mặc định mười. Đặt không là không giới hạn." |
| 5 | Ô **Thumbnail ở đầu video** đang **1,0 giây**. Bấm mũi tên lên 1,5 rồi về 0: ô hiện *không gắn*. Đặt lại 1,0. | "Thumbnail ở đầu video: thumbnail đứng ở đầu video bao lâu, từ không tới năm giây. Lời thoại lùi lại đúng chừng ấy. Đặt không thì không gắn vào đầu video, thumbnail chỉ làm ảnh bìa của tệp." |
| 6 | Rê chuột lên ô **Xoá file trung gian sau khi đóng gói** (đang tích sẵn) cho tooltip hiện. | "Xoá file trung gian: đóng gói xong thì xoá ảnh, clip, video gốc đã tải và video ghép trong thư mục dự án, chỉ giữ phân cảnh và phụ đề. Chạy trăm video không đầy ổ. Mặc định bật." |
| 7 | Chữ chú thích trên màn hình: *Đã xoá ảnh → muốn sửa cảnh phải vẽ lại*. | "Đổi lại, dự án đó không còn ảnh. Muốn sửa cảnh rồi xuất lại thì phải vẽ lại ảnh, tốn lượt. Muốn giữ để sửa thì bỏ tích ô này." |

#### Chương 3 · Bấm thử khi chưa chọn thư mục xuất

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | **➕ Thêm nhanh** → **Chọn video…** `tap01.srt` → Mẫu *Kênh Mimi* → **Thêm 1 kịch bản**. Bấm **▶ Chạy hàng đợi**. | "Thử chạy khi đã bật đóng gói mà chưa chọn thư mục xuất." |
| 2 | Hộp **Chưa chọn thư mục xuất**: *Đã bật "Đóng gói để đăng" nhưng chưa chọn thư mục xuất. Bấm "Chọn…" ở khối 📦 Đóng gói để đăng rồi chạy lại hàng đợi.* Log *❌ … Hàng đợi đã dừng.* Bấm OK. | "Tool dừng ngay và báo rõ thiếu gì, để cả mẻ không chạy xong rồi nằm lẫn trong thư mục dự án." |
| 3 | Bấm **Chọn…**, chọn `D:\LVC_Demo\DangBai\`. Dòng **Thư mục xuất:** hiện đường dẫn (làm mờ), nút **Mở** sáng, chữ *Trong thư mục: 0/10 video* hiện ra bên phải. | "Chọn thư mục. Chữ bên phải đếm số video đang chờ đăng trên giới hạn, tool tự đếm lại mười lăm giây một lần." |
| 4 | Bấm **Mở**: Explorer mở thư mục rỗng. | "Nút Mở để mở nhanh thư mục xuất." |

#### Chương 4 · Tool làm gì khi đóng gói

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **▶ Chạy hàng đợi**. Tua nhanh tách sub → phân cảnh → tạo ảnh → render. | "Chạy lại. Bốn bước đầu như mọi khi." |
| 2 | Hết render: dòng trạng thái *Đang đóng gói để đăng…*, log *📦 Đóng gói để đăng → D:\LVC_Demo\DangBai*. | "Video ghép xong, tool đóng gói luôn." |
| 3 | Zoom log *📝 AI viết tiêu đề, mô tả, tag theo ngôn ngữ của phụ đề…* rồi *✅ Tiêu đề: …* và *🏷️ … tag · 4 tiêu đề thay thế · chữ trên thumbnail: …*. | "Bước một: AI đọc lời thoại, viết tiêu đề, bốn tiêu đề phụ, mô tả, hashtag, tag, câu bình luận ghim và một dòng chữ hook cho thumbnail. Tất cả viết bằng ngôn ngữ của phụ đề. AI dùng model kịch bản đang chọn ở thẻ hai." |
| 4 | Log *🖼️ Vẽ thumbnail theo câu chuyện và phong cách của video…* (tua nhanh). | "Bước hai: vẽ thumbnail bằng đúng model ảnh, phong cách, tài khoản và ảnh nhân vật của video, nên nhân vật trên thumbnail giống trong video." |
| 5 | Log *🎞️ Ghép ảnh bìa vào đầu video + ghi tiêu đề, mô tả, tag…*, *📦 Đã đóng gói: …*, *🧹 Đã xoá file trung gian của dự án: giải phóng … MB*, *✅ Sẵn sàng đăng: …*. Dòng trạng thái *Đã đóng gói: <tiêu đề>*. | "Bước ba: gắn thumbnail vào đầu video, ghi tiêu đề, mô tả, tag vào thông tin của tệp. Cuối cùng dọn file trung gian. Không có hộp Đã xuất video hiện ra, mọi thứ ghi trong log." |
| 6 | Chỉ dòng hàng đợi: tên đổi từ *tap01* thành tiêu đề AI viết, trạng thái *✅ Xong*. Bấm **▶ Video**: mở bản trong thư mục xuất. | "Tên dòng trong hàng đợi tự đổi thành tiêu đề AI viết. Nút Video mở đúng bản đã đóng gói. Nếu bạn đã tự đổi tên dòng thì tool giữ tên của bạn." |
| 7 | Chữ chú thích: *Mỗi video: +1 lượt AI viết chữ, +1 lượt vẽ ảnh*. | "Mỗi video tốn thêm một lượt AI viết chữ và một lượt vẽ ảnh cho thumbnail." |

#### Chương 5 · Thư mục ra trông thế nào

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Explorer `D:\LVC_Demo\DangBai\`: một thư mục mang tên tiêu đề, có dấu tiếng Việt. Mở: `<tiêu đề>.mp4`, `thumbnail.jpg`, `metadata.md`. | "Mỗi video một thư mục, đặt tên đúng bằng tiêu đề, giữ nguyên dấu. Bên trong luôn chỉ có đúng một tệp video." |
| 2 | Chuột phải tệp mp4 → Properties → Details: *Title*, *Comments* có mô tả (nếu Windows hiện). | "Tiêu đề, mô tả và tag cũng được ghi sẵn trong thông tin của tệp video. Tool đăng bài đọc tiêu đề từ tên tệp." |
| 3 | Chữ chú thích: *Ký tự \ / : * ? " < > \| → khoảng trắng · dài quá 100 ký tự → cắt ở cuối từ · trùng tên → "(2)"*. | "Tên có ký tự Windows cấm thì được thay bằng khoảng trắng. Tiêu đề quá dài thì cắt ở chỗ hết một từ. Hai video trùng tiêu đề thì thư mục sau thêm số hai trong ngoặc." |
| 4 | (Nếu bắt được lúc đang đóng gói) chỉ thư mục tạm tên bắt đầu bằng `.dang_dong_goi_`. | "Trong lúc đóng gói, tool làm trong một thư mục tạm có dấu chấm ở đầu, xong mới đổi tên. Tool đăng bài không bao giờ nhặt phải tệp đang ghi dở." |

#### Chương 6 · metadata.md và cách dùng từng phần khi đăng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Mở `metadata.md` bằng Notepad. Khoanh dòng `# <tiêu đề>` và dòng `Source: …` (nếu có). | "File metadata chấm md. Dòng đầu là tiêu đề chính. Dòng Source là link video gốc, chỉ có khi dòng thêm từ link, để bạn tra lại nguồn, không đăng dòng này." |
| 2 | Khoanh mục `## Titles` 1–5. | "Mục Titles: dòng một là tiêu đề chính, trùng tên tệp. Dòng hai tới năm là tiêu đề phụ, mỗi cái một góc khác nhau. Chọn cái bạn thích, hoặc dùng để thử tiêu đề A B." |
| 3 | Khoanh `## Description` và dòng hashtag ngay dưới. | "Mục Description là mô tả, hai tới bốn đoạn, không có link. Dòng hashtag ngay dưới thì dán ở cuối mô tả." |
| 4 | Khoanh `## Tags`, `## Pinned comment`, `## Thumbnail text`. | "Tags là các từ khoá cách nhau dấu phẩy. Pinned comment là câu hỏi để đăng làm bình luận đầu tiên rồi ghim. Thumbnail text là chữ đã in trên thumbnail, để đối chiếu." |
| 5 | YouTube Studio → **Tải video lên**, kéo tệp `.mp4` vào. Ô tiêu đề tự điền theo tên tệp. Dán dòng tiêu đề phụ nếu muốn. | "Lên YouTube Studio, kéo tệp video vào. Tiêu đề lấy theo tên tệp, hoặc dán một tiêu đề phụ." |
| 6 | Dán *Description* + dòng hashtag vào ô mô tả. | "Dán mô tả và hashtag." |
| 7 | Bấm **Tải hình thu nhỏ lên**, chọn `thumbnail.jpg`. | "Tải thumbnail chấm jpg lên làm hình thu nhỏ. Ảnh đã đúng cỡ YouTube cần, dưới hai megabyte." |
| 8 | Mở **Hiện thêm** → ô Thẻ, dán dòng *Tags*. | "Dán dòng Tags vào ô thẻ." |
| 9 | (Cảnh dựng) Trang xem video, đăng câu *Pinned comment*, bấm **⋮ → Ghim**. | "Đăng xong, dán câu bình luận ghim và ghim lại để kéo người xem bình luận." |

#### Chương 7 · Giữ tối đa N video chờ đăng

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Đặt **Giới hạn video trong thư mục: tối đa** = **2**. Chữ bên phải *Trong thư mục: 1/2 video*. | "Thử giới hạn hai video để thấy hàng đợi tự chờ." |
| 2 | **➕ Thêm nhanh** → `tap02.srt`, `tap03.srt` → **Thêm 2 kịch bản** → **▶ Chạy hàng đợi**. Tua nhanh dòng `tap02` tới *✅ Xong*; chữ *Trong thư mục: 2/2 video*. | "Thêm hai tập nữa rồi chạy." |
| 3 | Hàng đợi đứng: dòng tóm tắt *⏸ Thư mục xuất đã đủ giới hạn 2/2 video — chờ tool đăng bài lấy bớt rồi tự làm tiếp*; log cùng câu. Dòng `tap03` vẫn *⏳ Chờ*. | "Đủ hai video, hàng đợi tự đứng chờ, không làm thêm." |
| 4 | Explorer: chuyển một thư mục gói sang chỗ khác (giả như đã đăng). Chờ tối đa 30 giây (tua nhanh). Log *▶ Hàng đợi: thư mục xuất đã có chỗ — làm tiếp*, dòng `tap03` chạy. | "Lấy bớt một video đi, tool kiểm lại ba mươi giây một lần, thấy có chỗ là tự làm tiếp. Thư mục rỗng không có video thì không bị tính." |
| 5 | (Tuỳ chọn) Trong lúc đang chờ, bấm **⏹ Dừng**: hàng đợi dừng ngay. | "Đang chờ mà bấm Dừng thì hàng đợi dừng luôn." |
| 6 | Đặt lại giới hạn **10**. | "Mình đặt lại mười." |

#### Chương 8 · Xoá file trung gian và làm lại một video

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Bấm **📂 Dự án** ở dòng đã đóng gói: thư mục dự án chỉ còn `scenes.json`, phụ đề `.srt`, `thong_so_du_an.txt` (không còn `images`, `clips`, video). | "Vì ô xoá file trung gian đang bật, thư mục dự án chỉ còn file phân cảnh và phụ đề. Ảnh, clip và video đã được xoá." |
| 2 | Chuột phải dòng đó → *↻ Đặt lại trạng thái* → *Làm lại từ đầu — bỏ dự án cũ, chạy từ file nguồn*. **▶ Chạy hàng đợi** (tua nhanh). | "Muốn làm lại một video đã đóng gói, chọn làm lại từ đầu." |
| 3 | Log *♻️ Đã thay gói cũ: …*. Explorer: thư mục xuất vẫn chỉ một gói của video đó. | "Gói cũ của chính video đó được thay bằng gói mới. Thư mục xuất không bao giờ có hai bản của cùng một video." |

#### Chương 9 · Làm thật từ đầu đến cuối

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Dọn hàng đợi (**🧹 Dọn dòng xong**), dọn thư mục xuất. | "Giờ làm thật một mẻ từ link: một Shorts dọc và một video ngang." |
| 2 | **➕ Thêm nhanh** → *Từ link video* → dán 2 link → **Thêm link**. | "Thêm hai link." |
| 3 | Cột phải: Mẫu *Kênh Mimi*, ô **📐 Dọc/ngang tự theo video nguồn (Shorts → dọc, video thường → ngang)** đang tích. **Thêm 2 kịch bản**. | "Chọn mẫu kênh. Để ô Dọc ngang tự theo video nguồn bật, mỗi link tự ra đúng hướng." |
| 4 | Kiểm tra khối **📦 Đóng gói để đăng** đã tích, thư mục xuất đã chọn. **▶ Chạy hàng đợi**. Tua nhanh. Log *📐 Video nguồn dọc 9:16 → ảnh dọc 9:16, video 720x1280* ở dòng Shorts. | "Chạy. Tool tải từng link, tự nhận Shorts là video dọc." |
| 5 | Kết thúc: log *📋 HÀNG ĐỢI XONG — 2 thành công · 0 lỗi*. Explorer thư mục xuất: 2 thư mục. Mở từng `thumbnail.jpg`: một dọc, một ngang. Mở `metadata.md` của video từ link: có dòng `Source: …` (làm mờ nếu cần). | "Xong cả mẻ. Hai thư mục gói, thumbnail đúng hướng của từng video, metadata có cả link gốc." |
| 6 | Phát 3 giây mỗi video từ thư mục xuất. | "Lấy thư mục này đi đăng là xong." |

#### Chương 10 · Lỗi hay gặp

| # | Màn hình (bấm/chỉ vào đâu) | Lời đọc |
| --- | --- | --- |
| 1 | Ảnh chụp hộp **Chưa chọn thư mục xuất** (chương 3). | "Chưa chọn thư mục xuất: bấm Chọn ở khối Đóng gói, rồi chạy lại hàng đợi. Hoặc bỏ tích ô Đóng gói." |
| 2 | Ảnh chụp dòng tóm tắt *⏸ Thư mục xuất đã đủ giới hạn…* | "Hàng đợi đứng với chữ đã đủ giới hạn: không phải lỗi. Lấy bớt video đi, hoặc tăng giới hạn, đặt không là không giới hạn." |
| 3 | Ảnh chụp log *⏳ Thumbnail chưa vẽ được (lượt 1/3) — chờ 75s cho tài khoản nguội rồi vẽ lại*, rồi *↩️ Dùng ảnh cảnh đầu tiên + in chữ hook "…" làm thumbnail.* Mở thumbnail đó: ảnh cảnh 1 có chữ vàng viền đen ở trên. | "Tài khoản vừa vẽ nhiều ảnh nên bị siết: tool tự chờ bảy mươi lăm giây rồi vẽ lại, tối đa ba lượt. Vẫn hỏng thì lấy ảnh cảnh đầu và tự in chữ hook lên. Bạn không cần làm gì." |
| 4 | Ảnh chụp dòng *❌ Lỗi — Không viết được tiêu đề: …* | "Không viết được tiêu đề: AI trả lời lỗi hai lần liền. Video vẫn còn trong thư mục dự án. Chuột phải dòng đó, Đặt lại trạng thái, Chạy lại Chỉ xuất video, tool xuất lại và đóng gói, không phải vẽ lại ảnh." |
| 5 | Chữ chú thích: *Xuất ra = Bản nháp CapCut → không đóng gói*. | "Ô Xuất ra để Bản nháp CapCut thì không có video MP4 nên không đóng gói. Chọn Video MP4 hoặc Cả hai." |
| 6 | Màn kết: logo LVC Media, địa chỉ imagedocs.lvcmedia.vn. | "Hướng dẫn chi tiết có trên trang imagedocs.lvcmedia.vn. Cần hỗ trợ, nhắn Fanpage LVC Media." |

---

## 3. Bảng theo dõi: dán link vào đây rồi gửi lại

Cột **Mã** khớp với `src/data/videos.ts`. Chỉ cần điền cột **Link YouTube**, kiểu link nào cũng được.

| Kịch bản | Mã | Video | Đợt | Link YouTube |
| --- | --- | --- | --- | --- |
| V1 | `install` | Cài đặt tool lần đầu | 1 | |
| V2 | `license-login` | Đăng nhập và kích hoạt bản quyền | 1 | |
| V3 | `update` | Cập nhật tool | 3 | |
| V4 | `quick-start` | Làm video đầu tiên trong 10 phút | 1 | |
| V5 | `intro` | Giới thiệu LVC Image Gen | 1 | |
| V6 | `accounts-overview` | Quản lý tài khoản: bật, tắt, kiểm tra | 2 | |
| V7 | `accounts-google-auto` | Thêm tài khoản Google tự động | 1 | |
| V8 | `accounts-google-manual` | Thêm tài khoản Google thủ công | 2 | |
| V9 | `accounts-google-bulk` | Thêm tài khoản Google hàng loạt | 2 | |
| V10 | `accounts-muse` | Thêm tài khoản Muse AI | 2 | |
| V11 | `accounts-chatgpt` | Thêm tài khoản ChatGPT | 2 | |
| V12 | `create-image` | Tạo ảnh hàng loạt | 1 | |
| V13 | `replace-character` | Thay thế nhân vật trong ảnh | 3 | |
| V14 | `video-from-subtitle` | Làm video từ phụ đề, âm thanh hoặc link | 1 | |
| V15 | `video-queue` | Hàng đợi: làm nhiều video qua đêm | 2 | |
| V16 | `video-from-script` | Làm video từ ý tưởng hoặc truyện | 2 | |
| V17 | `cast-page` | Nhân vật & bối cảnh: giữ nhân vật nhất quán | 2 | |
| V18 | `auto-cap` | Auto Cap: ghép dự án CapCut | 3 | |
| V19 | `settings` | Tab Cài Đặt | 3 | |
| V20 | `troubleshooting` | Tự xử lý các lỗi thường gặp | 3 | |
| V21 | `api-server` | Bật API Server và gọi API | 3 | |
| V22 | `ai-assistant` | Cho Claude, Cursor điều khiển tool | 3 | |
| V23 | `proxy-pool` | Kho proxy: mỗi tài khoản một IP, chạy không bị chặn | 2 | |
| V24 | `youtube-cookie-pool` | Kho cookie YouTube: hết lỗi Sign in to confirm you're not a bot | 2 | |
| V25 | `publish-package` | Video đóng gói sẵn để đăng: thumbnail, tiêu đề, mô tả | 1 | |

Gửi lại bảng này (hoặc chỉ các dòng đã có link) là đủ. Video nào chưa có link, trang web vẫn hiện khung "Video hướng dẫn đang được cập nhật".
