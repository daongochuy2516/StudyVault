# 01 · Tầm nhìn và phạm vi

## 1. StudyVault là gì

StudyVault là **web học tập cá nhân**: một chỗ duy nhất để đăng và học lại tài liệu ôn thi. Hôm nay mỗi môn là một trang HTML viết tay trên GitHub Pages (`trietgk1.html`, `nmthck1/index.html`, …). Muốn thêm môn mới là phải viết lại code, dữ liệu nằm trong file JS, và không ai bị chặn xem gì cả.

StudyVault thay cách đó bằng một ứng dụng có backend:

- **Tạo nội dung không cần code**: quiz trắc nghiệm, bài học (Markdown + công thức + code), file PDF, trang HTML có sẵn, link.
- **Nhập liệu bằng AI**: web đưa sẵn prompt mẫu. Dán prompt cùng tài liệu vào Claude, Claude trả về đúng định dạng quiz/bài học, dán ngược vào web là xong, web tự kiểm tra lỗi trước khi lưu.
- **Phân quyền theo từng bộ tài liệu**: công khai, cần mật khẩu, cần tài khoản, hoặc riêng tư.
- **Có tài khoản admin** để quản lý nội dung, người dùng và cài đặt.
- **Trải nghiệm học tốt như các trang hiện có**: trình làm quiz ngang tầm `trietgk1`, trình đọc tài liệu ngang tầm `nmthck1` (xem [14-legacy-reference.md](14-legacy-reference.md)).

Repo riêng, deploy lên **Cloudflare Workers** (D-64; trước 2026-12-23 là Netlify). Kiến trúc theo mẫu dự án Thinkmay Team Board (shiftboard): **React SPA + Supabase**, không có server riêng.

## 2. Mục tiêu

| # | Mục tiêu | Đo bằng |
| --- | --- | --- |
| G1 | Thêm một môn mới trong **dưới 15 phút**, kể từ lúc có tài liệu gốc | Thời gian từ "Tạo không gian" tới lúc chia sẻ link được |
| G2 | Nhập một bộ 100+ câu trắc nghiệm bằng AI mà **không phải sửa tay JSON** | Tỉ lệ lần dán qua được kiểm tra ngay lần đầu |
| G3 | Phân quyền **chặn thật ở database**, không chỉ giấu ở giao diện | Test RLS cho cả ma trận quyền ([04](04-access-control.md)) đều qua |
| G4 | Học trên điện thoại thoải mái như trên máy tính | Toàn bộ luồng học chạy ở viewport 375px |
| G5 | Chuyển được `trietgk1` và `nmthck1` sang mà **không mất tính năng** | Danh sách đối chiếu trong [14](14-legacy-reference.md) |
| G6 | Chi phí vận hành **0 đồng** ở quy mô cá nhân | Nằm trong gói miễn phí của Cloudflare; Supabase chạy trên VPS sẵn có |

## 3. Không phải mục tiêu

- **Không phải hệ thống thi chính thức.** Đáp án được gửi về trình duyệt để chấm ngay (chế độ luyện tập cần thế). Ai cố tình mở DevTools vẫn đọc được đáp án. Đây là công cụ tự học, không phải phòng thi (quyết định D-07 trong [12-decisions.md](12-decisions.md)).
- Không phải LMS đầy đủ: không lớp học, không giao bài, không chấm điểm cho giáo viên (có thể làm sau, xem [backlog](../plan/backlog.md)).
- Không bán khoá học, không thanh toán.
- Không làm mạng xã hội: không bình luận công khai, không hồ sơ người dùng công khai.
- Web **không gọi API của dịch vụ AI nào**. Luồng AI là copy-paste prompt vào AI của người dùng; Phase 7 làm trang dựng prompt cho mọi nhà cung cấp thay cho kế hoạch gọi Claude API cũ ([phase-7](../plan/phase-7-agent-onboarding.md), D-54).

## 4. Phạm vi

### 4.1 MVP (Phase 0 → 4)

- Đăng nhập email/mật khẩu; admin tạo tài khoản; tài khoản admin đầu tiên phong bằng tay trong SQL.
- **Không gian (Space)**: một bộ tài liệu, ví dụ "Triết học Mác–Lênin · Giữa kỳ 1". Có slug, mô tả, ảnh bìa, mức truy cập.
- **Mục (Item)** trong không gian, 5 loại: `quiz`, `lesson`, `pdf`, `html`, `link`.
- 4 mức truy cập: `public`, `password`, `members`, `private`.
- Trình làm quiz đạt mức ngang `trietgk1`.
- Trình đọc bài học (Markdown, KaTeX, code, Mermaid, ảnh) và trình xem PDF.
- **Trợ lý nhập liệu AI**: chọn loại nội dung → copy prompt → dán kết quả → kiểm tra → xem trước → lưu. Kèm prompt "sửa lỗi" tự sinh từ danh sách lỗi.
- Nhập thẳng dữ liệu cũ `window.QUIZ_DATA` của `trietgk1`.
- Tiến độ học lưu ở trình duyệt (như hiện nay).
- Giao diện tiếng Việt, sáng/tối, mobile-first, deploy Cloudflare Workers.

### 4.2 Sau MVP

- Phase 5: tiến độ học lưu trên server cho người có tài khoản (lượt làm bài, câu sai, thống kê, đánh dấu).
- Phase 6: PWA/offline, tìm kiếm toàn site, nhật ký thao tác, vai trò `editor`, mức `restricted` (chỉ những tài khoản được mời), SEO cho trang công khai, tiếng Anh.
- Phase 7 (tuỳ chọn): Edge Function gọi Claude API để tạo quiz ngay trong web.

## 5. Ràng buộc

| Ràng buộc | Hệ quả |
| --- | --- |
| Supabase self-host trên một VPS (D-24) | Tự lo sao lưu, cập nhật, theo dõi; VPS sập là web sập. File tối đa 50 MB, dung lượng theo ổ đĩa VPS ([deployment](../plan/deployment-and-ops.md)). |
| Frontend chỉ là file tĩnh (Worker chỉ thêm thẻ OG) | Mọi logic có quyền nằm ở Postgres (RLS, RPC `security definer`) hoặc Edge Function của Supabase. Không có Node server. |
| Mọi biến `VITE_*` lộ ra trình duyệt | Chỉ dùng publishable/anon key. `service_role` chỉ nằm trong Edge Function. |
| Một người phát triển chính | Ưu tiên ít thành phần, dùng thư viện có sẵn thay vì tự viết (khác shiftboard ở vài chỗ, xem [12-decisions.md](12-decisions.md)). |

## 6. Thuật ngữ

| Từ | Nghĩa |
| --- | --- |
| **Space / Không gian** | Một bộ tài liệu, đơn vị phân quyền. URL `/s/:spaceSlug`. |
| **Item / Mục** | Một nội dung trong không gian: quiz, bài học, PDF, trang HTML, link. URL `/s/:spaceSlug/:itemSlug`. |
| **Section / Phần** | Nhóm câu hỏi trong một quiz (tương ứng `banks` của `trietgk1`: Phần 1, Phần 2, …). |
| **Question / Câu hỏi** | Một câu trắc nghiệm, có loại, đề, phương án, đáp án, giải thích. |
| **Attempt / Lượt làm** | Một lần làm quiz (luyện tập hoặc thi thử). |
| **Visibility / Mức truy cập** | `public` · `password` · `members` · `private` (sau này thêm `restricted`). |
| **Grant / Quyền mở khoá** | Bản ghi cho biết một phiên đã nhập đúng mật khẩu của một không gian. |
| **SVQF** | *StudyVault Quiz Format*: định dạng JSON để nhập quiz ([07](07-content-formats.md)). |
| **SVLF** | *StudyVault Lesson Format*: Markdown có front matter để nhập bài học ([07](07-content-formats.md)). |
| **Trợ lý nhập liệu** | Tính năng sinh prompt mẫu và nhận lại kết quả từ Claude ([08](08-ai-import-assistant.md)). |
