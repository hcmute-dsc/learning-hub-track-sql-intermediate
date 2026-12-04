# SQL trung cấp

Đi tiếp sau SQL cơ bản: subquery, UNION và CASE, window function và CTE đệ quy, rồi nhập xuất dữ liệu và thiết kế database cho đúng. Vẫn trên PostgreSQL 16 với dữ liệu DSC Shop. Cần học xong track SQL cơ bản trước.

Nguồn: tách từ [sql-30-days](https://github.com/hcmute-dsc/learning-hub-track-sql-30-days) @ `0fbf73d`, gốc là [hcmute-dsc/sql-challenge](https://github.com/hcmute-dsc/sql-challenge) (giấy phép MIT).

## Chuẩn bị môi trường

Cần Docker. Trong thư mục này chạy `docker compose up -d`, xem [setup/README.md](setup/README.md). Đã dựng ở track SQL cơ bản thì dùng lại, không cần dựng lần nữa.

## Mục lục

### Chương 1: Subquery, phép toán tập hợp và CASE

- [Truy vấn con (subquery) và CTE](modules/01-subquery-set-case/lessons/01-subquery.md)
- [UNION, INTERSECT và EXCEPT](modules/01-subquery-set-case/lessons/02-union-intersect.md)
- [CASE và tổng hợp có điều kiện](modules/01-subquery-set-case/lessons/03-case-when.md)
- [Ôn tập: báo cáo trên DSC Shop](modules/01-subquery-set-case/lessons/04-review.md)
- [Bài tập: Truy vấn con (subquery) và CTE](modules/01-subquery-set-case/exercises/subquery-exercises/statement.md)
- [Bài tập: UNION, INTERSECT và EXCEPT](modules/01-subquery-set-case/exercises/union-intersect-exercises/statement.md)
- [Bài tập: CASE và tổng hợp có điều kiện](modules/01-subquery-set-case/exercises/case-when-exercises/statement.md)
- [Bài tập: Ôn tập - Báo cáo trên DSC Shop](modules/01-subquery-set-case/exercises/review-exercises/statement.md)

### Chương 2: Window function và CTE đệ quy

- [Window function](modules/02-window-recursive/lessons/01-window-functions.md)
- [CTE đệ quy (WITH RECURSIVE)](modules/02-window-recursive/lessons/02-recursive-cte.md)
- [Bài tập: Window function](modules/02-window-recursive/exercises/window-functions-exercises/statement.md)
- [Bài tập: CTE đệ quy](modules/02-window-recursive/exercises/recursive-cte-exercises/statement.md)

### Chương 3: Nhập xuất dữ liệu và thiết kế database

- [Nhập và xuất dữ liệu với CSV](modules/03-data-and-design/lessons/01-import-export-data.md)
- [Thiết kế cơ sở dữ liệu](modules/03-data-and-design/lessons/02-database-design-best-practices.md)
- [Bài tập: Nhập và xuất dữ liệu với CSV](modules/03-data-and-design/exercises/import-export-data-exercises/statement.md)
- [Bài tập: Thiết kế cơ sở dữ liệu](modules/03-data-and-design/exercises/database-design-best-practices-exercises/statement.md)

## Bộ track SQL

1. [SQL cơ bản: truy vấn dữ liệu](https://learn.hcmute-dsc.io.vn/tracks/sql-30-days)
2. **SQL trung cấp** (track này)
3. [SQL: database objects](https://learn.hcmute-dsc.io.vn/tracks/sql-database-objects)
4. [SQL trong thực tế](https://learn.hcmute-dsc.io.vn/tracks/sql-in-practice)
