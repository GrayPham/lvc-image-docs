# Kế hoạch chụp ảnh cho web docs LVC Image Gen

Tài liệu này liệt kê **từng ô ảnh** cần chụp cho trang [imagedocs.lvcmedia.vn](https://imagedocs.lvcmedia.vn).
Mỗi trang `.mdx` đã chừa sẵn các ô ảnh bằng component `<Shot>` trỏ tới một file PNG trong
`public/shots/...`. **Chụp xong, chỉ cần bỏ đúng file PNG vào đúng đường dẫn là ảnh hiện lên**,
không phải sửa lại trang.

> Trang **Kịch Bản → Video** (`lam-video/kich-ban.mdx`) đã chụp đủ 9 ảnh (`public/shots/kich-ban/`).
> Dùng nó làm **mẫu chuẩn** cho mọi trang còn lại: khung cửa sổ, cách khoanh vàng + số đỏ, câu chú thích `① … · ② …`.

---

## 1. Công cụ chụp (đã có sẵn trong mã nguồn tool)

Thư mục `a:\ToolLVC\Lvc_image_automation\tools\chup_anh_docs\`:

| Tệp | Việc |
| --- | --- |
| `launch.py` | Mở **tool thật** ở cửa sổ 1600×1000, rồi nhận lệnh Python qua một thư mục điều khiển. Khi chụp, **email trong mọi ô chữ tự được thay bằng `demo1@gmail.com`, `demo2@gmail.com`…**, tên đăng nhập bản quyền thay bằng *LVC Media*, tên hồ sơ `..._gmail_com` cũng được che. Chụp xong trả lại nguyên văn. |
| `client.py` | Gửi một tệp lệnh cho tool đang mở rồi in kết quả. |
| `annotate.py` | Vẽ **khung vàng phát sáng + số đỏ** lên ảnh đã chụp, có thể làm tối nền ngoài khung (`dim`) và cắt gọn (`crop`). Kiểu đúng như docs LVC Muse. |

### Quy trình

```bat
:: 1) Mở tool ở chế độ nhận lệnh (chọn một thư mục điều khiển bất kỳ)
python -X utf8 -u tools\chup_anh_docs\launch.py C:\temp\ctl_docs

:: 2) Gửi lệnh chụp: mở tab, dựng trạng thái cần chụp, rồi gọi shot(...)
python -X utf8 tools\chup_anh_docs\client.py C:\temp\ctl_docs lenh_chup.py 120

:: 3) Khoanh số + cắt
python -X utf8 tools\chup_anh_docs\annotate.py jobs.json
```

Trong tệp lệnh gửi qua `client.py`, các tên dùng được: `win` (cửa sổ chính), `app`,
`shot(name, {khoá: widget})`, `rect(widget)`, `QApplication`. `shot()` chụp cả cửa sổ ra
`<ctl>/shots/<name>.png` **kèm** `<name>.json` chứa toạ độ pixel của các widget bạn truyền vào —
đúng toạ độ đó dán thẳng vào `rect` của `annotate.py` nên khung luôn nằm đúng chỗ nút thật.

### Định dạng `jobs.json` cho annotate.py

```json
[{ "base": "C:/temp/ctl_docs/shots/s1.png",
   "out":  "F:/LVC_Project2/webdocs/lvc-image-docs/public/shots/tao-anh/tao-image-tong-quan.png",
   "boxes": [ {"rect": [x, y, w, h], "num": 1}, {"rect": [x, y, w, h], "num": 2} ],
   "crop":  [x, y, w, h],
   "dim":   true }]
```

`rect` lấy từ `<name>.json`. Nếu chụp tay (cửa sổ không do `launch.py` dựng, ví dụ cửa sổ
Đăng nhập / cập nhật — xem mục “Chụp tay” bên dưới), tự điền toạ độ `rect` bằng tay.

> **RÀNG BUỘC QUAN TRỌNG:** Không chạy `launch.py` (mở app) khi đang có tiến trình khác test
> trình duyệt/phiên — mở app lúc đó làm hỏng phiên. Chụp vào lúc rảnh.

### Ảnh phải chụp tay (không qua launch.py)

`launch.py` chỉ bắt được **cửa sổ chính** (nó vá `MainWindow.__init__`, chạy sau khi đã đăng nhập).
Các cửa sổ sau xuất hiện **trước/ngoài** cửa sổ chính nên phải **chụp tay** bằng phím `PrtScn`
hoặc Snipping Tool, rồi đưa qua `annotate.py` với `rect` điền tay, và **tự che email/thông tin thật**:

- Cửa sổ **Đăng Nhập / Kích Hoạt Bản Quyền** (trang `bat-dau/dang-nhap`).
- Cửa sổ **Màn hình khởi động** xanh và màn hình **File Explorer** của thư mục đã giải nén (trang `bat-dau/cai-dat`).
- Hộp **🎉 Có phiên bản mới!**, cửa sổ **Đang cập nhật**, hộp **🎉 Có gì mới?** (trang `bat-dau/cap-nhat`).

---

## 2. Quy ước chung

- **Ảnh hero** (ô đầu mỗi trang, ngay dưới khung video): chụp **cả tab** để khách thấy bố cục, khoanh 3–5 vùng lớn.
- **Ảnh theo mục**: chụp cận một khung/thẻ, khoanh từng ô/nút quan trọng.
- Số đỏ trong ảnh đi **từ trên xuống, trái qua phải**, khớp thứ tự câu chú thích `① ② ③…` đã viết sẵn trong trang.
- Luôn để **ít nhất 1 tài khoản** ở trạng thái đẹp (✅ Hoạt động) và **vài prompt/dòng kết quả** cho ảnh có nội dung thật.
- Tổng: **~60 ảnh** (chưa kể 9 ảnh Kịch Bản đã xong).

Ký hiệu cột “Nguồn”: **Auto** = chụp bằng `launch.py`; **Tay** = chụp tay.

---

## 3. Danh sách ảnh theo trang

### 3.1 Trang chủ — `index.mdx` → `public/shots/chung/`

| File | Nguồn | Trạng thái cần có | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `cua-so-chinh.png` | Auto | Mở tab **👤 Tài Khoản**, có vài tài khoản ✅. | ① Thanh bên trái 9 mục làm việc · ② Vùng nội dung của mục đang mở · ③ Thanh xanh dưới đáy (phiên bản, trạng thái) · ④ Phần dưới sidebar: nút thu gọn, số phiên bản, nút cập nhật |

### 3.2 Cài đặt tool — `bat-dau/cai-dat.mdx` → `public/shots/bat-dau/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `cai-dat-thu-muc.png` | Tay | File Explorer mở thư mục đã giải nén. | ① `LVC Image Gen.exe` · ② `lvc_image_update.exe` · ③ `ffmpeg.exe` + `ffprobe.exe` · ④ thư mục `data\firefox-portable` · ⑤ thư mục `extension` |

### 3.3 Đăng nhập bản quyền — `bat-dau/dang-nhap.mdx` → `public/shots/bat-dau/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `dang-nhap.png` | Tay | Cửa sổ **Đăng Nhập** (che tài khoản thật). | ① Ô tài khoản · ② Ô mật khẩu · ③ Nút **Đăng Nhập** |
| `kich-hoat.png` | Tay | Cửa sổ **Kích Hoạt Bản Quyền**. | ① Ô nhập key · ② Nút **Kích Hoạt** · ③ Dòng hạn dùng |

### 3.4 Cập nhật tool — `bat-dau/cap-nhat.mdx` → `public/shots/bat-dau/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `cap-nhat.png` | Tay | Hộp **🎉 Có phiên bản mới!**. | ① Số bản mới · ② Nút **🔄 Cập nhật** · ③ Nút Để sau |

### 3.5 Làm video đầu tiên — `bat-dau/video-dau-tien.mdx`

Dùng lại ảnh hero của **Phụ đề/âm thanh → Video** (`/shots/lam-video/phu-de-tong-quan.png`) — không cần chụp mới. Trang chỉ cần ảnh minh hoạ lộ trình, không có nút riêng.

### 3.6 Tài khoản — tổng quan — `tai-khoan/tong-quan.mdx` → `public/shots/tai-khoan/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `tong-quan.png` | Auto | Mở **👤 Tài Khoản**, tab con Google Flow, vài tài khoản ✅. | ① Hai tab con (Google Flow / Muse AI / ChatGPT) · ② Hàng nút Thực Tác Nhanh + Quản Lý · ③ Thanh lọc · ④ Bảng tài khoản (công tắc **Dùng**, ô tích, cột Trạng thái, cột Hành động) · ⑤ Khung **Nhật ký** dưới bảng |
| `cong-tac-va-o-tich.png` | Auto | Cận một dòng tài khoản. | ① Ô tích đầu dòng (chọn để xoay) · ② Công tắc **Dùng** (bật mới tham gia tạo ảnh) |

### 3.7 Tài khoản Google Flow — `tai-khoan/google-flow.mdx` → `public/shots/tai-khoan/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `google-flow.png` | Auto | Tab con **🎬 Google Flow**. | ① Hàng **⚡ Thực Tác Nhanh** · ② Hàng **⚙️ Quản Lý** · ③ Thanh lọc · ④ Bảng tài khoản · ⑤ Cột **Trạng thái** + **Hành động** |
| `them-tu-dong.png` | Auto | Mở hộp **🤖 Thêm Tài Khoản Tự Động**. | ① Ô Email · ② Ô Mật khẩu · ③ Ô 2FA (khoá bí mật) · ④ Ô Mail khôi phục · ⑤ Nút Thêm |
| `menu-chuot-phai.png` | Auto | Chuột phải một dòng tài khoản, menu mở. | ① 🔐 Đăng nhập tự động · ② 🔄 Reload cookie (Flow + Gemini) · ③ 🔑 Đổi proxy · ④ 🔁 Chuyển trình duyệt · ⑤ 🔍 Kiểm tra |

### 3.8 Tài khoản Muse AI — `tai-khoan/muse-ai.mdx` → `public/shots/tai-khoan/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `muse-ai.png` | Auto | Tab con **🎭 Muse AI**. | ① Hàng Thao Tác Nhanh · ② Thanh lọc · ③ Bảng tài khoản Muse · ④ Cột Trạng thái + Hành động |
| `them-muse.png` | Auto | Hộp **🎭 Thêm Tài Khoản Muse AI**. | ① Ô email/tên · ② Ô cookie · ③ Nút Thêm |

### 3.9 Tài khoản ChatGPT — `tai-khoan/chatgpt.mdx` → `public/shots/tai-khoan/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `chatgpt.png` | Auto | Tab con **💬 ChatGPT**. | ① Hàng Thao Tác Nhanh · ② Ô **Luồng/tài khoản** · ③ Bảng tài khoản · ④ Cột Trạng thái + Hành động |
| `them-chatgpt.png` | Auto | Hộp **💬 Thêm tài khoản ChatGPT**. | ① Ô cookie / trang session · ② Nút Thêm |

### 3.10 Kho proxy & cookie YouTube — `tai-khoan/kho-proxy.mdx` → `public/shots/tai-khoan/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `kho-proxy.png` | Auto | Mở hộp **🌐 Kho proxy** (vài proxy). | ① Ô dán proxy (`ip:port:user:pass`) · ② Nút **🔎 Kiểm IP** · ③ Cột **Ghi chú** (IP ra, lỗi) · ④ Nút **♻️ Bỏ cờ** · ⑤ Nút Lưu/Đóng |
| `cookie-youtube.png` | Auto | Mở hộp **Kho cookie YouTube**. | ① Danh sách tài khoản có cookie · ② Nút lấy cookie · ③ Dòng trạng thái |

### 3.11 Tạo Image — `tao-anh/tao-image.mdx` → `public/shots/tao-anh/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `tao-image-tong-quan.png` | Auto | Mở **🔥 Tạo Image**, có ~10 prompt, vài ảnh đã xong. | ① Dải tác vụ (tab trình duyệt) · ② Thanh nút tác vụ (Thêm Prompts, Bắt đầu, Dừng, 🗑️) · ③ Cột trái: Ảnh tham chiếu, Cài đặt, Tải xuống · ④ Bảng Xem Trước & Chỉnh Sửa · ⑤ Khung Log |
| `them-prompts.png` | Auto | Hộp **📝 Quản lý Prompts**, chế độ Tách theo mốc. | ① Chế độ thêm prompt · ② Ô **Nhập prompt** · ③ Danh sách **Sẽ tạo ra** · ④ Ô **Prompt cố định** + Ghép vào · ⑤ Nút Import từ file / OK |
| `anh-tham-chieu.png` | Auto | Khung **🖼️ Ảnh tham chiếu** có 2–3 ảnh. | ① Ô tích **🔄 Tự động áp dụng** · ② Các ô ảnh #1 #2 #3 · ③ Nút **➕ Thêm** · ④ **👥 Thêm nhân vật hàng loạt** · ⑤ **📚 Gán từ kho** |
| `cai-dat.png` | Auto | Khung **⚙️ Cài đặt**. | ① 📐 Tỷ lệ · ② 🎨 Ảnh/prompt · ③ ⚡ Luồng · ④ 🖼️ Model · ⑤ 🌐 Lấy proxy + 🧽 Gỡ logo + 🔍 Upscale |
| `bang-ket-qua.png` | Auto | Bảng kết quả có dòng ✅ và ❌. | ① Cột Trạng thái · ② Cột Kết quả (ảnh nhỏ) · ③ Thanh dưới: Lọc, **🔄 Chạy lại task lỗi**, Xuất prompt, 📁 Mở |

### 3.12 Thay Thế nhân vật — `tao-anh/thay-the.mdx` → `public/shots/tao-anh/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `thay-the.png` | Auto | Mở **🔄 Thay Thế**, đã import vài ảnh + chọn ảnh mẫu. | ① Bước 1: Import ảnh · ② Bước 2: Chọn ảnh thay thế (khung xem trước) · ③ Bước 3: Mô tả + **📋 Áp dụng cho tất cả** · ④ ⚙️ Cài đặt · ⑤ Bảng kết quả (Ảnh gốc / Ảnh sau / cột Dùng ảnh thay thế) |
| `chon-anh-thay-the.png` | Auto | Hộp **🖼️ Chọn ảnh thay thế**. | ① Thẻ 📚 Kho · ② Thẻ 📤 Upload · ③ Thẻ 🤖 AI · ④ Nút **✅ Chọn** |

### 3.13 Phụ đề/âm thanh → Video — `lam-video/phu-de-am-thanh.mdx` → `public/shots/lam-video/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `phu-de-tong-quan.png` | Auto | Mở **🎞️ Phụ đề/âm thanh → Video**, một dự án đang có cảnh + ảnh. | ① Dải vị trí trong hàng đợi · ② Khối **1 · Nguồn đầu vào** · ③ Khối **2 · Phân cảnh** · ④ Khối **3 · Tạo ảnh** + **4 · Video** · ⑤ Chế độ chạy + nút **Bắt đầu** · ⑥ Khung bên phải (bảng cảnh) |
| `nguon-dau-vao.png` | Auto | Cận khối **1 · Nguồn đầu vào**. | ① Ô dán link · ② Nút Tải về · ③ Chọn file SRT/âm thanh · ④ 🍪 Tự lấy cookie YouTube |
| `tao-anh.png` | Auto | Cận khối **3 · Tạo ảnh**. | ① Model · ② Tỷ lệ · ③ Luồng/tài khoản · ④ Upscale · ⑤ Gỡ logo |
| `dong-goi-dang.png` | Auto | Khối **Đóng gói để đăng** (bật). | ① Ô tích bật đóng gói · ② Số video giữ lại · ③ Titles/Description/Tags/Thumbnail |

### 3.14 Hàng đợi kịch bản — `lam-video/hang-doi.mdx` → `public/shots/lam-video/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `hang-doi.png` | Auto | Trang hàng đợi có vài kịch bản (có dòng đang chạy). | ① Đầu trang · ② Khối Đóng gói để đăng · ③ Hàng Kho proxy + cookie YouTube · ④ Thẻ tiến độ · ⑤ Bảng kịch bản (cột + trạng thái) |
| `them-nhanh.png` | Auto | Hộp **Thêm nhanh vào hàng đợi**. | ① Cột trái: nguồn · ② Cột phải: Áp cho cả mẻ · ③ Nút Thêm |

### 3.15 Nhân vật & bối cảnh — `lam-video/nhan-vat-canh.mdx` → `public/shots/lam-video/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `nhan-vat-canh.png` | Auto | Trang **1. Nhân vật/cảnh** có vài nhân vật đã có ảnh. | ① Hàng nút (Phân tích, 🎨 Tạo ảnh, Kho) · ② Bảng dàn nhân vật · ③ Cột Trạng thái (Đã có ảnh) · ④ Nút gắn ảnh của bạn |

### 3.16 Auto Cap — `cong-cu/auto-cap.mdx` → `public/shots/cong-cu/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `auto-cap.png` | Auto | Mở **✂️ Auto Cap**, đã chọn thư mục ảnh + file tiếng. | ① Khung 📁 Nguồn dữ liệu · ② Khung ⚙️ Tùy chọn (Tên dự án, Độ phân giải) · ③ Khung 🎞 Đầu ra (Draft CapCut) · ④ Nút **⚡ Tạo dự án CapCut** + **🎞 Kết xuất MP4** · ⑤ Ô nhật ký |

### 3.17 API Server — `cong-cu/api-server.mdx` → `public/shots/cong-cu/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `api-server.png` | Auto | Mở **🔌 API Server**, máy chủ **🟢 Đang chạy**, có 1 khoá. | ① **1 · MÁY CHỦ** (Nghe ở, Cổng) · ② **2 · KHOÁ API** · ③ **3 · MẶC ĐỊNH** · ④ Nút Bật/tắt + dòng trạng thái · ⑤ Cột phải: cách gọi + Nhật ký |

### 3.18 Trợ lý AI (MCP) — `cong-cu/tro-ly-ai.mdx` → `public/shots/cong-cu/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `tro-ly-ai.png` | Auto | Mở **🧩 Trợ lý AI**, máy chủ **🟢 Đang chạy**, có khoá. | ① **1 · MÁY CHỦ** · ② **2 · KHOÁ KẾT NỐI** + Tạo khoá mới · ③ Nút Bật/tắt + trạng thái · ④ **3 · CÀI VÀO TRỢ LÝ** (Claude/Cursor/Antigravity) · ⑤ Cột phải: Cách nối + Nhật ký |

### 3.19 Tab Cài Đặt — `cong-cu/cai-dat.mdx` → `public/shots/cong-cu/`

| File | Nguồn | Trạng thái | Khoanh số + chú thích |
| --- | --- | --- | --- |
| `cai-dat.png` | Auto | Mở **⚙️ Cài Đặt**. | ① ① Khoá API · ② ② Tải video từ link (yt-dlp) · ③ ③ Lấy mã xác minh (token reCAPTCHA) · ④ ④ User-Agent & proxy dùng chung · ⑤ ⑤ Chung + Nhật ký |

---

## 4. Trạng thái

- ✅ **Kịch Bản → Video**: xong (9 ảnh trong `public/shots/kich-ban/`).
- ⏳ Còn lại: ~60 ảnh theo bảng trên.
- Thư mục đích: tạo sẵn các thư mục con trong `public/shots/` (`chung`, `bat-dau`, `tai-khoan`, `tao-anh`, `lam-video`, `cong-cu`).

## 5. Việc cần chủ dự án quyết

- Có muốn làm bản **tiếng Anh** của ảnh không (câu chú thích `①…` dịch sang tiếng Anh)? Hiện các trang EN dùng chung ảnh với trang VI.
- Ảnh **chụp tay** (đăng nhập, cập nhật, thư mục cài) cần chủ dự án tự chụp trên máy có bản quyền thật rồi che thông tin.
