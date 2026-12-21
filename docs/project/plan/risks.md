# Rủi ro

Khả năng / Ảnh hưởng: T (thấp) · TB (trung bình) · C (cao).

| ID | Rủi ro | Khả năng | Ảnh hưởng | Phòng ngừa | Nếu xảy ra |
| --- | --- | --- | --- | --- | --- |
| R-01 | RLS viết sai, lộ nội dung không gian khoá | TB | C | Một hàm `can_view_space` duy nhất; pgTAP sinh từ ma trận; Security Advisor; review mọi migration có policy | Chuyển không gian liên quan sang `private` ngay, sửa, thêm test tái hiện |
| R-02 | Claude trả JSON sai / không ổn định, wizard khó dùng | TB | TB | Đáp án bằng chữ cái, JSON5 dự phòng, sửa tự động, prompt sửa lỗi, đo bằng bộ tài liệu cố định | Thêm định dạng văn bản thuần (backlog); hoặc làm Phase 7 với structured outputs |
| R-03 | Tài liệu dài (1000+ câu) vượt độ dài đầu ra của Claude | C | TB | Prompt chia lô, wizard gộp lô theo `key` | Chia tài liệu theo chương trước khi đưa cho Claude |
| R-04 | VPS chạy Supabase self-host sập, hết ổ đĩa, hoặc mất dữ liệu (D-24) | TB | C | Sao lưu hằng ngày + chép ra ngoài VPS; theo dõi ổ đĩa; ghim tag và sao lưu trước khi nâng cấp ([deployment §4](deployment-and-ops.md#4-vps-và-supabase-self-host)) | Khởi động lại theo runbook; dựng lại trên VPS khác theo `supabase/README.md` rồi nạp bản sao lưu |
| R-05 | Trang HTML cũ có script inline bị CSP chặn trong iframe (`srcdoc` và `blob:` **thừa hưởng CSP của trang cha**) | C | TB | Thử sớm ở P4-17 | Phục vụ iframe từ **origin riêng**: một site Netlify thứ hai chỉ có trang loader tĩnh với CSP riêng, nhận HTML qua `postMessage` rồi ghi vào tài liệu; iframe vẫn `sandbox` không `allow-same-origin`. Ghi thành `D-xx` |
| R-06 | PDF làm đầy ổ đĩa VPS | T | TB | Hướng dẫn nén, giới hạn 50 MB, hiện dung lượng ở `/admin`, báo động 80% ổ đĩa | Dọn file mồ côi; mở rộng ổ đĩa; hoặc chuyển Storage sang S3 / Cloudflare R2 (đã làm: D-28, file nằm trên R2, không tốn ổ VPS) |
| R-07 | Lạm dụng phiên ẩn danh / dò mật khẩu | T | TB | Turnstile, giới hạn lần thử, job dọn | Đổi mật khẩu không gian (thu hồi mọi quyền); chuyển sang `members` |
| R-08 | Phạm vi phình (nhiều tính năng "cho vui") làm MVP trễ | C | TB | Ưu tiên M/S/C trong [03](../baseline/03-features.md); mọi ý mới vào backlog | Cắt bớt Phase 4 (bỏ PDF thumbnails, tìm trong bài) để ra MVP |
| R-09 | Hiệu năng quiz 1000+ câu trên điện thoại yếu | TB | TB | Đo ở P2-61 với dữ liệu thật; ảo hoá lưới; engine thuần | Phân trang lưới; tải phần theo yêu cầu |
| R-10 | API / giới hạn của Supabase, Netlify, Claude thay đổi | TB | T | Ghi ngày cho các con số; kiểm lại đầu mỗi phase | Cập nhật baseline + `D-xx` |
| R-11 | Bản quyền tài liệu của trường bị đưa lên công khai | TB | TB | Mặc định không gian mới là `private`; nhắc trong form tạo không gian | Gỡ / chuyển mức truy cập |
| R-12 | Mất dữ liệu do thao tác nhầm (thay toàn bộ quiz, xoá không gian) | TB | C | Xác nhận gõ lại tên; xuất SVQF trước khi `replace_all` (wizard tự đề nghị tải bản sao); dump hằng tuần | Khôi phục từ dump / file xuất |
| R-13 | Một người làm, bỏ dở giữa chừng | TB | C | Phase nhỏ, mỗi phase ra thứ dùng được; tài liệu đủ để quay lại sau thời gian dài; `CLAUDE.md` tốt để Claude Code tiếp tục | Dừng ở mốc gần nhất vẫn có sản phẩm chạy |
| R-14 | Đường lên (upload) của VPS rất hẹp: đo 2026-12-20 chỉ 75–210 KB/s (~1 Mbit/s), download 27 MB/s. Mọi byte người dùng tải về (PDF, ảnh, JSON lớn, Studio) đều đi qua đường lên này, nên PDF 10 MB mất khoảng 1 phút cho người xem đầu tiên | C | C | edge-gw nén brotli/gzip mọi phản hồi văn bản (D-26); file tĩnh Studio được Cloudflare cache; **file đã chuyển sang R2 (D-28)**, nên PDF / ảnh không còn đi qua đường lên của VPS; hỏi nhà cung cấp VPS về giới hạn băng thông | Đổi gói / nhà cung cấp VPS, hoặc phục vụ file từ R2 |
