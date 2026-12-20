# Chiến lược test

Shiftboard không có test tự động, chỉ dựa vào `build` + `lint` + chạy tay. StudyVault có **phân quyền là cốt lõi**, nên phải có test tự động cho quyền ngay từ Phase 0 (D-13).

## 1. Các tầng

| Tầng | Công cụ | Phủ cái gì | Chạy khi |
| --- | --- | --- | --- |
| Kiểu | `tsc -b` (trong `npm run build`) | Lệch kiểu với DB (`database.types.ts`), với schema zod | Mỗi PR |
| Lint | oxlint | Lỗi thường gặp, hook React | Mỗi PR |
| Đơn vị | Vitest | `formats/*` (SVQF, SVLF, legacy, extractJson), `engine/*`, `lib/text.ts`, `ai/templates/*`, `buildFixPrompt` | Mỗi PR |
| Database | pgTAP (`supabase test db`) | **RLS toàn bộ ma trận quyền**, RPC, trigger, ràng buộc | Mỗi PR (CI chạy `supabase start`, tự áp `supabase/migrations/NNN_*.sql` theo thứ tự, giống thứ tự `npm run db -- migrate` chạy ở prod) |
| Component | Vitest + Testing Library | Thành phần có logic: trình soạn câu, bảng kiểm tra của wizard, trang khoá | Mỗi PR |
| E2E smoke | Playwright (Chromium, viewport 375 và 1280) | Các luồng chính, trên Supabase local + `vite preview` trong CI | Mỗi PR vào `main` |
| Tay | Checklist | Cảm giác trên điện thoại thật, AI thật | Cuối mỗi phase |

## 2. pgTAP cho phân quyền

### 2.1 Cách giả lập danh tính

```sql
-- supabase/tests/helpers.sql
create or replace function tests.as_visitor() returns void language sql as $$
  set local role anon; select set_config('request.jwt.claims', '{}', true);
$$;
create or replace function tests.as_user(p_uid uuid, p_anonymous boolean default false) returns void language sql as $$
  set local role authenticated;
  select set_config('request.jwt.claims',
    json_build_object('sub', p_uid, 'role', 'authenticated', 'is_anonymous', p_anonymous)::text, true);
$$;
```

(Có thể dùng gói `supabase-test-helpers` của cộng đồng nếu tiện hơn.)

### 2.2 Dữ liệu cố định

`supabase/tests/fixtures.sql` tạo:
- Người dùng: `admin`, `member`, `member_disabled`, `anon_unlocked`, `anon_expired`, `anon_old_version`, `anon_fresh`.
- Mã mời: còn hiệu lực, hết hạn, hết lượt, đã thu hồi; thêm trường hợp `signup_enabled = false`.
- Không gian: một không gian cho mỗi mức (`public`, `password`, `password_no_skip`, `members`, `private`) × (`published`, `draft`); mỗi không gian có một mục xuất bản + một mục nháp, một quiz 3 câu, một file trong `content`.
- Quyền mở khoá: còn hạn / hết hạn / phiên bản cũ.

### 2.3 Sinh test từ ma trận

Ma trận ở [04 §4](../baseline/04-access-control.md#4-ma-trận-quyền) được viết thành một bảng kỳ vọng trong SQL (danh tính × không gian × bảng → số dòng thấy được). Một hàm lặp qua bảng và gọi `results_eq` cho từng ô. Thêm mức truy cập mới = thêm dòng vào bảng kỳ vọng.

### 2.4 Phải có

- Mọi bảng `public` bật RLS.
- `space_secrets`, `unlock_attempts` không đọc được bằng `anon` và `authenticated`.
- Mọi hàm `security definer` có `search_path` rỗng (truy vấn `pg_proc.proconfig`).
- Không có view thiếu `security_invoker`.
- RPC đọc nội dung (`get_quiz`, `export_quiz`, …) trả lỗi/rỗng khi không có quyền.
- Đăng ký: insert vào `auth.users` không có mã / mã sai / mã hết lượt thì lỗi và không sinh `profiles`; mã hợp lệ thì tăng `used_count` đúng 1; `raw_user_meta_data` ghi `role = 'admin'` vẫn ra `member`; có `app_metadata.provisioned_by = 'admin'` thì qua không cần mã; ẩn danh thì không sinh `profiles`.
- Hai người dùng cùng lúc mã còn 1 lượt: chỉ một người thành công.
- Tiến độ (Phase 5): thành viên chỉ thấy của mình, admin thấy của mọi người.

## 3. Vitest: bộ dữ liệu cố định

- `tests/fixtures/trietgk1-data.js`: bản sao `data.js` thật (1149 câu).
- `tests/fixtures/svqf/`: các file SVQF hợp lệ / lỗi cố ý, mỗi lỗi `E_*` và cảnh báo `W_*` một file.
- `tests/fixtures/paste/`: văn bản dán "bẩn" như Claude trả về thật (có lời dẫn, nhiều khối, dấu phẩy thừa, NFD).
- `tests/fixtures/xss/`: payload XSS cho Markdown sanitize.

## 4. Playwright smoke

| Kịch bản | Phase |
| --- | --- |
| Khách mở không gian public, vào mục link | 1 |
| Đăng ký bằng link mời → vào được không gian `members`; dùng lại mã đã hết lượt bị báo lỗi | 1 |
| Khách nhập sai rồi đúng mật khẩu, vào được; tải lại vẫn vào được | 1 |
| Thành viên đăng nhập, xem không gian `members`, đăng xuất bị khoá lại | 1 |
| Admin tạo không gian + mục, xuất bản | 1 |
| Luyện tập 5 câu; thi thử hết giờ; làm lại câu sai; Ctrl K | 2 |
| Wizard: dán SVQF mẫu có 1 lỗi → sửa tại chỗ → lưu → làm thử | 3 |
| Đọc bài học, mục lục; mở PDF, sang trang; mở mục HTML | 4 |

Chạy trong CI trên Supabase local (`supabase start` + `supabase/seed.sql`) và bản build `vite preview`. Không chạy e2e vào prod (D-19). Sau mỗi lần deploy prod, kiểm tay nhanh: mở trang chủ, mở một không gian mật khẩu, làm 1 câu quiz.

## 5. Kiểm tay cuối phase

- iPhone Safari + Android Chrome thật: mọi luồng của phase ở chế độ sáng và tối.
- Mạng chậm (DevTools "Slow 4G"): trạng thái đang tải, không có màn hình trắng.
- Bàn phím: đi hết luồng không cần chuột.
- Phase có AI: chạy mẫu prompt với Claude thật, ghi `ai-template-log.md`.
