# Cung Trời Hóa Lạc

Website tĩnh giao diện quản trị **Cung Trời Hóa Lạc – ULTRA 10.0**.

## Cấu trúc

- `index.html` — trang web chính.
- `.github/workflows/deploy.yml` — tự động triển khai lên GitHub Pages.

## Đưa website lên GitHub Pages

1. Đặt `index.html` ở thư mục gốc của repository.
2. Đặt workflow này tại `.github/workflows/deploy.yml`.
3. Đẩy các thay đổi lên nhánh `main`.
4. Mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
5. Theo dõi trạng thái tại tab **Actions**. Khi workflow hoàn tất, GitHub Pages sẽ cung cấp địa chỉ website.

Workflow được kích hoạt khi có `push` lên nhánh `main` hoặc khi chạy thủ công bằng `workflow_dispatch`.

## Cập nhật website

Chỉnh sửa `index.html`, sau đó commit và push lên `main`. GitHub Actions sẽ tự động triển khai phiên bản mới.
