# Phase 6 · Hoàn thiện

**Mục tiêu:** các tính năng "nên có" sau MVP. Không phải làm theo thứ tự. Mỗi nhóm là một gói độc lập, chọn theo nhu cầu thực tế lúc đó.

## Gói

### 6A. Quản trị và cộng tác

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-01 | Vai trò `editor` + `space_members` (editor của không gian); cập nhật `can_edit_space`; pgTAP | F-19, Q-05 | ☐ |
| P6-02 | Mức `restricted`: mời tài khoản vào không gian | F-19 | ☐ |
| P6-03 | Nhật ký thao tác `audit_logs` do trigger ghi; trang xem nhật ký | F-113 | ☐ |
| P6-04 | Xoá mềm + thùng rác 30 ngày (không gian, mục); job dọn | F-18 | ☐ |
| P6-05 | Nhân bản không gian / mục | F-17 | ☐ |
| P6-06 | Mời qua email (magic link); cần SMTP riêng, bật lại xác nhận email và tự đặt lại mật khẩu (D-21). Đăng ký bằng mã mời đã có từ Phase 1 | F-06 | ☐ |
| P6-07 | Lịch sử nhập bằng AI + hoàn tác lần nhập | F-70 | ☐ |
| P6-08 | Admin sửa mẫu prompt ngay trong web (lưu DB, ghi đè bản trong code) | — | ☐ |

### 6B. Người học

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-10 | Tìm kiếm toàn site (Postgres FTS, cột `tsvector` không dấu qua `unaccent`, RPC tôn trọng `can_view_item`) | F-103 | ☐ |
| P6-11 | Câu `short_text` | F-44 | ☐ |
| P6-12 | Ôn tập ngắt quãng (SM-2 đơn giản trên `question_stats.due_at`) | F-47 | ☐ |
| P6-13 | Chế độ trang A4 cho bài học, xem 2 trang, in/lưu PDF đẹp | F-86 | ☐ |
| P6-14 | Ghi chú tay / tô sáng trên bài học và PDF, lưu theo người dùng | F-87 | ☐ |
| P6-15 | Đọc to | F-88 | ☐ |
| P6-16 | Câu hỏi nhúng trong bài học (`:::quiz`) | F-89 | ☐ |
| P6-17 | Dấu trang (bài học, PDF) | N2 | ☐ |

### 6C. Nền tảng

| ID | Việc | Mã | Trạng thái |
| --- | --- | --- | --- |
| P6-20 | PWA: cài lên màn hình chính, bộ icon, cache vỏ app; offline cho quiz đã mở (giống cách shiftboard bọc backend bằng cache IndexedDB) | F-125 | ☐ |
| P6-21 | Thẻ OG cho link không gian công khai: Netlify Edge Function chèn `<meta>` theo slug (SPA không tự làm được) | F-126 | ☐ |
| P6-22 | Tiếng Anh (`en.ts`), chọn ngôn ngữ | D-14 | ☐ |
| P6-23 | Trang Trạng thái (kết nối, migration, Storage, dung lượng) | F-114 | ☐ |
| P6-24 | Thống kê lượt xem không gian (không cookie) | F-104 | ☐ |
| P6-25 | Đóng gói Claude Skill (`SKILL.md` + ví dụ, `.zip`) cho trợ lý nhập liệu | [08 §5](../baseline/08-ai-import-assistant.md#5-claude-project-instructions-f-69) | ☐ |

## Definition of Done (mỗi gói)

- Có test tương ứng (pgTAP cho bảng mới, Vitest cho logic, Playwright cho luồng chính).
- Cập nhật /help và baseline (03, 06, 12 nếu có quyết định mới).
