# Vì sao Parameterized Logging (`{}`) tối ưu hơn phép cộng chuỗi (`+`)

- Khi dùng toán tử `+` trong log, chuỗi sẽ được nối **ngay lập tức**, kể cả khi log level đó đang bị tắt (ví dụ DEBUG bị disable). JVM vẫn phải tạo String mới, tốn CPU và GC, dù logger cuối cùng không ghi gì.

- Với parameterized logging, ví dụ `log.info("Update stock for product {} with qty {}", productId, qty)`, framework logging (SLF4J/Logback) sẽ **chỉ format chuỗi khi log level tương ứng được bật**. Nếu INFO bị tắt, chuỗi sẽ không được tạo, tiết kiệm tài nguyên.

- Parameterized logging giúp code gọn, dễ đọc hơn và tránh lỗi format thủ công. Nó cũng khuyến khích lập trình viên không lạm dụng string concatenation trong logging trên những luồng gọi lặp lại nhiều lần (hot path).
