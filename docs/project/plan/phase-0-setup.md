# Phase 0 · Khởi tạo

**Mục tiêu:** có repo chạy được, CI, một bản Supabase prod (D-19, self-host theo D-24) và site Netlify tự deploy, để từ Phase 1 chỉ còn viết tính năng.

**Đầu vào:** baseline đã duyệt (ít nhất D-01…D-03, D-17, D-19). Câu hỏi mở đã trả lời hết.

## Task

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P0-01 | Tạo repo GitHub `StudyVault` | Đẩy thư mục `D:\webpj\StudyVault` hiện có (docs) lên. Bảo vệ nhánh `main` (bắt buộc PR + CI xanh) | ☑ Repo private `daongochuy2516/StudyVault` đã có code. Bảo vệ nhánh: GitHub Free không hỗ trợ cho repo private, bỏ qua |
| P0-02 | Khởi tạo Vite + React 19 + TS | `npm create vite@latest` (template react-ts) vào thư mục hiện có; `.nvmrc` = 22; tsconfig strict, `verbatimModuleSyntax`, `erasableSyntaxOnly` | ☑ |
| P0-03 | Tailwind 4 | `@tailwindcss/vite`; `src/index.css` có biến màu sáng/tối; script chống nháy theme trong `index.html` | ☑ |
| P0-04 | Thư viện nền | react-router 7 (không lên 8, D-22), @tanstack/react-query 5, @supabase/supabase-js 2, zod 4, lucide-react, date-fns 4 | ☑ |
| P0-05 | Công cụ chất lượng | oxlint, Prettier, Vitest (+ @testing-library/react), Playwright; script `npm run lint/test/test:e2e` | ☑ |
| P0-06 | Supabase CLI (chỉ cho CI và sinh kiểu) | `supabase init` để có `config.toml`; kiểm `supabase start` nhận file tên `001_init.sql` trong `supabase/migrations/` (nếu không nhận thì ghi vào D-17 và đổi cách đặt tên trước khi có file thứ hai). Máy dev không bắt buộc có Docker | ☑ CLI 3 tạo `config.jsonc` thay cho `config.toml`. CI đã xác nhận tên `001_init.sql` được nhận |
| P0-07 | Dựng Supabase | ~~Project cloud `studyvault`, region Singapore~~ → self-host trên VPS (D-24) theo `supabase/README.md` §1: Docker Compose, lớp phủ StudyVault, Cloudflare Tunnel `stvapi.daongochuy.qzz.io`, cron sao lưu. Ghi mật khẩu, publishable key vào trình quản lý mật khẩu | ◐ Đã chạy trên VPS (`~/workspace/studyvault/`), tunnel `stvapi` thông, cron sao lưu chạy hằng đêm. Còn: chủ dự án lưu mật khẩu và khoá (`sh run.sh secrets`) vào trình quản lý mật khẩu |
| P0-08 | Migration đầu tiên + pgTAP | `supabase/migrations/001_init.sql` (bật extension `pgcrypto`, `pg_cron`), chạy lên prod (`npm run db -- migrate`, D-27); `supabase/tests/000_smoke.test.sql`; script `test:db`, `gen:types` (qua SSH, D-24) | ☑ `001_init` chạy lên prod 2026-12-20 bằng `npm run db -- migrate` (D-27); `database.types.ts` sinh lại từ prod |
| P0-08b | `supabase/README.md` | Hướng dẫn cài từ đầu cho người sau (viết lại cho self-host theo D-24): dựng Supabase → chạy `migrations/NNN_*.sql` bằng `npm run db -- migrate` → cấu hình Auth (mục 3.1 của [deployment-and-ops](deployment-and-ops.md)) → deploy Edge Function → phong admin bằng SQL → biến môi trường Netlify. Bảng "file nào làm gì" cập nhật mỗi khi thêm migration | ☑ |
| P0-09 | Khung app | `lib/supabase.ts`, `QueryClientProvider`, router với `/`, `/login`, 404; `AppLayout` tối giản; `i18n/vi.ts` + `t()`; `ThemeProvider` | ☑ |
| P0-10 | Netlify | Nối repo; build `npm run build`, publish `dist`; `netlify.toml` (header bảo mật ở [10](../baseline/10-security-and-privacy.md), SPA redirect `/* /index.html 200`); biến môi trường (prod và Deploy Preview cùng trỏ một project) | ◐ Đã có `netlify.toml`; site `studyvault-441` chạy ở studyvault.daongochuy.qzz.io, biến môi trường đã đặt (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SANDBOX_ORIGIN`), deploy bằng `netlify deploy --prod --build`. Còn: chủ dự án nối repo GitHub trên Netlify (tắt build PR từ fork) |
| P0-11 | CI (GitHub Actions) | Trên PR: `npm ci` → `lint` → `build` → `test` → quét bí mật trong `dist/` bằng `npm run check:secrets` (tìm `sb_secret_` + chuỗi khoá và JWT có `role = service_role`; grep chữ thường sẽ báo nhầm vì supabase-js có sẵn chuỗi `sb_secret_`). `test:db` chạy với `supabase db start` trong CI | ☑ Cả 3 job xanh từ commit `5a4cbb8` |
| P0-12 | `CLAUDE.md` + README | CLAUDE.md: lệnh, kiến trúc tóm tắt, luật không được phá (từ [11](../baseline/11-conventions.md)), trỏ tới docs. README: giới thiệu, chạy local, deploy | ☑ |
| P0-13 | `.env.example`, `.gitignore` | `.env*` trừ example, `dist`, `supabase/.temp`, `playwright-report` | ☑ |

## Ghi chú khi làm

- `typescript` ghim `~6.0`, `react-router` ghim `^7` (D-22).
- Script chống nháy theme là file `public/theme-init.js`, không inline trong `index.html`, vì CSP `script-src 'self'` chặn script inline.
- Máy dev hiện không có Docker: `test:db` chỉ chạy trong CI.
- Mỗi migration tự ghi một dòng vào `public.app_migrations` để biết prod đã chạy tới file nào (bổ sung cho D-17).

## Definition of Done

- [ ] `npm run dev` mở trang khung có header, chuyển sáng/tối không nháy.
- [ ] `npm run build`, `lint`, `test`, `test:db` xanh ở máy và trên CI.
- [ ] Push lên `main` → Netlify deploy prod. Mở PR → có Deploy Preview.
- [ ] `src/lib/database.types.ts` sinh được từ bản prod.
- [ ] Người khác làm theo `supabase/README.md` dựng được DB giống hệt trên một VPS trống.
- [ ] Không có bí mật nào trong repo.

## Bàn giao

Repo GitHub, URL Netlify, project Supabase, `supabase/README.md`, CI chạy, `CLAUDE.md`.
