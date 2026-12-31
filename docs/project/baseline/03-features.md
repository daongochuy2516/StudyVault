# 03 · Đặc tả tính năng

Mỗi tính năng có mã `F-xx` và phase dự kiến. Phase lấy theo [roadmap](../plan/00-roadmap.md). Ưu tiên: **M** = bắt buộc cho MVP, **S** = nên có, **C** = có thì tốt.

## 1. Tài khoản và phiên

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-01 | Đăng nhập email + mật khẩu (Supabase Auth) | M | 1 |
| F-02 | Đăng xuất; nhớ phiên giữa các lần mở | M | 1 |
| F-03 | Quên mật khẩu / đặt lại qua email | S | 1 |
| F-04 | Đổi tên hiển thị, đổi mật khẩu ở trang tài khoản | M | 1 |
| F-05 | Admin tạo tài khoản (email + tên + mật khẩu tạm) qua Edge Function `admin-users` | M | 1 |
| F-06 | Admin mời qua email (magic link) | C | 6 |
| F-07 | Đăng ký bằng **mã mời** (`/signup?code=`), công tắc `signup_enabled` trong Cài đặt (D-18) | M | 1 |
| F-07b | Admin quản lý mã mời: tạo (ghi chú, số lượt, hạn), copy link, xem ai đã dùng, thu hồi | M | 1 |
| F-08 | Phiên ẩn danh tự tạo khi khách mở khoá không gian có mật khẩu | M | 1 |
| F-09 | Sau đăng nhập quay về đúng trang đang xem (`?next=`) | M | 1 |

## 2. Không gian và mục

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-10 | CRUD không gian: slug, tiêu đề, mô tả (Markdown), ảnh bìa (ảnh tĩnh thu nhỏ thành WebP; GIF giữ nguyên, ≤ 3 MB), màu nhấn, biểu tượng | M | 1 |
| F-11 | Trạng thái `draft` / `published`; nháp chỉ admin (và editor được giao) thấy | M | 1 |
| F-12 | Mức truy cập `public` / `password` / `members` / `private`, cờ `listed` (hiện ở trang chủ hay không) | M | 1 |
| F-13 | Đặt / đổi / gỡ mật khẩu; thời hạn quyền mở khoá (mặc định 30 ngày) | M | 1 |
| F-14 | CRUD mục, 5 loại: `quiz`, `lesson`, `pdf`, `html`, `link` | M | 1–4 |
| F-15 | Sắp xếp mục kéo thả; nhãn nhóm mục (`group_label`) | M | 1 |
| F-16 | Mục ở trạng thái nháp trong không gian đã xuất bản | M | 1 |
| F-17 | Nhân bản không gian / mục (D-44). Công tắc "cho phép nhân bản" theo không gian (D-55, mặc định tắt): tắt thì chỉ chủ không gian hoặc admin nhân bản (kể cả trong cùng không gian), bật thì người cùng sửa cũng được | C | 6 |
| F-18 | Xoá mềm (thùng rác 30 ngày) cho không gian và mục | S | 6 |
| F-19 | Mức `restricted`: chỉ tài khoản được mời vào không gian (thêm theo email ở tab Thành viên hoặc mã mời gắn không gian); vai trò `editor` tạo không gian và cùng sửa không gian được mời (D-36) | S | 6 |

## 3. Quiz: trình làm bài

Mục tiêu tối thiểu là **ngang `trietgk1`** (danh sách đối chiếu chi tiết ở [14-legacy-reference.md](14-legacy-reference.md)).

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-30 | Màn thiết lập: chọn phần (một/nhiều/tất cả), chế độ, số câu (20/40/50/60/100/tất cả, hoặc tự nhập), khoảng câu, thời gian, trộn câu, trộn phương án | M | 2 |
| F-31 | Chế độ **Luyện tập**: chọn là biết đúng/sai, hiện giải thích, bỏ qua được | M | 2 |
| F-32 | Chế độ **Thi thử**: đếm giờ, nộp bài, tự nộp khi hết giờ | M | 2 |
| F-32b | **Thi chấm ở server** (D-51): quiz chỉ thi không gửi đáp án tới trình duyệt trước khi nộp; sau khi nộp đáp án + lời giải mọi câu của lần nộp chỉ hiện khi người soạn bật công tắc (tắt: chỉ điểm và lựa chọn của mình); chỉ tài khoản được thi theo mặc định; giới hạn số lần thi; nộp được khi mạng chập chờn (giữ bài, gửi lại). Đề chỉ giao khi bấm Bắt đầu, lúc đó phải có mạng (D-74) | M | 6 (batch E) |
| F-32c | **Đề thi PDF** (D-53): người học đọc file PDF của đề cạnh phiếu trả lời (ô tròn theo số câu), server chấm | S | 6 (batch E) |
| F-33 | Không trộn phương án ở câu có `lockOptions` (ví dụ "Tất cả đều đúng") | M | 2 |
| F-34 | Đánh dấu câu (⚑), lưới điều hướng câu (đã làm / đánh dấu / hiện tại) | M | 2 |
| F-35 | Phím tắt: 1–4 / A–D chọn, Enter / → câu tiếp, ← câu trước | M | 2 |
| F-36 | Màn kết quả: đúng / sai / bỏ trống / thời gian; làm lại câu sai; làm lại đề | M | 2 |
| F-37 | Xem lại đáp án có lọc Tất cả / Sai / Bỏ trống / Đúng | M | 2 |
| F-37b | Xem lại mọi bài thi đã nộp trên mọi thiết bị (D-75): danh sách ở trang quiz và trang `/me`, mở từng bài kèm điểm, lựa chọn, và đáp án khi người soạn cho xem; chỉ tài khoản | M | 6 |
| F-38 | Kho đáp án: Đầy đủ / Chỉ đáp án đúng / Thẻ lật, theo thứ tự gốc, không trộn. Chỉ có ở quiz cho luyện tập (D-73) | M | 2 |
| F-39 | Nhảy tới câu (Ctrl K), tìm không dấu, tô sáng từ khớp | M | 2 |
| F-40 | Lưu phiên đang làm, mở lại thì hỏi tiếp tục | M | 2 |
| F-41 | Tập câu đã sai (localStorage cho khách; server cho thành viên ở Phase 5) | M | 2 / 5 |
| F-42 | Xuất / nhập dữ liệu học ra JSON (cho khách) | S | 2 |
| F-43 | Loại câu: `single`, `multiple`, `true_false` | M | 2 |
| F-44 | Loại câu: `short_text` (điền đáp án ngắn, so khớp không dấu, không phân biệt hoa thường, gộp khoảng trắng; client và server chấm cùng một luật, bộ mẫu chung trong `supabase/tests/013_srs.test.sql`; câu trả lời ≤ 500 ký tự) | C | 6 |
| F-45 | Đề, phương án, giải thích hỗ trợ Markdown + KaTeX + ảnh + code; Mermaid và ảnh `asset:` của quiz (batch E, D-52; ảnh chỉ ở lời giải của quiz chỉ thi mở sau khi nộp) | M | 2 / 6 |
| F-46 | Lọc theo thẻ (`tags`) và độ khó | S | 5 |
| F-47 | Ôn tập ngắt quãng (spaced repetition) cho tài khoản: SM-2 chấm nhị phân trên `question_stats` (D-38); thẻ "Ôn tập đến hạn (N)" ở màn Thiết lập (`?preset=due`), "Lần ôn tới" ở màn kết quả, thẻ "Hôm nay cần ôn" ở `/me` | C | 6 |

## 4. Quiz: soạn và quản lý

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-50 | Danh sách câu theo phần, tìm, lọc theo loại / thẻ / "có cảnh báo" | M | 2 |
| F-51 | Trình soạn câu hỏi: đề, phương án (thêm/xoá/kéo), đáp án, giải thích, thẻ, độ khó, nguồn, khoá thứ tự | M | 2 |
| F-52 | CRUD phần; chuyển câu giữa các phần; đánh số lại | M | 2 |
| F-53 | Cài đặt quiz: chế độ được phép (cả hai / chỉ luyện tập / chỉ thi thử), thời gian mặc định, sau khi nộp có cho xem đáp án và giải thích không, chỉ tài khoản được thi (batch E) | M | 2 / 6 |
| F-54 | Xuất quiz ra SVQF JSON (sao lưu, chuyển site) | M | 2 |
| F-55 | Nhập SVQF JSON từ file / dán | M | 3 |
| F-56 | Nhập dữ liệu cũ `window.QUIZ_DATA` | M | 2 |
| F-57 | Phát hiện câu trùng (đề giống nhau sau khi chuẩn hoá) | S | 3 |
| F-58 | Chèn ảnh trong trình soạn câu (tải vào thư mục của quiz), xem trước ảnh / Mermaid | S | 6 (batch E) |
| F-59 | Trình nhập đề thi PDF: chọn PDF, prompt bảng đáp án SVAF, kiểm tra, cắt trang đáp án trên máy, lưu thành quiz chỉ thi (D-53) | S | 6 (batch E) |

## 5. Trợ lý nhập liệu AI

Đặc tả đầy đủ ở [08-ai-import-assistant.md](08-ai-import-assistant.md).

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-60 | Thư viện mẫu prompt theo loại: trích quiz, sinh quiz, bài học, bóc đáp án, giải đề; batch E thêm bảng đáp án đề PDF (`pdf-exam-key`) và file PDF (`pdf-document`) | M | 3 / 6 |
| F-61 | Tuỳ chọn điền vào prompt: số câu, độ khó, ngôn ngữ, có giải thích, giữ thứ tự, chia phần | M | 3 |
| F-62 | Nút Copy prompt + hướng dẫn từng bước dán vào AI của người dùng (không gắn nhà cung cấp, D-54) | M | 3 |
| F-63 | Ô dán kết quả: tự bóc khối ```json, chấp nhận nhiều lần dán nối tiếp (chia lô) | M | 3 |
| F-64 | Kiểm tra theo schema (zod): lỗi chặn + cảnh báo, chỉ rõ phần/câu/trường | M | 3 |
| F-65 | Sửa tại chỗ trong bảng xem trước | M | 3 |
| F-66 | Sinh **prompt sửa lỗi** từ danh sách lỗi để dán lại cho AI | M | 3 |
| F-67 | Xem trước bằng chính trình làm quiz / trình đọc bài học | M | 3 |
| F-68 | Lưu: thêm vào phần có sẵn / tạo phần mới / thay thế toàn bộ | M | 3 |
| F-69 | Tải **file hướng dẫn chung cho AI** (.md, v6 trung lập nhà cung cấp; trước là Claude Project instructions) và Skill để dùng lại không phải dán prompt mỗi lần | S | 3 |
| F-70 | Lịch sử nhập (ai, lúc nào, bao nhiêu câu, bản gốc) để hoàn tác | S | 6 |
| F-71 | ~~Gọi Claude API ngay trong web (Edge Function)~~: thay bởi F-72 (D-54) | — | — |
| F-72 | Trang **"Hướng dẫn AI của bạn"** `/admin/agent`: chọn việc (8 mục tiêu), tuỳ chọn, copy prompt trung lập cho AI của mình, bước tiếp theo (wizard / trình nhập đề PDF / thêm mục PDF); không API trả phí | S | 7 |

## 6. Bài học (lesson)

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-80 | Trình soạn Markdown (CodeMirror) chia đôi soạn / xem trước, cuộn đồng bộ | M | 4 |
| F-81 | Hiển thị: GFM (bảng, danh sách việc), KaTeX, tô màu code, Mermaid, callout `> [!NOTE]`, khối gập | M | 4 |
| F-82 | Ảnh: dán/kéo thả vào trình soạn → upload Storage → chèn `asset:` | M | 4 |
| F-83 | Mục lục tự sinh từ heading, thanh tiến độ đọc, nhớ vị trí | M | 4 |
| F-84 | Chế độ đọc: cỡ chữ, độ rộng dòng, sáng/tối | M | 4 |
| F-85 | Tìm trong bài | S | 4 |
| F-86 | Chế độ trang A4 (như `nmthck1`), ngắt trang `<!-- pagebreak -->`, in / lưu PDF | S | 6 |
| F-87 | Ghi chú tay (bút, tô sáng) lưu theo người dùng | C | 6 |
| F-88 | Đọc to (Web Speech API) | C | 6 |
| F-89 | Câu hỏi nhúng trong bài (`:::quiz` tham chiếu câu trong một quiz) | C | 6 |

## 7. PDF, HTML, link

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-90 | Upload PDF ≤ 50 MB vào Storage riêng tư | M | 4 |
| F-91 | Trình xem PDF (pdf.js): lật trang, phóng to, vừa khung, mục lục, ảnh thu nhỏ, tìm chữ | M | 4 |
| F-92 | Cho phép / không cho phép nút tải về (chỉ là giao diện, không phải bảo mật) | S | 4 |
| F-93 | Upload trang HTML tự chứa, chạy trong `<iframe sandbox="allow-scripts">` qua `srcdoc` | M | 4 |
| F-94 | Mục link: URL ngoài + mô tả, mở tab mới | M | 1 |

## 8. Trang chủ, tìm kiếm, tiến độ

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-100 | Trang chủ: lưới không gian `listed`, huy hiệu mức truy cập (🔓/🔒/👤) | M | 1 |
| F-101 | "Gần đây" ở trang chủ (localStorage) | S | 2 |
| F-102 | Trang `/me`: lượt làm bài, điểm, câu sai, bài đang đọc | S | 5 |
| F-103 | Tìm kiếm toàn site (Postgres full-text, không dấu) trên nội dung người dùng được xem | S | 6 |
| F-104 | Thống kê cho admin: lượt xem / lượt làm theo không gian | C | 6 |
| F-105 | Admin xem tiến độ **từng người**: quiz đã làm, điểm, câu sai còn lại, bài đang đọc (D-20) | S | 5 |

## 9. Quản trị

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-110 | `/admin` tổng quan: số không gian, mục, câu hỏi, người dùng, dung lượng Storage | S | 1 |
| F-111 | Quản lý người dùng: tạo, đổi vai trò, khoá, đặt lại mật khẩu, xoá | M | 1 |
| F-112 | Cài đặt site: tên, mô tả, ảnh OG, thời hạn quyền mở khoá mặc định | S | 1 |
| F-113 | Nhật ký thao tác do trigger ghi (như shiftboard) | S | 6 |
| F-114 | Trang Trạng thái: kiểm tra kết nối Supabase, migration đã chạy, Storage | C | 6 |

## 10. Chung

| Mã | Tính năng | Ưu tiên | Phase |
| --- | --- | --- | --- |
| F-120 | Giao diện sáng / tối / theo máy, không nháy khi tải | M | 1 |
| F-120b | Hình nền riêng (D-78): thành viên tối đa 5 ảnh lưu trong tài khoản, khách một ảnh trên trình duyệt; chỉnh độ phủ và độ mờ | S | 6 |
| F-121 | Mobile-first, mốc `sm` 640px, vùng chạm ≥ 44px | M | 1 |
| F-122 | Thông báo kết quả thao tác (toast) qua một hook chung | M | 1 |
| F-123 | Mọi chuỗi giao diện qua `t()`; MVP chỉ tiếng Việt | M | 1 |
| F-124 | Bộ lọc của trang nằm trên URL (copy link ra đúng trạng thái) | S | 2 |
| F-125 | PWA cài lên màn hình chính; offline cho nội dung đã mở | C | 6 |
| F-126 | Thẻ OG (tiêu đề, ảnh) cho link không gian công khai khi chia sẻ Zalo/Messenger | S | 6 |

## 11. Trạng thái tính năng Phase 6 (đóng Phase 6, 2026-12-21)

☑ = đã chạy trên prod; ◐ = code xong và có test, chờ triển khai hoặc việc của chủ dự án (chi tiết ở [phase-6-polish](../plan/phase-6-polish.md)).

| Mã | Trạng thái | Ghi chú |
| --- | --- | --- |
| F-06 | ◐ | Sau cờ `VITE_EMAIL_AUTH_ENABLED`; chờ SMTP và các bước ở [10 §4b](10-security-and-privacy.md#4b-review-bảo-mật-đóng-phase-6-2026-12-21) |
| F-17 | ◐ | Có trên prod (batch C, siết quyền ở 022); công tắc "cho phép nhân bản" ở 025 (batch E), chờ chạy prod |
| F-18 | ☑ | Khoá xoá thẳng `spaces` / `items` và chặn xoá file của dòng trong thùng rác ở 022 |
| F-19 | ☑ | |
| F-44 | ☑ | |
| F-47 | ☑ | |
| F-70 | ☑ | |
| F-86, F-87, F-88 | ☑ | Giới hạn tổng ghi chú / nét vẽ mỗi người ở 022 |
| F-89 | ☑ | |
| F-103 | ☑ | |
| F-104 | ☑ | Migration 021 + job dọn muối ở 022; `backup.sh` bản mới đã chép lên VPS. Còn dò header IP trên prod |
| F-113 | ☑ | Giữ nhật ký lâu dài (job xoá 017b không được duyệt) |
| F-114 | ☑ | Build Netlify chưa có danh sách migration (cần `SV_MIGRATIONS_DIR`) |
| F-125 | ☑ | Dọn bản lưu offline / phiên quiz dở của người trước trên máy dùng chung: frontend bản kế tiếp |
| F-126 | ☑ | |

## 12. Trạng thái tính năng batch E (2026-12-21)

◐ = code + test xong (pgTAP, vitest, e2e trên stack thử), chờ chạy migration 023–025 lên prod và deploy (checklist ở [deployment-and-ops §3.5](../plan/deployment-and-ops.md#35-chạy-batch-e-chấm-thi-phía-server-023025-d-51d-57)).

| Mã | Trạng thái | Ghi chú |
| --- | --- | --- |
| F-17 (công tắc) | ◐ | 025 |
| F-32b | ◐ | 023; bước 2 (bỏ đáp án khỏi đường cũ) sau ≥ 48 giờ |
| F-32c, F-59 | ◐ | 024 + Edge Function `files` (tham số `exam`) |
| F-45 (Mermaid, ảnh quiz), F-58 | ◐ | 024 (ảnh lời giải của quiz kín) |
| F-53 | ◐ | 023 (`examAccountsOnly`); deploy frontend ngay sau migrate |
| F-60, F-62, F-66, F-69, F-72 | ◐ | Chỉ frontend |
