# Phase 5 · Tiến độ học trên server

**Mục tiêu:** thành viên học trên điện thoại, xem lại câu sai trên máy tính. Lượt làm bài, câu sai, đánh dấu, vị trí đọc được lưu trên server. Khách vẫn dùng localStorage như cũ.

**Đầu vào:** MVP đã release. Q-06 đã chốt: admin xem được từng người (D-20).

**Tham chiếu:** [06 §6](../baseline/06-data-model.md#6-tiến-độ-học-phase-5), [10 §4](../baseline/10-security-and-privacy.md#4-quyền-riêng-tư).

## Task

| ID | Việc | Chi tiết | Trạng thái |
| --- | --- | --- | --- |
| P5-01 | Migration `attempts`, `question_stats`, `lesson_progress` | RLS đọc: chủ sở hữu hoặc `is_admin()`; ghi chỉ qua RPC, chỉ `is_account()` | ☑ `010_progress.sql` (pgTAP xanh trên DB thử; chưa chạy lên prod) |
| P5-02 | RPC `submit_attempt(payload)` | Chấm lại ở server từ `questions.answer`; ghi `attempts`; cập nhật `question_stats` cùng transaction; bỏ qua câu không còn tồn tại | ☑ sau review: ≤ 2000 câu / lượt, ≤ 30 lượt mới / phút, ≤ 20 lượt dở, job dọn lượt dở 30 ngày, nộp rỗng không thành lượt 0%, kẹp `duration_s`, % làm tròn như client, lượt lớn gửi nhiều phần (D-33) |
| P5-03 | RPC `my_wrong_questions(quiz_id)`, `my_quiz_summary(quiz_id)`, `toggle_flag(question_id)` | | ☑ thêm `reset_my_wrong`, `delete_my_progress` (D-32) |
| P5-04 | `progressStore` hai bản | Interface chung; bản localStorage (khách) và bản Supabase (thành viên); engine không biết đang dùng bản nào | ☑ `src/features/quiz/progress/` (`local.ts`, `account.ts`, hàng chờ `outbox.ts`) |
| P5-05 | Gộp dữ liệu khi đăng nhập | Khách có câu sai trong localStorage rồi đăng nhập → hỏi "Đưa N câu sai lên tài khoản?" | ☑ `GuestMergePrompt` (gắn trong `AppLayout`), `import_guest_progress`; chỉ xoá câu sai của khách thuộc quiz server đã nhận (`imported_quiz_ids`), quiz tài khoản chưa xem được thì giữ lại trên trình duyệt |
| P5-06 | Màn Thiết lập quiz | "Làm lại N câu sai (mọi thiết bị)", "Chỉ câu đã đánh dấu", lọc theo thẻ / độ khó (F-46) | ☑ thêm hộp thoại `AccountDataDialog` cho tài khoản |
| P5-07 | Trang `/me` | Quiz đã làm (điểm gần nhất, tốt nhất, số lượt), câu sai còn lại, bài đang đọc dở, nút xoá dữ liệu của tôi | ☑ |
| P5-08 | Vị trí đọc bài học đồng bộ | `lesson_progress`; ghi tối đa 1 lần / 10 giây | ☑ RPC + hook `useLessonPositionSync` (giãn nhịp 10 s, ghi nốt khi ẩn / đóng trang, bỏ qua `report` khi chưa tải xong vị trí cũ, `initial` chụp một lần); `LessonReader` gọi `useLessonProgress` khi đã đăng nhập |
| P5-09 | Tiến độ trên trang không gian | Mỗi mục hiện % / điểm của tôi | ☑ |
| P5-10 | Thống kê tổng hợp cho admin | RPC `quiz_stats(quiz_id)`: số lượt, điểm trung bình, 20 câu sai nhiều nhất | ☑ tab "Thống kê" trong trang soạn quiz |
| P5-10b | Tiến độ từng người cho admin | RPC `user_progress(user_id)`; `/admin/users/:id` có tab Tiến độ (quiz đã làm, điểm, câu sai còn lại, bài đang đọc); trên trang quiz của admin có bảng "Ai đã làm" | ☑ |
| P5-10c | Thông báo quyền riêng tư | `/me` và trang quyền riêng tư ghi "Admin xem được lịch sử làm bài của bạn" (D-20) | ☑ Trang đăng ký, hộp thoại "Dữ liệu của tôi" trong quiz (`PrivacyNotice`), mục `/help#du-lieu`. Đã bỏ khỏi `/me` ngày 2026-12-24 theo yêu cầu chủ dự án (chiếm chỗ nổi bật nhất trang) |
| P5-11 | pgTAP | Thành viên không đọc được tiến độ người khác, admin đọc được; ẩn danh không ghi được; `submit_attempt` không tin điểm client gửi | ☑ `supabase/tests/010_progress.test.sql` |
| P5-12 | Vitest + Playwright | Hai bản `progressStore` cùng qua một bộ test; làm bài ở trình duyệt A, thấy câu sai ở trình duyệt B | ☑ Vitest xong (bộ test hợp đồng chạy cho cả hai bản); `tests/e2e/progress.spec.ts` (M5) qua trên bản build Phase 5 trỏ vào DB thử, cả mobile 375px lẫn desktop |

## Definition of Done

- [ ] Kịch bản M5: làm bài trên điện thoại, mở máy tính thấy đúng câu sai.
- [x] Xoá tài khoản xoá sạch tiến độ (cascade), có test.
- [ ] Khách không bị ảnh hưởng (localStorage chạy như Phase 2).
