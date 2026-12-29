# Nanimanga

**Nanimanga** là ứng dụng đọc manga & webtoon miễn phí dành cho Windows — nhẹ, hiện đại, chạy dữ liệu cục bộ trên máy và tương thích hệ sinh thái extension Tachiyomi/Mihon.

> **Tải bản mới nhất:** 👉 [**Trang phát hành (Releases)**](https://github.com/shjnjchjtet/nanimanga-releases/releases/latest)

---

## Tính năng chính

### 📚 Thư viện (Library)
- Thêm/xóa truyện vào thư viện cá nhân và phân loại theo **danh mục (Categories)** tùy chỉnh.
- Lọc nhanh theo *Chưa đọc, Đã tải, Đánh dấu, Hoàn thành, Đang theo dõi* và sắp xếp theo nhiều tiêu chí.
- 3 chế độ hiển thị: **Lưới, Lưới gọn và Danh sách** kèm thanh chỉnh kích thước bìa.
- Chọn nhiều truyện cùng lúc để gán danh mục hoặc xóa hàng loạt.
- **Cập nhật thư viện** thủ công hoặc tự động định kỳ để nhận thông báo chương mới.

### 🧭 Khám phá & Nguồn truyện (Browse)
- Tương thích hệ sinh thái **Extension của Tachiyomi / Mihon** (hỗ trợ kho `index.pb`, `index.min.json` và cài file `.apk`).
- Gắn sẵn nút thêm nhanh kho **Keiyoushi**, hỗ trợ lọc **đa ngôn ngữ** (*Tiếng Việt, English, 日本語, 한국어, 中文...*) và bộ lọc **18+ (NSFW)** 3 chế độ (*Ẩn / Hiện cả / Chỉ 18+*).
- **Cài đặt tất cả** nguồn truyện sau khi lọc ngôn ngữ chỉ với 1 nút bấm (có thanh tiến độ & nút dừng).
- Tự động làm mới danh sách nguồn & extension định kỳ mỗi 5 phút.
- **Tìm truyện** song song trên nhiều nguồn cùng lúc, tự đẩy nguồn có kết quả lên đầu và giữ nguyên kết quả khi quay lại.
- **Chuyển nguồn (Migrate)**: chuyển truyện sang nguồn mới mà vẫn giữ nguyên danh mục và tiến độ chương đã đọc.
- Tích hợp **hướng dẫn nhanh & chi tiết** ngay trong mục Khám phá cho người mới.

### 📖 Trình đọc tối ưu cho PC (Reader)
- **6 chế độ đọc**: *Webtoon (cuộn liền), Dọc tách trang, Manga (Phải → Trái), Comic (Trái → Phải), Trang đôi (RTL / LTR)*.
- **Tự động chuyển chương tiếp theo** khi cuộn chuột hoặc lật trang ở cuối chương.
- Tùy chỉnh tỷ lệ hiển thị (*Khớp ngang, Khớp dọc, Vừa màn hình, Gốc*), thu phóng (`Ctrl + Cuộn chuột`), **cắt viền trắng tự động**, độ sáng, màu nền (*Đen, Xám tối, Trắng, Sepia*) và bộ lọc màu (*Warm, Grayscale, Invert*).
- Cho phép lưu cài đặt trình đọc **riêng cho từng bộ truyện**.
- Đầy đủ phím tắt PC: `←/→` hoặc `A/D` (lật trang), `Space/W/S` (cuộn), `[/]` (đổi chương), `F` (toàn màn hình), `H` (ẩn/hiện thanh công cụ), `M` (đổi chế độ đọc), `+/-` (thu phóng).

### ⬇️ Tải xuống Offline, Cập nhật & Lịch sử
- **Tải chương về đọc offline** (hỗ trợ lưu dạng nén `.cbz` và tự động tải chương mới) với hàng đợi tạm dừng/tiếp tục/sắp xếp lại.
- Tab **Cập nhật** liệt kê chương mới theo ngày; tab **Lịch sử** gom gọn theo từng bộ truyện kèm nút đọc tiếp và xóa lịch sử.
- **Truyện cục bộ (Local Manga)**: nhập trực tiếp các file `.cbz`, `.zip`, `.cbr`, `.rar`, `.epub`, `.pdf` từ máy tính.

### 🔗 Đồng bộ, Sao lưu & Bảo mật
- **Tracking**: kết nối và đồng bộ tiến độ đọc với **MyAnimeList, AniList, Kitsu, Shikimori, Bangumi, MangaUpdates**.
- **Sao lưu & Khôi phục**: tạo và khôi phục file `.tachibk` / `.proto.gz` tương thích với Tachiyomi, Mihon và Tachimanga.
- **Chế độ Ẩn danh (Incognito)** tạm dừng ghi lịch sử & tiến độ đọc; **Khóa ứng dụng bằng mã PIN**.
- **Cửa sổ WebView tích hợp** để mở trực tiếp trang gốc khi cần tương tác; hỗ trợ **SOCKS4/5 Proxy**.
- **Giao diện đa dạng**: Dark, AMOLED, Light, Theo hệ thống, 8 màu nhấn, hỗ trợ song ngữ **Tiếng Việt & English**.

---

## Cài đặt & Bắt đầu nhanh

1. Tải bộ cài đặt mới nhất tại [**Releases**](https://github.com/shjnjchjtet/nanimanga-releases/releases/latest):
   - **`Nanimanga_*_x64-setup.exe`** *(Khuyên dùng — bộ cài nhanh NSIS)*
   - **`Nanimanga_*_x64_en-US.msi`** *(Windows Installer)*
2. Chạy file cài đặt và mở **Nanimanga**. Ở lần chạy đầu tiên, ứng dụng sẽ tự tải và cài lõi `Suwayomi-Server` (kèm sẵn JRE) nếu máy bạn chưa có.
3. Vào mục **Khám phá → Extensions**, bấm **Thêm Keiyoushi (Tachiyomi/Mihon)**, chọn ngôn ngữ (*Tiếng Việt / English*), cài nguồn truyện bạn thích và bắt đầu đọc!

## Cập nhật tự động

Khi có phiên bản mới, nút **Cập nhật app** ở góc dưới thanh menu bên trái sẽ sáng đèn thông báo. Chỉ cần bấm **Cập nhật & Khởi động lại** — ứng dụng sẽ tự tải bản mới, cập nhật ngầm trong vài giây và tự mở lại mà vẫn giữ nguyên toàn bộ thư viện, extension và lịch sử đọc của bạn.
