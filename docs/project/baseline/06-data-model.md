# 06 · Mô hình dữ liệu

Bản thiết kế để viết migration ở Phase 1–2. Tên bảng/cột là tiếng Anh, `snake_case`. Mọi bảng có `created_at timestamptz default now()`. Bảng sửa được có thêm `updated_at` (trigger `set_updated_at`). Khoá chính là `uuid default gen_random_uuid()` trừ khi ghi khác.

## 1. Sơ đồ

```mermaid
erDiagram
  auth_users ||--o| profiles : "1-1 (trừ ẩn danh)"
  profiles ||--o{ spaces : owns
  spaces ||--|| space_secrets : "hash mật khẩu"
  spaces ||--o{ space_grants : "quyền mở khoá"
  spaces ||--o{ space_members : "P6 restricted/editor"
  spaces ||--o{ items : contains
  items ||--o| quizzes : "type=quiz"
  items ||--o| lessons : "type=lesson"
  items ||--o| item_files : "type=pdf|html|quiz (đề PDF)"
  items ||--o| links : "type=link"
  quizzes ||--o{ quiz_sections : has
  quiz_sections ||--o{ questions : has
  spaces ||--o{ assets : "ảnh dùng trong bài"
  profiles ||--o{ attempts : "P5"
  questions ||--o{ question_stats : "P5"
  questions ||--o{ question_asset_refs : "ảnh theo phần (023)"
  quizzes ||--o{ exam_sessions : "thi chấm ở server (023)"
  profiles ||--o{ exam_sessions : "null = khách"
  invite_codes ||--o{ invite_redemptions : "dùng mã"
  profiles ||--o| invite_redemptions : "đăng ký bằng"
```

## 2. Người dùng

### `profiles`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK, FK → `auth.users.id` on delete cascade | |
| `email` | text | Chép từ `auth.users`, để admin xem |
| `display_name` | text not null, check không rỗng | |
| `role` | text not null default `'member'`, check in (`'member'`, `'editor'`, `'admin'`) | Đổi chỉ bởi admin (trigger) |
| `disabled` | boolean not null default false | |
| `last_seen_at` | timestamptz | Cập nhật tối đa 1 lần/giờ |

Trigger `handle_new_user` trên `auth.users` sau insert: **bỏ qua nếu `new.is_anonymous`**. Nếu `raw_app_meta_data.provisioned_by = 'admin'` thì tạo profile luôn; không thì phải có mã mời hợp lệ trong `raw_user_meta_data.invite_code`, sai thì `raise exception` để huỷ đăng ký (chi tiết ở [04 §6.1](04-access-control.md#61-đăng-ký-bằng-mã-mời-d-18)). `display_name` lấy từ `raw_user_meta_data.display_name` hoặc phần trước `@` của email.

### `invite_codes`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `code` | text PK | 12 ký tự base32 in hoa, sinh bằng `gen_random_bytes` trong RPC `create_invite` |
| `note` | text | "Lớp Triết K1", "bạn A" |
| `role` | text not null default `'member'`, check in (`'member'`, `'editor'`) | Không bao giờ là `admin` |
| `max_uses` | int not null default 1, check > 0 | |
| `used_count` | int not null default 0 | Chỉ trigger tăng |
| `expires_at` | timestamptz | null = không hạn. Mặc định khi tạo: 14 ngày |
| `revoked_at` | timestamptz | |
| `created_by` | uuid FK → `profiles` | |
| `space_id` (P6, 011) | uuid FK → `spaces` on delete set null | Mã gắn không gian: người đăng ký bằng mã được thêm vào `space_members` (vai trò `viewer`) bởi trigger `invite_redemptions_join_space`. Index một phần `invite_codes_space_idx` |

RLS: chỉ admin đọc / ghi. Người chưa đăng nhập kiểm mã qua RPC `check_invite(p_code)`, chỉ trả `valid boolean` và lý do, không lộ ghi chú hay số lượt.

### `invite_redemptions`

`code` (FK `invite_codes`), `user_id` (FK `profiles`, unique), `redeemed_at`. Admin xem được ai đã dùng mã nào. Chỉ trigger ghi.

## 3. Không gian và quyền

### `spaces`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `slug` | text unique not null, check `^[a-z0-9]+(-[a-z0-9]+)*$`, 3–60 ký tự | URL `/s/:slug` |
| `title` | text not null | |
| `description_md` | text | Hiện ở trang không gian và trang khoá |
| `cover_path` | text | Đường dẫn trong vùng `public` của R2 (`covers/{space_id}/...`, không gồm tiền tố `studyvault/public/`; D-28) |
| `accent` | text | Một màu trong bảng màu cố định (`PALETTE`) |
| `icon` | text | Tên icon lucide hoặc emoji |
| `visibility` | text not null default `'private'`, check in (`'public'`, `'password'`, `'members'`, `'restricted'`, `'private'`) | |
| `members_skip_password` | boolean not null default true | Chỉ có nghĩa khi `visibility = 'password'` |
| `password_version` | int not null default 0 | Tăng mỗi lần đặt / đổi / gỡ mật khẩu |
| `grant_ttl` | interval not null default `'30 days'` | |
| `listed` | boolean not null default true | Hiện ở trang chủ |
| `status` | text not null default `'draft'`, check in (`'draft'`, `'published'`) | |
| `published_at` | timestamptz | |
| `sort_order` | int not null default 0 | Thứ tự ở trang chủ |
| `owner_id` | uuid FK → `profiles` | |
| `deleted_at` | timestamptz | Xoá mềm (Phase 6) |
| `deleted_by` | uuid FK → `profiles` on delete set null | Ai đưa vào thùng rác (015, D-42); chỉ RPC thùng rác ghi |
| `allow_duplicate` | boolean not null default false | Công tắc "cho phép nhân bản" (025, D-55): bật thì người cùng sửa cũng nhân bản được mục / cả không gian. Chỉ người quản lý đổi (`check_space_row`); bản sao không gian luôn `false` |

Ràng buộc: `visibility = 'password'` thì phải có dòng `space_secrets` (kiểm tra ở RPC xuất bản `publish_space`, vì RLS không kiểm tra liên bảng được).

### `space_secrets`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `space_id` | uuid PK, FK → `spaces` on delete cascade | |
| `password_hash` | text not null | bcrypt (`extensions.crypt`) |
| `updated_at` | timestamptz | |

RLS bật, **không policy**. Chỉ `set_space_password` và `unlock_space` đụng tới.

### `space_grants`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `space_id` | uuid FK on delete cascade | PK (`space_id`, `user_id`) |
| `user_id` | uuid FK → `auth.users` on delete cascade | Có thể là phiên ẩn danh |
| `password_version` | int not null | Lệch với `spaces.password_version` = hết hiệu lực |
| `granted_at` | timestamptz default now() | |
| `expires_at` | timestamptz not null | |

Index: (`user_id`, `space_id`).

### `unlock_attempts`

`id bigint identity`, `space_id`, `user_id`, `success boolean`, `created_at`. Index (`user_id`, `space_id`, `created_at desc`). Không policy cho client. Job dọn > 30 ngày.

### `space_members` (Phase 6)

`space_id`, `user_id` (FK `profiles`), `role text check in ('viewer','editor')`, PK (`space_id`, `user_id`).

Dùng từ migration 011 (D-36, [04 §8](04-access-control.md#8-biên-tập-viên-và-thành-viên-không-gian-phase-6-migration-011-d-36)):

- `viewer`: xem được không gian `restricted` đã xuất bản. `editor`: cùng sửa (chỉ có hiệu lực khi `profiles.role` là `editor`; admin vốn sửa được hết).
- Chủ không gian (`spaces.owner_id`) có quyền ngầm, không cần dòng ở đây; `list_space_members` trả chủ ở đầu với `role = 'owner'`.
- RLS giữ như 003: đọc khi `can_edit_space` hoặc là dòng của mình; ghi trực tiếp chỉ admin. Giao diện ghi qua RPC `add_space_member` / `set_space_member_role` / `remove_space_member` (chủ không gian hoặc admin).
- Xoá dòng (gỡ thành viên) không đụng tới tiến độ học của người đó.

## 4. Mục

### `items`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `space_id` | uuid FK on delete cascade | |
| `type` | text not null, check in (`'quiz'`, `'lesson'`, `'pdf'`, `'html'`, `'link'`) | Không đổi sau khi tạo |
| `slug` | text not null, unique (`space_id`, `slug`) | |
| `title` | text not null | |
| `summary` | text | Một dòng hiện ở danh sách |
| `group_label` | text | Nhãn nhóm: "Chương 1", "Đề thi mẫu" |
| `sort_order` | int not null default 0 | |
| `status` | text not null default `'draft'` (`'draft'` / `'published'`) | |
| `created_by` | uuid FK → `profiles` | |
| `deleted_at` | timestamptz | Phase 6 |
| `deleted_by` | uuid FK → `profiles` on delete set null | Ai đưa vào thùng rác (015, D-42); chỉ RPC thùng rác ghi |

Mỗi `type` có đúng một bảng con, khoá chính là `item_id`:

### `quizzes`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `item_id` | uuid PK, FK → `items` on delete cascade | |
| `settings` | jsonb not null default `{}` | `{ modes: ['practice','exam'], defaultTimeMin, showExplanationInExam, defaultCount, examAccountsOnly, openBank, timeLocked }`, kiểm bằng zod ở client và `quiz_settings_clean` ở server (khoá lạ bị từ chối). `modes` quyết định chế độ (D-51): không ghi = cả hai; thiếu `practice` = **quiz kín** (chấm ở server, đáp án không ra trình duyệt trước khi nộp). `showExplanationInExam` (mặc định tắt) = sau khi nộp cho xem đáp án + lời giải mọi câu của lần nộp, đọc lúc xem. `examAccountsOnly` (023): có thì theo nó; không ghi thì quiz kín chỉ cho tài khoản thi, quiz cho luyện tập mở cho khách; gửi `null` để bỏ khoá. `timeLocked` (030, thiếu = tắt): cố định thời gian thi bằng `defaultTimeMin` phút, server giữ giờ (04 §10.4) |
| `language` | text default `'vi'` | |
| `source` | jsonb | Lần nhập gần nhất: `{ format: 'svqf', version: 1, importedAt, via?: 'ai-paste' \| 'file' \| 'legacy', template?, templateVersion? }`. Chỉ `import_quiz` ghi; `via` / `template` / `templateVersion` lấy từ `p_payload.source` nếu hợp lệ (008) |
| `question_count` | int not null default 0 | Trigger cập nhật, để hiện ở danh sách mà không phải đếm |

### `quiz_sections`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `quiz_id` | uuid FK → `quizzes.item_id` on delete cascade | |
| `key` | text not null | Khoá ổn định trong quiz (`p1`, `p2`…). Unique (`quiz_id`, `key`) |
| `title` | text not null | "Phần 1" |
| `description` | text | |
| `sort_order` | int not null | |

### `questions`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | Khoá ổn định cho tiến độ học |
| `quiz_id` | uuid FK on delete cascade | Thừa (suy ra từ section) nhưng giúp RLS và truy vấn nhanh |
| `section_id` | uuid FK → `quiz_sections` on delete cascade | |
| `number` | int not null | Số câu hiển thị (`n` của `trietgk1`). Unique (`section_id`, `number`) |
| `type` | text not null, check in (`'single'`, `'multiple'`, `'true_false'`, `'short_text'`) | |
| `stem_md` | text not null | Đề, Markdown |
| `options` | jsonb not null default `[]` | `[{ "id": "a", "md": "…" }]`. `id` ổn định để trộn và để lưu lựa chọn |
| `answer` | jsonb not null | `single`/`true_false`: `"a"` · `multiple`: `["a","c"]` · `short_text`: `["đáp án 1","đáp án 2"]`. Từ 023 `anon` / `authenticated` không có quyền đọc cột này (chỉ qua RPC, 04 §10) |
| `explanation_md` | text | Thu quyền đọc như `answer` (023) |
| `lock_options` | boolean not null default false | Không trộn phương án (`k` của `trietgk1`) |
| `tags` | text[] not null default `{}` | |
| `difficulty` | smallint check 1..3 | |
| `source_ref` | text | "Trang 12", "Đề 2 câu 5". Đề PDF (D-53): trang của câu trong PDF, dạng "tr. N" |
| `sort_order` | int not null | |
| `flags` | text[] not null default `{}` | Cảnh báo từ lúc nhập còn chưa xử lý: `'ai_unsure'`, `'duplicate'` |

Ràng buộc kiểu câu (kiểm ở RPC `import_quiz` / `save_question` và ở zod; trigger kiểm cơ bản):
- `single`: ≥ 2 phương án, `answer` là một id có trong `options`.
- `multiple`: ≥ 2 phương án, `answer` là mảng ≥ 1 id, không trùng.
- `true_false`: đúng 2 phương án (Đúng/Sai).
- `short_text`: `options` rỗng, `answer` mảng ≥ 1 chuỗi.

### `lessons`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `item_id` | uuid PK FK | Trigger tự tạo dòng khi tạo mục `lesson` (như `quizzes`) |
| `body_md` | text not null default `''`, ≤ 500 000 ký tự | SVLF không có front matter (`title` / `summary` vào `items`, `tags` / `layout` vào cột ở đây) |
| `layout` | text not null default `'flow'` check in (`'flow'`, `'paged'`) | `paged` = chế độ A4 (Phase 6) |
| `tags` | text[] not null default `{}` | Thẻ từ front matter; ≤ 20 thẻ, mỗi thẻ ≤ 50 ký tự |
| `reading_minutes` | int not null default 0 (0–10 000) | Client tính khi lưu (`readingMinutes`, 200 chữ/phút) |
| `toc` | jsonb not null default `[]` | `[{ depth, text, slug }]`, client tính khi lưu (`computeToc`), trigger kiểm hình dạng; để hiện trước khi tải bài |
| `source` | jsonb | Lần nhập gần nhất `{ format: 'svlf', version: 1, importedAt, via?, template?, templateVersion? }`, chỉ `save_lesson` ghi |

Ghi bằng RPC `save_lesson` (009); bảng chỉ có policy đọc (`can_view_item`).

### `item_files` (cho `pdf`, `html` và đề PDF của `quiz`)

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `item_id` | uuid PK FK | Mục loại `pdf` / `html` / `quiz` (trigger kiểm; quiz từ 024) |
| `storage_path` | text not null unique | Đường dẫn trong khu `content` của R2 (D-28): đúng `{space_id}/{item_id}/{uuid}-{tên}` của chính mục; không trùng `assets.storage_path` (trigger) |
| `original_name` | text | |
| `mime` | text not null | `application/pdf` cho `pdf` và đề của `quiz`, `text/html` cho `html` |
| `size_bytes` | bigint not null | pdf ≤ 50 MiB, html ≤ 10 MiB |
| `sha256` | text | Hex chữ thường; tránh upload trùng |
| `page_count` | int | Chỉ PDF |
| `allow_download` | boolean not null default true | Chỉ là giao diện |

Ghi bằng RPC `set_item_file` (009, sau khi PUT lên R2; trả `previous_path` để xoá file cũ); bảng chỉ có policy đọc.

**Đề PDF của quiz (024, D-53).** Một quiz có tối đa một file đề PDF (≤ 50 MiB, mime khác → `invalid_file:mime`). Đáp án vẫn là các dòng `questions` bình thường (đề giả "Câu {nhãn}", phương án A..J, `lock_options = true`, trang ở `source_ref`), nên chấm, phiên thi, thống kê, thùng rác, nhân bản, lịch sử nhập dùng lại nguyên vẹn. Gắn đề vào quiz chưa chọn chế độ thì `settings.modes` thành `["exam"]`. Gỡ bằng `remove_quiz_paper`. `search_content` bỏ qua câu của quiz có đề PDF.

### `links`

`item_id` PK FK, `url text not null check (url ~ '^https?://')`, `note_md text`.

### `assets`

Ảnh và file nhỏ dùng trong bài học / câu hỏi.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `space_id` | uuid FK on delete cascade | |
| `item_id` | uuid FK null, on delete cascade | null = dùng chung cả không gian (`_shared/`) |
| `name` | text not null | Tên dùng trong `asset:name`: chữ thường `[a-z0-9._-]`, không kết thúc bằng `.`, ≤ 120. Unique (`space_id`, `name`) |
| `storage_path` | text not null unique | `{space_id}/{item_id}/{uuid}-{tên}` hoặc `{space_id}/_shared/{uuid}-{tên}` (khớp `item_id`); không trùng `item_files.storage_path` (trigger, lỗi `asset_path_taken`): xoá dòng này không được xoá mất file của dòng kia |
| `mime`, `size_bytes`, `width`, `height` | | Ảnh png/jpeg/webp/gif/avif hoặc PDF, ≤ 10 MiB |
| `sha256`, `created_by` | | |

Đọc: `can_view_item(item_id)`, hoặc `can_view_space(space_id)` khi `item_id` null; ảnh của quiz kín thêm điều kiện `quiz_asset_allowed(item_id, name)` (024, D-52; 036, D-74): ảnh của đề chỉ mở cho người có phiên thi chứa câu đó, ảnh chỉ ở lời giải chỉ mở cho người sửa được hoặc sau khi nộp khi công tắc bật (04 §5). Ghi bằng RPC `register_asset`, `rename_asset` (chỉ đổi được tên), `delete_assets` (trả đường dẫn R2 để xoá file). Xoá mục / không gian xoá luôn dòng; file trên R2 client dọn bằng `files` action `delete`.

Nhân bản (P6-05, 018, D-44) tạo dòng mới với đường dẫn R2 mới (`{space mới}/{item mới}/{uuid mới}-{tên}`), không bao giờ trỏ chung file với dòng nguồn: client chép file sau đó bằng Edge Function `files` action `copy` theo `file_copies` mà RPC trả về. Bài học chỉ nên gọi ảnh dùng chung hoặc ảnh của chính bài (D-35): giao diện dùng lại ảnh trùng `sha256` và tính "ảnh còn thiếu" trong tập đó. Gắn file / đăng ký asset mà mất phản hồi (lỗi mạng) thì client đọc lại dòng theo `storage_path` trước khi xoá file vừa upload: giao dịch có thể đã commit, `can_delete_content_object` không kiểm dòng còn trỏ tới file.

### `storage_gc_queue` (Phase 6, 015, D-42)

Hàng đợi đường dẫn R2 chờ xoá sau khi xoá hẳn không gian / mục (thùng rác, [04 §9](04-access-control.md#9-thùng-rác-30-ngày-phase-6-migration-015-d-42)).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | bigint identity PK | |
| `area` | text not null, check in (`'content'`, `'public'`) | Vùng R2 của Edge Function `files` |
| `path` | text not null, 3–512 ký tự | Không gồm tiền tố `studyvault/<area>/`; unique (`area`, `path`) |
| `space_id` | uuid (không FK) | Không gian gốc, để tra cứu |
| `enqueued_at` | timestamptz not null default now() | |
| `claimed_at` | timestamptz | Lần nhận gần nhất; quá 15 phút chưa ack thì nhận lại được |
| `attempts` | int not null default 0 | Số lần đã nhận; từ `storage_gc_max_attempts()` (10) trở lên thì `claim_storage_gc` bỏ qua (dòng chết) |

RLS bật, không có policy, thu hồi mọi quyền của `anon` / `authenticated`: chỉ đọc ghi qua RPC `claim_storage_gc` / `ack_storage_gc` (admin). Index `storage_gc_queue_claim_idx (claimed_at nulls first, id)`. `spaces` / `items` có thêm index một phần `(deleted_at) where deleted_at is not null` và index `deleted_by`.

## 5. Cài đặt site

### `site_settings`

Một dòng duy nhất (`id boolean PK default true check (id)`).

| Cột | Ghi chú |
| --- | --- |
| `site_name` | Mặc định "StudyVault" |
| `tagline` | |
| `og_image_path` | |
| `default_grant_ttl` | interval, mặc định 30 ngày |
| `signup_enabled` | boolean, mặc định true. Tắt thì mọi mã mời tạm ngừng tác dụng (công tắc khẩn cấp khi bị spam) |

Đọc: mọi người (các cột công khai). Sửa: admin.

## 6. Tiến độ học (Phase 5)

Migration `010_progress.sql`. Chỉ tài khoản thật (`is_account()`) có tiến độ trên server; khách lưu câu sai và tuỳ chọn trong localStorage như Phase 2. Xoá tài khoản (`auth.users` → `profiles`) xoá theo cả ba bảng (`on delete cascade`); xoá cứng mục / quiz / câu cũng xoá theo.

### `attempts`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid FK → `profiles` (cascade) | Chỉ tài khoản thật |
| `quiz_id` | uuid FK → `quizzes.item_id` (cascade) | |
| `client_id` | uuid | `Session.attemptId` sinh ở trình duyệt; khoá idempotent, unique (`user_id`, `client_id`) |
| `mode` | text check in (`'practice'`, `'exam'`) | |
| `config` | jsonb object ≤ 4 KB | Phần, số câu, khoảng, trộn, thẻ, độ khó; client bỏ `onlyQuestionIds`, gửi `onlyCount` |
| `answers` | jsonb array ≤ 2000 | `[{ q: uuid, c: "a" \| ["a","c"] \| "text" \| null, ok: bool \| null, f: bool }]`; `ok` do server chấm, `null` = bỏ trống |
| `correct`, `wrong`, `blank`, `total` | int | `correct + wrong + blank = total`, tính lại từ `answers` |
| `duration_s` | int 0..604800 | Server kẹp giá trị client gửi vào khoảng này (không từ chối) |
| `started_at` | timestamptz | Kẹp trong [now − 7 ngày, now] |
| `finished_at` | timestamptz | **null = lượt dở** (luyện tập đã ghi từng câu, hoặc phần đầu của lượt gửi nhiều phần, chưa nộp): không tính vào số lượt / điểm. Nộp mà không có câu nào được chấm (rỗng, mọi câu đã bị xoá) cũng giữ null |
| `created_at`, `updated_at` | timestamptz | |

Ghi bằng RPC `submit_attempt(payload)`: chấm lại phía server từ `questions.answer` (không tin số điểm client gửi), bỏ qua câu không còn trong quiz, rồi cập nhật `question_stats` trong cùng transaction. Luyện tập gọi `final = false` sau mỗi câu vừa chấm và `final = true` khi nộp, cùng một `client_id`; mỗi câu chỉ được ghi một lần trong một lượt (lần ghi đầu thắng), nên gửi lại / nộp sau các lần ghi từng câu không đếm trùng (D-32). Thi thử chỉ gửi lần nộp (từ batch E thi đi qua `submit_exam`: server tự tạo dòng `attempts` mode `exam` với `client_id` = id phiên; quiz kín không lưu đáp án từng câu, `answers = []`, và không ghi `question_stats`; cờ `late` / `time_unverified` nằm trong `config`); lượt lớn (cả hai chế độ) được client chia thành nhiều lần gọi ≤ 500 câu / ≤ 600 KB cùng `client_id`, các phần đầu `final = false` (D-33). Điểm % làm tròn như `scorePercent` của client: 100 chỉ khi đúng hết, 0 chỉ khi không đúng câu nào (`progress_score_pct`).

Giới hạn chống phình (D-33): mỗi lượt ≤ 2000 câu (gộp mọi phần; vượt thì `too_large`); mỗi người tạo tối đa 30 lượt mới / phút (`rate_limited`, client giữ trong hàng chờ rồi gửi lại); mỗi người giữ tối đa 20 lượt dở (tạo lượt mới thì bỏ lượt dở cũ nhất); job pg_cron `studyvault-cleanup-progress` (`cleanup_progress_data()`, Chủ nhật 03:50 UTC) xoá lượt dở không đụng tới quá 30 ngày. `question_stats` không bị xoá theo các lượt dở này.

RLS của cả ba bảng tiến độ (`attempts`, `question_stats`, `lesson_progress`): đọc khi `user_id = (select auth.uid())` **hoặc `is_admin()`** (D-20). Không có policy ghi cho client, chỉ RPC ghi.

### `question_stats`

PK (`user_id`, `question_id`), thêm `quiz_id` (FK, chép từ `questions.quiz_id` để lọc theo quiz): `seen`, `correct`, `wrong`, `last_answered_at`, `last_wrong_at`, `last_ok boolean` (kết quả lần trả lời không trống gần nhất; null = chưa trả lời hoặc đã xoá danh sách câu sai), `flagged boolean`, `due_at` (dành cho ôn tập ngắt quãng, Phase 6). Câu bỏ trống không đụng tới bảng này (như khách).

"Câu sai còn lại" = `wrong > 0` và `last_ok = false`. "Xoá danh sách câu sai" (`reset_my_wrong`) đặt `last_ok = null`, giữ các bộ đếm để thống kê của admin không mất.

**Lịch ôn ngắt quãng (Phase 6, 013_srs, D-38).** Thêm `srs_ease real` (mặc định 2.5, check 1.3..3.0), `srs_interval_days int` (mặc định 0, check 0..3650), `srs_reps int` (mặc định 0, ≥ 0); `due_at` = lần ôn tới (null = chưa có lịch). Chỉ trigger `question_stats_srs` (BEFORE INSERT OR UPDATE OF `correct`, `wrong`) ghi các cột này: `wrong` tăng → `srs_reps = 0`, khoảng 1, ease − 0.2 (sàn 1.3), `due_at` = now + 10 phút; `correct` tăng khi đã tới hạn hoặc chưa có lịch → `srs_reps + 1`, khoảng 1 / 6 / ⌈khoảng × ease⌉ ngày (≤ 3650), `due_at` = now + khoảng; `correct` tăng khi chưa tới hạn → không đổi. Dòng 0 / 0 (chỉ đánh dấu) không có lịch. `reset_my_wrong` giữ lịch, `delete_my_progress` xoá dòng nên mất lịch. Index một phần `question_stats_user_due_idx (user_id, due_at) where due_at is not null`. Cũng trong 013 (P6-11): trigger `questions_short_text_check` trên `questions` từ chối đáp án `short_text` mà `progress_normalize_text` ra rỗng (vd. chỉ dấu rời, không bao giờ chấm đúng được), lỗi `invalid_question` `answer @ <phần>#<số>` như `check_question_row`.

### `lesson_progress`

PK (`user_id`, `item_id`): `position jsonb` object ≤ 1 KB dạng `{ heading?: string (id neo, 1..200), ratio?: số 0..1, page?: int 1..100000 }`, `completed_at`, `updated_at`. Chỉ nhận mục loại `lesson`; client ghi tối đa 10 giây một lần.

## 6a. Thi chấm ở server (023, D-51)

Ba bảng bật RLS, **không policy**, thu mọi quyền của `anon` / `authenticated`: chỉ RPC `security definer` đọc / ghi.

### `exam_sessions`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `quiz_id` | uuid FK → `quizzes.item_id` on delete cascade | |
| `user_id` | uuid FK → `profiles` on delete cascade, null | null = khách |
| `secret_hash` | bytea unique, 32 byte | Chỉ khách: sha256 của bí mật 64 hex trình duyệt sinh (server không thấy lại bí mật). Check: (`user_id` null) ≠ (`secret_hash` null) |
| `client_id` | uuid | Chỉ tài khoản (bắt buộc); unique (`user_id`, `client_id`): mở lại cùng `client_id` trả phiên cũ |
| `question_ids` | uuid[] 1..2000 | Câu của phiên theo thứ tự (câu không thuộc quiz bị bỏ khi mở) |
| `choices` | jsonb object | `{ "<id câu>": lựa chọn }` khi đang làm (lưu nháp); làm rỗng khi nộp |
| `config` | jsonb object ≤ 4 KB | Thiết lập của lần thi (phần, khoảng, trộn…) |
| `time_limit_s` | int 60..36000, null | |
| `started_at`, `deadline_at` | timestamptz | `deadline_at` = `started_at` + `time_limit_s` |
| `time_unverified` | boolean default false | Phiên tạo muộn lúc nộp (làm offline): `started_at` do trình duyệt báo, kẹp trong 7 ngày |
| `time_fixed` | boolean default false | Phiên của quiz cố định thời gian (030); khoá `strict` trong kết quả RPC |
| `saves` | int ≥ 0 | Số lần lưu nháp (≤ 20; `time_fixed`: ≤ 4000) |
| `submitted_at` | timestamptz | null = phiên dở. Check (`submitted_at` null) = (`results` null) |
| `late` | boolean default false | Nộp sau `deadline_at` + 2 phút (vẫn chấm) |
| `auto_submitted` | boolean default false | Server nộp thay lúc hết giờ, chỉ chấm câu đã lưu (030) |
| `duration_s` | int 0..604800 | |
| `results` | jsonb array | `[{ q, c, ok }]` theo thứ tự `question_ids` (câu đã xoá lúc nộp thì không có) |
| `correct`, `wrong`, `blank`, `total` | int ≥ 0 | `correct + wrong + blank = total` |
| `attempt_id` | uuid FK → `attempts` on delete set null | Lượt `attempts` (mode `exam`, `client_id` = id phiên) khi tài khoản nộp |
| `created_at`, `updated_at` | timestamptz | |

Index: (`user_id`, `quiz_id`, `created_at desc`), (`quiz_id`, `submitted_at`), phiên dở theo `created_at`, phiên khách theo `created_at`. **Phiên khách (đã nộp hay chưa) bị xoá 12 giờ sau `created_at`** (`guest_keep_h` trong `exam_limits()`, D-57); job `studyvault-prune-exams` (`prune_exam_data()`, mỗi giờ phút 40) xoá phiên khách > 12 giờ và phiên tài khoản chưa nộp sau 30 ngày; phiên tài khoản đã nộp không bị xoá. Phiên khách không có dòng nào khác ở server (không `attempts`, không `question_stats`). Cột `net_key` của bản nháp 023 đã bỏ. Tài khoản giữ ≤ 20 phiên dở (mở phiên mới thì xoá phiên dở cũ nhất). `delete_my_progress` xoá phiên của mình.

### `exam_rate`

PK (`scope`, `key`, `window_start`), `n int ≥ 0`. `scope` ∈ `user_min`, `quiz_user`, `quiz_user_sub` (tài khoản, cửa sổ cố định) và `guest_net_24h` (khách, D-57; số liệu ở `exam_limits()`, 04 §10.3). `key` = sha256(muối của ngày UTC ở `view_salts` ‖ `exam` ‖ danh tính (uid, IPv4, IPv6 /48 hoặc `noip`) ‖ phụ (id quiz)). `guest_net_24h`: thùng mỗi giờ (`window_start` = đầu giờ), trần tính trên tổng 24 thùng gần nhất của khoá muối hôm nay; mỗi lần ghi hai dòng, khoá muối hôm nay và khoá muối ngày mai (muối ngày mai vì thế được tạo sớm, tối đa một ngày, 10 §4c). Không bao giờ xoá theo yêu cầu người dùng; job `prune_exam_data` xoá cửa sổ > 2 ngày.

### `question_asset_refs`

PK (`question_id` FK → `questions` cascade, `name`, `part`), `quiz_id`, `part` ∈ `stem` / `option` / `explanation`; index (`quiz_id`, `name`). Trigger `questions_sync_asset_refs` trên `questions` (thêm / sửa `stem_md`, `options`, `explanation_md`) duy trì bằng `markdown_asset_refs`; 023 điền sẵn cho câu có từ trước. Dùng cho `quiz_asset_allowed` (024): ảnh có ở `stem` / `option` là ảnh của đề, ảnh chỉ có ở `explanation` là dữ liệu đáp án.

## 6b. Dấu trang, tô sáng, ghi chú (Phase 6)

Migration `014_annotations.sql` (P6-17; tô sáng / ghi chú / nét vẽ của P6-14 dùng chung bảng, không cần migration riêng). Riêng tư tuyệt đối (D-39): chỉ chính chủ đọc, **admin cũng không** (khác tiến độ học, D-20). Khách lưu trên máy: localStorage `sv:bookmarks:v1:guest:<itemId>` (cùng schema zod với server, tối đa 500 dấu trang mỗi mục).

### `annotations`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | Client có thể tự sinh |
| `user_id` | uuid FK → `profiles` (cascade), mặc định `auth.uid()` | Không đổi được (trigger); client không cần gửi |
| `item_id` | uuid FK → `items` (cascade) | Chỉ mục `lesson` / `pdf`; không đổi được |
| `kind` | text check in (`bookmark`, `highlight`, `note`, `ink`) | `ink` chỉ cho `pdf` (bài học tự dàn trang lại) |
| `anchor` | jsonb object ≤ 4096 byte | lesson `{ heading? (slug, 1..200), quote? ≤ 1000, prefix? ≤ 64, suffix? ≤ 64, offset? int ≥ 0 }`; pdf `{ page 1..100000 (bắt buộc), rects? ≤ 50 khung [x, y, w, h] trong 0..1, quote? ≤ 1000 }`. Khoá lạ bị từ chối (`invalid_annotation`, detail `anchor`) |
| `color` | text check in (`yellow`, `green`, `blue`, `pink`, `purple`) | Tuỳ chọn |
| `label` | text ≤ 120 | Tên dấu trang (client đặt bằng chữ heading / "Trang N") |
| `note_md` | text ≤ 5000 | Ghi chú Markdown |
| `ink` | jsonb ≤ 65 536 byte, object / mảng | Nét vẽ chuẩn hoá 0..1; bắt buộc khi `kind = 'ink'`, cấm với loại khác |
| `created_at`, `updated_at` | timestamptz | Server đặt (client không có quyền ghi hai cột này) |

Index (`user_id`, `item_id`) và (`item_id`). Trigger `check_annotation_row` (before insert / update, security definer): người gọi qua API phải là tài khoản thật, ghi cho chính mình, xem được mục (không thì `forbidden`, kể cả mục không tồn tại: không lộ id hay loại mục); loại mục (`item_type_mismatch`, detail `annotation`); hình dạng anchor; `ink`; ≤ 2000 dòng mỗi (người, mục) (`annotation_limit`); từ 022 thêm ≤ 20 000 dòng mỗi người (`annotation_limit`, detail `user`) và ≤ 50 MB nét vẽ mỗi người (tổng `pg_column_size(ink)`, detail `ink_bytes`, kiểm cả khi sửa nét vẽ); khoá advisory theo người chống ghi đồng thời lọt giới hạn; `user_id` / `item_id` không đổi (`invalid_annotation`, detail `immutable`).

RLS: select / insert / update khi `user_id = (select auth.uid())` + `is_account()` + `can_view_item(item_id)` (mất quyền xem mục là dòng bị ẩn, có quyền lại thì hiện lại); delete khi `user_id = auth.uid()` + `is_account()`. `DELETE` có `WHERE` / `RETURNING` đọc cột cũng phải qua policy select, nên `delete … where id = …` không xoá được dòng đã ẩn: xoá bằng RPC `delete_my_annotations` (riêng `DELETE` không `WHERE` chỉ qua policy delete, xoá cả dòng đã ẩn của chính mình: vô hại). **Đọc nhiều dòng phải qua RPC `my_annotations` / `my_bookmarks`, không select thẳng bảng**: `can_view_item` là hàm SQL security definer không inline được (~2 ms mỗi lần), policy gọi nó mỗi dòng (2000 dòng ≈ 4 s, quá `statement_timeout` 8 s khi xuất vài nghìn dòng); hai RPC kiểm một lần mỗi mục (CTE `materialized`, ~60 ms cho 2000 dòng). Policy chỉ là lưới an toàn cho ghi / xoá theo id. Quyền bảng: `authenticated` có select, delete, insert (`id`, `user_id`, `item_id`, `kind`, `anchor`, `color`, `label`, `note_md`, `ink`), update (`kind`, `anchor`, `color`, `label`, `note_md`, `ink`); `anon` không có gì. Xoá tài khoản / mục là xoá theo.

### Tô sáng, ghi chú, nét vẽ (P6-14)

Không thêm migration, dùng bảng `annotations` của 014. Client tự sinh `id` (cập nhật lạc quan, không chờ server trả id). Tô sáng không ghi chú là `kind = 'highlight'`, có ghi chú là `'note'` (thêm / xoá ghi chú đổi qua lại; nét vẽ giữ `'ink'`). Bài học: anchor `{ heading?, quote, prefix, suffix, offset }` (offset tính trên chữ của bài đã gộp khoảng trắng). PDF tô sáng: `{ page, rects, quote? }`; nét vẽ: anchor `{ page }`, `ink = { v: 1, width (0.0005..0.05, theo bề rộng trang), points: [[x, y], …] (1..8000 điểm, 0..1, 4 chữ số thập phân) }`; client tính kích thước theo `ink::text` của Postgres (có dấu cách sau `,` và `:`) để không vượt 65 536 byte. Anchor cũng vậy (`fitAnchor`, trong `parseReaderAnnotation`, đường ghi của mọi dòng): bỏ surrogate lẻ (jsonb từ chối, 22P02), cả anchor ≤ 4096 byte của `anchor::text` (CJK / chữ có dấu 3 byte mỗi ký tự: trích dẫn 1000 ký tự + 50 khung PDF vượt); thừa thì bài học bỏ `prefix`, `suffix`, rồi `heading`, cuối cùng mới cắt `quote`; PDF cắt `quote` (chỉ để hiển thị) và thêm "…". Khách: localStorage `sv:annot:v1:guest:<itemId>` (cùng schema zod với dòng server, ≤ 500 mỗi mục); chuyển vào tài khoản là insert nhiều dòng một lần (id mới) rồi xoá bản trên máy. Trang /me đọc `my_annotations(null, ['highlight','note'])` rồi select `items` (RLS) lấy tên mục / không gian theo lô 100 id.

## 6c. Hình nền của tài khoản (Phase 6, 040, D-78)

### `user_wallpapers`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | `uuid`, khoá chính | Đổi mỗi lần thêm ảnh; frontend dùng làm khoá cache của nội dung ảnh |
| `user_id` | `uuid` → `profiles`, cascade | |
| `slot` | `smallint` 1 đến 5 | `unique (user_id, slot)`: tối đa 5 ảnh mỗi tài khoản. File trên R2 ở `{user_id}/{slot}` |
| `mime` | `text` | `image/webp` hoặc `image/jpeg` |
| `size_bytes` | `int` | Tối đa 3 MiB |
| `created_at` | `timestamptz` | |

### `wallpaper_prefs`

Một dòng mỗi tài khoản: `user_id` (khoá chính), `active_id` (ảnh đang dùng, `null` = không dùng; xoá ảnh thì về `null`), `cover` (30 đến 95, mặc định 75), `blur` (0 đến 20, mặc định 0), `updated_at`. Chưa có dòng thì dùng mặc định.

RLS: chỉ đọc dòng của mình, `is_account()`; không vai trò nào ghi thẳng, ghi qua RPC ở §8. Thêm ảnh: tải file lên trước rồi `add_wallpaper`. Xoá: hỏi lại danh sách, xoá file, rồi `remove_wallpaper` (nhả ô sau cùng để không xoá nhầm ảnh mới của máy khác).

## 7. Nhật ký (Phase 6)

### `audit_logs`

Như `action_logs` của shiftboard: chỉ trigger ghi, không có policy ghi cho client (migration 017, D-43).

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | `bigint` identity, khoá chính | |
| `created_at` | `timestamptz` | `now()` (giờ bắt đầu transaction; cùng transaction thì `id` xếp thứ tự) |
| `actor_id` | `uuid` | Không khoá ngoại (giữ khi tài khoản bị xoá); `null` = hệ thống (cron, SQL). Edge Function `admin-users` (`service_role`) ghi admin đang thao tác qua header `x-sv-actor` (xem dưới) |
| `actor_name` | `text` ≤ 80 | Tên hiển thị chụp lúc ghi |
| `actor_role` | `text` | `system` · `visitor` · `anonymous` · `member` · `editor` · `admin` (`current_role_name()` lúc ghi; `admin` khi lấy từ header `x-sv-actor`) |
| `action` | `text` | `insert` · `update` · `delete` · `trash` · `restore` · `publish` · `unpublish` · `password_change` · `bulk_insert` · `bulk_update` · `bulk_delete` · `undo` |
| `entity` | `text` | Tên bảng (`spaces`, `items`, `questions`…) |
| `entity_id` | `text` | `id` / `item_id` của dòng; `space_members`: `user_id`; `invite_codes`: `code`; `prompt_overrides`: `template_id`; `site_settings`: `null`; tóm tắt câu lệnh: id quiz |
| `entity_label` | `text` ≤ 200 | Tiêu đề / tên dễ đọc chụp lúc ghi (bảng con của mục lấy tiêu đề mục) |
| `space_id`, `item_id` | `uuid` | Không khoá ngoại. `invite_codes` để `space_id` null (chỉ admin đọc) |
| `diff` | `jsonb` ≤ 16 KB | Xem dưới |

Chỉ mục `(created_at desc, id desc)`, `(space_id, created_at desc)`, `(actor_id, created_at desc)`. RLS: SELECT cho `authenticated` khi `is_admin()` hoặc (`space_id` không null và `can_edit_space(space_id)`); không ai INSERT / UPDATE / DELETE (thu hồi cả của `service_role`).

**`diff`**: update = `{old: {cột: giá trị}, new: {…}}` chỉ cột đã đổi; insert = `{new}`, delete = `{old}` (bỏ cột null, bỏ `created_at`). Cột nhiễu (tham số trigger, `updated_at` luôn là nhiễu) không vào diff; lệnh chỉ đổi cột nhiễu không ghi. Chữ lớn (`body_md`, `stem_md`, `explanation_md`, `description_md`, `note_md`, `body`) → `{len, md5}`. Không bao giờ có `password_hash`. Quá 16 KB → `{truncated: true, bytes, keys}`. Đặc biệt: `password_change` = `{}` (đặt / đổi) hoặc `{cleared: true}` (gỡ); `undo` = `{kind, mode, stats, run_at}`; `bulk_*` = `{n, sample_numbers | sample_keys (≤ 20), fields (bulk_update)}`.

| Bảng | Sự kiện ghi | Cột nhiễu |
| --- | --- | --- |
| `spaces` | thêm / sửa / xoá | `sort_order`, `password_version` |
| `items` | thêm / sửa / xoá | `sort_order` |
| `links`, `item_files`, `assets`, `space_members` | thêm / sửa / xoá | — |
| `quizzes` | sửa | `question_count` |
| `lessons` | sửa | `toc`, `reading_minutes` |
| `invite_codes` | thêm / sửa / xoá | `used_count` |
| `site_settings` | sửa | — |
| `prompt_overrides` | thêm / sửa / xoá | `updated_by` |
| `import_runs` | `undone_at` null → có giá trị (`undo`) | — |
| `space_secrets` | mọi thay đổi → `password_change` | (không ghi giá trị) |
| `profiles` | sửa khi đổi `role` / `disabled` / `display_name` (`WHEN`); xoá (cả khi cascade từ `auth.users`) | `last_seen_at`, `email` |
| `questions`, `quiz_sections` | trigger câu lệnh: một dòng mỗi (câu lệnh, quiz) | `sort_order` |

Xoá do cascade (dòng cha đã mất trong cùng câu lệnh) không ghi; khoá ngoại "on delete set null" khi xoá tài khoản (chỉ các cột `created_by` / `deleted_by` / `updated_by` / `undone_by` / `actor_id` thành null) cũng không ghi, `spaces.owner_id` thành null thì vẫn ghi. Dòng bỏ qua được quyết định trước khối `exception` (không mở subtransaction). Lỗi trong trigger chỉ thành `warning`.

**Người làm** (`audit_actor()`): `auth.uid()` nếu có. Không có mà claim `role` của JWT là `service_role` (Edge Function `admin-users`, sau khi đã kiểm `is_admin()` bằng JWT của người gọi) thì lấy header `x-sv-actor`, chỉ khi đó là admin đang hoạt động; client thường không có claim `service_role` nên header họ gửi bị bỏ qua. Còn lại `system`. Xoá tài khoản đi thẳng GoTrue (không có header): sau khi xoá xong Edge Function gọi `audit_attribute_account_delete(p_actor, p_user)` (chỉ `service_role`), gắn admin vào các dòng `system` cùng giao dịch (cùng `created_at`) với dòng xoá hồ sơ trong 10 phút gần nhất và có nhắc tới người bị xoá. Dọn: `prune_audit_logs()` xoá dòng cũ hơn `audit_retention()` (180 ngày) nếu gọi tay; job pg_cron đề xuất ở `supabase/proposals/017b_prune_audit.sql` **không được duyệt** (chủ dự án 2026-12-21: giữ nhật ký mãi). Xác nhận email hộ và đặt lại mật khẩu sửa `auth.users` (trigger không thấy): Edge Function gọi `audit_account_event(p_user, p_event)` (032, D-71, chỉ `service_role`), người làm cũng lấy qua `audit_actor()`.

## 7b. Lịch sử nhập, mẫu prompt (Phase 6, 012)

### `import_runs`

Một dòng mỗi lần nhập (P6-07, D-37): mọi lần `import_quiz`; `save_lesson` khi `source.via = 'ai-paste'`.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `item_id` / `space_id` | uuid FK (cascade) | Xoá mục / không gian là xoá lịch sử |
| `kind` | text | `quiz` \| `lesson` |
| `mode` | text | `append` \| `replace_section` \| `replace_all` \| `new_section` (wizard gửi `source.saveMode`) \| `lesson` |
| `actor_id` / `undone_by` | uuid FK `profiles` (set null) | |
| `source` | jsonb object | Chỉ giữ `via`, `template`, `templateVersion`, `override` |
| `stats` | jsonb object | Quiz: `inserted`, `updated`, `deleted`, `sections_created`; bài học: `body_chars`, `toc` |
| `inserted_question_ids` / `created_section_ids` / `deleted_question_ids` | uuid[] | So tập id trước–sau lần nhập |
| `snapshot` | jsonb, null | Ảnh chụp trước khi ghi (chỉ phần bị đụng). Null khi > 8 MB hoặc đã dọn. **Không cấp quyền select cho client** |
| `snapshot_bytes` | int ≥ 0 | Kích thước ảnh chụp (kể cả khi không lưu) |
| `undoable` | bool | false = quá lớn / đã dọn |
| `base_updated_at` / `target_updated_at` | timestamptz | `updated_at` của quiz / bài trước và sau lần nhập; khác `target` lúc hoàn tác = `stale` |
| `target_meta` | jsonb null | Bài học: `{ title, summary }` của mục ngay sau lần nhập; tiêu đề / tóm tắt hiện tại khác = `stale` (đổi tên ở tab Mục không chạm `lessons.updated_at`). Quiz: null |
| `created_at` / `undone_at` | timestamptz | |

Index (`item_id`, `created_at desc`) và (`space_id`). RLS: select khi `can_edit_item(item_id)`; không có policy ghi (chỉ RPC security definer ghi). `prune_import_runs()` (không cấp cho client, job pg_cron `studyvault-prune-imports` 04:10 hằng ngày ở `016_approved_jobs`) giữ 20 lần mới nhất mỗi mục (luôn giữ lần mới nhất chưa hoàn tác) và bỏ ảnh chụp quá 90 ngày.

### `prompt_overrides`

Bản admin sửa của mẫu prompt (P6-08, 08 §3.1). `template_id` text PK (`^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 40), `body` text (1..50 000 ký tự, không toàn khoảng trắng), `based_on_version` int 1..9999, `updated_by` FK `profiles` (set null), `updated_at`. Trigger `prompt_overrides_set_meta` ghi `updated_by = auth.uid()`, `updated_at = now()`. RLS: select khi `can_create_space()` (admin; biên tập viên sau 011); insert / update / delete khi `is_admin()`. Quyền bảng: `authenticated` có select, delete, insert / update chỉ (`template_id`, `body`, `based_on_version`). Client không kiểm chỗ trống ở server: bản sai bị bỏ qua khi dùng (08 §3.1).

## 7c. Vận hành, lượt xem (Phase 6, 021, D-47)

Mọi bảng dưới đây bật RLS, không có policy và không cấp quyền cho `anon` / `authenticated`: chỉ hàm security definer đọc / ghi. Đặc tả luật đếm ở [10 §4](10-security-and-privacy.md), vận hành ở [deployment-and-ops §6](../plan/deployment-and-ops.md).

| Bảng | Cột | Ghi chú |
| --- | --- | --- |
| `ops_status` | `key` text PK (`^[a-z0-9_.-]{1,60}$`), `value` jsonb object ≤ 16 KB, `updated_at` | `backup.sh` trên VPS ghi key `backup` bằng role postgres; `record_view` ghi `views.no_ip` (cách nhau ≥ 5 phút). Admin đọc qua `admin_status()` |
| `backup_requests` | `id` bigint identity PK, `requested_by` FK `profiles` set null, `requested_at`, `status` (`pending` / `running` / `done` / `failed`; unique một dòng `pending`/`running`), `started_at`, `finished_at`, `object_key` (`^studyvault/backups/…`), `size_bytes`, `error` ≤ 500 | Nút "Sao lưu lên R2" (027, D-59): admin tạo qua `request_backup()`, đọc qua `list_backups()`; `backup-r2.sh` trên VPS gọi `backup_claim()` / `backup_finish()` bằng `supabase_admin` |
| `view_salts` | `day` date PK, `salt` bytea ≥ 16 byte | Muối của ngày UTC, `record_view` tự tạo. Còn muối thì dò lại được IPv4, nên job `studyvault-prune-views` (022) xoá khi hết ngày và `backup.sh` không sao lưu dữ liệu bảng này |
| `view_seen` | (`day`, `hash`, `space_id`, `item_key`) PK | Chống trùng (người xem, trang, ngày); `item_key` toàn 0 = trang không gian, toàn f = dấu "đã đếm người xem cho không gian". Không sao lưu, job dọn (022) giữ 2 ngày |
| `view_ip_day` | (`day`, `ip_hash`) PK, `n` int | Số cặp (người xem, trang) mới theo IP đã băm (IPv6 theo /64), trần 1000 mỗi ngày (khoá advisory theo IP từ 022 nên beacon đồng thời không vượt). Không sao lưu, job dọn (022) giữ 2 ngày |
| `space_view_daily` | (`space_id` FK `spaces` cascade, `item_key`, `day`) PK, `views`, `visitors` int ≥ 0 | Số liệu theo ngày UTC; `item_key` toàn 0 = cả không gian, còn lại = id mục (không khoá ngoại: mục đã xoá hẳn vẫn giữ số liệu). 021b giữ 400 ngày |

## 8. RPC

| Hàm | Ai gọi | Làm gì |
| --- | --- | --- |
| `space_access(p_slug)` | mọi người | Trả siêu dữ liệu không gian + `can_view` + `reason` |
| `unlock_space(p_space_id, p_password)` | có phiên (kể cả ẩn danh) | Kiểm mật khẩu, chặn dồn, cấp quyền |
| `set_space_password(p_space_id, p_password)` | `can_manage_space` (từ 011; trước đó `can_edit_space`) | Đặt / đổi (null = gỡ), tăng `password_version` |
| `publish_space(p_space_id, p_publish)` | `can_manage_space` (từ 011; trước đó `can_edit_space`) | Kiểm điều kiện (mật khẩu đã đặt nếu `password`) rồi đổi `status` |
| `get_quiz(p_item_id)` | `can_view_item` | Cả quiz dạng JSON: settings, sections, questions (đường cũ; frontend không còn gọi). Từ 023: người không sửa được nhận `answer` / `explanation_md` null với quiz kín, mỗi lần gọi ghi `ops_touch('legacy.get_quiz.viewer')`. Từ 026 (bước 2): người không sửa được luôn nhận `answer` / `explanation_md` null (mọi quiz, không kèm `has_explanation`), bỏ `ops_touch`, stable; người sửa được đủ đáp án + `flags`. Từ 036: quiz kín + người không sửa được → `forbidden` `exam_server_only` |
| `get_quiz_content(p_item_id, p_mode)` (023, D-51) | `anon`, `authenticated`; theo mode | `edit` (người sửa được, đủ cả `flags`), `practice` (quiz cho luyện tập hoặc người sửa được; không thì `forbidden` `mode_not_allowed:practice`), `questions` (mọi người xem được; `answer` / `explanation_md` null, kèm `has_explanation`; quiz kín: 036 từ chối `exam_server_only`, trừ tài khoản đang có phiên chưa nộp thì nhận đề của phiên đó), `setup` (035, D-74: chỉ cài đặt, `sections` không mô tả, `questions` chỉ có id / phần / số / `tags` / `difficulty` / thứ tự, `has_paper`, `paper_pages`, `paper_hidden: true`). Dạng = dạng `get_quiz` + `answers_included`, `exam_accounts_only` (giá trị đang dùng), `assets: [{ name, storage_path, mime, width, height }]` (mode `questions`: chỉ ảnh của đề / phương án), `paper: { storage_path, original_name, size_bytes, page_count, allow_download } \| null` |
| `start_exam(p_payload)` (023) | `anon`, `authenticated` | `{ quiz_id, client_id (tài khoản) \| secret (khách, 64 hex), question_ids (1..2000, không trùng), time_limit_s?, config? }`. Kiểm theo thứ tự: dạng → quiz xem được và còn sống → quiz cho thi (hoặc người sửa được) → khách và `examAccountsOnly` → idempotent → giới hạn → bỏ id lạ (hết sạch → `invalid_input` `question_ids`). Trả `{ session_id, started_at, deadline_at, server_now, question_ids }`; payload có `paper: true` (035, D-74) thì kèm `content` = đề không đáp án của các câu trong phiên |
| `get_exam_paper(p_session_id, p_secret = null)` (035, D-74) | `anon`, `authenticated` | Giờ của phiên như `exam_state` + `content` như `start_exam`, kể cả phiên đã nộp; bí mật sai / người khác / quiz không còn xem được → `not_found` |
| `submit_exam(p_payload)` (023) | `anon`, `authenticated` | `{ session_id?, secret?, answers: [{ q, c }] ≤ 500, final = true, duration_s? }`; không có `session_id` thì tạo phiên muộn (kèm trường của `start_exam` + `started_at`, `time_unverified`). `final: false` → `{ session_id, final: false, saved }`, không điểm. `final: true` → chấm bằng `progress_grade`, trả kết quả như `get_exam_review`; nộp lại → cùng kết quả `replayed: true`; quá 7 ngày → `expired` |
| `exam_state(p_session_id, p_secret = null)` (030) | `anon`, `authenticated` | Giờ của phiên: `{ session_id, started_at, deadline_at, time_limit_s, server_now, strict, submitted }`; bí mật sai / người khác → `not_found` |
| `get_exam_review(p_session_id, p_secret = null)` (023) | `anon`, `authenticated` (volatile, chỉ POST) | Kết quả của phiên đã nộp, công tắc đọc lúc gọi; phiên dở → `not_submitted`; bí mật sai / người khác / quiz không còn xem được → `not_found`. Kết quả: `{ session_id, quiz_id, attempt_id, final, replayed, submitted_at, late, time_unverified, duration_s, correct, wrong, blank, total, score_pct, reveal, results, per_section, assets }`; công tắc bật: `results = [{ q, c, ok, answer, explanation_md }]` cho mọi câu của lần nộp, `per_section`, `assets` (ảnh lời giải); tắt: `results = [{ q, c }]`, hai mảng kia rỗng |
| `my_exam_history(p_quiz_id = null, p_limit = 100)` (037, D-75) | `authenticated`, `is_account()` | Bài thi đã nộp của tôi ở một quiz (null = mọi quiz còn xem được), mới nộp trước, `p_limit` 1..200: `{ total, sessions: [{ session_id, quiz_id, item_slug, title, space_slug, space_title, submitted_at, score_pct, correct, wrong, blank, total, duration_s, late, auto_submitted, time_unverified }] }`; `total` đếm cả bài không nằm trong danh sách. Không có câu hỏi, lựa chọn, đáp án. Quiz không xem được → `not_found` |
| `my_revealed_answers(p_quiz_id)` (023) | `authenticated` + `is_account()` | Kho đáp án của quiz có luyện tập: `{ reveal, answers: [{ q, answer, explanation_md }], assets }` của mọi câu đã có trong một lần nộp của người gọi; công tắc tắt hoặc quiz chỉ thi (034, D-73) → `{ reveal: false, answers: [], assets: [] }` |
| `check_embedded_answers(p_lesson_item_id, p_answers)` (023, D-56) | `anon`, `authenticated` | Chấm câu nhúng tham chiếu, không ghi gì. `p_answers` ≤ 50 `{ q, c }`. Trả `{ results: [{ q, checkable: false } \| { q, checkable: true, ok, answer, explanation_md }], assets }`; chấm được khi quiz của câu cùng không gian với bài, còn sống, xem được và cho luyện tập (người sửa được bỏ qua điều kiện cuối) |
| `readable_exam_assets(p_session_id, p_secret, p_paths)` (024) | `anon`, `authenticated` (volatile, chỉ POST) | Đường dẫn file mở được theo một phiên (dùng bởi `files` `sign-download` khi có `exam`): ảnh đề / phương án của câu trong phiên và đề PDF, kể cả chưa nộp (035, D-74); ảnh lời giải chỉ khi đã nộp và công tắc bật. Sai phiên / bí mật → rỗng |
| `remove_quiz_paper(p_item_id)` (024) | `authenticated`, người sửa được, mục còn sống, loại quiz | Gỡ đề PDF, trả `{ previous_path }` để client xoá file R2 |
| `can_duplicate_space(p_space_id)` (025, D-55) | `authenticated` | `can_manage_space` hoặc (`allow_duplicate` và `can_edit_space`); giao diện chỉ phản ánh |
| `prune_exam_data()` (023) | không cấp cho client | Job pg_cron `studyvault-prune-exams` mỗi giờ (phút 40): `exam_rate` > 2 ngày, mọi phiên khách > 12 giờ (đã nộp hay chưa), phiên tài khoản dở > 30 ngày; không đụng phiên tài khoản đã nộp |
| `import_quiz(p_item_id, p_payload, p_mode)` | `can_edit_space` | Lưu SVQF đã kiểm; `p_mode`: `append` / `replace_section` / `replace_all`; một transaction. Từ 012 ghi `import_runs` + ảnh chụp; `p_payload.source.returnRunId = true` thì trả thêm `run_id` |
| `export_quiz(p_item_id)` | `can_view_item`, rồi `can_edit_item` (026) | Trả SVQF v1 (có đáp án). Không xem được → `not_found`; xem được mà không sửa được → `forbidden` (026; quiz kín giữ detail `secret_quiz` của 023) |
| `get_lesson(p_item_id)` | `can_view_item` | Bài học + asset mà thân bài gọi tới (đường dẫn R2, chưa ký); ảnh riêng của mục khác thêm điều kiện `quiz_asset_allowed` (024) |
| `save_lesson(p_item_id, p_lesson jsonb)` | `can_edit_space` | Lưu thân bài + toc + reading_minutes, front matter (`title`, `summary` vào `items`); `base_updated_at` chống ghi đè. Từ 012 là lớp bọc `save_lesson_core`: `source.via = 'ai-paste'` thì ghi `import_runs`, `source.returnRunId = true` thì trả thêm `run_id` |
| `set_item_file(p_item_id, p_file jsonb)` | `can_edit_space` | Gắn / thay file của mục `pdf` / `html` / đề PDF của `quiz` (024, chỉ `application/pdf`), sửa `allow_download` |
| `register_asset(p_space_id, p_asset jsonb)` / `rename_asset(p_asset_id, p_name)` / `delete_assets(p_ids)` | `can_edit_space` | Quản lý asset của không gian |
| `save_question(p_question jsonb)` | `can_edit_space` | Tạo/sửa một câu, kiểm ràng buộc kiểu |
| `reorder_items(p_space_id, p_ids)` / `reorder_questions(p_section_id, p_ids)` | `can_edit_space` | |
| `submit_attempt(p_payload)` (P5) | `is_account()` + `can_view_item` | Chấm lại ở server, ghi `attempts` + `question_stats`; idempotent theo `client_id`; `final = false` = ghi từng câu của phiên luyện tập hoặc phần đầu của lượt chia nhỏ; ≤ 2000 câu / lượt, ≤ 30 lượt mới / phút (`rate_limited`). Từ 023: chế độ quiz không cho → `forbidden` `mode_not_allowed:<mode>`; mode `exam` trên quiz kín → `forbidden` `exam_server_only`; từ 026: mode `exam` của người không sửa được → `forbidden` `exam_server_only` trên mọi quiz (bài thi chỉ qua `submit_exam`; người sửa được vẫn gửi được); quiz kín không ghi `question_stats` |
| `my_quiz_summary(p_quiz_id)` (P5) | `is_account()` + `can_view_item` | Số lượt đã nộp, điểm tốt nhất / gần nhất, số câu đã làm, id câu sai còn lại, id câu đánh dấu. Quiz kín: `wrong_ids` rỗng (023); `my_wrong_questions`, `my_due_questions`, `my_review_status`, `my_due_summary` cũng trả rỗng cho quiz kín, không lỗi |
| `my_wrong_questions(p_quiz_id)` (P5) | `is_account()` + `can_view_item` | Danh sách id câu sai còn lại (theo thứ tự trong quiz) |
| `toggle_flag(p_question_id, p_flagged)` (P5) | `is_account()` + `can_view_item` | Đặt cờ đánh dấu (`null` = đảo), trả giá trị mới |
| `reset_my_wrong(p_quiz_id)` (P5) | `is_account()` | Xoá danh sách câu sai (một quiz hoặc tất cả), giữ bộ đếm |
| `delete_my_progress(p_item_id)` (P5) | `is_account()` | Xoá lượt làm, thống kê câu, vị trí đọc của một mục (null = toàn bộ); trả số dòng đã xoá; từ 023 xoá cả `exam_sessions` của mình (không xoá `exam_rate`) |
| `import_guest_progress(p_payload)` (P5) | `is_account()` | Đưa câu sai của khách lên tài khoản (≤ 200 quiz, ≤ 10 000 id mỗi lần); quiz / câu không xem được thì bỏ qua và đếm; trả `imported_quiz_ids` để client chỉ xoá câu sai của khách thuộc quiz đã nhận |
| `save_lesson_progress(p_item_id, p_position, p_completed)` (P5) | `is_account()` + `can_view_item` | Ghi vị trí đọc, đánh dấu đã đọc xong / chưa |
| `my_lesson_progress(p_item_id)` (P5) | `is_account()` + `can_view_item` | Vị trí đọc của tôi (null nếu chưa có) |
| `my_progress()` (P5) | `is_account()` | Trang `/me`: quiz đã làm (điểm, số lượt, câu sai còn lại), bài đang đọc; chỉ mục người gọi còn xem được |
| `my_space_progress(p_space_id)` (P5) | `is_account()` + `can_view_space` | Tiến độ của tôi trên từng mục của một không gian |
| `quiz_stats(p_quiz_id)` (P5) | `can_edit_item` | Số lượt, số người, điểm trung bình, 20 câu sai nhiều nhất; danh sách "Ai đã làm" chỉ khi `is_admin()` (D-20). Từ 023: quiz kín lấy câu sai nhiều nhất từ `exam_sessions.results` (cả khách); thêm `exam_flags { submitted, late, time_unverified }` |
| `my_due_summary()` (P6, 013) | `is_account()` | Thẻ "Hôm nay cần ôn" ở `/me`: mỗi quiz còn câu đến hạn một dòng `{quiz_id, item_id, title, space_slug, space_title, item_slug, due, oldest_due_at, total_due, total_quizzes}` (hai trường tổng tính trên mọi quiz đến hạn, giống nhau ở mọi dòng), quá hạn lâu nhất trước, ≤ 50; bỏ mục / không gian đã xoá mềm và mục không xem được |
| `my_due_questions(p_quiz_id, p_limit = 200)` (P6, 013) | `is_account()` + `can_view_item`, mục chưa xoá mềm | Id câu đến hạn của tôi (`uuid[]`), quá hạn lâu nhất trước; `p_limit` kẹp 1..2000 |
| `my_review_status(p_quiz_id)` (P6, 013) | `is_account()` + `can_view_item`, mục chưa xoá mềm | `{quiz_id, due, scheduled, next_due_at}`: số câu đến hạn, số câu có lịch, lần ôn tới (câu chưa tới hạn gần nhất) |
| `cleanup_progress_data()` (P5) | pg_cron (không cấp cho client) | Xoá lượt dở (`finished_at` null) không đụng tới quá 30 ngày |
| `admin_stats()` | admin | Số liệu tổng quan |
| `check_invite(p_code)` | mọi người | `{ valid, reason: 'ok' \| 'not_found' \| 'expired' \| 'used_up' \| 'revoked' \| 'signup_disabled' }` |
| `create_invite(p_note, p_max_uses, p_expires_at, p_role)` | admin | Sinh mã ngẫu nhiên, trả mã |
| `create_invite(p_note, p_max_uses, p_expires_at, p_role, p_space_id)` (P6, 011) | admin (+ `can_manage_space` khi có `p_space_id`) | Như bản 4 tham số, gắn mã vào không gian. Bản 5 tham số **không có giá trị mặc định** để PostgREST không gặp hai hàm cùng khớp (PGRST203); bản 4 tham số giữ nguyên chữ ký, gọi bản 5 với `null` |
| `list_editable_spaces(p_include_trashed = false)` (P6, 011) | tài khoản (`security invoker`) | Không gian người gọi sửa được (RLS quyết định), theo `sort_order`, mới nhất trước; mặc định bỏ không gian trong thùng rác |
| `list_space_members(p_space_id)` (P6, 011) | `can_edit_space` | `[{ user_id, display_name, email, role, account_role, disabled, created_at }]`, chủ ở đầu (`role = 'owner'`); `email`, `account_role`, `disabled` chỉ có khi người gọi là admin (người khác nhận `null`) |
| `add_space_member(p_space_id, p_email, p_role = 'viewer')` (P6, 011) | `can_manage_space` | Khớp đúng `lower(email)` của tài khoản đang hoạt động; trả `{ status: 'added' \| 'updated' \| 'not_found' \| 'not_editor_account' \| 'is_owner', user_id? }` |
| `set_space_member_role(p_space_id, p_user_id, p_role)` / `remove_space_member(p_space_id, p_user_id)` (P6, 011) | `can_manage_space` | Đổi vai trò (`editor` cần tài khoản editor: `not_editor_account`) / gỡ (chủ: `owner_implicit`; không có dòng: `not_found`) |
| `is_editor()` / `can_create_space()` / `can_manage_space(p_space_id)` (P6, 011) | mọi người | Hàm quyền, xem 04 §2.1 |
| `revoke_invite(p_code)` | admin | Đặt `revoked_at` |
| `user_progress(p_user_id)` (P5) | admin, hoặc chính người đó | Tóm tắt theo quiz / bài học của một người (cùng dạng `my_progress`) |
| `my_bookmarks()` (P6-17) | `is_account()` | Dấu trang của tôi còn xem được: `[{ id, item_id, title, type, space_id, space_slug, space_title, item_slug, anchor, label, created_at }]`, mới nhất trước, tối đa 1000; bỏ mục / không gian có `deleted_at` kể cả với người sửa được |
| `list_import_runs(p_item_id)` (P6-07, 012) | `can_edit_item` (không: `forbidden` nếu xem được, còn lại `not_found`) | 50 lần nhập gần nhất: `{ id, kind, mode, actor_id, actor_name, source, stats, inserted_count, sections_created_count, deleted_count, snapshot_bytes, undoable, created_at, undone_at, undone_by, undone_by_name, latest, stale }`, không có ảnh chụp |
| `undo_import_run(p_run_id, p_force = false)` (P6-07, 012) | `can_edit_item` | Hoàn tác lần mới nhất chưa hoàn tác; lỗi `not_latest` / `already_undone` / `not_undoable` / `stale` (gửi lại `p_force = true`) / `undo_conflict`; trả `{ restored, deleted, reinserted }` |
| `my_annotations(p_item_id, p_kinds)` (P6-17) | `is_account()` | Dòng `annotations` của tôi ở một mục hoặc mọi mục (null), lọc loại (null = mọi loại; mảng rỗng / loại lạ = `invalid_input`, detail `kinds`), chỉ mục còn xem được (không xem được / không tồn tại → `[]`): `[{ id, item_id, kind, anchor, color, label, note_md, ink, created_at, updated_at }]`, cũ trước. Đường đọc chính (trình đọc, xuất dữ liệu): kiểm quyền một lần mỗi mục |
| `delete_my_annotations(p_item_id, p_kinds)` (P6-17) | `is_account()` | Xoá dòng `annotations` của tôi: một mục hoặc tất cả (null), lọc loại (null = mọi loại; mảng rỗng / loại lạ = `invalid_input`, detail `kinds`); xoá được cả dòng đã ẩn vì mất quyền; trả số dòng đã xoá |
| `my_wallpapers()` (P6-47, 040) | `is_account()` | `{ wallpapers: [{ id, slot }], active_id, cover, blur }`. Ba RPC dưới trả cùng dạng này, là trạng thái mới |
| `add_wallpaper(p_slot, p_mime, p_size_bytes)` / `remove_wallpaper(p_id)` (P6-47) | `is_account()`, của mình | Ghi nhận ảnh vừa tải lên và dùng luôn (lỗi `wallpaper_slot_taken` khi ô đã có ảnh) / gỡ ảnh (id lạ: không lỗi) |
| `set_wallpaper_prefs(p_active_id, p_cover, p_blur)` (P6-47) | `is_account()`, ảnh của mình | Đổi ảnh đang dùng, độ phủ, độ mờ; lỗi `not_found`, `invalid_input` |
| `trash_space(p_space_id)` / `trash_item(p_item_id)` (P6-04, 015) | `can_manage_space` / `can_edit_space` | Đưa vào thùng rác, idempotent, trả mốc xoá hẳn (`deleted_at` + 30 ngày); `trash_item` trong không gian đã trong thùng rác → `space_in_trash` |
| `restore_space(p_space_id, p_new_slug = null)` / `restore_item(p_item_id, p_new_slug = null)` (P6-04, 015) | `can_manage_space` / `can_edit_space` | Khôi phục, trả `{ id, slug }` (mục thêm `space_id`); slug đã bị dùng → `slug_taken`, truyền `p_new_slug`; mục trong không gian đã trong thùng rác → `space_in_trash` |
| `purge_space(p_space_id)` / `purge_item(p_item_id)` (P6-04, 015) | `can_manage_space` / `can_edit_space` | Chỉ dòng đã trong thùng rác (`not_in_trash`); `purge_item` khi không gian đang trong thùng rác → `space_in_trash`; xoá hẳn (cascade), đưa `item_files` / `assets` (vùng `content`) và ảnh bìa `covers/<space_id>/…` (vùng `public`) vào `storage_gc_queue`; trả mảng đường dẫn |
| `list_trash()` (P6-04, 015) | admin / editor | `{ spaces: [{ id, slug, title, visibility, status, deleted_at, deleted_by, deleted_by_name, purge_at, item_count }], items: [{ id, slug, title, type, status, space_id, space_slug, space_title, deleted_at, deleted_by, deleted_by_name, purge_at, question_count }] }` |
| `claim_storage_gc(p_limit = 100)` / `ack_storage_gc(p_ids)` (P6-04, 015) | admin | Nhận tối đa 1..500 dòng (`for update skip locked`, `attempts` + 1, bỏ dòng có `attempts` ≥ 10) trả `(id, area, path)`; ack xoá dòng, trả số dòng đã xoá |
| `purge_expired_trash()` (P6-04, 015) | không cấp cho client | Xoá hẳn mọi dòng quá 30 ngày (job pg_cron `studyvault-purge-trash` 04:20, `016_approved_jobs`); trả `{ spaces, items }` |
| `duplicate_item(p_item_id, p_target_space_id, p_slug, p_title)` (P6-05, 018; quyền ở 025) | `can_duplicate_from` nguồn (025: `can_manage_space`, hoặc `allow_duplicate` + `can_edit_space`; người sửa được mà công tắc tắt → `forbidden` detail `duplicate_disabled`) + `can_write_space` đích | Chép một mục (cùng hoặc khác không gian; `p_target_space_id` null = cùng không gian) trong một transaction: mục nháp, đứng cuối (`max(sort_order) + 10`), `created_by` = người gọi; link; quiz (cập nhật dòng `quizzes` trigger tạo: `settings`, `language`, `source` + `duplicatedFrom`), phần (khớp theo `key`), câu (id mới, cùng số, bỏ `flags`); bài học (thân bài, `layout`, `tags`, `toc`, `reading_minutes`, `source` + `duplicatedFrom`); `item_files` và asset riêng của mục với đường dẫn R2 mới. Asset riêng trùng tên trong đích (luôn vậy khi cùng không gian) được đặt tên mới `<tên>-2.<đuôi>`… và `asset:` trong thân bài đổi theo. Sang không gian khác: chép asset `_shared` mà thân bài học gọi tới; đích đã có tên đó ở `_shared` cùng `sha256` thì dùng lại, còn lại (khác `sha256`, thiếu `sha256` ở một trong hai bên, hoặc là ảnh riêng của mục khác) → `asset_name_conflict` (detail = các tên). Không chép tiến độ, lượt làm, `question_stats`, ghi chú, `import_runs`. `p_slug` / `p_title` null = `<slug>-ban-sao` / `<tiêu đề> (bản sao)`. Lỗi: `not_found`, `forbidden`, `in_trash` (nguồn hoặc đích), `slug_invalid`, `slug_taken` (detail `in_trash` khi slug bị mục trong thùng rác giữ), `invalid_input` (detail `title`). Trả `{ item_id, space_id, slug, file_copies: [{ from, to, area }] }`. Từ 024: quiz chép cả đề PDF (`item_files`) và ảnh dùng chung mà câu hỏi gọi tới (sang không gian khác, cùng luật trùng tên), sửa `asset:` trong đề / phương án / lời giải khi ảnh riêng đổi tên |
| `duplicate_space(p_space_id, p_slug, p_title)` (P6-05, 018; quyền ở 025) | `can_duplicate_from` nguồn (025; 022: `can_manage_space`) + `can_create_space()` | Chép cả không gian: `private`, `draft`, không mật khẩu (`password_version` 0, không dòng `space_secrets`), không `space_members` / `space_grants`, chủ = người gọi, `allow_duplicate = false`; giữ mô tả, màu, biểu tượng, `listed`, `grant_ttl`; ảnh bìa dưới `covers/<id nguồn>/` chép sang `covers/<id mới>/` (cặp vùng `public`); mọi asset `_shared`; mọi mục còn sống (giữ trạng thái và `sort_order`, an toàn vì không gian là nháp) qua cùng lõi `duplicate_item_core`. ≤ 500 mục và ≤ 2000 cặp file, quá → `too_large` (detail `items=… files=…`). Lỗi khác như `duplicate_item`. Trả `{ space_id, slug, item_count, file_copies }` |
| `search_content(p_q, p_space_id = null, p_types = null, p_limit = 20, p_offset = 0)` (P6-10, 019) | mọi người (kết quả theo quyền xem) | Tìm toàn site (05 §9b, D-45): `p_types` ⊂ `space` / `lesson` / `quiz` / `question` / `pdf` / `html` / `link` (null = tất cả); trả `{ hits: [{ kind, space_id, space_slug, space_title, item_id, item_slug, item_title, item_type, question_id, number, section_key, heading, heading_n, excerpt, rank }], total_estimate }`. Chỉ nội dung đã xuất bản, không trong thùng rác (kể cả admin); không gian không liệt kê chỉ với người sửa được / thành viên / có quyền mở khoá còn hạn; không bao giờ đọc `answer` / `explanation_md`. Từ 024 bỏ câu của quiz có đề PDF (đề giữ chỗ "Câu N"). Lỗi `invalid_input` (detail `q` 2..200 ký tự sau chuẩn hoá / `limit` 1..50 / `offset` 0..500 / `types`). Index GIN theo biểu thức trên `spaces`, `items`, `questions` (không có cột tsvector ở các bảng này); thân bài học ở bảng phụ `lesson_search` (`item_id` PK → `lessons` cascade, `body_text` = thân bài đã bỏ khối `:::quiz` / thụt lề dòng trong fence, `tsv` + GIN; trigger `lessons_search_sync` giữ đồng bộ; RLS bật, không policy, không cấp cho `anon` / `authenticated`); `search_normalize(text)` và `question_options_text(jsonb)` cấp cho `anon` / `authenticated` / `service_role` vì nằm trong biểu thức index |
| `get_embedded_questions(p_lesson_item_id, p_refs)` (P6-16, 020) | `can_view_item` bài học, rồi `can_view_item` từng quiz | Câu hỏi nhúng `:::quiz item=… ref=…` (07 §2.7, D-46). `p_refs` là mảng ≤ 50 phần tử `{ item, section, number }`; quiz tìm theo (không gian của bài học, `lower(slug)`), chỉ cùng không gian, phải xem được và `deleted_at is null` (quiz trong thùng rác thiếu với cả người sửa). Trả mảng theo đúng thứ tự `p_refs`: `{ ref, id, type, stem_md, options, lock_options, answer, explanation_md, section_title, number }` hoặc `{ ref, missing: true }`; không có `flags`. Đến 025 có đáp án như `get_quiz` (D-07). Từ 023 (D-56): câu của quiz kín → `{ ref, missing: true }` với người không sửa được; thêm khoá `checkable` (chấm được bằng `check_embedded_answers`), `learner_hidden` (câu thuộc quiz kín: chỉ người sửa được thấy, trình đọc báo riêng cho người soạn), `assets` (ảnh của đề / phương án, không có ảnh lời giải); từ 026 (bước 2): `answer` / `explanation_md` luôn null với mọi người, kể cả người sửa được (khoá vẫn có). Bài không xem được / không có → `not_found`; `p_refs` sai → `invalid_input` (detail `refs` / `too_many_refs` / `ref`) |
| `record_view(p_space_id, p_item_id = null)` (P6-24, 021) | mọi người (`anon`, `authenticated`) | Đếm một lượt xem trang không gian / mục; không trả gì, không báo lỗi. Bỏ qua người không xem được, người sửa được không gian, UA rỗng / bot; trần theo IP, theo không gian, khi thiếu IP (10 §4, D-47) |
| `prune_view_stats()` (P6-24, 022) | không cấp cho client | Job pg_cron `studyvault-prune-views` 00:20 UTC hằng ngày (021b, chủ dự án duyệt): xoá `view_salts` của mọi ngày trước hôm nay, `view_seen` / `view_ip_day` cũ hơn 2 ngày, `space_view_daily` cũ hơn 400 ngày; trả `{ salts, seen, ip, daily }` |
| `prune_job_log()` (P6-37, 031) | không cấp cho client | Job pg_cron `studyvault-prune-job-log` 04:30 UTC hằng ngày (chủ dự án duyệt, D-69): xoá `cron.job_run_details` cũ hơn 7 ngày, giữ lần chạy gần nhất của mỗi job; trả số dòng đã xoá |
| `space_view_stats(p_space_id, p_days = 30)` (P6-24, 021) | `can_edit_space` (không: `forbidden`) | `{ from, to, days: [{ day, views, visitors }], items: [{ item_id, slug, title, type, deleted, views, last_day }], totals }`; `p_days` kẹp 1..400 |
| `site_view_top(p_days = 30, p_limit = 10)` (P6-24, 021) | admin | Không gian xem nhiều nhất: `[{ space_id, slug, title, deleted, views, visitors }]`; `p_limit` kẹp 1..50 |
| `admin_status()` (P6-23, 021) | admin | Trang `/admin/status`: giờ server, bản Postgres, dung lượng DB, bảng lớn nhất, migration đã chạy, lần chạy cron gần nhất, `ops_status`, dung lượng file, hàng đợi dọn R2, cờ IP của thống kê |
| `request_backup()`, `list_backups(p_limit)` (P6-34, 027) | admin | Nút "Sao lưu lên R2": tạo yêu cầu (đang có yêu cầu mở thì trả lại nó; 5 phút một lần → `rate_limited`), xem các lần gần nhất. `backup_claim()` / `backup_finish()` không cấp cho client |
| `restore_code_create` / `restore_code_cancel` / `restore_code_confirm` / `restore_list` (P6-35, 029) | chỉ `service_role` (Edge Function `restore`) | Khôi phục từ R2 bằng OTP: tạo yêu cầu + HMAC của mã, huỷ khi thư hỏng, đối chiếu mã, xem các lần gần nhất. `restore_claim()` / `restore_finish()` / `restore_log()` chỉ máy chủ gọi |

## 9. Quy ước migration

Theo D-17 (giống shiftboard) và D-27:

- File trong `supabase/migrations/` đánh số ba chữ số: `001_init.sql`, `002_spaces.sql`, … Prod chạy bằng `npm run db -- migrate` (Claude tự chạy, D-27); người cài lại trên máy mới cũng chạy lệnh này (hoặc dán từng file vào SQL Editor) theo `supabase/README.md`. Tên kiểu `NNN_ten.sql` cũng hợp lệ với Supabase CLI, nên CI dựng DB local từ đúng các file này.
- Đầu mỗi file ghi chú: làm gì, cần file nào chạy trước, chạy lại có an toàn không.
- Viết để **chạy lại được** khi không tốn công: `create table if not exists`, `create or replace function`, `drop policy if exists … ; create policy …`, `insert … on conflict do nothing`.
- **Không sửa file đã chạy ở prod.** Đổi hàm thì viết file mới `create or replace`. Chạy xong báo lại đã chạy file nào.
- Prod là nơi duy nhất (D-19), Deploy Preview cũng dùng nó: migration phải **tương thích ngược** với frontend đang chạy (thêm trước, dùng sau, xoá ở file sau cùng).
- Sau mỗi migration: `npm run gen:types` (SSH vào VPS, gọi trình sinh kiểu của `supabase-meta`, cần `SUPABASE_SSH`), rồi `npm run build` để bắt lệch kiểu.
- Mỗi bảng mới phải có: `enable row level security`, policy đầy đủ, test pgTAP. Thiếu một trong ba thì chưa xong.
