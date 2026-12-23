# StudyVault

Web học tập: không gian (bộ tài liệu) chứa mục quiz / bài học / PDF / HTML / link, phân quyền theo không gian (`public` · `password` · `members` · `private`), nhập nội dung bằng prompt mẫu dán vào Claude. SPA React + Supabase self-host trên VPS (D-24), frontend trên Cloudflare Workers (D-64). Kiến trúc theo mẫu dự án shiftboard (`E:\Thinkwork\shiftscheduler`).

## Cấu trúc repo: submodule

Repo này (StudyVault) chỉ giữ `docs/`, `CLAUDE.md`, `README.md`. Mã nằm trong hai git submodule, mỗi cái là một repo công khai riêng có CI riêng:

| Thư mục | Repo | Chứa |
| --- | --- | --- |
| `frontend/` | [StudyVault-frontend](https://github.com/daongochuy2516/StudyVault-frontend) | `src/`, `public/` (`_headers`: header bảo mật, cache), `worker/` (Worker `studyvault-web`), `tests/e2e`, `netlify/` + `netlify.toml` (site dự phòng), cấu hình Vite / TS / Playwright, `scripts/gen-types.mjs` |
| `backend/` | [StudyVault-backend](https://github.com/daongochuy2516/StudyVault-backend) | `supabase/` (migrations, tests, functions, selfhost, seed), `workers/`, `scripts/db.mjs`, `scripts/deploy-functions.mjs` |

- Clone: `git clone --recurse-submodules`; đã clone thì `git submodule update --init`.
- Sửa code: commit và push **trong submodule** trước (nhánh `main` của repo con), rồi ở repo cha `git add frontend backend` + commit để ghim commit mới. Đừng để submodule ở trạng thái detached HEAD khi commit: `git -C frontend switch main` trước khi sửa.
- `.env.local` nằm riêng trong `frontend/` (VITE_*, SUPABASE_SSH cho gen:types) và `backend/` (SUPABASE_SSH cho db / functions:deploy).
- CI frontend (e2e) checkout repo backend vào `./backend` để dựng Supabase local; CI backend checkout `src/test/fixtures` của frontend để so bộ mẫu chấm (`npm run check:parity`). Bộ mẫu chấm chung nằm ở `backend/supabase/tests/013_srs.test.sql` và bản sao `frontend/src/test/fixtures/{grade-parity,short-text-answers}.json`: sửa thì sửa cả hai.
- Trong tài liệu `docs/`, đường dẫn `src/…` tính từ `frontend/`, `supabase/…` tính từ `backend/`.

## Bàn giao giữa các phiên: `HANDOFF.md`

**Việc đầu tiên mỗi phiên: đọc `HANDOFF.md` ở thư mục gốc** (nếu có). File này chứa trạng thái hiện tại, việc đang dở, việc chủ dự án đang phải làm, bẫy đã gặp. Chủ dự án có thể hết hạn mức hoặc đổi tài khoản bất cứ lúc nào không báo trước, nên:

- Cập nhật `HANDOFF.md` **ngay sau mỗi bước có ý nghĩa** (xong task, chốt quyết định, gặp bẫy, đổi kế hoạch), không đợi cuối phiên.
- Ghi đè trạng thái cũ cho gọn; phải luôn đủ để một phiên mới không có lịch sử chat làm tiếp được.
- File nằm trong `.gitignore`, không commit.
- Viết **tiếng Anh, gọn** (chỉ AI đọc, tiết kiệm token). Đây là ngoại lệ duy nhất của luật "tài liệu viết tiếng Việt".

## Trạng thái

Phase 0 (khởi tạo) đã có khung app. Việc tiếp theo: [Phase 1](docs/project/plan/phase-1-foundation.md). Tiến độ từng task nằm trong file phase; trạng thái chi tiết trong `HANDOFF.md`.

## Lệnh

Trong `frontend/`:

```bash
npm ci
npm run dev          # http://localhost:5173
npm run build        # tsc -b && vite build (kiểm tra kiểu)
npm run lint         # oxlint
npm run format       # prettier --write (format:check trong CI)
npm test             # vitest (src/**/*.test.ts[x])
npm run test:e2e     # playwright, chạy trên bản build (vite preview :4173)
npm run deploy       # dựng rồi đưa lên Cloudflare (cần .env.deploy.local, cây git sạch); push KHÔNG tự deploy
npm run gen:types    # sinh src/lib/database.types.ts từ prod qua SSH vào VPS (SUPABASE_SSH trong frontend/.env.local)
```

Trong `backend/`:

```bash
npm ci
npm run db -- status # migration nào đã chạy ở prod; `migrate` = sao lưu rồi chạy file còn chờ; `sql "..."` / `sql -` (stdin) = chạy SQL
npm run functions:deploy  # chép Edge Functions lên VPS
npm test             # vitest: Edge Function admin-users (tests/functions), Worker sandbox
npm run test:db      # pgTAP, cần Supabase local: npx supabase db start (cần Docker; CI tự chạy)
npm run check:parity -- ../frontend  # bộ mẫu chấm 013_srs khớp bản sao ở frontend
npm run format:check
```

Trước khi báo xong: trong `frontend/` `build` + `lint` + `test` xanh; đụng SQL thì thêm test pgTAP trong `backend/` (chạy trong CI nếu máy không có Docker); đụng giao diện thì chạy app thật, thử ở 375px và cả hai theme.

## Kiến trúc tóm tắt

Đường dẫn trong bảng dưới tính từ submodule tương ứng (`src/…` trong `frontend/`, `supabase/…` trong `backend/`).

| Ở đâu | Cái gì |
| --- | --- |
| `src/api/` | **Mọi** truy vấn Supabase + `keys.ts` (query key) + `queryClient.ts` |
| `src/lib/` | `supabase.ts` (client duy nhất, `null` khi chưa có env), `env.ts` (zod), `text.ts`, `database.types.ts` (sinh tự động) |
| `src/theme/` | `theme.ts` (khớp với `public/theme-init.js`), `ThemeProvider`, `useTheme` |
| `src/i18n/` | `vi.ts` là nguồn của `TranslationKey`; `t(key, params)` |
| `src/features/*` | Trang theo tính năng; `src/components/` thành phần dùng chung |
| `supabase/migrations/` | `NNN_ten.sql`: Claude tự chạy lên prod bằng `npm run db -- migrate` trong `backend/` (D-27); file là bản tham chiếu để cài lại từ đầu ([backend/supabase/README.md](backend/supabase/README.md)) |
| `supabase/tests/` | pgTAP; `000_smoke` kiểm mọi bảng bật RLS, mọi hàm security definer có `search_path`, mọi view `security_invoker` |

Cây provider: `ThemeProvider → QueryClientProvider → RouterProvider` (AuthProvider thêm ở Phase 1). Thiết kế đầy đủ ở [docs/](docs/README.md).

## Đọc gì trước

| Việc | File |
| --- | --- |
| Tổng quan, phạm vi | [baseline/01-vision-and-scope.md](docs/project/baseline/01-vision-and-scope.md) |
| Đụng SQL, RLS, Storage | [baseline/04-access-control.md](docs/project/baseline/04-access-control.md), [baseline/06-data-model.md](docs/project/baseline/06-data-model.md) |
| Đụng nhập liệu, prompt | [baseline/07-content-formats.md](docs/project/baseline/07-content-formats.md), [baseline/08-ai-import-assistant.md](docs/project/baseline/08-ai-import-assistant.md) |
| Đụng giao diện | [baseline/09-ui-ux.md](docs/project/baseline/09-ui-ux.md) |
| Đang làm phase nào | [plan/00-roadmap.md](docs/project/plan/00-roadmap.md) và file phase tương ứng |
| Cài lại, chuyển VPS, khôi phục từ sao lưu | [plan/reinstall-playbook.md](docs/project/plan/reinstall-playbook.md) |

## Luật không được phá

Bản đầy đủ: [11-conventions.md](docs/project/baseline/11-conventions.md).

**Dữ liệu và bảo mật**

- Phân quyền chặn ở Postgres (RLS, `security definer` + `search_path = ''`, trigger). Giao diện chỉ phản ánh. Bảng mới = RLS + policy + test pgTAP trong cùng một thay đổi.
- "Đã đăng nhập thật" là `is_account()`, không phải `auth.uid() is not null` (phiên ẩn danh của khách mở khoá mật khẩu cũng có `uid`).
- Component không import `supabase`. Mọi truy vấn trong `src/api/`, đọc qua `useQuery`, ghi qua `useMutation`; query key chỉ từ `api/keys.ts`. Thao tác nhiều dòng = một RPC.
- Dữ liệu từ ngoài (dán, file, `jsonb` từ RPC) qua zod trước khi dùng.
- Chỉ publishable key trong biến `VITE_*`. `service_role` chỉ ở Edge Function.
- Đăng ký chỉ bằng mã mời, kiểm trong trigger `handle_new_user` (D-18). Không đọc vai trò từ `user_metadata`; đừng tắt "Allow new users to sign up" (hỏng đăng nhập ẩn danh).

**Migration và thao tác DB** (D-17, D-19, D-27)

- File `backend/supabase/migrations/NNN_ten.sql`. Claude **tự chạy** lên bản prod duy nhất bằng `npm run db -- migrate` trong `backend/` (tự sao lưu trước, mỗi file một transaction) khi CI pgTAP của repo backend đã xanh, rồi `npm run gen:types` trong `frontend/`. Báo lại đã chạy file nào. File trong repo là bản tham chiếu để cài lại từ đầu.
- Thao tác dữ liệu (phong admin, sửa dòng) cũng qua `npm run db -- sql` (trong `backend/`). Lệnh phá dữ liệu (xoá / sửa hàng loạt, `drop`, `truncate`) phải hỏi chủ dự án trước.
- Không sửa file đã chạy. Cuối file luôn `insert into public.app_migrations (id) values ('NNN_ten') on conflict (id) do nothing;`. Thêm dòng vào bảng file trong `backend/supabase/README.md`.
- Tương thích ngược với frontend đang chạy. Không dùng `supabase db push` vào prod.

**Giao diện**

- Mọi chuỗi qua `t()`, thêm khoá vào `frontend/src/i18n/vi.ts`.
- Màu dùng token (`bg-surface`, `text-muted`, `bg-accent`…) định nghĩa trong `frontend/src/index.css`. Không dùng tiền tố `dark:`. Class Tailwind viết nguyên chuỗi.
- Không có script inline trong `frontend/index.html` (CSP chặn); script chạy trước React đặt trong `frontend/public/`.
- Bộ lọc / tab nằm trên URL. Tooltip dùng `data-tooltip`, không dùng `title`. Dưới 640px vùng chạm ≥ 44px.
- Vùng cuộn dùng `ScrollArea` (thanh cuộn tự vẽ, D-61); phần tử cố định chạm mép phải mang `data-scrollbar-avoid`.
- Import router từ `react-router` (v7), không dùng `react-router-dom`.

**Tài liệu**

- Đổi định dạng SVQF / SVLF → tăng `version`, sửa `07-content-formats.md` và mẫu prompt cùng lúc.
- Quyết định kiến trúc mới → thêm dòng `D-xx` vào [12-decisions.md](docs/project/baseline/12-decisions.md), không xoá dòng cũ.
- Xong task → tích `☑` trong file phase.
- Tài liệu viết tiếng Việt có dấu (trừ `HANDOFF.md`: tiếng Anh).
