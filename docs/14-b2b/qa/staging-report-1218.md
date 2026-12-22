# QA staging B2B — 18/12/2026

**Đối tượng:** cổng `stg-business.weupbook.com`, web `staging.weupbook.com`, CMS `staging.cms.weupbook.com`, API `staging.api.weupbook.com`.
**Cách chạy:** Browser MCP trên Chrome của người dùng; người dùng tự đăng nhập.
**Dữ liệu:** Doanh Nghiệp ABC (`/o/d`).
**Tài khoản:**
- TK1 `truongtanthanh.weup@gmail.com`: HR + Manager phòng QA.
- TK2 `21020095@vnu.edu.vn`: người học + CEO, phòng QA.

**Mức kết quả:**
- **Đạt**: đúng như mong đợi.
- **Lệch**: chức năng đúng, nhưng giao diện / câu chữ / hành vi khác mong đợi.
- **Lỗi**: chức năng sai.
- **Không dựng được**: không tạo được điều kiện để kiểm.

## Trạng thái sửa (18/12)
Đã sửa và gộp ở local, chờ push + deploy staging để chạy lại:
- core `feat/b2b` `80f501bf`: lỗi 1, 4 (tên nội dung CMS), 5, 9, 11, 12, 13, 15; bàn giao 0 import; "người chưa có gói"; nhật ký tên nội dung.
- FE `feat/b2b-lms` `1f3f2b82`: lỗi 3, 6, 7, 8 và các lệch câu chữ, a11y, nút lưu quiz.
- CMS `feat/b2b` `f804344`: 4 lỗi người dùng báo, hộp xác nhận bàn giao, URL cổng theo môi trường.

Ngoài code: lỗi 2 (CORS `hls-key` ở gateway), dữ liệu ebook trên bucket staging, webhook Mailjet, hiệu năng staging.

## Tóm tắt

**Phạm vi đã chạy:**
- CMS: import, bàn giao, các tab, Lời mời lỗi.
- Lối vào từ web: email mời, popup, `/invite`, trao phiên, đổi tài khoản.
- HR: phòng ban, nhân sự, import, quiz, chương trình, giao học, báo cáo, xuất file.
- Người học: Hôm nay, lộ trình, trình học, kho học, nộp bài, thông báo.
- CEO: Tổng hợp.
- Manager: thông báo bài nộp, chấm "Cần làm lại", nhóm, hồ sơ.

**Chưa chạy / không dựng được:**
- Mọi luồng quiz phía người học: bị chặn bởi lỗi P-HR-QZ2.
- Giờ học, tiến độ và tiếp tục từ vị trí cũ: media không phát / không tải được, xem P-L3, P-L6.
- Nộp lại → Đạt → nhiệm vụ hoàn thành và mốc trễ hạn: cần đổi tài khoản thêm 2 lần.
- Giao diện 390px: Browser MCP không đổi kích thước cửa sổ; đã có E2E Playwright phủ phần này.

### Lỗi theo mức nặng

| # | Mức | Mã | Lỗi | Repo nghi ngờ |
|---|---|---|---|---|
| 1 | Nặng | P-HR-QZ2 | Danh sách quiz trả `questionCount: 0` nên không thêm được quiz vào chương trình / đợt giao (409 `QUIZ_HAS_NO_QUESTIONS`). Chặn toàn bộ tính năng quiz | core (`b2b-quiz-bank.adapter.ts` `listInOrg`) |
| 2 | Nặng | P-L3 | Video / podcast HLS không phát: khoá giải mã trỏ về `api.weupbook.com`, CORS chặn origin cổng. Cần kiểm cả production (`business.weupbook.com`) và quyền gọi `hls-key` của người học B2B | hạ tầng / core (CORS, `hls-key`) |
| 3 | Nặng | P-L4 | Trình học crash (`removeChild`) sau khi player lỗi | FE `@elearning/player` |
| 4 | Cao | C-CNT | CMS tab Nội dung gói hiện UUID thay vì tên | CMS / core (API nội dung gói) |
| 5 | Cao | P-L10 | Người được mời + giao cùng lúc không bao giờ nhận chuông giao học | core (B40) |
| 6 | Trung bình | P-L5 | Mô tả nội dung hiện HTML thô trong trình học | FE workspace |
| 7 | Trung bình | P-L9 | Phiên hết hạn: lần tải đầu báo lỗi, "Thử lại" mới được | FE workspace (refresh phía server) |
| 8 | Trung bình | W-INV2 | "Đăng xuất và đăng nhập email được mời" đăng xuất cả web và đưa về trang chủ, không mở form đăng nhập | FE workspace / web |
| 9 | Trung bình (không sửa, người dùng 18/12) | W-MAIL | Link mời đi qua click-tracking Mailjet (token lộ qua bên thứ ba) | core (mailer: tắt TrackClicks) |
| 10 | Trung bình | P-HR-RPT1 | Báo cáo kỳ tháng hiện tại lọc hạn ≤ hôm nay, nên vừa giao xong báo cáo tháng trống | core / FE (cần chốt định nghĩa) |
| 11 | Trung bình | P-C1 | Số "người" theo phòng ban không thống nhất (2 so với 1) giữa bảng và phần xem chi tiết / báo cáo HR | core báo cáo |
| 12 | Trung bình | W-POP2 | Popup TK1 hiện 2 lời mời đang chờ của cùng DN QA-A (hạn khác nhau) | core (lời mời trùng) |
| 13 | Thấp | C-OVR | Cờ "Vượt chỗ" sai ở danh sách DN (QA-A 2/2) | core |
| 14 | Thấp | C-HO1 | Bàn giao không có hộp xác nhận; bắt buộc import ≥ 1 người mới bàn giao được | CMS / core |
| 15 | Thấp | P-HR-EXP | File xuất để giá trị trạng thái kỹ thuật chưa dịch | core export |
| 16 | Thấp | khác | Nhiều lệch câu chữ / hiển thị nhỏ (xem bảng chi tiết): "lúc… lúc", "Tiếp tục" cho nhiệm vụ chưa học, "1 nhiệm vụ đang mở", HR không học vẫn hiện "Đang học", nút "Chọn" thiếu tên a11y, trùng tên nội dung, slug hiện domain production, ngày bắt đầu gói lệch, nhật ký CMS không có thao tác HR, PATCH / import / giao học chậm 3–25 giây | — |

**Dữ liệu staging cần dọn hoặc bổ sung (không phải lỗi code):**
- Ebook PDF 404 trên bucket staging.
- Webhook Mailjet có vẻ chưa cấu hình: 2 mail `@example.com` chưa bị đánh lỗi.

## Bảng chi tiết

## Dữ liệu đã dựng
- CMS:
  - import 1 dòng (TK2, `learner,executive`) qua tab "Import ban đầu";
  - bàn giao ABC, chỉ gửi 1 lời mời tới TK2.
- Cổng (TK1):
  - phòng ban QA; TK1 thêm vai Manager và phòng QA; TK1 là Manager phòng QA; TK2 thuộc phòng QA;
  - import `qa-errors.csv`: thêm 2 người `@example.com`;
  - quiz "QA Quiz an toàn lao động" 2 câu;
  - chương trình "QA Chương trình an toàn" v1 (podcast + ebook + bài thực hành), giao phòng QA, hạn 7 ngày;
  - đợt nội dung lẻ "Khóa Học Quản trị nhân sự" kèm bài thực hành, hạn 30 ngày;
  - 1 lần xuất xlsx.

## Kết quả (đang cập nhật)

| Mã | Ca | Kết quả | Ghi chú |
|---|---|---|---|
| C-IMP1 | CMS import ban đầu 1 dòng | Đạt | Xem trước, xác nhận, lịch sử, nhật ký |
| C-HO1 | CMS bàn giao | Đạt / Lệch | Bàn giao chạy ngay khi bấm, **không có hộp xác nhận**. Bắt buộc phải import ít nhất 1 người mới bàn giao được (DN chưa import thì kẹt) |
| C-INFO | CMS chi tiết DN | Lệch | Dòng "Mã / slug" hiện `business.weupbook.com/o/d` trên staging (đúng ra `stg-business…`). ~~Gói hiện "từ 17/12/2026" lệch ngày~~: **không phải lỗi**. DB lưu UTC `2026-12-16 17:00` = 00:00 ngày 17/12 giờ VN; lúc QA đọc bằng `pg` của Node bị hiểu nhầm thành giờ máy |
| P-HR-OV | Tổng quan HR | Đạt / Lệch | Số liệu đúng. 2 HR (không có vai người học) bị tính vào "Người chưa có gói" |
| P-HR-DEPT | Phòng ban: tạo, phân công Manager | Đạt | Chỉ chọn được người có vai Manager (đúng) |
| P-HR-MEM | Nhân sự: đổi vai trò / phòng ban | Đạt / Lệch | Có hộp xác nhận đổi vai trò. PATCH member mất 3–4 giây. HR không học vẫn hiện trạng thái "Đang học" |
| P-HR-INV | Tab Lời mời | Đạt | Trạng thái gửi, hạn link đúng |
| P-HR-IMP1 | Import `qa-fake.xlsx` | Đạt | 422 `IMPORT_FILE_INVALID` (`reason: empty`), câu chung |
| P-HR-IMP2 | Import `qa-big.csv` 2,1 MB | Đạt | Chặn ngay ở trình duyệt |
| P-HR-IMP3 | Import `qa-1001.csv` | Đạt | 422, câu "hơn 1.000 dòng" |
| P-HR-IMP4 | Import `qa-errors.csv` | Đạt / Lệch | Đủ lý do lỗi theo dòng, thêm 2 người. Job 2 dòng mất 10–25 giây |
| P-HR-QZ1 | Tạo quiz | Đạt / Lệch | Kiểm hợp lệ đúng. Nút "Tạo quiz" ở đầu trang bị header dính che khi cuộn xuống |
| **P-HR-QZ2** | **Thêm quiz vào chương trình** | **Lỗi (nặng)** | Quiz 2 câu hiện "chưa có câu hỏi", bị khoá chọn. API list trả `questionCount: 0`; PATCH chương trình có quiz → 409 `QUIZ_HAS_NO_QUESTIONS`. Nguyên nhân: subquery đếm trong `b2b-quiz-bank.adapter.ts` `listInOrg` (Drizzle bỏ tiền tố bảng khi query một bảng → `id` bị hiểu là `b2b_quiz_questions.id`). **Chặn mọi luồng quiz** |
| P-HR-PRG | Soạn chương trình (nội dung + bài thực hành), phát hành | Đạt / Lệch | Câu "Đã phát hành phiên bản 1 lúc 18/12 lúc 09:23" lặp chữ "lúc". Kho nội dung có 2 cặp trùng tên (hai mục "20 câu chuyện…" và hai mục "6 Mô hình kinh doanh…", đều nhãn Sách nói) |
| P-HR-ASG1 | Giao chương trình theo phòng ban | Đạt | Xem trước nêu đúng người bị bỏ qua (TK1 không có gói) |
| P-HR-ASG2 | Giao trùng | Đạt | TK2 bị bỏ qua với lý do trùng |
| P-HR-ASG3 | Giao nội dung lẻ kèm bài thực hành | Đạt / Lệch | Job tạo nhiệm vụ cho 1 người > 8 giây. Các nút "Chọn" trong kho nội dung không có tên riêng (a11y) |
| P-HR-RPT1 | Báo cáo kỳ "Tháng 12 (đến 18/12)" | Lệch (cần xác nhận) | Hai nhiệm vụ hạn 25/12 và 17/01 không hiện. Kỳ hiện tại lọc theo hạn ≤ hôm nay, nên vừa giao xong thì báo cáo tháng trống |
| P-HR-RPT2 | Báo cáo "Từ trước tới nay" | Đạt | Số liệu khớp (2 nhiệm vụ, kích hoạt 2/5) |
| **C-CNT** | **CMS tab Nội dung gói** | **Lỗi** | Cột "Nội dung" hiện UUID thay vì tên (C6 đã làm hiện tên nội dung). Cột "Đang có trong nhiệm vụ" đúng |
| C-PKG | CMS tab Gói | Đạt / Lệch | 3/100, hiệu lực "17/12/2026 – 15/07/2027" (xem ghi chú ngày bắt đầu ở C-INFO) |
| C-SET | CMS Cấu hình theo DN | Đạt | 9 khoá nhóm A, mặc định đúng §9.2 |
| C-LOG | CMS Nhật ký | Lệch (cần xác nhận) | Chỉ có thao tác trên CMS. Thao tác của HR trên cổng (tạo phòng ban, đổi vai trò, import, chương trình, giao học) không xuất hiện. Dòng "Thêm nội dung vào gói" không nêu tên nội dung |
| C-FAIL | CMS Lời mời lỗi | Đạt / cần xác nhận | 0 lời mời lỗi. 2 lời mời tới `@example.com` (không gửi được) chưa bị đánh lỗi: có thể webhook Mailjet chưa cấu hình trên staging |
| C-OVR | Cờ "Vượt chỗ" ở danh sách DN | Lỗi (nhẹ) | QA-A bị gắn "Vượt chỗ", nhưng gói hiệu lực "Gói QA 1" dùng 2/2 (không vượt). "Gói QA 2" đã huỷ vẫn giữ 1/5 chỗ. Có thể `over_allocated_since` cũ chưa được xoá, hoặc tính cả gói đã huỷ |
| C-IMP2 | CMS import: file hơn 1.000 dòng, file > 2 MB | Đạt | "File vượt quá 1.000 dòng cho 1 lần import"; "File vượt quá 2 MB" (chỉ hiện khoảng 3 giây) |
| C-RBAC | Console CMS | Lệch | `GET staging.api.weupbook.com/api/v1/auth/rbac/roles` → 401 khi mở chi tiết DN |
| W-MAIL | Email mời | Đạt / Lệch | Gửi đúng lúc bàn giao (B12). Link đi qua tracking của Mailjet (`mjt.lu`), đích đúng `stg-business…/invite/{token}`. Rủi ro: **token mời đi qua dịch vụ tracking bên thứ ba**, nên tắt click-tracking cho mail mời. Footer ghi "quản lý chứng nhận", nhưng phase Web không có tính năng chứng nhận |
| W-POP | Popup không gian trên web (menu tài khoản) | Đạt | Hiện "Cá nhân" và "Doanh Nghiệp ABC mời bạn tham gia · Hết hạn 01/01/2027 · Mở link trong email". Không có nút chấp nhận trong popup (đúng thiết kế, phải đi qua token) |
| W-INV1 | `/invite` khi cổng đang đăng nhập email khác | Đạt | 403, câu "Email đăng nhập không khớp lời mời", email được che |
| W-INV2 | "Đăng xuất và đăng nhập email được mời" | Lệch | Đăng xuất luôn cả phiên **web** (lúc đó web đang đúng TK2), rồi đưa về trang chủ `staging.weupbook.com/vn` thay vì form đăng nhập. Sau khi tự đăng nhập lại thì trao phiên đưa về đúng `/invite` |
| W-INV3 | Chấp nhận lời mời | Đạt / Lệch | Thành công, rồi "Vào không gian doanh nghiệp". Trang chấp nhận nói "chương trình hiện ở trang Hôm nay" nhưng màn đầu (vai CEO + người học) là **Tổng hợp** |
| P-C1 | CEO Tổng hợp | Đạt / Lệch | Chỉ đọc. Bảng phòng ban ghi "QA **2** người", phần xem phòng QA ghi "**1** người" (TK1 là Manager không có nhiệm vụ). Báo cáo HR cũng ghi 1. Định nghĩa "người" không thống nhất |
| P-L1 | Hôm nay | Đạt / Lệch | Đúng B25 (chỉ nhiệm vụ hạn ≤ 7 ngày). Tiêu đề "1 nhiệm vụ đang mở" trong khi có 2 |
| P-L2 | Lộ trình | Đạt / Lệch | Đủ 2 nhiệm vụ, mục kèm bài thực hành hiện đúng. Nhiệm vụ chưa học vẫn hiện nút "Tiếp tục" |
| **P-L3** | **Trình học podcast / khoá học (video HLS)** | **Lỗi (nặng)** | Playlist m3u8 lấy từ staging S3, nhưng URL khoá giải mã trỏ về `https://api.weupbook.com/.../assets/{id}/hls-key` (production), bị CORS chặn với origin `stg-business`. Media không phát. Trên production cũng cần CORS cho `business.weupbook.com` và cần xác nhận endpoint `hls-key` nhận người học B2B (không mua B2C). Player B2C và B2B giống nhau (`xhrSetup` bị comment) |
| **P-L4** | **Trình học crash** | **Lỗi (nặng)** | Sau khi HLS lỗi, trang văng "Application error" với lỗi React `removeChild … not a child of this node` (`@elearning/player`). Phải tải lại trang |
| P-L5 | Mô tả podcast | Lỗi | Mô tả hiện nguyên HTML thô (`<p><span style=…>`) thay vì văn bản đã định dạng |
| P-L6 | Ebook PDF | Không dựng được (dữ liệu) | Trả 404 tại `s3-hni02…/staging/optimized/ebooks/…`: file không có trên bucket staging. Màn báo "Không mở được sách" đúng |
| P-L7 | Kho học | Đạt | 19 ảnh bìa thật, không ảnh lỗi. Lặp tên 2 cặp sách nói (như P-HR-PRG) |
| P-L8 | Nộp bài | Đạt | `.exe` bị chặn ở ô chọn với câu rõ. PDF upload S3 (PUT 200, CORS ổn), nộp (201), trạng thái "Chờ chấm" |
| P-L9 | Phiên hết hạn | Lệch | Sau khoảng 30 phút, lần tải trang đầu báo "Chưa tải được danh sách doanh nghiệp"; bấm "Thử lại" thì được. Refresh token phía server ở lần tải đầu chưa êm |
| P-L10 | Thông báo người học | Lệch (thiếu) | TK2 không có thông báo "được giao học": lúc giao TK2 còn `invited`, mà chuông chỉ gửi cho thành viên đang hoạt động, sau khi nhận lời mời cũng không bù. Người mới được mời + giao cùng lúc sẽ không bao giờ nhận chuông giao học |
| W-SW | Đổi tài khoản trên cổng qua popup web | Đạt | Phiên cổng bị thay đúng sang TK1 |
| W-POP2 | Popup TK1 | Lỗi (nhẹ) | 2 dòng "QA-A Doanh nghiệp thử 1112 mời bạn tham gia" (hạn 25/12 và 30/12): cùng email có 2 lời mời chờ trong một DN |
| P-M1 | Thông báo bài nộp mới tới Manager | Đạt | "Bài nộp mới chờ chấm", bấm vào mở đúng bài. Có cả "Tệp báo cáo đã sẵn sàng" |
| P-M2 | Chấm "Cần làm lại" | Đạt | Trống nhận xét thì chặn tại chỗ, không gửi request. Có nhận xét thì 201, bài rời hàng chờ, vào "Đã chấm gần đây" |
| P-M3 | Nhóm của tôi, hồ sơ người | Đạt | HR + Manager thấy toàn DN. Hồ sơ hiện nhiệm vụ, kết quả "Cần làm lại", bài nộp |
| P-HR-EXP | Xuất xlsx, tải về, mở file | Đạt / Lệch | File hợp lệ (`unzip -t`, `openpyxl` đọc được). Cột trạng thái để giá trị kỹ thuật (`invited`, `assigned`, `not_submitted`) chưa dịch |

## Chạy lại sau đợt sửa (18/12, sau khi deploy core `c35b031c`, FE `1f3f2b82`, CMS `f804344`)

| Mã | Ca | Kết quả | Ghi chú |
|---|---|---|---|
| P-HR-QZ2 | Danh sách quiz, thêm quiz vào chương trình, lưu, phát hành v2 | Đạt | `questionCount: 2`. Nhãn đã sửa thành "Đã phát hành phiên bản 1 ngày 18/12 lúc 09:23" |
| P-HR-ASG4 | Giao nội dung lẻ kèm quiz (giao diện) | Đạt | Xem trước "Quiz · Đạt 80% · 2 lần · 2 câu · 1 phút"; nhiệm vụ tạo ngay. Nút "Chọn {tên}" có nhãn a11y |
| P-L-QZ1 | Quiz hết giờ | Đạt | Tự nộp lúc 01:00, "Đã hết giờ, bài được chấm theo các câu đã lưu", 0%, còn 1 lần |
| P-L-QZ2 | Quiz lần cuối, đạt | Đạt | Hộp xác nhận "Đây là lần làm cuối cùng", 100% Đạt, còn 0 lần, không lộ đáp án |
| **P-L-QZ3** | **Tên mục quiz kèm trước lần làm đầu** | **Lỗi (mới)** | Chi tiết lộ trình hiện "Nội dung đã gỡ"; trang bắt đầu quiz chỉ ghi "Quiz". Sau lần làm đầu thì tên hiện đúng. Nguyên nhân: `b2b-learner-obligation.service.ts:625` lấy tên quiz từ trạng thái lần làm, chưa có lần làm thì `null`. Mục quiz trong chương trình nhiều khả năng cũng bị |
| P-L4 | Trình học khi HLS lỗi | Đạt | Không crash; "Không phát được nội dung này" + "Thử lại" |
| P-L5 | Mô tả podcast | Đạt | Văn bản đã sanitize, không còn thẻ HTML |
| P-L8b | Nộp lại sau "Cần làm lại" | Đạt | Nhận xét hiện ở Hôm nay và trên trang nộp; "Lần nộp 2 · Chờ chấm" |
| P-L10b | Chuông giao học khi đã hoạt động / chuông kết quả chấm | Đạt | "Bạn được giao học…", "Bài … cần làm lại" |
| P-L1b | Hôm nay | Đạt | "1 nhiệm vụ cần chú ý"; Phản hồi mới hiện nhận xét Manager |
| P-HR-OV2 | "Người chưa có gói" | Đạt | Không còn đếm 2 HR |
| P-HR-MEM2 | Trạng thái "Đang hoạt động" | Đạt | |
| P-HR-RPT3 | Nhãn kỳ báo cáo | Đạt | "Nhiệm vụ có hạn từ 01/12 đến hôm nay (18/12)" + gợi ý "Từ trước tới nay" |
| C-U1 | Liên hệ trùng email | Đạt | |
| C-U2 | Nút "Mời HR đầu tiên" | Đạt | QA-A chỉ còn "Lưu trữ" |
| C-U3 | Modal Thêm nội dung | Đạt | Danh sách hiện ngay, ảnh / tên / SKU, "Đã có trong gói" |
| C-U4 | Xác nhận lưu trữ | Đạt | Sai chữ hoa / thường thì khoá; đúng thì bật. Đã Huỷ, không lưu trữ |
| C-CNT2 | Tên nội dung gói | Đạt | Tên + mã sản phẩm |
| C-SLUG | Link `/o/{slug}` trên CMS staging | Cần cấu hình | Vẫn `business.weupbook.com`: build staging đọc secret `ENV_DEVELOPMENT`, cần thêm `VITE_B2B_PORTAL_URL=https://stg-business.weupbook.com` |

**Không dựng được (hạ tầng):**
- Nhiệm vụ hoàn thành + mốc trễ hạn: mọi nhiệm vụ cần xong media, mà video / podcast vẫn bị CORS `hls-key` ở gateway, ebook vẫn 404.
- Chuông bù khi nhận lời mời: cần một lời mời mới tới email thật.
- Hộp xác nhận bàn giao: không có DN đang thiết lập đủ điều kiện.
- Phiên hết hạn ở lần tải đầu: cần đợi khoảng 30 phút.

**Dữ liệu cũ:** QA-A vẫn có 2 lời mời trùng tạo từ trước khi sửa. Bản sửa chỉ chặn tạo mới, không dọn dữ liệu cũ.

### Ebook mới từ `TEST_PDF_4.3.pdf` (18/12, theo yêu cầu người dùng)
- **CMS, tạo sản phẩm + ebook:** sản phẩm "QA Ebook PDF 4.3 (B2B test)", SKU `QA-B2B-EB-43`, Market VN, file `TEST_PDF_4.3.pdf` lấy từ Thư viện tài nguyên (169 trang), giá 10.000.
  - Đã chuyển sang **Active** vì modal "Thêm nội dung" chỉ liệt kê nội dung Active.
  - Lệch ở form B2C: 3 trường bắt buộc (Ảnh bìa, Ảnh chi tiết, Mô tả) để trống thì không hiện lỗi; bấm Lưu không có phản hồi (console `uncaught Object`).
- **CMS, gắn vào gói ABC:** Đạt. Modal tìm thấy, thêm 1 nội dung, tab Nội dung gói hiện tên + mã. Nhật ký ghi tên nội dung, nhưng hiện thêm diff thô (`contentId: — → …`).
- **Cổng, Kho học (TK2):** ebook hiện trong 20 nội dung, có ảnh bìa.
- **Cổng, mở ebook: Lỗi (nặng, code).** "Không mở được sách".
  - S3 trả 400 `InvalidArgument: Requests specifying Server Side Encryption with Customer provided keys must provide a valid encryption algorithm`.
  - Nguyên nhân: PDF ebook được mã hoá SSE-C; B2C và CMS đọc qua stream phía server (`/downloads/file?key=…`), còn API media của B2B (`attempts/:id/media/:assetId`) trả link ký S3 cho trình duyệt đọc thẳng, không có khoá SSE-C.
  - Hậu quả: mọi ebook PDF trên cổng doanh nghiệp đều không mở được, ở mọi môi trường.
  - Ebook cũ trả 404 trước đó là do thiếu file; lỗi này là lỗi khác.

### Chạy lại học tập sau khi deploy core `c24d6c3d`, FE `a1995ab4` (18/12)

**Ebook `QA Ebook PDF 4.3` (TK2): Đạt.**
- Mở bằng trình đọc mới (2 trang, mục lục lấy từ PDF, thanh công cụ). File tải qua `/attempts/:id/media/:assetId/file`, các yêu cầu Range trả 206.
- Lật trang bằng phím, bấm mục lục tới trang 60, chế độ tối, zoom 125%. Tải lại trang vẫn mở ở trang 60. Lưu tiến độ trả 200, heartbeat trả 204.
- Ghi chú: tạo được (201) và hiện trong danh sách kèm trang 60.
- Kéo tới trang cuối (168/100%): hiện "Đã hoàn thành sách điện tử này".
- Lệch nhỏ:
  - Bảng mục lục vẫn nền trắng ở chế độ tối.
  - Tooltip "Thu nhỏ" đè lên chuông.
  - Đổi hash `#page/N` sau khi đã tải không chuyển trang.
  - Lớp chữ của PDF này hiện ký tự lỗi nên chữ được tô cũng lỗi. Có lẽ do font trong file thiếu bảng ToUnicode.
- `catalog` trả 500 một lần. Gọi lại 8 lần đều 200. Cần xem log core.
- Ebook cũ "Bộ Form mẫu…" (thiếu file trên bucket):
  - `/file` trả 500, thân rỗng. Nên trả 404 `MEDIA_NOT_FOUND`.
  - Lớp báo lỗi của trình đọc hiện nguyên thông báo kỹ thuật của pdf.js, kèm URL đầy đủ, và vẫn hiện "Đang hiển thị trang…" cùng lúc.

**Video, sau khi sửa khóa học trong CMS: Đạt.**
- **Sửa ở CMS:** "Khóa Học Quản trị nhân sự" (`TEST_LDS-QTNS01`), Bài 1. Video đổi sang tài sản xử lý trên staging "FDE là gì…mp4" (`6c4a6570-…`, 13:27). Thời lượng ước tính 14 phút.
  - Lưu ý: dữ liệu staging B2C cũng đổi theo.
- **Lần mở đầu báo "Không phát được nội dung này":**
  - Nguyên nhân là bộ nhớ đệm của trình duyệt, không phải lỗi máy chủ. Video này vừa được xem thử trong CMS trên cùng trình duyệt.
  - S3 (higiocloud) trả `Access-Control-Allow-Origin` đúng theo từng origin nhưng không gửi `Vary: Origin`. Vì vậy trình duyệt dùng lại bản `master.m3u8` đã lưu khi xem ở CMS, mang origin `staging.cms`, và chặn ở cổng.
  - Kiểm bằng curl:
    - `master.m3u8` trả đúng origin cho cả `stg-business`, `staging.cms`, `staging`;
    - khoá AES nằm ở `staging.api.weupbook.com` và cho phép `stg-business`.
  - Sau khi nạp lại 2 playlist, video phát bình thường.
  - Người dùng thật gặp khi mở cùng video ở 2 site (ví dụ quản trị viên xem thử ở CMS rồi mở cổng). Hướng xử lý: cấu hình bucket gửi `Vary: Origin` (vận hành), hoặc player tải playlist với `cache: 'no-store'`.
- **Kết quả phát (TK2):**
  - Phát được; tua tới 400s và 735s đều tải đúng đoạn.
  - Lưu tiến độ trả 200.
  - Qua 90% thì tự hoàn thành: hiện "Đã hoàn thành", khóa học "1/19 bài · 5%".
  - Tải lại trang: giữ trạng thái hoàn thành và tự sang Bài 2.
  - Phát liên tục 40 giây: heartbeat trả 204.
- **Ghi nhận:** mốc 90% tính theo vị trí xa nhất đã tới (`max(currentTime)`), không theo thời gian xem thật. Tua tới gần cuối rồi xem vài giây là hoàn thành. Hành vi này giống bản B2C.
- **Bài 2 trở đi, audiobook, podcast:** vẫn bị chặn. Các nội dung này được xử lý trên production, nên khoá trỏ `api.weupbook.com`, và gateway production không cho origin `stg-business`. Muốn kiểm trên staging thì phải đổi sang tài sản xử lý trên staging, giống Bài 1.

**Tên quiz trước lần làm đầu (bản sửa core `0ef6b84e`): Đạt.**
- **Dựng ca (HR ABC):**
  - Tạo quiz "QA Quiz tên trước lần đầu" (1 câu, `e55a8e5b…`).
  - Đợt giao `b0d7c83c`: podcast lẻ "Ông chủ thực sự cần chú trọng…" kèm quiz này (đạt 80%, 3 lần, 20 phút), giao cho TK2, hạn 17/01/2027.
- **Phía TK2, chưa mở quiz:**
  - Chi tiết nhiệm vụ `7398ef7e` hiện "QA Quiz tên trước lần đầu · Đã làm 0/3 lần".
  - API `me/obligations/:id` trả `name` đúng, `attemptsUsed: 0`, nhiệm vụ `status: assigned`.
- **Kèm theo, cũng Đạt:**
  - Lộ trình hiện nút "Bắt đầu" cho nhiệm vụ chưa có tiến độ; các nhiệm vụ đang học hiện "Tiếp tục".
  - Chuông "Bạn được giao học: …" có hạn 17/01/2027.
  - Hôm nay ghi "2 nhiệm vụ cần chú ý".
- **Sự cố giữa chừng:**
  - Lúc 17:46, "Admin User" lưu trữ Doanh Nghiệp ABC (không phải thao tác của QA).
  - Cổng chặn đúng đặc tả: trang "đã ngừng sử dụng WeUp", API trả 403 `ORG_NOT_ACCESSIBLE`.
  - Theo yêu cầu người dùng, QA đưa ABC về Hoạt động bằng `PATCH /admin/b2b/organizations/:id/status` (CMS không có nút này).
- **Lệch đặc tả (core):** đặc tả ghi lưu trữ là trạng thái cuối, không quay lại. Nhưng `AdminOrganizationService.updateStatus` không kiểm chuyển trạng thái, nên API cho đổi `archived → active` (và mọi cặp trạng thái khác). Chỉ giao diện CMS chặn. Nên thêm bảng chuyển trạng thái hợp lệ ở core.

### Kiểm sau deploy 21/12 (core #700, CMS #384, FE #797)
- **Khôi phục DN (CMS): Đạt.**
  - ABC lại bị lưu trữ lúc 18/12 17:49 ("Admin User"), nên đã thử khôi phục bằng nút mới.
  - Gõ câu lưu trữ thì nút vẫn khoá; gõ đúng "Xác nhận khôi phục doanh nghiệp Doanh Nghiệp ABC" thì nút bật.
  - Kết quả: báo "Đã khôi phục doanh nghiệp, thành viên vào lại được ngay", DN về Hoạt động. Nhật ký ghi "Khôi phục doanh nghiệp · Trạng thái: Lưu trữ → Hoạt động".
- **Chặn chuyển trạng thái (API): Đạt.**
  - `POST /restore` khi DN đang `active` → 409 `ORG_STATUS_TRANSITION_INVALID`.
  - `PATCH status=pending_setup` → 409, `details {from: active, to: pending_setup}`.
- **Ebook thiếu tệp: Đạt, có lệch nhỏ.**
  - `/file` trả 404, trình đọc hiện "Lỗi tải tài liệu — Tệp sách hiện chưa mở được…" kèm nút Thử lại.
  - Lệch nhỏ: trình đọc vẫn thử lại 3 lần với 404, nên mất khoảng 15 giây mới hiện lỗi. Nên dừng ngay khi gặp 404.
- **Giao diện khóa học mới (c18): Đạt.** Breadcrumb, outline Collapse có % ("Đã xong 1/19 bài · 5%"), "Bài tiếp theo"; video Bài 1 phát được.
- **Podcast mới (c18): giao diện Đạt.** Bìa, player, tiêu đề in hoa, khối Nhiệm vụ đều hiện. Âm thanh vẫn bị chặn: khoá HLS nằm ở production và gateway chưa cho origin `stg-business` (vận hành).
- **Đổi sang tiếng Anh: Đạt.** Hôm nay hiện "Today · 2 tasks need attention", ngày dạng 12/21/2026, menu đã dịch. Tên nội dung và tên DN giữ nguyên như dữ liệu. Đã đổi lại tiếng Việt sau khi kiểm.
