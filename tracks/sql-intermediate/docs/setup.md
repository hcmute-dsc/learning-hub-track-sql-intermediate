Các track SQL dùng chung một môi trường: PostgreSQL 16 chạy trong Docker, với dữ liệu DSC Shop. **Đã cài ở track [SQL cơ bản](/tracks/sql-30-days) thì bỏ qua trang này.** Chưa cài thì làm các bước dưới đây một lần, mất khoảng 20–40 phút, lâu nhất là lần đầu cài Docker trên Windows.

## 1. Chuẩn bị chung

**Terminal.** Trên Windows, track này dùng **PowerShell** (mở Start, gõ "PowerShell"). macOS và Linux dùng **Terminal**. Lệnh nào khác nhau giữa hai loại, bài học hiện thành các tab **Windows / macOS / Linux**: chọn tab đúng máy bạn rồi chép lệnh.

**Tài khoản Learning Hub** (để tải bộ file cài đặt) và **Discord của CLB** để hỏi bài.

## 2. Tải bộ file cài đặt

Trên tab **Chuẩn bị máy** này có thẻ **"Bộ file cài đặt: Docker Compose và dữ liệu DSC Shop"**. Bấm **Tải .zip**, rồi giải nén. Bạn có thư mục `sql-30-days` chứa `docker-compose.yml` và thư mục `setup/`.

Mọi lệnh `docker compose ...` và mọi đường dẫn `setup/...` trong khóa học đều chạy từ thư mục `sql-30-days` này: mở terminal trong thư mục đó trước khi gõ lệnh.

## 3. Dựng PostgreSQL

**Cách 1: Docker (khuyến nghị).** Cài [Docker Desktop](https://www.docker.com/products/docker-desktop/) và mở nó lên (Windows cần WSL2, trình cài sẽ hỏi). Rồi trong thư mục `sql-30-days`:

```sh
docker compose up -d
```

Lần đầu Docker tải image nên mất vài phút. Xong, bạn có:

| Dịch vụ | Địa chỉ | Thông tin đăng nhập |
| --- | --- | --- |
| PostgreSQL 16 | `localhost:5432` | user `postgres`, mật khẩu `postgres`, database `sql_challenge` |
| Adminer (giao diện web) | <http://localhost:8080> | System: PostgreSQL, Server: `db`, user/mật khẩu như trên |

**Cách 2: cài PostgreSQL trực tiếp**, khi máy không chạy được Docker. Các bước nằm trong file [setup/README.md](../setup/README.md) của bộ file cài đặt.

File [setup/README.md](../setup/README.md) còn có: nạp dữ liệu lớn cho các bài hiệu năng (cần từ [ORDER BY và LIMIT, sắp xếp và phân trang](/lessons/e6b0c5cb-4ad5-5d35-b580-b089b579b24b), chậm nhất trước [Index](/lessons/5e972586-b489-513f-b017-17ea2a430910)), cách đưa dữ liệu về trạng thái gốc khi lỡ sửa hỏng, và mô tả các bảng của DSC Shop.

## 4. Tự kiểm tra

```sh
docker compose exec db psql -U postgres -d sql_challenge -c "SELECT version();"
```

Thấy dòng bắt đầu bằng `PostgreSQL 16` là xong. [Giới thiệu SQL, RDBMS và môi trường thực hành](/lessons/cede657f-6c2f-5ddd-b27d-f5b9f8933690) sẽ giải thích từng công cụ.

## 5. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Cannot connect to the Docker daemon` / `error during connect` | Docker chưa chạy. Mở Docker Desktop và chờ báo **Engine running** |
| `no configuration file provided: not found` | Terminal chưa ở thư mục `sql-30-days`. Mở terminal trong thư mục có `docker-compose.yml` |
| `Bind for 0.0.0.0:5432 failed: port is already allocated` | Máy đã có PostgreSQL khác chạy ở cổng 5432. Tắt nó, hoặc dùng luôn bản đó theo Cách 2 |
| Lỗi khác, hoặc chưa hiểu vì sao | Hỏi mentor theo [mục 6](#6-hỏi-ở-đâu) bên dưới, công khai hay **nhắn riêng** đều được |

## 6. Hỏi ở đâu

**Không có câu hỏi nào là ngớ ngẩn.** Mentor viết track này vì muốn bạn hỏi. Câu bạn đang thắc mắc, chắc chắn có người khác cũng đang thắc mắc.

- **Hỏi chung:** kênh Discord của track trên server CLB HCMUTE DSC. Hỏi ở đây thì người khác cũng học được từ câu trả lời.
- **Hỏi riêng:** ngại hỏi trước mọi người thì nhắn riêng (DM) cho mentor của track trên Discord: **@TienNHM**. Hỏi riêng cũng hoàn toàn bình thường.
- **Sau khi nộp bài:** trả lời ngay trong mục "Trao đổi với mentor" dưới nhận xét của bài.

Mọi người trong CLB theo [Quy tắc ứng xử](https://github.com/hcmute-dsc/.github/blob/master/CODE_OF_CONDUCT.md): không ai được chê câu hỏi của bạn, và câu hỏi riêng được giữ kín. Bị đối xử không đúng thì nhắn riêng Ban chủ nhiệm trên Discord.

Khi hỏi, gửi kèm: bạn đang ở bài nào, câu SQL hoặc lệnh đã chạy, và ảnh chụp lỗi (hoặc dán nguyên văn thông báo lỗi).
