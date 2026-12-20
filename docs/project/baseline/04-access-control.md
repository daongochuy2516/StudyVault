# 04 · Phân quyền

Đây là phần quan trọng nhất về bảo mật. **Mọi luật ở đây được chặn ở Postgres** (RLS, hàm `security definer`, trigger, Storage policy). Giao diện chỉ phản ánh lại: ẩn nút, hiện trang khoá. Ai gọi thẳng Supabase API bằng anon key cũng phải bị chặn y như qua giao diện. Đây là nguyên tắc đã dùng ở shiftboard.

## 1. Danh tính

| Danh tính | Nhận biết ở database | Ghi chú |
| --- | --- | --- |
| Khách (`visitor`) | `auth.uid() is null` (role `anon`) | Không có phiên. |
| Ẩn danh (`anonymous`) | `auth.uid()` có, `(auth.jwt() ->> 'is_anonymous')::boolean = true` | Tạo bằng `signInAnonymously()` **chỉ khi** khách mở khoá không gian có mật khẩu. Không có dòng `profiles`. |
| Thành viên (`member`) | Đã đăng nhập, không ẩn danh, `profiles.role = 'member'`, `profiles.disabled = false` | Có tài khoản theo hai đường: admin tạo, hoặc tự đăng ký bằng **mã mời** (mục 6.1). |
| Biên tập viên (`editor`, Phase 6) | `profiles.role = 'editor'` | |
| Admin (`admin`) | `profiles.role = 'admin'` | Phong bằng SQL trực tiếp trên DB (`npm run db -- sql`, D-27). Không có đường nào trong app để tự phong (giống shiftboard). |

Hàm trợ giúp (đều `stable`, `security definer`, `set search_path = ''`):

```sql
public.current_role_name() returns text   -- 'visitor' | 'anonymous' | 'member' | 'editor' | 'admin'
public.is_admin()          returns boolean
public.is_account()        returns boolean -- đăng nhập thật, không ẩn danh, không bị khoá
public.can_view_space(space_id uuid)  returns boolean
public.can_edit_space(space_id uuid)  returns boolean
public.can_view_item(item_id uuid)    returns boolean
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

| Dữ liệu | Khách | Ẩn danh | Thành viên | Admin |
| --- | --- | --- | --- | --- |
| Siêu dữ liệu không gian `public` / `password` / `members` đã xuất bản | ✅ | ✅ | ✅ | ✅ |
| Siêu dữ liệu không gian `private` hoặc nháp | ❌ | ❌ | ❌ | ✅ |
| Nội dung không gian `public` | ✅ | ✅ | ✅ | ✅ |
| Nội dung không gian `password` | ❌ | 🔑 | 🔑 (hoặc ✅ nếu `members_skip_password`) | ✅ |
| Nội dung không gian `members` | ❌ | ❌ | ✅ | ✅ |
| Nội dung không gian `private` | ❌ | ❌ | ❌ | ✅ |
| Mục nháp trong không gian xuất bản | ❌ | ❌ | ❌ | ✅ |
| `space_secrets` | ❌ | ❌ | ❌ | ❌ (chỉ qua RPC) |
| `space_grants` | ❌ | của mình | của mình | ✅ |
| `profiles` | ❌ | ❌ | của mình | ✅ |
| Lượt làm bài, tiến độ (Phase 5) | ❌ | ❌ | của mình | ✅ từng người (D-20) |
| `invite_codes`, `invite_redemptions` | ❌ | ❌ | ❌ | ✅ |
| `site_settings` công khai (tên, mô tả) | ✅ | ✅ | ✅ | ✅ |

"Nội dung" gồm: `items`, `quizzes`, `quiz_sections`, `questions`, `lessons`, `item_files`, `assets`, và file trong bucket `content`.

### 4.2 Ghi

| Thao tác | Khách | Ẩn danh | Thành viên | Editor (P6) | Admin |
| --- | --- | --- | --- | --- | --- |
| Tạo không gian | ❌ | ❌ | ❌ | ✅ | ✅ |
| Sửa / xoá không gian, đặt mật khẩu | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Tạo / sửa / xoá mục, câu hỏi, bài học, file | ❌ | ❌ | ❌ | 🗂 | ✅ |
| Gọi `unlock_space` | ❌ (phải có phiên) | ✅ | ✅ | ✅ | ✅ |
| Sửa `profiles.display_name` của mình | ❌ | ❌ | ✅ | ✅ | ✅ |
| Đổi `role`, `disabled` của bất kỳ ai | ❌ | ❌ | ❌ | ❌ | ✅ (không tự hạ admin cuối cùng) |
| Tạo / khoá / xoá tài khoản | ❌ | ❌ | ❌ | ❌ | ✅ (Edge Function `admin-users`) |
| Tạo / thu hồi mã mời | ❌ | ❌ | ❌ | ❌ | ✅ |
| Tự đăng ký bằng mã mời | ✅ (có mã hợp lệ) | — | — | — | — |
| Ghi lượt làm bài (Phase 5) | ❌ | ❌ | của mình | của mình | của mình |
| Sửa `site_settings` | ❌ | ❌ | ❌ | ❌ | ✅ |

## 5. Storage

| Bucket | Công khai? | Đường dẫn | Đọc | Ghi |
| --- | --- | --- | --- | --- |
| `content` | Không | `{space_id}/{item_id}/{uuid}-{tên-file}` (ảnh dùng chung của không gian: `{space_id}/_shared/...`) | `can_view_item` (hoặc `can_view_space` với `_shared`) | `can_edit_space` |
| `public-media` | Có | `covers/{space_id}/...`, `site/...` | Mọi người | Admin / `can_edit_space` |

- Ảnh bìa nằm ở bucket công khai vì trang khoá cần hiện ảnh trước khi mở khoá. Giao diện ghi chú: "Ảnh bìa ai cũng xem được".
- Policy của `content` lấy id từ `storage.foldername(name)`. Ép kiểu `uuid` an toàn: đường dẫn sai dạng thì trả `false`, không ném lỗi.
- Đọc file riêng tư bằng `createSignedUrl` (hạn ngắn, ví dụ 1 giờ) hoặc `download()` bằng phiên hiện tại. Cả hai đều đi qua RLS của Storage.
- Giới hạn bucket: `content` 50 MB/file, MIME cho phép: `application/pdf`, `image/*`, `text/html`, `text/markdown`. `public-media` 5 MB, chỉ `image/*`.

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

## 7. Cái bẫy cần nhớ

1. **Policy SELECT bị gọi cho từng dòng.** `can_view_space` phải rẻ: có index `space_grants(user_id, space_id)`, `items(space_id)`. Trong policy viết `(select auth.uid())` để Postgres chỉ tính một lần cho cả câu.
2. **`security definer` + `search_path = ''`** cho mọi hàm quyền. Gọi bảng bằng tên đầy đủ `public.xxx`.
3. **Hàm `security definer` không được nhận id rồi trả dữ liệu mà không kiểm tra quyền.** Mọi RPC đọc nội dung phải tự gọi `can_view_*`.
4. **View** vượt RLS theo mặc định. View nào cũng phải `with (security_invoker = true)`.
5. **Đáp án không bí mật** (D-07). Đừng tốn công giấu cột `answer` khi luyện tập vẫn cần nó ở client. Nếu sau này cần thi thật thì làm chế độ riêng: chấm điểm bằng RPC, không gửi đáp án (xem backlog).
6. **Ẩn danh không phải thành viên.** Mọi chỗ cần "đã đăng nhập" phải dùng `is_account()`, đừng dùng `auth.uid() is not null`.
6b. **Đăng ký đang bật ở Supabase Auth** (mục 6.1). Đừng tắt "Allow new users to sign up" vì sẽ hỏng luôn đăng nhập ẩn danh. Đừng đọc vai trò từ `user_metadata`.
7. Test RLS bằng **pgTAP** cho toàn bộ ma trận ở mục 4 (xem [testing-strategy](../plan/testing-strategy.md)). Đây là điều kiện để đóng Phase 1.
