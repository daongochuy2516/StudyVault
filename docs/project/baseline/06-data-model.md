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
  items ||--o| item_files : "type=pdf|html"
  items ||--o| links : "type=link"
  quizzes ||--o{ quiz_sections : has
  quiz_sections ||--o{ questions : has
  spaces ||--o{ assets : "ảnh dùng trong bài"
  profiles ||--o{ attempts : "P5"
  questions ||--o{ question_stats : "P5"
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
| `cover_path` | text | Đường dẫn trong bucket `public-media` |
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

Mỗi `type` có đúng một bảng con, khoá chính là `item_id`:

### `quizzes`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `item_id` | uuid PK, FK → `items` on delete cascade | |
| `settings` | jsonb not null default `{}` | `{ modes: ['practice','exam'], defaultTimeMin, showExplanationInExam, defaultCount }`, kiểm bằng zod ở client và `check (jsonb_typeof(settings) = 'object')` |
| `language` | text default `'vi'` | |
| `source` | jsonb | Lần nhập gần nhất: `{ format: 'svqf', version: 1, via: 'ai-paste' \| 'file' \| 'legacy', importedAt }` |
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
| `answer` | jsonb not null | `single`/`true_false`: `"a"` · `multiple`: `["a","c"]` · `short_text`: `["đáp án 1","đáp án 2"]` |
| `explanation_md` | text | |
| `lock_options` | boolean not null default false | Không trộn phương án (`k` của `trietgk1`) |
| `tags` | text[] not null default `{}` | |
| `difficulty` | smallint check 1..3 | |
| `source_ref` | text | "Trang 12", "Đề 2 câu 5" |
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
| `item_id` | uuid PK FK | |
| `body_md` | text not null default `''` | SVLF không có front matter (front matter được tách vào cột khi nhập) |
| `layout` | text default `'flow'` check in (`'flow'`, `'paged'`) | `paged` = chế độ A4 (Phase 6) |
| `reading_minutes` | int | Tính khi lưu |
| `toc` | jsonb | Mục lục tính khi lưu, để hiện trước khi tải bài |

### `item_files` (cho `pdf` và `html`)

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `item_id` | uuid PK FK | |
| `storage_path` | text not null | Trong bucket `content` |
| `original_name` | text | |
| `mime` | text not null | |
| `size_bytes` | bigint not null | |
| `sha256` | text | Tránh upload trùng |
| `page_count` | int | PDF |
| `allow_download` | boolean default true | Chỉ là giao diện |

### `links`

`item_id` PK FK, `url text not null check (url ~ '^https?://')`, `note_md text`.

### `assets`

Ảnh và file nhỏ dùng trong bài học / câu hỏi.

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `space_id` | uuid FK | |
| `item_id` | uuid FK null | null = dùng chung cả không gian (`_shared/`) |
| `name` | text not null | Tên dùng trong `asset:name`. Unique (`space_id`, `name`) |
| `storage_path` | text not null | |
| `mime`, `size_bytes`, `width`, `height` | | |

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

### `attempts`

| Cột | Kiểu | Ghi chú |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid FK → `profiles` | Chỉ tài khoản thật |
| `quiz_id` | uuid FK | |
| `mode` | text check in (`'practice'`, `'exam'`) | |
| `config` | jsonb | Phần, số câu, khoảng, trộn, seed |
| `answers` | jsonb | `[{ q: uuid, c: "a" \| ["a","c"] \| "text", ok: bool, f: bool }]` |
| `correct`, `wrong`, `blank`, `total` | int | |
| `duration_s` | int | |
| `started_at`, `finished_at` | timestamptz | |

Ghi bằng RPC `submit_attempt(payload)`: chấm lại phía server từ `questions.answer` (không tin số điểm client gửi), rồi cập nhật `question_stats` trong cùng transaction.

RLS của cả ba bảng tiến độ (`attempts`, `question_stats`, `lesson_progress`): đọc khi `user_id = (select auth.uid())` **hoặc `is_admin()`** (D-20). Không có policy ghi cho client, chỉ RPC ghi.

### `question_stats`

PK (`user_id`, `question_id`): `seen`, `correct`, `wrong`, `last_answered_at`, `last_wrong_at`, `flagged boolean`, `due_at` (dành cho ôn tập ngắt quãng, Phase 6).

"Câu sai còn lại" = `wrong > 0` và lần trả lời gần nhất sai.

### `lesson_progress`

PK (`user_id`, `item_id`): `position jsonb` (heading/tỉ lệ cuộn), `completed_at`, `updated_at`.

## 7. Nhật ký (Phase 6)

### `audit_logs`

Như `action_logs` của shiftboard: chỉ trigger ghi, không có policy ghi cho client. `actor_id`, `action`, `entity`, `entity_id`, `space_id`, `diff jsonb`, `created_at`.

## 8. RPC

| Hàm | Ai gọi | Làm gì |
| --- | --- | --- |
| `space_access(p_slug)` | mọi người | Trả siêu dữ liệu không gian + `can_view` + `reason` |
| `unlock_space(p_space_id, p_password)` | có phiên (kể cả ẩn danh) | Kiểm mật khẩu, chặn dồn, cấp quyền |
| `set_space_password(p_space_id, p_password)` | `can_edit_space` | Đặt / đổi (null = gỡ), tăng `password_version` |
| `publish_space(p_space_id, p_publish)` | `can_edit_space` | Kiểm điều kiện (mật khẩu đã đặt nếu `password`) rồi đổi `status` |
| `get_quiz(p_item_id)` | `can_view_item` | Cả quiz dạng JSON: settings, sections, questions |
| `import_quiz(p_item_id, p_payload, p_mode)` | `can_edit_space` | Lưu SVQF đã kiểm; `p_mode`: `append` / `replace_section` / `replace_all`; một transaction |
| `export_quiz(p_item_id)` | `can_view_item` | Trả SVQF v1 |
| `save_question(p_question jsonb)` | `can_edit_space` | Tạo/sửa một câu, kiểm ràng buộc kiểu |
| `reorder_items(p_space_id, p_ids)` / `reorder_questions(p_section_id, p_ids)` | `can_edit_space` | |
| `submit_attempt(p_payload)` (P5) | `is_account()` | Chấm lại, ghi `attempts` + `question_stats` |
| `my_wrong_questions(p_quiz_id)` (P5) | `is_account()` | Danh sách id câu sai còn lại |
| `admin_stats()` | admin | Số liệu tổng quan |
| `check_invite(p_code)` | mọi người | `{ valid, reason: 'ok' \| 'not_found' \| 'expired' \| 'used_up' \| 'revoked' \| 'signup_disabled' }` |
| `create_invite(p_note, p_max_uses, p_expires_at, p_role)` | admin | Sinh mã ngẫu nhiên, trả mã |
| `revoke_invite(p_code)` | admin | Đặt `revoked_at` |
| `user_progress(p_user_id)` (P5) | admin, hoặc chính người đó | Tóm tắt theo quiz / bài học của một người |

## 9. Quy ước migration

Theo D-17 (giống shiftboard) và D-27:

- File trong `supabase/migrations/` đánh số ba chữ số: `001_init.sql`, `002_spaces.sql`, … Prod chạy bằng `npm run db -- migrate` (Claude tự chạy, D-27); người cài lại trên máy mới cũng chạy lệnh này (hoặc dán từng file vào SQL Editor) theo `supabase/README.md`. Tên kiểu `NNN_ten.sql` cũng hợp lệ với Supabase CLI, nên CI dựng DB local từ đúng các file này.
- Đầu mỗi file ghi chú: làm gì, cần file nào chạy trước, chạy lại có an toàn không.
- Viết để **chạy lại được** khi không tốn công: `create table if not exists`, `create or replace function`, `drop policy if exists … ; create policy …`, `insert … on conflict do nothing`.
- **Không sửa file đã chạy ở prod.** Đổi hàm thì viết file mới `create or replace`. Chạy xong báo lại đã chạy file nào.
- Prod là nơi duy nhất (D-19), Deploy Preview cũng dùng nó: migration phải **tương thích ngược** với frontend đang chạy (thêm trước, dùng sau, xoá ở file sau cùng).
- Sau mỗi migration: `npm run gen:types` (SSH vào VPS, gọi trình sinh kiểu của `supabase-meta`, cần `SUPABASE_SSH`), rồi `npm run build` để bắt lệch kiểu.
- Mỗi bảng mới phải có: `enable row level security`, policy đầy đủ, test pgTAP. Thiếu một trong ba thì chưa xong.
