Ý tưởng: với mỗi sản phẩm, hỏi "có dòng nào trong `order_items` của sản phẩm này không?". Nếu không có dòng nào, `NOT EXISTS` đúng. Đây là cách nên dùng mặc định vì nó nói đúng ý câu hỏi.

```sql
SELECT p.sku, p.name
FROM products p
WHERE NOT EXISTS (SELECT 1
                  FROM order_items oi
                  WHERE oi.product_id = p.product_id);
```

Khi nào dùng: câu hỏi "chưa từng có". `NOT EXISTS` không bị lỗi khi cột so sánh có `NULL`, khác với `NOT IN (SELECT ...)`.
