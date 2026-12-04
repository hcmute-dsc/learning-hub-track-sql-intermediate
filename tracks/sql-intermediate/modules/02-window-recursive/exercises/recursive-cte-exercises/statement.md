> Làm trên bộ dữ liệu DSC Shop. Tự viết và chạy truy vấn trước, sau đó mới mở **Đáp án** để so kết quả.

## Bài tập

Các bài chỉ đọc dữ liệu, không cần khôi phục database sau khi làm.

### Cơ bản

**Bài 1.** Liệt kê mọi cấp dưới (trực tiếp và gián tiếp) của Lê Thị Hạnh, kèm khoảng cách cấp so với chị (1 = cấp dưới trực tiếp).

<details>
<summary>Đáp án</summary>

```sql
WITH RECURSIVE cap_duoi AS (
    SELECT employee_id, full_name, title, 0 AS cap
    FROM employees
    WHERE full_name = 'Lê Thị Hạnh'

    UNION ALL

    SELECT e.employee_id, e.full_name, e.title, cd.cap + 1
    FROM employees e
    JOIN cap_duoi cd ON e.manager_id = cd.employee_id
)
SELECT employee_id, full_name, title, cap
FROM cap_duoi
WHERE cap > 0
ORDER BY cap, employee_id;
```

Kết quả:

| employee_id | full_name | title | cap |
| --- | --- | --- | --- |
| 4 | Phạm Thị Thu | Nhân viên bán hàng | 1 |
| 5 | Đỗ Minh Tuấn | Nhân viên bán hàng | 1 |
| 6 | Vũ Hoài Nam | Nhân viên bán hàng | 1 |
| 8 | Kiều Anh Thư | Thực tập sinh bán hàng | 2 |

`WHERE cap > 0` bỏ dòng của chính Lê Thị Hạnh (dòng neo).
</details>

**Bài 2.** In đường dẫn danh mục (breadcrumb) của sản phẩm "Lenovo Legion 5", từ danh mục gốc xuống danh mục của sản phẩm, trên **một dòng**, các cấp ngăn bằng ` > `.

> Gợi ý: Phần neo là danh mục của sản phẩm; phần đệ quy đi **lên** cây. Cuối cùng nối các dòng lại bằng `string_agg(... ORDER BY ...)`.

<details>
<summary>Đáp án</summary>

```sql
WITH RECURSIVE len AS (
    SELECT c.category_id, c.name, c.parent_id, 0 AS buoc
    FROM products p
    JOIN categories c ON c.category_id = p.category_id
    WHERE p.name = 'Lenovo Legion 5'

    UNION ALL

    SELECT c.category_id, c.name, c.parent_id, len.buoc + 1
    FROM categories c
    JOIN len ON c.category_id = len.parent_id
)
SELECT string_agg(name, ' > ' ORDER BY buoc DESC) AS duong_dan
FROM len;
```

Kết quả:

| duong_dan |
| --- |
| Máy tính > Laptop > Laptop gaming |

Đi lên cây nên điều kiện JOIN là `c.category_id = len.parent_id` (tìm danh mục **là cha** của dòng vừa tìm được). `buoc` tăng dần khi đi lên, nên sắp `buoc DESC` để gốc đứng đầu. Đệ quy dừng ở "Máy tính" vì `parent_id` của nó là NULL.
</details>

### Vận dụng

**Bài 3.** Đếm số đơn **offline** đã thanh toán (đơn có `employee_id`) theo từng tháng của năm 2025. Tháng không có đơn offline nào vẫn phải hiện, với số 0. Sinh danh sách 12 tháng bằng CTE đệ quy (không dùng `generate_series`).

> Gợi ý: Chỉ `GROUP BY` tháng thì tháng không có đơn sẽ không có dòng nào. Sinh đủ 12 tháng trước, rồi `LEFT JOIN` số đơn vào.

<details>
<summary>Đáp án</summary>

```sql
WITH RECURSIVE thang AS (
    SELECT DATE '2025-01-01' AS thang

    UNION ALL

    SELECT (thang + INTERVAL '1 month')::date
    FROM thang
    WHERE thang < DATE '2025-12-01'
),
don AS (
    SELECT DATE_TRUNC('month', order_date)::date AS thang,
           COUNT(*) AS so_don
    FROM orders
    WHERE status NOT IN ('pending', 'cancelled')
      AND employee_id IS NOT NULL
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT to_char(t.thang, 'YYYY-MM') AS thang,
       COALESCE(d.so_don, 0) AS so_don_offline
FROM thang t
LEFT JOIN don d ON d.thang = t.thang
ORDER BY t.thang;
```

Kết quả:

| thang | so_don_offline |
| --- | --- |
| 2025-01 | 1 |
| 2025-02 | 1 |
| 2025-03 | 1 |
| 2025-04 | 0 |
| 2025-05 | 1 |
| 2025-06 | 1 |
| 2025-07 | 1 |
| 2025-08 | 1 |
| 2025-09 | 1 |
| 2025-10 | 0 |
| 2025-11 | 1 |
| 2025-12 | 1 |

Chỉ chạy CTE `don` thì ra 10 dòng: tháng 4 và tháng 10 biến mất. Điều kiện dừng `thang < DATE '2025-12-01'` nằm ở phần đệ quy: vòng sinh ra tháng 12 không thỏa nên không sinh tiếp. `+ INTERVAL '1 month'` trả về `timestamp`, nên ép lại `::date` để kiểu của phần neo và phần đệ quy khớp nhau. Đây cũng là cách làm báo cáo trung bình trượt ở [Window function](../../lessons/01-window-functions.md#6-báo-cáo-doanh-thu-theo-tháng-lũy-kế-và-trung-bình-trượt) an toàn khi có tháng trống.
</details>

### Thử thách

**Bài 4.** Tính doanh thu theo **danh mục gốc** (cấp 1), gộp từ toàn bộ cây con của nó, kèm tỷ trọng (tính tỷ trọng bằng `SUM(...) OVER ()` như ở [Window function](../../lessons/01-window-functions.md)). Danh mục gốc chưa bán được gì vẫn phải hiện với doanh thu 0.

> Gợi ý: Phần neo của CTE đệ quy có thể mang theo cột `goc_id` và giữ nguyên nó khi đi xuống cây.

<details>
<summary>Đáp án</summary>

Ý tưởng: CTE đệ quy gắn mỗi danh mục với id gốc của nó (truyền `goc_id` xuống từ phần neo), rồi LEFT JOIN với doanh thu bán hàng.

```sql
WITH RECURSIVE goc AS (
    SELECT category_id, category_id AS goc_id
    FROM categories
    WHERE parent_id IS NULL

    UNION ALL

    SELECT c.category_id, g.goc_id
    FROM categories c
    JOIN goc g ON c.parent_id = g.category_id
),
ban_hang AS (
    SELECT oi.product_id,
           oi.quantity * oi.unit_price * (1 - oi.discount) AS tien
    FROM order_items oi
    JOIN orders o ON o.order_id = oi.order_id
    WHERE o.status NOT IN ('pending', 'cancelled')
),
doanh_thu_goc AS (
    SELECT g.goc_id,
           COALESCE(ROUND(SUM(bh.tien)), 0) AS doanh_thu
    FROM goc g
    LEFT JOIN products p  ON p.category_id = g.category_id
    LEFT JOIN ban_hang bh ON bh.product_id = p.product_id
    GROUP BY g.goc_id
)
SELECT c.name AS danh_muc_goc,
       d.doanh_thu,
       ROUND(100.0 * d.doanh_thu / SUM(d.doanh_thu) OVER (), 1) AS pct
FROM doanh_thu_goc d
JOIN categories c ON c.category_id = d.goc_id
ORDER BY d.doanh_thu DESC;
```

Kết quả:

| danh_muc_goc | doanh_thu | pct |
| --- | --- | --- |
| Máy tính | 282181500 | 52.6 |
| Điện thoại & Tablet | 188452500 | 35.1 |
| Phụ kiện | 65657000 | 12.2 |
| Thiết bị mạng | 0 | 0.0 |

Tổng ba nhóm bằng 536291000, khớp với tổng doanh thu 22 tháng ở Bài 3 của [Bài tập: Window function](../window-functions-exercises/statement.md). Lọc trạng thái đơn được đặt trong CTE `ban_hang` chứ không ở WHERE ngoài cùng, để LEFT JOIN không biến thành INNER JOIN (bẫy đã gặp ở [Kết hợp nhiều bảng với JOIN](/lessons/ec9b758d-47df-55b9-bece-b913cdda65f7)).
</details>

**Bài 5.** Với mỗi nhân viên có cấp dưới, tính tổng số cấp dưới (mọi cấp) và tổng lương của cả nhóm (gồm chính người đó). Chỉ dùng **một** CTE đệ quy cho tất cả nhân viên.

> Gợi ý: Cho **mọi** nhân viên làm điểm xuất phát ở phần neo, và giữ cột "trưởng nhóm" qua các vòng.

<details>
<summary>Đáp án</summary>

Mẹo: phần neo lấy **mọi** nhân viên làm trưởng nhóm của chính mình, rồi đệ quy đi xuống, cột `truong_nhom` được giữ nguyên qua các vòng.

```sql
WITH RECURSIVE nhom AS (
    SELECT employee_id AS truong_nhom, employee_id, salary
    FROM employees

    UNION ALL

    SELECT n.truong_nhom, e.employee_id, e.salary
    FROM employees e
    JOIN nhom n ON e.manager_id = n.employee_id
)
SELECT e.full_name,
       COUNT(*) - 1 AS so_cap_duoi,
       SUM(n.salary) AS tong_luong_ca_nhom
FROM nhom n
JOIN employees e ON e.employee_id = n.truong_nhom
GROUP BY n.truong_nhom, e.full_name
HAVING COUNT(*) > 1
ORDER BY so_cap_duoi DESC, e.full_name;
```

Kết quả:

| full_name | so_cap_duoi | tong_luong_ca_nhom |
| --- | --- | --- |
| Nguyễn Thành Long | 7 | 151000000 |
| Lê Thị Hạnh | 4 | 66000000 |
| Phạm Thị Thu | 1 | 17000000 |
| Trần Quốc Bảo | 1 | 40000000 |

`COUNT(*) - 1` trừ chính trưởng nhóm; `HAVING COUNT(*) > 1` bỏ những người không có cấp dưới.
</details>
