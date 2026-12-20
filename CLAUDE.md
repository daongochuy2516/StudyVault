# StudyVault

Web học tập: không gian (bộ tài liệu) chứa mục quiz / bài học / PDF / HTML / link, phân quyền theo không gian (`public` · `password` · `members` · `private`), nhập nội dung bằng prompt mẫu dán vào Claude. SPA React + Supabase self-host trên VPS (D-24), deploy Netlify. Kiến trúc theo mẫu dự án shiftboard (`E:\Thinkwork\shiftscheduler`).

## Bàn giao giữa các phiên: `HANDOFF.md`

**Việc đầu tiên mỗi phiên: đọc `HANDOFF.md` ở thư mục gốc** (nếu có). File này chứa trạng thái hiện tại, việc đang dở, việc chủ dự án đang phải làm, bẫy đã gặp. Chủ dự án có thể hết hạn mức hoặc đổi tài khoản bất cứ lúc nào không báo trước, nên:

- Cập nhật `HANDOFF.md` **ngay sau mỗi bước có ý nghĩa** (xong task, chốt quyết định, gặp bẫy, đổi kế hoạch), không đợi cuối phiên.
- Ghi đè trạng thái cũ cho gọn; phải luôn đủ để một phiên mới không có lịch sử chat làm tiếp được.
- File nằm trong `.gitignore`, không commit.
- Viết **tiếng Anh, gọn** (chỉ AI đọc, tiết kiệm token). Đây là ngoại lệ duy nhất của luật "tài liệu viết tiếng Việt".

## Trạng thái

Phase 0 (khởi tạo) đã có khung app. Việc tiếp theo: [Phase 1](docs/project/plan/phase-1-foundation.md). Tiến độ từng task nằm trong file phase; trạng thái chi tiết trong `HANDOFF.md`.

## Lệnh

```bash
npm ci
npm run dev          # http://localhost:5173
npm run build        # tsc -b && vite build (kiểm tra kiểu)
npm run lint         # oxlint
npm run format       # prettier --write (format:check trong CI)
npm test             # vitest (src/**/*.test.ts[x])
npm run test:e2e     # playwright, chạy trên bản build (vite preview :4173)
npm run test:db      # pgTAP, cần Supabase local: npx supabase db start (cần Docker; CI tự chạy)
npm run gen:types    # sinh src/lib/database.types.ts từ prod qua SSH vào VPS (SUPABASE_SSH trong .env.local)
npm run db -- status # migration nào đã chạy ở prod; `migrate` = sao lưu rồi chạy file còn chờ; `sql "..."` / `sql -` (stdin) = chạy SQL
```

Trước khi báo xong: `build` + `lint` + `test` xanh; đụng SQL thì thêm test pgTAP (chạy trong CI nếu máy không có Docker); đụng giao diện thì chạy app thật, thử ở 375px và cả hai theme.

## Kiến trúc tóm tắt

| Ở đâu | Cái gì |
| --- | --- |
| `src/api/` | **Mọi** truy vấn Supabase + `keys.ts` (query key) + `queryClient.ts` |
| `src/lib/` | `supabase.ts` (client duy nhất, `null` khi chưa có env), `env.ts` (zod), `text.ts`, `database.types.ts` (sinh tự động) |
| `src/theme/` | `theme.ts` (khớp với `public/theme-init.js`), `ThemeProvider`, `useTheme` |
| `src/i18n/` | `vi.ts` là nguồn của `TranslationKey`; `t(key, params)` |
| `src/features/*` | Trang theo tính năng; `src/components/` thành phần dùng chung |
| `supabase/migrations/` | `NNN_ten.sql`: Claude tự chạy lên prod bằng `npm run db -- migrate` (D-27); file là bản tham chiếu để cài lại từ đầu ([supabase/README.md](supabase/README.md)) |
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

- File `supabase/migrations/NNN_ten.sql`. Claude **tự chạy** lên bản prod duy nhất bằng `npm run db -- migrate` (tự sao lưu trước, mỗi file một transaction) khi CI pgTAP đã xanh, rồi `npm run gen:types`. Báo lại đã chạy file nào. File trong repo là bản tham chiếu để cài lại từ đầu.
- Thao tác dữ liệu (phong admin, sửa dòng) cũng qua `npm run db -- sql`. Lệnh phá dữ liệu (xoá / sửa hàng loạt, `drop`, `truncate`) phải hỏi chủ dự án trước.
- Không sửa file đã chạy. Cuối file luôn `insert into public.app_migrations (id) values ('NNN_ten') on conflict (id) do nothing;`. Thêm dòng vào bảng file trong `supabase/README.md`.
- Tương thích ngược với frontend đang chạy (Deploy Preview cũng dùng prod). Không dùng `supabase db push` vào prod.

**Giao diện**

- Mọi chuỗi qua `t()`, thêm khoá vào `src/i18n/vi.ts`.
- Màu dùng token (`bg-surface`, `text-muted`, `bg-accent`…) định nghĩa trong `src/index.css`. Không dùng tiền tố `dark:`. Class Tailwind viết nguyên chuỗi.
- Không có script inline trong `index.html` (CSP chặn); script chạy trước React đặt trong `public/`.
- Bộ lọc / tab nằm trên URL. Tooltip dùng `data-tooltip`, không dùng `title`. Dưới 640px vùng chạm ≥ 44px.
- Import router từ `react-router` (v7), không dùng `react-router-dom`.

**Tài liệu**

- Đổi định dạng SVQF / SVLF → tăng `version`, sửa `07-content-formats.md` và mẫu prompt cùng lúc.
- Quyết định kiến trúc mới → thêm dòng `D-xx` vào [12-decisions.md](docs/project/baseline/12-decisions.md), không xoá dòng cũ.
- Xong task → tích `☑` trong file phase.
- Tài liệu viết tiếng Việt có dấu (trừ `HANDOFF.md`: tiếng Anh).
