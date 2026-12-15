# Báo cáo kiểm thử CMS — Doanh nghiệp (11/12/2026)

- **Phạm vi:** `elearning-cms` nhánh `feat/b2b` (dev server `localhost:4000`, API staging) so với prototype `docs/14-b2b/design/cms/*.html` và `b2b-spec.md`. Checklist: `cms-checklist.md`.
- **Cách chạy:** Browser MCP trên Chrome, tài khoản admin staging. Không sửa code.
- **Dữ liệu tạo trên staging:**

| DN | ID | Trạng thái để lại |
|---|---|---|
| QA-A Doanh nghiệp thử 1112 (`qa-a-1112`) | `a122d55a-c076-4fd4-8d40-70514ef3e6f4` | Đang thiết lập; Gói QA 1 (2 chỗ, 2 người), Gói QA 2 (đã huỷ); 3 thành viên `qa-b2b-3x@example.com`; đã mời HR `truongtanthanh.weup@gmail.com` |
| QA-B Doanh nghiệp thử 1112 (`qa-b-1112`) | `4a75bdb7-a806-4c83-802d-9b555568323f` | Đang thiết lập, chưa có gì |

Không tạm ngưng được (CMS không có nút Tạm ngưng cho DN đang thiết lập), nên cả hai DN để ở "Đang thiết lập".

## Tóm tắt

| Kết quả | Số ca |
|---|---|
| Đạt | 26 |
| Lệch design | 17 |
| Lỗi | 16 |
| Chưa hỗ trợ (gap đã biết) | 3 |
| Không dựng được / chưa kiểm | 11 |
| **Tổng** | **73** |

### Lỗi mức cao (chặn phát hành)

| # | Lỗi | Nơi sửa |
|---|---|---|
| 1 | **Thêm nội dung gói làm sập trang.** Gõ tìm trong hộp "Thêm nội dung" → `TypeError: results.map is not a function`, màn trắng "Unexpected Application Error". API `products/listContent` trả `{ products: [...] }`, CMS đọc `data.items ?? data`. Không thêm được nội dung nào, nên DN không bao giờ đủ điều kiện nội dung | `elearning-cms/src/module/b2b/modals/AddContentModal.tsx:67` (đọc `data.products` như `module/order/modals/ProductContentList.tsx:146`) |
| 2 | **Import ban đầu gửi lời mời ngay.** Sau khi xác nhận import, thành viên ở trạng thái `invited` (không phải `imported`) vì processor gọi `AdminMembershipService.create` → `issueAndSendInvitation`. Trái B12: lời mời chỉ gửi khi "Bàn giao & gửi lời mời". Hệ quả: nhân viên nhận thư trước khi HR chuẩn bị xong; checklist "Import ban đầu" luôn "0 người"; nút bàn giao "gửi 0 lời mời" | core `src/application/processors/b2b-member-import.processor.ts` (tạo membership `imported`, không gửi thư) |
| 3 | **CSV UTF-8 không BOM bị vỡ dấu.** `qa-ok.csv` → "NgÆ°á»i Thá» 01". Cùng nội dung có BOM thì đúng. Google Sheets, Numbers, nhiều công cụ xuất CSV không BOM. Tên phòng ban có dấu cũng sẽ không khớp ("Không tìm thấy phòng ban") | core `org-import-parser.service.ts` (`xlsx.parse` đọc CSV như latin1; cần decode UTF-8 trước khi parse CSV) |
| 4 | **Huỷ gói không theo ngày hiệu lực.** API chỉ nhận `cancelMode: immediate \| end_of_term`; CMS quy đổi ngày đã chọn (hôm nay → huỷ ngay, ngày khác → cuối kỳ gói) và ghi ngày vào lý do. Spec §10.4 / U11 yêu cầu `effectiveAt`. Chọn ngày 18/12 nhưng gói hiện "Đã huỷ" ngay | core `POST packages/{id}/cancel` thêm `effectiveAt`; CMS `CancelPackageDrawer.tsx` |

### Lỗi mức vừa

| # | Lỗi | Nơi sửa |
|---|---|---|
| 5 | Cờ vượt chỗ không xoá khi đã hết vượt: chuyển 1 người → gói 2 / 2 nhưng vẫn tag "Vượt 0 từ 11/12/2026", banner "vượt 0 chỗ", danh sách DN vẫn "Vượt chỗ", ô "Gói vượt chỗ" vẫn 1. Spec §7: về `null` khi số giữ ≤ số mua | core (move-seats / gỡ người phải xoá `over_allocated_since`); CMS chỉ hiện tag khi `usedSeats > seatsPurchased` |
| 6 | Không giới hạn 2 MB: file 2,2 MB, 900 dòng được nhận và xem trước (B12). File 2,2 MB > 1.000 dòng bị từ chối vì số dòng, không phải dung lượng. Họ tên 2.400 ký tự vẫn "Hợp lệ" | core import controller (giới hạn kích thước multer, độ dài trường) và CMS kiểm trước khi tải lên |
| 7 | File bị từ chối vẫn để lại bảng xem trước của file cũ dưới tên file mới, nút "Xác nhận thêm 2 người" vẫn bấm được → có thể xác nhận nhầm job cũ | CMS `ImportTab.tsx` (xoá preview khi tải file mới / khi lỗi) |
| 8 | Checklist bàn giao sai: "Thông tin doanh nghiệp đủ" luôn đạt (QA-B không có người liên hệ vẫn đạt); "Nội dung gói" đạt khi chỉ có gói, chưa có nội dung | CMS `OverviewTab.tsx:57-69` |
| 9 | Nhật ký: giờ hiện UTC (10:27 thay vì 17:27); nội dung tiếng Anh thô ("Create cancel package", "Create preview"); không có trước–sau, mã hợp đồng, lý do; không có dòng "Tạo doanh nghiệp"; mỗi lần xem trước import ghi một dòng rác | CMS `AuditLogTab.tsx` (format giờ VN, map action → câu tiếng Việt); core ghi đủ trường |
| 10 | `GET organizations/{id}` trả 500 ngay sau "Mời HR đầu tiên" (tải lại lần sau thì 200). Màn chi tiết hiện "Không tải được thông tin doanh nghiệp" | core (xem log staging lúc 11/12 10:30 UTC) |
| 11 | Drawer ghi đè cấu hình: sau một lần bấm Lưu bị lỗi, nút "Lưu ghi đè" tắt luôn dù đã sửa giá trị hợp lệ; phải đóng mở lại | CMS `SettingOverrideDrawer.tsx` |
| 12 | Dữ liệu không tải lại sau thao tác: sau import, sửa gói, tạo DN… bảng gói, ô "còn N chỗ", ô số liệu danh sách vẫn số cũ tới khi tải lại trang | CMS `useOrgDetail` / `useOrgList` (refetch sau mutation) |

### Lỗi mức thấp
- Gợi ý đường dẫn ở drawer Tạo DN và card Thông tin ghi `b2b.weupbook.com/o/…`; đúng là `business.weupbook.com` (`CreateOrgDrawer.tsx:138`, `OverviewTab.tsx`).
- Banner vượt chỗ: "Gói **Gói QA 1**" lặp chữ; thiếu số ngày ân hạn và ngày khoá ("Sau ân hạn 30 ngày (10/01/2027)…") (`OverviewTab.tsx:165`).
- `validateFields` bị từ chối không được bắt → `Uncaught (in promise)` ở mọi drawer khi bỏ trống.

## Chi tiết theo ca

| Mã | Kết quả | Ghi chú |
|---|---|---|
| A1 | Đạt | Nhóm "Doanh nghiệp (B2B)" có "Doanh nghiệp", "Lời mời lỗi". Thiếu badge số lời mời lỗi cạnh menu như prototype (Lệch thấp, gộp vào A1) |
| A2 | Đạt | Nền `#F8FAFC`, card viền `#DDE6F0`, không shadow. Nền xám chỉ phủ chiều cao nội dung, phần dưới trắng |
| A3 | Đạt | `h3.ant-typography`, font Readex Pro |
| A4 | Chưa kiểm | Browser MCP không đổi được kích thước cửa sổ |
| A5 | Lệch | Id không tồn tại / sai định dạng: "Không tải được thông tin doanh nghiệp" chung chung, không phân biệt "Không tìm thấy", không có link quay lại |
| B1 | Lệch | Thiếu dòng mô tả dưới tiêu đề; nút "Tạo doanh nghiệp" nằm trong header card thay vì góc trên trang |
| B2 | Lỗi | Không cập nhật sau khi tạo DN (đúng sau tải lại). Rỗng vẫn hiện 4 ô (prototype ẩn) |
| B3 | Đạt | Đủ cột, có "Xem" |
| B4 | Đạt | "Đang thiết lập" xanh dương (các trạng thái khác chưa có dữ liệu) |
| B5 | Lệch | "Vượt chỗ", "Chờ bàn giao" đúng; sau khi mời HR, QA-A mất tag "Chờ bàn giao" dù vẫn đang thiết lập |
| B6 | Đạt | Tìm theo mã |
| B7 | Đạt | 4 trạng thái + Mọi trạng thái |
| B8 | Lệch | Rỗng chỉ có chữ "Chưa có doanh nghiệp nào" trong bảng, thiếu câu mô tả và nút Tạo; lọc không ra kết quả cũng hiện câu này (nên là "Không tìm thấy") |
| B9 | Lỗi | Đủ trường, nhưng gợi ý domain `b2b.weupbook.com` |
| B10 | Lệch | Bỏ trống: lỗi dưới ô đúng. Slug sai: không kiểm client, toast tiếng Anh "Validation failed: slug: slug must match /^[a-z0-9]+(-[a-z0-9]+)*$/ regular expression" |
| B11 | Đạt | Tạo QA-A, toast, "Đang thiết lập", "Chờ bàn giao" |
| B12 | Lệch | Toast tiếng Anh "Organization code already exists" / "Organization slug already exists", không hiện tại ô |
| B13 | Đạt | QA-B |
| C1 | Đạt | Breadcrumb, logo chữ, `mã · /o/slug · tag` |
| C2 | Lệch | Thứ tự đúng; tab Cấu hình không có badge số ghi đè |
| C3 | Đạt | `?tab=` giữ khi tải lại |
| D1 | Lệch | Thiếu dòng "Trạng thái" và "Cấu hình … · Xem"; domain `b2b.` |
| D2 | Chưa hỗ trợ | "Sửa" tắt kèm tooltip |
| D3 | Lỗi | Xem lỗi #8 |
| D4 | Lỗi | Nút tắt + cảnh báo vàng đúng; số người "0" sai do lỗi #2 |
| D5 | Lệch | Thiếu "Tạm ngưng doanh nghiệp" khi đang thiết lập (prototype có) |
| D6 | Lỗi | Gửi được, checklist "Đã mời …, chưa nhận"; thiếu nút "Gửi lại" ở mục HR; GET chi tiết 500 ngay sau đó (lỗi #10) |
| D7 | Không dựng được | Không có nút Tạm ngưng cho DN đang thiết lập, staging không có DN hoạt động |
| D8 | Đạt | Hộp xác nhận "Không mở lại được…", Huỷ không đổi gì |
| D9 | Lỗi | Lỗi #5 và mục lỗi thấp về banner |
| D10 | Lỗi | "Import ban đầu: 0 người" (lỗi #2) |
| E1 | Đạt | Badge Gói = 1. Có thêm ô "Gói mẫu (tuỳ chọn)" ngoài prototype |
| E2 | Đạt | Lỗi dưới từng ô; số chỗ 0 tự thành 1 |
| E3 | Lệch | Dòng phụ thiếu "· n nội dung"; header "Gói (n)" tách khỏi bảng; cột "Chỗ đang giữ / mua" xuống dòng |
| E4 | Đạt | Gợi ý "Đang giữ X", tag đỏ "Vượt 1 từ 11/12/2026", thanh đỏ, danh sách và ô số liệu cập nhật (sau tải lại, lỗi #12) |
| E5 | Đạt | Lý do bắt buộc; mã phụ lục không bắt buộc |
| E6 | Lỗi | Chuyển 1 người thành công nhưng cờ vượt không xoá (lỗi #5). Ô chọn người chỉ có tên, không có email (trùng tên không phân biệt được) |
| E7 | Lỗi | Lỗi #4. Mã xác nhận không bắt buộc (spec §10.4 có `confirmationRef`) |
| E8 | Không dựng được | Không tạo được gói hết hạn |
| F1 | Lỗi | Lỗi #1 |
| F2 | Lệch | Cột "Thêm lúc" thay "Đang có trong nhiệm vụ" (API không trả số liệu này) |
| F3, F4, F5 | Không dựng được | Chặn bởi F1 |
| G1 | Lỗi | Lỗi #2, #3 |
| G2 | Lệch | Thiếu "Theo cột goi trong file"; ghi chú "Chưa áp dụng tự động — API import chưa nhận gói đích" không đúng thực tế (người import được tính vào gói); tên file đè link "Tải file mẫu" |
| G3 | Chưa kiểm | Không bấm tải file mẫu |
| G4 | Đạt | 5 lỗi đúng lý do từng dòng, email trùng chỉ báo ở lần 2 (tên vẫn vỡ dấu do lỗi #3) |
| G5 | Đạt | Dòng vượt bị từ chối "Vượt số chỗ còn lại trong gói hiện tại…"; ô "còn 5 chỗ" không cập nhật (lỗi #12) |
| G6 | Lỗi | Từ chối đúng nhưng toast tiếng Anh "The file exceeds the 1,000-row limit per import"; lỗi #7 |
| G7 | Lỗi | Lỗi #6 |
| G8 | Lệch | Từ chối đúng; toast tiếng Anh "The file is invalid or its data could not be read" |
| G9 | Chưa hỗ trợ | Bảng chỉ ghi lần import trong phiên, có ghi chú |
| H1–H3 | Đạt | 3 nhóm, 9 thông số, mặc định đúng §9.2 |
| H4 | Lệch | Nhập 40 tự kẹp thành 50, không báo lỗi |
| H5 | Lỗi | Lỗi dưới ô chỉ hiện khi bấm Lưu (prototype báo ngay); lỗi #11 |
| H6 | Lệch | Không kiểm client; server 422 hiện tại ô nhưng tiếng Anh "This value conflicts with another setting's effective value" |
| H7 | Đạt | Lưu tắt khi thiếu mã / lý do |
| H8 | Lệch | Lưu được, tag "Ghi đè" + mã; thời gian hiện ISO thô `2026-12-11T10:29:37.131Z`; ô thông tin dưới drawer hiện chữ kỹ thuật "reminder.dueBeforeDays: thay đổi áp dụng theo quy tắc §9.2…" thay cho câu "Áp từ lần chạy nhắc tiếp theo…" |
| H9 | Đạt (một phần) | Gọi `settings/preview`; không có gói quá mốc nên không có cảnh báo khoá. Trường hợp "Lưu và khoá k gói" không dựng được |
| H10 | Đạt | So sánh trước / sau, lý do bắt buộc, về "Mặc định" |
| H11 | Lệch | Như H6 |
| I1 | Lỗi | Lỗi #9 |
| I2 | Lỗi | Lỗi #9 |
| I3 | Chưa hỗ trợ | "Xuất" tắt kèm tooltip |
| J1 | Đạt | Tiêu đề, mô tả, cảnh báo xanh, "Gửi lại đã chọn" tắt khi chưa chọn |
| J2–J4, J6 | Không dựng được | Staging 0 lời mời lỗi (thư tới `@example.com` không bị ghi lỗi) |
| J5 | Đạt | "Không có lời mời lỗi." |

## Ghi chú khác
- Console: nhiều cảnh báo antd 6 (`Drawer width`, `Alert message`, `InputNumber addonAfter` đã deprecated; `message`/`Modal` tĩnh không nhận theme — nên dùng `App.useApp()`).
- Danh sách DN gọi thêm `organizations?limit=200` để đếm gói vượt chỗ ở mỗi lần tải; ổn với quy mô nhỏ, cần API đếm khi số DN tăng.
- Đề xuất bổ sung checklist: G1b (CSV UTF-8 không BOM) và E6b (hết vượt sau chuyển người) thành ca hồi quy cố định.
