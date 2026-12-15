# Dựng môi trường dev BE cho B2B (Bước 0)

Dành cho người làm core-service nhánh `feat/b2b` và các nhánh cụm `feat/b2b-c*`. Làm một lần trước khi code cụm C0.

## Vì sao cần

`.env` local hiện trỏ thẳng vào **DB staging** (Supabase). Chạy migration B2B mới hoặc tạo dữ liệu test từ máy local sẽ ghi vào staging. Redis và RabbitMQ local chưa chạy, nên các job B2B không chạy được:
- import thành viên;
- gửi lời mời;
- giao học;
- nhắc.

| Hạng mục | Hiện trạng | Sau Bước 0 |
|---|---|---|
| PostgreSQL | Supabase staging | Postgres 15 trong Docker, cổng 5432 |
| Redis (BullMQ) | `127.0.0.1:6379`, chưa chạy | Redis 7 trong Docker |
| RabbitMQ | `localhost:5672`, chưa chạy | RabbitMQ 3 trong Docker |
| S3 | bucket dùng chung `media-nest.weupbook.com` | giữ endpoint, nhưng ghi vào prefix `b2b-dev/` |
| Mail (Mailjet) | key thật, mailer B2B không có dry-run | dry-run / allowlist (story EP-2986) |
| `B2B_WEB_URL` | thiếu, mặc định trong code là `https://b2b.weupbook.com` (domain cũ) | đặt rõ cho từng môi trường |

## 1. Dịch vụ phụ trợ bằng Docker

Tạo `docker-compose.dev.yml` trong `elearning-core-service`. Không sửa `docker-compose.yml` vì file này dùng để deploy.

```yaml
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: weup
      POSTGRES_PASSWORD: weup_dev
      POSTGRES_DB: elearning_b2b_dev
    ports: ["5432:5432"]
    volumes: [b2b_pg:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports: ["5672:5672", "15672:15672"]
volumes:
  b2b_pg:
```

```bash
docker compose -f docker-compose.dev.yml up -d
```

Mật khẩu ở trên chỉ dùng cho máy local, không commit `.env` có giá trị thật.

## 2. Biến môi trường dev

Copy `.env` thành `.env.local`, sửa đúng các biến sau. Bản `.env` gốc trỏ staging, giữ lại để tham chiếu.

| Biến | Giá trị dev |
|---|---|
| `POSTGRES_URL` | `postgresql://weup:weup_dev@localhost:5432/elearning_b2b_dev` |
| `REDIS_HOST` / `REDIS_PORT` | `127.0.0.1` / `6379` |
| `RABBITMQ_URL` | `amqp://localhost:5672` |
| `RABBITMQ_QUEUE_PREFIX` | `b2b-dev` (tránh lẫn queue với người khác) |
| `B2B_WEB_URL` | `http://localhost:3001` khi chạy cổng local, `https://stg-business.weupbook.com` khi ghép staging |
| `WEB_URL` | `http://localhost:3000` hoặc `https://staging.weupbook.com` |
| `AI_STORAGE_PREFIX` / prefix S3 cho B2B | `b2b-dev/` |
| Mail B2B | bật dry-run / allowlist khi EP-2986 xong. Trước đó chỉ mời email `@example.com` hoặc email của mình |

`scripts/db-migrate-v1.ts` đọc `.env` qua `dotenv/config`. Khi chạy migrate / start bằng `.env.local`, đặt `DOTENV_CONFIG_PATH=.env.local` hoặc tạm đổi tên file. Không chạy `db:migrate` khi `.env` còn trỏ staging.

**Môi trường deploy:**
- `B2B_WEB_URL` của staging là `https://stg-business.weupbook.com`.
- `B2B_WEB_URL` của production là `https://business.weupbook.com`.
- Báo DevOps thêm biến này khi deploy C0.

## 3. Dựng schema

DB mới cần chạy cả migration cũ lẫn migration-v1, theo thứ tự:

```bash
npm run db:migrate:legacy   # 176 file trong src/infrastructure/databases/migrations (drizzle-kit)
npm run db:migrate          # 47 file trong migrations-v1, gồm bảng B2B
npm run seed:roles
npm run seed:permissions
```

**Lưu ý:**
- **Extension:** chỉ cần `pg_trgm`, image `postgres:15-alpine` đã có sẵn.
- **Seed:** `npm run seed` đang hỏng vì thiếu `scripts/seed.ts`; dùng `seed:roles` / `seed:permissions`.
- **Migration legacy lỗi trên DB trắng:** nhờ BE / DevOps xuất `pg_dump --schema-only` từ staging, restore vào Postgres local, rồi chạy `npm run db:migrate`.
- **Migration mới cho B2B:** đặt trong `migrations-v1`, chỉ thêm bảng / cột, đặt tên theo cụm (ví dụ `…_b2b_c3_attempts.sql`).

## 4. Chạy và gọi thử

```bash
npm run start:dev        # API ở http://localhost:3435/api/v1/coreservice
```

**Xác thực:** core chỉ decode JWT (`JwtDecodeMiddleware`), Kong mới là nơi verify. Vì vậy dùng được access token staging của tài khoản test để gọi API local:
- **Lấy token:** đăng nhập `staging.weupbook.com`, copy cookie `access_token`, hoặc lấy từ request trong DevTools.
- **Gọi thử:**
  ```
  curl -H "Authorization: Bearer <token>" http://localhost:3435/api/v1/coreservice/b2b/me/spaces
  ```
- **Bảng thành viên:** `org_memberships.user_id` không có khoá ngoại tới `users`. Có thể tạo DN / thành viên test gắn `userId` lấy từ token staging. Nhật ký vẫn hiện tên vì `LEFT JOIN users`; thiếu user thì tên trống.
- **Bảng điều khiển hàng đợi:** BullMQ ở `/admin/queues` (bull-board) nếu đã bật; RabbitMQ ở `http://localhost:15672` (guest / guest).

## 5. Ghép với FE

- **Lý do ghép trên staging:** FE (`apps/web`, `apps/workspace`, CMS) gọi một `NEXT_PUBLIC_SERVER_API_URL` cho cả auth lẫn core qua Kong. Máy local không có Kong.
- **Cách ghép:** deploy nhánh `feat/b2b` lên staging sau mỗi cụm, FE trỏ `https://staging.api.weupbook.com` như hiện tại.
- **Thử nhanh với API local:** chỉ dùng Swagger (`/api/v1/coreservice/docs`) hoặc curl.

## Kiểm tra Bước 0 xong

- `npm run start:dev` chạy không lỗi kết nối Redis / RabbitMQ / Postgres.
- `npm run db:migrate` báo đã apply, không có migration treo.
- `GET /b2b/me/spaces` bằng token staging trả 200.
- Qua Swagger local (token admin staging), tạo DN, rồi `POST organizations/{id}/members/import/preview` với file `docs/14-b2b/qa/fixtures/qa-ok-bom.csv`, xác nhận import. Job import chạy xong, thành viên ở trạng thái `imported`. Không dùng CMS local trỏ API local, vì CMS đăng nhập qua auth-service cùng URL.
