# 10 · Bảo mật và quyền riêng tư

Phân quyền chi tiết ở [04-access-control.md](04-access-control.md). File này gom các rủi ro còn lại và cách xử lý.

## 1. Mô hình đe doạ

| # | Mối đe doạ | Khả năng | Ảnh hưởng | Biện pháp |
| --- | --- | --- | --- | --- |
| T1 | Người không có quyền đọc nội dung `password` / `members` / `private` qua API | Trung bình | Cao | RLS trên mọi bảng nội dung + Storage; pgTAP cho cả ma trận; không có view thiếu `security_invoker` |
| T2 | Dò mật khẩu không gian | Trung bình | Trung bình | bcrypt, giới hạn 10 lần / 15 phút, Turnstile khi tạo phiên ẩn danh |
| T3 | Lộ `service_role` | Thấp | Rất cao | Chỉ nằm trong Edge Function; CI quét chuỗi `service_role` / `sb_secret_` trong `dist/` và repo |
| T4 | XSS qua nội dung Markdown / câu hỏi / file nhập | Trung bình | Cao | rehype-sanitize, không `dangerouslySetInnerHTML` với dữ liệu chưa lọc, CSP chặt |
| T5 | Trang HTML upload chạy script đọc phiên | Trung bình | Cao | iframe `sandbox` **không** `allow-same-origin`, dùng `srcdoc`, không phục vụ HTML từ cùng origin |
| T6 | Thành viên tự nâng mình thành admin | Thấp | Rất cao | Trigger chặn đổi `role` / `disabled`; admin chỉ phong bằng SQL |
| T7 | Upload file độc / quá lớn | Thấp | Trung bình | Giới hạn MIME + kích thước ở bucket; chỉ admin upload |
| T8 | Người học xem đáp án trước khi thi thử | Cao | Thấp | **Chấp nhận** (D-07): công cụ tự học, không phải phòng thi |
| T9 | Nội dung có bản quyền bị đưa lên `public` | Trung bình | Trung bình | Admin chịu trách nhiệm; khuyên dùng `password` / `members` cho tài liệu của trường; trang /help nhắc |
| T10 | Spam tạo phiên ẩn danh, phình bảng `auth.users` | Thấp | Thấp | Turnstile, giới hạn tốc độ của Supabase, job dọn phiên ẩn danh cũ |
| T11 | Mất dữ liệu (xoá nhầm, project bị dừng) | Trung bình | Cao | Xoá mềm (Phase 6), xuất SVQF định kỳ, sao lưu `pg_dump` (xem [deployment](../plan/deployment-and-ops.md)) |
| T12 | Người lạ tự đăng ký (gọi thẳng API `signUp`, dò mã, mã bị lộ) | Trung bình | Trung bình | Trigger `handle_new_user` kiểm mã trong Postgres; mã 60 bit ngẫu nhiên; Turnstile; số lượt + hạn dùng; thu hồi mã; công tắc `signup_enabled`; không đọc vai trò từ `user_metadata` |

## 2. Header và CSP (Netlify)

Đặt trong `netlify.toml`:

```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    X-Frame-Options = "DENY"
    Permissions-Policy = "camera=(), microphone=(), geolocation=()"
    Content-Security-Policy = """
      default-src 'self';
      script-src 'self' https://challenges.cloudflare.com;
      style-src 'self' 'unsafe-inline';
      img-src 'self' data: blob: https://stvapi.daongochuy.qzz.io;
      font-src 'self' data:;
      connect-src 'self' https://stvapi.daongochuy.qzz.io wss://stvapi.daongochuy.qzz.io;
      frame-src 'self' https://challenges.cloudflare.com blob:;
      worker-src 'self' blob:;
      object-src 'none'; base-uri 'self'; form-action 'self'
    """
```

- `img-src` / `connect-src` ghi đúng tên miền API của Supabase self-host (D-24). Đổi tên miền thì sửa cả hai.
- `style-src 'unsafe-inline'` cần cho KaTeX / Mermaid. Chấp nhận.
- iframe của mục `html` nạp bằng `srcdoc` hoặc `blob:` đều **thừa hưởng CSP của trang cha**, nên trang cũ có script inline sẽ bị chặn. Không nới CSP của app để chiều trang cũ. Thay vào đó, iframe trỏ tới một **origin riêng** (site Netlify thứ hai, chỉ có trang loader, CSP riêng cho phép inline), vẫn `sandbox` không `allow-same-origin`. Thử ở P4-17 (rủi ro R-05 trong [risks](../plan/risks.md)).
- Sửa CSP thì chạy lại smoke e2e (KaTeX, Mermaid, pdf.js worker, Turnstile, iframe HTML).

## 3. Bí mật và cấu hình

- `.env*` (trừ `.env.example`) nằm trong `.gitignore` ngay từ commit đầu.
- Biến `VITE_*` coi như công khai.
- Khoá Claude API (Phase 7) đặt bằng `supabase secrets set ANTHROPIC_API_KEY=...`, không bao giờ trong repo hay Netlify.
- Supabase Auth (self-host: biến trong `.env` / lớp phủ, xem `supabase/README.md` §3): **giữ bật** đăng ký mới (`DISABLE_SIGNUP=false`; cần cho đăng nhập ẩn danh và đăng ký bằng mã mời; trigger mới là hàng rào, D-18); tắt xác nhận email ở MVP (D-21); mật khẩu tối thiểu 8 ký tự; bật Turnstile. Postgres không lộ ra Internet (chỉ `127.0.0.1` + đường hầm SSH, D-24). Studio chỉ vào qua Cloudflare Access (`stvstudio`, JWT kiểm ở cả cloudflared lẫn edge-gw) hoặc đường hầm SSH + basic auth (D-26). cloudflared không bao giờ trỏ vào `127.0.0.1:8000`.

## 4. Quyền riêng tư

Dữ liệu cá nhân lưu:

| Dữ liệu | Ở đâu | Ai xem |
| --- | --- | --- |
| Email, tên hiển thị | `auth.users`, `profiles` | Chính người đó, admin |
| Phiên ẩn danh (không có thông tin cá nhân) | `auth.users` | Admin (qua Studio) |
| Lịch sử mở khoá | `space_grants`, `unlock_attempts` | Admin |
| Mã mời đã dùng | `invite_redemptions` | Admin |
| Lượt làm bài, câu sai, tiến độ đọc (Phase 5) | `attempts`, `question_stats`, `lesson_progress` | Chính người đó **và admin, theo từng người** (D-20). Ghi rõ trên trang đăng ký, `/me` và /help |
| Tiến độ của khách | `localStorage` trình duyệt của họ | Chỉ họ |

- Không dùng analytics bên thứ ba ở MVP. Nếu thêm (Phase 6): công cụ không cookie (Netlify Analytics hoặc Plausible), ghi vào /help.
- Xoá tài khoản xoá luôn `profiles`, `attempts`, `question_stats`, `lesson_progress` (cascade).
- Trang /help có mục "Dữ liệu của bạn": lưu gì, ở đâu, xoá thế nào.

## 5. Checklist trước khi lên production

- [ ] Mọi bảng `public.*` bật RLS (truy vấn `pg_tables` + `relrowsecurity` trong pgTAP)
- [ ] pgTAP ma trận quyền: xanh
- [ ] Supabase Security Advisor: không còn cảnh báo mức ERROR
- [ ] Không có `service_role` trong `dist/` (CI)
- [ ] CSP bật, smoke e2e xanh
- [ ] Turnstile bật cho đăng nhập ẩn danh
- [ ] Đăng ký công khai tắt
- [ ] Admin đầu tiên đã phong, đã đổi mật khẩu mạnh, đã bật MFA nếu được
- [ ] Đã thử khôi phục từ bản sao lưu một lần
