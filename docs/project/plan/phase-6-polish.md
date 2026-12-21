# Phase 6 · Hoàn thiện

**Mục tiêu:** các tính năng "nên có" sau MVP. Không phải làm theo thứ tự. Mỗi nhóm là một gói độc lập, chọn theo nhu cầu thực tế lúc đó.

## Gói

### 6A. Quản trị và cộng tác

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-01 | Vai trò `editor` + `space_members` (editor của không gian); cập nhật `can_edit_space`; pgTAP. Xong (D-36): `011_editor_members.sql` + `011_editor_matrix.test.sql`, hai bậc `can_edit_space` / `can_manage_space`, trang admin cho editor (`/admin` → `/admin/spaces`), tab Thành viên, /help#bien-tap-vien, e2e `tests/e2e/editor.spec.ts` | F-19, Q-05 | ☑ |
| P6-02 | Mức `restricted`: mời tài khoản vào không gian. Xong: thêm theo email ở tab Thành viên (`?tab=members`), mã mời gắn không gian (`invite_codes.space_id`, tự vào `space_members` khi đăng ký) | F-19 | ☑ |
| P6-03 | Nhật ký thao tác `audit_logs` do trigger ghi; trang xem nhật ký. Xong (D-43): `017_audit.sql` + `017_audit.test.sql` (trigger dòng `audit_row` trên 14 bảng, trigger câu lệnh `audit_stmt` cho `questions` / `quiz_sections`, chỉ trigger ghi, admin đọc hết / biên tập viên đọc không gian sửa được), trang `/admin/audit` (admin) + tab Nhật ký của không gian (`?tab=audit`), bộ lọc trên URL, phân trang keyset, xem diff; job dọn 180 ngày (`proposals/017b_prune_audit.sql`) chủ dự án không duyệt: giữ nhật ký lâu dài | F-113 | ☑ |
| P6-04 | Xoá mềm + thùng rác 30 ngày (không gian, mục); job dọn. Xong (D-42): `015_trash.sql` + `015_trash.test.sql`, RPC `trash_*` / `restore_*` / `purge_*` / `list_trash`, hàng đợi `storage_gc_queue` (admin dọn file R2 khi mở `/admin/trash`), nút "Hoàn tác" 10 giây khi xoá mục, trang `/admin/trash`, /help#thung-rac, e2e `tests/e2e/trash.spec.ts`. Job pg_cron dọn hằng ngày: `016_approved_jobs` (đã duyệt, đã chạy trên prod) | F-18 | ☑ |
| P6-05 | Nhân bản không gian / mục. Xong (D-44): `018_duplicate.sql` + `018_duplicate.test.sql`, RPC `duplicate_item` / `duplicate_space` (cần quyền sửa nguồn; bản sao nháp, đường dẫn R2 mới, không chép tiến độ / ghi chú / lịch sử nhập / thành viên), Edge Function `files` action `copy` (≤ 200 cặp, kiểm đọc nguồn + ghi đích từng cặp), hộp thoại nhân bản ở tab Mục và trang Không gian (tiến độ chép file, "Chép lại file"), `/help#nhan-ban`, e2e `duplicate.spec.ts`. Edge Function cần deploy lại (`npm run functions:deploy -- files`). Review bảo mật đóng Phase 6: nhân bản cả không gian và chép mục sang không gian khác chỉ chủ / admin (`022_lockdown`, giao diện ẩn nút tương ứng với người cùng sửa) | F-17 | ☑ |
| P6-06 | Mời qua email (magic link); cần SMTP riêng, bật lại xác nhận email và tự đặt lại mật khẩu (D-21). Đăng ký bằng mã mời đã có từ Phase 1. Code xong (D-48), nằm sau cờ `VITE_EMAIL_AUTH_ENABLED` + env `SMTP_CONFIGURED` của Edge Function: `admin-users` `capabilities` / `invite` / `send-link`, trang `/welcome`, `/forgot-password`, `/reset-password`, nút "Mời qua email" ở `/admin/users`, màn "kiểm tra hộp thư" khi đăng ký, mẫu thư `public/email-templates/`, /help#quen-mat-khau, e2e `tests/e2e/email.spec.ts` (mailpit) | F-06 | ◐ Còn: deploy `admin-users` lên prod + probe (capabilities `{smtp:false}`, invite chỉ admin, `send-link` tài khoản đang dùng → 409); chủ dự án cấu hình SMTP và bật theo checklist "Email (SMTP) và đăng nhập qua email" trong [deployment-and-ops](deployment-and-ops.md). Trước khi bật cờ: chuyển link thư / `admin-users` sang `token_hash` + màn xác nhận ([10 §4b](../baseline/10-security-and-privacy.md#4b-review-bảo-mật-đóng-phase-6-2026-12-21); cờ tắt thì app không đọc token trên URL, chống login CSRF) và gỡ mẫu `deploy-preview-*` khỏi `ADDITIONAL_REDIRECT_URLS` trong `.env` trên VPS |
| P6-07 | Lịch sử nhập bằng AI + hoàn tác lần nhập | F-70 | ☑ |
| P6-08 | Admin sửa mẫu prompt ngay trong web (lưu DB, ghi đè bản trong code) | — | ☑ |

### 6B. Người học

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-10 | Tìm kiếm toàn site (Postgres FTS cấu hình `simple`, hàm chuẩn hoá riêng `search_normalize` thay cho `unaccent`, index GIN theo biểu thức cho không gian / mục / câu hỏi và bảng phụ `lesson_search` (trigger) cho thân bài học, RPC tôn trọng `can_view_item` + luật không liệt kê, bỏ khối `:::quiz` khỏi chữ tìm / đoạn trích). Xong (D-45): `019_search.sql` + `019_search.test.sql` (kể cả đo hiệu năng 30 bài × 20 000 ký tự), RPC `search_content`, trang `/search?q=&type=&space=` (nhóm theo loại, đoạn trích + link tới heading, câu hỏi mở Kho đáp án), nút kính lúp + phím `/` trên header, /help#tim-kiem, e2e `tests/e2e/search.spec.ts` | F-103 | ☑ |
| P6-11 | Câu `short_text` (rà đầu cuối: chấm client = server theo bộ mẫu chung, ô trả lời ≤ 500 ký tự, kho đáp án tìm theo đáp án chấp nhận, xem lại không tràn; e2e `tests/e2e/short-text.spec.ts`. Lựa chọn short_text trong mẫu prompt: W5) | F-44 | ☑ |
| P6-12 | Ôn tập ngắt quãng (SM-2 đơn giản trên `question_stats.due_at`): `013_srs.sql` + pgTAP, D-38, thẻ ôn tập ở Thiết lập / kết quả / `/me`, /help#on-tap-ngat-quang | F-47 | ☑ |
| P6-13 | Chế độ trang A4 cho bài học, xem 2 trang, in/lưu PDF đẹp | F-86 | ☑ |
| P6-14 | Ghi chú tay / tô sáng trên bài học và PDF, lưu theo người dùng | F-87 | ☑ |
| P6-15 | Đọc to | F-88 | ☑ |
| P6-16 | Câu hỏi nhúng trong bài học (`:::quiz`). Bước 1 xong (D-46, [07 §2.7](../baseline/07-content-formats.md#27-câu-hỏi-nhúng-quiz-svlf-v2)): `020_embeds.sql` (`get_embedded_questions`) + pgTAP, parser SVLF nhận v1 + v2 (`W_QUIZ_*`), trình đọc / xem trước hiện câu hỏi (`QuizEmbed`), /help#cau-hoi-trong-bai, e2e `tests/e2e/embeds.spec.ts`. Bước 2 xong (2026-12-21, sau khi bước 1 lên site prod): `SVLF_VERSION` = 2, `SPEC_SVLF` dạy khối `:::quiz` viết thẳng (chỉ khi được yêu cầu), `lesson-convert` v3 có tuỳ chọn "Câu hỏi kiểm tra cuối mỗi mục" (mặc định tắt), `lesson-solve-exam` v3, hướng dẫn Claude Project v5, Claude Skill v2, snapshot, [ai-template-log](ai-template-log.md) | F-89 | ☑ |
| P6-17 | Dấu trang (bài học, PDF) | N2 | ☑ |

### 6C. Nền tảng

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-20 | PWA: cài lên màn hình chính, bộ icon, cache vỏ app; offline cho quiz đã mở (giống cách shiftboard bọc backend bằng cache IndexedDB) | F-125 | ☑ |
| P6-21 | Thẻ OG cho link không gian công khai: Netlify Edge Function chèn `<meta>` theo slug (SPA không tự làm được). Xong (D-41): `netlify/edge-functions/og.ts` + `src/lib/og/core.ts`; chủ dự án thêm scope "Functions" cho hai biến Supabase trên Netlify ([deployment §2.1](deployment-and-ops.md#21-edge-function-og-thẻ-og-p6-21-d-41)) | F-126 | ☑ |
| P6-22 | Tiếng Anh, chọn ngôn ngữ. Xong (D-49, [09 §6](../baseline/09-ui-ux.md#6-chữ-và-ngôn-ngữ)): từ điển `src/i18n/en/<part>.ts` đủ mọi part của `vi` (kiểu `Record<TranslationKey, string>`, chunk riêng tải lười), `locale.ts` / `LanguageProvider` (lưu `sv.lang`, `<html lang>`, hỏi trước khi có thay đổi chưa lưu), số nhiều `{x|một|nhiều}` trong `t()`, Intl theo ngôn ngữ, nút ở chân trang + menu tài khoản, /help hai ngôn ngữ; `parity.test.ts`, `moduleLevelT.test.ts`, `enPages.test.tsx`, e2e `tests/e2e/i18n.spec.ts`; ảnh 375 / 1280 × hai theme bằng tiếng Anh | D-14, D-49 | ☑ |
| P6-23 | Trang Trạng thái (kết nối, migration, Storage, dung lượng) | F-114 | ◐ Code + pgTAP xong. Còn (bước tích hợp, sau commit và CI pgTAP repo backend xanh): `npm run db -- migrate` trong `backend/` (chạy 021 rồi 022), `npm run gen:types` trong `frontend/`, deploy Netlify; mở `/admin/status` xem cờ IP (thiếu `cf-connecting-ip` thì sửa edge-gw / Kong, hỏi chủ dự án) |
| P6-24 | Thống kê lượt xem không gian (không cookie) | F-104 | ◐ Code + pgTAP xong; job dọn muối / mã băm `studyvault-prune-views` (021b, đã duyệt) nằm trong 022. Còn: chạy 021 + 022 cùng đợt (như P6-23) và chép `backend/supabase/selfhost/backup.sh` lên VPS `~/workspace/studyvault/backup.sh` cùng lúc (bản mới không sao lưu dữ liệu `view_salts` / `view_seen` / `view_ip_day`) |
| P6-25 | Đóng gói Claude Skill (`SKILL.md` + ví dụ, `.zip`) cho trợ lý nhập liệu | [08 §5](../baseline/08-ai-import-assistant.md#5-claude-project-instructions-f-69) | ☑ |

## Definition of Done (mỗi gói)

- Có test tương ứng (pgTAP cho bảng mới, Vitest cho logic, Playwright cho luồng chính).
- Cập nhật /help và baseline (03, 06, 12 nếu có quyết định mới).

## Việc sót sau batch A (batch B, WL)

- ☑ Chú thích (footnote) nhảy được: remark-rehype chạy với `clobberPrefix: ''`, rehype-sanitize thêm tiền tố `user-content-` cho id một lần, bước `rehypeClobberedLinks` (sau sanitize) đổi neo `#fn-1` → `#user-content-fn-1` khi chỉ id có tiền tố tồn tại. Đúng cả xem liền, dạng trang A4 (tờ 2 trở đi `user-content-p<n>-`) và Markdown gọn của quiz.
  - Nhiều khối Markdown trên một trang (đề + giải thích từng câu quiz, ghi chú link trên trang không gian) không còn trùng id: mỗi khối có tiền tố riêng `user-content-<useId>-` (`markdownIdPrefix`); chỉ trình đọc bài học (`headingIds`) giữ `user-content-`. Đích neo `[id^=user-content-]` có `scroll-mt` như heading (bài học dưới 1024px: 7.5rem, cùng số với `.sv-lesson` ở `index.css`).
- ☑ Trình soạn quiz / bài học hỏi `useSpaceRights` (can_edit_space): biên tập viên mở mục của không gian không sửa được thấy "Không tìm thấy", không phải trình soạn hỏng khi lưu.
- ☑ Đáp án `short_text` chuẩn hoá ra rỗng bị chặn ở SVQF (`E_EMPTY`, `reason: 'normalized'`) và trình soạn câu, cùng phép chuẩn hoá với lúc chấm. Danh sách lỗi ở trình nhập và prompt sửa lỗi gửi Claude nói rõ lý do (chỉ có dấu kết hợp / ký tự vô hình), không chỉ "rỗng".
- ☑ `members.ts`, `invites.ts`, `imports.ts`, `prompts.ts`, `progress.ts` gọi RPC / bảng có kiểu sinh tự động (`db()`), bỏ `callRpc` / `untypedDb`. E2E: `tests/e2e/leftovers.spec.ts`.

## Review bảo mật đóng Phase 6 (2026-12-21)

Ba review (DB 011–022, Edge Function / Worker, client) và một vòng kiểm chéo; tóm tắt và rủi ro đã chấp nhận ở [10 §4b](../baseline/10-security-and-privacy.md#4b-review-bảo-mật-đóng-phase-6-2026-12-21).

- ☑ DB (gộp vào `022_lockdown.sql`, chưa lên prod): nhân bản chỉ người quản lý (D-44); job `studyvault-prune-views` (021b); `can_delete_content_object` chặn xoá file của dòng trong thùng rác (trừ admin); `check_item_row` khoá `items.id` và `created_by`; RPC thành viên báo `in_trash`; trần ghi chú / nét vẽ mỗi người; `record_view` khoá theo IP. pgTAP `022_lockdown.test.sql` (100 ca), `018_duplicate.test.sql` cập nhật.
- ☑ Client: không đọc token trên URL khi cờ email tắt (login CSRF); phiên quiz dở lưu kèm chủ; dọn bản lưu offline / phiên quiz / nháp soạn của danh tính khác (`auth/identitySweep.ts`, `clearOthers`); reset cache `ops` / `views` khi đổi danh tính; ảnh Markdown ngoài thành liên kết; CSP bỏ `frame-src blob:`.
- ☑ Worker `stvfiles`: cache ảnh công khai ở Worker 1 giờ (gỡ ảnh có hiệu lực nhanh). Worker `sandbox`: sửa chú thích CSP (chỉ mã, không đổi hành vi).
- ◐ Triển khai (bước tích hợp, sau commit + CI xanh): chạy 021 + 022 lên prod, `gen:types`, deploy Netlify, `cf deploy` Worker `stvfiles` (cache 1 giờ), chép `backup.sh` lên VPS. Worker `sandbox` và Edge Function không đổi hành vi, không cần deploy.
- ◐ Chủ dự án: gỡ `https://deploy-preview-*--studyvault-441.netlify.app/**` khỏi `ADDITIONAL_REDIRECT_URLS` trong `.env` trên VPS (rồi khởi động lại `auth`) trước khi bật SMTP; nếu nối Netlify với GitHub thì tắt build Deploy Preview cho PR từ fork. Quyết: người cùng sửa có được `purge_item` không (đang được, D-42); có thu chặt CSP của sandbox HTML không (D-31).

