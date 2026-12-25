# Triển khai và vận hành

## 1. Hạ tầng

| Thành phần | Dịch vụ | Gói | Ghi chú |
| --- | --- | --- | --- |
| Frontend prod | Cloudflare Worker `studyvault-web` (D-64) | Free | Nhánh `main`, deploy bằng `npm run deploy` |
| Frontend dự phòng | Netlify site `studyvault-441` | Free | Không tự cập nhật; xem cách quay về ở §2 |
| Backend | Supabase self-host (Docker Compose) trên VPS của chủ dự án (D-24) | VPS có sẵn | Ubuntu 24.04, 4 vCPU, 8 GB RAM. Bản duy nhất. API: `https://stvapi.daongochuy.qzz.io` |
| Đường vào API | Cloudflare Tunnel (cloudflared trên VPS) | Free | TLS ở Cloudflare; chỉ chuyển đường dẫn `/…/v1` |
| DB cho test | Supabase local (`supabase start`) trong GitHub Actions | Free | pgTAP, e2e. Dựng lại mỗi lần chạy |
| CAPTCHA | Cloudflare Turnstile | Free | |
| Mã nguồn + CI | GitHub + Actions | Free | |
| Sandbox cho mục HTML | Netlify site thứ hai (xem R-05) | Free | Chỉ khi cần |

Giới hạn (kiểm tra lại số liệu hiện hành, vì nhà cung cấp hay đổi):

- Supabase self-host: dung lượng theo ổ đĩa VPS, file tối đa 50 MB (`FILE_SIZE_LIMIT`), không bị tạm dừng. Cloudflare gói Free chặn request lớn hơn 100 MB.
- Cloudflare Workers (2026-12): file tĩnh không giới hạn lượt và băng thông; mã Worker 100.000 lượt / ngày (mỗi lần mở trang từ mạng tính một lượt, file tĩnh thì không; quá thì trang trả 429); 20.000 file mỗi bản.
- Netlify (2026-12): 300 credit / tháng, mỗi lần deploy production 15, mỗi GB 20; hết thì site bị dừng.

## 2. Frontend trên Cloudflare Workers

Worker `studyvault-web` (D-64), cấu hình ở `frontend/worker/cloudflare.config.ts`, tên miền `studyvault.daongochuy.qzz.io` khai trong `domains` (Cloudflare tự tạo bản ghi DNS và chứng chỉ).

```bash
cd frontend
npm run deploy               # tsc, dựng, kiểm khoá bí mật, đưa lên
npm run deploy -- --dry-run  # như trên nhưng không đưa lên
```

- Chỉ deploy khi CI của commit đó đã xanh. Script từ chối khi còn thay đổi chưa commit. Push lên GitHub **không** tự deploy.
- Biến production nằm trong `frontend/.env.deploy.local` (không commit; tên biến ở `.env.example`). Đổi biến thì deploy lại.
- Máy mới: `cd frontend/worker && npm ci && npx cf auth login`.
- `http://` chuyển sang `https://` bằng một Redirect Rule của zone (`studyvault-https`, chỉ khớp tên miền này); HSTS nằm trong `public/_headers`. Netlify tự làm cả hai, Cloudflare thì không.
- Gắn tên miền khi đã có bản ghi `CNAME` khác: `cf deploy` báo lỗi 100117, phải xoá bản ghi đó trước.
- Đường dẫn không phải file do `worker/src/index.ts` trả `index.html` (200). Riêng file thiếu trong `/assets/` và `/pdfjs/` (chunk của bản cũ, hoặc bản mới chưa lan hết ngay sau khi deploy) trả 404 `no-store`: nếu trả `index.html` thì nó bị cache một năm dưới tên file JS, trang trắng. Chunk lazy bị thiếu thì app tự tải lại (`src/lib/offline/chunkReload.ts`).

**Quay về Netlify** khi Cloudflare có sự cố: bỏ `domains` khỏi `cloudflare.config.ts` rồi deploy (hoặc gỡ Custom Domain trong dashboard), sau đó trong DNS tạo lại `CNAME studyvault → studyvault-441.netlify.app`, chế độ **DNS only**. Bản trên Netlify là bản deploy cuối trước khi chuyển; cập nhật bằng `npx -y netlify-cli@latest deploy --prod --build --site 46bfd8fc-62cd-4b5f-993f-c935bfc3f526` (tốn 15 credit).

Header bảo mật: xem [10 §2](../baseline/10-security-and-privacy.md#2-header-và-csp). File băm (`/assets/*`) đặt `Cache-Control: public, max-age=31536000, immutable`; `index.html` không cache.

PWA (P6-20, D-40): `/sw.js`, `/registerSW.js`, `/manifest.webmanifest` đặt `Cache-Control: no-cache` (manifest kèm `Content-Type: application/manifest+json`) để bản deploy mới tới được người dùng; CSP không đổi. Người đang mở app thấy thẻ "Có bản mới" sau khi deploy (không tự tải lại giữa lúc làm bài). Biến build tuỳ chọn: `VITE_EMAIL_AUTH_ENABLED` (D-48, để trống tới khi xong checklist [§3.4](#34-email-smtp-và-đăng-nhập-qua-email-p6-06-d-48)), `VITE_SANDBOX_ORIGIN` (D-31).

### 2.1 Thẻ OG (P6-21, D-41)

- Mã: `worker/src/index.ts` (chỉ nối biến môi trường) + `src/lib/og/core.ts` (toàn bộ logic, không import gì, Vitest kiểm). `scripts/deploy.mjs` truyền địa chỉ và publishable key của Supabase cho Worker.
- Site Netlify dự phòng dùng `netlify/edge-functions/og.ts` với cùng logic. Khai báo ngay trong `og.ts` (`export const config = { path: '/s/*', onError: 'bypass' }`), không thêm khối `[[edge_functions]]` vào `netlify.toml`. `onError: 'bypass'`: hàm lỗi bất ngờ thì Netlify phục vụ trang như không có hàm (mặc định "fail" sẽ ra trang lỗi cho mọi người). Netlify tự bundle khi build, không có bước deploy riêng.
- Biến môi trường của site dự phòng: trong UI Netlify, `VITE_SUPABASE_URL` và `VITE_SUPABASE_PUBLISHABLE_KEY` phải có scope **Functions** ngoài **Builds** (Site configuration → Environment variables → sửa từng biến → Scopes), cho cả Production lẫn Deploy Preview. Thiếu biến thì hàm không làm gì: trang vẫn chạy, chỉ không có thẻ OG.
- Chỉ đọc prod bằng publishable key như khách, nên Deploy Preview dùng chung prod vẫn an toàn (D-19).
- Kiểm sau khi deploy: `curl -s -A "facebookexternalhit/1.1" https://<site>/s/<slug-public> | grep og:` (phải có `og:title` là tên không gian); cùng lệnh với slug `password` / `members` / `private` phải chỉ ra tên site. Rồi dán link vào [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) hoặc gửi thử qua Zalo. Không có `og:` nào: xem log Edge Function trong UI Netlify (dòng `[og] …`) và scope của biến.
- Đổi tên / mô tả / bìa không gian: thẻ xem trước cập nhật sau tối đa 5 phút (cache trong bộ nhớ của hàm), còn Facebook / Zalo tự cache lâu hơn (dùng Sharing Debugger → "Scrape again").
- Trình duyệt trong app Zalo (UA có `Zalo android/`, `Zalo iOS/`, `ZaloTheme/`, `ZaloLanguage/`) được coi là người dùng, đi thẳng. Sau deploy, xem log Netlify (Edge Functions) lúc gửi link qua Zalo: nếu bot xem trước của Zalo không có thẻ OG, kiểm UA thật của nó và sửa `CRAWLER_RE` / `IN_APP_BROWSER_RE` trong `src/lib/og/core.ts`.
- Ảnh mặc định `public/icons/og-default.png` (1200×630, PNG bảng màu ~62 KB; giữ dưới 200 KB vì WhatsApp bỏ ảnh quá ~300 KB, Vitest kiểm). Ảnh riêng cho cả site: `site_settings.og_image_path` (URL `https://`, đường dẫn bắt đầu bằng `/` trong site, hoặc đường dẫn trong khu `public` của R2).

## 3. Supabase

### 3.1 Cấu hình cần bật

Bản self-host không có trang cài đặt Auth: mọi thứ nằm trong `.env` và lớp phủ `supabase/selfhost/docker-compose.studyvault.yml`. Bảng đầy đủ ở `supabase/README.md` §3. Tóm tắt:

- Email bật, **Anonymous sign-ins bật**; **giữ bật** đăng ký mới (`DISABLE_SIGNUP=false`; tắt là hỏng cả đăng nhập ẩn danh lẫn đăng ký bằng mã mời; hàng rào là trigger, xem [04 §6.1](../baseline/04-access-control.md#61-đăng-ký-bằng-mã-mời-d-18)); **bật** xác nhận email (`ENABLE_EMAIL_AUTOCONFIRM=false`, D-48); mật khẩu ≥ 8; Captcha Turnstile bật.
- Gửi thư: Resend, bật từ 2026-12-22 (§3.4); từ 2026-12-25 đi qua HTTP API thay cho SMTP (D-72).
- `SITE_URL` = `https://studyvault.daongochuy.qzz.io` (tên miền frontend, D-25); `ADDITIONAL_REDIRECT_URLS` thêm `http://localhost:5173/**` và `https://studyvault-441.netlify.app/**`. **Không** thêm mẫu Deploy Preview (`deploy-preview-*`): repo frontend công khai, nếu site nối Git và build PR từ fork thì GoTrue sẽ chuyển token của link mời / đặt lại mật khẩu tới trang của người ngoài (chiếm tài khoản, kể cả admin). Bản `.env` trên VPS trước đây có mẫu này: gỡ trước khi bật SMTP (D-48). Nối Netlify với GitHub thì tắt build PR từ fork hoặc bắt duyệt.
- Extensions: `pgcrypto`, `pg_cron` (bật trong `001_init.sql`), `unaccent` (Phase 6).
- File: Cloudflare R2 dưới tiền tố `studyvault/` (D-28, [04 §5](../baseline/04-access-control.md#5-file-cloudflare-r2-d-28)). Không tạo bucket Supabase Storage. Khoá R2 nằm trong `.env` trên VPS (`STUDYVAULT_R2_*`) và trong secret của Worker `studyvault-files`; cách cài ở `supabase/README.md` §4.

### 3.2 Quy trình migration (D-17, D-27)

File SQL đánh số như shiftboard; Claude tự chạy lên prod qua SSH bằng `npm run db` (`scripts/db.mjs`, role `postgres`).

```
nhánh feat/... → viết supabase/migrations/NNN_ten.sql + test pgTAP
  → push: CI dựng Supabase local, áp mọi file theo thứ tự, chạy test:db + e2e
  → CI xanh → npm run db -- migrate (tự chạy backup.sh trên VPS, rồi chạy từng file còn chờ, mỗi file một transaction)
  → gen:types (nếu kiểu đổi thì commit) → cập nhật bảng file trong supabase/README.md
  → gộp PR → npm run deploy trong frontend/
```

- Chạy SQL **trước** khi gộp PR cần nó. Vì vậy migration phải **tương thích ngược** với frontend đang chạy: thêm cột trước, dùng cột sau; xoá cột ở migration sau, khi frontend đã thôi dùng.
- Deploy Preview dùng chung prod: thử giao diện thì thao tác trong một không gian `private` riêng.
- Đừng dùng `supabase db push` vào prod: bảng lịch sử migration của CLI sẽ lệch với `public.app_migrations`.
- PR có file SQL mới ghi rõ trong mô tả: đã chạy `NNN_ten.sql` lên prod chưa.
- Lệnh SQL phá dữ liệu (xoá / sửa hàng loạt, `drop`, `truncate`) phải hỏi chủ dự án trước, kể cả khi chạy qua `npm run db -- sql`.

### 3.3 Edge Functions

Mã nguồn trong repo ở `supabase/functions/<tên>/`. Deploy = chép thư mục vào `~/workspace/studyvault/supabase-project/volumes/functions/<tên>/` trên VPS (`scp -r`) rồi `sh run.sh restart functions`. Bí mật thêm: khai báo biến trong khối `functions.environment` của lớp phủ StudyVault, đặt giá trị trong `.env`, rồi `sh run.sh recreate functions`. Ghi lệnh vào `supabase/README.md` khi làm Phase 1.

### 3.4 Email (SMTP) và đăng nhập qua email (P6-06, D-48)

**Đã bật trên prod từ 2026-12-22** (Resend); phần dưới giữ lại để bật trên bản cài khác. Link trong thư (và liên kết "tự gửi" của `admin-users`) đã chuyển sang `token_hash` + màn xác nhận `/auth/confirm` (10 §4b, D-58): app hiện email đích ghi trên link, chỉ gọi `verifyOtp` khi người dùng bấm, sau đó so email với tài khoản vừa đăng nhập (lệch thì đăng xuất), không âm thầm thay phiên đang có, `detectSessionInUrl` luôn tắt. Hai công tắc: env `SMTP_CONFIGURED` của Edge Function (cho `admin-users` gửi thư) và cờ build `VITE_EMAIL_AUTH_ENABLED` của frontend (hiện link "Quên mật khẩu?", trang `/forgot-password`, nút "Mời qua email", màn "kiểm tra hộp thư"). Khi chưa bật, admin vẫn chỉ tạo tài khoản / đặt lại mật khẩu bằng tay như D-21.

Checklist bật (việc của chủ dự án, theo đúng thứ tự):

1. **SMTP cho GoTrue** trong `.env` của `~/workspace/studyvault/supabase-project`: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_ADMIN_EMAIL` (địa chỉ gửi, tên miền đã xác minh SPF / DKIM ở nhà cung cấp), `SMTP_SENDER_NAME=StudyVault`.
2. **Xác nhận email**: `ENABLE_EMAIL_AUTOCONFIRM=false` (= `GOTRUE_MAILER_AUTOCONFIRM=false`). Từ đây D-48 thay D-21.
3. **Danh sách chuyển hướng** (`ADDITIONAL_REDIRECT_URLS` → `GOTRUE_URI_ALLOW_LIST`): giữ các mục cũ, bảo đảm có `https://studyvault.daongochuy.qzz.io/welcome`, `https://studyvault.daongochuy.qzz.io/reset-password`; **gỡ mẫu `deploy-preview-*`** (10 §4b). Link trong thư giờ luôn về `{{ .SiteURL }}/auth/confirm` (`SITE_URL` phải là tên miền chính), allow list chỉ còn quyết định `{{ .RedirectTo }}` (tham số `next` của thư xác nhận đăng ký / magic link; app vẫn chỉ nhận đường dẫn cùng origin). Liên kết "tự gửi" của `admin-users` không qua allow list: gốc là `Origin` của admin chỉ khi nằm đúng trong `STUDYVAULT_ALLOWED_ORIGINS` (Deploy Preview về tên miền chính), nên đừng thêm origin không tin cậy vào biến đó.
4. **Mẫu thư tiếng Việt** (bắt buộc: mẫu mặc định của GoTrue dùng `{{ .ConfirmationURL }}`, link mở ra trang của app mà app không đọc token trên URL nên báo "Liên kết không dùng được"; thêm vào khối `auth.environment` của lớp phủ `docker-compose.studyvault.yml`): `GOTRUE_MAILER_TEMPLATES_INVITE` / `_CONFIRMATION` / `_RECOVERY` / `_MAGIC_LINK` = `https://studyvault.daongochuy.qzz.io/email-templates/{invite,confirmation,recovery,magic-link}.html`; tiêu đề `GOTRUE_MAILER_SUBJECTS_INVITE="Lời mời tham gia StudyVault"`, `_CONFIRMATION="Xác nhận email StudyVault"`, `_RECOVERY="StudyVault: đặt mật khẩu"`, `_MAGIC_LINK="Đăng nhập StudyVault"`. Thư mời dùng mẫu recovery (tài khoản đã có sẵn), mẫu tự đổi lời theo `.Data.sv_welcome`.
5. **Giới hạn**: `GOTRUE_RATE_LIMIT_EMAIL_SENT` (thư / giờ toàn server, ví dụ 30), `GOTRUE_SMTP_MAX_FREQUENCY` (khoảng cách giữa hai thư tới cùng địa chỉ, mặc định 60s), `GOTRUE_MAILER_OTP_EXP` (hạn liên kết, mặc định 3600s; các chuỗi giao diện ghi "1 giờ", đổi thì sửa `src/i18n/vi/emailAuth.ts`). Turnstile đã bật thì `/forgot-password` gửi token; `admin-users` gọi `resetPasswordForEmail` bằng service_role; theo mã GoTrue, header admin được bỏ qua captcha (**chưa kiểm trên prod**: probe ở bước 9, mời bằng "Gửi email" khi Turnstile đang bật; nếu hỏng, `invite` lùi về liên kết kèm `email_error: captcha_failed`).
6. `sh run.sh recreate auth`, xem `docker logs supabase-auth` không lỗi SMTP.
7. **Edge Function**: thêm `SMTP_CONFIGURED: ${SMTP_CONFIGURED}` (và nếu tên miền chính khác mặc định thì `STUDYVAULT_SITE_URL`: thư mời luôn trỏ về đây) vào `functions.environment` của lớp phủ, đặt `SMTP_CONFIGURED=true` trong `.env`, `sh run.sh recreate functions`. Kiểm: `admin-users` `{ "action": "capabilities" }` bằng JWT admin trả `{ "smtp": true }`.
8. **Frontend**: `VITE_EMAIL_AUTH_ENABLED=true` trong `frontend/.env.deploy.local`, deploy lại.
9. **Thử bằng hộp thư thật**: mời một email của mình qua `/admin/users` → "Mời qua email" → thư tới, link dạng `…/auth/confirm?token_hash=…&type=recovery&email=<email>%40…` (GoTrue render đủ `{{ .TokenHash }}` và `{{ .Email | urlquery }}`, `@` thành `%40`, không bị mã hoá hai lần thành `%2540`; thư xác nhận / magic link có `next=` khác rỗng, đã mã hoá, nếu GoTrue có `{{ .RedirectTo }}`; bản chép tay dưới nút giống hệt link của nút) → màn xác nhận hiện đúng email nhận thư, token đã rời thanh địa chỉ, chưa đăng nhập → bấm → `/welcome` → đặt mật khẩu → đăng xuất / đăng nhập lại; "Quên mật khẩu?" → thư → bấm xác nhận → `/reset-password`; mở link khi đang đăng nhập tài khoản khác phải hỏi "Đăng xuất và tiếp tục" / huỷ (huỷ giữ nguyên phiên); mở lại liên kết cũ, bấm → báo "Liên kết không dùng được"; sửa `email=` trên một link còn hạn thành email khác, bấm → báo liên kết không thuộc về email đó và không còn đăng nhập; "Lấy liên kết" ở `/admin/users` cũng ra `/auth/confirm?token_hash=…&type=recovery&email=…`. Thư vào mục Spam được chấp nhận (chủ dự án chốt 2026-12-22): tên miền gửi là tên miền con miễn phí của `qzz.io`, điểm uy tín thấp, không đáng tốn công làm ấm tên miền; dặn người nhận xem cả Spam.
10. Đổi D-48 sang ✅ và D-21 sang "Thay bởi D-48" trong `12-decisions.md`.

**Gửi qua HTTP API thay cho SMTP (D-72):** `STUDYVAULT_MAIL_HOOK=true` thì GoTrue giao thư cho Edge Function `send-email`, không dùng SMTP và mẫu ở bước 4 nữa (function mang bản sao của mẫu). Giới hạn ở bước 5 vẫn do GoTrue áp. Cách bật, quay lui: [backend README §3.1](https://github.com/daongochuy2516/StudyVault-backend/blob/main/supabase/README.md).

Tắt lại: bỏ `VITE_EMAIL_AUTH_ENABLED` (build lại), `SMTP_CONFIGURED=false`, `ENABLE_EMAIL_AUTOCONFIRM=true`. Tài khoản đã mời mà chưa đặt mật khẩu thì admin đặt mật khẩu tạm bằng "Đặt lại mật khẩu".

Local / CI: GoTrue local dùng mẫu thư mặc định (`{{ .ConfirmationURL }}` = `…/auth/v1/verify?token=<token_hash>&type=…`); e2e `email.spec.ts` đổi link đó thành đúng link `/auth/confirm?token_hash=…&type=…&email=<người nhận>` mà mẫu của StudyVault dựng (mẫu thật được kiểm bằng vitest `src/features/auth/emailTemplates.test.ts`). `local_smtp` (mailpit, cổng 54324) hứng mọi thư; `supabase/config.jsonc` đặt `edge_runtime.secrets.SMTP_CONFIGURED = "true"`, `rate_limit.email_sent = 100`, thêm `/welcome`, `/reset-password` vào `additional_redirect_urls`. `supabase start` **không** được `-x mailpit` (CI đã bỏ). E2E `tests/e2e/email.spec.ts` đọc API mailpit (`E2E_MAILPIT_URL`, mặc định `http://127.0.0.1:54324`); chạy qua tunnel thì mở thêm cổng 54324. Ca giao diện sau cờ chỉ chạy khi bản build có `VITE_EMAIL_AUTH_ENABLED=true`.

### 3.5 Chạy batch E: chấm thi phía server (023–025, D-51..D-57)

Hai bước (D-19: tương thích ngược với frontend đang chạy). Bước 1 = `023_exam_grading`, `024_quiz_paper_assets`, `025_fork_toggle`, Edge Function `files` mới và bản frontend batch E. Bước 2 = một migration riêng (số còn trống lúc gộp; giữ ngoài backend `main`, ở nhánh `step2-legacy-retire` hoặc chưa commit, tới ngay trước lần migrate của bước 2, vì `db.mjs migrate` chạy mọi file chờ trên `main`) bỏ hẳn đường đọc đáp án cũ.

**Bước 1: chuẩn bị**

1. Commit + push backend (023–025, test pgTAP, `functions/files` và test của nó, README) và chờ CI backend (node + pgTAP) xanh. Rồi commit + push frontend (CI e2e của frontend checkout backend `main`, nên backend phải lên trước). Chưa deploy.
2. Dò header IP trên prod (cần một không gian `public`: mở bằng khách rồi `select public.admin_status()->'views'` phải có `ip_seen_at`). Không có header IP thì mọi khách chung thùng `noip` (10 phiên / 24 giờ cho **mọi** khách cả trang, D-57): sửa edge-gw / Kong trước (cần chủ dự án duyệt).

**Bước 1: kiểm trước trên prod** (chỉ đọc, `npm run db -- sql`)

- Số quiz kín phải bằng 0: `select count(*) from public.quizzes where not ('practice' = any(coalesce(array(select jsonb_array_elements_text(settings->'modes')), array['practice','exam'])));`
- `select count(*) from public.quizzes where settings ? 'examAccountsOnly';` = 0.
- `select count(*) from public.item_files f join public.items i on i.id = f.item_id where i.type = 'quiz';` = 0.
- `select id from public.app_migrations order by id desc limit 1` = `022_lockdown`; `cron.job` đúng 5 job đã biết.

**Bước 1: chạy**

3. `cd backend && npm run db -- status`, rồi `npm run db -- migrate` (tự sao lưu; 023, 024, 025 mỗi file một transaction). Ghi lại file đã chạy và tên bản sao lưu.
4. **Deploy frontend ngay sau migrate**: SettingsTab mới luôn gửi `examAccountsOnly` (bản trước 023 từ chối); bản frontend cũ hỏng với quiz chỉ thi (prod chưa có). Đếm lại số quiz kín ngay sau migrate và sau deploy.
5. `cd frontend && npm run gen:types`, sửa fixture nếu cần, commit kiểu. Có thể đổi các lời gọi `callRpc` mới sang `rpc` có kiểu.
6. `cd backend && npm run functions:deploy -- files` (thêm tham số `exam`, tương thích ngược). Kiểm: function khởi động; khách `sign-download` một đường dẫn không đọc được → `{urls:{}}`; `health` với người không phải admin → forbidden.
7. `cd frontend && npx -y netlify-cli@latest deploy --prod --build --site 46bfd8fc-62cd-4b5f-993f-c935bfc3f526`, rồi thử nhanh.

**Bước 1: dò sau khi chạy**

- Khách `GET /rest/v1/questions?select=answer` và `?select=explanation_md` → 401 / 403 (42501); GraphQL `questions{answer}` → lỗi.
- Khách `select` trên `exam_sessions`, `exam_rate`, `question_asset_refs` → bị từ chối.
- Tương đương `000_smoke`: mọi bảng bật RLS, mọi hàm security definer có `search_path`, mọi view `security_invoker`.
- Quyền RPC mới: `get_quiz_content`, `start_exam`, `submit_exam`, `get_exam_review`, `check_embedded_answers`, `readable_exam_assets` → `anon` + `authenticated`; `my_revealed_answers`, `can_duplicate_space`, `remove_quiz_paper` → chỉ `authenticated`; hàm phụ không cấp cho ai.
- `get_quiz` vẫn chạy cho luồng học hiện tại (`answer` khác null trên quiz luyện tập `trac-nghiem-giua-ky`); `get_quiz_content(…, 'questions')` trả `answers_included = false`, `answer` null.
- `cron.job` có `studyvault-prune-exams` (`40 * * * *`, mỗi giờ: xoá phiên khách > 12 giờ, chủ dự án đã duyệt 2026-12-22). `pg_publication_tables` không chứa `questions`, `exam_sessions`, `exam_rate`, `question_asset_refs`.
- PostgREST prod bỏ qua `Prefer: tx=rollback` (không trả header `Preference-Applied`).
- Trên một quiz chỉ thi tạm (tạo rồi xoá hẳn): `start_exam` bằng khách → `forbidden` `accounts_only`; `start_exam` trên quiz chỉ luyện tập → `forbidden` `mode_not_allowed:exam`; `submit_exam` khi công tắc tắt → không có `ok`, `answer`, `explanation_md`; `files` `sign-download` ảnh chỉ ở lời giải trước khi nộp → không ký.

**Bước 1: sau đó**

8. Repo cha: commit tài liệu + ghim submodule; cập nhật HANDOFF; ghi chú phát hành: quiz "cả hai" mà công tắc tắt thì ngân hàng chỉ hiện câu hỏi (luyện tập vẫn cho xem đáp án).
9. Theo dõi bộ đếm `ops_touch('legacy.get_quiz.viewer')` (`ops_status`) hằng ngày.

**Bước 2** (≥ 48 giờ sau lần deploy Netlify của batch E **và** bộ đếm `legacy.get_quiz.viewer` đã thôi tăng: PwaUpdater đã làm mới các tab cũ)

- Đổi số file thành số còn trống tiếp theo (db.mjs từ chối file chờ có số nhỏ hơn file mới nhất đã chạy), gộp vào backend `main`, CI xanh, `npm run db -- migrate`.
- Nội dung: `get_quiz` cho người không sửa được luôn trả dạng không đáp án (bỏ `ops_touch`); `get_embedded_questions` luôn `answer` / `explanation_md` null; `export_quiz` chỉ người sửa được; `submit_attempt` mode `exam` → `forbidden` `exam_server_only` với mọi quiz (mọi bài thi qua `submit_exam`).
- Chạy e2e với `E2E_STEP2=1` (`tests/e2e/legacy-retire.spec.ts`: gọi thẳng REST như tab cũ; chỉ chạy trên stack đã có migration bước 2). CI frontend tự đặt `E2E_STEP2=1` khi backend `main` đã có `026_legacy_answer_retire.sql`. Bản PWA cũ còn cache sau bước này hỏng ở trang học quiz tới khi tải lại (PwaUpdater nhắc).
- Mốc: bước 1 lên prod 2026-12-22 ~02:00, nên sớm nhất 2026-12-24 ~02:00, xem lại `ops_status` ngay trước khi migrate. Bộ đếm bằng 0 trong vài giờ đầu chưa đủ: PWA đã cài mà chưa mở vẫn chạy bundle cũ tới khi người dùng nhận bản cập nhật (`registerType: 'prompt'`).
- Thực tế (2026-12-22): chạy sớm, khoảng 1 ngày sau bước 1, không đợi đủ 48 giờ. Lý do: bộ đếm `legacy.get_quiz.viewer` vẫn 0 lượt, site chưa có người học nào ngoài chủ dự án, prod chỉ có 1 quiz và không có quiz kín. Rủi ro còn lại: một PWA cũ chưa mở sẽ lỗi ở trang quiz cho tới khi tải lại. Lần sau, khi đã có người dùng thật, vẫn giữ mốc 48 giờ.
- File: `026_legacy_answer_retire.sql` (P6-33). Không xoá / sửa dữ liệu: lượt thi cũ trong `attempts` và dòng `ops_status` `legacy.get_quiz.viewer` giữ nguyên (bộ đếm thôi tăng vì `get_quiz` không còn ghi). Người sửa được giữ nguyên `get_quiz` / `export_quiz` / thi qua `submit_attempt`; câu nhúng không trả đáp án cho cả người sửa được (trình đọc chấm bằng `check_embedded_answers`, khung xem trước của trang soạn không gọi RPC này). Lượt thi cũ còn trong outbox của bản cũ nhận `forbidden` `exam_server_only` và bị bỏ (không kẹt hàng chờ).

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
| File (R2) | R2 bền sẵn (nhiều bản sao trong Cloudflare); không sao lưu theo lịch. Khi cần thì `rclone sync` tiền tố `studyvault/` ra ngoài | Khi cần | Tuỳ |
| Bản sao ngoài VPS | Nút **"Sao lưu lên R2"** ở `/admin/status` (chỉ admin, D-59): tối đa 1 phút sau, cron `supabase/selfhost/backup-r2.sh` chạy `backup.sh` rồi đẩy `studyvault/backups/studyvault-<stamp>.tar.enc` (tar của `db-*.dump` + `storage-*.tgz`, mã hoá AES-256) lên R2. Khoá `backup-r2.key` nằm cạnh script (root, 600) và một bản ở máy chủ dự án: mất khoá là không giải mã được | Khi bấm (5 phút một lần) | Không tự xoá trên R2; xoá tay bản cũ |
| Nội dung quan trọng | Nút "Xuất SVQF / SVLF" cho từng mục | Khi soạn xong một bộ lớn | Tuỳ |

Cài trên VPS (một lần): chép `backup-r2.sh` cạnh `backup.sh`, `sudo sh -c 'umask 077; openssl rand -base64 48 > ~ubuntu/workspace/studyvault/backup-r2.key'`, chép bản khoá về máy chủ dự án, thêm vào crontab của root `* * * * * PROJECT_DIR=… …/backup-r2.sh >> /var/log/studyvault-backup.log 2>&1`. `.env` cần `STUDYVAULT_R2_ENDPOINT`, `STUDYVAULT_R2_BUCKET`, `STUDYVAULT_R2_ACCESS_KEY_ID`, `STUDYVAULT_R2_SECRET_ACCESS_KEY`.

Giải mã bản trên R2: `openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass file:backup-r2.key -in studyvault-<stamp>.tar.enc | tar -x` → `db-<stamp>.dump` (`pg_restore`) và `storage-<stamp>.tgz`.

### 5.1 Khôi phục từ R2 (P6-35, D-67)

**Trên web:** `/admin/status` → "Khôi phục từ R2" → chọn bản → nhập mã 6 số gửi qua email. Máy chủ nhận trong khoảng 1 phút, web ngừng khoảng 10–30 giây. Chỉ admin có email trong `STUDYVAULT_RESTORE_ADMINS` thấy nút; sửa danh sách thì SSH vào VPS, sửa `.env`, rồi `docker compose up -d --no-deps functions`.

**Trên máy chủ** (máy mới, hoặc web hỏng; có root thì không cần OTP):

```bash
cd ~/workspace/studyvault
sudo ./restore-r2.sh --list
sudo ./restore-r2.sh --key studyvault/backups/studyvault-<stamp>.tar.enc   # hoặc --file <file>
```

Cần `.env` có `STUDYVAULT_R2_*`, khoá `backup-r2.key` cạnh script, và mọi dịch vụ Supabase đã chạy ít nhất một lần (Realtime tự tạo role của nó lúc đó).

| Bước | Chi tiết |
| --- | --- |
| Trước khi đụng dữ liệu | Tải, giải mã, kiểm cấu trúc bản dump; chạy `backup.sh` để lưu trạng thái hiện tại |
| Tráo | Dừng dịch vụ, đổi tên DB `postgres` → `postgres_before_restore`, dựng `postgres` mới, kiểm có admin hoạt động |
| Lỗi giữa chừng | Bỏ DB mới, đổi tên DB cũ về, bật lại dịch vụ. Máy tắt ngang thì lần cron sau tự làm việc này |
| Xong | DB cũ vẫn còn ở `postgres_before_restore` cho tới lần khôi phục sau |

Sau khi khôi phục:

- Bản cũ hơn migration mới nhất: chạy `npm run db -- status` rồi `npm run db -- migrate` trong `backend/`.
- Tài khoản, mật khẩu, phiên đăng nhập quay về thời điểm sao lưu.
- File trên R2 không quay lại theo: file đã xoá sau thời điểm sao lưu thì mục cũ trỏ tới file không còn.
- `.env` không nằm trong bản sao lưu: giữ một bản ở nơi khác.

Cài trên VPS (một lần): chép `restore-r2.sh` cạnh `backup-r2.sh`, đặt `STUDYVAULT_RESTORE_ADMINS`, thêm vào crontab của root `* * * * * PROJECT_DIR=… …/restore-r2.sh >> /var/log/studyvault-restore.log 2>&1`.

Đã thử 2026-12-23 trên một container Postgres trống cùng image với prod, bằng bản thật trên R2: khôi phục đủ; file hỏng và `kill -9` giữa lúc tráo đều quay về dữ liệu cũ.

## 6. Theo dõi

**Trang `/admin/status` (P6-23, D-47, chỉ admin)** gom các kiểm tra hằng ngày vào một chỗ, nút "Làm mới" chạy lại tất cả:

| Phần | Nguồn | Cảnh báo khi |
| --- | --- | --- |
| Máy chủ: giờ server, bản Postgres, bản web (commit + giờ build) | `admin_status()`; module ảo `virtual:sv-migrations` (vite.config.ts) | Đồng hồ server lệch máy người xem > 120 giây |
| Sao lưu và VPS: lần sao lưu gần nhất, kích thước file, ổ đĩa, container | `ops_status` key `backup`, do `supabase/selfhost/backup.sh` ghi sau mỗi lần sao lưu xong (bằng `supabase_admin` trong container DB) | Không có báo cáo; báo cáo cũ hơn 26 giờ; ổ đĩa ≥ 85%; có container unhealthy / khởi động lại / đã dừng |
| Dịch vụ: R2 (`files` action `health`: ListObjectsV2 tối đa 1 key dưới `studyvault/`), `admin-users` action `health` (Auth admin API, cờ SMTP), Worker sandbox | Edge Function (chỉ admin); sandbox chỉ là liên kết mở tay vì CSP `connect-src` không có origin sandbox | Lỗi / không trả lời |
| Migration: đã chạy vs bản web cần | `app_migrations` vs danh sách tên file đi kèm bản build (deploy từ repo cha có đủ `backend/` cạnh `frontend/` thì có danh sách) | Bản web cần file server chưa chạy |
| Cơ sở dữ liệu: dung lượng, 15 bảng lớn nhất, số dòng | `admin_status()` | — |
| Lịch chạy định kỳ: lần chạy gần nhất, số lần lỗi 7 ngày | `cron.job` + `cron.job_run_details` | Lần gần nhất lỗi / có lỗi trong 7 ngày |
| File và hàng đợi dọn R2 | `item_files` / `assets` (tổng byte), `storage_gc_queue` | Có file xoá thử ≥ `storage_gc_max_attempts()` lần vẫn lỗi |
| Bộ đếm đường cũ (batch E): `legacy.get_quiz.viewer` | `ops_touch` trong `get_quiz` (023; 026 bỏ, sau bước 2 đứng yên) | Còn tăng thì chưa chạy bước 2 (§3.5) |
| Thống kê lượt xem: lượt xem hôm nay, có nhận IP không | `ops_status` key `views.ip` / `views.no_ip` (record_view ghi tối đa 5 phút một lần) | Lượt xem gần nhất không có header IP (proxy không chuyển `cf-connecting-ip` / `x-forwarded-for` tới PostgREST): khi đó chỉ đếm lượt xem |

Cập nhật `backup.sh` trên VPS (cùng đợt chạy `021_ops_stats` + `022_lockdown` ở prod): chép `supabase/selfhost/backup.sh` lên `~/workspace/studyvault/backup.sh`, chạy tay một lần (`sudo PROJECT_DIR=… ./backup.sh`) rồi mở `/admin/status` kiểm phần Sao lưu. Bảng chưa có thì bước ghi báo cáo chỉ in cảnh báo, lần sao lưu vẫn xong.

Thống kê lượt xem không có cron bắt buộc để chạy: `record_view` tự tạo muối của ngày. Nhưng cam kết riêng tư (10-security-and-privacy.md §4) cần job dọn `studyvault-prune-views` (đề xuất 021b, chủ dự án duyệt; nằm trong `022_lockdown`: xoá muối khi hết ngày, mã băm > 2 ngày, số liệu > 400 ngày), nên chạy 021 và 022 cùng đợt. `backup.sh` bỏ dữ liệu `view_salts` / `view_seen` / `view_ip_day` khỏi bản sao lưu (`--exclude-table-data`).

- VPS: `df -h` (ổ đĩa), `docker compose ps` (dịch vụ healthy), `sh run.sh logs <dịch vụ>`; Studio cho số người dùng Auth, dung lượng bảng.
- Cloudflare: Workers → `studyvault-web` → Metrics / Logs (chỉ các lượt chạy mã, tức `/s/*`).
- Lỗi phía client: MVP chỉ `console.error` + toast. Cân nhắc Sentry gói miễn phí ở Phase 6 (ghi vào /help nếu dùng).
- Báo động đơn giản: GitHub Action theo lịch gọi `GET https://stvapi.daongochuy.qzz.io/auth/v1/health`, lỗi thì mở issue (phát hiện VPS / tunnel sập). Ổ đĩa > 80%: cron trên VPS ghi log (Phase 6).

## 7. Runbook

| Sự cố | Làm gì |
| --- | --- |
| API không trả lời | SSH vào VPS: `docker compose ps`, `sh run.sh logs api-gw`, `systemctl status cloudflared`; `sh run.sh restart` |
| Migration lỗi ở prod | Không sửa file cũ. Viết file sửa mới; nếu hỏng dữ liệu thì khôi phục từ bản sao lưu chạy ngay trước đó |
| Lộ publishable key | Không sao (vốn công khai); RLS là hàng rào |
| Lộ `service_role` / secret key | `sh utils/rotate-new-api-keys.sh --update-env` → `sh run.sh recreate`; publishable key đổi thì sửa `frontend/.env.deploy.local` rồi deploy lại; kiểm log |
| Quên mật khẩu admin duy nhất | Studio → Authentication → Users → đặt mật khẩu mới |
| Bị spam đăng ký | Cài đặt → tắt `signup_enabled`; thu hồi mã bị lộ; khoá các tài khoản lạ |
| Cài lại từ đầu (VPS hỏng, chuyển VPS) | Theo [playbook cài lại](reinstall-playbook.md) |
| Ổ đĩa VPS gần đầy | Tìm file lớn / mồ côi (job dọn), nén PDF, xoá bản nháp cũ, xoá bản sao lưu cũ, `docker image prune` |
