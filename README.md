# Kho tài khoản

Trang web một người dùng để lưu tài khoản (ID + 1 ảnh) và theo dõi đồng hồ thời hạn.

## Cài đặt (làm một lần)
1. Tạo repo GitHub công khai, tải lên `index.html`, `data.json`, `README.md`.
2. Vào **Settings → Pages**, chọn nhánh `main`, thư mục `/ (root)`, bấm Save. Sau khoảng 1 phút trang chạy tại `https://<tên-bạn>.github.io/<tên-repo>/`.
3. Tạo token: GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token. Chọn **Only select repositories** (chỉ repo này) và quyền **Contents: Read and write**.
4. Mở trang, bấm **Chế độ chủ**, dán token rồi bấm Lưu. Từ đó trang hiện các nút Thêm, Sửa, Xóa và chỉnh đồng hồ.

Chưa dán token thì trang chỉ để xem. Token chỉ lưu trong trình duyệt của bạn.

## Dữ liệu
- `data.json` chứa danh sách tài khoản; ảnh nằm trong thư mục `images/` (tự tạo khi thêm ảnh đầu tiên).
- CSV nhập/xuất có các cột: `id, expiresAt, image` (`expiresAt` dạng `2026-12-31 18:00`, `image` là đường dẫn ảnh, không bắt buộc).
