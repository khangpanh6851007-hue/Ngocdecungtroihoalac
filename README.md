# Cung Trời Hóa Lạc – Thiên Đình Ultra 3.1

Ứng dụng web giao diện tiếng Việt mô phỏng cổng quản trị Thiên Đình, xây dựng bằng HTML, CSS và JavaScript thuần.

## Giới thiệu

**Thiên Đình Ultra 3.1** có giao diện phong cách đen – vàng, hiệu ứng sao băng và bố cục thích ứng với điện thoại, máy tính bảng và máy tính.

## Tính năng

- Màn hình đăng nhập quản lý với một tài khoản được cấu hình sẵn trong mã nguồn.
- Bảng điều khiển Thiên Đình.
- Danh sách 195 quốc gia: tìm kiếm, chọn tất cả và bỏ chọn.
- Các nút phép thuật mô phỏng: mưa, gió, bão và sấm sét.
- Ban hành sắc lệnh mô phỏng cho các quốc gia đã chọn.
- 12 phân khu chức năng:
  1. Hồ sơ Ngọc Đế.
  2. Đại Điện Thiên Đình.
  3. Lịch Thiên Giới.
  4. Đồng hồ Thiên Mệnh.
  5. Sổ ghi sắc lệnh.
  6. Bản đồ Tam Giới (minh họa).
  7. Hệ thống Long Thần.
  8. Bảng điều khiển thần phép.
  9. Bảng xếp hạng thần tiên (dữ liệu mẫu).
  10. Kho báu Thiên Đình (danh mục mẫu).
  11. Thông báo Thiên Đình.
  12. Trung tâm bảo mật.
- Đồng hồ Nhân Gian lấy thời gian từ thiết bị.
- Đồng hồ Thiên Giới sử dụng thiên lịch giả tưởng riêng: 1 giây Thiên Giới tương đương 2 giây Nhân Gian; lịch mô phỏng có 12 tháng, mỗi tháng 30 ngày.
- Một số dữ liệu như hồ sơ, ghi chú lịch, sắc lệnh và thông báo được lưu trong `localStorage` của trình duyệt.

## Chạy ứng dụng trên máy

1. Tải hoặc clone repository.
2. Đặt file HTML của phiên bản muốn chạy thành `index.html` ở thư mục gốc.
3. Mở `index.html` bằng trình duyệt hiện đại.

Không cần cài đặt Node.js hoặc chạy backend cho bản demo tĩnh này.

## Đưa lên GitHub Pages

1. Tạo repository trên GitHub.
2. Tải mã nguồn ứng dụng lên repository.
3. Đảm bảo file trang chính có tên **`index.html`** và nằm ở thư mục gốc.
4. Mở **Settings → Pages**.
5. Trong phần **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn nhánh `main` và thư mục `/(root)`, sau đó nhấn **Save**.
7. Chờ GitHub Pages triển khai và mở đường dẫn được hiển thị trong mục Pages.

> Nếu giữ tên file là `cung-troi-hoa-lac-ultra-3.1.html`, GitHub Pages vẫn có thể phục vụ file đó theo đường dẫn riêng, nhưng trang chủ repository sẽ cần một `index.html`.

## Công nghệ sử dụng

- HTML5
- CSS3
- JavaScript
- Tailwind CSS qua CDN
- Google Fonts: Cinzel và Inter
- `localStorage` để lưu một số dữ liệu cục bộ

Ứng dụng dùng CDN cho Tailwind CSS và Google Fonts; cần kết nối Internet để tải các tài nguyên này. Có thể cần điều chỉnh nếu muốn đóng gói chạy hoàn toàn ngoại tuyến.

## Lưu ý quan trọng về bảo mật

Đây là bản demo frontend tĩnh. Kiểm tra đăng nhập được thực hiện trong JavaScript phía trình duyệt; vì vậy **không thể xem đây là cơ chế xác thực an toàn**. Người có quyền truy cập mã nguồn có thể đọc hoặc thay đổi logic đăng nhập.

Không sử dụng bản này để bảo vệ dữ liệu nhạy cảm hoặc làm cổng quản trị thực tế. Nếu triển khai công khai, hãy chuyển xác thực và phân quyền sang backend, lưu mật khẩu bằng phương pháp băm an toàn, và không đưa thông tin đăng nhập vào mã nguồn công khai.

Dữ liệu `localStorage` chỉ nằm trên trình duyệt và thiết bị hiện tại; không tự đồng bộ giữa người dùng hoặc thiết bị. Các hiệu ứng thời tiết, sắc lệnh và bản đồ Tam Giới chỉ là mô phỏng trong ứng dụng, không điều khiển thời tiết thật hay dịch vụ bên ngoài.

## Phiên bản

- **Tên:** Cung Trời Hóa Lạc – Thiên Đình Ultra
- **Phiên bản:** 3.1
- **Định dạng:** Ứng dụng web tĩnh
- **Ngôn ngữ giao diện:** Tiếng Việt
