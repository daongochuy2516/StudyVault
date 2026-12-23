# 11 · Quy ước code

Rút từ `CLAUDE.md` của shiftboard (những luật đã chứng minh hữu ích), sửa cho hợp kiến trúc mới. Khi bắt đầu code, phần "Luật không được phá" sẽ chép sang `CLAUDE.md` của repo.

## 1. Lệnh

```bash
npm ci
npm run dev          # http://localhost:5173
npm run build        # tsc -b && vite build (kiểm tra kiểu)
npm run lint         # oxlint
npm run test         # vitest
npm run test:db      # supabase test db (pgTAP)
npm run test:e2e     # playwright (smoke)
npm run gen:types    # supabase gen types → src/lib/database.types.ts
```

Trước khi báo xong một việc: `build` + `lint` + `test` xanh; đụng tới SQL thì thêm `test:db`; đụng tới giao diện thì chạy app thật và thử ở 375px.

## 2. Luật không được phá

### Dữ liệu

- Component **không** import `supabase` client. Mọi truy vấn nằm trong `src/api/`, đọc qua `useQuery`, ghi qua `useMutation`, mutation tự invalidate key liên quan.
- Query key chỉ tạo từ `src/api/keys.ts`.
- Kiểu dữ liệu DB lấy từ `database.types.ts` (sinh tự động, không sửa tay). Kiểu dùng ở UI định nghĩa trong `src/api/*.ts` hoặc `src/formats/*.ts`, chuyển từ hàng DB bằng hàm `toXxx()`.
- Thao tác nhiều dòng phải nguyên vẹn → **một RPC**, không gọi nhiều lần từ client.
- Dữ liệu từ ngoài (dán, file, kết quả RPC dạng `jsonb`) → qua zod trước khi dùng.

### Bảo mật

- Luật nào cần chặn thật thì đặt ở database (RLS, trigger, check, RPC). Giao diện chỉ phản ánh.
- Bảng mới = RLS + policy + test pgTAP, cùng một PR.
- Hàm `security definer` luôn `set search_path = ''`, gọi bảng bằng tên đầy đủ, tự kiểm quyền ở dòng đầu.
- View luôn `security_invoker = true`.
- "Đã đăng nhập thật" = `is_account()`, không phải `auth.uid() is not null` (phiên ẩn danh cũng có `uid`).
- Markdown chỉ render qua component `Markdown` (đã cấu hình sanitize). Cấm `dangerouslySetInnerHTML` ngoài component đó.
- Chỉ publishable key trong biến `VITE_*`.

### Migration

- Migration là file đánh số `supabase/migrations/NNN_ten.sql` (D-17; tên chữ thường không dấu, không trùng số), Claude tự chạy lên prod bằng `npm run db -- migrate` (D-27). Không tự viết `begin` / `commit` trong file (migrate tự bọc transaction), không dùng `concurrently` trong migration. Không sửa file đã chạy, đổi gì cũng viết file mới. Viết để chạy lại được khi rẻ.
- Viết xong migration: CI xanh (pgTAP trên DB local) → `npm run db -- migrate` (tự sao lưu rồi chạy) → `gen:types` → `build` → cập nhật bảng file trong `supabase/README.md`.
- Ghi rõ trong PR: file `NNN_ten.sql` đã chạy lên prod chưa (`npm run db -- status`). Không dùng `supabase db push` vào prod. Lệnh SQL phá dữ liệu (xoá / sửa hàng loạt, `drop`, `truncate`) phải hỏi chủ dự án trước.

### Định dạng nội dung

- Schema zod trong `src/formats/` là nguồn sự thật của SVQF/SVLF. Đổi schema → cập nhật [07-content-formats.md](07-content-formats.md) và các mẫu prompt (`src/ai/templates/`) trong cùng PR. Test mẫu prompt sẽ đỏ nếu quên.

### Giao diện

- Mọi chuỗi người dùng thấy qua `t()`. Thêm khoá vào `vi` (nguồn của `TranslationKey`).
- Dark mode bằng biến CSS, không dùng `dark:`.
- Class Tailwind viết nguyên chuỗi, không ghép lúc chạy.
- Bộ lọc / tab / chế độ xem nằm trên URL, không giữ trong `useState`.
- Hộp thoại dùng `Modal`; select / checkbox / radio dùng component của dự án; tooltip dùng `data-tooltip`, không dùng `title`.
- Kết quả thao tác ghi báo qua `useNotify()`, không thêm dòng chữ xanh/đỏ trong form (lỗi nhập liệu từng ô thì vẫn hiện tại chỗ).
- Mốc mobile `sm` (640px). Dưới mốc vùng chạm ≥ 44px.
- Vùng cuộn dùng `ScrollArea` (thanh cuộn tự vẽ, D-61), không để `overflow-*-auto` trần với thanh cuộn gốc. Phần tử cố định chạm mép phải màn hình mang `data-scrollbar-avoid`.

### Thời gian

- Lưu thời điểm bằng `timestamptz`, hiển thị theo giờ máy người dùng qua date-fns.
- So sánh hạn (quyền mở khoá, chặn dồn) dùng `now()` của server, không dùng giờ client.

## 3. Phong cách

- TypeScript strict; không `any` (dùng `unknown` rồi thu hẹp bằng zod).
- Một component một file, tên PascalCase; hook bắt đầu bằng `use`; hàm thuần ở `lib/` hoặc `engine/` có test.
- Chú thích giải thích **vì sao**, không giải thích **cái gì**. Tiếng Việt hoặc tiếng Anh, theo file đang sửa.
- Prettier mặc định, `printWidth: 100`, nháy đơn.

## 4. Git

- Nhánh: `main` (deploy prod). Làm việc trên `feat/...`, `fix/...`, `docs/...`, PR vào `main`. Gộp xong thì `npm run deploy` trong `frontend/` (push không tự deploy, D-64).
- Commit message dạng [Conventional Commits](https://www.conventionalcommits.org/): `feat(quiz): ...`, `fix(access): ...`, `docs: ...`.
- PR nhỏ, một ý. PR có migration ghi rõ ở mô tả.
- Không commit `.env*`, `supabase/.temp/`, `dist/`.

## 5. Tài liệu

- Thay đổi hành vi người dùng thấy → cập nhật `/help` (nội dung trong `src/help/`) và README.
- Quyết định kiến trúc mới → thêm một dòng vào [12-decisions.md](12-decisions.md).
- Xong một task trong kế hoạch → tích vào file phase tương ứng.
