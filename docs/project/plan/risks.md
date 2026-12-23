# Rủi ro

Khả năng / Ảnh hưởng: T (thấp) · TB (trung bình) · C (cao).

| ID | Rủi ro | Khả năng | Ảnh hưởng | Phòng ngừa | Nếu xảy ra |
| --- | --- | --- | --- | --- | --- |
| R-01 | RLS viết sai, lộ nội dung không gian khoá | TB | C | Một hàm `can_view_space` duy nhất; pgTAP sinh từ ma trận; Security Advisor; review mọi migration có policy | Chuyển không gian liên quan sang `private` ngay, sửa, thêm test tái hiện |
| R-02 | Claude trả JSON sai / không ổn định, wizard khó dùng | TB | TB | Đáp án bằng chữ cái, JSON5 dự phòng, sửa tự động, prompt sửa lỗi, đo bằng bộ tài liệu cố định | Thêm định dạng văn bản thuần (backlog); hoặc làm Phase 7 với structured outputs |
| R-03 | Tài liệu dài (1000+ câu) vượt độ dài đầu ra của Claude | C | TB | Prompt chia lô, wizard gộp lô theo `key` | Chia tài liệu theo chương trước khi đưa cho Claude |
| R-04 | VPS chạy Supabase self-host sập, hết ổ đĩa, hoặc mất dữ liệu (D-24) | TB | C | Sao lưu hằng ngày + chép ra ngoài VPS; theo dõi ổ đĩa; ghim tag và sao lưu trước khi nâng cấp ([deployment §4](deployment-and-ops.md#4-vps-và-supabase-self-host)) | Khởi động lại theo runbook; dựng lại trên VPS khác theo [playbook cài lại](reinstall-playbook.md) |
| R-05 | Trang HTML cũ có script inline bị CSP chặn trong iframe (`srcdoc` và `blob:` **thừa hưởng CSP của trang cha**) | C | TB | Thử sớm ở P4-17 | Phục vụ iframe từ **origin riêng**: một site Netlify thứ hai chỉ có trang loader tĩnh với CSP riêng, nhận HTML qua `postMessage` rồi ghi vào tài liệu; iframe vẫn `sandbox` không `allow-same-origin`. Ghi thành `D-xx` |
| R-06 | PDF làm đầy ổ đĩa VPS | T | TB | Hướng dẫn nén, giới hạn 50 MB, hiện dung lượng ở `/admin`, báo động 80% ổ đĩa | Dọn file mồ côi; mở rộng ổ đĩa; hoặc chuyển Storage sang S3 / Cloudflare R2 (đã làm: D-28, file nằm trên R2, không tốn ổ VPS) |
| R-07 | Lạm dụng phiên ẩn danh / dò mật khẩu | T | TB | Turnstile, giới hạn lần thử, job dọn | Đổi mật khẩu không gian (thu hồi mọi quyền); chuyển sang `members` |
| R-08 | Phạm vi phình (nhiều tính năng "cho vui") làm MVP trễ | C | TB | Ưu tiên M/S/C trong [03](../baseline/03-features.md); mọi ý mới vào backlog | Cắt bớt Phase 4 (bỏ PDF thumbnails, tìm trong bài) để ra MVP |
| R-09 | Hiệu năng quiz 1000+ câu trên điện thoại yếu | TB | TB | Đo ở P2-61 với dữ liệu thật; ảo hoá lưới; engine thuần | Phân trang lưới; tải phần theo yêu cầu |
| R-10 | API / giới hạn của Supabase, Netlify, Claude thay đổi | TB | T | Ghi ngày cho các con số; kiểm lại đầu mỗi phase | Cập nhật baseline + `D-xx` |
| R-11 | Bản quyền tài liệu của trường bị đưa lên công khai | TB | TB | Mặc định không gian mới là `private`; nhắc trong form tạo không gian | Gỡ / chuyển mức truy cập |
| R-12 | Mất dữ liệu do thao tác nhầm (thay toàn bộ quiz, xoá không gian) | T (đã giảm ở Phase 6) | C | Xác nhận gõ lại tên; xuất SVQF trước khi `replace_all` (wizard tự đề nghị tải bản sao); dump hằng tuần. **Đã giảm (Phase 6):** xoá không gian / mục vào thùng rác 30 ngày, khôi phục được (P6-04, D-42); không client nào `DELETE` thẳng `spaces` / `items`, kể cả admin (`022_lockdown`); file R2 của dòng trong thùng rác chỉ admin xoá (022); lịch sử nhập + hoàn tác lần nhập (P6-07, D-37); nhật ký thao tác (P6-03, D-43). Còn lại: người cùng sửa xoá hẳn được mục (`purge_item`) và sửa / xoá nội dung mục còn sống không có bản khôi phục | Khôi phục từ thùng rác; hoàn tác lần nhập; khôi phục từ dump / file xuất |
| R-13 | Một người làm, bỏ dở giữa chừng | TB | C | Phase nhỏ, mỗi phase ra thứ dùng được; tài liệu đủ để quay lại sau thời gian dài; `CLAUDE.md` tốt để Claude Code tiếp tục | Dừng ở mốc gần nhất vẫn có sản phẩm chạy |
| R-14 | Đường lên (upload) của VPS rất hẹp: đo 2026-12-20 chỉ 75–210 KB/s (~1 Mbit/s), download 27 MB/s. Mọi byte người dùng tải về (PDF, ảnh, JSON lớn, Studio) đều đi qua đường lên này, nên PDF 10 MB mất khoảng 1 phút cho người xem đầu tiên | C | C | edge-gw nén brotli/gzip mọi phản hồi văn bản (D-26); file tĩnh Studio được Cloudflare cache; **file đã chuyển sang R2 (D-28)**, nên PDF / ảnh không còn đi qua đường lên của VPS; hỏi nhà cung cấp VPS về giới hạn băng thông | Đổi gói / nhà cung cấp VPS, hoặc phục vụ file từ R2 |

## Batch E: chấm thi phía server, đề PDF, onboarding (2026-12-21)

Chi tiết phần bảo mật ở [10 §4c](../baseline/10-security-and-privacy.md#4c-chấm-thi-phía-server-batch-e-2026-12-21).

| ID | Rủi ro | Khả năng | Ảnh hưởng | Phòng ngừa | Nếu xảy ra |
| --- | --- | --- | --- | --- | --- |
| E-R1 | Công tắc lộ đáp án tắt: dùng tổng điểm dò ra đáp án (khoảng 15–30 lần nộp đủ cho đề 40 câu × 4 phương án; phiên một câu khoảng 60–80 lần) | T | TB | Trần: 20 lần nộp / ngày mỗi tài khoản mỗi quiz kín; khách 10 phiên / mạng / 24 giờ trượt mọi quiz cộng chung (D-57); quiz kín mặc định chỉ tài khoản; không trả đúng / sai từng câu khi tắt. Chấp nhận còn lại (10 T8) | Hạ trần trong `exam_limits()`; đổi đề |
| E-R2 | Công tắc bật: một lần nộp (kể cả để trống) lộ đáp án và lời giải mọi câu của lần đó | C | T | Đó là nghĩa của công tắc (chủ dự án chốt); gợi ý ở tab Cài đặt | Tắt công tắc |
| E-R3 | Đổi quiz "cả hai" thành chỉ thi không giấu dữ liệu cũ (`question_stats`, đáp án trong `attempts`, file xuất, bản offline, URL ký tới 1 giờ) | TB | TB | Tab Cài đặt cảnh báo khi quiz đã có lượt làm; frontend xoá bản luyện tập offline khi quiz thành chỉ thi | Đề thi thật nên tạo quiz mới chỉ thi |
| E-R4 | NAT trường / CGNAT: cả lớp chung một trần khách 10 phiên / 24 giờ; kẻ phá cùng mạng làm hết lượt của mạng đó (không còn trần toàn trang / theo quiz nên không chặn được khách ở mạng khác) | TB | T | Lớp học dùng tài khoản (không bị trần khách); giao diện báo "Khách chỉ làm được 10 bài thi mỗi ngày" và mời đăng nhập; trần chỉnh ở `exam_limits()` (`guest_net_24h`); frontend giữ bài chưa nộp và thử lại | Nâng trần |
| E-R5 | Ảnh `_shared` mà lời giải của quiz kín dùng vẫn ký được với mọi người xem không gian | T | T | Luồng quiz tải ảnh theo mục; cảnh báo `W_SHARED_EXPLANATION_ASSET`. Chấp nhận còn lại | Chuyển ảnh vào phạm vi mục |
| E-R6 | Thu quyền cột `questions.answer` / `explanation_md` làm hỏng một view / policy chưa biết đang đọc cột đó | T | C | pgTAP + e2e đầy đủ trên stack thử trước prod; đã grep mọi nơi đọc | Sao lưu trước migrate; cấp lại quyền cột trong migration sửa |
| E-R7 | Lệch với batch D (thân hàm 022 đổi trong review) | — | — | Đã xử lý: batch E bắt đầu sau khi batch D lên prod và đọc lại thân hàm mới nhất | — |
| E-R8 | `quiz_asset_allowed` trong policy `assets_select` và `can_read_content_object` thêm truy vấn theo dòng | T | TB | Thoát sớm với mục không phải quiz / quiz không kín; chỉ mục `question_asset_refs(quiz_id, name)`, `exam_sessions(user_id, quiz_id)` | Đo trang 500 ảnh; viết lại thành join |
| E-R9 | Sau bước 2, PWA bản cũ hỏng ở quiz của người học tới khi tải lại | TB | T | Cách bước 1 ≥ 48 giờ, bộ đếm `legacy.get_quiz.viewer`, `PwaUpdater` nhắc cập nhật | Hướng dẫn tải lại trang |
| E-R10 | Khách mất mã bí mật (xoá localStorage) hoặc mất phiên ẩn danh ở không gian mật khẩu thì mất trang xem lại; mọi phiên khách bị xoá sau 12 giờ (D-57) | TB | T | Ghi rõ trong tài liệu; màn kết quả / xem lại của khách báo "chỉ giữ 12 giờ"; khuyên dùng tài khoản | Làm lại bài |
| E-R11 | PDF do AI tạo mất dấu tiếng Việt hoặc chỉ là ảnh; số trang AI ghi không đáng tin | C | TB | `SPEC_PDF` dặn phông có dấu và chữ thật; mẹo trên trang `/admin/agent`; `pages` không bắt buộc, `W_KEY_PAGE_RANGE` | Dùng mục tiêu thay thế (bài học / quiz) |
| E-R12 | Đề THPT phần II chấm từng ý một (thang điểm phi tuyến chính thức chưa mô phỏng) | C | T | Mỗi ý = một câu `true_false` trong phần của nó; trường chấm gộp để trong backlog SVAF (không tăng version) | Ghi chú cho người học |
| E-R13 | Sửa dấu `\` LaTeX bắt nhầm (`$` tiền tệ đứng trước lệnh bắt đầu bằng `\n`) | T | T | Chỉ sửa trong vùng công thức; test; `W_LATEX_ESCAPE` đưa người tạo tới bản xem trước | Sửa tay ở bước Kiểm tra |
| E-R14 | Khung PDF ẩn đo chiều rộng 0 dưới `lg`; quota localStorage với phiên lớn | T | T | Test + dự phòng ẩn `h-0`; đáp án / lời giải lưu ở IndexedDB, không ở localStorage | Sửa giao diện |
| E-R15 | Trùng tên ảnh giữa các quiz trong cùng không gian (ảnh duy nhất theo không gian + tên) | TB | T | Quy ước `<key>-c<n>.png`; nút đổi tên ảnh thêm tiền tố slug | Đổi tên ảnh rồi tải lại |
| E-R16 | Đổi version mẫu chồng lên việc mẫu bài học của batch D (SVLF v2) | — | — | Đã xử lý: mẫu bài học tăng đúng một version từ bản batch D đã commit (v3 → v4) | — |
