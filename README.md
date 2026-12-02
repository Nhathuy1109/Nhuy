# Kiểm tra tên minh chứng ĐRL

Web tĩnh (một file `index.html`), không cần cài đặt hay build.

## Đưa lên GitHub Pages
- Tạo repo mới, tải `index.html` và `README.md` lên nhánh `main`.
- Vào Settings, chọn Pages, Source là "Deploy from a branch", chọn `main` và thư mục `/ (root)`.
- Đợi 1-2 phút, mở link `https://<tên-github>.github.io/<tên-repo>/`.

## Tạo Google API key (miễn phí)
- Vào console.cloud.google.com, tạo project.
- Bật 2 API: Google Drive API và Google Sheets API.
- Credentials, chọn Create credentials, API key.
- Nên giới hạn key theo HTTP referrer: `https://<tên-github>.github.io/*`.

## Điều kiện để quét được
- Thư mục minh chứng và Sheet danh sách hoạt động phải chia sẻ "Bất kỳ ai có đường liên kết có thể xem".
- Thư mục gốc chứa thư mục `Mục ...` (một sinh viên) hoặc chứa thư mục từng sinh viên (cả lớp).

## Quy tắc đặt tên được kiểm tra
- Thư mục: `Mục 1C_14 hoạt động_Huy046`
- File: `27_Tên hoạt động_HK3_1c3c3d5a_Huy046.jpg`
- Đối chiếu danh sách hoạt động: STT tồn tại, tên khớp, mã mục có trong cột điểm của hoạt động đó.
- Danh sách hoạt động đọc theo cột: B là STT, C là tên, I đến U là các mục 1C, 1D, 1E, 1F, 3A, 3B, 3C, 3D, 4B, 4C, 4D, 5A, 5B.

## Lưu ý
- API key nhập trên trang chỉ lưu trong trình duyệt của bạn (localStorage), không gửi đi đâu ngoài Google.
- Nếu không dùng API, có thể dán danh sách tên và dán các dòng từ Sheet vào các ô tương ứng.
