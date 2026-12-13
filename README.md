# Cung Trời Hóa Lạc

Website quản trị giao diện **Cung Trời Hóa Lạc – ULTRA 10.0 · Celestial Sovereign Edition**.

## Website

https://khangpanh6851007-hue.github.io/Conthinhnocuangocde/

## Triển khai GitHub Pages

1. Đặt tệp trang chủ của website là `index.html` tại thư mục gốc repository.
2. Đặt workflow triển khai tại `.github/workflows/deploy.yml`.
3. Trên GitHub, mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **GitHub Actions**.
5. Đẩy các thay đổi lên nhánh `main`. Workflow sẽ tự động triển khai website lên GitHub Pages.

## Cấu trúc tệp

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Ghi chú

Workflow sử dụng GitHub Pages Actions để tải artifact và triển khai website tĩnh. Không cần bước build riêng cho trang HTML thuần.
