---
uid: "01a23c7a-fac7-729a-b453-3f715b0b64de"
slug: "recursive-cte"
title: "CTE đệ quy (WITH RECURSIVE)"
summary: "`WITH RECURSIVE`: phần neo, phần đệ quy, điều kiện dừng; duyệt cây `categories` và `employees` theo cả hai chiều; chống vòng lặp bằng mảng đường đi hoặc `CYCLE`"
estimatedMinutes: 45
objectives:
  - "Giải thích được cách PostgreSQL chạy một CTE đệ quy: phần neo, phần đệ quy, working table và điều kiện dừng."
  - "Viết được CTE đệ quy duyệt cây `categories` và `employees` theo cả hai chiều (đi xuống lấy cây con, đi lên lấy chuỗi cha)."
  - "Chặn được vòng lặp vô hạn bằng mảng đường đi hoặc mệnh đề `CYCLE`, và giới hạn độ sâu khi thử nghiệm."
prerequisites:
  - "sql-intermediate/subquery-set-case/subquery"
authors:
  - "github:TienNHM"
license: "MIT"
---

> **Tóm tắt:** CTE đệ quy (`WITH RECURSIVE`) lặp một truy vấn cho tới khi không còn dòng mới, dùng để duyệt dữ liệu dạng cây như danh mục sản phẩm hay sơ đồ tổ chức, khi không biết trước cây sâu bao nhiêu cấp. Bài này dạy cách viết, cách đọc chiều JOIN và cách chặn vòng lặp vô hạn trên DSC Shop.

**Sau bài này bạn có thể:**

- Giải thích được cách PostgreSQL chạy một CTE đệ quy: phần neo, phần đệ quy, working table và điều kiện dừng.
- Viết được CTE đệ quy duyệt cây `categories` và `employees` theo cả hai chiều (đi xuống lấy cây con, đi lên lấy chuỗi cha).
- Chặn được vòng lặp vô hạn bằng mảng đường đi hoặc mệnh đề `CYCLE`, và giới hạn độ sâu khi thử nghiệm.

**Cần biết trước:** [Kết hợp nhiều bảng với JOIN](/lessons/ec9b758d-47df-55b9-bece-b913cdda65f7) (SELF JOIN trên `employees`), [Truy vấn con (subquery) và CTE](../../01-subquery-set-case/lessons/01-subquery.md) (CTE `WITH`).

## 1. Ý tưởng: phần neo, phần đệ quy, điều kiện dừng

CTE thường ([Truy vấn con (subquery) và CTE](../../01-subquery-set-case/lessons/01-subquery.md)) là một truy vấn có tên. CTE đệ quy là một CTE **tham chiếu tới chính nó**, gồm ba phần:

```text
WITH RECURSIVE ten_cte AS (
    <phần neo (anchor)>             -- chạy 1 lần, tạo các dòng xuất phát
    UNION ALL
    <phần đệ quy>                   -- có FROM/JOIN ten_cte, chạy lặp lại
)
SELECT ... FROM ten_cte;
```

Cách PostgreSQL thực thi:

1. Chạy phần neo, đưa kết quả vào kết quả cuối **và** vào một working table (bảng làm việc chứa các dòng vòng vừa sinh).
2. Chạy phần đệ quy, trong đó `ten_cte` chỉ là **các dòng của working table** (các dòng vòng trước vừa sinh ra), không phải toàn bộ kết quả.
3. Dòng mới sinh ra được cộng vào kết quả cuối và trở thành working table của vòng sau.
4. Lặp lại bước 2-3 cho tới khi một vòng **không sinh thêm dòng nào**.

Ví dụ nhỏ nhất, đếm từ 1 đến 5:

```sql
WITH RECURSIVE dem AS (
    SELECT 1 AS n                -- phần neo (anchor)
    UNION ALL
    SELECT n + 1 FROM dem        -- phần đệ quy
    WHERE n < 5                  -- điều kiện dừng
)
SELECT n FROM dem;
```

| n |
| --- |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

Vòng có `n = 5` không thỏa `n < 5` nên không sinh dòng mới, và đệ quy dừng. Bỏ điều kiện dừng đi là truy vấn chạy mãi.

## 2. Duyệt cây danh mục `categories`

Bảng `categories` là cây: `parent_id` trỏ về danh mục cha, danh mục gốc có `parent_id IS NULL`. Liệt kê toàn bộ cây kèm cấp và đường dẫn:

```sql
WITH RECURSIVE cay AS (
    SELECT category_id,
           name,
           parent_id,
           1 AS cap,
           name::text AS duong_dan
    FROM categories
    WHERE parent_id IS NULL

    UNION ALL

    SELECT c.category_id,
           c.name,
           c.parent_id,
           cay.cap + 1,
           cay.duong_dan || ' > ' || c.name
    FROM categories c
    JOIN cay ON c.parent_id = cay.category_id
)
SELECT category_id, cap, duong_dan
FROM cay
ORDER BY duong_dan;
```

| category_id | cap | duong_dan |
| --- | --- | --- |
| 6 | 1 | Điện thoại & Tablet |
| 7 | 2 | Điện thoại & Tablet > Điện thoại |
| 8 | 2 | Điện thoại & Tablet > Máy tính bảng |
| 1 | 1 | Máy tính |
| 2 | 2 | Máy tính > Laptop |
| 3 | 3 | Máy tính > Laptop > Laptop gaming |
| 4 | 3 | Máy tính > Laptop > Laptop văn phòng |
| 5 | 2 | Máy tính > PC & Màn hình |
| 9 | 1 | Phụ kiện |
| 10 | 2 | Phụ kiện > Chuột & Bàn phím |
| 12 | 2 | Phụ kiện > Sạc & Cáp |
| 11 | 2 | Phụ kiện > Tai nghe & Loa |
| 13 | 1 | Thiết bị mạng |

Đọc điều kiện JOIN `c.parent_id = cay.category_id` là: "tìm các danh mục **có cha** là một dòng vừa tìm được". Đó là chiều đi **xuống** cây. Sắp xếp theo `duong_dan` giúp con đứng ngay dưới cha.

`name::text` ở phần neo là bắt buộc: cột `name` có kiểu `VARCHAR(100)`, còn phép nối `||` ở phần đệ quy trả về kiểu khác. Thiếu ép kiểu sẽ báo lỗi (xem [mục Lỗi thường gặp](#lỗi-thường-gặp)).

Sơ đồ dưới đây cho thấy truy vấn trên chạy qua từng vòng:

![CTE đệ quy duyệt cây categories theo từng vòng. Mỗi vòng chỉ JOIN với các dòng vòng ngay trước vừa sinh ra. Vòng 0 là phần neo, điều kiện parent_id IS NULL, cho 4 dòng mới: Máy tính, Điện thoại & Tablet, Phụ kiện, Thiết bị mạng. Vòng 1 là phần đệ quy, lấy con của vòng 0, cho 7 dòng mới: Laptop, PC & Màn hình, Điện thoại, Máy tính bảng, Chuột & Bàn phím, Tai nghe & Loa, Sạc & Cáp. Vòng 2 lấy con của vòng 1, cho 2 dòng mới: Laptop gaming, Laptop văn phòng. Vòng 3 lấy con của vòng 2 nhưng không danh mục nào có parent_id là 3 hoặc 4, working table rỗng nên đệ quy dừng. UNION ALL gom kết quả mọi vòng: 4 + 7 + 2 = 13 dòng, đủ 13 danh mục. Dữ liệu có vòng lặp thì working table không bao giờ rỗng, phải chặn.](../../../assets/img/cte-de-quy-tung-vong.png#gh-light-mode-only)
![CTE đệ quy duyệt cây categories theo từng vòng. Mỗi vòng chỉ JOIN với các dòng vòng ngay trước vừa sinh ra. Vòng 0 là phần neo, điều kiện parent_id IS NULL, cho 4 dòng mới: Máy tính, Điện thoại & Tablet, Phụ kiện, Thiết bị mạng. Vòng 1 là phần đệ quy, lấy con của vòng 0, cho 7 dòng mới: Laptop, PC & Màn hình, Điện thoại, Máy tính bảng, Chuột & Bàn phím, Tai nghe & Loa, Sạc & Cáp. Vòng 2 lấy con của vòng 1, cho 2 dòng mới: Laptop gaming, Laptop văn phòng. Vòng 3 lấy con của vòng 2 nhưng không danh mục nào có parent_id là 3 hoặc 4, working table rỗng nên đệ quy dừng. UNION ALL gom kết quả mọi vòng: 4 + 7 + 2 = 13 dòng, đủ 13 danh mục. Dữ liệu có vòng lặp thì working table không bao giờ rỗng, phải chặn.](../../../assets/img/cte-de-quy-tung-vong-dark.png#gh-dark-mode-only)

<small>File gốc: [nền sáng](../../../assets/diagrams/recursive-queries-window-functions/cte-de-quy-tung-vong.html) · [nền tối](../../../assets/diagrams/recursive-queries-window-functions/cte-de-quy-tung-vong-dark.html)</small>

Bạn có thể tự kiểm chứng số dòng mỗi vòng bằng cách thêm cột đếm vòng rồi GROUP BY:

```sql
WITH RECURSIVE cay AS (
    SELECT category_id, name, 0 AS vong
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, c.name, cay.vong + 1
    FROM categories c
    JOIN cay ON c.parent_id = cay.category_id
)
SELECT vong, COUNT(*) AS so_dong, string_agg(name, ', ' ORDER BY category_id) AS cac_danh_muc
FROM cay
GROUP BY vong
ORDER BY vong;
```

| vong | so_dong | cac_danh_muc |
| --- | --- | --- |
| 0 | 4 | Máy tính, Điện thoại & Tablet, Phụ kiện, Thiết bị mạng |
| 1 | 7 | Laptop, PC & Màn hình, Điện thoại, Máy tính bảng, Chuột & Bàn phím, Tai nghe & Loa, Sạc & Cáp |
| 2 | 2 | Laptop gaming, Laptop văn phòng |

(`string_agg` nối các giá trị trong nhóm thành một chuỗi, ở đây chỉ để in gọn.)

**Lấy một cây con.** Đổi phần neo là có thể bắt đầu từ bất kỳ nút nào. Mọi danh mục thuộc nhánh "Máy tính" và số sản phẩm của từng danh mục:

```sql
WITH RECURSIVE cay_con AS (
    SELECT category_id, name
    FROM categories
    WHERE name = 'Máy tính'

    UNION ALL

    SELECT c.category_id, c.name
    FROM categories c
    JOIN cay_con cc ON c.parent_id = cc.category_id
)
SELECT cc.name AS danh_muc,
       COUNT(p.product_id) AS so_san_pham
FROM cay_con cc
LEFT JOIN products p ON p.category_id = cc.category_id
GROUP BY cc.category_id, cc.name
ORDER BY cc.category_id;
```

| danh_muc | so_san_pham |
| --- | --- |
| Máy tính | 0 |
| Laptop | 0 |
| Laptop gaming | 3 |
| Laptop văn phòng | 3 |
| PC & Màn hình | 3 |

Sản phẩm chỉ gắn vào danh mục lá, nên "Máy tính" và "Laptop" có 0 sản phẩm trực tiếp. Muốn biết nhánh "Máy tính" có bao nhiêu sản phẩm thì cộng cả cây con: 9. Đây là việc mà một JOIN cố định số cấp không làm được khi cây có thể sâu thêm.

## 3. Cây nhân viên: sơ đồ tổ chức và chuỗi quản lý

Ở [Kết hợp nhiều bảng với JOIN](/lessons/ec9b758d-47df-55b9-bece-b913cdda65f7) bạn dùng SELF JOIN để ghép nhân viên với quản lý **trực tiếp**. Muốn đi hết mọi cấp, cần đệ quy. Sơ đồ tổ chức, thụt lề theo cấp:

```sql
WITH RECURSIVE so_do AS (
    SELECT employee_id,
           full_name,
           title,
           1 AS cap,
           full_name::text AS chuoi_quan_ly
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.employee_id,
           e.full_name,
           e.title,
           sd.cap + 1,
           sd.chuoi_quan_ly || ' > ' || e.full_name
    FROM employees e
    JOIN so_do sd ON e.manager_id = sd.employee_id
)
SELECT employee_id,
       repeat('    ', cap - 1) || full_name AS so_do_to_chuc,
       title,
       cap
FROM so_do
ORDER BY chuoi_quan_ly;
```

| employee_id | so_do_to_chuc | title | cap |
| --- | --- | --- | --- |
| 1 | Nguyễn Thành Long | Giám đốc | 1 |
| 2 | &nbsp;&nbsp;&nbsp;&nbsp;Lê Thị Hạnh | Trưởng phòng Kinh doanh | 2 |
| 5 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Đỗ Minh Tuấn | Nhân viên bán hàng | 3 |
| 4 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Phạm Thị Thu | Nhân viên bán hàng | 3 |
| 8 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Kiều Anh Thư | Thực tập sinh bán hàng | 4 |
| 6 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vũ Hoài Nam | Nhân viên bán hàng | 3 |
| 3 | &nbsp;&nbsp;&nbsp;&nbsp;Trần Quốc Bảo | Trưởng phòng Kỹ thuật | 2 |
| 7 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Lâm Gia Huy | Kỹ thuật viên | 3 |

`repeat('    ', cap - 1)` thêm 4 dấu cách cho mỗi cấp, để kết quả trong psql trông như cây. Thứ tự giữa các anh chị em (Đỗ Minh Tuấn trước Phạm Thị Thu) đi theo quy tắc so sánh chuỗi (collation) của database.

**Đi ngược lên cây.** Chuỗi quản lý của thực tập sinh Kiều Anh Thư, từ bạn ấy lên tới giám đốc. Chỉ cần đảo chiều JOIN: tìm nhân viên **là quản lý** của dòng vừa tìm được.

```sql
WITH RECURSIVE cap_tren AS (
    SELECT employee_id, full_name, title, manager_id, 0 AS buoc
    FROM employees
    WHERE full_name = 'Kiều Anh Thư'

    UNION ALL

    SELECT e.employee_id, e.full_name, e.title, e.manager_id, ct.buoc + 1
    FROM employees e
    JOIN cap_tren ct ON e.employee_id = ct.manager_id
)
SELECT buoc, full_name, title
FROM cap_tren
ORDER BY buoc;
```

| buoc | full_name | title |
| --- | --- | --- |
| 0 | Kiều Anh Thư | Thực tập sinh bán hàng |
| 1 | Phạm Thị Thu | Nhân viên bán hàng |
| 2 | Lê Thị Hạnh | Trưởng phòng Kinh doanh |
| 3 | Nguyễn Thành Long | Giám đốc |

Đệ quy dừng ở giám đốc vì `manager_id` của ông là NULL, và `e.employee_id = NULL` không khớp dòng nào.

| Muốn | Điều kiện JOIN trong phần đệ quy |
| --- | --- |
| Đi xuống (tìm con, cấp dưới) | `bang.parent_id = cte.id` |
| Đi lên (tìm cha, cấp trên) | `bang.id = cte.parent_id` |

## 4. Chống vòng lặp vô hạn

Cây "đúng nghĩa" không có vòng. Nhưng dữ liệu thật có thể bị nhập sai: A là cha của B, B là cha của A. Đồ thị như mạng lưới đường đi, quan hệ bạn bè thì có vòng là chuyện bình thường. Khi đó working table không bao giờ rỗng và truy vấn chạy mãi.

Tạo một bản sao `categories` rồi cố tình tạo vòng (không đụng vào bảng gốc của shop):

```sql
DROP TABLE IF EXISTS category_cycle_demo;
CREATE TABLE category_cycle_demo AS
SELECT category_id, name, parent_id FROM categories;
-- Cố tình tạo vòng: "Máy tính" nhận "Laptop gaming" làm cha
UPDATE category_cycle_demo SET parent_id = 3 WHERE category_id = 1;
SELECT * FROM category_cycle_demo WHERE category_id IN (1, 2, 3) ORDER BY category_id;
```

| category_id | name | parent_id |
| --- | --- | --- |
| 1 | Máy tính | 3 |
| 2 | Laptop | 1 |
| 3 | Laptop gaming | 2 |

Giờ Máy tính → Laptop → Laptop gaming → Máy tính → ... Chạy truy vấn duyệt cây thông thường, có đặt giới hạn thời gian 2 giây để không treo máy:

```sql
SET statement_timeout = '2s';
WITH RECURSIVE cay AS (
    SELECT category_id, name, 1 AS cap
    FROM category_cycle_demo
    WHERE category_id = 1
    UNION ALL
    SELECT c.category_id, c.name, cay.cap + 1
    FROM category_cycle_demo c
    JOIN cay ON c.parent_id = cay.category_id
)
SELECT COUNT(*) FROM cay;
RESET statement_timeout;
```

```text
ERROR:  canceling statement due to statement timeout
```

Không có timeout thì truy vấn chạy tới khi bạn tự hủy (Ctrl+C trong psql) hoặc hết bộ nhớ. Dòng `RESET statement_timeout;` cuối khối trả lại thiết lập mặc định, để các truy vấn nặng sau đó (ví dụ trên schema `perf`) không bị hủy sau 2 giây.

Có ba cách chặn, nên dùng ít nhất một:

**Cách 1: giới hạn độ sâu.** Đơn giản, nhưng chỉ là "phanh khẩn cấp": vẫn sinh ra dòng lặp cho tới khi chạm giới hạn.

```sql
WITH RECURSIVE cay AS (
    SELECT category_id, name, 1 AS cap
    FROM category_cycle_demo
    WHERE category_id = 1
    UNION ALL
    SELECT c.category_id, c.name, cay.cap + 1
    FROM category_cycle_demo c
    JOIN cay ON c.parent_id = cay.category_id
    WHERE cay.cap < 6
)
SELECT cap, COUNT(*) AS so_dong
FROM cay
GROUP BY cap
ORDER BY cap;
```

| cap | so_dong |
| --- | --- |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 1 |
| 5 | 2 |
| 6 | 2 |

Truy vấn dừng, nhưng cấp 4-6 là các dòng lặp lại (Máy tính xuất hiện lần nữa ở cấp 4).

**Cách 2: lưu mảng đường đi.** Mỗi dòng mang theo mảng các id đã đi qua. Gặp lại id cũ thì đánh dấu và không đi tiếp. Cách này chạy được trên mọi phiên bản PostgreSQL.

```sql
WITH RECURSIVE cay AS (
    SELECT category_id, name, 1 AS cap,
           ARRAY[category_id] AS da_di_qua,
           FALSE AS gap_vong
    FROM category_cycle_demo
    WHERE category_id = 1

    UNION ALL

    SELECT c.category_id, c.name, cay.cap + 1,
           cay.da_di_qua || c.category_id,
           c.category_id = ANY(cay.da_di_qua)
    FROM category_cycle_demo c
    JOIN cay ON c.parent_id = cay.category_id
    WHERE NOT cay.gap_vong
)
SELECT category_id, name, cap, da_di_qua, gap_vong
FROM cay
ORDER BY da_di_qua;
```

| category_id | name | cap | da_di_qua | gap_vong |
| --- | --- | --- | --- | --- |
| 1 | Máy tính | 1 | {1} | f |
| 2 | Laptop | 2 | {1,2} | f |
| 3 | Laptop gaming | 3 | {1,2,3} | f |
| 1 | Máy tính | 4 | {1,2,3,1} | t |
| 4 | Laptop văn phòng | 3 | {1,2,4} | f |
| 5 | PC & Màn hình | 2 | {1,5} | f |

`ARRAY[...]` tạo mảng, `||` nối thêm phần tử, `x = ANY(mang)` kiểm tra x có trong mảng không. Dòng có `gap_vong = t` chỉ ra chính xác chỗ vòng khép lại: đường đi `{1,2,3,1}`. Đây cũng là cách tìm dữ liệu nhập sai.

**Cách 3: mệnh đề CYCLE (PostgreSQL 14 trở lên).** PostgreSQL tự làm việc của cách 2:

```sql
WITH RECURSIVE cay AS (
    SELECT category_id, name, 1 AS cap
    FROM category_cycle_demo
    WHERE category_id = 1

    UNION ALL

    SELECT c.category_id, c.name, cay.cap + 1
    FROM category_cycle_demo c
    JOIN cay ON c.parent_id = cay.category_id
) CYCLE category_id SET gap_vong USING duong_di
SELECT category_id, name, cap, gap_vong, duong_di
FROM cay
ORDER BY cap, category_id;
```

| category_id | name | cap | gap_vong | duong_di |
| --- | --- | --- | --- | --- |
| 1 | Máy tính | 1 | f | {(1)} |
| 2 | Laptop | 2 | f | {(1),(2)} |
| 5 | PC & Màn hình | 2 | f | {(1),(5)} |
| 3 | Laptop gaming | 3 | f | {(1),(2),(3)} |
| 4 | Laptop văn phòng | 3 | f | {(1),(2),(4)} |
| 1 | Máy tính | 4 | t | {(1),(2),(3),(1)} |

`CYCLE category_id` nghĩa là "coi như gặp vòng khi `category_id` lặp lại trên đường đi". PostgreSQL thêm hai cột: `gap_vong` (đã gặp vòng chưa) và `duong_di` (mảng đường đi), và tự dừng nhánh khi gặp vòng.

Dọn bảng demo:

```sql
DROP TABLE category_cycle_demo;
```

Về `UNION` thay cho `UNION ALL`: `UNION` loại dòng trùng nên đôi khi chặn được vòng, nhưng chỉ khi **cả dòng** trùng hệt. Chỉ cần có cột `cap` hay `duong_dan` thay đổi mỗi vòng là không dòng nào trùng, và vòng lặp vẫn chạy mãi. Đừng dựa vào nó.

> **Ghi chú dialect:** MySQL (từ 8.0) và SQLite cũng viết `WITH RECURSIVE`; MySQL dừng với lỗi khi vượt `cte_max_recursion_depth` (mặc định 1000). SQL Server viết `WITH` **không có** chữ `RECURSIVE`, mặc định báo lỗi khi đệ quy quá 100 cấp (đổi bằng `OPTION (MAXRECURSION n)` ở cuối câu), dùng `+` để nối chuỗi và đòi kiểu dữ liệu của phần neo và phần đệ quy khớp nhau (thường phải `CAST(name AS VARCHAR(MAX))`). SQL Server dùng `TOP n` thay cho `LIMIT n`.

---

## Lỗi thường gặp

**1. Kiểu dữ liệu phần neo và phần đệ quy không khớp.**

```sql
WITH RECURSIVE cay AS (
    SELECT category_id, name AS duong_dan
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, cay.duong_dan || ' > ' || c.name
    FROM categories c
    JOIN cay ON c.parent_id = cay.category_id
)
SELECT * FROM cay;
```

```text
ERROR:  recursive query "cay" column 2 has type character varying(100) in non-recursive term but type character varying overall
LINE 2:     SELECT category_id, name AS duong_dan
                                ^
HINT:  Cast the output of the non-recursive term to the correct type.
```

Sửa: ép kiểu ở phần neo, `name::text AS duong_dan`.

**2. JOIN sai chiều trong phần đệ quy.** Muốn lấy các danh mục con của "Máy tính" nhưng viết `c.category_id = cc.parent_id` (đi lên):

```sql
WITH RECURSIVE cay_con AS (
    SELECT category_id, name, parent_id FROM categories WHERE name = 'Máy tính'
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id
    FROM categories c
    JOIN cay_con cc ON c.category_id = cc.parent_id
)
SELECT category_id, name FROM cay_con;
```

| category_id | name |
| --- | --- |
| 1 | Máy tính |

Chỉ ra đúng một dòng vì "Máy tính" là gốc, không có cha. Không báo lỗi, nên rất dễ bỏ qua. Đối chiếu với bảng chiều JOIN ở [mục 3](#3-cây-nhân-viên-sơ-đồ-tổ-chức-và-chuỗi-quản-lý).

**3. Không có điều kiện dừng hoặc không chống vòng lặp.** Với dữ liệu có thể có vòng (đồ thị, dữ liệu nhập tay), luôn dùng mảng đường đi hoặc `CYCLE`, và đặt `statement_timeout` khi thử nghiệm ([mục 4](#4-chống-vòng-lặp-vô-hạn)).

## Bài tập

Phần bài tập của bài này nằm ở bài tập [**Bài tập: CTE đệ quy**](../exercises/recursive-cte-exercises/statement.md) ngay sau bài học.

## Tóm tắt

- CTE đệ quy = phần neo + `UNION ALL` + phần đệ quy; mỗi vòng chỉ thấy các dòng vòng trước vừa sinh ra, và dừng khi một vòng không sinh dòng mới.
- Đi xuống cây: `bang.parent_id = cte.id`. Đi lên cây: `bang.id = cte.parent_id`.
- Dữ liệu có thể có vòng thì phải chặn: mảng đường đi, mệnh đề `CYCLE` (PostgreSQL 14+), hoặc tối thiểu là giới hạn độ sâu.
- CTE đệ quy cũng sinh được dãy giá trị (số, ngày, tháng) để LEFT JOIN, khi cần hiện cả những mốc không có dữ liệu.

## Đọc thêm

- Tài liệu PostgreSQL: [WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/16/queries-with.html), mục 7.8.2 Recursive Queries và 7.8.2.2 Cycle Detection.
