# Phiếu kết quả đo trang cũ

Họ tên: Hồ Văn Khang 
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): safari

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 (980 px — trang dựng ở 980 px rồi thu nhỏ còn khoảng 0,4 lần; chữ menu 14 px nhìn còn khoảng 5,6 px)|
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải |512 px (innerWidth = 512); khung lọc .filter-panel (240 px) và thẻ sản phẩm .product-card (200 px) không co nên nhiều phần tử vượt mép phải 390 px |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) |Nút "Thêm vào giỏ" (.add-link) cao 25 px; liên kết menu (.main-nav a) là chữ 14 px nội tuyến bị bẻ hai dòng|
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth: 390, scrollWidth: 390 px (mọi thứ xếp dọc một cột, không phần tử nào vượt mép phải) |
