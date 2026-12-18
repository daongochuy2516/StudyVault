# Backlog

Ý tưởng chưa xếp vào phase nào. Khi chọn làm thì chuyển sang file phase tương ứng (hoặc tạo issue) và ghi mã task.

| Ý tưởng | Vì sao có thể cần | Ghi chú |
| --- | --- | --- |
| Chế độ **thi thật**: không gửi đáp án về client, chấm bằng RPC, giới hạn số lần, khoá thời gian mở đề | Nếu dùng StudyVault để kiểm tra bạn học / lớp học thêm | Trái D-07; cần thiết kế riêng (Q-11) |
| Định dạng văn bản thuần kiểu Aiken / GIFT | Một số người / công cụ khác xuất ra dạng này | Parser + mẫu prompt riêng |
| Nhập CSV / Excel | Ngân hàng câu hỏi có sẵn trong bảng tính | Cột: phần, số, đề, A–J, đáp án, giải thích |
| Xuất sang Quizlet / Anki | Học trên app khác | Anki: `.apkg` hoặc CSV |
| Flashcard là loại mục riêng (mặt trước / mặt sau, không phải trắc nghiệm) | Học thuật ngữ, từ vựng | Hiện có chế độ "Thẻ" trong kho đáp án là đủ cho trắc nghiệm |
| Bình luận / hỏi đáp riêng trong từng câu | Bạn học hỏi nhau về đáp án gây tranh cãi | Cần kiểm duyệt; cẩn thận với phạm vi "không phải mạng xã hội" |
| Báo lỗi câu hỏi ("đáp án này sai?") | Người học góp ý cho admin | Bảng `reports`, admin duyệt |
| Bảng xếp hạng trong một không gian | Tạo động lực thi đua | Chỉ khi người học tự bật hiện tên |
| Nhiều admin cùng soạn một quiz cùng lúc (realtime) | Khi có nhiều editor | Supabase Realtime; xung đột lưu |
| Lịch sử phiên bản của bài học / câu hỏi | Hoàn tác sửa nhầm | Bảng `revisions` qua trigger |
| Gợi ý thẻ / độ khó bằng AI | Đỡ công gắn thẻ | Có thể làm luôn trong mẫu prompt |
| Import từ Google Drive / OneDrive | Tài liệu đã nằm sẵn trên cloud | OAuth, phức tạp |
| Ứng dụng mobile gốc | | PWA (Phase 6) có lẽ là đủ |
| Tên miền riêng | Dễ nhớ, chuyên nghiệp | Q-04 |
| Chế độ "học theo lộ trình" (mở khoá bài sau khi đạt điểm bài trước) | Khoá học có thứ tự | Cần tiến độ server (Phase 5) |
| Ghi âm / video bài giảng | Một số môn cần | Storage tốn dung lượng; nhúng YouTube / Drive qua mục `link` trước |
