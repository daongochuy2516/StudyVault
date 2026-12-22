# Phase 1 · Nền tảng: tài khoản, không gian, phân quyền

**Mục tiêu:** admin đăng nhập, tạo không gian và mục (tạm thời chỉ loại `link`), đặt mức truy cập; người học thấy đúng những gì được phép thấy. **Phân quyền có test tự động phủ toàn bộ ma trận.**

**Đầu vào:** Phase 0 xong. Q-01 (mã mời, D-18), Q-02, Q-03 đã chốt.

**Tham chiếu:** [04-access-control](../baseline/04-access-control.md), [06-data-model](../baseline/06-data-model.md) §2–5, [09-ui-ux](../baseline/09-ui-ux.md).

## Task

### A. Tài khoản

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P1-01 | Migration `profiles`, `invite_codes`, `invite_redemptions` | Bảng, trigger `handle_new_user` (bỏ qua ẩn danh; cho qua nếu `app_metadata.provisioned_by = 'admin'`; còn lại kiểm và trừ lượt mã mời, sai thì huỷ đăng ký, xem [04 §6.1](../baseline/04-access-control.md#61-đăng-ký-bằng-mã-mời-d-18)), `set_updated_at`, `protect_profile_fields` (chặn đổi `role`/`disabled`/`email`, chặn hạ admin cuối cùng) | ☑ |
| P1-02 | Hàm quyền cơ bản | `current_role_name()`, `is_admin()`, `is_account()` | ☑ |
| P1-03 | `AuthProvider` + `useAuth` | Phiên, profile, `isAdmin`, `isAccount`, `isAnonymous`; `RequireAccount`, `RequireRole` | ☑ |
| P1-04 | Trang đăng nhập | `?next=` quay về đúng trang (chỉ chấp nhận đường dẫn nội bộ, chống open redirect). Chưa có SMTP riêng (D-21) nên "Quên mật khẩu" chỉ hiện "Liên hệ admin để đặt lại"; luồng email làm khi cấu hình SMTP | ☑ |
| P1-04b | Trang `/signup` | Email, tên, mật khẩu, mã mời (điền sẵn từ `?code=`), Turnstile; gọi `check_invite` trước để báo sớm; dịch lỗi "Database error saving new user" thành "Mã mời không hợp lệ". Ghi rõ dưới form: "Admin xem được lịch sử làm bài của bạn" (D-20) | ☑ |
| P1-04c | RPC `check_invite`, `create_invite`, `revoke_invite` + trang `/admin/invites` | Tạo mã (ghi chú, số lượt, hạn), copy link mời, xem số lượt đã dùng và ai đã dùng, thu hồi. Công tắc `signup_enabled` trong Cài đặt | ☑ |
| P1-05 | Trang tài khoản | Đổi tên hiển thị, đổi mật khẩu, theme | ☑ |
| P1-06 | Edge Function `admin-users` | `list`, `create` (email, tên, mật khẩu tạm, vai trò; đặt `app_metadata.provisioned_by = 'admin'`, `email_confirm: true`), `update` (vai trò, khoá/mở = ban + `disabled`), `reset-password`, `delete`. Kiểm JWT người gọi là admin | ☑ |
| P1-07 | Trang `/admin/users` | Bảng người dùng, tạo, đổi vai trò, khoá, xoá (gõ lại email để xác nhận) | ☑ |
| P1-08 | Phong admin đầu tiên | Ghi vào `supabase/README.md` §4.3: bằng `npm run db -- sql` tạo một mã mời 1 lượt → tự đăng ký ở `/signup` → `update public.profiles set role = 'admin' where email = '...'`. Lưu ý: nút **Add user** trong Dashboard không đặt `provisioned_by` nên trigger sẽ từ chối; tạo tài khoản luôn qua `/admin/users` hoặc mã mời | ☑ |

### B. Không gian và mục

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P1-10 | Migration `spaces`, `space_secrets`, `space_grants`, `unlock_attempts`, `items`, `links`, `site_settings` | Theo [06](../baseline/06-data-model.md). Index đủ | ☑ |
| P1-11 | Hàm `can_edit_space`, `can_view_space`, `can_view_item` | Theo [04 §2.1](../baseline/04-access-control.md#21-hàm-quyết-định) | ☑ |
| P1-12 | RLS cho mọi bảng ở P1-10 | Đọc theo `can_view_*`, ghi theo `can_edit_space`; `space_secrets` không policy | ☑ |
| P1-13 | RPC `space_access(slug)` | Trả `{ space, can_view, reason }` | ☑ |
| P1-14 | RPC `set_space_password`, `unlock_space`, `publish_space` | bcrypt, chặn dồn 10 lần / 15 phút, tăng `password_version` | ☑ |
| P1-15 | File (R2, D-28) | Hàm quyền `004_files.sql`, Edge Function `files` (ký URL), Worker `studyvault-files` ở `stvfiles`, vùng `content` (riêng tư) + `public` (công khai) dưới `studyvault/`, giới hạn MIME/kích thước theo [04 §5](../baseline/04-access-control.md#5-file-cloudflare-r2-d-28) | ☑ |
| P1-16 | `src/api/spaces.ts`, `items.ts`, `access.ts` + `keys.ts` | Hàm truy vấn + hook | ☑ |
| P1-17 | Admin: danh sách / tạo / sửa không gian | Tab Thông tin (slug tự sinh từ tiêu đề, không dấu), Mục, Truy cập (mức, `listed`, mật khẩu, `members_skip_password`, thời hạn), Nguy hiểm (xoá) | ☑ |
| P1-18 | Admin: mục trong không gian | Thêm mục (chọn loại; Phase 1 chỉ bật `link`, loại khác hiện "sắp có"), sửa tiêu đề/slug/tóm tắt/nhóm, kéo thả thứ tự (`reorder_items`), nháp/xuất bản | ☑ |
| P1-19 | Upload ảnh bìa | Resize ở client (≤ 1600px, WebP) → `studyvault/public/covers/{space_id}/` qua `files` `sign-upload` | ☑ |

### C. Phía người học

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P1-20 | Trang chủ | Lưới không gian `listed`, huy hiệu truy cập, trạng thái rỗng | ☑ |
| P1-21 | `SpaceGate` | Gọi `space_access` → hiện trang không gian / trang khoá / 404 | ☑ |
| P1-22 | Trang khoá | Form mật khẩu (Turnstile → `signInAnonymously` nếu chưa có phiên → `unlock_space`), thông báo sai / chặn dồn; nút đăng nhập cho `members` | ☑ |
| P1-23 | Trang không gian | Danh sách mục theo nhóm; mục `link` mở tab mới | ☑ |
| P1-24 | Turnstile | Bật CAPTCHA trong Supabase Auth (áp cho đăng nhập ẩn danh, đăng ký, đăng nhập); site key vào Netlify | ☑ 2026-12-22: widget Turnstile `studyvault` (managed; domain studyvault.daongochuy.qzz.io + studyvault-441.netlify.app), site key ở Netlify `VITE_TURNSTILE_SITE_KEY`, secret ở `.env` VPS (`TURNSTILE_SECRET_KEY`, `STUDYVAULT_CAPTCHA_ENABLED=true`). Kiểm: gọi Auth không token → `captcha_failed`; trình duyệt thật lấy được token, đăng nhập sai mật khẩu → `invalid_credentials` |

### D. Nền giao diện

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P1-30 | Thành phần nền | `Modal` (bottom sheet trên mobile), `Select`, `Checkbox`, `Switch`, `Toast` + `useNotify`, `TooltipLayer`, `ConfirmDialog`, `EmptyState`, `LoadError`, `PageSkeleton` | ☑ |
| P1-31 | `AppLayout` | Header, menu tài khoản, `BottomNav` (mobile), khung `/admin` | ☑ |
| P1-32 | `Markdown` component (bản đầu) | react-markdown + GFM + sanitize; dùng cho mô tả không gian. KaTeX/Shiki/Mermaid thêm ở Phase 2/4 | ☑ |

### E. Test

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P1-40 | pgTAP: ma trận đọc | Cho mỗi danh tính (khách, ẩn danh chưa mở, ẩn danh đã mở, ẩn danh quyền hết hạn, ẩn danh quyền phiên bản cũ, thành viên, thành viên bị khoá, admin) × mỗi mức truy cập × nháp/xuất bản: đọc `spaces`, `items`, `links`, object trong `content` | ☑ |
| P1-41 | pgTAP: ma trận ghi | Không ai ngoài admin ghi được nội dung; thành viên không đổi được `role`; không hạ được admin cuối cùng | ☑ |
| P1-42b | pgTAP: đăng ký bằng mã mời | Các trường hợp ở [testing-strategy §2.4](testing-strategy.md#24-phải-có): không mã, mã sai / hết hạn / hết lượt / thu hồi, `signup_enabled = false`, giả `role` trong `user_metadata`, hai người tranh lượt cuối, tài khoản admin tạo, ẩn danh | ☑ |
| P1-42 | pgTAP: mật khẩu | Đúng/sai, chặn dồn ở lần 11, đổi mật khẩu làm quyền cũ mất hiệu lực, `space_secrets` không đọc được bằng mọi role | ☑ |
| P1-43 | pgTAP: mọi bảng `public` bật RLS | Truy vấn `pg_class.relrowsecurity` | ☑ |
| P1-44 | Playwright smoke | Khách mở không gian public; đăng ký bằng link mời; nhập mật khẩu vào không gian password; thành viên đăng nhập xem `members`; admin tạo không gian | ☑ |

## Definition of Done

- [ ] Toàn bộ test P1-40…P1-44 xanh trên CI (đã xanh trên stack Supabase thử ở VPS: 252 pgTAP, 24 Playwright; chờ lần push tiếp theo).
- [ ] Supabase Security Advisor không còn lỗi mức ERROR.
- [ ] Kịch bản tay: tạo 4 không gian (4 mức), mở bằng 4 danh tính trên điện thoại thật, kết quả đúng ma trận.
- [x] Đổi mật khẩu → trình duyệt đã mở khoá trước đó bị khoá lại ngay khi tải lại trang (pgTAP `003_access`: quyền mang `password_version` cũ hết hiệu lực).
- [x] Gọi thẳng REST API bằng anon key (curl) không đọc được nội dung `members` / `private` (kiểm ở prod 2026-12-21).
- [x] Gọi thẳng `POST /auth/v1/signup` không có mã mời thì không tạo được tài khoản (kiểm ở prod 2026-12-21).

## Bàn giao

Migration Phase 1 (đã chạy ở prod, có trong bảng của `supabase/README.md`), Edge Function `admin-users`, trang admin không gian/mục/người dùng/mã mời, trang đăng ký, trang khoá, bộ test quyền.
