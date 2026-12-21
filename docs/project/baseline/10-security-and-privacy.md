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
| T8 | Người học xem đáp án trước khi thi thử | Cao | Thấp | **Chấp nhận** (D-07): công cụ tự học, không phải phòng thi |
| T9 | Nội dung có bản quyền bị đưa lên `public` | Trung bình | Trung bình | Admin chịu trách nhiệm; khuyên dùng `password` / `members` cho tài liệu của trường; trang /help nhắc |
| T10 | Spam tạo phiên ẩn danh, phình bảng `auth.users` | Thấp | Thấp | Turnstile, giới hạn tốc độ của Supabase, job dọn phiên ẩn danh cũ |
| T11 | Mất dữ liệu (xoá nhầm, project bị dừng) | Trung bình | Cao | Xoá mềm + thùng rác 30 ngày (đã làm: P6-04, migration 015, D-42; xoá hẳn đưa file R2 vào hàng đợi dọn), xuất SVQF định kỳ, sao lưu `pg_dump` (xem [deployment](../plan/deployment-and-ops.md)) |
| T12 | Người lạ tự đăng ký (gọi thẳng API `signUp`, dò mã, mã bị lộ) | Trung bình | Trung bình | Trigger `handle_new_user` kiểm mã trong Postgres; mã 60 bit ngẫu nhiên; Turnstile; số lượt + hạn dùng; thu hồi mã; công tắc `signup_enabled`; không đọc vai trò từ `user_metadata` |
| T13 | Lộ khoá R2 (bucket dùng chung với dự án khác) | Thấp | Cao | Khoá chỉ nằm trong `.env` trên VPS (chmod 600) và secret của Worker; trình duyệt chỉ nhận URL ký hạn ngắn; Worker và function từ chối khoá ngoài `studyvault/` |
| T14 | Service worker / bản lưu offline đưa dữ liệu của người này cho người khác dùng chung máy, hoặc giữ URL ký đã hết hạn (P6-20, D-40) | Trung bình | Trung bình | SW chỉ cache file cùng origin (vỏ app, chunk `/assets/*`), không cache URL khác origin (stvapi, stvfiles, stvsandbox, Turnstile) hay phản hồi `text/html` dưới `/assets/`; quiz offline chỉ trong IndexedDB, khoá theo uid phiên (`guest` khi không có phiên), ghi sau `get_quiz` đã qua RLS, parse lại bằng zod khi đọc; xoá khi đăng xuất / phiên bị thay, và mỗi lần biết danh tính thì xoá bản của mọi danh tính khác (phiên bị gỡ lúc khởi động mà app không thấy sự kiện đăng xuất); khi server trả `not_found` / `forbidden` / `need_password`, khi `space_access` online ≠ `ok`; tối đa 20 bản / 30 ngày mỗi danh tính. **Chấp nhận:** thu hồi quyền (đổi mật khẩu, gỡ thành viên, chuyển riêng tư) chỉ có hiệu lực với bản đã lưu ở lần mở có mạng tiếp theo; máy còn offline thì vẫn làm được tới 30 ngày |

**Liên kết qua email (P6-06, D-48, tắt tới khi có SMTP).** Liên kết mời / đặt lại mật khẩu là chìa khoá tạm của tài khoản: dùng một lần, hết hạn theo `GOTRUE_MAILER_OTP_EXP` (1 giờ); mời không cấp thẳng `admin`; hộp thoại "Lấy liên kết" cảnh báo chỉ gửi riêng. Token về trong `#…` (luồng implicit), supabase-js đổi thành phiên rồi xoá hash ngay; app chỉ nhớ `type` của link (không nhớ token) trong `sessionStorage` 1 giờ. `/forgot-password` không lộ email nào có tài khoản: GoTrue trả 429 / 500 chỉ với email có thật, nên giao diện nuốt mọi lỗi phụ thuộc email thành cùng màn "kiểm tra hộp thư"; có Turnstile và giới hạn gửi (`GOTRUE_RATE_LIMIT_EMAIL_SENT`, `GOTRUE_SMTP_MAX_FREQUENCY`). Redirect chỉ tới trang trong `GOTRUE_URI_ALLOW_LIST`. Mẫu thư tĩnh trong `public/email-templates/`, không tải gì từ ngoài. Thư mời luôn trỏ về tên miền chính (không theo `Origin` của admin). `send-link` chỉ cấp liên kết cho tài khoản còn chờ kích hoạt, không cho admin hay tài khoản đang dùng (nếu không, admin đăng nhập được vào tài khoản người khác mà không để lại dấu vết như đổi mật khẩu).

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
- `get_quiz` / `get_embedded_questions` vẫn gửi đáp án cho người xem (T8, D-07): chấm ở server làm ở batch E.

**Phải làm khi bật nhóm tính năng email (D-48):** đổi 4 mẫu thư trong `public/email-templates` từ `{{ .ConfirmationURL }}` sang link mang `token_hash` về trang của app; Edge Function `admin-users` (giao `link` khi chưa có SMTP) dựng link của app từ `properties.hashed_token` thay vì `action_link`; app gọi `verifyOtp` chỉ sau khi người dùng bấm xác nhận ở màn hiện email đích, và không âm thầm thay phiên đang có của người khác. Chỉ sau đó mới bật `VITE_EMAIL_AUTH_ENABLED` (cờ này cũng bật lại việc đọc token trên URL).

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
