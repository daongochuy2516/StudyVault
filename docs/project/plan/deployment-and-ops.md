# Triển khai và vận hành

## 1. Hạ tầng

| Thành phần | Dịch vụ | Gói | Ghi chú |
| --- | --- | --- | --- |
| Frontend prod | Netlify site `studyvault` | Free | Nhánh `main` |
| Frontend preview | Netlify Deploy Preview | Free | Mỗi PR, **trỏ chính project prod** (D-19) |
| Backend | Supabase project `studyvault` | Free | Region Singapore. Project duy nhất |
| DB cho test | Supabase local (`supabase start`) trong GitHub Actions | Free | pgTAP, e2e. Dựng lại mỗi lần chạy |
| CAPTCHA | Cloudflare Turnstile | Free | |
| Mã nguồn + CI | GitHub + Actions | Free | |
| Sandbox cho mục HTML | Netlify site thứ hai (xem R-05) | Free | Chỉ khi cần |

Giới hạn gói miễn phí (kiểm tra lại số liệu hiện hành khi bắt đầu Phase 0, vì nhà cung cấp hay đổi):

- Supabase: ~500 MB database, ~1 GB Storage, file tối đa 50 MB, tối đa 2 project đang chạy (dùng 1, còn 1 chỗ để thử khôi phục bản sao lưu), **project bị tạm dừng sau ~7 ngày không có hoạt động**.
- Netlify: ~100 GB băng thông / tháng, 300 phút build / tháng.

## 2. Netlify

`netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "22"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[context.production.environment]
  # đặt trong UI Netlify, không ghi giá trị vào repo
  # VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY, VITE_TURNSTILE_SITE_KEY → project prod

[context.deploy-preview.environment]
  # cùng giá trị với production: chỉ có một project Supabase (D-19)
```

Header bảo mật: xem [10 §2](../baseline/10-security-and-privacy.md#2-header-và-csp-netlify). File băm (`/assets/*`) đặt `Cache-Control: public, max-age=31536000, immutable`; `index.html` không cache.

## 3. Supabase

### 3.1 Cấu hình cần bật

Ghi lại y hệt vào `supabase/README.md` để người sau cài lại.

- Auth → Providers: Email (bật), **Anonymous sign-ins (bật)**.
- Auth → Settings: **giữ bật** "Allow new users to sign up" (tắt là hỏng cả đăng nhập ẩn danh lẫn đăng ký bằng mã mời; hàng rào là trigger, xem [04 §6.1](../baseline/04-access-control.md#61-đăng-ký-bằng-mã-mời-d-18)); **tắt** "Confirm email" (D-21); mật khẩu ≥ 8; bật Captcha (Turnstile).
- Auth → SMTP: để mặc định ở MVP. Bộ gửi mặc định chỉ gửi tới email thành viên team của project. Khi cần xác nhận email / tự đặt lại mật khẩu thì cấu hình SMTP riêng rồi mới bật.
- Auth → URL Configuration: Site URL = URL Netlify; Redirect URLs thêm URL Deploy Preview (`https://deploy-preview-*--studyvault.netlify.app/**`).
- Database → Extensions: `pgcrypto`, `pg_cron`, `unaccent` (Phase 6).
- Storage: hai bucket theo [04 §5](../baseline/04-access-control.md#5-storage) (tạo bằng file migration, không bấm tay).

### 3.2 Quy trình migration (D-17)

Giống shiftboard: file SQL đánh số, chạy tay trong SQL Editor.

```
nhánh feat/... → viết supabase/migrations/NNN_ten.sql + test pgTAP
  → push: CI dựng Supabase local, áp mọi file theo thứ tự, chạy test:db + e2e
  → CI xanh → sao lưu prod (Action "backup" chạy tay)
  → mở SQL Editor của prod, dán và chạy NNN_ten.sql
  → gen:types (nếu kiểu đổi thì commit) → cập nhật bảng file trong supabase/README.md
  → gộp PR → Netlify deploy frontend
```

- Chạy SQL **trước** khi gộp PR cần nó. Vì vậy migration phải **tương thích ngược** với frontend đang chạy: thêm cột trước, dùng cột sau; xoá cột ở migration sau, khi frontend đã thôi dùng.
- Deploy Preview dùng chung prod: thử giao diện thì thao tác trong một không gian `private` riêng.
- Đừng dùng `supabase db push` vào prod: bảng lịch sử migration của CLI sẽ lệch với những file đã chạy tay.
- PR có file SQL mới phải ghi rõ trong mô tả: "Cần chạy `NNN_ten.sql` trong SQL Editor".

### 3.3 Edge Functions

`supabase functions deploy admin-users --project-ref <ref>` từ máy hoặc CI (cần `SUPABASE_ACCESS_TOKEN`, không cần Docker). `SUPABASE_SERVICE_ROLE_KEY` có sẵn trong runtime của function. Bí mật thêm: `supabase secrets set ...`. Ghi lệnh vào `supabase/README.md`.

## 4. Giữ project không bị tạm dừng

Gói miễn phí tạm dừng project không hoạt động. Lúc gần thi thì có người dùng, nhưng giữa kỳ có thể không. Chọn một:

1. **GitHub Actions cron** mỗi 3 ngày gọi một truy vấn nhẹ (ví dụ `GET /rest/v1/site_settings?select=site_name`) vào prod. Khuyến nghị.
2. Chấp nhận bị dừng, vào dashboard bật lại khi cần (mất vài phút, người học gặp lỗi trong lúc đó).

## 5. Sao lưu và khôi phục

Gói miễn phí không có sao lưu tự động truy cập được. Tự làm:

| Cái gì | Cách | Tần suất | Giữ |
| --- | --- | --- | --- |
| Database | GitHub Actions: `supabase db dump --db-url $PROD_DB_URL` (`--data-only` + schema) → mã hoá (`age` / `gpg`) → artifact riêng tư hoặc repo riêng tư | Hằng tuần + chạy tay trước mỗi migration | 8 bản |
| Storage | Script tải toàn bộ bucket `content` (dùng `service_role` trong secret của Actions) | Hằng tháng | 3 bản |
| Nội dung quan trọng | Nút "Xuất SVQF / SVLF" cho từng mục | Khi soạn xong một bộ lớn | Tuỳ |

**Thử khôi phục** ít nhất một lần trước MVP release, vào Supabase local hoặc một project tạm (tạo rồi xoá), làm theo `supabase/README.md` rồi nạp dump (checklist [10 §5](../baseline/10-security-and-privacy.md#5-checklist-trước-khi-lên-production)).

## 6. Theo dõi

- Supabase Dashboard: dung lượng DB / Storage, số người dùng Auth, log API lỗi.
- Netlify: log build, băng thông.
- Lỗi phía client: MVP chỉ `console.error` + toast. Cân nhắc Sentry gói miễn phí ở Phase 6 (ghi vào /help nếu dùng).
- Báo động đơn giản: Action hằng tuần kiểm dung lượng DB / Storage qua API, mở issue nếu > 80% hạn mức.

## 7. Runbook

| Sự cố | Làm gì |
| --- | --- |
| Project bị tạm dừng | Dashboard → Restore. Kiểm cron giữ sống |
| Migration lỗi ở prod | Không sửa file cũ. Viết file sửa mới; nếu hỏng dữ liệu thì khôi phục từ bản sao lưu chạy ngay trước đó |
| Lộ publishable key | Không sao (vốn công khai); RLS là hàng rào |
| Lộ `service_role` / secret key | Supabase → rotate ngay; deploy lại Edge Functions; kiểm log truy cập |
| Quên mật khẩu admin duy nhất | Dashboard → Authentication → Users → gửi đặt lại / đặt mật khẩu mới (chưa có SMTP riêng thì email chỉ tới được thành viên team) |
| Bị spam đăng ký | Cài đặt → tắt `signup_enabled`; thu hồi mã bị lộ; khoá các tài khoản lạ |
| Cài lại từ đầu (project bị xoá, chuyển tài khoản) | Làm theo `supabase/README.md`, rồi nạp bản sao lưu dữ liệu |
| Storage gần đầy | Tìm file lớn / mồ côi (job dọn), nén PDF, xoá bản nháp cũ |
