# StudyVault

Web học tập cá nhân: tạo quiz, bài học, đăng PDF / trang HTML, phân quyền theo từng bộ tài liệu (công khai · mật khẩu · tài khoản · riêng tư), và **nhập nội dung bằng AI** qua prompt mẫu dán vào AI.

Stack: React 19 + Vite + TypeScript + Tailwind 4 · TanStack Query · Supabase self-host (Postgres + RLS, Auth, Storage, Edge Functions) · frontend trên Cloudflare Workers.

## Cấu trúc

Repo này giữ tài liệu thiết kế và luật dự án. Mã nằm trong hai git submodule:

| Thư mục | Repo | Là gì |
| --- | --- | --- |
| `frontend/` | [StudyVault-frontend](https://github.com/daongochuy2516/StudyVault-frontend) | SPA React, test Vitest + Playwright, Worker phục vụ trang |
| `backend/` | [StudyVault-backend](https://github.com/daongochuy2516/StudyVault-backend) | Supabase self-host: migration, pgTAP, Edge Functions, lớp phủ Docker Compose; Worker Cloudflare |
| `docs/` | (repo này) | Baseline thiết kế và kế hoạch theo phase |

## Lấy mã

```bash
git clone --recurse-submodules https://github.com/daongochuy2516/StudyVault.git
# đã clone mà chưa có submodule:
git submodule update --init
```

Sửa code thì commit và push trong submodule trước, rồi ở repo này `git add frontend backend` và commit để ghim phiên bản mới.

## Chạy local

Cần Node 22 trở lên.

```bash
cd frontend
npm ci
cp .env.example .env.local   # điền VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY
npm run dev                  # http://localhost:5173
```

Lệnh chi tiết: [frontend/README.md](frontend/README.md), [backend/README.md](backend/README.md).

## Cài database

Làm theo [`backend/supabase/README.md`](backend/supabase/README.md): dựng Supabase self-host, chạy các file `supabase/migrations/NNN_*.sql` bằng `npm run db -- migrate` (trong `backend/`), cấu hình Auth.

Chuyển sang máy khác hoặc dựng lại từ bản sao lưu: [playbook cài lại](docs/project/plan/reinstall-playbook.md).

## Deploy

Trong `frontend/`: `npm run deploy` dựng bản production rồi đưa lên Cloudflare (Worker `studyvault-web`). Push lên GitHub chỉ chạy CI, không tự deploy. Chi tiết và cách quay về Netlify: [deployment-and-ops.md §2](docs/project/plan/deployment-and-ops.md#2-frontend-trên-cloudflare-workers).

## Tài liệu

- [Baseline](docs/project/baseline/00-index.md): sản phẩm, phân quyền, kiến trúc, dữ liệu, định dạng nội dung, trợ lý AI, giao diện, bảo mật, quy ước.
- [Kế hoạch](docs/project/plan/00-roadmap.md): roadmap, Phase 0 → 7, test, triển khai, chuyển nội dung cũ, rủi ro, backlog.
