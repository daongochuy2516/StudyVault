# 04 · Phân quyền

Đây là phần quan trọng nhất về bảo mật. **Mọi luật ở đây được chặn ở Postgres** (RLS, hàm `security definer`, trigger, Storage policy). Giao diện chỉ phản ánh lại: ẩn nút, hiện trang khoá. Ai gọi thẳng Supabase API bằng anon key cũng phải bị chặn y như qua giao diện. Đây là nguyên tắc đã dùng ở shiftboard.

## 1. Danh tính

| Danh tính | Nhận biết ở database | Ghi chú |
| --- | --- | --- |
| Khách (`visitor`) | `auth.uid() is null` (role `anon`) | Không có phiên. |
| Ẩn danh (`anonymous`) | `auth.uid()` có, `(auth.jwt() ->> 'is_anonymous')::boolean = true` | Tạo bằng `signInAnonymously()` **chỉ khi** khách mở khoá không gian có mật khẩu. Không có dòng `profiles`. |
| Thành viên (`member`) | Đã đăng nhập, không ẩn danh, `profiles.role = 'member'`, `profiles.disabled = false` | Có tài khoản theo hai đường: admin tạo, hoặc tự đăng ký bằng **mã mời** (mục 6.1). |
| Biên tập viên (`editor`, Phase 6) | `is_editor()`: `profiles.role = 'editor'`, `disabled = false`, JWT không ẩn danh | Admin tạo bằng `admin-users` (chọn vai trò "Biên tập viên") hoặc đổi vai trò. Tạo được không gian; sửa không gian mình sở hữu hoặc được mời cùng sửa (mục 8, D-36). Không vào được người dùng / mã mời / cài đặt site. |
| Admin (`admin`) | `profiles.role = 'admin'` | Phong bằng SQL trực tiếp trên DB (`npm run db -- sql`, D-27). Không có đường nào trong app để tự phong (giống shiftboard). |

Hàm trợ giúp (đều `stable`, `security definer`, `set search_path = ''`):

```sql
public.current_role_name() returns text   -- 'visitor' | 'anonymous' | 'member' | 'editor' | 'admin'
public.is_admin()          returns boolean
public.is_account()        returns boolean -- đăng nhập thật, không ẩn danh, không bị khoá
public.can_view_space(space_id uuid)  returns boolean
public.can_edit_space(space_id uuid)  returns boolean
public.can_view_item(item_id uuid)    returns boolean
public.is_editor()                    returns boolean -- Phase 6 (011)
public.can_create_space()             returns boolean -- is_admin() or is_editor()
public.can_manage_space(space_id uuid) returns boolean -- Phase 6: admin hoặc editor chủ không gian
```

## 2. Mức truy cập của không gian

Đơn vị phân quyền là **không gian** (quyết định D-05). Mục bên trong thừa hưởng mức của không gian, chỉ có thêm trạng thái nháp/xuất bản. Cần quyền khác thì tách sang không gian khác.

| Mức | Ai xem được nội dung | Trang khoá hiện gì |
| --- | --- | --- |
| `public` | Tất cả, kể cả khách | Không có trang khoá |
| `password` | Ai có quyền mở khoá còn hạn với **phiên bản mật khẩu hiện tại**. Nếu bật `members_skip_password` thì thành viên vào thẳng. | Tiêu đề, mô tả, ảnh bìa, ô mật khẩu, (nút đăng nhập nếu bật bỏ qua cho thành viên) |
| `members` | Mọi tài khoản thật đang hoạt động (không tính ẩn danh) | Tiêu đề, mô tả, ảnh bìa, nút đăng nhập |
| `restricted` (Phase 6) | Chỉ tài khoản có trong `space_members` | Như `members`; đăng nhập rồi mà không được mời thì báo "không có quyền" |
| `private` | Chỉ admin và người sửa được không gian | **Không có**: trả về 404 như không tồn tại |

**Cờ `listed`** chỉ quyết định không gian có hiện ở trang chủ hay không. Không gian `listed = false` vẫn đọc được siêu dữ liệu nếu biết slug (và liệt kê được qua API). `listed` **không phải** cơ chế bảo mật. Muốn giấu thật thì dùng `password`, `members` hoặc `private`. Phải nói rõ điều này ở ô cài đặt trong giao diện.

**Trạng thái `draft`**: không gian nháp coi như `private` với mọi người trừ người sửa được.

### 2.1 Hàm quyết định

```sql
create function public.can_view_space(p_space_id uuid) returns boolean
language sql stable security definer set search_path = '' as $$
  select exists (
    select 1 from public.spaces s
    where s.id = p_space_id
      and (
        public.can_edit_space(s.id)
        or (
          s.status = 'published' and s.deleted_at is null and (
               s.visibility = 'public'
            or (s.visibility = 'members' and public.is_account())
            or (s.visibility = 'password' and (
                  (s.members_skip_password and public.is_account())
                  or exists (select 1 from public.space_grants g
                             where g.space_id = s.id
                               and g.user_id = auth.uid()
                               and g.password_version = s.password_version
                               and g.expires_at > now())))
            or (s.visibility = 'restricted' and exists (
                  select 1 from public.space_members m
                  where m.space_id = s.id and m.user_id = auth.uid()))
          )
        )
      )
  );
$$;
```

`can_view_item(item_id)` = `can_view_space(item.space_id)` và (`item.status = 'published'` hoặc `can_edit_space(item.space_id)`).

`can_edit_space(space_id)` = `is_admin()`. Từ Phase 6: hoặc (`role = 'editor'` và là `owner_id` hoặc có `space_members.role = 'editor'`).

Từ migration 011 (Phase 6, D-36) có hai bậc quyền sửa:

- `can_edit_space(id)` = `is_admin()` hoặc (`is_editor()` và (là `owner_id` hoặc có `space_members.role = 'editor'`)). Sửa nội dung: mục, quiz, bài học, ảnh, file, thông tin chung của không gian.
- `can_manage_space(id)` = `is_admin()` hoặc (`is_editor()` và là `owner_id`). Thêm quyền đổi mức truy cập (`visibility`, `listed`, `status`, `members_skip_password`, `grant_ttl`), đặt mật khẩu, xuất bản, chuyển không gian vào thùng rác / xoá hẳn không gian, quản lý thành viên, nhân bản cả không gian hoặc chép mục sang không gian khác (022), tạo mã mời gắn không gian, bật / tắt công tắc "cho phép nhân bản" (`spaces.allow_duplicate`, 025).
- `can_duplicate_from(id)` (025, nội bộ; RPC `can_duplicate_space` cho giao diện) = `can_manage_space(id)` hoặc (`allow_duplicate` và `can_edit_space(id)`). Quyết định ai nhân bản được mục / cả không gian (§8.5, D-55).

`is_editor()` đọc vai trò mỗi lần gọi, nên hạ vai trò hoặc khoá tài khoản là mất quyền ngay, kể cả khi JWT còn hạn.

## 3. Mở khoá bằng mật khẩu

### 3.1 Vì sao làm thế này

RLS không biết người dùng vừa gõ mật khẩu gì. Có ba cách: (a) mỗi lần đọc đều gửi mật khẩu vào RPC, (b) tự phát token riêng, (c) gắn quyền vào `auth.uid()` của một phiên ẩn danh. Chọn **(c)** (quyết định D-06) vì:

- RLS của mọi bảng nội dung **và Storage** dùng chung một hàm `can_view_space`. Không cần đường đọc riêng cho không gian có mật khẩu.
- File PDF/ảnh tải bằng chính phiên đó, không phải tự ký URL.
- Đổi mật khẩu thì tăng `password_version`, mọi quyền cũ hết hiệu lực ngay.
- Phiên ẩn danh sau này có thể nâng cấp thành tài khoản thật mà giữ nguyên `uid` (Supabase hỗ trợ liên kết danh tính).

### 3.2 Luồng

```
Khách gõ mật khẩu ở trang khoá
  → chưa có phiên? supabase.auth.signInAnonymously({ options: { captchaToken } })
  → rpc('unlock_space', { p_space_id, p_password })
       1. Chặn dồn: ≥ 10 lần sai / 15 phút cho (user, space) → lỗi 'rate_limited'
       2. So khớp: extensions.crypt(p_password, secret.password_hash) = secret.password_hash
       3. Ghi unlock_attempts(user_id, space_id, success, created_at)
       4. Đúng → upsert space_grants(space_id, user_id, password_version, expires_at = now() + grant_ttl)
       5. Trả { ok, expires_at } hoặc lỗi 'wrong_password'
  → client làm mới truy vấn của không gian → RLS cho qua
```

- Hash mật khẩu nằm ở bảng **`space_secrets`** riêng: bật RLS, **không có policy nào**, chỉ hàm `security definer` đọc được. Không để hash trong `spaces` (bảng đó ai cũng đọc được siêu dữ liệu).
- Hash bằng `extensions.crypt(pw, extensions.gen_salt('bf', 10))` (pgcrypto, bcrypt).
- Đặt / đổi / gỡ mật khẩu qua RPC `set_space_password(p_space_id, p_password)`: chỉ `can_edit_space`, tăng `spaces.password_version`.
- Thời hạn quyền: `spaces.grant_ttl` (interval, mặc định 30 ngày, lấy từ cài đặt site).
- Thành viên đã đăng nhập mà vẫn phải nhập (khi `members_skip_password = false`) thì quyền gắn vào `uid` thật, dùng được mọi thiết bị.
- Khách xoá dữ liệu trình duyệt = mất phiên ẩn danh = phải nhập lại. Chấp nhận được.

### 3.3 Chống dò mật khẩu

- Giới hạn theo (user, không gian) như trên.
- Khách tạo phiên ẩn danh mới để lách giới hạn → **bật CAPTCHA (Cloudflare Turnstile) cho đăng nhập ẩn danh** trong Supabase Auth, và giới hạn tốc độ tạo phiên của Supabase.
- Mật khẩu ở đây bảo vệ tài liệu ôn thi, không phải dữ liệu nhạy cảm. Giao diện khuyên dùng mật khẩu ≥ 8 ký tự. Muốn chặt hơn thì dùng `members`.
- Dọn rác: job `pg_cron` hằng tuần xoá phiên ẩn danh > 60 ngày không còn quyền nào, xoá `unlock_attempts` > 30 ngày.

## 4. Ma trận quyền

✅ được · ❌ không · 🔑 khi mở khoá còn hạn · 🗂 chỉ không gian sửa được

### 4.1 Đọc

| Dữ liệu | Khách | Ẩn danh | Thành viên | Editor (P6) | Admin |
| --- | --- | --- | --- | --- | --- |
| Siêu dữ liệu không gian `public` / `password` / `members` / `restricted` đã xuất bản | ✅ | ✅ | ✅ | ✅ | ✅ |
| Siêu dữ liệu không gian `private` hoặc nháp | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Nội dung không gian `public` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nội dung không gian `password` | ❌ | 🔑 | 🔑 (hoặc ✅ nếu `members_skip_password`) | như thành viên; ✅ nếu 🗂 | ✅ |
| Nội dung không gian `members` | ❌ | ❌ | ✅ | ✅ | ✅ |
| Nội dung không gian `restricted` (P6) | ❌ | ❌ | khi có trong `space_members` | khi có trong `space_members` hoặc 🗂 | ✅ |
| Nội dung không gian `private` | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Mục nháp trong không gian xuất bản | ❌ | ❌ | ❌ | 🗂 | ✅ |
| `space_secrets` | ❌ | ❌ | ❌ | ❌ (chỉ qua RPC) | ❌ (chỉ qua RPC) |
| `space_grants` | ❌ | của mình | của mình | của mình + của không gian mình quản lý (`can_manage_space`) | ✅ |
| `space_members` (P6) | ❌ | ❌ | dòng của mình | dòng của mình; danh sách đầy đủ qua `list_space_members` khi 🗂 (không thấy email, vai trò tài khoản, trạng thái khoá) | ✅ (có email) |
| `profiles` | ❌ | ❌ | của mình | của mình | ✅ |
| Lượt làm bài, tiến độ (Phase 5) | ❌ | ❌ | của mình | của mình; thống kê **tổng hợp** của quiz 🗂, không thấy từng người làm (D-36) | ✅ từng người (D-20) |
| `annotations`: dấu trang, tô sáng, ghi chú (Phase 6) | ❌ (khách lưu trên máy) | ❌ | của mình, chỉ khi còn xem được mục | như thành viên | của mình; **không** đọc của người khác (D-39) |
| `user_wallpapers`, `wallpaper_prefs`: hình nền (040, D-78) | ❌ (khách lưu trên máy) | ❌ | của mình | của mình | của mình; **không** đọc của người khác |
| `invite_codes`, `invite_redemptions` | ❌ | ❌ | ❌ | ❌ | ✅ |
| `site_settings` công khai (tên, mô tả) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cột `questions.answer`, `questions.explanation_md` (023) | ❌ (thu quyền cột; chỉ qua RPC) | ❌ | ❌ | ❌ (người sửa được đọc qua `get_quiz_content('edit')` / `get_quiz`) | ❌ (như editor) |
| Đáp án + lời giải của quiz cho luyện tập (023) | qua `get_quiz_content('practice')` khi xem được quiz | như khách | như khách | như khách; mọi quiz 🗂 | ✅ |
| Đáp án + lời giải của quiz kín (chỉ thi, đề PDF) | chỉ sau khi nộp, công tắc `showExplanationInExam` bật, câu có trong lần nộp (§10) | như khách | như khách | như khách; ✅ nếu 🗂 | ✅ |
| Ảnh chỉ nằm ở lời giải của quiz kín (024) | như đáp án quiz kín: `readable_exam_assets` theo phiên + bí mật | như khách | phiên đã nộp của mình (`quiz_asset_allowed`) | như thành viên; ✅ nếu 🗂 | ✅ |
| `exam_sessions`, `exam_rate`, `question_asset_refs` (023) | ❌ | ❌ | ❌ (phiên của mình chỉ qua RPC) | ❌ | ❌ (RLS bật, không policy, không cấp) |

"Nội dung" gồm: `items`, `quizzes`, `quiz_sections`, `questions` (trừ hai cột đáp án ở trên), `lessons`, `item_files`, `assets`, và file trong bucket `content`. Ảnh và file của quiz kín có thêm điều kiện ở §5.

### 4.2 Ghi

| Thao tác | Khách | Ẩn danh | Thành viên | Editor (P6) | Admin |
| --- | --- | --- | --- | --- | --- |
| Tạo không gian | ❌ | ❌ | ❌ | ✅ | ✅ |
| Sửa / xoá không gian, đặt mật khẩu | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Sửa thông tin chung của không gian (P6) | ❌ | ❌ | ❌ | 🗂 (chủ hoặc cùng sửa) | ✅ |
| Đổi `deleted_at` trực tiếp (P6) | ❌ | ❌ | ❌ | ❌ (`forbidden_field`; chỉ qua RPC thùng rác của 015, quyền do RPC đó quyết) | ✅ |
| Đổi mức truy cập, `listed`, đặt mật khẩu, xuất bản, xoá hẳn không gian (P6) | ❌ | ❌ | ❌ | chỉ chủ không gian | ✅ |
| Nhân bản mục (cùng hoặc khác không gian) hoặc cả không gian (P6, 025) | ❌ | ❌ | ❌ | chủ không gian; người cùng sửa chỉ khi công tắc `allow_duplicate` bật (§8.5) | ✅ |
| Bật / tắt công tắc "cho phép nhân bản" (025) | ❌ | ❌ | ❌ | chỉ chủ không gian | ✅ |
| Đổi `owner_id`, `sort_order`, thứ tự không gian (P6) | ❌ | ❌ | ❌ | ❌ (`forbidden_field`) | ✅ |
| Thêm / đổi vai trò / gỡ thành viên không gian (P6) | ❌ | ❌ | ❌ | chỉ chủ không gian | ✅ |
| Tạo mã mời gắn không gian (P6) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Tạo / sửa / xoá mục, câu hỏi, bài học, file | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Gọi `unlock_space` | ❌ (phải có phiên) | ✅ | ✅ | ✅ | ✅ |
| Sửa `profiles.display_name` của mình | ❌ | ❌ | ✅ | ✅ | ✅ |
| Đổi `role`, `disabled` của bất kỳ ai | ❌ | ❌ | ❌ | ❌ | ✅ (không tự hạ admin cuối cùng) |
| Tạo / khoá / xoá tài khoản | ❌ | ❌ | ❌ | ❌ | ✅ (Edge Function `admin-users`) |
| Tạo / thu hồi mã mời | ❌ | ❌ | ❌ | ❌ | ✅ |
| Tự đăng ký bằng mã mời | ✅ (có mã hợp lệ) | — | — | — | — |
| Ghi lượt làm bài (Phase 5) | ❌ | ❌ | của mình | của mình | của mình |
| Thi quiz chấm ở server: `start_exam` / `submit_exam` (023) | ✅ nếu quiz cho khách thi (`examAccountsOnly`, §10.3); giới hạn theo mạng | như khách | ✅ (giới hạn theo tài khoản) | ✅ | ✅ |
| Ghi `annotations` (Phase 6) | ❌ | ❌ | của mình, mục xem được; xoá qua `delete_my_annotations` kể cả khi đã mất quyền | như thành viên | như thành viên |
| Sửa `site_settings` | ❌ | ❌ | ❌ | ❌ | ✅ |

## 5. File (Cloudflare R2, D-28)

File không nằm trong Supabase Storage mà trên bucket R2 của chủ dự án. Mọi object nằm dưới tiền tố `studyvault/`; **không bao giờ ghi ra gốc bucket** (bucket dùng chung với dự án khác).

| Vùng | Công khai? | Khoá object | Đọc | Ghi / xoá |
| --- | --- | --- | --- | --- |
| `content` | Không | `studyvault/content/{space_id}/{item_id}/{uuid}-{tên-file}` (ảnh dùng chung của không gian: `.../{space_id}/_shared/...`) | `can_view_item` (hoặc `can_view_space` với `_shared`), qua `readable_content_objects` | `can_write_content_object` (= `can_edit_space`); xoá: `can_delete_content_object` (cho dọn file của mục / không gian đã xoá) |
| `public` | Có | `studyvault/public/covers/{space_id}/...`, `studyvault/public/site/...` | Mọi người | `can_write_public_media` (admin / `can_edit_space`) |
| `wallpaper` (040, D-78) | Không | `studyvault/content/_wallpapers/{user_id}/{1..5}` | `can_read_wallpaper` (chỉ chính chủ), qua `sign-download` với `area: 'wallpaper'`, tối đa 5 đường dẫn | `can_write_wallpaper` (chính chủ, ô còn trống); xoá: `can_read_wallpaper`. Admin không đọc, không xoá được; xoá tài khoản thì Edge Function `admin-users` xoá 5 key đó |

- Quyền vẫn quyết ở Postgres: Edge Function `files` gọi các hàm trên bằng JWT của người dùng (không dùng `service_role` để kiểm quyền), được `true` mới ký URL presigned bằng khoá R2 (biến môi trường của function, không bao giờ tới trình duyệt).
- Đọc file riêng tư: `files` action `sign-download` nhận tối đa 200 đường dẫn, trả URL hạn 1 giờ. Đẩy file: `sign-upload` trả URL PUT hạn 10 phút, đã khoá `Content-Type` và kiểm kích thước. Xoá: `delete`.
- Nhân bản (P6-05, D-44): `files` action `copy` nhận tối đa 200 cặp `{ from, to }` cùng một vùng; mỗi cặp phải đọc được `from` (`readable_content_objects`; vùng `public` chỉ nhận `covers/`, `site/`) và ghi được `to` (`can_write_content_object` / `can_write_public_media`), rồi R2 CopyObject trong `studyvault/<vùng>/`; trả kết quả từng cặp. RPC `duplicate_item` (trong cùng không gian lẫn sang không gian khác) và `duplicate_space` cần `can_duplicate_from(nguồn)` (025, §8.5): công tắc `allow_duplicate` tắt (mặc định) thì chỉ chủ không gian / admin, bật thì người cùng sửa cũng được; đích vẫn cần quyền sửa. Lý do: bản sao thuộc người gọi, nên người cùng sửa nhân bản được thì tự đổi được mức truy cập / xuất bản nội dung nháp của người khác. RPC tạo dòng mới với đường dẫn mới và trả danh sách cặp cần chép.
- Xoá file (`files` action `delete`, `can_delete_content_object`): như ghi, cộng thêm file của mục đã xoá hẳn (dọn file mồ côi). File của không gian hoặc mục **đang trong thùng rác** chỉ admin xoá được (022): xoá file là ghi nội dung (luật R3 ở §9), khôi phục xong thì dòng còn mà file mất.
- URL đi qua Worker `studyvault-files` (`https://stvfiles.daongochuy.qzz.io`): `/o/<khoá>?X-Amz-*` chuyển nguyên request đã ký sang R2 và thêm CORS cho tên miền frontend và Deploy Preview; Worker từ chối khoá ngoài `studyvault/content|public`, khoá có `..` hoặc mã hoá lạ, request không có chữ ký. `/public/<đường dẫn>` cho ảnh công khai: Worker tự ký, cache ở edge, `Cache-Control: immutable` (tên file luôn có uuid nên không cần xoá cache).
- **Đề PDF của quiz** (024, D-53): một dòng `item_files` của mục `quiz` (chỉ `application/pdf`, ≤ 50 MB), đọc theo `can_view_item` như mục `pdf`; đề của quiz kín chỉ người sửa được và người có phiên thi của quiz đó (036, D-74). Gỡ bằng RPC `remove_quiz_paper` (người sửa được).
- **Ảnh của quiz kín bí mật theo nội dung** (024, D-52). Trigger trên `questions` duy trì `question_asset_refs` (ảnh nằm ở đề, phương án hay lời giải). Hàm nội bộ `quiz_asset_allowed(mục, tên)`:
  - mục không phải quiz, quiz cho luyện tập, hoặc người gọi sửa được → như cũ (`can_view_item`);
  - ảnh có trong đề / phương án → chỉ người có phiên thi chứa câu đó, kể cả chưa nộp (036, D-74; trước đó ai xem được quiz cũng đọc): tài khoản theo uid, khách qua `readable_exam_assets` với bí mật phiên;
  - ảnh **chỉ** ở lời giải → chỉ tài khoản có phiên thi đã nộp chứa câu đó, khi công tắc `showExplanationInExam` đang bật; khách dùng RPC `readable_exam_assets(phiên, bí mật, đường dẫn)` qua `files` `sign-download` với khoá thêm `exam: { session_id, secret }`;
  - file chưa đăng ký trong thư mục quiz kín → chỉ người sửa được.

  Áp ở `can_read_content_object` (nên phủ cả `sign-download` lẫn `copy`), policy `assets_select`, `get_lesson` (bài học gọi ảnh của mục khác) và danh sách `assets` trong payload của `get_quiz_content`. Phần còn hở: ảnh dùng chung (`_shared`) hoặc ảnh của mục khác mà đề hay lời giải quiz kín gọi tới vẫn đọc theo luật cũ (cảnh báo `W_SHARED_EXPLANATION_ASSET`, luồng quiz luôn tải ảnh vào thư mục của quiz; xem [10](10-security-and-privacy.md)).
- Hàm đường dẫn (`valid_file_path`, `path_uuid`) chỉ nhận uuid chuẩn chữ thường; đường dẫn sai dạng trả `false`, không ném lỗi.
- Ảnh bìa nằm ở vùng công khai vì trang khoá cần hiện ảnh trước khi mở khoá. Giao diện ghi chú: "Ảnh bìa ai cũng xem được".
- Giới hạn: `content` 50 MB/file, MIME cho phép: `application/pdf`, `image/*` (png, jpeg, webp, gif, avif), `text/html`, `text/markdown`. `public` 5 MB, chỉ ảnh. Trang HTML tải qua Worker có header `Content-Security-Policy: sandbox`.

## 6. Quản lý tài khoản

- **Edge Function `admin-users`** (Deno, giống shiftboard): kiểm tra JWT của người gọi → `is_admin()` → dùng `service_role` để `auth.admin.createUser`, `updateUserById` (ban/unban, đặt lại mật khẩu), `deleteUser`.
- Trigger `protect_profile_fields`: người không phải admin không đổi được `role`, `disabled`, `email`. Chặn ở database, gọi thẳng API cũng vậy.
- Không cho hạ hoặc xoá **admin cuối cùng** (kiểm tra ở trigger và trong function).
- Khoá tài khoản = `profiles.disabled = true` **và** ban trong Supabase Auth (để không đăng nhập được nữa). `is_account()` kiểm tra `disabled`, nên phiên còn hạn cũng mất quyền ngay.
- Tài khoản do `admin-users` tạo mang `app_metadata.provisioned_by = 'admin'`. Client không ghi được `app_metadata` (chỉ `service_role`), nên trigger dựa vào nó để cho qua mà không cần mã mời.

### 6.1 Đăng ký bằng mã mời (D-18)

Supabase Auth phải **bật** "Allow new users to sign up", vì đăng nhập ẩn danh (mở khoá mật khẩu) và đăng ký bằng mã đều cần. Hàng rào thật nằm ở trigger, nên ai gọi thẳng `supabase.auth.signUp` mà không có mã cũng bị chặn.

1. Admin tạo mã ở `/admin/invites`: ghi chú (ví dụ "lớp Triết K1"), số lượt (mặc định 1), hạn dùng (mặc định 14 ngày). Mã ngẫu nhiên 12 ký tự base32 (khoảng 60 bit, không đoán được). Giao diện cho copy link `/signup?code=...`.
2. Trang `/signup`: email, tên hiển thị, mật khẩu, mã (điền sẵn từ link), Turnstile. Gọi RPC `check_invite(code)` để báo sớm "mã sai / hết lượt / hết hạn"; bước này chỉ cho dễ dùng, không phải hàng rào.
3. `supabase.auth.signUp({ email, password, options: { data: { display_name, invite_code }, captchaToken } })`.
4. Trigger `handle_new_user` (`after insert on auth.users`, `security definer`):
   - Ẩn danh → bỏ qua, không tạo `profiles`.
   - `raw_app_meta_data ->> 'provisioned_by' = 'admin'` → tạo `profiles` như thường.
   - Còn lại: lấy `raw_user_meta_data ->> 'invite_code'`, khoá dòng mã (`for update`), kiểm còn hiệu lực (chưa thu hồi, chưa hết hạn, `used_count < max_uses`) và `site_settings.signup_enabled`. Hợp lệ thì tăng `used_count`, ghi `invite_redemptions`, tạo `profiles` với vai trò `member`. Không hợp lệ thì `raise exception`: Supabase huỷ việc tạo user, client nhận lỗi chung "Database error saving new user", giao diện dịch thành "Mã mời không hợp lệ".
5. MVP tắt xác nhận email (D-21), nên đăng ký xong là đăng nhập luôn.

`raw_user_meta_data` do client tự ghi, nên **chỉ** dùng để đọc mã và tên hiển thị, không bao giờ để quyết định vai trò.

### 6.2 Mời qua email, đặt lại mật khẩu qua email (Phase 6, D-48)

Tắt trên prod cho tới khi có SMTP (cờ `VITE_EMAIL_AUTH_ENABLED` + env `SMTP_CONFIGURED`, checklist ở [deployment-and-ops §3.4](../plan/deployment-and-ops.md)).

- `admin-users` `invite` `{ email, display_name, role, space_id?, delivery }` (chỉ admin, như mọi action): `createUser` với `app_metadata.provisioned_by = 'admin'`, **không mật khẩu**, `email_confirm: true` → `handle_new_user` cho qua như tài khoản admin tạo (mục 6.1, bước 4), không cần mã mời, không phụ thuộc `signup_enabled`. Vai trò chỉ `member` / `editor` (mời thẳng admin bị từ chối `invalid_role`). `space_id` → thêm `space_members` vai trò `viewer` bằng service_role; không gian không tồn tại bị chặn trước khi tạo tài khoản.
- Liên kết là loại `recovery` trỏ về `/welcome`: gửi qua GoTrue (`resetPasswordForEmail`, cần SMTP) hoặc trả về cho admin copy (`generateLink`). Ai có liên kết đặt được mật khẩu cho tài khoản đó trong thời hạn (`GOTRUE_MAILER_OTP_EXP`, mặc định 1 giờ, dùng một lần), nên giao diện nhắc chỉ gửi riêng. `send-link { email, delivery }` lấy liên kết mới, **chỉ cho tài khoản còn chờ kích hoạt** (`user_metadata.sv_welcome` hoặc chưa đăng nhập lần nào) và không bao giờ cho admin (`409 not_pending`): liên kết đăng nhập được mà không đổi mật khẩu, mở cho tài khoản đang dùng thì admin vào được tài khoản người khác mà họ không hay. Thư mời luôn trỏ về tên miền chính (`STUDYVAULT_SITE_URL`); chỉ liên kết "tự gửi" mới theo `Origin` của admin. Không gian trong thùng rác bị coi như không có.
- `capabilities` trả `{ smtp }` để giao diện biết có được chọn "Gửi email" không.
- Người dùng tự đặt lại: `/forgot-password` gọi `resetPasswordForEmail` (Turnstile, giới hạn gửi của GoTrue), không dò được email: GoTrue trả 200 cho email lạ nhưng 429 / 500 chỉ với email có thật, nên giao diện chỉ báo lỗi captcha / mạng / email sai dạng, còn lại hiện màn "kiểm tra hộp thư" như khi gửi được. Link về `/reset-password`, phiên từ link được `updateUser({ password })`.
- Admin `reset-password` xác nhận email luôn (`email_confirm: true`, D-70): GoTrue xoá token xác nhận đang chờ khi đổi mật khẩu, không xác nhận thì người đó có mật khẩu mới vẫn không đăng nhập được. `confirm-email { id }` xác nhận hộ mà giữ nguyên mật khẩu; admin chịu trách nhiệm email đúng chủ.
- `user_metadata.sv_welcome` (client ghi được) để mẫu thư chọn lời "mời" hay "đặt lại" và để giao diện bắt người được mời về `/welcome` cho tới khi đặt mật khẩu (`setNewPassword` và admin `reset-password` xoá cờ); không quyết định quyền gì, sửa cờ chỉ ảnh hưởng chính người đó.

## 7. Cái bẫy cần nhớ

1. **Policy SELECT bị gọi cho từng dòng.** `can_view_space` phải rẻ: có index `space_grants(user_id, space_id)`, `items(space_id)`. Trong policy viết `(select auth.uid())` để Postgres chỉ tính một lần cho cả câu.
2. **`security definer` + `search_path = ''`** cho mọi hàm quyền. Gọi bảng bằng tên đầy đủ `public.xxx`.
3. **Hàm `security definer` không được nhận id rồi trả dữ liệu mà không kiểm tra quyền.** Mọi RPC đọc nội dung phải tự gọi `can_view_*`.
4. **View** vượt RLS theo mặc định. View nào cũng phải `with (security_invoker = true)`.
5. **Đáp án bí mật theo chế độ của quiz** (D-51 thay D-07, migration 023). Quiz cho luyện tập vẫn gửi đáp án về trình duyệt (luyện tập chấm ngay, offline được). Quiz kín (không cho luyện tập) chấm ở server, đáp án chỉ ra sau khi nộp và khi người soạn bật công tắc (§10). Cột `questions.answer` / `explanation_md` đã bị thu quyền đọc với `anon` / `authenticated` (REST, nhúng PostgREST, `/graphql/v1` đều bị chặn): mọi đường đọc đáp án phải là RPC kiểm `quiz_allows` / `quiz_is_secret`. Thêm RPC mới mà trả `answer` thì phải qua cùng luật.
   - Câu hỏi nhúng trong bài (P6-16, 020, D-46, D-56): `get_embedded_questions` chỉ trả câu khi xem được bài học **và** quiz chứa câu (`can_view_item` cả hai, cùng không gian, quiz không trong thùng rác); câu của quiz kín → `{ref, missing: true}` với người không sửa được. Câu tham chiếu chấm bằng `check_embedded_answers` (≤ 50 câu, không ghi gì, chỉ khi quiz cho luyện tập). Nhúng không mở rộng quyền xem quiz. Bước 2 (`026_legacy_answer_retire`) bỏ hẳn đáp án khỏi `get_embedded_questions` cho mọi người (kể cả người sửa được) và khỏi `get_quiz` cho người không sửa được.
6. **Ẩn danh không phải thành viên.** Mọi chỗ cần "đã đăng nhập" phải dùng `is_account()`, đừng dùng `auth.uid() is not null`.
6b. **Đăng ký đang bật ở Supabase Auth** (mục 6.1). Đừng tắt "Allow new users to sign up" vì sẽ hỏng luôn đăng nhập ẩn danh. Đừng đọc vai trò từ `user_metadata`.
7. Test RLS bằng **pgTAP** cho toàn bộ ma trận ở mục 4 (xem [testing-strategy](../plan/testing-strategy.md)). Đây là điều kiện để đóng Phase 1.

## 8. Biên tập viên và thành viên không gian (Phase 6, migration 011, D-36)

### 8.1 Hai bậc quyền sửa

| | Chủ không gian (editor, `owner_id`) | Người cùng sửa (`space_members.role = 'editor'`, tài khoản phải là editor) | Admin |
| --- | --- | --- | --- |
| Mục, quiz, bài học, ảnh, file, thông tin chung | ✅ | ✅ | ✅ |
| Đổi `deleted_at` trực tiếp bằng UPDATE | ❌ (chỉ qua RPC thùng rác, migration 015) | ❌ | ✅ |
| Mức truy cập, `listed`, `status`, `members_skip_password`, `grant_ttl` | ✅ | ❌ (`forbidden_field`) | ✅ |
| `set_space_password`, `publish_space`, `trash_space` / `purge_space` (xoá hẳn không gian) | ✅ | ❌ (`forbidden`) | ✅ |
| `duplicate_space`, `duplicate_item` (cùng hoặc khác không gian, 025) | ✅ | chỉ khi `allow_duplicate` bật; tắt → `forbidden` detail `duplicate_disabled` | ✅ |
| Bật / tắt `allow_duplicate` | ✅ | ❌ (`forbidden_field`, detail `allow_duplicate`) | ✅ |
| `trash_item` / `restore_item` / `purge_item` (xoá hẳn mục) | ✅ | ✅ (như sửa nội dung, §9) | ✅ |
| `add_space_member`, `set_space_member_role`, `remove_space_member` | ✅ (không gian trong thùng rác → `in_trash`, 022) | ❌ | ✅ |
| Xem danh sách thành viên (`list_space_members`) | ✅ (không có email, `account_role`, `disabled`) | ✅ (không có email, `account_role`, `disabled`) | ✅ (có đủ) |
| `owner_id`, `sort_order`, `reorder_spaces` | ❌ | ❌ | ✅ |

Editor chỉ cùng sửa được khi tài khoản **vẫn** là editor: hạ về `member` thì dòng `space_members.role = 'editor'` còn đó nhưng `can_edit_space` trả `false`; nâng lại là có quyền lại.

### 8.2 Trigger `check_space_row` (thay bản của 003)

Áp dụng khi người gọi đi qua API (`is_api_caller()`) và không phải admin:

- **INSERT**: `id := gen_random_uuid()` (không tạo lại được không gian trùng id một không gian đã xoá hẳn để mở file R2 còn sót dưới tiền tố `<space_id>/`), `owner_id := auth.uid()`, `sort_order := 0`, `deleted_at`, `published_at` := null, `password_version := 0`, bất kể client gửi gì. `INSERT … RETURNING` đọc được dòng vừa tạo nhờ nhánh `owner_id = auth.uid()` của `spaces_select`.
- **UPDATE**: đổi `id`, `owner_id`, `sort_order` → `forbidden_field` (42501). (`items` tương tự ở `check_item_row` từ 022: đổi `items.id` qua API → `forbidden_field` với mọi vai trò; người không phải admin không đặt được `created_by` là người khác, khi INSERT luôn là chính mình.) Đổi `deleted_at` chỉ được khi cờ phiên `studyvault.trash_rpc = 'on'` (RPC thùng rác đặt). `published_at` giữ nguyên giá trị cũ. Đổi cột truy cập mà không có `can_manage_space` → `forbidden_field`.

### 8.3 Mức `restricted` và thành viên

- Chỉ tài khoản có dòng trong `space_members` (vai trò `viewer` hoặc `editor`) xem được nội dung không gian `restricted` đã xuất bản. Người ngoài đã đăng nhập thấy trang khoá lý do `not_invited`; khách thấy nút đăng nhập.
- Thêm thành viên bằng email tài khoản (`add_space_member`): không có tài khoản đang hoạt động → `not_found` (không tạo lời mời treo); thêm vai trò `editor` cho tài khoản không phải editor → `not_editor_account`; email của chủ → `is_owner`. Chủ không gian luôn có quyền ngầm, không gỡ được (`owner_implicit`).
- Gỡ thành viên là mất quyền ngay; tiến độ học (`attempts`, `question_stats`, `lesson_progress`) của họ vẫn giữ.
- **Mã mời gắn không gian**: `invite_codes.space_id` (admin chọn khi tạo mã, `create_invite` 5 tham số). Ai đăng ký bằng mã đó được trigger `invite_redemptions_join_space` thêm vào `space_members` với vai trò `viewer`. Không gian bị xoá hẳn thì `space_id` về null, mã vẫn dùng để đăng ký được.

### 8.4 Trang quản trị cho editor

- `/admin` cần editor hoặc admin; editor vào `/admin` được chuyển tới `/admin/spaces`. `/admin/users`, `/admin/invites`, `/admin/settings` chỉ admin (người khác thấy 404). `/admin/import` dùng chung cho admin và editor (thay phần "chỉ admin" của D-30).
- Danh sách không gian của editor đọc qua `list_editable_spaces()` (`security invoker`, nên RLS quyết định); không gian cùng sửa có nhãn riêng.
- Tab "Thành viên" (`?tab=members`) hiện cho người sửa được; chỉ chủ và admin thấy ô thêm, đổi vai trò, gỡ. Tab "Truy cập" với người cùng sửa hiện ở dạng chỉ đọc kèm ghi chú.

### 8.5 Công tắc "cho phép nhân bản" (025, D-55)

- Cột `spaces.allow_duplicate boolean not null default false`. Chỉ người quản lý (`can_manage_space`) đổi được: trigger `check_space_row` báo `forbidden_field` (detail `allow_duplicate`) cho người khác.
- Tắt (mặc định): chỉ chủ không gian / admin nhân bản mục (kể cả chép trong cùng không gian) hoặc cả không gian. Người cùng sửa gọi `duplicate_item` / `duplicate_space` → `forbidden` với `detail = duplicate_disabled`. Người không sửa được nguồn vẫn nhận `forbidden` như trước (không có detail).
- Bật: người cùng sửa (`can_edit_space`) cũng nhân bản được; đích vẫn cần `can_edit_space` + không gian còn sống, `duplicate_space` vẫn cần `can_create_space()`.
- Bản sao không gian luôn có `allow_duplicate = false` (không chép công tắc).
- Thứ tự kiểm của `duplicate_item`: mục nguồn không xem được → `not_found`; xem được mà không sửa được → `forbidden`; sửa được mà công tắc tắt → `forbidden` `duplicate_disabled`; rồi mới tới quyền ở đích và `in_trash`.
- Giao diện đọc `can_duplicate_space(space_id)` để ẩn / hiện nút Nhân bản; tab Truy cập có công tắc (chỉ đọc với người cùng sửa).
- **Công tắc là sự đồng ý, không phải bí mật.** Người cùng sửa vẫn đọc toàn bộ nội dung (`get_quiz_content('edit')`, `export_quiz`, `files` `copy` sang thư mục mình sửa được) và tự chép lại bằng tay được. Công tắc chỉ chặn đường tắt "một nút tạo bản sao thuộc mình".
- Khi chạy 025 lên prod, người cùng sửa mất quyền nhân bản (kể cả trong cùng không gian) cho tới khi chủ bật công tắc.

## 9. Thùng rác 30 ngày (Phase 6, migration 015, D-42)

Xoá không gian / mục là **xoá mềm** (`deleted_at`, `deleted_by`), giữ 30 ngày (`trash_retention()`), rồi xoá hẳn. Sáu luật:

| | Luật | Chặn ở đâu |
| --- | --- | --- |
| R1 | Người học (không sửa được không gian) thấy không gian / mục trong thùng rác là `not_found` | `can_view_space` / `can_view_item` (có từ trước) |
| R2 | Người sửa được không gian (`can_edit_space`) vẫn **đọc** được mục trong thùng rác (xem trước khi khôi phục) | `can_edit_item` **giữ nguyên**: đổi nó là đổi ngầm cờ của `get_quiz`, nguồn của `get_lesson`, `quiz_stats` và policy của 012 / 014 |
| R3 | Mọi thao tác **ghi nội dung** vào mục trong thùng rác, hoặc vào không gian trong thùng rác, báo `in_trash` (P0001) | Hàm chỉ dùng cho ghi: `space_live`, `item_live`, `can_write_space` = `can_edit_space` ∧ `space_live`, `can_write_item` = `can_edit_item` ∧ `item_live`; các RPC ghi kiểm `in_trash` ngay sau `forbidden`; trigger `check_item_row`, `spaces_trash_guard` |
| R4 | Danh sách và số liệu tổng hợp bỏ dòng trong thùng rác | Các RPC đọc (có từ trước, test lại ở 015) |
| R5 | Xoá hẳn = `DELETE` (cascade) + đưa đường dẫn R2 vào hàng đợi `storage_gc_queue` | `purge_space`, `purge_item`, `purge_expired_trash` |
| R6 | Khôi phục mục cần không gian còn sống | `restore_item` → `space_in_trash` |

**Ai làm gì**

| RPC | Quyền | Ghi chú |
| --- | --- | --- |
| `trash_space(id)` / `restore_space(id, new_slug)` / `purge_space(id)` | `can_manage_space` (chủ, admin) | Người cùng sửa: `forbidden` |
| `trash_item(id)` / `restore_item(id, new_slug)` / `purge_item(id)` | `can_edit_space` | `trash_item` / `purge_item` trong không gian đã vào thùng rác: `space_in_trash` (mục đi theo không gian) |
| `list_trash()` | admin, editor (còn lại `forbidden`) | Không gian mình quản lý được; mục mình sửa được nằm trong không gian còn sống |
| `claim_storage_gc(limit)` / `ack_storage_gc(ids)` | admin | Hàng đợi không có policy, `anon` / `authenticated` không có quyền trên bảng |
| `purge_expired_trash()` | không cấp cho client | Job pg_cron `studyvault-purge-trash` 04:20 hằng ngày (`016_approved_jobs`, chủ dự án duyệt 2026-12-21) |

- Chỉ RPC thùng rác đổi được `deleted_at`: chúng đặt cờ giao dịch `studyvault.trash_rpc = 'on'`. Không phải admin tự `UPDATE deleted_at` / `deleted_by` → `forbidden_field`; khi INSERT, hai cột này bị trigger đặt về null.
- Dòng còn nằm trong thùng rác chỉ được UPDATE `sort_order` / `updated_at` (giữ `reorder_spaces` của admin chạy được); đổi cột khác → `in_trash`. `spaces_update` / `items_update` USING vẫn là `can_edit_space` để lỗi rõ ràng thay vì "0 dòng" lặng lẽ.
- Slug của dòng trong thùng rác vẫn được giữ: tạo không gian / mục trùng slug → `slug_taken` (detail `in_trash`). Khôi phục khi slug đã bị dùng thì truyền `new_slug`.
- R2: `can_write_content_object` cần không gian và mục còn sống (không ký URL upload vào thùng rác). `can_write_public_media` (ảnh bìa) cần `can_edit_space` và **không có** dòng không gian đang trong thùng rác, nên admin vẫn xoá được ảnh bìa của không gian đã xoá hẳn khi dọn hàng đợi.
- Dọn file: trang `/admin/trash` của admin gọi `claim_storage_gc` → Edge Function `files` action `delete` theo vùng → `ack_storage_gc` các đường dẫn đã xoá. Hàng đã nhận mà không ack thì sau 15 phút nhận lại được (`attempts` + 1), tối đa 10 lần (`storage_gc_max_attempts()`), sau đó thành dòng chết nằm lại bảng. Edge Function từ chối cả lô (403) hay báo xoá thiếu (`deleted` < số đường dẫn) thì client thử từng đường dẫn, chỉ ack đường dẫn đã xoá.
- INSERT `items` của người không phải admin luôn được `id` do server sinh (như `spaces` ở 011), và từ 022 không ai đổi được `items.id` qua API: không tạo lại / đổi sang được id của mục đã xoá hẳn, nên đường dẫn R2 trong hàng đợi luôn còn xoá được.
- Xoá file R2 của không gian / mục đang trong thùng rác: chỉ admin (`can_delete_content_object`, 022). Người sửa được vẫn xoá được file của mục còn sống và file mồ côi của mục đã xoá hẳn.
- Người cùng sửa được `purge_item` (D-42, chủ dự án duyệt): xoá hẳn mục không đợi 30 ngày. Rủi ro đã biết: người cùng sửa vốn sửa / xoá được nội dung mục còn sống mà không có bản khôi phục, nên chặn riêng `purge_item` không thêm được bao nhiêu bảo vệ; đổi thành `can_manage_space` nếu chủ dự án muốn chặt hơn.
- Không client nào `DELETE` thẳng bảng `spaces` / `items` (migration `022_lockdown`: thu quyền, bỏ policy DELETE), kể cả admin và kể cả dòng đã ở thùng rác: xoá hẳn chỉ qua `purge_space` / `purge_item` / `purge_expired_trash`, để file R2 luôn vào `storage_gc_queue`.

## 10. Chế độ quiz và chấm thi phía server (migration 023–024, D-51)

### 10.1 Chế độ và "quiz kín"

- Chế độ lấy từ `quizzes.settings.modes` có sẵn: `["practice"]` chỉ luyện tập, `["exam"]` chỉ thi, cả hai (mặc định khi không ghi). **Quiz kín** = quiz không cho luyện tập (`quiz_is_secret`): mọi quiz chỉ thi và mọi đề PDF mặc định (gắn đề PDF vào quiz chưa chọn chế độ thì ghi `modes: ["exam"]`).
- Hàm nội bộ (không cấp cho client): `quiz_modes`, `quiz_allows(quiz, mode)`, `quiz_is_secret`, `quiz_reveal` (= `settings.showExplanationInExam`, mặc định tắt), `quiz_guest_allowed`.
- Người sửa được quiz bỏ qua mọi luật chế độ (xem trước, soạn).

| RPC | Quiz chỉ luyện tập | Cả hai | Quiz kín |
| --- | --- | --- | --- |
| `get_quiz_content(id, 'practice')` (đáp án + lời giải) | ✅ | ✅ | `forbidden` `mode_not_allowed:practice` |
| `get_quiz_content(id, 'setup')` (035: cài đặt, phần, id / số / thẻ / độ khó của câu; không có đề) | ✅ | ✅ | ✅ |
| `get_quiz_content(id, 'questions')` (đề không đáp án, `has_explanation`) | ✅ | ✅ | `forbidden` `exam_server_only`; tài khoản đang có phiên chưa nộp: đề của phiên đó (036) |
| `get_exam_paper(phiên, bí mật)` (035: đề + giờ của phiên mình) | — | ✅ | ✅ |
| Đọc thẳng `questions`, `quiz_sections`, `item_files` (REST) | như cũ | như cũ | không dòng nào (036, `can_read_item_rows`) |
| `get_quiz_content(id, 'edit')` | người sửa được | người sửa được | người sửa được |
| `start_exam` / `submit_exam` | `forbidden` `mode_not_allowed:exam` | ✅ | ✅ |
| `submit_attempt` mode `practice` | ✅ | ✅ | `forbidden` `mode_not_allowed:practice` |
| `submit_attempt` mode `exam` (đường cũ) | `forbidden` `exam_server_only` (026; 023: `mode_not_allowed:exam`) | `forbidden` `exam_server_only` (026) | `forbidden` `exam_server_only` |
| `get_quiz` (đường cũ; 026 bỏ `ops_touch`) | `answer` / `explanation_md` null (026) | `answer` / `explanation_md` null (026) | `forbidden` `exam_server_only` (036) |
| `export_quiz` | `forbidden` (026) | `forbidden` (026) | `forbidden` `secret_quiz` |
| Câu nhúng tham chiếu | chấm được (`check_embedded_answers`; không đáp án trong `get_embedded_questions`, 026) | chấm được (như trên) | `missing` |

Mọi từ chối mới dùng mã `forbidden` (42501) với lý do ở `detail`, để hàng đợi gửi lại của frontend cũ (chỉ bỏ `not_found` / `invalid_input` / `too_large` / `forbidden`) không kẹt.

### 10.2 Thi và xem lại

- **Đề của quiz kín chỉ giao khi phiên đã mở** (D-74): màn Thiết lập đọc `setup`; `start_exam` với `paper: true` trả `content` là đề không đáp án của đúng các câu trong phiên, sau khi đã tính lượt và chạy giờ. Gọi lại cùng `client_id` / bí mật (mất phản hồi) nhận phiên cũ kèm đề, không tốn thêm lượt. Tải lại trang, xem lại bài: `get_exam_paper`. Quiz "cả hai" vẫn nhận đề từ đầu vì luyện tập cần.
- Người học mở phiên `start_exam` (tài khoản: `client_id`; khách: bí mật 64 hex do trình duyệt sinh, server chỉ lưu sha256, idempotent theo bí mật). Nộp bằng `submit_exam` (≤ 500 câu mỗi lần; các phần `final: false` chỉ lưu, không trả điểm). Server chấm bằng `progress_grade` (giữ khớp bộ mẫu chấm 013).
- Câu không thuộc quiz bị bỏ khi mở phiên; nộp câu ngoài phiên bị bỏ qua. Nộp trễ (quá `deadline_at` + 2 phút) và phiên tạo muộn khi làm offline vẫn được chấm nhưng ghi cờ `late` / `time_unverified` (vào `attempts.config`, `quiz_stats.exam_flags` đếm cho người soạn). Phiên mở quá 7 ngày → `expired`.
- **Sau khi nộp, công tắc `showExplanationInExam`** (đọc mỗi lần xem, không chụp lúc nộp):
  - bật → đáp án, lời giải, đúng / sai từng câu, điểm từng phần và ảnh lời giải của **mọi câu trong lần nộp, kể cả câu bỏ trống** (chủ dự án chốt 2026-12-21);
  - tắt → chỉ điểm tổng và lựa chọn của mình, không đúng / sai từng câu.

  Bật lại thì lộ, tắt lại thì ẩn (trang xem lại `get_exam_review`; quiz có luyện tập: thêm kho đáp án `my_revealed_answers`). URL ảnh đã ký trước đó còn hạn tới 1 giờ.
- **Quiz kín không có kho đáp án** (D-73, migration 034): `my_revealed_answers` luôn trả rỗng dù công tắc bật, `search_content` không trả câu của quiz kín, giao diện không có nút và màn kho. Đáp án chỉ xem được ở trang xem lại từng bài đã nộp. Với quiz "cả hai", kho theo công tắc (tài khoản: `my_revealed_answers`; khách: dựng từ `get_exam_review` của các phiên còn giữ bí mật) chỉ là luật giao diện vì luyện tập đã cho xem đáp án.
- **Danh sách bài đã nộp** (D-75, migration 037): `my_exam_history` chỉ trả bài của chính tài khoản gọi, ở quiz còn xem được (`can_view_item`, không ở thùng rác), không kèm nội dung đề. Mất quyền xem quiz thì bài biến khỏi danh sách và `get_exam_paper` / `get_exam_review` cũng trả `not_found`. Đang thi dở quiz đó trên máy này thì giao diện không mở bài cũ (như kho đáp án; chỉ là luật giao diện).
- Quiz kín không ghi `question_stats`, không có câu sai / ôn tập ngắt quãng (các RPC trả rỗng, không lỗi); thống kê câu sai cho người soạn lấy từ `exam_sessions`. Lượt `attempts` của quiz kín không lưu đáp án từng câu (`answers = []`).
- `delete_my_progress` xoá cả phiên thi của mình nhưng **không** xoá `exam_rate` (không reset được giới hạn).
- Khách mất bí mật (xoá dữ liệu trình duyệt) hoặc mất phiên ẩn danh ở không gian mật khẩu thì mất trang xem lại. **Mọi phiên khách (đã nộp hay chưa) bị xoá 12 giờ sau khi tạo** (`guest_keep_h`, chủ dự án chốt và duyệt 2026-12-22, D-57; đề xuất 023b xoá sau 180 ngày vẫn bị từ chối); sau đó trang xem lại / ngân hàng của khách báo `not_found` và bản lưu trên máy cũng bỏ (hết hạn 12 giờ sau lúc nộp (giờ server)). Job `studyvault-prune-exams` chạy mỗi giờ (phút 40): xoá phiên khách > 12 giờ, phiên tài khoản dở > 30 ngày, bộ đếm > 2 ngày; phiên tài khoản đã nộp không đụng.

### 10.3 Khách và giới hạn

- Khoá cài đặt `examAccountsOnly`: ghi rõ thì theo nó; không ghi thì quiz kín mặc định **chỉ tài khoản**, quiz cho luyện tập mở cho khách. Người soạn mở quiz kín cho khách được. Khách bị chặn → `forbidden` `accounts_only`.
- Mọi con số nằm ở `exam_limits()`; bộ đếm ở `exam_rate`, khoá = sha256(muối ngày UTC ‖ danh tính ‖ phụ), IP lấy như `record_view` (021) nhưng IPv6 theo /48, không có IP thì chung thùng `noip`. Quá trần → `rate_limited` (detail = số giây tới khi thử lại).
- **Khách** = không phải `is_account()` (chưa đăng nhập hoặc phiên ẩn danh). Khách chỉ có **một trần** (D-57, 2026-12-22): 10 phiên thi mỗi mạng trong 24 giờ trượt, mọi quiz cộng chung. Mọi đường tạo phiên đều tính (`start_exam` và phiên tạo muộn lúc nộp); nộp không tính thêm. Đếm theo thùng mỗi giờ (`guest_net_24h`), cộng 24 thùng gần nhất; mỗi lần ghi cả khoá muối hôm nay và muối ngày mai để qua nửa đêm UTC vẫn đếm đủ. Giao diện báo "Khách chỉ làm được 10 bài thi mỗi ngày", mời đăng nhập.

| Phạm vi | Trần |
| --- | --- |
| Tài khoản, mọi quiz | 30 phiên mới / phút; ≤ 20 phiên dở (phiên dở cũ nhất bị xoá) |
| Tài khoản, mỗi quiz kín | 20 lần thi / ngày (đếm lúc mở và lúc nộp) |
| Khách, mỗi mạng (hoặc thùng `noip`) | 10 phiên / 24 giờ trượt, mọi quiz cộng chung |
| Mỗi phiên | ≤ 2000 câu, ≤ 500 câu mỗi lần nộp, ≤ 20 lần lưu nháp (quiz cố định thời gian: 4000), phiên khách ≤ 256 KB lựa chọn; phiên khách bị xoá sau 12 giờ |

### 10.4 Cố định thời gian thi (migration 030, D-68)

`settings.timeLocked` bật và có `defaultTimeMin` thì quiz cố định thời gian (`quiz_fixed_time_s`). Phiên thi mở từ lúc đó mang cờ `exam_sessions.time_fixed` (khoá `strict` trong kết quả RPC):

- `start_exam` lấy số phút của quiz, bỏ qua `time_limit_s` trình duyệt gửi. Đổi cài đặt không đổi phiên đang mở.
- Không tạo phiên muộn lúc nộp: `forbidden` detail `online_start_required` (phải có mạng để bắt đầu).
- Trang phải gửi `strict: true` lúc mở phiên. Trang bản cũ chưa cập nhật bị từ chối bằng `forbidden` `exam_server_only` (bản cũ báo "Tải lại trang"), vì nó không tự lưu nên tới hạn sẽ bị chấm trắng.
- Cùng một bài thi mở ở nhiều tab: các tab theo bản lưu trên máy mới nhất, nên tab để quên không ghi đè câu trả lời của tab đang làm.
- Bài bắt đầu offline trước lúc người soạn bật cố định thì không nộp được nữa; tab Cài đặt nhắc điều này.
- Lưu nháp tới 4000 lần mỗi phiên (`strict_saves`; phiên thường 20). Trình duyệt tự lưu câu đã đổi, cách nhau ít nhất 10 giây.
- Tới `deadline_at` + 60 giây (`strict_grace_s`, chờ mạng) vẫn nhận câu trả lời. Sau đó chỉ chấm câu đã lưu, `submitted_at` = `deadline_at`, cờ `auto_submitted`, không có cờ `late`.
- Job `studyvault-finalize-exams` mỗi phút gọi `finalize_expired_exams()` để nộp thay bài quá hạn khi người học đã đóng trang. Quiz đang trong thùng rác thì chưa nộp.
- `exam_state(phiên, bí mật)` trả giờ còn lại theo đồng hồ server, cho mọi phiên thi. Giao diện chỉnh đồng hồ theo nó khi mở lại trang, có mạng lại, quay lại tab và mỗi phút.

Quiz không cố định giữ luật cũ ở §10.2: nộp trễ vẫn chấm đủ (cờ `late`), làm offline được. Không có cảnh báo gian lận (rời tab, dán…): chủ dự án chưa cần.

Rủi ro còn lại (điểm tổng là "máy dò" khi công tắc tắt, dò đáp án bằng một lần nộp trắng khi công tắc bật, NAT trường học dùng chung trần khách, ảnh dùng chung) ghi ở [10 §4c](10-security-and-privacy.md#4c-chấm-thi-phía-server-batch-e-2026-12-21).
