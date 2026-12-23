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
| P6-05 | Nhân bản không gian / mục. Xong (D-44): `018_duplicate.sql` + `018_duplicate.test.sql`, RPC `duplicate_item` / `duplicate_space` (cần quyền sửa nguồn; bản sao nháp, đường dẫn R2 mới, không chép tiến độ / ghi chú / lịch sử nhập / thành viên), Edge Function `files` action `copy` (≤ 200 cặp, kiểm đọc nguồn + ghi đích từng cặp), hộp thoại nhân bản ở tab Mục và trang Không gian (tiến độ chép file, "Chép lại file"), `/help#nhan-ban`, e2e `duplicate.spec.ts`. Edge Function cần deploy lại (`npm run functions:deploy -- files`). Review bảo mật đóng Phase 6: nhân bản cả không gian và chép mục sang không gian khác chỉ chủ / admin (`022_lockdown`, giao diện ẩn nút tương ứng với người cùng sửa). Batch E: công tắc "cho phép nhân bản" theo không gian (P6-31, D-55) | F-17 | ☑ |
| P6-06 | Mời qua email (magic link); cần SMTP riêng, bật lại xác nhận email và tự đặt lại mật khẩu (D-21). Đăng ký bằng mã mời đã có từ Phase 1. Code xong (D-48), nằm sau cờ `VITE_EMAIL_AUTH_ENABLED` + env `SMTP_CONFIGURED` của Edge Function: `admin-users` `capabilities` / `invite` / `send-link`, trang `/welcome`, `/forgot-password`, `/reset-password`, nút "Mời qua email" ở `/admin/users`, màn "kiểm tra hộp thư" khi đăng ký, mẫu thư `public/email-templates/`, /help#quen-mat-khau, e2e `tests/e2e/email.spec.ts` (mailpit) | F-06 | ☑ Bật trên prod 2026-12-22: SMTP Resend (người gửi `noreply@` tên miền con `qzz.io`; thư vào Spam được chấp nhận), `ENABLE_EMAIL_AUTOCONFIRM=false`, mẫu thư tiếng Việt, `SMTP_CONFIGURED=true`, `VITE_EMAIL_AUTH_ENABLED=true`. Chủ dự án thử bằng hộp thư thật: "Quên mật khẩu?" → thư → `/auth/confirm` → đặt mật khẩu mới → đăng nhập lại; mở lại link cũ bị từ chối (D-48, D-58) |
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
| P6-16 | Câu hỏi nhúng trong bài học (`:::quiz`). Bước 1 xong (D-46, [07 §2.7](../baseline/07-content-formats.md#27-câu-hỏi-nhúng-quiz-svlf-v2)): `020_embeds.sql` (`get_embedded_questions`) + pgTAP, parser SVLF nhận v1 + v2 (`W_QUIZ_*`), trình đọc / xem trước hiện câu hỏi (`QuizEmbed`), /help#cau-hoi-trong-bai, e2e `tests/e2e/embeds.spec.ts`. Bước 2 xong (2026-12-21, sau khi bước 1 lên site prod): `SVLF_VERSION` = 2, `SPEC_SVLF` dạy khối `:::quiz` viết thẳng (chỉ khi được yêu cầu), `lesson-convert` v3 có tuỳ chọn "Câu hỏi kiểm tra cuối mỗi mục" (mặc định tắt), `lesson-solve-exam` v3, hướng dẫn Claude Project v5, Claude Skill v2, snapshot, [ai-template-log](ai-template-log.md). Batch E: câu tham chiếu chấm ở server, quiz kín trả `missing` (P6-32, D-56) | F-89 | ☑ |
| P6-17 | Dấu trang (bài học, PDF) | N2 | ☑ |

### 6C. Nền tảng

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-20 | PWA: cài lên màn hình chính, bộ icon, cache vỏ app; offline cho quiz đã mở (giống cách shiftboard bọc backend bằng cache IndexedDB) | F-125 | ☑ |
| P6-21 | Thẻ OG cho link không gian công khai: Netlify Edge Function chèn `<meta>` theo slug (SPA không tự làm được). Xong (D-41): `netlify/edge-functions/og.ts` + `src/lib/og/core.ts`; chủ dự án thêm scope "Functions" cho hai biến Supabase trên Netlify ([deployment §2.1](deployment-and-ops.md#21-edge-function-og-thẻ-og-p6-21-d-41)) | F-126 | ☑ |
| P6-22 | Tiếng Anh, chọn ngôn ngữ. Xong (D-49, [09 §6](../baseline/09-ui-ux.md#6-chữ-và-ngôn-ngữ)): từ điển `src/i18n/en/<part>.ts` đủ mọi part của `vi` (kiểu `Record<TranslationKey, string>`, chunk riêng tải lười), `locale.ts` / `LanguageProvider` (lưu `sv.lang`, `<html lang>`, hỏi trước khi có thay đổi chưa lưu), số nhiều `{x|một|nhiều}` trong `t()`, Intl theo ngôn ngữ, nút ở chân trang + menu tài khoản, /help hai ngôn ngữ; `parity.test.ts`, `moduleLevelT.test.ts`, `enPages.test.tsx`, e2e `tests/e2e/i18n.spec.ts`; ảnh 375 / 1280 × hai theme bằng tiếng Anh | D-14, D-49 | ☑ |
| P6-23 | Trang Trạng thái (kết nối, migration, Storage, dung lượng) | F-114 | ☑ 021 + 022 đã chạy lên prod (2026-12-21), `gen:types`, deploy Netlify (batch D). Còn (chủ dự án): dò header IP với một không gian `public` (thiếu `cf-connecting-ip` thì sửa edge-gw / Kong); build Netlify chưa có danh sách migration (`SV_MIGRATIONS_DIR`) |
| P6-24 | Thống kê lượt xem không gian (không cookie) | F-104 | ☑ 021 + 022 đã chạy cùng đợt lên prod; job `studyvault-prune-views` (021b, đã duyệt) trong 022; `backup.sh` bản mới đã chép lên VPS (không sao lưu dữ liệu `view_salts` / `view_seen` / `view_ip_day`). Còn: dò header IP (như P6-23) |
| P6-25 | Đóng gói Claude Skill (`SKILL.md` + ví dụ, `.zip`) cho trợ lý nhập liệu (batch E: Skill v3) | [08 §5.1](../baseline/08-ai-import-assistant.md#51-claude-skill-p6-25) | ☑ |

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

- ☑ DB (gộp vào `022_lockdown.sql`, đã lên prod 2026-12-21): nhân bản chỉ người quản lý (D-44); job `studyvault-prune-views` (021b); `can_delete_content_object` chặn xoá file của dòng trong thùng rác (trừ admin); `check_item_row` khoá `items.id` và `created_by`; RPC thành viên báo `in_trash`; trần ghi chú / nét vẽ mỗi người; `record_view` khoá theo IP. pgTAP `022_lockdown.test.sql` (100 ca), `018_duplicate.test.sql` cập nhật.
- ☑ Client: không đọc token trên URL khi cờ email tắt (login CSRF); phiên quiz dở lưu kèm chủ; dọn bản lưu offline / phiên quiz / nháp soạn của danh tính khác (`auth/identitySweep.ts`, `clearOthers`); reset cache `ops` / `views` khi đổi danh tính; ảnh Markdown ngoài thành liên kết; CSP bỏ `frame-src blob:`.
- ☑ Worker `stvfiles`: cache ảnh công khai ở Worker 1 giờ (gỡ ảnh có hiệu lực nhanh). Worker `sandbox`: sửa chú thích CSP (chỉ mã, không đổi hành vi).
- ☑ Triển khai: 021 + 022 đã chạy lên prod, `gen:types`, deploy Netlify (batch D), `backup.sh` đã chép lên VPS. Kiểm lại Worker `stvfiles` đã `cf deploy` bản cache 1 giờ chưa. Worker `sandbox` và Edge Function không đổi hành vi, không cần deploy.
- ◐ Chủ dự án: gỡ `https://deploy-preview-*--studyvault-441.netlify.app/**` khỏi `ADDITIONAL_REDIRECT_URLS` trong `.env` trên VPS (rồi khởi động lại `auth`) trước khi bật SMTP; nếu nối Netlify với GitHub thì tắt build Deploy Preview cho PR từ fork. Quyết: người cùng sửa có được `purge_item` không (đang được, D-42); có thu chặt CSP của sandbox HTML không (D-31).

## Batch E: chấm thi phía server, đề PDF, ảnh quiz (2026-12-21)

Kế hoạch đầy đủ đã chốt ở D-51..D-57 ([12](../baseline/12-decisions.md)); quyền ở [04 §5, §8.5, §10](../baseline/04-access-control.md#10-chế-độ-quiz-và-chấm-thi-phía-server-migration-023024-d-51), dữ liệu ở [06 §6a](../baseline/06-data-model.md#6a-thi-chấm-ở-server-023-d-51), định dạng ở [07 §1.6, §1.8, §3](../baseline/07-content-formats.md#3-svaf-v1-bảng-đáp-án-đề-pdf), rủi ro ở [10 §4c](../baseline/10-security-and-privacy.md#4c-chấm-thi-phía-server-batch-e-2026-12-21). Bước 1 = migration `023_exam_grading`, `024_quiz_paper_assets`, `025_fork_toggle` + Edge Function `files` + frontend; bước 2 = migration riêng ≥ 48 giờ sau ([deployment §3.5](deployment-and-ops.md#35-chạy-batch-e-chấm-thi-phía-server-023025-d-51d-57)).

Trạng thái: bước 1 đã lên prod 2026-12-22 (migrate 023–025, sao lưu tự động trước đó; `gen:types`; Edge Function `files`; Netlify). Gate trước khi chạy: pgTAP 24 file trên stack thử, vitest frontend 214 file / 3006 ca, backend 61 ca, e2e trong CI xanh; kiểm tra sau khi chạy: mọi bảng có RLS, mọi hàm security definer có `search_path`, cột `answer` / `explanation_md` bị khoá với anon / authenticated, job `studyvault-prune-exams` chạy `40 * * * *`.

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-26 | Chấm bài thi phía server (D-51): chế độ quiz từ `settings.modes`, `get_quiz_content` / `start_exam` / `submit_exam` / `get_exam_review` / `my_revealed_answers`, bảng `exam_sessions` / `exam_rate`, công tắc lộ đáp án mọi câu của lần nộp, quiz kín mặc định chỉ tài khoản, giới hạn `exam_limits()` (khách: 10 phiên / mạng / 24 giờ trượt, D-57), job `studyvault-prune-exams` mỗi giờ (phiên khách xoá sau 12 giờ, phiên tài khoản dở sau 30 ngày), thu quyền cột `questions.answer` / `explanation_md`; frontend: luồng nộp nhiều phần, chờ mạng / thử lại, kết quả / xem lại / kho đáp án theo công tắc, bản offline của đáp án đã lộ (`revealStore`), cài đặt quiz | F-32b, F-53 | ☑ Đã lên prod 2026-12-22 |
| P6-27 | Ảnh `asset:` và Mermaid trong quiz (D-52): renderer gọn, chèn ảnh trong trình soạn, bảng "Ảnh cần tải lên" của wizard, `question_asset_refs`, `quiz_asset_allowed` (ảnh lời giải của quiz kín mở sau khi nộp), `readable_exam_assets` + tham số `exam` của `files` | F-45, F-58 | ☑ Đã lên prod 2026-12-22 |
| P6-28 | Đề thi PDF + SVAF v1 (D-53): `item_files` cho quiz, `remove_quiz_paper`, parser `formats/svaf.ts`, trình nhập `/admin/import/paper` (cắt trang đáp án bằng pdf-lib), trang người học PDF + phiếu trả lời | F-32c, F-59 | ☑ Đã lên prod 2026-12-22 |
| P6-29 | Định dạng nhập: sửa dấu `\` LaTeX trong JSON (`W_LATEX_ESCAPE`), `W_ASSET_NAME`, `W_MATH_DELIM`, `W_AI_ARTIFACT`, `W_NUMERIC_VARIANT`, `W_SHARED_EXPLANATION_ASSET`, cảnh báo `W_KEY_*` của SVAF; mẫu quiz v4–v5, mẫu bài học v4 | F-60 | ☑ Đã lên prod 2026-12-22 |
| P6-30 | Review bảo mật batch E: trần khách (lúc đầu theo quiz + 200 phiên / ngày / mạng; 2026-12-22 thay bằng một trần 10 phiên / mạng / 24 giờ trượt và xoá phiên khách sau 12 giờ, D-57), cờ `late` / `time_unverified` vào `attempts.config` + `quiz_stats.exam_flags`, cắt trang PDF dọn hết tài nguyên (`unsafe`), ngân hàng / đáp án đã lộ theo danh tính và công tắc, xoá bản luyện tập offline khi quiz thành chỉ thi | — | ☑ Đã lên prod 2026-12-22 |
| P6-31 | Công tắc "cho phép nhân bản" theo không gian (D-55): `spaces.allow_duplicate`, `can_duplicate_space`, `duplicate_disabled`, công tắc ở tab Truy cập | F-17 | ☑ Đã lên prod 2026-12-22 |
| P6-32 | Câu nhúng tham chiếu chấm ở server (D-56): `check_embedded_answers`, `missing` cho quiz kín, `learner_hidden`, ảnh đề / phương án trong payload | F-89 | ☑ Đã lên prod 2026-12-22 |
| P6-33 | Bước 2 (`026_legacy_answer_retire`): `get_quiz` không trả đáp án / lời giải cho người không sửa được (bỏ `ops_touch`, về lại stable), `get_embedded_questions` luôn `answer` / `explanation_md` null (kể cả người sửa được), `export_quiz` chỉ người sửa được, `submit_attempt` mode `exam` của người không sửa được → `forbidden` `exam_server_only` trên mọi quiz; pgTAP 007 / 010 / 013 / 020 / 023 sửa theo bước 2 + `026_legacy_answer_retire.test.sql`; frontend bỏ `getQuiz` (không còn ai gọi), test quét mã `api/legacyRpc.test.ts`; server giả `progress/testing.ts` từ chối thi qua `submit_attempt` như 026 (`examAttemptAllowed` cho ca người sửa được); e2e `legacy-retire.spec.ts` (`E2E_STEP2=1`, CI frontend tự bật khi backend `main` có file 026) | — | ☑ Đã lên prod 2026-12-22 (migrate 026 sau khi CI xanh, bộ đếm `legacy.get_quiz.viewer` = 0 lượt; chạy sớm hơn mốc 48 giờ, lý do ở [deployment §3.5](deployment-and-ops.md#35-chạy-batch-e-chấm-thi-phía-server-023025-d-51d-57)) |
| P6-34 | Nút "Sao lưu lên R2" ở `/admin/status` (D-59): `027_backup_requests` (`request_backup`, `list_backups`, `backup_claim`, `backup_finish`), `selfhost/backup-r2.sh` (cron root mỗi phút, mã hoá rồi PUT lên `studyvault/backups/`), thẻ sao lưu có nút + danh sách lần sao lưu | Chủ dự án yêu cầu 2026-12-22 | ☑ 027 lên prod 2026-12-22, cron + khoá trên VPS, thử thật: bản #1 đẩy lên R2, tải về giải mã ra đúng bản dump gốc |
| P6-35 | Khôi phục từ bản sao lưu R2 ở `/admin/status` (D-67): `029_restore_requests`, Edge Function `restore` (admin tin cậy theo `.env` + OTP email), `selfhost/restore-r2.sh` (tráo database, tự quay lui), hộp thoại chọn bản + nhập mã | Chủ dự án yêu cầu 2026-12-23 | ◐ Lên prod 2026-12-23 (029, Edge Function, cron, web); còn chờ chủ dự án thử nhận mã OTP qua email thật |
| — | Đề xuất 023b (xoá phiên thi khách đã nộp sau 180 ngày) | — | — Chủ dự án từ chối 2026-12-21 (vẫn từ chối; thay bằng việc chủ dự án yêu cầu 2026-12-22: mọi phiên khách xoá sau 12 giờ, gộp vào `prune_exam_data` của 023, D-57) |

**Câu hỏi còn mở cho chủ dự án** (từ review bảo mật batch E): ngân hàng của quiz "cả hai" khi công tắc tắt chỉ hiện câu hỏi (mọi quiz trên prod hiện là "cả hai", đổi thành đầy đủ là một dòng ở `policy.ts`); đề PDF đổi sang "cả hai" thì mặc định mở cho khách; có bỏ qua câu trả lời lưu sau hạn giờ + 2 phút không (hiện chỉ gắn cờ). Đã chốt 2026-12-22 (D-57): trần khách 10 phiên / mạng / 24 giờ (lớp học sau một IP dùng tài khoản), phiên khách giữ 12 giờ, dò đáp án bằng một lần nộp trắng khi công tắc bật là chấp nhận được.
