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
| E10 | Theme sáng / tối áp cả khung đọc, nhớ lựa chọn | `components/ReaderThemeToggle.tsx`, `store/reader.store.ts` | Đạt (c17) | c18 (QA 18/12): panel Mục lục / Ghi chú theo nền tối; tooltip thanh trên mở xuống dưới (không che chuông thông báo) |
| E11 | Fullscreen thật (Fullscreen API) + focus mode có animation | `layout/Header.tsx`, `pages/EbookReaderPage.tsx` | Đạt (c17) | B2B chỉ ẩn toolbar trong card |
| E12 | Thanh trượt trang + % | `components/desktop/PDFSlider.tsx` | Đạt (c17) | |
| E13 | Highlight + ghi chú (popup, danh sách) | `components/HighlightPopup.tsx`, `desktop/DesktopNoteList.tsx`, `hooks/useTextSelection.ts` | Đạt (c17) | Giữ ràng buộc DTO B2B (text ≤ 200, range ≤ 2.000) |
| E14 | Layout mobile: trang đơn khi dọc, xoay ngang, panel mobile | `components/mobile/*`, `hooks/useOrientation*.ts`, `useViewportMode.ts` | Đạt (c17) | |
| E15 | Skeleton, overlay đang tải / lỗi | `ReaderPageSkeleton.tsx`, `PDFLoadingOverlay.tsx`, `PDFErrorOverlay.tsx` | Đạt (c17) | c18 (QA 18/12): lỗi mở tệp hiện câu đã dịch, không lộ URL tệp; ẩn khung "Đang hiển thị trang…", thanh trượt và panel bên |
| E16 | Panel desktop / mobile tải lười | `components/desktop/lazy.ts`, `mobile/lazy.ts` | Đạt (c17) | |
| E17 | Đổi ngôn ngữ sách (PDF nhiều bản) | `ReaderLanguageSwitcher.tsx`, `helpers/languagePreload.ts` | Bỏ có chủ đích | Nội dung B2B chỉ có một file PDF |
| E18 | Nút "Tóm tắt AI", nút studio mobile, route `/studio` | `layout/Header.tsx:272-279`, `mobile/MobileStudioButton.tsx` | Bỏ có chủ đích | Chốt: ebook B2B không có AI |
| E19 | Gating giá / ghi danh / modal đăng nhập | `hooks/useReaderAccessInfo.ts`, `useReaderFreeEnrollment.ts` | Bỏ có chủ đích | Quyền học B2B theo attempt |
| E20 | Product tour, panel chẩn đoán | `@/modules/product-tour`, `ReaderDiagPanel.tsx` | Bỏ có chủ đích | |
| E21 | Heartbeat `reading`, quy tắc hoàn thành §9.1 | — (riêng B2B) | Đạt | Giữ khi port |

## 2. Khoá học (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| C1 | Video HLS: tốc độ 0.5–2, PiP, AirPlay, fullscreen | `shared/components/common/HlsPlayer/HlsPlayerInner.tsx:25-50` | Đạt (c18) | Diff lại: `PlyrCommonConfig` trùng web; phần lệch còn lại là sửa riêng B2B (host tách khỏi React, `MediaErrorBoundary`, "Thử lại" khi lỗi fatal, URL qua proxy stream) |
| C2 | Chọn chất lượng theo level HLS | `HlsPlayerInner.tsx:235-276` | Đạt (c18) | Đã có từ trước (`settings: ['quality','speed']`, chọn level cao nhất trước khi dựng Plyr) |
| C3 | Theater mode | `HlsPlayerInner.tsx:150`, `modules/course/pages/CourseLearning.tsx` | Đạt (c18) | Nút "Xem rộng" trên Plyr (video HLS / MP4) + mũi tên ở đầu mục lục; nút tròn góc phải để hiện lại mục lục. Tooltip đã dịch |
| C4 | Phím tắt toàn cục của player | `HlsPlayerInner.tsx` | Đạt (c18) | `keyboard: { focused, global }` của Plyr, giống web |
| C5 | iOS < 17.1 dùng MP4 | `shared/components/common/VideoPlayer/VideoPlayer.tsx` | Đạt | |
| C6 | Outline module / bài (Collapse + % tiến độ) | `modules/course/components/CourseContent/CourseContents.tsx` | Đạt (c18) | antd Collapse (tự mở chương đang học), số chương 01/02, "a/b bài đã xong • thời lượng", Progress %. Bỏ "bấm dấu tròn để đánh dấu xong": B2B hoàn thành theo quy tắc dạng bài (§9.1) |
| C7 | Outline dạng Drawer trên mobile | `CourseLearning.tsx` | Đạt (c18) | Dưới 1024px: nút mục lục ở thanh trên mở Drawer; bài video có thêm mục lục ngay dưới bài như web |
| C8 | Xem tiếp đúng giây, lưu 60s, flush khi đổi bài / đóng trang | `CourseLearning.tsx:143-258` | Đạt | B2B lưu 15s, flush khi đổi bài / ẩn tab |
| C9 | Tự hoàn thành ở ngưỡng, nút bài tiếp theo | `CourseLearning.tsx` | Đạt | Ngưỡng theo DN (`mediaThresholdPct`); thanh dưới bài có "Bài trước / Bài tiếp theo" |
| C10 | 6 dạng bài (video, YouTube, audio, PDF, Office, bài viết) | `modules/course/components/*`, `DocumentViewer/*` | Đạt | Giữ sửa B2B §4.5. Bài audio theo bố cục `AudioLesson` của web. Bài viết có khung cuộn riêng cả trên mobile (trước c18 mobile tự coi là đã đọc tới cuối) |
| C11 | Nút "Tóm tắt AI" | `modules/course/layout/Header.tsx:63-70` | Bỏ có chủ đích | Thanh trên chỉ có Quay lại + đường dẫn |
| C12 | Thanh trên: Quay lại + tên khoá, trang học trọn chiều cao, bài và mục lục cuộn riêng | `modules/course/layout/Header.tsx`, `CourseLearning.tsx` | Đạt (c18) | ≥ 1024px cao `100dvh − header`; dưới 768px thanh trên chỉ hiện tên khoá, từ 768px hiện đường dẫn |

## 3. Podcast (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| P1 | Video podcast (HLS / YouTube) | `modules/podcast/pages/PodcastListen.tsx` | Đạt | Khung video bóng đổ như web; lỗi nguồn → "Thử lại" |
| P2 | Audio podcast nghe tiếp khi chuyển trang | `modules/podcast/audio/podcast-audio-engine.ts`, `PodcastAudioBar` | Đạt | B2B: `audio/session.tsx` + `MiniAudioBar`; nút thu nhỏ ở góc khối nghe |
| P3 | Media Session API (phím media hệ điều hành) | `podcast-audio-engine.ts:126-140` | Đạt (c18) | Metadata (tên, bìa), play / pause / tua ±10s / seekto / chương trước-sau, `playbackState`, `setPositionState` |
| P4 | Lưu tiến độ 30s + khi ẩn tab, tốc độ phát | `podcast-audio-engine.ts:95-119, 298` | Đạt (c18) | Phiên audio lưu tối đa mỗi 30s khi phát, gửi ngay khi tạm dừng / ẩn tab / đổi track; menu tốc độ 0.5–2x; nguồn dự phòng khi HLS hỏng + "Thử lại" từ vị trí đang nghe |
| P5 | Tiêu đề, mô tả "Xem thêm", màu nền theo ảnh bìa | `PodcastListen.tsx` | Đạt (c18) | Bìa 5:8, cụm điều khiển web, tiêu đề in hoa, mô tả gập 3 dòng. Màu nền: `primaryColor` nếu có, không thì màu trung bình của ảnh bìa (ảnh chặn CORS → sắc primary nhạt) |
| P6 | Lượt xem, thích, chia sẻ | `@/modules/products/modals` | Bỏ có chủ đích | B2B không có API |
| P7 | "Podcast liên quan" | `PodcastRelatedList` | Bỏ có chủ đích | Thay bằng khối "Mục tiếp theo trong lộ trình" (mục chưa xong kế tiếp của nhiệm vụ; học lẻ thì không hiện) |
| P8 | Panel "Trợ lý AI" bên phải | `modules/notebook/pages/PodcastListenStudioPage.tsx` (`StudioLayout`) | Bỏ có chủ đích | Chốt: podcast B2B không có AI |

## 4. Sách nói (đợt c18)

| # | Tính năng | Nguồn web | B2B 18/12 | Ghi chú |
|---|---|---|---|---|
| A1 | Trình nghe cỡ lớn + danh sách chương | `modules/audio/components/FullsizeAudioPlayer`, `AudioPlaylist` | Đạt (c18) | Khối nền màu theo bìa, bìa 11:16, "Đang phát", cụm điều khiển (chương trước / sau, tua, tốc độ), danh sách chương bên phải (dưới ~900px khung nằm dưới). Giữ thanh "cả cuốn" chia đoạn theo chương (V2 B2B) và tài liệu PDF theo chương. Mobile: danh sách nằm ngay dưới thay cho Drawer của web |
| A2 | Tốc độ phát nhớ theo người dùng | `modules/audio/store/useAudioPlayerStore.ts` | Đạt (c18) | `localStorage` `b2b-player:audio-rate` (bọc try/catch), dùng chung sách nói / podcast / bài audio |
| A3 | Nghe tiếp khi chuyển trang (mini bar) | `GlobalAudioPlayer`, `AudioPlayerBar` | Đạt | |
| A4 | Media Session API | — | Đạt (c18) | Dùng chung với P3; "chương trước / sau" từ phím media |
| A5 | Trang studio AI | `modules/notebook/pages/AudiobookStudioPage.tsx` | Bỏ có chủ đích | |
| A6 | Khoá chương / mua sách / đăng nhập để nghe | `AudioPlaylist`, `modules/audio/utils/lock.ts` | Bỏ có chủ đích | Quyền học B2B theo attempt |
| A7 | Hẹn giờ tắt, mô tả sách, gợi ý sách khác | `AudioBookListen.tsx`, `ListSuggested.tsx` | Bỏ có chủ đích | Web cũng không có ở trình nghe cỡ lớn; B2B không có API gợi ý |

## 4b. Media dùng chung (đợt c18)

| # | Tính năng | B2B 18/12 | Ghi chú |
|---|---|---|---|
| M1 | `HlsPlayer` / `Mp4Player` / `AudioPlayer` / `VideoPlayer` / `YoutubePlayer` khớp web | Đạt (c18) | Không còn tính năng web mà B2B thiếu; giữ: host cô lập (`isolatedMedia`), `MediaErrorBoundary`, `mediaThresholdPct`, `progressInterval`, MP4 khi URL không phải HLS |
| M2 | Chuỗi player qua i18n | Đạt (c18) | Rule `no-hardcoded-vi` bật cho `course/audio/media/document/hooks/logic` của player |
| M3 | CSS thuần `course.css`, `audio.css` | Đạt (c18) | Đã xoá, chuyển Tailwind |

## 5. Khung cổng (đợt c16)

| # | Tính năng | B2B 18/12 | Ghi chú |
|---|---|---|---|
| S1 | Sidebar thu gọn / mở rộng, nhớ lựa chọn (cookie) | Đạt (c16) | e2e `shell.spec.ts` |
| S2 | Trang học tự thu gọn sidebar | Đạt (c16) | Mở ra khi học chỉ áp cho trang đó |
| S3 | Mini bar dời theo bề rộng sidebar | Đạt (c16) | Biến `--shell-left` / `--shell-bottom` |
| S4 | Đổi ngôn ngữ vi / en | Đạt (c15) | Menu tài khoản + trang ngoài cổng |
