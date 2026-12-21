# 13 · Câu hỏi mở

Chủ dự án đã trả lời tất cả ngày 2026-12-18. Câu nào khác đề xuất thì có quyết định mới trong [12-decisions.md](12-decisions.md). Có câu hỏi mới thì thêm dòng `Q-14`… với cột **Trả lời** để trống, chưa trả lời thì làm theo đề xuất.

| ID | Câu hỏi | Đề xuất | Chặn phase nào | Trả lời |
| --- | --- | --- | --- | --- |
| Q-01 | Có cho người lạ tự đăng ký tài khoản không? | **Không.** Admin tạo tài khoản. Cần thì mở đăng ký ở Phase 6 (có thể kèm mã mời) | 1 | **Có, bằng mã mời** (làm ở Phase 1). Xem D-18 |
| Q-02 | Thành viên đã đăng nhập có phải nhập mật khẩu của không gian `password` không? | **Không phải** (`members_skip_password = true` mặc định), tắt được từng không gian | 1 | Theo đề xuất |
| Q-03 | Thời hạn quyền mở khoá mặc định? | **30 ngày**, chỉnh được từng không gian | 1 | Theo đề xuất |
| Q-04 | Tên miền: `studyvault-441.netlify.app` hay domain riêng? | Bắt đầu với subdomain Netlify, gắn domain riêng khi có | 0 | **Domain riêng ngay:** frontend `studyvault.daongochuy.qzz.io`, API `stvapi.daongochuy.qzz.io`. Xem D-25 |
| Q-05 | Có cần vai trò `editor` (cộng tác viên soạn bài) ngay không? | **Chưa.** Schema có sẵn, giao diện làm ở Phase 6 | 6 | Theo đề xuất |
| Q-06 | Admin có được xem tiến độ của **từng** người học không? | **Không**, chỉ số tổng hợp. Nếu cần (kèm cặp bạn học) thì thêm quyền "chia sẻ tiến độ" do người học tự bật | 5 | **Xem được từng người.** Xem D-20 |
| Q-07 | Gọi Claude API trực tiếp trong web (tốn phí theo token) có cần không? | **Để sau MVP.** Dùng copy-paste trước, đo xem có vướng không | 7 | Theo đề xuất. **2026-12-21: không làm**, Phase 7 thành trang dựng prompt cho AI của người dùng. Xem D-54 |
| Q-08 | Trang cũ trên GitHub Pages (`trietgk1`, `nmthck1`) xử lý thế nào khi có StudyVault? | Giữ nguyên trang cũ; thêm banner "Bản mới ở StudyVault" + link sau khi chuyển xong | 4 | Theo đề xuất |
| Q-09 | Dùng một project Supabase hay tách staging / prod? | **Tách hai** (gói miễn phí cho 2 project). Staging dùng cho Deploy Preview | 0 | **Một project (prod).** Migration là file SQL đánh số chạy trong SQL Editor như shiftboard, để người sau cài lại chỉ cần làm theo. Xem D-17, D-19 (cách chạy đổi ở D-27) |
| Q-10 | PDF > 50 MB (giới hạn gói miễn phí) thì sao? | Nén trước khi upload (hướng dẫn trong /help); hoặc tách file. Không nâng gói ở MVP | 4 | Theo đề xuất |
| Q-11 | Có cần chế độ **thi thật** (không lộ đáp án, chấm ở server, giới hạn số lần) không? | **Không** ở MVP (D-07). Ghi vào backlog | — | Theo đề xuất |
| Q-12 | Màu / logo / nhận diện của StudyVault? | Màu nhấn indigo, logo chữ đơn giản; làm bộ icon PWA ở Phase 6 | 1 | Theo đề xuất |
| Q-13 | Nội dung `public` có cần SEO (Google tìm thấy) không? | **Không ưu tiên.** Chỉ cần thẻ OG cho chia sẻ link (Phase 6) | 6 | Theo đề xuất |
