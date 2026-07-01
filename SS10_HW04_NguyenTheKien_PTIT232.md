# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

## Prompt đã thiết kế

```
[Vai trò]
Hãy đóng vai một Solution Architect chuyên thiết kế NFR cho hệ thống 
thương mại điện tử quy mô lớn, có kinh nghiệm xử lý sự kiện traffic 
cao điểm (Flash Sale, Black Friday).

[Mục tiêu]
Sinh tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements) 
cho hệ thống Guai-api của dự án Shop AI. Phân tích và đưa ra chỉ tiêu 
kỹ thuật rõ ràng, đo lường được cho 3 khía cạnh bắt buộc:

1. Response Time — Thời gian phản hồi tối đa cho các endpoint tra cứu 
   sản phẩm (GET /api/v1/products, GET /api/v1/products/{id}, 
   GET /api/v1/products/search).

2. Database Performance — Hiệu suất MySQL: đề xuất chiến lược Indexing 
   cụ thể cho các bảng products, orders, cart_items. Nêu rõ cột nào 
   cần đánh Index, loại Index (B-Tree, Composite, Covering), và lý do.

3. JWT Security — Độ trễ và an toàn bảo mật của luồng cấp phát/xác thực 
   JWT: thời gian sinh token, thời gian verify, TTL (Time To Live), 
   thuật toán mã hóa, và cơ chế chống tấn công (Replay Attack, 
   Token Theft).

[Ngữ cảnh]
- Hệ thống Java 17, Spring Boot 3.x, MySQL 8.0.
- Dự kiến 10,000 người dùng đồng thời trong sự kiện Flash Sale.
- Database chứa ~500,000 sản phẩm và ~2 triệu đơn hàng.

[Ràng buộc]
- Mỗi NFR phải có mã định danh (NFR-PERF-001, NFR-DB-001, NFR-SEC-001...).
- Mỗi chỉ tiêu phải đo lường được (có đơn vị: ms, %, requests/second).
- Đề xuất chiến lược Indexing phải có câu lệnh SQL CREATE INDEX cụ thể.
- JWT phải nêu rõ thuật toán (HS256/RS256), TTL Access Token, TTL Refresh Token.

[Định dạng]
Trình bày dưới dạng Markdown Table, chia 3 nhóm rõ ràng. Viết bằng tiếng Việt.
```

## Bảng tài liệu NFR do AI sinh ra

### Nhóm 1: Response Time — Hiệu năng API

| Mã NFR | Yêu cầu | Chỉ tiêu kỹ thuật | Điều kiện đo |
|---|---|---|---|
| NFR-PERF-001 | Thời gian phản hồi endpoint danh sách sản phẩm `GET /api/v1/products` | ≤ 200ms (P95) | 10,000 concurrent users, database 500K products, có pagination (page=1, size=20) |
| NFR-PERF-002 | Thời gian phản hồi endpoint chi tiết sản phẩm `GET /api/v1/products/{id}` | ≤ 50ms (P95) | Truy vấn theo Primary Key, có Redis cache layer |
| NFR-PERF-003 | Thời gian phản hồi endpoint tìm kiếm `GET /api/v1/products/search?keyword=...` | ≤ 500ms (P95) | Full-text search trên 500K records, có Index |
| NFR-PERF-004 | Throughput tối thiểu của hệ thống trong Flash Sale | ≥ 1,000 requests/second | Sustained load trong 30 phút liên tục |
| NFR-PERF-005 | Tỷ lệ lỗi (Error Rate) tối đa cho phép | ≤ 0.1% (HTTP 5xx) | Dưới mọi điều kiện tải bình thường |

### Nhóm 2: Database Performance — Chiến lược Indexing MySQL

| Mã NFR | Bảng | Cột cần Index | Loại Index | Lý do | Câu lệnh SQL |
|---|---|---|---|---|---|
| NFR-DB-001 | `products` | `category_id`, `status` | Composite B-Tree | Truy vấn lọc sản phẩm theo danh mục + trạng thái (WHERE category_id = ? AND status = 'ACTIVE') chiếm 80% traffic | `CREATE INDEX idx_products_category_status ON products(category_id, status);` |
| NFR-DB-002 | `products` | `name`, `description` | FULLTEXT | Hỗ trợ tìm kiếm sản phẩm theo từ khóa (MATCH...AGAINST) | `CREATE FULLTEXT INDEX idx_products_search ON products(name, description);` |
| NFR-DB-003 | `products` | `price` | B-Tree | Truy vấn sắp xếp và lọc theo khoảng giá (WHERE price BETWEEN ? AND ? ORDER BY price) | `CREATE INDEX idx_products_price ON products(price);` |
| NFR-DB-004 | `orders` | `user_id`, `created_at` | Composite B-Tree | Truy vấn lịch sử đơn hàng theo user, sắp xếp theo thời gian mới nhất | `CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);` |
| NFR-DB-005 | `orders` | `status` | B-Tree | Lọc đơn hàng theo trạng thái (PENDING, PAID, SHIPPED, COMPLETED) | `CREATE INDEX idx_orders_status ON orders(status);` |
| NFR-DB-006 | `cart_items` | `user_id`, `product_id` | Composite Unique | Đảm bảo mỗi user chỉ có 1 record cho mỗi sản phẩm trong giỏ, tăng tốc truy vấn findByUserIdAndProductId | `CREATE UNIQUE INDEX idx_cart_user_product ON cart_items(user_id, product_id);` |

### Nhóm 3: JWT Security — Bảo mật xác thực

| Mã NFR | Yêu cầu | Chỉ tiêu kỹ thuật | Chi tiết |
|---|---|---|---|
| NFR-SEC-001 | Thuật toán ký JWT | HS256 (HMAC-SHA256) | Secret key tối thiểu 256-bit, lưu trong biến môi trường, không hardcode |
| NFR-SEC-002 | TTL Access Token | 15 phút (900 giây) | Đủ ngắn để giảm thiểu thiệt hại khi token bị đánh cắp |
| NFR-SEC-003 | TTL Refresh Token | 7 ngày (604,800 giây) | Cho phép duy trì phiên làm việc dài, áp dụng Token Rotation (dùng 1 lần) |
| NFR-SEC-004 | Thời gian sinh Access Token | ≤ 5ms | Đo trên server (không tính network latency) |
| NFR-SEC-005 | Thời gian verify Token | ≤ 2ms | Parse + verify signature trên mỗi request qua JWT Filter |
| NFR-SEC-006 | Chống Replay Attack | Blacklist token đã revoke trong Redis | Khi user logout hoặc đổi mật khẩu, token cũ phải bị vô hiệu hóa ngay lập tức. TTL của blacklist entry = TTL còn lại của token |
| NFR-SEC-007 | Chống Token Theft | Bind token với IP + User-Agent | Nếu token được sử dụng từ IP hoặc thiết bị khác với lúc đăng nhập → yêu cầu xác thực lại (re-authentication) |
| NFR-SEC-008 | Mã hóa mật khẩu | BCrypt (strength = 12) | Thời gian hash ≈ 200ms, đủ chậm để chống brute-force nhưng không ảnh hưởng UX |
