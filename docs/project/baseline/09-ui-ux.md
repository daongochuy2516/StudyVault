# 09 · Giao diện và trải nghiệm

## 1. Nguyên tắc

1. **Người học trước.** Đường từ link tới câu hỏi đầu tiên ≤ 2 lần bấm (không gian công khai) hoặc ≤ 3 (có mật khẩu).
2. **Điện thoại trước.** Thiết kế ở 375px rồi mở rộng. Mốc `sm` = 640px giống shiftboard: dưới mốc có `BottomNav`, `Modal` thành bottom sheet, vùng chạm ≥ 44px. Sửa mobile không được đổi giao diện từ 640px trở lên.
3. **Đọc là chính.** Bài học: chữ 16–18px, dòng ≤ 72 ký tự, tương phản AA ở cả hai theme.
4. **Bàn phím đầy đủ** cho quiz (phím tắt như `trietgk1`) và cho admin (Ctrl K mở bảng lệnh).
5. **Không bất ngờ.** Thao tác xoá / thay thế luôn hỏi xác nhận, nói rõ mất gì ("Sẽ xoá 312 câu của quiz này").
6. **Kế thừa cái đã tốt.** Hai trang cũ đã giải nhiều chuyện nhỏ (chống nháy theme, trộn đáp án có khoá, tìm không dấu). Xem [14](14-legacy-reference.md) trước khi thiết kế lại.

## 2. Bảng route

| Route | Trang | Ai vào | Ghi chú |
| --- | --- | --- | --- |
| `/` | Trang chủ: lưới không gian `listed`, "Gần đây" | Mọi người | Thẻ có huy hiệu 🔓 công khai · 🔒 mật khẩu · 👤 tài khoản |
| `/login` | Đăng nhập | Khách | `?next=` để quay lại; link "Có mã mời? Đăng ký". Đúng mật khẩu mà chưa xác nhận email: khung báo ngay trong form, nút "Gửi lại thư xác nhận" (tắt cờ email thì nhắc liên hệ admin, D-70) |
| `/signup` | Đăng ký bằng mã mời | Khách | `?code=` điền sẵn mã; Turnstile; dòng "Admin xem được lịch sử làm bài của bạn" |
| `/forgot-password` | Quên mật khẩu: nhập email, gửi liên kết (P6-06, D-48) | Khách | Sau cờ `VITE_EMAIL_AUTH_ENABLED` (tắt: chỉ hướng dẫn liên hệ admin); Turnstile; trả lời như nhau dù email có tài khoản hay không (kể cả khi GoTrue báo quá giới hạn gửi: chỉ lỗi captcha / mạng / email sai dạng mới hiện); email gõ ở `/login` đi theo state của router, không lên URL |
| `/auth/confirm` | Xác nhận trước khi dùng link trong thư (10 §4b, D-58) | Ai có link | `?token_hash=…&type=…&email=…&next=…` xoá khỏi URL ngay; hiện rõ email đích (thiếu `email` → "Liên kết không dùng được"); chỉ gọi `verifyOtp` khi bấm nút; email của tài khoản vừa đăng nhập khác email đích → đăng xuất ngay, báo lỗi; đang đăng nhập tài khoản khác → hiện tài khoản đó, "Đăng xuất và tiếp tục" hoặc huỷ; xong thì recovery → `/reset-password` (người được mời: `/welcome`), invite → `/welcome`, magiclink / signup → `next` (chỉ đường dẫn cùng origin) hoặc `/`; link hết hạn / đã dùng → báo rõ. Cờ `VITE_EMAIL_AUTH_ENABLED` tắt: chỉ báo chưa bật |
| `/reset-password` | Đặt lại mật khẩu | Ai có link | Tới từ `/auth/confirm` sau khi dùng link recovery; hai ô mật khẩu mới; không có phiên → "Liên kết không dùng được" + nút gửi link mới (link hết hạn / đã dùng báo ngay ở `/auth/confirm`); đang đăng nhập bình thường (không qua link) → chỉ trỏ sang `/account` |
| `/welcome` | Chào mừng người được mời qua email: bắt đặt mật khẩu (D-48) | Ai có link | Tới từ `/auth/confirm` sau khi dùng link recovery do admin gửi (`admin-users` `invite` / `send-link`); tải lại giữa chừng vẫn còn form (`/auth/confirm` ghi 1 giờ trong `sessionStorage`, kèm uid); không có phiên → nhờ admin gửi lại. Tài khoản còn `sv_welcome` (chưa đặt mật khẩu) đi trang nào cũng bị đưa về đây (`PasswordSetupGuard`, trừ `/reset-password` và `/auth/confirm`) |
| `/account` | Tên hiển thị, đổi mật khẩu, theme, hình nền | Tài khoản | |
| `/me` | Tiến độ của tôi | Tài khoản | Phase 5 |
| `/s/:spaceSlug` | Trang không gian hoặc trang khoá | Theo quyền | |
| `/s/:spaceSlug/:itemSlug` | Trình xem mục | Theo quyền | Quiz có thêm `?view=setup\|play\|result\|answers` |
| `/admin` | Tổng quan | Admin | Lazy chunk |
| `/admin/spaces` | Danh sách không gian (cả nháp, riêng tư) | Admin | Lọc theo mức truy cập, trạng thái |
| `/admin/spaces/new` | Tạo không gian | Admin | |
| `/admin/spaces/:id` | Sửa không gian: tab **Thông tin · Mục · Ảnh · Truy cập · Nguy hiểm** | Admin | `?tab=`; tab Ảnh: asset dùng cho bài học (P4-06); tab Truy cập có công tắc "Cho phép nhân bản" (`allow_duplicate`, 025, D-55: chỉ chủ / admin đổi, người cùng sửa thấy dạng chỉ đọc), nút Nhân bản theo `can_duplicate_space` |
| `/admin/spaces/:id/lesson/:itemId` | Trình soạn bài học (P4-04, D-34) | Admin | `?view=preview` khi màn hẹp |
| `/admin/items/:id` | Soạn mục (theo loại) | Admin | Quiz: tab **Câu hỏi · Phần · Cài đặt · Xuất** |
| `/admin/import` | Wizard nhập bằng AI | Admin, editor | `?item=`, `?template=&step=paste` (mở từ trang onboarding) |
| `/admin/import/paper` | Trình nhập đề thi PDF + bảng đáp án SVAF (batch E, D-53, §3.8b) | Admin, editor | `?step=pdf\|prompt\|paste\|check\|preview\|save`; bước chưa vào được thì lùi về bước gần nhất vào được |
| `/admin/agent` | "Hướng dẫn AI của bạn" (Phase 7, D-54, §3.9): chọn việc, tuỳ chọn, copy prompt cho AI của mình, bước tiếp theo | Admin, editor | `?goal=<id>`; nav "AI của bạn" |
| `/admin/users` | Người dùng | Admin | Cột "Đăng ký bằng mã" |
| `/admin/users/:id` | Chi tiết người dùng: thông tin, khoá / đặt lại mật khẩu, tab **Tiến độ** (Phase 5) | Admin | |
| `/admin/invites` | Mã mời: tạo, copy link, số lượt đã dùng, ai đã dùng, thu hồi | Admin | |
| `/admin/settings` | Cài đặt site | Admin | |
| `/admin/prompts` | Mẫu prompt: sửa thân mẫu, xem trước, so với bản trong code, đặt lại mặc định (P6-08, 08 §3.1) | Admin | `?t=<id>&view=edit\|preview\|diff` |
| `/admin/trash` | Thùng rác (P6-04, D-42): mục / không gian đã xoá, ai xoá, còn bao nhiêu ngày; khôi phục (đổi slug nếu đã bị chiếm), xoá hẳn (gõ slug để xác nhận); admin mở trang là dọn file R2 trong hàng đợi | Editor, admin | `?view=items\|spaces`; xoá mục ở tab Mục hiện thanh "Hoàn tác" 10 giây (trên thanh điều hướng dưới ở màn hẹp), xoá không gian ở tab Nguy hiểm hỏi lại một lần rồi trỏ sang thùng rác |
| `/admin/audit` | Nhật ký thao tác (P6-03, D-43): ai làm gì, lúc nào, với không gian / mục nào; mở từng dòng xem diff (trước / sau, chữ dài chỉ hiện độ dài + mã băm, mật khẩu chỉ là sự kiện, hàng loạt hiện số dòng + số câu mẫu); bấm tên người làm / không gian để lọc; "Tải thêm" theo keyset. Biên tập viên xem nhật ký không gian của mình ở tab **Nhật ký** của `/admin/spaces/:id` (`?tab=audit`) | Admin | `?entity=&action=&actor=&space=&from=&to=` (ngày `YYYY-MM-DD`) |
| `/search` | Tìm kiếm toàn site (P6-10, D-45): không gian, bài học (đoạn trích + mục chứa chữ tìm, link tới heading), quiz, từng câu hỏi (mở Kho đáp án; không có câu của quiz chỉ thi), tài liệu khác; nhóm theo loại, "Xem thêm" theo trang. Nút kính lúp trên header, phím tắt `/` (không bắt khi đang gõ, có hộp thoại, đang làm bài) | Mọi người (kết quả theo quyền xem) | `?q=&type=all\|space\|lesson\|quiz\|question\|other&space=<uuid>` |
| `/help` | Hướng dẫn | Mọi người | Có mục riêng cho admin về nhập bằng AI |
| `*` | 404 | | Không gian `private` cũng hiện 404 |

## 3. Màn hình chính

### 3.1 Trang chủ

- Header: tên site, nút tìm (Phase 6), nút đăng nhập / avatar.
- "Tiếp tục học": tối đa 3 mục mở gần nhất (localStorage; Phase 5 lấy từ server), một dải liền chia ô; dưới 640px xếp thành hàng.
- Lưới thẻ không gian (3 cột từ 1024px, 2 cột từ 640px): bìa 16:9 ở trên (hoặc màu nhấn + icon), dưới là tiêu đề, mô tả 2 dòng, huy hiệu truy cập, số mục.
- Rỗng: "Chưa có tài liệu công khai". Admin thấy thêm nút "Tạo không gian".

### 3.2 Trang không gian

- Trên cùng: icon, tiêu đề, huy hiệu truy cập. Bìa + mô tả Markdown nằm cột trái 18rem từ 1024px, dưới đó nằm trên danh sách; không có cả hai thì danh sách rộng hết trang. Từ 1024px tiêu đề và cột trái ghim tại chỗ, chỉ danh sách mục cuộn (mô tả dài hơn màn hình thì cuộn riêng trong khung); màn hẹp hơn thì cả trang cuộn.
- Danh sách mục theo `group_label`, mỗi nhóm một khung có tên nhóm và số mục (một nhóm duy nhất không tên: "Nội dung"; lẫn với nhóm có tên: "Khác"); từ 640px chỉ số và tiến độ đứng ở cột phải. Mỗi mục: icon loại (quiz/bài học/PDF/HTML/link), tiêu đề, tóm tắt, chỉ số (số câu / phút đọc / số trang), tiến độ của tôi (nếu có).
- Admin: nút "Sửa", thêm mục nhanh, mục nháp hiện mờ có nhãn "Nháp".

### 3.3 Trang khoá

- Tiêu đề, mô tả, ảnh bìa (luôn công khai).
- `password`: ô mật khẩu + nút Mở. Sai: rung nhẹ + "Mật khẩu không đúng". Quá số lần: "Thử lại sau 15 phút". Nếu `members_skip_password`: dòng "Có tài khoản? Đăng nhập".
- `members`: "Tài liệu này dành cho thành viên" + nút Đăng nhập (`?next=` về đây).
- Widget Turnstile hiện kín đáo, chỉ khi cần tạo phiên ẩn danh.

### 3.4 Quiz

Bốn màn hình như `trietgk1`, giữ cùng bố cục để người quen không phải học lại:

1. **Thiết lập**: ① Chọn phần (chip, chọn nhiều) · ② Chế độ (Luyện tập / Thi thử, thẻ lớn) · ③ Tuỳ chỉnh (số câu, khoảng câu, thời gian, trộn câu, trộn đáp án) · nút **Bắt đầu →**. Có lối tắt "Làm lại N câu sai" nếu có câu sai.
2. **Làm bài**: thanh trên (thoát, tiến độ, đồng hồ, ⚑ đánh dấu); đề; phương án dạng thẻ bấm (đánh chữ A–D); điều hướng ← →; ngăn "Danh sách câu" (lưới số, mobile là bottom sheet); dòng phím tắt (ẩn trên mobile).
3. **Kết quả**: 4 ô số (Đúng / Sai / Bỏ trống / Thời gian), vòng phần trăm, nút Làm lại câu sai · Làm lại đề này · Về không gian; "Xem lại đáp án" có lọc.
4. **Kho đáp án**: 3 chế độ (Đầy đủ / Chỉ đáp án đúng / Thẻ), ô tìm không dấu, nhảy câu Ctrl K.

Thêm so với `trietgk1`: hiện **giải thích** sau khi chọn (luyện tập) hoặc ở màn xem lại (thi thử, nếu bật `showExplanationInExam`); hiển thị Markdown/KaTeX/ảnh trong đề.

**Chế độ và chấm thi (batch E, D-51).** Màn Thiết lập chỉ hiện chế độ quiz cho phép (`settings.modes`: cả hai / chỉ luyện tập / chỉ thi thử). Quiz chỉ thi thử ("quiz kín") không có lối tắt câu sai / ôn tập và chưa có đề ở màn này (D-74): thẻ Thi thử ghi "Đề chỉ hiện sau khi bấm Bắt đầu. Cần có mạng lúc bắt đầu và lúc nộp bài." Mất mạng hoặc mất phản hồi lúc bấm: lời báo hiện ngay cạnh nút Bắt đầu (không dùng toast, toast che nút trên màn rộng); tải lại trang thì lựa chọn cũ được điền lại, bấm tiếp vào đúng phiên đó. Mở lại bài mà chưa lấy được đề: màn báo lỗi có nút Thử lại, đồng hồ vẫn hiện và hết giờ vẫn tự nộp. Khách gặp quiz chỉ cho tài khoản thi thấy ghi chú kèm nút đăng nhập thay cho nút Bắt đầu.

- **Nộp bài thi**: bài gửi lên server theo phần ≤ 500 câu ("Đang gửi bài: x / n câu"), giữ trên máy cho tới khi có điểm. Mất mạng → "Chờ có mạng để chấm" (tự chấm khi có mạng, mở lại trang cũng được, nút "Thử lại ngay"); `rate_limited` → "Đợi một chút rồi chấm" kèm số giây; bị từ chối hẳn → "Không chấm được bài này" với "Thử chấm lại" / "Bỏ bài này". Còn bài đã nộp chưa có điểm thì không bắt đầu bài mới được (thẻ trên màn Thiết lập trỏ tới tình trạng chấm).
- **Bài đã nộp** (D-75, chỉ tài khoản): nút "Bài đã nộp (N)" ở màn Thiết lập (cả đề PDF; chưa nộp bài nào thì không có nút) mở danh sách `?view=history`; mỗi dòng có điểm, giờ nộp, số câu đúng, thời gian làm, nhãn nộp trễ / tự nộp / làm khi mất mạng. Bấm vào mở `?view=history&exam=<phiên>`: điểm ở đầu, dưới là màn xem lại (quiz thường: bộ lọc; đề PDF: đề cạnh phiếu trả lời), chỉ đọc. Câu đã bị gỡ khỏi quiz, hoặc được sửa đáp án sau khi nộp (điểm giữ theo đáp án lúc nộp), có một dòng báo dưới điểm. Trang `/me` có mục "Bài thi đã nộp" với 5 bài mới nhất và nút xem thêm. Bài mở từ đây mang `&from=me`: đường dẫn đầu trang đưa về `/me` (không phải không gian) và không có nút về danh sách của quiz.
- **Cố định thời gian (D-68)**: tab Cài đặt của quiz có "Thời gian thi thử": "Người học tự chọn" (số phút chỉ là gợi ý) hoặc "Cố định" (bắt buộc nhập số phút). Quiz cố định: màn Thiết lập hiện "N phút, cố định" thay cho hàng chọn phút; mất mạng thì không bắt đầu được; bài dở không bỏ được, giờ chạy tiếp khi thoát trang; hết giờ tự nộp ở mọi màn; chưa lưu được câu trả lời thì hiện một dòng báo trên bài. Server nộp thay thì nhãn "Hết giờ, đã tự nộp" có chú thích chỉ chấm câu đã lưu. Đồng hồ của mọi bài thi có giờ đều chỉnh theo server.
- **Kết quả / xem lại theo công tắc `showExplanationInExam`** (tab Cài đặt, mặc định tắt, đọc mỗi lần xem): bật → đúng / sai, đáp án đúng, giải thích, điểm từng phần của **mọi câu trong lần nộp, kể cả câu bỏ trống**; tắt → chỉ điểm tổng và lựa chọn của mình (một dòng giải thích "Người soạn chưa cho xem đáp án…"), không đúng / sai từng câu. Nhãn "Nộp trễ" / "Làm khi mất mạng" kèm gợi ý khi phiên có cờ `late` / `time_unverified`. Luyện tập luôn hiện đáp án và giải thích ngay.
- **Kho đáp án**: quiz chỉ thi không có kho (D-73): không có nút, link `?view=bank` về Thiết lập, Ctrl K không mở gì; người sửa được quiz vẫn có. Quiz chỉ luyện tập (và người sửa được) → đầy đủ; quiz cả hai bật "Cho người học xem toàn bộ kho đáp án" (`openBank`, D-66) → đầy đủ cho mọi người mở được quiz, khoá khi đang thi dở; còn lại → theo công tắc `showExplanationInExam`: bật thì chỉ hiện đáp án của câu đã có trong một bài thi đã nộp ("Đáp án mở sau khi bạn nộp một bài thi có câu này"), tắt thì kho chỉ có câu hỏi. Với quiz "cả hai" đây chỉ là luật giao diện (luyện tập vẫn cho xem đáp án). Đang thi thử dở thì kho bị khoá (màn "Đang thi thử dở" + nút Tiếp tục).
- Đề, phương án, lời giải vẽ ảnh `asset:` và khối Mermaid (D-52). Ảnh chỉ có trong lời giải của quiz kín chỉ tải được sau khi nộp, khi công tắc bật.

### 3.4b Đề thi PDF (batch E, D-53)

- Mục quiz có đề PDF mở trang người học riêng (`PaperExamPage`, chunk lười): màn bắt đầu ("{n} câu · đề PDF {p} trang", cách làm, "Bắt đầu thi" / "Bắt đầu luyện tập" theo chế độ quiz cho phép), rồi **PDF cạnh phiếu trả lời** từ `lg`; dưới `lg` một bộ chuyển "Đề · Phiếu trả lời (x/n)" (`?pane=paper|sheet`). Đề chưa có bảng đáp án vẫn đọc được PDF, kèm ghi chú.
- Phiếu trả lời: mỗi câu một dòng "Câu {nhãn}" theo đúng thứ tự trên đề (không trộn câu, không trộn phương án), ô tròn A, B, C… (`radiogroup` / `checkbox`), Đ / S cho đúng sai, ô chữ cho trả lời ngắn; nút "tr. N" mở trang của câu trong PDF. Phím mũi tên chuyển giữa các ô, Space / Enter tô, Delete xoá. Vùng chạm ≥ 44px dưới 640px.
- Nộp và xem lại như thi thử thường (chấm ở server, công tắc). Xem lại khi công tắc bật tô ô đúng / sai, "Đáp án: …", giải thích; tắt thì chỉ lựa chọn của mình, không ô nào có dấu đúng. "Làm lại câu sai (N)" (công tắc bật) mở một bài thi mới trên câu sai + bỏ trống (tính vào giới hạn thi).

### 3.5 Bài học

- Desktop: mục lục cố định bên trái, nội dung giữa, công cụ phải (cỡ chữ, theme, tìm).
- Mobile: mục lục trong bottom sheet (nút nổi), thanh tiến độ đọc mảnh trên cùng.
- Nhớ vị trí theo heading gần nhất. Mở lại thì hỏi "Đọc tiếp từ *Câu 3*?".

### 3.5b Bài học: trang A4, đọc to, dấu trang (Phase 6, D-39)

- **Dạng trang A4** (P6-13): bài có `layout = 'paged'` (hoặc người đọc bấm nút sách trên thanh công cụ, ≥ 640px) hiện thành các tờ A4 (794 × 1123 px ở 96 dpi, lề 15 mm) trên nền tối, cắt theo dòng `<!-- pagebreak -->` (bỏ qua dòng nằm trong khối code). Tờ thu nhỏ bằng CSS `zoom` cho vừa khung; dưới 640px tờ co giãn theo bề ngang (không thu nhỏ chữ). Lựa chọn nằm trên URL `?layout=paged|flow` (chỉ ghi khi khác mặc định của bài, giữ `#heading`). Id heading vẫn là slug của cả bài (heading trùng tên ở hai tờ ra `h-x` / `h-x-1`), nên mục lục, dấu trang, nhớ vị trí và link `#` không đổi giữa hai dạng. Link tham chiếu (`[chữ][nhãn]`) và chú thích (`[^1]`) định nghĩa ở tờ khác vẫn hoạt động: mỗi tờ kèm mọi định nghĩa của bài; chú thích hiện ở cuối tờ dùng nó, đánh số lại từ 1 mỗi tờ (như sách in), id chú thích từ tờ 2 có tiền tố theo tờ. Dưới 640px nút sách trên thanh công cụ bị ẩn (hết chỗ): bài có ngắt trang có nút "Dạng trang A4" ngay dưới tiêu đề.
- **Hai tờ cạnh nhau**: nút tuỳ chọn chỉ hiện ở ≥ 1280px, lưu trong pref đọc của máy.
- **In / Lưu PDF**: nút trên thanh dạng trang gọi `window.print()`; `@media print` đặt `@page { size: A4; margin: 15mm }`, mỗi tờ một trang giấy (`break-after: page`, tờ cuối thì không), ẩn thanh công cụ / mục lục / nút nổi, bỏ `zoom`, bỏ viền và bóng.
- **Đọc to** (P6-15): nút loa trên thanh công cụ (chỉ hiện khi trình duyệt có Web Speech). Đọc từ heading đang xem, câu đang đọc được tô bằng CSS Custom Highlight (trình duyệt cũ: thuộc tính dự phòng). Thanh "Đọc to" có phát / tạm dừng / đọc lại từ đầu, tốc độ 0.75–2× (lưu trong pref), dừng. Chọn giọng `vi-VN` (ưu tiên giọng cục bộ); không có giọng tiếng Việt thì báo một dòng và vẫn đọc bằng giọng mặc định. Bỏ qua khối code, nút, icon; công thức đọc bằng `aria-label`; ảnh đọc `alt`; khối `details` đóng chỉ đọc tiêu đề. Ẩn tab hoặc lỗi máy đọc là dừng nhưng giữ thanh, nút "Đọc tiếp" đọc lại từ câu đang đọc; đổi tốc độ lúc tạm dừng thì áp khi đọc tiếp. Đổi dạng trang / liền mạch, chuyển sang bài khác, hoặc nội dung bài đổi là tắt đọc.
- **Dấu trang** (P6-17): bài học đánh dấu theo heading đang xem (tên = chữ heading, hoặc "Đầu bài"); PDF đánh dấu theo trang. Nút đánh dấu trên thanh công cụ (PDF dưới 640px: nằm trong hộp danh sách để thanh không tràn 375px), hộp "Dấu trang" liệt kê theo thứ tự trong bài, bấm để nhảy, xoá từng cái. Heading đã bị đổi tên / xoá thì mở đầu bài kèm một dòng báo; trang vượt quá số trang thì về trang cuối. Tài khoản lưu trên server (bảng `annotations`, chỉ chính chủ thấy); khách lưu trên máy (localStorage), không đồng bộ. Lúc còn đang đọc phiên đăng nhập, nút dấu trang bị khoá (chưa biết là khách hay tài khoản: không hiện dấu trang trên máy, không ghi nhầm chỗ). Danh sách mọi dấu trang của tôi (`my_bookmarks`) dành cho trang /me của W9.

### 3.5c Tô sáng, ghi chú, nét vẽ (Phase 6, P6-14, D-39)

- **Bài học**: chọn chữ trong bài là hiện ô nổi (5 màu tô, "Thêm ghi chú"); bấm vào đoạn đã tô để đổi màu, sửa / xoá ghi chú, xoá. Chọn bằng bàn phím (Shift + mũi tên) cũng mở ô nổi và focus nhảy vào nút màu đầu tiên (chọn bằng chuột / ngón tay thì không lấy focus); các nút trong ô là nút thật, Esc đóng ô nổi, Esc trong ô soạn ghi chú chỉ đóng ô soạn; nút ≥ 44px dưới 640px. Sửa đoạn đã tô bằng bàn phím đi qua bảng Ghi chú (đổi màu, sửa, xoá ngay trong danh sách). Neo bằng trích dẫn (`quote` + 32 ký tự trước / sau, cắt trong mục + slug heading + `offset`); mở lại thì tìm trong mục của heading trước rồi cả bài, trích dẫn trùng nhiều chỗ thì chọn theo chữ trước / sau, bài bị sửa nhẹ (chỉ đầu hoặc cuối trích dẫn còn khớp) vẫn bám được. Vẽ bằng CSS Custom Highlight API (`::highlight(sv-annot-<màu>)`, ghi chú thêm gạch chân); trình duyệt không có (Firefox < 140, Safari < 17.2) thì vẽ khung màu đặt tuyệt đối trong một lớp phủ riêng `[data-annot-overlay]` ở cuối thân bài, đặt lại khi bố cục đổi; **không bọc / tách text node** (React quản lý chúng: bọc `<mark>` làm lần render sau lặp chữ hoặc sập). Màu ở tệp CSS tĩnh `annotations.css` nạp cùng chunk trình đọc (không chèn `<style>` lúc chạy). Đoạn không còn tìm thấy **không bị bỏ**: nằm ở nhóm "Không còn tìm thấy trong bài" của bảng Ghi chú, kèm trích dẫn để xoá tay.
- **Bảng "Ghi chú"**: ≥ 640px mở bằng nút trên thanh công cụ (ngăn kéo bên phải); dưới 640px là nút nổi góc dưới trái (chỉ hiện khi đã có ghi chú hoặc có ghi chú khách chờ chuyển) và bottom sheet. Nút mở bảng (cả nút bút dạ của PDF) có chấm báo khi có ghi chú khách chờ chuyển. Liệt kê theo thứ tự trong bài, bấm để cuộn tới và nháy đoạn đó; cuối bảng là "Xoá mọi ghi chú của mục này" (RPC `delete_my_annotations`, có xác nhận).
- **PDF**: nút bút dạ trên thanh công cụ mở thanh phụ "Công cụ ghi chú" (bút, tẩy, màu bút, bảng Ghi chú). Nút tải về luôn ở thanh chính; dưới 640px thanh chính thu khe còn 2px, ô số trang 44px để đủ 7 nút ở 375px. Chế độ thường: lớp chữ trong suốt trên mỗi trang để chọn, tô thành các khung chuẩn hoá 0..1 theo trang (gộp theo dòng, ≤ 50 khung). Bút: canvas phủ từng trang, nét được giản lược Ramer–Douglas–Peucker, lưu toạ độ 0..1 (`{ v: 1, width, points }`, ≤ 64 KB mỗi nét; quá thì báo vẽ ngắn hơn); vẽ lại bằng SVG nên phóng to vẫn nét. Khi bật bút, ngón tay vẽ chứ không cuộn: thanh phụ có dòng nhắc, dưới 640px dòng nhắc thành một hàng riêng chỉ hiện khi đang bút / tẩy. Canvas vẽ cùng trần điểm ảnh với canvas trang (`MAX_CANVAS_PIXELS`). Tẩy: bấm / kéo qua nét là xoá cả nét. Nét vẽ chỉ có ở PDF.
- **Khách**: lưu trên máy (localStorage `sv:annot:v1:guest:<itemId>`, cùng schema zod, ≤ 500 mỗi mục); bảng Ghi chú nhắc "chỉ lưu trên trình duyệt này". Đăng nhập rồi mở lại mục có ghi chú trên máy thì hiện "Chuyển vào tài khoản" / "Để sau" (để sau = không hỏi lại trong phiên).
- **/me**: hai mục "Dấu trang" (`my_bookmarks`) và "Ghi chú của tôi" (`my_annotations` loại tô sáng / ghi chú, nhóm theo mục, bấm để mở đúng heading / trang), cùng nút "Xoá mọi ghi chú và dấu trang". Chỉ hiện với tài khoản.

### 3.6 PDF

Mục PDF phủ cả cửa sổ như trình xem PDF của Edge (D-65): không header, BottomNav hay lề; tài liệu chạm mép màn hình. Thanh công cụ sát mép trên có nút quay lại không gian, nút thanh bên, tên mục (kèm nhãn "Nháp") rồi tới các công cụ; dưới 768px nút quay lại và tên mục là một hàng riêng phía trên. Mở ra ở mức vừa chiều ngang nhưng không quá 150%. Phím tắt (PageUp / PageDown, Ctrl+F, + / −) và phím cuộn chạy ngay, không cần bấm vào tài liệu. Lúc đang tải hoặc lỗi vẫn có thanh trên với nút quay lại. PDF trong đề thi và phần xem trước ở quản trị giữ dạng khung.

Thanh công cụ như `nmthck1` nhưng gọn: thanh bên (mục lục / ảnh thu nhỏ), trang `x / n`, phóng to/thu nhỏ/vừa khung, tìm, toàn màn hình, tải về (nếu cho phép). Mobile: vuốt dọc, chụm để phóng.

### 3.6b Admin: khung chung (D-62)

Menu trái chia nhóm (Tổng quan · Nội dung · AI và prompt · Tài khoản · Hệ thống), nhóm gập được; thanh trên có nút thu gọn menu, breadcrumb "Nhóm › Mục", tìm kiếm, giao diện, tài khoản. Từ 1280px menu rộng 224px hoặc thu còn 56px; 1024–1279px luôn 56px; dưới 1024px là hộp mở từ nút ☰. Trang admin không tự đặt bo góc / chiều cao riêng: dùng `rounded-*`, `Button`, `TextField`… như thường, bo góc theo token chung (D-63), `data-shell="ops"` hạ `--control-h` xuống 32px. Thêm mục = thêm một dòng vào `ADMIN_NAV` kèm `group`.

### 3.7 Admin: soạn quiz

- **Tab Cài đặt** (batch E): chọn chế độ (Cả hai · Chỉ luyện tập · Chỉ thi thử, mỗi lựa chọn có gợi ý); quiz "cả hai" có ghi chú "luyện tập vẫn cho xem đáp án, muốn giữ kín thì chọn Chỉ thi thử"; chuyển một quiz đã có lượt làm sang Chỉ thi thử thì cảnh báo không thu hồi được đáp án đã lộ. Công tắc "Sau khi nộp bài thi: cho xem đáp án và giải thích" (ẩn với quiz chỉ luyện tập) và "Chỉ tài khoản được thi" (mặc định bật với quiz chỉ thi thử / đề PDF). Tab **Đề PDF** (chỉ hiện khi quiz có đề PDF): xem / thay / gỡ file đề, mở trình nhập đề PDF. Tab **Thống kê** của quiz kín lấy câu sai từ phiên thi, thêm dòng đếm bài nộp trễ / làm khi mất mạng khi có.
- Trình soạn câu: nút chèn ảnh (tải vào thư mục của quiz, chèn `![…](asset:tên)`), xem trước vẽ ảnh và Mermaid; lời giải của quiz chỉ thi gọi ảnh dùng chung thì cảnh báo `W_SHARED_EXPLANATION_ASSET`.
- Cột trái: danh sách phần (kéo thả, đổi tên, thêm).
- Giữa: danh sách câu của phần, ô tìm, lọc (loại, thẻ, ⚠️ có cờ), chọn nhiều để chuyển phần / xoá / gắn thẻ.
- Phải (hoặc modal trên mobile): trình soạn câu: đề (CodeMirror Markdown + xem trước), phương án (kéo thả, đánh dấu đúng bằng ô tích/radio theo loại), giải thích, thẻ, độ khó, nguồn, khoá thứ tự.
- Nút lớn **Nhập bằng AI** ở đầu trang.

### 3.8 Admin: wizard nhập bằng AI

Thanh bước 1–7 (xem [08](08-ai-import-assistant.md)). Bước 3 là quan trọng nhất về trải nghiệm: nút Copy to, đổi thành "Đã copy ✓", hướng dẫn ngắn cách đính kèm file vào AI (không gắn với một nhà cung cấp, D-54). Bước 1 có ô lựa chọn dẫn sang đề thi PDF và trang onboarding. Bước Kiểm tra có bảng "Ảnh cần tải lên" (đối chiếu danh sách AI ghi với các `asset:`, tải ảnh vào thư mục của quiz, đổi tên khi trùng ảnh của mục khác).

### 3.8b Admin: nhập đề thi PDF (batch E, D-53)

Route `/admin/import/paper`, sáu bước trên URL: **PDF** (chọn file ≤ 50 MB, đọc số trang bằng pdf.js) → **Prompt** (mẫu `pdf-exam-key`) → **Dán** bảng đáp án SVAF → **Kiểm tra** (lỗi / cảnh báo SVAF, bảng "Trang đáp án": file còn `answerPages` thì **chặn Lưu** cho tới khi bấm "Bỏ các trang này" (pdf-lib, chạy trên máy, chunk lười) hoặc tích xác nhận) → **Xem trước** (PDF cạnh phiếu trả lời) → **Lưu** (tạo mục nháp → chế độ "chỉ thi thử" → tải PDF → gắn đề → nhập đáp án; xong có "Hoàn tác" như wizard). Bản nháp (trừ file PDF, không bao giờ vào localStorage) giữ trên máy theo phạm vi `?item=` / `?space=`, tách khỏi nháp của wizard.

### 3.9 Admin: "Hướng dẫn AI của bạn" (Phase 7, D-54)

Route `/admin/agent` (nav "AI của bạn", thẻ ở trang Tổng quan, liên kết ở bước Copy prompt của wizard). Bốn bước trên một trang: **1. Chọn việc** (8 mục tiêu chia ba nhóm: Quiz, Bài học, Đề thi PDF và file PDF; `?goal=`) → **2. Tuỳ chọn** (form của mẫu, bỏ tuỳ chọn mục tiêu cố định) → **3. Copy prompt** (lời dặn chung + thân mẫu, ≤ 24 000 ký tự để dán được nguyên văn) → **4. Đưa kết quả về**: mục tiêu quiz / bài học mở wizard ở bước Dán; "bảng đáp án cho đề PDF" và "tạo đề thi PDF kèm đáp án" mở trình nhập đề PDF; "tạo file PDF để đọc" trỏ tới tab Mục của không gian để thêm mục PDF. AI trả "KHÔNG TẠO ĐƯỢC PDF" thì trang gợi ý mục tiêu thay thế (bài học / soạn câu hỏi). Không có lời gọi API nào.

## 4. Hệ thống thành phần

Mang từ shiftboard sang (viết lại gọn, không copy nguyên):

| Thành phần | Luật |
| --- | --- |
| `Modal` | Mọi hộp thoại. Mobile thành bottom sheet. Hiệu ứng ra/vào bằng CSS + `useExitAnimation` |
| `Select`, `Checkbox`, `Radio`, `Switch` | Không dùng control gốc của trình duyệt cho các loại này |
| `Toast` qua `useNotify()` | Kết quả của mọi thao tác ghi. Lỗi giữ form mở; thành công đóng form. Dưới 640px nằm dưới thanh trên (đáy màn hình là chỗ nút chính), từ 640px ở góc dưới phải |
| `Tooltip` qua `data-tooltip` | Không dùng thuộc tính `title` |
| `Markdown` | Một component duy nhất render Markdown, cấu hình plugin ở một chỗ |
| `EmptyState`, `LoadError`, `PageSkeleton` | Trang nào cũng có ba trạng thái: đang tải, lỗi, rỗng |
| `ConfirmDialog` | Xác nhận thao tác nguy hiểm; hành động không hoàn tác được thì bắt gõ lại tên |
| `CommandPalette` (Ctrl K) | Admin: nhảy tới không gian / mục; quiz: nhảy tới câu |
| `ScrollArea`, `PageScrollbar` | Thanh cuộn tự vẽ (D-61). Mọi khung `overflow-*-auto` mới dùng `ScrollArea` (`axis`, `rootClassName` cho bố cục, `className` cho khung cuộn). Phần tử cố định chạm mép phải màn hình mang `data-scrollbar-avoid="top"` / `"bottom"` để thanh cuộn trang né |

## 5. Theme và màu

- Biến màu Tailwind định nghĩa lại dưới `[data-theme='dark']` trong `index.css`. **Không** rải `dark:` trong component (luật shiftboard).
- Bảng màu nhấn cố định (`PALETTE` ở `lib/colors.ts`): indigo, emerald, rose, amber, sky, violet, teal, orange. Class viết nguyên chuỗi, không ghép `bg-${x}-500`.
- Màu giao diện (D-60, D-63): nền / bề mặt / viền ngả xanh đá, một màu nhấn xanh mực (`--accent`) chỉ cho thao tác chính, lựa chọn và con số quan trọng; đỏ (`--danger`) cho sai. Không nền chuyển màu, không phát sáng. Bìa không ảnh: nền `soft` của màu không gian + icon màu `text` (không gradient). Tiêu đề tối đa `font-semibold`; nhãn nhóm viết thường. Chữ cái phương án quiz là ô tô tròn kiểu phiếu trả lời (câu nhiều đáp án: ô vuông bo góc).
- Bo góc (D-63): 2–6px, đặt bằng `--radius-*` ở `:root` nên cứ dùng `rounded-md` / `lg` / `2xl`. `rounded-full` chỉ cho thứ vốn tròn (avatar, radio, công tắc, thanh tiến độ, chấm màu, số bước), không dùng cho chip hay huy hiệu.
- Script chống nháy `public/theme-init.js`, nạp đồng bộ trong `<head>` của `index.html`, đọc `localStorage['sv.theme']` trước khi React chạy. Là file ngoài chứ không inline vì CSP chặn script inline.
- Màu đúng / sai trong quiz phải phân biệt được cả khi mù màu: kèm icon ✓ / ✗, không chỉ dựa vào xanh/đỏ.
- Hình nền (D-78, `src/features/wallpaper/`): mở từ menu của nút giao diện trên header (mục "Hình nền…") hoặc `/account`. `WallpaperLayer` là lớp cố định dưới mọi nội dung: ảnh, rồi lớp `--bg` phủ lên theo độ phủ. Khi đang hiện thì `<html>` có `data-wallpaper`, `--muted` đậm hơn để chữ phụ đạt AA ở độ phủ mặc định. Thanh dính cần nền thì dùng `in-data-wallpaper:` để chuyển sang nền trong mờ thay vì mảng đặc. Không in ra giấy.

## 6. Chữ và ngôn ngữ

- Mọi chuỗi qua `t()`. Từ điển `vi` (`src/i18n/vi/<part>.ts`, đăng ký ở `vi/parts.ts`) là nguồn của `TranslationKey`.
- Hai ngôn ngữ: tiếng Việt (mặc định, nạp sẵn) và tiếng Anh (Phase 6, [D-49](12-decisions.md)). Từ điển `en` cùng cấu trúc part (`src/i18n/en/`), kiểu `Record<TranslationKey, string>` nên thêm khoá `vi` mà quên `en` là `tsc` hỏng; tải lười thành chunk riêng. Hướng dẫn dịch + bảng thuật ngữ: `src/i18n/en/TRANSLATING.md`.
- Chọn ngôn ngữ: khách bấm nút đổi ngôn ngữ trên header (hiện mã đang dùng, VI / EN; bấm là đổi), tài khoản đổi trong menu avatar; không còn chân trang (2026-12); lựa chọn lưu ở `localStorage['sv.lang']`, lần đầu vào gợi ý theo ngôn ngữ trình duyệt. `<html lang>` đổi theo. Đổi ngôn ngữ dựng lại giao diện tại chỗ (URL, đăng nhập giữ nguyên); trang có thay đổi chưa lưu thì hỏi trước.
- Số nhiều tiếng Anh viết trong chuỗi: `{count|# question|# questions}`. Ngày giờ, số qua `lib/format.ts` theo ngôn ngữ đang hiển thị (`vi-VN` / `en-GB`). Không gọi `t()` ở cấp module (chuỗi sẽ không đổi theo ngôn ngữ).
- Không dịch: nội dung người dùng, mẫu prompt AI và tên mẫu, định dạng SVQF / SVLF / SVAF, từ khoá gõ cho Claude ("tiếp", "trích quiz"), ảnh chụp trong /help. Trang /help có đủ hai ngôn ngữ (các mục là chuỗi `t()`).
- Chuỗi tiếng Anh thường dài hơn: kiểm ở 375px cả hai theme sau khi thêm chuỗi (nút, tab, nhãn huy hiệu không được tràn hay bị cắt).
- Font: system stack (`"Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) như `nmthck1`, hiển thị tiếng Việt tốt, không tải font ngoài. KaTeX dùng font riêng của nó (tải lười).
- Văn phong: ngắn, thân thiện, xưng "bạn". Nút là động từ ("Bắt đầu", "Lưu", "Mở khoá"). Tiếng Anh: sentence case, gọi người dùng là "you".

## 7. Trợ năng

- Đạt WCAG 2.1 AA: tương phản, focus thấy rõ (`:focus-visible`), điều hướng bằng bàn phím mọi nơi.
- Quiz: phương án là `role="radio"` / `checkbox` trong `radiogroup`, đọc được bằng trình đọc màn hình; đồng hồ đếm ngược có `aria-live="polite"` báo mỗi 5 phút và lúc còn 1 phút.
- Tôn trọng `prefers-reduced-motion`.
