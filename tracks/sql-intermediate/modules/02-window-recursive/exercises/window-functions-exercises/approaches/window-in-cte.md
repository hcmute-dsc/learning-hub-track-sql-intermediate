Ý tưởng: không được viết `ROW_NUMBER()` trong `WHERE`, nên đưa nó vào một CTE, rồi lọc `don_thu` ở truy vấn ngoài. Đây là cách top-N theo nhóm thường gặp nhất.

```sql
WITH da_danh_so AS (
    SELECT customer_id,
           order_id,
           order_date::date AS ngay,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS don_thu
    FROM orders
    WHERE status NOT IN ('pending', 'cancelled')
)
SELECT customer_id, order_id, ngay, don_thu
FROM da_danh_so
WHERE customer_id IN (2, 4)
ORDER BY customer_id, don_thu;
```

Khi nào dùng: cần số thứ tự, hoặc top-N của mỗi nhóm (đổi `don_thu <= 2` để lấy hai đơn đầu). Dùng `ORDER BY order_date, order_id` để kết quả không đổi khi hai đơn cùng ngày; `ROW_NUMBER` không bao giờ trùng số, còn `RANK` thì có.
