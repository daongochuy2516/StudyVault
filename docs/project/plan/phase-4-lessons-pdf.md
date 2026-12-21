# Phase 4 · Bài học, PDF, trang HTML

**Mục tiêu:** ba loại mục còn lại của MVP: `lesson` (Markdown, soạn tay hoặc nhập bằng AI), `pdf` (upload + trình xem), `html` (trang tự chứa chạy cách ly). Sau phase này đưa được `nmthck1` và các trang tương tác cũ sang.

**Đầu vào:** Phase 1 xong. Làm song song được với Phase 2–3; phần "nhập bài học bằng AI" (P4-20…) cần wizard của Phase 3.

**Tham chiếu:** [03 §6–7](../baseline/03-features.md), [07 §2](../baseline/07-content-formats.md#2-svlf-v1--v2-bài-học), [05 §7](../baseline/05-architecture.md#7-hiển-thị-nội-dung-người-dùng-soạn), [14 §2](../baseline/14-legacy-reference.md).

## Task

### A. Bài học

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P4-01 | Migration `lessons`, `assets` | RLS; File R2 (D-28) `studyvault/content/{space_id}/{item_id}/...` và `_shared/`, quyền đã có ở `004_files.sql` | ☑ |
| P4-02 | `formats/svlf.ts` | Tách front matter (YAML) + thân; schema zod; cảnh báo theo [07 §2.4](../baseline/07-content-formats.md#24-kiểm-tra) | ☑ |
| P4-03 | `Markdown` đầy đủ | Thêm Mermaid (lazy), callout GFM, `<details>`, ảnh `asset:` → signed URL theo lô, nút copy code, anchor heading | ☑ |
| P4-04 | Trình soạn bài học | `textarea` + xem trước (D-34): chia đôi từ 1024px, tab Soạn / Xem trước trên URL khi hẹp; cuộn đồng bộ theo heading, thanh công cụ nhỏ (đậm, nghiêng, heading, công thức, code, callout, ảnh), lưu nháp tự động (localStorage) + nút Lưu, chặn rời trang khi chưa lưu, `edit_conflict` → tải bản mới / ghi đè. Route `/admin/spaces/:spaceId/lesson/:itemId` | ☑ |
| P4-05 | Dán / kéo thả ảnh | Resize (≤ 2000px, WebP) → upload → tạo `assets` → chèn `![](asset:...)` | ☑ |
| P4-06 | Quản lý asset của không gian | Tab Ảnh của trang sửa không gian (`?tab=assets`): danh sách, đổi tên (chỉ cảnh báo nơi đang dùng, không sửa tham chiếu), xoá | ☑ |
| P4-07 | Lưu: tính `toc`, `reading_minutes` | Tính ở client khi thân bài đổi; cảnh báo SVLF hiện dưới ô soạn, không chặn lưu | ☑ |
| P4-08 | Trình đọc | Mục lục (sidebar / bottom sheet), thanh tiến độ, cỡ chữ, độ rộng dòng, theme, tìm trong bài, nhớ vị trí (localStorage), toàn màn hình | ☑ |
| P4-09 | In | CSS in cơ bản (ẩn khung app, ngắt trang ở `<!-- pagebreak -->`) | ☑ |

### B. PDF

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P4-10 | Migration `item_files` | RLS | ☑ |
| P4-11 | Upload PDF | Kiểm MIME + ≤ 50 MB ở client và bucket; `sha256` để báo trùng; đếm trang bằng pdf.js khi upload | ☑ |
| P4-12 | Trình xem pdf.js | Worker tải lười; trang ảo hoá (chỉ dựng trang gần khung nhìn); phóng to / vừa khung; mục lục (outline); ảnh thu nhỏ; tìm chữ; toàn màn hình; nút tải (theo `allow_download`) | ☑ |
| P4-13 | Mobile | Cuộn dọc, chụm phóng, thanh công cụ gọn | ☑ |

### C. Trang HTML

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P4-15 | Upload `.html` tự chứa | ≤ 10 MB; cảnh báo nếu có tham chiếu file ngoài tương đối (`src="x.js"`) vì sẽ không tải được | ☑ |
| P4-16 | `HtmlFrame` | Tải nội dung qua phiên hiện tại → `<iframe sandbox="allow-scripts allow-popups allow-modals" srcdoc>` (không `allow-same-origin`); chiều cao đầy khung; nút toàn màn hình | ☑ |
| P4-17 | Thử CSP + origin sandbox | `srcdoc` thừa hưởng CSP của app nên script inline của `nmthck1` sẽ bị chặn. Dựng site Netlify thứ hai `studyvault-sandbox` (trang loader + CSP riêng), iframe trỏ tới đó, gửi HTML qua `postMessage` (kiểm `origin` hai chiều). Ghi thành `D-xx` | ☑ Worker `studyvault-sandbox` đã deploy (2026-12-21, stvsandbox.daongochuy.qzz.io/loader, CSP sandbox + frame-ancestors đã kiểm); `VITE_SANDBOX_ORIGIN` đã đặt trên Netlify và có trong bản build prod, `frame-src` của app có origin này (kiểm 2026-12-22) |

### D. Nhập bài học bằng AI

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P4-20 | Mẫu `lesson-convert`, `lesson-solve-exam` | [08 §4.5–4.6](../baseline/08-ai-import-assistant.md#45-lesson-convert-chuyển-tài-liệu-thành-bài-học) | ☑ |
| P4-21 | Wizard nhận SVLF | Bóc khối ```markdown; kiểm tra; liệt kê `asset:` còn thiếu kèm ô upload ngay trong wizard; xem trước bằng trình đọc; lưu vào mục bài học | ☑ |
| P4-22 | Thử `lesson-solve-exam` với đề `nmthck1` | Ghi vào `ai-template-log.md` | ☑ 2026-12-22: bản chuyển làm bằng script theo luật định dạng của mẫu v4, áp vào `nmthck1` (luật định dạng dùng tốt, 0 lỗi / 0 cảnh báo; luật nhiệm vụ không hợp đề tự luận mở đã có lời giải, gợi ý cải tiến ở [log](ai-template-log.md#p4-22--lesson-solve-exam-v4-với-nmthck1-2026-12-22)). Chạy thật với AI (Claude) trên cả 3 PDF đề: 3 lô, 15/15 câu, đề chép khớp PDF, wizard nối lô 0 lỗi / 0 cảnh báo ([log](ai-template-log.md#chạy-thật-với-claude-2026-12-22)) |

### E. Test và chuyển dữ liệu

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P4-30 | pgTAP `lessons`, `assets`, `item_files` + Storage | Như ma trận Phase 1 | ☑ |
| P4-31 | Vitest `svlf.ts`, thay `asset:` | | ☑ |
| P4-32 | Test sanitize | Danh sách payload XSS (script, `onerror`, `javascript:` link, SVG có script) không chạy | ☑ |
| P4-33 | Playwright | Mở bài học, mục lục nhảy đúng; mở PDF, sang trang; mở mục HTML. `tests/e2e/lessons.spec.ts`: admin soạn bài (2 mục `##` + 1 `###`, callout, công thức, code, chèn ảnh) → lưu → xuất bản; khách mở, mục lục nhảy đúng và heading không bị thanh dính che, copy code; mục PDF (tải lên, sang trang, `?page=` giữ qua tải lại); mục HTML trong khung cách ly; wizard nhập bài học SVLF vào bài mới. R2 giả bằng `route` (Supabase local không có khoá R2, e2e không ghi bucket thật); quyền đọc / ghi file vẫn hỏi Postgres thật | ☑ |
| P4-34 | Chuyển trang cũ | Theo [legacy-migration](legacy-migration.md) bước 2–3 | ☑ 2026-12-22: không gian `nmth-ck1` (nháp, `private`) có mục HTML bản gốc và 4 bài học SVLF nhóm "Giải đề mẫu" (`cach-doc-cong-thuc`, `de-1`, `de-2`, `de-3`) + 3 ảnh trang đề; so từng câu với bản gốc xong. Còn chờ chủ dự án: xem trong app, xử lý mục HTML bản gốc, xuất bản không gian |

## Definition of Done

- [ ] `nmthck1` có mặt trên StudyVault (dạng `html` hoặc SVLF), đối chiếu N1–N14 phần thuộc Phase 4.
- [ ] Một PDF 30+ MB mở mượt trên điện thoại.
- [ ] Payload XSS ở P4-32 đều bị chặn.
- [ ] Checklist bảo mật [10 §5](../baseline/10-security-and-privacy.md#5-checklist-trước-khi-lên-production) hoàn tất → **MVP release**.
