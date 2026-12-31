# Cách dùng tài liệu này

Tài liệu hướng dẫn dùng **WeUp for Business**, không gian học tập của doanh nghiệp trên WeUp (phiên bản Web). Mỗi chương viết cho một vai trò; chương 2 kể các luồng làm việc từ đầu đến cuối, xuyên qua nhiều vai trò.

Ảnh trong tài liệu dùng dữ liệu mẫu (doanh nghiệp giả "Công ty An Phát" và các doanh nghiệp thử nghiệm); tên người và email trong ảnh là giả.

| Bạn là | Đọc chương |
|---|---|
| Nhân viên WeUp phụ trách khách hàng doanh nghiệp (vận hành CMS) | 1, 2, 3, 9, 10, 11 |
| HR (quản trị doanh nghiệp) | 1, 2, 4, 5, 9, 10, 11 |
| Manager (quản lý phòng ban) | 1, 4, 6, 7, 11 |
| Nhân viên (người học) | 1, 4, 7, 11 |
| CEO / Ban điều hành | 1, 4, 8, 11 |

**Tra nhanh: tôi muốn…**

| Việc | Ai làm | Ở đâu |
|---|---|---|
| Tạo doanh nghiệp, thêm gói, mời HR đầu tiên, bàn giao | WeUp | CMS → Doanh nghiệp (B2B) → Doanh nghiệp |
| Gia hạn, đổi số chỗ, huỷ gói | WeUp | CMS → tab Gói |
| Đổi ngưỡng hoàn thành, mốc nhắc học | HR | Cổng → Cấu hình |
| Đổi ân hạn vượt chỗ, hạn link mời | WeUp | CMS → tab Cấu hình |
| Thêm nhân viên, gửi lại lời mời, gắn gói | HR | Cổng → Nhân sự |
| Tạo phòng ban, chọn Manager | HR | Cổng → Phòng ban |
| Soạn quiz, soạn chương trình học | HR | Cổng → Chương trình |
| Giao học cho phòng ban / từng người | HR | Cổng → Giao học |
| Chấm bài thực hành | Manager, HR | Cổng → Chờ chấm |
| Xem tiến độ, xuất báo cáo | HR, Manager, CEO | Cổng → Báo cáo / Nhóm của tôi / Tổng hợp |
| Học nhiệm vụ được giao | Nhân viên | Cổng → Hôm nay |

# 1. Giới thiệu

## WeUp for Business là gì

WeUp for Business cho mỗi doanh nghiệp một **không gian riêng** trên WeUp để:

- quản lý nhân sự học và số chỗ đã mua;
- soạn chương trình học từ sách, khoá học, podcast, sách nói của WeUp, kèm quiz và bài thực hành;
- giao học cho phòng ban hoặc từng người, theo dõi tiến độ, chấm bài;
- xem báo cáo, xuất file.

Mua bán, gia hạn, huỷ gói diễn ra **ngoài hệ thống** (hợp đồng). WeUp ghi nhận kết quả trên CMS; hệ thống chỉ thực thi quyền.

## Một tài khoản, hai không gian

Nhân viên dùng **chính tài khoản WeUp cá nhân** (email hoặc Google) để vào không gian doanh nghiệp. Hai không gian tách riêng:

- **Cá nhân** (`weupbook.com`, `weupbook.vn`): sách và khoá học tự mua.
- **Doanh nghiệp** (`business.weupbook.com`): nội dung công ty cấp, nhiệm vụ, báo cáo.

Tiến độ học, ghi chú, kết quả trong không gian doanh nghiệp **không** lẫn với không gian cá nhân. Rời công ty không ảnh hưởng sách tự mua.

## Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Doanh nghiệp | Khách hàng của WeUp for Business. Có **mã** nội bộ và **slug** dùng trong đường dẫn `business.weupbook.com/o/{slug}`. |
| Gói | Quyền sử dụng đã ký hợp đồng: số chỗ, danh sách nội dung, ngày hiệu lực. Một doanh nghiệp có thể có **nhiều gói cùng hiệu lực**, mỗi gói có nhóm người riêng. |
| Chỗ | Một suất trong một gói, gắn với một người. Người học chỉ học được nội dung của gói mình giữ chỗ. |
| Lời mời | Email kèm link mời một người vào doanh nghiệp. Link dùng một lần, có hạn (mặc định 14 ngày). |
| Phòng ban | Nhóm người để giao học và để Manager quản lý. |
| Bộ câu hỏi quiz | Bộ câu hỏi trắc nghiệm do HR soạn, chỉ dùng trong doanh nghiệp đó. |
| Chương trình | Chuỗi nội dung + quiz / bài thực hành có thứ tự, có phiên bản. HR chọn cho học tự do hoặc bắt buộc học theo thứ tự. |
| Đợt giao | Một lần HR giao một chương trình hoặc một nội dung cho danh sách người. |
| Nhiệm vụ | Việc học bắt buộc của một người, sinh ra từ đợt giao; có hạn và trạng thái. |
| Giờ học | Thời gian thật sự tương tác với nội dung (xem mục 10.2), không phải thời lượng của nội dung. |

## Vai trò

| Vai trò | Ở đâu | Làm được gì |
|---|---|---|
| WeUp vận hành | CMS | Tạo doanh nghiệp, gói, nội dung gói, mời HR đầu tiên, bàn giao, cấu hình theo hợp đồng, tạm ngưng / lưu trữ / khôi phục. |
| HR | Cổng | Toàn doanh nghiệp: nhân sự, lời mời, phòng ban, quiz, chương trình, giao học, cấu hình học và nhắc hạn, báo cáo, xuất file; chấm bài chưa có người chấm. |
| Manager | Cổng | Phòng ban được phân công: chấm bài, xem nhóm, báo cáo phòng ban. |
| Nhân viên | Cổng | Học nhiệm vụ của mình, học tự chọn trong Kho học, làm quiz, nộp bài. |
| CEO / Ban điều hành | Cổng | Báo cáo toàn doanh nghiệp, xem bài nộp của từng người (chỉ đọc, mỗi lần xem có ghi nhật ký), xuất file. |

Một người có thể có **nhiều vai trò** (ví dụ HR kiêm Nhân viên). Menu bên trái hiện đủ các nhóm tương ứng; không cần chuyển "chế độ". Mọi vai trò đều học được nếu đang giữ chỗ trong một gói hiệu lực.

# 2. Bức tranh toàn cảnh

## Sơ đồ đầu – cuối

```mermaid title="Vòng đời một doanh nghiệp trên WeUp for Business"
flowchart TB
  subgraph S1["Khởi tạo (một lần)"]
    direction LR
    A["Ký hợp đồng"] --> B["WeUp tạo DN, gói, nội dung trên CMS"] --> C["WeUp mời HR đầu tiên"] --> D["HR thiết lập: phòng ban, nhân sự, quiz, chương trình"] --> E["WeUp bàn giao, gửi lời mời"]
  end
  subgraph S2["Vận hành hằng ngày"]
    direction LR
    F["Nhân viên nhận lời mời"] --> G["HR giao học"] --> H["Nhân viên học, làm quiz, nộp bài"] --> I["Manager chấm, phản hồi"] --> J["Báo cáo, xuất file"]
  end
  S1 --> S2
  S2 --> K{"Hết hạn hợp đồng?"}
  K -- "Gia hạn" --> S2
  K -- "Không gia hạn" --> L["Chế độ chỉ xem"]
```

## Danh sách luồng

Mỗi luồng gồm **ai làm**, **các bước**, **kết quả**, **lỗi hay gặp**.

| Luồng | Nội dung | Vai trò | Ở mục |
|---|---|---|---|
| F1 | Từ hợp đồng tới bàn giao | WeUp | 3.2 – 3.6 |
| F2 | HR đầu tiên nhận lời mời và thiết lập | HR | 5.1 |
| F3 | Đưa nhân viên vào doanh nghiệp | HR, Nhân viên | 5.3, 4.2 |
| F4 | Soạn quiz và chương trình | HR | 5.5, 5.6 |
| F5 | Giao học và theo dõi đợt giao | HR | 5.7 |
| F6 | Học tới khi hoàn thành nhiệm vụ | Nhân viên | 7 |
| F7 | Chấm bài, yêu cầu làm lại, nộp lại | Manager, Nhân viên | 6.1, 7.6 |
| F8 | Báo cáo và xuất file | HR, Manager, CEO | 5.8, 6.3, 8 |
| F9 | Gia hạn, đổi chỗ, huỷ gói, chuyển người | WeUp, HR | 3.3, 9 |
| F10 | Tạm ngưng, lưu trữ, khôi phục; người rời công ty | WeUp, HR | 3.8, 9 |
| F11 | Đổi không gian, về Cá nhân, đăng xuất, đổi ngôn ngữ | Mọi vai trò | 4.3 – 4.6 |

# 3. WeUp vận hành trên CMS

Phần B2B trên CMS nằm ở menu **Doanh nghiệp (B2B)**, gồm hai màn **Doanh nghiệp** và **Lời mời lỗi**. Cần quyền B2B trong Phân quyền.

## 3.1 Danh sách doanh nghiệp

![Danh sách doanh nghiệp](img/cms-01-danh-sach-dn.jpg)

- Bốn thẻ đầu trang: **Đang hoạt động**, **Đang thiết lập**, **Gói vượt chỗ**, **Lời mời lỗi**.
- Bảng có cột **Trạng thái**, **Gói hiệu lực**, **Chỗ đang giữ / mua**, **Cần chú ý** (ví dụ "Chờ bàn giao"), **HR đầu tiên**, **Cập nhật**.
- Tìm theo tên hoặc mã; lọc theo trạng thái. Bấm **Xem** hoặc tên doanh nghiệp để mở chi tiết.

Chi tiết doanh nghiệp có 6 tab: **Tổng quan & bàn giao** (sau bàn giao: **Tổng quan**), **Gói**, **Nội dung gói**, **Import ban đầu**, **Cấu hình**, **Nhật ký**.

## 3.2 Luồng F1 – Từ hợp đồng tới bàn giao

**Ai làm:** WeUp vận hành. **Cần có trước:** hợp đồng đã ký (mã hợp đồng, số chỗ, danh sách nội dung, ngày hiệu lực), email HR đầu tiên của khách hàng.

**Bước 1 – Tạo doanh nghiệp.** Bấm **Tạo doanh nghiệp**, nhập:

- **Tên doanh nghiệp**;
- **Mã** (mã nội bộ, ví dụ `MH-SM`) và **Slug** (chữ thường không dấu, số, gạch ngang; tạo đường dẫn `business.weupbook.com/o/{slug}`);
- **Logo** (tuỳ chọn, PNG hoặc SVG ≤ 512 KB; hiện cao 24px cạnh logo WeUp trên cổng);
- **Người liên hệ phía doanh nghiệp** (tên, email).

Bấm **Tạo**. Doanh nghiệp ở trạng thái **Đang thiết lập**.

![Tạo doanh nghiệp](img/cms-02-tao-dn.jpg){width=full}

> Mã và slug chỉ sửa được khi doanh nghiệp còn **Đang thiết lập**. Sau bàn giao chúng bị khoá để link cổng không bị hỏng.

**Bước 2 – Thêm gói** (tab **Gói** → **Thêm gói**): chọn **Gói mẫu** (tuỳ chọn) hoặc nhập **Mã hợp đồng**, **Tên gói**, **Số chỗ mua**, **Hiệu lực từ / tới**. Một doanh nghiệp có thể có nhiều gói; mỗi gói có nhóm người riêng.

![Thêm gói](img/cms-06-them-goi.jpg){width=45%}

**Bước 3 – Thêm nội dung vào gói** (tab **Nội dung gói** → chọn gói → **Thêm nội dung**). Modal liệt kê sản phẩm theo loại (Khoá học, Sách điện tử, Sách nói, Podcast, Tài liệu); tìm theo tên hoặc SKU, tick nhiều mục, bấm **Thêm nội dung**. Mục đã có trong gói hiện nhãn "Đã có trong gói". Chỉ sản phẩm đang **Active** mới hiện.

![Thêm nội dung vào gói](img/cms-17-them-noi-dung.jpg)

**Bước 4 – (Tuỳ chọn) Import ban đầu** (tab **Import ban đầu**): xem mục 3.5.

**Bước 5 – Mời HR đầu tiên** (tab Tổng quan → **Mời HR đầu tiên**): nhập **Email HR**, **Họ tên**, bấm **Gửi lời mời**. HR nhận email và vào cổng ở chế độ **Đang thiết lập** để chuẩn bị phòng ban, nhân sự, chương trình trước khi bàn giao (luồng F2, mục 5.1). Nút này ẩn khi đã có HR được mời hoặc đã nhận lời mời; cần gửi lại thì dùng nút **Gửi lại** ở dòng "HR đầu tiên nhận lời mời".

![Mời HR đầu tiên](img/cms-19-moi-hr-dau-tien.jpg){width=45%}

**Bước 6 – Kiểm điều kiện và bàn giao.** Khung **Điều kiện bàn giao** hiện:

- Thông tin doanh nghiệp đủ (mã, slug, người liên hệ);
- Có gói hiệu lực;
- Nội dung gói;
- HR đầu tiên nhận lời mời;
- Import ban đầu (**tuỳ chọn**, không chặn bàn giao).

![Tổng quan và bàn giao](img/cms-03-tong-quan-ban-giao.jpg)

Khi đủ 4 điều kiện bắt buộc, nút **Bàn giao & gửi {n} lời mời** bật. Bấm, xác nhận trong hộp thoại. Hệ thống:

- chuyển doanh nghiệp sang **Hoạt động**;
- gửi lời mời cho mọi người đã import mà chưa được mời;
- mở quyền học cho nhân viên.

**Kết quả:** doanh nghiệp **Hoạt động**; HR thấy Tổng quan đầy đủ; nhân viên nhận email mời. Bàn giao không hoàn tác được.

**Lỗi hay gặp:**

| Thấy | Vì sao | Làm gì |
|---|---|---|
| "Chưa bàn giao được: Nội dung gói, HR đầu tiên nhận lời mời" | Thiếu điều kiện | Thêm nội dung vào gói; nhắc HR mở email mời (hoặc **Gửi lại**). |
| "Mã doanh nghiệp đã tồn tại" / "Slug doanh nghiệp đã tồn tại" | Trùng doanh nghiệp khác | Đổi mã / slug. |
| "Slug chỉ gồm chữ thường không dấu, số và dấu gạch ngang" | Slug sai dạng | Sửa slug. |
| "Logo chỉ nhận file PNG hoặc SVG" / "Logo tối đa 512 KB" | File logo không hợp lệ | Xuất lại logo. |

## 3.3 Gói và chỗ

![Tab Gói](img/cms-05-goi.jpg)

Mỗi dòng gói có **Trạng thái** (Hiệu lực, Đã huỷ, Hết hạn…), **Chỗ đang giữ / mua**, **Hiệu lực**, và các thao tác:

- **Gia hạn / đổi chỗ**: đổi **Số chỗ đã mua**, **Hiệu lực tới**, kèm **Mã xác nhận / phụ lục hợp đồng** và **Lý do** (bắt buộc). Trước – sau được lưu vào lịch sử gói. Giảm số chỗ dưới số đang giữ sẽ bật **cờ vượt chỗ** (mục 9.3), không tự thu hồi chỗ.
- **Chuyển người**: chuyển chỗ từ gói này sang gói khác (chọn từ danh sách hoặc tất cả người trong gói). Chỉ chuyển chỗ; tiến độ, bài nộp, kết quả vẫn giữ theo người. Người mất quyền với nội dung không có ở gói mới. Gói mới không tự nhận người, dùng Chuyển người để đưa người từ gói cũ sang.
- **Huỷ gói**: chọn **Ngày hiệu lực** huỷ, **Mã xác nhận ngoài hệ thống** và **Lý do** (cả hai bắt buộc). Từ ngày đó người trong gói không học được nội dung của gói, kể cả phiên đang mở; HR / CEO vẫn xem báo cáo.
- **Lịch sử** (gói đã huỷ): danh sách người từng giữ chỗ, ngày cấp, ngày thu hồi.

![Gia hạn / đổi số chỗ](img/cms-07-gia-han-doi-cho.jpg){width=48%} ![Chuyển người](img/cms-08-chuyen-nguoi.jpg){width=48%}

![Huỷ gói](img/cms-09-huy-goi.jpg){width=48%}

![Lịch sử chỗ của gói](img/cms-10-lich-su-goi.jpg){width=60%}

## 3.4 Nội dung gói

![Nội dung gói](img/cms-16-noi-dung-goi.jpg)

- Chọn gói ở góc phải để xem nội dung của gói đó. Cột **Đang có trong nhiệm vụ** cho biết nội dung đang được giao.
- **Gỡ** một nội dung: hộp xác nhận nêu **ảnh hưởng** (số người, nhiệm vụ, chương trình). Người không còn nội dung này ở gói khác sẽ bị chặn học tiếp; tiến độ giữ nguyên; nhiệm vụ chuyển sang **"Ngừng cấp nội dung"** và không tính vào tỉ lệ hoàn thành. Bấm **Giữ lại** để huỷ, **Gỡ nội dung** để gỡ.

![Gỡ nội dung khỏi gói](img/cms-18-go-noi-dung.jpg){width=60%}

## 3.5 Import ban đầu

![Import ban đầu](img/cms-11-import-ban-dau.jpg)

Cùng quy trình với tab Import của HR trên cổng (mục 5.3). Khác biệt: người được import ở trạng thái **Chưa gửi mời**; lời mời gửi khi bàn giao.

1. Kiểm **Gắn vào gói** (gói hiệu lực của doanh nghiệp và số chỗ còn lại).
2. Bấm **Tải file mẫu**, điền danh sách. Giữ đúng tên cột ở dòng đầu; thứ tự cột không quan trọng. File `.csv` (UTF-8) hoặc `.xlsx`, tối đa 2 MB, tối đa 1.000 dòng.
3. Kéo file vào ô tải lên. Hệ thống kiểm tra từng dòng (trùng trong file, đã là thành viên, phòng ban, vai trò, số chỗ).
4. Xem trước kết quả theo dòng, xác nhận. Dòng vượt số chỗ còn lại bị từ chối ở bước xem trước. Tải **file lỗi** để sửa và import lại; chạy lại không tạo trùng.

Bảng **Lần import** bên phải lưu các lần đã chạy (Chưa xác nhận / Hoàn tất, số dòng, số lỗi).

## 3.6 Sửa thông tin doanh nghiệp

Tab Tổng quan → **Sửa**: tên, mã, slug (chỉ khi Đang thiết lập), logo, người liên hệ, email, số điện thoại, ghi chú.

![Sửa thông tin doanh nghiệp](img/cms-15-sua-thong-tin.jpg){width=45%}

## 3.7 Cấu hình riêng theo hợp đồng

![Tab Cấu hình, khối doanh nghiệp tự đổi](img/cms-12-cau-hinh.jpg)

Chín thông số có **mặc định của hệ thống**. Tab Cấu hình chia hai khối theo người được đổi.

**WeUp cấu hình.** Khi hợp đồng của một doanh nghiệp khác mặc định, WeUp **ghi đè** cho riêng doanh nghiệp đó:

| Thông số | Mặc định |
|---|---|
| Ân hạn vượt chỗ | 30 ngày |
| Nhắc HR trước khi khoá gói vượt chỗ | 7 và 1 ngày |
| Nhắc gói sắp hết hiệu lực | 30 và 7 ngày |
| Hạn link mời | 14 ngày |

**Doanh nghiệp tự cấu hình (chỉ xem).** Năm thông số về hoàn thành học, nhắc học và chấm bài do HR đổi trên cổng (mục 5.10). CMS hiện giá trị đang áp dụng và nguồn: **HR đặt** hoặc **Mặc định**. Giá trị WeUp đã ghi đè trước đây vẫn áp dụng và ghi **Ghi đè**, tới khi HR đổi.

![WeUp cấu hình, cuối tab](img/cms-21-cau-hinh-weup.jpg)

Để ghi đè, bấm **Ghi đè** ở một dòng, nhập **Giá trị cho doanh nghiệp này** (trong khoảng cho phép), **Mã hợp đồng / phụ lục**, **Lý do**, rồi **Lưu ghi đè**. Cột **Nguồn** đổi từ "Mặc định" sang "Ghi đè". Muốn bỏ ghi đè thì bấm **Về mặc định**. Mỗi lần đổi đều vào Nhật ký với giá trị trước và sau.

![Ghi đè cho doanh nghiệp](img/cms-13-ghi-de-cau-hinh.jpg){width=45%}

Lưu ý khi đổi:

- **Ân hạn vượt chỗ**: giảm ân hạn có thể khoá ngay các gói đang vượt; CMS cảnh báo "{gói} sẽ ngừng cấp quyền học ngay khi lưu" và yêu cầu xác nhận. Mốc nhắc vượt chỗ phải nhỏ hơn ân hạn.
- **Hạn link mời**: chỉ áp cho lời mời gửi sau khi đổi.

## 3.8 Tạm ngưng, lưu trữ, khôi phục (luồng F10, phía WeUp)

Khung **Thao tác** ở tab Tổng quan:

- **Tạm ngưng doanh nghiệp** (khi đang Hoạt động): mọi thành viên bị chặn vào cổng ngay; dữ liệu giữ nguyên. **Mở lại doanh nghiệp** để dùng tiếp.
- **Lưu trữ**: dùng khi khách hàng ngừng hẳn. Phải gõ đúng câu **"Xác nhận lưu trữ doanh nghiệp {tên doanh nghiệp}"** thì nút Lưu trữ mới bật. Mọi thành viên mất quyền vào ngay; dữ liệu được giữ theo chính sách.
- **Khôi phục doanh nghiệp** (chỉ hiện khi đã Lưu trữ): gõ đúng câu **"Xác nhận khôi phục doanh nghiệp {tên doanh nghiệp}"**. Doanh nghiệp đã bàn giao trước khi lưu trữ trở lại **Hoạt động**, thành viên vào lại được ngay; doanh nghiệp lưu trữ khi còn Đang thiết lập về lại **Đang thiết lập** và cần bàn giao lại.

![Hộp xác nhận lưu trữ (khôi phục dùng cùng kiểu hộp, câu xác nhận khác)](img/cms-04-luu-tru.jpg){width=60%}

Thành viên của doanh nghiệp bị tạm ngưng / lưu trữ thấy trang chặn (mục 4.7).

## 3.9 Nhật ký

![Nhật ký thao tác](img/cms-14-nhat-ky.jpg)

Tab **Nhật ký** ghi mọi thao tác nhạy cảm trên doanh nghiệp: ai làm, lúc nào, nội dung (kèm trước – sau và lý do nếu có). Lọc **Từ ngày – Đến ngày**, bấm **Xuất** để tải file.

## 3.10 Lời mời lỗi

![Lời mời lỗi](img/cms-20-loi-moi-loi.jpg)

Màn **Lời mời lỗi** gom lời mời gửi không thành công ở mọi doanh nghiệp. Lọc theo doanh nghiệp và lý do; tick nhiều dòng rồi **Gửi lại đã chọn**. HR của doanh nghiệp cũng thấy và gửi lại được trên cổng. Lỗi "Hộp thư không tồn tại" thường do sai email trong file import: sửa email rồi import lại, không cần gửi lại nhiều lần.

# 4. Vào cổng doanh nghiệp (mọi vai trò)

Cổng doanh nghiệp: **`business.weupbook.com`**. Cổng không có form đăng nhập riêng: đăng nhập luôn diễn ra ở web WeUp cá nhân, rồi tự chuyển sang cổng.

## 4.1 Nhận lời mời (luồng F3, phía người được mời)

**Ai làm:** người được HR (hoặc WeUp) mời. **Cần có trước:** email mời từ WeUp.

1. Mở email mời, bấm link. Trang lời mời hiện tên doanh nghiệp, email được mời (đã che bớt) và tài khoản đang đăng nhập.
2. Nếu chưa đăng nhập: hệ thống đưa bạn tới trang đăng nhập WeUp (email, Google, hoặc đăng ký mới bằng **đúng email được mời**), xong thì quay lại trang lời mời.
3. Bấm **Chấp nhận lời mời**.
4. Màn "Bạn đã tham gia {doanh nghiệp}" hiện ra; bấm nút **Vào trang …** để mở màn đầu theo vai trò của bạn (Nhân viên: **Vào trang Hôm nay**).

![Trang lời mời](img/01-chung-loi-moi-hop-le.png){width=60%}

![Nhận lời mời thành công](img/04-chung-loi-moi-thanh-cong.png){width=55%}

**Lỗi hay gặp:**

- **Email đăng nhập không khớp lời mời**: bạn đang đăng nhập bằng email khác email được mời. Bấm **Đăng xuất và đăng nhập email được mời**. Nếu email công việc đã đổi, nhờ HR gửi lời mời tới email mới.
- **Lời mời đã hết hạn**: link mời có hạn (mặc định 14 ngày). Liên hệ HR để được gửi lời mời mới.

![Email không khớp](img/02-chung-loi-moi-sai-email.png){width=48%} ![Lời mời hết hạn](img/03-chung-loi-moi-het-han.png){width=48%}

Nếu HR đã giao học cho bạn từ trước khi bạn nhận lời mời, chuông thông báo sẽ có một tin tóm tắt "Bạn có N nhiệm vụ được giao", bấm vào để mở Lộ trình.

## 4.2 Vào từ web WeUp cá nhân

Khi tài khoản thuộc ít nhất một doanh nghiệp (hoặc có lời mời đang chờ), menu tài khoản trên web WeUp có mục **Không gian doanh nghiệp**. Bấm vào sẽ mở hộp **"Bạn muốn vào không gian nào?"**: chọn **Cá nhân** hoặc tên doanh nghiệp (kèm vai trò của bạn). Doanh nghiệp đang bị khoá hiện mờ kèm lý do; lời mời đang chờ có nút xem lời mời.

![Menu tài khoản trên web WeUp](img/web-01-menu-khong-gian-dn.jpg)

![Chọn không gian](img/web-02-popup-chon-khong-gian.jpg){width=60%}

Có thể lưu thẳng địa chỉ `business.weupbook.com/o/{slug}` (bookmark). Mở lại khi còn phiên web thì vào thẳng, không cần đăng nhập lại.

## 4.3 Màn đầu tiên và bố cục

Vào doanh nghiệp, mỗi người mở màn theo vai trò cao nhất: **HR → Tổng quan**, **Manager → Chờ chấm**, **CEO → Tổng hợp**, còn lại → **Hôm nay**.

![Bố cục cổng: thanh trên và menu trái](img/05-chung-man-dau-hom-nay.png)

- **Thanh trên:** logo WeUp, logo và tên doanh nghiệp (thuộc nhiều doanh nghiệp thì bấm để đổi), nhãn "Không gian doanh nghiệp", **Về Cá nhân**, chuông thông báo, avatar (menu tài khoản).
- **Menu trái** chia nhóm theo vai trò: **Học tập** (Hôm nay, Lộ trình của tôi, Kho học), **Quản lý nhóm** (Chờ chấm, Nhóm của tôi), **Quản trị** (Tổng quan, Nhân sự, Phòng ban, Chương trình, Giao học, Báo cáo), **Báo cáo** của CEO (Tổng hợp). Mỗi người chỉ thấy mục mình có quyền. **Thu gọn menu** để lấy chỗ; khi mở trình học menu tự thu gọn.

## 4.4 Thông báo

Bấm chuông để xem thông báo mới nhất (giao học, nhắc hạn, quá hạn, bài được chấm, nhận bài nộp, gói sắp hết hạn, vượt chỗ…); chấm xanh là chưa đọc. **Đánh dấu tất cả đã đọc**; **Xem tất cả** mở trang **Thông báo** với lọc **Tất cả** / **Chưa đọc**. Bấm một thông báo để tới đúng màn liên quan.

Thông báo chỉ hiện trong cổng (cập nhật mỗi phút); WeUp không gửi email nhắc học. Email chỉ dùng cho lời mời.

![Chuông thông báo](img/07-chung-chuong-thong-bao.png){width=60%}

![Trang Thông báo](img/08-chung-trang-thong-bao.png)

## 4.5 Menu tài khoản: ngôn ngữ, về Cá nhân, đăng xuất (luồng F11)

Bấm avatar:

- **Về không gian Cá nhân**: quay về web WeUp, giữ nguyên phiên;
- **Ngôn ngữ** → **Tiếng Việt** / **English**: đổi ngôn ngữ toàn cổng (cả trình học);
- **Đăng xuất**: chỉ đăng xuất khỏi không gian doanh nghiệp; web cá nhân vẫn đăng nhập. Trang sau đăng xuất cho chọn **Tiếp tục với tài khoản WeUp** hoặc **Dùng tài khoản khác**.

![Menu tài khoản và ngôn ngữ](img/06-chung-menu-tai-khoan-ngon-ngu.png){width=75%}

## 4.6 Trên điện thoại

Cổng dùng được trên trình duyệt điện thoại. Menu trái thành ngăn kéo (nút ☰); nhóm Học tập có thanh điều hướng dưới **Hôm nay** / **Lộ trình** / **Kho học**. Bảng của màn quản trị đổi thành danh sách thẻ.

![Hôm nay trên điện thoại](img/12-chung-mobile-hom-nay.png){width=40%} ![Menu ngăn kéo](img/13-chung-mobile-menu.png){width=40%}

## 4.7 Khi bị chặn

| Bạn thấy | Nghĩa là |
|---|---|
| "{Doanh nghiệp} đang tạm ngưng sử dụng WeUp" / "đã ngừng sử dụng WeUp" | WeUp tạm ngưng hoặc lưu trữ doanh nghiệp. Kết quả học vẫn được lưu. |
| "Gói học của {doanh nghiệp} đã kết thúc" | Mọi gói đã hết; nhân viên chờ doanh nghiệp gia hạn. |
| "Bạn không còn là thành viên của doanh nghiệp này" | HR đã cho bạn rời, hoặc bạn chưa chấp nhận lời mời. |

Mọi trang chặn có nút **Về không gian Cá nhân**; sách tự mua không bị ảnh hưởng.

![Doanh nghiệp tạm ngưng](img/09-chung-chan-dn-tam-ngung.png){width=48%} ![Gói đã kết thúc](img/10-chung-chan-goi-ket-thuc.png){width=48%}

# 5. HR – Quản trị doanh nghiệp

## 5.1 Luồng F2 – Lần đầu vào cổng: thiết lập

**Ai làm:** HR đầu tiên. **Cần có trước:** WeUp đã tạo doanh nghiệp, gói và mời bạn (mục 3.2).

1. Nhận lời mời (mục 4.1). Bạn vào **Tổng quan** ở chế độ **Đang thiết lập**.
2. Khối **Thiết lập doanh nghiệp** liệt kê việc cần làm; mỗi bước tự đánh dấu khi có dữ liệu:
   - **Tạo phòng ban** (mục 5.4);
   - **Import nhân viên** (mục 5.3, không bắt buộc);
   - **Tạo chương trình đầu tiên** (mục 5.6);
   - **Chờ WeUp bàn giao** (việc phía WeUp).
3. Khi WeUp bàn giao, doanh nghiệp chuyển sang Hoạt động; checklist biến mất, những người đã import nhận email mời, mọi chức năng mở đầy đủ.

![Checklist thiết lập](img/15-hr-tong-quan-thiet-lap.png)

Trong lúc thiết lập, chưa giao học và chưa gửi lời mời cho nhân viên được (trừ lời mời HR đầu tiên do WeUp gửi).

## 5.2 Tổng quan

![Tổng quan](img/14-hr-tong-quan.png)

- **Việc cần xử lý**: lời mời gửi lỗi (**Gửi lại**), bài chờ chấm quá 3 ngày (**Xem bài chờ**; đổi số ngày ở mục 5.10), người chưa có gói (**Gắn gói**), bài chưa có người chấm, import lỗi, gói vượt chỗ (kèm số ngày còn lại trước khi khoá).
- **Chỗ theo gói**: đã mua / đang giữ / còn lại của từng gói, tỉ lệ kích hoạt (người đã nhận lời mời / người được mời). **Xem người** mở Nhân sự lọc theo gói.
- **Tiến độ nhiệm vụ**: hoàn thành, đúng hạn, quá hạn; **Báo cáo chi tiết**.
- **Giờ học thực tế**; **Xem theo tuần, phòng ban**.
- Nút nhanh **Import nhân viên**, **Giao học**.

## 5.3 Nhân sự (luồng F3, phía HR)

![Danh sách thành viên](img/16-hr-nhan-su-thanh-vien.png)

Ba tab: **Thành viên**, **Lời mời**, **Import**. Đầu trang hiện số chỗ từng gói.

**Thêm một người**

1. **Thêm một người** → nhập **Email công việc** (người đó đăng nhập WeUp bằng đúng email này), **Họ và tên**, **Mã nhân viên** (tuỳ chọn), **Phòng ban**, **Vai trò**, **Gói**.
2. Bấm **Thêm**. Hệ thống giữ chỗ trong gói và gửi lời mời ngay: "Đã thêm {tên} và gửi lời mời."

Nếu gói hết chỗ: "Gói … đã hết chỗ (còn 0 chỗ, cần 1). Gỡ người khác khỏi gói hoặc liên hệ WeUp để tăng số chỗ." Người đã rời doanh nghiệp: nhập đúng email cũ để thêm lại.

![Thêm một người, gói hết chỗ](img/20-hr-them-mot-nguoi-het-cho.png){width=45%}

**Thao tác trên một người** (nút … cuối dòng):

- **Gắn / gỡ gói**: người học chỉ mở được nội dung của gói mình được gắn. Gỡ gói trả lại chỗ, giữ nguyên tiến độ.
- **Đổi vai trò, phòng ban**: vai trò **Nhân viên**, **Manager**, **HR / Admin**, **CEO** (chọn nhiều); phòng ban chọn nhiều, phòng ban đầu tiên là phòng ban chính. Nhiệm vụ đã giao vẫn giữ khi đổi phòng ban.
- **Tạm ngưng** / **Kích hoạt lại**: tạm ngưng giữ chỗ, người đó không vào được cổng.
- **Cho rời doanh nghiệp**: trả chỗ; người đó mất quyền vào không gian doanh nghiệp.

Lọc **Chưa có gói** để tìm người cần gắn gói. Không gỡ được HR cuối cùng: "Doanh nghiệp cần ít nhất một HR đang hoạt động…".

![Menu thao tác, lọc Chưa có gói](img/17-hr-nhan-su-chua-co-goi-thao-tac.png)

![Gắn / gỡ gói](img/18-hr-nhan-su-gan-go-goi.png){width=48%} ![Đổi vai trò, phòng ban](img/19-hr-nhan-su-doi-vai-tro-phong-ban.png){width=48%}

**Lời mời**

Tab **Lời mời** liệt kê lời mời theo **trạng thái gửi** (Đã gửi, chờ nhận / Gửi lỗi / Hết hạn…), thời điểm gửi và hạn link. Thao tác **Gửi lại** (tạo link mới) hoặc **Huỷ** (xác nhận **Huỷ lời mời**; chỗ được trả về gói). **Gửi lời mời cho người chưa được mời** gửi cho những người import khi còn thiết lập.

![Lời mời](img/21-hr-nhan-su-loi-moi.png)

**Import nhiều người** (tab **Import** hoặc nút **Import file**)

1. **Chọn gói**: gắn mọi người trong file vào một gói, hoặc dùng cột `package_code` trong file cho từng người. Bấm **Tải file mẫu** nếu chưa có (cột `email`, `full_name`, `employee_code`, `roles`, `department_name`, `package_code`).
2. **Tải file**: `.csv` (UTF-8) hoặc `.xlsx`, tối đa 2 MB, tối đa 1.000 dòng. Giữ đúng tên cột ở dòng đầu; thứ tự cột không quan trọng.
3. **Kiểm tra**: hệ thống đọc file (vài giây).
4. **Xem trước**: số người sẽ thêm, dòng hợp lệ / lỗi, số chỗ cần và còn của từng gói. Lọc **Dòng lỗi**; **Tải file lỗi** để sửa và import lại. Bấm **Thêm {n} người**.
5. **Kết quả**: "Đã thêm {n} người"; lời mời gửi ngay. Ai chưa gửi được lời mời thì bấm **Gửi lại lời mời**.

![Import – chọn gói](img/22-hr-import-b1-chon-goi.png)

![Import – tải file](img/23-hr-import-b2-tai-file.png)

![Import – xem trước](img/24-hr-import-b4-xem-truoc.png)

![Import – kết quả](img/25-hr-import-b5-ket-qua.png)

Import chạy lại cùng file không tạo trùng. Dòng vượt số chỗ còn lại bị từ chối ngay ở bước xem trước.

## 5.4 Phòng ban

![Phòng ban](img/26-hr-phong-ban.png)

- **Thêm phòng ban**, **Sửa** tên, **Phân công Manager**, **Ngưng dùng**, **Xoá** (chỉ khi phòng ban không còn người và dữ liệu).
- Manager chấm bài và xem tiến độ người trong phòng. Đổi Manager có hiệu lực ngay.
- Phòng ban chưa có Manager được cảnh báo: bài nộp của người trong phòng vào mục **Chưa có người chấm** để HR chấm thay (mục 5.9).

![Sửa phòng ban, chọn Manager](img/27-hr-phong-ban-sua-manager.png){width=50%}

## 5.5 Luồng F4 (phần 1) – Soạn quiz

**Chương trình** → **Bộ câu hỏi quiz** → **Soạn quiz**.

1. Đặt **Tên quiz**, mô tả (tuỳ chọn).
2. Với mỗi câu: chọn loại **Một đáp án** hoặc **Nhiều đáp án**, nhập nội dung, các lựa chọn (tối đa 10), đánh dấu đáp án đúng. Câu nhiều đáp án: người học phải chọn đủ và chỉ đáp án đúng.
3. **Thêm câu hỏi** (tối đa 200 câu); có thể nhân bản, đổi thứ tự, xoá câu.
4. Bấm **Tạo quiz** (quiz đã có: **Lưu quiz**). Thanh lưu luôn ở cuối màn khi có thay đổi chưa lưu.

![Soạn quiz](img/28-hr-quiz-soan.png)

Quiz chỉ dùng trong doanh nghiệp của bạn. Sửa quiz không ảnh hưởng lần làm đã bắt đầu.

**Nhập câu hỏi từ Excel.** Dùng khi quiz có nhiều câu. Mỗi file là câu hỏi của một quiz.

1. Ở màn soạn quiz bấm **Nhập từ Excel** (hoặc **Tạo từ Excel** ở danh sách quiz).
2. Bấm **Tải file mẫu**, điền mỗi dòng một câu vào sheet đầu tiên:

| Cột | Cách điền |
|---|---|
| Câu hỏi | Bắt buộc, tối đa 2.000 ký tự |
| Loại câu | **Một đáp án** hoặc **Nhiều đáp án**; để trống thì hệ thống suy từ số đáp án đúng |
| Lựa chọn A … Lựa chọn J | Từ 2 đến 10 lựa chọn, điền liền nhau từ A |
| Đáp án đúng | Chữ cái của lựa chọn: `B`, hoặc `A, C` nếu có nhiều đáp án |

3. **Chọn file** (`.xlsx` hoặc `.csv` UTF-8, tối đa 2 MB). Hệ thống báo số câu hợp lệ và từng dòng lỗi kèm lý do.
4. Nếu quiz đã có câu hỏi, chọn **Thêm vào sau các câu đang có** hoặc **Thay toàn bộ câu đang có**.
5. Bấm **Nhập {n} câu**. Câu hỏi được đưa vào màn soạn; xem lại rồi bấm **Tạo quiz** / **Lưu quiz**. Chưa bấm lưu thì chưa có gì thay đổi.

![Nhập câu hỏi từ Excel, có dòng lỗi](img/72-hr-quiz-nhap-excel.png){width=70%}

Dòng lỗi không được nhập; sửa trong file rồi nhập lại. Mỗi quiz tối đa 200 câu. Điểm đạt, số lần làm, thời gian không nằm trong file mà đặt khi đưa quiz vào chương trình (mục 5.6).

## 5.6 Luồng F4 (phần 2) – Soạn và phát hành chương trình

**Chương trình** → **Tạo chương trình**.

1. Khung trái **Kho nội dung của gói**: lọc theo loại, bấm **+ Thêm** để đưa nội dung vào chương trình. Kho gồm nội dung của mọi gói đang hiệu lực.
2. Khung phải **Nội dung chương trình**: kéo thả hoặc dùng mũi tên để sắp thứ tự; bỏ tick **Bắt buộc** cho mục không bắt buộc. Mặc định người học được học theo thứ tự nào cũng được; muốn bắt buộc đúng thứ tự thì xem phần dưới.
3. **Thêm quiz**: chọn quiz, đặt **Điểm đạt** (mặc định 80%), **Số lần làm** (3), **Số câu mỗi lần** (15), **Thời gian** (20 phút).
4. **Thêm bài thực hành**: nhập **Tiêu đề** và **Hướng dẫn** (người học cần làm gì, nộp gì, tiêu chí đạt); người học nộp văn bản hoặc tệp, Manager chấm.
5. **Lưu nháp** bất cứ lúc nào. Xong thì **Phát hành phiên bản {n}**.

![Soạn chương trình](img/29-hr-chuong-trinh-soan.png)

![Thêm quiz vào chương trình](img/30-hr-chuong-trinh-them-quiz.png){width=48%} ![Phát hành phiên bản](img/31-hr-chuong-trinh-phat-hanh.png){width=48%}

**Bắt buộc học theo thứ tự.** Hai công tắc độc lập, mặc định tắt:

- **Học theo thứ tự** (cả chương trình): xong mục trước mới mở mục sau. Ví dụ xong khoá C mới học được khoá D.
- **Học lần lượt từng bài** (ở từng khoá học trong chương trình): xong bài A mới mở bài B.

![Bật Học theo thứ tự và Học lần lượt từng bài](img/73-hr-chuong-trinh-hoc-theo-thu-tu.png)

| Mục đứng trước | Mục sau mở khi |
|---|---|
| Khoá học, sách, sách nói, podcast, tài liệu | Người học hoàn thành, hoặc dùng kết quả đã có |
| Quiz | Đạt, hoặc đã hết số lần làm |
| Bài thực hành | Đã nộp bài, không cần chờ chấm |
| Mục không bắt buộc | Không chặn mục sau |

Lưu ý:

- Người hết lượt quiz mà chưa đạt vẫn học tiếp được, nhưng chương trình **không hoàn thành** và sẽ báo quá hạn. Cân nhắc số lần làm và điểm đạt trước khi phát hành.
- Kiểm tra nội dung trước khi phát hành: một bài hoặc mục không mở được sẽ chặn các phần sau.
- Chỉ áp dụng cho phiên bản phát hành sau khi bật và đợt giao mới. Đợt đã giao giữ nguyên cách học cũ.
- Giao nội dung lẻ không có hai công tắc này. Muốn khoá bài của một khoá học thì tạo chương trình chỉ có khoá đó.

Phiên bản đã phát hành không sửa được. Sửa tiếp sẽ tạo bản nháp mới; đợt giao mới dùng phiên bản mới nhất, đợt giao cũ giữ phiên bản lúc giao.

## 5.7 Luồng F5 – Giao học

**Giao học** → **Tạo đợt giao**. Wizard 4 bước, khung **Xem trước** bên phải cập nhật theo lựa chọn.

1. **Nội dung giao**: **Chương trình** (chọn một chương trình đã phát hành) hoặc **Một nội dung lẻ** (chọn từ kho; có thể **Kèm quiz** / **Kèm bài thực hành**, khi đó nhiệm vụ hoàn thành khi xong nội dung và đạt mọi mục kèm).
2. **Người nhận**: **Theo phòng ban** (tick phòng ban) và / hoặc **Chọn từng người** (tìm theo tên, email, mã nhân viên).
3. **Hạn hoàn thành**: **Số ngày kể từ lúc giao** hoặc **Ngày cố định**. Quá hạn vẫn học được, chỉ bị đánh dấu quá hạn.
4. **Tuỳ chọn**: **Cho công nhận kết quả cũ** (người đã học nội dung trước ngày giao tự bấm "Dùng kết quả đã có").
5. Kiểm **Xem trước**: số người sẽ được giao, và **người bị bỏ qua** theo lý do (không có chỗ trong gói chứa nội dung, đã có nhiệm vụ này, không còn trong doanh nghiệp).
6. Bấm **Giao cho {n} người**, xác nhận. Đợt giao chạy nền; người nhận được thông báo trong cổng.

![Giao chương trình theo phòng ban, xem trước người bị bỏ qua](img/32-hr-giao-hoc-chuong-trinh-phong-ban.png)

![Kèm quiz cho nội dung lẻ](img/33-hr-giao-hoc-noi-dung-le-kem-quiz.png){width=60%}

![Chọn từng người](img/34-hr-giao-hoc-chon-tung-nguoi.png)

![Xác nhận giao](img/35-hr-giao-hoc-xac-nhan.png){width=60%}

Người nhận được **chốt tại lúc giao**: người vào phòng ban sau đó không tự có nhiệm vụ.

**Theo dõi đợt giao.** Mở đợt ở danh sách **Giao học**:

- tab **Nhiệm vụ**: từng người, phòng ban lúc giao, hạn, trạng thái. Menu … có **Đổi hạn riêng** (kèm lý do, lưu lịch sử) và **Gỡ nhiệm vụ** (giữ dấu vết, không tính vào báo cáo);
- tab **Bị bỏ qua lúc giao**: ai bị bỏ qua và vì sao;
- tab **Chưa được giao**: người trong phòng ban đã chọn nhưng chưa có nhiệm vụ của đợt (vào phòng ban sau ngày giao, hoặc bị bỏ qua do thiếu gói). Bấm **Giao bổ sung cho {n} người**.

![Chi tiết đợt giao](img/36-hr-dot-giao-chi-tiet.png)

![Đổi hạn riêng](img/37-hr-dot-giao-doi-han-rieng.png){width=50%}

![Chưa được giao](img/38-hr-dot-giao-chua-duoc-giao.png)

Một nội dung được giao nhiều lần (nhiều đợt) không tạo nhiệm vụ thừa; hạn hiển thị là hạn gần nhất.

## 5.8 Luồng F8 – Báo cáo và xuất file (HR)

![Báo cáo](img/39-hr-bao-cao.png)

1. Chọn kỳ (mặc định tháng hiện tại, tính các nhiệm vụ có hạn tới hôm nay), phòng ban, gói; tick **Gồm người đã rời** nếu cần.
2. Đọc các chỉ số: **Hoàn thành**, **Đúng hạn**, **Quá hạn**, **Kích hoạt**, **Giờ học thực tế**; **Tình trạng nhiệm vụ**; **Theo phòng ban**; **Xu hướng** theo tuần / tháng; **Quiz và bài nộp**; **Nhiệm vụ theo người** (bấm **Chỉ người này** để lọc một người).
3. **Xuất file** → chọn **Nhiệm vụ theo người** hoặc **Tổng hợp chỉ số**, định dạng **Excel (.xlsx)** hoặc **CSV (UTF-8)** → **Xuất file**. File tạo ở nền; khi xong, nút **Tải về** hiện ở **Lần xuất gần đây** và có thông báo.

![Lần xuất gần đây, Tải về](img/40-hr-bao-cao-tai-ve.png)

Số liệu trên màn và trong file xuất dùng cùng truy vấn, cùng bộ lọc. File xuất dùng chung trong doanh nghiệp (người có quyền xuất đều thấy), giữ 7 ngày; link tải hiệu lực 10 phút, cấp mới mỗi lần bấm **Tải về**. Mỗi lần xuất tối đa 100.000 dòng; vượt thì file có cảnh báo ở dòng đầu, hãy lọc hẹp kỳ hoặc phòng ban.

## 5.9 Chấm bài chưa có người chấm

Bài nộp của người thuộc phòng ban chưa có Manager vào màn **Chờ chấm** của HR, lọc **Chưa có người chấm**. Cách chấm giống Manager (mục 6.1).

## 5.10 Cấu hình

**Cấu hình** (menu Quản trị). Năm thông số áp dụng cho toàn doanh nghiệp:

| Nhóm | Thông số | Mặc định | Khoảng cho phép | Có hiệu lực |
|---|---|---|---|---|
| Hoàn thành học | Ngưỡng nghe / xem để hoàn thành | 90% | 50–100% | Từ lần lưu tiến độ tiếp theo; bài đã hoàn thành giữ nguyên |
| Nhắc học và chấm bài | Coi là sắp hết hạn khi còn | 7 ngày | 1–30 | Ngay |
| | Nhắc trước hạn học | 7 và 1 ngày | 1–3 mốc, mỗi mốc 1–30 | Từ lần gửi nhắc tiếp theo; mốc đã gửi không gửi lại |
| | Nhắc quá hạn, tối đa một lần mỗi | 7 ngày | 1–30 | Từ lần gửi nhắc tiếp theo |
| | Báo bài chờ chấm lâu khi quá | 3 ngày | 1–14 | Ngay |

![Cấu hình](img/70-hr-cau-hinh.png)

Bấm **Sửa** ở một dòng, nhập giá trị, lưu. Dòng đã đổi có nhãn **Đã chỉnh**; bấm **Về mặc định** để bỏ. Mỗi lần đổi đều vào nhật ký của doanh nghiệp, WeUp xem được.

![Sửa mốc nhắc trước hạn](img/71-hr-cau-hinh-sua.png){width=50%}

HR chỉnh được khi doanh nghiệp đang thiết lập hoặc đang hoạt động, không chỉnh được khi mọi gói đã hết. Các thông số về gói và lời mời (ân hạn vượt chỗ, nhắc hết gói, hạn link mời) theo hợp đồng, liên hệ WeUp nếu cần đổi.

# 6. Manager – Quản lý nhóm

## 6.1 Luồng F7 – Chấm bài

**Ai làm:** Manager của phòng ban. **Cần có trước:** người trong phòng đã nộp bài thực hành.

1. Mở **Chờ chấm** (màn đầu của Manager). Bài xếp **cũ nhất trước**; nhóm "Chờ quá 3 ngày" (số ngày do HR đặt, mục 5.10) và "Đang chờ"; nhãn **Nộp sau hạn** cho bài nộp trễ. Lọc theo người nộp, chương trình. Bấm **Chấm bài cũ nhất** hoặc mở một bài.
2. Đọc bài làm, **Mở tệp** đính kèm. Lượt xem bài nộp của người khác được ghi nhật ký.
3. Chọn **Kết quả**:
   - **Đạt**: hoàn thành mục này;
   - **Cần làm lại**: người học nộp lại lần tiếp theo;
   - **Chưa đạt**: kết thúc, không nộp lại.
4. Viết **Nhận xét** (bắt buộc với Cần làm lại và Chưa đạt). Bấm **Gửi kết quả**. Màn tự chuyển sang bài kế tiếp; **Để sau, xem bài tiếp theo** để bỏ qua.

![Chờ chấm](img/41-manager-cham-bai.png)

![Cần làm lại mà chưa có nhận xét](img/42-manager-can-lam-lai-thieu-nhan-xet.png)

**Kết quả:** người học thấy kết quả và nhận xét ngay (Hôm nay, Lộ trình, chuông). Với Cần làm lại, người học nộp lại (mục 7.6) và bài quay lại hàng Chờ chấm.

Nếu người học đã nộp lại trong lúc bạn đang chấm bài cũ, hệ thống báo không sửa được kết quả cũ nữa; chấm lần nộp mới.

## 6.2 Nhóm của tôi

![Nhóm của tôi](img/43-manager-nhom-cua-toi.png)

Danh sách người trong phòng ban bạn phụ trách: trạng thái, nhiệm vụ xong, quá hạn, giờ học, bài chờ chấm. Bấm một người để xem từng nhiệm vụ (hạn, trạng thái, tiến độ, giờ học) và **Bài nộp**; có thể chấm ngay tại đây.

![Bài nộp của một người](img/44-manager-nhom-mot-nguoi.png){width=40%}

## 6.3 Báo cáo phòng ban

Manager xem **Báo cáo** trong phạm vi phòng ban mình (như mục 5.8, không có xuất file).

# 7. Nhân viên – Học tập

## 7.1 Hôm nay

![Hôm nay](img/05-chung-man-dau-hom-nay.png)

Màn đầu của nhân viên, theo thứ tự:

1. **Quá hạn và sắp hết hạn** (còn ≤ 7 ngày): nhiệm vụ cần làm trước, nút **Bắt đầu** / **Học tiếp**.
2. **Đang học dở**: mở đúng bài đang học.
3. **Phản hồi mới** từ Manager (**Xem nhận xét**).
4. **Giờ học tuần này**: chỉ tính thời gian bạn thật sự xem, đọc hoặc nghe trong cổng doanh nghiệp.

Nếu bạn không còn chỗ trong gói hiệu lực nào: "Bạn chưa có gói học hiệu lực… liên hệ HR để được gắn gói. Tiến độ và kết quả cũ vẫn được giữ."

![Chưa có gói học hiệu lực](img/60-learner-chua-co-goi-hieu-luc.png)

## 7.2 Lộ trình của tôi

![Lộ trình của tôi](img/45-learner-lo-trinh.png)

Nhiệm vụ công ty giao, lọc **Tất cả**, **Đang học**, **Quá hạn**, **Đã hoàn thành**, **Đã gỡ / ngừng**. Học tự chọn ở Kho học không tính vào đây.

Mở một nhiệm vụ để xem hạn, ngày giao, số mục bắt buộc đã xong và danh sách mục. **Thứ tự khuyến nghị** nghĩa là học theo thứ tự nào cũng được; **Thứ tự học** nghĩa là HR yêu cầu học lần lượt. Mỗi mục có nút riêng: **Học** / **Học tiếp** (nội dung), **Làm quiz** / **Làm lại (còn n lần)** (quiz), **Nộp bài** (bài thực hành).

![Chi tiết nhiệm vụ](img/46-learner-lo-trinh-chi-tiet.png)

**Khi nhiệm vụ yêu cầu học lần lượt:** mục chưa tới lượt có biểu tượng khoá và ghi rõ cần làm gì, ví dụ *Hoàn thành "Kỹ năng giao tiếp" để mở.* Quiz mở mục sau khi bạn đạt hoặc đã hết lượt làm; bài thực hành chỉ cần nộp, không phải chờ chấm. Mục đã bắt đầu thì không bị khoá lại.

![Lộ trình học theo thứ tự](img/74-learner-lo-trinh-theo-thu-tu.png)

**Dùng kết quả đã có:** nếu bạn đã học xong nội dung đó trước ngày giao và HR cho phép, bấm **Dùng kết quả đã có** để tính hoàn thành mà không học lại. Quiz và bài thực hành vẫn phải làm mới.

![Dùng kết quả đã có](img/47-learner-dung-ket-qua-da-co.png)

## 7.3 Kho học

Nội dung trong các gói bạn được gắn. Lọc theo loại (Khoá học, Sách điện tử, Sách nói, Podcast, Tài liệu) và theo gói; bấm **Học**. Học tự chọn không tính vào nhiệm vụ; nếu sau đó được giao, tiến độ trước ngày giao chỉ được tính khi HR cho "công nhận kết quả cũ".

![Kho học](img/48-learner-kho-hoc-loc-loai.png)

## 7.4 Luồng F6 – Học nội dung

Mở nội dung từ Hôm nay, Lộ trình hoặc Kho học. Trình học tự chọn theo loại; tiến độ lưu tự động, mở lại học tiếp đúng chỗ, trên mọi thiết bị.

**Khoá học**

- Mục lục chương → bài bên phải, có % tiến độ; trên điện thoại mở bằng nút mục lục.
- Bài **video**: tự hoàn thành khi xem tới ngưỡng (mặc định 90%); có chọn chất lượng, tốc độ, toàn màn hình, chế độ rạp (thu mục lục).
- Bài **audio**, **PDF**: nghe tới ngưỡng / mở tới trang cuối. Lật trang PDF bằng nút, phím ← →, hoặc cuộn chuột khi đã tới mép trang.
- Bài **YouTube**, **tài liệu Office**, **bài viết**: bấm **Đã xem xong** / **Đã đọc xong** (bài viết phải cuộn tới cuối mới bật nút). Bài YouTube không lưu vị trí xem.
- **Bài trước** / **Bài tiếp theo**; dòng gợi ý dưới bài cho biết điều kiện hoàn thành.
- Nếu khoá yêu cầu **học lần lượt từng bài**, bài chưa tới lượt có biểu tượng khoá trong mục lục và tự mở khi bạn học xong bài trước.

![Trình học khoá học](img/49-learner-trinh-hoc-khoa-hoc.png)

![Khoá học lần lượt: bài 2 còn khoá](img/75-learner-trinh-hoc-bai-khoa.png)

![Trên điện thoại](img/50-learner-trinh-hoc-mobile.png){width=40%} ![Mục lục trên điện thoại](img/51-learner-trinh-hoc-mobile-muc-luc.png){width=40%}

**Sách điện tử**

- Lật trang (phím mũi tên, vuốt, nút hai bên), thanh trượt trang, **Mục lục**, **Phóng to**, **Chuyển sang nền tối**, chế độ đọc tập trung, toàn màn hình.
- Bôi đen một đoạn để **highlight và ghi chú**; xem lại ở panel **Ghi chú**. Ghi chú là của riêng bạn.
- Hoàn thành khi tới trang cuối: "Đã hoàn thành sách điện tử này".

![Sách điện tử](img/61-learner-ebook.png)

![Nền tối](img/62-learner-ebook-nen-toi.png)

![Highlight và ghi chú](img/63-learner-ebook-ghi-chu.png)

**Sách nói**

- Tên chương lớn, thanh thời gian cả cuốn chia theo chương (bấm để nhảy chương), danh sách chương (trạng thái, tài liệu kèm).
- Điều khiển: chương trước / sau, lùi / tới 10 giây, tốc độ (nhớ cho lần sau).
- **Thu nhỏ** để nghe tiếp khi chuyển sang màn khác: thanh nghe nhỏ neo ở đáy mọi màn cổng.
- Chương hoàn thành khi nghe tới ngưỡng; sách xong khi đủ chương.

![Sách nói](img/64-learner-sach-noi.png)

![Thanh nghe thu nhỏ](img/65-learner-sach-noi-thu-nho.png)

**Podcast**: một bản ghi audio hoặc video, cùng bảng điều khiển như sách nói; hoàn thành khi nghe / xem tới ngưỡng. Phím media của máy (tai nghe, bàn phím) điều khiển được trình nghe.

![Podcast](img/66-learner-podcast.png)

## 7.5 Luồng F6 (tiếp) – Làm quiz

1. Từ Lộ trình bấm **Làm quiz**. Màn quy tắc cho biết số câu, thời gian, điểm đạt, số lần còn lại, hạn nhiệm vụ.
2. Bấm **Bắt đầu làm bài** (mỗi lần bắt đầu tính một lượt). Đồng hồ chạy theo hệ thống: đóng trang thời gian vẫn tính, hết giờ bài tự nộp.
3. Chọn đáp án; câu trả lời **tự lưu** ("Đã lưu"). Dùng **Câu trước** / **Câu sau**, **Đánh dấu xem lại**, bảng số câu.
4. **Nộp bài**, xác nhận.
5. Xem kết quả: điểm, **Đạt** / **Chưa đạt**, câu đúng, điểm cao nhất, số lần còn được làm. Đáp án đúng không hiện để giữ công bằng cho lần sau.

![Màn trước khi làm](img/52-learner-quiz-bat-dau.png)

![Đang làm, tự lưu](img/53-learner-quiz-dang-lam.png)

![Kết quả đạt](img/54-learner-quiz-ket-qua-dat.png)

![Chưa đạt, hết lượt](img/55-learner-quiz-ket-qua-chua-dat.png)

Điểm cao nhất được tính. Hết lượt thì nút thành **Đã hết lượt làm**; cần thêm lượt hãy liên hệ Manager hoặc HR.

![Hết lượt làm](img/56-learner-quiz-het-luot.png)

## 7.6 Luồng F6 / F7 – Nộp bài thực hành

1. Từ Lộ trình bấm **Nộp bài**. Đọc **Đề bài**.
2. Viết **Bài làm** (bản nháp tự lưu trên máy) và / hoặc đính kèm **Tệp**: PDF, DOCX, XLSX, PPTX, PNG, JPG; tối đa 20 MB mỗi tệp, tối đa 5 tệp. Tệp không hỗ trợ bị báo lỗi ngay tại ô chọn tệp.
3. Bấm **Nộp bài**. Bài chuyển sang **Chờ chấm**; trong lúc chờ bạn vẫn học tiếp các mục khác.
4. Khi Manager chấm:
   - **Đạt**: mục hoàn thành;
   - **Cần làm lại**: đọc **Nhận xét của người chấm**, sửa và bấm **Nộp lại** (lần nộp mới);
   - **Chưa đạt**: kết thúc mục này.

![Tệp không hỗ trợ](img/57-learner-nop-bai-sai-dinh-dang.png)

![Đã nộp, chờ chấm](img/58-learner-nop-bai-cho-cham.png)

![Cần làm lại, nộp lại](img/59-learner-nop-bai-can-nop-lai.png)

**Kết quả luồng F6:** khi mọi mục bắt buộc xong và đạt, nhiệm vụ chuyển **Đã hoàn thành**. Nếu xong sau hạn, nhiệm vụ mang cờ trễ hạn (tính theo lúc bạn làm xong, không theo lúc chấm).

# 8. CEO – Tổng hợp

**Tổng hợp** là màn đầu của CEO.

1. Chọn kỳ và gói. Đọc **Tỉ lệ hoàn thành** (so với kỳ trước), **Đúng hạn**, **Giờ học thực tế** kèm biểu đồ theo kỳ.
2. Bảng **Theo phòng ban** (hoàn thành thấp nhất trước): bấm một phòng ban để xem danh sách người.
3. Bấm **Xem** một người: nhiệm vụ, tiến độ, giờ học và **Bài nộp** ở chế độ **chỉ đọc**. Mỗi lần mở bài nộp được ghi nhật ký (người xem, thời điểm).
4. **Xuất báo cáo**: cùng hộp xuất file như HR (mục 5.8).

![Tổng hợp theo phòng ban](img/67-ceo-tong-hop-phong-ban.png)

![Xem một người, chỉ đọc](img/68-ceo-mot-nguoi-bai-nop.png)

![Xuất file báo cáo](img/69-ceo-xuat-file.png){width=50%}

CEO không chấm bài, không quản trị nhân sự hay giao học. Khi mọi gói đã hết hạn, CEO vẫn xem báo cáo và bài nộp.


# 9. Tình huống trong vòng đời

## 9.1 Gói hết hạn, không gia hạn

Khi không còn gói nào hiệu lực (hết hạn hoặc đã huỷ), doanh nghiệp vào **chế độ chỉ xem**:

- HR, CEO thấy banner "**Chế độ chỉ xem.** Các gói của doanh nghiệp đã kết thúc. Bạn vẫn xem và xuất được báo cáo; muốn học tiếp, liên hệ WeUp để gia hạn." HR vẫn xem báo cáo, xuất file, lịch sử.
- Manager và Nhân viên không vào được không gian doanh nghiệp.
- Gia hạn (WeUp sửa ngày hiệu lực ở tab Gói, mục 3.3) mở lại quyền ngay.

![HR ở chế độ chỉ xem](img/11-chung-hr-che-do-chi-xem.png)

## 9.2 Huỷ gói

WeUp huỷ gói kèm **ngày hiệu lực**. Tới ngày đó, người trong gói không học được nội dung của gói, kể cả khi đang mở trình học. Tiến độ, kết quả cũ giữ nguyên. Người còn chỗ ở gói khác vẫn học được nội dung của gói khác.

## 9.3 Vượt chỗ và ân hạn

Gói bị giảm số chỗ dưới số người đang giữ chỗ thì bị **vượt chỗ**:

1. Danh sách CMS và Tổng quan HR hiện cờ "Vượt chỗ". HR thấy banner "Gói {tên} vượt {n} chỗ, sẽ ngừng cấp quyền học sau {d} ngày".
2. HR được nhắc trước mốc khoá (mặc định 7 và 1 ngày trước).
3. HR gỡ bớt người khỏi gói (mục 5.3) hoặc WeUp tăng số chỗ. Hết vượt thì cờ tự biến mất.
4. Quá ân hạn (mặc định 30 ngày) mà vẫn vượt: gói **ngừng cấp quyền học**. Người học thấy "Gói học đang tạm ngừng cấp quyền học"; tiến độ cũ giữ nguyên. Hết vượt thì tự mở lại.

## 9.4 Tạm ngưng, lưu trữ, khôi phục doanh nghiệp

Xem mục 3.8. Với thành viên: tạm ngưng hoặc lưu trữ → trang chặn "{Doanh nghiệp} đang tạm ngưng sử dụng WeUp" hoặc "{Doanh nghiệp} đã ngừng sử dụng WeUp"; khôi phục → vào lại được ngay, mọi tiến độ, nhiệm vụ còn nguyên.

## 9.5 Người rời công ty

HR mở người đó ở Nhân sự → **Cho rời doanh nghiệp** (mục 5.3):

- chỗ được trả về gói;
- người đó không vào được không gian doanh nghiệp nữa (trang chặn "Bạn không còn là thành viên của doanh nghiệp này"); không gian cá nhân không bị ảnh hưởng;
- báo cáo mặc định **không** gồm người đã rời; bật lọc "Gồm người đã rời" để xem.

Tạm ngưng (thay vì cho rời) giữ chỗ và cho phép kích hoạt lại sau. Không gỡ được HR cuối cùng: doanh nghiệp luôn cần ít nhất một HR đang hoạt động.

## 9.6 Nội dung bị gỡ khỏi gói

Khi WeUp gỡ một nội dung khỏi gói (mục 3.4), người không còn nội dung đó ở gói nào khác:

- không học tiếp được; tiến độ cũ giữ nguyên;
- nhiệm vụ chứa nội dung đó (giao trực tiếp hoặc qua chương trình) chuyển sang **"Ngừng cấp nội dung"**, không tính trễ, không tính vào tỉ lệ hoàn thành.

# 10. Quy tắc nghiệp vụ tóm tắt

## 10.1 Khi nào một nội dung được tính là hoàn thành

| Loại | Hoàn thành khi | Mở lại học tiếp từ |
|---|---|---|
| Bài video (HLS / MP4) | Xem tới ngưỡng nghe / xem (mặc định 90% thời lượng) | Giây đã lưu |
| Bài video YouTube | Bấm "Đã xem xong" | Đầu bài |
| Bài audio | Nghe tới ngưỡng (mặc định 90%) | Giây đã lưu |
| Bài tài liệu PDF | Mở tới trang cuối (kể cả kéo thanh trang / nhảy trang) | Trang đã lưu |
| Bài tài liệu Office | Bấm "Đã đọc xong" | — |
| Bài viết | Cuộn tới cuối bài thì nút "Đã đọc xong" mới bật | Vị trí cuộn |
| Khoá học | Xong mọi bài | Bài gần nhất chưa xong |
| Sách điện tử | Tới trang cuối | Trang đã lưu |
| Sách nói | Mỗi chương nghe tới ngưỡng; sách xong khi đủ chương | Chương + giây |
| Podcast | Nghe / xem tới ngưỡng (mặc định 90%) | Giây đã lưu |
| Quiz | Đạt điểm đạt trong số lần cho phép (lấy điểm cao nhất) | — |
| Bài thực hành | Manager / HR chấm **Đạt** | — |

**Nhiệm vụ** hoàn thành khi xong mọi mục bắt buộc và đạt các quiz / bài thực hành kèm theo. Đã hoàn thành thì không bị lùi. **Trễ hạn** là một cờ, tính theo lúc người học làm xong (không theo lúc chấm); quá hạn vẫn học tiếp được.

**Kết quả cũ:** mặc định tiến độ trước ngày giao không được tính. Nếu HR bật "Cho công nhận kết quả cũ" khi giao, người học tự bấm **"Dùng kết quả đã có"**. Quiz và bài thực hành vẫn phải làm mới.

## 10.2 Giờ học

- Chỉ tính khi trang học đang hiển thị **và** video / audio đang phát, hoặc có thao tác (cuộn, phím, chạm) trong 60 giây gần nhất.
- Hệ thống ghi nhận theo nhịp 30 giây; mở nhiều tab hoặc nhiều thiết bị cùng lúc chỉ tính một lần.
- Tối đa 12 giờ / người / ngày. Ngày tính theo giờ Việt Nam.
- Người học thấy giờ học của mình trên Hôm nay; HR, Manager, CEO thấy trong báo cáo.

## 10.3 Thông số cố định

| Thông số | Giá trị |
|---|---|
| File import | `.csv` (UTF-8) hoặc `.xlsx`, ≤ 2 MB, ≤ 1.000 dòng / lần |
| Tệp bài nộp | pdf, docx, xlsx, pptx, png, jpg; ≤ 20 MB / tệp; ≤ 5 tệp / lần nộp |
| Quiz (HR chỉnh khi giao) | Điểm đạt mặc định 80% (0–100), số lần mặc định 3 (1–10), số câu mặc định 15, thời gian mặc định 20 phút (1–180) |
| Câu hỏi một quiz | Tối đa 200 câu, 2–10 lựa chọn mỗi câu |
| File nhập câu hỏi quiz | `.xlsx` hoặc `.csv` (UTF-8), ≤ 2 MB, mỗi file một quiz |
| Hạn đợt giao | Ngày cố định, hoặc 1–365 ngày kể từ lúc giao |
| File xuất báo cáo | Giữ 7 ngày; link tải hết hạn sau 10 phút; tối đa 100.000 dòng / lần |

Chín thông số khác có mặc định của hệ thống và đổi được theo doanh nghiệp: năm thông số do HR đổi (mục 5.10), bốn thông số do WeUp đổi theo hợp đồng (mục 3.7).

## 10.4 Chế độ truy cập của doanh nghiệp

| Tình trạng | HR | CEO | Manager, Nhân viên |
|---|---|---|---|
| Đang thiết lập (chưa bàn giao) | Chuẩn bị phòng ban, nhân sự, chương trình; xem báo cáo | Chưa vào được | Chưa vào được |
| Hoạt động, có gói hiệu lực | Đầy đủ | Báo cáo, xem bài nộp | Học, làm quiz, nộp bài; Manager chấm |
| Hoạt động, mọi gói đã hết / huỷ | Chỉ xem: báo cáo, xuất file | Báo cáo, xem bài nộp | Không vào được |
| Tạm ngưng hoặc Lưu trữ | Bị chặn | Bị chặn | Bị chặn |

Người học còn cần **giữ chỗ trong một gói hiệu lực** chứa nội dung muốn học.

# 11. Phụ lục

## 11.1 Lỗi thường gặp

| Bạn thấy | Nguyên nhân | Việc cần làm |
|---|---|---|
| "Bạn chưa có gói học hiệu lực, liên hệ HR." | Bạn không giữ chỗ trong gói hiệu lực nào chứa nội dung này | HR gắn gói cho bạn (Nhân sự → gắn gói). Tiến độ cũ vẫn giữ. |
| "Gói học đang tạm ngừng cấp quyền học" | Gói vượt chỗ quá ân hạn | HR gỡ bớt người khỏi gói hoặc liên hệ WeUp tăng chỗ. |
| "Nội dung không còn trong gói học" | Nội dung đã bị gỡ khỏi gói | Liên hệ HR; nhiệm vụ liên quan không tính trễ. |
| "Ngừng cấp nội dung" trên nhiệm vụ | Nội dung của nhiệm vụ đã bị gỡ | Không cần làm gì; nhiệm vụ không tính vào tỉ lệ hoàn thành. |
| "Lời mời đã hết hạn" | Quá hạn link mời (mặc định 14 ngày) hoặc lời mời đã bị huỷ | HR gửi lại lời mời (Nhân sự → Lời mời → Gửi lại). |
| "Không tìm thấy lời mời" | Link đã dùng, bị thu hồi hoặc chép thiếu | Mở email mời mới nhất hoặc nhờ HR gửi lại. |
| Lời mời dành cho email khác | Đang đăng nhập tài khoản khác email được mời | Đăng xuất, đăng nhập đúng email được mời. |
| "Phiên chuyển đã hết hạn" | Link chuyển sang không gian doanh nghiệp chỉ dùng một lần, trong thời gian ngắn | Bấm **Thử lại**. |
| "{Doanh nghiệp} đang tạm ngưng / đã ngừng sử dụng WeUp" | WeUp tạm ngưng hoặc lưu trữ doanh nghiệp | Liên hệ HR; HR liên hệ WeUp. |
| "Bạn không còn là thành viên của doanh nghiệp này" | HR đã cho bạn rời, hoặc chưa chấp nhận lời mời | Liên hệ HR. Không gian Cá nhân không bị ảnh hưởng. |
| "Chế độ chỉ xem…" | Mọi gói đã kết thúc | Liên hệ WeUp để gia hạn. |
| "Gói được chọn đã hết chỗ (còn {n} chỗ, cần {m})" | Gói không đủ chỗ khi thêm / import / gắn gói | Gỡ người khác khỏi gói hoặc liên hệ WeUp tăng chỗ. |
| "Doanh nghiệp cần ít nhất một HR đang hoạt động…" | Đang gỡ vai trò / tạm ngưng / cho rời HR cuối cùng | Thêm hoặc kích hoạt HR khác trước. |
| "Email này đang có trong doanh nghiệp…" | Người này đã là thành viên hoặc đang chờ lời mời | Tìm ở tab Thành viên; lời mời hết hạn thì gửi lại ở tab Lời mời. |
| "File không đúng mẫu hoặc không đọc được…" | File import sai định dạng / mẫu | Dùng file mẫu, `.csv` UTF-8 hoặc `.xlsx`, dòng đầu là tên cột. |
| "Dòng tiêu đề thiếu cột: …" / "Dòng tiêu đề lặp cột: …" | Tên cột ở dòng đầu bị sửa, xoá hoặc trùng | Đặt lại tên cột đúng như file mẫu. |
| "File CSV không phải UTF-8…" | Excel lưu CSV bằng bảng mã cũ | Lưu lại dạng **CSV UTF-8** hoặc `.xlsx`. |
| "Mục này chưa mở: bạn cần xong mục đứng trước trong lộ trình…" | Chương trình yêu cầu học theo thứ tự | Mở Lộ trình, làm mục được ghi ở dòng khoá. |
| "Bài này chưa mở: bạn cần học xong bài trước…" | Khoá yêu cầu học lần lượt từng bài | Học xong bài trước; nếu vừa học xong thì tải lại trang. |
| Nhập quiz: "Dòng tiêu đề thiếu cột: …" | Tên cột trong file bị sửa hoặc xoá | Dùng đúng tên cột như file mẫu. |
| Nhập quiz: "Đáp án đúng phải ghi bằng chữ cái…" | Ô Đáp án đúng ghi nội dung thay vì chữ cái | Ghi `B`, hoặc `A, C` nếu có nhiều đáp án. |
| "Đã hết giờ làm bài, bài được chấm theo các câu đã lưu…" | Quiz hết giờ | Xem kết quả; còn lượt thì làm lại. |
| "Bạn đã dùng hết số lần làm quiz này…" | Hết lượt | Điểm cao nhất vẫn được tính; cần thêm lượt thì liên hệ HR. |
| "Người học đã nộp lại sau kết quả này nên không sửa được nữa…" | Đang chấm bài cũ trong khi người học đã nộp lại | Chấm lần nộp mới trong Chờ chấm. |
| "Bạn không có quyền thực hiện thao tác này." | Vai trò không có quyền | Nhờ người có vai trò phù hợp. |
| Trình đọc sách: "Lỗi tải tài liệu – Tệp sách hiện chưa mở được…" | Tệp sách không còn hoặc lỗi mạng | Bấm **Thử lại**; vẫn lỗi thì báo HR. |

## 11.2 Câu hỏi thường gặp

**Tôi có cần tạo tài khoản mới để vào không gian doanh nghiệp không?** Không. Dùng tài khoản WeUp đang có (hoặc đăng ký mới bằng đúng email được mời).

**Rời công ty thì sách tôi tự mua có mất không?** Không. Không gian Cá nhân tách riêng.

**HR / Manager có xem được ghi chú, highlight của tôi trong sách không?** Không. Ghi chú, highlight là dữ liệu riêng của bạn.

**Quá hạn rồi có học tiếp được không?** Được. "Quá hạn" chỉ là cờ trong báo cáo.

**Tôi học trên hai thiết bị, tiến độ có bị đè không?** Không. Hệ thống lấy tiến độ xa nhất; vị trí đang xem theo lần cập nhật mới nhất.

**HR có tự đổi được ngưỡng hoàn thành 90% không?** Được, ở màn **Cấu hình** (mục 5.10), từ 50% đến 100%.

**Bật "Học theo thứ tự" thì người đang học có bị ảnh hưởng không?** Không. Chỉ áp dụng cho phiên bản phát hành sau đó và đợt giao mới.

**Chương trình học theo thứ tự thì có mở nội dung đó trong Kho học được không?** Được, nếu nội dung nằm trong gói của bạn. Học ở Kho học không tính vào nhiệm vụ.

**Một người thuộc hai phòng ban thì báo cáo tính thế nào?** Tổng doanh nghiệp đếm một lần; báo cáo theo phòng ban dùng phòng ban tại thời điểm giao.

## 11.3 Màn hình theo vai trò

| Màn | Nhân viên | Manager | HR | CEO |
|---|---|---|---|---|
| Hôm nay, Lộ trình của tôi, Kho học, trình học, quiz, nộp bài | ✓ | ✓ | ✓ | ✓ (nếu giữ chỗ) |
| Chờ chấm | | ✓ | ✓ (bài chưa có người chấm) | |
| Nhóm của tôi | | ✓ | ✓ | |
| Tổng quan, Nhân sự, Phòng ban, Chương trình, Giao học, Cấu hình | | | ✓ | |
| Báo cáo | | ✓ (phòng ban) | ✓ | |
| Tổng hợp | | | | ✓ |
| Xuất file báo cáo | | | ✓ | ✓ |
| Thông báo | ✓ | ✓ | ✓ | ✓ |
