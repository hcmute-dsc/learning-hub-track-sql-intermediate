Ý tưởng: với mỗi đơn, đếm các đơn không bị hủy của cùng khách mà đặt trước hoặc cùng lúc. Kết quả giống `ROW_NUMBER`, nhưng không dùng window function, nên giúp bạn hiểu `ROW_NUMBER` đang đếm gì.

```sql
SELECT o.customer_id,
       o.order_id,
       o.order_date::date AS ngay,
       (SELECT COUNT(*)
        FROM orders o2
        WHERE o2.customer_id = o.customer_id
          AND o2.status NOT IN ('pending', 'cancelled')
          AND (o2.order_date, o2.order_id) <= (o.order_date, o.order_id)) AS don_thu
FROM orders o
WHERE o.status NOT IN ('pending', 'cancelled')
  AND o.customer_id IN (2, 4)
ORDER BY o.customer_id, don_thu;
```

Khi nào dùng: để hiểu rõ `ROW_NUMBER` đang đếm gì. Với bảng lớn, cách này chậm hơn: mỗi dòng phải quét lại các đơn cùng khách, còn window function chỉ cần một lần sắp xếp.
