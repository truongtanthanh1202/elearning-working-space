# Ma trận tương đương trình học: web cá nhân → space doanh nghiệp

Checklist nghiệm thu cho yêu cầu "trang học B2B tối thiểu tương đương web cá nhân" (chốt 18/12/2026).

**Cách làm:** port bản sao code `apps/web` vào `packages/player`, gỡ phụ thuộc B2C. `apps/web` không đổi.
Plan chi tiết: `~/.claude/plans/sau-khi-tr-i-nghi-m-velvety-sun.md` (đợt c15–c22).

**Trạng thái:** `Thiếu` (B2B chưa có) · `Một phần` · `Đạt` · `Bỏ có chủ đích` (không làm ở B2B, có lý do).
Mỗi dòng phải về `Đạt` hoặc `Bỏ có chủ đích` trước khi đóng đợt tương ứng.

Nguồn web ghi theo đường dẫn dưới `elearning-fe/apps/web/src/`. Trạng thái B2B ghi tại thời điểm khảo sát 18/12.

---

## 1. Ebook (đợt c17)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| E1 | Lật trang flipbook (`react-pageflip`), vuốt / chạm | `modules/reader/components/PDFViewerContent.tsx`, `helpers/gestures.ts`, `flipNavigationQueue.ts` | Đạt (c17) | B2B chỉ đổi trang, không có hiệu ứng |
| E2 | Đo tỉ lệ trang 1 trước khi dựng sách, đo bề rộng trang | `PDFViewerContent.tsx:420-455`, `hooks/usePageWidth.ts` | Đạt (c17) | |
| E3 | Tải PDF theo range 256KB + kho byte + làm nóng worker | `helpers/readerRangeTransport.ts`, `pdfByteStore.ts`, `readerPdfSource.ts`, `hooks/useDocumentLoader.ts` | Đạt (c17) | Proxy B2B đã chuyển tiếp `Range` |
| E4 | Render dần (trang thấp / nét, text layer chờ lật xong) | `helpers/pageRenderPolicy.ts`, `canvasSnapshot.ts`, `pdfRenderMetrics.ts` | Đạt (c17) | |
| E5 | Mục lục từ hyperlink, fallback outline; ổn định sau F5 | `hooks/useTableOfContents.ts` + fix fingerprint (HANDOFF.md) | Đạt (c17) | Outline PDF + fix fingerprint; nhánh hyperlink ở web cũng đang tắt |
| E6 | Zoom + pan + pinch, `ZoomControl` nổi | `hooks/useZoomPan.ts`, `usePanDragHandlers.ts`, `helpers/panBoundaries.ts` | Đạt (c17) | B2B chỉ đổi bề rộng 50–200% |
| E7 | Phím ←/→, `<`/`>`, Esc | `hooks/usePageNavigation.ts:178-213` | Đạt (c17) | B2B có ←/→, Esc |
| E8 | Đồng bộ trang lên `#page/N` | `hooks/useHashPageSync.ts` | Đạt (c17) | |
| E9 | Tiến độ: đọc tiếp đúng trang, đồng bộ 30s, hàng đợi offline | `hooks/useReaderProgress.ts`, `useSyncPendingProgress.ts`, `store/pending-sync-store.ts` | Đạt (c17) | B2B có lưu 10s / keepalive, chưa có hàng đợi offline |
| E10 | Theme sáng / tối áp cả khung đọc, nhớ lựa chọn | `components/ReaderThemeToggle.tsx`, `store/reader.store.ts` | Đạt (c17) | B2B chỉ state cục bộ |
| E11 | Fullscreen thật (Fullscreen API) + focus mode có animation | `layout/Header.tsx`, `pages/EbookReaderPage.tsx` | Đạt (c17) | B2B chỉ ẩn toolbar trong card |
| E12 | Thanh trượt trang + % | `components/desktop/PDFSlider.tsx` | Đạt (c17) | |
| E13 | Highlight + ghi chú (popup, danh sách) | `components/HighlightPopup.tsx`, `desktop/DesktopNoteList.tsx`, `hooks/useTextSelection.ts` | Đạt (c17) | Giữ ràng buộc DTO B2B (text ≤ 200, range ≤ 2.000) |
| E14 | Layout mobile: trang đơn khi dọc, xoay ngang, panel mobile | `components/mobile/*`, `hooks/useOrientation*.ts`, `useViewportMode.ts` | Đạt (c17) | |
| E15 | Skeleton, overlay đang tải / lỗi | `ReaderPageSkeleton.tsx`, `PDFLoadingOverlay.tsx`, `PDFErrorOverlay.tsx` | Đạt (c17) | |
| E16 | Panel desktop / mobile tải lười | `components/desktop/lazy.ts`, `mobile/lazy.ts` | Đạt (c17) | |
| E17 | Đổi ngôn ngữ sách (PDF nhiều bản) | `ReaderLanguageSwitcher.tsx`, `helpers/languagePreload.ts` | Bỏ có chủ đích | Nội dung B2B chỉ có một file PDF |
| E18 | Nút "Tóm tắt AI", nút studio mobile, route `/studio` | `layout/Header.tsx:272-279`, `mobile/MobileStudioButton.tsx` | Bỏ có chủ đích | Chốt: ebook B2B không có AI |
| E19 | Gating giá / ghi danh / modal đăng nhập | `hooks/useReaderAccessInfo.ts`, `useReaderFreeEnrollment.ts` | Bỏ có chủ đích | Quyền học B2B theo attempt |
| E20 | Product tour, panel chẩn đoán | `@/modules/product-tour`, `ReaderDiagPanel.tsx` | Bỏ có chủ đích | |
| E21 | Heartbeat `reading`, quy tắc hoàn thành §9.1 | — (riêng B2B) | Đạt | Giữ khi port |

## 2. Khoá học (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| C1 | Video HLS: tốc độ 0.5–2, PiP, AirPlay, fullscreen | `shared/components/common/HlsPlayer/HlsPlayerInner.tsx:25-50` | Một phần | Bản B2B lệch 197 dòng, diff lại |
| C2 | Chọn chất lượng theo level HLS | `HlsPlayerInner.tsx:235-276` | Thiếu | |
| C3 | Theater mode | `HlsPlayerInner.tsx:150`, `modules/course/pages/CourseLearning.tsx` | Thiếu | |
| C4 | Phím tắt toàn cục của player | `HlsPlayerInner.tsx` | Thiếu | |
| C5 | iOS < 17.1 dùng MP4 | `shared/components/common/VideoPlayer/VideoPlayer.tsx` | Đạt | |
| C6 | Outline module / bài (Collapse + % tiến độ) | `modules/course/components/CourseContent/CourseContents.tsx` | Một phần | Viết lại theo web |
| C7 | Outline dạng Drawer trên mobile | `CourseLearning.tsx` | Thiếu | |
| C8 | Xem tiếp đúng giây, lưu 60s, flush khi đổi bài / đóng trang | `CourseLearning.tsx:143-258` | Đạt | |
| C9 | Tự hoàn thành ở ngưỡng, nút bài tiếp theo | `CourseLearning.tsx` | Đạt | Ngưỡng theo DN (`mediaThresholdPct`) |
| C10 | 6 dạng bài (video, YouTube, audio, PDF, Office, bài viết) | `modules/course/components/*`, `DocumentViewer/*` | Đạt | Giữ các sửa B2B §4.5 |
| C11 | Nút "Tóm tắt AI" | `modules/course/layout/Header.tsx:63-70` | Bỏ có chủ đích | |

## 3. Podcast (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| P1 | Video podcast (HLS / YouTube) | `modules/podcast/pages/PodcastListen.tsx` | Đạt | |
| P2 | Audio podcast nghe tiếp khi chuyển trang | `modules/podcast/audio/podcast-audio-engine.ts`, `PodcastAudioBar` | Đạt | B2B: `audio/session.tsx` + `MiniAudioBar` |
| P3 | Media Session API (phím media hệ điều hành) | `podcast-audio-engine.ts:126-140` | Thiếu | |
| P4 | Lưu tiến độ 30s + khi ẩn tab, tốc độ phát | `podcast-audio-engine.ts:95-119, 298` | Một phần | |
| P5 | Tiêu đề, mô tả "Xem thêm", màu nền theo ảnh bìa | `PodcastListen.tsx` | Thiếu | |
| P6 | Lượt xem, thích, chia sẻ | `@/modules/products/modals` | Bỏ có chủ đích | B2B không có API |
| P7 | "Podcast liên quan" | `PodcastRelatedList` | Bỏ có chủ đích | Thay bằng "Mục tiếp theo trong lộ trình" nếu attempt có |
| P8 | Panel "Trợ lý AI" bên phải | `modules/notebook/pages/PodcastListenStudioPage.tsx` (`StudioLayout`) | Bỏ có chủ đích | Chốt: podcast B2B không có AI |

## 4. Sách nói (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| A1 | Trình nghe cỡ lớn + danh sách chương | `modules/audio/components/FullsizeAudioPlayer`, `AudioPlaylist` | Một phần | B2B có `AudiobookPlayer` riêng |
| A2 | Tốc độ phát nhớ theo người dùng | `modules/audio/store/useAudioPlayerStore.ts` | Thiếu | |
| A3 | Nghe tiếp khi chuyển trang (mini bar) | `GlobalAudioPlayer`, `AudioPlayerBar` | Đạt | |
| A4 | Media Session API | — | Thiếu | Dùng chung với P3 |
| A5 | Trang studio AI | `modules/notebook/pages/AudiobookStudioPage.tsx` | Bỏ có chủ đích | |

## 5. Khung cổng (đợt c16)

| # | Tính năng | B2B 18/12 | Ghi chú |
|---|---|---|---|
| S1 | Sidebar thu gọn / mở rộng, nhớ lựa chọn (cookie) | Đạt (c16) | e2e `shell.spec.ts` |
| S2 | Trang học tự thu gọn sidebar | Đạt (c16) | Mở ra khi học chỉ áp cho trang đó |
| S3 | Mini bar dời theo bề rộng sidebar | Đạt (c16) | Biến `--shell-left` / `--shell-bottom` |
| S4 | Đổi ngôn ngữ vi / en | Đạt (c15) | Menu tài khoản + trang ngoài cổng |
