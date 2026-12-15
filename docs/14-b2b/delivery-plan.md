# Kế hoạch triển khai B2B phase Web theo cụm

- **Nguồn task:** 80 story trên Jira EP-2985 → EP-3064 (Sprint 47), liên kết với EP-2978.
  - BE: Đoàn Tuấn Mạnh.
  - FE: Thanh Tan Truong.
- **Môi trường dev BE:** xem `dev-setup-b2b.md` (Bước 0, làm trước cụm C0).
- **Spec:** `b2b-spec.md` (§10 API, §12 màn, §15 thứ tự).

## Vòng làm việc của mỗi cụm

1. **BE:**
   - API + migration-v1 (chỉ thêm);
   - unit test service (jest theo file, không chạy cả suite);
   - Swagger.
2. **Deploy:** nhánh tích hợp `feat/b2b` lên staging.
3. **FE:** làm màn theo Swagger, gọi `https://staging.api.weupbook.com`.
4. **Ghép:** QA trên staging bằng Browser MCP, đối chiếu prototype `design/`.
5. **Test:** Playwright luồng chính của cụm. Ghi kết quả QA vào `qa/`.

**Song song:**
- Hai người chạy lệch nhau một cụm: BE làm cụm N trong khi FE làm cụm N−1.
- Package player (phần FE của C3) không phụ thuộc BE nên làm từ sớm.

## Các cụm

| Cụm | BE | FE | Test cuối cụm |
|---|---|---|---|
| **C0 Nền tảng, vào cổng** | EP-2985 Kong verify JWT `/b2b/*`; EP-2986 CORS, `B2B_WEB_URL`, dry-run mail; EP-2987 xem lời mời; EP-2988 job hết hạn lời mời | EP-3037 ngữ cảnh DN; EP-3038 khung app; EP-3039 `/invite/[token]`; EP-3041 trạng thái; EP-3035 popup không gian; EP-3036 thay allowlist | Mời → nhận lời mời → vào `/o/{slug}` đúng màn đầu theo vai trò |
| **C1 HR — Nhân sự** | EP-2990 → EP-2997 | EP-3050 → EP-3054 | HR import → mời → gắn gói; `LAST_ADMIN`, `SEAT_LIMIT_REACHED` |
| **C2 Chương trình, giao học** | EP-2998 → EP-3001 | EP-3055, EP-3056 | Soạn chương trình → giao phòng ban → danh sách chưa được giao |
| **C3 Học tập, player** | EP-3002 → EP-3008 | EP-3029 → EP-3034 (player, làm sớm); EP-3042 → EP-3045 | Học video / ebook / audio; tiến độ nhiều thiết bị; giờ học; hồi quy trình học B2C |
| **C4 Đánh giá** | EP-3009 → EP-3012 | EP-3046 → EP-3049 | Quiz quá hạn do server chặn; nộp bài → chấm → nộp lại |
| **C5 Báo cáo, thông báo, job** | EP-3013 → EP-3018; EP-2989 bounce | EP-3057, EP-3058; EP-3040 chuông | Số liệu báo cáo khớp; export không chạy công thức; nhắc đúng mốc |
| **C6 Tồn đọng CMS** | EP-3019 → EP-3026 | EP-3059 → EP-3062 | Chạy lại `qa/cms-checklist.md`, cập nhật `qa/cms-report.md` |
| **C7 Kiểm thử tổng** | EP-3027 E2E core; EP-3028 tải (chờ Q09) | EP-3063, EP-3064 Playwright | Luồng U01–U17 trên staging |

## Chiến lược nhánh

**Nhánh tích hợp cố định cho mỗi repo (chốt 14/12/2026):** nhánh cụm chỉ để code ở máy local, xong thì merge về nhánh tích hợp và xoá nhánh cụm.

| Repo | Nhánh tích hợp | Nhánh cụm (local) | Gộp |
|---|---|---|---|
| `elearning-core-service` (BE) | `feat/b2b` | `feat/b2b-c<N>-<tên>` cắt từ `feat/b2b` | merge vào `feat/b2b` → deploy staging; `feat/b2b` vào `main` khi phát hành |
| `elearning-fe` (FE) | `feat/b2b-lms` | `feat/b2b-c<N>-<tên>` cắt từ `feat/b2b-lms` | merge vào `feat/b2b-lms`. Không đổi hành vi / giao diện học của web B2C (`apps/web`); `@elearning/player` chỉ dùng cho cổng |
| `elearning-cms` | `feat/b2b` | `feat/b2b-c<N>-<tên>` cắt từ `feat/b2b` | merge vào `feat/b2b` |
| `elearning-authentication-service` | — | chỉ mở khi có story auth | — |

**Vì sao không dùng một nhánh chung:**
- 80 story trên 2 người sẽ thành PR rất lớn, khó review.
- Nhánh sống lâu lệch dần với `main`, trong khi B2C vẫn đổi hằng ngày.
- Không rollback được riêng từng phần.
- Tên cụm giống nhau giữa BE và FE giúp ghép cặp nhánh, PR và story dễ hơn.

**Quy ước:**
- Commit ghi key Jira của các story trong cụm.
- Merge nhánh cụm về nhánh tích hợp ngay khi cụm qua test; cụm sau cắt từ nhánh tích hợp mới nhất.
- Migration chỉ thêm, tên file có mã cụm.
- Không commit `.env` có giá trị thật.
