# Track `sql-intermediate`: SQL trung cấp

Repo nội dung của track **SQL trung cấp** trên [HCMUTE DSC Learning Hub](https://learn.hcmute-dsc.io.vn): subquery, UNION, CASE, window function, CTE đệ quy, nhập xuất dữ liệu và thiết kế database, trên PostgreSQL 16 với bộ dữ liệu DSC Shop. 3 chương, 8 bài học, 8 bài tập.

Mỗi track một repo `hcmute-dsc/learning-hub-track-<slug>`, cùng chuẩn với template [`learning-hub-track-template`](https://github.com/hcmute-dsc/learning-hub-track-template) ([ADR-10](https://github.com/hcmute-dsc/learning-hub-docs/blob/main/docs/product/DECISIONS.md#adr-10--mỗi-track-một-repo-learning-hub-content-thành-registry)). Nội dung tách từ track [`sql-30-days`](https://github.com/hcmute-dsc/learning-hub-track-sql-30-days) ([learning-hub-content#58](https://github.com/hcmute-dsc/learning-hub-content/issues/58)), giữ nguyên `uid` của bài.

- Nội dung và mục lục: [tracks/sql-intermediate/README.md](tracks/sql-intermediate/README.md)
- Môi trường thực hành (Docker, PostgreSQL 16): [tracks/sql-intermediate/setup/README.md](tracks/sql-intermediate/setup/README.md)
- Nguồn gốc: [hcmute-dsc/sql-challenge](https://github.com/hcmute-dsc/sql-challenge) (giấy phép MIT)

## Bộ track SQL

1. [SQL cơ bản: truy vấn dữ liệu](https://learn.hcmute-dsc.io.vn/tracks/sql-30-days)
2. **SQL trung cấp** (track này)
3. [SQL: database objects](https://learn.hcmute-dsc.io.vn/tracks/sql-database-objects)
4. [SQL trong thực tế](https://learn.hcmute-dsc.io.vn/tracks/sql-in-practice)

## Cấu trúc

```
tracks/sql-intermediate/   # đúng MỘT thư mục, tên = slug của track
  track.yaml                 # thông tin track + danh sách chương
  docs/setup.md              # trang "Chuẩn bị máy"
  docker-compose.yml, setup/ # PostgreSQL 16 + dữ liệu DSC Shop (giống track SQL cơ bản)
  assets/                    # ảnh (≤ 500 KB/ảnh)
  modules/<chương>/
    module.yaml              # danh sách bài học và bài tập của chương
    lessons/*.md             # bài học
    exercises/<slug>/        # exercise.yaml + statement.md
```

Đặc tả đầy đủ: [CONTENT-SPECIFICATION](https://github.com/hcmute-dsc/learning-hub-docs/blob/main/docs/product/CONTENT-SPECIFICATION.md). Cách viết cho dễ hiểu: [TEACHING.md](TEACHING.md).

## Sửa nội dung

Theo [CONTRIBUTING.md](CONTRIBUTING.md): có issue trước, tạo nhánh, chạy validator, mở Pull Request. CI `validate` phải xanh, maintainer duyệt rồi squash merge.

**Merge vào đây chưa lên site.** Để publish, mở PR vào `learning-hub-content`, đổi `commit` của `sql-intermediate` trong `tracks.yaml` sang commit mới nhất trên `main` của repo này. Ban chủ nhiệm duyệt PR đó rồi publish.

Link sang bài ở track SQL khác viết dạng `/lessons/<uid>` hoặc `/exercises/<uid>`; `prerequisites` chỉ trỏ tới bài trong track này (thứ tự giữa các track nằm ở `roadmap.yaml` của `learning-hub-content`).

## Kiểm tra trên máy

```bash
git clone https://github.com/hcmute-dsc/learning-hub ../learning-hub
cd ../learning-hub && npx -y pnpm@9.15.4 install --filter @hub/content... && npx -y pnpm@9.15.4 --filter @hub/content build && cd -
node ../learning-hub/packages/content/dist/cli.js .
```

## Giấy phép

[MIT](LICENSE.md), như repo gốc `sql-challenge`.
