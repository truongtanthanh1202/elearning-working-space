# Đặc tả B2B — WeUp for Business (phase Web)

| | |
|---|---|
| Trạng thái | Đã qua `/office-hours`, `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review` (04/12/2026). PO đã duyệt 10 mục mặc định cùng ngày (§17, "PO 04/12"); còn mở: §18. |
| Nguồn yêu cầu | [`00-source-requirements.md`](00-source-requirements.md) — bản chép nguyên văn Doc "[B2B] Nghiệp vụ triển khai & Timeline" v2.4. Mã `B01–B42`, `U01–U16`, `Q01–Q12` trỏ về file đó; `B43`, `U17`–`U19` do file này thêm (§9.2–9.4). |
| Lịch sử quyết định | [`../designs/b2b-weup-for-business.md`](../designs/b2b-weup-for-business.md) — design doc, nhật ký 3 vòng review, lý do từng lựa chọn. |
| Phạm vi file | Đặc tả tính năng, dữ liệu, API, giao diện, kiểm thử. **Không** chứa mốc thời gian, cổng G0–G5, tổ chức Agent hay ngân sách (quyết định 04/12/2026). |

**Quy tắc cập nhật:** file này là single source of truth. Mọi thay đổi hành vi phải sửa file này trước khi sửa code, ghi vào §17 (ID, quyết định, người duyệt, ngày). Mã quyết định dùng trong file: `Cx` (mâu thuẫn), `Qxx` (quyết định mở của Doc), `Rx` (eng review), `Px-y` (design review), `S…` / `CEO-x` / `TODO-x` (CEO review), `Dx` (câu hỏi trong phiên).

---

## Mục lục

1. Mục tiêu và phạm vi
2. Vai trò và quyền
3. Thuật ngữ
4. Kiến trúc
5. Phiên đăng nhập và chuyển không gian
6. Kiểm soát truy cập
7. Mô hình dữ liệu
8. Máy trạng thái
9. Quy tắc nghiệp vụ B01–B43 (9.1 Hoàn thành theo loại nội dung · 9.2 Tham số và ngưỡng)
10. API contract
11. Mã lỗi
12. Giao diện
13. Thông báo, quan sát, bảo mật, phi chức năng
14. Kiểm thử và nghiệm thu
15. Phát hành và thứ tự triển khai
16. Phase 2 — Mobile
17. Decision log
18. Còn mở và TODO

---

## 1. Mục tiêu và phạm vi

**Mục tiêu.** WeUp có lớp quản trị đào tạo doanh nghiệp trên nền Weupbook hiện có. Mỗi doanh nghiệp (DN) có không gian riêng để quản lý nhân sự và số chỗ, giao chương trình học, chấm bài, xem báo cáo. Nhân viên dùng **một tài khoản** cho học cá nhân và học theo công ty; quyền cá nhân và dữ liệu doanh nghiệp tách biệt. Mua bán, gia hạn, hủy gói xử lý ngoài hệ thống; CMS chỉ ghi nhận và thực thi quyền.

**Phase Web (phạm vi file này):** core-service, auth-service, cấu hình Kong, CMS, `apps/web` (popup + chuyển không gian), `apps/workspace` (cổng B2B). **Phase 2:** Mobile Flutter trên cùng API (§16).

**Không thuộc phạm vi:**

| Mục | Lý do / nơi theo dõi |
|---|---|
| SSO/SCIM, đồng bộ HR, tích hợp LMS sâu, DN tự biên soạn khóa học đầy đủ, tổ chức nhiều tầng / tập đoàn, AI chấm năng lực, chống gian lận thi chuyên dụng, billing tự động, chứng chỉ nâng cao, đa quốc gia | Doc §17 |
| Mốc thời gian, cổng G0–G5, tổ chức Agent, ngân sách (Q12) | Quyết định CEO-1 |
| Cờ "tự giao nhiệm vụ cho người mới vào phòng ban" | Dời sau pilot (CEO-2), `TODOS.md` |
| Push notification (mobile và web push trình duyệt) | Phase 2 cho mobile; không làm web push (C14) |
| Thu hẹp nhận cookie ở `authenticateToken` của auth-service | Không cần cho B2B sau R1 |
| Bảng tổng hợp báo cáo | Chỉ khi đo tải theo Q09 không đạt (R12) |
| Lỗ hổng JWT giả trên GET B2C | Việc riêng, `TODOS.md` P1 |
| AI Studio (chat AI cạnh trình học), ebook nhiều ngôn ngữ, podcast nhiều tập | Không làm ở phase Web (người dùng 07/12/2026) |

---

## 2. Vai trò và quyền

### 2.1 Vai trò

| Vai trò | Ở đâu | Phạm vi |
|---|---|---|
| WeUp Super Admin / Vận hành / Support | CMS | Quyền RBAC hiện có (`@Permissions`), chuỗi mới `b2b-org:*`, `b2b-package:*`, `b2b-import:*`, `b2b-invite:*`, `b2b-config:*` (xem và ghi đè cấu hình theo DN, §9.2). Support không xem dữ liệu cá nhân nếu chưa cấp quyền riêng (Q08). |
| HR (Admin DN) | Cổng B2B | Toàn DN |
| Manager | Cổng B2B | Phòng ban được phân công |
| Nhân viên | Cổng B2B | Bản thân |
| CEO / Ban điều hành | Cổng B2B | Báo cáo toàn DN; xem (chỉ đọc) bài nộp của từng người, mỗi lần xem ghi nhật ký (Q08, PO 04/12) |

Một người có thể giữ nhiều vai trò trong một DN và thuộc nhiều DN (C4). Vai trò B2B không dùng quyền RBAC toàn cục của B2C.

### 2.2 Bảng vai trò → action (`B2B_ROLE_ACTIONS`)

Một hằng duy nhất ở core; `B2BGuard` dùng để chặn, `/b2b/me/spaces` dùng để trả `allowedActions[]` cho menu (R5).

| Action | HR | Manager | Nhân viên | CEO | Phạm vi |
|---|---|---|---|---|---|
| `learn.self` (Hôm nay, lộ trình, kho học, học, quiz, nộp bài) | ✓ | ✓ | ✓ | ✓ | bản thân |
| `credit.prior` (dùng kết quả đã có, khi chương trình cho phép) | ✓ | ✓ | ✓ | ✓ | bản thân |
| `review.grade` (Chờ chấm, chấm, yêu cầu nộp lại) | ✓ (bài chưa có người chấm) | ✓ | | | phòng ban / DN |
| `submission.view` (xem bài nộp và kết quả của người khác, chỉ đọc; ghi nhật ký) | ✓ | ✓ (nhóm mình) | | ✓ | DN / phòng ban |
| `team.view` (Nhóm của tôi) | ✓ | ✓ | | | phòng ban / DN |
| `member.manage` (thêm, tạm ngưng, cho rời, đổi vai trò, phòng ban) | ✓ | | | | DN |
| `member.import` | ✓ | | | | DN |
| `invite.send` (gửi, gửi lại, hủy lời mời) | ✓ | | | | DN |
| `department.manage` (tạo/sửa/ngưng, phân công Manager) | ✓ | | | | DN |
| `program.manage` | ✓ | | | | DN |
| `setting.manage` (đổi 5 tham số DN tự cấu hình, §9.2) | ✓ | | | | DN |
| `assignment.manage` (giao, gỡ, đổi hạn, ngoại lệ) | ✓ | | | | DN |
| `report.view` (gồm giờ học) | ✓ | ✓ | | ✓ | DN / phòng ban |
| `report.export` | ✓ | | | ✓ | DN |

`allowedActions` = action của vai trò ∩ action cho phép bởi chế độ truy cập (§6.1). Riêng `learn.self` còn cần người dùng giữ **ít nhất một chỗ trong một gói đang hiệu lực** (§6.3).

---

## 3. Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Doanh nghiệp (DN, organization) | Khách hàng B2B; có `code` nội bộ và `slug` bất biến cho URL |
| Gói (package) | Quyền sử dụng đã xác nhận ngoài hệ thống: số chỗ, nội dung, ngày hiệu lực. Một DN có thể có **nhiều gói cùng hiệu lực**; mỗi gói có nhóm người riêng (Q03, PO 04/12) |
| Chỗ (seat) | Một suất trong **một gói cụ thể**, gắn với một membership. Một người có thể giữ chỗ ở một hoặc vài gói. Số chỗ đã cấp của gói = chỗ chưa trả mà membership đang `imported` / `invited` (còn hạn) / `active` / `suspended` |
| Giờ học | Thời gian người học thực sự tương tác với nội dung, đo bằng heartbeat có kiểm soát (§9 B38) |
| Membership | Quan hệ người – DN, có trạng thái, vai trò, phòng ban, các đợt tham gia |
| Lời mời (invitation) | Một lần gửi link mời; token lưu dạng hash; gửi lại = lời mời mới |
| Chương trình (program) | Chuỗi nội dung + quiz / bài thực hành có thứ tự; học tự do (mặc định) hoặc **học theo thứ tự** khi HR bật; có phiên bản |
| Đợt giao (assignment batch) | Một lần HR giao chương trình/nội dung cho danh sách người tại thời điểm giao |
| Nghĩa vụ (obligation) | Việc học bắt buộc của một người, sinh từ một đợt giao; có hạn, trạng thái, nguồn |
| Attempt | Một lần học/làm của một người cho một nghĩa vụ hoặc một lần học tự chọn; tiến độ B2B gắn vào attempt |
| Chế độ truy cập | `ok` / `setup_only` / `read_only` / `blocked`, tính từ trạng thái DN + gói + thời điểm (§6.1) |
| Mã trao phiên (handoff code) | Mã một lần để chuyển đăng nhập từ web cá nhân sang cổng B2B (§5) |
| Tham số cấu hình (setting) | Một ngưỡng / mốc có **mặc định cố định trong hệ thống** (`B2B_SETTING_DEFAULTS`). Mỗi khoá có một bên quản: **DN** (HR tự đổi trên cổng) hoặc **WeUp** (ghi đè theo hợp đồng trên CMS). Giá trị hiệu lực = giá trị riêng của DN nếu có, không thì mặc định (§9.2) |
| Ân hạn vượt chỗ | Số ngày một gói được vượt chỗ trước khi ngừng cấp quyền học (`seat.overAllocationGraceDays`, mặc định 30) |

---

## 4. Kiến trúc

```
  apps/web (weupbook.com / .vn) ── popup /b2b/me/spaces ──┐        apps/workspace (business.weupbook.com, cookie host-only)
        │ /api/b2b/handoff (route handler)                │             handoff/start → handoff → /o/{slug}/...
        ▼                                                 ▼                     │
  auth-service: POST /auth/b2b-handoff/codes (Bearer) ── Redis b2b_handoff:{code} ── POST /auth/b2b-handoff/exchange
                                                                      │ cặp token mới
  Kong: verify JWT cho admin* (có sẵn) + MỌI method /coreservice/b2b/* (mới) ────────────────────────────────
                                                                      ▼
  core-service: JwtDecodeMiddleware (+ controller B2B trong forRoutes) → PermissionsGuard →(@B2BScope)→ B2BGuard
     ├── b2b-org        DN, gói, số chỗ, membership, lời mời, phòng ban, import, resolveOrgAccess, /me/spaces
     ├── b2b-learning   chương trình, đợt giao, nghĩa vụ, attempt, tiến độ, quyền nội dung
     ├── b2b-assessment quiz, bài nộp, chấm
     ├── b2b-reporting  báo cáo, export
     └── dùng lại      notification (+orgId), mail, BullMQ, storage (URL ký)
  CMS ──► core /admin/b2b/* (@Permissions)
```

**Quyết định kiến trúc chính**

| Quyết định | Tham chiếu |
|---|---|
| Ngữ cảnh DN nằm trong URL (`/b2b/orgs/{orgId}`, web `/o/{slug}`); JWT giữ nguyên, chỉ chứa người dùng | D5 (office-hours), C5, C6 |
| Core sở hữu DN, gói, membership; Auth không lưu membership | C5 / Q11 |
| Quyền học và tiến độ B2B tách khỏi B2C: không ghi `enrollments`, không ghi `user_lesson_progress` / `user_lesson_completions` | P4, C10 |
| Core chia 4 domain B2B | Eng D1 |
| API CMS tách ở `/admin/b2b/*`, cổng ở `/b2b/*` | R3 |
| Lỗi B2B có `errorCode` cố định | R6 |
| Thông báo dùng lại module `notification` có sẵn, thêm `orgId` | S1-1 |

---

## 5. Phiên đăng nhập và chuyển không gian

- **Domain (người dùng chốt 08/12):**

  | Môi trường | Web cá nhân (`apps/web`) | Cổng B2B (`apps/workspace`) |
  |---|---|---|
  | Production | `weupbook.com`, `weupbook.vn` | `business.weupbook.com` (chỉ một domain, không có `.vn`) |
  | Staging | `staging.weupbook.com` | `stg-business.weupbook.com` |
  | Local | `localhost:3000` | `localhost:3001` |

  Không đặt cổng dưới đường dẫn của web (`…/business`): cùng host thì cookie host-only của hai phiên đè nhau.
- `business.weupbook.com` có **phiên riêng**: cookie `b2b_access_token` / `b2b_refresh_token` **host-only**. Tên khác cookie B2C để hai phiên không đè nhau cả khi cùng host (local chung `localhost`). `apps/web` (.com và .vn) **không đổi cookie**. Không dùng cookie `Domain=.weupbook.com` (đã bị gỡ ở `elearning-fe` commit `b6cff883` khi chatbot `tutor.weupbook.com` chuyển sang `postMessage`) (R1).
- **Vào B2B từ web cá nhân:**

```
  Cổng (apps/workspace)                              Web cá nhân (origin trong allowlist)                   auth-service
  GET /handoff/start?from&next&switch
   state 32 byte → cookie b2b_handoff_state {state,next} (httpOnly, 5')
   from ∈ WEB_ORIGINS → cookie b2b_home; sai/thiếu → b2b_home cũ hoặc DEFAULT_WEB_URL
   302 ─────────────────────────────────────────────► {home}/api/b2b/handoff?state[&switch=1]
                                                      switch=1 → đăng xuất phiên web (xoá cookie B2C)
                                                      có phiên (refresh nếu access hết hạn)
                                                        → POST /auth/b2b-handoff/codes {state} (Bearer) ───► mã 32 byte, cache
                                                                                                              b2b_handoff:{code}
                                                                                                              {userId,email,authenticationId,state}, 60s
                                                      không có phiên → cookie post_login_next (10')
                                                        → 302 /{locale}/dang-nhap-doanh-nghiep (trang đăng nhập B2B)
                                                        → đăng nhập email / Google / đăng ký → lại /api/b2b/handoff
   GET /handoff?code&state&from ◄─────────────────── 302 (from = origin của chính web)
   so state với cookie → POST /auth/b2b-handoff/exchange {code,state} + X-Forwarded-For ─────────────────────► đọc + xoá mã, so state,
   ◄─────────────────────────────────────────────────────────────────────────────────────────────────────────── rate limit IP → cặp token
   cookie b2b_access_token, b2b_refresh_token (httpOnly); b2b_home theo from; xoá b2b_signed_out → 302 next
   lỗi → /handoff/loi?ma=HANDOFF_INVALID | TOO_MANY_REQUESTS ("Thử lại" → /handoff/start)
```

- **Web gốc (`{web}`):**
  - `from` chỉ nhận origin trong allowlist `NEXT_PUBLIC_WEB_ORIGINS` (production `https://weupbook.com`, `https://weupbook.vn`; staging `https://staging.weupbook.com`), lưu ở cookie host-only `b2b_home`.
  - Dùng cho bước chuyển sang web khi chưa có phiên và cho nút "Về Cá nhân".
  - Chưa có `b2b_home` → mặc định `NEXT_PUBLIC_DEFAULT_WEB_URL` (production `https://weupbook.com`).
  - Sau khi trao phiên, `from` do web trả về cập nhật lại `b2b_home`.
- **Vào thẳng `business.weupbook.com` khi chưa có phiên B2B** (bookmark, email, link mời), proxy của cổng xử lý:
  - còn `b2b_refresh_token` → làm mới phiên rồi tải lại trang;
  - có cookie `b2b_signed_out` (vừa chủ động đăng xuất) → trang `/dang-nhap?ly-do=da-dang-xuat`;
  - còn lại → `handoff/start` (trao phiên im lặng nếu web còn phiên).
  - Cổng **không có form đăng nhập riêng**. Đăng nhập (kể cả Google) luôn diễn ra ở web cá nhân, nên không cần thêm redirect URI Google cho cổng.
- **Trang đăng nhập B2B trên web (`/{locale}/dang-nhap-doanh-nghiep`):**
  - không có menu bán hàng; dùng lại form đăng nhập / đăng ký / quên mật khẩu sẵn có;
  - có nút "Quay lại WeUp for Business";
  - có link "Bạn thường dùng weupbook.vn?" (`NEXT_PUBLIC_B2B_OTHER_WEB_URL`), chuyển sang domain còn lại với cùng `state`.
  - Sau đăng nhập email, Google hoặc đăng ký, web đọc `post_login_next`, chỉ nhận đúng `/api/b2b/handoff?state=…`.
- **Đăng xuất B2B:**
  - chỉ xoá cookie phiên B2B và ghi `b2b_signed_out` (30 ngày); web cá nhân giữ phiên;
  - trang "Bạn đã đăng xuất khỏi không gian doanh nghiệp" có 2 nút: "Tiếp tục với tài khoản WeUp" (trao phiên lại) và "Dùng tài khoản khác" (`switch=1`: web đăng xuất rồi mở trang đăng nhập B2B);
  - refresh token là JWT stateless nên không thu hồi được. Cần chặn tức thì thì dùng khoá Redis `blacklist:user:<userId>` sẵn có (kiểm ở `codes`, `exchange` và `refresh`).
- **Allowlist:**
  - auth-service không redirect nên không cần allowlist origin;
  - allowlist nằm ở cổng (`WEB_ORIGINS`) và ở web (chỉ chuyển tới `NEXT_PUBLIC_B2B_URL` cấu hình sẵn).
- **auth-service:**
  - body lỗi có thêm `errorCode` khi có (ví dụ `HANDOFF_INVALID`, `TOO_MANY_REQUESTS`); endpoint cũ không đổi;
  - token B2B cùng claim với token web (`email`, `userId`, `authenticationId`, `permissions`, `roles`). DN không nằm trong token mà do core kiểm qua membership.
- **core-service:** dùng `B2B_WEB_URL` (mặc định `https://business.weupbook.com`) để dựng link mời `/invite/{token}` trong email.
- **Lối vào từ menu web:** mục "Không gian doanh nghiệp" theo `NEXT_PUBLIC_B2B_ENTRY_ENABLED` (cần thêm `NEXT_PUBLIC_B2B_URL`, thiếu thì luôn ẩn):
  - `0` / không đặt: ẩn với mọi người, không gọi `/b2b/me/spaces`;
  - `1` / `all`: theo `/b2b/me/spaces`, hiện khi tài khoản thuộc ≥ 1 DN hoặc có ≥ 1 lời mời đang chờ. Danh sách tạm (allowlist) đã bỏ khi có `/me/spaces`.
  - API lỗi / đang tải → ẩn, không chặn trang. Chỉ ẩn / hiện menu, không chặn trao phiên.
- **Domain, biến môi trường, nginx, checklist kiểm tra:** xem [`deploy-b2b.md`](deploy-b2b.md).

---

## 6. Kiểm soát truy cập

### 6.1 Chế độ truy cập — `resolveOrgAccess(org, packages, now, roles)`

Hàm thuần, dùng chung cho `B2BGuard` và `/b2b/me/spaces`. Duyệt theo thứ tự, dừng ở dòng **đầu tiên** khớp:

| # | Điều kiện tại `now` | Chế độ | HR | CEO | Manager, Nhân viên |
|---|---|---|---|---|---|
| 1 | DN lưu trữ | `blocked` | Chặn | Chặn | Chặn |
| 2 | DN tạm ngưng | `blocked` | Chặn | Chặn | Chặn |
| 3 | DN chờ thiết lập (bất kể gói) | `setup_only` | Thiết lập + báo cáo | Chặn | Chặn |
| 4 | DN hoạt động, có **ít nhất một** gói đang hiệu lực | `ok` | Toàn quyền theo vai trò | Báo cáo, xem bài nộp | Học, quiz, nộp (cần chỗ trong gói hiệu lực, §6.3); Manager chấm |
| 5 | DN hoạt động, không gói nào hiệu lực nhưng từng có (hết hạn / hủy / đang chờ gia hạn) | `read_only` | Báo cáo, export, lịch sử | Báo cáo, xem bài nộp | Chặn |
| 6 | DN hoạt động, chưa từng có gói hiệu lực | `setup_only` | Thiết lập + báo cáo | Chặn | Chặn |

"Thiết lập" = `department.manage`, `member.import`, `program.manage`, `setting.manage`. Gửi lời mời chỉ ở `ok`, trừ lời mời HR đầu tiên từ CMS (§9 B12).

### 6.2 `B2BGuard`

- Mọi handler B2B có `@B2BScope(action)`; `PermissionsGuard` nhường cho `B2BGuard`. Handler thiếu `@B2BScope` vẫn bị từ chối mặc định.
- Thứ tự: không có `userId` → 401 → chế độ truy cập (§6.1) → membership `active` của `userId` trong `orgId` → action trong `B2B_ROLE_ACTIONS` → phạm vi phòng ban (nếu action có phạm vi) → quyền nội dung (endpoint nội dung). `orgId` client gửi chỉ là bộ chọn.
- **Cache** theo `(userId, orgId)`: trạng thái membership, vai trò, trạng thái DN, cửa sổ hiệu lực của **từng gói** (`starts_at`, `ends_at`, `cancelled_effective_at`, mốc `read_only` do vượt chỗ) và danh sách gói người dùng giữ chỗ. Mỗi lần guard chạy (kể cả trúng cache) đều so cửa sổ hiệu lực với `now`. Xoá cache khi các dữ liệu này được ghi. **Phạm vi phòng ban không cache.**
- **Redis lỗi:** bỏ cache, tra Postgres, log cảnh báo; **Postgres lỗi:** 503. Không có nhánh nào cho qua khi chưa kiểm xong (S1-2).
- **Quyền nội dung:** endpoint nội dung, media, tệp đính kèm kiểm nội dung thuộc `org_package_contents` của **một gói đang hiệu lực mà người dùng giữ chỗ** (§6.3), áp quy tắc gỡ nội dung (Q04). Media trả qua URL ký ngắn hạn.
- Job nền (giao hàng loạt, nhắc hạn, export) chạy lại kiểm quyền khi thực thi.
- **Job theo lịch** (Asia/Ho_Chi_Minh): đồng bộ trạng thái gói và lời mời quá hạn mỗi 15 phút (người dùng 14/12); job nhắc chạy 08:00 (người học) và 08:30 (HR) từ **thứ 2 đến thứ 6**, mốc nhắc rơi vào thứ 7 / chủ nhật dồn sang thứ 2, khoá chống trùng đảm bảo không gửi hai lần (người dùng 14/12). Không phải nguồn quyết định truy cập.

### 6.3 Quyền học theo gói (Q03, PO 04/12)

- Một người học được nội dung của gói X khi: membership `active`, giữ chỗ chưa trả trong gói X, gói X đang hiệu lực tại `now`, và gói X **không** ở trạng thái khoá do vượt chỗ quá ân hạn (§7, mặc định 30 ngày).
- Người không còn chỗ trong gói hiệu lực nào: không học được (`NO_ACTIVE_SEAT`), vẫn xem được lộ trình và kết quả cũ của mình. HR thấy họ trong danh sách "Chưa có gói".
- Cùng một nội dung có ở nhiều gói: người học được nếu giữ chỗ ở bất kỳ gói nào chứa nội dung đó.
- Kho học của một người = hợp nội dung các gói đang hiệu lực mà người đó giữ chỗ. HR soạn chương trình từ nội dung của mọi gói đang hiệu lực của DN.

### 6.4 Xác thực JWT (điều kiện trước pilot)

Kong hiện chỉ verify JWT cho `GET /api/v1/coreservice/admin*` và mọi POST/PUT/PATCH/DELETE; core chỉ decode. Thêm rule Kong verify JWT cho **mọi method** của `/api/v1/coreservice/b2b/*`, trừ `GET /b2b/invitations/{token}`. Thêm controller B2B vào `AppModule.configure().forRoutes(...)`. Test trên staging: JWT không ký tới một GET B2B → 401.

---

## 7. Mô hình dữ liệu

Postgres + Drizzle, schema của core. Tên bảng dự kiến; `/plan-eng-review` đã chốt cấu trúc, migration chi tiết lúc hiện thực.

| Domain | Bảng | Cột / ràng buộc chính |
|---|---|---|
| b2b-org | `organizations` | `id`, `code` (unique), `slug` (unique, bất biến sau kích hoạt), `name`, `logo_url`, `status` (`pending_setup` / `active` / `suspended` / `archived`) |
| | `org_packages` | `org_id`, `name`, `contract_ref`, `seats_purchased`, `starts_at`, `ends_at`, `cancelled_effective_at`, `cancel_reason`, `confirmation_ref`, `status`, `over_allocated_since` (null khi không vượt) — nhiều gói cùng hiệu lực được phép |
| | `org_package_seats` | `package_id`, `membership_id`, `assigned_at`, `released_at` (null = đang giữ); unique `(package_id, membership_id)` khi `released_at` null; index `(package_id, released_at)` |
| | `org_package_contents` | `package_id`, `content_type` (course / ebook / audiobook…), `content_id` |
| | `org_package_events` | lịch sử trước–sau mỗi thay đổi gói, người thao tác (B05) |
| | `org_memberships` | `org_id`, `user_id` (null tới khi chấp nhận), `email` (lowercase), `status` (`imported` / `invited` / `active` / `suspended` / `left` / `invite_expired` / `invite_cancelled`); unique `(org_id, email)`; index `(user_id, org_id)` |
| | `org_membership_roles` | `membership_id`, `role` (`hr` / `manager` / `learner` / `executive`), `department_id` (null = toàn DN) |
| | `org_membership_periods` | các đợt tham gia, `started_at`, `ended_at` (B09, B13) |
| | `org_invitations` | `membership_id`, `email`, `token_hash` (SHA-256), `send_status` (`pending` / `sent` / `failed`), `attempts`, `last_error`, `sent_at`, `expires_at` (gửi + `invite.expiryDays`, mặc định 14 ngày; lưu cố định lúc tạo), `accepted_at`, `revoked_at`; index `(org_id, send_status)` (R4) |
| | `org_departments`, `org_department_members`, `org_department_managers` | tên khác bảng `departments` hiện có; index `org_department_members (membership_id)` |
| | `org_import_jobs`, `org_import_rows` | nguồn (CMS / cổng), file, trạng thái, kết quả theo dòng |
| b2b-learning | `programs`, `program_versions`, `program_items` | phiên bản bất biến khi đã giao (B24); item = nội dung / quiz / bài thực hành, có thứ tự. `programs.sequential`, `program_versions.sequential` (boolean, mặc định false) = học theo thứ tự; cờ học lần lượt từng bài của một khoá nằm trong `config.sequentialLessons` của item (B19) |
| | `assignment_batches` | `org_id`, `program_version_id` hoặc `content_id`, `assigned_by`, `assigned_at`, `due_rule` (ngày cố định / số ngày từ lúc giao), `allow_credit_prior` |
| | `obligations` | `batch_id`, `membership_id`, `department_id_at_assign` (B37), `due_at`, `status`, `removed_at`, `discontinued` (Q04); index `(org_id, status, due_at)`, `(org_id, department_id_at_assign)`; unique theo nghĩa vụ để giao trùng không tạo thừa (B23) |
| | `b2b_attempts`, `b2b_lesson_progress` | attempt thuộc obligation hoặc học tự chọn; `credited_from` (B28, C7); `sequential_lessons` (boolean, mặc định false) chụp cờ khoá bài lúc bắt đầu lần học (B19); tiến độ gộp đơn điệu (§9 B26) |
| b2b-assessment | `quizzes`, `quiz_questions`, `quiz_attempts`, `quiz_attempt_answers` | quiz thuộc một DN (`org_id`), HR soạn trên cổng; `started_at` server, `deadline_at`, điểm, lần hợp lệ (R8) |
| | `submissions`, `submission_reviews` | tệp riêng tư, lần nộp, kết quả `pass` / `fail` / `resubmit`, nhật ký sửa kết quả (B33) |
| | `b2b_learning_time_daily` | `membership_id`, `attempt_id`, `date` (Asia/Ho_Chi_Minh), `active_seconds`, `capped` (bool); unique `(membership_id, attempt_id, date)`; index `(org_id, date)` — giờ học (§9 B38) |
| b2b-reporting | — | đọc từ `obligations` / `b2b_attempts` / `b2b_learning_time_daily`; không bảng tổng hợp khác ở phase Web (R12) |
| b2b-org | `b2b_settings` | chỉ chứa **giá trị riêng theo DN**: `org_id` (NOT NULL), `key`, `value` (jsonb, kiểm theo khoá ở §9.2), `contract_ref`, `reason` (bắt buộc với khoá WeUp quản, null khi HR đặt), `updated_by`, `updated_at`; unique `(org_id, key)`. Không có dòng = dùng mặc định trong code. Lịch sử thay đổi ghi vào nhật ký thao tác (U13) |
| dùng lại | `notifications` (có sẵn) | thêm `org_id` (null = B2C); B2C lọc `org_id IS NULL` (R11) |

**Cấp chỗ nguyên tử (R2):** trong một transaction, `SELECT … FROM organizations WHERE id = $1 FOR UPDATE`, rồi với **từng gói** liên quan đếm chỗ đang giữ (`org_package_seats.released_at` null, membership `imported` / `invited` còn `expires_at > now()` / `active` / `suspended`), so với `seats_purchased` của gói đó, rồi mới chèn chỗ / đổi trạng thái. Dùng chung cho mời, import, thêm tay, gắn / gỡ gói, kích hoạt lại, đổi gói; không có cột đếm riêng. Cùng khoá giữ bất biến "luôn còn ≥ 1 HR `active`" (B05).

**Trả chỗ:** hủy lời mời, lời mời hết hạn, rời tổ chức, HR gỡ người khỏi gói → `released_at`. Gói hết hạn / hủy không cần trả chỗ (gói không còn hiệu lực).

**Vượt chỗ (B09, PO 04/12):** khi một gói bị giảm `seats_purchased` xuống dưới số chỗ đang giữ → `over_allocated_since = now`. Trong thời gian vượt: chặn import, mời mới, gắn thêm người, kích hoạt lại **vào gói đó**; người đang giữ chỗ vẫn học; HR thấy danh sách để gỡ người khỏi gói hoặc tạm ngưng / cho rời. Nhắc HR theo `reminder.overAllocationBeforeDays` (mặc định còn 7 ngày và 1 ngày). **Quá ân hạn** (`seat.overAllocationGraceDays`, mặc định 30 ngày) mà vẫn vượt: gói đó ngừng cấp quyền học (người giữ chỗ trong gói chỉ còn xem lộ trình, kết quả cũ; HR / CEO vẫn xem báo cáo và xử lý danh sách) cho tới khi số chỗ đang giữ ≤ `seats_purchased`, khi đó `over_allocated_since` về null và quyền học tự mở lại. Hệ thống không tự chọn người để thu hồi. Mốc khoá = `over_allocated_since` + ân hạn **hiệu lực tại thời điểm đọc** (không lưu cột riêng), nên đổi ân hạn trên CMS có hiệu lực ngay với gói đang vượt (§9.2).

**Gia hạn / đổi gói:** gia hạn cùng gói = cập nhật `ends_at` (ghi `org_package_events`), chỗ giữ nguyên. Gói mới thay gói cũ: CMS có thao tác "chuyển người từ gói cũ sang gói mới" (cấp chỗ theo R2), không tự chuyển.

---

## 8. Máy trạng thái

```
DN:          pending_setup ──kích hoạt──► active ◄──mở lại──► suspended
                  │                       │                       │
                  └───────────────────────┴──────lưu trữ──────────┴──► archived
             archived ──khôi phục──► active (đã bàn giao trước khi lưu trữ) | pending_setup (chưa bàn giao)

Gói:         pending ──starts_at──► active ──ends_at──► expired
                                     │
                                     └──hủy (cancelled_effective_at)──► cancelled
             (nhiều gói có thể cùng active; gia hạn = kéo ends_at hoặc gói mới)
             cờ trong active: over_allocated (since) ──> ân hạn (mặc định 30 ngày) ──> khoá quyền học của gói (tự mở khi hết vượt)

Membership:  imported ──gửi lời mời──► invited ──chấp nhận──► active ◄──kích hoạt lại──► suspended
                │                        │                      │                          │
                └──hủy──► invite_cancelled│                      └────────cho rời──────────┴──► left (trả chỗ, giữ lịch sử)
                                          ├──quá expires_at (invite.expiryDays)──► invite_expired ──gửi lại──► invited
                                          └──hủy──► invite_cancelled
             chặn: gỡ / tạm ngưng / cho rời HR active cuối cùng (LAST_ADMIN)

Lời mời:     pending ──gửi OK──► sent ──chấp nhận──► accepted
                │                  └──gửi lại──► revoked (lời mời mới được tạo)
                └──gửi lỗi──► failed ──gửi lại──► (lời mời mới)

Nghĩa vụ:    assigned ──bắt đầu──► in_progress ──đủ điều kiện (B27, đánh giá đạt)──► completed
                 │                        │
                 ├──HR gỡ──► removed (giữ dấu vết)
                 └──nội dung bị gỡ khỏi gói──► discontinued (loại khỏi mẫu số, Q04)
             "quá hạn" là cờ (due_at < now), không phải trạng thái; hoàn thành muộn vẫn là completed (B22)

Quiz attempt: started ──trả lời (autosave)──► … ──nộp / quá deadline_at (job)──► graded

Bài nộp:     draft ──nộp──► submitted ──chấm──► passed | failed | resubmit_requested ──nộp lại──► submitted
```

---

## 9. Quy tắc nghiệp vụ B01–B43

Giá trị trong ngoặc "mặc định …" là mặc định cố định trong hệ thống, dùng khi DN không ghi đè; khoá cấu hình, khoảng hợp lệ và quy tắc khi đổi ở §9.2.

| Mã | Quy tắc đã chốt | Tham chiếu |
|---|---|---|
| B01 | Tạo DN trên CMS với `code`, `slug`; không subdomain riêng. `code` và `slug` chỉ sửa được khi DN còn `pending_setup`, khoá từ khi bàn giao để link `/o/{slug}` không chết (người dùng 14/12). CMS kiểm đủ thông tin bàn giao trước kích hoạt: thông tin DN, gói hiệu lực có nội dung, HR đầu tiên đã nhận lời mời. **Import ban đầu là tuỳ chọn** (cảnh báo, không chặn); bấm bàn giao phải qua hộp xác nhận (người dùng 18/12) | C2 |
| B02 | CMS ghi nhận gói đã xác nhận ngoài hệ thống (mã hợp đồng, nội dung, số chỗ, ngày hiệu lực); không thanh toán / hóa đơn | §7 |
| B03 | Trạng thái DN và gói tách riêng (§8). **Nhiều gói cùng hiệu lực**; mỗi gói có nhóm người riêng (chỗ theo gói), quyền học theo gói người đó giữ chỗ (§6.3) | Q03 (PO 04/12) |
| B04 | Hủy gói ghi ngày hiệu lực; tới ngày đó chặn quyền B2B kể cả phiên còn sống (guard so thời gian); giữ lịch sử; quyền cá nhân không đổi | §6.2, U11 |
| B05 | Gia hạn / đổi gói qua CMS, `org_package_events` lưu trước–sau; chặn gỡ HR cuối cùng (`LAST_ADMIN`) | §7 |
| B06 | Chỗ tính theo từng gói: chỗ đang giữ của gói = chỗ chưa trả mà membership `imported` / `invited` (còn hạn) / `active` / `suspended`; hủy lời mời, lời mời hết hạn, rời tổ chức, gỡ khỏi gói trả chỗ | C9, §7 |
| B07 | Cấp chỗ nguyên tử theo từng gói (khoá dòng DN); import báo phần cấp được / bị từ chối theo gói trước khi xác nhận (`SEAT_LIMIT_REACHED` + `details`) | R2, R6 |
| B08 | Chuyển chỗ = gỡ người cũ khỏi gói, gắn người mới vào gói; không chuyển tiến độ / bài nộp / điểm | §7 |
| B09 | Gói bị giảm chỗ dưới số đang giữ → `over_allocated_since`, không tự thu hồi; nhắc HR trước mốc khoá theo `reminder.overAllocationBeforeDays` (mặc định 7 và 1 ngày); quá ân hạn `seat.overAllocationGraceDays` (mặc định 30 ngày) gói đó ngừng cấp quyền học tới khi hết vượt; quay lại sử dụng giữ các đợt tham gia | §7, §9.2 (PO 04/12) |
| B10 | Hai kênh đưa nhân viên vào (CMS import ban đầu, HR import / thêm tay) dùng chung một use case; mỗi người được gắn vào một hoặc vài gói (chọn cho cả file ở wizard, hoặc cột `package_code` trong file, nhận cả tên `goi`) | R3, Q03 |
| B11 | Mẫu CSV/Excel chung; cột đọc theo **tên ở dòng tiêu đề**, không theo thứ tự (bắt buộc có `email`, `full_name`; thiếu hoặc lặp cột → từ chối cả file, nêu tên cột; người dùng 23/12); kiểm trùng trong file, tài khoản có sẵn, thành viên đã có, phòng ban, vai trò, số chỗ; xem trước, kết quả theo dòng, file lỗi; chạy lại không tạo trùng | R9 |
| B12 | ≤ 1.000 dòng / lần; chỉ `.csv` UTF-8 (bảng mã khác bị từ chối cả file) và `.xlsx`, ≤ 2 MB, giải nén ≤ 20 MB, parse trong job; tạo HR và import là hai bước; gửi lời mời khi "Bàn giao & gửi lời mời" (ngoại lệ: CMS mời HR đầu tiên khi `setup_only`); sau bàn giao (DN `ok`), HR import hoặc thêm người thì lời mời gửi ngay khi xác nhận (người dùng 14/12); link mời dùng một lần, hạn `invite.expiryDays` (mặc định 14 ngày), gửi lại được. Gửi lại cho người đã hết hạn / bị thu hồi: trước đó giữ chỗ ở **một** gói thì tự gắn lại chỗ gói đó (nếu còn chỗ); **từ hai gói** trở lên thì không tự gắn, HR gắn gói sau khi người đó nhận lời mời (người dùng 14/12). Giới hạn file cố định, không cấu hình | R9, §6.1, §9.2 |
| B13 | Membership: được mời / hoạt động / tạm ngưng / rời; tạm ngưng giữ chỗ, rời trả chỗ; đổi phòng ban không xoá nhiệm vụ | §8 |
| B14 | HR quản phòng ban và Manager; không xoá phòng ban còn người / dữ liệu; đổi Manager có hiệu lực ngay (phạm vi phòng ban không cache) | §6.2 |
| B15 | Nội dung theo gói; người học chỉ mở được nội dung của gói mình giữ chỗ; mở ngoài quyền qua URL / API / tệp bị chặn (`CONTENT_NOT_IN_PACKAGE`, `NO_ACTIVE_SEAT`) | §6.3 |
| B16 | Học tự chọn (Kho học) khác học bắt buộc; không vào mẫu số; giao sau đó → nghĩa vụ mới, công nhận kết quả cũ theo B28 | C7 |
| B17 | Gỡ nội dung khỏi một gói: cảnh báo số người / nhiệm vụ ảnh hưởng; người không còn nội dung đó ở gói nào khác thì chặn học tiếp, giữ tiến độ, nghĩa vụ `discontinued`, loại khỏi mẫu số. Áp cho cả nghĩa vụ giao trực tiếp nội dung đó **và nghĩa vụ giao qua chương trình (phiên bản) có chứa nội dung đó — ngừng cả nghĩa vụ**; nghĩa vụ đã hoàn thành / đã gỡ giữ nguyên; mỗi nghĩa vụ đổi trạng thái ghi `obligation_events`. Số "bị ảnh hưởng" trong hộp xác nhận tính đúng tập này | Q04 (PO 04/12; mở rộng cho chương trình PO 14/12) |
| B18 | WeUp chuẩn bị nội dung bằng công cụ hiện có; liên kết nội dung với gói trên CMS | §10.3 |
| B19 | Chương trình có thứ tự. Mặc định học tự do; HR bật được **Học theo thứ tự** cho cả chương trình (xong mục trước mới mở mục sau) và **Học lần lượt từng bài** cho từng khoá học trong chương trình (xong bài trước mới mở bài sau). Server chặn cả khi gọi thẳng API. Chỉ áp cho phiên bản phát hành mới và đợt giao mới | §9.3 (người dùng 30/12, thay Q05) |
| B20 | Giao cho cá nhân / phòng ban / nhóm chọn; người nhận không có chỗ trong gói chứa nội dung được liệt kê ở bước xem trước và bỏ qua (không tạo nghĩa vụ); đợt giao lưu người giao, thời điểm, phiên bản, hạn; giao hàng loạt chạy nền, khoá idempotent `(batch, membership)` | §6.3, §7 |
| B21 | Người nhận chốt tại thời điểm giao; HR thấy danh sách "chưa được giao" để bổ sung | C8, CEO-2 |
| B22 | Hạn = ngày cố định hoặc số ngày từ lúc giao; quá hạn vẫn học được, "quá hạn" là cờ; đổi hạn có lịch sử, ngoại lệ theo người | §8 |
| B23 | Một nội dung nhiều nguồn giao; giao trùng không tạo thừa; hạn hiển thị = hạn gần nhất; gỡ một nguồn tính lại từ các nguồn còn lại | §7 |
| B24 | Gỡ nhiệm vụ giữ dấu vết; đợt giao đã phát hành giữ phiên bản chương trình | §7 |
| B25 | Trang Hôm nay: quá hạn / sắp hạn (còn ≤ `reminder.dueSoonDays`, mặc định 7 ngày) → đang học dở → phản hồi mới; không giỏ hàng, không giá | §12.2, §9.2 |
| B26 | Dùng trình học B2C qua package player + adapter B2B, mỗi loại nội dung một trình học: khoá học (bài `video` HLS/YouTube, `audio`, `document` PDF/Office, `post`), ebook (PDF lật trang), sách nói (chương), podcast (một bản ghi audio/video). Tiến độ gộp đơn điệu: đã xem = max, hoàn thành không lùi, vị trí theo `clientUpdatedAt` mới nhất, ebook trang xa nhất = max | R7, R11, §9.1 |
| B27 | Mỗi loại nội dung hoàn thành theo bảng §9.1; chương trình hoàn thành khi xong các mục bắt buộc và đạt đánh giá (nếu có). Hoàn thành bằng tay lưu nguồn `manual` để báo cáo phân biệt | §8, §9.1 |
| B28 | Mặc định không tính tiến độ trước ngày giao; HR bật "cho công nhận kết quả cũ" theo chương trình, người học tự bấm "Dùng kết quả đã có" (lưu nguồn + thời điểm); quiz / bài nộp vẫn làm mới; học lại tạo attempt mới | C7 |
| B29 | Báo cáo DN chỉ gồm hoạt động thuộc không gian DN | P4 |
| B30 | Quiz: **HR soạn bộ câu hỏi của DN trên cổng** (khu Chương trình; câu một / nhiều lựa chọn, đáp án đúng), quiz chỉ dùng trong DN đó, không cần gắn nội dung trong gói; WeUp không soạn quiz trên CMS. Điểm cao nhất trong lần hợp lệ; số lần, điểm đạt, số câu, thời gian cấu hình ở mục chương trình; hạn ở server, autosave, job chốt attempt bỏ dở. Sửa bộ câu hỏi không đổi lần làm đã bắt đầu (câu hỏi được chụp vào attempt). **Nhập câu hỏi từ Excel** (một quiz mỗi lần): HR tải file theo mẫu, xem câu hợp lệ và dòng lỗi, chọn thêm vào sau hoặc thay toàn bộ, câu hỏi đổ vào màn soạn; chỉ lưu khi HR bấm lưu (§9.4) | Q07 (PO 04/12), R8, soạn quiz PO 14/12, import người dùng 30/12 |
| B31 | Nộp văn bản / tệp, tệp riêng tư, URL ký ngắn hạn; chỉ nhận pdf, docx, xlsx, pptx, png, jpg, ≤ 20 MB / tệp, ≤ 5 tệp / lần nộp (cố định, kiểm cả ở server theo nội dung tệp, không chỉ đuôi) | §10.2, §9.2 (PO 08/12) |
| B32 | Manager chấm trong nhóm; bài của người chưa có Manager → HR chấm qua bộ lọc "Chưa có người chấm"; không ai tự chấm bài của mình. Bài của HR mà phòng ban không có Manager và DN không còn HR nào khác thì chưa ai chấm được: Tổng quan và Chờ chấm nhắc phân Manager hoặc thêm HR (QA 24/12 #80.1) | Q07, P7-2 |
| B33 | Kết quả: chưa làm / đang làm / đã nộp / chờ đánh giá / đạt / cần làm lại; trễ hạn là cờ, tính theo **lúc người học làm xong** (muộn nhất trong: lúc xong nội dung, lúc nộp lần bài được chấm Đạt, lúc nộp lần quiz đạt — hết giờ thì lấy hạn làm bài), không theo lúc chấm hay lúc job chốt (người dùng 15/12); sửa kết quả cần quyền + lý do + nhật ký. Quyền sửa: HR sửa mọi kết quả trong DN, Manager sửa bài trong phòng ban mình. Nghĩa vụ đã hoàn thành **không lùi** khi kết quả bị sửa từ Đạt sang kết quả khác (nhật ký vẫn ghi trước–sau). Khi chấm: **Chưa đạt** và **Cần làm lại** bắt buộc nhận xét; chỉ **Cần làm lại** mở cho người học nộp lại, **Chưa đạt** là kết quả cuối của bài nộp đó (người dùng 14/12) | §8 |
| B34 | Không ngân hàng đề nâng cao, chống gian lận, AI chấm | §1 |
| B35 | HR: số chỗ theo từng gói, kích hoạt, hoạt động, giờ học, nhiệm vụ đúng hạn / quá hạn, bài chờ chấm; Manager trong nhóm; CEO toàn DN và xem bài nộp từng người (chỉ đọc, ghi nhật ký); WeUp xem tình trạng trên CMS | Q08 (PO 04/12), §12 |
| B36 | Tỉ lệ hoàn thành = nghĩa vụ đạt / nghĩa vụ hợp lệ (loại removed, discontinued, bản ghi trùng); người đã rời lọc riêng: báo cáo **mặc định không gồm người đã rời**, bật lọc "Gồm người đã rời" (`includeLeft=true`) mới tính (người dùng 14/12) | R12 |
| B37 | Người nhiều phòng ban đếm một lần ở tổng DN; báo cáo phòng ban theo `department_id_at_assign`; với Manager, nhiệm vụ giao trước khi người học vào phòng ban được xếp vào phòng ban hiện tại mà mình quản lý (QA 24/12 #85.1); múi giờ Asia/Ho_Chi_Minh | §7 |
| B38 | **Hiển thị giờ học thực tế** = thời gian tương tác đo bằng heartbeat: client gửi mỗi 30 giây khi trang học đang hiển thị **và** (video/audio đang phát **hoặc** có tương tác cuộn / phím / chạm trong 60 giây gần nhất); server cộng tối đa 30 giây mỗi heartbeat hợp lệ, **tính một lần theo người** dù mở nhiều tab / thiết bị cùng lúc, trần 12 giờ / người / ngày (vượt trần đánh dấu `capped` để soát); không dùng thời lượng danh nghĩa của nội dung hay số lần gọi API. Người học thấy giờ học của chính mình | C12 (PO 04/12) |
| B39 | Export CSV / Excel cùng bộ lọc và quyền; chạy nền, stream, link ký có hạn; escape ô bắt đầu `= + - @` tab CR; dashboard = export = đối soát. **File xuất dùng chung trong DN:** mọi người có `report.export` của DN thấy danh sách lần xuất (kèm người tạo) và tải được; tệp giữ 7 ngày, link tải hết hạn sau 10 phút, kiểm quyền lúc tải (người dùng 14/12). **Trần export:** bảng nghĩa vụ tối đa 100.000 dòng / lần xuất; vượt trần thì vẫn xuất 100.000 dòng đầu, lần xuất đánh dấu `truncated = true` (kèm `rowLimit`, trả trong danh sách và chi tiết), dòng đầu tệp là cảnh báo "Chỉ gồm 100.000 dòng đầu… hãy lọc hẹp kỳ / phòng ban", chuông `export_ready` nêu việc bị cắt (người dùng 15/12). Lần xuất `pending` / `processing` quá 30 phút coi là kẹt → `failed` + chuông `b2b_report_export_failed` | R12, S3-1 |
| B40 | Thông báo: mời, giao học (người được giao khi còn "được mời" nhận 1 chuông tóm tắt lúc nhận lời mời, người dùng 18/12), nhắc hạn (`reminder.dueBeforeDays`, mặc định 7 và 1 ngày), quá hạn (≤ 1 lần / `reminder.overdueIntervalDays` ngày, mặc định 7), nhận bài, phản hồi, hợp đồng (`reminder.contractBeforeDays`, mặc định 30 và 7 ngày), vượt chỗ (`reminder.overAllocationBeforeDays` trước mốc khoá), lỗi. **Kênh:** chỉ chuông thông báo trong cổng (phase Web cập nhật mỗi 60 giây, dừng khi tab ẩn; realtime làm sau), có trang Thông báo xem toàn bộ lịch sử (§12.1), **không gửi email** cho các loại này để tránh spam; email chỉ dùng cho lời mời (B12) (người dùng 14/12); không web push; chống gửi trùng khi retry (khoá gồm sự kiện + người + mốc) | S1-1, C14 (PO 04/12, sửa 14/12), §9.2 |
| B41 | Không có email nhắc nên không cần tuỳ chọn tắt email nhắc (người dùng 14/12). Email lời mời chỉ chứa dữ liệu tối thiểu | §13 |
| B42 | CMS: DN, nhiều gói, nội dung từng gói, số chỗ theo gói, HR đầu tiên, import, bàn giao, gia hạn / hủy, chuyển người giữa gói, cờ vượt chỗ, lời mời lỗi, nhật ký, cấu hình ngưỡng (chung + theo DN) | §10.4, §12 |
| B43 | Chín tham số ở §9.2 nhóm A có mặc định cố định trong hệ thống, không có màn sửa mặc định. **Năm khoá do DN quản**: HR tự đổi trên cổng (màn Cấu hình), không cần mã hợp đồng hay lý do; CMS chỉ xem, server từ chối nếu CMS ghi (`SETTING_MANAGED_BY_ORG`). **Bốn khoá do WeUp quản**: WeUp ghi đè theo DN trên CMS khi hợp đồng khác (bắt buộc mã hợp đồng / phụ lục + lý do); cổng không thấy và không ghi được. Giá trị hiệu lực = giá trị riêng ?? mặc định, đọc qua cache, xoá cache khi lưu. Server kiểm khoảng hợp lệ (`SETTING_INVALID`). Mọi lần đổi ghi nhật ký (người, trước–sau). Giảm ân hạn vượt chỗ của một DN phải xem trước gói của DN đó bị khoá ngay rồi mới xác nhận | §9.2, §10.3, §10.4 (PO 08/12; người dùng 30/12) |

### 9.1 Hoàn thành và học tiếp theo loại nội dung (chốt 07/12/2026)

Thống nhất cho B2B; khác web cá nhân ở các dòng ghi "mới" / "sửa". Giờ học mọi loại vẫn theo B38.

| Loại | Hoàn thành khi | Học tiếp từ | So với web cá nhân |
|---|---|---|---|
| Bài video HLS/MP4 | Xem ≥ ngưỡng nghe/xem của thời lượng (mặc định 90%) | Giây đã lưu | Giữ |
| Bài video YouTube (nhận theo link, không theo loại bài trên CMS) | Người học bấm "Đã xem xong" (không đo được thời lượng); nguồn `manual` | Đầu bài | Thêm nút rõ ràng |
| Bài audio | Nghe ≥ ngưỡng nghe/xem (mặc định 90%) | Giây đã lưu | Mới: web cá nhân không lưu tiến độ audio |
| Bài tài liệu PDF | Mở tới trang cuối (kể cả qua thanh kéo / nhập số trang / chế độ cuộn) | Trang đã lưu | Sửa: PDF 1 trang và nhảy trang vẫn hoàn thành |
| Bài tài liệu Office | Bấm "Đã đọc xong"; nguồn `manual` | — | Mới |
| Bài viết | Cuộn tới cuối bài thì nút "Đã đọc xong" mới bật; nguồn `manual` | Vị trí cuộn | Sửa: chặn bấm khi chưa đọc |
| Khoá học | Xong mọi bài | Bài gần nhất chưa xong | Sửa: web cá nhân mở lại bài vừa xong |
| Ebook | Tới trang cuối | Trang đã lưu | Giữ |
| Sách nói | Mỗi chương nghe ≥ ngưỡng nghe/xem (mặc định 90%); sách xong khi đủ chương | Chương + giây | Giữ |
| Podcast | Nghe / xem ≥ ngưỡng nghe/xem (mặc định 90%) | Giây đã lưu | Mới: web cá nhân không có hoàn thành |

"Ngưỡng nghe/xem" = `completion.mediaThresholdPct` (§9.2), một giá trị dùng chung cho bài video, bài audio, chương sách nói và podcast. Các điều kiện còn lại (trang cuối, nút "Đã xem/đọc xong", đủ bài, đủ chương) cố định.

Ghi chú và highlight ebook là dữ liệu riêng của người học trong không gian DN (không chia sẻ với HR / Manager / CEO, không đưa vào báo cáo).

### 9.2 Tham số và ngưỡng (PO chốt 08/12/2026)

Mọi ngưỡng, mốc và tỉ lệ của B2B nằm ở bảng này; quy tắc ở §9 chỉ dẫn tới khoá. Bốn nhóm theo **ai được chỉnh**.

**Nhóm A — mặc định cố định trong hệ thống; đổi theo từng DN (B43).** Cột "Mặc định" là hằng `B2B_SETTING_DEFAULTS` trong core; cột "Ai đổi" là `managedBy` của khoá (`org` = HR trên cổng, `weup` = WeUp trên CMS); cột "Khi đổi giá trị" áp cho cả đổi và về mặc định của một DN.

| Khoá | Ai đổi | Mặc định | Khoảng hợp lệ | Dùng ở | Khi đổi giá trị |
|---|---|---|---|---|---|
| `completion.mediaThresholdPct` | HR | 90 | 50–100 (%) | Hoàn thành bài video HLS/MP4, bài audio, chương sách nói, podcast (§9.1) | Áp cho các lần cập nhật tiến độ sau khi đổi. Đã hoàn thành không lùi (B26). Không tính lại hàng loạt: bài đang ở 85% khi ngưỡng hạ xuống 80% sẽ hoàn thành ở lần lưu tiến độ kế tiếp. Server cho lệch tối đa 2 giây để bù làm tròn thời lượng, nên ngưỡng 100% vẫn đạt được khi xem hết |
| `reminder.dueSoonDays` | HR | 7 | 1–30 (ngày) | Mục "sắp hết hạn" trên Hôm nay (B25) | Có hiệu lực ngay ở lần đọc kế tiếp |
| `reminder.dueBeforeDays` | HR | [7, 1] | 1–3 mốc, mỗi mốc 1–30 ngày, không trùng | Nhắc trước hạn nghĩa vụ (B40) | Job theo lịch lần chạy tới. Mốc đã gửi không gửi lại (khoá chống trùng gồm mốc) |
| `reminder.overdueIntervalDays` | HR | 7 | 1–30 (ngày) | Nhắc quá hạn tối đa 1 lần / N ngày (B40) | Job lần chạy tới |
| `reminder.contractBeforeDays` | WeUp | [30, 7] | 1–3 mốc, mỗi mốc 1–90 ngày | Nhắc gói sắp hết hiệu lực cho HR / CEO (B40) | Job lần chạy tới |
| `reminder.overAllocationBeforeDays` | WeUp | [7, 1] | 1–3 mốc, mỗi mốc < ân hạn | Nhắc HR trước mốc khoá gói vượt chỗ (B09) | Job lần chạy tới |
| `review.pendingAlertDays` | HR | 3 | 1–14 (ngày) | Việc cần xử lý trên Tổng quan HR: "bài chờ chấm > N ngày" (§12.2) | Có hiệu lực ngay |
| `seat.overAllocationGraceDays` | WeUp | 30 | 7–90 (ngày) | Mốc khoá quyền học của gói vượt chỗ (B09, §7, §8) | Mốc khoá tính lúc đọc nên đổi có hiệu lực ngay với gói đang vượt của DN. **Giảm** ân hạn: CMS gọi xem trước, hiện các gói của DN sẽ bị khoá ngay, bắt xác nhận. Mốc nhắc lớn hơn ân hạn mới → `SETTING_INVALID` |
| `invite.expiryDays` | WeUp | 14 | 3–30 (ngày) | Hạn link mời (B12) | Chỉ lời mời tạo sau khi đổi; `expires_at` của lời mời đã gửi giữ nguyên |

Quy tắc chung của nhóm A:
- **Giá trị hiệu lực** của một DN = giá trị riêng của DN đó nếu có (HR đặt hoặc WeUp ghi đè), không thì mặc định trong code. Mọi nơi dùng (guard, job, API cổng) đọc qua một hàm `resolveSetting(orgId, key)`; cache Redis theo `orgId`, xoá khi lưu; Redis lỗi → đọc Postgres (như §6.2).
- **Khoá HR đổi:** không cần mã hợp đồng hay lý do; đổi được khi DN hoạt động hoặc đang thiết lập, không đổi được khi hết gói (`read_only`). Giá trị WeUp đã ghi đè trước 30/12 vẫn áp dụng, HR sửa tiếp hoặc đưa về mặc định được. CMS chỉ xem.
- **Khoá WeUp đổi:** cần mã hợp đồng / phụ lục và lý do. HR không thấy các khoá này.
- "Về mặc định" xoá giá trị riêng.
- `managedBy` luôn lấy từ hằng trong code, không lấy từ cache.
- **Đổi mặc định** = sửa `B2B_SETTING_DEFAULTS` và bảng này, phát hành như một thay đổi code; áp cho mọi DN không có giá trị riêng. Không có màn sửa mặc định.
- **Kiểm hợp lệ ở server**, sai trả `SETTING_INVALID` với `details` theo từng khoá; ràng buộc chéo (mốc nhắc vượt chỗ < ân hạn) kiểm theo giá trị hiệu lực của DN.
- **Nhật ký:** mỗi lần đổi / về mặc định ghi người, khoá, trước–sau (thêm mã hợp đồng, lý do với khoá WeUp) vào nhật ký thao tác của DN (U13), xem ở tab Nhật ký trên CMS; thao tác từ cổng hiện là "HR đổi cấu hình".
- Manager, CEO không chỉnh và không thấy màn Cấu hình; cổng hiển thị kết quả đã áp giá trị hiệu lực (ví dụ số ngày còn lại trước khi khoá gói).

**Nhóm B — HR chỉnh trong cổng, theo quiz / chương trình / đợt giao.**

| Thông số | Cấp | Mặc định | Khoảng hợp lệ (cố định trong hệ thống, chốt 14/12) |
|---|---|---|---|
| Điểm đạt quiz (%) | mục quiz trong chương trình, hoặc mục kèm khi giao nội dung lẻ | 80 | 0–100 |
| Số lần làm tối đa | quiz | 3 | 1–10 |
| Số câu mỗi lần | quiz | 15 | 1 – số câu của bộ câu hỏi |
| Thời gian làm (phút) | quiz | 20 | 1–180 |
| Mục bắt buộc / không bắt buộc | mục trong chương trình | — | — |
| Cho công nhận kết quả cũ (B28) | chương trình | tắt | — |
| Học theo thứ tự (B19, §9.3) | chương trình | tắt | — |
| Học lần lượt từng bài (B19, §9.3) | mục khoá học trong chương trình | tắt | — |
| Hạn: ngày cố định hoặc số ngày từ lúc giao (B22) | đợt giao | — | 1–365 ngày |

**Nhóm C — cố định trong hệ thống (không cấu hình).**

| Thông số | Giá trị | Vì sao không cấu hình |
|---|---|---|
| Nhịp heartbeat giờ học | 30 giây | Giờ học phải so sánh được giữa các DN và với export; Trưởng IT xác nhận trước khi phát hành chỉ số (B38) |
| Ngưỡng không tương tác | 60 giây | như trên |
| Trần giờ học | 12 giờ / người / ngày | như trên |
| Số dòng import | ≤ 1.000 / lần | Bảo mật và tải (R9) |
| Dung lượng file import | ≤ 2 MB, giải nén ≤ 20 MB | Bảo mật (R9) |
| Số câu một quiz, gồm cả sau khi nhập từ Excel | ≤ 200 | Giới hạn của bộ câu hỏi (§9.4) |
| Điều kiện hoàn thành không phải số | PDF / ebook tới trang cuối; YouTube, Office, bài viết bấm "Đã xem/đọc xong"; khoá học đủ bài; sách nói đủ chương | Quy tắc sản phẩm (§9.1) |
| Tệp bài nộp (B31) | pdf, docx, xlsx, pptx, png, jpg; ≤ 20 MB / tệp; ≤ 5 tệp / lần nộp | Bảo mật và dung lượng lưu trữ; giống nhau cho mọi DN (PO 08/12) |

Ngưỡng cảnh báo vận hành và mục tiêu phi chức năng ở §13, không thuộc bảng này.

**Nhóm D — chỉ số báo cáo (công thức cố định, PO chốt 08/12).** Mọi chỉ số loại nghĩa vụ `removed`, `discontinued` và bản ghi trùng; người đã rời lọc riêng; ngày theo Asia/Ho_Chi_Minh (B37).

| Chỉ số | Công thức | Ở đâu |
|---|---|---|
| Tỉ lệ hoàn thành | nghĩa vụ `completed` / nghĩa vụ hợp lệ (B36) | CEO Tổng hợp, HR Báo cáo |
| Tỉ lệ đúng hạn | Nghĩa vụ hoàn thành trước hoặc đúng `due_at` / nghĩa vụ hợp lệ có `due_at` ≤ hôm nay | CEO Tổng hợp, HR Tổng quan |
| Tỉ lệ kích hoạt | Membership `active` / (`active` + `invited` còn hạn), theo từng gói và toàn DN | HR Tổng quan |

### 9.3 Học theo thứ tự (người dùng chốt 30/12/2026)

Hai công tắc độc lập trong màn soạn chương trình, mặc định tắt: **Học theo thứ tự** (cả chương trình) và **Học lần lượt từng bài** (từng mục khoá học). Có thể bật một hoặc cả hai.

| Mục đứng trước | Mở mục sau khi |
|---|---|
| Khoá học, ebook, sách nói, podcast, tài liệu | Đã hoàn thành (§9.1), gồm cả công nhận kết quả cũ (B28) |
| Quiz | Đạt, **hoặc** đã hết số lần làm |
| Bài thực hành | Đã nộp bài, không chờ chấm |
| Mục không bắt buộc | Không chặn mục sau |

- **Trong một khoá:** bài sau mở khi bài đứng trước theo mục lục đã hoàn thành. Chương sách nói không khoá.
- **Không khoá lại:** mục / bài đã bắt đầu thì vẫn mở, kể cả khi kết quả của mục trước bị sửa. Nghĩa vụ đã hoàn thành thì mở hết để xem lại.
- **Điều kiện hoàn thành chương trình không đổi** (B27): quiz bắt buộc phải đạt, bài thực hành phải được chấm Đạt. Hệ quả: người hết lượt quiz mà chưa đạt vẫn học tiếp được các mục sau, nhưng nghĩa vụ không hoàn thành và sẽ quá hạn.
- **Phạm vi áp dụng:** cờ nằm trong phiên bản chương trình nên chỉ áp cho phiên bản phát hành mới và đợt giao mới; đợt đã giao giữ nguyên (B24). Giao nội dung lẻ không có công tắc; muốn khoá bài thì tạo chương trình có một khoá.
- **Kho học** vẫn mở tự do và không tính vào lộ trình (B16).
- **Chặn ở server:** mục khoá trả `ITEM_LOCKED` khi bắt đầu học, bắt đầu quiz, nộp bài; bài khoá trả `LESSON_LOCKED` khi xin media, lưu tiến độ, hoàn thành bài. API nội dung trả `locked` cho bài khoá và không gửi nội dung, danh sách tệp của bài đó. `POST submissions/uploads` không nhận nghĩa vụ nên không chặn; bước nộp bài chặn.
- **Rủi ro vận hành:** một mục hoặc bài không mở được sẽ chặn các phần sau. Màn soạn nhắc HR kiểm nội dung trước khi phát hành.

### 9.4 Nhập câu hỏi quiz từ Excel (người dùng chốt 30/12/2026)

- **File:** `.xlsx` hoặc `.csv` UTF-8, ≤ 2 MB, đọc sheet đầu tiên, mỗi dòng một câu. File mẫu có sheet nhập và sheet hướng dẫn.
- **Cột** (tra theo tên ở dòng tiêu đề, không phân biệt dấu, hoa thường, thứ tự): `Câu hỏi`, `Loại câu` (`Một đáp án` / `Nhiều đáp án`, để trống thì suy từ số đáp án đúng), `Lựa chọn A` … `Lựa chọn J` (2–10 lựa chọn, không bỏ trống ở giữa), `Đáp án đúng` (`B` hoặc `A, C`). Bắt buộc: `Câu hỏi`, `Lựa chọn A`, `Lựa chọn B`, `Đáp án đúng`.
- **Ô đọc theo chữ hiển thị** trong Excel, nên `10%` hay ngày tháng giữ nguyên như HR thấy.
- **Dòng lỗi** nêu số dòng và lý do, không nhập; dòng đúng vẫn nhập được. Lỗi cả file (sai loại, quá lớn, thiếu / lặp cột, quá 200 câu) thì không đọc câu nào.
- **Ghép vào quiz:** thêm vào sau các câu đang có, hoặc thay toàn bộ; tổng không quá 200 câu. API chỉ đọc file và trả câu hỏi, không ghi dữ liệu.
- Điểm đạt, số lần làm, số câu mỗi lần, thời gian vẫn đặt ở mục chương trình (nhóm B), không có trong file.

---

## 10. API contract

### 10.1 Quy ước

- Host: `https://api.weupbook.com` (staging `https://staging.api.weupbook.com`). Prefix: auth `/api/v1/auth/*`, core `/api/v1/coreservice/*` (`docs/02-api-contract.md` §1).
- Envelope thành công: `{ success, data, message, code }`; endpoint mới trả dạng phẳng, không `data.data`.
- Lỗi B2B: `{ success: false, data: null, code, message, errorCode, details }` (§11).
- Phân trang: `page` + `limit` (≤ 100) và `items` + `pagination` cho danh sách nhỏ; **keyset** (`cursor`, `limit` ≤ 100 → `items`, `nextCursor`) cho danh sách người / nghĩa vụ / báo cáo (R12).
- Mọi route `/b2b/orgs/{orgId}/*` có `@B2BScope(action)`; cột **Action** dưới đây là action của §2.2.
- i18n: message dịch đủ 8 locale; `errorCode` không dịch.

### 10.2 auth-service

| Method | Path | Ai gọi | Request | Response / lỗi |
|---|---|---|---|---|
| POST | `/api/v1/auth/b2b-handoff/codes` | route handler `apps/web` (Bearer của web cá nhân) | `{ state }` | `{ code, expiresIn: 60 }` |
| POST | `/api/v1/auth/b2b-handoff/exchange` | route handler `apps/workspace` (công khai, rate limit IP) | `{ code, state }` | `{ accessToken, refreshToken }`; sai / hết hạn / dùng lại / state lệch → `HANDOFF_INVALID`; quá 30 lần / phút / IP (IP thật qua `X-Forwarded-For`) → 429 `TOO_MANY_REQUESTS` |

### 10.3 core-service — cổng B2B (`/api/v1/coreservice/b2b`)

| Method | Path | Action | Ghi chú |
|---|---|---|---|
| GET | `/invitations/{token}` | `@Public` | `{ orgName, emailMasked, status }`; Kong không yêu cầu JWT |
| POST | `/invitations/{token}/accept` | đăng nhập | email tài khoản phải trùng email mời; idempotent; `INVITE_EXPIRED`, `INVITE_EMAIL_MISMATCH`, `INVITE_NOT_FOUND`, `SEAT_LIMIT_REACHED` |
| GET | `/me/spaces` | đăng nhập | `{ personal, orgs[{orgId, slug, name, logoUrl, roles[], accessState, reason, allowedActions[]}], pendingInvitations[{invitationId, orgName, expiresAt}] }` |
| GET | `/orgs/{orgId}/overview` | `report.view` (HR) | checklist thiết lập (khi `setup_only`), việc cần xử lý, số chỗ **theo từng gói** (đã mua / đang giữ / còn lại / vượt từ ngày), tiến độ, giờ học, `inviteExpiryDays` (số ngày hiệu lực link mời), `pendingReviews.ownUngradableCount` |
| GET | `/orgs/{orgId}/packages` | `member.manage` / `report.view` | các gói của DN, hiệu lực, chỗ |
| GET | `/orgs/{orgId}/members` | `member.manage` / `team.view` | lọc trạng thái, phòng ban, gói, "chưa có gói", tìm; keyset |
| POST | `/orgs/{orgId}/members` | `member.manage` | thêm một người `{ email, roles, departmentIds, packageIds[] }` (cấp chỗ R2) |
| PUT | `/orgs/{orgId}/members/{membershipId}/packages` | `member.manage` | `{ packageIds[] }` gắn / gỡ gói (cấp / trả chỗ R2); `SEAT_LIMIT_REACHED` |
| PATCH | `/orgs/{orgId}/members/{membershipId}` | `member.manage` | tạm ngưng / kích hoạt lại / cho rời / vai trò / phòng ban; `LAST_ADMIN`, `SEAT_LIMIT_REACHED` |
| GET | `/orgs/{orgId}/invitations` | `invite.send` | lọc `sendStatus` |
| POST | `/orgs/{orgId}/invitations` | `invite.send` | gửi cho các membership `imported` (chỉ ở `ok`) |
| POST | `/orgs/{orgId}/invitations/{invitationId}/resend` | `invite.send` | tạo lời mời mới, thu hồi cũ |
| DELETE | `/orgs/{orgId}/invitations/{invitationId}` | `invite.send` | hủy, trả chỗ |
| POST | `/orgs/{orgId}/imports` | `member.import` | multipart file + `packageIds[]` mặc định cho cả file (cột `package_code` / `goi` trong file ghi đè) → `{ jobId }`; `IMPORT_FILE_INVALID` (`details.reason`: `missing_columns` / `duplicate_columns` kèm `columns[]`, `encoding`, `empty`…) |
| GET | `/orgs/{orgId}/imports/{jobId}` | `member.import` | trạng thái, %, xem trước theo dòng và theo gói (cấp được / bị từ chối) |
| POST | `/orgs/{orgId}/imports/{jobId}/confirm` | `member.import` | ghi các dòng hợp lệ (R2) |
| GET | `/orgs/{orgId}/imports/{jobId}/errors` | `member.import` | file lỗi (CSV, đã escape) |
| GET | `/orgs/{orgId}/imports` | `member.import` | lịch sử import của DN (keyset): tên file, lúc, nguồn CMS / cổng, người tạo (`createdByName`, hiện cả nhân viên WeUp khi import từ CMS — không che), trạng thái, số thêm / lỗi, có file lỗi |
| GET / POST / PATCH / DELETE | `/orgs/{orgId}/departments[/{id}]` | `department.manage` | không xoá phòng ban còn người / dữ liệu |
| PUT | `/orgs/{orgId}/departments/{id}/managers` | `department.manage` | phân công Manager |
| GET | `/orgs/{orgId}/settings` | `setting.manage` | 5 khoá DN quản (§9.2): `{ key, value, default, range, source, updatedAt }[]` |
| PUT / DELETE | `/orgs/{orgId}/settings/{key}` | `setting.manage` | PUT `{ value }` đổi; DELETE về mặc định. Khoá WeUp quản hoặc không tồn tại → `SETTING_NOT_FOUND` (404); sai khoảng → `SETTING_INVALID` |
| GET | `/orgs/{orgId}/catalog` | `learn.self` / `program.manage` | người học: nội dung các gói hiệu lực mình giữ chỗ; HR: nội dung mọi gói hiệu lực của DN (lọc theo gói) |
| GET / POST | `/orgs/{orgId}/programs` | `program.manage` | thân có `sequential`; mục khoá học có `config.sequentialLessons` (§9.3) |
| GET / PATCH | `/orgs/{orgId}/programs/{id}` | `program.manage` | sửa bản nháp |
| POST | `/orgs/{orgId}/programs/{id}/versions` | `program.manage` | phát hành phiên bản bất biến |
| POST | `/orgs/{orgId}/assignment-batches/preview` | `assignment.manage` | cùng body như tạo đợt → danh sách người sẽ được giao và người bị bỏ qua (không có chỗ trong gói chứa nội dung, nghĩa vụ trùng) |
| GET / POST | `/orgs/{orgId}/assignment-batches` | `assignment.manage` | tạo đợt: `{ programVersionId \| contentId, membershipIds[], departmentIds[], dueRule, allowCreditPrior, assessments? }` → job; `CONTENT_NOT_IN_PACKAGE`. Giao nội dung lẻ được kèm quiz (của DN) và / hoặc bài thực hành (`assessments[{ type: quiz \| practice, quizId?, title?, config }]`, cấu hình như mục chương trình); nghĩa vụ hoàn thành khi xong nội dung và đạt các mục kèm (người dùng 14/12) |
| GET | `/orgs/{orgId}/assignment-batches/{id}` | `assignment.manage` | tiến trình giao, danh sách nghĩa vụ |
| GET | `/orgs/{orgId}/assignment-batches/{id}/unassigned` | `assignment.manage` | người trong phòng ban được giao nhưng chưa có nghĩa vụ (B21) |
| PATCH | `/orgs/{orgId}/obligations/{id}` | `assignment.manage` | đổi hạn / ngoại lệ (có lịch sử) |
| DELETE | `/orgs/{orgId}/obligations/{id}` | `assignment.manage` | gỡ nhiệm vụ, giữ dấu vết |
| GET | `/orgs/{orgId}/me/today` | `learn.self` | 3 khối của Hôm nay + `seat { learnable, reason: no_seat \| package_locked \| null }` (hết chỗ vẫn trả 200) |
| GET | `/orgs/{orgId}/me/obligations[/{id}]` | `learn.self` | lộ trình của tôi; chi tiết trả `target.sequential`, mỗi mục có `locked` và `blockedBy { itemType, refId, name } \| null` (§9.3) |
| POST | `/orgs/{orgId}/me/obligations/{id}/credit-prior` | `credit.prior` | chỉ khi `allowCreditPrior` |
| POST | `/orgs/{orgId}/attempts` | `learn.self` | `{ obligationId \| contentId }` → `{ attemptId }`; mục đang khoá → `ITEM_LOCKED` |
| GET | `/orgs/{orgId}/attempts/{id}/contents/{contentId}` | `learn.self` | cấu trúc nội dung; kiểm quyền nội dung; trả `sequentialLessons` và `locked` từng bài |
| GET | `/orgs/{orgId}/attempts/{id}/media/{assetId}` | `learn.self` | URL ký ngắn hạn; bài đang khoá → `LESSON_LOCKED` |
| PUT | `/orgs/{orgId}/attempts/{id}/progress` | `learn.self` | `{ lessonId, watchedSeconds, position, completed, clientUpdatedAt }`; gộp đơn điệu (R7); bài đang khoá → `LESSON_LOCKED` |
| POST | `/orgs/{orgId}/attempts/{id}/heartbeat` | `learn.self` | `{ mode: playing \| reading, clientTs }` mỗi 30 giây → 204; server áp quy tắc giờ học B38 (khoá Redis theo người để chỉ tính một lần) |
| POST | `/orgs/{orgId}/attempts/{id}/lessons/{lessonId}/complete` | `learn.self` | `{ source: auto \| manual }`; điều kiện theo loại bài ở §9.1 (server kiểm `auto` với tiến độ đã lưu); bài đang khoá → `LESSON_LOCKED` |
| GET / POST / PATCH / DELETE | `/orgs/{orgId}/me/notes[/{id}]` | `learn.self` | ghi chú + highlight ebook `{ contentId, page, range?, color, text ≤ 200 }`; riêng của membership, không vào báo cáo |
| GET / POST | `/orgs/{orgId}/quizzes` | `program.manage` | bộ câu hỏi của DN: danh sách (tìm, phân trang), tạo `{ title, description?, questions[{ type: single \| multiple, prompt, options[{ text, correct }] }] }` |
| GET | `/orgs/{orgId}/quizzes/import-template` | `program.manage` | file mẫu `.xlsx` (§9.4) |
| POST | `/orgs/{orgId}/quizzes/import` | `program.manage` | multipart file → `{ totalRows, questions[], errors[{ rowIndex, prompt, reason }] }`; chỉ đọc, không ghi dữ liệu. Lỗi cả file: `IMPORT_FILE_REQUIRED`, `IMPORT_FILE_INVALID`, `IMPORT_FILE_TOO_LARGE`, `IMPORT_TOO_MANY_ROWS` |
| GET / PATCH / DELETE | `/orgs/{orgId}/quizzes/{quizId}` | `program.manage` | xem (kèm đáp án đúng, chỉ HR), sửa, ngưng dùng; quiz đang nằm trong phiên bản chương trình đã phát hành thì không xoá cứng |
| POST | `/orgs/{orgId}/quiz-attempts` | `learn.self` | `{ quizId, obligationId }` → `{ attemptId, startedAt, deadlineAt }`; quiz phải thuộc DN và nằm trong nghĩa vụ; mục đang khoá → `ITEM_LOCKED` |
| PUT | `/orgs/{orgId}/quiz-attempts/{id}/answers/{questionId}` | `learn.self` | autosave; sau hạn → `QUIZ_DEADLINE_PASSED` |
| POST | `/orgs/{orgId}/quiz-attempts/{id}/submit` | `learn.self` | idempotent |
| POST | `/orgs/{orgId}/submissions/uploads` | `learn.self` | URL upload ký |
| POST | `/orgs/{orgId}/submissions` | `learn.self` | `{ obligationId, text, fileKeys[] }`; mục đang khoá → `ITEM_LOCKED` |
| GET | `/orgs/{orgId}/submissions/{id}` | `learn.self` / `review.grade` / `submission.view` | CEO, HR, Manager xem (chỉ đọc); mỗi lần người khác xem ghi nhật ký |
| GET | `/orgs/{orgId}/members/{membershipId}/submissions` | `submission.view` | bài nộp và kết quả của một người |
| GET | `/orgs/{orgId}/reviews/pending` | `review.grade` | lọc phòng ban, `unassigned=true` (HR) |
| POST | `/orgs/{orgId}/submissions/{id}/reviews` | `review.grade` | `{ result: pass \| fail \| resubmit, comment }`; `comment` bắt buộc với `fail` / `resubmit`; chỉ `resubmit` cho nộp lại (B33) |
| PATCH | `/orgs/{orgId}/submission-reviews/{id}` | `review.grade` | sửa kết quả đã công bố, bắt buộc `reason` (nhật ký) |
| GET | `/orgs/{orgId}/reports/summary` | `report.view` | lọc kỳ, phòng ban (`departmentId=none` = nhóm "Chưa thuộc phòng ban", chỉ HR / CEO), gói; gồm giờ học thực tế |
| GET | `/orgs/{orgId}/reports/obligations` | `report.view` | bảng, keyset; cùng truy vấn với export; cột giờ học |
| POST | `/orgs/{orgId}/reports/exports` | `report.export` | `{ type, filters }` → job |
| GET | `/orgs/{orgId}/reports/exports` | `report.export` | lần xuất của DN (dùng chung, kèm `createdByName`), còn trong 7 ngày (B39) |
| GET | `/orgs/{orgId}/reports/exports/{id}` | `report.export` | trạng thái + link ký 10 phút (kiểm quyền lúc tải); mọi người có `report.export` của DN tải được (B39) |
| GET | thông báo | đăng nhập | endpoint thông báo hiện có + tham số `orgId`; cổng B2B chỉ lấy thông báo của DN đang mở |

### 10.4 core-service — CMS (`/api/v1/coreservice/admin/b2b`, `@Permissions`)

| Method | Path | Quyền | Ghi chú |
|---|---|---|---|
| GET / POST | `/organizations` | `b2b-org:read` / `b2b-org:create` | danh sách có trạng thái, gói, chỗ, cờ vượt chỗ, số lời mời lỗi |
| GET / PATCH | `/organizations/{id}` | `b2b-org:read` / `b2b-org:update` | gồm tạm ngưng / lưu trữ |
| POST | `/organizations/{id}/logo` | `b2b-org:update` | ảnh logo PNG / JPG / WebP / SVG; SVG có script, handler sự kiện hoặc link ngoài bị từ chối (chống XSS) (P7-1, người dùng 14/12) |
| GET / POST | `/organizations/{id}/packages` | `b2b-package:read` / `b2b-package:create` | danh sách gói (nhiều gói cùng hiệu lực), gói mới |
| PATCH | `/packages/{id}` | `b2b-package:update` | gia hạn `ends_at`, đổi `seats_purchased` (giảm dưới số đang giữ → `over_allocated_since`) |
| POST | `/packages/{id}/move-seats` | `b2b-package:update` | `{ toPackageId, membershipIds[] \| all }` chuyển người sang gói khác (cấp chỗ R2) |
| PUT | `/packages/{id}/contents` | `b2b-package:update` | nội dung gói; gỡ nội dung trả số người / nhiệm vụ ảnh hưởng trước khi xác nhận |
| POST | `/packages/{id}/cancel` | `b2b-package:update` | `{ effectiveAt, reason, confirmationRef }`, `reason` và `confirmationRef` bắt buộc |
| POST | `/organizations/{id}/first-admin-invitation` | `b2b-invite:send` | mời HR đầu tiên khi `setup_only` |
| POST | `/organizations/{id}/imports` (+ `/{jobId}`, `/confirm`, `/errors`) | `b2b-import:*` | cùng use case với §10.3 |
| POST | `/organizations/{id}/handover` | `b2b-invite:send` | "Bàn giao & gửi lời mời" cho các membership `imported` |
| GET | `/invitations?sendStatus=failed` | `b2b-invite:read` | lời mời lỗi toàn hệ thống |
| GET | `/organizations/{id}/audit-log` | `b2b-org:read` | nhật ký thao tác nhạy cảm (U13), gồm đổi cấu hình |
| GET | `/organizations/{id}/settings` | `b2b-config:read` | 9 khoá §9.2 nhóm A: `{ key, value, default, range, source: default \| org, managedBy: weup \| org, contractRef?, reason?, updatedBy?, updatedAt? }[]` |
| POST | `/organizations/{id}/settings/preview` | `b2b-config:read` | `{ key, value }` → ảnh hưởng trước khi lưu: gói của DN sẽ bị khoá ngay khi giảm ân hạn (`[{ packageId, overAllocatedSince, lockAt }]`) |
| PUT / DELETE | `/organizations/{id}/settings/{key}` | `b2b-config:update` | PUT `{ value, contractRef, reason }` ghi đè; DELETE `{ reason }` về mặc định hệ thống. Chỉ 4 khoá WeUp quản; khoá DN quản → `SETTING_MANAGED_BY_ORG` |

---

## 11. Mã lỗi

Lỗi B2B ném qua `B2BException extends HttpException`, đi qua `I18nExceptionFilter`. Không dùng `DomainException` cho lỗi trả về client (R6).

| errorCode | HTTP | Khi nào | details | Người dùng thấy (§12.3) |
|---|---|---|---|---|
| `SEAT_LIMIT_REACHED` | 409 | cấp vượt chỗ | `{ requested, available }` | "Còn {available} chỗ, {n} dòng sẽ bị từ chối" |
| `ORG_NOT_ACCESSIBLE` | 403 | DN `blocked` | `{ reason }` | trang chặn + "Về Cá nhân" |
| `ACCESS_READ_ONLY` | 403 | ghi khi `read_only` | — | banner "Gói đã kết thúc, chỉ xem" |
| `ACCESS_SETUP_ONLY` | 403 | học / giao khi `setup_only` | — | banner + checklist |
| `NOT_A_MEMBER` | 403 | không có membership `active` | — | trang chặn + "Về Cá nhân" |
| `ACTION_NOT_ALLOWED` | 403 | vai trò / phạm vi không cho phép | `{ action }` | thông báo nhỏ tại chỗ |
| `INVITE_NOT_FOUND` | 404 | token sai | — | "Không tìm thấy lời mời" |
| `INVITE_EXPIRED` | 410 | hết hạn / thu hồi | — | "Lời mời đã hết hạn, liên hệ HR để gửi lại" |
| `INVITE_EMAIL_MISMATCH` | 403 | email tài khoản ≠ email mời | `{ invitedEmailMasked }` | email đã che + "Đăng nhập tài khoản khác" |
| `LAST_ADMIN` | 409 | gỡ HR cuối cùng | — | "Cần ít nhất một HR khác trước khi …" |
| `CONTENT_NOT_IN_PACKAGE` | 403 | nội dung ngoài gói / đã gỡ | — | "Nội dung không còn trong gói" |
| `IMPORT_FILE_INVALID` | 422 | file sai mẫu / quá giới hạn | `{ reason }` | lý do cụ thể ở bước tải file |
| `QUIZ_DEADLINE_PASSED` | 409 | nộp sau hạn | — | "Đã hết giờ, bài được chấm theo câu đã lưu" |
| `HANDOFF_INVALID` | 401 | mã trao phiên sai / hết hạn / state lệch | — | "Phiên chuyển đã hết hạn" + "Thử lại" |
| `NO_ACTIVE_SEAT` | 403 | người học không giữ chỗ trong gói hiệu lực nào chứa nội dung (gồm gói bị khoá do vượt chỗ quá ân hạn) | `{ reason }` | "Bạn chưa có gói học hiệu lực, liên hệ HR" |
| `SETTING_INVALID` | 422 | Lưu giá trị ngoài khoảng hợp lệ / trùng mốc / mốc nhắc ≥ ân hạn hiệu lực; CMS thiếu mã hợp đồng hoặc lý do | `{ errors: [{ key, rule, min?, max? }] }` | lỗi tại ô nhập trong drawer, không lưu |
| `SETTING_MANAGED_BY_ORG` | 403 | CMS ghi hoặc đặt lại khoá do DN quản (§9.2) | — | "Doanh nghiệp tự chỉnh thông số này trên cổng, CMS chỉ xem" |
| `ITEM_LOCKED` | 403 | mở học / quiz / nộp bài của mục chưa tới lượt (§9.3) | `{ blockedBy: { itemType, refId } }` | "Hoàn thành "{mục}" để mở." (bài thực hành: "Nộp bài "{mục}" để mở.") |
| `LESSON_LOCKED` | 403 | mở / lưu / hoàn thành bài chưa tới lượt trong khoá (§9.3) | — | bài có biểu tượng khoá trong mục lục |

Thêm mã mới là thay đổi contract: cập nhật bảng này, i18n 8 locale, map lỗi ở FE / CMS.

---

## 12. Giao diện

Phân loại: giao diện ứng dụng (OPERATE). Cổng B2B kế thừa thương hiệu WeUp của `apps/web`; DESIGN.md sẽ được trích bằng `/impeccable document`. CMS theo `elearning-cms/UIRULE.md`.

### 12.1 Điều hướng và màn hình

Thanh trên: logo WeUp + logo DN cao 24px (nếu có) + tên DN (bấm để đổi DN khi thuộc > 1 DN), chuông thông báo, "Về Cá nhân", menu tài khoản. Màu giao diện giữ của WeUp. Sidebar 4 nhóm, mỗi mục chỉ hiện khi có trong `allowedActions`; người nhiều vai trò thấy nhiều nhóm, không có "chế độ".

| Nhóm | Màn | Route (`/o/{slug}/…`) | API chính |
|---|---|---|---|
| Học tập | Hôm nay | `hom-nay` | `GET me/today` |
| | Lộ trình của tôi (danh sách, chi tiết) | `lo-trinh`, `lo-trinh/{id}` | `GET me/obligations[/{id}]`, `POST …/credit-prior` |
| | Kho học | `kho-hoc` | `GET catalog`, `POST attempts`; thẻ nội dung dùng ảnh bìa thật (`thumbnailUrl`), không có ảnh mới dùng ô màu + biểu tượng loại nội dung (người dùng 14/12, áp cả Chương trình, Lộ trình, Hôm nay) |
| | Trình học (theo loại nội dung; `hoc/{attemptId}` chọn trình học theo loại) | `hoc/{attemptId}` | `GET attempts/{id}/contents`, `/media`, `PUT …/progress`, `POST …/heartbeat` |
| | · Khoá học: mục lục chương → bài, 6 dạng bài (§9.1), bài trước / tiếp theo | `hoc/{attemptId}?bai={lessonId}` | như trên + `POST …/lessons/{id}/complete` (`source: auto \| manual`) |
| | · Đọc sách: PDF lật trang, mục lục, zoom, sáng / tối, tập trung, highlight + ghi chú riêng | `hoc/{attemptId}` | như trên + `GET / POST / PATCH / DELETE me/notes` (theo membership) |
| | · Sách nói (thiết kế "Dòng thời gian cả cuốn", chọn 07/12): tên chương cỡ lớn, thanh cả cuốn chia đoạn theo chương (độ rộng = thời lượng, tô phần đã nghe, bấm để nhảy chương), bảng chương (thời lượng, trạng thái, PDF), bảng điều khiển neo đáy (chương trước/sau, ±10 giây, tốc độ, tài liệu, thu nhỏ); tự sang chương tiếp | `hoc/{attemptId}` | như trên (vị trí = chương + giây) |
| | · Podcast: một bản ghi audio (cùng bảng điều khiển audio) hoặc video | `hoc/{attemptId}` | như trên |
| | Thanh nghe thu nhỏ = chính bảng điều khiển audio, neo đáy mọi màn cổng (sách nói / podcast); bài audio trong khoá học dùng cùng component đặt trong trang | mọi màn cổng | trạng thái phía client; tiến độ lưu như trình học |
| | Quiz | `quiz/{attemptId}` | `POST quiz-attempts`, `PUT …/answers`, `POST …/submit` |
| | Nộp bài | `nop-bai/{obligationId}` | `POST submissions/uploads`, `POST submissions` |
| Quản lý nhóm | Chờ chấm (Manager; HR với lọc "Chưa có người chấm") | `cho-cham`, `cho-cham/{submissionId}` | `GET reviews/pending`, `POST …/reviews` |
| | Nhóm của tôi (bấm một người → tiến độ, giờ học, bài nộp) | `nhom`, `nhom/{membershipId}` | `GET members`, `GET reports/obligations`, `GET members/{id}/submissions` |
| Quản trị (HR) | Tổng quan | `tong-quan` | `GET overview` |
| | Nhân sự (Thành viên / Lời mời / Import); cột và bộ lọc **Gói**, lọc "Chưa có gói", gắn / gỡ gói | `nhan-su` | `members`, `members/{id}/packages`, `packages`, `invitations`, `imports` |
| | Phòng ban | `phong-ban` | `departments` |
| | Chương trình (danh sách, soạn) | `chuong-trinh`, `chuong-trinh/{id}` | `programs`, `catalog`, `quizzes`; công tắc "Học theo thứ tự" và ô "Học lần lượt từng bài" ở từng khoá (§9.3) |
| | Bộ câu hỏi quiz (danh sách, soạn) | `chuong-trinh/quiz`, `chuong-trinh/quiz/{id}` | `quizzes`, `quizzes/import`; "Tạo từ Excel" ở danh sách, "Nhập từ Excel" ở màn soạn (§9.4) |
| | Giao học (danh sách đợt, tạo đợt có bước xem trước người bị bỏ qua) | `giao-hoc`, `giao-hoc/moi` | `assignment-batches/preview`, `assignment-batches`, `…/unassigned`, `obligations` |
| | Báo cáo | `bao-cao` | `reports/summary`, `reports/obligations`, `reports/exports` |
| | Cấu hình (5 tham số DN tự đổi, hai nhóm "Hoàn thành học" và "Nhắc học và chấm bài") | `cau-hinh` | `settings` |
| Báo cáo (CEO) | Tổng hợp (bấm phòng ban → người → bài nộp, chỉ đọc) | `tong-hop`, `tong-hop/{membershipId}` | `reports/summary`, `reports/obligations`, `members/{id}/submissions` |
| Chung | Thông báo (toàn bộ lịch sử của DN đang mở, lọc chưa đọc, đánh dấu đã đọc; chuông trên thanh trên có link "Xem tất cả") | `thong-bao` | endpoint thông báo + `orgId` (người dùng 14/12) |
| | Popup không gian (`apps/web`), `/invite/{token}`, `/handoff/start`, `/handoff`, trang truy cập bị chặn | — | `me/spaces`, `invitations/{token}`, handoff (§10.2) |
| CMS | Doanh nghiệp, Gói (nhiều gói / DN, chuyển người giữa gói), Nội dung gói, Import ban đầu, Bàn giao & mời, Cấu hình theo DN (tab trong chi tiết DN: khối WeUp cấu hình và khối DN tự cấu hình chỉ xem), Lời mời lỗi | CMS hiện có | §10.4 |

### 12.2 Màn đầu tiên và thứ tự thông tin

Vào DN mở màn theo vai trò cao nhất: **HR → Tổng quan**; Manager (không phải HR) → **Chờ chấm**; CEO (không phải HR) → **Tổng hợp**; còn lại → **Hôm nay**. `setup_only`: HR vào Tổng quan có checklist; `read_only`: vào Báo cáo.

| Màn | (1) | (2) | (3) |
|---|---|---|---|
| Hôm nay | Quá hạn và sắp hết hạn (≤ `reminder.dueSoonDays`, mặc định 7 ngày) | Đang học dở ("Học tiếp" đúng vị trí) | Phản hồi mới từ Manager; giờ học tuần này của tôi |
| Tổng quan (HR) | Việc cần xử lý: lời mời lỗi, gói vượt chỗ (còn N ngày trước khi khoá), người chưa có gói (chỉ tính người có vai Nhân viên, người dùng 18/12), bài chờ chấm > `review.pendingAlertDays` ngày (mặc định 3), bài chưa có người chấm (cả hai chỉ đếm bài HR đang xem chấm được, khớp danh sách Chờ chấm; người dùng 24/12), import lỗi | Số chỗ theo từng gói (đã mua / đang giữ / còn lại); tỉ lệ kích hoạt (§9.2 nhóm D) | Tiến độ nghĩa vụ (đúng hạn / quá hạn / hoàn thành) và giờ học thực tế |
| Chờ chấm | Bài chờ, cũ nhất trước, đánh dấu trễ | Lọc chương trình / người / phòng ban | Đã chấm gần đây |
| Tổng hợp (CEO) | Tỉ lệ hoàn thành (B36), đúng hạn, giờ học thực tế | Theo phòng ban (B37) → từng người → bài nộp | Xu hướng theo kỳ |

### 12.3 Trạng thái tương tác

Lỗi tải theo **từng khối** (khối lỗi có "Thử lại", khối khác vẫn hiện); mỗi lỗi có một hành động tiếp theo; banner cố định đầu trang cho `setup_only` / `read_only`.

| Màn / tính năng | Loading | Empty | Error | Success | Partial / chế độ |
|---|---|---|---|---|---|
| Popup không gian | skeleton 2 dòng | không DN, không lời mời → không hiện | `/me/spaces` lỗi → vào Cá nhân + "Chưa tải được danh sách doanh nghiệp, thử lại" | vào DN | DN `blocked` mờ + lý do; lời mời chờ: tên DN, ngày hết hạn, "Mở link trong email mời để chấp nhận" (không có nút vì core chỉ lưu bản băm của mã mời) |
| Handoff | "Đang chuyển sang không gian doanh nghiệp…" | — | `HANDOFF_INVALID` → "Thử lại" | màn đầu theo §12.2 | — |
| Lời mời | skeleton | — | `INVITE_EXPIRED`, `INVITE_EMAIL_MISMATCH`, `INVITE_NOT_FOUND` (§11) | "Bạn đã tham gia {DN}" → vào DN | đã chấp nhận → vào thẳng DN |
| Hôm nay | skeleton theo khối | "Chưa có nhiệm vụ nào" + liên kết Kho học | khối lỗi + "Thử lại"; `NO_ACTIVE_SEAT` → "Bạn chưa có gói học hiệu lực, liên hệ HR" (vẫn xem kết quả cũ) | — | nội dung bị gỡ: nhãn "Ngừng cấp nội dung", không tính trễ |
| Trình học (mọi loại) | spinner / skeleton | — | `CONTENT_NOT_IN_PACKAGE`, `NO_ACTIVE_SEAT` (giữ tiến độ cũ); lỗi lưu → "Chưa lưu được tiến độ, đang thử lại", tự gửi lại sau 5–30 giây và ngay khi có mạng; server từ chối (4xx) → báo riêng, không thử lại | "Đã hoàn thành" + bài / mục tiếp theo | mất mạng: phát phần đã tải, "Đang ngoại tuyến"; dòng gợi ý điều kiện hoàn thành theo §9.1 |
| Khoá học – YouTube / Office / bài viết | — | — | — | nút "Đã xem xong" / "Đã đọc xong" (bài viết: bật khi cuộn tới cuối) | YouTube: "không lưu vị trí xem" |
| Khoá học – PDF | — | — | — | tới trang cuối | lật trang bằng nút, phím ← → / PageUp PageDown, hoặc cuộn chuột ở mép trang |
| Đọc sách | skeleton trang | mục lục PDF trống → ẩn nút mục lục | — | trang cuối → "Đã đọc xong sách" + mục tiếp theo | ghi chú: trống → hướng dẫn chạm vào câu để tô; tập trung: Esc để thoát |
| Sách nói / podcast | skeleton | — | — | hết chương → tự sang chương tiếp; đủ chương → "Đã nghe xong" | thu nhỏ → thanh nghe ở đáy mọi màn cổng; mở lại tiếp đúng vị trí |
| Quiz | — | — | `QUIZ_DEADLINE_PASSED` | điểm + đạt / chưa đạt + số lần còn lại | autosave: "Đã lưu" nhỏ |
| Nộp bài | thanh upload | — | sai định dạng / quá lớn → lỗi ở ô chọn file | "Đã nộp lúc …" + "Chờ chấm" | cần nộp lại: nhận xét Manager ở trên |
| Chờ chấm | skeleton bảng | "Không có bài chờ chấm" | lỗi + "Thử lại" | chấm xong → bài kế tiếp | — |
| Import | Chọn gói → Tải file → Đang kiểm tra (%) → Xem trước theo gói | — | `IMPORT_FILE_INVALID`; `SEAT_LIMIT_REACHED` theo gói | "Đã thêm {n} người" | kết quả theo dòng + tải file lỗi |
| Lời mời (HR) | skeleton | "Chưa gửi lời mời nào" + Import | "Gửi lỗi" + "Gửi lại" | đã gửi / đã chấp nhận | hết hạn → nhãn + "Gửi lại" |
| Giao học | chương trình → người nhận → hạn → xem trước → xác nhận | "Chưa có chương trình" → tạo | `CONTENT_NOT_IN_PACKAGE`, `ACCESS_READ_ONLY` | "Đang giao cho {n} người" → "Đã giao" | xem trước liệt kê người bị bỏ qua (không có gói chứa nội dung, nghĩa vụ trùng) |
| Báo cáo / Export | skeleton | "Chưa có hoạt động học" | lỗi / export lỗi + "Thử lại" | export xong → thông báo + link có hạn | `read_only` banner |
| Cấu hình (HR) | skeleton | — (luôn có 5 khoá) | ngoài khoảng / trùng mốc → lỗi ngay dưới ô trong drawer; lỗi tải + "Thử lại" | lưu xong dòng hiện giá trị mới + "Đã chỉnh" + lúc đổi | mỗi dòng ghi rõ khi nào có hiệu lực; "Về mặc định" chỉ hiện khi đã chỉnh |
| Lộ trình – học theo thứ tự | — | — | vào thẳng link của mục khoá → màn quiz / nộp bài hiện câu mở khoá | xong mục trước → mục sau mở, "Tiếp theo" trỏ vào mục mở kế tiếp | mục khoá: biểu tượng khoá + "Hoàn thành "{mục}" để mở." |
| Trình học – học lần lượt từng bài | — | — | xong bài mà chưa tải được bài sau → tự thử lại rồi báo tải lại trang | xong bài → bài sau tự mở | bài khoá: biểu tượng khoá trong mục lục, nút Bài tiếp theo tắt |
| Nhập quiz từ Excel | đang đọc file | — | sai loại / quá lớn / thiếu cột → lý do cụ thể, chọn file khác | "Đã đưa {n} câu vào màn soạn. Kiểm tra lại rồi bấm lưu." | {n} câu hợp lệ + danh sách dòng lỗi; quiz đã có câu → chọn thêm vào sau / thay toàn bộ |
| Toàn cổng | — | — | `NOT_A_MEMBER` / `ORG_NOT_ACCESSIBLE` → trang chặn; `ACTION_NOT_ALLOWED` → thông báo tại chỗ | — | banner + menu rút gọn |
| CMS DN / gói | bảng antd loading | "Chưa có doanh nghiệp" + "Tạo" | `LAST_ADMIN`, `SEAT_LIMIT_REACHED` | — | gói vượt chỗ: nhãn đỏ + số vượt + ngày khoá; gói đã khoá: nhãn "Ngừng cấp quyền học" |
| Tổng quan – gói vượt chỗ | — | — | — | hết vượt → banner biến mất | banner "Gói {tên} vượt {n} chỗ, sẽ ngừng cấp quyền học sau {d} ngày" ({d} tính theo ân hạn hiệu lực của DN) + liên kết danh sách; quá ân hạn: "Gói {tên} đã ngừng cấp quyền học" |
| CMS Chi tiết DN – tab Cấu hình | bảng antd loading | — (luôn có 9 khoá) | ngoài khoảng / mốc nhắc ≥ ân hạn → lỗi ngay dưới ô trong drawer, nút Lưu tắt; `SETTING_INVALID` từ server hiện cùng chỗ | "Đã ghi đè" / "Đã về mặc định" + dòng nhật ký | hai khối: "WeUp cấu hình" (sửa được, cột nguồn "Mặc định" hoặc "Ghi đè" + mã phụ lục) và "Doanh nghiệp tự cấu hình" (chỉ xem, nguồn "HR đặt" / "Mặc định"; giá trị WeUp ghi đè trước đây vẫn ghi "Ghi đè"); số trên tab chỉ đếm ghi đè của WeUp; thiếu mã hợp đồng / lý do → nút Lưu tắt; giảm ân hạn làm gói của DN quá mốc → cảnh báo đỏ "{gói} sẽ ngừng cấp quyền học ngay khi lưu", nút "Lưu và khoá {k} gói" |

### 12.4 Lần đầu của HR

Khi DN ở `setup_only`, đầu Tổng quan có **checklist thiết lập**: (1) Tạo phòng ban → `phong-ban`; (2) Import nhân viên → `nhan-su?tab=import`; (3) Tạo chương trình đầu tiên → `chuong-trinh`; (4) "Chờ WeUp bàn giao — nhân viên nhận lời mời khi WeUp xác nhận bàn giao". Bước 1–3 tự đánh dấu khi có dữ liệu; checklist ẩn khi DN chuyển sang `ok`.

### 12.5 Responsive

| Nhóm màn | Thiết kế từ | Dưới mốc |
|---|---|---|
| Học tập + Chờ chấm | 375px | — |
| Quản trị + Tổng hợp CEO | 1024px | < 1024px: bảng → danh sách thẻ hàng, wizard xếp dọc, đủ chức năng |

≥ 768px: sidebar. < 768px: sidebar thành ngăn kéo; nhóm Học tập có **thanh điều hướng dưới** 3 mục (Hôm nay, Lộ trình, Kho học). Cỡ điều khiển < 768px (người dùng 24/12, thay mức ≥ 44px): ô chọn, ô nhập và nút trên thanh trên 40px; chip lọc tối đa 40px (chip "Chưa có người chấm" 36px); nút thường và nút chữ 32px; nút nhỏ trong thẻ 32px; nút tròn khi soạn chương trình 36px; nút trình nghe 24–40px. Không nút hay ô nhập nào cao quá 40px.

### 12.6 Hệ thống thiết kế

- Cổng B2B dùng lại `WSidebar`, `WButton`, `WEmptyData`, `WModal`, `WPagination`, `WBreadcrumb`, `WTag` (`apps/web/src/shared/components/ui`); trình học từ module `reader` qua package player.
- Component mới theo quy ước `W*`: bộ chọn không gian, banner chế độ truy cập, checklist thiết lập, wizard import, wizard giao học.
- CMS: nền `#F8FAFC`, card viền `#DDE6F0`, không gradient / glass / emoji; tiêu đề màn B2B dùng `Typography.Title` của antd (tránh lỗi font dự phòng của `antd/dist/reset.css`).
- Accessibility: dựa vào mặc định của antd (P6-2); không có yêu cầu riêng cho component tự làm.

### 12.7 Giao cho `/impeccable shape` quyết

- Bố cục Tổng quan HR, Tổng hợp CEO, Hôm nay (rủi ro lưới card KPI) (P4-1).
- Thứ tự thông tin và bố cục các màn B2B trong CMS (P7-3): Doanh nghiệp, Chi tiết DN (6 tab, gồm Cấu hình), Lời mời lỗi.
- Mockup hình ảnh mọi màn.

---

## 13. Thông báo, quan sát, bảo mật, phi chức năng

**Thông báo.** Dùng lại `application/notification` + `realtime/notification.gateway.ts` + `infrastructure/mail` + BullMQ; thêm loại B2B có `orgId`; B2C lọc `orgId IS NULL`. Thông báo B2B chỉ qua chuông trong cổng; email chỉ gửi lời mời (B40, người dùng 14/12). Chống gửi trùng khi retry (khoá theo sự kiện + người). Email chỉ chứa dữ liệu tối thiểu; mở chi tiết phải đăng nhập đúng không gian (B41).

**Quan sát (S8-1).**
- Log kỹ thuật kèm `orgId`, `userId`, `requestId`, kết quả; không ghi token, mật khẩu, nội dung bài nộp.
- Metric: 403 của guard theo DN; lời mời gửi / lỗi; thời gian + lỗi của job import, giao hàng loạt, export; lần chạy gần nhất của job theo lịch; số lần guard rơi về DB; heartbeat nhận / bị loại (trùng, ngoài khoảng); số người chạm trần 12 giờ / ngày.
- Cảnh báo: job theo lịch không chạy > 1 giờ; tỉ lệ lời mời lỗi > 5% / giờ; 403 tăng đột biến theo tài khoản / DN; guard rơi về DB. Kênh nhận do vận hành chốt.

**Bảo mật.**
- Cách ly dữ liệu ở mọi đường: API, tìm kiếm, tệp, export, job, cache, log (Doc §16).
- Rule Kong verify JWT cho `/b2b/*` (§6.4).
- Token mời lưu hash; nắm token mời là bằng chứng sở hữu đúng địa chỉ được mời, chỉ cho lời mời đó; email tài khoản phải trùng. Rủi ro người nhận tự chuyển tiếp link được chấp nhận (PO).
- Mã trao phiên ≥ 128 bit, `GETDEL`, gắn `state`, rate limit, phát cặp token mới.
- File import giới hạn trước khi parse; export escape công thức.
- Tệp bài nộp riêng tư, URL ký ngắn hạn. Mỗi lần HR / Manager / CEO xem bài nộp của người khác ghi nhật ký (người xem, thời điểm, bài) (U13).
- **Đo giờ học:** chỉ đo trong trang học của cổng B2B; người học thấy giờ học của chính mình; nêu rõ việc đo thời gian tương tác trong điều khoản sử dụng B2B (thuộc chính sách dữ liệu Q08).

**Phi chức năng.** Tải tham chiếu 50 DN × ≤ 2.000 thành viên; dashboard P95 < 3 giây; import 1.000 dòng < 2 phút — mục tiêu từ Doc, **chưa đo**, chờ Q09. Giao diện tiếng Việt, chuỗi tổ chức sẵn cho đa ngôn ngữ.

---

## 14. Kiểm thử và nghiệm thu

**Cách kiểm (R10):** core E2E headless theo mẫu `elearning-core-service/test/ebook-grant.e2e-spec.ts` (supertest, Postgres / Redis thật) cho logic; Playwright mới trong `elearning-fe` cho luồng trình duyệt; CMS 1 luồng Playwright + `node:test`; unit Jest cho hàm thuần. Kế hoạch chi tiết cho `/qa`: `~/.gstack/projects/thanhf-weup-elearning-working-space/thanhtruongtan-main-eng-review-test-plan-20261204-142030.md`.

**Giờ học (B38) — phải đạt trước khi phát hành chỉ số:** unit cho bộ cộng heartbeat: hai tab / hai thiết bị cùng lúc chỉ tính một lần; heartbeat cách > 30 giây chỉ cộng 30 giây; tab ẩn / không phát / không tương tác 60 giây → không cộng; trần 12 giờ / ngày đánh dấu `capped`; ngày tính theo Asia/Ho_Chi_Minh. E2E: tổng giờ học ở dashboard = tổng ở export.

**Hợp đồng hồi quy B2C (R11)** — không thay đổi có chủ đích cho B2C:
1. Phát / tua video, audio, đọc ebook như cũ (Playwright U15).
2. Adapter B2C gọi đúng `upsert-lesson-progress` / `mark-lesson-complete` (unit + E2E).
3. Adapter B2C không gọi `/b2b/*` (unit).
4. Thông báo B2C lọc `orgId IS NULL` (unit core).

| Mã | Kịch bản | Quy tắc / API | Test |
|---|---|---|---|
| U01 | Từ xác nhận ngoài hệ thống tới bàn giao trên CMS, không sửa DB | §10.4 | Playwright CMS |
| U02 | Import qua CMS và cổng, trùng, chạy lại | B10–B12, R9 | core E2E |
| U03 | Gói 100 chỗ, cấp 80 còn 20, đồng thời không vượt (từng gói, kể cả khi DN có nhiều gói); chuyển chỗ giữ lịch sử | R2, §7 | core E2E (2 transaction) |
| U04 | Người B2C nhận lời mời, vào đúng không gian | §5, `/invitations/*/accept` | Playwright |
| U05 | Cùng nội dung mua cá nhân + công ty cấp; thu hồi công ty giữ quyền cá nhân | C10 | core E2E |
| U06 | Giao nhóm / cá nhân, nhiều phòng ban, giao trùng, đổi hạn, gỡ một nguồn | B20–B24 | core E2E |
| U07 | Học tiếp giữa thiết bị / tab, công nhận kết quả cũ, học lại | R7, B28 | Playwright + unit |
| U08 | Quiz, bài nộp, Manager phản hồi | R8, B30–B33 | core E2E |
| U09 | Manager A không xem phòng B; DN A không truy cập DN B qua API / URL / file / export | §6 | core E2E + staging (Kong) |
| U10 | HR / Manager / CEO đúng phạm vi; dashboard = export; giờ học khớp giữa dashboard và export | R12, B35–B39 | core E2E |
| U11 | Hủy / hết hạn / tạm ngưng chặn đúng ngày kể cả phiên còn sống; gia hạn phục hồi; gói vượt chỗ khoá quyền học đúng ngày đầu tiên sau ân hạn hiệu lực (mặc định ngày thứ 31) và tự mở khi hết vượt; người còn gói khác vẫn học nội dung gói đó | §6.1–6.3, §7 | core E2E (biên ngày) |
| U12 | Nhắc hạn, phản hồi, job đúng người, không gửi trùng | §13 | core E2E |
| U13 | Thao tác nhạy cảm có người, thời gian, lý do; xem nhật ký đúng phạm vi | `audit-log` | core E2E |
| U14 | Sao lưu, khôi phục, rollback có biên bản; tải đạt mục tiêu | §13 | thủ công |
| U15 | Hành trình B2C chính không đổi | R11 | Playwright |
| U16 | HR / Manager / Learner / CEO hoàn thành tác vụ; UAT | §12 | thủ công (web); mobile ở phase 2 |
| U17 | Cấu hình ngưỡng: DN không ghi đè dùng đúng mặc định hệ thống; ghi đè DN thắng mặc định; về mặc định thì dùng lại mặc định; giảm ân hạn khoá đúng các gói đã quá mốc mới (xem trước = thực tế); lời mời đã gửi giữ hạn cũ; tăng ngưỡng nghe/xem không làm hoàn thành lùi; đổi mốc nhắc không gửi trùng; `SETTING_INVALID` không lưu khoá nào; HR đổi được đúng 5 khoá, không đổi được khoá WeUp; CMS không ghi được khoá của HR; mỗi lần đổi có nhật ký | B43, §9.2 | core unit + Playwright cổng, CMS |
| U18 | Học theo thứ tự: từng dòng bảng §9.3; gọi thẳng API vào mục / bài khoá bị chặn; mục đã bắt đầu không khoá lại; đợt giao cũ không bị khoá | B19, §9.3 | core unit + Playwright |
| U19 | Nhập quiz từ Excel: file mẫu, dòng lỗi, thiếu cột, quá 200 câu, file nén độc hại, ô `10%`; thêm vào sau và thay toàn bộ | B30, §9.4 | core unit + Playwright |

---

## 15. Phát hành và thứ tự triển khai

Không có mốc thời gian trong file này. Thứ tự phụ thuộc:

| Bước | Module | Phụ thuộc |
|---|---|---|
| S1 | Rule Kong `/b2b/*` | — |
| S2 | core `b2b-org` (bảng, guard, `/me/spaces`, lời mời, import, mã lỗi, `b2b_settings` + `resolveSetting` với giá trị mặc định §9.2) | — |
| S3 | auth handoff | — |
| S4 | core `b2b-learning` + `b2b-assessment` | S2 |
| S5 | core `b2b-reporting` | S4 |
| S6 | `elearning-fe/packages/player` + adapter B2C (hợp đồng R11) | — |
| S7 | `apps/web`: popup, `/api/b2b/handoff`, trang `dang-nhap-doanh-nghiep` | S2, S3 |
| S8 | `apps/workspace` | S2, S3, S6 |
| S9 | CMS B2B (gồm tab Cấu hình theo DN) | S2 |

Các bước dùng ngưỡng (S2 lời mời, S4 hoàn thành, S5 báo cáo, job nhắc) đọc qua `resolveSetting` ngay từ đầu; mặc định là hằng `B2B_SETTING_DEFAULTS` theo §9.2.

Làn song song: A = S2 → S4 → S5 (core, tuần tự vì chung `app.module.ts` và `schemas/index.ts`); B = S3; C = S6; D = S9 sau S2; E = S7 → S8 sau S2, S3, S6. S1 trước staging.

**Phát hành:** một đợt, không feature flag (D8 — rủi ro chạm B2C được chấp nhận). Migration chỉ thêm bảng mới (gồm `org_package_seats`, `b2b_learning_time_daily`) và cột `org_id` nullable cho `notifications`; đợt 30/12 thêm 3 cột boolean mặc định false và cho phép null ở `b2b_settings.contract_ref`, `reason` (`20261230151807_b2b_hr_settings_sequential_learning.sql`), chạy trước khi deploy core. Kiểm tra sau phát hành: tỉ lệ đăng nhập B2C, lỗi refresh token, lỗi phát nội dung trong 1 giờ đầu. Rollback: `apps/web` về bản trước package player; core / auth về bản trước (bảng B2B mới không ảnh hưởng B2C).

---

## 16. Phase 2 — Mobile

- Cùng API §10; mobile không dùng cookie nên giữ ngữ cảnh DN qua `orgId` trong đường dẫn API; chuyển không gian ngay trong app (Doc §15).
- Bổ sung: push notification (C14); heartbeat giờ học theo cùng quy tắc B38 (khi app ở foreground và đang phát / có tương tác); điều hướng và thao tác tệp / Excel cho điện thoại; thiết bị và kênh phân phối app (Q01 mobile — mở).
- Phải xử lý trước khi làm lời mời trên mobile: người đăng nhập Apple với email ẩn không khớp email được mời (`TODOS.md` P2).

---

## 17. Decision log

**Chốt** = đã quyết trong các phiên 04/12/2026. **Mặc định** = chờ PO / Trưởng IT duyệt. **Mở** = cần người có thẩm quyền. **Loại** = ngoài phạm vi.

| ID | Quyết định | Trạng thái |
|---|---|---|
| C1 | Web phase 1, Mobile phase 2 trên cùng API (điều chỉnh so với Doc §15/§21/U16) | Chốt |
| C2 | Nhận diện DN qua membership sau đăng nhập; bỏ subdomain / white-label | Chốt |
| C3 / Q01 (web) | Hostname `business.weupbook.com` (staging `stg-business.weupbook.com`), một domain cho cả người dùng `.com` và `.vn`; bỏ mô hình subdomain / `MAIN_DOMAIN` cũ của workspace | Chốt (người dùng 08/12, thay `b2b.weupbook.com`) |
| C3b / R1 | Phiên B2B riêng, host-only, tên cookie `b2b_*`; mã trao phiên cho cả `.com` và `.vn`; ghi nhớ web gốc ở `b2b_home` | Chốt |
| C4 / Q02 | Một người có thể thuộc nhiều DN | Chốt |
| C5 / Q11 | Core sở hữu DN / membership | Chốt |
| C6 | Ngữ cảnh DN trong URL | Chốt |
| C7 / Q06 | Không tính tiến độ cũ mặc định; HR bật, người học tự xác nhận | Chốt |
| C8 / Q05 (người nhận) | Snapshot + danh sách "chưa được giao"; cờ tự giao dời sau pilot | Chốt |
| C9 / Q03 (chỗ) | Lời mời + tạm ngưng giữ chỗ; lời mời 14 ngày (mặc định, §9.2) | Chốt |
| C10 | Quyền và tiến độ B2B tách khỏi B2C | Chốt |
| C11 | Quiz, bài nộp là module mới | Chốt |
| C12 | **Hiển thị giờ học thực tế**, đo bằng heartbeat có kiểm soát (B38) | Chốt (PO 04/12) |
| C13 / Q12 | Lịch, ngân sách | Loại |
| C14 | Chuông thông báo trong cổng (phase Web poll 60 giây + trang Thông báo; realtime sau, người dùng 14/12); email chỉ cho lời mời, không email nhắc / thông báo (tránh spam); không web push; push mobile ở phase 2 | Chốt (PO 04/12, sửa 14/12) |
| Q03 (gói) | **Nhiều gói cùng hiệu lực; mỗi gói có nhóm người riêng** (chỗ theo gói, quyền học theo gói giữ chỗ); hủy / gia hạn theo ngày hiệu lực | Chốt (PO 04/12) |
| Q04 | Gỡ nội dung: chặn học tiếp (nếu không còn ở gói khác của người đó), giữ tiến độ, loại khỏi mẫu số. Nghĩa vụ giao qua chương trình có chứa nội dung bị gỡ cũng ngừng (`discontinued`) cả nghĩa vụ | Chốt (PO 04/12; phần chương trình PO 14/12) |
| Sửa kết quả chấm | HR sửa mọi kết quả trong DN, Manager sửa trong phòng ban mình; nghĩa vụ đã hoàn thành không lùi (B33) | Chốt (người dùng 14/12) |
| Gửi lời mời sau bàn giao | DN `ok`: HR import / thêm người → gửi lời mời ngay khi xác nhận (B12) | Chốt (người dùng 14/12) |
| Soạn chương trình khi gói chưa hiệu lực | Chỉ dùng nội dung của gói đang hiệu lực (§6.3), kể cả khi DN đang thiết lập; HR chờ gói tới ngày mới soạn được | Chốt (người dùng 14/12) |
| Quiz / bài thực hành khi giao nội dung lẻ | Cho phép kèm quiz và / hoặc bài thực hành khi giao một nội dung lẻ (§10.3 `assignment-batches`) | Chốt (người dùng 14/12) |
| Ai soạn quiz | HR soạn bộ câu hỏi của DN trên cổng (khu Chương trình); quiz thuộc riêng DN; không có màn soạn quiz trên CMS | Chốt (người dùng 14/12) |
| Chấm bài nộp | Chưa đạt / Cần làm lại bắt buộc nhận xét; chỉ Cần làm lại cho nộp lại (B33) | Chốt (người dùng 14/12) |
| Mốc trễ hạn | Theo lúc người học làm xong: thời điểm muộn nhất trong các mục bắt buộc — lúc xong nội dung, lúc nộp lần bài được chấm Đạt, lúc nộp lần quiz đạt (hết giờ → hạn làm bài); không theo lúc chấm / lúc job chốt. Lưu ở `obligations.completed_at`, `is_late = completed_at > due_at`, báo cáo "đúng hạn" dùng cùng mốc (B33) | Chốt (người dùng 15/12) |
| Kênh nhắc và thông báo | Chỉ chuông trong cổng; không email nhắc / thông báo (tránh spam); email chỉ cho lời mời (B40, C14) | Chốt (người dùng 14/12) |
| Ai xem / tải file xuất | Mọi người có `report.export` của DN; giữ 7 ngày, link 10 phút (B39) | Chốt (người dùng 14/12) |
| Trần export | Vẫn xuất, đánh dấu bị cắt + cảnh báo trong tệp | Chốt (người dùng 15/12) |
| Khoảng hợp lệ ô quiz | Điểm đạt 0–100 (mặc định 80), số lần 1–10 (3), số câu 1–số câu của bộ (15), thời gian 1–180 phút (20) (§9.2 nhóm B) | Chốt (người dùng 14/12) |
| Gửi lại lời mời khi từng giữ nhiều gói | 1 gói: tự gắn lại chỗ; ≥ 2 gói: HR gắn tay sau khi nhận lời mời (B12) | Chốt (người dùng 14/12) |
| Sửa mã / slug DN | Chỉ khi `pending_setup`; khoá sau bàn giao (B01) | Chốt (người dùng 14/12) |
| Người đã rời trong báo cáo | Mặc định không gồm; bật lọc mới tính (B36) | Chốt (người dùng 14/12) |
| Ảnh bìa nội dung trên cổng | Ảnh bìa thật; thiếu ảnh dùng ô màu + biểu tượng (§12.1) | Chốt (người dùng 14/12) |
| Kỳ báo cáo tháng hiện tại | Giữ: chỉ tính nhiệm vụ có hạn từ đầu tháng tới hôm nay; nhãn kỳ ghi rõ, trạng thái rỗng gợi ý "Từ trước tới nay" | Chốt (người dùng 18/12) |
| Chuông khi nhận lời mời | Người được giao học khi còn "được mời" nhận 1 chuông tóm tắt "Bạn có N nhiệm vụ được giao" lúc nhận lời mời (B40) | Chốt (người dùng 18/12) |
| Bàn giao khi chưa import | Cho phép; import ban đầu là tuỳ chọn; có hộp xác nhận trước khi bàn giao (B01) | Chốt (người dùng 18/12) |
| "Người chưa có gói" | Chỉ đếm người có vai Nhân viên; trạng thái thành viên đang hoạt động hiển thị "Đang hoạt động" | Chốt (người dùng 18/12) |
| Xác nhận lưu trữ DN | Phải gõ đúng "Xác nhận lưu trữ doanh nghiệp {tên DN}" mới bật nút Lưu trữ (CMS) | Chốt (người dùng 18/12) |
| Khôi phục DN đã lưu trữ | CMS có nút "Khôi phục doanh nghiệp", phải gõ đúng "Xác nhận khôi phục doanh nghiệp {tên DN}". DN về `active` nếu đã bàn giao trước khi lưu trữ, về `pending_setup` nếu chưa. API đổi trạng thái chặn mọi cặp ngoài máy trạng thái §8 (409 `ORG_STATUS_TRANSITION_INVALID`); kích hoạt chỉ qua bàn giao | Chốt (người dùng 21/12) |
| Lời mời lặp cùng email trong 1 DN | Không tạo lời mời mới; gửi lại lời mời cũ (token, hạn mới) | Chốt (QA 18/12) |
| Lời mời chờ trong popup không gian | Không có nút "Xem lời mời"; người được mời mở link trong email (link chứng minh họ giữ hộp thư) | Chốt (người dùng 23/12, QA #4) |
| Huỷ gói | Mã xác nhận ngoài hệ thống là bắt buộc, cùng với lý do | Chốt (người dùng 23/12, QA #174) |
| Nhãn "Chưa có gói" ở Nhân sự | Chỉ hiện với người có vai Nhân viên, khớp bộ lọc; vai khác không có gói hiện "—" | Chốt (người dùng 23/12, QA #93) |
| Số bài chờ chấm ở Tổng quan HR | Chỉ đếm bài HR đó chấm được: người thuộc phòng ban mình quản lý hoặc chưa có Manager, trừ bài của chính mình | Chốt (người dùng 24/12, QA #88) |
| Cỡ nút, ô nhập trên điện thoại | Theo từng loại, tối đa 40px (§12.5); bỏ mức tối thiểu 44px | Chốt (người dùng 24/12, QA #189) |
| Bài Manager đã chấm khi thôi quản lý phòng ban | Không còn thấy trong "Bài đã chấm", khớp quyền mở bài nộp | Chốt (người dùng 24/12, QA #80.2) |
| Lượt xem bài nộp của người khác | Hiện trong nhật ký DN trên CMS, nguồn HR: "Xem bài nộp — {bài} · của {người}" | Chốt (người dùng 24/12, QA #85, #141) |
| Tiến độ ở Nhóm của tôi | Tính mọi nhiệm vụ của người đó trong phạm vi, không theo bộ lọc phòng ban | Chốt (người dùng 24/12, QA #85.1) |
| Giờ học theo phòng ban | Theo phòng ban hiện tại, gồm cả tự học, có dòng "Chưa thuộc phòng ban"; danh sách từng người chỉ tính giờ của nhiệm vụ. Ghi chú dưới bảng nêu rõ khác biệt | Chốt (người dùng 24/12, QA #145.2, #145.3) |
| Khoá học mở lại khi bài gần nhất đã xong | Mở bài chưa xong kế tiếp | Chốt (người dùng 24/12, QA #47) |
| Gói đã huỷ / hết hạn ở Tổng quan | Vẫn hiện, số "Còn lại" là "—" | Chốt (người dùng 24/12, QA #92.1) |
| Hôm nay khi không còn chỗ trong gói | Không mời học: chỉ còn "Xem nhiệm vụ", nội dung tự chọn ghi "Chưa học được" | Chốt (người dùng 24/12, QA #31.1) |
| Nút sau khi nhận lời mời | Mang tên màn đầu theo vai trò (§12.2): "Vào trang Tổng hợp", "Vào trang Hôm nay"… | Chốt (người dùng 24/12, QA #145.1) |
| Đăng nhập lại vào cổng | Luôn về đúng trang định mở, kể cả từ màn phiên hết hạn, trang lỗi trao phiên và nút "Quay lại WeUp for Business" trên web | Chốt (QA 24/12 #8) |
| Link trong email mời / BCC | Giữ nguyên cấu hình gửi mail (click-tracking, BCC tới support); không sửa `MailjetService` | Chốt (người dùng 18/12) |
| Logo SVG | Nhận SVG sạch; từ chối SVG có script / link ngoài (§10.4) | Chốt (người dùng 14/12) |
| Chuông thông báo | Bảng thả xuống + trang Thông báo `thong-bao`; poll 60 giây ở phase Web, realtime sau (B40, C14) | Chốt (người dùng 14/12) |
| Lịch job nhắc | 08:00 / 08:30 giờ VN, thứ 2–thứ 6; mốc cuối tuần dồn sang thứ 2 (§6) | Chốt (người dùng 14/12) |
| Nhịp job lời mời hết hạn | 15 phút; link hết hạn vẫn bị chặn ngay lúc bấm (server kiểm `expires_at`) | Chốt (người dùng 14/12) |
| Lịch sử import ở cổng HR | HR thấy người tạo mỗi lần import, kể cả tên nhân viên WeUp khi import ban đầu từ CMS; không che | Chốt (PO 14/12) |
| Q05 (khoá) | ~~Thứ tự khuyến nghị, không khoá tuần tự (PO 04/12)~~ → HR bật được khoá theo mục và theo bài, mặc định tắt (§9.3) | Thay (người dùng 30/12) |
| Mở khoá sau bài thực hành | Nộp bài là mở mục sau, không chờ chấm | Chốt (người dùng 30/12) |
| Mở khoá sau quiz hết lượt | Mở mục sau, giữ kết quả chưa đạt; chương trình vẫn không hoàn thành | Chốt (người dùng 30/12) |
| Kho học khi chương trình bật học theo thứ tự | Vẫn mở được, không tính vào lộ trình | Chốt (người dùng 30/12) |
| HR tự cấu hình (B43) | 5 khoá về hoàn thành học, nhắc học, chấm bài chuyển cho HR; CMS chỉ xem. 4 khoá về gói và lời mời giữ ở WeUp | Chốt (người dùng 30/12, thay phần "HR không chỉnh" của 08/12) |
| Nhập quiz từ Excel | Mỗi file là câu hỏi của một quiz; thông số quiz vẫn đặt trong chương trình (§9.4) | Chốt (người dùng 30/12) |
| Trình học theo loại | Khoá học (6 dạng bài), ebook, sách nói, podcast mỗi loại một trình học; podcast giữ một bản ghi | Chốt (07/12) |
| Hoàn thành theo loại | Bảng §9.1; hoàn thành bằng tay lưu nguồn `manual` | Chốt (07/12) |
| Tính năng kế thừa web cá nhân | Có: ghi chú + highlight ebook (riêng tư), thanh nghe thu nhỏ. Không: AI Studio, ebook nhiều ngôn ngữ | Chốt (07/12) |
| Cấu hình ngưỡng (B43, §9.2) | 9 tham số (ngưỡng nghe/xem, mốc nhắc, ân hạn vượt chỗ, hạn lời mời): mặc định cố định trong hệ thống (đúng giá trị PO đã chốt), CMS chỉ có tab ghi đè theo DN, không có màn sửa mặc định; giờ học, giới hạn import, quiz giữ như cũ | Chốt (PO 08/12 cho ghi đè ân hạn và hạn lời mời theo DN; người dùng 08/12 bỏ cấu hình chung) |
| Công thức tỉ lệ (§9.2 nhóm D) | Đúng hạn = nghĩa vụ hoàn thành trước hoặc đúng hạn / nghĩa vụ hợp lệ đã tới hạn; kích hoạt = `active` / (`active` + `invited` còn hạn), theo gói và toàn DN | Chốt (PO 08/12) |
| Tệp bài nộp (B31) | pdf, docx, xlsx, pptx, png, jpg; ≤ 20 MB / tệp; ≤ 5 tệp | Chốt (PO 08/12) |
| Giao diện audio | Chọn "Dòng thời gian cả cuốn" (V2 trong 4 phương án so sánh): một bảng điều khiển audio dùng chung cho sách nói, podcast audio, bài audio, thanh thu nhỏ | Chốt (người dùng 07/12) |
| Q07 | Điểm cao nhất; cấu hình theo quiz; HR chấm thay | Chốt (PO 04/12) |
| Q08 (phạm vi xem) | CEO xem báo cáo và **bài nộp từng người** (chỉ đọc, ghi nhật ký); Support không xem dữ liệu cá nhân | Chốt (PO 04/12) |
| Q08 (dữ liệu) | Chính sách giữ / xoá / xuất trả dữ liệu | Mở — PO |
| Q09 | Quy mô pilot, bộ dữ liệu tải, ngưỡng chất lượng | Mở — PO + Trưởng IT |
| Q10 | Ai bàn giao nội dung, danh sách; ai UAT | Mở — PO |
| Q01 (mobile) | Thiết bị, kênh phân phối app | Mở — Trưởng IT (phase 2) |
| Vận hành | Import ≤ 1.000 dòng; nhắc 7 / 1 ngày, quá hạn ≤ 1 lần / tuần; hợp đồng 30 / 7 ngày; giờ VN (các mốc nhắc thành giá trị mặc định cấu hình được, §9.2) | Chốt (PO 04/12) |
| Vượt chỗ | Theo gói; tối đa **30 ngày** (giá trị mặc định của ân hạn, §9.2), nhắc trước 7 / 1 ngày; quá hạn → gói ngừng cấp quyền học tới khi hết vượt; không tự thu hồi | Chốt (PO 04/12) |
| Sở hữu email | Nắm token mời = bằng chứng cho đúng địa chỉ; email phải trùng | Chốt (PO 04/12) |
| Xác thực JWT B2B | Rule Kong cho mọi method `/b2b/*` | Chốt (điều kiện trước pilot) |
| S1-1 | Thông báo dùng lại module có sẵn + `orgId` | Chốt |
| S1-2 | Redis lỗi → DB; DB lỗi → 503 | Chốt |
| S3-1 | Escape công thức khi export | Chốt |
| S8-1 | Bộ quan sát tối thiểu | Chốt |
| S9-1 / D8 | Một đợt phát hành, không flag | Chốt (rủi ro chấp nhận) |
| CEO-2 | Dời cờ tự giao | Chốt |
| CEO-3 | Giữ mã trao phiên `.vn` | Chốt |
| Eng D1 | Core 4 domain B2B | Chốt |
| R2 | Cấp chỗ: khoá dòng DN + đếm | Chốt |
| R3 | API CMS `/admin/b2b/*` | Chốt |
| R4 | Bảng `org_invitations`, token hash | Chốt |
| R5 | `allowedActions` từ server | Chốt |
| R6 | `B2BException` + 16 mã lỗi (thêm `NO_ACTIVE_SEAT` sau Q03, `SETTING_INVALID` sau B43) | Chốt |
| R7 | Gộp tiến độ đơn điệu | Chốt |
| R8 | Hạn quiz ở server, autosave | Chốt |
| R9 | Giới hạn file import, parse trong job | Chốt |
| R10 | Core E2E headless + Playwright | Chốt |
| R11 | Hợp đồng hồi quy B2C | Chốt |
| R12 | Báo cáo truy vấn trực tiếp + index | Chốt |
| P1-1 | Một sidebar lọc theo quyền | Chốt |
| P1-2 | Màn đầu theo vai trò cao nhất | Chốt |
| P2-1 | Bảng trạng thái 14 màn | Chốt |
| P3-1 | Checklist thiết lập HR | Chốt |
| P4-1 | Bố cục dashboard → Impeccable | Chốt (giao Impeccable) |
| P5-1 | CMS dùng `Typography.Title` | Chốt |
| P6-1 | Học mobile-first, quản trị desktop-first | Chốt |
| P6-2 | Accessibility: mặc định antd | Chốt |
| P7-1 | Logo DN 24px | Chốt |
| P7-2 | HR có Chờ chấm, lọc "Chưa có người chấm" | Chốt |
| P7-3 | Màn CMS → Impeccable | Chốt (giao Impeccable) |

---

## 18. Còn mở và TODO

**Cần PO / Trưởng IT:** trả lời Q08 (chính sách dữ liệu, gồm thông báo việc đo giờ học), Q09, Q10; xác nhận cấu hình Kong thật và kênh nhận cảnh báo; Trưởng IT xác nhận tham số đo giờ học (heartbeat 30 giây, ngưỡng không tương tác 60 giây, trần 12 giờ / ngày) trước khi phát hành chỉ số.

**§9.2:** đã chốt hết (ghi đè theo DN, công thức tỉ lệ, giới hạn tệp bài nộp PO 08/12; khoảng hợp lệ các ô quiz người dùng 14/12).

**`TODOS.md`:**
- P1 — JWT giả trên GET B2C ngoài `/admin*` (việc riêng, ngoài B2B).
- P2 — Lời mời cho người dùng Apple Sign In ẩn email (phase 2).
- P3 — Cờ tự giao nhiệm vụ cho người mới vào phòng ban (sau pilot).

**Bước tiếp theo:** đã có prototype HTML cho mọi màn §12 (`docs/14-b2b/design/`, các mục §12.7 đã quyết trong prototype). Trạng thái và việc cần làm tiếp: `docs/14-b2b/HANDOFF.md`.
