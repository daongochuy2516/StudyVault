# Triển khai và vận hành

## 1. Hạ tầng

| Thành phần | Dịch vụ | Gói | Ghi chú |
| --- | --- | --- | --- |
| Frontend prod | Netlify site `studyvault` | Free | Nhánh `main` |
| Frontend preview | Netlify Deploy Preview | Free | Mỗi PR, **trỏ chính bản prod** (D-19) |
| Backend | Supabase self-host (Docker Compose) trên VPS của chủ dự án (D-24) | VPS có sẵn | Ubuntu 24.04, 4 vCPU, 8 GB RAM. Bản duy nhất. API: `https://stvapi.daongochuy.qzz.io` |
| Đường vào API | Cloudflare Tunnel (cloudflared trên VPS) | Free | TLS ở Cloudflare; chỉ chuyển đường dẫn `/…/v1` |
| DB cho test | Supabase local (`supabase start`) trong GitHub Actions | Free | pgTAP, e2e. Dựng lại mỗi lần chạy |
| CAPTCHA | Cloudflare Turnstile | Free | |
| Mã nguồn + CI | GitHub + Actions | Free | |
| Sandbox cho mục HTML | Netlify site thứ hai (xem R-05) | Free | Chỉ khi cần |

Giới hạn (kiểm tra lại số liệu hiện hành, vì nhà cung cấp hay đổi):

- Supabase self-host: dung lượng theo ổ đĩa VPS, file tối đa 50 MB (`FILE_SIZE_LIMIT`), không bị tạm dừng. Cloudflare gói Free chặn request lớn hơn 100 MB.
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
  # VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY, VITE_TURNSTILE_SITE_KEY → bản prod

[context.deploy-preview.environment]
  # cùng giá trị với production: chỉ có một bản Supabase (D-19)
```

Header bảo mật: xem [10 §2](../baseline/10-security-and-privacy.md#2-header-và-csp-netlify). File băm (`/assets/*`) đặt `Cache-Control: public, max-age=31536000, immutable`; `index.html` không cache.

## 3. Supabase

### 3.1 Cấu hình cần bật

Bản self-host không có trang cài đặt Auth: mọi thứ nằm trong `.env` và lớp phủ `supabase/selfhost/docker-compose.studyvault.yml`. Bảng đầy đủ ở `supabase/README.md` §3. Tóm tắt:

- Email bật, **Anonymous sign-ins bật**; **giữ bật** đăng ký mới (`DISABLE_SIGNUP=false`; tắt là hỏng cả đăng nhập ẩn danh lẫn đăng ký bằng mã mời; hàng rào là trigger, xem [04 §6.1](../baseline/04-access-control.md#61-đăng-ký-bằng-mã-mời-d-18)); **tắt** xác nhận email (`ENABLE_EMAIL_AUTOCONFIRM=true`, D-21); mật khẩu ≥ 8; Captcha Turnstile bật khi frontend đã gửi token (Phase 1).
- SMTP: để giá trị giả ở MVP. Khi cần xác nhận email / tự đặt lại mật khẩu thì điền `SMTP_*` thật rồi mới bật.
- `SITE_URL` = `https://studyvault.daongochuy.qzz.io` (tên miền frontend, D-25); `ADDITIONAL_REDIRECT_URLS` thêm `http://localhost:5173/**`, `https://studyvault.netlify.app/**` và URL Deploy Preview (`https://deploy-preview-*--studyvault.netlify.app/**`).
- Extensions: `pgcrypto`, `pg_cron` (bật trong `001_init.sql`), `unaccent` (Phase 6).
- Storage: hai bucket theo [04 §5](../baseline/04-access-control.md#5-storage) (tạo bằng file migration, không bấm tay).

### 3.2 Quy trình migration (D-17, D-27)

File SQL đánh số như shiftboard; Claude tự chạy lên prod qua SSH bằng `npm run db` (`scripts/db.mjs`, role `postgres`).

```
nhánh feat/... → viết supabase/migrations/NNN_ten.sql + test pgTAP
  → push: CI dựng Supabase local, áp mọi file theo thứ tự, chạy test:db + e2e
  → CI xanh → npm run db -- migrate (tự chạy backup.sh trên VPS, rồi chạy từng file còn chờ, mỗi file một transaction)
  → gen:types (nếu kiểu đổi thì commit) → cập nhật bảng file trong supabase/README.md
  → gộp PR → Netlify deploy frontend
```

- Chạy SQL **trước** khi gộp PR cần nó. Vì vậy migration phải **tương thích ngược** với frontend đang chạy: thêm cột trước, dùng cột sau; xoá cột ở migration sau, khi frontend đã thôi dùng.
- Deploy Preview dùng chung prod: thử giao diện thì thao tác trong một không gian `private` riêng.
- Đừng dùng `supabase db push` vào prod: bảng lịch sử migration của CLI sẽ lệch với `public.app_migrations`.
- PR có file SQL mới ghi rõ trong mô tả: đã chạy `NNN_ten.sql` lên prod chưa.
- Lệnh SQL phá dữ liệu (xoá / sửa hàng loạt, `drop`, `truncate`) phải hỏi chủ dự án trước, kể cả khi chạy qua `npm run db -- sql`.

### 3.3 Edge Functions

Mã nguồn trong repo ở `supabase/functions/<tên>/`. Deploy = chép thư mục vào `~/workspace/studyvault/supabase-project/volumes/functions/<tên>/` trên VPS (`scp -r`) rồi `sh run.sh restart functions`. Bí mật thêm: khai báo biến trong khối `functions.environment` của lớp phủ StudyVault, đặt giá trị trong `.env`, rồi `sh run.sh recreate functions`. Ghi lệnh vào `supabase/README.md` khi làm Phase 1.

## 4. VPS và Supabase self-host

Không còn chuyện bị tạm dừng như gói Free cloud, đổi lại phải tự vận hành:

- **Mọi thứ của dự án trên VPS nằm trong `~/workspace/studyvault/`** (quy ước của VPS), không để ở thẳng `~`. Bản sao lưu ở `/var/backups/studyvault` (dữ liệu, không phải mã).
- **Ghim tag** `self-hosted/v*`. Nâng cấp theo `supabase/README.md` §7, luôn sao lưu trước. Không tự đổi tag image trong compose.
- **Cập nhật bảo mật Ubuntu** định kỳ (`sudo apt update && sudo apt upgrade`, hoặc bật `unattended-upgrades`).
- **Cổng**: chỉ SSH mở ra ngoài. Cổng 8000 / 8001 / 8100 / 5432 / 6543 chỉ mở trên `127.0.0.1` (lớp phủ StudyVault). Tunnel chỉ trỏ vào edge-gw: `stvapi` → 8001 (lọc đường dẫn API), `stvstudio` → 8100 (D-26). **Không bao giờ** trỏ tunnel vào 8000.
- **Studio**: qua Cloudflare Access tại `stvstudio.daongochuy.qzz.io` (chỉ email chủ dự án, edge-gw kiểm JWT rồi gắn basic auth). Dự phòng: `ssh -L 8000:127.0.0.1:8000` + basic auth.

## 5. Sao lưu và khôi phục

| Cái gì | Cách | Tần suất | Giữ |
| --- | --- | --- | --- |
| Database | `supabase/selfhost/backup.sh` (cron root trên VPS): `pg_dump -Fc` bằng `supabase_admin` → `/var/backups/studyvault` | Hằng ngày + chạy tay trước mỗi migration / nâng cấp | 14 ngày |
| Storage | Cùng script: nén `volumes/storage` | Hằng ngày | 14 ngày |
| Bản sao ngoài VPS | Chép `/var/backups/studyvault` về máy cá nhân hoặc dịch vụ lưu trữ (`scp`, sau này `rclone`) | Hằng tuần | Vài bản gần nhất |
| Nội dung quan trọng | Nút "Xuất SVQF / SVLF" cho từng mục | Khi soạn xong một bộ lớn | Tuỳ |

**Thử khôi phục** ít nhất một lần trước MVP release: dựng Supabase trống (máy khác hoặc thư mục khác trên VPS) theo `supabase/README.md`, rồi `pg_restore` + giải nén Storage (checklist [10 §5](../baseline/10-security-and-privacy.md#5-checklist-trước-khi-lên-production)).

## 6. Theo dõi

- VPS: `df -h` (ổ đĩa), `docker compose ps` (dịch vụ healthy), `sh run.sh logs <dịch vụ>`; Studio cho số người dùng Auth, dung lượng bảng.
- Netlify: log build, băng thông.
- Lỗi phía client: MVP chỉ `console.error` + toast. Cân nhắc Sentry gói miễn phí ở Phase 6 (ghi vào /help nếu dùng).
- Báo động đơn giản: GitHub Action theo lịch gọi `GET https://stvapi.daongochuy.qzz.io/auth/v1/health`, lỗi thì mở issue (phát hiện VPS / tunnel sập). Ổ đĩa > 80%: cron trên VPS ghi log (Phase 6).

## 7. Runbook

| Sự cố | Làm gì |
| --- | --- |
| API không trả lời | SSH vào VPS: `docker compose ps`, `sh run.sh logs api-gw`, `systemctl status cloudflared`; `sh run.sh restart` |
| Migration lỗi ở prod | Không sửa file cũ. Viết file sửa mới; nếu hỏng dữ liệu thì khôi phục từ bản sao lưu chạy ngay trước đó |
| Lộ publishable key | Không sao (vốn công khai); RLS là hàng rào |
| Lộ `service_role` / secret key | `sh utils/rotate-new-api-keys.sh --update-env` → `sh run.sh recreate`; cập nhật publishable key mới lên Netlify nếu đổi; kiểm log |
| Quên mật khẩu admin duy nhất | Studio → Authentication → Users → đặt mật khẩu mới |
| Bị spam đăng ký | Cài đặt → tắt `signup_enabled`; thu hồi mã bị lộ; khoá các tài khoản lạ |
| Cài lại từ đầu (VPS hỏng, chuyển VPS) | Làm theo `supabase/README.md`, rồi nạp bản sao lưu dữ liệu |
| Ổ đĩa VPS gần đầy | Tìm file lớn / mồ côi (job dọn), nén PDF, xoá bản nháp cũ, xoá bản sao lưu cũ, `docker image prune` |
