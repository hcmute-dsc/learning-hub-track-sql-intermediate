Ý tưởng: nối sản phẩm với dòng chi tiết đơn. Sản phẩm nào không có dòng nào sẽ được giữ lại với cột `oi` là `NULL`, nên chỉ cần lọc `IS NULL`.

```sql
SELECT p.sku, p.name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.product_id IS NULL;
```

Khi nào dùng: khi bạn cũng cần cột từ bảng bên phải, hoặc muốn đọc theo kiểu nối bảng quen thuộc. Lọc `IS NULL` bằng một cột luôn có giá trị khi có khớp (ở đây là khóa nối `oi.product_id`). Nếu lọc bằng cột có thể `NULL` trong bảng bên phải, kết quả có thể sai.
