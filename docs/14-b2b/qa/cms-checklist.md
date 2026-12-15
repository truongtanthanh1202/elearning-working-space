# Checklist kiểm thử CMS — Doanh nghiệp (WeUp for Business)

Đối chiếu `elearning-cms` nhánh `feat/b2b` với prototype `docs/14-b2b/design/cms/*.html` và `b2b-spec.md`.

> **Cập nhật C6 (EP-3059 → EP-3061, nhánh CMS `feat/b2b-c6-cms-gaps`):** các ca trước đây "Chưa hỗ trợ" (D2, F2/F3, G9, I3, J4) đã có UI, cần core C6 (`7279007c`) deploy staging trước khi chạy. Ca mới: D11–D17, F6–F7, G10–G12, I4–I7, J7–J9.

## Môi trường

| Mục | Giá trị |
|---|---|
| CMS | `http://localhost:4000` (dev server, API staging `staging.api.weupbook.com`) |
| Prototype | `http://localhost:8090/cms/orgs.html` (`python3 -m http.server 8090` trong `docs/14-b2b/design`) |
| Dữ liệu ghi | Chỉ trên DN tạo mới tên bắt đầu `QA-` (QA-A, QA-B). Không Lưu trữ, không Bàn giao & gửi lời mời |
| File import | `docs/14-b2b/qa/fixtures/` (email `@example.com`, không gửi thư) |

## Định dạng file import (core `org-import-parser.service.ts`)

Đọc theo vị trí cột, bỏ dòng 1: A `email`, B `full_name`, C `employee_code`, D `roles` (`hr|manager|executive|learner`, cách nhau dấu phẩy, trống = learner), E `department_name` (phải khớp phòng ban có sẵn).

| File | Mục đích | Mong đợi |
|---|---|---|
| `qa-ok.csv` | 3 dòng hợp lệ | Xem trước 3 hợp lệ, xác nhận tạo 3 người "Chưa gửi mời" |
| `qa-errors.csv` | 7 dòng: email sai, thiếu tên, vai trò sai, phòng ban không có, email trùng ×2, 1 dòng hợp lệ | Lý do lỗi theo dòng; dòng hợp lệ vẫn import được |
| `qa-over.csv` | 4 dòng, dùng khi gói chỉ còn < 4 chỗ | Dòng vượt chỗ bị từ chối với lý do hết chỗ |
| `qa-1001.csv` | 1.001 dòng | Từ chối cả file (`import_too_many_rows`) |
| `qa-big.csv` | 2,2 MB | Từ chối cả file (> 2 MB, B12) |
| `qa-fake.xlsx` | file text đổi đuôi | Từ chối (`IMPORT_FILE_INVALID`) |

## Mức kết quả

**Đạt** · **Lệch** (UI/copy khác design, chức năng đúng) · **Lỗi** (chức năng sai / lỗi API / crash) · **Chưa hỗ trợ** (gap API đã biết) · **Không dựng được** (thiếu dữ liệu để kiểm).

## A. Chung

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-A1 | Mở CMS, xem sidebar | Có mục "Doanh nghiệp" và "Lời mời lỗi" | spec §12.1 |
| CMS-A2 | Đọc màu nền trang, viền card | Nền `#F8FAFC`, card trắng viền `#DDE6F0`; không gradient / glass / emoji | UIRULE, §12.6 |
| CMS-A3 | Kiểm tiêu đề màn | Dùng `Typography.Title` (antd), font không bị fallback | §12.6, P5-1 |
| CMS-A4 | Thu cửa sổ 1024px | Bảng cuộn ngang, header / tab không vỡ | §12.5 |
| CMS-A5 | Mở route trực tiếp `/doanh-nghiep/<id-sai>` | Báo không tìm thấy, không trắng trang | §12.3 |

## B. Danh sách doanh nghiệp (`/doanh-nghiep` ↔ `orgs.html`)

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-B1 | Mở trang | Tiêu đề "Doanh nghiệp", mô tả "…CMS ghi nhận và bàn giao.", nút chính "Tạo doanh nghiệp" | orgs.html |
| CMS-B2 | Xem 4 ô số liệu | Đang hoạt động, Đang thiết lập, Gói vượt chỗ (đỏ), Lời mời lỗi (đỏ); số khớp dữ liệu | orgs.html |
| CMS-B3 | Xem cột bảng | Doanh nghiệp (logo + tên + `mã · /o/slug`), Trạng thái, Gói hiệu lực, Chỗ đang giữ / mua (+ thanh), Cần chú ý, HR đầu tiên, Cập nhật, Xem | orgs.html |
| CMS-B4 | Xem tag trạng thái | Màu tag theo trạng thái (Hoạt động xanh, Đang thiết lập xanh dương, Tạm ngưng cam, Lưu trữ xám) | cms-shell `ST` |
| CMS-B5 | Cột Cần chú ý | "Vượt chỗ" (đỏ), "N lời mời lỗi" (cam), "Chờ bàn giao" (xanh dương); không có → "—" | orgs.html |
| CMS-B6 | Gõ tìm theo tên, theo mã | Lọc đúng | orgs.html |
| CMS-B7 | Lọc trạng thái | 4 trạng thái + "Mọi trạng thái" | orgs.html |
| CMS-B8 | Tải trang chậm / lọc không ra kết quả | Có loading; rỗng: "Chưa có doanh nghiệp nào" + nút Tạo | §12.3 |
| CMS-B9 | Mở drawer Tạo | Trường Tên, Mã, Slug (gợi ý `business.weupbook.com/o/slug`), Logo PNG/SVG, Người liên hệ; dòng ghi chú "Đang thiết lập" | orgs.html |
| CMS-B10 | Bấm Tạo khi trống / slug có dấu, hoa, khoảng trắng | Lỗi dưới từng ô, không gọi API | B01 |
| CMS-B11 | Tạo QA-A (`QA-A-<ngày>`, slug `qa-a-<ngày>`) | Thành công, toast, xuất hiện trong bảng ở "Đang thiết lập", cột Cần chú ý "Chờ bàn giao" | B01 |
| CMS-B12 | Tạo DN trùng mã hoặc slug QA-A | Báo lỗi trùng dễ hiểu tại ô | B01 |
| CMS-B13 | Tạo QA-B | Như B11 | — |

## C. Chi tiết DN — khung

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-C1 | Mở QA-A | Breadcrumb "Doanh nghiệp › tên"; header logo 40px, tên, `mã · tag trạng thái` | org.html |
| CMS-C2 | Xem tab | Thứ tự: Tổng quan & bàn giao · Gói (badge) · Nội dung gói · Import ban đầu · Cấu hình (badge số ghi đè) · Nhật ký | org.html, §12.7 |
| CMS-C3 | Chọn tab rồi tải lại trang | Ở lại đúng tab | — |

## D. Tổng quan

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-D1 | Card Thông tin | Tên, Mã / slug, Trạng thái, Logo (ảnh 24px nếu có), Liên hệ (nếu có), HR, Chỗ ("x / y trên n gói hiệu lực"), Cấu hình ("Dùng mặc định hệ thống · Xem" hoặc "n thông số ghi đè · Xem") | org.html |
| CMS-D2 | Nút "Sửa" thông tin | Bật; mở drawer "Sửa thông tin doanh nghiệp" điền sẵn Tên, Mã, Slug, Logo, Người liên hệ, Email, Số điện thoại, Ghi chú | org.html, EP-3059 |
| CMS-D3 | Card "Điều kiện bàn giao" khi DN mới | 5 mục: Thông tin đủ, Có gói hiệu lực, Nội dung gói, HR đầu tiên nhận lời mời, Import ban đầu; mục chưa đạt không có dấu tích | org.html |
| CMS-D4 | Card "Bàn giao & gửi lời mời" khi chưa đủ | Mô tả, cảnh báo vàng lý do, nút "Bàn giao & gửi N lời mời" tắt. **Không bấm** | org.html |
| CMS-D5 | Card Thao tác (Đang thiết lập) | "Mời HR đầu tiên", "Tạm ngưng doanh nghiệp", "Lưu trữ" (đỏ) | org.html |
| CMS-D6 | Mời HR đầu tiên (email do người dùng chỉ định) | Drawer Email + Họ tên + ghi chú; gửi xong checklist mục HR đổi trạng thái "đã mời", có nút Gửi lại | org.html, B12 |
| CMS-D7 | QA-B: Tạm ngưng rồi Mở lại | Có xác nhận nêu hậu quả; trạng thái đổi; nút đổi thành "Mở lại doanh nghiệp"; nhật ký ghi | org.html |
| CMS-D8 | Bấm Lưu trữ → huỷ ở hộp xác nhận | Xác nhận nói rõ không mở lại được; huỷ không đổi gì | org.html |
| CMS-D9 | Sau E4 (gói vượt) | Banner đỏ "Gói … vượt N chỗ từ … Sau ân hạn X ngày (ngày) …" + link "Xem gói" | org.html, B09 |
| CMS-D10 | Checklist cập nhật sau E1, F1, G1, D6 | Các mục tương ứng có dấu tích, kèm mô tả (tên gói · chỗ · ngày; số nội dung; số người import) | org.html |
| CMS-D11 | QA-A (Đang thiết lập): Sửa tên, người liên hệ, email, SĐT, ghi chú → Lưu | Toast "Đã lưu thông tin doanh nghiệp"; drawer đóng; card Thông tin + header cập nhật không cần F5; checklist "Thông tin doanh nghiệp đủ" đạt khi có liên hệ; Nhật ký có dòng sửa kèm trước → sau | EP-3059, EP-3021 |
| CMS-D12 | QA-A: đổi Mã + Slug (slug mới hợp lệ) | Gợi ý dưới ô đổi theo `business.weupbook.com/o/<slug>`; lưu được; header hiện mã/slug mới (mã viết hoa) | EP-3059 |
| CMS-D13 | Slug có dấu / hoa / khoảng trắng; xoá trống Tên; email sai định dạng | Lỗi dưới từng ô, không gọi API | EP-3059 |
| CMS-D14 | Đổi mã / slug trùng DN khác (vd mã của QA-B) | Lỗi tại ô Mã ("Mã doanh nghiệp đã tồn tại") / ô Slug ("Slug doanh nghiệp đã tồn tại"), drawer không đóng | EP-3021 |
| CMS-D15 | DN đã bàn giao (Hoạt động / Tạm ngưng) mở Sửa | Ô Mã, Slug bị khoá kèm ghi chú "chỉ sửa được khi Đang thiết lập"; sửa tên / liên hệ vẫn lưu được | EP-3021 |
| CMS-D16 | Logo: chọn PNG ≤ 512 KB → Lưu | Trước khi lưu: xem trước 40px (avatar CMS) và cao 24px cạnh logo WeUp; sau lưu header + card Thông tin + danh sách DN hiện logo mới. Huỷ drawer thì logo không đổi | EP-3059, P7-1 |
| CMS-D17 | Logo sai: `.jpg`, PNG > 512 KB, SVG có `<script>` hoặc `onload=` | JPG / quá cỡ: lỗi dưới ô Logo ngay khi chọn, không gọi API. SVG không an toàn: server từ chối, lỗi dưới ô Logo ("File SVG chứa mã…"); nếu cùng lúc sửa thông tin khác thì thông tin vẫn lưu, toast cảnh báo logo chưa cập nhật | EP-3021 |

## E. Gói

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-E1 | "Thêm gói" trên QA-A: Gói QA 1, 5 chỗ, hôm nay → +1 năm, mã `QA-HD-01` | Lưu được; bảng có gói, badge tab = 1 | B02 |
| CMS-E2 | Thêm gói thiếu trường / ngày kết thúc trước ngày bắt đầu / số chỗ ≤ 0 | Lỗi tại ô, không lưu | B02 |
| CMS-E3 | Bảng gói | Cột Gói (tên + mã HĐ · n nội dung), Trạng thái, Chỗ đang giữ / mua + thanh, Hiệu lực, thao tác "Gia hạn / đổi chỗ · Chuyển người · Huỷ gói (đỏ)"; dòng ghi chú cuối bảng | org.html |
| CMS-E4 | Sau G1 (3 người): đổi số chỗ 5 → 2, mã + lý do | Gợi ý "Đang giữ 3…"; lưu được; tag đỏ "Vượt 1 từ <hôm nay>", thanh đỏ; danh sách DN tag "Vượt chỗ", ô "Gói vượt chỗ" +1 | B09, org.html |
| CMS-E5 | Drawer gia hạn thiếu mã / lý do | Không lưu được | org.html |
| CMS-E6 | Thêm Gói QA 2 (5 chỗ) rồi "Chuyển người" từ Gói QA 1 | Drawer: Từ gói, Sang gói (còn N chỗ), chọn người / tất cả, cảnh báo vàng; chuyển xong Gói QA 1 hết vượt | org.html, B05 |
| CMS-E7 | Huỷ Gói QA 2: ngày hôm nay +7, mã, lý do | Drawer có ghi chú hậu quả, nút đỏ "Huỷ gói" và "Không huỷ"; sau lưu gói thể hiện lịch huỷ | org.html, U11 |
| CMS-E8 | Gói hết hạn (nếu tạo được gói có ngày quá khứ) | Tag xám "Hết hạn"; chỉ có "Lịch sử" | org.html |

## F. Nội dung gói

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-F1 | Chọn Gói QA 1 → "Thêm nội dung", thêm 2 nội dung (1 khoá học, 1 sách) | Hộp chọn tìm được trong thư viện WeUp; thêm xong bảng có 2 dòng | org.html, B18 |
| CMS-F2 | Bảng nội dung | Cột Nội dung (ảnh nhỏ + tên + mã), Loại, Đang có trong nhiệm vụ ("N nhiệm vụ" hoặc "—"), Gỡ (đỏ) | org.html, EP-3061 |
| CMS-F3 | Tên nội dung | Hiện tên thật + mã sản phẩm (`PRD-…`); chỉ hiện ID khi sản phẩm đã bị xoá khỏi thư viện | EP-3061, EP-3025 |
| CMS-F4 | Gỡ 1 nội dung | Hộp xác nhận nêu ảnh hưởng (người / nhiệm vụ / chương trình), nút "Giữ lại" và nút đỏ "Gỡ nội dung"; gỡ xong mất dòng | org.html |
| CMS-F5 | Ô chọn gói | Không liệt kê gói hết hạn | org.html |
| CMS-F6 | Nội dung đã giao trong nhiệm vụ (HR giao ở cổng) | Cột "Đang có trong nhiệm vụ" = số nhiệm vụ đang giao / đang học của DN (trực tiếp hoặc qua chương trình); hộp Gỡ hiện tên + mã nội dung và số người / nhiệm vụ / chương trình bị ảnh hưởng khớp số này | EP-3061 |
| CMS-F7 | Thu cửa sổ 1024px ở tab Nội dung gói | Tên dài cắt gọn, bảng cuộn ngang, không vỡ | §12.5 |

## G. Import ban đầu

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-G1 | Import `qa-ok.csv` vào Gói QA 1 | Xem trước 3 hợp lệ → xác nhận; 3 người "Chưa gửi mời"; checklist "Import ban đầu" đạt | org.html, B10 |
| CMS-G2 | Bố cục tab | Mô tả quy trình, ô "Gắn vào gói" (tên + còn N chỗ, thêm "Theo cột goi trong file"), vùng kéo-thả, dòng giới hạn `.csv (UTF-8) hoặc .xlsx · tối đa 2 MB · tối đa 1.000 dòng`, link "Tải file mẫu" | org.html |
| CMS-G3 | "Tải file mẫu" | Tải về `.xlsx` có 5 cột đúng thứ tự | core template |
| CMS-G4 | `qa-errors.csv` | Xem trước: 6 lỗi với đúng lý do từng dòng, 1 hợp lệ | B12 |
| CMS-G5 | `qa-over.csv` khi gói còn < 4 chỗ | Dòng vượt bị từ chối vì hết chỗ | B07, U03 |
| CMS-G6 | `qa-1001.csv` | Từ chối cả file, thông báo rõ | B12 |
| CMS-G7 | `qa-big.csv` (2,2 MB) | Từ chối trước khi tải lên hoặc server từ chối, thông báo rõ | B12 |
| CMS-G8 | `qa-fake.xlsx` | Báo file không hợp lệ | B12 |
| CMS-G9 | Bảng "Lần import" | Lịch sử lưu trên hệ thống (tải lại trang vẫn còn), mới nhất trước; cột File (tên + nguồn CMS / Cổng HR · người), Lúc, Trạng thái, Kết quả; không còn ghi chú "chỉ phiên này" | EP-3060, EP-3023 |
| CMS-G10 | Sau G1 và G4 | G1: dòng "Hoàn tất", "Thêm 3 · 0 lỗi". Chỉ xem trước G4 không xác nhận: dòng "Chưa xác nhận", "7 dòng · 6 lỗi" | EP-3060 |
| CMS-G11 | Lần import đã xác nhận có dòng lỗi (vd xác nhận `qa-errors.csv` ở G4, `hasErrorFile`) → "Tải file lỗi" | Tải `loi-<tên file>.csv` (UTF-8, mở Excel đúng dấu): cột row, email, full_name, employee_code, roles, department_name, package_code, errors; ô bắt đầu `= + - @` có dấu `'` | EP-3060 |
| CMS-G12 | HR import ở cổng rồi mở tab ở CMS | Lần import của HR hiện với nguồn "Cổng HR" và tên HR | EP-3023 |

## H. Cấu hình theo DN

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-H1 | Mở tab | Tiêu đề "Cấu hình riêng" + mô tả; 3 nhóm (Hoàn thành học, Nhắc học và chấm bài, Gói và lời mời); 9 thông số | org.html, §9.2 |
| CMS-H2 | Giá trị mặc định | 90% · 7 · 7, 1 · 7 · 3 · 30 · 7, 1 · 30, 7 · 14 ngày; nguồn "Mặc định" | §9.2 |
| CMS-H3 | Cột | Thông số (tên + khoá), Đang áp dụng, Nguồn, Mặc định hệ thống, thao tác "Ghi đè" | org.html |
| CMS-H4 | Ghi đè ngưỡng nghe / xem = 40 | Lỗi ngay dưới ô "Nhập từ 50 đến 100%"; Lưu tắt | §12.3 |
| CMS-H5 | Nhắc trước hạn học = `7, 3, 2, 1` / `7, 7` | "Tối đa 3 mốc" / "không được trùng" | org.html |
| CMS-H6 | Nhắc HR trước khi khoá gói = `40` (ân hạn 30) | "Mốc nhắc phải nhỏ hơn ân hạn…" | B43 |
| CMS-H7 | Giá trị hợp lệ nhưng thiếu mã HĐ hoặc lý do | Lưu tắt | B43 |
| CMS-H8 | Ghi đè hạn link mời = 21, mã `QA-PL-01`, lý do | Lưu; dòng có tag "Ghi đè" + mã · thời gian; badge tab = 1; card Thông tin ở Tổng quan cập nhật | org.html |
| CMS-H9 | Ân hạn vượt chỗ khi Gói QA 1 đang vượt: giảm 30 → 7 | Gọi xem trước; mốc khoá còn tương lai → không có cảnh báo khoá, nút "Lưu ghi đè". Trường hợp "Lưu và khoá k gói" → Không dựng được (cần gói vượt ≥ 7 ngày) | §12.3, B43 |
| CMS-H10 | "Về mặc định" hạn link mời | Hộp xác nhận: Thông số, Đang ghi đè, Sau khi đổi; bắt buộc lý do; nút "Giữ ghi đè" / "Về mặc định"; xong → nguồn "Mặc định" | org.html |
| CMS-H11 | Lỗi `SETTING_INVALID` từ server (nếu UI để lọt giá trị sai) | Hiện lỗi tại ô nhập, không lưu | §11 |

## I. Nhật ký

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-I1 | Mở tab sau các bước trên | Mới nhất trước; mỗi dòng thời gian, thao tác, người | org.html, U13 |
| CMS-I2 | Đủ thao tác | Tạo DN, thêm gói, đổi chỗ, chuyển người, huỷ gói, nội dung, import, mời HR, tạm ngưng / mở lại, ghi đè / về mặc định (kèm trước–sau, mã, lý do) | B43, U13 |
| CMS-I3 | Nút "Xuất" | Bật; tải `nhat-ky-<mã DN>.csv` (UTF-8 BOM, giờ GMT+7) gồm Thời gian, Nội dung, Người thực hiện, Nguồn, Trước, Sau | EP-3060, EP-3024 |
| CMS-I4 | Chọn khoảng ngày (Từ ngày – Đến ngày) | Bảng lọc đúng theo giờ Việt Nam, cả 2 đầu đều tính; về trang 1; không có dòng → "Không có nhật ký trong khoảng này"; xoá khoảng → hiện lại tất cả | EP-3060 |
| CMS-I5 | Xuất khi đang lọc khoảng ngày | File chỉ gồm các dòng trong khoảng | EP-3024 |
| CMS-I6 | Dòng có trước → sau (sửa gói, sửa DN, ghi đè cấu hình) | Cột Nội dung có tóm tắt "A → B"; dòng có nút mở rộng, mở ra danh sách field đổi (nhãn tiếng Việt, ngày dạng DD/MM/YYYY), giá trị dài xuống dòng, bảng không vỡ | EP-3060, EP-3020 |
| CMS-I7 | Dòng do hệ thống (không có người thực hiện) | Cột Người thực hiện "Hệ thống" | — |

## J. Lời mời lỗi (`/loi-moi-loi` ↔ `invites-failed.html`)

| Mã | Bước | Mong đợi | Nguồn |
|---|---|---|---|
| CMS-J1 | Mở trang | Tiêu đề "Lời mời lỗi", mô tả, nút "Gửi lại đã chọn", cảnh báo xanh về lỗi "Hộp thư không tồn tại" | invites-failed.html |
| CMS-J2 | Bảng | Checkbox, Doanh nghiệp, Email, Lý do (tag đỏ), Lần lỗi gần nhất, Số lần gửi, Gửi lại / Huỷ | invites-failed.html |
| CMS-J3 | Lọc DN, lọc lý do | Lọc đúng | invites-failed.html |
| CMS-J4 | "Huỷ" 1 lời mời (chỉ dòng thuộc DN QA) | Bật; hộp xác nhận nêu email + DN, hậu quả: thu hồi link, người chuyển sang Đã huỷ lời mời, trả 1 chỗ; nút đỏ "Huỷ lời mời" / "Giữ lại" | invites-failed.html, EP-3060 |
| CMS-J5 | Rỗng | "Không có lời mời lỗi." | invites-failed.html |
| CMS-J6 | Gửi lại 1 dòng (chỉ dòng thuộc DN QA) | Toast thành công, số lần gửi tăng | B12 |
| CMS-J7 | Xác nhận Huỷ ở J4 | Toast "Đã huỷ lời mời, trả N chỗ cho gói"; dòng biến mất sau tải lại; chỗ đang giữ của gói giảm 1 (tab Gói); Nhật ký DN có dòng huỷ lời mời. Lưu ý: core `7279007c` `listFailed` chỉ lọc `sendStatus = failed`, chưa bỏ lời mời đã thu hồi (`revokedAt`) → nếu dòng còn lại là lỗi core | EP-3022 |
| CMS-J8 | Bấm "Giữ lại" ở hộp xác nhận | Không gọi API, dòng giữ nguyên | — |
| CMS-J9 | Huỷ lời mời đã được chấp nhận / đã thu hồi (mở 2 tab, huỷ 2 lần) | Lỗi tiếng Việt ("Lời mời đã bị thu hồi"…), danh sách không đổi | EP-3022 |
