# Phiếu kết quả đo trang cũ

Họ tên: Vũ Minh Quân
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512; .products, .product-grid, .product-card  |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | link: 19,2px; nút: 25 px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | 390; 390 |
