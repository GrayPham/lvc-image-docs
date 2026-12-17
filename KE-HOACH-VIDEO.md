# Kế hoạch video hướng dẫn cho web docs LVC Image Gen

Trang nào cũng đã có **khung video** sẵn (`<TutorialVideo id="..." />`). Khi `url` còn trống,
trang hiện khung *“Video hướng dẫn đang được cập nhật”*, nên vẫn đưa lên mạng được.
**Quay xong chỉ cần dán link YouTube vào đúng mã trong `src/data/videos.ts`** — xem `README.md` mục 1.

Tài liệu này chốt: **chỗ nào thật sự cần video** (thao tác động, nhiều bước nối nhau, khó diễn tả bằng ảnh tĩnh),
video quay cảnh gì **từ đâu tới đâu**, và **độ dài ước tính**. Tham khảo định dạng kịch bản quay cảnh‑theo‑cảnh
trong `KICH-BAN-QUAY-VIDEO.md` (file mẫu của trang này).

## Nguyên tắc chọn: video hay chỉ cần ảnh?

- **Cần video** khi: có luồng nhiều bước nối nhau, có thứ *chạy* (tiến độ, ảnh hiện dần, cửa sổ trình duyệt bật lên), hoặc khách hay làm sai thứ tự.
- **Chỉ cần ảnh** (trong [KE-HOACH-CHUP-ANH.md](./KE-HOACH-CHUP-ANH.md)) khi: màn hình tĩnh, chủ yếu là “ô này nhập gì, nút này làm gì” — ví dụ tab **Cài Đặt**, phần tham chiếu API.

## Định dạng kịch bản quay (mỗi video một khối)

```
[MÃ] tiêu đề — độ dài mục tiêu
0:00  Cảnh mở: màn hình gì, chuột ở đâu
0:xx  Bước 1: bấm/nhập gì → kết quả hiện gì
...
x:xx  Cảnh kết: thành phẩm (ảnh/video ra, thông báo Xong)
Lời đọc: 1–2 câu mỗi cảnh, trùng chữ trên giao diện (Bắt đầu, Thêm Prompts…).
```

---

## Danh sách video (mã khớp `src/data/videos.ts`)

Mức ưu tiên: **P1** = nên quay trước (bán hàng / hay hỏi nhất), **P2** = quan trọng, **P3** = có thì tốt.
“Thay bằng ảnh?” = có thể bỏ video, dùng ảnh tĩnh là đủ.

### Trang chủ & Bắt đầu

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `intro` | P1 | Tổng quan: lướt nhanh 9 mục sidebar, cho xem 1 lần tạo ảnh hàng loạt và 1 video ra lò. Bán ý tưởng “làm hàng loạt”. | 60–90s | Không — cần động |
| `install` | P1 | Giải nén `.rar` → mở `LVC Image Gen.exe` → màn hình khởi động → cửa sổ Đăng nhập hiện ra. | 45–60s | Một phần |
| `license-login` | P1 | Gõ tài khoản/mật khẩu → **Đăng Nhập** → dán key → **Kích Hoạt** → hộp Thành công → vào tool. (Che thông tin thật.) | 45–60s | Không — luồng nhiều bước |
| `update` | P2 | Hộp **🎉 Có phiên bản mới!** → **🔄 Cập nhật** → cửa sổ Đang cập nhật → tool mở lại, hộp **Có gì mới?**. | 40–60s | Có |
| `quick-start` | P1 | Làm video đầu tiên trong 10 phút: bật 1 tài khoản → tab Phụ đề/âm thanh → dán link → Bắt đầu → xem ảnh + video ra. Tua nhanh phần chờ. | 3–5 phút | Không — luồng chính |

### Tài khoản

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `accounts-overview` | P1 | Bố cục tab Tài Khoản; phân biệt **ô tích** (chọn để xoay) vs **công tắc Dùng**; lọc; menu chuột phải; khung Nhật ký. | 60–90s | Một phần |
| `accounts-google-auto` | P1 | Hộp **🤖 Thêm Tài Khoản Tự Động**: điền email/mật khẩu/2FA/mail khôi phục → Thêm → tool tự mở trình duyệt đăng nhập → **dừng lại ở bước cần người** (captcha/OTP/QR) để quay cảnh chờ thao tác tay → xong thành ✅. | 90–120s | Không — có cửa sổ trình duyệt chạy |
| `accounts-google-manual` | P2 | **👤 Đăng nhập thủ công**: cửa sổ Firefox/Chrome mở, đăng nhập tay tới khi vào hẳn, **chờ tool tự đóng cửa sổ**, bảng thành ✅. | 60–90s | Không |
| `accounts-google-bulk` | P2 | Hộp **Thêm hàng loạt**: dán danh sách nhiều tài khoản (mỗi dòng một tài khoản) → Thêm → bảng nở ra. | 45–60s | Có |
| `accounts-muse` | P3 | Hộp **🎭 Thêm Tài Khoản Muse AI**: dán cookie hoặc đăng nhập, chờ tự đóng cửa sổ, thành ✅. | 45–60s | Có |
| `accounts-chatgpt` | P3 | Hộp **💬 Thêm tài khoản ChatGPT** bằng cookie/trang session; chỉnh **Luồng/tài khoản**. | 45–60s | Có |
| `proxy-pool` | P2 | Mở **🌐 Kho proxy**: dán `ip:port:user:pass` → **🔎 Kiểm IP** → cột Ghi chú báo IP ra → bật **Lấy proxy ngẫu nhiên** ở tab Tạo Image. | 60–90s | Một phần |
| `youtube-cookie-pool` | P3 | Khi tải link YouTube bị chặn: bật ô 🍪 tự lấy cookie → tải lại chạy được. | 45s | Có |

### Tạo ảnh

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `create-image` | P1 | **🔥 Tạo Image**: **➕ Thêm Prompts** (dán nhiều prompt) → chọn Tỷ lệ/Model/Luồng → **▶ Bắt đầu** → ảnh hiện dần trong bảng → **📁 Mở** thư mục. | 2–3 phút | Không — có chạy |
| `image-group` | P2 | Chọn 2–3 dòng liền nhau → chuột phải **📦 Gom nhóm** → chạy → ảnh sau nối tiếp ảnh trước (chuỗi liền mạch). | 60–90s | Không |
| `replace-character` | P1 | **🔄 Thay Thế**: import loạt ảnh → chọn ảnh mẫu → sửa Bước 3 → **📋 Áp dụng cho tất cả** → **🚀 Bắt đầu thay thế** → so ảnh gốc/ảnh sau. | 2–3 phút | Không — có chạy |

### Làm video

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `video-from-subtitle` | P1 | **🎞️ Phụ đề/âm thanh → Video**: dán link / chọn SRT → Phân cảnh → Tạo ảnh → Video. Tua nhanh phần chờ; cho xem ảnh hiện dần và video ra. | 4–6 phút | Không — luồng chính |
| `publish-package` | P2 | Bật **Đóng gói để đăng**: sau khi xong, mở thư mục ra → thumbnail, titles, description, tags. | 60–90s | Một phần |
| `video-queue` | P1 | **Hàng đợi**: **Thêm nhanh** nhiều kịch bản → để chạy qua đêm; menu chuột phải (Chạy đã chọn, Đặt lại trạng thái…); tua cho thấy nhiều video xong. | 2–3 phút | Không |
| `video-from-script` | P1 | **📖 Kịch Bản → Video**: đã có đủ 9 ảnh; video quay 5 bước chạy nối nhau (Lời dẫn → Nhân vật → Phân cảnh → Tạo ảnh → Video). | 4–6 phút | Không |
| `cast-page` | P2 | Trang **1. Nhân vật/cảnh**: Phân tích → **🎨 Tạo ảnh** nhân vật → gắn ảnh của bạn (kéo thả) → “Tạo kịch bản với nhân vật”. | 90–120s | Một phần |

### Công cụ & tích hợp

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `auto-cap` | P2 | **✂️ Auto Cap**: chọn thư mục ảnh + file tiếng → **⚡ Tạo dự án CapCut** → mở CapCut thấy dự án; hoặc **🎞 Kết xuất MP4**. | 90–120s | Không — kết quả mở CapCut |
| `api-server` | P3 | **🔌 API Server**: Tạo khoá → Bật máy chủ (🟢) → gọi thử `POST /v1/images` (cửa sổ lệnh) → ảnh ra. | 90s | Một phần |
| `ai-assistant` | P2 | **🧩 Trợ lý AI**: Tạo khoá → Bật máy chủ → **Cài** vào Claude/Cursor → trong khung chat bảo trợ lý “thêm prompt rồi chạy” → thấy tool làm theo. | 2–3 phút | Không — minh hoạ trợ lý điều khiển |
| `settings` | P3 | **⚙️ Cài Đặt**: đi qua 5 khối; nhấn mạnh **③ Lấy mã xác minh** để *Theo profile tài khoản*, **② Cập nhật yt-dlp**. | 60–90s | **Có** — gần như tĩnh, ảnh là đủ |

### Hỗ trợ

| Mã | Ưu tiên | Quay gì (từ → tới) | Độ dài | Thay bằng ảnh? |
| --- | --- | --- | --- | --- |
| `troubleshooting` | P2 | Đọc lỗi ở đâu (rê chuột cột Trạng thái, khung Nhật ký); demo **🔄 Chạy lại task lỗi**; demo **chuyển tài khoản Firefox sang Chrome** khi xưởng token kẹt. | 90–120s | Một phần |

---

## Tổng kết ưu tiên quay

1. **P1 (quay trước):** `intro`, `install`, `license-login`, `quick-start`, `accounts-overview`, `accounts-google-auto`, `proxy-pool`, `create-image`, `replace-character`, `video-from-subtitle`, `video-queue`, `video-from-script`.
2. **P2:** `update`, `accounts-google-manual`, `accounts-google-bulk`, `publish-package`, `cast-page`, `auto-cap`, `ai-assistant`, `troubleshooting`.
3. **P3 / có thể chỉ dùng ảnh:** `accounts-muse`, `accounts-chatgpt`, `youtube-cookie-pool`, `api-server`, `settings`, `image-group`.

> Có sẵn vài video bản cũ đang gắn cờ `old: true` trong `videos.ts` (`install`, `create-image`, `image-group`, `replace-character`). Quay bản mới theo bảng trên rồi thay link và **xoá `old: true`**.

## Việc cần chủ dự án quyết

- Giọng đọc: tự đọc hay dùng giọng AI? (ảnh hưởng nhịp cắt cảnh.)
- Video dùng chung cho bản tiếng Anh (chỉ khác dòng chú thích dưới video, lấy từ trường `en`) hay quay riêng?
- Các cảnh cần **che thông tin thật** (email, key, cookie) khi quay — nên dùng tài khoản/dự án mẫu.
