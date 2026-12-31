# 10 · Bảo mật và quyền riêng tư

Phân quyền chi tiết ở [04-access-control.md](04-access-control.md). File này gom các rủi ro còn lại và cách xử lý.

## 1. Mô hình đe doạ

| # | Mối đe doạ | Khả năng | Ảnh hưởng | Biện pháp |
| --- | --- | --- | --- | --- |
| T1 | Người không có quyền đọc nội dung `password` / `members` / `private` qua API | Trung bình | Cao | RLS trên mọi bảng nội dung; file R2 chỉ ký URL sau khi hàm quyền Postgres trả `true` (D-28); pgTAP cho cả ma trận; không có view thiếu `security_invoker` |
| T2 | Dò mật khẩu không gian | Trung bình | Trung bình | bcrypt, giới hạn 10 lần / 15 phút, Turnstile khi tạo phiên ẩn danh |
| T3 | Lộ `service_role` | Thấp | Rất cao | Chỉ nằm trong Edge Function; CI quét chuỗi `service_role` / `sb_secret_` trong `dist/` và repo |
| T4 | XSS qua nội dung Markdown / câu hỏi / file nhập | Trung bình | Cao | rehype-sanitize, không `dangerouslySetInnerHTML` với dữ liệu chưa lọc, CSP chặt |
| T5 | Trang HTML upload chạy script đọc phiên | Trung bình | Cao | iframe `sandbox` **không** `allow-same-origin`, dùng `srcdoc`, không phục vụ HTML từ cùng origin. **Chấp nhận** (D-31): trang vẫn gửi được dữ liệu ra ngoài bằng yêu cầu GET (ảnh, script, iframe `https:`, cửa sổ bật lên), nên biết ai mở trang (IP, giờ) và vẽ được form giả; không đọc được phiên hay dữ liệu của app |
| T6 | Thành viên tự nâng mình thành admin | Thấp | Rất cao | Trigger chặn đổi `role` / `disabled`; admin chỉ phong bằng SQL |
| T7 | Upload file độc / quá lớn | Thấp | Trung bình | Giới hạn MIME + kích thước khi ký URL (Content-Type **và Content-Length** nằm trong chữ ký, nên R2 từ chối body khác số byte đã kiểm) và ở Worker; chỉ admin upload; HTML phục vụ với `CSP: sandbox` |
| T8 | Người học xem đáp án trước khi thi | Cao | Trung bình | **Đã giảm** (D-51 thay D-07, migration 023–024): quiz kín (không cho luyện tập) chấm ở server, đề gửi về không đáp án, cột `questions.answer` / `explanation_md` bị thu quyền đọc, ảnh chỉ ở lời giải khoá theo nội dung (`quiz_asset_allowed`). Từ D-74 (035–036) cả đề, ảnh đề và file PDF cũng chỉ giao khi phiên thi đã mở. Quiz cho luyện tập vẫn gửi đáp án (chủ ý: luyện tập chấm ngay, offline). **Còn lại** (§4c): điểm tổng vẫn là "máy dò" khi công tắc tắt; công tắc bật thì một lần nộp trắng lộ cả đề |
| T15 | Khách bơm phiên thi: chặn khách khác (DoS), đầy đĩa, dò đáp án quiz kín | Trung bình | Trung bình | `exam_limits()` (D-57, 2026-12-22): khách có **một trần**, 10 phiên thi mỗi mạng (IPv4 / IPv6 /48, băm với muối ngày; không có IP thì chung thùng `noip`) trong 24 giờ trượt, mọi quiz cộng chung; tài khoản theo trần riêng (30 phiên / phút, 20 lần thi / ngày / quiz kín); quiz kín mặc định chỉ tài khoản (`examAccountsOnly`); bộ đếm không xoá được theo yêu cầu người dùng; mọi phiên khách bị xoá 12 giờ sau khi tạo (job mỗi giờ) nên đĩa không lớn mãi. Không còn trần toàn trang / theo quiz cho khách: vài mạng không chặn được khách ở mạng khác. **Còn lại** (§4c): NAT trường học dùng chung trần khách; khách đổi IP (nhiều mạng / proxy) vượt được trần |
| T9 | Nội dung có bản quyền bị đưa lên `public` | Trung bình | Trung bình | Admin chịu trách nhiệm; khuyên dùng `password` / `members` cho tài liệu của trường; trang /help nhắc |
| T10 | Spam tạo phiên ẩn danh, phình bảng `auth.users` | Thấp | Thấp | Turnstile, giới hạn tốc độ của Supabase, job dọn phiên ẩn danh cũ |
| T11 | Mất dữ liệu (xoá nhầm, project bị dừng) | Trung bình | Cao | Xoá mềm + thùng rác 30 ngày (đã làm: P6-04, migration 015, D-42; xoá hẳn đưa file R2 vào hàng đợi dọn), xuất SVQF định kỳ, sao lưu `pg_dump` (xem [deployment](../plan/deployment-and-ops.md)) |
| T12 | Người lạ tự đăng ký (gọi thẳng API `signUp`, dò mã, mã bị lộ) | Trung bình | Trung bình | Trigger `handle_new_user` kiểm mã trong Postgres; mã 60 bit ngẫu nhiên; Turnstile; số lượt + hạn dùng; thu hồi mã; công tắc `signup_enabled`; không đọc vai trò từ `user_metadata` |
| T13 | Lộ khoá R2 (bucket dùng chung với dự án khác) | Thấp | Cao | Khoá chỉ nằm trong `.env` trên VPS (chmod 600) và secret của Worker; trình duyệt chỉ nhận URL ký hạn ngắn; Worker và function từ chối khoá ngoài `studyvault/` |
| T14 | Service worker / bản lưu offline đưa dữ liệu của người này cho người khác dùng chung máy, hoặc giữ URL ký đã hết hạn (P6-20, D-40) | Trung bình | Trung bình | SW chỉ cache file cùng origin (vỏ app, chunk `/assets/*`), không cache URL khác origin (stvapi, stvfiles, stvsandbox, Turnstile) hay phản hồi `text/html` dưới `/assets/`; quiz offline chỉ trong IndexedDB, khoá theo uid phiên (`guest` khi không có phiên), ghi sau `get_quiz` đã qua RLS, parse lại bằng zod khi đọc; xoá khi đăng xuất / phiên bị thay, và mỗi lần biết danh tính thì xoá bản của mọi danh tính khác (phiên bị gỡ lúc khởi động mà app không thấy sự kiện đăng xuất); khi server trả `not_found` / `forbidden` / `need_password`, khi `space_access` online ≠ `ok`; tối đa 20 bản / 30 ngày mỗi danh tính. **Chấp nhận:** thu hồi quyền (đổi mật khẩu, gỡ thành viên, chuyển riêng tư) chỉ có hiệu lực với bản đã lưu ở lần mở có mạng tiếp theo; máy còn offline thì vẫn làm được tới 30 ngày |

**Liên kết qua email (P6-06, D-48, tắt tới khi có SMTP).** Liên kết mời / đặt lại mật khẩu là chìa khoá tạm của tài khoản: dùng một lần, hết hạn theo `GOTRUE_MAILER_OTP_EXP` (1 giờ); mời không cấp thẳng `admin`; hộp thoại "Lấy liên kết" cảnh báo chỉ gửi riêng. Token về trong `#…` (luồng implicit), supabase-js đổi thành phiên rồi xoá hash ngay; app chỉ nhớ `type` của link (không nhớ token) trong `sessionStorage` 1 giờ. `/forgot-password` không lộ email nào có tài khoản: GoTrue trả 429 / 500 chỉ với email có thật, nên giao diện nuốt mọi lỗi phụ thuộc email thành cùng màn "kiểm tra hộp thư"; có Turnstile và giới hạn gửi (`GOTRUE_RATE_LIMIT_EMAIL_SENT`, `GOTRUE_SMTP_MAX_FREQUENCY`). Redirect chỉ tới trang trong `GOTRUE_URI_ALLOW_LIST`. Mẫu thư tĩnh trong `public/email-templates/`, không tải gì từ ngoài. Thư mời luôn trỏ về tên miền chính (không theo `Origin` của admin). `send-link` chỉ cấp liên kết cho tài khoản còn chờ kích hoạt, không cho admin hay tài khoản đang dùng (nếu không, admin đăng nhập được vào tài khoản người khác mà không để lại dấu vết như đổi mật khẩu).

## 2. Header và CSP

Đặt trong `frontend/public/_headers` (Cloudflare, D-64; mỗi dòng dưới 2000 ký tự) và chép y hệt trong `netlify.toml` cho site dự phòng: sửa một bên thì sửa cả hai, `src/lib/headers.test.ts` so CSP của hai file. Dạng `netlify.toml`:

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
      img-src 'self' data: blob: https://stvapi.daongochuy.qzz.io https://stvfiles.daongochuy.qzz.io;
      media-src 'self' blob: https://stvfiles.daongochuy.qzz.io;
      font-src 'self' data:;
      connect-src 'self' https://stvapi.daongochuy.qzz.io wss://stvapi.daongochuy.qzz.io https://stvfiles.daongochuy.qzz.io https://challenges.cloudflare.com;
      frame-src 'self' https://challenges.cloudflare.com https://stvfiles.daongochuy.qzz.io https://stvsandbox.daongochuy.qzz.io;
      worker-src 'self' blob:;
      object-src 'none'; base-uri 'self'; form-action 'self'
    """
```

- `img-src` / `connect-src` ghi đúng tên miền API của Supabase self-host (D-24) và tên miền Worker file `stvfiles` (D-28: ảnh, PDF, upload). Đổi tên miền thì sửa mọi chỗ.
- `style-src 'unsafe-inline'` cần cho KaTeX / Mermaid. Chấp nhận.
- `img-src` không có máy chủ ngoài: ảnh Markdown viết thẳng URL `https://` của máy chủ khác hiện thành liên kết mở tab mới ("Ảnh ngoài: …"), không phải `<img>` vỡ (`components/markdown/imageOrigin.ts`). `frame-src` bỏ `blob:` (review bảo mật đóng Phase 6: không iframe nào dùng `blob:`).
- iframe của mục `html` nạp bằng `srcdoc` hoặc `blob:` đều **thừa hưởng CSP của trang cha**, nên trang cũ có script inline sẽ bị chặn. Không nới CSP của app để chiều trang cũ. Thay vào đó, iframe trỏ tới một **origin riêng** (site Netlify thứ hai, chỉ có trang loader, CSP riêng cho phép inline), vẫn `sandbox` không `allow-same-origin`. Thử ở P4-17 (rủi ro R-05 trong [risks](../plan/risks.md)).
- `frame-src` có `https://stvsandbox.daongochuy.qzz.io`: origin sandbox của mục `html` (Worker `studyvault-sandbox`, đề xuất D-31, mã ở `workers/sandbox/`). Trang loader ở đó có CSP riêng: cho script inline nhưng `connect-src 'none'`, `form-action 'none'`, `frame-ancestors` chỉ các origin của app. `connect-src 'none'` chỉ chặn fetch / XHR / WebSocket / beacon; `img-src` / `script-src` / `frame-src https:` và cờ `allow-popups` vẫn cho yêu cầu GET ra ngoài (rủi ro đã chấp nhận ở T5, D-31). Muốn chặt hơn: bỏ `allow-popups`, thu `img-src` / `script-src` về `data: blob:` (trang cũ tải script từ CDN sẽ hỏng), cần chủ dự án quyết.
- Sửa CSP thì chạy lại smoke e2e (KaTeX, Mermaid, pdf.js worker, Turnstile, iframe HTML).

## 3. Bí mật và cấu hình

- `.env*` (trừ `.env.example`) nằm trong `.gitignore` ngay từ commit đầu.
- Biến `VITE_*` coi như công khai.
- Không có khoá API của dịch vụ AI nào: Phase 7 đổi thành trang "Onboarding your agent" (D-54), người dùng dán prompt vào AI của mình. Nếu sau này gọi API trả phí thì khoá chỉ nằm trong secret của Edge Function, không bao giờ trong repo hay Netlify.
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
| Hình nền của thành viên (040, D-78) | R2 (`_wallpapers/{user_id}/`), `user_wallpapers`, `wallpaper_prefs`. Trên máy đang đăng nhập có bản nhớ: `localStorage` `sv.wallpaper.account` và Cache API `sv-wallpapers`, xoá khi đăng xuất hoặc đổi tài khoản | Chỉ người đó, admin không xem được qua app. Xoá tài khoản là xoá theo |
| Hình nền của khách | `localStorage` `sv.wallpaper.guest`, `sv.wallpaper.guest.image`; không gửi lên server | Ai dùng trình duyệt đó |
| Phiên thi chấm ở server (023, D-51): lựa chọn, điểm, giờ nộp | `exam_sessions` (tài khoản: theo `user_id`; khách: không định danh, chỉ sha256 của bí mật do trình duyệt sinh, không lưu khoá mạng) | Chính người đó qua RPC (khách: khi còn giữ bí mật); người soạn chỉ thấy số liệu tổng hợp (`quiz_stats`); admin theo từng người như lượt làm bài (D-20). **Phiên khách (đã nộp hay chưa) bị xoá 12 giờ sau khi tạo** (job `studyvault-prune-exams` mỗi giờ, D-57; bản đáp án đã mở lưu trên máy của khách cũng hết hạn 12 giờ sau lúc nộp (giờ server)); phiên tài khoản dở bị xoá sau 30 ngày, phiên tài khoản đã nộp giữ như lượt làm bài |
| Bộ đếm giới hạn thi (023) | `exam_rate`: khoá = sha256(muối ngày ‖ IP hoặc uid ‖ quiz), không có IP thô; xoá sau 2 ngày | Không ai đọc được qua API. Muối dùng chung với thống kê lượt xem (021), xoá khi hết ngày. Trần khách 24 giờ trượt ghi thêm một bản dưới muối của ngày mai (để ngày mai còn đếm được), nên muối ngày mai được tạo sớm (tối đa một ngày) và bộ đếm của khách dò ngược được IP tới khi muối ngày mai bị xoá: tối đa khoảng 48 giờ thay vì 24 giờ (§4c) |
| Nhật ký thao tác: ai (tên hiển thị, vai trò lúc đó) sửa gì, lúc nào (P6-03, D-43) | `audit_logs` (giữ lâu dài: chủ dự án không duyệt job xoá 017b) | Admin: tất cả. Biên tập viên: dòng của không gian mình sửa được (thấy tên người cùng sửa). Không lưu nguyên văn nội dung dài, không bao giờ lưu mật khẩu / mã băm, không lưu email |
| Lượt xem trang không gian / mục (P6-24, D-47) | `space_view_daily` (chỉ số theo ngày, giữ 400 ngày); `view_seen`, `view_ip_day` (mã băm); `view_salts` (muối theo ngày). Job pg_cron `studyvault-prune-views` (00:20 UTC, migration 022): muối xoá khi hết ngày, mã băm giữ 2 ngày. Ba bảng băm / muối không nằm trong bản sao lưu (`backup.sh` bản mới, phải chép lên VPS cùng lúc chạy 021 / 022 lên prod) | Biên tập viên: số liệu không gian mình sửa được. Admin: mọi không gian. Không ai đọc được mã băm / muối qua API |

- Không dùng analytics bên thứ ba. **Thống kê lượt xem tự làm, không cookie (P6-24, D-47):**
  - Đếm gì: mỗi lần mở trang không gian hoặc trang mục mà người đó xem được; không đếm người sửa được không gian (gồm admin), UA rỗng / bot / công cụ tự động, nội dung không có quyền xem. Trình duyệt gửi một beacon (`record_view`) mỗi trang mỗi phiên, nhớ "đã gửi" trong `sessionStorage` (đóng tab là mất); bỏ qua `navigator.webdriver` (Playwright / Selenium) và trang đang prerender. Không cookie, không `localStorage`.
  - IP: lấy từ header `cf-connecting-ip` (Cloudflare ghi đè, client không giả được), không có thì chặng công khai ở phải nhất của `x-forwarded-for` (bỏ chặng nội bộ của proxy máy chủ; các chặng bên trái do client tự viết nên không dùng). Khoá IP = địa chỉ IPv4, hoặc tiền tố /64 của IPv6 (một nhà / một VPS có cả /64). **IP thô không bao giờ được lưu**: `ip_hash = sha256(muối || khoá IP)`, mã người xem `= sha256(muối || khoá IP || UA || không gian)`, muối 244 bit ngẫu nhiên đổi mỗi ngày UTC (record_view tự tạo khi cần). Mã băm dùng để đếm người xem khác nhau trong ngày và chặn bơm lượt: trần 1000 cặp (người xem, trang) mới mỗi khoá IP mỗi ngày (lần gọi lặp lại không tính, đổi UA vẫn tính), trần 20000 lượt mỗi không gian mỗi ngày.
  - **Giới hạn của việc băm:** IPv4 chỉ có 2^32 giá trị, nên ai có muối của một ngày (đọc được DB) dò lại được IP của ngày đó trong vài giây, và từ `view_seen` biết IP đó đã mở trang nào. Vì vậy "không nối được một người qua các ngày" chỉ đúng **sau khi muối của ngày đó bị xoá** (job `studyvault-prune-views`, migration 022, xoá muối khi hết ngày). `backup.sh` không sao lưu dữ liệu `view_salts` / `view_seen` / `view_ip_day` (khôi phục thì record_view tạo muối mới).
  - Không có header IP nào: chỉ cộng lượt xem (không người xem duy nhất, không chống trùng được) khi không gian còn dưới 1000 lượt trong ngày; trang `/admin/status` cảnh báo.
  - Giữ: job `studyvault-prune-views` (đề xuất 021b, chủ dự án duyệt, chạy từ migration 022, cùng đợt với 021 nên muối không bao giờ nằm lại quá một ngày) xoá muối khi hết ngày UTC, mã băm giữ **2 ngày**, số liệu tổng hợp 400 ngày. Trần 1000 cặp (người xem, trang) mỗi IP mỗi ngày giữ đúng cả khi beacon đồng thời (khoá advisory theo IP, 022). Xoá không gian xoá luôn số liệu (cascade).
  - Ghi trong /help mục "Thống kê lượt xem" (`/help#luot-xem`).
- Xoá tài khoản xoá luôn `profiles`, `attempts`, `question_stats`, `lesson_progress` (cascade).
- Lượt làm bài dở (`attempts.finished_at` null) không đụng tới quá 30 ngày bị job pg_cron `studyvault-cleanup-progress` xoá; mỗi người giữ tối đa 20 lượt dở (D-33).
- Trang /help có mục "Dữ liệu của bạn": lưu gì, ở đâu, xoá thế nào.
- **Metadata lộ cho bot xem trước link (P6-21, D-41).** Edge Function `og` chỉ chèn tiêu đề, mô tả (bỏ Markdown, ≤ 200 ký tự), ảnh bìa và URL của không gian / mục khi không gian `public` + đã xuất bản (kể cả không liệt kê: ai có link đã biết đường dẫn). Không gian `password` / `members` / `restricted` / `private` / nháp chỉ nhận thẻ chung của site (tên, tagline, ảnh site), dù màn khoá của chúng có hiện tiêu đề cho người mở link. Hàm gọi Supabase bằng publishable key, không phiên, nên RLS giới hạn ở đúng dữ liệu mọi khách xem được; không có `service_role`, không ghi gì. Bot tìm kiếm không được xử lý (Q-13). Thẻ đã gửi đi bị Facebook / Zalo cache theo thời hạn của họ: đổi `public` → `password` thì nên "Scrape again" link cũ.
- **Biên tập viên dò được email có tài khoản (P6-01, D-36, chấp nhận).** Người quản lý không gian (admin hoặc editor chủ) thêm thành viên bằng email qua `add_space_member`; kết quả `not_found` / `added` cho biết email đó có tài khoản đang hoạt động hay không, `not_editor_account` (khi mời làm editor) cho biết nó có phải editor / admin không, và trả `user_id`. Chấp nhận vì thêm theo email là thiết kế (không lưu lời mời treo) và chỉ tài khoản editor do admin cấp mới gọi được. Phần còn lại được giấu: `list_space_members` chỉ trả `email`, `account_role`, `disabled` cho admin; editor chỉ thấy tên hiển thị và vai trò trong không gian.
- **Bản lưu offline trên máy (P6-20, D-40).** Quiz đã mở (đề, đáp án, lời giải) và kết quả `space_access` lưu trong IndexedDB `studyvault` của trình duyệt, tách theo uid phiên; người khác dùng chung máy (khách, tài khoản khác) không đọc được qua app, nhưng ai có quyền vào hồ sơ trình duyệt vẫn mở được bằng DevTools. Đăng xuất xoá bản của mình; máy dùng chung nên đăng xuất khi xong. Service worker không giữ dữ liệu người dùng (chỉ vỏ app). Ghi ở /help#cai-len-man-hinh-chinh.

## 4b. Review bảo mật đóng Phase 6 (2026-12-21)

Ba review (DB, Edge / Worker, client) và một vòng kiểm chéo. Đã sửa (migration `022_lockdown` chưa lên prod tới khi chạy cùng 021):

| Lỗ | Sửa |
| --- | --- |
| Người cùng sửa nhân bản cả không gian (hoặc chép mục nháp sang không gian của mình), thành chủ bản sao, rồi tự công khai / xuất bản nội dung của người khác | `duplicate_space` và `duplicate_item` sang không gian khác cần `can_manage_space` nguồn (trạng thái "tắt" của công tắc cho phép nhân bản ở batch E, D-44); giao diện ẩn nút nhân bản không gian và chỉ cho chép mục trong không gian hiện tại |
| Job dọn muối / mã băm lượt xem (021b) đã duyệt nhưng chưa có trong migration | Job `studyvault-prune-views` trong 022 |
| Xoá file R2 của không gian / mục trong thùng rác (khôi phục xong thì mất file) | `can_delete_content_object`: chỉ admin khi không gian hoặc mục đang trong thùng rác |
| Đổi `items.id` qua UPDATE (làm kẹt hàng đợi dọn R2); mạo danh `items.created_by` | `check_item_row` chặn (`forbidden_field`) |
| RPC thành viên chạy trên không gian trong thùng rác | `in_trash` |
| Một tài khoản lấp đầy đĩa bằng ghi chú / nét vẽ | ≤ 20 000 dòng và ≤ 50 MB nét vẽ mỗi người |
| Beacon đồng thời vượt trần lượt xem theo IP | Khoá advisory theo IP trong `record_view` |
| Login CSRF: link `…#access_token=<token của kẻ xấu>` âm thầm đăng nhập nạn nhân vào tài khoản kẻ xấu | `detectSessionInUrl` chỉ bật khi bật cờ email (`VITE_EMAIL_AUTH_ENABLED`); xem việc phải làm khi bật dưới đây |
| Phiên quiz dở / đã nộp trên máy dùng chung mở lại được bởi người khác (thấy đáp án đã chọn, ghi vào tài khoản người sau) | Phiên lưu kèm chủ (`owner`); người khác không mở lại; "Xoá toàn bộ" của khách không xoá phiên của tài khoản; đổi danh tính thì xoá phiên của tài khoản khác |
| Bản lưu offline của người trước còn lại khi phiên bị gỡ lúc khởi động (refresh token bị thu hồi) | Mỗi lần biết danh tính (`INITIAL_SESSION`, `SIGNED_IN`, `SIGNED_OUT`), xoá bản lưu của mọi danh tính khác (giữ của khách); mất mạng thì dựa vào phiên còn lưu để không xoá nhầm |
| Nháp nhập liệu / nháp bài học của biên tập viên trước còn trên máy | Xoá khi danh tính đổi từ một tài khoản sang danh tính khác (`auth/identitySweep.ts`) |
| Cache query của trang tình trạng / lượt xem còn sau khi đăng xuất | Thêm `ops`, `views` vào danh sách reset khi đổi danh tính |
| Ảnh bìa đã gỡ vẫn được Worker phục vụ từ cache tới một năm | Cache của Worker giữ 1 giờ (trình duyệt vẫn cache lâu: tên file có uuid) |
| Mẫu `deploy-preview-*` trong danh sách chuyển hướng của GoTrue khi repo frontend công khai | Bỏ khỏi tài liệu cấu hình; gỡ trên VPS trước khi bật SMTP |

**Rủi ro đã chấp nhận (ghi lại để không review lại):**

- Người cùng sửa được `purge_item` (xoá hẳn mục, D-42). Họ vốn sửa / xoá được nội dung mục còn sống không có bản khôi phục.
- `add_space_member` trả `not_editor_account` (lộ tài khoản đó có phải editor không) cho chủ không gian: đã chấp nhận ở D-36.
- Trang HTML trong sandbox gửi được yêu cầu GET ra ngoài (T5, D-31).
- Hàm `og` cache kết quả 5 phút mỗi instance: đổi không gian sang không công khai / vào thùng rác thì thẻ xem trước còn hiện tối đa 5 phút (dữ liệu vừa công khai trước đó).
- Admin ngang quyền nhau: `reset-password` đặt được mật khẩu của admin khác, nên chặn `send-link` cho tài khoản đang dùng chỉ để tránh chiếm **lặng lẽ**, không phải ranh giới quyền.
- `get_quiz` / `get_embedded_questions` vẫn gửi đáp án của quiz cho luyện tập cho người xem tới bước 2 của batch E (quiz kín đã đóng từ 023, §4c).

**Phải làm khi bật nhóm tính năng email (D-48):** đổi 4 mẫu thư trong `public/email-templates` từ `{{ .ConfirmationURL }}` sang link mang `token_hash` về trang của app; Edge Function `admin-users` (giao `link` khi chưa có SMTP) dựng link của app từ `properties.hashed_token` thay vì `action_link`; app gọi `verifyOtp` chỉ sau khi người dùng bấm xác nhận ở màn hiện email đích, và không âm thầm thay phiên đang có của người khác. Chỉ sau đó mới bật `VITE_EMAIL_AUTH_ENABLED`.

☑ **Phần code đã xong (2026-12-22, D-58), chưa lên prod; bật vẫn cần SMTP** (checklist "Email (SMTP) và đăng nhập qua email" trong [deployment-and-ops](../plan/deployment-and-ops.md)):

- Mẫu thư: link `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=<signup|invite|magiclink|recovery>&email={{ .Email | urlquery }}`; `confirmation` / `magic-link` kèm `next={{ .RedirectTo | urlquery }}` (biến trong query đều qua `urlquery`: `html/template` của GoTrue không mã hoá lại trong `href`, còn bản chép tay trong `<span>` thì cần). Test `src/features/auth/emailTemplates.test.ts`.
- `admin-users` (liên kết "tự gửi"): `appConfirmLink` dựng `<origin>/auth/confirm?token_hash=<hashed_token>&type=<verification_type>&email=<email người nhận>`; thiếu `hashed_token` thì `500 internal`, không lùi về `action_link`. Link không còn qua allow list của GoTrue nên `<origin>` chỉ là `Origin` của admin khi nằm đúng trong `STUDYVAULT_ALLOWED_ORIGINS` (`listedOrigin`); Deploy Preview (CORS vẫn nhận, nhưng dựng được từ PR của người ngoài) và origin lạ về `STUDYVAULT_SITE_URL`.
- Trang `/auth/confirm`: xoá tham số khỏi thanh địa chỉ ngay (giữ trong history state, tải lại vẫn còn); chỉ gọi `verifyOtp` khi bấm nút. **Email đích ghi trên link hiện rõ trước khi bấm** (thiếu / sai dạng `email` → "Liên kết không dùng được"). Email trên URL tự nó giả được, nên sau `verifyOtp` so với email (hoặc email mới đang chờ, khi đổi email) của tài khoản GoTrue vừa đăng nhập, không phân biệt hoa thường; lệch thì `signOut()` ngay, không ghi gì, không chuyển trang, báo `email_mismatch`. Chống login CSRF (review 2026-12-22): kẻ gửi token của tài khoản mình chỉ còn ghi email của chính họ (người nhận thấy email lạ trước khi bấm) hoặc email của nạn nhân (bị đăng xuất). Không dựa vào `type`: GoTrue tra recovery / magiclink bằng cùng `recovery_token` (email: xác nhận hoặc recovery), kẻ gửi đổi nhãn được để né `/reset-password` / `/welcome`. Sau khi vào, trang khác `/welcome` / `/reset-password` vẫn báo email bằng toast. Đang đăng nhập tài khoản thật thì hiện tài khoản đó, bắt chọn "Đăng xuất và tiếp tục" (đăng xuất trước rồi mới `verifyOtp`) hoặc huỷ; phiên ẩn danh của khách thì không hỏi. `next` chỉ nhận đường dẫn trong app (tương đối, hoặc tuyệt đối cùng origin; không `//`, `\`, ký tự điều khiển, không vòng lại `/auth/confirm`; kiểm cả pathname sau chuẩn hoá: `/..//evil.com`, `/%2e%2e//evil.com` ra `//evil.com` bị từ chối). Link hết hạn / đã dùng (`otp_expired`) báo rõ; recovery mời gửi link mới, invite nhờ admin. Cờ tắt: route vẫn có, chỉ báo "chưa bật", không gọi gì.
- `detectSessionInUrl` **luôn tắt**, kể cả khi bật cờ: app không còn đọc `#access_token` / `?code=` trên URL. "Vừa vào bằng link đặt mật khẩu" (cho form đặt mật khẩu không cần mật khẩu cũ) chỉ ghi sau `verifyOtp` thành công, kèm uid của tài khoản (`sv:auth-landing:v2`), không đọc từ URL nữa.

## 4c. Chấm thi phía server, batch E (2026-12-21)

Migration 023–025 (bước 1) đóng mọi đường đọc đáp án của quiz kín: thu quyền cột `questions.answer` / `explanation_md` (REST, nhúng PostgREST, GraphQL), `get_quiz` / `get_embedded_questions` trả null hoặc `missing`, `export_quiz` từ chối, ảnh chỉ ở lời giải khoá theo nội dung (`can_read_content_object`, `assets_select`, `get_lesson`). Phiên thi, bộ đếm và bảng tham chiếu ảnh bật RLS, không policy, không cấp cho client. Review bảo mật batch E đã sửa: khách của vài mạng làm cạn trần chung của cả trang (lúc đó sửa bằng `guest_global` theo quiz; từ 2026-12-22 bỏ hẳn mọi trần toàn trang / theo quiz của khách, chỉ còn 10 phiên / mạng / 24 giờ, D-57), cắt trang PDF để lại tài nguyên của trang đáp án (cắt theo tên mà nội dung dùng, đệ quy qua form / pattern / font Type3, kiểm lại file ra, luồng nội dung không đọc được → từ chối `unsafe`), ngân hàng còn hiện sau khi tắt công tắc, đáp án đã lộ ghi nhầm danh tính, bản luyện tập offline còn sau khi quiz đổi sang chỉ thi, đáp án đã lộ của khách không bao giờ hết hạn (lúc đó: xoá sau 30 ngày không dùng; từ 2026-12-22 bản của phiên khách hết hạn 12 giờ sau lúc nộp (giờ server), server báo phiên không còn thì bỏ ngay; "Xoá toàn bộ" của khách xoá luôn).

**Rủi ro đã chấp nhận (ghi lại để không review lại):**

- **Điểm tổng là "máy dò" khi công tắc tắt.** Không có đúng / sai từng câu, nhưng nộp nhiều lần với lựa chọn khác nhau vẫn suy ra được đáp án từ điểm tổng: khoảng 15–30 lần nộp đủ đề cho 40 câu × 4 phương án; phiên một câu (khoảng "từ câu / tới câu") thì khoảng 60–80 lần. Trần 20 lần / ngày / tài khoản cho mỗi quiz kín, 10 phiên / mạng khách / 24 giờ (mọi quiz cộng chung), cộng mặc định chỉ tài khoản, làm việc này chậm và để lại dấu vết, không chặn được hẳn (khách đổi được IP thì nhanh hơn). Không đặt số câu tối thiểu mỗi phiên (sẽ hỏng chọn khoảng câu).
- **Công tắc bật = đáp án lộ cho ai nộp.** Một lần nộp trắng chọn "Tất cả" lộ đáp án mọi câu (kể cả câu bỏ trống, đúng luật chủ dự án chốt), và ngân hàng đọc được trong khi một phiên khác còn mở. Câu do client chọn (giữ được chọn phần / khoảng câu). Chủ dự án chấp nhận 2026-12-21 và nhắc lại 2026-12-22: dò đáp án bằng một lần nộp trắng "Tất cả" khi công tắc bật là bình thường với một trang trưng bày, bật công tắc nghĩa là cho xem.
- **Tắt công tắc lại không thu hồi ngay mọi thứ.** URL ảnh đã ký còn hạn tới 1 giờ (và cache trình duyệt), trang đã mở còn hiện tới khi tải lại; bản đã lộ của khách lưu trên máy bị xoá khi app kiểm lại lúc có mạng.
- **Đổi quiz từ "cả hai" sang "chỉ thi" không giấu được dữ liệu cũ**: `question_stats`, đáp án trong `attempts` cũ, file SVQF đã xuất, bản offline trên máy người học, URL ký ≤ 1 giờ. SettingsTab cảnh báo khi quiz đã có lượt làm.
- **Bấm Bắt đầu rồi bỏ vẫn xem được đề** (D-74): mỗi lần tốn một lượt trong giới hạn ở trên, và phiên chọn "Tất cả" nhận đủ đề. Đó là chủ ý: đề đổi lấy một lượt thi.
- **Đề của bài đang làm nằm trong `localStorage`** của người thi tới khi có điểm (không có đáp án), để tải lại trang lúc mất mạng vẫn làm tiếp được.
- **Ảnh dùng chung (`_shared`) hoặc ảnh của mục khác** mà đề hay lời giải quiz kín gọi tới vẫn đọc được theo luật cũ (ai xem được không gian / mục kia). Luồng quiz luôn tải ảnh vào thư mục của quiz; wizard / trình soạn cảnh báo `W_SHARED_EXPLANATION_ASSET`.
- **Quiz khác mượn ảnh riêng của quiz chỉ thi** (gõ tay `asset:tên`, hoặc nhập lại JSON xuất từ quiz đó) thì người học không thấy ảnh, vì ảnh chỉ mở theo phiên thi của quiz gốc (036). Nhân bản quiz thì ảnh được chép theo, không bị.
- **`asset:tên` trong code span của đề / phương án vẫn tính là ảnh của đề** (`markdown_asset_refs` không bỏ code span, giống bài học): người soạn tự viết tên ảnh lời giải vào đề thì ảnh đó mở cho người có phiên thi chứa câu đó.
- **NAT / CGNAT trường học**: cả lớp sau một IP dùng chung trần khách (10 phiên / 24 giờ trượt, mọi quiz); khách không có IP dùng chung một thùng `noip`. Kẻ xấu cùng mạng làm hết lượt của mạng đó trong 24 giờ, nhưng không còn chặn được khách ở mạng khác (đã bỏ trần toàn trang / theo quiz). Lớp học nên dùng tài khoản (chủ dự án chốt 2026-12-22: tài khoản không bị trần khách); frontend báo "Khách chỉ làm được 10 bài thi mỗi ngày" và mời đăng nhập. Số liệu chỉnh ở `exam_limits()` (`guest_net_24h`).
- **Muối ngày mai tạo sớm**: trần khách 24 giờ trượt ghi mỗi lượt dưới cả khoá muối hôm nay và khoá muối ngày mai, nên ai đọc được DB dò ngược được IPv4 của một lượt khách tới khi muối ngày mai bị xoá (tối đa khoảng 48 giờ thay vì 24 giờ). Không có IP thô; cách đếm trượt nào cũng cần một khoá sống ≥ 24 giờ.
- **Đĩa**: mọi phiên khách bị xoá 12 giờ sau khi tạo (chủ dự án chốt và duyệt 2026-12-22, D-57; thay cho việc giữ vĩnh viễn, đề xuất 023b xoá sau 180 ngày vẫn bị từ chối). Mỗi phiên tới khoảng 110–150 KB trong trường hợp xấu; mỗi mạng tối đa 10 phiên / 24 giờ nên dung lượng phiên khách tỉ lệ với số mạng đang dùng trong 13 giờ gần nhất, không cộng dồn. Thống kê cờ nộp trễ / offline của người soạn chỉ còn tính phiên khách trong 12 giờ gần nhất. Theo dõi ở `/admin/status`.
- **Nộp trễ vẫn được chấm** (trừ quiz cố định thời gian: quá hạn + 60 giây chỉ chấm câu đã lưu, D-68): quá hạn giờ + 2 phút chỉ ghi cờ `late`, phiên tạo muộn khi offline ghi `time_unverified`; người soạn thấy số lượng ở tab Thống kê. Khách để phiên dở quá 12 giờ (bài không giới hạn giờ, tab mở qua đêm) thì phiên bị dọn, lúc nộp client tạo muộn lại một lần (tốn thêm một lượt trong trần 10 / 24 giờ) và bài mang cờ `time_unverified` thay cho `late`: khách bài có giờ chờ qua lượt dọn để đổi cờ này lấy cờ kia, cả hai cờ vẫn hiện cho người soạn.
- **Khách mất bí mật** (xoá dữ liệu trình duyệt) hoặc mất phiên ẩn danh ở không gian mật khẩu thì mất trang xem lại; sau 12 giờ thì dù còn bí mật cũng mất (server đã xoá, màn kết quả của khách báo trước). Khuyên dùng tài khoản.
- **Công tắc "cho phép nhân bản" (D-55) là sự đồng ý, không phải bí mật**: người cùng sửa vẫn đọc mọi thứ qua `get_quiz_content('edit')`, `export_quiz`, `files` `copy`.
- **Không có header IP** tới Postgres thì mọi khách chung thùng `noip` (10 phiên / 24 giờ trượt cho **mọi** khách cả trang, D-57): phải dò header IP trên prod trước khi chạy 023 ([deployment-and-ops §3.5](../plan/deployment-and-ops.md#35-chạy-batch-e-chấm-thi-phía-server-023025-d-51d-57)). Cũng kiểm PostgREST prod bỏ qua `Prefer: tx=rollback` (không trả `Preference-Applied`): nếu không, gọi `submit_exam` kèm rollback vẫn nhận điểm mà bộ đếm không tăng.

## 5. Checklist trước khi lên production

- [ ] Mọi bảng `public.*` bật RLS (truy vấn `pg_tables` + `relrowsecurity` trong pgTAP)
- [ ] pgTAP ma trận quyền: xanh
- [ ] Supabase Security Advisor: không còn cảnh báo mức ERROR
- [ ] Không có `service_role` trong `dist/` (CI)
- [ ] CSP bật, smoke e2e xanh
- [ ] Turnstile bật cho đăng nhập ẩn danh
- [ ] Đăng ký công khai tắt
- [ ] Admin đầu tiên đã phong, đã đổi mật khẩu mạnh, đã bật MFA nếu được
- [x] Đã thử khôi phục từ bản sao lưu một lần (2026-12-23, bản R2 vào Postgres trống)
